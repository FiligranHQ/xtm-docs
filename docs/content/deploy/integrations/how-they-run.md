---
title: How integrations run
description: How connectors, collectors, injectors and executors run next to OpenCTI and OpenAEV, how they reach their platform, and which ones xtm-docker always starts.
doc_type: explanation
products:
  - opencti
  - openaev
  - composer
personas: [platform-engineer, admin]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/connectors/
---

An integration is a small program that connects OpenCTI or OpenAEV to another system: it imports or exports data, enriches it, or runs actions. Most integrations run as their own container next to the platform. This page explains how they run, how they reach their platform, and which ones the XTM stack starts by default, so you can choose how to run yours.

## Four kinds of integration

| Kind | Platform | What it does | How it is built |
| --- | --- | --- | --- |
| Connector | OpenCTI | Imports, enriches, streams or exports threat intelligence | [Connectors](/develop/integration-model/connectors/) |
| Collector | OpenAEV | Reads detection and prevention results, or reference data, from a security tool or a source | [Collectors](/develop/integration-model/collectors/) |
| Injector | OpenAEV | Runs injects: sends emails, runs scans, calls other tools | [Injectors](/develop/integration-model/injectors/) |
| Executor | OpenAEV | Deploys and runs OpenAEV agents on endpoints | [Executors](/develop/integration-model/executors/) |

The catalog of available integrations is the [XTM Hub integrations library](https://hub.filigran.io/cybersecurity-solutions/open-cti-integrations). Each platform also shows its own catalog: :menu[Integrations], **Available** tab (:menu[Data > Ingestion > Connectors catalog] before 7.260811) in OpenCTI, **Integrations**, **Available** tab in OpenAEV.

### Built-in and external

Some integrations live inside the platform and need no container of their own:

- OpenAEV embeds some injectors, such as email and media pressure. The email injector sends through the mail server you set in the platform configuration. Others ship with the platform, such as OVHCloud SMS Platform, but you deploy them from **Integrations**, **Available** tab, with their settings.
- OpenAEV runs its own agent natively. The executors of endpoint security products, such as Tanium or CrowdStrike Falcon, are built in too: you deploy them from **Integrations**, **Available** tab, with their settings, and OpenAEV runs them itself.
- OpenAEV runs two collectors of its own, **Expectations Expiration Manager** and **Expectations Vulnerability Manager**: see [Collectors](/openaev/use/collectors/).
- OpenAEV runs its own secrets provider, `Local Secrets Provider`, which stores the credentials of your simulations in the platform, without an external secrets manager. Every tenant has it, and it cannot be deleted.

Everything else is external: a program, usually in Python, published as a Docker image (`opencti/connector-*`, `openaev/collector-*`, `openaev/injector-*`), that you run yourself or let XTM Composer run for you.

## How an integration reaches its platform

Every external integration needs two settings to reach its platform, plus an identity of its own:

| Setting | OpenCTI connector | OpenAEV collector or injector |
| --- | --- | --- |
| Platform URL | `OPENCTI_URL` | `OPENAEV_URL` |
| API token | `OPENCTI_TOKEN` | `OPENAEV_TOKEN` |
| Unique ID, a UUIDv4 | `CONNECTOR_ID` | `COLLECTOR_ID` or `INJECTOR_ID` |
| Display name | `CONNECTOR_NAME` | `COLLECTOR_NAME` or `INJECTOR_NAME` |

At start, the integration registers with the platform through its API, with its token. An OpenAEV collector then only calls that API. An OpenCTI connector and an OpenAEV injector also get the address and credentials of RabbitMQ from the platform:

- An OpenCTI connector pushes the STIX 2.1 bundles it produces to its RabbitMQ queue, and the OpenCTI workers write them into the platform. Enrichment and export connectors also receive their jobs from RabbitMQ.
- An OpenAEV injector receives its work through RabbitMQ in the same way.

::diagram{id=deploy-integrations-how-they-run}

So a connector or an injector must reach two things on the network: the platform URL you give it, and RabbitMQ at the host name and port the platform hands out. A collector needs the platform URL only. In the XTM stack, both are on the Docker network of the deployment (`xtm_default` with the default `COMPOSE_PROJECT_NAME=xtm`), as `http://opencti:8080`, `http://openaev:8080` and `rabbitmq:5672`. A connector that cannot reach RabbitMQ can talk to OpenCTI over HTTP only: see [Run an integration without XTM Composer](/deploy/integrations/manual/).

The token decides what the integration can do. OpenCTI recommends one user per connector, in the `Connectors` group. OpenAEV integrations can share an administrator token. OpenAEV limits each user to 300 requests a second on each endpoint of its API, by default (`openaev.ratelimit.authenticated-rps`): the integrations that share a token share that limit, and a request above it gets HTTP 429. The details are in [Run an integration without XTM Composer](/deploy/integrations/manual/#create-a-token).

## How EDR executors send the payload

The executors of CrowdStrike Falcon, Microsoft Defender for Endpoint, Palo Alto Cortex, SentinelOne and Tanium run inside OpenAEV, with no container of their own. For each inject, OpenAEV calls the API of the endpoint detection and response (EDR) product to run a script on each targeted Windows, Linux or macOS endpoint, and that script starts the OpenAEV implant. So these executors need OpenAEV to reach the EDR API, not the endpoints. How to set each one up is in [Choose between the OpenAEV agent and your EDR](/openaev/use/executors/).

OpenAEV sends the actions of an inject in batches, one batch every 5 seconds, or every minute for Microsoft Defender for Endpoint, whose API allows fewer calls. Inside a batch, the rules are:

- **One action at a time per endpoint.** An endpoint gets its next action once the previous one is sent. SentinelOne and Microsoft Defender for Endpoint run one script or one Live Response session per device, so with them the next action waits until the EDR reports that the previous one ended. OpenAEV asks every 30 seconds.
- **A busy endpoint is tried again.** When the EDR API answers that it is rate limited (HTTP 429), or Microsoft Defender for Endpoint already has a Live Response session open on the device, OpenAEV tries again every 30 seconds. After 2 minutes of tries, OpenAEV adds a trace to the agent on the inject, without ending it: `Waiting: the device is busy, the payload is sent once it is free (Microsoft Defender for Endpoint: another session is open on the device)`. The reason in brackets is `rate limited (HTTP 429)` when the EDR API limits the calls.
- **An inject queued behind another action is told it waits.** An inject whose action waits for the same device, behind an action tried again or one that SentinelOne or Microsoft Defender for Endpoint still runs, gets the same trace once it has waited 2 minutes. Behind a running action, the trace has no reason in brackets.
- **Actions left open are cancelled first.** Before each send to Microsoft Defender for Endpoint, OpenAEV cancels the Live Response actions left open on the device for more than 30 minutes, by default: a pending one whoever started it, one in progress only when OpenAEV started it. `EXECUTOR_MDE_REQUESTOR` tells the sessions of OpenAEV from those of an analyst: see [Clear the Live Response sessions left open](/openaev/use/executors/mde/#clear-the-live-response-sessions-left-open).
- **The inject execution threshold bounds the tries.** OpenAEV stops trying, and stops waiting for an action to end, one minute before the execution threshold of the inject runs out, or at half of it when it is under two minutes. That threshold is the inject's own **Execution threshold (minutes)**, else the default of its injector contract, else the **Inject execution threshold** of :menu[Settings > Parameters]. With the platform's default of 10 minutes, OpenAEV tries for 9 minutes. The cleanup of the implants follows the platform's value. See [Set how long an inject waits for its result](/openaev/use/injects/#set-how-long-an-inject-waits-for-its-result) and [Tune inject execution and agents](/openaev/administer/parameters/#tune-inject-execution-and-agents).
- **On Linux and macOS, the script ends with the implant.** The EDR action ends as soon as the payload has run, so the next action for the same endpoint does not wait for the time limit.

When OpenAEV is sure that a payload did not leave, it ends the agent on the inject with an **ERROR** execution trace, so the inject's result says why instead of waiting for the timeout. The agent counts as failed (see [Trace statuses](/openaev/use/injects/status/#trace-statuses)):

| Message of the trace | What happened |
| --- | --- |
| `The payload could not be sent before the inject execution threshold` | The endpoint stayed busy until the time limit. When the EDR refused the last send, the message ends with the executor and the reason, such as `(Microsoft Defender for Endpoint: another session is open on the device)` or `(CrowdStrike: rate limited (HTTP 429))`. When another session holds the device, the injects waiting behind it on the same device whose own time limit has passed end with the same trace. While SentinelOne or Microsoft Defender for Endpoint still runs an earlier action on the device, OpenAEV checks the injects queued behind it every 30 seconds: those past their own time limit end with the message followed by `(the device is saturated, 3 waiting for it)`, the number of actions waiting for the device |
| `The payload could not be sent: the EDR API cannot be reached (connection refused)` | OpenAEV could not reach the EDR API. The reason can also be `connection timed out`, `no route to host`, `unknown host` or `TLS handshake failed`. The endpoints left in the batch get the same trace at once |
| `The payload could not be sent: CrowdStrike refused the call (HTTP 403)` | The EDR refused the call, with an HTTP 4xx status or an error in its answer, or refused the credentials of the executor: `authentication failed (HTTP 401)`. The text after `could not be sent:` starts with the name of the executor, then what OpenAEV saw: the HTTP status or the EDR's error code, never the text of the EDR's answer |
| `SentinelOne ended the action without running the payload (expired)` | The EDR ended the action without running the script: SentinelOne with `failed`, `canceled` or `expired`, Microsoft Defender for Endpoint with `Failed`, `TimeOut` or `Cancelled` |
| `Microsoft Defender for Endpoint did not start the action before the inject execution threshold, OpenAEV asked to cancel it` | Microsoft Defender for Endpoint still held the action as `Pending` when the time limit came, so OpenAEV asked it to cancel the action |
| `The executor stopped before the payload was sent` | The executor was stopped while actions were still waiting to be sent |

An EDR that answers a send with a server error (HTTP 5xx) leaves no trace: the payload may still run, so the report of the implant, or the inject's timeout, decides. A server error at login, or when CrowdStrike opens its session on the device, comes before anything is sent: the agent ends in error, with `authentication failed (HTTP 503)` or `cannot open a session on the device`. OpenAEV calls an EDR API with 10 seconds to connect, 60 seconds for the answer to a send, and 5 minutes for the lists of devices.

:::example[Find why the booking servers did not run an inject]
The Velvet Harbor simulation targets Grand Meridian's booking database servers through the SentinelOne executor. One inject ends in **Error** on every server. Its execution traces read `The payload could not be sent: the EDR API cannot be reached (unknown host)`. The OpenAEV container cannot resolve the SentinelOne console `euce1-meridian.sentinelone.net`. The platform engineer adds the console's host to the DNS servers of the deployment, and the next inject reaches the servers.
:::

## Three ways to run integrations

| Way | What you do | When to choose it |
| --- | --- | --- |
| [XTM Composer](/deploy/integrations/composer/) :ee[] | Deploy, start, stop and configure integrations from the platform interface. XTM Composer runs the containers | Most deployments with a license |
| The default integrations of xtm-docker | Nothing: they are part of the stack | The integrations every platform needs, always started with the stack |
| [By hand](/deploy/integrations/manual/) | Add a service to a Compose file, or run the Python program | An integration that is not in the catalog, or a deployment without Enterprise Edition |

You can combine them: the default integrations run as Compose services while XTM Composer runs the ones you add later.

### How integrations get new images

An image on a moving tag (`latest`, `rolling`, or no tag) changes when its publisher pushes a new build under the same tag. An image on a version, such as `opencti/connector-mitre:7.261030.1`, or on a `@sha256:` digest, stays the one you deployed. Who fetches the new build depends on how the integration runs:

- XTM Composer redeploys an integration on a moving tag when the tag points to a new image. While the integration runs, XTM Composer reads the digest of its tag in the registry, then again every 10 minutes by default (`manager.image_update_interval`, `0` turns it off). On Docker, Podman, Docker Swarm and Portainer, it pulls the new image before it redeploys: when the pull fails, the running integration stays. On Kubernetes, it points the Deployment to the new digest and the cluster pulls: the previous pod keeps running until the new one starts. The catalog of an OpenAEV release names each integration image on the version of that release, and the OpenCTI catalog on a version too: XTM Composer never looks them up. An OpenAEV image built between releases names them on `rolling`, so they follow each new build. See [Configure XTM Composer](/deploy/integrations/configure-composer/#xtm-composer-itself).
- The default integrations of xtm-docker run on the version of their platform, such as `openaev/collector-mitre-attack:3.261207.1` next to `openaev/platform:3.261207.1`, pinned in the Compose files of `modules/`. `git pull` brings the new versions, and `docker compose up -d --remove-orphans` downloads them and updates the integrations with their platform: see [Upgrade](/deploy/upgrade/).
- An integration you run by hand keeps its image until you pull and start it again.

## The default integrations of xtm-docker

[FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker) always starts these integrations with the stack: they are defined next to their platform, in `modules/opencti.yml` and `modules/openaev.yml`. Each one runs as a Compose service with `restart: always`, starts once its platform is healthy, and is given the admin token of its platform (`OPENCTI_ADMIN_TOKEN` or `OPENAEV_ADMIN_TOKEN` in `.env`), unless one of the cases below applies. Its ID is in `.env` too.

::::tabs
:::tab[OpenCTI connectors]
| Service | What it does |
| --- | --- |
| `connector-export-file-stix` | Exports data as STIX 2.1 |
| `connector-export-file-csv` | Exports data as CSV |
| `connector-export-file-txt` | Exports data as plain text |
| `connector-import-file-stix` | Imports STIX 2.1 bundles |
| `connector-import-document` | Imports PDF, HTML and text documents and extracts their knowledge |
| `connector-import-file-yara` | Imports YARA rules |
| `connector-analysis` | Analyzes PDF, HTML and text documents |
| `connector-import-external-reference` | Imports the content of external references |
| `connector-opencti` | Loads the OpenCTI datasets: marking definitions, identities, locations |
| `connector-mitre` | Loads MITRE ATT&CK |

The import, analysis and dataset connectors (`connector-import-*`, `connector-analysis`, `connector-opencti`, `connector-mitre`) set `CONNECTOR_AUTO_CREATE_SERVICE_ACCOUNT=true`, with a confidence level of 100, 75 for `connector-mitre`. At start, each one creates a service account named `[C] <connector name>` in the `Connectors` group, then runs with its token instead of the admin token. When no group is named `Connectors`, renamed or deleted, the connector creates no account and runs with the admin token.

The Python helper (pycti) inside the connector image creates that account. At every later start, it removes the token named `Connector auto generated token` and creates a new one, so the account keeps one token. With pycti 7.261223 or later, the first start creates the account and runs at once. With an earlier pycti, such as the 7.261207.0 connector images xtm-docker pins, the first start stops with `KeyError: 'name'` once the account exists. Compose restarts the connector, and the second start runs with the account.

The three export connectors keep a token of their own: an export connector acts as the user who asked for the export, and only an account with **Bypass all capabilities** can do so. Give each one the token of a service account in a group that has it, such as Administrators, in `CONNECTOR_EXPORT_FILE_STIX_TOKEN`, `CONNECTOR_EXPORT_FILE_CSV_TOKEN` and `CONNECTOR_EXPORT_FILE_TXT_TOKEN` of `.env`. Left empty, as in `.env.sample`, they use the admin token.
:::
:::tab[OpenAEV collectors and injectors]
| Service | Kind | What it does |
| --- | --- | --- |
| `collector-mitre-attack` | Collector | Loads MITRE ATT&CK attack patterns |
| `collector-openaev` | Collector | Loads the OpenAEV datasets |
| `collector-atomic-red-team` | Collector | Loads the Atomic Red Team tests |
| `collector-nvd-nist-cve` | Collector | Loads CVEs from the NVD. Set `COLLECTOR_NVD_NIST_CVE_API_KEY` in `.env`: optional, recommended |
| `injector-nmap` | Injector | Runs Nmap network scans |
| `injector-nuclei` | Injector | Runs Nuclei vulnerability scans |
:::
::::

## See them run

Each platform lists the integrations that registered with it, managed by XTM Composer or not:

- OpenCTI: :menu[Integrations], **Deployed** tab (:menu[Data > Ingestion > Monitoring] before 7.260811) shows each connector, its status and the messages waiting in its RabbitMQ queue.
- OpenAEV: **Integrations**, **Active** tab shows each collector, injector, executor and secrets provider and its status. A built-in integration that runs as an instance shows the status of that instance: the **Expectations Expiration Manager** reads **Stopped** when the platform configuration sets `collector.expectations-expiration-manager.enable` to `false`, and **Running** otherwise.

:::only{opencti=">=7.261210"}
An OpenCTI connector reports its errors to the platform with its heartbeat, and they show in the health of the integration: see [Spot an integration that stops working](/opencti/use/ingest/connectors/#spot-an-integration-that-stops-working). A connector whose catalog entry says it reports its errors shows an icon next to its name, with the tooltip **This connector reports its errors to OpenCTI**: in the **Available** tab, and in the **Deployed** tab once XTM Composer deploys it.

With the Python helper (pycti) of 7.261210 or later, a connector that listens to its queue, such as an enrichment, import or export connector, or to a live stream, also reports the exceptions its processing raises:

- A connector that listens to its queue closes the work of the message in error, with the text of the exception, reports the error at its next heartbeat, and goes on with the next message.
- A stream connector reports the exception. An exception that carries a criticity of 30 or less is logged, and the connector goes on with the next event. Any other exception, a plain Python exception included, stops the stream as in earlier versions, once a last heartbeat has sent the error.

Each of these errors is sent by one heartbeat only. OpenCTI keeps the errors a heartbeat sends for 10 minutes, unless a later heartbeat sends other errors.
:::

:::only{opencti=">=7.261224"}
A scheduled connector, such as an external import connector, logs `Connector run raised an exception` when its run raises. With pycti 7.261224 or later, a run whose exceptions all carry a criticity under 40 logs it as a warning, not an error, and no longer counts it in the `errors_total` metric of the connector. Such a run still reports its errors to OpenCTI with the heartbeat, and still counts as a successful run. An exception without a criticity, such as a plain Python exception, is still logged as an error and counted.
:::

From the host, the containers of the default integrations are Compose services:

```bash
docker compose ps --format '{{.Service}} {{.Status}}' | grep -E '^(connector|collector|injector)-'
```

:::verify
Each default integration is `Up`. A container that keeps restarting cannot reach its platform: run `docker compose logs <service>` to see why.
:::

## What's next

- [XTM Composer](/deploy/integrations/composer/), to run integrations from the platform interface.
- [Run an integration without XTM Composer](/deploy/integrations/manual/), for Docker and Python deployments, networking and tokens.
- [Integration model](/develop/integration-model/), to build your own integration.
