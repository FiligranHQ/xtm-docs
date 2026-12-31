---
title: OpenAEV renaming
description: Upgrade from OpenBAS to OpenAEV 2.0.0, with the renamed images, variables, bucket, queues and indices, and the OpenAEV agents to reinstall.
doc_type: how-to
products:
  - openaev
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - openaev:/deployment/breaking-changes/2.0.0-openaev-renaming/
---

OpenBAS (Open Breach and Attack Simulation) became OpenAEV (Open Adversarial Exposure Validation) in version 2.0.0. The upgrade renames images, configuration variables and storage names. Most of it is automatic; this page lists what you check or change by hand.

::diagram{id=breaking-openaev-2-0-0-openaev-renaming}

| | Version |
| --- | --- |
| Deprecated in | OpenBAS 1.18.20 |
| Removed in | OpenAEV 2.0.0 |

The first start of OpenAEV 2.0.0 takes longer than usual: it migrates what it can on its own. The changes below are yours.

## Before you start

- Let the running simulations finish: the RabbitMQ queues are renamed, and a simulation in progress during the upgrade can be affected.

## What to change

| What | Before | From 2.0.0 | What to do |
| --- | --- | --- | --- |
| Docker images | `openbas/*` | `openaev/*`, for example `openaev/platform` | Pull the images from the [OpenAEV namespace on Docker Hub](https://hub.docker.com/u/openaev). xtm-docker already uses it |
| Configuration | `OPENBAS_*` variables, such as `OPENBAS_PROVIDER_XXX` for SAML | `OPENAEV_*`, such as `OPENAEV_PROVIDER_XXX` | Not migrated. OpenAEV still reads some `OPENBAS_*` variables, such as the RabbitMQ ones, and when both names are set, the `OPENBAS_*` value wins. It ignores `OPENBAS_PROVIDER_*` (SAML, OpenID): rename these to `OPENAEV_PROVIDER_*`, then remove the old `OPENBAS_*` variables. Compare your variables with the [OpenAEV configuration reference](/reference/openaev/configuration/) |
| CrowdStrike response scripts | `OpenBAS Subprocessor (XXX)` | `OpenAEV Subprocessor (XXX)` | Rename your two Falcon scripts, or set **Executor Crowdstrike Windows Script Name** and **Executor Crowdstrike Unix Script Name** in the CrowdStrike executor to their old names: see [CrowdStrike](/openaev/use/executors/crowdstrike/) |
| S3 bucket (`openaev.s3.bucket`, formerly `minio.bucket`) | `openbas` | `openaev` | If you used the default bucket, move its content to `openaev`, or keep it with `MINIO_BUCKET=openbas`, which every OpenAEV version reads. From OpenAEV 3.261216.0, `OPENAEV_S3_BUCKET=openbas` works too, and `MINIO_BUCKET` makes OpenAEV log a deprecation warning at each start. xtm-docker pins `openaev/platform:3.261207.1`, which reads only the `MINIO_*` names: see [S3 object storage](/deploy/configure/shared-services/#s3-object-storage) |
| RabbitMQ queue prefix (`openaev.rabbitmq.prefix`) | `openbas` | `openaev` | Let running simulations finish before the upgrade |
| Elasticsearch or OpenSearch index prefix (`engine.index-prefix`) | `openbas` | `openaev` | After the migration, delete the `openbas` indices to free space |

## Reinstall the OpenAEV agents installed as user services

OpenAEV moves the agent folders on the assets from OpenBAS to OpenAEV, except for agents installed as user services through the advanced installation. The old folder keeps the attack logs and execution files, so no data is lost.

:::steps
1. On each endpoint whose agent runs as a user service, stop and remove the OpenBAS agent's service and folder. The uninstall commands of [OpenAEV agents](/openaev/use/agents/) follow the same steps, with the OpenAEV names in place of the OpenBAS ones: adapt them, as they are written they remove nothing of the OpenBAS agent.
2. Install the OpenAEV agent on it.

   :::verify
   The endpoint shows a new OpenAEV agent. The old OpenBAS agent is obsolete.
   :::
:::

## What's next

- [Upgrade](/deploy/upgrade/), the upgrade procedure.
- [OpenAEV agents](/openaev/use/agents/), to install and manage agents.
- [Breaking changes](/deploy/upgrade/breaking-changes/), the other changes per version.
