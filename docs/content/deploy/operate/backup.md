---
title: Back up and restore
description: Back up every store of the XTM stack together, with an Elasticsearch snapshot, PostgreSQL dumps and copies of the other volumes, and restore them on an empty deployment.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
---

This page backs up a Docker Compose deployment of the XTM stack, [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker), and restores it on an empty one. You get one consistent backup of all its data: the knowledge in Elasticsearch, the databases in PostgreSQL, the files in S3 storage, the other volumes and the secrets. The platforms are stopped during the backup, so plan a maintenance window.

::diagram{id=deploy-operate-backup}

## What to back up

The data of the stack lives in six Docker volumes and one file. Their names start with `COMPOSE_PROJECT_NAME` from `.env` (`xtm` in `.env.sample`), for example `xtm_esdata`.

| What | Where | Holds | Backed up with |
| --- | --- | --- | --- |
| Elasticsearch | Volume `esdata` | The knowledge of OpenCTI, and the indices OpenAEV builds from its PostgreSQL database | A snapshot |
| PostgreSQL | Volume `pgdata` | The `openaev`, `opencrq` and `xtm_one` databases | `pg_dump` |
| S3 storage (RustFS) | Volume `s3data` | The files of OpenCTI, OpenAEV, OpenCRQ and XTM One | A copy of the volume |
| Redis | Volume `redisdata` | Cache, sessions and live events | A copy of the volume |
| RabbitMQ | Volume `amqpdata` | The queues and the messages waiting in them | A copy of the volume |
| XTM Composer key | Volume `rsakeys` | The private RSA key XTM Composer decrypts the integrations' secrets with: OpenCTI and OpenAEV encrypt them with its public key | A copy of the volume |
| Secrets | File `.env` | Passwords, tokens and the encryption keys of the platforms | A copy of the file |

:::warning[Back up the secrets with the data]
The platforms encrypt part of their data with keys from `.env`, such as `OPENCTI_ENCRYPTION_KEY`, `OPENAEV_ADMIN_ENCRYPTION_KEY` and `XTM_ONE_SECRET_KEY`, and the secrets of the integrations for the key in `rsakeys`: with another key, XTM Composer cannot read them and does not deploy the integrations that hold one. Data restored without the same keys cannot be read. Keep the backup as safe as the secrets it holds.
:::

### Why everything is backed up together

A platform keeps one piece of information in several stores. OpenCTI writes an imported file to S3 storage and indexes it in Elasticsearch; OpenAEV and XTM One keep their records in PostgreSQL and their files in S3 storage. Stores backed up at different times disagree after a restore: a record points to a file that is missing, or the other way round. So the procedure below stops everything that writes, the platforms, their workers, the integrations of the Compose files and those XTM Composer deployed, then backs up every store at the same point in time.

Elasticsearch does not support restoring from a copy of its data folder, even a stopped one: back it up with a snapshot. The other volumes are copied while their service is stopped.

## Before you start

- The stack runs and is healthy: see [Check that the platforms are healthy](/deploy/operate/health-probes/).
- Free disk space for the backup: about the size of the six volumes. `docker system df -v` gives their size.
- A snapshot repository for Elasticsearch, prepared once as below.

### Prepare the snapshot repository

Elasticsearch writes snapshots to a folder declared in its `path.repo` setting. These steps make a folder `es-snapshots`, in the `xtm-docker` folder, that repository.

:::steps
1. Create the folder. Elasticsearch runs as user `1000` and group `0` in its container, and needs to write to it.

   ```bash
   mkdir -p es-snapshots
   chmod g+rwx es-snapshots
   sudo chgrp 0 es-snapshots
   ```

2. Declare it in `docker-compose.override.yml`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes. If the file exists, add the `elasticsearch` part to it.

   ```yaml
   services:
     elasticsearch:
       environment:
         - path.repo=/usr/share/elasticsearch/snapshots
       volumes:
         - ./es-snapshots:/usr/share/elasticsearch/snapshots:z
   ```

   The `z` option relabels the folder for SELinux, as xtm-docker does for its own mounts. Without it, on an SELinux host such as Fedora or Red Hat Enterprise Linux, Elasticsearch cannot write to the folder.

3. Recreate Elasticsearch, then register the repository under the name `xtm-backup`.

   ```bash
   docker compose up -d --wait elasticsearch
   docker compose exec elasticsearch curl -s -X PUT http://localhost:9200/_snapshot/xtm-backup \
     -H 'Content-Type: application/json' \
     -d '{"type":"fs","settings":{"location":"/usr/share/elasticsearch/snapshots"}}'
   ```

   :::verify
   It answers `{"acknowledged":true}`.
   :::
:::

## Back up the stack

Run every command from the `xtm-docker` folder.

:::steps
1. Create the backup folder and record the versions you run: the commit of xtm-docker, which pins every image, and the images themselves, with the versions you pinned in `docker-compose.override.yml`. The restore checks out the same commit, so that it runs the same versions.

   ```bash
   mkdir -p backup
   git rev-parse HEAD > backup/xtm-docker-commit.txt
   docker compose images > backup/images.txt
   ```

2. Stop everything that writes: every service except the stores, then the integrations XTM Composer deployed, which it starts again with the stack.

   ```bash
   docker compose stop $(docker compose config --services | grep -vxE 'elasticsearch|pgsql|redis|rustfs|rabbitmq|rsa-key-generator')
   { docker ps -q --filter label=xtm-manager; docker ps -q --filter label=opencti-manager; } | sort -u | xargs -r docker stop
   ```

   The second command reads both labels: integrations deployed before XTM Composer 3.261120.0 carry only the `opencti-manager` label.

   :::verify
   ```bash
   docker compose ps --format '{{.Service}}'
   ```
   It lists only the stores: `elasticsearch`, `pgsql`, `redis`, `rustfs`, `rabbitmq` and `rsa-key-generator`.
   :::

3. Take an Elasticsearch snapshot of all the indices.

   ```bash
   docker compose exec elasticsearch curl -s -X PUT \
     "http://localhost:9200/_snapshot/xtm-backup/snapshot-$(date +%Y%m%d-%H%M%S)?wait_for_completion=true"
   ```

   :::verify
   The answer contains `"state":"SUCCESS"`.
   :::

4. Dump the three PostgreSQL databases.

   ```bash
   docker compose exec -T pgsql sh -c 'pg_dump -U "$POSTGRES_USER" -Fc openaev' > backup/openaev.dump
   docker compose exec -T pgsql sh -c 'pg_dump -U "$POSTGRES_USER" -Fc opencrq' > backup/opencrq.dump
   docker compose exec -T pgsql sh -c 'pg_dump -U "$POSTGRES_USER" -Fc xtm_one' > backup/xtm_one.dump
   ```

   :::verify
   ```bash
   ls -l backup/*.dump
   ```
   The three files exist and are not empty.
   :::

5. Have Redis write its data to disk, then stop the stores.

   ```bash
   docker compose exec redis redis-cli SAVE
   docker compose stop
   ```

   Redis answers `OK`.

6. Copy the other volumes, each into an archive.

   ```bash
   set -a; . ./.env; set +a
   for v in s3data redisdata amqpdata rsakeys; do
     docker volume inspect "${COMPOSE_PROJECT_NAME}_$v" >/dev/null 2>&1 || continue
     docker run --rm -v "${COMPOSE_PROJECT_NAME}_$v:/data:ro" -v "$PWD/backup:/backup:z" \
       alpine:3.20 tar -czf "/backup/$v.tar.gz" -C /data .
   done
   ```

   The loop skips a volume that does not exist, such as one you removed in `docker-compose.override.yml`. The `z` option lets the copy container write to `backup` on an SELinux host.

7. Copy the secrets, the override file and the snapshot repository.

   ```bash
   cp .env docker-compose.override.yml backup/
   tar -czf backup/es-snapshots.tar.gz es-snapshots
   ```

8. Start the stack again.

   ```bash
   docker compose up -d
   ```

   :::verify
   ```bash
   docker compose ps --format '{{.Service}} {{.Health}}' | grep -E '^(opencti|openaev|xtm-one|opencrq) '
   ```
   Each platform you run says `healthy` after a few minutes.
   :::
:::

Move the `backup` folder to storage outside the machine.

Elasticsearch snapshots are incremental: each one stores only what changed since the previous ones in the same repository, so `es-snapshots` grows slowly. Delete a snapshot you no longer need with `docker compose exec elasticsearch curl -s -X DELETE http://localhost:9200/_snapshot/xtm-backup/<name>`, never by deleting files from the folder.

## Restore the stack

The restore puts a backup back on an empty deployment: a new machine, or the same one after `docker compose down -v`.

:::warning[On an empty deployment only]
Restore before the platforms ever start on the new deployment. A platform that starts on empty stores creates its own data, and the restore then fails or mixes the two.
:::

:::steps
1. Get the same version of xtm-docker, and put the backup in it.

   ```bash
   git clone https://github.com/FiligranHQ/xtm-docker.git
   cd xtm-docker
   git checkout "$(cat /path/to/backup/xtm-docker-commit.txt)"
   cp -r /path/to/backup ./backup
   cp backup/.env backup/docker-compose.override.yml .
   tar -xzf backup/es-snapshots.tar.gz
   chmod -R g+rwX es-snapshots && sudo chgrp -R 0 es-snapshots
   ```

   Replace `/path/to/backup` with the folder of your backup.

2. Create the containers and the volumes, without starting anything.

   ```bash
   docker compose create
   ```

3. Put the copied volumes back.

   ```bash
   set -a; . ./.env; set +a
   for v in s3data redisdata amqpdata rsakeys; do
     [ -f "backup/$v.tar.gz" ] || continue
     docker run --rm -v "${COMPOSE_PROJECT_NAME}_$v:/data" -v "$PWD/backup:/backup:ro,z" \
       alpine:3.20 tar -xzf "/backup/$v.tar.gz" -C /data
   done
   ```

4. Restore PostgreSQL. `openaev-db-init` first creates the OpenAEV role and its database, `xtm-one-db-init` the XTM One role, its database and the pgvector extension, and `opencrq-db-init` the OpenCRQ role and its database, then each database is restored.

   ```bash
   docker compose up -d --wait pgsql
   docker compose run --rm openaev-db-init
   docker compose run --rm xtm-one-db-init
   docker compose run --rm opencrq-db-init
   docker compose exec -T pgsql sh -c 'pg_restore -U "$POSTGRES_USER" -d openaev' < backup/openaev.dump
   docker compose exec -T pgsql sh -c 'pg_restore -U "$POSTGRES_USER" -d opencrq' < backup/opencrq.dump
   docker compose exec -T pgsql sh -c 'pg_restore -U "$POSTGRES_USER" -d xtm_one' < backup/xtm_one.dump
   ```

5. Start Elasticsearch, register the repository and list its snapshots.

   ```bash
   docker compose up -d --wait elasticsearch
   docker compose exec elasticsearch curl -s -X PUT http://localhost:9200/_snapshot/xtm-backup \
     -H 'Content-Type: application/json' \
     -d '{"type":"fs","settings":{"location":"/usr/share/elasticsearch/snapshots"}}'
   docker compose exec elasticsearch curl -s "http://localhost:9200/_cat/snapshots/xtm-backup?v"
   ```

6. Restore the snapshot you choose, with its indices, index templates and lifecycle policies. Replace `<snapshot>` with its name from the list.

   ```bash
   docker compose exec elasticsearch curl -s -X POST \
     "http://localhost:9200/_snapshot/xtm-backup/<snapshot>/_restore?wait_for_completion=true" \
     -H 'Content-Type: application/json' \
     -d '{"indices":"*","include_global_state":true}'
   ```

   :::verify
   The answer gives the restored indices with `"failed":0` in `shards`.
   :::

7. Start the stack.

   ```bash
   docker compose up -d
   ```

   :::verify
   Each platform says `healthy` in `docker compose ps`, and shows the data you had when you took the backup.
   :::
:::

The restore runs the versions of the xtm-docker commit you checked out, and those pinned in the `docker-compose.override.yml` of the backup. If you start newer images, the platforms migrate the restored data as they would during an upgrade: see [Upgrade](/deploy/upgrade/).

## What's next

- [Upgrade](/deploy/upgrade/): take a backup before every upgrade.
- [Manage Elasticsearch indices](/deploy/operate/rollover/), how OpenCTI organizes its Elasticsearch indices.
- [Harden the deployment](/deploy/operate/harden/), to protect the secrets and the stores.
