---
title: Troubleshoot the XTM stack
description: Find the logs of each part of the XTM stack, raise their level, and fix the common startup, ingestion and Elasticsearch errors.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-12-30
migrated_from:
  - opencti:/deployment/advanced/troubleshooting/
---

This page helps you find why a part of the XTM stack fails: where its logs are, how to make them more detailed, and what the common errors mean, from a stack that does not start to data that OpenCTI rejects. For problems with integrations that XTM Composer runs, see [Troubleshoot integrations](/deploy/integrations/troubleshoot/).

::diagram{id=deploy-operate-troubleshoot}

## Find the logs

Every service of xtm-docker writes its logs to the console of its container. From the `xtm-docker` folder:

```bash
docker compose ps
docker compose logs --tail 200 opencti
docker compose logs -f openaev xtm-one
```

`docker compose ps` shows the services that run and their health; `docker compose logs` takes the name of a service, such as `opencti`, `worker`, `openaev`, `xtm-one`, `xtm-one-worker`, `opencrq`, `xtm-composer` or `connector-mitre`. `opencrq-db-init` and `opencrq-bucket-init` prepare the database and the bucket of OpenCRQ before it starts: their logs say why they failed. The platforms, workers and connectors write JSON lines.

## Raise the log level

In production, keep the platforms at `error` or `warn` level; OpenCRQ has no level setting and always logs at `trace`. To investigate, raise the level of one service, then lower it again: debug logs are large. Set the variable in `docker-compose.override.yml`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes, or in `.env` where the table says so, then run `docker compose up -d <service>`.

:::::tabs
::::tab[OpenCTI]
| Part | Variable | Values |
| --- | --- | --- |
| Platform | `APP__APP_LOGS__LOGS_LEVEL` | `error`, `warn`, `info`, `debug`. xtm-docker sets `error` |
| Workers | `WORKER_LOG_LEVEL` | `error`, `warning`, `info` (default), `debug` |
| Connectors | `CONNECTOR_LOG_LEVEL` | `error`, `warning`, `info`, `debug` |

`APP__APP_LOGS__LOGS_CONSOLE=true` writes the platform logs to the console, the default. Workers and connectors write JSON while `OPENCTI_JSON_LOGGING` is `true`, the default for both.

```yaml
services:
  opencti:
    environment:
      - APP__APP_LOGS__LOGS_LEVEL=info
```

:::only{opencti=">=7.261223"}
With the settings of xtm-docker, OpenCTI 7.261223.0 and later logs `[FILE STORAGE] The minio configuration section is deprecated, rename it to s3` at `warn` level at each start, with the `MINIO__*` variables it read: xtm-docker still sets the former names of the S3 settings, which keep working. The `error` level xtm-docker sets hides the line until you raise the level to `warn`. The image xtm-docker pins, 7.261207.0, doesn't log it. See [S3 object storage](/deploy/configure/shared-services/#s3-object-storage).
:::
::::
::::tab[OpenAEV]
OpenAEV takes the logging settings of Spring Boot. The `application.properties` it ships logs its own code, `io.openaev`, at `error` level, but a few of its parts at `warn` or `info` level, such as the checks of tenant isolation, the SSO return address, the S3 settings and the database migrations. To log its own code at debug level:

```yaml
services:
  openaev:
    environment:
      - LOGGING_LEVEL_IO_OPENAEV=debug
```

With the settings of xtm-docker, OpenAEV 3.261216.0 and later logs `[S3] The minio configuration section is deprecated, rename it to openaev.s3: [minio.endpoint, minio.access-key, minio.access-secret]` at each start: xtm-docker still sets the former names of the S3 settings, which keep working. The image xtm-docker pins, 3.261207.1, doesn't log it yet. See [S3 settings renamed `openaev.s3`](/deploy/upgrade/breaking-changes/#openaev-3-261216-0).
::::
::::tab[XTM One]
`XTM_ONE_LOG_LEVEL` in `.env` sets the level of `xtm-one` and `xtm-one-worker` (default `info`), and `XTM_ONE_LOG_FORMAT` their format (default `json`).
::::
::::tab[OpenCRQ]
OpenCRQ has no log level setting. It always logs at its most detailed level, `trace`; its levels are `error`, `warn` and `trace`. Its image runs with `NODE_ENV=production`, where it writes JSON lines, each with its `level`.
::::
:::::

## Control what OpenCTI logs

Besides the console, the platform writes three log files: `error.log`, errors only, `opencti.log`, every entry at the configured level, and the audit log, `audit.log`, with its own settings under `app:audit_logs`. They rotate daily. In a container, they stay inside it and are lost when it is recreated: collect the console output instead, and turn the files off, with `app:app_logs:logs_files` and `app:audit_logs:logs_files`. The support log, in the `.support` folder, has no setting: the [support package](/deploy/operate/support-package/) collects it.

| Key | Default | What it does |
| --- | --- | --- |
| `app:app_logs:logs_files` | `true` | Writes `error.log` and `opencti.log` |
| `app:audit_logs:logs_files` | `true` | Writes `audit.log` |
| `app:app_logs:logs_directory` | `./logs` | Folder of the files, relative to the folder the platform runs from |
| `app:app_logs:logs_max_files` | `7` | Daily files kept for each log |

Each entry carries metadata, such as the data of an error. OpenCTI cuts it to keep log lines small:

| Key | Default | What it does |
| --- | --- | --- |
| `app:app_logs:control:max_string_size` | `5000` | Longest string, in characters. A longer one is cut and ends with `...` |
| `app:app_logs:control:max_array_size` | `50` | Elements kept from a list |
| `app:app_logs:control:max_depth_size` | `10` | Nesting depth. Deeper objects are dropped |
| `app:app_logs:control:max_depth_keys` | `100` | Keys written for one entry. The next ones are dropped |

Two settings help an investigation, and are off by default because of what they write:

- `app:app_logs:extended_error_message` adds the input data to error logs, and the GraphQL query and its variables to the logs of failed API calls. The logs then hold sensitive data.
- `app:performance_logger` logs every successful API call at `info` level, with its duration, size and memory use. A failed call keeps its own line, at the level of its error. It writes a lot of logs.

For example, to investigate a failing import from the console only:

```yaml
services:
  opencti:
    environment:
      - APP__APP_LOGS__LOGS_LEVEL=info
      - APP__APP_LOGS__LOGS_FILES=false
      - APP__AUDIT_LOGS__LOGS_FILES=false
      - APP__APP_LOGS__EXTENDED_ERROR_MESSAGE=true
```

Set `APP__APP_LOGS__EXTENDED_ERROR_MESSAGE` back to `false` once you have found the cause. The other log keys are in the [Errors](/reference/opencti/configuration/#errors), [Logging](/reference/opencti/configuration/#logging) and [Audit](/reference/opencti/configuration/#audit) sections of the configuration reference.

:::only{opencti=">=7.261124"}
The platform logs the errors of a GraphQL API call by what they mean. A refused authentication or access writes no line in these logs. An input error of the caller is logged at `info` level, a functional error, such as `LOCK_ERROR` or `MISSING_REFERENCE_ERROR`, at `warn`, and any other error at `error`. A client that leaves a live stream while the platform processes it writes `[STREAM] Client disconnected during processing` at `info` level, not a processing error. With the `error` level xtm-docker sets, the lock timeouts of API calls, such as those of the workers, no longer show in the platform logs: raise the level to `warn` to see them.
:::

::::only{opencti=">=7.261127"}
## Find the error behind a request

When a user or a script reports an error of OpenCTI, its request id leads you to the full error in the platform logs. OpenCTI answers every HTTP request with an `X-Request-ID` header, and writes the same id, as `request_id`, in the log line of the error:

- An error of the GraphQL API carries the id in its `extensions`, as `request_id`.
- An error of the other endpoints, such as a file download or a CSV feed, carries it in its body, as `request_id`. The TAXII endpoints name it `error_id`.

The GraphQL subscriptions, over a WebSocket, do not use the header: OpenCTI gives their errors an id of its own.

A request that brings its own `X-Request-ID`, such as one your reverse proxy sets, keeps it when it holds 1 to 128 letters, digits, dots, underscores or hyphens; any other value is replaced by a random UUID: see [Follow a request from the proxy to OpenCTI](/deploy/install/reverse-proxy/#follow-a-request-from-the-proxy-to-opencti).

Outside the GraphQL API, a platform failure answers only `An unexpected error occurred`: its cause can name hosts, indices or paths, so it stays in the log. The errors written for the caller, such as a refused access, an invalid input or an element not found, keep their message.

The GraphQL API returns the message of every error by default. `app:graphql:show_error_details` (`APP__GRAPHQL__SHOW_ERROR_DETAILS`, default `true`) set to `false` answers its platform failures the same way: `An unexpected error occurred`, with the error code and the request id only. The errors of the caller keep their message, without the cause of the error. Users and scripts then get that generic message: ask them for the request id.

:::example[Find the error an analyst reports]
An analyst of Example CERT reports that the GraphQL API answered `An unexpected error occurred`, with the `request_id` `4f1c2a9e-7b3d-4e8a-9c61-0d5f2b8e3a17`. The platform hides the details of its failures from the API:

```yaml
services:
  opencti:
    environment:
      - APP__GRAPHQL__SHOW_ERROR_DETAILS=false
```

From the `xtm-docker` folder, find the error with its id:

```bash
docker compose logs opencti | grep '4f1c2a9e-7b3d-4e8a-9c61-0d5f2b8e3a17'
```

The JSON line holds the message of the error, its `cause`, and the `operation` and `user_id` of the call.
:::
::::

## The stack does not start

| Symptom | Cause and fix |
| --- | --- |
| Elasticsearch stops or restarts in a loop | Its logs say why. On Linux, it often needs more virtual memory areas: run `sudo sysctl -w vm.max_map_count=1048576` on the host, and add `vm.max_map_count=1048576` to `/etc/sysctl.conf` to keep it after a reboot |
| OpenCTI stops at start with `You need to configure the environment vars`, `Email must be a valid email address` or `Token must be a valid UUID` | The bootstrap admin of `.env` is incomplete or invalid. `XTM_ADMIN_EMAIL` must be an email address and `OPENCTI_ADMIN_TOKEN` a UUID, such as the output of `uuidgen`. Neither the password nor the token may be empty or `ChangeMe`. See [Sign in the first time and keep an emergency account](/deploy/configure/first-access/#the-bootstrap-admins) |
| A platform stays `starting` or `unhealthy` | One of its dependencies is not healthy: check `docker compose ps`, then the logs of the platform and of the dependency. Check that every variable of `.env` has a value |
| OpenAEV stops at start with `FATAL: password authentication failed for user` | The PostgreSQL credentials do not match. OpenAEV connects as `OPENAEV_POSTGRES_USER`, whose password `openaev-db-init` sets again from `.env` at each start: check that the job ran (`docker compose ps -a openaev-db-init`). The superuser is another case: PostgreSQL takes `POSTGRES_USER` and `POSTGRES_PASSWORD` only when it creates its data volume, `pgdata`, and changing them in `.env` afterwards does not change the existing user, so the `*-db-init` jobs fail. Set them back to the values the volume was created with, or change the password inside PostgreSQL with `ALTER USER`. On a manual installation, `spring.datasource.username` and `spring.datasource.password` must be those of the PostgreSQL user |
| `xtm-one-db-init` fails | Its logs say why: `XTM_ONE_POSTGRES_USER` and `XTM_ONE_POSTGRES_PASSWORD` must be set, and `XTM_ONE_POSTGRES_USER` must differ from `POSTGRES_USER` |
| `openaev-db-init` fails, and OpenAEV does not start | Its logs say why: `OPENAEV_POSTGRES_PASSWORD` must be set, and `OPENAEV_POSTGRES_USER` must differ from `POSTGRES_USER`, `XTM_ONE_POSTGRES_USER` and `OPENCRQ_POSTGRES_USER`. A stack of generation 0 gets both from `upgrade/gen-0-to-1.sh`: see [Upgrade a stack of generation 0](/deploy/upgrade/#upgrade-a-stack-of-generation-0) |
| OpenCRQ stops at start with `XTM One is required: set XTM_ONE__URL, XTM_ONE__TOKEN and XTM_ONE__PLATFORM_URL`, or `XTM One is required: set` followed by one of these variables | OpenCRQ does not start without its connection to XTM One: the three variables are missing, or the one the message names is missing or empty. xtm-docker sets the three on the `opencrq` service, and fills `XTM_ONE__TOKEN` from `PLATFORM_REGISTRATION_TOKEN`: give it a value in `.env`, as [Register the platforms with XTM One](/deploy/configure/connect-modules/#register-the-platforms-with-xtm-one) describes. See [Configure OpenCRQ](/deploy/configure/opencrq/) for the other settings |
| OpenCRQ stops at start with `XTM_ONE__TOKEN was read as a number: all-digit and true/false values are converted, use a value with other characters`, or `was read as a boolean` | The registration token holds only digits, or is `true` or `false`: OpenCRQ reads such a value as a number or a boolean, and refuses it. Set `PLATFORM_REGISTRATION_TOKEN` to a value with other characters, such as the output of `openssl rand -hex 32`, the same on XTM One and every module |
| OpenCRQ stops at start with `Invalid UUID` on the path `app.admin.token` | `APP__ADMIN__TOKEN` is set but is not a UUID version 4. xtm-docker sets it from `OPENCRQ_ADMIN_TOKEN` of `.env`, and the `ChangeMe` of `.env.sample` is not a UUID: replace it with one, such as the output of `uuidgen`, or let `init-env.sh` draw it. See [Sign in the first time and keep an emergency account](/deploy/configure/first-access/#opencrq) |
| OpenAEV runs, but the built-in injectors and executors of its catalog, or the local secrets provider, show no logo | The S3 storage did not answer when OpenAEV started. From 3.261221.0, OpenAEV starts anyway, and logs `Failed to ensure catalog logo for` or `Failed to upload the local secrets provider icon for tenant` at `warn` level, which the `error` level of `io.openaev` hides. Check the storage with `docker compose ps rustfs` and its logs, then run `docker compose restart openaev`: OpenAEV uploads the missing logos at each start. Before 3.261221.0, an unreachable storage stopped the start |
| The platforms run but do not see each other | Check the tokens. `PLATFORM_REGISTRATION_TOKEN` must be the same for XTM One, OpenCTI, OpenAEV and OpenCRQ, also when they run in separate deployments |

:::only{opencti=">=7.261223"}
A connector built on pycti 7.261223.0 or later stops at start with a `ValueError` when a setting it requires has no default and is set neither in its environment nor in its `config.yml`. The message names the variable: `The configuration`, the name of the variable, then `is required`. With an earlier pycti, the connector started without a value for that setting. Set the variable on the service of the connector, then run `docker compose up -d` with the name of that service. See [Build an OpenCTI connector](/develop/build/connector/).
:::

## OpenCTI ingestion errors

OpenCTI reports the errors of the bundles it could not write in the works of each connector, with an error code.

### Technical errors

| Error | Meaning and fix |
| --- | --- |
| `MISSING_REFERENCE_ERROR`, `Element(s) not found` | An object refers to another one that does not exist, such as a relationship whose target is missing. It is raised after several retries, in case the missing object arrives in the meantime. It usually comes from a connector that produces inconsistent STIX 2.1 bundles |
| `Cant upsert inferred entity. Too many entities resolved` | An inference rule produced an entity that matches several existing entities, such as two entities that share a name or an alias, and OpenCTI does not choose which one to update. Data from connectors does not raise it: OpenCTI updates one of the matching entities. It merges them for observables with hashes, such as files, unless two of them hold different values for the same hash algorithm: OpenCTI then refuses the data with `Hashes collision`. For another entity, it merges two of them when one has the identifier OpenCTI computes for the data and the STIX ID of the data points to another, and all of them when the data asks for it (`update: true`) and none has that identifier. Merge the duplicates in the platform |
| `LOCK_ERROR`, `Execution timeout, too many concurrent call on the same entities` | Several workers changed the same entities at the same time and waited too long for each other. It depends on the throughput of Elasticsearch, the number of workers, the dependencies between the data and the merges. Lower the number of workers, then find the balance between workers, connectors and Elasticsearch sizing. See [Scale](/deploy/operate/scale/) |

### Data errors

| Code | Meaning and fix |
| --- | --- |
| `INCORRECT_INDICATOR_FORMAT` | The pattern of an Indicator is not valid, such as a malformed YARA rule. Fix it at the source |
| `INCORRECT_OBSERVABLE_FORMAT` | The value of an observable is not valid for its type, such as an IPv4 address that is not one |
| `INDICATOR_PATTERN_EXCLUDED` | The pattern of an Indicator contains a value of one of your exclusion lists, so the Indicator is rejected on purpose, and the relationships that point to it fail with `MISSING_REFERENCE_ERROR`; the rest of the bundle is imported. The error gives the value and the list. If the value should not be excluded, edit the list in :menu[Settings > Customization > Exclusion lists] |

:::only{opencti=">=7.261207"}
An `INCORRECT_INDICATOR_FORMAT` error gives the cause in the `reason` of its data: the class and message of the error the pattern's validator raised, cut at 1,000 characters. The error of the connector's work shows it, so you know what to change in the pattern. OpenCTI checks the patterns of type STIX, YARA, Sigma, Snort, Suricata and EQL, and accepts the other types without checking them.
:::

::::only{opencti=">=7.261229"}
## A large message stays in its RabbitMQ queue

The OpenCTI workers of 7.261229 and later read bundles of up to 512 MiB from the queues the connectors push to. The connectors built on pycti 7.261229 and later read job messages of the same size from their own queue, such as an enrichment of a large report. RabbitMQ applies its own limit to each message it receives: xtm-docker sets `max_message_size = 536870912`, 512 MiB, in `infra/rabbitmq.conf`. Give a broker of your own the same value: see [RabbitMQ](/deploy/configure/shared-services/#rabbitmq).

The workers and connectors of 7.261223.0 and 7.261224.0 drop their connection to RabbitMQ on a message over 64 MiB, and never process it. RabbitMQ puts the message back in its queue, and they get it again at their next connection:

- A worker logs `Unhandled exception` at `error` level, then `Thread for queue terminated` with the `queue`. Within a minute, it logs `Thread for queue not alive, creating a new one...` and reads the queue again.
- A connector logs the error of its connection at `error` level, and connects again 10 seconds later, with `ListenQueue connecting to RabbitMQ.`

Upgrade the workers with the platform, and deploy the connector images of 7.261229 or later. The messages that wait in the queues are then processed.
::::

::::only{opencti=">=7.261210"}
## OpenCTI refuses file uploads with HTTP 400

A file upload to the GraphQL API of OpenCTI that fails with HTTP 400, while the other calls of the same client go through, comes from the protection against cross-site request forgery (CSRF). `app:graphql:csrf_prevention:enabled` (`APP__GRAPHQL__CSRF_PREVENTION__ENABLED`) turns it on; unset, it takes the value of `app:graphql:secure_by_default` (`APP__GRAPHQL__SECURE_BY_DEFAULT`), `false` by default. xtm-docker sets neither key, so the protection is off.

When it is on, OpenCTI refuses a request to `/graphql` with no `Content-Type`, or with `multipart/form-data`, `text/plain` or `application/x-www-form-urlencoded`, unless it carries an `apollo-require-preflight` or `x-apollo-operation-name` header. A file upload is a `multipart/form-data` request. The WebSocket endpoint is not checked.

| Client that fails | Fix |
| --- | --- |
| A connector built on a `pycti` older than 7.261210.0 | `pycti` sends `apollo-require-preflight` with its uploads from 7.261210.0: deploy the connector images of your OpenCTI version |
| XTM One, whose AI agent reports `OpenCTI upload failed (HTTP 400)` | XTM One sends neither header with its uploads. Set `APP__GRAPHQL__CSRF_PREVENTION__ENABLED=false` on `opencti` |
| A script of your own | Add the header `apollo-require-preflight: true` to its uploads |

:::example[Keep the uploads of XTM One with the secure GraphQL defaults]
Example CERT turns on the secure GraphQL defaults, and the AI agents of XTM One can no longer attach files to entities. Keep the other protections, and turn this one off:

```yaml
services:
  opencti:
    environment:
      - APP__GRAPHQL__SECURE_BY_DEFAULT=true
      - APP__GRAPHQL__CSRF_PREVENTION__ENABLED=false
```

Then run `docker compose up -d opencti`. See [Turn on the GraphQL CSRF prevention of OpenCTI](/deploy/configure/connect-modules/#turn-on-the-graphql-csrf-prevention-of-opencti).
:::
::::

::::only{opencti=">=7.261215"}
## OpenCTI logs failed WebSocket subscriptions

The OpenCTI interface receives its live updates through GraphQL subscriptions, sent over a WebSocket on `/graphql`: the changes others make to the entity or the setting a user has open, and the messages of the platform. When OpenCTI cannot start one subscription, it refuses that subscription alone: the other subscriptions of the same WebSocket keep running. The interface then gets the error `INTERNAL_SUBSCRIPTION_ERROR`, `The subscription could not be started`, without its cause. A subscription refused because its session has ended gets its own code, such as `FORBIDDEN_ACCESS`.

OpenCTI does not log each failure. It counts the failures by operation and error code, and 10 seconds after the first one, writes one `warn` line per pair, `[GRAPHQL] WebSocket subscribe failed`, then starts counting again:

| Field | What it holds |
| --- | --- |
| `operation` | The name of the subscription: `<anonymous>` without a name, `<invalid>` for a name that is not a GraphQL name |
| `code` | The error code sent to the interface |
| `count`, `period_s` | The failures of the pair, and the length of the period, `10` seconds |
| `sample_ip`, `sample_user_agent` | The address and the browser of the first failure of the pair |

A period writes 20 lines at most. Past 20 pairs, the 19 most frequent keep their line, and `[GRAPHQL] WebSocket subscribe failed, other operations` adds up the others, with `omitted_pairs` and `overflow_count`. These lines hold neither the stack nor the cause, and the `request_id` the interface receives with `INTERNAL_SUBSCRIPTION_ERROR` is in no log line. Look at the lines written at the same moment: `[WEBSOCKET] Session cannot be read, socket closed for the client to try again` and `[WEBSOCKET] Session cannot be checked, socket closed for the client to try again` mean that the session store, Redis with `app:session_manager` at `shared`, did not answer. OpenCTI then closes the WebSocket with code `1013` (Try Again Later), without ending the session.

With the `error` level xtm-docker sets, none of these lines shows: raise the level to `warn`, as [Raise the log level](#raise-the-log-level) describes. At `debug` level, OpenCTI also logs each subscription it accepts, as `[GRAPHQL] WebSocket subscribe` with its `operation`.

:::example[Live updates stop for the analysts]
Analysts of Example CERT report that, with the report on Velvet Harbor open, they no longer see the changes a colleague makes to it until they reload the page. Raise the level of the platform to `warn`:

```yaml
services:
  opencti:
    environment:
      - APP__APP_LOGS__LOGS_LEVEL=warn
```

Run `docker compose up -d opencti`, then, from the `xtm-docker` folder, read the failures and the session lines:

```bash
docker compose logs opencti | grep -E 'WebSocket subscribe failed|\[WEBSOCKET\]'
```

`[WEBSOCKET]` lines point to Redis: check it with `docker compose ps redis` and its logs. Set the level back to `error` once you have found the cause.
:::
::::

## OpenAEV refuses requests with HTTP 429

OpenAEV limits the requests of each client by default. A client over its limit gets `429 Too Many Requests`, with the seconds to wait in `Retry-After`. The requests of a signed-in user or of a token count by user and by operation of the API, 300 a second. The requests without a session or a token count by client address, 10 a second, and also all together as one user, 300 a second for each operation. Each OpenAEV node counts on its own. See [Rate limiting on by default](/deploy/upgrade/breaking-changes/#openaev-3-261216-0).

OpenAEV 3.261221.0 and later also limits the live streams each account keeps open, `/api/stream` and `/api/tenants/{tenantId}/stream`. An account holds at most 50 streams on each OpenAEV node, across its tenants. Every open stream counts, even one that only receives pings. One stream more gets `429` with `Retry-After: 30`, without the `RateLimit-*` headers. The interface then shows `Too many live update connections are open for this account. Live updates will resume automatically.`, and tries again after 30 seconds. Where the browser supports it, its tabs share one stream for each user and tenant; otherwise each tab opens its own. See [Live streams limited per account](/deploy/upgrade/breaking-changes/#openaev-3-261221-0).

OpenAEV 3.261230.0 and later also imports at most 2 uploaded archives at once on each node: scenarios, simulations, injects, payloads, actions of the threat arsenal and custom dashboards. Each import holds its slot until it ends. One upload more gets `429` at once, with `Too many archive imports are running (at most 2 at once). Try again in a moment.`, which the interface shows. This answer carries neither `Retry-After` nor the `RateLimit-*` headers. See [Archive imports limited](/deploy/upgrade/breaking-changes/#openaev-3-261230-0).

| Client that gets `429` | Fix |
| --- | --- |
| Users on the sign-in page, behind a reverse proxy | The proxy sends no `X-Forwarded-For` header, so every user who is not signed in counts as the address of the proxy. Make it send the header, as [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/#what-the-platforms-expect) describes |
| People who open the links of an exercise from one network, such as the players of a simulation or the targets of a phishing campaign | Their pages call OpenAEV without a session, so everyone behind the same public address shares its 10 requests a second. Raise `OPENAEV_RATELIMIT_DEFAULT-RPS` on the `openaev` service |
| A script or an integration that uses the token of an account | The clients of one account share its 300 requests a second for each operation. Give each client its own account, or raise `OPENAEV_RATELIMIT_AUTHENTICATED-RPS` on the `openaev` service |
| Any client, behind a proxy that already limits the requests | Set `OPENAEV_RATELIMIT_ENABLED=false` on the `openaev` service, to leave the limit to the proxy. This key turns off neither the limit of live streams nor that of archive imports |
| Many people who share one account, or a script that opens many live streams with one token | The streams of one account share its 50 on each node. Give each person or script its own account, or raise `OPENAEV_STREAM_MAX-PER-PRINCIPAL` on the `openaev` service |
| Users or scripts that import archives at the same time, with `Too many archive imports are running` | The imports of each node share 2 slots, whoever sends them. Send the imports one after the other, and again a moment after a `429`. Or raise `OPENAEV_IMPORT_ARCHIVE_MAX-CONCURRENT-IMPORTS` on the `openaev` service, with the memory each import needs |

Then run `docker compose up -d openaev`. See the [openaev.ratelimit block](/reference/openaev/configuration/#openaev-ratelimit), the [openaev.stream block](/reference/openaev/configuration/#openaev-stream) and the [openaev.import block](/reference/openaev/configuration/#openaev-import) of the configuration reference.

## OpenAEV refuses an archive import with HTTP 400

OpenAEV 3.261230.0 and later limits the ZIP archives it imports, and imports nothing from an archive past a limit. The upload gets `400`, and its `message`, which the interface shows, names the limit. The figures below are those of the defaults: the message gives yours.

| Message | Cause and fix |
| --- | --- |
| `The archive file is larger than 116146176 bytes` | The archive file passes `openaev.import.archive.max-total-size`, plus 1 KB for each allowed entry and 1 MB. Raise `OPENAEV_IMPORT_ARCHIVE_MAX-TOTAL-SIZE` |
| `The archive expands to more than 104857600 bytes` | Its files, once expanded, pass `openaev.import.archive.max-total-size`, 100 MB by default. Raise `OPENAEV_IMPORT_ARCHIVE_MAX-TOTAL-SIZE` |
| `An archive entry is larger than 20971520 bytes` | One of its files, once expanded, passes `openaev.import.archive.max-entry-size`, 20 MB by default, such as a large document of a scenario. Raise `OPENAEV_IMPORT_ARCHIVE_MAX-ENTRY-SIZE` |
| `The archive holds more than 10000 entries`, or `The archive entry names take more than 10240000 characters` | It holds more entries than `openaev.import.archive.max-entries`, folders included, or their names are too long for that many. Raise `OPENAEV_IMPORT_ARCHIVE_MAX-ENTRIES` |
| `The archive holds more than one entry named`, followed by a name | Two entries of the archive have the same name, `attachments.zip` or `arguments_attachments.zip`: the archive was changed by hand or damaged. Export it again from OpenAEV |

Set the keys on the `openaev` service, then run `docker compose up -d openaev`. OpenAEV keeps the files of each import in memory until it ends: give the container the memory for the larger limits.

```yaml
services:
  openaev:
    environment:
      - OPENAEV_IMPORT_ARCHIVE_MAX-ENTRY-SIZE=50MB
      - OPENAEV_IMPORT_ARCHIVE_MAX-TOTAL-SIZE=250MB
```

An upload that the reverse proxy refuses gets `413` before it reaches OpenAEV: see [What the platforms expect](/deploy/install/reverse-proxy/#what-the-platforms-expect). The archives OpenAEV imports itself keep the same limits. With lower limits, a file of the starter pack past them is skipped, with `Failed to import StarterPack scenario file` or `Failed to import StarterPack dashboard file` at `error` level. See [Archive imports in OpenAEV](/deploy/operate/harden/#archive-imports-in-openaev).

## Elasticsearch errors

| Error | Meaning and fix |
| --- | --- |
| `TOO_MANY_REQUESTS/12/disk usage exceeded flood-stage watermark` | The disk of Elasticsearch is almost full, and Elasticsearch blocks writes to protect itself. Free or add disk space: Elasticsearch lifts the block once usage falls back under its high watermark |
| `Engine execution fail, some shards are not available` | Some shards of an index cannot be read. Check the health of the cluster with `docker compose exec elasticsearch curl -s 'http://localhost:9200/_cluster/health?pretty'` |

To look into the data that OpenCTI stores, connect Kibana or OpenSearch Dashboards to your cluster.

## Ask for help

Generate a [support package](/deploy/operate/support-package/) of OpenCTI, then ask on the [Filigran community Slack](https://community.filigran.io) or open an issue for [OpenCTI](https://github.com/OpenCTI-Platform/opencti/issues) or [OpenAEV](https://github.com/OpenAEV-Platform/openaev/issues).

## What's next

- [Check that the platforms are healthy](/deploy/operate/health-probes/), to know which dependency is down.
- [Observability metrics](/deploy/operate/metrics/), to see a problem coming.
- [Collect logs for support](/deploy/operate/support-package/), to send the logs of every OpenCTI node at once.
- [Errors](/reference/opencti/errors/): the functional errors OpenCTI returns, by area, and what to do for the most common ones.
