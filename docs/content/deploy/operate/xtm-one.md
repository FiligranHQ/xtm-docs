---
title: Monitor and troubleshoot XTM One
description: Watch XTM One through its health endpoints, metrics, logs and security audit, and find the cause when it does not start, chat does not stream or agents do not answer.
doc_type: how-to
products:
  - xtm-one
personas: [platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-11-12
migrated_from:
  - xtm-one:/deployment/monitoring/
  - xtm-one:/deployment/troubleshooting/
---

This page tells a platform engineer how XTM One is doing and what to do when it is not. XTM One answers two health endpoints, exposes Prometheus metrics behind a token, writes one JSON line per request, and audits its own configuration; the second half of the page goes from a symptom to its cause. For the logs of the whole stack, see [Troubleshoot the XTM stack](/deploy/operate/troubleshoot/); for what agents did and what it cost, administrators read **Observability** in XTM One.

::diagram{id=xtm-one-deploy-operate-signals}

## Health endpoints

| Endpoint | Answers 200 when | Use it for |
| --- | --- | --- |
| `GET /api/health` | The server of `xtm-one` listens | Liveness: restart the container when it fails |
| `GET /api/health/ready` | The start is complete, and PostgreSQL, Redis and the S3 bucket answer within 4 seconds each | Readiness: send traffic only when it passes |

Neither needs authentication. Both answer on port 4000 of the container, at its root even when XTM One is served under a path.

```bash
docker compose exec xtm-one curl -sS http://localhost:4000/api/health/ready
```

Ready, it prints `{"database":"ok","redis":"ok","s3":"ok","status":"ok"}`. Otherwise it answers HTTP 503: `"status": "starting"` while the platform migrates its database and creates its built-in content, with `startup_error` when that start failed; or `"status":"degraded"`, with the error of each service that did not answer, such as `"s3":"error: bucket not found"`.

The healthcheck of xtm-docker asks `/api/health`, so `healthy` in `docker compose ps` says the server listens, not that it is ready: monitor `/api/health/ready` as well. Each web process answers for itself, and one that is still starting holds a request up to 8 seconds before it answers 503 with `Retry-After`.

The worker has no HTTP port. It writes a heartbeat that `python -m app.healthcheck reconciler` checks: the command exits with 0 while the heartbeat is fresh, and 1 when it is stale or missing. xtm-docker runs no healthcheck on `xtm-one-worker`; to add one, put these lines under `services:` in `docker-compose.override.yml`:

```yaml
  xtm-one-worker:
    healthcheck:
      test: ["CMD", "python", "-m", "app.healthcheck", "reconciler"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
```

On Kubernetes, point the `livenessProbe` of the platform at `/api/health`, its `readinessProbe` at `/api/health/ready`, and the `livenessProbe` of the worker at that command. See [Health checks](/deploy/operate/health-probes/) for the other platforms.

## Metrics

XTM One exposes Prometheus metrics on `/metrics`, port 4000, once both variables are set on `xtm-one`:

| Variable | Default | What it sets |
| --- | --- | --- |
| `PROMETHEUS_ENABLED` | `false` | Turns `/metrics` on |
| `PROMETHEUS_BEARER_TOKEN` | None | The token a scraper sends as `Authorization: Bearer`. 16 characters or more: without it, or shorter, XTM One logs a warning at start and keeps `/metrics` off |

While off, `/metrics` answers 404; without the right token, 401. Among the metrics:

| Metric | What it measures |
| --- | --- |
| `xtmone_quota_usage` | A gauge of quota consumption, by `user_id` (`_global` for the total of the whole platform), `usage_type`, `period` (`daily`, `monthly`, `yearly`) and `platform_id`; its `model` label is always `_total`. It is computed again at each scrape |
| `csp_violation_reports_total` | The violations of the Content Security Policy that browsers reported, by `directive`, `disposition` (`report` or `enforce`) and `origin` (`page` or `extension`) |
| `xtmone_assignment_*` | The dispatch of assignments, by `assignment_id`: the deliveries queued (`xtmone_assignment_queue_depth`) and the age of the oldest (`xtmone_assignment_queue_oldest_age_seconds`), the runs holding a slot (`xtmone_assignment_runs_active`) against `xtmone_assignment_concurrency_cap`, whether the queue waits for a human's answer to one of its runs (`xtmone_assignment_queue_held`, 1 or 0), and the p95 of the wait from creation to start of the runs of the last 15 minutes (`xtmone_assignment_dispatch_lag_p95_seconds`). `xtmone_assignment_queue_oldest_age_max_seconds`, by `platform_id` only, gives the age of the oldest queued delivery across every assignment whose queue does not wait for a human |
| `xtmone_relay_group_*` | The relays of each relay group, enrolled and online, and the integrations and MCP servers routed through it |
| `xtmone_ctem_signal_inbox_*` | The CTEM signal inbox: the deliveries waiting (`xtmone_ctem_signal_inbox_depth`), the age of the oldest (`xtmone_ctem_signal_inbox_oldest_age_seconds`), and those accepted and settled |
| `xtmone_video_render_relaunch*` | The relaunches of the video renders of the last 30 days, and the frames they drew again |
| `xtmone_sandbox_*`, `xtmone_turn_resume_results_total` | The code interpreter's workspaces, and the tool results an interrupted chat passed to the one that resumed it |
| `process_*`, `python_*` | The runtime of the process |

Each web process keeps its own counters, and a scrape reads the process that answers it. The gauges XTM One reads from its database at each scrape are the same whichever process answers: `xtmone_quota_usage`, `xtmone_assignment_*`, `xtmone_relay_group_*`, `xtmone_sandbox_workspaces`, `xtmone_video_render_relaunch*`, and the depth and oldest age of the CTEM signal inbox. The counters are a sample of one process: do not read them with `rate()` or `increase()`. The logs are the exact record.

:::example[Scrape XTM One from the Prometheus of Grand Meridian Hotels]
Marc Dupuis, of IT operations at Grand Meridian Hotels, adds the scrape token to `.env` as `XTM_ONE_PROMETHEUS_TOKEN`, generated with `openssl rand -hex 32`, then sets on `xtm-one` in `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - PROMETHEUS_ENABLED=true
      - PROMETHEUS_BEARER_TOKEN=${XTM_ONE_PROMETHEUS_TOKEN}
```

The Prometheus of the Paris datacenter scrapes XTM One through the reverse proxy, over HTTPS, and keeps the token in a file:

```yaml
scrape_configs:
  - job_name: xtm-one
    scheme: https
    metrics_path: /metrics
    authorization:
      type: Bearer
      credentials_file: /etc/prometheus/secrets/xtm-one-token
    static_configs:
      - targets: ["xtm-one.grand-meridian.example"]
```

The `xtm-one` target turns up, and `xtmone_quota_usage{period="monthly"}` shows what the CTI team and the SOC spent this month.
:::

## Logs

`xtm-one` and `xtm-one-worker` write to their standard output. `LOG_LEVEL` (`debug`, `info`, `warning`, `error`, `critical`) and `LOG_FORMAT` (`json` or `console`) set them; in xtm-docker, `XTM_ONE_LOG_LEVEL` and `XTM_ONE_LOG_FORMAT` in `.env` do, `info` and `json` by default. Keep `json` in production and ship the lines to your log aggregator.

```bash
docker compose logs -f --since 10m xtm-one xtm-one-worker
```

Every request writes one `http_request` line, with `http_method`, `http_path`, `http_status`, `duration_ms` and `client_ip`, and what it asked of the database: `db_statements`, the SQL statements it sent, `db_ms`, the time the database took to answer them, in milliseconds, and `db_errors`, the statements that failed, when any did. Each CTEM pass logs the same counts with its duration, at `info` level, such as `CTEM pass 'case sweep' took 2.4s: 180 SQL statements, 950 ms in the database`. Successful requests to the health endpoints and to `/metrics` are logged at `debug` only, client errors and `503` (a process still starting or overloaded) at `warning`, other server errors at `error`. Set `debug` for an investigation only, then go back to `info`.

## Security audit

**Settings** > **Access and security** > **Security audit** checks the configuration of XTM One and reports each finding with what to change: a published registration token, a reverse proxy XTM One does not trust, a Content Security Policy left in `report-only`, a missing `FORWARDED_ALLOW_IPS`. The same report is at `GET /api/v1/security-audit`, for an administrator. Read it after an installation, an upgrade or a change of the proxy.

::screenshot{id=xtm-one-settings-security-audit alt="The Security audit of a new platform: the posture score, the count of findings by severity, the pass rate of each category, then the warnings, each ending on a recommendation that names the setting or the variable to change, down to USER_URLS_PUBLIC_ONLY left off."}

A finding about integrations, assignments, flows or channel bots lists them by name, with a link to the page where you fix each one. Beside one, **Field to fill in:** names the field of that page that protects it, such as the webhook secret of an integration. When no field can, **Path to block:** gives the path to refuse at your reverse proxy, such as `/api/hooks/integrations/<id>/assignments/`, if nothing you set up posts there. A webhook address without a secret is an `Info` finding: keep the address private, and add a secret where the page offers one.

**Dismiss all** accepts the findings shown, with your search and filters applied, under one optional reason. They leave the counts and the score, and no administrator is notified of them. **Restore all**, under **Dismissed findings**, brings them back. The audit log records each dismissal with its reason.

Four variables close what the audit reports and are read from the environment only. Each is `false` by default and xtm-docker sets none, so a new platform reports "URLs given to the platform may lead to internal addresses". Set them on `xtm-one` and `xtm-one-worker`:

| Variable | With `true` | The finding that asks for it |
| --- | --- | --- |
| `USER_URLS_PUBLIC_ONLY` | A website source of a knowledge base, or the URL of a skill, that leads to an internal address is refused. Keep it `false` when one needs a site of your network | "URLs given to the platform may lead to internal addresses", a warning |
| `STDIO_MCP_SERVERS_ADMIN_ONLY` | Only administrators add a stdio MCP server, or change its command. The saved servers keep running | "stdio MCP server(s) are owned by people who are not administrators", a warning while `DISABLE_STDIO_MCP_SERVERS` is `false`. It stays until you delete those servers or give them to an administrator |
| `PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN` | No reset link is sent or accepted while **Local Authentication** is off. Keep one administrator who signs in through SSO: the `ADMIN_EMAIL` account cannot reset its password either | "A password reset still signs people in while local sign-in is off", a warning |
| `FLOW_TARGETS_OWNER_REACH_STRICT` | A flow step fails when it runs an agent, or starts an assignment, that the owner of the flow cannot see | "active flow(s) name an agent or an assignment their owner cannot see", a warning, then `Info` once the variable is `true` |

## What to watch

Alert on:

- `/api/health/ready` failing for more than a few minutes: XTM One does not serve.
- A rising rate of `http_status` 500 and above in the `http_request` lines.
- `xtm-one-worker` restarting again and again: assignments and background work stop.
- PostgreSQL connections close to `max_connections`: see [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker).
- The disk of the `pgdata` and `s3data` volumes, which grow with the knowledge bases, the attachments and the traces.

## Troubleshoot XTM One

Start with the state of the services, the readiness answer and the last lines of both logs:

```bash
docker compose ps
docker compose exec xtm-one curl -sS http://localhost:4000/api/health/ready
docker compose logs --tail 100 xtm-one xtm-one-worker
```

| Symptom | Cause and fix |
| --- | --- |
| Readiness stays `"starting"` | The platform migrates its database: a large database takes longer at the first start of a new version. After `STARTUP_WATCHDOG_SECONDS` (300), the log names the step in progress and the sessions that block the migration. With several platform replicas, one migrates while the others wait |
| Readiness says `"degraded"` | The service in error does not answer. Check it in `docker compose ps`, and the `DATABASE_URL`, `REDIS_URL` or `S3_*` values. `bucket not found`: the bucket was deleted; restart `xtm-one`, which creates it again |
| The start fails in a migration | The log names the migration that failed. Never run the migrations by hand: keep the log, and restore the backup taken before the upgrade, as [Upgrade XTM One](/deploy/upgrade/xtm-one/#roll-back) describes |
| Integrations fail and people are signed out after a restart | `SECRET_KEY` changed. Put the former value back: no other way recovers the credentials it encrypted |
| The administrator cannot sign in | `XTM_ADMIN_EMAIL` and `XTM_ONE_ADMIN_PASSWORD` in `.env`, the `ADMIN_EMAIL` (`admin@filigran.io` when unset) and `ADMIN_PASSWORD` of the container, win at every start: check them, then restart `xtm-one`. The restart sets that password again, makes the account an administrator and enables it again if someone disabled it. A password changed in the interface lasts until the next restart |
| An answer shows only once it is complete | The reverse proxy buffers the chat, which streams as server-sent events under `/api/v1/web/chat`. Turn response buffering off for `/api/`. Nginx honours the `X-Accel-Buffering: no` header XTM One sends; another proxy needs the setting. See [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) |
| The chat hangs or cuts off in the middle of an answer | The proxy closes the stream. An idle stream writes a keep-alive every 15 seconds, so the read timeout must stay above 15 seconds; an agent's answer can take minutes, so keep a request open 300 seconds (`proxy_read_timeout 300s;`). A tunnel with a short origin timeout cuts the chat too |
| The app stops loading once a few tabs are open | The proxy speaks HTTP/1.1 to browsers. A browser opens 6 HTTP/1.1 connections per host at most, and every tab holds its streams. Turn HTTP/2 on between browsers and the proxy (`http2 on;` in Nginx 1.25.1 and later); the proxy may still reach XTM One over HTTP/1.1 |
| The audit log shows the same address for every person | XTM One does not trust the proxy: the log says `A request carried X-Forwarded-For` and names its address. Set `FORWARDED_ALLOW_IPS` to it on `xtm-one`, and make the proxy send `X-Forwarded-For`: XTM One reads neither `X-Real-IP` nor `Forwarded` |
| A platform is registered, but every action on its data fails with 401 | The log of `xtm-one` says why. `Untrusted JWT issuer`: the platform signs with another URL than the one it registered with. `Failed to resolve signing key for`: XTM One cannot reach the URL it names; set `OPENCTI_API_URL`, `OPENAEV_API_URL` or `OPENCRQ_API_URL`. `audience mismatch`: the platform addresses its tokens to another URL than `BASE_URL`; list that URL in `XTM_AUTH_ACCEPTED_AUDIENCES`. Background work fails alone: `BASE_URL` differs on `xtm-one-worker` |
| A platform does not register | Its token differs from `PLATFORM_REGISTRATION_TOKEN`, or XTM One runs with the published default. See [Connect the modules to each other](/deploy/configure/connect-modules/#register-the-platforms-with-xtm-one) |
| An MCP client cannot sign in, or `POST /mcp/oauth/register` answers 403 | The client registers itself, and **MCP client self-registration** is off: the answer says `Dynamic client registration is disabled on this platform`. It is off by default, and the upgrade turned it off once on a platform where it was on. The clients registered before keep working. A client with its own metadata document, such as claude.ai, Claude Code or VS Code, signs in without registering while **MCP client metadata documents** stays on. Otherwise an administrator registers the client by hand with **Register a client** in **Settings** > **Access and security** > **MCP clients**, whatever self-registration allows, and gives its client ID to the person who sets it up. The client can also connect with a personal API key. Last, you can turn the option on in **Settings** > **Access and security** > **Security options**. `MCP_DCR_ENABLED=true` on `xtm-one` wins and locks the field |
| Administrators got no email when the XTM Hub connection was lost | In XTM One mode, XTM One sends one email when its XTM Hub registration reads **Connectivity lost** and its last successful check is 24 hours old or more. The email needs `SMTP_HOSTNAME`, which xtm-docker does not set, and `XTM_HUB_CONNECTIVITY_EMAIL_ENABLED` left at `true`. It goes to the active administrators with an email address, except the `ADMIN_EMAIL` account, and links to the **XTM Hub** section of :menu[Administration > Filigran Experience]. A failed send logs the warning `The XTM Hub connectivity-loss email was not sent`, at most once an hour. See [Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/) |
| Agents answer nothing, or fail at once | No language model in **Settings** > **AI and models** > **Models**, a wrong key, or no outbound HTTPS from `xtm-one` and `xtm-one-worker` to the provider. "You have reached your agentic execution quota for the current period" means the person's own quota, or the ceiling of the platform, is spent: a run a person starts, in the chat, by hand, from the extension or through the API, counts on their quota, whoever owns the agent. "The agentic execution quota this agent is charged to is spent" means someone else's, for a run nobody starts, such as a schedule, a webhook, an event or a channel sender the platform did not verify: the quota of the owner of the agent, or of the person an administrator charged the agent or its fleet to with **Also move the quota of runs nobody starts** on. "The platform has reached its agentic execution quota" means the ceiling of the platform is spent, for a run charged to someone else. See **Settings** > **Usage and quotas** > **Quotas**. The trace of the run, in **Observability** > **Traces**, names the call that failed |
| Assignments do not run | `xtm-one-worker` is stopped or restarts, or Redis does not answer. When the agentic quota an assignment runs on is spent, its run is `skipped`, not failed: its error starts with `Skipped: quota exceeded:`. A run a person starts counts on their quota. A run an event, a webhook or a schedule starts counts on the quota of the agent's owner, or of the person an administrator charged the agent or its fleet to with **Also move the quota of runs nobody starts** on. The events that arrive meanwhile are dropped without a run, which the log says once an hour per assignment |
| :menu[Administration > Platform Health] reports **Worker busy** | The worker is alive, but its event loop runs 1 second or more late, and its work waits. Its log names each stall, in a warning that starts with `Event loop 'worker' stalled for`. When the process keeps about one CPU busy for 30 seconds or more, one warning at the end of that stretch, `Process of event loop 'worker' was busy for`, names the work that used the most CPU. Let it use more CPUs, through the child processes the worker starts under a CPU limit above 1 CPU (XTM One rounds it up: `cpus: 1.5` counts as 2), on a host with 2 CPUs or more, and, when it has a memory limit, 1.5 GiB or more (`BACKGROUND_WORK_PROCESS=auto`), or add a replica: see [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker) |
| An upload or a ZIP import fails | The proxy refuses the body: allow 500 MB (`client_max_body_size 500m;`). A knowledge base import sends all its parts, up to 50 MB each, in one request, and dataset and evaluation ZIP imports reach 500 MB. Otherwise check the `S3_*` values on both containers |
| PostgreSQL refuses connections | The pools of every process exceed `max_connections`. Count them again after a change of `WEB_WORKERS`, of the worker replicas, or of the CPU or memory limit of `xtm-one-worker` and `BACKGROUND_WORK_PROCESS`, which decide the child processes the worker starts, each with its own pools. See [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker) |

## Ask for help

Give the version of XTM One (`docker compose images xtm-one xtm-one-worker`), the output of `docker compose ps` and of the readiness endpoint, and the lines of both logs around the problem, with the secrets removed. Customers of the Enterprise Edition ask Filigran support; others ask the [Filigran community on Slack](https://community.filigran.io).

## What's next

- [Configure XTM One](/deploy/configure/xtm-one/), for the variables this page names.
- [Upgrade XTM One](/deploy/upgrade/xtm-one/), before the next version.
- [Troubleshoot the XTM stack](/deploy/operate/troubleshoot/), for the other services.
- [Back up and restore](/deploy/operate/backup/).
