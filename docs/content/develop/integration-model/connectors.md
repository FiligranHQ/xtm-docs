---
title: Connectors
description: The six types of an OpenCTI connector built with pycti, what each receives and returns, which user and confidence level its data gets, and how connectors are deployed and scaled.
doc_type: explanation
products:
  - opencti
personas: [developer, platform-engineer]
owner: docs-develop
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/deployment/connectors/
---

A connector is a process that runs next to OpenCTI and exchanges STIX 2.1 data with it. A connector built with pycti has one of six types: each one is started differently, receives different input, and writes as a different user. This page explains the types as the connector helper of pycti (`OpenCTIConnectorHelper`) and the platform implement them in OpenCTI 7.261229.0, so you can choose the type of the connector you build and know what its code will receive. To run an existing connector, read [How integrations run](/deploy/integrations/how-they-run/) instead.

::diagram{id=develop-integration-model-connectors}

## The six types

`CONNECTOR_TYPE` sets the type. The connector's own configuration fixes it: a deployment never changes it.

The table lists the six types of pycti's `ConnectorType`. The platform knows two more, which this page leaves out: `INTERNAL_NOTIFICATION`, for notifier connectors, and `INTERNAL_INGESTION`, an internal type the platform uses for draft validation.

| Type | Started by | Receives | Returns | `CONNECTOR_SCOPE` | Example |
| --- | --- | --- | --- | --- | --- |
| `EXTERNAL_IMPORT` | Its own schedule | Nothing: it fetches from its source | STIX bundles | The types it imports, informative | MITRE ATT&CK, MISP, a vendor feed |
| `INTERNAL_ENRICHMENT` | A user, a playbook, or, with `CONNECTOR_AUTO=true`, the platform on each new entity in scope that the connector's user can read | One entity and the objects around it | A STIX bundle that adds to the entity | Entity types, such as `IPv4-Addr,Domain-Name` | IP reputation, passive DNS |
| `INTERNAL_IMPORT_FILE` | A file uploaded to the platform | The file and its context | A STIX bundle, written directly or kept in a workbench or a draft | MIME types, such as `application/pdf` | Import document, import STIX file |
| `INTERNAL_ANALYSIS` | A user who asks for an analysis of a container | The fields or the file to analyze | An analysis file attached to the entity | MIME types | Import document |
| `INTERNAL_EXPORT_FILE` | A user who asks for an export | The export request: format, scope, filters | A file in the platform storage | MIME types it produces, such as `text/csv` | Export STIX, CSV, TXT |
| `STREAM` | Its own start, then each event | The events of a live stream | Whatever it does in the target system; it can also send bundles back | Informative | A SIEM or EDR synchronization |

The first and the last types run on their own; the others wait for the platform. In the code, the difference is one call:

- A self-triggered connector calls `helper.schedule_iso(message_callback, duration_period)`: the helper runs the callback now, then every `CONNECTOR_DURATION_PERIOD`. A stream connector calls `helper.listen_stream(message_callback)`.
- A platform-triggered connector calls `helper.listen(message_callback)`: the helper calls `message_callback(data)` for each job and reports the string it returns as the result of the job.

:::only{opencti=">=7.261210"}
When the callback of a platform-triggered or stream connector raises, the helper reports the exception to the platform as an error of the connector, with its next ping, as it does for a scheduled run. [Report a failed run](/develop/build/connector/#report-a-failed-run) gives the code and the criticity an exception gets.

- A platform-triggered connector logs the exception, closes the job in error with the text of the exception, and takes the next job. Each ping sends the errors raised since the ping before.
- A stream connector goes on when the exception carries a `criticity` of 30 or less: the helper logs it and saves the position of the event as handled. A higher criticity, or none, stops the stream: the helper sends the error with an immediate ping and does not save the event, so a restart reads it again.
:::

:::only{opencti="<7.261210"}
When the callback of a platform-triggered connector raises, the helper closes the job in error with the text of the exception and takes the next job. An exception in the callback of a stream connector stops the stream, without saving the event, so a restart reads it again.
:::

## What the callback receives

The platform posts a job as a message with two parts: `internal`, which the helper consumes (the work to report on, the user who asked, the draft), and `event`, which becomes the `data` dictionary of your callback. The keys below come from the platform code of 7.261229.0, except `enrichment_entity`, which the helper of pycti adds after reading the entity through the API.

::::tabs
:::tab[Enrichment]
```python
{
    "event_type": "INTERNAL_ENRICHMENT",
    "entity_id": "indicator--5bc47565-1eed-5022-9d7d-2892cceae172",  # standard id
    "entity_type": "Indicator",
    "stix_entity": {...},        # the entity, in STIX 2.1
    "stix_objects": [...],       # the entity and the objects around it, in STIX 2.1
    "enrichment_entity": {...},  # the entity as the OpenCTI API returns it, with its files
}
```

`CONNECTOR_ENRICHMENT_RESOLUTION` decides who builds `stix_objects`: with `none`, the default of pycti, the platform sends the entity alone and the helper reads the bundle through the API; with `stix_bundle`, the platform sends the bundle with the job. The callback receives both keys either way.

When a playbook runs the connector, `stix_objects` holds the bundle of the playbook, and the bundle you send goes back to the playbook instead of the workers. Pass `playbook_compatible=True` to `OpenCTIConnectorHelper` to offer the connector in playbooks.
:::
:::tab[File import]
```python
{
    "file_id": "import/Report/f1e2.../velvet-harbor-iocs.pdf",
    "file_mime": "application/pdf",
    "file_markings": [...],      # marking ids of the file
    "file_fetch": "/storage/get/import/Report/f1e2.../velvet-harbor-iocs.pdf",
    "entity_id": "...",          # the entity the file was uploaded on, if any
    "validation_mode": "workbench",  # or "draft"
    "bypass_validation": False,  # True: write directly, without a workbench or a draft
    "force_validation": False,
}
```

Read the file with `helper.api.fetch_opencti_file(helper.opencti_url + data["file_fetch"])`.
:::
:::tab[Analysis]
```python
{
    "event_type": "INTERNAL_ANALYSIS",
    "entity_id": "report--...",
    "entity_type": "Report",
    "content_type": "fields",    # or "file"
    "content_source": "content_mapping",  # with "fields"; with "file": the id of the file
    "content_fields": "description content",  # with "fields"
    "file_id": "...", "file_mime": "...", "file_fetch": "...",  # with "file"
    "analysis_name": "fields_analysis_content_mapping.analysis",  # with "file": file_analysis_<file name>.analysis
}
```
:::
:::tab[Export]
```python
{
    "event_type": "INTERNAL_EXPORT_FILE",  # with "single" and "selection"
    "export_scope": "single",    # "single", "query" or "selection"
    "export_type": "simple",     # "simple" or "full"
    "format": "text/csv",
    "file_name": "2026-01-15T10:00:00.000Z_TLP:GREEN_(Export CSV)_Report-....csv",
    "entity_id": "...", "entity_name": "...", "entity_type": "Report",
    "file_markings": [...],
    "main_filter": {...}, "access_filter": {...},
    "list_params": {...},        # with "query" and "selection"
    "selected_ids": [...],       # with "selection"
}
```
:::
:::tab[Stream]
The callback receives each server-sent event as a message object: `msg.event` is the event type (`create`, `update`, `delete`, `merge`), `msg.data` a JSON string with the STIX object in `data`, and `msg.id` the position in the stream. After each event, the helper saves `msg.id` in the connector's state, so a restart resumes where it stopped.
:::
::::

## As which user, with which confidence

A connector registers with the token in `OPENCTI_TOKEN`, and the platform records that token's user as the connector's user. Everything else follows from it:

| Type | Writes or reads as |
| --- | --- |
| `EXTERNAL_IMPORT`, `STREAM` | The connector's user |
| `INTERNAL_ENRICHMENT`, `INTERNAL_ANALYSIS` | The connector's user: the platform sends the job without the user who asked |
| `INTERNAL_IMPORT_FILE` | The user who asked for the import: the uploader for an import started by the upload, the user who launches it for an import started from the file. The helper sends the bundle on their behalf. With `CONNECTOR_QUEUE_PROTOCOL=api`, the connector's user instead |
| `INTERNAL_EXPORT_FILE` | The user who asked for the export: the helper reads through `helper.api_impersonate`, with that user's markings, so an export never leaks what they cannot see |

OpenCTI honors a request on behalf of another user only from a user that bypasses capabilities, and silently ignores it otherwise. An export connector whose user does not bypass capabilities therefore reads with its own rights, and its exports can hold what the requester may not see. Run export connectors with a user of a group whose role bypasses capabilities, such as an Administrator role. The other types run with a user of the `Connectors` group: for file imports, the workers write on behalf of the user who asked for the import themselves.

:::only{opencti=">=7.260811"}
A stream connector that follows a public live stream reads as the public user set on that stream, not as its own user.
:::

:::only{opencti=">=7.260811 <7.261207"}
A public live stream without a public user is served with full access to the platform data, ignoring markings and organizations.
:::

:::only{opencti=">=7.261207"}
A public live stream without a public user follows the platform's `app:data_sharing:secure_by_default` (`APP__DATA_SHARING__SECURE_BY_DEFAULT`). At `false`, its default, the platform serves the stream with full access to its data, ignoring markings and organizations. At `true`, it refuses the connection with an HTTP 403 status, and the stream connector receives nothing until an administrator sets a public user on the stream: see [Share knowledge with your security tools](/opencti/use/share/feeds/#create-a-live-stream).
:::

The worker writes each object with the confidence level of the user it writes as:

- A new object gets the confidence of the bundle, capped at the user's maximum confidence level, or at the maximum set for its entity type when an override applies: the user's own override for that type, or, when the user has no maximum confidence level of its own, the highest override among its groups. An object without `confidence` gets that same maximum. A user that bypasses capabilities is never capped.
- An existing object takes the new values only when the new confidence is at least the one it has. With a lower confidence, the worker still fills the fields that are empty, adds the labels and external references, and records the new STIX identifiers and creators, but changes nothing else. The author changes only with a strictly higher confidence.

:::only{opencti=">=7.261127"}
A start or end date your bundle leaves out no longer erases the one the object has. OpenCTI fills a missing `first_seen`, `start_time` or similar date with a placeholder, `1970-01-01T00:00:00.000Z` for a start and `5138-11-16T09:46:40.000Z` for an end. An existing object keeps its stored `first_seen`, `last_seen`, `start_time`, `stop_time`, `valid_from`, `valid_until`, `first_observed` or `last_observed` instead of that placeholder. Two exceptions: a full synchronization (the `synchronized-upsert: true` header, from a user that bypasses capabilities) replaces every value, and the placeholder still applies when the stored date would no longer bound the new period, such as a stored end date before the new start date. [How a new import moves the dates](/opencti/concepts/dates/#how-a-new-import-moves-the-dates) gives the rules for each date.
:::

So the confidence of the user a connector writes as is the ceiling of everything it imports: the connector's user, or the uploader for a file import, with the overrides per entity type of that user and its groups. With `CONNECTOR_AUTO_CREATE_SERVICE_ACCOUNT=true`, the connector creates its own user at start: `[C] <CONNECTOR_NAME>`, in the `Connectors` group plus the groups granted by default at user creation, with the maximum confidence level `CONNECTOR_AUTO_CREATE_SERVICE_ACCOUNT_CONFIDENCE_LEVEL` (50 by default in pycti; the xtm-docker stack sets 100, and 75 for MITRE ATT&CK). XTM Composer does the same from the catalog: its form proposes the `max_confidence_level` of the [manifest](/develop/build/manifest/).

The helper creates that service account through the API, with the token in `OPENCTI_TOKEN`, and only when the platform has a group named `Connectors`; otherwise the connector runs as the user of that token. The helper finds the account again by its email: `CONNECTOR_NAME` in lowercase, with hyphens for the characters an email cannot hold, followed by `@connector.octi.filigran.io`. It gives the account an API token named `Connector auto generated token`, which the connector then uses.

:::only{opencti=">=7.261223"}
At each later start, the helper removes the account's `Connector auto generated token` and creates a new one, so the account keeps a single token of that name.
:::

:::only{opencti="<7.261223"}
The first start, which creates the account, stops with a `KeyError: 'name'` once the account and its first token exist. Start the connector again: the helper finds the account, replaces its `Connector auto generated token` with a new one, and the connector runs.
:::

## The settings that depend on the type

pycti reads these settings for every connector; each one matters to some types only. Their types and defaults are in the [connector settings reference](/reference/opencti/integration-settings/#connectors-connector-settings).

| Setting | Types | What it changes |
| --- | --- | --- |
| `CONNECTOR_AUTO` | Enrichment, file import | `true`: the platform also sends the new files in scope and the new entities in scope that the connector's user can read, not only what a user asks for. **Trigger filters** set on the connector replace it for entities |
| `CONNECTOR_AUTO_UPDATE` | Enrichment | `true`: also the entities in scope that are updated |
| `CONNECTOR_ENRICHMENT_RESOLUTION` | Enrichment | `none` or `stix_bundle`: see the **Enrichment** tab above |
| `CONNECTOR_ONLY_CONTEXTUAL` | File import | `true`: only files uploaded on an entity, never files imported on their own |
| `CONNECTOR_VALIDATE_BEFORE_IMPORT` | File import, external import | `true`: what the connector sends waits in a workbench or a draft for a user to validate it |
| `CONNECTOR_DURATION_PERIOD` | External import | Time between two runs, as an ISO 8601 duration (`PT1H`); `0` runs once |
| `CONNECTOR_RUN_AND_TERMINATE` | External import | `true`: run once and exit, for a connector started by cron or a Kubernetes job |
| `CONNECTOR_QUEUE_THRESHOLD` | External import | Size of the connector's two queues together, in megabytes, from which a scheduled run is skipped until the workers catch up. The run at start is never skipped; a run-once connector whose queues reach the threshold exits without running. 500 by default |
| `CONNECTOR_LIVE_STREAM_ID` | Stream | The live stream to follow, from :menu[Data > Data sharing > Live streams]; unset, the raw stream of all events, which only a user that bypasses capabilities can read |
| `CONNECTOR_LIVE_STREAM_LISTEN_DELETE` | Stream | `false`: skip deletion events |
| `CONNECTOR_LIVE_STREAM_NO_DEPENDENCIES` | Stream | `false`: also send the objects each event depends on |
| `CONNECTOR_LIVE_STREAM_WITH_INFERENCES` | Stream | `true`: also send what the inference rules created |
| `CONNECTOR_LIVE_STREAM_START_TIMESTAMP` | Stream | First run only: the stream position to start from, in milliseconds |
| `CONNECTOR_LIVE_STREAM_RECOVER_ISO_DATE` | Stream | First run only: replay the existing data up to this date before live events |

## How a connector reaches the platform

By default, a connector sends its bundles to RabbitMQ and receives its jobs from RabbitMQ, at the address the platform returns at registration. When the connector cannot reach RabbitMQ, use HTTP instead:

| Setting | Effect |
| --- | --- |
| `CONNECTOR_QUEUE_PROTOCOL=api` | Sends bundles through the platform API instead of RabbitMQ. A bundle cannot exceed the platform's `app:max_payload_body_size` (`APP__MAX_PAYLOAD_BODY_SIZE`), 50 MB by default. `QUEUE_PROTOCOL` is its former name, read only when `CONNECTOR_QUEUE_PROTOCOL` is unset |
| `CONNECTOR_LISTEN_PROTOCOL=API` | Starts an HTTP server in the connector, and the workers post the jobs to it at `CONNECTOR_LISTEN_PROTOCOL_API_URI` followed by `CONNECTOR_LISTEN_PROTOCOL_API_PATH`. For enrichment, file import, analysis and export connectors |

:::only{opencti=">=7.261119"}
When the platform turns on the secure HTTP defaults (`app:http:secure_by_default` set to `true`) and leaves `app:max_payload_body_size` unset, the limit drops to 10 MB. A connector that sends large bundles over the API then has its larger bundles refused: send smaller bundles, or ask the platform engineer to set `APP__MAX_PAYLOAD_BODY_SIZE` explicitly.
:::

With both, an enrichment connector never connects to RabbitMQ. The `MQ_*` settings override the RabbitMQ address the platform returns; [Run an integration without XTM Composer](/deploy/integrations/manual/) shows them in a deployment.

:::only{opencti=">=7.261229"}
Over RabbitMQ, the workers and the job listener of the helper accept messages up to 512 MiB, the largest size pika allows, instead of pika's default of 64 MiB, over which the connection dropped and the message was never handled. RabbitMQ keeps its own limit, `max_message_size`, which the xtm-docker stack sets to 512 MiB in `infra/rabbitmq.conf`.
:::

Three more settings shape the connection to the platform:

- `OPENCTI_SSL_VERIFY=true`, or the path of a CA bundle, checks the platform's TLS certificate. Turn it on whenever `OPENCTI_URL` is HTTPS.
- `OPENCTI_CUSTOM_HEADERS` adds HTTP headers to every API call, as `name:value` pairs separated by `;`, for a gateway in front of the platform.
- `CONNECTOR_EXPOSE_METRICS=true` exposes Prometheus metrics of the connector on `CONNECTOR_METRICS_PORT` (9095 by default): bundles sent, runs, errors.

:::only{opencti=">=7.261224"}
A scheduled run whose exception carries a `criticity` below 40, the threshold of a blocking error, adds nothing to the errors counter of these metrics. The helper logs that exception as a warning instead of an error, and still reports it to the platform with the next ping. An exception without a valid criticity still counts, and so does an `ExceptionGroup` when one of its exceptions has a criticity of 40 or more, or none.
:::

:::only{opencti=">=7.261119"}
`OPENCTI_SSL_VERIFY` defaults to the value of `OPENCTI_TLS_REJECT_UNAUTHORIZED`, off when that one is unset too.
:::

:::only{opencti="<7.261119"}
`OPENCTI_SSL_VERIFY` is off by default.
:::

## Keep a copy of what the connector sends

A connector can also write each bundle elsewhere, for an audit or to move data by other means:

- `CONNECTOR_SEND_TO_DIRECTORY=true` writes each bundle as a JSON file in `CONNECTOR_SEND_TO_DIRECTORY_PATH`, and deletes the files after `CONNECTOR_SEND_TO_DIRECTORY_RETENTION` days (7; `0` keeps them).
- `CONNECTOR_SEND_TO_S3=true` uploads each bundle to S3, by default to the bucket of the platform, under `CONNECTOR_SEND_TO_S3_FOLDER` (`connectors`), and deletes them after `CONNECTOR_SEND_TO_S3_RETENTION` days (7). `CONNECTOR_SEND_TO_S3_BUCKET` and the `S3_*` settings, such as `S3_ENDPOINT`, `S3_PORT` and `S3_BUCKET_REGION`, replace what the platform returns at registration.
- `CONNECTOR_SEND_TO_QUEUE=false` stops sending bundles to the platform: only the copies remain.

## Deploy and scale

| Type | Instances per `CONNECTOR_ID` | To go faster |
| --- | --- | --- |
| `EXTERNAL_IMPORT` | One. Two copies would run twice and overwrite each other's state | Add workers: the import speed is the speed at which workers empty the queue |
| `INTERNAL_ENRICHMENT`, `INTERNAL_IMPORT_FILE`, `INTERNAL_ANALYSIS`, `INTERNAL_EXPORT_FILE` | One or more. Each process handles one job at a time; copies with the same ID share the `listen_` queue | Run more replicas of the same connector |
| `STREAM` | One. The state holds its position in the stream | One connector per target system or per live stream |

Over RabbitMQ, a process takes a job off the queue before it handles it: a job that a crash interrupts is not delivered again, and its work stays in progress. With `CONNECTOR_LISTEN_PROTOCOL=API`, the worker puts back in the queue a job it could not post or that timed out, so that job runs again. The [Scale](/deploy/operate/scale/) page sizes the workers.

Each connector has two RabbitMQ queues named after its ID, `push_<id>` for what it sends and `listen_<id>` for its jobs, created at its first registration. The **Deployed** tab of :menu[Integrations] shows the messages waiting in them. Removing a connector from the interface deletes its queues and its works.

## What's next

- [Build an OpenCTI connector](/develop/build/connector/), an external import connector step by step.
- [Integration manifest](/develop/build/manifest/), to make it deployable from the catalog.
- [OpenCTI integration settings](/reference/opencti/integration-settings/), every setting with its default.
- [Import with connectors](/opencti/use/ingest/connectors/), what a connector's screens show.
