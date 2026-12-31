---
title: Start the whole stack on an existing deployment
description: Bring a deployment that ran only some modules of the XTM stack to the whole stack, which xtm-docker now always starts, with what to check and what happens to the data.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-11-13
---

The official Docker deployment, [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker), has no optional module: `docker compose up -d` starts the whole XTM platform, 33 services. XTM One, OpenCTI, OpenAEV, OpenCRQ, XTM Composer, their default integrations and the shared services always run together. This page brings a deployment that ran only some of them, with a `COMPOSE_PROFILES` line in `.env`, to the whole stack: what to clean in `.env`, what to check on the host, and what happens to the data.

::diagram{id=deploy-install-modules}

## Before you start

- A stack installed from xtm-docker, as [Install with Docker Compose](/deploy/install/docker-compose/) describes. Run the commands of this page from its folder.
- For OpenCRQ, the admin of XTM One, who signs in to it with XTM One and lands in its first tenant, `Default`, which OpenCRQ creates at its first start: see [Sign in to OpenCRQ](/deploy/configure/opencrq/#sign-in-to-opencrq).
- A host sized for the whole stack: 32 GB of RAM at least, 64 GB for production, and 50 GB of free disk. [Sizing](/deploy/plan/sizing/) says how much each module needs.
- A backup of the volumes and of `.env`: see [Back up and restore](/deploy/operate/backup/).
- A deployment that chose its modules with `COMPOSE_PROFILES` is older than the first release of xtm-docker: its `.env` has no `XTM_STACK_GEN`, and it is generation 0. Its data moves with the steps of [What happens to the data](#what-happens-to-the-data).

## What the stack runs

`docker-compose.yml` includes one file per shared service, under `infra/`, and one file per module, under `modules/`. Every service they list starts, except `opensandbox`, which starts only with its profile.

| File | Services |
| --- | --- |
| `modules/xtm-one.yml` | `xtm-one`, `xtm-one-worker`, `xtm-one-db-init` |
| `modules/opencti.yml` | `opencti`, `worker`, and the default connectors: `connector-export-file-stix`, `connector-export-file-csv`, `connector-export-file-txt`, `connector-import-file-stix`, `connector-import-document`, `connector-import-file-yara`, `connector-analysis`, `connector-import-external-reference`, `connector-opencti`, `connector-mitre` |
| `modules/openaev.yml` | `openaev`, `openaev-db-init`, and the default collectors and injectors: `collector-mitre-attack`, `collector-openaev`, `collector-atomic-red-team`, `collector-nvd-nist-cve`, `injector-nmap`, `injector-nuclei` |
| `modules/opencrq.yml` | `opencrq`, `opencrq-db-init`, `opencrq-bucket-init` |
| `modules/xtm-composer.yml` | `xtm-composer`, `rsa-key-generator` |
| `infra/*.yml` | `elasticsearch`, `rabbitmq`, `redis`, `pgsql` (PostgreSQL with pgvector), `rustfs` (RustFS, the S3 storage), and `opensandbox`, with its profile only |

XTM Composer always manages both OpenCTI and OpenAEV.

## Move to the whole stack

:::steps
1. Stop the stack, then get the current deployment. If `docker volume ls` lists a volume whose name ends in `pgsqldata` or `pgsqlxtmonedata`, follow [Move to the shared PostgreSQL instance](/deploy/upgrade/#move-to-the-shared-postgresql-instance) instead of this step first.

   ```bash
   docker compose down
   git pull
   ```

2. Upgrade `.env` and the volumes to generation 1, as step 3 of [Upgrade a stack of generation 0](/deploy/upgrade/#upgrade-a-stack-of-generation-0) describes:

   ```bash
   sh upgrade/gen-0-to-1.sh
   ```

   When `.env` still has `MINIO_ROOT_USER`, as a generation-0 `.env` has, the script rebuilds `.env` from `.env.sample` and keeps the previous one in `.env.<date>.bak`. If you already renamed `MINIO_ROOT_USER` by hand, it leaves `.env` as it is: put the `MINIO_ROOT_USER` line back before you run it. It keeps your value of every variable `.env.sample` lists, and renames the variables that changed name, such as `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` to `S3_ACCESS_KEY` and `S3_SECRET_KEY`. It gives every variable your `.env` lacks, whatever its module, the value `init-env.sh` would give it. That is a fresh secret for a password, a secret key, an admin token, a health check key, an encryption key or salt, the registration token and the OpenSandbox API key, such as `OPENAEV_POSTGRES_PASSWORD`, new in generation 1. The mail passwords, the tokens of the export connectors and the NVD API key stay empty, and the others most often take the value of `.env.sample`. It drops every other line: `XTM_COMPOSER_OPENCTI_ENABLE` and `XTM_COMPOSER_OPENAEV_ENABLE`, which turned XTM Composer off for one platform, `COMPOSE_PROFILES`, which listed the modules to start, and any variable of your own that `docker-compose.override.yml` reads: copy those back from the `.bak` file. The only profile left is `opensandbox`, which starts the OpenSandbox server of XTM One: if you run it, add `COMPOSE_PROFILES=opensandbox` to `.env` again.

   The script needs the PostgreSQL volume of generation 0. If `docker volume ls` lists no volume ending in `pgsqlshareddata`, nor a `pgdata` volume that a start of the new stack already filled, the script rebuilds `.env`, then stops at its step 2 with `pgsqlshareddata does not exist`. It then neither gives `s3data` to RustFS nor writes `XTM_STACK_GEN=1`: ask Filigran support before you go on.

3. Check that no secret kept a value of `.env.sample`, and that `.env` has every variable of the current `.env.sample`. The script keeps your value of every variable `.env.sample` lists, sample values included.

   ```bash
   grep -E '^[A-Z0-9_]*(PASSWORD|_PASS|TOKEN|KEY|SALT)=' .env | grep -icE 'changeme|00000000-0000|xtm-default-registration-token'
   comm -23 <(grep -oE '^[A-Z0-9_]+=' .env.sample | sort) <(grep -oE '^[A-Z0-9_]+=' .env | sort)
   ```

   The first command prints `0`, `SMTP_PASSWORD` and `IMAP_PASSWORD` aside until you set your mail relay. A value such as `ChangeMe`, `ChangeMe_UUIDv4`, `00000000-0000-0000-0000-000000000000` or `xtm-default-registration-token` needs a fresh one: a UUID for the admin tokens and health check keys, a 32-byte base64 key for `OPENCTI_ENCRYPTION_KEY` (`openssl rand -base64 32`), and a long random string for the others (`openssl rand -hex 24`). PostgreSQL keeps the password of its superuser, `POSTGRES_PASSWORD`, and RabbitMQ that of `RABBITMQ_DEFAULT_PASS`, from their first start in their volume. If they already ran, change it in the service first, with `ALTER ROLE` or `rabbitmqctl change_password`, or the modules can no longer connect. The roles of XTM One, OpenAEV and OpenCRQ take their new password from their `*-db-init` job at the next start. `XTM_ONE_SECRET_KEY`, `OPENAEV_ADMIN_ENCRYPTION_KEY` and `OPENAEV_ADMIN_ENCRYPTION_SALT` encrypt what XTM One and OpenAEV store, such as the API keys of XTM One's models and the secret settings of OpenAEV's integrations. On a module that already ran, a fresh value leaves them unreadable: enter them again after the start. XTM One also signs its sessions with `XTM_ONE_SECRET_KEY`, so every user signs in again. The second command prints nothing. Set the public URL of each new platform too, as [Configure the stack](/deploy/install/docker-compose/#configure-the-stack) describes.

4. Prepare the host for the services you did not run. If Elasticsearch did not run, raise `vm.max_map_count` to `1048576`, as [Prepare the host](/deploy/install/docker-compose/#prepare-the-host) does. If `docker-compose.override.yml` binds the published ports to the host itself, add the services that were not in it, such as `openaev` or `elasticsearch`, and rename a `minio` service of the file `rustfs`.

5. If you pinned other versions than those of xtm-docker, run the commands of [Pin the image versions](/deploy/install/docker-compose/#pin-the-image-versions) again: they pinned only the images of the services that ran, and now pin those of the whole stack.

6. Start the stack.

   ```bash
   docker compose up -d --remove-orphans
   ```

   Docker Compose downloads the images of the versions xtm-docker pins, creates the services that did not run and recreates those whose configuration or image changed. This step also upgrades the modules that already ran: read [Upgrade](/deploy/upgrade/) before you run it. The first start of OpenCTI or OpenAEV creates its indices and databases: allow a few minutes.

   :::verify
   ```bash
   docker compose config --services | wc -l
   docker compose ps --format '{{.Service}} {{.Health}}' | grep -E '^(opencti|openaev|xtm-one|opencrq) '
   ```
   The first command prints `33`, or `34` if you kept `COMPOSE_PROFILES=opensandbox`. Each platform then says `healthy`.
   :::
:::

The new platforms then register with XTM One on their own when they start, with `PLATFORM_REGISTRATION_TOKEN`, unless `.env` still holds the published default `xtm-default-registration-token`. XTM One then refuses every new platform with HTTP 401, and keeps only the heartbeat of the platforms registered earlier. Set a random value first (`openssl rand -hex 32`): `docker compose up -d` gives it to XTM One and to every platform. Check their registration and the links between the modules, as [Connect the modules to each other](/deploy/configure/connect-modules/) describes.

## What happens to the data

The data of the modules that already ran stays in their volumes, and a platform that starts for the first time creates its own beside it. `upgrade/gen-0-to-1.sh` moves what generation 1 changed: it copies PostgreSQL from `pgsqlshareddata` to `pgdata`, gives the `s3data` volume, written by MinIO or Silo, to the user of RustFS, and gives OpenAEV a PostgreSQL role of its own. A stack whose `docker volume ls` lists a volume ending in `pgsqldata` or `pgsqlxtmonedata` kept OpenAEV and XTM One there: without [Move to the shared PostgreSQL instance](/deploy/upgrade/#move-to-the-shared-postgresql-instance), they start on empty databases.

The volumes are shared between modules:

| Volume | Shared by |
| --- | --- |
| `esdata` | OpenCTI and OpenAEV |
| `pgdata` | OpenAEV, XTM One and OpenCRQ |
| `s3data` | OpenCTI, OpenAEV, XTM One and OpenCRQ |
| `redisdata` | OpenCTI and XTM One |
| `amqpdata` | OpenCTI and OpenAEV |
| `rsakeys` | XTM Composer |

Their names start with `COMPOSE_PROJECT_NAME`, `xtm_` by default.

## Stop the whole stack

`docker compose down` stops every container of the stack. The volumes stay. `docker compose down -v` deletes them, with the data of every module.

## What's next

- [Connect the modules to each other](/deploy/configure/connect-modules/), after a platform starts for the first time.
- [XTM Composer](/deploy/integrations/composer/), to run more integrations than the default ones.
- [Back up and restore](/deploy/operate/backup/), to keep the volumes and `.env` together.
