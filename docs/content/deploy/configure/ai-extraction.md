---
title: Extract intelligence from documents on premises
description: Run the extraction web service of the Import Document AI connector in your own stack, so that OpenCTI extracts threat intelligence from documents on premises.
doc_type: how-to
products:
  - opencti
edition: ee
ee_adds: "A model you host extracts the entities and relationships of your reports, so analysts review what it found instead of typing it in."
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/advanced/ai-import-document/
---

The Import Document AI connector of OpenCTI extracts entities, observables and relationships from PDF, text, HTML and Markdown files, and imports them as a STIX bundle. It sends each document to an extraction web service, the one Filigran hosts or one you run. This page runs that web service in your own stack, for an air-gapped network or to keep documents on your premises, and points the connector to it.

::diagram{id=deploy-configure-ai-extraction}

:::only{opencti=">=7.260811"}
The connector has no default address: without an XTM One agent, it needs the address of a web service and your license certificate, or every import fails with `No agent_slug provided and api_base_url/api_key is not configured`.
:::

:::only{opencti="<7.260811"}
Without `CONNECTOR_WEB_SERVICE_URL`, the connector calls `https://importdoc.ariane.testing.filigran.io`, a testing address of Filigran: set the address of your web service explicitly.
:::

::::only{opencti=">=7.260811"}
:::xtm-one[Extract with an XTM One agent]
When OpenCTI is [registered with XTM One](/deploy/configure/connect-modules/) and the connector declares the intent `cti.stix_harvester` (the connector setting `CONNECTOR_XTM_ONE_INTENT`), every import with the connector goes to an XTM One AI agent bound to that intent. The import dialog of OpenCTI asks for one in **Select agent**; an import that names none, such as an automatic one, takes the first agent of the intent. When the intent has no agent, the dialog greys the connector out with **No agent available**, and an automatic import fails with `No agent available for connector intent`. By default the first agent of the intent is **CTI STIX Harvester (Filigran AI)**: it calls no model, and sends the document with your license to the extraction web service Filigran hosts, `https://importdoc.ariane.filigran.io`. To keep documents on your premises, set `FILIGRAN_AI_BASE_URL_STIX` on `xtm-one` and `xtm-one-worker` to the address of the web service this page runs, such as `http://import-document-ai-webservice:8000`. Otherwise, pick **CTI STIX Harvester** in **Select agent**: it extracts with the model configured in XTM One, but an import that names no agent still takes the first one.
:::
::::

## Before you start

- OpenCTI with an Enterprise Edition license, and the license certificate that Filigran gave you, in PEM format: the connector sends it to the web service.
- An access token to the private Docker repository of Filigran, from your Customer Success Manager or Account Manager.
- A host that fits the web service. These figures come from Filigran; extraction time depends on the size of the file.

  | | With a GPU | Without a GPU |
  | --- | --- | --- |
  | Computing | An NVIDIA GPU | CPU at 3 GHz or more |
  | RAM | 8 GB | 16 GB |
  | Disk | 16 GB | 16 GB |
  | Average extraction time | 5 to 10 seconds | 30 seconds to 2 minutes |

- The stack installed as [Install with Docker Compose](/deploy/install/docker-compose/) describes.

## Run the web service

:::steps
1. Sign in to the private repository of Filigran, and enter the token when Docker asks for the password.

   ```bash
   docker login --username filigrancustomers
   ```

   To run the service where Docker Hub is not reachable, pull `filigran/import-document-ai-webservice` here and push it to your own registry.

2. Add the service to `docker-compose.override.yml`, under `services:`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes. It listens on port 8000 inside the stack; the connector reaches it there, so it needs no published port. Keep the `deploy` block only on a host with an NVIDIA GPU.

   ```yaml
     import-document-ai-webservice:
       image: filigran/import-document-ai-webservice
       restart: always
       deploy:
         resources:
           reservations:
             devices:
               - driver: nvidia
                 count: 1
                 capabilities: [gpu]
   ```

3. Start it.

   ```bash
   docker compose pull import-document-ai-webservice
   docker compose up -d import-document-ai-webservice
   ```

   :::verify
   ```bash
   docker compose ps import-document-ai-webservice
   ```
   The service is `running`.
   :::
:::

## Point the connector to it

The connector is not part of xtm-docker. Add it to `docker-compose.override.yml` with the address of your web service.

:::steps
1. Give the connector an identifier in `.env`.

   ```bash
   echo "CONNECTOR_IMPORT_DOCUMENT_AI_ID=$(python3 -c 'import uuid; print(uuid.uuid4())')" >> .env
   ```

2. Add the connector under `services:`, with your license certificate in place of the three certificate lines: the whole PEM text, from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`, indented as shown.

   :::only{opencti=">=7.260811"}
   ```yaml
     connector-import-document-ai:
       image: opencti/connector-import-document-ai:latest
       environment:
         OPENCTI_URL: http://opencti:8080
         OPENCTI_TOKEN: ${OPENCTI_ADMIN_TOKEN}
         CONNECTOR_ID: ${CONNECTOR_IMPORT_DOCUMENT_AI_ID}
         CONNECTOR_NAME: ImportDocumentAI
         CONNECTOR_SCOPE: application/pdf,text/plain,text/html,text/markdown
         CONNECTOR_AUTO: "false"
         CONNECTOR_LOG_LEVEL: info
         IMPORT_DOCUMENT_AI_API_BASE_URL: http://import-document-ai-webservice:8000
         IMPORT_DOCUMENT_AI_API_KEY: |
           -----BEGIN CERTIFICATE-----
           Your license certificate
           -----END CERTIFICATE-----
       depends_on:
         opencti:
           condition: service_healthy
       restart: always
   ```

   The connector calls `/stix` under `IMPORT_DOCUMENT_AI_API_BASE_URL`.
   :::

   :::only{opencti="<7.260811"}
   ```yaml
     connector-import-document-ai:
       image: opencti/connector-import-document-ai:latest
       environment:
         OPENCTI_URL: http://opencti:8080
         OPENCTI_TOKEN: ${OPENCTI_ADMIN_TOKEN}
         CONNECTOR_ID: ${CONNECTOR_IMPORT_DOCUMENT_AI_ID}
         CONNECTOR_NAME: ImportDocumentAI
         CONNECTOR_SCOPE: application/pdf,text/plain,text/html,text/markdown
         CONNECTOR_AUTO: "false"
         CONNECTOR_LOG_LEVEL: info
         CONNECTOR_WEB_SERVICE_URL: http://import-document-ai-webservice:8000
         CONNECTOR_LICENCE_KEY_PEM: |
           -----BEGIN CERTIFICATE-----
           Your license certificate
           -----END CERTIFICATE-----
       depends_on:
         opencti:
           condition: service_healthy
       restart: always
   ```

   The connector calls `/extract_entities_relations` under `CONNECTOR_WEB_SERVICE_URL`.
   :::

   Use the image tag of your OpenCTI version in place of `latest`, as for the other connectors.

3. Start the connector.

   ```bash
   docker compose up -d connector-import-document-ai
   ```

4. In OpenCTI, go to :menu[Data > Import], upload a PDF file, and launch an import with the connector `ImportDocumentAI`.

   :::verify
   The import completes and its entities appear in OpenCTI.

   :::only{opencti=">=7.260811"}
   The connector log names your web service:

   ```bash
   docker compose logs connector-import-document-ai | grep "HTTP Post Request"
   ```
   The line holds `http://import-document-ai-webservice:8000/stix`.
   :::
   :::
:::

If the import fails with `ImportDocumentAI webservice seems to be unreachable`, the connector cannot reach the address you set: check the service name and the port.

:::only{opencti=">=7.261210"}
The connector also reports a failed import to OpenCTI with its next ping, so you see it without reading the logs: the connector's page shows the error in a banner, with the name and the message of the exception, and :menu[Integrations] shows the connector's health, as [Spot an integration that stops working](/opencti/use/ingest/connectors/#spot-an-integration-that-stops-working) describes. OpenCTI drops the error 10 minutes after the ping that sent it.
:::

## Connect OpenCTI to your own language model

:::only{opencti=">=7.260811"}
The connector above handles documents only. Without XTM One, the other AI features of OpenCTI, such as the summaries of an entity, the search in natural language and the text generation in the editors, call the language model set in the `ai` keys of the platform. To keep those prompts on your premises too, point these keys to a model you host.
:::

::::only{opencti=">=7.260811"}
:::xtm-one[Use your own model through XTM One]
When OpenCTI is [registered with XTM One](/deploy/configure/connect-modules/), as xtm-docker sets it up with `XTM__XTM_ONE_URL` and `XTM__XTM_ONE_TOKEN`, the summaries, the search in natural language and the text generation call XTM One AI agents instead, and the `ai` keys serve none of them. Set your own model in the [models of XTM One](/xtm-one/administer/settings/#ai-and-models), or run OpenCTI without XTM One to use these keys.
:::
::::

:::only{opencti="<7.260811"}
The connector above handles documents only. The other AI features of OpenCTI, such as the summaries of an entity, the search in natural language and the text generation in the editors, call the language model set in the `ai` keys of the platform. To keep those prompts on your premises too, point these keys to a model you host.
:::

| Key | Default | What it does |
| --- | --- | --- |
| `ai:enabled` | not set | Set to `true` to connect the model. Unset or `false`, the AI features have no model |
| `ai:type` | `mistralai` | The API of the model: `mistralai`, `openai` or `azureopenai`. With `ai:enabled` and `ai:token` set, any other value stops the platform at start |
| `ai:endpoint` | empty | URL of the model API. Empty with `openai`: the OpenAI cloud. With `mistralai`, the summaries and the text generation call the Mistral API at this URL, or the Mistral AI cloud when it is empty. The search in natural language calls the Mistral AI cloud only when the URL contains `https://api.mistral.ai`, and otherwise an OpenAI-compatible API at the URL followed by `/v1`, as vLLM exposes. Set `https://api.mistral.ai` for the Mistral AI cloud: left empty, the search in natural language fails |
| `ai:token` | empty | The API key. Without it, the AI features have no model |
| `ai:model` | empty | The model name, as the API knows it |
| `ai:max_tokens` | `30000` | Length, in characters despite its name, of the prompt OpenCTI sends in a summary or text-generation request, its system instructions apart. Past it, OpenCTI cuts the end of the prompt: the content, and in a summary of an entity's reports the output-format instructions that follow them. The search in natural language is not cut |
| `app:ai:timeout` | `60000` | Time, in milliseconds, a search in natural language waits for the model before it fails. Raise it for a slow model |

For Azure OpenAI, set `ai:type` to `azureopenai` and `ai:version`, the API version. The summaries and the text generation call `ai:endpoint`, the URL of your deployment. The search in natural language reads `ai:ai_azure_instance` instead, the instance name, such as `example-cert` for `https://example-cert.openai.azure.com`, and `ai:ai_azure_deployment`, the deployment name.

Two keys of `config/default.json` have no effect: `ai:timeout`, since the timeout is read from `app:ai:timeout` (`APP__AI__TIMEOUT`), and `ai:model_images`, which no code reads. Every other AI key is in the [AI Service section](/reference/opencti/configuration/#ai-service) of the configuration reference.

:::only{opencti=">=7.260811"}
Without XTM One, the platform also needs the **Generative AI (AI Insight, NLQ)** switch on, in :menu[Settings > Filigran Experience]. With XTM One registered, as in xtm-docker, that switch is hidden: the **XTM One (Agentic AI)** switch governs the AI features, which go to XTM One.
:::

:::only{opencti="<7.260811"}
The platform also needs the **Generative AI (AI Insight, NLQ)** switch on, in :menu[Settings > Filigran Experience].
:::

::::example[Use the model of Example CERT's GPU cluster]
Example CERT serves a Mistral model with vLLM at `https://llm.example.com`, behind its own API key, kept in `.env` as `OPENCTI_AI_TOKEN`. It adds to `docker-compose.override.yml`:

```yaml
services:
  opencti:
    environment:
      - AI__ENABLED=true
      - AI__TYPE=mistralai
      - AI__ENDPOINT=https://llm.example.com
      - AI__TOKEN=${OPENCTI_AI_TOKEN}
      - AI__MODEL=mistralai/Mistral-Small-3.2-24B-Instruct-2506
      - APP__AI__TIMEOUT=120000
```

:::only{opencti=">=7.260811"}
On a stack where OpenCTI is not registered with XTM One, after `docker compose up -d opencti` the summaries and the search in natural language use this model, and no prompt leaves the network. In xtm-docker, which registers OpenCTI with XTM One, they go to XTM One AI agents: configure the model there.
:::

:::only{opencti="<7.260811"}
After `docker compose up -d opencti`, the summaries and the search in natural language of OpenCTI use this model, and no prompt leaves the network.
:::
::::

## What's next

- [Run an integration without XTM Composer](/deploy/integrations/manual/), for the other settings of a connector run this way.
- [Install offline or with FIPS 140-3](/deploy/install/air-gapped/).
- [Connect the modules to each other](/deploy/configure/connect-modules/), to extract with an XTM One agent instead.
