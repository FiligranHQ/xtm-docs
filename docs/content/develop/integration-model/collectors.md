---
title: Collectors
description: How an OpenAEV collector registers with its security platform, reads the expectations it has not answered, and writes verdicts and alert traces, as of OpenAEV 3.261230.0.
doc_type: explanation
products:
  - openaev
personas: [developer, platform-engineer]
owner: docs-develop
last_reviewed: 2026-11-09
migrated_from:
  - openaev:/integrations/collectors/collectors/
---

A collector is the OpenAEV integration that reads another system for the platform. Most collectors read a security tool, such as an endpoint detection and response (EDR) tool or a security information and event management (SIEM) system, to tell whether each attack of a simulation was detected, prevented or logged. A collector is a program of its own, in any language, that only calls the REST API of the platform. This page explains that protocol as OpenAEV 3.261230.0 implements it: the registration and the security platform, the expectations a collector reads, the signatures it matches, and the verdicts it writes. To write one step by step, follow [Build an OpenAEV collector](/develop/build/collector/); to choose among the existing collectors, read [How collectors measure what your security tools saw](/openaev/use/collectors/).

::diagram{id=develop-integration-model-collectors}

## What a collector does

A collector of a security tool runs in a loop, every period it chooses:

1. **It registers**, with the security platform it speaks for. Each registration is also its heartbeat.
2. **It reads the expectations it has not answered yet**: the detection and prevention expectations of the injects that ran on endpoints, and their logging expectations when it answers those.
3. **It searches its tool** for the alerts, or the raw events for a logging expectation, that match each expectation's signatures, such as the name of the implant's process.
4. **It writes a verdict** on each expectation it can answer, and the alerts it relied on as traces.
5. **It stamps its last execution**, which the interface shows.

Everything goes from the collector to OpenAEV: the platform never calls a collector, and no RabbitMQ queue is involved. Filigran's `pyoaev` Python library implements this loop for the collectors of the [OpenAEV-Platform/collectors](https://github.com/OpenAEV-Platform/collectors) repository; the sections below describe it from the platform side.

Other collectors import reference data instead, such as MITRE ATT&CK, Atomic Red Team payloads, vulnerabilities, assets or players. They register the same way, then write through the API of what they import, and read no expectation. A collector that imports payloads sends the expectations of each one in `payload_expectations`, prevention and detection when it sends none. When a sync first gives a payload's contract the logging expectation, OpenAEV adds it to the injects of that payload, except those of finished or canceled simulations, and to the attack chaining steps that use it.

Filigran's catalogue of scenarios and payloads reaches a tenant from a collector too. The collector posts each release to `POST /api/tenants/<tenant id>/catalog/sync`, a multipart request with a `manifest` part, the JSON manifest of the release, and the `archives` parts that manifest lists. The manifest needs `schema_version` 1, a `repository` and a `release` named as a semantic version. OpenAEV applies a release once: the same release sent again changes nothing, and a release older than the last one applied is refused with a 400. An item that fails its checks is refused alone, listed under `refused` in the answer. A refused release or item sends the **Sync blocked** notification of the **Filigran catalog** resource. The call needs the `SYNC_CATALOG` capability, which OpenAEV grants to the `Catalog connectors` service account of each tenant, the account whose token goes to the integrations deployed from the catalog.

## The security platform

A verdict carries the name of the collector that wrote it, and the security platform it speaks for, listed in :menu[Security platforms], gives the result its logo and its link. A collector creates or finds its platform with `POST /api/tenants/<tenant id>/security_platforms/upsert`:

| Field | What it does |
| --- | --- |
| `asset_name` | The name of the platform in :menu[Security platforms], such as `Meridian SOC`. The results show the collector's `collector_name` |
| `security_platform_type` | `EDR`, `XDR`, `SIEM`, `SOAR`, `NDR`, `ISPM`, `EMAIL_SECURITY`, `LLM_FIREWALL`, `AI_GATEWAY` or `VULNERABILITY_SCANNER` |
| `asset_external_reference` | The collector's identifier, by convention: the upsert finds the platform by this reference first |
| `asset_description`, `asset_tags` | Optional |

The upsert looks for a platform with the same external reference, then with the same name and type, and creates one only when neither exists. So a collector redeployed with a new identifier takes over the platform of its predecessor. The answer is the security platform; its `asset_id` goes into the registration.

## Registration

The collector posts a multipart request to `POST /api/tenants/<tenant id>/collectors`, with the token of its user in `Authorization: Bearer <token>`. The `input` part is a JSON document with the content type `application/json`; an optional `icon` part, a PNG image, becomes its icon. When the platform cannot store the icon, it logs a warning and registers the collector all the same. Without the tenant in the path, the platform needs the user to belong to a single tenant, or the `X-Tenant-Ids` header to name one, and otherwise refuses the registration with a 400 `TENANT_WRITE_SCOPE`. The security platform upsert and the alert traces of [Writing the verdicts](#writing-the-verdicts) follow the same rule: they no longer fall back to the default tenant. Keep the tenant in the path of every call.

| Field of `input` | Required | What it does |
| --- | --- | --- |
| `collector_id` | Yes | The identifier of this collector, a UUIDv4 you choose once and keep. It is the `source` of its verdicts |
| `collector_name` | Yes | The name the interface and the results show |
| `collector_type` | Yes | A stable technical name, such as `openaev_crowdstrike`. The platform creates the collector type the first time it sees it, and names the icon after it |
| `collector_period` | No | The time between two runs. The platform stores it at the first registration and never changes it afterwards |
| `collector_security_platform` | No | The `asset_id` of its security platform. Without it, or with an `asset_id` the tenant does not have, OpenAEV does not count the collector among those an inject waits for, and its alert traces fail: always send it |
| `collector_author` | No | The organization the payloads and contracts it imports are attributed to. Without it, the collector's name |
| `collector_supported_expectation_types` | No | The expectation types the collector answers, such as `["DETECTION", "PREVENTION", "LOGGING"]`. The platform replaces the list at each registration and ignores the values it does not know. Without it, detection and prevention |

A registration with a known `collector_id` in the same tenant updates the name, the type and the security platform. The platform recognizes a registration that changes nothing and keeps it out of the audit log, so register at every run: the interface shows a collector you run yourself as running while its last registration or its last execution is less than two minutes old. A collector deployed with XTM Composer shows the status of its instance, and **Not responding** when it has not called for two minutes.

## Reading the expectations

The collector reads the expectations no source has answered for it yet, the ones without a result from its `collector_id`:

| Route, under `/api/tenants/<tenant id>/injects/expectations/` | Returns |
| --- | --- |
| `assets/<collector id>` | The detection and prevention expectations of agents. With `?expiration_time=<minutes>`, only those created in the last minutes |
| `detection/<collector id>`, `prevention/<collector id>` | One type only |
| `ai/<collector id>` | The detection and prevention expectations of targets without an agent, such as AI targets, that expect no security platform type or the type of your collector's platform. The collectors of AI defense tools match them with `ai_request_marker` |
| `logging/<collector id>` | The logging expectations, for a collector that answers them: see [Logging expectations](#logging-expectations) |

The `detection`, `prevention`, `ai` and `logging` routes return at most 10,000 expectations, the oldest first. The `assets` route returns up to 10,000 prevention expectations, then up to 10,000 detection expectations. An expectation another collector answered stays in the list of yours until yours answers it too: each source gives its own result, and the platform combines them.

Each expectation is a JSON object; the keys a collector needs:

| Key | What it holds |
| --- | --- |
| `inject_expectation_id` | The identifier to write the verdict on |
| `inject_expectation_type` | `DETECTION`, `PREVENTION` or `LOGGING` |
| `inject_expectation_signatures` | What to look for: a list of `{"type": ..., "value": ...}` |
| `inject_expectation_inject`, `inject_expectation_agent`, `inject_expectation_asset` | The inject, the agent and the endpoint it is about |
| `inject_expectation_created_at`, `inject_expiration_time` | When it was created, and how long it waits for a result, in seconds |
| `inject_expectation_expected_security_platforms` | The types of security platform expected to answer, such as `EDR`. Empty: any |

### The signatures of an expectation

| Type | Value |
| --- | --- |
| `parent_process_name` | The name of the process that ran the attack on the endpoint: `oaev-implant-<inject id>-agent-<agent id>` for the OpenAEV implant, `<injector type><inject id>-agent-<agent id>` for an external injector. No other process has this name, so an alert whose process tree holds it belongs to this inject on this endpoint |
| `source_ipv4_address`, `source_ipv6_address` | The addresses of the endpoint that ran the attack |
| `target_ipv4_address`, `target_ipv6_address`, `target_hostname_address` | The address or host name the attack targeted, when the inject has one |
| `start_date`, `end_date` | When the implant started and ended on this agent, added as it reports |
| `ai_request_marker`, `ai_target_endpoint` | The marker of an AI inject's request and the AI endpoint it called |

An EDR collector looks for alerts on that host whose parent process is the implant's. A SIEM collector can match addresses and the time window instead.

### Logging expectations

A logging expectation, of type `LOGGING`, checks that the attack left raw events in the tool, whatever its alerts say. A collector answers it only when its registration lists `LOGGING`, and reads it from the `logging/<collector id>` route alone, which takes no `expiration_time` parameter. The route returns the logging expectations that have not expired, of agents and of endpoints without an agent, such as an endpoint an Nmap or Nuclei scan reached:

- On an agent, the expectations the platform prepared for this collector when the inject ran: those of the injects that ran after it declared `LOGGING`, and that expect no security platform type or the type of its platform.
- On an endpoint without an agent, those that expect no security platform type or the type of its platform, while the collector declares `LOGGING`.

OpenAEV creates the logging expectations of an inject only when at least one collector of the tenant can answer them, as [What no collector answers](#what-no-collector-answers) explains. A logging verdict reads **Logged** or **Not Logged**. The events go to the platform as traces, as alerts do, with the way each one matched: see [Writing the verdicts](#writing-the-verdicts).

## Writing the verdicts

One verdict, with `PUT .../injects/expectations/<expectation id>`, or many at once, with `PUT .../injects/expectations/bulk` and `{"inputs": {"<expectation id>": {...}, ...}}`. Each verdict is:

| Field | Required | What it does |
| --- | --- | --- |
| `collector_id` | Yes | The collector that answers. The bulk route reads the collector of the first verdict for all of them |
| `is_success` | Yes | `true`: detected, prevented for a prevention expectation, or logged for a logging one. `false`: not detected, not prevented, or not logged |
| `metadata` | No | Text values kept with the result, such as the alert's identifier |

The platform turns `is_success` into the result the interface shows and into a score against the expected score, writes it on the agent's expectation, then recomputes the endpoint's and the asset group's. Only technical expectations, detection, prevention, vulnerability and logging, accept a collector's verdict; the bulk route skips the others and the identifiers it does not know, including those of an inject outside the tenants of the call. When it finds none of the identifiers, it answers 404.

The alerts go to `POST .../inject-expectations-traces/bulk`, as `{"expectation_traces": [...]}`, each with `inject_expectation_trace_expectation`, `inject_expectation_trace_source_id` (the collector), `inject_expectation_trace_alert_name`, `inject_expectation_trace_alert_link` and `inject_expectation_trace_date`. The link lets an analyst open the alert in the tool from the inject's result. An optional `inject_expectation_trace_metadata` object holds details of the alert or event, such as `{"event_id": "4688-91c2", "host": "fd-paris-01"}`. The list of alerts of a result shows the text values of `event_id` and `host` under the alert's name, before its date, so that alerts with the same name tell apart. Without a `host`, it shows the host name of the link. A collector that sends only part of what it found adds `"truncated": "true"`, a string, to the metadata of one of its traces: the count of the result then reads `50+` rather than `50`. A trace of a logging expectation adds `inject_expectation_trace_match_type`, how the event matched the attack: `marker` when it carries the marker of the execution, such as the implant's process name, `source_ip` or `target_ip` when it carries only an address of the endpoint, or of the target, within the window of the attack. The list of log events shows it as **Marker**, **Source IP** or **Target IP**; the platform drops a value it does not know and keeps the trace. The platform keeps one trace per expectation, security platform, alert name and link, and ignores a trace sent again, its metadata too. Unlike the verdicts, the traces are all or nothing: when one of their expectations is unknown, or belongs to an inject outside the tenants of the call, the platform writes none of the batch and answers 404 `Inject expectation not found`. Send only the traces of expectations the collector read from the tenant in the path.

Last, `PUT /api/tenants/<tenant id>/collectors/<collector id>` with `{"collector_last_execution": "<ISO 8601 date>"}` stamps the run.

## What no collector answers

A collector does not need to write a negative verdict for an attack it never saw. The built-in **Expectations Expiration Manager** closes every expectation still without a result when its expiration time is over, the `inject_expiration_time` the expectation was created with. For detection, prevention and logging, that time is 1 hour by default, raised at creation to twice the period of the slowest collector expected to answer: with a collector that runs every hour, 2 hours. The default is the `openaev.expectation.technical.expiration-time` key of the [`openaev.expectation` block](/reference/openaev/configuration/#openaev-expectation) (`OPENAEV_EXPECTATION_TECHNICAL_EXPIRATION-TIME`), which OpenAEV ships at `3600` seconds and xtm-docker leaves as is. Without the key, the code falls back to 6 hours. `openaev.expectation.detection.expiration-time`, `openaev.expectation.prevention.expiration-time` and `openaev.expectation.logging.expiration-time` set one type apart, and an inject can set its own time. An unanswered logging expectation then reads **Not Logged**. When no collector of the tenant can answer logging, OpenAEV creates no logging expectation at all, so an inject never reads **Not Logged** for lack of a collector. Detection and prevention expectations that no collector can answer are created already failed instead, as [How collectors are deployed](#how-collectors-are-deployed) explains.

A detection or prevention expectation does not expire while the inject still runs on its target and the agent has not reported the end of its execution. It also does not expire before 20 minutes have passed since the payload started on the agent, or half its expiration time when that is shorter, so that a payload that started late leaves the tool time to report. The attack then reads **Not Detected** or **Not Prevented**, unless the payload did not run in time to be measured. The expectation is then closed as untested instead:

- **The payload never ran on the endpoint.** No source answered that it was detected or prevented, and the traces of its target show that nothing ran: only closing errors without a start or an execution, such as `The payload could not be sent before the inject execution threshold`; a scanner without an agent stopped on a failed prerequisite; or PowerShell refused the syntax of every command. The result line reads `Untested: never ran`, `Untested: execution error` or `Untested: timed out`.
- **The payload ran too late.** Its last start on the agent came less than that margin before the expiration. The result line reads `Untested: ran too late`.

An untested expectation gets no score and stays out of the scores of its endpoint and asset group: see [Expectations](/openaev/use/expectations/). A collector's `false` verdict on a payload that never ran becomes an untested line too, when the collector writes it or when the closing error arrives after it: a collector cannot know whether the payload ran. A verdict a user entered stays. Any other payload that started and ended in error still reads **Not Detected** or **Not Prevented**, since the security tool may have stopped it. Write `is_success: false` only when the tool tells you something definite, such as an alert that shows the action ran and was not blocked.

The **Expectations Expiration Manager** is a built-in integration of each tenant, listed with the collectors in :menu[Integrations]. One job of the platform runs every 60 seconds, the `collector.expectations-expiration-manager.interval` key, and goes through the tenants whose instance runs, one after the other: a failure in one tenant is logged and does not stop the others. With `collector.expectations-expiration-manager.enable=false`, its instance reads stopped and no expectation expires: an unanswered expectation stays pending until a collector answers it.

## The user of a collector

| Call | Capability |
| --- | --- |
| Register and stamp the last execution | **Manage tenant settings**, which allows creating and writing collectors |
| Create its security platform | **Manage security platforms** |
| Read expectations, write verdicts and traces | **Access assessment** to read, **Manage assessment** to write |

Give each collector a user of its own; the capabilities are in the [OpenAEV capabilities reference](/reference/openaev/capabilities/). A call the user's role does not allow answers 403; a 403 `TENANT_ACCESS_DENIED` means the user is not a member of the tenant in the path.

OpenAEV limits the rate of each user's calls by default: 300 a second on each endpoint (`openaev.ratelimit.authenticated-rps`, in the [openaev.ratelimit block](/reference/openaev/configuration/#openaev-ratelimit)). Collectors that share a user share that limit. A call above it gets a 429 whose `Retry-After` header gives the seconds to wait: send it again after that delay, rather than counting it as a failed run. A user of its own per collector also keeps one collector's bursts from slowing down another.

## How collectors are deployed

A collector runs as a container or a Python process, next to the tool it reads if needed: it only opens outbound connections, to OpenAEV and to the tool. Deploy it with [XTM Composer](/deploy/integrations/composer/) from :menu[Integrations], from a Docker image and an entry in the catalog, or [by hand](/deploy/integrations/manual/). The Filigran collectors take `OPENAEV_URL`, `OPENAEV_TOKEN`, `OPENAEV_TENANT_ID`, `COLLECTOR_ID`, `COLLECTOR_NAME`, `COLLECTOR_PLATFORM` (the type of security platform), `COLLECTOR_PERIOD` (an ISO 8601 duration such as `PT1M`) and `COLLECTOR_LOG_LEVEL`, plus the settings of the tool.

A collector deployed with XTM Composer is linked to its instance when it registers: the platform finds the instance whose configuration holds its `COLLECTOR_ID`, and keeps the link until the instance is deleted. While that instance is stopped, or asked to stop, the injects that run do not wait for the collector: their detection and prevention expectations get no pending result from it, and its period no longer raises their expiration time. When no other collector can answer them, OpenAEV creates these expectations already failed, with a score of 0, and their card reads **No automated security platform detected**. A logging expectation is not created at all in that case: with no collector to measure it, a **Not Logged** would say something nothing checked. A collector you run by hand has no instance, and counts as long as it registered with a security platform.

## What's next

- [Build an OpenAEV collector](/develop/build/collector/), a collector step by step.
- [Injectors](/develop/integration-model/injectors/), what produces the expectations a collector answers.
- [Expectations](/openaev/use/expectations/), how the results show to the validation engineer.
