---
title: "How OpenCRQ works: processes, ports, storage and connections"
description: What runs in the OpenCRQ container, how its processes share PostgreSQL and S3 storage, which ports it listens on and which services it calls.
doc_type: explanation
products:
  - opencrq
personas: [platform-engineer, admin]
owner: docs-opencrq
last_reviewed: 2026-12-02
no_screenshot: "This page explains the processes of a container and the network flows between services, which no screen of OpenCRQ shows: the diagram draws them."
---

OpenCRQ runs as one container. Inside it, a process manager starts two Node.js processes: the HTTP process serves the interface and the API, and the worker runs the background jobs and the connectors. Both keep everything in PostgreSQL, and the files people upload in S3 storage. OpenCRQ calls XTM One and the sources each tenant connects. It refuses to start without the settings of XTM One, but keeps running while XTM One is out of reach, with the sign-in down. This page explains what each part does, how the processes talk to each other, which ports they listen on and what leaves the container. With it, you can plan the network of a deployment, watch its health and find which part to look at when something stops. How OpenCRQ fits in the XTM stack, next to XTM One, OpenCTI and OpenAEV, is in [The XTM stack](/deploy/plan/architecture/). Its settings are in [Configure OpenCRQ](/deploy/configure/opencrq/).

## What OpenCRQ is made of

::diagram{id=opencrq-architecture-components}

| Part | What it is | Keeps data |
| --- | --- | --- |
| Process manager | The program the image starts, `node index-pm.mjs`. It starts the processes of a profile, watches them, and serves the health check and the Prometheus endpoint | No |
| HTTP process, `http` | Serves the web interface, the API and the sign-in through XTM One, registers with XTM One, and stores uploaded files | No |
| Worker process, `worker` | Runs the jobs: connector syncs, recomputes after a change, the dependency rules, the daily recompute. It also holds the live stream of each tenant's OpenCTI, sends the usage telemetry to Filigran, and reads the table statistics of the database when they are turned on | No |
| PostgreSQL | Every record of every tenant, and the job queue the two processes share, in the database `opencrq` in xtm-docker | Yes |
| S3 storage (RustFS in xtm-docker) | The files people upload, such as the STIX bundles of the **Threats** page, under a prefix per tenant, in the bucket `opencrq` by default. Optional | Yes |
| XTM One | Another module of the XTM platform, required: OpenCRQ registers with it, gets its edition from it and signs its users in through it | Its own |

The processes keep nothing on disk: the container can be recreated at any time, and you [back up](/deploy/operate/backup/) PostgreSQL and the bucket. OpenCRQ uses no Elasticsearch, RabbitMQ or Redis.

## The process manager and its profiles

The process manager reads `PROCESS_MANAGER__PROFILE` and starts each process of that profile as a separate Node.js process, with its own memory limit, the heap size of the `--max-old-space-size` option:

| Profile | Process | What it runs | Heap |
| --- | --- | --- | --- |
| `split`, the default | `http` | The interface, the API, the sign-in, the registration with XTM One, the uploads | 512 MB |
| | `worker` | The jobs, the connectors, the recomputes, the OpenCTI live streams | 4,096 MB |
| `monolith` | `main` | All of the above in one process | 2,048 MB |

xtm-docker runs the `split` profile and changes no heap. Keep `monolith` for development, as [HTTP and processes](/deploy/configure/opencrq/#http-and-processes) says. The process manager is a third Node.js process, which supervises and does no work of its own: give the container more memory than the two heaps together.

The HTTP process serves the interface from the folder in `FRONT_PATH`, which the image sets to `/app/public`, where it holds the built interface. Leave it: unset, the server looks for `../front/dist`, the folder of a development checkout.

The processes depend on each other. When one exits, or fails to start, the process manager stops the other one and exits with an error. It gives each process 30 seconds to stop cleanly, then kills it. The container stops with it: xtm-docker restarts it, with `restart: always` on the `opencrq` service. A `docker compose stop` sends the same signal, but Docker kills the container after 10 seconds unless the `opencrq` service sets `stop_grace_period: 30s`, which xtm-docker does not.

Each process stops within those 30 seconds. The worker stops claiming jobs and puts the runs it holds back in the queue, without counting an attempt against them, as long as the container gets its 30 seconds. A run whose work is still going when Docker kills the container is not put back: it counts an attempt, and goes to the **Dead-letter queue** if that was its last. A running worker claims them again, or this one once it starts again; a run someone asked to stop is not put back. The worker waits up to 20 seconds for their work to end, then closes its database connections. Before it does, it also waits, up to the same 20 seconds, for the OpenCTI Live Stream of each tenant to write the position it has read, which it resumes from at its next start. Past that, it logs `Shutdown drain timed out, OpenCTI stream work still running`. A run whose work is still going after 15 seconds goes back to the queue all the same, but no worker can claim it for the next 15 seconds. By then the process manager has killed this process, so two workers never run the same job at once. The worker logs `Handler still running at shutdown, job released for after this process has stopped` for such a run. The HTTP process lets the requests in flight finish for 5 seconds, then closes their connections.

Both processes connect to PostgreSQL when they start, and take turns behind a lock in the database. The first one applies the migrations and loads the reference data. The second one finds that work done for this start, and does not load the data again.

Only one release of OpenCRQ writes to the database at a time, among the releases from 0.261202.0 on: two releases writing to one database can corrupt it, even when the newer one changed no schema. Before it migrates, a newer release ends the database connections of the older ones, and logs `Terminated the database connections of older releases`. Once its migrations are done, it records its release in the database. From then on, a process of an older release refuses every connection it opens, and stops. Its process manager stops the other process and logs `A newer release has taken over the database, stopping sibling processes and waiting to be stopped`. It does not exit, so that `restart: always` does not start the older image again. Until you stop the container, its readiness check answers `503`, and its liveness check `200`, so that a liveness probe does not restart it either: see [The health check](#the-health-check). To go back to an older release, restore the backup taken before the upgrade, as [Upgrade](/deploy/upgrade/) says. The details are in [Database](/deploy/configure/opencrq/#database).

### How the two processes work together

The HTTP process and the worker never call each other. They meet in PostgreSQL:

- **Work goes through the job queue.** When someone clicks **Sync now** or uploads a STIX bundle, the HTTP process adds a job to a table. PostgreSQL notifies the worker, which claims the job and runs it, up to 4 at a time by default (`JOBS__MAX_CONCURRENT`). A worker that misses a notification checks the queue every 30 seconds anyway (`JOBS__POLLING_FALLBACK_MS`, in milliseconds).
- **Changes come back as notifications.** A write to a tenant's data makes PostgreSQL send a notification. The worker reads it to book the recomputes that depend on the changed data. The HTTP process reads it to tell the open browsers of that tenant to refresh what they show: it groups the changes people make within 100 milliseconds into one refresh (`EVENTS__DOORBELL_WINDOW_MS`), and the changes jobs write within 30 seconds (`EVENTS__JOB_DOORBELL_WINDOW_MS`), so that a long import does not refresh every open page for the whole of its run. Each time the worker starts listening to the notifications, at its start or after it lost them, it may have missed changes: it books every recompute of every tenant. A second catch-up waits until 10 minutes have passed since the previous one (`RECOMPUTE__RECONNECT_MIN_INTERVAL_MS`).
- **The worker reports it is alive.** It writes a heartbeat in the database every 10 seconds (`JOBS__HEARTBEAT_INTERVAL_MS`), whether it has work or not. When no worker has written one for 30 seconds (`JOBS__HEARTBEAT_STALE_AFTER_MS`, which OpenCRQ refuses at start unless it is longer than the interval), the **Integrations** page of every tenant shows **No worker is answering. Queued runs will not advance.**

Only three things go through the process manager: each process's health, the edition XTM One grants (the HTTP process learns it and the process manager passes it to the worker), and the metrics of each process for the Prometheus endpoint.

What the worker runs, and when, is listed in [Background processes](/reference/opencrq/processes/).

### Give one process its own settings

Every process reads the settings of the whole container, then the ones set for it alone, which win: the variables of the table below, with `PROCESS_MANAGER__<profile>__<process>__` in front, the profile and the process in upper case, such as `PROCESS_MANAGER__SPLIT__WORKER__POSTGRES__POOL_MAX`. OpenCRQ ignores any other variable under that prefix, and refuses to start with a `TELEMETRY__USAGE__` one: the usage telemetry is set for the whole container. Use them when one process needs what the other does not, such as a larger pool of database connections for the worker, or its own PostgreSQL account.

| Variable | What it sets for that process |
| --- | --- |
| `PROCESS_MANAGER__<profile>__<process>__SCRIPT` | The file the process runs: `index-http.mjs` and `index-worker.mjs` in `split`, `index.mjs` in `monolith`. The image sets it: leave it |
| `PROCESS_MANAGER__<profile>__<process>__MEMORY` | Its heap, in MB: 512 for `http`, 4,096 for `worker`, 2,048 for `main` |
| `PROCESS_MANAGER__<profile>__<process>__POSTGRES__HOST` | The PostgreSQL host it connects to |
| `PROCESS_MANAGER__<profile>__<process>__POSTGRES__PORT` | The port of that host |
| `PROCESS_MANAGER__<profile>__<process>__POSTGRES__DATABASE` | The database |
| `PROCESS_MANAGER__<profile>__<process>__POSTGRES__USER` | The PostgreSQL user it signs in as |
| `PROCESS_MANAGER__<profile>__<process>__POSTGRES__PASSWORD` | That user's password. Pass it through a secret store |
| `PROCESS_MANAGER__<profile>__<process>__POSTGRES__POOL_MAX` | The most connections its pool opens, 10 at least, 20 by default |
| `PROCESS_MANAGER__<profile>__<process>__HTTP_SERVER__HOST` | The interface it listens on |
| `PROCESS_MANAGER__<profile>__<process>__HTTP_SERVER__PORT` | The port it listens on |
| `PROCESS_MANAGER__<profile>__<process>__HTTP_SERVER__PUBLIC_PORT` | The port the host publishes, written in its startup log only |
| `PROCESS_MANAGER__<profile>__<process>__HTTP_SERVER__HTTPS_CERT__KEY` | The private key it serves HTTPS with, as PEM content or the path of a PEM file |
| `PROCESS_MANAGER__<profile>__<process>__HTTP_SERVER__HTTPS_CERT__CRT` | The certificate that goes with that key, set together with it |
| `PROCESS_MANAGER__<profile>__<process>__HTTP_SERVER__MAX_RESPONSE_ITEMS` | The most items one API call returns, 20,000 by default |
| `PROCESS_MANAGER__<profile>__<process>__FRONT_PATH` | The folder of the built interface it serves |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__ENABLED` | Whether it runs jobs. Required as soon as one of its `JOBS__` keys is set |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__MAX_CONCURRENT` | How many jobs it runs at once, 4 by default |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__POLLING_FALLBACK_MS` | How often it checks the queue without a notification |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__HEARTBEAT_INTERVAL_MS` | How often it writes its heartbeat |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__HEARTBEAT_STALE_AFTER_MS` | How old a heartbeat may be before it reads as no worker |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__LOG_RETENTION_RUNS` | How many runs of a kind keep their log lines |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__LOG_RETENTION_LINES` | How many lines of the OpenCTI stream it keeps |
| `PROCESS_MANAGER__<profile>__<process>__JOBS__RUN_RETENTION_DAYS` | How many days a finished run is kept |

The `JOBS__` keys of a process replace the whole `jobs` block for it: a key it leaves out takes its default, not the value of the variable without the prefix. Set them all under the prefix, as the worker's `PROCESS_MANAGER__SPLIT__WORKER__JOBS__ENABLED=true` with `PROCESS_MANAGER__SPLIT__WORKER__JOBS__MAX_CONCURRENT=8`.

## The health check

The process manager answers the health check on port 8444 (`HEALTHCHECK_HTTP_SERVER__PORT`), apart from the API. Each process sends it a heartbeat every 5 seconds with its state: `FORKING`, `BOOTING`, `STARTING`, `RUNNING`, `STOPPING`, `STOPPED`, `EXITED` or `ERROR`.

It answers two checks, whatever the method:

| Path | Answers `200` when | Body |
| --- | --- | --- |
| `/health/ready`, the readiness check, and every other path, `/health` included | Every process is `RUNNING` and has sent a heartbeat in the last 60 seconds (`PROCESS_MANAGER__HEARTBEAT_TIMEOUT`, in milliseconds) | `{"healthy":true,...}` |
| `/health/live`, the liveness check | The same, or the process manager waits to be stopped after a newer release took over the database | `{"live":true,"waitingToBeStopped":false,...}` |

Otherwise each answers `503`, with `"healthy":false` or `"live":false`: both do while the processes start. Either way, `childrenHealthStates` lists each process with its state and its last heartbeat.

It reports the processes, not the services behind them. A process that cannot reach PostgreSQL at start tries 30 times, a second apart, then exits: the process manager stops the container. XTM One out of reach leaves OpenCRQ healthy: users see a message instead, as [XTM One](/deploy/configure/opencrq/#xtm-one) describes.

xtm-docker calls `http://localhost:8444/health`, the readiness check, every 10 seconds, and allows 120 seconds for the first start. On Kubernetes, point the readiness probe at `/health/ready` and the liveness probe at `/health/live`, with a delay longer than the first start. A liveness probe on `/health` would restart a process manager that waits to be stopped, and its older image then stops at start. The probes are in [Probe the health of OpenCRQ](/deploy/configure/opencrq/#probe-the-health-of-opencrq).

## The ports it listens on

| Port | Served by | What for | Exposure |
| --- | --- | --- | --- |
| 3002 (`HTTP_SERVER__PORT`) | The HTTP process | The interface, the API, the sign-in through XTM One, and the calls XTM One makes to OpenCRQ | Published by xtm-docker on port 8082 of the host, behind your reverse proxy |
| 8444 (`HEALTHCHECK_HTTP_SERVER__PORT`) | The process manager | The health check: readiness on `/health/ready` and every other path, liveness on `/health/live` | Inside the stack; not published by xtm-docker |
| 14269 | The process manager | The Prometheus endpoint, `/metrics`, only when it is turned on. Its port is a setting of [Observability metrics](/deploy/operate/metrics/) | Never public: the endpoint asks for no credentials |

Port 3002 serves plain HTTP until both `HTTP_SERVER__HTTPS_CERT__KEY` and `HTTP_SERVER__HTTPS_CERT__CRT` are set, as [HTTP and processes](/deploy/configure/opencrq/#http-and-processes) describes. It then serves HTTPS, and answers a plain HTTP request with a `308` to the same address over `https://`. The health check on port 8444 stays plain HTTP. xtm-docker sets neither key: your reverse proxy ends TLS in front of OpenCRQ.

Over plain HTTP, the interface opens at `localhost` or a loopback address only. At any other address, its page stays blank, and the HTTP process logs `OpenCRQ was opened at http://…: it must be served over HTTPS`, at most once per address every 5 minutes. It counts a request without `X-Forwarded-Proto: https` as plain HTTP: a proxy that ends TLS in front of OpenCRQ must send that header.

The HTTP process marks the answers of the API, under `/trpc` and `/api/`, with `Cache-Control: no-store`, so that neither a browser nor a caching proxy keeps a copy of the data people read. A route that sets its own `Cache-Control` keeps it: the base map files under `/api/maps/` stay in the browser's cache for a day. Leave that header as it is in your reverse proxy.

Every port, address and token of the stack is in [Network and ports](/deploy/plan/network/).

## What OpenCRQ calls

The worker makes every connector sync. The HTTP process also calls OpenCTI and OpenAEV while people work: to learn what each person may read in OpenCTI, to look up an object in the **Across the XTM Platform** panel, and to read the public URL each module gives itself, which links and the product switcher open. Both processes run in one container, so a firewall rule for a connector applies to the whole container.

| Destination | Host | From | When |
| --- | --- | --- | --- |
| XTM One | `XTM_ONE__URL`, such as `http://xtm-one:4000` | HTTP process | Always: it registers at start and every 5 minutes, signs users in, and relays the questions of Ask Ariane, and passes on to XTM One the stop of an answer a person ends. It also asks XTM One for a token to read OpenCTI and OpenAEV as the person at work |
| The default threat set of OpenCRQ | `raw.githubusercontent.com`, the file `default-threats-v1.json` of OpenCRQ's dataset repository | Worker | For every tenant that switched **OpenCRQ Default Threats** on (a new tenant starts with it off): as soon as the worker finds one that has not loaded it, then every day at 06:00 UTC. A first load that fails is tried again an hour later. `CONNECTORS__DEFAULT_THREATS__DATASET_URL` points it to a mirror, or, empty, turns it off |
| CISA KEV | `www.cisa.gov` | Worker | Once a tenant administrator binds a service account to it in **Integrations**, then every day at 06:00 UTC, and about a minute after new CVEs enter the tenant |
| FIRST EPSS | `api.first.org` | Worker | The same |
| NIST NVD | `services.nvd.nist.gov`, and `cveawg.mitre.org` for the vendor's remediation of each CVE | Worker | The same, with or without an API key |
| Microsoft Defender | `login.microsoftonline.com` and `graph.microsoft.com` | Worker | For a tenant whose credentials are set, once a service account is bound; every 6 hours |
| Drata | `public-api.drata.com` by default, or the URL set for the tenant | Worker | The same; every day at 06:00 UTC |
| OpenAEV | The URL set for the tenant, such as `http://openaev:8080` | Worker, and the HTTP process | For a tenant whose URL and token are set, with a service account bound, which OpenCRQ binds itself at start when nobody did; every hour. The HTTP process calls it while people work |
| OpenCTI | The URL set for the tenant, such as `http://opencti:8080` | Worker, and the HTTP process | The same, but not on a schedule: the worker keeps a Live Stream open and reads it as server-sent events. The HTTP process calls it while people work |
| Filigran | `telemetry.ocrq.filigran.io` | Worker, or the `main` process of the `monolith` profile | The anonymous usage telemetry, on by default, every 6 hours. The HTTP process only counts. Whatever the number of workers, a lease in the database keeps it to one export per installation. See [Check or stop the usage telemetry sent to Filigran](/opencrq/administer/telemetry/) |

The CVE sources, the default threat set and Filigran's collector are on the internet; the other destinations are where you run them. At each start, the worker also queues the job `opencti-deployment-stream` for each tenant whose OpenCTI the deployment sets. The job creates the Live Stream `OpenCRQ threat feed` in that OpenCTI, or puts its filter back, and connects the tenant to it. While a tenant stays unconnected, the worker queues the job again every 5 minutes: an OpenCTI that starts after OpenCRQ is connected without a restart. See [Link OpenCRQ to OpenCTI and OpenAEV](/deploy/configure/connect-modules/#link-opencrq-to-opencti-and-openaev). A tenant administrator can change each schedule: the [connectors reference](/reference/opencrq/connectors/) says what each connector brings. The credentials of each tenant are in [Connectors of each tenant](/deploy/configure/opencrq/#connectors-of-each-tenant).

## Observability

OpenCRQ sends nothing to your monitoring by default, and xtm-docker turns nothing on. Each transport has its own switch, and none depends on another:

- **OpenTelemetry (OTLP).** Every process, the process manager included, pushes its own traces, metrics and logs to your collector over gRPC. Each signal carries the name of its process in `process.name`: `pm`, `http` or `worker`.
- **Prometheus.** The process manager serves `/metrics` on port 14269. On each scrape, it asks every process for its metrics and merges them into one document, with the process manager's own metrics on the processes it watches. A collector is not needed for this path.
- **Pyroscope.** Every process sends its CPU and memory profiles to your Pyroscope server, tagged with its process name.

The size, rows, updates and vacuums of each table of the database, and the size of the database, come from the worker alone, since they are the same from every process. The worker reads them only when `TELEMETRY__OBSERVABILITY__TABLE_STATISTICS__ENABLED` is `true`, every 5 minutes by default (`TELEMETRY__OBSERVABILITY__TABLE_STATISTICS__INTERVAL_MS`), and each scrape or push sends its last reading. OpenCRQ does not start with them on while neither Prometheus nor the OTLP metrics are.

The settings, the metrics and the alerts worth setting are in [Observability metrics](/deploy/operate/metrics/). The usage telemetry OpenCRQ sends to Filigran is separate, and on by default: see [Check or stop the usage telemetry sent to Filigran](/opencrq/administer/telemetry/).

:::example[Open the firewall for Grand Meridian's OpenCRQ]
Example CERT runs the XTM stack for its member hotel chains, with OpenCRQ at `https://opencrq.example.com` for Grand Meridian Hotels. Its platform engineer checks the processes after the first start:

```bash
docker compose exec opencrq wget -qO- http://localhost:8444/health
```

```json
{"healthy":true,"childrenHealthStates":[{"processName":"http","status":"RUNNING","lastHeartbeat":"2026-01-14T09:30:05.112Z"},{"processName":"worker","status":"RUNNING","lastHeartbeat":"2026-01-14T09:30:04.987Z"}]}
```

The CERT's egress firewall lets the `opencrq` container reach `raw.githubusercontent.com` for the default threat set. Grand Meridian's tenant administrator turns on the CVE sources, so the engineer also allows `www.cisa.gov`, `api.first.org`, `services.nvd.nist.gov` and `cveawg.mitre.org`. OpenCTI and OpenAEV run in the same stack and need no rule. Grand Meridian does not use Microsoft Defender or Drata: their hosts stay closed. The CERT turns the usage telemetry off, so `telemetry.ocrq.filigran.io` stays closed too. From the next morning, the three CVE sources run every day at 06:00 UTC, and the default threats are checked for a new file at the same time.
:::

## Find which part to look at

| What you see | Likely cause | What to do |
| --- | --- | --- |
| The container restarts again and again | A process exits at start: PostgreSQL out of reach, a setting refused, the S3 bucket missing | Read `docker compose logs opencrq`: the first error names the process and the cause |
| The health check answers `503` while the container runs | A process is still starting, or stopped sending heartbeats | Read `childrenHealthStates`: the process that is not `RUNNING`, or whose heartbeat is old |
| **No worker is answering. Queued runs will not advance.** | The worker is not running, or cannot write to the database | Check the `worker` line of the health check, then the logs |
| A connector's runs fail at once | Its host is blocked, or its credentials are refused | The run's log in **Integrations**, and the outbound rules of the table above |
| The error `OpenCTI stream unreachable, reconnecting` in the worker's logs | The worker's reconnections to a tenant's Live Stream have kept failing for 10 minutes, with no event read in between; before that, each failed attempt is a warning | Check that OpenCTI runs and that the container reaches its URL |
| Nobody can sign in, but the health check says healthy | XTM One does not answer the HTTP process | [When the sign-in does not work](/deploy/configure/opencrq/#sign-in-to-opencrq) |
| The page stays blank, and the HTTP process logs `OpenCRQ was opened at http://…: it must be served over HTTPS` | OpenCRQ was opened over plain HTTP, at an address other than `localhost` | Open it over HTTPS. A proxy that ends TLS in front of it must send `X-Forwarded-Proto: https` |
| The readiness check answers `503` while `/health/live` answers `"waitingToBeStopped":true`, and the logs say `A newer release has taken over the database, stopping sibling processes and waiting to be stopped` | An older image runs on a database that a newer release took over | Run the newer image, or restore the backup taken before the upgrade to go back |

## What's next

- [The XTM stack](/deploy/plan/architecture/): OpenCRQ next to XTM One, OpenCTI and OpenAEV, and the services they share.
- [Configure OpenCRQ](/deploy/configure/opencrq/): the settings of the database, the file storage, XTM One, the connectors and the processes.
- [Network and ports](/deploy/plan/network/): every port and every outbound connection of the stack.
- [Observability metrics](/deploy/operate/metrics/): turn on the Prometheus endpoint, OTLP and Pyroscope.
- [Background processes](/reference/opencrq/processes/): every job the worker runs, and when.
- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/): what those jobs compute.
