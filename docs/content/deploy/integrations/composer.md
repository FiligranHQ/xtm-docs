---
title: XTM Composer
description: XTM Composer deploys and runs the integrations of OpenCTI and OpenAEV as containers, so you manage them from the platform interface.
doc_type: explanation
products:
  - composer
  - opencti
  - openaev
personas: [platform-engineer, admin]
owner: docs-platform
last_reviewed: 2026-11-27
edition: ee
ee_adds: "You deploy, update and stop integrations from the catalog of the platform, instead of writing a Compose service for each one."
migrated_from:
  - opencti:/deployment/integration-manager/
  - openaev:/deployment/ecosystem/integration-manager/overview/
---

XTM Composer is the component that deploys integrations for OpenCTI and OpenAEV. You pick an integration in the catalog of a platform and fill its form. XTM Composer starts it as a container on your Docker, Podman or Kubernetes, reports its status and logs, and applies your changes. This page explains what it does, what it needs, and where to go next to install it.

::diagram{id=deploy-integrations-composer}

In the interface of both platforms, XTM Composer appears as the **Integration Manager**.

## What it runs

| Platform | What XTM Composer deploys | Where you deploy from |
| --- | --- | --- |
| OpenCTI | Connectors | :menu[Integrations], **Available** tab (:menu[Data > Ingestion > Connector catalog] before 7.260811) |
| OpenAEV | External collectors and injectors | **Integrations**, **Available** tab |

One XTM Composer can serve OpenCTI, OpenAEV or both: each platform has its own block in its configuration (`opencti` and `openaev`), switched on or off with `enable`. The integrations built into a platform, such as the email injector of OpenAEV, do not need it. Neither do the other built-in entries of the OpenAEV catalog: its executors, such as Tanium or CrowdStrike, and its OpenCTI and OVHCloud SMS Platform injectors. You deploy them from the same **Available** tab, and OpenAEV runs them itself. See [How integrations run](/deploy/integrations/how-they-run/).

XTM Composer runs the image the catalog names for each integration. To run the FIPS 140-3 or Red Hat Universal Base Image 9 builds of the integrations instead, set `manager.image_tag_suffix` to `-fips` or `-ubi9`. XTM Composer adds it to the tag of each image it deploys, unless the tag already ends with it. An image without tag becomes `latest-fips` or `latest-ubi9`; an image pinned by a `@sha256:` digest runs unchanged. The FIPS image of XTM Composer sets `-fips`. See [Configure XTM Composer](/deploy/integrations/configure-composer/).

An image on a moving tag (`latest`, `rolling` or no tag) changes when its publisher pushes a new build. For each running integration on a moving tag, XTM Composer asks the registry which image the tag points to, at once and then every 10 minutes by default, and redeploys the integration when it points to a new image. A stopped integration is not looked up. The OpenAEV catalog of a release names its integration images on the version of that release, which XTM Composer does not look up. Builds of OpenAEV between releases name them on `rolling`, which XTM Composer follows. The OpenCTI catalog names a version, which XTM Composer does not look up: OpenCTI itself moves each connector XTM Composer runs to the latest version of its catalog compatible with the platform, for example after an upgrade. See [when the tag points to a new image](/deploy/integrations/architecture/#when-the-tag-points-to-a-new-image).

## What it needs

- An **Enterprise Edition** license on the platform. Without it, the catalog is read-only. You can enter the license from the **Deploy** action of a catalog card, from the detail view of an integration, or from the platform settings.
- OpenCTI 6.8.17 or later. Every OpenCTI version documented here qualifies.
- A container engine XTM Composer can drive: Docker, Podman, Kubernetes, Docker Swarm, or Docker environments in Portainer.
- For integrations on a moving tag, HTTPS access from XTM Composer itself to their registry, not only from the container engine. For Docker Hub, that is `registry-1.docker.io` and `auth.docker.io`.
- A 4096-bit RSA private key, which XTM Composer keeps and whose public key it gives to the platform. The platform encrypts the secrets of each integration with it.
- An API token for each platform it serves.

## XTM Composer in the XTM stack

In [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker), XTM Composer is part of the stack and always starts with it. `modules/xtm-composer.yml` defines two services: `xtm-composer`, and `rsa-key-generator`, which creates the RSA key once in the `rsakeys` volume. XTM Composer always serves both OpenCTI and OpenAEV: the service sets `OPENCTI__ENABLE` and `OPENAEV__ENABLE` to `true`. It starts once the key exists and OpenCTI, OpenAEV and RabbitMQ are healthy.

A `.env` written for an earlier version of xtm-docker may still set `XTM_COMPOSER_OPENCTI_ENABLE` or `XTM_COMPOSER_OPENAEV_ENABLE`. They no longer do anything: remove them.

The service connects to `http://opencti:8080` and `http://openaev:8080` with the admin token of each platform, drives the container engine through its socket, `CONTAINER_ENGINE_SOCKET` of `.env` mounted as `/var/run/docker.sock`, and attaches the integrations it starts to the network of the deployment. [Deploy a first integration with XTM Composer](/deploy/integrations/quick-start/) checks that it runs and deploys a first integration.

## Deploy an integration from the interface

Once XTM Composer is running, the catalog no longer warns that deployment requires the Integration Manager. In OpenAEV, the warning shows above both tabs of **Integrations** when the platform has a valid Enterprise Edition license and cannot reach XTM Composer. Its **Integration Manager** link opens this page, and **Dismiss** hides the warning in your browser.

:::::tabs
::::tab[OpenCTI]
:::steps
1. Open :menu[Integrations], **Available** tab (:menu[Data > Ingestion > Connector catalog] before 7.260811) and find the connector. A badge on **Deploy** shows that it is already deployed.
2. Click **Deploy** and fill the form: a **Display name**, from which OpenCTI derives the **Instance name** that names the container, the account the connector writes as, with **Automatically create a service account** or an existing **Service account responsible for data creation**, and the settings of the connector under **Configuration**. **Advanced options** shows the optional ones. The header of the form counts the **instances deployed** by XTM Composer for this connector; click it to list them.
3. Click **Create**. OpenCTI opens the new instance. It is not started yet.
4. Click **Start**. The **Logs** tab shows what the connector writes, at the log level you chose.
:::

OpenCTI refuses an instance name or a service account name that is already used by another instance or user. You can deploy several instances of the same connector with different names, but each one adds load to the platform: avoid it unless you need it.
::::
::::tab[OpenAEV]
:::steps
1. Open **Integrations**, **Available** tab, and find the collector or injector.
2. Click **Deploy** and fill the form: a **Display name**, pre-filled with the title of the integration, the log level and the settings of the integration. **Advanced options** shows the optional ones.
3. Click **Create**. OpenAEV opens the new instance. It is not started yet.
4. Click **Start**. The **Logs** tab shows what the integration writes.
:::

The deployed instances are listed in **Integrations**, **Active** tab.
::::
:::::

## What you manage from the interface

- In OpenCTI, only the instances XTM Composer manages can be started and stopped from the interface, and only they show their logs there. In OpenAEV, an executor deployed from the catalog also has **Start**, **Stop** and a **Logs** tab: OpenAEV starts and stops it itself, with or without XTM Composer.
- You can update the configuration of a managed instance with **Update**. XTM Composer applies it within a few seconds by recreating the container, or by updating the Deployment on Kubernetes.
- When the image of an integration cannot be pulled, XTM Composer deploys nothing, or keeps the container that runs with its previous configuration, and says so in the **Logs** tab: `[XTM Composer] Connector not deployed` or `[XTM Composer] Connector not updated, the previous deployment is kept`, with the image and the error. It tries again at each pass. On Kubernetes, the cluster pulls, not XTM Composer: the Deployment is created, and until its pod gets the image the logs say `[XTM Composer] Connector waiting for its image`. See [Troubleshoot XTM Composer](/deploy/integrations/troubleshoot/).
- When the container of an instance restarted or ended with an error, the **Logs** tab ends with how it ended, such as `[XTM Composer] The previous container ended: reason OOMKilled, exit code 137, at 2026-11-26T10:00:00Z`. On Docker, Podman and Portainer, the line shows only while the container is not running; on Docker Swarm, never. On Kubernetes, the tab also keeps the last lines of the previous container or pod. See [what the logs show](/deploy/integrations/architecture/#what-the-logs-show).
- On Kubernetes and Docker Swarm, the Deployment or the service of an instance takes a name of 63 characters at most. OpenAEV shortens its own instance names to fit, ending them with the first 8 characters of their `INJECTOR_ID`, `COLLECTOR_ID` or `EXECUTOR_ID` setting. OpenCTI turns the display name into an instance name of 63 characters at most, in lowercase letters, digits and dashes. An instance name that reaches XTM Composer longer or with accented letters, such as one set through the API, is converted and ends with 8 characters of a hash. See [how XTM Composer names containers](/deploy/integrations/architecture/#how-it-marks-its-containers).
- Secrets such as API keys are encrypted when you save them and never shown again.
- An integration you deployed by hand can be taken over by XTM Composer: see [Migrate to XTM Composer](/deploy/integrations/migrate/).

## Add your own connectors to the OpenCTI catalog

The OpenCTI catalog lists the connectors of Filigran. To offer connectors you build yourself, list more catalogs in `app:custom_catalogs` (`APP__CUSTOM_CATALOGS`), as a JSON array of file paths the platform can read, inside its container in Docker. Each file is a JSON catalog in the format of the built-in one, with a `contracts` list. XTM Composer can deploy a contract that has `manager_supported` set to `true`, a `config_schema`, a `container_image` and a `container_type`. A contract that has `manager_supported` and a `config_schema` but lacks `container_image` or `container_type`, or whose `config_schema` is not a valid JSON schema, makes the catalog fail to load:

:::only{opencti=">=7.261030"}
OpenCTI rejects that catalog only, and loads the others.
:::

:::only{opencti="<7.261030"}
OpenCTI loads no catalog, Filigran's connectors included, until you fix the file.
:::

:::only{opencti=">=7.261030"}
An entry can also be an `http://` or `https://` URL, which OpenCTI downloads. The catalog manager loads the catalogs: its keys are in the [Engines, Schedules and Managers](/reference/opencti/configuration/#engines-schedules-and-managers) section of the configuration reference.
:::

:::only{opencti=">=7.261210"}
A contract can also set `error_observability` to `true`, at its root, when its connector reports its errors to OpenCTI. Its card and its line in the **Available** tab then show an icon whose tooltip reads **This connector reports its errors to OpenCTI**. So does each instance deployed from it with XTM Composer, in the **Deployed** tab. `false`, a value that is not a boolean, or no key shows nothing. The errors a connector reports show in its health: see [Spot an integration that stops working](/opencti/use/ingest/connectors/#spot-an-integration-that-stops-working).
:::

```yaml
services:
  opencti:
    environment:
      - 'APP__CUSTOM_CATALOGS=["/opt/opencti/catalogs/example-cert.json"]'
    volumes:
      - ./catalogs:/opt/opencti/catalogs:ro
```

Filigran may remove this key in a later version: check with your Filigran contact before you build on it.

## What's next

- [Deploy a first integration with XTM Composer](/deploy/integrations/quick-start/), to turn it on in the XTM stack.
- [Install XTM Composer](/deploy/integrations/install-composer/), on Docker, Podman or Kubernetes outside xtm-docker.
- [XTM Composer architecture](/deploy/integrations/architecture/), how it registers, reconciles and decrypts.
- [Configure XTM Composer](/deploy/integrations/configure-composer/), [Run integrations behind a proxy](/deploy/integrations/proxy/) and [Pull integrations from a private registry](/deploy/integrations/private-registry/).
- [Troubleshoot XTM Composer](/deploy/integrations/troubleshoot/).
