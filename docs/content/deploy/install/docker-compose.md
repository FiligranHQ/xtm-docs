---
title: Install with Docker Compose
description: Install the XTM stack for production on one host with the official Docker Compose deployment, with secrets, public URLs, persistent data and pinned versions.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/installation/
  - openaev:/deployment/installation/
  - openaev:/deployment/platform/installation/
  - xtm-one:/deployment/installation/
---

This page installs the XTM stack for production on one host with the official Docker deployment, [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker). At the end, the whole stack, XTM One, OpenCTI, OpenAEV, OpenCRQ, XTM Composer and their default integrations, runs with strong secrets, the public addresses of your users, data kept in Docker volumes and versions that change only when you decide. Every install from xtm-docker runs all the modules together: it has no setting that leaves one out. To try the platform first, follow [Run the XTM platform locally](/deploy/quick-start/): it uses the same files with fewer steps.

::diagram{id=deploy-install-docker-compose}

:::note[The Compose files of the OpenCTI repository]
[OpenCTI-Platform/docker](https://github.com/OpenCTI-Platform/docker) is a second Compose deployment, for OpenCTI with XTM One and XTM Composer, without OpenAEV. It has an OpenSearch variant, `docker-compose.opensearch.yml`. Its `.env.sample` names the OpenCTI and XTM One settings as xtm-docker does, but its services differ (XTM One has its own PostgreSQL, `pgsql-xtm-one`) and so does its mail setting (`SMTP_HOSTNAME`): the commands of this page do not apply to it as they are. This page follows xtm-docker.
:::

## Before you start

- A Linux host with Docker Engine 20.10 or later and Docker Compose 2.24.4 or later: `docker compose version` prints it. An earlier v2 stops on the `include` list of `docker-compose.yml` (2.20) or on the `!override` tags of this page (2.24.4). To install them, follow the [Docker Engine installation guide](https://docs.docker.com/engine/install/).
- 32 GB of RAM at least, 64 GB for production, and 50 GB of free disk. [Sizing](/deploy/plan/sizing/) says how much each module needs.
- An Intel or AMD (amd64) processor, recommended, or an ARM one with amd64 emulation on: XTM One is published for amd64 only. On an ARM host, `modules/xtm-one.yml` pins its platform and runs it through amd64 emulation, more slowly: see [Requirements](/deploy/plan/requirements/). On Docker Desktop, such as on a Mac with an Apple chip, turn on **Use Rosetta for x86_64/amd64 emulation**.
- Python 3, only to run other versions than those of xtm-docker, as [Pin the image versions](#pin-the-image-versions) describes.
- Podman runs the stack too, with Docker Compose run by `podman compose` in place of `docker compose`. Prepare the host first, rootful or rootless, as the Podman section of the [xtm-docker README](https://github.com/FiligranHQ/xtm-docker#podman) describes: podman-compose cannot start the stack.
- For each platform users reach, the host name they will type, such as `opencti.example.com`, and a reverse proxy that serves it over HTTPS: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

## Prepare the host

:::steps
1. Raise the memory map limit that Elasticsearch 9 needs, now and after every restart.

   ```bash
   echo 'vm.max_map_count=1048576' | sudo tee /etc/sysctl.d/99-xtm-elasticsearch.conf
   sudo sysctl --system
   ```

   :::verify
   ```bash
   sysctl vm.max_map_count
   ```
   It prints `vm.max_map_count = 1048576`, or a higher value that the host already had.
   :::

2. Make Docker start with the host. Every service of the stack has `restart: always`, `rsa-key-generator` included, which creates the key of XTM Composer once and then stays idle, except the setup jobs `openaev-db-init`, `xtm-one-db-init`, `opencrq-db-init` and `opencrq-bucket-init`, which run once at each start, so the stack comes back when Docker does.

   ```bash
   sudo systemctl enable --now docker
   ```

3. Get the deployment.

   ```bash
   git clone https://github.com/FiligranHQ/xtm-docker.git
   cd xtm-docker
   ```
:::

## Configure the stack

`docker-compose.yml` includes one file per shared service, under `infra/`, and one file per module, under `modules/`: `xtm-one.yml`, `opencti.yml`, `openaev.yml`, `opencrq.yml` and `xtm-composer.yml`. Every service they list starts, except `opensandbox` (`infra/opensandbox.yml`), which starts only with its profile. XTM Composer manages both OpenCTI and OpenAEV.

The secrets, addresses, mail and memory settings, the admin email, the published ports of OpenCTI, OpenCRQ and XTM One, the socket of the container engine, the identifiers of the integrations and a few XTM One and OpenCRQ options are in `.env`. The Compose files set the rest: the other ports, the image versions, the number of workers, and settings such as the log level of OpenCTI. Change those in `docker-compose.override.yml`, never in the files of xtm-docker: see [Change the stack without editing docker-compose.yml](#change-the-stack-without-editing-docker-compose-yml).

:::steps
1. Create `.env` with fresh secrets.

   ```bash
   docker compose -f init.yml run --rm init
   ```

   A temporary container copies `.env.sample` and gives the passwords, keys and admin tokens of the stack a random value: a UUID for the admin tokens and health check keys, a 32-byte base64 key for `OPENCTI_ENCRYPTION_KEY`, and a random string for the others. It leaves the mail passwords, the tokens of the export connectors and the NVD API key empty. It names the users of PostgreSQL and RabbitMQ and the access key of RustFS, the S3 storage, sets `CONTAINER_ENGINE_SOCKET` to the socket of the engine it runs on (Docker, rootful or rootless Podman), sends mail to `localhost` until step 3, makes `.env` readable by its owner alone, and never overwrites an existing `.env`. It prints the admin email and the admin passwords of XTM One, OpenCTI and OpenAEV; OpenCRQ has no admin password, its administrator signs in through XTM One.

   `.env` now holds the secrets of the stack, including the encryption keys of OpenCTI and OpenAEV; the private key of XTM Composer is in the `xtm_rsakeys` volume. Keep a copy of `.env` in your secret store: you need the same values to restore the stack.

   :::only{opencti=">=7.261127"}
   Start from the values `init` draws, never from `.env.sample` as it is. At each start, OpenCTI looks for credentials left at a known default value, such as `changeme` for its admin password, RabbitMQ or the S3 storage, and logs a warning that names each setting. xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides warnings. With `APP__CREDENTIALS__SECURE_BY_DEFAULT=true` in the `environment` of `opencti`, OpenCTI refuses to start instead, and logs the error.
   :::

2. Set the admin account. `XTM_ADMIN_EMAIL`, `admin@filigran.io` in `.env.sample`, is the admin email of XTM One, OpenCTI and OpenAEV; OpenCRQ signs its users in through XTM One. One address keeps the administrator the same everywhere: OpenCTI and OpenAEV find the user of XTM One's requests, its administrator included, by the email in its token, and a platform with no user of this address refuses them. Give it the address of your administrator.

   ```bash
   sed -i.bak 's/^XTM_ADMIN_EMAIL=.*/XTM_ADMIN_EMAIL=admin@example.com/' .env
   ```

3. Set the mail server. Replace the `SMTP_*` values of `.env` with those of your relay: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, and `SMTP_AUTH`, `SMTP_SSL_ENABLE`, `SMTP_STARTTLS_ENABLE` set to `true` or `false`. OpenAEV reads no mailbox by default (`OPENAEV_MAIL_IMAP_ENABLED=false`). To have it read one, set `OPENAEV_MAIL_IMAP_ENABLED=true` and the `IMAP_*` values: `init` leaves `IMAP_HOST`, `IMAP_USERNAME` and `IMAP_PASSWORD` empty.

   :::note
   OpenAEV uses every `SMTP_*` value. OpenCTI uses only `SMTP_HOST`, on port 25 without authentication, as `modules/opencti.yml` sets it. To send OpenCTI mail through an authenticated relay, see [Configure the shared services](/deploy/configure/shared-services/).
   :::

4. Fit Elasticsearch to the host. `ELASTIC_MEMORY_SIZE` is the Java heap of Elasticsearch, `4G` in `.env.sample`.

   | RAM of the host | `ELASTIC_MEMORY_SIZE` |
   | --- | --- |
   | 32 GB | `4G` |
   | 64 GB or more | `8G` |

   ```bash
   sed -i.bak 's/^ELASTIC_MEMORY_SIZE=.*/ELASTIC_MEMORY_SIZE=8G/' .env
   ```

5. Set the public URLs. Each platform builds its URL from three variables of `.env`: the scheme, the host and the port that users type. For platforms served over HTTPS by a reverse proxy on port 443, set:

   ```bash
   OPENCTI_EXTERNAL_SCHEME=https
   OPENCTI_HOST=opencti.example.com
   OPENCTI_PORT=443

   OPENAEV_EXTERNAL_SCHEME=https
   OPENAEV_HOST=openaev.example.com
   OPENAEV_PORT=443

   XTM_ONE_EXTERNAL_SCHEME=https
   XTM_ONE_HOST=xtm-one.example.com
   XTM_ONE_PORT=443

   OPENCRQ_EXTERNAL_SCHEME=https
   OPENCRQ_HOST=opencrq.example.com
   OPENCRQ_PORT=443
   ```

   These URLs are also the identity each module signs its requests to the others with. Inside the stack, the containers reach each other on their service names (`http://opencti:8080`, `http://openaev:8080`, `http://xtm-one:4000`, `http://opencrq:3002`), so the public host names do not need to resolve inside Docker.

6. Publish the platforms on local ports for the reverse proxy. `docker-compose.yml` publishes OpenCTI on `OPENCTI_PORT`, OpenCRQ on `OPENCRQ_PORT` and XTM One on `XTM_ONE_PORT`, so with the values above Docker would take port 443 that the proxy needs. It also publishes Elasticsearch and Redis, which run without authentication, on every interface. This command creates `docker-compose.override.yml`, which binds every published port to the host itself, with OpenCTI on 8080, OpenAEV on 8081, OpenCRQ on 8082 and XTM One on 8090. `ports: !override` replaces the ports of `docker-compose.yml` instead of adding to them:

   ```bash
   cat > docker-compose.override.yml <<'EOF'
   services:
     opencti:
       ports: !override
         - "127.0.0.1:8080:8080"
     openaev:
       ports: !override
         - "127.0.0.1:8081:8080"
     xtm-one:
       ports: !override
         - "127.0.0.1:8090:4000"
     opencrq:
       ports: !override
         - "127.0.0.1:8082:3002"
     elasticsearch:
       ports: !override
         - "127.0.0.1:9200:9200"
     redis:
       ports: !override
         - "127.0.0.1:6379:6379"
     rustfs:
       ports: !override
         - "127.0.0.1:9000:9000"
     rabbitmq:
       ports: !override
         - "127.0.0.1:5672:5672"
         - "127.0.0.1:15672:15672"
   EOF
   ```

   :::note
   An integration that runs on another host, outside XTM Composer, needs to reach some of these services. See [Run an integration without XTM Composer](/deploy/integrations/manual/) before you close them.
   :::

7. Check the versions. xtm-docker pins every image of the stack to the version it tests the stack with, so a version changes only when you `git pull` or check out another commit or tag of xtm-docker. At commit `81e87e5` of xtm-docker, which this documentation follows: OpenCTI `7.261207.0`, OpenAEV `3.261207.1`, XTM One `1.261207.3`, OpenCRQ `0.261206.0` and XTM Composer `3.261127.0`. The OpenCTI connectors and the OpenAEV collectors and injectors follow the version of their platform. To run other releases, such as the versions this documentation describes, OpenCTI `7.261229.0`, OpenAEV `3.261230.0`, XTM One `1.261231.0` and OpenCRQ `0.261231.0`, or an LTS line of OpenCTI, follow [Pin the image versions](#pin-the-image-versions). Check which versions work together in [Compatibility between modules](/deploy/upgrade/compatibility/).

8. Size the OpenCTI workers. The worker writes the data that connectors send to OpenCTI; `modules/opencti.yml` starts 3 of them. For more throughput, set `replicas` of the `worker` service in `docker-compose.override.yml`: add the `worker` lines below under the `services:` key of the file, above the `# Pinned versions` line.

   ```yaml
   services:
     worker:
       deploy:
         replicas: 4
   ```

   [Scale: workers, platforms and clusters](/deploy/operate/scale/) explains when to add workers.

   :::verify
   ```bash
   docker compose config --quiet && echo "configuration OK"
   docker compose config --services
   ```
   It prints `configuration OK`, then the 33 services of the stack: XTM One with its worker and `xtm-one-db-init`, OpenCTI with its worker and ten connectors, OpenAEV with `openaev-db-init`, four collectors and two injectors, OpenCRQ with `opencrq-db-init` and `opencrq-bucket-init`, XTM Composer with `rsa-key-generator`, and the five shared services. `opensandbox`, which runs the code of XTM One's agents, starts only with its profile: see [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).
   :::
:::

## Start the stack

:::steps
1. Start the stack.

   ```bash
   docker compose up -d
   ```

   `docker compose up -d` downloads the images it does not have yet. The first start creates the databases and the indices: allow a few minutes.

2. Wait until the platforms are healthy.

   ```bash
   docker compose ps --format '{{.Service}} {{.Health}}' | grep -E '^(opencti|openaev|xtm-one|opencrq) '
   ```

   :::verify
   `opencti`, `openaev`, `xtm-one` and `opencrq` say `healthy`. On the host, OpenCTI, OpenAEV and XTM One answer their health check on their local port:

   ```bash
   set -a; . ./.env; set +a
   curl -fsS "http://127.0.0.1:8080/health?health_access_key=$OPENCTI_HEALTHCHECK_ACCESS_KEY" >/dev/null && echo "OpenCTI OK"
   curl -fsS "http://127.0.0.1:8081/api/health?health_access_key=$OPENAEV_HEALTHCHECK_KEY" >/dev/null && echo "OpenAEV OK"
   curl -fsS "http://127.0.0.1:8090/api/health" >/dev/null && echo "XTM One OK"
   ```
   :::

3. Put the reverse proxy in front of the platforms, as [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) describes, then sign in at each public URL with `XTM_ADMIN_EMAIL` and the admin password of the platform in `.env`. OpenCRQ has no password of its own: XTM One's administrator signs in to it through XTM One and lands in its first tenant, `Default`, which OpenCRQ creates at its first start. Until that administrator adds people with **Add members** in :menu[Settings > Security > Users], anyone else who signs in to OpenCRQ reads **Nobody has access to OpenCRQ yet**. Open OpenCRQ at its HTTPS address: opened over plain HTTP at a host other than `localhost` or a loopback address, its page stays blank, and OpenCRQ logs `OpenCRQ was opened at http://…: it must be served over HTTPS`. Then [finish the setup of each module](#finish-the-setup-of-each-module).
:::

## Finish the setup of each module

The stack runs every module from its first start. Each one has a few steps left before people use it:

| Module | What is left | Where |
| --- | --- | --- |
| OpenCTI and OpenAEV | Sign in with the admin email and password of `.env`, and keep a break-glass account before you turn on single sign-on | [Sign in the first time and keep an emergency account](/deploy/configure/first-access/) |
| XTM One | Trust the reverse proxy, let it stream the chat, connect a language model and give it its edition | [Finish the setup of XTM One](/deploy/configure/xtm-one/#finish-the-setup-after-the-install) |
| OpenCRQ | Check its public URL and its registration with XTM One, then sign in to its first tenant through XTM One | [Finish the setup of OpenCRQ](/deploy/configure/opencrq/#finish-the-setup-after-the-install) |
| Every module | Check that the modules registered with XTM One and reach each other | [Connect the modules to each other](/deploy/configure/connect-modules/) |

## Change the stack without editing docker-compose.yml

`docker-compose.yml` belongs to the xtm-docker repository: change it, and every `git pull` conflicts with your change. Put every local change in `docker-compose.override.yml`, next to it, instead. Docker Compose reads that file after `docker-compose.yml` on every command and merges the two. `.env` keeps the values xtm-docker reads from it; the override file holds the rest: environment variables, mounts, ports, image versions and the number of workers.

This example raises the log level of OpenCTI, mounts a folder of certificates in it, publishes it on the host only, and starts four workers:

```yaml
services:
  opencti:
    environment:
      - APP__APP_LOGS__LOGS_LEVEL=info
    volumes:
      - ./certs:/opt/opencti/certs:ro
    ports: !override
      - "127.0.0.1:8080:8080"
  worker:
    deploy:
      replicas: 4
```

Docker Compose merges each key in its own way:

| Key | What the override file does |
| --- | --- |
| `environment` | Adds the variable, or replaces the value of the variable of the same name |
| `volumes` | Adds the mount, or replaces the mount on the same path in the container |
| `ports` | Adds to the ports of `docker-compose.yml`. `ports: !override` followed by a list replaces them, `ports: !reset []` removes them |
| `depends_on` | Adds the dependency. `<service>: !reset null` under it removes one |
| `profiles` | Adds to the profiles. `profiles: !override ["disabled"]` keeps the service from starting |
| `image`, `deploy.replicas` and the other single values | Replaces the value |
| A service that `docker-compose.yml` does not have | Adds it |

`!reset` needs Docker Compose 2.24 or later, and `!override` 2.24.4 or later. Above the pinned versions, write one `services:` key, and each service once under it: when a page gives lines for a service your file already has, add them under that service. Docker Compose refuses a file that repeats a key, with `mapping key "opencti" already defined`.

:::verify
```bash
docker compose config --quiet && echo "configuration OK"
docker compose config | grep -E 'LOGS_LEVEL|host_ip|replicas'
```
With the example as `docker-compose.override.yml`, it prints `configuration OK`, then `APP__APP_LOGS__LOGS_LEVEL: info`, `host_ip: 127.0.0.1` and `replicas: 4`: the merged configuration has the values of the override file.
:::

Apply the change with `docker compose up -d`: Docker Compose recreates the containers whose configuration changed. After a `git pull`, run `docker compose config --quiet` again, and compare what you replaced with `!override` to the new `docker-compose.yml`.

### Pin the image versions

xtm-docker pins every image to a tested version. These commands replace the versions of the OpenCTI, OpenAEV, XTM One and OpenCRQ images, to stay on another release, such as an LTS line of OpenCTI. They write the image of each service, with the versions you set, at the end of `docker-compose.override.yml`. Run them again to change the versions: they replace that part of the file. Delete that part to go back to the versions of xtm-docker.

```bash
OPENCTI_VERSION=7.261229.0
OPENAEV_VERSION=3.261230.0
XTM_ONE_VERSION=1.261231.0
OPENCRQ_VERSION=0.261231.0
touch docker-compose.override.yml
sed -i.bak '/^# Pinned versions/,$d' docker-compose.override.yml
PINNED=$(docker compose config --format json | python3 -c '
import json, sys
tags = dict(zip(["opencti", "openaev", "xtmone", "filigran/opencrq"], sys.argv[1:]))
for svc, service in sorted(json.load(sys.stdin)["services"].items()):
    repo = service["image"].rsplit(":", 1)[0]
    name = repo.removeprefix("docker.io/")
    key = name if name in tags else name.split("/")[0]
    if key in tags:
        print(f"  {svc}:\n    image: {repo}:{tags[key]}")
' "$OPENCTI_VERSION" "$OPENAEV_VERSION" "$XTM_ONE_VERSION" "$OPENCRQ_VERSION")
printf '%s\n' '# Pinned versions: keep this part last, the pinning commands rewrite it' '---' 'services:' "$PINNED" >> docker-compose.override.yml
```

The `---` line starts a second part of the file, which Docker Compose merges like the first. Keep your other changes above the `# Pinned versions` line: the commands delete everything from that line to the end of the file.

A new install pins XTM One 1.261231.0 at once. A stack whose XTM One already runs CTEM on a release older than 1.261228.1, such as the `1.261207.3` of xtm-docker, pins `1.261228.1` first and lets its worker end the repairs of that release: see [Upgrade XTM One](/deploy/upgrade/xtm-one/).

:::only{opencti=">=7.261223"}
OpenCTI 7.261223.0 names its S3 storage settings `S3__*` instead of `MINIO__*`, and still reads the former names. The `MINIO__*` variables that `modules/opencti.yml` sets keep working on a pinned 7.261223.0: OpenCTI logs `[FILE STORAGE] The minio configuration section is deprecated, rename it to s3` at each start, a warning that xtm-docker's `APP__APP_LOGS__LOGS_LEVEL=error` hides. See [Configure the shared services](/deploy/configure/shared-services/).
:::

Pin OpenCRQ only forward. Once an OpenCRQ release has migrated the `opencrq` database, it records itself there, and an OpenCRQ image of an older release, from 0.261202.0 on, refuses that database. Its container restarts without becoming healthy, and its logs show `The database belongs to release …, newer than this process's …`. To go back to an older OpenCRQ, restore the backup of the database taken before the upgrade: see [Back up and restore](/deploy/operate/backup/).

:::verify
```bash
docker compose config --images | grep -E '^(docker\.io/)?(opencti/|openaev/|xtmone/|filigran/opencrq:)'
```
Every image ends with the version you set.
:::

## Where the data is

The data of the stack lives in Docker volumes, named after `COMPOSE_PROJECT_NAME` (`xtm` in `.env.sample`). They survive `docker compose down` and a restart of the host. `docker compose down -v` deletes them, and so do `docker volume rm` and `docker volume prune --all` while the stack is down.

| Volume | Holds |
| --- | --- |
| `xtm_esdata` | Elasticsearch: the knowledge of OpenCTI and the indices of OpenAEV |
| `xtm_pgdata` | PostgreSQL: the `openaev`, `opencrq` and `xtm_one` databases |
| `xtm_s3data` | RustFS, the S3 object storage: files of OpenCTI, OpenAEV, OpenCRQ and XTM One |
| `xtm_redisdata` | Redis, used by OpenCTI for its event stream and by XTM One |
| `xtm_amqpdata` | RabbitMQ: the messages waiting for the workers and integrations |
| `xtm_rsakeys` | The private key of XTM Composer |

```bash
docker volume ls --filter label=com.docker.compose.project=xtm
```

Back them up together with `.env`: see [Back up and restore](/deploy/operate/backup/).

## What's next

- [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/), to publish the platforms over HTTPS.
- [Configure XTM One](/deploy/configure/xtm-one/) and [Configure OpenCRQ](/deploy/configure/opencrq/), to finish their setup.
- [Connect the modules to each other](/deploy/configure/connect-modules/), to check the links between XTM One, OpenCTI, OpenAEV, OpenCRQ and XTM Composer.
- [Sign in the first time and keep an emergency account](/deploy/configure/first-access/), before you turn on single sign-on.
- [Start the whole stack on an existing deployment](/deploy/install/modules/), for a deployment that ran only some modules.
- [Install offline or with FIPS 140-3](/deploy/install/air-gapped/), for a host without internet access.
