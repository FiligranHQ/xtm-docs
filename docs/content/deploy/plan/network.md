---
title: Network and ports
description: The ports the XTM stack publishes, the internal addresses its services use to reach each other, and the outbound connections it makes.
doc_type: reference
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-12-30
sidebar_position: 6
---

This page lists the network side of the XTM stack as [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker) defines it: the ports it publishes on the host, the service names and ports the containers use to reach each other, who talks to whom, the public URLs, and the connections the stack makes to the outside. Use it to open a firewall, to check for port conflicts or to put the stack behind a reverse proxy.

::diagram{id=deploy-plan-network}

## Ports published on the host

xtm-docker starts the whole stack: every service below runs. Its only profile, `opensandbox`, publishes no port for the OpenSandbox server itself, but each sandbox the server starts for XTM One publishes two or three host ports between 40000 and 60000, on every interface unless `publish_host` is set in `infra/opensandbox.toml`. See [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

| Host port | Service | Container port | What it serves | Set in |
| --- | --- | --- | --- | --- |
| `OPENCTI_PORT`, `8080` by default | `opencti` | 8080 | OpenCTI web interface and GraphQL API | `.env` |
| 8081 | `openaev` | 8080 | OpenAEV web interface and API | `modules/openaev.yml`, with `OPENAEV_PORT` in `.env` |
| `XTM_ONE_PORT`, `8090` by default | `xtm-one` | 4000 | XTM One web interface and API | `.env` |
| `OPENCRQ_PORT`, `8082` by default | `opencrq` | 3002 | OpenCRQ web interface and API, over plain HTTP, or over HTTPS once `HTTP_SERVER__HTTPS_CERT__KEY` and `HTTP_SERVER__HTTPS_CERT__CRT` are set | `.env` |
| 9200 | `elasticsearch` | 9200 | Elasticsearch HTTP API | `infra/elasticsearch.yml` |
| 5672 | `rabbitmq` | 5672 | RabbitMQ, Advanced Message Queuing Protocol (AMQP) | `infra/rabbitmq.yml` |
| 15672 | `rabbitmq` | 15672 | RabbitMQ management interface and API | `infra/rabbitmq.yml` |
| 6379 | `redis` | 6379 | Redis | `infra/redis.yml` |
| 9000 | `rustfs` | 9000 | S3 API of RustFS | `infra/rustfs.yml` |
| Not published | `pgsql` | 5432 | PostgreSQL | |
| Not published | `opencrq` | 8444 | OpenCRQ health check, always over plain HTTP: readiness on `/health/ready` and on every other path, `/health` included, which the healthcheck of the container calls, and liveness on `/health/live`. See [Probe the health of OpenCRQ](/deploy/configure/opencrq/#probe-the-health-of-opencrq) | `HEALTHCHECK_HTTP_SERVER__PORT` in `modules/opencrq.yml` |
| Not published | `opencrq` | 14269 | OpenCRQ Prometheus endpoint, off by default | The Prometheus variables of the `opencrq` service: see [Observability metrics](/deploy/operate/metrics/) |

The host port of OpenAEV is written in `modules/openaev.yml` (`"8081:8080"`). To move it, replace the mapping in `docker-compose.override.yml`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes, and set `OPENAEV_PORT` to the same value: `OPENAEV_PORT` builds the public URL of OpenAEV, not the port mapping. To publish OpenAEV on port 8083, and set `OPENAEV_PORT=8083` in `.env`:

```yaml
services:
  openaev:
    ports: !override
      - "8083:8080"
```

Without `!override`, Docker Compose adds 8083 to 8081 instead of replacing it. OpenCTI, OpenCRQ and XTM One publish the port of their public URL, `OPENCTI_PORT`, `OPENCRQ_PORT` and `XTM_ONE_PORT`: behind a reverse proxy on port 443, bind them to local ports the same way, as [Configure the stack](/deploy/install/docker-compose/#configure-the-stack) does.

:::verify[See what your stack publishes]
```bash
docker compose ps --format '{{.Service}}\t{{.Ports}}'
```
Each running service is listed with its published ports, such as `0.0.0.0:6379->6379/tcp` for Redis.
:::

:::warning[The shared services are open on every interface]
xtm-docker publishes Elasticsearch, RabbitMQ, Redis and S3 storage on every network interface of the host. Elasticsearch runs with its security turned off (`xpack.security.enabled=false`) and Redis without a password. The modules reach these services on the internal network and do not need the published ports. On a host others can reach, remove the ports of these services in `docker-compose.override.yml` with `ports: !reset []`, or bind them to the local machine only with `ports: !override` and, for example, `"127.0.0.1:9200:9200"`. See [Harden the deployment](/deploy/operate/harden/#close-elasticsearch-and-redis-to-the-network).
:::

## Inside the stack

Every service is on one Docker network, `<COMPOSE_PROJECT_NAME>_default`: `xtm_default` with the `COMPOSE_PROJECT_NAME=xtm` of `.env.sample`. The containers reach each other by service name, so the public host names do not need to resolve inside Docker.

| Address | Reached by |
| --- | --- |
| `http://opencti:8080` | The OpenCTI worker and connectors, XTM Composer, XTM One, OpenAEV (on `/graphql`), and OpenCRQ once a tenant is connected to it |
| `http://openaev:8080` | The OpenAEV collectors and injectors, XTM Composer, XTM One, and OpenCRQ once a tenant is connected to it |
| `http://xtm-one:4000` | OpenCTI, OpenAEV, OpenCRQ |
| `http://opencrq:3002` | XTM One, and OpenAEV (on `/trpc`) |
| `elasticsearch:9200` | OpenCTI, OpenAEV |
| `rabbitmq:5672` | OpenCTI, OpenAEV, and the integrations and workers they give the address to |
| `rabbitmq:15672` | OpenCTI and OpenAEV, on the RabbitMQ management API |
| `redis:6379` | OpenCTI, XTM One and its worker |
| `rustfs:9000` | OpenCTI, OpenAEV, XTM One and its worker, OpenCRQ and the `opencrq-bucket-init` job. Only the backend of OpenCRQ reaches it: its files go to browsers through the OpenCRQ API |
| `pgsql:5432` | OpenAEV (database `openaev`) and the `openaev-db-init` job, XTM One and its worker (database `xtm_one`), the `xtm-one-db-init` job, OpenCRQ (database `opencrq`) and the `opencrq-db-init` job |

The containers XTM Composer starts join the same network: xtm-docker sets `OPENCTI__DAEMON__DOCKER__NETWORK_MODE` and `OPENAEV__DAEMON__DOCKER__NETWORK_MODE` to `${COMPOSE_PROJECT_NAME}_default`. An integration you run yourself must join it too, to reach its platform and RabbitMQ: see [Run an integration without XTM Composer](/deploy/integrations/manual/).

## Who talks to whom

| From | To | Address | Credential |
| --- | --- | --- | --- |
| OpenCTI | XTM One | `XTM__XTM_ONE_URL=http://xtm-one:4000` | `PLATFORM_REGISTRATION_TOKEN` |
| OpenAEV | XTM One | `OPENAEV_XTM_ONE_URL=http://xtm-one:4000` | `PLATFORM_REGISTRATION_TOKEN` |
| XTM One | OpenCTI | `OPENCTI_API_URL=http://opencti:8080` | |
| XTM One | OpenAEV | `OPENAEV_API_URL=http://openaev:8080` | |
| OpenCRQ | XTM One | `XTM_ONE__URL` | `PLATFORM_REGISTRATION_TOKEN` |
| XTM One | OpenCRQ | `OPENCRQ_API_URL=http://opencrq:3002` | |
| OpenAEV | OpenCRQ | `openaev.xtm.opencrq.api-url`, `http://opencrq:3002/trpc` | `OPENCRQ_ADMIN_TOKEN` |
| OpenAEV | OpenCTI | `openaev.xtm.opencti.api-url`, `http://opencti:8080/graphql` | `OPENCTI_ADMIN_TOKEN` |
| OpenCRQ | OpenCTI, for one tenant | `CONNECTORS__OPENCTI__<tenant>__URL`, such as `http://opencti:8080` | `CONNECTORS__OPENCTI__<tenant>__TOKEN` |
| OpenCRQ | OpenAEV, for one tenant | `CONNECTORS__OPENAEV__<tenant>__URL`, such as `http://openaev:8080` | `CONNECTORS__OPENAEV__<tenant>__TOKEN` |
| XTM Composer | OpenCTI and OpenAEV | `http://opencti:8080`, `http://openaev:8080` | `OPENCTI_ADMIN_TOKEN`, `OPENAEV_ADMIN_TOKEN` |
| XTM Composer | The container engine of the host, Docker or Podman | The socket of `CONTAINER_ENGINE_SOCKET`, such as `/var/run/docker.sock`, mounted in the container as `/var/run/docker.sock` | |
| Worker and connectors | OpenCTI | `OPENCTI_URL=http://opencti:8080` | `OPENCTI_ADMIN_TOKEN`; the export connectors take `CONNECTOR_EXPORT_FILE_STIX_TOKEN`, `_CSV_TOKEN` and `_TXT_TOKEN` when set |
| Collectors and injectors | OpenAEV | `OPENAEV_URL=http://openaev:8080` | `OPENAEV_ADMIN_TOKEN` |

By default, OpenCTI makes no call to OpenAEV: the OpenAEV entry of its product switcher is a link to `XTM__OPENAEV_URL`, the public URL of OpenAEV. xtm-docker also sets `XTM__OPENAEV_API_URL=http://openaev:8080` and `XTM__OPENAEV_TOKEN` on `opencti`, which OpenCTI does not read. See [Link OpenCTI and OpenAEV](/deploy/configure/connect-modules/#link-opencti-and-openaev).

OpenCTI connectors and OpenAEV injectors also connect to RabbitMQ, with the host name, port and credentials their platform gives them when they register: `rabbitmq` and `5672` in xtm-docker. If an integration runs where that name does not resolve, it cannot reach the queue.

OpenCRQ reaches OpenCTI and OpenAEV with the address and token set for each of its tenants on the `opencrq` service. xtm-docker sets them for its first tenant, `Default`; [Configure OpenCRQ](/deploy/configure/opencrq/#connectors-of-each-tenant) lists the variables. It does not only read through that link: at each start, it creates in OpenCTI the Live Stream `OpenCRQ threat feed`, or brings it up to date. While the tenant is not connected to OpenCTI, because OpenCTI was not up yet or its token lacked a right, OpenCRQ tries again every 5 minutes, without a restart. See [Link OpenCRQ to OpenCTI and OpenAEV](/deploy/configure/connect-modules/#link-opencrq-to-opencti-and-openaev) for what its token needs.

XTM Composer controls Docker on the host through its socket. Treat access to the `xtm-composer` container like access to the host.

## Public URLs

Browsers, and the links one platform shows to another, use the public URL of each platform. xtm-docker builds it from three variables per platform:

| Platform | Variables | Default | Passed to the platform as |
| --- | --- | --- | --- |
| OpenCTI | `OPENCTI_EXTERNAL_SCHEME`, `OPENCTI_HOST`, `OPENCTI_PORT` | `http://localhost:8080` | `APP__BASE_URL`, `OPENAEV_XTM_OPENCTI_URL` on OpenAEV and `XTM__OPENCTI_URL` on OpenCRQ |
| OpenAEV | `OPENAEV_EXTERNAL_SCHEME`, `OPENAEV_HOST`, `OPENAEV_PORT` | `http://localhost:8081` | `OPENAEV_BASE-URL`, and `XTM__OPENAEV_URL` on OpenCTI and OpenCRQ |
| XTM One | `XTM_ONE_EXTERNAL_SCHEME`, `XTM_ONE_HOST`, `XTM_ONE_PORT` | `http://localhost:8090` | `BASE_URL` and `FRONTEND_URL`, on `xtm-one` and `xtm-one-worker` |
| OpenCRQ | `OPENCRQ_EXTERNAL_SCHEME`, `OPENCRQ_HOST`, `OPENCRQ_PORT` | `http://localhost:8082` | `XTM_ONE__PLATFORM_URL` on `opencrq`, `XTM__OPENCRQ_URL` on OpenCTI, `OPENAEV_XTM_OPENCRQ_URL` on OpenAEV |

OpenCRQ links to OpenCTI and OpenAEV with the public URL each of them gives itself: in its product switcher, and from the findings and threats it shows. OpenCRQ reads that URL at the connector's address, with the connector's token: the `platform_url` of OpenCTI's settings, and the `platform_base_url` of OpenAEV's `GET /api/settings`. In xtm-docker, these are the `APP__BASE_URL` of OpenCTI and the `OPENAEV_BASE-URL` of OpenAEV. When OpenCRQ cannot read it, it links to the connector's address, such as `http://opencti:8080`, and asks again a minute later. A browser outside Docker does not reach that address. xtm-docker still sets `XTM__OPENCTI_URL` and `XTM__OPENAEV_URL` on the `opencrq` service: OpenCRQ no longer reads them.

The public URL is also the identity each module signs its requests to the others with. XTM One also accepts tokens addressed to its internal URL: xtm-docker sets `XTM_AUTH_ACCEPTED_AUDIENCES=http://xtm-one:4000`.

To sign a user in to OpenCRQ, the browser goes to the public URL of XTM One, its `BASE_URL`, while OpenCRQ exchanges the code for the user's token and reads the signing keys of XTM One at `XTM_ONE__URL`, `http://xtm-one:4000` in xtm-docker.

To publish the platforms over TLS behind a reverse proxy, set the scheme to `https` together with the host and the port, for example `OPENCTI_EXTERNAL_SCHEME=https`, `OPENCTI_HOST=opencti.example.com` and `OPENCTI_PORT=443`. See [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

OpenCRQ must be opened over HTTPS, at any host but `localhost` or a loopback address. Opened over plain HTTP elsewhere, its page stays blank, and OpenCRQ logs `OpenCRQ was opened at http://…: it must be served over HTTPS`, at most once per address every 5 minutes. A reverse proxy that terminates TLS in front of OpenCRQ must send `X-Forwarded-Proto: https`. OpenCRQ can also serve HTTPS on port 3002 itself, with `HTTP_SERVER__HTTPS_CERT__KEY` and `HTTP_SERVER__HTTPS_CERT__CRT`: a plain HTTP request on that port then gets a `308` redirect to the same address over `https`. Every internal address of OpenCRQ must then start with `https://` too, such as `OPENCRQ_API_URL` on XTM One. See [HTTP and processes](/deploy/configure/opencrq/#http-and-processes) in Configure OpenCRQ.

OpenCRQ answers on `/trpc` and `/api/` with `Cache-Control: no-store`, so a browser or a caching proxy in front of it stores none of these answers. A route that sets its own header keeps it: the base map files under `/api/maps/` are kept a day by the browser (`private, max-age=86400`).

## Outbound connections

| From | To | Set by |
| --- | --- | --- |
| OpenCTI | Your mail server, on port 25 | `SMTP_HOST`. The port is written in `modules/opencti.yml` (`SMTP__PORT=25`) |
| OpenCTI | The servers your users point it to: CSV, JSON, RSS and TAXII feeds, webhook notifiers, synchronizers | The URL each user enters in OpenCTI |
| OpenCTI | XTM Hub, `https://hub.filigran.io` by default. Every hour, it checks that XTM Hub answers, whether the platform is connected to it or not, then checks the registration of a connected platform | `XTM__XTMHUB_URL`, or `XTM__XTMHUB_API_OVERRIDE_URL` when the platform reaches XTM Hub at another address than browsers do. xtm-docker sets neither. `HUB_REGISTRATION_MANAGER__ENABLED=false` on the `opencti` service turns the hourly requests off. See [Connect to XTM Hub](/opencti/configure/xtm-hub/) |
| OpenAEV | Your mail server | `SMTP_HOST` and `SMTP_PORT` |
| OpenAEV | Your IMAP server, when `OPENAEV_MAIL_IMAP_ENABLED=true` | `IMAP_HOST` and `IMAP_PORT`, `993` in `.env.sample` |
| Docker on the host | Docker Hub, to download every image of the stack, Elasticsearch included | The `image` of each service |
| Docker on the host, asked by XTM Composer | The registry of each integration image XTM Composer deploys, to pull it | See [Pull integrations from a private registry](/deploy/integrations/private-registry/) |
| XTM Composer, from its own container | The registry of each integration on a moving tag (`latest`, `rolling` or no tag), over HTTPS: `registry-1.docker.io` and `auth.docker.io` for Docker Hub. For each running integration, as soon as it sees it and then every 600 seconds, it reads which image the tag points to, and redeploys the integration when that image changed. A registry served over plain HTTP cannot be read this way | `MANAGER__IMAGE_UPDATE_INTERVAL`, `600` by default, which xtm-docker does not set. `0` turns these requests off. Behind a proxy, `HTTPS_PROXY` and `NO_PROXY` of the `xtm-composer` container apply: see [Reach the registry](/deploy/integrations/proxy/#reach-the-registry) |
| OpenCRQ | The public CVE sources: `services.nvd.nist.gov` (NIST NVD), `cveawg.mitre.org` (the CVE records of MITRE, which the NIST NVD sync reads for the vendor's remediation), `api.first.org` (FIRST EPSS) and `www.cisa.gov` (CISA KEV). A blocked `cveawg.mitre.org` fails no run: the CVEs only get no vendor remediation | A tenant administrator, who turns each source on in **Integrations**: see [How CVE sources weigh your vulnerabilities](/opencrq/use/sources/vulnerability-sources/#turn-them-on) |
| OpenCRQ | `raw.githubusercontent.com`, for the default threats it loads | `CONNECTORS__DEFAULT_THREATS__DATASET_URL` points it to a mirror, or, empty, turns the default threats off. See the [OpenCRQ configuration](/reference/opencrq/configuration/#connectors) |
| OpenCRQ | `telemetry.ocrq.filigran.io`, over HTTPS, for the anonymous usage telemetry. Only the process that runs the jobs sends it, the `worker`, or the single process: one export every 6 hours per installation, whatever the number of processes | On by default. `TELEMETRY__USAGE__ENABLED=false` on the `opencrq` service turns it off, for every process: it cannot be set for one process. See [Check or stop the usage telemetry sent to Filigran](/opencrq/administer/telemetry/) |
| OpenCRQ | `login.microsoftonline.com` and `graph.microsoft.com` for Microsoft Defender, `public-api.drata.com` by default for Drata, or the regional API of the Drata account, such as `public-api.eu.drata.com`, for a tenant connected to them | The variables of each tenant: see [Configure OpenCRQ](/deploy/configure/opencrq/#connectors-of-each-tenant) |
| OpenCRQ | An OpenCTI or an OpenAEV outside the stack, for a tenant connected to it | `CONNECTORS__OPENCTI__<tenant>__URL`, `CONNECTORS__OPENAEV__<tenant>__URL` |
| OpenCRQ | Your OpenTelemetry collector, over gRPC (port 4317 in the usual examples), and your Pyroscope server, over HTTP (port 4040), when you turn them on | The observability variables of the `opencrq` service: see [Observability metrics](/deploy/operate/metrics/) |
| XTM One, from 1.261230.0 | `www.cisa.gov`, for the CISA Known Exploited Vulnerabilities (KEV) catalog, and `api.first.org`, for the FIRST EPSS scores, over HTTPS. For CTEM, XTM One calls them for a CVE signal whose score the exposure policy needs and no connected module holds, and sends the CVE IDs of that signal to FIRST. The **Vulnerability Intelligence** integration and the reads of Microsoft Defender findings call them too, as in earlier versions, and send FIRST the CVE IDs they score. XTM One keeps the KEV catalog for 6 hours, and asks a source that did not answer again only 10 minutes later. When they are blocked, no score comes from them, and **Hold signals with no score** decides: see [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) | Always on: no variable turns these calls off. The proxy of XTM One applies, `HTTPS_PROXY` and `NO_PROXY`, or `OUTBOUND_HOST_PROXIES` for one host: see [Reach chosen hosts through their own proxy](/deploy/configure/xtm-one/#reach-chosen-hosts-through-their-own-proxy) |
| XTM One, from 1.261230.0 | Its own public URL, `/api/oauth/client-metadata.json` under its `BASE_URL`, when `BASE_URL` is on HTTPS. Before it connects to a remote MCP server that accepts a client metadata document, XTM One reads that document back, directly from its container, without `HTTPS_PROXY` | `BASE_URL`, built from the `XTM_ONE_*` variables of `.env`: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) |

OpenAEV and XTM One also reach XTM Hub: see [Connect a tenant to XTM Hub](/openaev/administer/xtm-hub/) and [Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/).

:::only{opencti=">=7.261127"}
### Block the destinations on your internal network

OpenCTI checks the address that the feeds, webhooks and synchronizers of its users resolve to, at each connection, redirects included. Behind an HTTP proxy, it checks the addresses it resolves itself, and leaves a host it cannot resolve to the proxy. An address outside the public unicast ranges (loopback, private, link-local and the other reserved ranges) is internal. By default, OpenCTI only logs a warning, once per destination, and xtm-docker keeps that default. To refuse these requests, set on the `opencti` service:

```yaml
services:
  opencti:
    environment:
      - OUTBOUND_REQUESTS__BLOCK_INTERNAL_DESTINATIONS=true
      - OUTBOUND_REQUESTS__ALLOW_LIST=10.20.0.0/16,feeds.example.com
```

A blocked feed, webhook or synchronizer fails with an error that names the host and the setting to change. `OUTBOUND_REQUESTS__ALLOW_LIST` lets internal destinations through: a comma-separated list of CIDR ranges, IP addresses, host names and domains written `*.example.com`. An entry that is none of them stops OpenCTI at start. The links OpenCTI opens itself, to XTM One, OpenAEV, OpenCRQ, XTM Hub and the RabbitMQ management API, are not checked.
:::

Each integration also connects to the systems it works with. Its own documentation says which.

## What's next

- [The XTM stack](/deploy/plan/architecture/): the modules and the shared services.
- [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).
- [Connect the modules to each other](/deploy/configure/connect-modules/).
- [Harden the deployment](/deploy/operate/harden/).
