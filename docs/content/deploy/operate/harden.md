---
title: Harden the deployment
description: Close the shared services of the XTM stack to the network, protect the health keys, limit who gets an OpenCRQ account, and tighten the security settings of XTM One, OpenCTI and OpenAEV.
doc_type: how-to
products:
  - opencti
  - openaev
  - opencrq
  - xtm-one
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/advanced/rate-limiting/
  - opencti:/deployment/advanced/security-configuration/
---

The XTM stack starts with settings that make a first deployment easy, not with the strictest ones. This page lists what to tighten before production: the shared services the Docker deployment publishes, the health keys, who can create an account in XTM One, how OpenCRQ protects its sessions, the stdio MCP servers XTM One may start, the MCP clients that sign in to XTM One and its other security switches, the security settings of OpenCTI, and the rate limits, sessions, live update streams, archive imports and hostname resolution of OpenAEV, each with its key, its default and the value to choose.

::diagram{id=deploy-operate-harden}

## Before you start

- A deployment that works: see [Install with Docker Compose](/deploy/install/docker-compose/).
- Every password, token and key of `.env` replaced with a random value, as in the [Quick start](/deploy/quick-start/).
- The platforms published over TLS, behind a reverse proxy: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

In xtm-docker, the platforms take their settings from `docker-compose.yml`. Put your changes in `docker-compose.override.yml`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes, then apply them with `docker compose up -d`.

## Close Elasticsearch and Redis to the network

xtm-docker publishes the ports of Elasticsearch, Redis, RabbitMQ and the S3 storage on every interface of the host; PostgreSQL stays on the Docker network. Two of them have no authentication: Elasticsearch, on port 9200, runs with `xpack.security.enabled=false`, and Redis, on port 6379, has no password. Anyone who reaches these ports reads and changes all the data. The platforms reach them on the Docker network, so the published ports are not needed.

:::steps
1. Remove the published ports in `docker-compose.override.yml`. If the file already has `ports` for these services, replace them. The `!reset` tag needs Docker Compose 2.24 or later.

   ```yaml
   services:
     elasticsearch:
       ports: !reset []
     redis:
       ports: !reset []
   ```

2. Recreate the two services.

   ```bash
   docker compose up -d elasticsearch redis
   ```

   :::verify
   ```bash
   docker compose ps --format '{{.Service}} {{.Ports}}' | grep -E '^(elasticsearch|redis) '
   ```
   No line shows a `0.0.0.0:` mapping.
   :::
:::

RabbitMQ (5672, and 15672 for its management interface) and S3 storage (9000) are protected by the user and password of `.env`. Integrations that run outside the host connect to RabbitMQ: if you have none, restrict these ports with the firewall of the host.

## Protect the health keys

The health endpoints of OpenCTI and OpenAEV answer only with their key; those of XTM One and OpenCRQ need none. See [Check that the platforms are healthy](/deploy/operate/health-probes/).

- OpenCTI refuses every call while its key is empty or `ChangeMe`. Keep a random `OPENCTI_HEALTHCHECK_ACCESS_KEY`, and do not set it to `public` on a network you do not trust.
- OpenAEV accepts its default key, `ChangeMe`, which is also the value of `OPENAEV_HEALTHCHECK_KEY` in the `.env.sample` of xtm-docker: a `.env` copied from it by hand keeps it. Keep the random value that the `init` command of [Install with Docker Compose](/deploy/install/docker-compose/) draws, or set your own. Without `OPENAEV_HEALTHCHECK_KEY` in `.env`, OpenAEV gets an empty key, and an empty key refuses every call, the healthcheck of xtm-docker included.

## Limit who gets an OpenCRQ account

OpenCRQ signs its users in through XTM One. At their first sign-in, an XTM One user takes the account an administrator already added with their email, or gets a new one. Only an account tied to another XTM One user with the same email refuses them. A user who is a member of no tenant and of no platform group gets an account too, and reads **You don't have access to OpenCRQ yet** until an administrator adds them. Only XTM One's platform administrator, OpenCRQ's super administrator, gets in while a member of nothing. While nobody is a member of any tenant or platform group, such a user reads **Nobody has access to OpenCRQ yet** instead, which tells them to sign in with XTM One's platform administrator account and add the team from :menu[Settings > Security > Users] with **Add members**: see [Sign in to OpenCRQ](/deploy/configure/opencrq/#sign-in-to-opencrq). Who can sign in to OpenCRQ is therefore who can get an XTM One account.

In XTM One, keep **Local Registration** off, or limit new accounts to your domains with **Allowed email domains**, and do the same for the **On-the-fly user creation** of each single sign-on method. See [Decide who gets an account](/xtm-one/administer/sso/#decide-who-gets-an-account) in XTM One.

### Single sign-on in XTM One :ee[]

Without the Enterprise Edition, XTM One offers no identity provider and turns password sign-in on, and **Local Registration** stays on only where password sign-in and **Local Registration** were both on. **Allowed email domains** still apply: they then limit who gets an account. See [Single sign-on without the Enterprise Edition](/xtm-one/administer/sso/#single-sign-on-without-the-enterprise-edition).

## Protect OpenCRQ sessions

OpenCRQ keeps the session of a signed-in user in its `app::auth_session` cookie, and no setting changes how. Your part is to serve OpenCRQ over HTTPS and to leave its response headers as they are.

- **`HttpOnly`, and `Secure` in production.** Scripts in the page cannot read the cookie, and browsers send it over HTTPS only. Over plain HTTP, they keep it on `localhost` or a loopback address such as `127.0.0.1` only: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).
- **`SameSite=Lax`.** Browsers send the cookie with the requests of OpenCRQ's own pages, and when a link of another site opens OpenCRQ. They leave it out of the requests a page of another site sends in the background, such as a form it posts.
- **It expires with its session.** A session opened through XTM One lasts one hour from that sign-in, and the cookie expires at the same time, even in a browser that stays open. Only a new sign-in through XTM One renews it: see [When XTM One is down](/deploy/configure/opencrq/#when-xtm-one-is-down).
- **Mutations in JSON only.** OpenCRQ refuses a tRPC mutation whose body is not `application/json`, with `A mutation body must be application/json`.
- **No copy of the API's answers.** The responses of `/trpc` and `/api/` carry `Cache-Control: no-store`, unless a route sets its own, such as the map tiles. Keep your reverse proxy from caching them or replacing the header: they hold your tenants' data.

:::example[Check the session cookie of Example CERT's OpenCRQ]
Example CERT publishes OpenCRQ at `https://opencrq.example.com`, behind its reverse proxy. After a sign-in through XTM One, the browser's developer tools show the `app::auth_session` cookie with **HttpOnly**, **Secure** and **SameSite** `Lax`, and an expiry one hour after the sign-in. The headers of a `/trpc` response in the network tab show `cache-control: no-store`: the reverse proxy passes it through.
:::

## Keep stdio MCP servers off in XTM One

A stdio MCP server is a command that XTM One starts as a process inside its own container, the platform's or the worker's, to give an AI agent its tools. `DISABLE_STDIO_MCP_SERVERS`, `true` by default and not set by xtm-docker, keeps XTM One from starting any of them, the saved ones included. Streamable HTTP and SSE servers, which XTM One reaches over the network, are not affected.

While it is `true`, creating a stdio server, or switching a server to stdio, is refused. Testing a saved one, or refreshing its tools, fails with the message `Cannot start MCP server: stdio MCP servers are disabled on this platform. Use a Streamable HTTP or SSE server instead.`, and XTM One logs it at the `WARNING` level with `Refused to start stdio MCP server` and the server's name and id. In a chat or a run, XTM One leaves a saved stdio server out without starting it: the agent works without its tools and is told the server is disabled on this platform, and the log shows only an `INFO` line, `left out: stdio MCP servers are disabled`.

The variable is read from the environment only: no field of **Settings** changes it. Keep it unset. If your agents need a stdio server, set it to `false` on both services of XTM One in `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - DISABLE_STDIO_MCP_SERVERS=false
  xtm-one-worker:
    environment:
      - DISABLE_STDIO_MCP_SERVERS=false
```

### Keep stdio MCP servers to administrators

Where XTM One runs stdio servers, `STDIO_MCP_SERVERS_ADMIN_ONLY`, `false` by default, keeps them to administrators: anyone who may add an MCP server may otherwise add a stdio one, which runs a command of their choice in the container. The variable is read from the environment only, and xtm-docker does not set it. Once it is `true`, only an administrator adds or imports a stdio server, by the form, an import, a copy from the catalog, an agent bundle or the agent builder. Only an administrator changes the transport, command, arguments or environment of a stdio server.

Anyone else gets `422` with `only administrators can add a stdio MCP server or change what it runs on this platform. Use a Streamable HTTP or SSE server instead.` They can still rename and share their stdio servers. The stdio servers already saved keep running, whoever owns them: the **Security audit**, in **Administration** > **Settings** > **Access and security**, names those owned by people who are not administrators, for you to review. Set it on both services, next to `DISABLE_STDIO_MCP_SERVERS`:

```yaml
services:
  xtm-one:
    environment:
      - DISABLE_STDIO_MCP_SERVERS=false
      - STDIO_MCP_SERVERS_ADMIN_ONLY=true
  xtm-one-worker:
    environment:
      - DISABLE_STDIO_MCP_SERVERS=false
      - STDIO_MCP_SERVERS_ADMIN_ONLY=true
```

See [Security switches](/reference/xtm-one/configuration/#security-switches) for the other switches of XTM One.

## Tighten XTM One

XTM One leaves off by default the security switches that can stop what already works: an MCP client that must sign in again, a flow step that fails, a password reset refused. xtm-docker sets none of them. Turn on those that fit your deployment, once you have checked what each one stops. The **Controls** view of the **Security audit**, in **Administration** > **Settings** > **Access and security**, shows each of them as **Enforced** or **Off**, with what turning it on changes.

### Limit the MCP clients that sign in to XTM One

An MCP client, such as Claude Desktop, Cursor or another XTM One, connects to the MCP endpoints of XTM One with a personal API key, or signs in with OAuth on behalf of a person. Four options of **Security options**, in **Administration** > **Settings** > **Access and security**, decide how far an OAuth sign-in goes. Each one has its environment variable: once set, the variable wins and locks the field.

| Option | Variable | Default | When it is on |
| --- | --- | --- | --- |
| **MCP client self-registration** | `MCP_DCR_ENABLED` | `false` | A client registers itself at `POST /mcp/oauth/register`, without authentication, before it signs in. Off, the endpoint answers `403`, the server metadata no longer advertises it, and the clients registered before keep working. An administrator still registers a client by hand, whatever this option |
| **End MCP client access on a password change** | `MCP_END_ACCESS_ON_PASSWORD_CHANGE` | `false` | A password change or reset ends the access of every MCP client the person authorized before: each client asks for authorization again. API keys keep working |
| **90-day limit for registered MCP clients** | `MCP_REGISTERED_CLIENT_ACCESS_LIMIT` | `false` | A registered client, one that registered itself or one an administrator registered by hand, asks for authorization again 90 days after the last one, as a client with a metadata document already does, and an older access ends at its next refresh. Off, such a client keeps its access while it renews it at least every 30 days |
| **Require MCP clients to name their server** | `MCP_REQUIRE_RESOURCE` | `false` | An authorization without the `resource` parameter (RFC 8707) is refused, and so is an access given without one. Off, such an access is accepted by every MCP server of the platform, within the person's own rights |

Keep self-registration off. claude.ai, Claude Code and VS Code sign in without it, with a client metadata document (`MCP_CIMD_ENABLED`, `true` by default). XTM One accepts a metadata document whose client can sign in without a secret: its `token_endpoint_auth_method` is `none`, or `none` is among its `token_endpoint_auth_methods_supported`, such as a client that prefers `private_key_jwt` and also allows `none`, or it names no method at all. Such a client signs in with Proof Key for Code Exchange (PKCE) alone: XTM One never fetches its keys, and reads no `client_assertion` at its token endpoint. Another client, such as Claude Desktop or Cursor, connects with a personal API key that has the **MCP endpoints** surface, created in **My Profile** > **API Keys**. A client that tries to register gets `403` with `Dynamic client registration is disabled on this platform. Connect with a personal API key, or ask an administrator to register this client by hand in Settings > Access and security > MCP clients, or to turn on "MCP client self-registration" (MCP_DCR_ENABLED) in Settings > Access and security > Security options.`

Turn on the three other options once your clients allow it: with **Require MCP clients to name their server**, an older client that does not send `resource` can no longer sign in, and needs an API key. See [MCP OAuth](/reference/xtm-one/configuration/#mcp-oauth) for the other keys of the MCP sign-in.

### Register an MCP client by hand in XTM One

An MCP client that signs in with OAuth, asks for a client ID and has no metadata document gets one from an administrator, with self-registration off. Each client registered by hand has the name and the redirect URIs the administrator gave it: the consent page shows that an administrator of the platform registered it, and where the authorization goes. It is a public client, with no client secret: PKCE protects its sign-in.

:::steps
1. In **Administration** > **Settings** > **Access and security**, open **MCP clients**, then click **Register a client**.
2. In **Name**, type the name people know the application by: they read it on the authorization page and in their authorized applications.
3. In **Redirect URIs**, paste each address the application sends people back to, and press Enter after each one: up to 10 addresses, each one over `https://`, or `http://` for `localhost`, without a `#` part. `http://localhost` without a port accepts any port.
4. Click **Register**, then copy the **Client ID** and paste it in the application. Leave its client secret empty.
:::

The list of **MCP clients** shows every client registered by hand, and those that registered themselves while self-registration was on, with **Registered by**, the **Redirect URIs** and the **Last authorization** the audit log still holds. A client with a metadata document, or one that uses an API key, is not listed. **Remove** ends a client for everyone: it can no longer sign anyone in, and the access people gave it ends within an hour. The audit log records each registration and removal, with `Registered the MCP client` or `Removed the MCP client` and the client ID.

Another XTM One of this version that connects to this one presents its own client metadata document, while this one accepts metadata documents and the other's `BASE_URL` is served over HTTPS at a public address: see [Let XTM One get its own client from remote MCP servers](#let-xtm-one-get-its-own-client-from-remote-mcp-servers). Otherwise, register it by hand with its callback, `/api/oauth/callback` under its `BASE_URL`, and enter the client ID in the settings of that MCP server on the other XTM One.

:::example[Register Example CERT's automation server]
Example CERT's n8n, at `https://n8n.example.com`, calls the MCP endpoints of XTM One with OAuth and asks for a client ID. Self-registration stays off. The administrator registers it with **Name** `n8n production` and the **Redirect URIs** `https://n8n.example.com/rest/oauth2-credential/callback`, then pastes the client ID into the n8n credential and leaves its secret empty. The first analyst who connects n8n sees the consent page name `n8n production`, registered by an administrator, with the authorization sent to `n8n.example.com`.
:::

### Let XTM One get its own client from remote MCP servers

When an agent's MCP server signs in with OAuth and no client ID is configured, XTM One gets a client by itself. It presents its own client metadata document, `/api/oauth/client-metadata.json` under its `BASE_URL`, to a server that accepts one, and otherwise registers itself with the server. **Automatic MCP OAuth client registration**, in **Security options** (`MCP_OUTBOUND_DCR_ENABLED`, `true` by default, not set by xtm-docker), allows both. Off, connecting such a server needs a client ID entered by hand: one created on the remote server, or, where the server accepts metadata documents, the address of XTM One's own document.

The metadata document answers without authentication, and only while `BASE_URL` is served over HTTPS: otherwise it answers `404`. XTM One presents it only when it reads it back itself, over HTTPS at a public address. If your reverse proxy filters paths, let this one through: otherwise XTM One registers itself with the servers that allow it, and needs a client ID created by hand on the others. See [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

### Restrict URLs, flows and password resets in XTM One

Three security switches of XTM One that keep URLs, flows and password resets in bounds are read from the environment only, like `DISABLE_STDIO_MCP_SERVERS`: no field of **Settings** changes them. Set them on both services of XTM One.

| Variable | Default | When it is `true` |
| --- | --- | --- |
| `USER_URLS_PUBLIC_ONLY` | `false` | The website sources of knowledge bases, and the skills fetched from a URL, reach public addresses only. A source on a private network or on the platform's own host no longer syncs, and such a skill is no longer fetched or refreshed; the pages already synced and the skill's last content stay. Each refused connection is logged at the `WARNING` level, `Refused to connect to`, with the host, its address and the kind of address; through an outbound proxy, the line reads `Refused to send a request for` instead |
| `FLOW_TARGETS_OWNER_REACH_STRICT` | `false` | A flow step that runs an agent or triggers an assignment fails when the flow's owner cannot see that agent or assignment, also in a flow that ran before. The flows of an administrator and the company-managed flows reach every agent and assignment. Off, the step runs, saving the flow warns, and the **Security audit** lists the active flows concerned |
| `PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN` | `false` | While **Allow email & password login**, under **Local Authentication**, is off, no password is reset by a link. **Forgot password?** sends nothing, an administrator gets `Local authentication is disabled, and this deployment refuses password resets while it is.`, and a link already sent is refused with `403`, the bootstrap administrator's included. The link works again once password sign-in is back on. Off, a reset link works either way, and the **Security audit** warns |

A cloud metadata address stays refused to the knowledge bases and skills whatever the value of `USER_URLS_PUBLIC_ONLY`. Before you set `PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN`, keep an administrator who signs in through single sign-on: nobody else can reset the bootstrap administrator's password while password sign-in is off. See [Single sign-on in XTM One](#single-sign-on-in-xtm-one).

:::example[Tighten Example CERT's XTM One]
Example CERT's analysts sign in through Microsoft Entra ID, with password sign-in off, and connect Claude Code to XTM One. Its knowledge bases read public websites only. The platform engineer keeps self-registration off and adds to `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - MCP_END_ACCESS_ON_PASSWORD_CHANGE=true
      - USER_URLS_PUBLIC_ONLY=true
      - FLOW_TARGETS_OWNER_REACH_STRICT=true
      - PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN=true
  xtm-one-worker:
    environment:
      - MCP_END_ACCESS_ON_PASSWORD_CHANGE=true
      - USER_URLS_PUBLIC_ONLY=true
      - FLOW_TARGETS_OWNER_REACH_STRICT=true
      - PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN=true
```

After `docker compose up -d xtm-one xtm-one-worker`, **End MCP client access on a password change** shows locked in **Security options**, and the **Controls** view of the **Security audit** shows the four switches **Enforced**. A source that points to `wiki.example.internal` no longer syncs, and the log names it.
:::

## Tighten OpenCTI

The settings below are keys of the OpenCTI configuration. Each one has an environment variable: the key in capitals, with `__` between its levels, such as `APP__SESSION_TIMEOUT` for `app:session_timeout`. Give a list as a JSON array.

```yaml
services:
  opencti:
    environment:
      - APP__SESSION_TIMEOUT=900000
      - 'APP__RATE_PROTECTION__IP_SKIP_RANGES=["10.0.0.0/8"]'
```

### Rate limiting

OpenCTI limits the number of HTTP requests each client can send in a time window, GraphQL included, before any session handling. A client over the limit gets `429 Too Many Requests` until the window ends. Use it when nothing in front of the platform limits the rate already.

:::only{opencti=">=7.260811"}
A client is an IP address with a `User-Agent` header: two user agents behind the same IP address have their own limits. An IPv6 address counts by its `/56` network.
:::

:::only{opencti="<7.260811"}
A client is an IP address.
:::

| Key | Default | What it does |
| --- | --- | --- |
| `app:rate_protection:max_requests` | `10000` | Requests a client may send in the window. `0` refuses every request: it does not turn the limiter off. To exempt clients, use the skip lists |
| `app:rate_protection:time_window` | `1` | Length of the window, in seconds. Below `1`, one second |
| `app:rate_protection:ip_skip_list` | `[]` | IP addresses never limited, as exact addresses |

:::only{opencti=">=7.260811"}
| Key | Default | What it does |
| --- | --- | --- |
| `app:rate_protection:ip_skip_ranges` | `[]` | Ranges never limited, in CIDR notation, IPv4 or IPv6, such as `10.0.0.0/8` or `fd00::/8`. A single address works too |
| `app:rate_protection:user_agent_skip_prefixes` | `[]` | User agents never limited: a request whose `User-Agent` starts with one of these values, ignoring case |

A request is not limited when it matches any of the three lists. For example, 5,000 requests per 10 seconds for each client, except the private networks and the browsers, whose user agent starts with `Mozilla`:

```yaml
- APP__RATE_PROTECTION__MAX_REQUESTS=5000
- APP__RATE_PROTECTION__TIME_WINDOW=10
- 'APP__RATE_PROTECTION__IP_SKIP_RANGES=["10.0.0.0/8","192.168.0.0/16"]'
- 'APP__RATE_PROTECTION__USER_AGENT_SKIP_PREFIXES=["Mozilla"]'
```
:::

:::only{opencti=">=7.261119"}
Unset, `app:rate_protection:max_requests` and `app:rate_protection:time_window` follow `app:http:secure_by_default`: 30,000 requests per 60 seconds when it is `true`. See [Secure HTTP defaults](#secure-http-defaults).
:::

Behind a reverse proxy, OpenCTI limits each client by the address in the proxy's `X-Forwarded-For` header only when it trusts the proxy.

:::only{opencti="<7.261207"}
Loopback, link-local and private addresses are trusted.
:::

:::only{opencti=">=7.260811 <7.261207"}
Add the address of a proxy outside these ranges to `trust_proxy_addresses`.
:::

:::only{opencti=">=7.261207"}
`trust_proxy_addresses` and `app:http:trust_only_listed_proxies` decide which proxies OpenCTI trusts: see [Trust only your reverse proxies](#trust-only-your-reverse-proxies).
:::

:::::only{opencti=">=7.261207"}
### Trust only your reverse proxies

OpenCTI takes the client IP address from `X-Forwarded-For`, and the protocol and host from `X-Forwarded-Proto` and `X-Forwarded-Host`, only from a proxy it trusts. The client address is what the [rate limiting](#rate-limiting), the **IP access allow list** of [Authentications](/opencti/administer/authentications/) and the activity and audit logs use. When `app:base_url` is not set, OpenCTI also builds its own links from the protocol and host. A trusted address can write these headers: trust only your reverse proxies.

| Key | Default | What it does |
| --- | --- | --- |
| `trust_proxy_addresses` (`TRUST_PROXY_ADDRESSES`) | `[]` | Your reverse proxies: IP addresses, CIDR ranges, or the names `loopback`, `linklocal` and `uniquelocal`. A JSON array, or a comma-separated string such as `10.20.0.5,10.20.1.0/24` |
| `app:http:trust_only_listed_proxies` (`APP__HTTP__TRUST_ONLY_LISTED_PROXIES`) | The value of `app:http:secure_by_default`, `false` by default | `false`: OpenCTI trusts loopback, every link-local and private address, and the listed proxies. `true`: only loopback and the listed proxies |

An entry of `trust_proxy_addresses` that is none of these stops OpenCTI at start, with `[OPENCTI] Trusted proxies configuration is invalid` and the cause `Invalid trust_proxy_addresses: each entry must be an IP address, a CIDR range, loopback, linklocal or uniquelocal`.

While `app:http:trust_only_listed_proxies` is `false`, OpenCTI logs a warning at each start, and a later version turns it on by default. It also logs `[HTTP] An address that is not listed in trust_proxy_addresses sets the client IP address, protocol or host` for each link-local or private address that sets these headers without being listed, with that address in `proxy_address`. Each address is logged at most once an hour, and at most 1,000 addresses an hour. xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides these warnings: set it to `warn` while you look for your proxies.

::::steps
1. Read the `proxy_address` of each `[HTTP] An address that is not listed` warning, and keep the addresses of your reverse proxies. Do not list an address that every client comes through, such as a Kubernetes node, or the gateway of a Docker bridge network while OpenCTI's port is published on every interface: every client could then choose its IP address again. With OpenCTI published on `127.0.0.1` only, the gateway carries only the requests of the host: list it as [Let OpenCTI trust the proxy](/deploy/install/reverse-proxy/#let-opencti-trust-the-proxy) describes.
2. List your proxies in `TRUST_PROXY_ADDRESSES`, then trust only them:

   ```yaml
   - TRUST_PROXY_ADDRESSES=10.20.0.5
   - APP__HTTP__TRUST_ONLY_LISTED_PROXIES=true
   ```

3. Apply the change with `docker compose up -d`.

   :::verify
   ```bash
   docker compose logs opencti | grep 'accepted from every link-local and private address'
   ```
   With the logs at `warn`, no line appears after the restart: OpenCTI trusts only loopback and your listed proxies.
   :::
::::

Here the Nginx of `10.20.0.5` gives the client address of each request, and OpenCTI ignores these headers from every other address but loopback.
:::::

### GraphQL query limits

The rate limiter counts HTTP requests, but one GraphQL request can hold many operations. OpenCTI checks each GraphQL document before it runs it, with two protections.

The batching protection is always on. It limits how many times one request calls the same query or mutation through aliases, a way to guess passwords or overload the platform in a single HTTP request. The login mutation is always limited to one call.

| Key | Default | What it does |
| --- | --- | --- |
| `app:graphql:batching_protection:query_default` | `2` | Calls of the same query in one request |
| `app:graphql:batching_protection:query_subtypes` | `4` | Calls of the `subTypes` query, which the interface sends several times |
| `app:graphql:batching_protection:mutation_default` | `1` | Calls of the same mutation in one request |

The armor protection is off by default: `app:graphql:armor_protection:disabled` is `true`. Once on, it refuses a document that goes over one of its limits, and stops suggesting field names in the error of a wrong query: these suggestions help an attacker map the API.

| Key | Default | What it does |
| --- | --- | --- |
| `app:graphql:armor_protection:disabled` | `true` | Set to `false` to turn the armor protection on |
| `app:graphql:armor_protection:max_depth` | `20` | Nesting depth of a document |
| `app:graphql:armor_protection:max_directives` | `20` | Directives in a document |
| `app:graphql:armor_protection:max_tokens` | `100000` | GraphQL tokens in a document |
| `app:graphql:armor_protection:cost_limit` | `50000000` | Computed cost of a document |
| `app:graphql:armor_protection:block_field_suggestion` | `true` | Hides the field suggestions |

:::only{opencti="<7.260811"}
In this version, `app:graphql:armor_protection:cost_limit` defaults to `3000000`.
:::

Turn it on in a staging platform first, and check that the screens and the integrations you use still work: a limit set too low refuses their queries.

```yaml
- APP__GRAPHQL__ARMOR_PROTECTION__DISABLED=false
- APP__GRAPHQL__ARMOR_PROTECTION__MAX_DEPTH=20
- APP__GRAPHQL__ARMOR_PROTECTION__BLOCK_FIELD_SUGGESTION=true
```

::::only{opencti=">=7.261109"}
### Secure GraphQL defaults

`app:graphql:secure_by_default` (`APP__GRAPHQL__SECURE_BY_DEFAULT`) turns on, in one setting, the GraphQL protections you have not set yourself:

| When `app:graphql:secure_by_default` is `true` | Overridden by |
| --- | --- |
| The armor protection is on | `app:graphql:armor_protection:disabled` |
| The [GraphQL playground](#graphql-playground) is off, and introspection with it | `app:graphql:playground:enabled` |
| The WebSocket endpoint accepts subscriptions only, the operations the interface sends there; a query or a mutation sent over WebSocket gets `Only subscriptions are allowed over WebSocket` | |

:::only{opencti=">=7.261210"}
| When `app:graphql:secure_by_default` is `true` | Overridden by |
| --- | --- |
| The [cross-site request forgery prevention](#cross-site-request-forgery-prevention) is on: file uploads without one of its headers are refused | `app:graphql:csrf_prevention:enabled` |
:::

It is `false` by default, and OpenCTI logs a warning at each start while it is: `GraphQL secure defaults are disabled for the protections that do not set their own option`. A later version turns it on by default. Turn it on in a staging platform first, then in production, and set the other keys only where you need an exception:

```yaml
- APP__GRAPHQL__SECURE_BY_DEFAULT=true
- APP__GRAPHQL__PLAYGROUND__ENABLED=true
```

Here the armor protection is on and WebSocket carries only subscriptions, while the playground stays available to your analysts.

:::only{opencti=">=7.261210"}
The secure GraphQL defaults also turn on the cross-site request forgery prevention, which refuses the file uploads of older clients. Check your connectors and scripts first, as [Cross-site request forgery prevention](#cross-site-request-forgery-prevention) describes.
:::
::::

:::only{opencti=">=7.261210"}
### Cross-site request forgery prevention

The GraphQL cross-site request forgery (CSRF) prevention protects your users from another website that makes their browser send a request to OpenCTI with their session cookie. A browser sends such a request without asking OpenCTI first only when it is a "simple" request: a `multipart/form-data` file upload, a `text/plain` or `application/x-www-form-urlencoded` body, or a body without a `Content-Type`. Once the prevention is on, the GraphQL HTTP endpoint refuses these requests unless they carry an `x-apollo-operation-name` or `apollo-require-preflight` header, which a page of another website cannot add. JSON requests and the WebSocket endpoint are not affected.

| Key | Default | What it does |
| --- | --- | --- |
| `app:graphql:csrf_prevention:enabled` (`APP__GRAPHQL__CSRF_PREVENTION__ENABLED`) | The value of `app:graphql:secure_by_default`, `false` by default | `true` refuses the simple requests without one of the two headers, with an HTTP 400 error that starts with `This operation has been blocked as a potential Cross-Site Request Forgery (CSRF)` |

xtm-docker sets neither key: the prevention is off. Without it, only the `SameSite` attribute of the session cookie, `app:https_cert:cookie_samesite`, `lax` by default, keeps the browser from sending the cookie with these requests, and not when it is `none`: see [Cookies](/opencti/administer/cookies/).

The interface sends `x-apollo-operation-name` with every request, and pycti 7.261210 or later sends `apollo-require-preflight` with its file uploads. Before you turn it on, update the connectors and scripts that upload files with an older pycti, and add the header to the other clients that send files. XTM One, at the version this documentation describes, sends its file uploads to OpenCTI without either header: they are refused too.

```yaml
- APP__GRAPHQL__CSRF_PREVENTION__ENABLED=true
```

Here a page of another website can no longer upload a file to OpenCTI in the name of a signed-in analyst, while the interface and the connectors on pycti 7.261210 keep uploading.
:::

::::only{opencti=">=7.261119"}
### Secure HTTP defaults

`app:http:secure_by_default` (`APP__HTTP__SECURE_BY_DEFAULT`) tightens, in one setting, the HTTP protections you have not set yourself:

| Protection | Unset key, by default | Unset key, when `app:http:secure_by_default` is `true` | Overridden by |
| --- | --- | --- | --- |
| [Rate limiting](#rate-limiting) of each client | 10,000 requests per second | 30,000 requests per 60 seconds | `app:rate_protection:max_requests`, `app:rate_protection:time_window` |
| Largest JSON request body, on the GraphQL, TAXII and REST APIs | `50mb` | `10mb` | `app:max_payload_body_size` |
| [Resources over plain HTTP](#insecure-http-resources) in the pages of the platform | Allowed | Refused | `app:allow_unsecure_http_resources` |
| Redirects followed by the requests OpenCTI sends, for feeds, synchronizers and notifiers | `21` | `5` | `app:http:max_redirects` |

:::only{opencti=">=7.261207"}
| Protection | Unset key, by default | Unset key, when `app:http:secure_by_default` is `true` | Overridden by |
| --- | --- | --- | --- |
| [Proxies trusted](#trust-only-your-reverse-proxies) to give the client address, protocol and host | Loopback, link-local and private addresses, and `trust_proxy_addresses` | Loopback and `trust_proxy_addresses` only | `app:http:trust_only_listed_proxies` |
:::

It is `false` by default, and OpenCTI logs a warning at each start while it is: `HTTP secure defaults are disabled for the protections that do not set their own option`. A later version turns it on by default.

- `app:max_payload_body_size` (`APP__MAX_PAYLOAD_BODY_SIZE`) takes a number of bytes, or a value with `kb`, `mb` or `gb`. A larger body is refused. The TAXII API root advertises this limit, in bytes, as its `max_content_length`.
- `app:http:max_redirects` (`APP__HTTP__MAX_REDIRECTS`) takes a whole number, `0` to follow no redirect. A request that needs more redirects fails with `Maximum number of redirects exceeded`. Any other value falls back to the default, and OpenCTI logs `Invalid value for app:http:max_redirects, it must be a non-negative integer: using the default instead` at start.

Turn it on in a staging platform first. Check that your connectors and scripts stay under the rate limit and send bodies under 10 MB, then set the other keys only where you need an exception:

```yaml
- APP__HTTP__SECURE_BY_DEFAULT=true
- APP__MAX_PAYLOAD_BODY_SIZE=50mb
```

Here the rate limit, the plain HTTP resources and the redirects take their secure values, while the API still accepts the 50 MB bundles of connectors that send them over HTTP.

:::only{opencti=">=7.261207"}
The secure HTTP defaults also trust only loopback and `trust_proxy_addresses`. List your reverse proxies first, as [Trust only your reverse proxies](#trust-only-your-reverse-proxies) describes: otherwise OpenCTI takes the address of an unlisted proxy as the client address of every request that comes through it.
:::
::::

### Requests and uploads

`app:request_timeout` closes a connection that stays idle this many milliseconds. The default, `1200000`, is 20 minutes. Keep the timeout of your reverse proxy consistent with it, or long requests fail at the proxy first.

:::only{opencti=">=7.261030"}
| Key | Default | What it does |
| --- | --- | --- |
| `app:max_upload_file_size` | `1gb` | Largest file a request may upload: a number of bytes, or a value with `kb`, `mb` or `gb`. A larger file is refused |
| `app:max_upload_files` | `20` | Files one request may upload |

An invalid value falls back to the default. Lower the size if the platform never ingests large artifacts, such as malware samples:

```yaml
- APP__MAX_UPLOAD_FILE_SIZE=200mb
- APP__MAX_UPLOAD_FILES=10
```
:::

:::only{opencti="<7.261030"}
This version does not limit the size or the number of uploaded files: limit the size of request bodies on your reverse proxy.
:::

### Encryption key

OpenCTI derives its encryption keys from `app:encryption_key` (`APP__ENCRYPTION_KEY`): 32 bytes or more, in base64, generated with `openssl rand -base64 32`. They protect the secrets it stores in its database, such as those of the authentication providers and of the managed connectors. OpenCTI does not start without it, and cannot read these secrets with another key: keep it in your secret store with the backups.

`app:crypto:master_seed` (`APP__CRYPTO__MASTER_SEED`) is the former name of this key, read only when `app:encryption_key` is not set. If your configuration still uses it, move its value to `app:encryption_key`.

### HTTPS served by OpenCTI

Behind a reverse proxy, OpenCTI does not need certificates. When it serves HTTPS itself, as [Serve HTTPS from a platform](/deploy/configure/certificates/#serve-https-from-a-platform) describes, three more keys apply. `app:https_cert:passphrase` decrypts an encrypted private key. With certificate authentication turned on, OpenCTI asks clients for a certificate, checks it against the authorities listed in `app:https_cert:ca`, paths or PEM contents, and refuses a client whose certificate does not match while `app:https_cert:reject_unauthorized` is `true`, the default.

### Sessions

`app:session_timeout` ends a session that stays idle this many milliseconds: each request starts the count again. The default, `1200000`, is 20 minutes: set it to what your security policy requires. See [Cookies](/opencti/administer/cookies/).

:::only{opencti=">=7.261215"}
The interface receives its live updates over a WebSocket, which reads the session once, when it opens. Each time the interface subscribes to updates on it, OpenCTI checks that the session is still stored, and trusts a positive answer for `app:graphql:ws:session_check_ttl` (`APP__GRAPHQL__WS__SESSION_CHECK_TTL`) milliseconds, `5000` by default. After a logout, a session killed by an administrator or a session timeout, the first subscription checked refuses access and closes the WebSocket, and the client does not reconnect. `0` checks at every subscription, with one more read of the session store each time. A negative or invalid value falls back to `5000`, with a warning in the logs.

```yaml
- APP__GRAPHQL__WS__SESSION_CHECK_TTL=0
```

Here no subscription is accepted on a WebSocket whose session has ended, at the cost of a read of the session store for each subscription.
:::

:::only{opencti=">=7.261204"}
OpenCTI can also end a session shortly after its user closes the last browser tab of the platform. An administrator turns on **Logout when the last tab is closed** in :menu[Settings > Security > Authentications]; it is off by default. See [Authentications](/opencti/administer/authentications/). Two keys of the deployment decide how it applies:

| Key | Default | What it does |
| --- | --- | --- |
| `app:session_presence:grace_period` | `30000` | Milliseconds a session survives without any open tab, so that a page reload or a short network loss keeps it. The Authentications page shows it, read-only, as **Grace period before logout** |
| `session_presence_manager:enabled` | `true` | Runs the session presence manager, which logs out the abandoned sessions. Turned off on every node, no session is logged out, and the Authentications page warns about it |

With the default shared session store, `app:session_manager` at `shared`, the logout works whichever node serves the tabs. With sessions kept in the memory of each node, it works only while a single node serves the API.
:::

### Public dashboards

By default, no other website can embed a public dashboard. To allow some, list them in `app:public_dashboard_authorized_domains`, as the sources of a Content Security Policy `frame-ancestors` directive, separated by spaces, such as `https://intranet.example.com`. Leave it empty to keep embedding forbidden.

::::only{opencti=">=7.261207"}
### Public collections without a public user

A public CSV feed, TAXII collection or live stream is read with the rights of the user chosen in **Share data corresponding to permissions associated with this user**. A collection made public in an earlier version may have no user: `app:data_sharing:secure_by_default` (`APP__DATA_SHARING__SECURE_BY_DEFAULT`) decides how OpenCTI serves it.

| Value | A public collection without a user |
| --- | --- |
| `false`, the default | Is served with full access to the platform data, ignoring markings and organizations. OpenCTI logs a warning at most once an hour for each collection |
| `true` | Is refused with `The public <type> <id> has no public user: an administrator must configure one to serve it`, where the type is `csv feed`, `Taxii collection` or `live stream` |

A later version refuses them by default. At each start, OpenCTI logs `[OPENCTI] Some public collections have no public user`, then one `[OPENCTI] Public collection without public user` line for each, with its type, id and name. xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides these warnings: the edit form of such a collection also shows **No public user is configured**.

:::steps
1. In :menu[Data > Data sharing], edit each collection the start log names, and choose a user in **Share data corresponding to permissions associated with this user**. See [What every feed shares](/opencti/use/share/feeds/#what-every-feed-shares).
2. Refuse the collections left without a user:

   ```yaml
   - APP__DATA_SHARING__SECURE_BY_DEFAULT=true
   ```
:::

OpenCTI also refuses an edit that clears the user of a public collection, with `A user must be configured when the feed is public`, or the same message for a Taxii collection or a stream collection.
::::

::::only{opencti=">=7.260811"}
### Insecure HTTP resources

:::only{opencti=">=7.261119"}
`app:allow_unsecure_http_resources` decides whether the pages of the platform may load images, files and connections from `http://` addresses, through its Content Security Policy. Unset, it is the opposite of `app:http:secure_by_default`: allowed by default, refused with the [secure HTTP defaults](#secure-http-defaults).

Set it to `false` to also make browsers load every resource of the platform over HTTPS: OpenCTI then sends the `upgrade-insecure-requests` directive. The secure HTTP defaults alone do not send it, so a platform served over plain HTTP keeps working with them.
:::

:::only{opencti="<7.261119"}
`app:allow_unsecure_http_resources` is `true` by default. Set it to `false` to make browsers load every resource of the platform over HTTPS: OpenCTI then sends the `upgrade-insecure-requests` directive.
:::

:::only{opencti=">=7.261210"}
The pages of the platform check that the XTM Hub of `xtm:xtmhub_url` is reachable. When that address has a port other than the default one of its scheme, such as `https://hub.example.com:8443`, the Content Security Policy allows it too: over `https://` always, over `http://` only while `app:allow_unsecure_http_resources` allows plain HTTP resources.
:::

### Ingestion URL filtering

To keep feeds from reaching internal addresses, a server-side request forgery (SSRF) risk, list the URIs that no ingestion feed may call in `app:uri_deny_list`. See [Tune feeds and streams](/opencti/use/ingest/feed-options/).

:::only{opencti=">=7.261207"}
OpenCTI checks every redirect of a CSV, JSON, RSS or TAXII feed against this list too.
:::
::::

:::only{opencti=">=7.261229"}
### JSON mapper formulas

A JSON mapper can compute a value with a formula, in its variables and in its complex attributes: a JavaScript expression that OpenCTI evaluates on its server, in its template sandbox. `json_mapper:enable_formulas` (`JSON_MAPPER__ENABLE_FORMULAS`) is `false` by default, and xtm-docker does not set it. While it is `false`, OpenCTI refuses a mapper that has variables, with `JSON mapper variables are disabled. Use simple paths instead.`, or a complex attribute, with `Complex JSON mapper attributes are disabled. Use simple paths or references instead.`

The refusal applies when a mapper is created, edited, imported, tested or run, and to the JSON feeds that use such a mapper: a mapper saved with formulas in an earlier version stops working after the upgrade. Rewrite it with simple paths and references, or turn formulas on only if your mappers need them:

```yaml
- JSON_MAPPER__ENABLE_FORMULAS=true
```

Here the mappers of your JSON feeds keep their formulas, and the users who edit mappers can make OpenCTI evaluate expressions on its server again. See [Map JSON APIs to knowledge](/opencti/configure/mappers/json/).
:::

### Logs

| Key | Default | What it does |
| --- | --- | --- |
| `app:app_logs:logs_redacted_inputs` | `password`, `secret`, `token`, `api_tokens`, `authentication_value`, `enterprise_license` | GraphQL input fields whose value is hidden in the logs |
| `app:audit_logs:trace_request_headers` | `user-agent`, `x-forwarded-for` | HTTP headers written to the audit logs with each event |
| `app:app_logs:extended_error_message` | `false` | Adds the input data to error logs, and the GraphQL query and its variables to the logs of API calls. Keep it `false`: the logs would then hold sensitive data |
| `app:performance_logger` | `false` | Logs every API call with its duration and size. Keep it `false` outside a performance analysis: it writes a lot of logs |

:::only{opencti=">=7.261119"}
The default fields, and a few more such as `newPassword` and `otp`, are always hidden: add to `app:app_logs:logs_redacted_inputs` the fields of your own sensitive data.
:::

:::only{opencti="<7.261119"}
Your list replaces the default one: add the fields of your own sensitive data and keep the default ones.
:::

See [Troubleshoot the XTM stack](/deploy/operate/troubleshoot/) for the other log settings.

### GraphQL playground

`app:graphql:playground:enabled` is `true` by default and serves the GraphQL playground of the API.

:::only{opencti=">=7.261109"}
Unset, it follows `app:graphql:secure_by_default`: the playground is off when that key is `true`.
:::

Set it to `false` if your users do not need it. Without the playground, the [GraphQL schema reference](/reference/opencti/graphql-schema/) still documents every query and mutation.

`app:graphql:playground:force_disabled_introspection` is `true` by default, but xtm-docker sets it to `false`: signed-in users can then introspect the API, which returns the whole schema.

:::only{opencti=">=7.261127"}
OpenAEV up to 3.261118.0 sent a `__type` query before it registered its Coverage connector: with those releases, keep this key at `false` when the [secure GraphQL defaults](#secure-graphql-defaults) and the playground are on. From 3.261126.1, OpenAEV sends no such query: set the key to `true` to refuse the whole schema, `__schema`, even with the playground on. With this key at `true`, without the playground, or with the interface turned off, OpenCTI still answers the `__type` queries of signed-in users unless `app:graphql:secure_by_default` is `true`. A `__type` query reads one type.
:::

:::only{opencti=">=7.261109 <7.261127"}
OpenCTI treats `__type` queries, which read one type, like the whole schema, `__schema`: set the key to `true` to refuse every introspection query even with the playground on. Keep it at `false`, and the playground on, while an OpenAEV up to 3.261118.0 registers its Coverage connector: that release sends a `__type` query first.
:::

:::only{opencti="<7.261109"}
Set it to `true` to refuse introspection even with the playground on. This key, the playground and the interface only decide on the whole schema, `__schema`: OpenCTI still answers `__type` queries, which read one type, such as the one OpenAEV sends before it registers its Coverage connector.
:::

### Artifact archives

OpenCTI protects potentially malicious files, the artifacts, with a password: it opens with it the ZIP archives you import, and puts a file you download as an artifact in an encrypted ZIP archive. The password is `app:artifact_zip_password`, `infected` by default, the usual value for malware samples. Change it if your policy requires another one.

:::only{opencti=">=7.261223"}
### Tools in the OpenCTI image

The `opencti/platform` image that xtm-docker runs holds Node.js, to run OpenCTI, and Python with the libraries OpenCTI checks and builds indicator patterns with: `parsuricata`, `yara-python`, `pysigma`, `eql`, `stix2` and `stix2-patterns`. It holds no package manager of Node.js: `npm`, `npx`, `corepack` and `yarn` are removed, so nothing in the container can download and run Node.js packages with them. It no longer holds `pycti`, the Python client of OpenCTI, either.

- A Dockerfile that builds on `opencti/platform` and runs `npm` or `yarn` fails on this image.
- A script that imports `pycti` no longer runs inside the `opencti` container. Run it in a container of its own, as the connectors and the worker run, with the `pycti` version of your platform.
:::

## Tighten OpenAEV

The settings below are keys of the OpenAEV configuration. Each one has an environment variable: the key in capitals, with `_` for each dot, such as `OPENAEV_RATELIMIT_ENABLED` for `openaev.ratelimit.enabled`. Set them on the `openaev` service:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_RATELIMIT_DEFAULT-RPS=20
      - OPENAEV_ASSET_HOSTNAME-RESOLUTION-ALLOW-INTERNAL-TARGETS=false
```

### Rate limiting in OpenAEV

OpenAEV limits the rate of HTTP requests by default, with two limits:

- A request without a valid session or token, such as a sign-in, counts for its client IP address, across every path that starts with `/api`, `/login`, `/csrf`, `/oauth2`, `/saml2`, `/actuator` or `/xtm`.
- A request of a signed-in user or with a token counts for its user, on each endpoint of the API apart. Integrations that share a token share its limit.

A client over a limit gets `429 Too Many Requests`, with the headers `RateLimit-Limit`, the requests allowed a second, `RateLimit-Remaining`, `RateLimit-Reset` and `Retry-After`, the last two in seconds.

| Key | Default | What it does |
| --- | --- | --- |
| `openaev.ratelimit.enabled` (`OPENAEV_RATELIMIT_ENABLED`) | `true` | `false` turns both limits off |
| `openaev.ratelimit.default-rps` (`OPENAEV_RATELIMIT_DEFAULT-RPS`) | `10` | Requests a second for each client address, without a session or token |
| `openaev.ratelimit.authenticated-rps` (`OPENAEV_RATELIMIT_AUTHENTICATED-RPS`) | `300` | Requests a second for each user, on each endpoint |
| `openaev.ratelimit.store-backend` (`OPENAEV_RATELIMIT_STORE-BACKEND`) | `IN_MEMORY` | Where the counts are kept, and its only value: the memory of the OpenAEV process. With several OpenAEV nodes, each one counts the requests it serves |

xtm-docker sets none of these keys: OpenAEV runs with the defaults. The in-memory store keeps the counts of at most 100,000 clients and endpoints. Past that, it drops the least used ones, which start again with their full allowance.

OpenAEV takes the client address from the first value of the `X-Forwarded-For` header, then from other forwarding headers such as `X-Real-IP`, and from the connection only when the request carries none of them. Behind a reverse proxy that sets none of these headers, every user shares the proxy's address, and the sign-in page of a busy instance answers `429`. Have the proxy of OpenAEV send the address of the client it sees in `X-Forwarded-For`, in place of any value the request already had: OpenAEV reads that header first, so a proxy that sets only `X-Real-IP` lets a client pick its own address. In Nginx, `proxy_set_header X-Forwarded-For $remote_addr;` in the location of OpenAEV. See [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

Raise `openaev.ratelimit.default-rps` when many users sign in through one address that you cannot avoid, such as a corporate proxy: here, 20 requests a second, as in the block of [Tighten OpenAEV](#tighten-openaev). Keep the limits on unless a gateway in front of OpenAEV already limits the rate. See the [openaev.ratelimit block](/reference/openaev/configuration/#openaev-ratelimit) of the configuration reference.

### Sessions in OpenAEV

OpenAEV keeps the session of a signed-in user in PostgreSQL, and its id in the `openaev_session` cookie. A session ends once it stays idle for `server.servlet.session.timeout`, 24 hours by default, and each request of the session starts the count again: a user who works every day can keep the same session for weeks. `openaev.session-max-lifetime` ends a session at a fixed age, whatever its activity.

| Key | Default | What it does |
| --- | --- | --- |
| `server.servlet.session.timeout` (`SERVER_SERVLET_SESSION_TIMEOUT`) | `1440m` | Idle time after which a session ends. Each request of the session starts the count again |
| `openaev.session-max-lifetime` (`OPENAEV_SESSION-MAX-LIFETIME`) | `0` | Longest a session lasts, counted from its creation and never extended by activity. `0` sets no maximum |

xtm-docker sets neither key. Give `openaev.session-max-lifetime` a duration with its unit, such as `12h` or `PT12H`. A negative value stops OpenAEV at start, with `openaev.session-max-lifetime must not be negative`.

Once a session is older than the maximum, OpenAEV answers its next request as a signed-out one, and the user signs in again. A job that runs every minute also deletes these sessions. A session already open when you set the key counts from its own creation: an older one ends at its next request. With the [audit log](/openaev/administer/audit-log/) on, each of these sessions is recorded as a `session_expired` event whose `context_data` has the `expiry_reason` `absolute_lifetime`.

:::example[Make Example CERT's analysts sign in every working day]
Example CERT's security policy asks every user of its OpenAEV to sign in again at least every 12 hours, and to be signed out after one idle hour:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_SESSION-MAX-LIFETIME=12h
      - SERVER_SERVLET_SESSION_TIMEOUT=60m
```

After `docker compose up -d openaev`, an analyst who signs in at 8:00 and works all day is asked to sign in again at the first request after 20:00. An analyst who leaves the interface idle for an hour is asked sooner.
:::

### Live update streams in OpenAEV

The interface of OpenAEV receives its live updates over a stream that stays open, `/api/tenants/{tenantId}/stream` for the tenant it shows; `/api/stream` streams the default tenant. OpenAEV limits the streams that one account holds at once on each node, across tenants: a stream beyond the limit is refused with `429 Too Many Requests` and a `Retry-After` of 30 seconds, and the interface shows **Too many live update connections are open for this account. Live updates will resume automatically.** Every open stream counts, those that scripts open with the account's token included.

| Key | Default | What it does |
| --- | --- | --- |
| `openaev.stream.max-per-principal` (`OPENAEV_STREAM_MAX-PER-PRINCIPAL`) | `50` | Streams one account holds at once on each OpenAEV node. The count is kept in the memory of each node |
| `openaev.stream.buffer-size` (`OPENAEV_STREAM_BUFFER-SIZE`) | `1000` | Events queued for a client that reads slowly. Beyond it, OpenAEV closes the stream and logs `Stream closed: more than 1000 events queued`, with the user and the tenant, and the client reconnects |

xtm-docker sets neither key. Both take a whole number of at least `1`: a lower value stops OpenAEV at start. Raise `openaev.stream.max-per-principal` only when one account rightly holds many streams, such as a shared account behind many screens.

### Archive imports in OpenAEV

OpenAEV bounds the ZIP archives it imports, so that one crafted archive cannot fill its memory. The limits apply to the archives users upload to import a scenario, a simulation, injects, a payload, an action of the threat arsenal or a custom dashboard. They also apply to the archives OpenAEV imports itself: the scenarios of the catalog, and the scenarios and dashboards of the starter pack. OpenAEV keeps the files it reads from an archive in memory until the import ends.

| Key | Default | What it does |
| --- | --- | --- |
| `openaev.import.archive.max-entry-size` (`OPENAEV_IMPORT_ARCHIVE_MAX-ENTRY-SIZE`) | `20MB` | Largest size one file of the archive may expand to |
| `openaev.import.archive.max-total-size` (`OPENAEV_IMPORT_ARCHIVE_MAX-TOTAL-SIZE`) | `100MB` | Largest size the files of the archive may expand to together. It also bounds an uploaded archive file: this size, plus 1 KB for each allowed entry and 1 MB, about 111 MB with the defaults |
| `openaev.import.archive.max-entries` (`OPENAEV_IMPORT_ARCHIVE_MAX-ENTRIES`) | `10000` | Entries the archive may hold, directories included |
| `openaev.import.archive.max-concurrent-imports` (`OPENAEV_IMPORT_ARCHIVE_MAX-CONCURRENT-IMPORTS`) | `2` | Uploaded archives OpenAEV imports at once, on each node. The archives of the catalog and the starter pack take no slot |

The defaults are in OpenAEV's code: the shipped configuration lists the keys commented out, and xtm-docker sets none of them. A value below `1` stops OpenAEV at start, as does a `max-entry-size` and a `max-total-size` both above 2,147,483,639 bytes.

- **An archive past a limit** is refused with `400 Bad Request` and a message such as `The archive expands to more than 104857600 bytes`, and nothing is imported.
- **An upload while every slot is taken** is refused at once with `429 Too Many Requests` and `Too many archive imports are running (at most 2 at once). Try again in a moment.` The user sends it again later.
- **A starter pack file past a limit**, when OpenAEV installs its starter pack, is logged with `Failed to import StarterPack scenario file` or `Failed to import StarterPack dashboard file` and skipped, and the starter pack counts as done. Raising the limit later does not import it: import that file by hand.
- **Restore starter pack dashboards**, in the parameters of a tenant, answers `400` and restores nothing when a dashboard of the starter pack is past a limit.

OpenAEV writes an upload to disk before it reads it, within the multipart limits of the shipped configuration: 5 GB a file and a request, shared with document uploads. To refuse a large archive sooner, set a smaller body size on the reverse proxy for the import paths: see [What the platforms expect](/deploy/install/reverse-proxy/#what-the-platforms-expect). The shipped configuration also sets `server.tomcat.max-part-count` to `1000`, the parts one multipart request may hold, where Tomcat allows 50: a catalog release that a collector sends holds one part for each file.

Raise the sizes only when your own exports are larger, and give OpenAEV the memory for them: each import at once holds up to `max-total-size` of file contents, plus the objects it creates. See the [openaev.import block](/reference/openaev/configuration/#openaev-import) of the configuration reference.

:::example[Let Example CERT import its large scenario exports]
Example CERT exports its Velvet Harbor scenarios with their attachments, and one export expands to 180 MB, with no file over 20 MB. The administrator raises the total size, keeps a single import at once to bound the memory, and leaves the other limits at their defaults:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_IMPORT_ARCHIVE_MAX-TOTAL-SIZE=250MB
      - OPENAEV_IMPORT_ARCHIVE_MAX-CONCURRENT-IMPORTS=1
```

After `docker compose up -d openaev`, the export imports. A second user who imports a scenario at the same time gets `429` and tries again a moment later.
:::

### Hostname resolution of assets

The **IP Addresses** field of the asset form has a button, **Resolve IP from hostname**, that adds to the field the addresses of the asset's **Hostname**: the OpenAEV server resolves the name through its own DNS and returns the addresses it gets. By default, `openaev.asset.hostname-resolution-allow-internal-targets` is `true`, for the on-premise deployments that resolve the internal names of their own assets, and OpenAEV returns every address. xtm-docker does not set it.

Set it to `false` (`OPENAEV_ASSET_HOSTNAME-RESOLUTION-ALLOW-INTERNAL-TARGETS=false`) when OpenAEV must not tell its users which addresses the names of your internal network resolve to. OpenAEV then returns only public addresses: private, loopback, link-local, multicast and IPv6 unique local addresses are left out, with the reserved IPv4 ranges such as `100.64.0.0/10`. A hostname that has no public address adds nothing to the field. Users can still type internal addresses by hand.

## What's next

- [Network and security settings of OpenCTI](/reference/opencti/configuration/#network-and-security), every security key with its default, and the [whole OpenCTI configuration](/reference/opencti/configuration/).
- The [OpenAEV configuration](/reference/openaev/configuration/), every key of OpenAEV with its default.
- [Set platform security policies](/opencti/administer/policies/), the security policies set in the interface.
- [Back up and restore](/deploy/operate/backup/), to keep the secrets safe with the data.
