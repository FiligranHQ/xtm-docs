---
title: Upgrade XTM One
description: "Move XTM One to a new version: HTTP/2 for 1.261112.0, 1.261228.1 first with CTEM, the asset removal of 1.261231.0, its migrations and one-time repairs, retired variables, and a rollback from a backup."
doc_type: how-to
products:
  - xtm-one
personas: [platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-12-31
migrated_from:
  - xtm-one:/deployment/upgrade/
---

This page moves XTM One to a new version. XTM One migrates its database on its own when the new platform starts, so an upgrade is a backup, new images and a check; going back means restoring that backup. In an XTM stack, [Upgrade the XTM stack](/deploy/upgrade/) upgrades XTM One with the other platforms: read this page for what XTM One does during it, or to upgrade XTM One alone.

::diagram{id=xtm-one-deploy-upgrade-steps}

## What happens during an upgrade

- **The platform migrates.** The first `xtm-one` process to start on the new version applies the migrations of the database, then creates or updates the built-in agents and content. Other processes and replicas wait for it, and run the steps that are left. `/api/health/ready` answers 503 until the start is complete. From 1.261215.0, you can also apply the migrations before the restart, as [Run the migrations before XTM One restarts](#run-the-migrations-before-xtm-one-restarts) describes.
- **The worker waits, then resumes a few runs at a time.** `xtm-one-worker` waits for the migrations before it takes jobs. xtm-docker starts it once `xtm-one` is healthy. For the first 120 seconds after it starts (`WORKER_CLAIM_RAMP_SECONDS`), the worker claims one run of each kind at a time, such as an assignment or a Video Studio render, then more as time passes: the runs the previous worker left resume a few at a time, not all at once.
- **One-time repairs run.** After the start, the worker runs each repair of the CTEM data that the new version brings, on one replica at a time, and each one does its work once. Expect a burst of case notes and refreshed decision cards on the first start: see [One-time repairs at the first start](#one-time-repairs-at-the-first-start).
- **Open pages reload.** From 1.261230.0, a page of XTM One whose code the upgrade replaced reloads by itself. A page that cannot load at all shows "This is taking longer than usual", and reloads up to 6 times in less than 2 minutes. Then it shows "The page could not load", with **Reload**. A page left open that needs a part it had not loaded yet reloads up to 6 times too. After them, or once you moved to another page, the part shows "Failed to load this section": save your work, then click **Reload**. A page opened on a version before 1.261230.0 does neither: reload it when it stays blank.
- **No step back.** A migration can change the schema in a way the previous version does not read. To go back, restore the database and the bucket from before the upgrade: see [Roll back](#roll-back).
- **Same version on both containers.** Run `xtmone/platform` and `xtmone/worker` at the same tag.

A version reads `1.YYMMDD.patch`, such as `1.261112.0`: the date of the release, then its patch number. Docker Hub lists the tags of [xtmone/platform](https://hub.docker.com/r/xtmone/platform/tags). Check which versions of OpenCTI and OpenAEV go with it in the [Compatibility matrix](/deploy/upgrade/compatibility/).

## Before you start

- Read the [breaking changes of XTM One](/deploy/upgrade/breaking-changes/#xtm-one) between your version and the new one, and the [renamed variables](#renamed-variables).
- From a version before 1.261112.0, behind a reverse proxy, [prepare the proxy](#prepare-the-reverse-proxy-for-1-261112-0) first: the chat needs HTTP/2.
- With CTEM, from a version before 1.261228.1, install 1.261228.1 first, and let its worker run its repairs to the end. 1.261230.0 and later no longer run them: see [Repairs of 1.261230.0](#repairs-of-1-261230-0).
- xtm-docker pins the version of XTM One with the rest of the stack, and `git pull` moves them together. To upgrade XTM One alone, set its version in `docker-compose.override.yml` with the commands of [Pin the image versions](/deploy/install/docker-compose/#pin-the-image-versions), as step 2 does.
- Plan a few minutes without XTM One: chats and running assignments stop while `xtm-one` restarts.
- From a version before 1.261215.0, with many CTEM findings: the findings pushes to OpenCTI, OpenCRQ and OpenAEV now read every open finding their filters select, instead of stopping at a fixed count. Give `xtm-one-worker` memory headroom, as [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit) describes, and watch the first runs, as [Watch the first findings pushes after 1.261215.0](#watch-the-first-findings-pushes-after-1-261215-0) describes.
- A deployment that runs the `docker-compose.yml` of the XTM One repository, not xtm-docker, moves its object storage from Silo to RustFS with 1.261215.2, and must act before it starts: see [XTM One 1.261215.2](/deploy/upgrade/breaking-changes/#xtm-one-1-261215-2). xtm-docker already runs RustFS.
- From 1.261216.1, the worker never stops claiming work because of its memory, and no longer reads `WORKER_MEMORY_SOFT_LIMIT_PERCENT` nor `WORKER_MEMORY_RESUME_PERCENT`: remove them from your override file, where they no longer change anything. A worker with a memory limit, such as on Kubernetes, needs a limit of 4 GB or more, sized for its `WORKER_CONCURRENCY`, as [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit) describes. xtm-docker sets no memory limit on `xtm-one-worker`.
- From 1.261220.1, the images of XTM One run as the user `1001`, in the group `0`, instead of root. A volume or a bind mount that `xtm-one` or `xtm-one-worker` writes to must be writable by that user or that group. A worker given `cap_add: [SYS_NICE]` for its Video Studio renders loses that capability: under Compose, set `ulimits: {nice: 40}` on it instead. To keep root, set `user: "0"` on the service under Compose, or `runAsUser: 0` on Kubernetes. xtm-docker mounts no volume on XTM One and sets no user: nothing changes there. [XTM One 1.261220.1](/deploy/upgrade/breaking-changes/#xtm-one-1-261220-1) lists the change.
- From 1.261220.1, a worker with a CPU limit above 1 CPU, on a host with 2 CPUs or more, and no memory limit or one of 1.5 GiB or more, runs its CTEM background work in child processes. Each child opens its own pools of database connections: before you upgrade, count them against the `max_connections` of PostgreSQL, or set `BACKGROUND_WORK_PROCESS=off` on `xtm-one-worker`, as [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker) describes. The worker also reads `GC_WORKER_THAW_INTERVAL_SECONDS` instead of `GC_THAW_INTERVAL_SECONDS`: move a value set on `xtm-one-worker` to the new name. xtm-docker sets no CPU limit on `xtm-one-worker`, so its work stays in one process.
- From 1.261221.0, XTM One emails its active administrators with an email address once when its registration with the XTM Hub has had no successful check for 24 hours, provided `SMTP_HOSTNAME` is set. The account of `ADMIN_EMAIL`, `XTM_ADMIN_EMAIL` in xtm-docker, never gets it: while it is the only administrator, nobody does. On an instance that loses its registration on purpose, such as a demo instance reset every day, set `XTM_HUB_CONNECTIVITY_EMAIL_ENABLED=false` on `xtm-one` and `xtm-one-worker`. xtm-docker sets no mail server, so XTM One sends nothing there until you set one. [XTM One 1.261221.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261221-0) lists the change.
- From 1.261222.0, an agent applies a person's answer that closes a CTEM case from any decision of that case. After the upgrade, a run can apply an answer that was waiting. Before you upgrade, cancel each answered decision still open that a later decision of its case contradicts: open its work item, then click **Cancel work item**. The decisions to remove an overlapping detection change stay open, with the option they recommended: review them by hand. [XTM One 1.261222.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261222-0) lists the changes.
- From 1.261222.0, agents can revoke an action of the OpenAEV threat arsenal, and lift its revocation. For that, the account of the OpenAEV integration needs **Revoke threat arsenal** (`REVOKE_THREAT_ARSENALS`) in its tenant, which the **Manager** role holds: see [How access works in OpenAEV](/openaev/concepts/access/).
- From 1.261224.0, the yearly quota of agentic executions runs from the anniversary of the license, not from 1 January. Without a license, it runs from the creation of the platform. At the upgrade, XTM One adds up the usage of the current contract year from its daily and monthly counts. It leaves out the usage it cannot date, so the count can be lower, never higher. A pod of the previous version that still runs keeps counting by calendar year. See [What a license carries](/xtm-one/administer/editions/#what-a-license-carries).
- From 1.261224.0, the **Module Analyst** ceilings of Platform Health also count the tokens the model reads from its prompt cache. A ceiling still at its former default moves with them: 80,000 tokens per cycle become 600,000, 500,000 a day become 4,000,000, and 10,000,000 a month become 60,000,000. A ceiling you set keeps its value: review it, as [Let the Health Checkers read OpenCTI, OpenAEV and OpenCRQ](/xtm-one/administer/platform-health/#let-the-health-checkers-read-opencti-openaev-and-opencrq) describes.
- From 1.261224.2, a fleet at **Low** or **Full autonomous** closes a CTEM case without a passing re-test, and without a person. Before, XTM One still asked a person. To keep that question, set **Close a case without a passing re-test** to **Always waits** on the **Approval** tab of the fleet, as [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person) describes.
- From 1.261228.0, the accepted risks of the CTEM cases move to their own table. Replace every pod of XTM One in the same rollout: a pod of an earlier version reads an empty list of accepted risks, and no longer holds the signals they cover. The tickets of the CTEM cases also carry one label, `xtm-ctem`, instead of one per case. Update the filters and automations that match a label that starts with `xtm-ctem-`.
- From 1.261228.0, **MCP client self-registration** is off by default, and the upgrade turns it off once where it was on. The MCP clients already registered keep working. A client that signs in with OAuth without a client metadata document then needs a personal API key, or a client ID. From 1.261230.0, an administrator registers such a client by hand in :menu[Administration > Settings > Access and security > MCP clients], as [Register an MCP client by hand in XTM One](/deploy/operate/harden/#register-an-mcp-client-by-hand-in-xtm-one) describes. Another XTM One of an earlier version that connects for the first time is such a client. Turning the option on in **Security options**, or `MCP_DCR_ENABLED=true` on `xtm-one`, lets these clients register themselves instead: see [Limit the MCP clients that sign in to XTM One](/deploy/operate/harden/#limit-the-mcp-clients-that-sign-in-to-xtm-one).
- From 1.261228.0, `GET /api/v1/platform/config` answers a caller without a session or an API key with what the sign-in page needs only: no version, no connection status, no license. A monitor that reads them sends an API key, as [What the answers mean](/deploy/operate/health-probes/#what-the-answers-mean) describes. `/api/health` and `/api/health/ready` need none.
- From 1.261228.0, the shared address `/api/hooks/providers/<provider>` serves only GitHub and LinkedIn, when they have an OAuth default. Any other call gets `404`. Move a webhook set there by hand to the address that its integration or its assignment shows.
- From 1.261228.0, a run of an agent counts against the quota and the cost of its owner, whatever starts it, company-managed agents included. A built-in agent still charges the person who acts, unless an administrator charges it to someone. From 1.261231.0, a run that a person starts counts against that person's quota. Before you upgrade, review the owners of the agents that many people use: see [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).
- From 1.261228.0, `FILIGRAN_EXPERIENCE` is no longer a flag of `ENABLED_FEATURES`: the **Filigran Experience** page shows to every administrator in XTM One mode. Left in the variable, the flag is ignored, and the start logs `ENABLED_FEATURES contains unknown flag id(s)`: remove it.
- 1.261228.0 adds seven stricter options, all off by default, and xtm-docker sets none of them. The **Controls** view of the **Security audit** shows each one as **Enforced** or **Off**: see [Tighten XTM One](/deploy/operate/harden/#tighten-xtm-one). Some log messages of the integrations and the channels also change their words: check the alerts that match them. [XTM One 1.261228.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261228-0) lists the changes.
- From 1.261230.0, XTM One keeps a record of the inbound webhook calls, in **Audit logs**, with the address of each sender. These addresses are personal data, kept as long as the audit log: **Audit log retention (days)**, 90 by default, in the **Observability** section of :menu[Administration > Settings > Usage and quotas]. Behind a reverse proxy, the address recorded is the caller's only when XTM One trusts the proxy, as [Client addresses in the audit trail](/deploy/configure/xtm-one/#client-addresses-in-the-audit-trail) describes. `WEBHOOK_CALLS_MAX_ROWS_PER_HOUR`, `10000` by default and not set by xtm-docker, caps the rows of each kind of call in one hour: the calls past it are only counted.
- From 1.261230.0, XTM One can call `www.cisa.gov`, for the CISA KEV catalog, and `api.first.org`, for the EPSS scores. It calls them only for a CVE signal whose score the exposure policy needs and no connected module holds, and sends its CVE IDs to FIRST. Without access to them, **Hold signals with no score** applies, as before. See [Outbound connections](/deploy/plan/network/#outbound-connections).
- From 1.261230.0, `/api/oauth/client-metadata.json` under the `BASE_URL` of XTM One answers without authentication: XTM One presents it to the remote MCP servers that accept a client metadata document. A reverse proxy that filters paths must let it through, otherwise XTM One registers itself with these servers as before: see [Let XTM One get its own client from remote MCP servers](/deploy/operate/harden/#let-xtm-one-get-its-own-client-from-remote-mcp-servers).
- From 1.261230.0, the loggers of CTEM are named `app.services.ctem.` and the rest of the name, instead of `app.services.ctem_`: update the saved log queries and alerts that match the old names.
- From 1.261230.0, `PATCH /api/v1/ctem-cases/{case_id}` and `POST /api/v1/ctem-cases/bulk` refuse an unknown field with `422` and its name. Before, they answered `200` without it. `GET /api/v1/integrations/types` and `GET /api/v1/integrations/events` need a session or an API key. [XTM One 1.261230.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261230-0) lists the changes.
- From 1.261230.0, **Check now** on a CTEM case runs the "Case check requested" automation of the fleet that owns the case. A fleet copied from a built-in fleet before 1.261230.0 has none: on its cases, **Check now** stays disabled and says why.
- From 1.261231.0, with CTEM, the inventory removes the assets that no source has seen for 90 days. The first daily pass of the inventory after the upgrade removes them, before it raises the stale asset signals. The upgrade also turns a stored **Stale after (days)** of 14, the former default, into 30, and keeps any other value. The removal applies the longer of **Removed after (days)** and one day past the stale age. An asset stays when a person, a CSV import or an agent wrote it, when its source gives it no last seen date, when its source did not look for it since, when its source sent a finding or a signal on it since or its device is still live under another record, or when a source that lists what exists, such as a CMDB, a cloud, an identity provider or a code platform, still lists it. To keep older assets, raise **Stale after (days)**, on the **Owned domains and outside lens** card of the exposure policy, above their age before you upgrade. After the upgrade, turn off **Remove the assets no source sees any more** on the **Stale and removed assets** card: click **Configuration** at the top right of :menu[CTEM > Inventory]. Each pass that removed assets writes one **Audit logs** entry, `retention_purge`, with the count and up to 50 names, and the change log of each record gives the origin `retention`. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- From 1.261231.0, a run that a person starts counts against that person's quota, whoever owns the agent: a chat turn, a manual run, an extension or an API call, and the work it hands over. A run nobody starts, such as a schedule, a webhook or an event, still counts against the owner's quota. The person an administrator charges an agent or a fleet to now carries its cost only. To move the quota of the runs nobody starts to that person too, turn on **Also move the quota of runs nobody starts** in **Charge the cost**, from the **Cost charged to** field. The upgrade leaves it off for every existing charge, and moves no quota already used. `PUT /api/v1/insights/carriers` takes `quota`, `false` when absent. See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).
- From 1.261231.0, `/api/v1/activity/stream` and `/api/v1/relays/connect` no longer read the `token` query parameter: send the credential in the `Authorization: Bearer` header. Without it, the activity stream answers `401`, and the relay connection closes with the code `4401`. [XTM One 1.261231.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261231-0) lists the change.
- From 1.261231.0, the built-in agents get their new instructions and output schemas at the first start, and a copy of a built-in agent keeps its own. A copy of the **Threat Relevance Analyst** needs `pir_id` in its output schema: without it, XTM One does not count a match with an active priority intelligence requirement (PIR) in the threat's score. The verdicts already recorded are not written again.
- From 1.261231.0, the TLP marking of a PIR desk draft no longer decides which approval it waits for: a draft that holds a detection, an indicator pattern or a hunt rule waits under `pir.draft_validation.high`, any other under `pir.draft_validation`. At **Medium**, a draft with content above TLP:GREEN and no such rule is now validated without a person. To keep a person on it, set the row of `pir.draft_validation` to **Always waits** on the **Approval** tab of the fleet, as [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person) describes.
- From 1.261231.0, agents add or relabel the options of a HubSpot property with three new optional write scopes: `crm.schemas.contacts.write`, `crm.schemas.companies.write` and `crm.schemas.deals.write`. Grant them to the HubSpot app only when agents must change these options.

## Prepare the reverse proxy for 1.261112.0

From 1.261112.0, the chat of XTM One streams over HTTP, as server-sent events, instead of a WebSocket: the **Chat** page, the rails of the deck and video studios, voice mode and the Office add-in. Every open tab holds some of these streams, and a browser opens at most 6 HTTP/1.1 connections per host. Behind a proxy that speaks HTTP/1.1 to browsers, a few open tabs use them all, and XTM One stops loading. Nothing migrates: change the proxy before you upgrade. [XTM One 1.261112.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261112-0) lists the whole change.

:::steps
1. In the server block of XTM One, turn HTTP/2 on, and keep the two settings the streams need: no response buffering, and a read timeout above 15 seconds, the interval of their keep-alive. With Nginx 1.25.1 or later:

   ```nginx
   server {
       listen 443 ssl;
       http2 on;
       server_name xtm-one.example.com;
       # certificates and client_max_body_size as before

       location / {
           # proxy_pass and the headers as before, with:
           proxy_buffering    off;
           proxy_read_timeout 300s;
       }
   }
   ```

   Before Nginx 1.25.1, write `listen 443 ssl http2;` instead of the `listen` and `http2` lines. An answer can take minutes, hence the 300 seconds. Nginx also follows the `X-Accel-Buffering: no` header the streams send; another proxy needs response buffering turned off for `/api/`. Keep forwarding the `Upgrade` and `Connection` headers: XTM One Desktop, the runners and the relays still connect over a WebSocket. [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) gives the whole block.

2. Check the configuration and load it.

   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```

   :::verify
   ```bash
   curl -sS --http2 -o /dev/null -w '%{http_version}\n' https://xtm-one.example.com/api/health
   ```
   It prints `2`. `1.1` means the proxy does not serve HTTP/2 yet.
   :::
:::

A script that opens the chat WebSocket, `/api/v1/chat/conversations/{id}/ws`, stops working with the upgrade: move it to the [XTM One chat API](/develop/apis/chat/). A script that sends messages with `POST /api/v1/chat/conversations/{id}/messages` keeps working.

## Upgrade XTM One in the XTM stack

:::steps
1. Back up the database and the files of XTM One, and keep `.env` with them. Without the same `XTM_ONE_SECRET_KEY`, XTM One cannot decrypt the API keys and OAuth tokens stored in the backup, and every session ends.

   ```bash
   mkdir -p backup
   docker compose exec -T pgsql sh -c 'pg_dump -U "$POSTGRES_USER" -Fc xtm_one' > backup/xtm_one.dump
   cp .env backup/
   ```

   The bucket of XTM One is in the `s3data` volume, shared with the other platforms: back it up as [Back up and restore](/deploy/operate/backup/) describes.

   :::verify
   `ls -lh backup/xtm_one.dump` shows a file that is not empty.
   :::

2. Set the new version. Run the pinning commands of [Pin the image versions](/deploy/install/docker-compose/#pin-the-image-versions) with the new `XTM_ONE_VERSION`, here `1.261231.0`, and the versions of OpenCTI, OpenAEV and OpenCRQ you keep. An empty `OPENCRQ_VERSION` writes an OpenCRQ image without a tag. With CTEM, from a version before 1.261228.1, go through `1.261228.1` first, as [Repairs of 1.261230.0](#repairs-of-1-261230-0) describes.

   :::verify
   ```bash
   docker compose config --images | grep -E '^(docker\.io/)?xtmone/'
   ```
   It prints `docker.io/xtmone/platform:1.261231.0` and `docker.io/xtmone/worker:1.261231.0`.
   :::

3. Download the images and restart XTM One.

   ```bash
   docker compose pull xtm-one xtm-one-worker
   docker compose up -d xtm-one xtm-one-worker
   ```

4. Follow the start until it is complete.

   ```bash
   docker compose logs -f xtm-one
   ```

   `Database migrations applied`, then the creation of the built-in content, then the requests. A large database takes longer to migrate: after 300 seconds without the end of its start, the platform logs which step runs and which database sessions block it, then again every 300 seconds.

   :::verify
   ```bash
   docker compose exec xtm-one curl -sS http://localhost:4000/api/health/ready
   docker compose images xtm-one xtm-one-worker
   ```
   The answer ends with `"status":"ok"`, and both images show the new tag.
   :::

5. Check the links and the configuration. In XTM One, **My Profile** > **MCP Endpoint** shows each registered platform as `Connected`; OpenCTI, OpenAEV and OpenCRQ register again within 5 minutes. Then run the **Security audit** in :menu[Administration > Settings > Access and security > Security audit]: a release can add checks on settings you have not set.
:::

If the start fails in a migration, the log names it. Do not apply or mark migrations by hand, other than with the command of [Run the migrations before XTM One restarts](#run-the-migrations-before-xtm-one-restarts), and do not start the previous version on the migrated database: [roll back](#roll-back), and keep the log for Filigran support.

On a very large database, two settings bound the migrations, both in seconds: `MIGRATION_LOCK_TIMEOUT_SECONDS` (`300`), the longest a statement waits for a lock unless its migration sets its own bound, and `MIGRATION_STATEMENT_TIMEOUT_SECONDS` (`1800`), the longest a statement runs. Most schema changes set their own bound: they wait 5 seconds at most for a lock. A statement that waits too long for a lock is tried up to six times, then the start fails on sustained lock contention. End the long transaction that holds the lock: raising `MIGRATION_LOCK_TIMEOUT_SECONDS` helps only the migrations without their own bound. A statement that runs too long is tried once more, then the start fails with a message that names `MIGRATION_STATEMENT_TIMEOUT_SECONDS`. Set either on `xtm-one`, in `docker-compose.override.yml`.

## Run the migrations before XTM One restarts

From 1.261215.0, the platform image can migrate the database and exit: `python -m app.migrate`. The command runs what the start of the platform runs for the migrations, with the same lock, the same retries while the database does not answer, and the same two timeouts, `MIGRATION_LOCK_TIMEOUT_SECONDS` and `MIGRATION_STATEMENT_TIMEOUT_SECONDS`. It runs nothing else: no web server, no built-in content, no scheduled work. It exits with `0` once the database is at the version of the image, and `1` on any failure. On Kubernetes, run it as a Helm `pre-upgrade` hook: a failed migration stops the upgrade before the platform and worker pods are replaced, and the release in place keeps running. The platform still migrates at its start, and after this step finds nothing to apply. An upgrade without this step goes as before.

A pod of the previous version that still runs after the migrations reads the database of the new one. For 1.261216.1, the migration `o5929orgcats02` drops the `organization_context_categories` column of the platform settings, the agents and the assignments. Until the rollout replaces it, a pod of 1.261215 fails its reads of these three tables. The category selections that column held are not kept, and a downgrade does not bring them back.

The migrations of 1.261220.1 add tables, indexes and columns that can stay empty, and remove nothing that a pod of 1.261216.1 reads. The migration `e6248fcount01` reads every stored exposure finding once to count them: a database with many findings takes longer to migrate.

The migration of 1.261221.0, `h3604hubmail01`, adds one column with a default to `xtm_hub_registrations`, the table of the XTM Hub registration: a pod of 1.261220.1 still reads and writes that table. The migration rewrites no row, but takes an exclusive lock on the table for a moment. It first ends the sessions of its own database user that hold a lock on the table, such as those of the pods of the previous version, then waits 5 seconds at most for its lock.

The migrations of 1.261222.0 add indexes, and remove nothing that a pod of 1.261221.1 reads. `s6320scorei1` builds one index on `ctem_signals`, and `e6303extidx01` two on `exposure_findings`. Each index builds in place: the reads of its table go on, and the writes to it wait until the index is ready. Each build first ends the sessions of its own database user that hold a lock on the table, such as those of the pods of 1.261221.1. It then waits 5 seconds at most for its lock, and runs 5 minutes at most. A build that fails does not stop the migrations: XTM One logs `In-place build of`, the index and the SQL to build it by hand, then builds it again after the upgrade. A build that ends logs `Index <index> on <table> is ready`.

The migrations of 1.261224.0 remove nothing that a pod of 1.261222.0 reads. `s6539scorei1` builds in place an index on `ctem_signals` that replaces an older one, as the indexes of 1.261222.0 do. `e6545dcerr01` adds a column, `q6572licyear1` a table of the license years of the quotas, and `h6576mccap01` updates the row of the platform settings. 1.261224.1, 1.261224.2 and 1.261228.1 add no migration.

The 26 migrations of 1.261228.0 add columns, small tables and indexes, and remove nothing that a pod of 1.261222.0 or 1.261224.2 reads. Five of them change data:

- `a6744ledger01` creates the `ctem_accepted_risks` table, and moves there the accepted risks of each exposure policy. An entry it cannot read stays in the settings, and the log names it: `CTEM: N accepted risk(s) of the exposure policy of <org> cannot be read`.
- `s6666selfitem1` parks each unfinished work item that an agent filed for itself and cannot reach. The item becomes blocked, with the decision "Put this old work item back in the queue, or cancel it?" and the options **Put it back in the queue** and **Cancel it**. The log reads `s6666selfitem1: parked N work item(s) their agent filed for itself`.
- `h6714heldsig1` marks the past case events of the signals that a case only held.
- `r6761intr01` marks the past runs and delegations that the platform ended. The cost of past days can rise while it corrects them, and the quotas do not change.
- `w7117dcroff1` turns **MCP client self-registration** off, once.

These migrations build their indexes in place, as those of 1.261222.0. On `ctem_signals`, `p6628parked1`, `s6685settled1`, `a6703casehold1` and `a6744ledger01` build one each, and `r6880sigkeys1` three. `a6728waiting1` builds one on `ctem_case_events`. On `exposure_findings`, `e6858ended01` and `f6859issues1` do, and `w7006refidx1` builds three on `workset_items`. `r6880sigkeys1` also adds two columns to `ctem_signals`, with a trigger that fills them; each start installs that trigger when it is missing, and waits 5 seconds at most for its lock. `s7088storedby1` adds the column `stored_by_agent_id` and its index to `file_attachments`. It first ends the sessions of its own database user that hold a lock on `file_attachments` or `agents`. The migrations that add a column to `exposure_findings`, `organization_asset_records` or `ctem_signals` end such sessions too, then wait 5 seconds at most for their lock.

The 9 migrations of 1.261230.0 add tables, columns and indexes, and remove nothing that a pod of 1.261228.1 reads. One of them changes data:

- `w7136whcalls1` creates the empty `webhook_calls` and `webhook_call_counts` tables, which keep the webhook calls. `w7214reached1` adds columns to both, and an index to `webhook_calls`.
- `z3275runstate1` adds a column to `evaluation_runs`, and `p7413usualtpl1` two to `users`.
- `a7330notcheck1` creates the `health_check_runs` table, and adds a column with a default to `assignment_runs`.
- `m7335receipt01` adds columns to `runners` and `runner_commands`, and an index to `runner_commands`.
- `s7344caseext1` builds an index on `ctem_signals`. `h7355heldlvl1` adds a column and its index to `organization_asset_records`, and builds another index on `ctem_signals`.
- `h7389policy1` adds a column to `exposure_policy_settings`, and marks each saved exposure policy once: after the upgrade, the signals held for its scope are decided again.

These migrations build their indexes in place, as those of 1.261222.0: while the two indexes of `ctem_signals` build, the writes to it wait, and its reads go on. Before it adds a column, each migration ends the sessions of its own database user that hold a lock on the table, then waits 5 seconds at most for its lock.

The 4 migrations of 1.261231.0 add a table and columns, build no index, and remove nothing that a pod of 1.261230.0 reads. In the order they run:

- `g7468gitlabsrc1` adds GitLab to the CTEM signal sources of each organization that already chose its sources: one source per GitLab integration, paused when its intake is off, and the route of its findings to the code flaw path. An organization with no source or route yet gets GitLab with the others, from the `ctem-signal-routes-upgrade` repair.
- `a7459removal1` creates the empty `organization_asset_removals` table, which keeps the assets the inventory removes. It turns a stored stale age of 14 days into 30, and keeps any other value. A downgrade drops the table, and does not write 14 back.
- `c7490carrierq1` adds the column `carries_quota` to `cost_carriers`, `false` on every row: the people charged for an agent or a fleet carry its cost only.
- `a7507runas1` adds two empty columns to `a2a_exposures`, for the user an administrator chooses for a built-in agent that external partners call. Nothing changes until an administrator chooses one.

`c7490carrierq1` and `a7507runas1` first end the sessions of their own database user that hold a lock on their table, and `a7507runas1` on `users` too.

In Docker Compose, the step shows a failed migration before the new platform and worker start. It replaces step 3 of [Upgrade XTM One in the XTM stack](#upgrade-xtm-one-in-the-xtm-stack), after the backup and the new version:

:::steps
1. Download the images, stop XTM One, and run the migrations with the new platform image.

   ```bash
   docker compose pull xtm-one xtm-one-worker
   docker compose stop xtm-one xtm-one-worker
   docker compose run --rm xtm-one python -m app.migrate
   ```

   :::verify
   The command logs `Migrating the database schema before the rollout`, then `Database schema migrated; the rollout can replace the pods`, and `echo $?` prints `0`.
   :::

2. Start XTM One, then follow its start as step 4 describes.

   ```bash
   docker compose up -d xtm-one xtm-one-worker
   ```
:::

A failed migration logs `Database migration FAILED before the rollout:`, then the error, and `the rollout must stop here`, and the command exits with `1`. Do not start XTM One: [roll back](#roll-back), and keep the log for Filigran support.

## One-time repairs at the first start

After an upgrade, `xtm-one-worker` repairs the CTEM data at its start. Each repair the new version brings runs after the one before, on one replica at a time. From 1.261230.0, each repair keeps its own mark in the data it changes: it does its work once, and finds nothing left at the next starts. Up to 1.261228.1, a repair that ended recorded its version in Redis, and did not run again at the next starts: a release that changed a repair gave it a new version, so it ran again once. A deployment without a worker keeps them: when no worker holds the background work 90 seconds after its start, the `xtm-one` process runs them. Otherwise it logs `CTEM upgrade repairs left to the worker that holds the background work`.

At each start of the worker, each repair logs one line, even when it has nothing left to do: `CTEM upgrade repair ctem-signal-routes-upgrade ended in the worker in 0.4s`. A repair that fails logs its own error line, such as `CTEM signal sources and routes at upgrade not written:` or `CTEM #7343: the passes of case <id> are not marked`, and still logs its `ended` line. Only a repair that stops on an unexpected error logs `CTEM upgrade repair <name> failed in the worker:` and the error, before its `ended` line. To follow them, run this command and look for `failed` and `not` in what it prints:

```bash
docker compose logs xtm-one-worker | grep -E "CTEM .*(repair|upgrade|#7343|#7441|#7453|#7484|#7485|#7468)"
```

### Repairs of 1.261231.0

XTM One 1.261231.0 brings five new repairs. They run after `ctem-signal-routes-upgrade` and `ctem-reopened-proof-backfill`, which [Repairs of 1.261230.0](#repairs-of-1-261230-0) describes: from 1.261228.1, these two do their work first, in the same start. With CTEM, from a version before 1.261228.1, install 1.261228.1 first, as that section describes. The new repairs, in the order they run:

| Repair | What it changes |
| --- | --- |
| `ctem-merged-gate-backfill` | A merge or a fold cancelled the decision cards of the cases it folded, but the case left still waited on them: on a decision nobody could answer, and the same decision could not be asked again. In each open case, such a wait ends, dated when its card ended. The repair writes nothing else: no state, no decision, no run, no notification. It logs `CTEM #7441: waits on a decision a merge had ended:` when it ends or fails a wait, and `CTEM #7441: the waits of case <id> are not corrected` for each case it fails. |
| `ctem-silent-reopening-undo` | An issue that its source had closed could reopen when its device went silent afterwards, even once its fix was proven. Such an issue closes again when a pass that covers the device, other than the re-scan of the source, or the sensor data of its inventory record from before the reopening, is dated after the source last listed the finding. It stays open without such a date, when the device has been silent since that listing, after a newer failed check, while the source still lists the finding, or when a person reopened the case since. When the last issue of the case closes, and no person acted on the case since the reopening, the case closes as for a close at the source, with its open cards, and without a notification. It logs `CTEM #7453: issues reopened on a silence after their fix:` when it closes or fails an issue, and `CTEM #7453: the issues of case <id> are not corrected` for each case it fails. |
| `ctem-reopened-issue-backfill` | A case whose fix is not a new version, such as an exposure to close, a control or a coverage to restore, or a credential to rotate, could reopen with each of its issues left closed as `host declared since`, while a failed check still proves the exposure. In each such open case, the issues open again, with the reason `a check still proves the exposure: the case was reopened without its issues`. The repair writes nothing else: no state, no card, no run, no notification. It logs `CTEM #7484: open cases a check proved exposed:`, with how many cases it read, how many count more devices from 1.261231.0, how many it repaired and how many failed. For each case it fails, it logs `CTEM #7484: the issues of case <id> are not reopened`. |
| `ctem-finding-address-backfill` | The findings of GitHub, GitLab, Wiz, Horizon3 and OpenAEV stored without the link to their page at the source get the one their source sent with their signal, 500 findings per transaction. Nothing else changes: no state, no date, no case, and nothing is pushed because of it. When it gave findings their address, it logs `CTEM #7485: findings given the address their source had sent:`, with the count per source. |
| `ctem-finding-kind-correction` | The configuration findings of Wiz and Prisma Cloud stored as **Code flaw** become **Misconfiguration**, as their source declares, 1000 findings per transaction. A finding named by a CVE keeps its kind. Each finding keeps its state, its dates and its case, and the daily counts of findings by kind move with it. A destination of the findings that takes code flaws keeps taking them. When it corrected findings, it logs `CTEM #7468: findings stored under the kind their source declares:`, with the count per source. |

Each new repair runs on a case or a batch of findings at a time, and leaves a case that another process holds to the next start. A case that fails is tried again at the next start of the worker.

### Repairs of 1.261230.0

XTM One 1.261230.0 brings one new repair, keeps `ctem-signal-routes-upgrade`, and no longer runs the 39 other repairs of 1.261228.1: 1.261231.0 does not run them either. With CTEM, from a version before 1.261228.1, install 1.261228.1 first: its worker runs the repairs of the versions you skip, as [Repairs of 1.261228.0](#repairs-of-1-261228-0) describes. Without that step, XTM One works and loses nothing, but the data these repairs correct stays as it is. From 1.261228.1, or without CTEM, there is nothing to do.

:::steps
1. Upgrade to 1.261228.1 as [Upgrade XTM One in the XTM stack](#upgrade-xtm-one-in-the-xtm-stack) describes, with `XTM_ONE_VERSION` at `1.261228.1`.
2. Follow the log of `xtm-one-worker` with the command of [One-time repairs at the first start](#one-time-repairs-at-the-first-start), until each repair logs its `ended` line. The last one is `ctem-vulnerability-backfill`, which can take about 16 minutes on a large platform.
3. When an error line names a repair that did not finish, restart the worker to run it again.

   ```bash
   docker compose restart xtm-one-worker
   ```

4. Upgrade to the new version, such as 1.261231.0, the same way: a new backup first, then the new version.
:::

The repairs of 1.261230.0, in the order they run:

| Repair | What it changes |
| --- | --- |
| `ctem-signal-routes-upgrade` | The primary organization gets its signal sources and routes, written as they record today: its connected integrations and its custom webhook sources. An integration or a source turned off is added paused. An organization that already holds a source or a route keeps it, and no signal changes. It logs `CTEM #4686 signal sources and routes at upgrade:`, or `CTEM signal sources and routes at upgrade not written:` and the error. |
| `ctem-reopened-proof-backfill` | A case reopened after a pass is open because that pass no longer holds. In each open case, a pass recorded before its last reopening gets the mark that a reopening writes from 1.261230.0. The pass stays in the history, but no longer closes the case, nor proves a device the reopening is about. The repair writes nothing else: no state, no event, no run. It logs `CTEM #7343: passes recorded before a reopening:` when it marks or fails a case, and `CTEM #7343: the passes of case <id> are not marked` for each case it fails. |

### Repairs of 1.261228.0

XTM One 1.261224.0, 1.261224.1, 1.261224.2 and 1.261228.1 bring no new repair. XTM One 1.261228.0 brings five new repairs, and runs `ctem-case-issue-fold` and `ctem-unaffected-close-repair` again with new rules. From a version before 1.261222.0, the repairs of the versions you skip run in the same start, as [Repairs of 1.261222.0](#repairs-of-1-261222-0) describes: a repair that two of these versions change runs once, with the rules of the new one. In the order they run:

| Repair | What it changes |
| --- | --- |
| `ctem-finding-issue-rebuild` | Two flaws of one package without a CVE shared one exposure finding, and the second overwrote the first. For the sources that only deliver their findings, the findings are built again from the signals kept. It logs `exposure findings rebuilt from the kept signals (#6859):`, or `exposure findings not rebuilt from the kept signals:` and the error. |
| `ctem-case-issue-fold` | Runs again. The members of a case are now compared by the inventory asset of their device ID. A signal folded into the issue of another device with the same name gets its own member back, with the history reason `its own device, listed until now under another of the same name`. Some cases count more devices after it. |
| `ctem-object-reference-views` | The cached views of the cases that list an OpenAEV reference as an asset are retired, and built again at their next read. A failure logs `CTEM #6699 case views not retired at upgrade:`. |
| `ctem-case-due-repair` | A due date that nobody chose goes back to the SLA of its case, with the history line `deadline put back on the SLA (#6869)`. A split case past its SLA keeps the later date. A breach mark dated before the SLA is cleared. It logs `CTEM #6869 case due repair at upgrade:`, or `CTEM case due repair at upgrade not run:` and the error. |
| `ctem-unaffected-close-repair` | Runs again. An operating system patch case that XTM One closed as not relevant is read again. It reopens when a member is exposed, or when its close was held, with the reason `closed by the platform as no member affected, re-read since: <why>`. It logs `CTEM unaffected-close repair 6661 at upgrade:`. |
| `ctem-scoped-join-repair` | The findings of another fix move out of an open control or coverage case, to the case of their own fix. The notes read `moved out (#6828): ...` and `moved in (#6828): ...`, and `Priority put back: a finding of another fix had raised it (#6828)` when they had raised its priority. No case is emptied. It runs up to 10 passes, 60 seconds apart, and logs `CTEM #6828 scoped join repair`. |
| `ctem-signal-filter-keys` | The older signals get their reason code, CVE IDs and source keys, which the signal filters read, 200 rows per transaction. It records no end, and goes on at each start until every signal has them. It logs `CTEM #6880 signal filter keys filled: N`, or `CTEM signal filter keys not all filled:` and the error. |

Two changes run in the background. From 1.261224.1, a sweep gives a new title and owner to the open cases that the platform routed once, 100 cases per pass. A case whose owner a person set keeps it, and an open decision card can move to the new owner. From 1.261228.0, each accepted case gets its entry in the accepted risks from its history. What the history cannot establish is listed on the entry, for a person to confirm, as [Accept the risk](/xtm-one/use/ctem-cases/#accept-the-risk) describes.

### Repairs of 1.261222.0

XTM One 1.261222.0 brings one new repair, and runs no other repair again. From a version before 1.261220.1, the repairs of the versions you skip run in the same start, as [Repairs of 1.261220.1](#repairs-of-1-261220-1) describes.

| Repair | What it changes |
| --- | --- |
| `ctem-merge-urgency-repair` | A merge gave the case left the most urgent priority and the earliest SLA of the cases it folded, even of a case proven not affected. An open case gets back the priority and the SLA it had before such a merge, with the case note `Priority put back: it came from a merged case proven not affected (#6450)`, followed by the old and new values. Its due date goes too, when it is still the one the merge gave, and so does an SLA breach recorded since the merge, when the SLA put back is still ahead. The repair skips a demo case, a case whose severity or SLA changed after the merge, a case merged or split again since, and a case that a more urgent signal joined since. It also skips a merge where XTM One cannot prove from its records that each folded case was not affected. |

At the end, it logs one line, `CTEM #6450 merge urgency repair at upgrade:`, with how many cases it read, repaired, found changed since and could not prove. A repair that cannot run logs `CTEM merge urgency repair at upgrade not run:` and the error.

The ticket sync changes too. At its next sync, XTM One reads each ticket that an earlier version recorded without saying who wrote it. It writes again only the tickets it can prove it created. Any other ticket stays as it is, and gets the approved remediation steps as one comment. [XTM One 1.261222.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261222-0) lists the change.

### Repairs of 1.261220.1

XTM One 1.261221.0 and 1.261221.1 bring no new repair. XTM One 1.261220.1 brings twelve new repairs, and runs `ctem-gate-answer-repair` again with new rules. From an earlier version, the repairs of the versions you skip run in the same start, as [Repairs of 1.261216.1](#repairs-of-1-261216-1) and [Repairs of 1.261215](#repairs-of-1-261215) describe: a repair that two of these versions change runs once, with the rules of the new one. In the order they run:

| Repair | What it changes |
| --- | --- |
| `ctem-has-cve-key-repair` | OpenCTI relates a CVE to one software per product, and XTM One recorded one signal per CVE and product family: a vendor with one software per hardware model gave many signals for one CVE. These signals fold into one signal per CVE, with every product in its evidence. A signal in a case, or one a person dismissed, is not folded. A folded signal outside a case goes back to **New**, and is decided again. When an organization fails, the repair tries again 6 hours later at the earliest. |
| `ctem-has-lens-repair` | The OpenCTI signals that relate a software to a vulnerability move to the **World** lens when their software is nothing of your organization, and to the **Inside** lens when it is. |
| `ctem-case-issue-fold` | The duplicate members of one case, with the same source, CVEs and assets, fold into the oldest. Their history rows go, and the history row of the member kept says how many signals joined. The signals stay linked to the case. |
| `ctem-upgrade-member-repair` | In each open upgrade case, the signals on assets that do not run the product of the case move out, and go back to **New** to be decided again. The case gets the note `moved out (#6328):`, with how many members left and the product. A signal of a dependency, a signal that names no asset, and a case whose running assets cannot be read stay as they are, and no case is emptied. |
| `ctem-case-gate-route-repair` | An open decision of a case routed to a team, that an agent sent to one person, moves to the team. A note on the card names the team and the person it waited for. |
| `ctem-gate-answer-repair` | Runs again. A person's answer that accepts the risk on any decision of a case, not only on the accept and remediation decisions, closes its open case as **Accepted risk**, when the option or the words name the risk. A person's answer in their own words, with no option, of the last 30 days that nothing applied, asks the case to read it again, once: the newest answer of each open case not closed since. The agent of the case reads the words by their meaning, with their typos or in another language, and applies the decision they give. |
| `ctem-aikido-bare-name-repair` | The Aikido signals left **Unmatched** on a repository named without its owner get the `owner/name` your inventory holds, and are decided again. |
| `ctem-signal-source-repair` | The sources that agents wrote in their own words, such as the name of their run, move to the integration they name, else to the integration a control read, else to `xtm_one`: the **Source** filter of the **Signals** page no longer lists them one by one. The text written stays in the evidence of the signal. A source that an API caller or a webhook recorded stays as it is. |
| `ctem-lookup-wait-repair` | The **Unmatched** signals decided without their OpenCTI read, those whose retries had stopped included, go back to **New**. They wait for OpenCTI, and are read again at once: from 1.261220.1, these retries never stop. A signal a person dismissed stays as it is. |
| `ctem-mapped-cve-repair` | The CVE that the relevance analysis mapped an advisory ID of an open case to, such as a `GHSA-` or `AIKIDO-` ID, is recorded on the case: its header then gives the CVSS, KEV and EPSS. |
| `ctem-unaffected-close-repair` | An operating system patch case that XTM One closed as not relevant, every member read as not affected, is decided again with the OS build of its assets and the findings still open at the source. It reopens when one of its members is exposed, with one history line that names them. Otherwise it stays closed. |
| `ctem-case-device-id-repair` | The hosts that the decisions recorded as not in your inventory lose the device IDs of a directory, such as Entra or Intune, and the values your inventory now holds. A patch case closed while an evidence request asked about a host gets one history line that names the host and the request, and is not reopened. |
| `ctem-threat-reach-backfill` | An open threat case opened on assets with no verified version closes as not relevant when each of its signals is now **Unmatched**. A case the Threat Relevance Analyst scored relevant, a case with a validation or a ticket, a demo case, and a case past **Waiting for decision** stay open. A case whose decision waits for a person gets that close as the recommended option of its decision instead. |

The ticket sync changes too. A ticket that a relink to another ticket retired while it was still open or in progress, before 1.261220.1, is read again at the next sync, for its status only: when it is done, the re-test of the assets it covers starts. From 1.261220.1, a relink keeps the previous ticket followed, unless that ticket is gone.

### Repairs of 1.261216.1

XTM One 1.261216.1 runs three repairs again, with new rules. From a version before 1.261215.0, the repairs of 1.261215 run in the same start, as [Repairs of 1.261215](#repairs-of-1-261215) describes.

| Repair | What it changes |
| --- | --- |
| `ctem-gate-answer-repair` | A case closed as **Accepted risk** from the accept card, without a typed reason, recorded the text of the option clicked as its reason. When the card proposed a reason, that reason replaces it, with the case note `Accepted reason corrected: the card's proposed reason replaces the option text recorded at the accept.` An open case in **Waiting for decision** whose gates are all answered, and that waits only on an agent's read or a fact no source reads, moves to **Analyzing**. |
| `ctem-device-case-fold-repair` | Each open case that folds the devices of one failing control is checked against the control's current read. The devices it shows healthy leave the case, those it lists again or newly come back or join. A case whose devices changed gets the note `Members reconciled with the current control read at upgrade (#5987)`, with how many devices moved, and its open decision is asked again, naming only the devices still failing. A case whose devices did not change is left as it is. |
| `ctem-vulnerability-backfill` | An open vulnerability case in **New**, **Analyzing** or **Waiting for decision**, opened on an agent's signal that names a host without its running version, closes as not relevant when no installed software of the inventory gives that version either. A case whose decision waits for a person gets that close as the recommended option of its decision instead. |

The ticket sync changes too. An open CTEM ticket that several open cases follow, in Jira, ServiceNow or GitHub Issues, is written again at its next sync as one ticket for all of them. Its summary names the oldest case and how many more, such as `(and 2 more CTEM cases)`, and its description holds one section per case. A ticket that each of its cases linked by hand keeps its description. A write that fails is tried again at the sync after.

### Repairs of 1.261215

The versions 1.261215 bring these repairs of the open CTEM cases:

| Repair | What it changes |
| --- | --- |
| `ctem-split-fold-repair` | An open case that a manual split left empty folds into the case its issues went to. |
| `ctem-priority-fill-repair` | An open case that a split or a merge left without a severity takes the severity of its members, or of the cases it came from. |
| `ctem-device-case-fold-repair` | The open patch cases of one CVE or one fix, one per device, fold into one case. The most urgent severity and the earliest deadline win, and the members, the history and the tickets move to the case left. The open decision cards of the folded cases are cancelled, and the case left gets one remediation decision that names every device. A card a person answered stays as it is. A case closed as an accepted risk is not folded: a note on the case left names the device that stays an accepted risk. |
| `ctem-family-key-repair` | Runs again: the vulnerability signals of one software family that a build tag, such as `b3309`, split into several merge into one. |

Expect a burst of case notes and refreshed decision cards on the first start of the worker. Two of these repairs record their end only when every part of them succeeds. `ctem-device-case-fold-repair` runs again at the next start of the worker. `ctem-family-key-repair` logs the organization that failed, repairs the others, and tries again 6 hours later at the earliest, so a worker that restarts again and again does not start its scan each time.

Two other changes run once:

- The open CTEM tickets that the ticket sync created, in Jira, ServiceNow or GitHub Issues, get their description written again at their next sync, in the layout of 1.261215, with the sections "Why", "Steps", "Affected assets", "Done when" and "Links". A ticket recorded by hand and then linked to the sync keeps its description. A write that fails is tried again at the sync after.
- With the migrations of 1.261215.1, the `owner` of the assets moves to `device_user` for the assets of Intune, Tanium, Defender, CrowdStrike and SentinelOne, and to `asset_owner` for the others. Its log lines start with `#5583:`. [XTM One 1.261215.1](/deploy/upgrade/breaking-changes/#xtm-one-1-261215-1) lists the change.

## Watch the first findings pushes after 1.261215.0

From 1.261215.0, a run of the OpenCTI, OpenCRQ or OpenAEV destination of the CTEM signals reads every open finding its filters select, one page at a time, and sends each page before it reads the next. Before, a run stopped at 20,000 findings for OpenCTI, and at 50,000 for OpenCRQ and OpenAEV. Now only a read budget of 600 seconds cuts a run: the card of the destination then says how many findings wait for the next run, and that nothing is withdrawn until all are read. The next run goes on where the cut run stopped. When a restart of the worker cuts a run, the card says when, and when the next try starts. From 1.261222.0, a page that fails to read, or a worker that stops, no longer loses the progress either: the next run goes on after the last page the module accepted. Up to 1.261221.1, it started again from the first finding.

A run withdraws the findings that are fixed, gone or out of its filters only when it reads every finding, from the first. A cut run withdraws nothing, and neither does the run that resumes it. A capped run of 1.261214.0 withdrew nothing either: the first whole run after the upgrade can withdraw many findings at once.

The first runs after the upgrade push what the old cap left out. Give `xtm-one-worker` memory headroom, as [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit) describes, and watch the cards of the **Destinations** tab of **Signals configuration**, as [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules) describes. [XTM One 1.261215.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261215-0) lists the change.

## Renamed variables

XTM One no longer reads these old names. Rename them in your override file and your secrets before you upgrade, as [Breaking changes](/deploy/upgrade/breaking-changes/#xtm-one-1-261214-0) explains:

| Old name | New name |
| --- | --- |
| `OPENGRC_API_URL` | `OPENCRQ_API_URL` |
| `CUSTOM_TOOL_DOCKER` | `CUSTOM_TOOL_SANDBOX`, which takes `docker` where the old one was `true` |

## Leave the published registration token

An XTM One whose `PLATFORM_REGISTRATION_TOKEN` is `xtm-default-registration-token` runs with a published value, and so does one installed with the module's Compose file and an empty `PLATFORM_REGISTRATION_TOKEN`, which falls back to it. That value keeps the registered platforms connected, but registers no new one and changes no registered address, and XTM One sends the platforms no license certificate: a platform whose Enterprise Edition comes from the license of XTM One cannot prove it. In xtm-docker, an empty token refuses every registration instead, and the secrets script of [Install with Docker Compose](/deploy/install/docker-compose/) sets one of your own.

:::steps
1. Generate a token: `openssl rand -hex 32`.
2. Set it as `PLATFORM_REGISTRATION_TOKEN` on XTM One and as the registration token of every OpenCTI, OpenAEV and OpenCRQ connected to it: `XTM__XTM_ONE_TOKEN`, `OPENAEV_XTM_ONE_TOKEN`, `XTM_ONE__TOKEN`. A platform that keeps the old value is refused.
3. Restart XTM One, then the platforms.
4. Run the **Security audit**: the finding on the registration token passes. Then review the registered platforms in :menu[Administration > Settings > Integrations > Catalog]: a new token does not end a registration made with the published value, and the audit names any registration it does not expect.
:::

## Roll back

:::steps
1. Stop XTM One.

   ```bash
   docker compose stop xtm-one xtm-one-worker
   ```

2. Restore the `xtm_one` database from the backup of step 1, and the bucket from the same moment, as [Back up and restore](/deploy/operate/backup/) describes. A database and a bucket from two different moments leave files without records, or records without files.
3. Pin the previous version again with the pinning commands, then start XTM One.

   ```bash
   docker compose up -d xtm-one xtm-one-worker
   ```
:::

:::example[Upgrade XTM One at Grand Meridian Hotels]
On Sunday night, before the Monday 08:00 run of the "Weekly Velvet Harbor brief", Marc Dupuis moves the XTM One of Grand Meridian Hotels from `1.261110.2` to `1.261231.0`, past the HTTP/2 change of 1.261112.0. The hotels run the CTEM loop, so he goes through `1.261228.1` first. The Nginx in front of it speaks HTTP/1.1 to browsers, so he first adds one line under `listen 443 ssl;` in its server block, `xtm-one.grand-meridian.example`, which already turns buffering off and waits 300 seconds:

```nginx
http2 on;
```

After `sudo nginx -t` and `sudo systemctl reload nginx`, the `curl` check prints `2`. He dumps `xtm_one` to `backup/xtm_one.dump`, copies `.env`, and pins the versions:

```bash
OPENCTI_VERSION=7.261223.0
OPENAEV_VERSION=3.261230.0
XTM_ONE_VERSION=1.261228.1
OPENCRQ_VERSION=0.261227.0
```

His override file still sets `OPENGRC_API_URL=http://opencrq:3002`: before the upgrade, he renames it `OPENCRQ_API_URL`, since XTM One 1.261214.0 no longer reads the old name. It mounts no volume on XTM One and sets no CPU limit on `xtm-one-worker`, so the images that now run as the user `1001` and the background work of 1.261220.1 need nothing more. The platform is registered with the XTM Hub and sends mail through the hotels' relay: he leaves `XTM_HUB_CONNECTIVITY_EMAIL_ENABLED` unset, so the administrators get an email when the XTM Hub has not confirmed the registration for 24 hours. His uptime monitor polls `/api/health/ready`, which needs no API key. The analysts' Claude Code signs in with its metadata document, so self-registration can stay off. His override file sets no `ENABLED_FEATURES`. After the pinning commands, he runs `docker compose pull xtm-one xtm-one-worker`, stops XTM One, and runs `docker compose run --rm xtm-one python -m app.migrate`, which logs `Database schema migrated; the rollout can replace the pods`. After `docker compose up -d xtm-one xtm-one-worker`, the readiness answer is `"status":"ok"` two minutes later. In the log of `xtm-one-worker`, each `CTEM upgrade repair` line reads `ended in the worker`, the last one `ctem-vulnerability-backfill`, and no CTEM repair line reads `failed`. The open patch cases of each CVE on the hotel laptops now stand as one case per CVE.

He dumps `xtm_one` again, sets `XTM_ONE_VERSION=1.261231.0`, and runs the same commands. `FORWARDED_ALLOW_IPS` already names the address of the hotels' Nginx, so the new record of webhook calls holds the address of each sender. He keeps the 90 days of audit log retention that the hotels' privacy notice states. The lobby wallboard read the activity stream with `?token=` in its address: before the upgrade, he moves the key to the `Authorization: Bearer` header. The seasonal resorts leave devices off the network for up to five months, so he raises **Stale after (days)** to 160 first. In the log of `xtm-one-worker`, the seven repairs, from `ctem-signal-routes-upgrade` to `ctem-finding-kind-correction`, read `ended in the worker`. After the first daily pass of the inventory, **Audit logs** hold one `retention_purge` entry, with the laptops of a hotel the group sold last year.
:::

## What's next

- [Upgrade the XTM stack](/deploy/upgrade/), to upgrade the other platforms with it.
- [Compatibility matrix](/deploy/upgrade/compatibility/), for the versions that work together.
- [Monitor and troubleshoot XTM One](/deploy/operate/xtm-one/), when the new version does not start.
