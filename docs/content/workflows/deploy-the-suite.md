---
title: Deploy the XTM platform
description: Run OpenCTI, OpenAEV, OpenCRQ and XTM One side by side behind your reverse proxy, registered with each other around XTM One, and watched, with the Community or the Enterprise Edition.
doc_type: journey
journey: deploy-the-suite
products:
  - opencti
  - openaev
  - opencrq
  - xtm-one
personas: [platform-engineer, admin]
owner: docs-suite
last_reviewed: 2026-12-20
sidebar_position: 63
---

At the end of this journey, OpenCTI, OpenAEV, OpenCRQ and XTM One run on one host with the official Docker deployment, [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker), behind your reverse proxy over HTTPS. Each platform has registered with XTM One with the same secret, and you know which endpoints and logs tell you it is healthy. The stack runs with the Community or the Enterprise Edition. With the Enterprise Edition, one Filigran license covers the platform, and XTM One's agents work with the data of each module as the person who asks. A platform engineer drives it; an administrator takes over each platform once it answers. The steps below are the pages to follow, in order.

::diagram{id=journey-deploy-the-suite}

## Who takes part

- **Platform engineers** plan the stack, prepare the host, install the modules, connect them, set the configuration of XTM One, monitor it and upgrade the stack (steps 1 to 8).
- **Administrators** sign in first with the admin accounts of `.env`, add the language model and the license in XTM One for the Enterprise Edition (step 4), sign in to OpenCRQ through XTM One as its super administrator (step 5), then hand access to the teams.

## Why it spans several modules

The modules are built to run as one stack, with XTM One at its center:

- **Shared services.** OpenCTI, OpenAEV, XTM One and OpenCRQ keep their data in one set of backing services: Elasticsearch, RabbitMQ, Redis, S3 storage (RustFS) and PostgreSQL with pgvector. Each module keeps to its own index prefix, bucket and database, so one instance of each service is enough.
- **Registration.** OpenCTI, OpenAEV and OpenCRQ register with XTM One with one shared secret, `PLATFORM_REGISTRATION_TOKEN`, then register again every 5 minutes as a heartbeat. With the Enterprise Edition, XTM One agents then work with their data, and their users get **Ask Ariane**.
- **Calls as a person.** XTM One calls each platform as the person who asks, and the platform applies that person's rights. The tokens of these calls name the public URL of their issuer, so the public URLs you set are also the identities of the modules.
- **People matched across modules.** XTM One finds a person in OpenCTI and OpenAEV by email: the administrator's email must be the same in XTM One, OpenCTI and OpenAEV. OpenCRQ ties a person to their XTM One account at their first sign-in through XTM One: an account an administrator added by email goes to the XTM One user who signs in with that email, then OpenCRQ finds it by that tie alone.
- **One license for the Enterprise Edition.** The Community Edition needs none. A Filigran license installed in XTM One travels back, in the registration answer, to the platforms it covers. Each platform verifies it, and takes the Enterprise Edition only when the license's sub-license for that module lists `global` or the id of that instance. XTM One itself counts a license issued from 17 November 2026 as covering every module, whatever its sub-licenses. While `PLATFORM_REGISTRATION_TOKEN` keeps its published default, `xtm-default-registration-token`, XTM One sends the license to no platform. The license decides the edition of OpenCRQ, where no license can be installed: only a Filigran license installed on OpenCRQ before 17 November 2026 still gives it the Enterprise Edition on its own, until it expires. An OpenCTI or OpenAEV with an Enterprise Edition license of its own also gives XTM One its Enterprise Edition.

Installed apart, each module needs its own services, OpenCTI and OpenAEV need a license each for their Enterprise Edition, OpenCRQ does not start without XTM One, and no assistant reads across the modules. What each part is and which service it uses is in [The XTM stack: modules and shared services](/deploy/plan/architecture/); how a request carries a person's identity is in [XTM One in OpenCTI](/xtm-one/use/in-opencti/).

## What you need

- A Linux host, `linux/amd64`, with Docker Engine 20.10 or later and Docker Compose 2.24.4 or later, 32 GB of RAM and 50 GB of free disk at least, 64 GB of RAM for production. See [Requirements](/deploy/plan/requirements/) and [Sizing](/deploy/plan/sizing/).
- A host name per platform, and a reverse proxy that serves them over HTTPS: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).
- For the Enterprise Edition, a Filigran license certificate, and the API key of a language model provider or the address of a model on your network. With the Community Edition, skip both: the four modules install, connect and upgrade the same way without them.
- A mail relay for OpenCTI, OpenAEV and XTM One.
- On the host, a shell account that runs `sudo` and Docker. In the modules, the admin accounts that `.env` creates are the first administrators: no role is needed before them.

## How it unfolds

The story: Example CERT runs the XTM platform for the hotel chains it serves. Its platform engineer installs the stack on one host, behind Nginx on the same host, with OpenCTI at `https://opencti.example.com`, OpenAEV at `https://openaev.example.com`, XTM One at `https://xtm-one.example.com` and OpenCRQ at `https://opencrq.example.com`. The CERT's administrator, `admin@example.com`, takes over each platform.

### Plan the stack

xtm-docker starts the whole stack, and no module is optional ([step 1](/deploy/plan/architecture/)). XTM One runs as `xtm-one`, the interface and its API, and `xtm-one-worker`, the background work. OpenCTI and OpenAEV run with their default integrations, and XTM Composer manages the integrations of both. Elasticsearch and RabbitMQ serve OpenCTI and OpenAEV, Redis serves OpenCTI and XTM One, PostgreSQL serves OpenAEV and XTM One, and the S3 storage serves all three. OpenCRQ starts with them, with its own database in the same PostgreSQL and its own bucket in the same S3 storage.

### Prepare the host

The engineer checks the versions of Docker and Docker Compose, the processor and the memory, and raises `vm.max_map_count` for Elasticsearch ([step 2](/deploy/plan/requirements/)). xtm-docker already sets what the shared services need, such as `max_connections=200` on PostgreSQL for OpenAEV, XTM One and OpenCRQ together.

### Install the stack on one host

In a clone of xtm-docker, `.env` gets fresh secrets for every password, key and token, and a copy goes to the team's secret store ([step 3](/deploy/install/docker-compose/)). `XTM_ADMIN_EMAIL`, the admin email of XTM One, OpenCTI and OpenAEV, reads `admin@example.com`. Each platform's public URL is built from its `*_EXTERNAL_SCHEME`, `*_HOST` and `*_PORT`, here `https`, its host name and `443`. `docker-compose.override.yml` publishes OpenCTI on `127.0.0.1:8080`, OpenAEV on `127.0.0.1:8081`, XTM One on `127.0.0.1:8090` and OpenCRQ on `127.0.0.1:8082` for the proxy, keeps Elasticsearch and Redis on the host itself, and pins OpenCTI `7.261223.0`, XTM One `1.261228.1` and OpenCRQ `0.261227.0`, newer than the `7.261207.0`, `1.261207.3` and `0.261206.0` of xtm-docker. OpenAEV runs the version xtm-docker pins, `3.261207.1`.

### Make XTM One usable

Behind the proxy, XTM One must know which address the proxy reaches it from: `FORWARDED_ALLOW_IPS=172.18.0.1`, the gateway of the stack's network, under `xtm-one` in the override file ([step 4](/deploy/configure/xtm-one/#finish-the-setup-after-the-install)). The proxy keeps requests open for 300 seconds, since an agent's answer can take minutes. `/api/health/ready` answers `"status":"ok"` once the start is complete and PostgreSQL, Redis and the S3 bucket answer. The administrator signs in. For the Enterprise Edition, the administrator then adds the language model in **Administration** > **Settings** > **AI and models** > **Models**, or the engineer sets it as `LLM_PROVIDER_ANTHROPIC_API_KEY`, and the license goes in **Administration** > **Filigran Experience**, with **Install License** on the **Enterprise Edition** card. That page shows to every administrator of XTM One, with no flag to set, and also holds the registration with the XTM Hub in its **XTM Hub** section.

### Add OpenCRQ

OpenCRQ starts with the stack, after two one-shot services ([its setup](/deploy/configure/opencrq/#finish-the-setup-after-the-install)): `opencrq-db-init`, which creates the role of OpenCRQ, `OPENCRQ_POSTGRES_USER`, and the `opencrq` database it owns in the shared PostgreSQL, and `opencrq-bucket-init`, which creates its bucket in the S3 storage. `XTM_ONE__TOKEN` takes `PLATFORM_REGISTRATION_TOKEN`, and `OPENCRQ_API_URL=http://opencrq:3002` on `xtm-one` lets XTM One call it inside the stack. The log reads `Registered with XTM One`. At its first start, OpenCRQ creates its first tenant, `Default`, which the OpenCTI and OpenAEV connectors of xtm-docker feed. OpenCRQ has no account to create: once the proxy publishes it, the administrator clicks **Sign in with XTM One** as `admin@example.com`, XTM One's administrator, and becomes its super administrator. Until the administrator adds the team from :menu[Settings > Security > Users] with **Add members**, anyone else who signs in reads **Nobody has access to OpenCRQ yet**, which names the account to sign in with ([Sign in to OpenCRQ](/deploy/configure/opencrq/#sign-in-to-opencrq)). The proxy sends `X-Forwarded-Proto: https`, which tells OpenCRQ that the browser used HTTPS. A page OpenCRQ serves over plain HTTP, at another address than the machine itself (`localhost`, `127.0.0.1`, `::1`), stays blank, and the log of `opencrq` reads `OpenCRQ was opened at http://`.

### Connect the platforms around XTM One

`PLATFORM_REGISTRATION_TOKEN` holds one random value, read by OpenCTI, OpenAEV, OpenCRQ and both XTM One containers ([step 6](/deploy/configure/connect-modules/)). After `docker compose up -d`, the platforms register within minutes, and **My Profile** > **MCP Endpoint** in XTM One shows each platform as `Connected`. OpenAEV also registers in OpenCTI as the connector `OpenAEV Coverage - <tenant>`, which answers security coverage requests. The clocks stay synchronized with NTP: XTM One refuses a token from a clock more than 60 seconds ahead.

### Finish the configuration of XTM One

Neither xtm-docker nor the module's Compose file passes XTM One a mail server: until `SMTP_HOSTNAME` is set on both containers, XTM One sends no email ([step 4](/deploy/configure/xtm-one/)). It refuses an invitation or a password reset sent by email, and drops a user's own reset request with a warning in its log. Once XTM One is registered with the XTM Hub, it also cannot send the email that warns its administrators when that registration has had no successful check for 24 hours ([Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/)). That email goes to the other active administrators with an email address, never to the account of `XTM_ADMIN_EMAIL`. An administrator still gets the link of an invitation or a reset from the API, with `send_email=false`. The same page sets the security headers of its pages and the size of its processes. `xtm-one-worker` claims work whatever its memory: give it a memory limit of 4 GB or more, sized for its `WORKER_CONCURRENCY`, 20 jobs at once by default. xtm-docker sets neither. Once the worker has a limit, Platform Health warns with **Worker memory high** when its memory stays at or above 80 % of that limit for 10 minutes. A CPU limit above 1 CPU (XTM One rounds it up, so `cpus: 1.5` counts as 2), on a host with 2 CPUs or more, with no memory limit or one of 1.5 GiB or more, moves the CTEM passes, the syncs of the inventory and the recording of the CTEM signals to child processes of the worker. Each child opens its own PostgreSQL connections, to count against `max_connections`, and `BACKGROUND_WORK_PROCESS=off` keeps that work in the worker. Without a CPU limit, as in xtm-docker, it stays in the worker's own process. When the event loop of a worker runs 1 second or more late, Platform Health reports **Worker busy** ([Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker)). `XTM_ONE_SECRET_KEY` never changes once XTM One has started: it encrypts the credentials XTM One stores.

### Watch it

The engineer monitors `/api/health/ready` as well as `/api/health`: the healthcheck of xtm-docker asks `/api/health`, which answers as soon as the server listens ([step 7](/deploy/operate/xtm-one/)). Neither needs a key. Before sign-in, `GET /api/v1/platform/config` answers only what the sign-in page needs, without the version, the connection status or the license: a monitor that reads them sends an API key, as `Authorization: Bearer <key>` ([What the answers mean](/deploy/operate/health-probes/#what-the-answers-mean)). Prometheus metrics, one JSON line per request in the logs, and the **Security audit** section of **Administration** > **Settings** > **Access and security** complete the picture: the audit flags a published registration token or a proxy XTM One does not trust. OpenCRQ answers its health checks on port `8444` inside its container: the healthcheck of xtm-docker asks `/health`, its readiness, and an orchestrator that restarts a failed container points its liveness probe at `/health/live` ([Probe the health of OpenCRQ](/deploy/configure/opencrq/#probe-the-health-of-opencrq)).

### Upgrade

Each upgrade starts with a snapshot of Elasticsearch and a copy of the other volumes, then `git pull`, which brings the new versions xtm-docker pins, and `docker compose up -d --remove-orphans` ([step 8](/deploy/upgrade/)). OpenCTI, OpenAEV, XTM One and OpenCRQ migrate their data as they start. XTM One can also migrate its database before its containers restart, with `python -m app.migrate` ([Run the migrations before XTM One restarts](/deploy/upgrade/xtm-one/#run-the-migrations-before-xtm-one-restarts)). Going back to an older OpenCRQ means restoring that copy: an OpenCRQ image of 0.261202.0 or later does not run on a database that a newer release has migrated. The [breaking changes](/deploy/upgrade/breaking-changes/) say what to do before and after, and the [compatibility matrix](/deploy/upgrade/compatibility/) which versions work together. From 3.261216.0, OpenAEV limits the requests of each client by default, and logs a warning at each start for the `MINIO_*` variables xtm-docker still sets on `openaev`, which keep working ([OpenAEV 3.261216.0](/deploy/upgrade/breaking-changes/#openaev-3-261216-0)). OpenAEV 3.261221.0 drops the API tokens of its AI targets: before the upgrade, note which targets have one, to enter each token again as a credential. It also holds each account to 50 open live update streams on each node (`openaev.stream.max-per-principal`). Its XTM Hub collector now runs by default, and xtm-docker leaves it on ([OpenAEV 3.261221.0](/deploy/upgrade/breaking-changes/#openaev-3-261221-0)). OpenAEV 3.261230.0 answers `400` to an imported archive that holds a file of more than 20 MB or expands past 100 MB, and `429` to a third upload while two imports run on the node. xtm-docker sets none of the four `openaev.import.archive.*` keys that raise these limits ([OpenAEV 3.261230.0](/deploy/upgrade/breaking-changes/#openaev-3-261230-0)). From 1.261220.1, the images of XTM One run as the user `1001`, in the group `0`, instead of root: a volume that `xtm-one` or `xtm-one-worker` writes to must be writable by that user or that group, and `user: "0"` on the service keeps root. xtm-docker mounts no volume on XTM One, so nothing changes there ([XTM One 1.261220.1](/deploy/upgrade/breaking-changes/#xtm-one-1-261220-1)). XTM One 1.261222.0 builds two indexes on its `exposure_findings` table as it migrates, and writes to that table wait until they are built ([Upgrade XTM One](/deploy/upgrade/xtm-one/)). XTM One 1.261228.0 builds such indexes on `ctem_signals` and two other tables. It turns **MCP client self-registration** off once where it was on: another XTM One that connects to it for the first time over OAuth then needs the option, in **Administration** > **Settings** > **Access and security** > **Security options**, or `MCP_DCR_ENABLED=true` on `xtm-one`. It no longer reads `FILIGRAN_EXPERIENCE` in `ENABLED_FEATURES`, and logs a warning at each start while the flag stays there. Its seven stricter options are off by default, and xtm-docker sets none of them ([XTM One 1.261228.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261228-0)). XTM One 1.261214.0 and later, such as 1.261228.1, serve the look-up of an asset of its inventory only at `/api/v1/inventory/assets/lookup`. OpenCRQ 0.261216.0 and later, such as 0.261227.0, call that path, so their **Across the XTM Platform** panel reads the asset in XTM One. OpenCRQ 0.261227.0 adds no configuration key and no database migration: pulling its image is the whole upgrade. It takes the operating system and its version that XTM One, from 1.261222.0, pushes with each machine, and merges the assets that one push of XTM One names as one, unless they cannot be the same machine ([Compatibility between modules](/deploy/upgrade/compatibility/)). OpenCRQ 0.261210.0 still calls the former `/api/v1/organization-context/assets/lookup`: its look-up of an asset in XTM One fails, and the XTM One section of **Across the XTM Platform** reads **Unavailable**.

:::only{opencti=">=7.261223"}
OpenCTI 7.261223.0 names its S3 storage settings `S3__*` instead of `MINIO__*`, and still reads the former names that `modules/opencti.yml` sets. At each start, the pinned OpenCTI logs `[FILE STORAGE] The minio configuration section is deprecated, rename it to s3` at the `warn` level, which the `APP__APP_LOGS__LOGS_LEVEL=error` of xtm-docker hides ([S3 object storage](/deploy/configure/shared-services/#s3-object-storage)).
:::

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- [Sign in the first time and keep an emergency account](/deploy/configure/first-access/), before you turn on single sign-on, which XTM One offers in its Enterprise Edition only.
- [Configure OpenCRQ](/deploy/configure/opencrq/), to connect another tenant to OpenCTI and OpenAEV.
- [Back up and restore](/deploy/operate/backup/), to keep the volumes and `.env` together.
- [Deploy integrations across the platform with XTM Composer](/workflows/composer-rollout/), to run the integrations of OpenCTI and OpenAEV from their interface.
