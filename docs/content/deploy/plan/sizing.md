---
title: Sizing
description: How much CPU, memory and disk the XTM stack needs, on one host with xtm-docker and component by component, the 4 GB of each XTM One worker included.
doc_type: reference
products:
  - opencti
  - openaev
  - opencrq
  - xtm-one
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-12-29
sidebar_position: 4
---

This page gives the CPU, memory and disk the XTM stack needs: first for the whole stack on one host with [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker), then the minimum for each component when you run them on separate machines, and the settings that decide how much memory each process takes.

::diagram{id=deploy-plan-sizing}

## One host with xtm-docker

| Resource | Minimum | Recommended |
| --- | --- | --- |
| RAM | 32 GB | 64 GB for production |
| Free disk | 50 GB | |

Elasticsearch takes the largest share. Its Java heap is `ELASTIC_MEMORY_SIZE` in `.env`, `4G` in `.env.sample`. Set it from the RAM of the host:

| RAM of the host | `ELASTIC_MEMORY_SIZE` |
| --- | --- |
| 32 GB | `4G` |
| 64 GB or more | `8G` |

:::verify[Check the heap Elasticsearch runs with]
```bash
docker compose exec elasticsearch sh -c 'echo $ES_JAVA_OPTS'
```
It prints `-Xms2G -Xmx2G` for `ELASTIC_MEMORY_SIZE=2G`.
:::

## Each component, for production

The minimum for each component on its own machine or container, as the OpenCTI and OpenAEV documentation give them, for OpenCRQ from the defaults of its image, and for the worker of XTM One the minimum Filigran sets. A service shared by several modules holds the data of all of them.

### Shared services

| Service | Needed by | CPU | RAM | Disk type | Disk space |
| --- | --- | --- | --- | --- | --- |
| Elasticsearch or OpenSearch | OpenCTI, OpenAEV | 2 cores | 8 GB or more | SSD | 16 GB or more |
| PostgreSQL | OpenAEV, OpenCRQ, XTM One | 2 cores | 8 GB or more | SSD | 16 GB or more |
| Redis | OpenCTI, XTM One | 1 core | 1 GB or more | SSD | 16 GB or more |
| RabbitMQ | OpenCTI, OpenAEV | 1 core | 512 MB or more | Standard | 2 GB or more |
| S3 storage | OpenCTI, OpenAEV, OpenCRQ, XTM One | 1 core | 128 MB or more | SSD | 16 GB or more |

### Platforms and integrations

The platforms, workers and integrations keep no data on disk: their state is in the shared services. XTM Composer is the exception: keep its private key (the `rsakeys` volume in xtm-docker), which decrypts the configurations of the integrations.

::::tabs
:::tab[OpenCTI]
| Component | CPU | RAM |
| --- | --- | --- |
| OpenCTI platform | 2 cores | 8 GB or more |
| Each worker | 1 core | 128 MB or more |
| Each connector | 1 core | 128 MB or more |
| XTM Composer | 1 core | 128 MB or more |
:::
:::tab[OpenAEV]
| Component | CPU | RAM |
| --- | --- | --- |
| OpenAEV platform | 2 cores | 8 GB or more |
| Each injector | 1 core | 128 MB or more |
| Each collector | 1 core | 128 MB or more |
:::
:::tab[OpenCRQ]
| Component | CPU | RAM |
| --- | --- | --- |
| OpenCRQ, the `opencrq` container | Not documented | About 5 GB |

The container runs two Node.js processes, the worker with a heap of 4,096 MB and the HTTP server with a heap of 512 MB, and a small process that supervises them. At peak, OpenCRQ opens about 50 PostgreSQL connections: count them in `max_connections`. See [Configure OpenCRQ](/deploy/configure/opencrq/#database).
:::
:::tab[XTM One]
| Component | CPU | RAM |
| --- | --- | --- |
| XTM One platform, the `xtm-one` container | Not documented | Not documented |
| Each worker, the `xtm-one-worker` container | Not documented | 4 GB or more |

xtm-docker sets no memory limit on `xtm-one-worker`: leave each worker 4 GB of the host's RAM. Where you set a limit, on Docker or on Kubernetes, set 4 GB or more, and more for a higher `WORKER_CONCURRENCY`. See [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit).
:::
::::

No CPU figure is documented yet for XTM One and its worker, nor a memory figure for the `xtm-one` container and for the Redis load XTM One adds. The PostgreSQL connections XTM One opens are counted in the table below.

## What decides the memory of each process

| Process | Setting | In xtm-docker |
| --- | --- | --- |
| OpenCTI platform | The Node.js heap limit, `NODE_OPTIONS=--max-old-space-size=<MB>`. Raise it if the platform stops with out-of-memory errors | `--max-old-space-size=8096`, about 8 GB |
| Elasticsearch | The Java heap, `ES_JAVA_OPTS` | `-Xms` and `-Xmx` set to `ELASTIC_MEMORY_SIZE` |
| Redis | The length of the OpenCTI event stream, `REDIS__TRIMMING`: 2,000,000 events by default, about 8 GB of memory | Default |
| RabbitMQ | RabbitMQ takes memory up to its own threshold: set it together with the memory limit of its container | Default |
| S3 storage | RustFS has no memory setting in xtm-docker: limit it with the memory limit of its container | Default |
| OpenCRQ | The heaps of its two processes: 4,096 MB for the worker (`PROCESS_MANAGER__SPLIT__WORKER__MEMORY`) and 512 MB for the HTTP server (`PROCESS_MANAGER__SPLIT__HTTP__MEMORY`) | Default |
| XTM One worker | The memory limit of its container, 4 GB or more, and `WORKER_CONCURRENCY`, the jobs it runs at once: `20` by default | No limit, and the default `WORKER_CONCURRENCY` |
| OpenCTI workers, connectors, collectors, injectors | Python processes: limit their memory with the limits of their containers | No limit |
| PostgreSQL | `max_connections`: OpenAEV opens up to 20 connections, XTM One up to 40 per process over its two web workers and its worker, plus 40 per child process the worker starts: with `BACKGROUND_WORK_PROCESS=auto`, the default, when `xtm-one-worker` has a CPU limit above 1 CPU (XTM One rounds it up: 1.5 counts as 2) and no memory limit or one of 1.5 GiB (1536 MiB) or more; with `on`, under any limit; with `off`, never. The worker starts up to five of them: one for the CTEM passes and one to four for the signal inbox. OpenCRQ opens about 50 at peak | `200` |

## Workers

xtm-docker starts three OpenCTI workers. More workers write faster, until the throughput of Elasticsearch becomes the limit. Count one OpenCTI platform for every three workers, and no more than three to four workers per platform: nine workers are spread over three platforms. Why, and how the platform and its workers share the work, is in [OpenCTI architecture](/opencti/concepts/architecture/).

To change the number of workers in xtm-docker, set `replicas` under `worker` > `deploy` in `docker-compose.override.yml`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes, then run `docker compose up -d`. To add platforms, see [Scale: workers, platforms and clusters](/deploy/operate/scale/).

## What's next

- [Requirements](/deploy/plan/requirements/): versions and settings of the shared services.
- [Topologies](/deploy/plan/topologies/): one host, a cluster or Kubernetes.
- [Scale: workers, platforms and clusters](/deploy/operate/scale/).
