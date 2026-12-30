---
title: Deploy a first integration with XTM Composer
description: Check that XTM Composer runs in the XTM stack and that OpenCTI and OpenAEV see it, then deploy a first integration from the interface.
doc_type: tutorial
products:
  - composer
  - opencti
  - openaev
personas: [platform-engineer, evaluator]
owner: docs-platform
last_reviewed: 2026-10-31
edition: ee
ee_adds: "You deploy an integration by filling a form in the catalog, instead of writing its Compose service."
migrated_from:
  - opencti:/deployment/integration-manager/quick-start/
  - openaev:/deployment/ecosystem/integration-manager/quick-start/
---

This tutorial checks XTM Composer in a running XTM stack and deploys a first integration with it, in about ten minutes. At the end, OpenCTI and OpenAEV see XTM Composer, and you have deployed a first integration from the interface of a platform, which XTM Composer runs as a container.

::diagram{id=deploy-integrations-quick-start}

It uses [FiligranHQ/xtm-docker](https://github.com/FiligranHQ/xtm-docker), where XTM Composer is part of the stack: it starts with the rest, generates its own RSA key and serves both OpenCTI and OpenAEV. To run XTM Composer outside xtm-docker, see [Install XTM Composer](/deploy/integrations/install-composer/).

## What you need

- The XTM stack running from xtm-docker. If you do not have it yet, follow [Run the XTM platform locally](/deploy/quick-start/): it starts XTM Composer with the rest of the stack.
- An Enterprise Edition license for each platform you deploy integrations on.
- A terminal in the `xtm-docker` folder.

## Step 1: Check that XTM Composer is in the stack

::::steps
1. List the services of XTM Composer in the stack.

   ```bash
   docker compose config --services | grep -E '^(xtm-composer|rsa-key-generator)$'
   ```

   :::verify
   It lists `rsa-key-generator` and `xtm-composer`. If it does not, your copy of xtm-docker is older: get the current one with `git pull`, then run the command again.
   :::
::::

## Step 2: Start XTM Composer

::::steps
1. Start what is not running yet. Docker Compose downloads the images it does not have, at the versions xtm-docker pins.

   ```bash
   docker compose up -d
   ```

   `rsa-key-generator` creates a 4096-bit key in the `rsakeys` volume the first time, then XTM Composer starts once OpenCTI, OpenAEV and RabbitMQ are healthy.

2. Check that XTM Composer loaded its key and registered with both platforms.

   ```bash
   docker compose logs xtm-composer | grep -E 'Successfully loaded RSA private key|Manager registered'
   ```

   :::verify
   One line says `Successfully loaded RSA private key (PKCS#8 format)`, and one `Manager registered` line appears for each platform, OpenCTI and OpenAEV. While a platform does not answer, XTM Composer tries again every minute: if a line is missing, wait a minute and run the command again, then see [Troubleshoot XTM Composer](/deploy/integrations/troubleshoot/).
   :::
::::

## Step 3: Check the platforms see it

Sign in to each platform and open its catalog: :menu[Integrations], **Available** tab (:menu[Data > Ingestion > Connectors catalog] before 7.260811) in OpenCTI; :menu[Integrations], **Available** tab in OpenAEV.

:::verify
The catalog no longer warns that some deployments require the installation of the Integration Manager. A warning you dismissed earlier stays hidden in this browser, whatever the state of XTM Composer: open **Deploy** on an integration to check instead. In OpenCTI, the form shows a **Create** button; in OpenAEV, it no longer says that deploying the integration requires the Integration Manager. If the **Deploy** button carries an Enterprise Edition chip, enter your license first: without it the platform shows no warning about XTM Composer either.
:::

## Step 4: Deploy a first integration

::::steps
1. In the catalog, click **Deploy** on an integration whose settings you have, for example one that needs no API key.
2. Fill the form and click **Create**. The instance opens, stopped.
   - In OpenCTI: a **Display name**, from which OpenCTI derives the **Instance name**, and the account the connector writes as, with **Automatically create a service account** or an existing **Service account responsible for data creation**.
   - In OpenAEV: a **Display name**; the **Instance name** shows the integration's slug in the catalog and cannot be changed.
3. Click **Start**.

   :::verify
   On the host, XTM Composer has created a container for the instance, named in lower case after the instance name in OpenCTI and after the integration's title and its ID in OpenAEV, with `-` for every character other than a letter or a digit, and with the label `xtm-manager` it puts on every container it manages:

   ```bash
   docker ps --filter label=xtm-manager --format '{{.Names}} {{.Status}}'
   ```
   The instance is `Up`, and its **Logs** tab in the platform fills within a few seconds. XTM Composer 3.261021.1 and earlier label the container `opencti-manager` only. If no container appears and the **Logs** tab says that the image cannot be pulled, see [The image cannot be pulled](/deploy/integrations/troubleshoot/#the-image-cannot-be-pulled).
   :::
::::

## What you learned

- [XTM Composer](/deploy/integrations/composer/) runs the integrations you deploy from the interface of OpenCTI and OpenAEV.
- [XTM Composer architecture](/deploy/integrations/architecture/): it registers with a public key, then reconciles every few seconds what the platform asks with what runs.
- [Configure XTM Composer](/deploy/integrations/configure-composer/) lists the settings you can change, such as the network its integrations join.
