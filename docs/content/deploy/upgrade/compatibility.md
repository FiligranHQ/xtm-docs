---
title: Compatibility matrix
description: The OpenCTI, OpenAEV, XTM One, OpenCRQ and XTM Composer versions documented together, the version constraints between them, and the minimum versions of the shared services.
doc_type: reference
products:
  - suite
  - opencti
  - openaev
  - xtm-one
  - opencrq
  - composer
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-12-31
---

This page ties the versions of the XTM modules together: the releases the documentation describes as one platform, the constraints that the [breaking changes](/deploy/upgrade/breaking-changes/) set between modules, and the versions of the shared services each platform needs. It lists only what has been checked: a pair of versions that is not here is not known to be incompatible, only not documented.

## Versions documented together

The documentation, and the stack its screenshots are taken from, run these versions together:

| Module | Version | Image |
| --- | --- | --- |
| OpenCTI | 7.261229.0 | `opencti/platform:7.261229.0` |
| OpenAEV | 3.261230.0 | `openaev/platform:3.261230.0` |
| XTM One | 1.261231.0 | `xtmone/platform:1.261231.0` |
| OpenCRQ | 0.261231.0 | `filigran/opencrq:0.261231.0` |
| XTM Composer | 3.261127.0 | `filigran/xtm-composer:3.261127.0`, or `filigran/xtm-composer:3.261127.0-fips` for FIPS 140-3 |

The OpenCTI LTS lines, [7.260811-lts and 7.260309-lts](/deploy/upgrade/lifecycle/#supported-lts-lines), are documented for OpenCTI alone: no OpenAEV or XTM One version is documented with them.

## Constraints between modules

::diagram{id=deploy-upgrade-compatibility}

| When you run | You need | Source |
| --- | --- | --- |
| OpenCTI 7.260224.0 or later | XTM Composer 2 or later, for the new token management and the JSON Web Token (JWT) authentication of OpenCTI 7 | [OpenCTI 7.260224.0](/deploy/upgrade/breaking-changes/#opencti-7-260224-0) |
| OpenCTI 7.260224.0 or later, connected to OpenAEV | OpenAEV 2.2 or later | [OpenCTI 7.260224.0](/deploy/upgrade/breaking-changes/#opencti-7-260224-0) |
| OpenAEV 2.2.0, connected to OpenCTI | OpenCTI 7. OpenAEV 2.2.1 and later work with older OpenCTI versions again | [Scenario generation from OpenCTI security coverage](/deploy/upgrade/breaking-changes/openaev/2-2-0-security-coverage/) |
| OpenAEV 2.3.4 or later | Collectors, injectors, OpenAEV agents and custom integrations released for OpenAEV 2.3.4 or later | [CSRF token enforcement](/deploy/upgrade/breaking-changes/openaev/2-3-4-csrf-token-enforcement/) |
| XTM Composer 3.261120.0 or later, with `MANAGER__IMAGE_TAG_SUFFIX` set, as in its FIPS image (`-fips`) | Integrations published with that tag, for every platform XTM Composer serves. OpenAEV publishes no FIPS images: an integration without the tag is not deployed | [Configure XTM Composer](/deploy/integrations/configure-composer/) |
| XTM Composer 3.261120.0 or later, serving OpenAEV on Kubernetes, Docker Swarm or Portainer from a private registry | The registry in the `openaev` block, `OPENAEV__DAEMON__REGISTRY__*`: these engines no longer read the `opencti` block for OpenAEV | [Pull integrations from a private registry](/deploy/integrations/private-registry/) |
| XTM Composer 3.261021.1 or earlier, after a rollback from 3.261120.0 | Nothing more: 3.261120.0 keeps the `opencti-manager`, `opencti-connector-id` and `opencti-platform` labels and `OPENCTI_CONFIG_HASH` next to its `xtm-*` keys, so an older XTM Composer still recognizes the integrations | [XTM Composer architecture](/deploy/integrations/architecture/) |
| XTM Composer 3.261120.0 or earlier on Kubernetes or Docker Swarm, after a rollback from 3.261121.0 | Integration names that are valid Kubernetes names, 63 characters at most. 3.261121.0 shortens longer names and adds a hash; an older XTM Composer removes those Deployments and services, then fails to create them under the full name | [Troubleshoot XTM Composer](/deploy/integrations/troubleshoot/#an-integration-starts-then-fails) |
| XTM Composer 3.261124.0 or later, serving OpenAEV | OpenAEV 3.261126.1 or later, to keep what XTM Composer reports: its version and its image (`MANAGER__IMAGE`) from 3.261124.0, and the `sha256:` digest of the image each integration runs from 3.261125.0. An older OpenAEV ignores them, and the integrations run the same. How the previous container ended, sent from 3.261127.0, is kept by no OpenAEV: read it in the **Logs** tab of the integration | [Configure XTM Composer](/deploy/integrations/configure-composer/#xtm-composer-itself) |
| XTM Composer 3.261127.0 or later, with integrations on `latest`, `rolling` or no tag, such as every integration of the OpenAEV catalog | HTTPS access from the XTM Composer container or pod itself to the registry: `registry-1.docker.io` and `auth.docker.io` for Docker Hub. XTM Composer looks up these tags every 600 seconds and redeploys an integration when its tag points to a new image. Without access, the integration keeps its image. `MANAGER__IMAGE_UPDATE_INTERVAL=0` turns the lookups off | [Reach the registry](/deploy/integrations/proxy/#reach-the-registry) |
| XTM One 1.261112.0 or later, behind a reverse proxy | A proxy that serves HTTP/2 to browsers, buffers no response under `/api/` and keeps a read timeout above 15 seconds: the chat streams over HTTP | [XTM One 1.261112.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261112-0) |
| OpenCRQ 0.261130.0 or later | XTM One 1.261110.0 or later, upgraded before OpenCRQ. XTM One must return the XTM license at registration (1.261001.0 and later): an older one leaves OpenCRQ in the Community Edition, unless a Filigran license installed on OpenCRQ before 17 November 2026 has not expired yet, and OpenCRQ logs a warning when that XTM One reports the Enterprise Edition. It must also create the sign-in client of OpenCRQ at registration (1.261109.0 and later) and send the `xtm_super_admin` claim (1.261110.0 and later): without the client nobody can sign in, and without the claim nobody is super administrator | [Configure OpenCRQ](/deploy/configure/opencrq/#xtm-one) |
| OpenCRQ 0.261130.0 or later, reading OpenCTI and OpenAEV as each member | An XTM One that exchanges a member's token for one addressed to OpenCTI or OpenAEV (`POST /xtm/auth/exchange`) and answers the look-up of an asset in its inventory at the path OpenCRQ calls. OpenCRQ 0.261210.0 and earlier call `POST /api/v1/organization-context/assets/lookup`, which XTM One 1.261210.1 answers. OpenCRQ 0.261216.0 and later, such as 0.261231.0, the version documented, call `POST /api/v1/inventory/assets/lookup`, which XTM One 1.261214.0 and later answer, such as 1.261231.0, the version documented. XTM One 1.261119.1 has neither the exchange nor the look-up. With an XTM One without the exchange, a member sees only the OpenCTI threats without a marking or a sharing restriction, under the alert "Some threats are hidden for now.", unless the OpenCTI connector's **Threat visibility** is **As the service account**. The **Across the XTM Platform** panel then cannot read the object in OpenCTI and OpenAEV, nor an asset in XTM One | [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/) |
| XTM One 1.261214.0 or later, with OpenCTI, OpenAEV or OpenCRQ looking its assets up | Releases that call `POST /api/v1/inventory/assets/lookup`, such as OpenCTI 7.261229.0 and OpenAEV 3.261230.0, the versions documented, and OpenCTI 7.261223.0, OpenCTI 7.261215.0, OpenAEV 3.261221.0 and OpenAEV 3.261216.0. XTM One no longer answers `/api/v1/organization-context/assets/lookup`, which OpenCTI 7.261210.0 and earlier, such as 7.261207.0 that xtm-docker runs, OpenAEV 3.261210.0 and OpenCRQ 0.261210.0 still call: their look-up of an asset in XTM One fails. In OpenCRQ 0.261210.0, the **Across the XTM Platform** panel then cannot read the asset in XTM One. OpenCRQ 0.261216.0 and later call the new path | [XTM One 1.261214.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261214-0) |
| An XTM One that pushes its assets and findings to OpenCRQ | OpenCRQ 0.261210.0 or later, the first release that receives them, 200 assets or findings per call at most. Its `health` procedure tells a caller so, with `features.pushedEvidence`. XTM One 1.261130.0 pushes neither | [How OpenCRQ merges an asset several sources report](/opencrq/concepts/asset-consolidation/) |
| XTM One 1.261214.0 or later, pushing its assets and findings to OpenCRQ | An OpenCRQ whose `supportingAssets.upsertPushedAssets` takes `sameAs`, to match each asset with one OpenCRQ already holds. Otherwise, XTM One refuses the push, with a message that starts with `needs OpenCRQ with supportingAssets.upsertPushedAssets taking sameAs`. It refuses the push of findings too, which need the assets. OpenCRQ 0.261216.0 and later take `sameAs`, such as 0.261231.0, the version documented; OpenCRQ 0.261210.0 does not, and XTM One 1.261214.0 and later push nothing to it. A finding without a CVE goes as a weakness only to an OpenCRQ whose `supportingAssets.upsertPushedEvidence` takes `weakness`, as OpenCRQ 0.261216.0 and later do: it lands as a weakness finding on its asset. Otherwise, XTM One skips it with **No CVE, not accepted by the module** | [XTM One 1.261214.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261214-0) |
| XTM One 1.261216.1 or later, pushing its findings to OpenCRQ | An OpenCRQ whose `supportingAssets.upsertPushedEvidence` takes `description` on each finding, to receive the description the finding's source gave, up to 4,000 characters. The readable name of a weakness finding goes only to an OpenCRQ that takes `name` there too. OpenCRQ 0.261231.0, the version documented, takes neither, as 0.261216.0, 0.261222.0, 0.261224.0 and 0.261227.0 before it: XTM One pushes the findings to it without them, as before | [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules) |
| XTM One 1.261222.0 or later, pushing its assets and findings to OpenCRQ | An OpenCRQ whose `supportingAssets.upsertPushedAssets` takes `operatingSystem` and `osVersion` in the `properties` of each asset, to receive the operating system of the asset and its version. XTM One sends them only to an OpenCRQ that takes them, and never a value of `unknown`. OpenCRQ 0.261227.0 and later, such as 0.261231.0, the version documented, take both on a machine, such as a host, a cloud resource or a network device, and ignores them on other assets: XTM One 1.261222.0 and later push them to it. OpenCRQ 0.261224.0 and earlier take neither: XTM One pushes the assets and findings to them without these two fields | [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules) |
| XTM One 1.261231.0 or later, pushing its assets and findings to OpenCRQ | An OpenCRQ whose `supportingAssets.upsertPushedAssets` takes `firstSeenAt` and `lastSeenAt` on each asset: OpenCRQ 0.261231.0, the version documented, is the first. XTM One sends them only to an OpenCRQ that takes them, with each asset that the inventory push or the findings push sends: the earliest first seen date and the latest last seen date that the sources of the asset other than OpenCRQ give. A date no source gives is not sent. Each date is an ISO 8601 date and time with its time zone, or null: any other value refuses the whole call with `Expected an ISO 8601 date and time with its time zone`. A date more than 5 minutes ahead of OpenCRQ's clock is dropped. Each push replaces both dates of the asset's XTM One observation, and a push without them clears them. The asset's **First seen** and **Last seen** then count them with the dates its connectors report. XTM One 1.261230.0 and earlier send neither, and OpenCRQ 0.261227.0 and earlier get the assets without them | [Assets XTM One pushes](/opencrq/concepts/asset-consolidation/#assets-xtm-one-pushes) |
| XTM One 1.261230.0 or later, reading the assets of OpenCRQ | An OpenCRQ that derives the criticality of its supporting assets from the primary assets they serve, and returns it next to the declared one: OpenCRQ 0.261216.0 and later, such as 0.261231.0, the version documented. The OpenCRQ tools of the agents then give the higher of the two levels, marked as derived, with the declared level and the primary assets it comes from. With OpenCRQ 0.261210.0, which derives none, they give the declared level, as before | [Read where an asset's criticality comes from](/opencrq/use/attack-surface/assets/#read-where-an-asset-s-criticality-comes-from) |
| OpenCRQ 0.261216.0 or later, showing a finding XTM One pushed | An XTM One that serves the finding's page at `/ctem/findings/<id>` and its cases at `GET /api/v1/exposure-findings/<id>`. The finding's header links to that page and lists the cases it joined, read as the reader. XTM One 1.261231.0, the version documented, serves both. XTM One 1.261214.0 has neither: the link reaches no page, and no case is listed | [Review the findings on your assets](/opencrq/use/attack-surface/findings/) |
| OpenCRQ 0.261216.0 or later, with Ask Ariane | An XTM One that serves `GET /api/v1/platform/chat/conversations/<id>/events`. Through it, the panel follows the turns another tab starts, and its own turn once its stream dropped or went silent in a background tab. XTM One 1.261231.0, the version documented, serves it. XTM One 1.261214.0 serves this route only to its own interface, under `/api/v1/web`: OpenCRQ passes its refusal on to the panel, which then follows no conversation | [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/) |
| OpenCRQ 0.261231.0 or later, with Ask Ariane | An XTM One that serves `POST /api/v1/platform/chat/messages/cancel`, to which OpenCRQ forwards the panel's Stop. Stop then also ends a turn that waits for a tool approval. The panel declares `supports_cancel` on its messages, so a hidden tab, a reload or a cut connection leaves the turn running in XTM One: its answer is stored and replayed on the conversation's events stream. XTM One 1.261231.0, the version documented, serves this route. OpenCRQ passes the refusal of an XTM One without it, `Not Found`, on to the panel untouched | [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/) |
| OpenCTI 7.261215.0 or later, with the **Run XTM One flow** step of a playbook | An XTM One that lists the flows a connected platform may run, at `GET /api/v1/platform/flows`, and starts one on the step's STIX bundle, at `POST /api/v1/platform/flows/<id>/runs`, then posts the run's end back to OpenCTI. XTM One 1.261214.0 and later serve both, such as 1.261231.0, the version documented. XTM One 1.261210.1 serves neither: the **XTM One flow** list of the step stays empty | [Automate with playbooks](/opencti/use/automate/playbooks/) |
| xtm-docker with public and internal URLs that differ | XTM One, OpenCTI and OpenAEV releases that include [xtm-one#4883](https://github.com/XTM-One-Platform/xtm-one/pull/4883), [opencti#18585](https://github.com/OpenCTI-Platform/opencti/pull/18585) and [openaev#8143](https://github.com/OpenAEV-Platform/openaev/pull/8143) | [xtm-docker README](https://github.com/FiligranHQ/xtm-docker#readme) |

## Shared services

::diagram{id=deploy-upgrade-compatibility-services}

The minimum versions each platform needs, and the images xtm-docker runs. xtm-docker always starts every shared service: OpenCTI uses Elasticsearch, RabbitMQ, Redis and the S3 storage, OpenAEV uses Elasticsearch, RabbitMQ, PostgreSQL and the S3 storage, XTM One uses PostgreSQL, Redis and the S3 storage, and OpenCRQ uses PostgreSQL and the S3 storage.

| Service | OpenCTI needs | OpenAEV recommends | OpenCRQ needs | xtm-docker image |
| --- | --- | --- | --- | --- |
| Elasticsearch | 8.0 or later | 8.19 or later | Not used | `docker.io/library/elasticsearch:9.5.7` |
| OpenSearch, instead of Elasticsearch | 2.9 or later | Supported, detected at start (`ENGINE_CLIENT=opensearch` forces it); minimum version not documented | Not used | Not used |
| Redis | 7.1 or later | Not used | Not used | `docker.io/library/redis:8.12.1` |
| RabbitMQ | 3.11 or later | 4.1 or later | Not used | `docker.io/library/rabbitmq:4.4.1-management` |
| S3 storage (RustFS, MinIO) | MinIO RELEASE.2023-02 or later | MinIO RELEASE.2025-06-13T11-33-47Z or later | Optional: any S3-compatible service. Without S3 configured, file uploads are off; once configured, create its bucket beforehand, or OpenCRQ stops at start | `docker.io/rustfs/rustfs:1.0.7` |
| PostgreSQL | Not used | 17.0 or later | 17 recommended, 16 at least; it creates the `unaccent` extension | `docker.io/pgvector/pgvector:0.8.7-pg17`, shared by OpenAEV, OpenCRQ and XTM One |

OpenAEV may work with older versions than those it recommends, but older versions are not supported. Sizing for each service is in [Requirements](/deploy/plan/requirements/).

## Images of xtm-docker

xtm-docker pins every image to the version it tests the stack with: a commit or a tag of xtm-docker is one set of versions, and `git pull` moves them together. The commit this documentation describes, `81e87e5`, runs:

| Module | Images | Version |
| --- | --- | --- |
| XTM One | `docker.io/xtmone/platform`, `docker.io/xtmone/worker` | `1.261207.3` |
| OpenCTI | `docker.io/opencti/platform`, `docker.io/opencti/worker` | `7.261207.0` |
| OpenCTI default connectors | `docker.io/opencti/connector-*` | `7.261207.0` |
| OpenAEV | `docker.io/openaev/platform` | `3.261207.1` |
| OpenAEV default integrations | `docker.io/openaev/collector-*`, `docker.io/openaev/injector-*` | `3.261207.1` |
| OpenCRQ | `docker.io/filigran/opencrq` | `0.261206.0` |
| XTM Composer | `docker.io/filigran/xtm-composer` | `3.261127.0` |
| OpenSandbox server, with the `opensandbox` profile | `docker.io/opensandbox/server` | `release-1.3.0` |

The code that XTM One runs in OpenSandbox uses the images of XTM One's `OPENSANDBOX_IMAGES`, which xtm-docker does not set. XTM One 1.261230.0 and 1.261231.0, the version documented, default to the published `docker.io/xtmone/sandbox-python:0.15` and `docker.io/xtmone/sandbox-nodejs:0.15`. From 1.261220.1 to 1.261228.1, XTM One defaults to their `0.13` tags, and 1.261216.1 to their `0.10` tags. From 1.261203.0 to 1.261215.2, 1.261207.3 included, it defaults to their `0.9` tags. These images are published for `linux/amd64` only: on an arm64 host, build them under the same names, or set `OPENSANDBOX_IMAGES` to the names of your own builds, else sandbox creation fails. See [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

OpenCRQ 0.261231.0, the version documented, takes the first and last seen dates of the assets XTM One pushes, which XTM One sends from 1.261231.0, passes Ask Ariane's Stop on to XTM One, and offers a free trial and a sales contact on a Community Edition instance. It adds no configuration key, no database migration and no step before or after the upgrade: pull the image.

OpenCRQ 0.261227.0 changed how OpenCRQ joins the assets several sources report, without a configuration key or a database migration, and 0.261231.0 keeps it:

- After the upgrade, an XTM One push whose `sameAs` names records held by several assets merges these assets into one, for good, such as a computer enrolled again. OpenCRQ keeps them apart when they cannot be one, such as two different hardware UUIDs, and logs the warning `Assets one push names as the same kept apart`.
- `supportingAssets.dedupeAssets` called without `survivorIds` no longer merges the groups that share only a host name: it lists them, with `nameOnly` set. To merge them, a script names their survivors in `survivorIds`, with the survivors of every other group to merge: OpenCRQ then merges only the groups it names. XTM One 1.261222.0's dedupe tool never names them, so it merges none of these groups. From XTM One 1.261228.0, the dedupe tool lists these groups apart and merges one only once a person confirms its assets are one machine. It then names every group to merge in `survivorIds`, the proven ones included. It sends `survivorIds` only to an OpenCRQ that lists it in its procedure manifest, as 0.261227.0 and 0.261231.0 do. Otherwise, it sends nothing and answers an error that starts with `Error: nothing was sent to OpenCRQ`.

See [How OpenCRQ merges an asset several sources report](/opencrq/concepts/asset-consolidation/). OpenCRQ 0.261224.0 behaves as 0.261222.0 and 0.261216.0. It is a maintenance release with updated dependencies of the server and the interface, such as tRPC, the AWS SDK, TanStack Query and Table, React Hook Form and MapLibre. OpenCRQ 0.261216.0 fixed security vulnerabilities, and Filigran recommends the upgrade: their details go to security advisories after a waiting period. xtm-docker still runs OpenCRQ 0.261206.0: run 0.261231.0 with `OPENCRQ_VERSION=0.261231.0` in the commands of [Pin the image versions](/deploy/install/docker-compose/#pin-the-image-versions). The upgrade needs no change of configuration. From 0.261216.0, it adds no database migration and no step before or after: pull the image. From an earlier version, OpenCRQ runs its database migrations at start, `0037` to `0044` from 0.261210.0. Among other changes, they add the derived criticality of the supporting assets, empty for existing tenants: OpenCRQ fills it the next time it recomputes the reach of the primary assets, after a change to a link, a primary asset or an organization.

To stay on other versions, set the tags yourself: see [Stay on a version or an LTS line](/deploy/upgrade/#stay-on-a-version-or-an-lts-line).

## What's next

- [Upgrade](/deploy/upgrade/), to move the stack to new versions.
- [Breaking changes](/deploy/upgrade/breaking-changes/), the details behind each constraint.
- [Requirements](/deploy/plan/requirements/), the resources each service needs.
