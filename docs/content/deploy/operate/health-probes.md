---
title: Check that the platforms are healthy
description: The health endpoints of XTM One, OpenCTI, OpenAEV and OpenCRQ, what each answer means, and how to use them in Docker Compose, Kubernetes or a load balancer.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/advanced/liveness-probe/
---

Each platform of the XTM stack has an HTTP endpoint that says whether it can serve requests. This page lists them, says what each answer means and how to call them, so that Docker Compose, Kubernetes or a load balancer restarts a platform or stops sending it traffic at the right time.

::diagram{id=deploy-operate-health-probes}

## The endpoints

| Platform | Endpoint | Key | Answers `200` when |
| --- | --- | --- | --- |
| XTM One | `/api/health`, on its port (`4000` in the container, `XTM_ONE_PORT` on the host), and `/api/health/ready` for readiness | None | `/api/health`: the server listens, even while XTM One still starts. `/api/health/ready`: the start is complete and PostgreSQL, Redis and the S3 bucket answer |
| OpenCTI | `/health?health_access_key=<key>`, on its port (`8080` in the container, `OPENCTI_PORT` on the host) | `APP__HEALTH_ACCESS_KEY`, from `OPENCTI_HEALTHCHECK_ACCESS_KEY` in `.env` | Elasticsearch, S3 storage, RabbitMQ and Redis all answer |
| OpenAEV | `/api/health?health_access_key=<key>`, on its port (`8080` in the container, `8081` on the host) | `OPENAEV_HEALTHCHECK_KEY` in `.env` | PostgreSQL, RabbitMQ and S3 storage answer |
| OpenCRQ | `/health/ready`, `/health` or any other path for readiness, and `/health/live` for liveness, all on the health check port (`HEALTHCHECK_HTTP_SERVER__PORT`, `8444` in xtm-docker, not published on the host) | None | Every process of the platform runs and reported within `PROCESS_MANAGER__HEARTBEAT_TIMEOUT`; otherwise `503`. Once a newer OpenCRQ release has taken the database over, the platform waits to be stopped: `/health/live` then stays `200` while every other path answers `503` |

The healthchecks of `docker-compose.yml` call these same endpoints, and `docker compose ps` shows their result. The workers, connectors, collectors and injectors of a platform wait for it to be healthy before they start, and XTM Composer waits for OpenCTI and OpenAEV.

## Check the platforms by hand

From the `xtm-docker` folder:

```bash
set -a; . ./.env; set +a
curl -fsS "http://localhost:$XTM_ONE_PORT/api/health" && echo
curl -fsS "http://localhost:$OPENCTI_PORT/health?health_access_key=$OPENCTI_HEALTHCHECK_ACCESS_KEY" && echo
curl -fsS "http://localhost:8081/api/health?health_access_key=$OPENAEV_HEALTHCHECK_KEY" && echo
```

The host port of OpenAEV is written in `modules/openaev.yml`, which `docker-compose.yml` includes (`8081:8080`), not taken from `OPENAEV_PORT`: `OPENAEV_PORT` only builds its public URL. If you change one, change the other.

:::verify
OpenCTI and OpenAEV answer `{"status":"success"}`. A platform you did not start fails to connect.
:::

## What the answers mean

::::tabs
:::tab[OpenCTI]
| Answer | Meaning |
| --- | --- |
| `200` `{"status":"success"}` | The platform and its four dependencies are up |
| `503` with an `error` | A dependency failed its last check. While OpenCTI starts, `/health` does not answer at all |
| `401` `{"status":"unauthorized"}` | The key is wrong, or the platform has no key: an empty key and the default `ChangeMe` refuse every call |

Set the key to `public` to answer without a key. Use it only on a network you trust.

:::only{opencti=">=7.261030"}
The platform checks its dependencies in the background, every `app:health_monitoring:dependency_check_interval` milliseconds (default `30000`), and the endpoint returns the last result: a call never contacts a dependency. OpenCTI opens its API only once this first check is done, so the endpoint does not answer before. A `503` with `Health monitoring not initialized yet` means that the health monitor could not start (the logs say `Platform health monitoring startup failed`) or has stopped.

Add `&details=true` to get the state of each dependency and the usage figures (`es_used_size`, `s3_used_size`, `queue_consumers`). The details are never given when the key is `public`.
:::

:::only{opencti=">=7.261204"}
OpenCTI logs the outage of a dependency as one event rather than at every check. The first failed check logs the error `[HEALTH] Dependency check failed`. While the dependency stays down, the warning `[HEALTH] Dependency still unreachable` comes back every 5 minutes, with `outageDurationMs`, the time since the outage started, and `failedChecks`. When it answers again, OpenCTI logs `[HEALTH] Dependency reachable again` with the same two figures. The failed checks in between are logged at the `debug` level only.
:::

:::only{opencti="<7.261030"}
Each call checks the four dependencies, with a timeout of 15 seconds each.
:::
:::
:::tab[OpenAEV]
| Answer | Meaning |
| --- | --- |
| `200` `{"status":"success"}` | PostgreSQL, RabbitMQ and S3 storage are up |
| `503` | One of them is down, has not been checked yet since the start, or has not been checked for three intervals |
| `401` | The key is wrong or empty |
| `400` | The `health_access_key` parameter is missing |
| `429` | The client address sent too many requests without a session or token: wait the seconds of the `Retry-After` header |

The key of the health endpoint is not a session: OpenAEV counts each call against its limit of requests without a session or token, 10 a second per client address by default (`openaev.ratelimit.default-rps`). The healthcheck of xtm-docker calls it every 10 seconds, far below. A load balancer or a monitoring tool that reaches OpenAEV through the same address as the users' sign-ins shares their allowance: see [Rate limiting in OpenAEV](/deploy/operate/harden/#rate-limiting-in-openaev).

OpenAEV checks its dependencies in the background, every `openaev.healthcheck.connectivity-probe-interval` (default `PT10S`, ten seconds), and the endpoint returns the last result. Elasticsearch is checked too, but its failure does not turn the answer into `503`: OpenAEV can still serve requests without it. Add `&details=true` to also get the storage used in PostgreSQL, Elasticsearch and S3.

When its start fails, OpenAEV exits with status `1` instead of staying up without its web server. Its container stops, and the `restart: always` policy of xtm-docker, or the restart policy of your pod, starts it again. Its logs give the cause: see [The stack does not start](/deploy/operate/troubleshoot/#the-stack-does-not-start).

:::warning[Change the default key]
The default key of OpenAEV is `ChangeMe`, and OpenAEV accepts it. The `.env.sample` of xtm-docker sets `OPENAEV_HEALTHCHECK_KEY` to it too, so a `.env` copied from it by hand keeps it, while `init-env.sh` draws a random key. Set your own value. With `OPENAEV_HEALTHCHECK_KEY` empty in `.env`, OpenAEV refuses every call with `401`, and its container never turns healthy.
:::
:::
:::tab[XTM One]
XTM One answers on `/api/health` without a key. The healthcheck of xtm-docker marks it unhealthy when the endpoint does not answer or answers with an HTTP error.

`GET /api/v1/platform/config` is not a health endpoint. Without a valid session or API key, it answers only what the sign-in page needs: the branding, the language, the license gate, the edition and the feature switches. Its other fields stay in the answer, empty or at their default: `platform_version` is empty, and `integration_status` shows OpenCTI and OpenAEV as `not_registered`, with `linked` at `false`. A monitor that reads the version or the connection status there sends a personal API key, `Authorization: Bearer fcp-...`. A key with the **Platform API** surface only, **Read-only**, is enough: see [Create an API key](/xtm-one/use/profile/#create-an-api-key). A refused key reads as no key. To check that XTM One is up, use `/api/health` or `/api/health/ready`, which need none.
:::
:::tab[OpenCRQ]
OpenCRQ answers any method on its health check port, `HEALTHCHECK_HTTP_SERVER__PORT`, without a key: `/health/live` for liveness, and any other path, such as `/health/ready` or `/health`, for readiness. OpenCRQ has no default for this port: a deployment must set it. xtm-docker sets `8444` and probes `http://localhost:8444/health`, the readiness.

| Path | Answer | Meaning |
| --- | --- | --- |
| Readiness | `200` `{"healthy":true,"childrenHealthStates":[…]}` | Every process is `RUNNING` and reported within `PROCESS_MANAGER__HEARTBEAT_TIMEOUT` |
| Readiness | `503`, the same body with `"healthy":false` | A process is starting, stopped or silent, or the platform waits to be stopped |
| `/health/live` | `200` `{"live":true,"waitingToBeStopped":false,"childrenHealthStates":[…]}` | Every process is `RUNNING` and reported within `PROCESS_MANAGER__HEARTBEAT_TIMEOUT` |
| `/health/live` | `200` with `"waitingToBeStopped":true` | A newer OpenCRQ release has taken the database over, and the platform waits to be stopped |
| `/health/live` | `503`, with `"live":false` | A process is starting, stopped or silent, and the platform does not wait to be stopped |

An OpenCRQ platform waits to be stopped once a newer release has taken its database over: its processes stop, and its process manager stays up instead of exiting. A restart would start the older image again, which OpenCRQ refuses at start. Its logs say `A newer release has taken over the database, stopping sibling processes and waiting to be stopped`: see [Database](/deploy/configure/opencrq/#database).

`childrenHealthStates` lists each process with its `processName`, `status` and `lastHeartbeat`. The processes are `http` and `worker`, or `main` when `PROCESS_MANAGER__PROFILE` is `monolith`. Each process reports every 5 seconds, and `PROCESS_MANAGER__HEARTBEAT_TIMEOUT` defaults to `60000` milliseconds.

An OpenCRQ process reports `RUNNING` only once it reached PostgreSQL, applied the database migrations and started its engines. The check answers `503` during the migrations of an upgrade.

Once running, the OpenCRQ check does not test its dependencies: it stays `200` while PostgreSQL, XTM One or OpenCTI do not answer. Unlike the checks of OpenCTI and OpenAEV, it says the processes run, not that the platform can serve.
:::
::::

:::only{opencti=">=7.260811"}
## OpenCTI liveness probe

The `/health` endpoint answers only once OpenCTI has started, which can take a long time when it migrates its data. An orchestrator that uses it to decide whether the process is alive may restart a platform in the middle of a migration. OpenCTI has a second endpoint for that:

| Probe | Endpoint | Port | Answers | Checks |
| --- | --- | --- | --- | --- |
| Liveness | `<base_path>/health/liveness` | `app:liveness_port`, off by default | As soon as the process starts | The process runs |
| Readiness | `<base_path>/health` | `app:port` | Once the platform has started | The dependencies |

The liveness endpoint answers `GET` with `200` and `{"status":"success"}`, without a key. Turn it on with a port number in `APP__LIVENESS_PORT`. `<base_path>` is `app:base_path`, empty by default.
:::

## Use the probes in Kubernetes

:::only{opencti=">=7.260811"}
For OpenCTI, use the liveness endpoint for the liveness probe and `/health` for the readiness probe. With `APP__LIVENESS_PORT=8082` and the platform on port 8080:

```yaml
livenessProbe:
  httpGet:
    path: /health/liveness
    port: 8082
  periodSeconds: 10
readinessProbe:
  httpGet:
    path: /health?health_access_key=<your key>
    port: 8080
  periodSeconds: 10
```
:::

For OpenAEV, use `/api/health?health_access_key=<your key>` on port 8080. For XTM One, point the liveness probe at `/api/health` and the readiness probe at `/api/health/ready`, both on port 4000: `/api/health` answers as soon as the server listens, even while XTM One migrates its database. See [Monitor and troubleshoot XTM One](/deploy/operate/xtm-one/#health-endpoints).

For OpenCRQ, point the readiness probe at `/health/ready` and the liveness probe at `/health/live`, both on the health check port (`8444` in xtm-docker). Probed for liveness, `/health` makes Kubernetes restart the pod while the platform waits to be stopped after a newer release took the database over. OpenCRQ then refuses to start the older image. `/health/live` answers `503` while the platform starts, as readiness does: give the liveness probe a startup probe, or enough initial delay, to cover the wait for PostgreSQL and the database migrations of an upgrade. Otherwise the liveness probe restarts the pod in the middle of them.

::::only{opencti=">=7.261030"}
:::note[Keep-alive behind a load balancer]
OpenCTI keeps idle connections open for `app:keep_alive_timeout` milliseconds (default `65000`), longer than the idle timeout of most load balancers. The liveness server uses the same value, so a probe sent through a load balancer behaves like the rest of the traffic.
:::
::::

## What's next

- [Observability metrics](/deploy/operate/metrics/), to follow the dependencies over time.
- [Scale: workers, platforms and clusters](/deploy/operate/scale/), to run several OpenCTI nodes behind a load balancer.
- [Troubleshoot the XTM stack](/deploy/operate/troubleshoot/), when a platform stays unhealthy.
- [HTTP endpoints](/reference/opencti/http-endpoints/): every endpoint OpenCTI serves besides GraphQL, health and metrics included.
