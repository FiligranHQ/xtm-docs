---
title: Configure XTM One
description: Finish the setup of XTM One after the install, then set its secrets, public URL and proxy trust, language models, edition, platform links, declared integrations, mail, security headers and sizing.
doc_type: how-to
products:
  - xtm-one
personas: [platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-11-08
migrated_from:
  - xtm-one:/deployment/configuration/
  - xtm-one:/deployment/xtm-suite-integration/
  - xtm-one:/deployment/security-headers/
---

XTM One starts with the rest of the XTM stack, as [Install with Docker Compose](/deploy/install/docker-compose/) describes. This page first takes it from running to usable: the reverse proxy it trusts, the first sign-in, a language model and its edition. It then sets the configuration a deployment of XTM One decides on: its secrets, its public URL, the language models, its edition, its links to the other platforms, the integrations it declares, the proxy of chosen hosts, mail, the security headers of its pages, its sandbox and the package mirror of the sandbox, and the size of its processes. Most settings here are environment variables of the `xtm-one` container, of `xtm-one-worker` or of both, read when they start: each section says which. Read the [XTM One configuration](/reference/xtm-one/configuration/) reference for every variable.

::diagram{id=xtm-one-deploy-configure-sources}

## What XTM One runs on

::diagram{id=xtm-one-deploy-install-components}

| Component | What XTM One needs | In xtm-docker |
| --- | --- | --- |
| Images | `xtmone/platform`, the interface, the API and the chat on port 4000, and `xtmone/worker`, which runs the background work: assignments, schedules, knowledge base indexing, the CTEM passes and the scheduled syncs of the CTEM inventory. Both at the same version. They are published for `linux/amd64` only | The `xtm-one` and `xtm-one-worker` services, always started |
| PostgreSQL | PostgreSQL 17 with the `vector` extension (pgvector) in its database. The extension needs a superuser to create it | The shared `pgsql` service: the `xtm-one-db-init` job creates the `xtm_one` database, its role `XTM_ONE_POSTGRES_USER` and the extension at each start |
| Redis | The queue of background jobs, the live chat, locks, rate limits and quota counters. It holds working state, not your data | The shared `redis` service |
| S3 storage | A bucket for uploaded documents, chat attachments, generated files and large trace payloads. XTM One creates it when it does not exist | The shared `rustfs` service, bucket `XTM_ONE_S3_BUCKET` (`xtm-one-files`) |
| A language model | At least one provider XTM One reaches, such as OpenAI, Anthropic, Google Gemini, Mistral AI, Azure OpenAI or AWS Bedrock, or a model on your network through Ollama, LiteLLM or an OpenAI-compatible endpoint | None: you add it after the first sign-in |
| A license, for AI agents and the chat :ee[] | A Filigran license in XTM One, or a registered OpenCTI or OpenAEV that has one | `XTM_ONE_ENTERPRISE_LICENSE`, empty in `.env.sample` |

With the Community Edition, XTM One starts and its screens open, but the chat and the agents stay off. The MCP servers of the registered platforms work in both editions. See [What each edition of XTM One brings](/xtm-one/administer/editions/).

## Finish the setup after the install

These steps take XTM One from running to usable, once the stack runs as [Configure the stack](/deploy/install/docker-compose/#configure-the-stack) sets it, behind a reverse proxy that serves `xtm-one.example.com` over HTTPS. xtm-docker publishes XTM One on every interface, on `XTM_ONE_PORT`, the port of its public URL: `8090` in `.env.sample`, `443` behind the proxy. Step 6 of that section binds it to `127.0.0.1:8090` in `docker-compose.override.yml` instead, so that it leaves port 443 to the proxy. Run their commands from the folder of the stack. Keep at hand an API key of a language model provider, or the address of a model served on your network, and a Filigran license certificate unless a registered OpenCTI or OpenAEV has one. xtm-docker builds the whole configuration of XTM One from `.env`. Three values decide what you cannot change later without trouble:

| Variable of `.env` | What it is |
| --- | --- |
| `XTM_ONE_SECRET_KEY` | Signs the sessions and the tokens XTM One sends to the other platforms, and encrypts the credentials it stores, such as the API keys of the language models. Never change it once XTM One has started: every credential it encrypted becomes unreadable |
| `XTM_ADMIN_EMAIL` | The administrator account, created at the first start. xtm-docker gives the same address to OpenCTI and OpenAEV: XTM One finds a person in each platform by email |
| `XTM_ONE_ADMIN_PASSWORD` | The password of that account, 72 bytes at most. XTM One applies it again at every start: change it in `.env`, then restart, rather than in the interface, where a change lasts until the next restart |

:::steps
1. Check that `.env` holds your own values, not those of `.env.sample`.

   ```bash
   grep -E '^(XTM_ONE_(HOST|PORT|EXTERNAL_SCHEME|SECRET_KEY)|XTM_ADMIN_EMAIL|PLATFORM_REGISTRATION_TOKEN)=' .env
   ```

   :::verify
   `XTM_ONE_EXTERNAL_SCHEME=https`, `XTM_ONE_HOST=xtm-one.example.com`, `XTM_ONE_PORT=443`, your administrator's email, and long random values for the secret and the token, not `ChangeMe`.
   :::

2. Let the reverse proxy keep long requests open and stream the chat. An agent's answer can take minutes, and Nginx closes a request after 60 seconds without data by default. Add these lines to the `location /` block of `xtm-one.example.com` in your proxy configuration, then reload it:

   ```nginx
   proxy_read_timeout 300s;
   proxy_send_timeout 300s;
   ```

   Keep `client_max_body_size` at 500 MB or more: a dataset or evaluation package imported as a ZIP file reaches that size, and a knowledge base import sends all its parts, of up to 50 MB each, in one request. The `5g` of [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) covers them. The chat streams its answers as server-sent events, which need three things from the proxy:

   - HTTP/2 between the browsers and the proxy (`http2 on;` in the `server` block). Every open tab of XTM One holds its streams, and over HTTP/1.1 a few tabs use up the connections a browser opens to one host: XTM One then stops loading.
   - Response buffering off for `/api/`, or each answer shows only once it is complete. Nginx follows the `X-Accel-Buffering: no` header XTM One sends with its streams.
   - A read timeout well above 60 seconds: the chat streams write a keep-alive every 15 seconds, but the activity stream every open tab holds writes one only after about a minute without an event. The 300 seconds above cover them.

   The server block of [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) already serves HTTP/2 and turns buffering off. It also forwards WebSockets, which the XTM One Desktop app, the runners and the relays use; the chat does not.

3. Tell XTM One which address its reverse proxy reaches it from. Behind a proxy, every request comes from the proxy: until XTM One trusts it, the audit log records the proxy's address for every person, the sign-in rate limit counts everyone as one client, and the agent-to-agent endpoints refuse every request with `403 https required`. A proxy on the Docker host reaches the container from the gateway of the stack's network:

   ```bash
   docker network inspect xtm_default --format '{{(index .IPAM.Config 0).Gateway}}'
   ```

   `xtm` is the `COMPOSE_PROJECT_NAME` of `.env`. Write that address as `FORWARDED_ALLOW_IPS` under the `xtm-one` service of `docker-compose.override.yml`, above the `# Pinned versions` line:

   ```yaml
   services:
     xtm-one:
       environment:
         - FORWARDED_ALLOW_IPS=172.18.0.1
   ```

   `FORWARDED_ALLOW_IPS` takes an address, a network in CIDR form or a comma-separated list, and no host name. For a proxy elsewhere, name the address XTM One sees it from; behind several proxies, list each of them. See [Public URL and reverse proxy](#public-url-and-reverse-proxy).

4. Apply the changes, then wait until XTM One is ready.

   ```bash
   docker compose up -d
   docker compose exec xtm-one curl -sS http://localhost:4000/api/health/ready
   ```

   :::verify
   It prints `{"database":"ok","redis":"ok","s3":"ok","status":"ok"}`. The first start creates the tables and the built-in agents: until it ends, the answer reads `"status": "starting"`, with HTTP status 503. A dependency that does not answer turns its own field into an error, such as `"s3":"error: bucket not found"`. The healthcheck of xtm-docker asks `/api/health`, which answers as soon as the server listens, so `healthy` in `docker compose ps` comes before ready.
   :::

5. Open `https://xtm-one.example.com` and sign in once, then read the last request in the access log of XTM One.

   ```bash
   docker compose logs --tail 200 xtm-one | grep '"http_request"' | tail -n 1
   ```

   :::verify
   `client_ip` is the address of your workstation. The gateway address there means that `FORWARDED_ALLOW_IPS` does not name the proxy: correct it and restart `xtm-one`.
   :::
:::

## Connect a language model

:::steps
1. Sign in at `https://xtm-one.example.com` with `XTM_ADMIN_EMAIL` and `XTM_ONE_ADMIN_PASSWORD`.
2. Open **Settings** > **AI and models** > **Models**, click **Add Provider**, choose the provider, enter its API key and the models to offer. See [Set up the platform in Settings](/xtm-one/administer/settings/).
3. To run agents and the chat, add the license :ee[]: in :menu[Administration > Filigran Experience], click **Install License** on the **Enterprise Edition** card, paste the certificate in **License certificate (PEM)** and click **Install License**. You can set it in `XTM_ONE_ENTERPRISE_LICENSE` instead: the card then reads **Environment variable override active** and offers no button. Skip this step when a registered OpenCTI or OpenAEV has the Enterprise Edition.
:::

To keep the provider in the configuration of the deployment instead, set its key as a variable of the `xtm-one` service: `LLM_PROVIDER_<NAME>_API_KEY`, where `<NAME>` is the provider, such as `OPENAI`, `ANTHROPIC`, `GEMINI`, `MISTRAL`, `AZURE_OPENAI`, `BEDROCK`, `OPENROUTER`, `OLLAMA`, `LITELLM`, `CUSTOM_OPENAI` or `FILIGRAN_GATEWAY`. XTM One applies it at each start, and **Models** shows the provider with an **Env** badge. [Language models](#language-models) lists the variables that go with it.

::screenshot{id=xtm-one-settings-ai-models alt="The Models section of Settings, tab AI and models: the provider set by the deployment carries its Env badge and is active, its model is the default of the agents, and the routing, fallback, embedding and decision models each have their own section."}

:::verify
Open **Chat** and ask "What can you do?". The **CTEM Assistant**, the default agent of every person who has not chosen another, answers in a few seconds. An error that names the provider or the model means the key or the model is wrong.
:::

:::example[Bring XTM One into service at Grand Meridian Hotels]
Marc Dupuis, of IT operations at Grand Meridian Hotels, installed the stack on `xtm-one.grand-meridian.example` and its sister host names, behind Nginx on the Docker host. The stack's network gateway is `172.18.0.1`. He keeps the Anthropic key in the team's secret store and adds it to `.env` as a named variable, `XTM_ONE_ANTHROPIC_API_KEY`, then writes `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - FORWARDED_ALLOW_IPS=172.18.0.1
      - LLM_PROVIDER_ANTHROPIC_API_KEY=${XTM_ONE_ANTHROPIC_API_KEY}
      - LLM_PROVIDER_ANTHROPIC_MODELS=claude-sonnet-5,claude-haiku-4-5-20251001
      - DEFAULT_MODEL=claude-sonnet-5
```

After `docker compose up -d`, `/api/health/ready` answers `"status":"ok"`, and Hélène Marchetti, the CISO, signs in with `XTM_ADMIN_EMAIL`, `helene.marchetti@grand-meridian.example`, the admin email of OpenCTI and OpenAEV too. **Models** shows Anthropic with its **Env** badge, and the license OpenCTI holds gives XTM One its Enterprise Edition once OpenCTI registers.
:::

## How XTM One reads its settings

- **Two containers.** `xtm-one` serves the interface, the API and the chat; `xtm-one-worker` runs the background work. Both read the public URL, the secret, the database, the storage and the license, and must have the same values. A variable this page gives for one container only is read by that one.
- **Read at start.** After a change, run `docker compose up -d`: Docker Compose recreates the containers whose configuration changed. A value XTM One refuses, such as a malformed list or a negative limit, stops it at start with a message that names the variable.
- **Variable or screen.** Agents, language models, single sign-on and most security options are set in **Settings** and stored in the database. Where a screen field has a variable, the variable wins when it is set: the field shows it read-only, and a change from the screen is refused.
- **Files as user 1001.** The images of XTM One 1.261220.1 run as the user `1001`, in the group `0`, with the home `/home/xtmone`; up to 1.261216.1, they ran as root. A file you mount for XTM One to read, such as a secret file, must be readable by that user or that group, and a volume it writes to writable by them. xtm-docker mounts none on XTM One. `user: "0"` on the service keeps root.

xtm-docker passes XTM One a fixed list of variables, built from `.env`:

| In `.env` of xtm-docker | XTM One variable | Containers |
| --- | --- | --- |
| `XTM_ONE_EXTERNAL_SCHEME`, `XTM_ONE_HOST`, `XTM_ONE_PORT` | `BASE_URL`, `FRONTEND_URL` | Both |
| `XTM_ADMIN_EMAIL`, `XTM_ONE_ADMIN_PASSWORD` | `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Both |
| `XTM_ONE_SECRET_KEY` | `SECRET_KEY` | Both |
| `XTM_ONE_POSTGRES_USER`, `XTM_ONE_POSTGRES_PASSWORD` | `DATABASE_URL`, on the `xtm_one` database of `pgsql` | Both |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `XTM_ONE_S3_BUCKET` | `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET` | Both |
| `PLATFORM_REGISTRATION_TOKEN` | `PLATFORM_REGISTRATION_TOKEN` | Both |
| `XTM_ONE_ENTERPRISE_LICENSE` | `ENTERPRISE_LICENSE` | Both |
| `XTM_ONE_LOG_LEVEL`, `XTM_ONE_LOG_FORMAT` | `LOG_LEVEL`, `LOG_FORMAT` | Both |
| Fixed | `PLATFORM_MODE=xtm_one`, `REDIS_URL=redis://redis:6379`, `S3_ENDPOINT=rustfs:9000`, `S3_USE_SSL=false` | Both |
| Fixed | `OPENCTI_API_URL=http://opencti:8080`, `OPENAEV_API_URL=http://openaev:8080`, `OPENCRQ_API_URL=http://opencrq:3002`, `XTM_AUTH_ACCEPTED_AUDIENCES=http://xtm-one:4000` | `xtm-one` |
| `XTM_ONE_CUSTOM_TOOL_SANDBOX`, `OPENSANDBOX_API_KEY`, `XTM_ONE_OPENSANDBOX_NETWORK_ALLOW` | `CUSTOM_TOOL_SANDBOX`, `OPENSANDBOX_API_KEY`, `OPENSANDBOX_NETWORK_ALLOW`, with `OPENSANDBOX_DOMAIN=opensandbox:8090` and `OPENSANDBOX_PROTOCOL=http`: see [Run code in OpenSandbox](#run-code-in-opensandbox) | Both |

Any other variable goes in `docker-compose.override.yml`, under the `environment` of the service, above the `# Pinned versions` line: see [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml).

## Secrets and the administrator

| Variable | Default | What to know |
| --- | --- | --- |
| `SECRET_KEY` | None, `change-me-in-production-please` in the module | XTM One starts without one, and the **Security audit** reports an empty or short key as critical: set a random value of 32 characters or more, as `init-env.sh` of xtm-docker does. It signs the sessions and the tokens XTM One sends, and encrypts the credentials it stores: provider keys, integration secrets, OAuth tokens. Never change it once XTM One has started. Changed or lost, every stored credential becomes unreadable and every session ends, with no way back but the old value |
| `ADMIN_EMAIL` | `admin@filigran.io` in the module | The administrator account. At every start, XTM One creates it or makes it an active administrator again |
| `ADMIN_PASSWORD` | None, `change-me-in-production` in the module | The password of that account, applied again at every start. XTM One refuses neither a missing nor a weak one: always set your own. At most 72 bytes: a longer value stops the platform |
| `ADMIN_TOKEN` | None | An API key for that account, for automation: it starts with `fcp-` and has 32 characters or more |

Because the administrator's password follows `.env` at every start, `.env` gives control of XTM One: keep it readable by its owner only (`chmod 600 .env`), out of version control, with a copy in your secret store. Change the password in `.env`, then restart.

## Public URL and reverse proxy

| Variable | Default | What to know |
| --- | --- | --- |
| `BASE_URL` | `http://localhost:4000` in the module | The public URL people open. It builds the links of emails and of single sign-on, and it is the issuer of every token XTM One signs for OpenCTI, OpenAEV and OpenCRQ: set the same value on both containers, as xtm-docker does |
| `FRONTEND_URL` | `http://localhost:4000` in the module, whatever `BASE_URL` is | Where the browser comes back after a single sign-on. Set it to the value of `BASE_URL`, as xtm-docker does. Mail clients load the images of XTM One's emails from it, under `/email-assets/`. The links to a CTEM case and to its assets in the tickets XTM One writes start with it too; under `BASE_PATH`, XTM One adds the path when `FRONTEND_URL` does not end with it |
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | The proxies XTM One trusts, on `xtm-one`: an address, a CIDR network or a comma-separated list. It reads the client address from `X-Forwarded-For` and the scheme from `X-Forwarded-Proto` only on requests from them |
| `TRUST_PROXY_HEADERS` | `false` | Trusts the forwarded headers from any peer, and takes the leftmost `X-Forwarded-For` value, which a client can write. Leave it off and use `FORWARDED_ALLOW_IPS` |
| `BASE_PATH`, `BASE_PATH_MODE` | None, `auto` | Serve XTM One under a path, such as `/xtm-one`. `BASE_URL` and `FRONTEND_URL` then end with the same path |

Without `FORWARDED_ALLOW_IPS` naming the proxy, and with `TRUST_PROXY_HEADERS` off, its default, XTM One sees every request as plain HTTP from the proxy's address: the audit log records that address for every person, the per-address rate limits of the sign-in and password reset count everyone as one client, and the agent-to-agent endpoints refuse every request with `403 https required`. XTM One reads `FORWARDED_ALLOW_IPS` when it starts: it is not a field of **Settings** > **Access and security**. It resolves no host name, and a network must have its host bits at zero (`10.42.0.0/16`, not `10.42.0.1/16`); it logs any other entry at start, and that entry trusts nobody. Behind several proxies, such as a load balancer then an ingress, list each one. `*` trusts every peer: use it only when nothing but the proxy reaches the container.

Give XTM One its own host name, like the other platforms. Under `BASE_PATH`, the health endpoints and `/metrics` stay at the root of the container's port, and the prefix must not start with a path XTM One serves itself, such as `/api`, `/mcp` or `/xtm`: the platform refuses it at start. With `BASE_PATH_MODE=auto`, it also refuses a prefix whose first segment is the first segment of one of its pages, such as `/chat`, `/settings` or `/redirect`: set `BASE_PATH_MODE=forwarded` for a proxy that keeps the prefix, `stripped` for one that removes it and sends `X-Forwarded-Prefix`, or choose another prefix. See the [URLs](/reference/xtm-one/configuration/#urls) of the reference.

## Client addresses in the audit trail

The audit trail of XTM One records the address each action came from. XTM One takes the user's address from `X-Forwarded-For` only when a declared proxy sends it: a peer that `FORWARDED_ALLOW_IPS` names, or any peer under `TRUST_PROXY_HEADERS`. Otherwise, the audit trail records the address of the peer that relayed the request, your reverse proxy or ingress, because any client can write that header itself. XTM One never reads the client address from `X-Real-IP` or `Forwarded`.

When an audited request carries `X-Forwarded-For` from a peer that `FORWARDED_ALLOW_IPS` does not name, XTM One reports it in two places:

- The log of `xtm-one` holds a warning that names the peer, starting with `A request carried X-Forwarded-For`. XTM One writes it once a day for the whole platform, with the number of times it came up since, and again at once after a restart on another `FORWARDED_ALLOW_IPS`.
- **Settings** > **Access and security** > **Security audit** reports the warning "The audit trail records a proxy's address, not users'" (`network.client_addresses_undeclared_proxy`). It names the latest such peer, while any replica has seen such a request in the last day.

A request that names its client in `X-Real-IP` or `Forwarded` only gets a warning of its own, starting with `A request named its client in`, and the same finding. Neither the warning nor the finding changes what the audit trail records. If no proxy is in front of XTM One, the clients sent the header themselves and nothing needs to change. Otherwise, declare the proxy:

:::steps
1. Read the peer the warning or the finding names. A proxy on the Docker host reaches `xtm-one` from the gateway of the stack's network, as in [Finish the setup after the install](#finish-the-setup-after-the-install).
2. Add that address, or a network that covers it, to `FORWARDED_ALLOW_IPS` under the `xtm-one` service of `docker-compose.override.yml`. Behind a Kubernetes ingress, name the cluster's pod network. Avoid `*` and `TRUST_PROXY_HEADERS`: they let any client choose the address recorded.
3. For a proxy that names the client in `X-Real-IP` or `Forwarded` only, make it send `X-Forwarded-For`, such as `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` with Nginx.
4. Run `docker compose up -d`, then click **Re-run** in the **Security audit**.

   :::verify
   The finding becomes the pass "Client addresses are read through a declared proxy" (`network.client_addresses_declared_proxy`). A finding about `X-Real-IP` or `Forwarded` ends a day after the last such request.
   :::
:::

## Language models

An administrator can add providers in **Settings** > **AI and models** > **Models**. To keep them in the configuration of the deployment instead, set them on `xtm-one`: the platform applies them at each start, and the worker reads them from the database.

| Variable | Default | What it sets |
| --- | --- | --- |
| `LLM_PROVIDER_<NAME>_API_KEY` | None | The key of a provider. For the chat, `<NAME>` is `OPENAI`, `ANTHROPIC`, `GEMINI`, `MISTRAL`, `XAI`, `AZURE_OPENAI`, `BEDROCK`, `OPENROUTER`, `OLLAMA`, `LITELLM`, `CUSTOM_OPENAI`, `FILIGRAN_GATEWAY`, `MERAGPT`, `OVHCLOUD_AI_ENDPOINTS` or `ABLITERATION`. The other providers XTM One knows take the same variable, such as `TEI` for embeddings and `ELEVENLABS` for speech; XTM One skips an unknown name and logs `unknown provider`. The provider shows an **Env** badge and cannot be deleted from the screen: remove the variable and restart to remove it |
| `LLM_PROVIDER_<NAME>_MODELS` | None | The models offered, comma-separated. Unset, XTM One leaves the list stored for the provider as it is. A provider with no list chats on its built-in model only while no other provider lists one. `FILIGRAN_GATEWAY` is the exception: unset while no other provider offers a chat model, XTM One asks the gateway for its models at each start |
| `LLM_PROVIDER_MODELS_EDITABLE` | `false` | `false`: the list of the variable is the catalog, rewritten at each start. `true`: it is a baseline that administrators can curate in **Models** |
| `MODELS_ENV_PROVIDING_ONLY` | `false` | `true` refuses every change to providers from the screen and the API, unless `BYOLLM_ACTIVATED` is `true`, which hands them back to the administrators |
| `DEFAULT_MODEL` | The first model configured | The default model of the agents, applied again at each start while a provider offers it |
| `BYOLLM_ACTIVATED` | `false` | Hands the language models to the administrators: `DEFAULT_*` values apply once, to an install that has no configuration of its own yet |

For `CUSTOM_OPENAI`, an endpoint that speaks the OpenAI API, the value is the key, two vertical bars, then the base URL of the endpoint. For `FILIGRAN_GATEWAY`, the **Filigran AI Gateway**, the URL comes first, optionally followed by `||` and the provider it targets, then `||` and a token; without a token, XTM One signs its calls with its own token.

When `LLM_PROVIDER_FILIGRAN_GATEWAY_MODELS` is unset and no other provider offers a chat model, XTM One asks the gateway for its chat models at start and uses them as its list. It refreshes that list at every start, even once another provider offers chat models, until an administrator edits it in **Models**, which `LLM_PROVIDER_MODELS_EDITABLE=true` or `BYOLLM_ACTIVATED=true` allows. With either of these, the first listing also needs the gateway to have no list yet. A model the gateway stops listing leaves the list, but the agents and people that chose it keep their choice. If the gateway does not answer within 5 seconds, XTM One keeps the stored list and logs `could not list the filigran_gateway models`.

When every provider that chats lists no model, **Models** says so: "The configured LLM providers offer no model. Agentic and LLM-powered platform features are unavailable until one does." For a provider set by its variable, whose models administrators cannot edit, an administrator also reads the variable to set, such as "Set LLM_PROVIDER_OPENAI_MODELS and restart, or set LLM_PROVIDER_MODELS_EDITABLE=true to select its models here."

XTM One does not ship the catalog of models it reads their type and context window from: the scheduler of `xtm-one` reads LiteLLM's catalog from GitHub, at `raw.githubusercontent.com`, once started and then every `MODEL_PRICES_GIT_SYNC_INTERVAL_MINUTES` (`360`). It stores it in the database, where every process loads it. Let `xtm-one` reach that host, directly or through `HTTPS_PROXY`. `MODEL_PRICES_GIT_SYNC_URL` names another GitHub file, such as a copy in your organization's repository; a file an administrator names in **Settings** > **Usage and quotas** > **Model pricing** wins over it. XTM One reads no host but GitHub. Until it has read a catalog, it logs `Model catalog could not be read:` with the cause, treats every model as able to chat unless its name marks it as an image, embedding, reranking, speech, moderation, video or music model, and takes the context windows from its own tables by model family. Once read, it logs `Model catalog read from` the file, with the number of models.

On a host without internet access, use a model served on your network, through `OLLAMA`, `LITELLM` or `CUSTOM_OPENAI`. The rest of the AI settings, such as image and speech models, are in [AI providers](/reference/xtm-one/configuration/#ai-providers).

## Edition and AI

| Variable | Default | What it sets |
| --- | --- | --- |
| `ENTERPRISE_LICENSE` | None | The Filigran license certificate, in PEM form, on both containers. It can also be installed from the **Enterprise Edition** card of :menu[Administration > Filigran Experience]. The variable wins over a license installed there, and the card can then neither change nor remove it |
| `PLATFORM_MODE` | `xtm_one` | `ai_disabled` starts XTM One with AI switched off: its screens and data stay available, and no agent runs. See [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/) |

XTM One is in the Enterprise Edition with its own license, or when a registered OpenCTI or OpenAEV has one. A license certificate spans several lines: installing it with **Install License**, on the **Enterprise Edition** card of :menu[Administration > Filigran Experience], is simpler than a variable. Up to XTM One 1.261222.0, the license was in **Settings** > **Platform**, on the **Enterprise License** card.

## Links to the other platforms

[Connect the modules to each other](/deploy/configure/connect-modules/) registers OpenCTI and OpenAEV with XTM One and explains the public and internal URLs. On the side of XTM One:

| Variable | Default | What it sets |
| --- | --- | --- |
| `PLATFORM_REGISTRATION_TOKEN` | None | The secret every platform registers with. Unset, XTM One refuses every registration. The published default of the module's Compose file, `xtm-default-registration-token`, keeps registered platforms connected but registers no new one, and XTM One then sends the platforms no license certificate. After 10 failed attempts in a minute, a client is refused with HTTP 429 until the minute ends |
| `OPENCTI_API_URL`, `OPENAEV_API_URL`, `OPENCRQ_API_URL` | The URL each platform registers with | Where XTM One calls each platform, fetches its signing keys and, for OpenAEV, sends its callbacks. Every link people get stays on the registered public URL. A change applies at the platform's next registration, within 5 minutes |
| `XTM_AUTH_ACCEPTED_AUDIENCES` | None | The URLs the platforms reach XTM One on when they differ from `BASE_URL`, comma-separated. A platform version that addresses its tokens to that URL is refused unless it is listed |
| `XTM_HUB_API_URL` | None: the XTM Hub URL | The address XTM One's server calls the XTM Hub on, when it differs from the address people open, on both containers. An `https` address, `http` only for an XTM Hub on the same machine: XTM One calls nothing on any other value, and the XTM Hub then reads unreachable. See [Reach the XTM Hub on an internal address](/xtm-one/administer/xtm-hub/#reach-the-xtm-hub-on-an-internal-address) |
| `XTM_HUB_CONNECTIVITY_EMAIL_ENABLED` | `true` | Whether XTM One emails its administrators once its registration with the XTM Hub has had no successful check for 24 hours. `false` turns off that email only: the hourly check and the status of the **XTM Hub** card of :menu[Administration > Filigran Experience] go on. Set it to `false`, on both containers, on an instance that loses its registration on purpose, such as a demo instance reset every day. See [Mail](#mail) |

XTM One no longer reads `OPENGRC_API_URL`, the former name of `OPENCRQ_API_URL`: a deployment that still sets it calls OpenCRQ on the URL OpenCRQ registers with. Rename the variable before you upgrade; xtm-docker already sets `OPENCRQ_API_URL`. XTM One also refuses a registration under a former identifier, `openbas` or `opengrc`, with a message that names the current one, `openaev` or `opencrq`.

## Declare integrations in the deployment

An administrator creates the integrations of XTM One in **Tools & Integrations** > **Integrations**. A deployment that must start ready, such as a lab or a new instance, declares them in its configuration instead: XTM One creates them at each start of `xtm-one`, before anything reads them, with AI switched off too. Set the variables on `xtm-one`:

| Variable | Default | What it sets |
| --- | --- | --- |
| `XTM_INTEGRATIONS` | None | The integrations, as a JSON list of entries |
| `XTM_INTEGRATIONS_FILE` | None | The path, in the container, of a JSON file that holds the list. When both are set, the file wins |

Each entry is a JSON object with these keys, and no other:

| Key | What it holds |
| --- | --- |
| `provider` | The provider of the catalog, such as `shodan` or `censys`. A custom integration, an A2A partner and the integrations that the registration of a platform creates cannot be declared |
| `name` | The name of the integration, 255 characters at most. With `provider`, it identifies the integration from one start to the next |
| `company_managed` | `true` by default: the integration is the company's, as an administrator's own is |
| `description` | Optional |
| `auth_type` | Optional: the provider's default |
| `config` | The provider's extra fields, such as `organization_id` for Censys |
| `secrets` | `api_key`, `client_id`, `client_secret`, or an extra field to keep encrypted. Each is a value, `{"file": "<path>"}` for a mounted secret file, or `{"env": "<VARIABLE>"}` for a variable of `xtm-one` |

At each start, XTM One compares the list with what it created before:

- **A new entry** becomes an integration of the administrator, connected as soon as its key is stored. **Integrations** shows it with the badge **Managed by the deployment**, and nobody can edit or delete it there: change the declaration and restart instead.
- **A changed entry** updates its integration, and what the integration feeds follows the new key. An unchanged entry is left as it is.
- **An entry no longer declared** keeps its integration, which administrators can then edit or delete. Remove both variables and every declared integration stays, in their hands.
- **An integration a person created** under the same provider and name is never touched.
- **An entry XTM One refuses**, such as an unknown provider, a missing key or a secret file it cannot read, is skipped, and the other entries apply. A list it cannot read applies nothing.

XTM One logs the pass on `xtm-one`, and never a secret: `Declared integrations: 1 created (censys/Censys), 0 updated (), 0 unchanged` when it creates or updates an integration, `Declared integration refused: entry 2: …` for a refused entry, `Declared integrations not applied: …` for an unreadable list. A start that creates or updates nothing logs no `Declared integrations:` line, but a refused entry, and an entry left alone because a person created an integration with that provider and name (`Declared integration … left alone`), are logged again at every start. xtm-docker passes neither variable: add them to `docker-compose.override.yml`.

:::example[Give a new XTM One its Censys integration from the deployment]
Grand Meridian Hotels starts a second XTM One for its lab, which must feed the CTEM outside lens from Censys without anyone signing in first. Marc Dupuis, of IT operations, writes `integrations/integrations.json` next to `.env`:

```json
[
  {
    "provider": "censys",
    "name": "Censys",
    "config": {"organization_id": "4f2c9a71-8e0b-4d55-9a6e-1c3b7d2e5f80"},
    "secrets": {"api_key": {"file": "/run/secrets/censys-api-key"}}
  }
]
```

He saves the personal access token of Censys in `integrations/censys-api-key`, readable by its owner and the group `0` only, the group XTM One runs in:

```bash
chmod 640 integrations/censys-api-key
sudo chgrp 0 integrations/censys-api-key
```

He then adds to `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    volumes:
      - ./integrations/integrations.json:/etc/xtm-one/integrations.json:ro
      - ./integrations/censys-api-key:/run/secrets/censys-api-key:ro
    environment:
      - XTM_INTEGRATIONS_FILE=/etc/xtm-one/integrations.json
```

After `docker compose up -d`, the log of `xtm-one` reads `Declared integrations: 1 created (censys/Censys), 0 updated (), 0 unchanged`, and **Integrations** shows Censys, connected, with **Managed by the deployment**. When the token rotates, he writes the new one into the same file, which keeps its group and rights, and restarts `xtm-one`.
:::

## Reach chosen hosts through their own proxy

Some services an integration calls answer only through a forwarding proxy of their network, while the rest of XTM One's traffic must not use it. `OUTBOUND_HOST_PROXIES` sends the requests to the hosts it lists through their proxy, and only those: every other request keeps its usual path, direct or through `HTTPS_PROXY`. Set it on both containers.

| Variable | Default | What it sets |
| --- | --- | --- |
| `OUTBOUND_HOST_PROXIES` | None | Comma-separated `host=proxy_url` pairs. The host is an exact name, without scheme, port, path or wildcard. The proxy is an `http` or `https` URL. For a listed host, it wins over `HTTPS_PROXY` and `NO_PROXY`. A malformed entry stops XTM One at start |

XTM One does not resolve a listed host: the proxy does, so the name may be missing from the DNS the containers use. List only hosts whose proxy restricts where it connects. An `https` service stays encrypted end to end through the proxy, and XTM One still checks its certificate against the host name. An integration routed through a relay group goes through its relay, listed or not. Web pages that agents fetch (`web_fetch`) never go through these proxies. xtm-docker does not pass the variable: add it to `docker-compose.override.yml`. See [Outbound proxy and certificate authorities](/reference/xtm-one/configuration/#outbound-proxy-and-certificate-authorities) in the reference.

:::example[Reach the SOC's TheHive through the partner network proxy]
Grand Meridian Hotels runs its TheHive instance, `thehive.soc.grand-meridian.example`, on a network that XTM One reaches only through the proxy `proxy.soc.grand-meridian.example:3128`. The rest of XTM One's traffic leaves directly. Marc Dupuis, of IT operations, adds to `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - OUTBOUND_HOST_PROXIES=thehive.soc.grand-meridian.example=http://proxy.soc.grand-meridian.example:3128
  xtm-one-worker:
    environment:
      - OUTBOUND_HOST_PROXIES=thehive.soc.grand-meridian.example=http://proxy.soc.grand-meridian.example:3128
```

After `docker compose up -d`, the TheHive integration's calls leave through that proxy, and the calls to every other service keep leaving directly.
:::

## Mail

XTM One sends invitations, password resets, announcements of model changes and, to its administrators, the alert that it lost its connection to the XTM Hub by email. Neither xtm-docker nor the module's Compose file passes it a mail server: until you set `SMTP_HOSTNAME`, XTM One sends nothing. It drops a person's own password reset request with a warning in its log, skips the XTM Hub alert without one, and refuses an administrator's invitation or password reset with HTTP 503. Through the API, `send_email=false` returns the link to copy instead.

| Variable | Default | What it sets |
| --- | --- | --- |
| `SMTP_HOSTNAME`, `SMTP_PORT` | None, `587` | The mail relay |
| `SMTP_USERNAME`, `SMTP_PASSWORD` | None | The account, when the relay asks for one |
| `SMTP_FROM` | `SMTP_USERNAME` | The sender address |
| `SMTP_FROM_NAME` | `Filigran XTM One` | The name people see as the sender. Empty, the emails show the sender address alone |
| `SMTP_STARTTLS` | `true` | Upgrades the connection with STARTTLS, as port 587 expects. For a relay with TLS from the start, on port 465, set `SMTP_USE_TLS=true` |

Set them on both containers. Unset, `SMTP_FROM_NAME` signs every email `Filigran XTM One`, whatever name the platform shows: set it to the name of your platform. The example at the end of this page reuses the mail settings of the stack.

The XTM Hub alert, with the subject `XTM One lost its connection to the XTM Hub`, goes when the registration of XTM One with the XTM Hub reads **Connectivity lost** and its last successful check, or the registration itself when no check succeeded, is 24 hours old or more. The hourly check, or the check XTM One runs each time an administrator opens :menu[Administration > Filigran Experience], sends it once:

- XTM One sends one message to every active account with the administrator role and an email address, in BCC, under the header `To: undisclosed-recipients:;`. The account of `ADMIN_EMAIL` never gets it: while it is the only administrator, XTM One sends nothing, and sends once another account becomes an administrator.
- XTM One sends it again only after the XTM Hub has answered the check again, then gone silent for another 24 hours. A new registration starts ready to send it.
- Its **Open the XTM Hub connection** button opens the **XTM Hub** card of :menu[Administration > Filigran Experience], under `FRONTEND_URL`, the address of every link of XTM One's emails.
- A send that fails leaves the warning `The XTM Hub connectivity-loss email was not sent` in the log, at most once an hour, and the next check tries again. When the connection to the relay broke while the message was on its way, the warning adds `(it may have been delivered)`, and XTM One does not send it twice. A failed email never fails the check.

`XTM_HUB_CONNECTIVITY_EMAIL_ENABLED=false` turns this email off, and only it: see [Links to the other platforms](#links-to-the-other-platforms). It applies only while `PLATFORM_MODE` is `xtm_one` or `ai_disabled`. See [Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/) for the card and its status.

## Security headers

XTM One sends a Content Security Policy with the HTML pages it serves, which tells the browser which scripts, styles and connections the page may use. The API reference, the Microsoft Teams tab and the Office add-in keep it in `report-only`, even once you enforce it. Set these on `xtm-one`:

| Variable | Default | What it sets |
| --- | --- | --- |
| `CONTENT_SECURITY_POLICY_MODE` | `report-only` | `report-only` blocks nothing: browsers report what the policy would block. `enforce` blocks it. `off` sends no policy. Any other value stops the platform |
| `CONTENT_SECURITY_POLICY_FRAME_ANCESTORS` | None | The other sites allowed to show XTM One in a frame once the policy is enforced, such as an intranet portal: `https://portal.example.com`, comma-separated |

XTM One never sends `X-Frame-Options`, and your proxy must not add it: it would break the Microsoft Teams tab, the Office add-in and the sites you allow to frame XTM One. Until the policy is enforced, any site can frame XTM One. Once it is, XTM One itself, the sites you list and the registered platforms may frame it; the registered platforms only while `PLATFORM_REGISTRATION_TOKEN` is a value of your own, and at most 20 of them.

To move to `enforce`:

:::steps
1. Run in `report-only` for a few days of normal use: the chat, reports and decks, settings, and every site that embeds XTM One.
2. Read **Settings** > **Access and security** > **Security audit**: it lists the violations browsers reported in the last 7 days, by directive. The log of `xtm-one` names each new one once, in a line that starts with `CSP violation first seen`. Violations that browser extensions cause are counted apart.
3. Set `CONTENT_SECURITY_POLICY_MODE=enforce` and run `docker compose up -d`.
:::

::screenshot{id=xtm-one-settings-security-audit alt="The Security audit, which reads the live settings at each run: each finding ends on a recommendation that names the variable to set on xtm-one, such as AGENT_TOOLS_STRICT_ADMIN_ACCESS or CUSTOM_TOOL_SANDBOX, and the setting of Settings it locks."}

:::verify
```bash
curl -sI https://xtm-one.example.com/ | grep -i '^content-security-policy'
```
The header reads `content-security-policy:`, without `-report-only`. To go back, set `report-only` again: nothing else is stored.
:::

## Run code in OpenSandbox

Custom tools, the code interpreter and the checks and services an agent starts in a repository workspace run their code in a sandbox. They are off until an administrator turns them on in **Settings** > **Access and security**. `CUSTOM_TOOL_SANDBOX` on both containers decides where the code runs:

| Value | Where the code runs |
| --- | --- |
| `auto` | xtm-docker's default, `XTM_ONE_CUSTOM_TOOL_SANDBOX=auto`. A hardened Docker container when the platform can start one, otherwise a restricted process of the XTM One containers. The checks and services of a repository workspace need OpenSandbox: see [Run the repository's checks](/xtm-one/use/sandbox-workspace/#run-the-repository-s-checks) |
| `opensandbox` | One container per run, started by an OpenSandbox server. Also used by the code interpreter |

xtm-docker ships OpenSandbox as the `opensandbox` profile of `infra/opensandbox.yml`, the image `docker.io/opensandbox/server:release-1.3.0` with the configuration `infra/opensandbox.toml`, off by default. Its server mounts the socket of the container engine to start those containers, which gives it control of every container of the host. To run it, set in `.env`:

```bash
COMPOSE_PROFILES=opensandbox
XTM_ONE_CUSTOM_TOOL_SANDBOX=opensandbox
```

Then run `docker compose up -d`: the `opensandbox` service starts, and `xtm-one` and `xtm-one-worker` are recreated with the new value.

| In `.env` of xtm-docker | XTM One variable | What it sets |
| --- | --- | --- |
| `OPENSANDBOX_API_KEY` | `OPENSANDBOX_API_KEY` | The key XTM One sends to the server, and the server's own key. `init-env.sh` draws it; the server does not start without one |
| `XTM_ONE_OPENSANDBOX_NETWORK_ALLOW` | `OPENSANDBOX_NETWORK_ALLOW` | The domains the sandboxes may reach. Empty, they reach nothing |
| `CONTAINER_ENGINE_SOCKET` | None | The socket the server mounts, and XTM Composer too. `init-env.sh` sets the socket of the engine it runs on: `/var/run/docker.sock` for Docker, `/run/podman/podman.sock` for rootful Podman, `$XDG_RUNTIME_DIR/podman/podman.sock` for rootless Podman |

xtm-docker points XTM One to the server at `opensandbox:8090`. The containers the server starts publish their ports on the host, which XTM One reaches as `host.docker.internal`.

The image of each language is XTM One's `OPENSANDBOX_IMAGES`, as `language:image` pairs, which xtm-docker does not set. XTM One 1.261230.0 and 1.261231.0 default to the published `docker.io/xtmone/sandbox-python:0.15` and `docker.io/xtmone/sandbox-nodejs:0.15`; 1.261220.1 to 1.261228.1 defaulted to their `:0.13` tags, and 1.261216.1 to their `:0.10` tags. A deployment that pins the images in `OPENSANDBOX_IMAGES` keeps its tags at the upgrade: move them to `:0.15` with it. From 1.261203.0 to 1.261215.2, it defaulted to the `:0.9` tags of the same images, and so does 1.261207.3, the version xtm-docker runs. A value that names one language leaves the other on that default. The images are published for `linux/amd64` only: on an arm64 host, build them with `backend/sandbox/build-image.sh` of the XTM One repository, such as `build-image.sh docker.io/xtmone/sandbox-python:0.15`, and name the images you built in `OPENSANDBOX_IMAGES`. XTM One 1.261130.0 defaults to `sandbox-python:0.9` and `sandbox-nodejs:0.9`, the names of images built locally: to run it with OpenSandbox, set `OPENSANDBOX_IMAGES=python:docker.io/xtmone/sandbox-python:0.9,nodejs:docker.io/xtmone/sandbox-nodejs:0.9` in the `environment` of `xtm-one` and `xtm-one-worker` in `docker-compose.override.yml`. See [OpenSandbox](/reference/xtm-one/configuration/#opensandbox) in the reference for the other settings, among them those of Kubernetes. There, `OPENSANDBOX_DIRECT_FALLBACK_ENABLED`, `true` by default, lets a sandbox bound to a pool of pre-started pods (`OPENSANDBOX_K8S_POOL_NAMES`) start outside the pool when the pool has no pod to give or times out. `false` makes that sandbox fail to start instead, and no pod starts outside the pool. The variable changes nothing under Docker Compose.

## Install packages in the sandbox through a mirror

When XTM One runs its sandbox on OpenSandbox, the checks and services an agent runs in a workspace (`sandbox_run_command`, `sandbox_start_service`) run in containers of their own. By default, npm, Yarn, pip, uv, Poetry and Maven install there only the packages their images hold. To let them install others without opening the internet to those containers, run a read-only mirror of npm, PyPI and the Maven repositories and name it on both containers:

| Variable | Default | What it sets |
| --- | --- | --- |
| `SANDBOX_REGISTRY_MIRROR_URL` | None | The mirror, such as `http://registry-mirror:8080`. Its host joins the egress of the command and service containers, on top of `OPENSANDBOX_NETWORK_ALLOW`, and npm, Yarn, corepack, pip, uv, Poetry and Maven install from its `/npm/`, `/pypi/simple/` and `/maven/` paths. The code interpreter and custom tools never use it. An address that is not `http` or `https`, or that holds a user, a password, a query or a fragment, stops XTM One at start |

The module ships a mirror, `backend/sandbox/registry-mirror/nginx.conf`, for an unprivileged nginx (`nginxinc/nginx-unprivileged`) with the file mounted as `/etc/nginx/nginx.conf`, on port 8080. It answers only `GET` and `HEAD` on the packages of npm, PyPI and Maven and refuses every other path with `403`, so no one can publish or sign in through it. It drops the `Authorization` and `Cookie` headers, holds no credential, and rewrites the download links of the registries to itself. Its container needs DNS and egress on port 443 to `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org`, `repo.maven.apache.org` and `build.shibboleth.net`. It resolves them through the Kubernetes DNS, `kube-dns.kube-system.svc.cluster.local`: elsewhere, change its `resolver` line to the resolver of your network.

The mirror asks Maven Central first for every Maven file. Only when Central answers `404` does it ask the Shibboleth repository, `build.shibboleth.net/maven/releases`, which publishes the `org.opensaml` 5.x and `net.shibboleth` libraries that Central lacks. Any other error of Central comes back as it is. Maven in the sandbox sends every repository a `pom.xml` names to the mirror (`mirrorOf *`), and the mirror asks only the repositories its own file lists. A version that only Shibboleth holds is missing from the `maven-metadata.xml` of Central, so a version range does not find it: name the exact version. The file of XTM One 1.261228.1 sent Maven to Central only: a mirror you run from that copy lacks the Shibboleth route. Take the file of 1.261230.0 or later, and let the mirror's container reach `build.shibboleth.net`.

Keep the five registry hosts out of `OPENSANDBOX_NETWORK_ALLOW`, so that the mirror stays the only way to them. With xtm-docker, add the variable to `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - SANDBOX_REGISTRY_MIRROR_URL=http://registry-mirror:8080
  xtm-one-worker:
    environment:
      - SANDBOX_REGISTRY_MIRROR_URL=http://registry-mirror:8080
```

## Size the platform and the worker

| Variable | Default | What it sets |
| --- | --- | --- |
| `WEB_WORKERS` | `2` | The processes of `xtm-one` that serve the interface, the API and the chat. Raise it when many people chat at the same time: about twice the CPU cores plus one |
| `WORKER_CONCURRENCY` | `20` | The background jobs each worker container runs at once. Add worker replicas when jobs queue |
| `MAX_CONCURRENT_RUNS` | `10` | The assignment runs in parallel |
| `DB_POOL_SIZE`, `DB_MAX_OVERFLOW` | `15`, `10` | The PostgreSQL connections of each process |
| `BACKGROUND_WORK_IN_WORKER` | `true` | Where the CTEM passes and the scheduled syncs of the CTEM inventory, those of the **Configuration** page of :menu[CTEM > Inventory], run, on both containers. `true`: in the worker, off the processes that answer people; the web processes take them over only while no worker has signalled it is alive for 3 minutes. `false` keeps them in the web processes |
| `BACKGROUND_WORK_PROCESS` | `auto` | On `xtm-one-worker`: whether the worker runs that background work, and the recording of the signals the CTEM sources push, in child processes of its own, on other CPUs than its jobs. `auto` starts them when the container has a CPU limit above 1 CPU (XTM One rounds it up: `cpus: 1.5` counts as 2) on a host with 2 CPUs or more, and either no memory limit or one of 1.5 GiB or more. `on` always starts them, `off` never. Any other value reads as `auto` |
| `GC_WORKER_THAW_INTERVAL_SECONDS` | `0` | On `xtm-one-worker`: how often, in seconds, the worker and its child processes collect their whole memory again, which stops them while it lasts. The web processes keep `GC_THAW_INTERVAL_SECONDS` (`1800`). `0` collects it only when needed: near the container's memory limit, when the objects frozen out of garbage collection grow, and after long jobs. See [Keep the worker under its memory limit](#keep-the-worker-under-its-memory-limit) |
| `WORKER_CLAIM_RAMP_SECONDS` | `120` | For this many seconds after it starts, the worker claims assignment runs one slot first, then more as the time passes, up to all its slots. The runs a stopped worker left are then resumed a few at a time. `0` claims them all at once |

Every process opens its own pools: `DB_POOL_SIZE` plus `DB_MAX_OVERFLOW` connections, up to 10 more for the traces of agent runs, 4 for recording the signals of the CTEM sources (`CTEM_SIGNAL_INTAKE_DB_POOL_SIZE`) and, in a web process, 1 for the readiness check, so 40 with the defaults. Count every web process and every worker replica against `max_connections` of PostgreSQL, which xtm-docker sets to `200` for XTM One, OpenAEV and OpenCRQ together, OpenAEV taking up to 20 and OpenCRQ about 50 at peak. With the defaults, XTM One takes up to 119: 40 for each of its 2 web processes and 39 for its worker.

To add worker replicas, set `deploy.replicas` on `xtm-one-worker` in `docker-compose.override.yml`, and count each one in the connections.

xtm-docker sets no CPU limit on `xtm-one-worker`: under `auto`, the CTEM passes, the syncs and the recording of the signals run in the worker's own process, beside its jobs. A CPU limit moves them to child processes:

```yaml
services:
  xtm-one-worker:
    cpus: 2
    mem_limit: 4g
```

The worker then starts one child process for the CTEM passes and the syncs and, for the signals, one per CPU beyond the first, at least 1 and at most 4. It counts 512 MiB of the memory limit for each process, its own included, and starts fewer children for the signals when the limit holds no more. At start, it logs the plan in a line that starts with `Background work split across`, here 2 processes. Each child process opens its own pools: count it as one more process in the connections. A child that stops starts again after 5 seconds, then twice as long each time it stops within 5 minutes of its start, up to 5 minutes. While the child of the passes is down, the web processes take its work over within 3 minutes, as for a stopped worker.

When the event loop of a worker runs 1 second or more late, :menu[Administration > Platform Health] reports **Worker busy**, with the number of **Busy workers** and the longest **Event loop delay (seconds)**. The worker is alive, but its work waits behind a busy loop: its log names each stall of 1 second or more, in a warning that starts with `Event loop 'worker' stalled for`. Let the worker use more CPUs, through the child processes above, or add a replica.

To see what keeps a process busy, read the warning each process of XTM One logs once it has kept about one CPU core busy, 70 % or more, for 30 seconds or more. The process writes it when that stretch ends, after 10 seconds below that share. It starts with `Process of event loop 'worker' was busy for`, `'web'` on the web processes of `xtm-one`, `'background'` or `'background-inbox'` on the child processes of the worker. It gives how long the stretch lasted, the seconds of CPU it took, then, after `Most CPU:`, up to five works with the CPU seconds of each: the task the event loop ran, or the first calls of XTM One in a thread. Both the stall and busy warnings stop with `EVENT_LOOP_WATCHDOG_ENABLED=false`.

:::example[Send mail and serve the Grand Meridian intranet portal]
Grand Meridian Hotels shows XTM One in its intranet portal, `https://portal.grand-meridian.example`, and wants invitations to reach new members of the SOC. Marc Dupuis, of IT operations, reuses the mail relay that `.env` already gives OpenAEV, TLS mode included: `SMTP_USE_TLS` takes `SMTP_SSL_ENABLE` and `SMTP_STARTTLS` takes `SMTP_STARTTLS_ENABLE`. Without them, XTM One upgrades with STARTTLS and fails on a relay that speaks TLS from the start. He gives the four-core host one more web process per core, raises the connections of `pgsql` to match, and adds to `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - SMTP_HOSTNAME=${SMTP_HOST}
      - SMTP_PORT=${SMTP_PORT}
      - SMTP_USERNAME=${SMTP_USERNAME}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
      - SMTP_USE_TLS=${SMTP_SSL_ENABLE}
      - SMTP_STARTTLS=${SMTP_STARTTLS_ENABLE}
      - SMTP_FROM=xtm-one@grand-meridian.example
      - SMTP_FROM_NAME=XTM One
      - CONTENT_SECURITY_POLICY_MODE=enforce
      - CONTENT_SECURITY_POLICY_FRAME_ANCESTORS=https://portal.grand-meridian.example
      - WEB_WORKERS=4
  xtm-one-worker:
    environment:
      - SMTP_HOSTNAME=${SMTP_HOST}
      - SMTP_PORT=${SMTP_PORT}
      - SMTP_USERNAME=${SMTP_USERNAME}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
      - SMTP_USE_TLS=${SMTP_SSL_ENABLE}
      - SMTP_STARTTLS=${SMTP_STARTTLS_ENABLE}
      - SMTP_FROM=xtm-one@grand-meridian.example
      - SMTP_FROM_NAME=XTM One
  pgsql:
    command: ["postgres", "-c", "max_connections=300"]
```

With 4 web processes and one worker, XTM One takes up to 199 connections, OpenAEV 20 and OpenCRQ about 50: about 270, above the `200` xtm-docker sets, so `max_connections` goes to `300`; a lower `DB_POOL_SIZE` is the other way. After `docker compose up -d`, Hélène Marchetti invites Paul Garnier from **Administration** > **Users and groups**, and his invitation arrives from `XTM One <xtm-one@grand-meridian.example>`.
:::

## Keep the worker under its memory limit

The worker of XTM One claims background jobs and assignment runs whatever its memory: it never pauses to stay under its container's limit. Each `xtm-one-worker` container needs 4 GB of RAM or more. Above that minimum, two settings decide the memory it needs, the container's memory limit and `WORKER_CONCURRENCY`, the jobs it runs at once. Size them together, and lower `WORKER_CONCURRENCY` rather than let the container reach its limit. The claim ramp of `WORKER_CLAIM_RAMP_SECONDS` still spreads the assignment runs a worker claims in the first 2 minutes after its start, with or without a limit: see [Size the platform and the worker](#size-the-platform-and-the-worker).

The worker reads its container's memory limit from the cgroup, and counts the memory the container uses without the file cache the kernel can reclaim. Every 30 seconds, it records in Redis the share of the limit in use. When that share stays at 80 % or more for 10 minutes, :menu[Administration > Platform Health] reports **Worker memory high**, with the number of **Workers**, the highest **Memory used (%)** and how long it has been **High for**. Without a memory limit, the worker records no share and the check never reports: xtm-docker sets none on `xtm-one-worker`.

A worker container killed at its limit stops without its shutdown step. At its next start, the worker logs `stopped without its shutdown step (OOMKilled or killed)`, with the share of memory it last reported. It recognizes its previous container by its host name, `HOSTNAME`, which a container keeps when Docker or Kubernetes restarts it. Platform Health then reports **Worker restarting**, on more than 3 starts in an hour or on one such stop. An assignment run of the last day that no worker started in time, or that restarts lost, and that nothing queued again, is listed under **Runs lost before start**, where an administrator can re-run it. See [Review what Platform Health finds and proposes for your agents](/xtm-one/administer/platform-health/). For both memory findings, give the worker a higher memory limit or a lower `WORKER_CONCURRENCY`, and read its memory for a leak.

To follow the memory of each process over time, read the line every process of XTM One logs at the `info` level, the level of `XTM_ONE_LOG_LEVEL` in `.env.sample`, 10 minutes after it starts and then every 10 minutes, whatever its use. It starts with `Garbage collection policy 'worker': memory sample` on the worker and its child processes, and with `'web'` on the web processes of `xtm-one`. It gives the minutes since the process started, the resident memory of the process itself, the memory blocks its Python interpreter holds, the number of objects it has frozen out of garbage collection, and the memory of the container against its limit, `unknown` without a limit. The container counts the worker and its child processes together; the resident memory tells which one holds it. Blocks that grow with the resident memory, line after line, point to objects that stay alive.

Under a memory limit, a process whose container reaches 85 % of the limit can collect its whole memory again, at most every 2 minutes. With `GC_WORKER_THAW_INTERVAL_SECONDS` at `0`, the worker and its child processes also collect it in three more cases, with or without a limit:

- **Growth.** The objects the process froze out of garbage collection outnumber the fewest a whole collection left by half, and by 1,000,000 or more. It counts them at most every minute.
- **Job end.** A long job, one that ran 60 seconds or more, has just ended, and the frozen objects are past that same mark. The long jobs are the scheduled syncs of the CTEM inventory, set on the **Configuration** page of :menu[CTEM > Inventory], and the daily sync of each vulnerability scanner, such as Tenable or Qualys.
- **Job memory.** 15 minutes after its last long job ended, the process holds 512 MiB more than before its long jobs. It logs both figures either way, in a line that starts with `Garbage collection policy 'worker': process resident`.

After a memory or growth collection, at most every 15 minutes, and after every job end or job memory collection, the process counts its live objects by type. It logs a line that starts with `Garbage collection policy 'worker': heap census after a`, followed by the reason: `memory`, `growth`, `job end` or `job memory`. The line gives the time the count took, the resident memory of the process, the objects tracked and the interpreter's blocks. Then come the 20 most numerous types after `largest types:`, each with its count. Without a memory limit, as in xtm-docker, the worker still collects and counts after growth and long jobs; only the memory collection never runs.

The memory a process frees stays in the heaps of its C library, counted in its resident memory, until the process gives it back to the system. A resident memory that grows, line after line, over interpreter blocks that stay flat is that memory. Every process gives it back after each collection of the cases above. A process that never collects its whole memory on a schedule also gives it back every 10 minutes: the worker and its child processes, with `GC_WORKER_THAW_INTERVAL_SECONDS` at `0`, its default and the value of xtm-docker. The web processes, which collect on the schedule of `GC_THAW_INTERVAL_SECONDS`, give it back only after a collection their memory limit triggers, so never without a limit. Each time memory goes back, the process logs a line at the `info` level that starts with `Garbage collection policy 'worker': freed memory given back to the system`, with the seconds it took, why (`periodic`, `after a memory collection`, `after a growth collection`, `after a job end collection` or `after a job memory collection`), and its resident memory before and after.

These lines, and the memory given back, stop with `GC_POLICY_ENABLED=false`, which leaves garbage collection to Python's defaults.

XTM One no longer reads `WORKER_MEMORY_SOFT_LIMIT_PERCENT` and `WORKER_MEMORY_RESUME_PERCENT`, which paused the worker in earlier versions: remove them from `docker-compose.override.yml`.

xtm-docker does not enforce the 4 GB minimum: leave each worker that much of the host's RAM. To give `xtm-one-worker` a memory limit in xtm-docker, set 4 GB or more in `docker-compose.override.yml`, then run `docker compose up -d`:

```yaml
services:
  xtm-one-worker:
    mem_limit: 4g
```

With this limit, Platform Health reports **Worker memory high** once the worker has used 3.2 GiB or more for 10 minutes, and the worker keeps taking work all the while.

## Where the data is

| Data | Where, in xtm-docker |
| --- | --- |
| Agents, conversations, knowledge base chunks and their vectors, assignments, traces, settings, and the encrypted credentials | The `xtm_one` database of `pgsql`, in the `pgdata` volume |
| Uploaded documents, chat attachments, generated reports and decks, large trace payloads | The `xtm-one-files` bucket of `rustfs`, in the `s3data` volume |
| Queued jobs, the state of running chats, rate limits | Redis, in the `redisdata` volume. Working state: XTM One rebuilds it |

Back them up with the rest of the stack, together with `.env`: without the same `XTM_ONE_SECRET_KEY`, a restored XTM One cannot read the credentials it stores. See [Back up and restore](/deploy/operate/backup/).

## What's next

- [XTM One configuration](/reference/xtm-one/configuration/), every variable with its default.
- [Monitor and troubleshoot XTM One](/deploy/operate/xtm-one/), for the metrics and the logs.
- [Set up the platform in Settings](/xtm-one/administer/settings/), for what administrators set on screen.
- [Connect the modules to each other](/deploy/configure/connect-modules/).
