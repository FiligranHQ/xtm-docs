---
title: Configure OpenCRQ
description: Finish the setup of OpenCRQ after the install and sign in to its first tenant, then set its database, storage, XTM One, connector, telemetry and HTTP settings.
doc_type: how-to
products:
  - opencrq
personas: [platform-engineer]
owner: docs-opencrq
last_reviewed: 2026-11-20
---

This page sets the configuration an OpenCRQ deployment needs: where its database and file storage are, how it reaches XTM One, which tools each tenant reads, what it reports, and how it listens. Every setting is an environment variable of the `opencrq` service, read when the platform starts. OpenCRQ starts with the rest of the XTM stack, as [Install with Docker Compose](/deploy/install/docker-compose/) describes: [Finish the setup after the install](#finish-the-setup-after-the-install) gives it its public URL, then XTM One's administrator signs in to its first tenant. Come back here to connect tenants to OpenCTI and OpenAEV, size the database connections, turn the usage telemetry off, or move a service out of the stack. The settings not covered here, such as the background jobs, are in the [OpenCRQ configuration](/reference/opencrq/configuration/) reference.

::diagram{id=deploy-configure-opencrq}

## What xtm-docker runs for OpenCRQ

::diagram{id=deploy-install-opencrq}

`modules/opencrq.yml` adds three services to the stack:

| Service | What it does | When |
| --- | --- | --- |
| `opencrq-db-init` | Creates the role of OpenCRQ, `OPENCRQ_POSTGRES_USER`, not a superuser, and the `opencrq` database it owns, in the shared `pgsql` instance. OpenCRQ connects as that role | At each start; it sets the role's password from `.env` again, and changes nothing else once they exist |
| `opencrq-bucket-init` | Creates the OpenCRQ bucket in the shared S3 storage, with the AWS command line interface: in production, OpenCRQ never creates it | At each start; it changes nothing once the bucket exists |
| `opencrq` | OpenCRQ itself, the image `docker.io/filigran/opencrq`, public on Docker Hub, at the version xtm-docker pins (`0.261206.0` at commit `81e87e5` of xtm-docker, the state these pages describe). It listens on port 3002, published on the port `OPENCRQ_PORT` of the host, 8082 by default, and answers its health check on port 8444 inside the container | Once both jobs succeeded and XTM One is healthy |

The stack also gives the shared PostgreSQL 1 GB of shared memory, which the large queries of OpenCRQ need, and lets XTM One reach OpenCRQ inside the stack (`OPENCRQ_API_URL=http://opencrq:3002`).

| `.env` setting | Default | What it sets |
| --- | --- | --- |
| `OPENCRQ_EXTERNAL_SCHEME`, `OPENCRQ_HOST`, `OPENCRQ_PORT` | `http`, `localhost`, `8082` | The public URL of OpenCRQ. It is also its identity towards XTM One: the tokens OpenCRQ signs name it, and the tokens XTM One sends must be addressed to it. `OPENCRQ_PORT` is also the port of the host that publishes OpenCRQ |
| `OPENCRQ_POSTGRES_USER`, `OPENCRQ_POSTGRES_PASSWORD` | `opencrq`, drawn by `init-env.sh` | The PostgreSQL role of OpenCRQ, which must differ from `POSTGRES_USER`, `XTM_ONE_POSTGRES_USER` and `OPENAEV_POSTGRES_USER`. Set the role once: changed after the first start, the `opencrq` database and its tables stay owned by the old role. Without the password, `opencrq-db-init` fails and OpenCRQ does not start |
| `OPENCRQ_ADMIN_TOKEN` | A UUID version 4, drawn by `init-env.sh` | The admin token of the OpenCRQ API (`APP__ADMIN__TOKEN`): see [Sign in the first time and keep an emergency account](/deploy/configure/first-access/#opencrq). Another value stops OpenCRQ at start |
| `OPENCRQ_S3_BUCKET` | `opencrq` | The bucket of OpenCRQ in the shared S3 storage |

OpenCRQ registers with XTM One with `PLATFORM_REGISTRATION_TOKEN`, as OpenCTI and OpenAEV do. Its users sign in through XTM One: OpenCRQ keeps no password, and has no sign-in form of its own. OpenCRQ also reaches the internet: `telemetry.ocrq.filigran.io` for the anonymous usage telemetry, on by default; `raw.githubusercontent.com` for the default threats, once a tenant loads them; and the CVE sources (NIST, FIRST and CISA), once a tenant administrator turns them on. See [Network and ports](/deploy/plan/network/#outbound-connections).

At its first start, OpenCRQ creates its first tenant, `Default`, with the identifier `01a043da-ff47-72c2-aaa4-7da56d85c83e`. The connections to OpenCTI and OpenAEV are set per tenant, by the tenant's identifier, and `modules/opencrq.yml` sets them for that same identifier: the first tenant is connected from that start, as [Connect the first tenant](#connect-the-first-tenant) shows.

OpenCRQ adds two processes to the host: the HTTP server, with a heap of 512 MB, and the worker that runs the background jobs, with a heap of 4,096 MB. Plan about 5 GB for OpenCRQ on top of what the rest of the stack needs, and about 50 more PostgreSQL connections at peak: see [Requirements](/deploy/plan/requirements/) and [Sizing](/deploy/plan/sizing/).

## Finish the setup after the install

OpenCRQ starts with the rest of the stack. These steps give it its public URL and check that it registered with XTM One. You need:

- The stack installed and running as [Install with Docker Compose](/deploy/install/docker-compose/) describes, with `PLATFORM_REGISTRATION_TOKEN` set to a value of your own: see [Connect the modules to each other](/deploy/configure/connect-modules/#register-the-platforms-with-xtm-one). Run the commands of this page from its folder.
- The host name users will type, such as `opencrq.example.com`, served over HTTPS by your reverse proxy: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/). OpenCRQ can also serve HTTPS itself, with a certificate of its own: see [HTTP and processes](#http-and-processes). XTM One sends users back to OpenCRQ at that URL after they sign in, and accepts it only over HTTPS, or on `localhost` for a trial. The session cookie of OpenCRQ is `Secure`: over plain HTTP, browsers keep it on `localhost` only.
- The credentials of XTM One's administrator, the account of `XTM_ADMIN_EMAIL` in `.env`: until you add members to the first tenant, it is the only account that can open OpenCRQ.

:::steps
1. Check the public URL of OpenCRQ in `.env`, which [Configure the stack](/deploy/install/docker-compose/#configure-the-stack) sets with the other platforms.

   ```bash
   grep -E '^OPENCRQ_(EXTERNAL_SCHEME|HOST|PORT)=' .env
   ```

   :::verify
   `OPENCRQ_EXTERNAL_SCHEME=https`, `OPENCRQ_HOST=opencrq.example.com` and `OPENCRQ_PORT=443`. `OPENCRQ_PORT` is the port of the public URL, 443 behind the reverse proxy. xtm-docker publishes OpenCRQ on that port of the host too: `docker-compose.override.yml` publishes it on `127.0.0.1:8082` instead, as [Configure the stack](/deploy/install/docker-compose/#configure-the-stack) writes it. After a change, run `docker compose up -d`.
   :::

2. Check that OpenCRQ runs. Its first start creates its tables and loads the reference catalogues: allow a minute or two. The stack runs the version of OpenCRQ that xtm-docker pins, such as `docker.io/filigran/opencrq:0.261206.0`, unless you [pinned other image versions](/deploy/install/docker-compose/#pin-the-image-versions).

   ```bash
   docker compose ps opencrq-db-init opencrq-bucket-init opencrq --all --format '{{.Service}} {{.State}} {{.Health}}'
   docker compose exec opencrq wget -qO- http://localhost:8444/health
   ```

   :::verify
   Both jobs show `exited`, and `opencrq` shows `running healthy`. Then `{"healthy":true,...}`, with the state of each process: each line `childrenHealthStates` lists says `RUNNING`.
   :::

3. Check that OpenCRQ registered with XTM One.

   ```bash
   docker compose logs opencrq | grep "Registered with XTM One"
   ```

   The line names the version of XTM One, and `eeEnabled` says whether OpenCRQ runs the Enterprise Edition after that answer: from the XTM license, or from a Filigran license installed on the platform, as [The edition](#the-edition) describes. OpenCRQ registers when it starts, then every 5 minutes. A `XTM One registration failed` line with HTTP 401 means that XTM One refused the token. Either OpenCRQ and XTM One hold different values, as after a `docker compose restart` that kept the old ones, or the token is the published default `xtm-default-registration-token`, which cannot register a new platform. Set a value of your own in `PLATFORM_REGISTRATION_TOKEN` and run `docker compose up -d`.

4. Put the reverse proxy in front of port 8082 of the host, for `opencrq.example.com`. Sign-in goes through this URL: XTM One sends the browser back to `https://opencrq.example.com/api/auth/xtm/callback`, and a sign-in started at another address first moves the browser there.

   :::verify
   ```bash
   docker compose logs opencrq | grep "Sign-in with XTM One stays off"
   ```
   The command prints nothing. A line means the public URL of OpenCRQ is neither HTTPS nor `localhost`: XTM One would refuse it, so nobody can sign in. Fix `OPENCRQ_EXTERNAL_SCHEME` and run `docker compose up -d` again.
   :::

   A page that stays blank in the browser was served over plain HTTP at an address other than `localhost`: the browser then asks for its scripts over HTTPS, at an address that does not serve them. The log of `opencrq` says `OpenCRQ was opened at http://`, with the address the browser used and the public URL of OpenCRQ, once per address every 5 minutes. Open the `https://` address, and check that the reverse proxy sends the `X-Forwarded-Proto: https` header, which tells OpenCRQ the browser used HTTPS.
:::

## Sign in to OpenCRQ

OpenCRQ has no first-administrator form. The account of XTM One's `ADMIN_EMAIL` (`XTM_ADMIN_EMAIL` in xtm-docker) is OpenCRQ's super administrator: every right on the platform and in every tenant, given again at each sign-in, without being a member of any group. Another XTM One administrator gets no right in OpenCRQ from that role. The super administrator signs in to the first tenant and gives it the name of the organization OpenCRQ prices risk for.

:::steps
1. Open `https://opencrq.example.com` in a browser and click **Sign in with XTM One**.
2. Sign in to XTM One with the account of `XTM_ADMIN_EMAIL`. If XTM One already has a session in this browser, it sends you back at once.
3. OpenCRQ opens in the `Default` tenant, on its **Get started** wizard the first time.
4. Open :menu[Settings > Security], choose **Platform** at the top of the menu, and open **Tenants**.
5. Choose **Rename** in the actions menu of the `Default` card, enter the **Name** of the organization, and click **Save**.
:::

::screenshot{id=opencrq-install-first-tenant alt="The Tenants page of the platform shows the card of the tenant OpenCRQ created at its first start, with its number of members."}

To name the tenant from the first start instead, set `INITIAL_TENANT__NAME` on the `opencrq` service before that start: see [Connectors of each tenant](#connectors-of-each-tenant).

The tenant starts with an **Admin** group and a **Connectors** group, and with no member: you reach it as super administrator, tagged **Super Administrator** in its **Users** list, without belonging to it. Add its people from :menu[Settings > Security > Users] with **Add members**: see [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/). Until someone is a member of a tenant or of a platform group, anyone else who signs in reads **Nobody has access to OpenCRQ yet**. The page names the XTM One account they used, says to sign in with XTM One's platform administrator account and add the team from :menu[Settings > Security > Users], and leads to this section with **Read the setup guide**. Once someone has access, a person who is a member of nothing reads **You don't have access to OpenCRQ yet**, with the account they used, and asks an administrator for access. Without a license, a platform serves this one tenant; with one, it serves several :ee[]. In the Community Edition, **Create** on the **Tenants** page carries an **EE** chip, and opens **Multiple tenants are an Enterprise Edition feature** instead of the creation panel, with the ways to the Enterprise Edition that [The edition](#the-edition) lists: see [Run several tenants in one platform](/opencrq/administer/tenants/).

When the sign-in does not work:

| OpenCRQ shows | What it means |
| --- | --- |
| **XTM One is unavailable**, with **Try again** | XTM One does not answer OpenCRQ, or has given it no sign-in client yet. There is no other way in. Check that XTM One is healthy, that `PLATFORM_REGISTRATION_TOKEN` is not the published default (XTM One then creates no sign-in client), and the reverse proxy step of [Finish the setup after the install](#finish-the-setup-after-the-install). Then click **Try again** |
| **You are not signed in**, with the reason | XTM One refused or interrupted the sign-in, or it was cancelled. Click **Sign in with XTM One** again |
| **You are not signed in**, with **Your XTM One account cannot be matched to an account here. Ask an administrator.** | Another OpenCRQ account, tied to another XTM One user, already holds the email of this XTM One user, whatever its case. A pending account, one an administrator added by email and that nobody has signed in to yet, is not refused: the first XTM One user who signs in with its email takes it. The log of `opencrq` says `Sign-in with XTM One refused: email of another account`, with the XTM One subject (`sub`) of the user it refused. An XTM One user deleted and created again comes back with a new subject: OpenCRQ refuses them the same way, and nothing in its interface ties their old account to the new one |
| **Nobody has access to OpenCRQ yet**, with the account you signed in with | Nobody is a member of a tenant or of a platform group yet, and you signed in with another XTM One account than its administrator. Click **Sign out**, sign out of XTM One too, and sign in again with the account of `XTM_ADMIN_EMAIL`, which then adds the others |
| **You don't have access to OpenCRQ yet**, with the account you signed in with | Other people have access, but your account is a member of no tenant and of no platform group. Ask an administrator of OpenCRQ to add you with **Add members**, or sign out and sign in with the account they added |

To give an XTM One user created again their OpenCRQ account back, tie that account to their new subject in the database. Read the `sub` of the refused sign-in in the log of `opencrq`, then run this on the `opencrq` database, with their email:

```sql
UPDATE users SET xtm_subject = '<new sub>' WHERE lower(email) = lower('<their email>');
```

They then sign in to their old account, with its groups and its work.

## Connect the first tenant

xtm-docker connects the first tenant, `01a043da-ff47-72c2-aaa4-7da56d85c83e`, to the stack's OpenCTI and OpenAEV, with their admin tokens: `modules/opencrq.yml` writes that identifier in the names of the connector variables. You have nothing to set. The OpenAEV connector comes up enabled at the first start, with the service account `OpenAEV (deployment)`. For OpenCTI, the worker runs a background job that creates in OpenCTI the Live Stream `OpenCRQ threat feed`, which carries the threats, the reports, and the threats' `targets`, `uses` and `attributed-to` relationships, then binds the connector to it with the service account `OpenCTI (deployment)`. OpenCRQ does not wait for OpenCTI: the job tries again while OpenCTI is still starting, and runs again about every 5 minutes until the connector is bound, so an OpenCTI that becomes healthy after OpenCRQ needs no restart. The OpenCTI token needs **Manage data sharing** or **Bypass all capabilities** for that, which the admin token holds: see [Link OpenCRQ to OpenCTI and OpenAEV](/deploy/configure/connect-modules/#link-opencrq-to-opencti-and-openaev). The tenant's **Integrations** shows both connectors enabled.

A tenant's identifier is in its :menu[Settings > Parameters], under **Identifier**. OpenCRQ skips a connection that names a tenant it does not hold. If you set `INITIAL_TENANT__ID` on the `opencrq` service, or if your first tenant has another identifier, such as one created before xtm-docker named it, set the variables [Connectors of each tenant](#connectors-of-each-tenant) lists for that identifier in `docker-compose.override.yml`. Do the same to connect another tenant, created in the Enterprise Edition, then run `docker compose up -d`.

The links OpenCRQ builds to OpenCTI and OpenAEV objects, and the **Filigran products** menu next to the OpenCRQ logo, open each product at the public URL the product gives itself. OpenCRQ reads it with the tenant's connector token: OpenCTI's `platform_url` setting, which `APP__BASE_URL` sets, and OpenAEV's `platform_base_url` of `/api/settings`, which `OPENAEV_BASE-URL` sets. xtm-docker sets both to the public URLs of `.env`, such as `https://opencti.example.com`. OpenCRQ keeps the URL an hour. When it cannot read it, OpenCRQ logs `Product public URL unknown, using the connection URL`, uses the URL of the tenant's connection, `http://opencti:8080` in xtm-docker, which only the containers of the stack reach, and asks again a minute later. A product the tenant is not connected to opens its page on filigran.io instead.

OpenCRQ does not read `XTM__OPENCTI_URL` and `XTM__OPENAEV_URL`. xtm-docker still sets them on the `opencrq` service, under `# Product switcher`, and OpenCRQ ignores them: to change where its links lead, change the base URL of OpenCTI or OpenAEV.

:::example[Bring OpenCRQ into service in Example CERT's stack]
Example CERT runs the XTM stack for its member hotel chains, with OpenCTI at `https://opencti.example.com`, XTM One at `https://xtm-one.example.com` and OpenCRQ at `https://opencrq.example.com`, for Grand Meridian Hotels and the other members. Once the stack runs, its platform engineer checks OpenCRQ:

```bash
grep -E '^OPENCRQ_(EXTERNAL_SCHEME|HOST|PORT)=' .env
docker compose logs opencrq | grep -E "Registered with XTM One|Sign-in with XTM One stays off"
```

`.env` holds the three values of the public URL, and the log of `opencrq` shows `Registered with XTM One`, and no `Sign-in with XTM One stays off` line. Once the reverse proxy publishes `opencrq.example.com`, the CERT's administrator, `admin@example.com` in XTM One (`XTM_ADMIN_EMAIL`), clicks **Sign in with XTM One** and lands in the `Default` tenant. They rename it `Grand Meridian Hotels` on the **Tenants** page. Its :menu[Settings > Parameters] shows the **Identifier** `01a043da-ff47-72c2-aaa4-7da56d85c83e`, the one `modules/opencrq.yml` connects. Its **Integrations** show the OpenCTI and OpenAEV connectors enabled: OpenCTI was still starting when OpenCRQ started, and the job of the worker created the Live Stream `OpenCRQ threat feed` with the admin token a few minutes later, without a restart. The administrator then adds Grand Meridian's risk manager with **Add members**.
:::

## How OpenCRQ reads its settings

- **A variable per key.** The key in upper case, with `__` between its levels: `POSTGRES__POOL_MAX` is `postgres.pool_max`. Lists take commas.
- **Checked at start.** OpenCRQ checks the whole configuration against its schema when it starts. A value of the wrong type, a blank `XTM_ONE__*` key, or a block set halfway stops the platform with a message that names the key. A blank `POSTGRES__*` value passes this check, `POSTGRES__PORT` as `0`, and OpenCRQ connects with it as it is. A blank `FILE_STORAGE__*` value passes it too, and the bucket check at start then decides; a blank `FILE_STORAGE__ENDPOINT` makes OpenCRQ call Amazon S3 in `FILE_STORAGE__REGION`. Nothing is reloaded while it runs: after a change, recreate the container with `docker compose up -d`.
- **Defaults in the image.** The image ships the defaults of the background jobs, the recomputations and the processes. A variable overrides its key.

## Database

| Variable | Default | What it sets |
| --- | --- | --- |
| `POSTGRES__HOST`, `POSTGRES__PORT` | Required | Where PostgreSQL listens |
| `POSTGRES__DATABASE` | Required | The database OpenCRQ owns. It creates its tables there at each start, through its migrations |
| `POSTGRES__USER`, `POSTGRES__PASSWORD` | Required | The role it connects as, the owner of the database |
| `POSTGRES__POOL_MAX` | `20`, at least `10` | The connections each process may open in its pool |

The migrations create the `unaccent` extension. The owner of the database can create it, but a managed service that allows extensions one by one refuses any it does not list, and OpenCRQ then stops at its first start: on Azure Database for PostgreSQL, add `unaccent` to the `azure.extensions` server parameter first.

Count the connections against PostgreSQL's `max_connections`, shared with the other modules of the instance. With the default `split` profile, OpenCRQ runs two processes, each with its own pool of `POSTGRES__POOL_MAX` connections. Each process also keeps one connection per listener of database notifications: three in the HTTP server, four in the worker. The worker keeps 5 more connections for the job runtime. Plan about 50 connections with the defaults.

A database serves one release of OpenCRQ at a time, among the releases from 0.261202.0 on, which name their database connections after themselves. A newer release that starts on the database ends the connections of older ones, logging `Terminated the database connections of older releases`, and records itself in the database once its migrations are done. From then on, an older release stops at its next connection to the database. One that still runs, as during a rolling update, logs `A newer release has taken over the database, stopping sibling processes and waiting to be stopped`, and its readiness check answers unhealthy until it is stopped, while its liveness check stays healthy so that a supervisor does not restart it: see [Probe the health of OpenCRQ](#probe-the-health-of-opencrq). One that starts again on that database, such as an older image, exits at start with `The database belongs to release …, newer than this process's …`, and Docker restarts it again and again without it becoming healthy. Keep these rules around a takeover:

- **Go back with the backup.** To go back to an older release, restore the backup taken before the upgrade: see [Upgrade](/deploy/upgrade/). When the newer release brought no database migration, the database is still the older one's, and the backup is not needed. Stop every instance of OpenCRQ, run `DELETE FROM platform_metadata WHERE key = 'release_fence';` on the `opencrq` database, then start the older image: it keeps everything written since the upgrade.
- **A failed upgrade records nothing.** A newer release whose migrations fail logs `Migration failed`, rolls them back and stops without recording itself. Once it has stopped, start the older image again: it runs on the database without the backup. Restore the backup only once the newer release has recorded itself.
- **No connection pooler in transaction mode.** OpenCRQ does not support PgBouncer or another pooler in transaction mode between it and PostgreSQL. Such a pooler names the connections itself, so the newer release can no longer tell those of an older one apart.
- **Connections of other roles.** The newer release ends only the connections of the roles its own PostgreSQL user is a member of, as PostgreSQL allows. An older release connected as another role, such as after you rotated the credentials to a new user, keeps its connections until it reconnects. The newer release then logs `Older releases are connected under another database role, which this one cannot terminate` at error, with their number in `unreachable`.
- **Warnings, not errors.** An older process that a newer release stops logs warnings: its lost connections, the takeover, and the writes refused while it stops. An older image refused at start still logs `Engines start error` at error. A connection lost for another reason, such as a PostgreSQL restart, a network drop or an operator, logs `A database error occurred. The pool will attempt to reconnect.` as a warning too. OpenCRQ then tries again every 5 seconds, logging `Could not reconnect to the database. Retrying in 5 seconds...`. The first failure is a warning when it is itself a lost connection, and an error otherwise, such as `ECONNREFUSED` while PostgreSQL restarts. Each later failure in a row is an error, unless a newer release refused the connection: that stays a warning.
- **Exit code 75.** A process the takeover stopped exits with code 75. The process manager the image runs does not exit with it: the container waits to be stopped, as [Probe the health of OpenCRQ](#probe-the-health-of-opencrq) describes. Started without the process manager, the `index`, `index-http` and `index-worker` entry points exit with 75 and do not wait.

After an upgrade, a browser tab opened before it keeps the interface of the previous release. The tab asks OpenCRQ for its version every 5 seconds, and once the version differs, shows **A new version is available. This tab still runs the previous version. Reload it to use the new one.**, with **Reload**. Users who close the notice see it again only for a later version.

Give PostgreSQL at least 1 GB of shared memory (`shm_size: 1gb` in Docker Compose, a memory `emptyDir` on Kubernetes). With the 64 MB a container gets by default, a large query fails with `could not resize shared memory segment`, and the background job that ran it fails with it.

## File storage

OpenCRQ keeps the files people upload, such as the STIX bundles of the **Threats** page, in an S3-compatible bucket, each tenant under its own prefix. The file storage is optional:

| What you set | What OpenCRQ does |
| --- | --- |
| No `FILE_STORAGE__*` variable | Starts without file storage: on the **Threats** page, **Analyze new bundle** is greyed out, with **File storage is not configured** |
| The block, with wrong keys, a bucket that does not exist, or an endpoint whose host does not resolve | Stops at start with a message: `File storage is misconfigured — fix FILE_STORAGE__* before restarting` |
| The block, with storage that refuses the connection or does not answer, such as a wrong port or a stopped MinIO | Starts, logs `File storage is temporarily unreachable at startup`, and tries again at the first upload or download |

| Variable | Default | What it sets |
| --- | --- | --- |
| `FILE_STORAGE__ENDPOINT` | Required in the block | The S3 API, such as `http://rustfs:9000` |
| `FILE_STORAGE__ACCESS_KEY`, `FILE_STORAGE__SECRET_KEY` | Required in the block | The keys OpenCRQ signs in with |
| `FILE_STORAGE__BUCKET` | `opencrq` | The bucket. Create it before the first start: OpenCRQ never creates it in production |
| `FILE_STORAGE__REGION` | `eu-west-3` | The region the S3 client sends. Any value works for MinIO-compatible storage |

## XTM One

OpenCRQ does not start without XTM One. It registers with XTM One when it starts and every 5 minutes, which brings back its edition, and XTM One calls it as the person who asks when an AI agent works on its data.

| Variable | What it sets |
| --- | --- |
| `XTM_ONE__URL` | Where OpenCRQ reaches XTM One. An internal address works, such as `http://xtm-one:4000` |
| `XTM_ONE__TOKEN` | The registration token, the value of `PLATFORM_REGISTRATION_TOKEN` on XTM One |
| `XTM_ONE__PLATFORM_URL` | The public URL of OpenCRQ, such as `https://opencrq.example.com`. It names OpenCRQ in the tokens it signs and in its registration |
| `XTM_ONE__ENABLED` | Nothing: XTM One cannot be turned off. Leave it out; any value other than `true` stops the platform |

Keep these rules:

- **Your own registration token.** Set it before the first start: OpenCRQ registers with XTM One with this token, and the registration brings both the sign-in through XTM One and the XTM license. XTM One refuses to register a new platform with its published default token, `xtm-default-registration-token`, with HTTP 401: it keeps only the heartbeat of a platform registered earlier, and withholds the XTM license from it.
- **Public and internal URLs.** OpenCRQ reads XTM One's public identity from `/xtm/auth/metadata` on `XTM_ONE__URL`, once an hour, and uses it for the tokens and for the links users follow to XTM One. When `XTM_ONE__PLATFORM_URL` does not resolve inside Docker, set `OPENCRQ_API_URL` on the `xtm-one` service to the internal address of OpenCRQ, as xtm-docker does ([What xtm-docker runs for OpenCRQ](#what-xtm-docker-runs-for-opencrq)).
- **Reading OpenCTI and OpenAEV as each member.** The **Across the XTM Platform** panel, and the threats when the OpenCTI connector's **Threat visibility** is **By each member's rights in OpenCTI**, read OpenCTI and OpenAEV with the member's own rights. OpenCRQ gets the member's token from XTM One, at `POST /xtm/auth/exchange`, addressed to OpenCTI's `platform_url` or to the URL of the OpenAEV connection: XTM One gives it only for a product registered with it under that URL, and only to a member whose XTM One account is active. Otherwise those reads are **Unavailable**, and with the default **Threat visibility**, members may read that some threats are hidden for now. **As the service account** shows every member what the connector reads: see [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/).
- **The edition.** The Enterprise Edition of OpenCRQ comes from the XTM license that XTM One returns at registration, which OpenCRQ verifies, or, until it expires, from a Filigran license installed on the platform before 17 November 2026. It brings more than one tenant and the Ask Ariane assistant: see [The edition](#the-edition).
- **When XTM One is down.** OpenCRQ and its health check keep running, but nobody can sign in to the interface, and the people already signed in keep it at most one hour after they last signed in. Service account tokens and `APP__ADMIN__TOKEN` keep working on the API, and Ask Ariane is unavailable: see [When XTM One is down](#when-xtm-one-is-down).

### The edition

OpenCRQ checks the XTM license again at every registration, every 5 minutes, against the certificate authority of Filigran built into its image:

- A license that verifies grants the Enterprise Edition for 7 days, in memory, never past the date the table below gives for its type. Each later verified answer renews it.
- A readable answer whose license does not verify, or that carries no license, ends the Enterprise Edition granted by XTM One at once. OpenCRQ logs why in a warning, such as `XTM One returned an XTM license that does not entitle this platform, so it stays in Community Edition`.
- An outage, a refused registration or an unreadable answer changes nothing: the grant runs until its 7 days are over.

| License type | Entitles OpenCRQ until |
| --- | --- |
| `standard`, `lts`, `nfr` | 90 days after its expiry date |
| `trial` | Its expiry date |
| `ci` | 45 minutes after the creation of the OpenCRQ instance, and never more than 365 days after the start of the license |

At start, the features that depend on the edition wait up to 5 seconds for the first answer of XTM One, then serve the Community Edition until that answer lands. With the `split` profile, the HTTP process registers and passes the grant on to the worker, which gets it at once even when it starts after that answer. The grant lives in memory: after a restart, a platform without an installed license is in the Community Edition until a registration succeeds.

OpenCRQ switches to the Enterprise Edition once a Filigran license is installed in XTM One: the next registration brings it, within 5 minutes. On a Community Edition platform, the **Filigran license** card of :menu[Settings > Parameters] shows the ways to it. So do the dialogs that open from the Ask Ariane launcher and from **Create** on the **Tenants** page:

- **Install the license in XTM One**, for a user with the platform capability **Manage Users**: a link that opens XTM One in a new tab, where its administrator installs the license, as [What each edition of XTM One brings](/xtm-one/administer/editions/) describes.
- **Contact sales** and **Start free trial**, for every user: both open the Filigran website in a new tab. The free trial is a license of XTM One, which covers OpenCRQ once OpenCRQ is registered with it.

When the license from XTM One does not entitle this instance, such as an expired one, the card and the dialogs still offer **Contact sales** and **Start free trial**, without the install link. They offer nothing while XTM One cannot be reached, refuses the registration, withholds the license, such as from a platform registered with the published default token, or sends one that OpenCRQ cannot verify: fix the link to XTM One first. See [Check the edition, XTM One and the usage telemetry](/opencrq/configure/parameters/#check-the-edition-xtm-one-and-the-usage-telemetry).

### When XTM One is down

When XTM One is down, OpenCRQ and its health check keep running, and so do its connectors and background jobs. Nobody can sign in to the interface, though: the sign-in page shows **XTM One is unavailable**, with **Try again**, and OpenCRQ has no other way in. A session opened through XTM One lasts one hour from that sign-in, and only a new sign-in through XTM One renews it. The people already signed in keep the interface at most one hour after they last signed in. Service account tokens and the token of `APP__ADMIN__TOKEN` keep working on the API: see [Sign in the first time and keep an emergency account](/deploy/configure/first-access/#opencrq).

Every signed-in user sees a message that names the cause, followed by what it takes away: Ask Ariane, and for a platform XTM One entitled, the end date of its Enterprise Edition.

| Message | The registration got | Usual cause |
| --- | --- | --- |
| **XTM One cannot be reached.** | A network error, no answer within 30 seconds, or an HTTP status other than 2xx, 401 and 403 | XTM One is stopped, or `XTM_ONE__URL` does not reach it |
| **This platform's registration with XTM One is refused.** | HTTP 401 or 403 | A token that differs from `PLATFORM_REGISTRATION_TOKEN` on XTM One, or a proxy in front of XTM One |
| **This platform's registration with XTM One got an answer that cannot be read.** | A 2xx answer that is not a registration | A wrong `XTM_ONE__URL`, a captive portal, or a version of XTM One that OpenCRQ does not read |

The message shows when the first registration since the start fails, or when the attempts keep failing 10 minutes after the last success: one lost heartbeat shows nothing. It clears once a registration succeeds. None of the three ends a granted Enterprise Edition: the grant runs until its 7 days are over.

## Connectors of each tenant

The credentials of a connector are set per tenant, never in the interface: two tenants can read two different OpenCTI instances. A variable takes the identifier of the tenant, shown as **Identifier** in :menu[Settings > Parameters]: `CONNECTORS__<NAME>__<tenant identifier>__<FIELD>`.

At its first start, on a platform without any tenant, OpenCRQ creates one, so that you can write its connector variables before that start:

| Variable | Default | What it sets |
| --- | --- | --- |
| `INITIAL_TENANT__ID` | `01a043da-ff47-72c2-aaa4-7da56d85c83e` | The identifier of that first tenant, a UUID |
| `INITIAL_TENANT__NAME` | `Default` | Its name, which administrators can change afterwards |

`INITIAL_TENANT__NAME` counts only while the platform holds no tenant: once one exists, changing it renames nothing. `INITIAL_TENANT__ID` is read at every start too: it names the tenant of the `APP__ADMIN__TOKEN` account and of the accounts `/api/xtm/peer-tokens` creates, as [Sign in the first time](/deploy/configure/first-access/#opencrq) describes. Changing it later creates no tenant. If the creation fails, OpenCRQ logs `Creating the initial tenant failed, booting without it` and starts without it. Every other tenant gets its identifier when an administrator creates it: see [Run several tenants in one platform](/opencrq/administer/tenants/).

| Connector | Variables, after `CONNECTORS__` and the tenant identifier | Without them |
| --- | --- | --- |
| CISA KEV, FIRST EPSS | None | No variable needed. Off until a tenant administrator binds a service account in **Integrations** |
| NIST NVD | `NIST__…__API_KEY` | Off until a tenant administrator binds a service account in **Integrations**. Without a key, it runs at NVD's lower rate limit |
| OpenCTI | `OPENCTI__…__URL`, `OPENCTI__…__TOKEN` | Inactive for the tenant |
| OpenAEV | `OPENAEV__…__URL`, `OPENAEV__…__TOKEN` | Inactive for the tenant |
| Microsoft Defender, through Microsoft Graph | `MICROSOFT_GRAPH__…__AZURE_TENANT_ID`, `__CLIENT_ID`, `__CLIENT_SECRET` | Inactive for the tenant |
| Drata | `DRATA__…__API_KEY`, and `__URL` (`https://public-api.drata.com` by default; `https://public-api.eu.drata.com` for an EU account), `__WORKSPACE_ID` (`1` by default) | Inactive for the tenant |

The OpenCTI and OpenAEV connectors come up enabled once their variables are set. At each start, OpenCRQ binds the OpenAEV connector to a service account when nobody configured it, and queues a background job for each tenant connected to OpenCTI. The job creates the Live Stream `OpenCRQ threat feed` in OpenCTI, or puts its filter back, and binds the OpenCTI connector to a service account when nobody configured it. While that connector has no binding, as when OpenCTI does not answer yet, OpenCRQ runs the job again about every 5 minutes. A binding a tenant administrator made is kept. See [Link OpenCRQ to OpenCTI and OpenAEV](/deploy/configure/connect-modules/#link-opencrq-to-opencti-and-openaev). Another connector with its variables set still waits for a tenant administrator to give it a service account in **Integrations**: see [Let integrations sign in with service accounts](/opencrq/administer/service-accounts/). The [connectors reference](/reference/opencrq/connectors/) says what each one brings and when it runs, and the connector pages say what each tool must grant: [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/), [Import OpenAEV results](/opencrq/use/sources/openaev/).

## Telemetry

The `TELEMETRY__*` variables form two groups. `TELEMETRY__USAGE__*` sets the anonymous usage telemetry OpenCRQ sends to Filigran: what it sends, and how to check or stop it, is in [Check or stop the usage telemetry sent to Filigran](/opencrq/administer/telemetry/). `TELEMETRY__OBSERVABILITY__*` sets the observability metrics, traces, logs and profiles it sends to your own tools: see [Observability metrics](/deploy/operate/metrics/).

OpenCRQ accepts no other `TELEMETRY__*` variable. An unknown one stops the platform at start with `Unrecognized key` and the name of the key under `telemetry`, rather than leaving a transport off without a word. The names of earlier builds count as unknown, so rename them:

| Name in earlier builds | Name now |
| --- | --- |
| `TELEMETRY__TAGS` | `TELEMETRY__USAGE__TAGS` |
| `TELEMETRY__APPLICATION_NAME` | `TELEMETRY__OBSERVABILITY__SERVICE_NAME` |
| `TELEMETRY__TRACES__ENABLED`, `TELEMETRY__TRACES__EXPORTER_OTLP` | `TELEMETRY__OBSERVABILITY__OTLP__TRACES__ENABLED`, `TELEMETRY__OBSERVABILITY__OTLP__TRACES__EXPORTER` |
| `TELEMETRY__LOGS__ENABLED`, `TELEMETRY__LOGS__EXPORTER_OTLP` | `TELEMETRY__OBSERVABILITY__OTLP__LOGS__ENABLED`, `TELEMETRY__OBSERVABILITY__OTLP__LOGS__EXPORTER` |
| `TELEMETRY__METRICS__OTLP__*` | `TELEMETRY__OBSERVABILITY__OTLP__METRICS__*` |
| `TELEMETRY__METRICS__PROMETHEUS__*` | `TELEMETRY__OBSERVABILITY__PROMETHEUS__*` |
| `TELEMETRY__PYROSCOPE__*` | `TELEMETRY__OBSERVABILITY__PYROSCOPE__*` |

| Variable | Default | What it sets |
| --- | --- | --- |
| `TELEMETRY__USAGE__ENABLED` | `true` | `false` turns the usage telemetry off: OpenCRQ counts nothing, never contacts Filigran's collector, and logs `Anonymous usage telemetry is disabled by TELEMETRY__USAGE__ENABLED=false, nothing is counted or sent` |
| `TELEMETRY__USAGE__TAGS` | Empty | Tags of the deployment, separated by commas, such as `saas,eu-west`, sent with the usage data. OpenCRQ trims, lowercases, deduplicates and sorts them |

The usage telemetry sends counts over the whole platform, such as the number of tenants, users, risk scenarios and the risk engine runs OpenCRQ keeps, and whether it runs in the Enterprise Edition: no names and no content. The HTTP process only counts. The process that runs the background jobs, the worker with the default `split` profile, sends the counts to `https://telemetry.ocrq.filigran.io` every 6 hours. It checks every 5 minutes, and a lease in the database lets one export through every 6 hours, however many workers run and however often they restart: a new platform sends its first export about 5 minutes after the worker starts. Each export first checks that the collector answers, and logs `Anonymous usage telemetry export attempted`, with the outcome. When the collector does not answer, as on a platform without internet access, OpenCRQ records the attempt and tries again 6 hours later, without a restart.

The **Usage telemetry** card of a tenant's :menu[Settings > Parameters] shows the state of the telemetry, such as **Enabled** when the last export reached the collector, **Collector unreachable**, or **Late** when no worker seems to send, and the date of the **Last successful export**: see [Check or stop the usage telemetry sent to Filigran](/opencrq/administer/telemetry/). Set `TELEMETRY__USAGE__*` for the whole platform: under `PROCESS_MANAGER__<profile>__<process>__`, it stops the platform at start with `telemetry.usage cannot be set per process: set it in the global configuration`.

## HTTP and processes

| Variable | Default | What it sets |
| --- | --- | --- |
| `HTTP_SERVER__HOST`, `HTTP_SERVER__PORT` | None | Where the interface and the API listen in the container, such as `0.0.0.0` and `3002`. Required for the interface and the API: without them, OpenCRQ starts with no HTTP server |
| `HTTP_SERVER__HTTPS_CERT__KEY`, `HTTP_SERVER__HTTPS_CERT__CRT` | None | The private key and the certificate OpenCRQ serves HTTPS with on `HTTP_SERVER__PORT`, each as PEM content or as the path of a PEM file in the container. Set both, or neither for plain HTTP |
| `HEALTHCHECK_HTTP_SERVER__PORT` | Required | The port of the health check, such as `8444`, which serves the readiness and liveness checks of [Probe the health of OpenCRQ](#probe-the-health-of-opencrq) |
| `HTTP_SERVER__PUBLIC_PORT`, `HEALTHCHECK_HTTP_SERVER__PUBLIC_PORT` | None | The ports published on the host, for the logs only |
| `HTTP_SERVER__MAX_RESPONSE_ITEMS` | `20000` | The most items one API call returns. Above it, the call is refused with `PAYLOAD_TOO_LARGE` |
| `PROCESS_MANAGER__PROFILE` | `split` | `split` runs the HTTP server and the background worker as two processes. `monolith` runs one process, for development only |
| `PROCESS_MANAGER__HEARTBEAT_TIMEOUT` | `60000` | The milliseconds without a heartbeat from a process after which the health check answers unhealthy |

xtm-docker sets neither HTTPS variable: OpenCRQ serves plain HTTP inside the stack, and the reverse proxy serves HTTPS to the browsers. To serve HTTPS from OpenCRQ itself, without a proxy that terminates TLS in front of it, set both. Keep these rules:

- **The key and the certificate.** The key is an unencrypted PEM private key. The certificate is a PEM certificate, or a chain that starts with it, and must match the key. A value that starts with `-----BEGIN` is read as PEM content, such as a Kubernetes secret put in the variable; any other value is read as a file path. An empty value counts as unset.
- **Both or none.** With one of the two set, OpenCRQ stops at start with a message that names the missing one, such as `HTTP_SERVER__HTTPS_CERT__CRT is missing: serving HTTPS needs both HTTP_SERVER__HTTPS_CERT__KEY and HTTP_SERVER__HTTPS_CERT__CRT`. A file it cannot read, a key that is encrypted or not a key, or a certificate that does not match the key also stops it, with a message that names the variable.
- **HTTPS only on that port.** A plain HTTP request on `HTTP_SERVER__PORT` gets a `308` redirection to the same host and path over `https://`, or a `400` with `This address requires HTTPS.` when it carries no usable `Host` header, and OpenCRQ logs a warning that holds `reached the HTTPS port`, at most once per address every 5 minutes. Every address that leads to this port must then start with `https://`, such as `XTM_ONE__PLATFORM_URL` and `OPENCRQ_API_URL` on XTM One, and a proxy or an ingress in front of OpenCRQ must reach it over HTTPS too. The health check stays plain HTTP on its own port.

Each process of a profile takes its own settings under `PROCESS_MANAGER__<profile>__<process>__`. The worker of the `split` profile has a heap of 4,096 MB (`PROCESS_MANAGER__SPLIT__WORKER__MEMORY`) and the HTTP process 512 MB (`PROCESS_MANAGER__SPLIT__HTTP__MEMORY`): raise the worker's for a large estate, and the container's memory limit with it.

### Probe the health of OpenCRQ

The health check of OpenCRQ listens in plain HTTP on `HEALTHCHECK_HTTP_SERVER__PORT`, `8444` in xtm-docker, and answers a readiness check and a liveness check:

| Path | Answers `200` when | Body |
| --- | --- | --- |
| `/health/ready`, and every other path, `/health` included | Every process of the profile runs and sent a heartbeat within `PROCESS_MANAGER__HEARTBEAT_TIMEOUT` | `{"healthy":true,"childrenHealthStates":[...]}` |
| `/health/live` | The same, or the platform waits to be stopped after a newer release took over its database | `{"live":true,"waitingToBeStopped":false,"childrenHealthStates":[...]}` |

Otherwise each answers `503`, with `healthy` or `live` set to `false`. Each entry of `childrenHealthStates` names a process, its status, such as `BOOTING` while it starts or `RUNNING`, and its last heartbeat. While the processes start, both checks answer `503`: the first start creates the tables and loads the reference catalogues, which takes a minute or two.

xtm-docker probes `http://localhost:8444/health`, the readiness check, every 10 seconds, after a start period of 120 seconds. On an orchestrator that restarts a container whose liveness fails, such as Kubernetes, point the liveness probe at `/health/live` and the readiness probe at `/health/ready`, and give the liveness probe a delay longer than the first start. A liveness probe on `/health` would restart a platform that a newer release took the database from, and its older image then stops at start: see [Database](#database).

:::warning
Leave `PLATFORM_SEED__ENABLED` and `PLATFORM__RESET_ON_VERSION_CHANGE` unset in production. The first loads demonstration data; the second deletes the whole database when the version of OpenCRQ changes.
:::

On a demonstration or test platform, `PLATFORM_SEED__ENABLED=true` loads demonstration data at start: users, risk scopes with their assets and findings, threats, and priced risk scenarios. It loads them only on a platform that has no user yet, and reads these keys:

| Variable | What it sets |
| --- | --- |
| `PLATFORM_SEED__ADMIN__EMAIL` | The email of the platform administrator the seed creates. Required |
| `PLATFORM_SEED__ADMIN__PASSWORD` | The password every seeded user gets in XTM One, when the seed creates them there. OpenCRQ stores it nowhere. Required |
| `PLATFORM_SEED__XTM_ONE_ADMIN__EMAIL`, `PLATFORM_SEED__XTM_ONE_ADMIN__PASSWORD` | An administrator of the XTM One in `XTM_ONE__URL`, without a second factor, that the seed signs in as to create the seeded users in XTM One, so that people can sign in as them. Unset, the seeded users exist in OpenCRQ only, and none of them can sign in |
| `PLATFORM_SEED__LARGE_ESTATE__ENABLED` | `true` adds a large estate for performance tests, over a million rows that take minutes to write. `false` by default |
| `PLATFORM_SEED__LARGE_ESTATE__ASSETS` | How many supporting assets that estate has, `100000` by default |
| `PLATFORM_SEED__LARGE_ESTATE__FINDINGS` | How many findings it puts on them, `300000` by default |
| `PLATFORM_SEED__LARGE_ESTATE__MAPPED_ASSETS` | How many of those assets its risk scope covers, `30000` by default, 3 at least |
| `PLATFORM_SEED__HNDL_DEMO__ENABLED` | `true` adds to the demonstration data a risk scope of its own for harvest now, decrypt later scenarios: assets that carry customer and research data, what two runs of the post-quantum TLS check of OpenAEV found on them, and a supplier. `false` by default |

:::example[Connect Grand Meridian's tenant to OpenCTI and OpenAEV]
Example CERT runs OpenCRQ for Grand Meridian Hotels, whose tenant identifier is `01a043da-ff47-72c2-aaa4-7da56d85c83e`: OpenCRQ created that tenant at its first start. Its platform engineer connects the tenant to the CERT's OpenCTI, to read the threats against the hospitality sector, to its OpenAEV, to read the simulation results of the hotels, and to the NVD with an API key. The tokens live in `.env`, as `GRAND_MERIDIAN_OPENCTI_TOKEN`, `GRAND_MERIDIAN_OPENAEV_TOKEN` and `NVD_API_KEY`. In `docker-compose.override.yml`, under the `opencrq` service, these variables replace the ones xtm-docker sets for the same tenant with the admin tokens:

```yaml
    environment:
      - CONNECTORS__OPENCTI__01a043da-ff47-72c2-aaa4-7da56d85c83e__URL=http://opencti:8080
      - CONNECTORS__OPENCTI__01a043da-ff47-72c2-aaa4-7da56d85c83e__TOKEN=${GRAND_MERIDIAN_OPENCTI_TOKEN}
      - CONNECTORS__OPENAEV__01a043da-ff47-72c2-aaa4-7da56d85c83e__URL=http://openaev:8080
      - CONNECTORS__OPENAEV__01a043da-ff47-72c2-aaa4-7da56d85c83e__TOKEN=${GRAND_MERIDIAN_OPENAEV_TOKEN}
      - CONNECTORS__NIST__01a043da-ff47-72c2-aaa4-7da56d85c83e__API_KEY=${NVD_API_KEY}
```

The user of `GRAND_MERIDIAN_OPENCTI_TOKEN` holds **Manage data sharing** in OpenCTI. After `docker compose up -d`, the OpenCTI and OpenAEV connectors of the tenant come up enabled in **Integrations**, OpenCTI holds the Live Stream `OpenCRQ threat feed`, the threats of Velvet Harbor and Ember Tide stream in, and the hotels' simulation results follow every hour. The NIST NVD connector runs once a tenant administrator binds a service account to it in **Integrations**.
:::

## Where the data is

| Data | Where |
| --- | --- |
| Risk scopes, assets, scenarios, prices, settings | The `opencrq` database of `pgsql`, in the `pgdata` volume |
| STIX bundles uploaded on the **Threats** page | The `opencrq` bucket of `rustfs`, in the `s3data` volume |

Back them up with the rest of the stack: see [Back up and restore](/deploy/operate/backup/). OpenCRQ keeps nothing else: the container can be recreated at any time.

## What's next

- [OpenCRQ configuration](/reference/opencrq/configuration/), every key with its variable, type and default, including the background jobs.
- [Observability metrics](/deploy/operate/metrics/), to scrape the metrics of OpenCRQ and send its traces, logs and profiles to your tools.
- [Background processes](/reference/opencrq/processes/), what the worker runs and when.
- [Connect the modules to each other](/deploy/configure/connect-modules/), for the registration token XTM One shares with every platform.
