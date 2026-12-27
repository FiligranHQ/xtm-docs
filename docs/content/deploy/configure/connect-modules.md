---
title: Connect the modules to each other
description: Register OpenCTI, OpenAEV and OpenCRQ with XTM One, link OpenCTI and OpenAEV, connect OpenCRQ to both, and give XTM Composer its tokens, with the public and internal URLs each link uses.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
---

This page connects the modules of the XTM stack: OpenCTI, OpenAEV and OpenCRQ to XTM One, OpenCTI and OpenAEV to each other, OpenCRQ to both, and XTM Composer to both. xtm-docker wires every link from `.env`, so on a new stack you mostly set one shared secret and check the result. Read it too when you publish the platforms on other URLs, or run a module outside xtm-docker.

::diagram{id=deploy-configure-connect-modules}

## Before you start

- The stack installed as [Install with Docker Compose](/deploy/install/docker-compose/) describes.
- After a change to `.env` or `docker-compose.override.yml`, run `docker compose up -d`: Docker Compose recreates the containers whose configuration changed. Leave `docker-compose.yml` as it is: see [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml).

## The links and their settings

| Link | Where it is set in xtm-docker | Address | Credential |
| --- | --- | --- | --- |
| OpenCTI registers with XTM One | `opencti` service | `XTM__XTM_ONE_URL=http://xtm-one:4000` | `XTM__XTM_ONE_TOKEN`, from `PLATFORM_REGISTRATION_TOKEN` |
| OpenAEV registers with XTM One | `openaev` service | `OPENAEV_XTM_ONE_URL=http://xtm-one:4000` | `OPENAEV_XTM_ONE_TOKEN`, from `PLATFORM_REGISTRATION_TOKEN` |
| OpenCRQ registers with XTM One | `opencrq` service | `XTM_ONE__URL=http://xtm-one:4000`, and the public URL of OpenCRQ in `XTM_ONE__PLATFORM_URL` | `XTM_ONE__TOKEN`, from `PLATFORM_REGISTRATION_TOKEN` |
| XTM One accepts the registrations | `xtm-one` and `xtm-one-worker` services | | `PLATFORM_REGISTRATION_TOKEN` |
| XTM One calls OpenCTI, OpenAEV and OpenCRQ | `xtm-one` service | `OPENCTI_API_URL=http://opencti:8080`, `OPENAEV_API_URL=http://openaev:8080`, `OPENCRQ_API_URL=http://opencrq:3002` | A short-lived token signed for each user |
| OpenAEV answers OpenCTI | `openaev` service | `openaev.xtm.opencti.api-url=http://opencti:8080/graphql` | `OPENAEV_XTM_OPENCTI_TOKEN`, from `OPENCTI_ADMIN_TOKEN` |
| OpenCTI links to OpenAEV | `opencti` service | `XTM__OPENAEV_URL` (public) | None: a link in the interface |
| OpenCRQ reads OpenCTI, for one tenant | `opencrq` service | `CONNECTORS__OPENCTI__<tenant>__URL` | `CONNECTORS__OPENCTI__<tenant>__TOKEN` |
| OpenCRQ reads OpenAEV, for one tenant | `opencrq` service | `CONNECTORS__OPENAEV__<tenant>__URL` | `CONNECTORS__OPENAEV__<tenant>__TOKEN` |
| XTM Composer runs integrations | `xtm-composer` service | `http://opencti:8080`, `http://openaev:8080` | `OPENCTI_ADMIN_TOKEN`, `OPENAEV_ADMIN_TOKEN` |

XTM One calls each platform at the address of its `OPENCTI_API_URL`, `OPENAEV_API_URL` or `OPENCRQ_API_URL` variable, and at the public URL the platform registers with when that variable is unset. XTM One no longer reads `OPENGRC_API_URL`, the former name of `OPENCRQ_API_URL`: a deployment that sets it without `OPENCRQ_API_URL` gets its calls sent to the public URL of OpenCRQ. Rename it to `OPENCRQ_API_URL`.

:::only{opencti=">=7.261215"}
The **Run XTM One flow** step of an OpenCTI playbook uses the same link in both directions, with no setting of its own. OpenCTI starts an XTM One flow on the bundle of the playbook, at `XTM__XTM_ONE_URL`. XTM One then posts the end of the run back to OpenCTI, at the address it calls OpenCTI on followed by `/playbook/xtm-one-flow/callback`: `http://opencti:8080/playbook/xtm-one-flow/callback` in xtm-docker. The call carries a token that OpenCTI signed for that one step and accepts once. XTM One makes up to 8 attempts while OpenCTI does not answer. When no callback comes, OpenCTI asks XTM One about the run 15 minutes after it started, then every 15 minutes, and continues the playbook once the run has ended. After 7 days, it gives up, and the bundle leaves the step unmodified. See [Automate with playbooks](/opencti/use/automate/playbooks/).
:::

:::only{opencti="<7.260811"}
This version of OpenCTI signs no short-lived token for XTM One. At each registration, it creates for every user with an email an API token named `XTM One`, which never expires, and sends it to XTM One, which calls OpenCTI with it. A revoked `XTM One` token is created again at the next registration.
:::

## Register the platforms with XTM One

Each platform registers itself with XTM One, then registers again every 5 minutes: the registration is also its heartbeat. Once a platform is registered, XTM One can work with its data. Its users get the XTM One assistant in its interface in the Enterprise Edition of the platform only: OpenCTI, OpenAEV and OpenCRQ all refuse it in the Community Edition. OpenCTI also refuses it until an administrator accepts the Filigran AI Terms: see [Govern AI on the platform](/xtm-one/use/in-opencti/#govern-ai-on-the-platform).

:::steps
1. Generate the registration token and put it in `.env`. OpenCTI, OpenAEV, OpenCRQ, `xtm-one` and `xtm-one-worker` all read this one variable, so the value is the same everywhere.

   ```bash
   TOKEN=$(openssl rand -hex 32)
   sed -i.bak "s/^PLATFORM_REGISTRATION_TOKEN=.*/PLATFORM_REGISTRATION_TOKEN=${TOKEN}/" .env
   ```

   :::warning
   A platform outside xtm-docker, or a second XTM One, must use the exact same value. XTM One refuses every registration while the token is not set, and the published default `xtm-default-registration-token` cannot register a new platform. After 10 failed attempts in a minute, XTM One refuses a client with HTTP 429 until the minute ends. XTM One also refuses with HTTP 422 a registration under the former identifiers `openbas` and `opengrc`. The releases of OpenCTI, OpenAEV and OpenCRQ this documentation describes register as `opencti`, `openaev` and `opencrq`, which XTM One accepts.
   :::

2. Check the admin email of the platforms. XTM One matches users by email between the modules, so its admin email must be the admin email of OpenCTI and OpenAEV. xtm-docker gives all three the one value of `XTM_ADMIN_EMAIL`.

   ```bash
   grep -E '^XTM_ADMIN_EMAIL=' .env
   ```

   The line shows the address of your administrator.

3. Apply the change.

   ```bash
   docker compose up -d
   ```

   OpenCTI registers 30 seconds after it starts. OpenAEV and OpenCRQ register as soon as they start, and OpenAEV again 30 seconds later.

   :::verify
   :::only{opencti=">=7.260811"}
   Ask OpenCTI which version of XTM One it is registered with:

   ```bash
   set -a; . ./.env; set +a
   curl -s "http://localhost:$OPENCTI_PORT/graphql" \
     -H "Authorization: Bearer $OPENCTI_ADMIN_TOKEN" -H 'Content-Type: application/json' \
     -d '{"query":"{ about { dependencies { name version } } }"}'
   ```
   The `XTM-One` entry shows a version number, not `Not connected`.
   :::

   :::only{opencti="<7.260811"}
   This version of OpenCTI does not report XTM One among its dependencies. Check that it logs no registration failure:

   ```bash
   docker compose logs opencti | grep "\[XTM One\] Registration failed"
   ```
   The command prints nothing.
   :::

   For OpenCRQ, `docker compose logs opencrq | grep "Registered with XTM One"` prints a line: see [Finish the setup of OpenCRQ](/deploy/configure/opencrq/#finish-the-setup-after-the-install).

   In XTM One, **My Profile** > **MCP Endpoint** shows each registered platform as `Connected`.
   :::
:::

## Public and internal URLs

Each module has two URLs, and the signed calls between them use both.

- The **public URL** is the one users open in their browser. It is also the module's identity: every token a module signs names it as the issuer. XTM One, OpenAEV and OpenCRQ refuse a token that is not addressed to them. OpenCTI checks the signature of a token, not its audience. xtm-docker builds it from `*_EXTERNAL_SCHEME`, `*_HOST` and `*_PORT` in `.env`, and passes it as `APP__BASE_URL` to OpenCTI, `OPENAEV_BASE-URL` to OpenAEV, `XTM_ONE__PLATFORM_URL` to OpenCRQ, and `BASE_URL` to both XTM One containers.
- The **internal URL** is only where the other containers connect: `http://opencti:8080`, `http://openaev:8080`, `http://opencrq:3002` and `http://xtm-one:4000`. The public host names therefore do not need to resolve inside Docker. OpenCRQ reads the public URL of OpenCTI and OpenAEV at the internal URL of its connection, with the connection's token: the `platform_url` of OpenCTI's settings, and the `platform_base_url` of OpenAEV's `GET /api/settings`, which are the `APP__BASE_URL` of OpenCTI and the `OPENAEV_BASE-URL` of OpenAEV. Its product switcher and the objects it shows open there. When OpenCRQ cannot read that URL, it links to the internal URL, which a browser outside Docker does not reach, and asks again a minute later. xtm-docker still sets `XTM__OPENCTI_URL` and `XTM__OPENAEV_URL` on the `opencrq` service: OpenCRQ no longer reads them. See [Plan the network](/deploy/plan/network/).

When you publish the platforms on other URLs, change the three variables of each platform together, with the scheme set to `https` over TLS, as described in [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/). Keep these rules:

- `BASE_URL` must be the same on `xtm-one` and `xtm-one-worker`: the worker signs the tokens of background work, and the platforms refuse a token from another issuer. xtm-docker sets both from the same variables.
- Keep `XTM_AUTH_ACCEPTED_AUDIENCES=http://xtm-one:4000` on `xtm-one`. It lets XTM One accept tokens addressed to the URL the platforms reach it on.

  ::::only{opencti=">=7.260811 <7.261030"}
  :::note
  This version of OpenCTI addresses its tokens to the URL it reaches XTM One on, `XTM__XTM_ONE_URL`. XTM One accepts them only because that URL is listed in `XTM_AUTH_ACCEPTED_AUDIENCES`.
  :::
  ::::

  ::::only{opencti=">=7.261030"}
  :::note
  OpenCTI reads XTM One's public identity from `/xtm/auth/metadata` on `XTM__XTM_ONE_URL`, and addresses its tokens to that identity.
  :::
  ::::

- Keep the clocks of the hosts synchronized with NTP. Each module signs its tokens for 10 minutes, and XTM One refuses a token from a clock more than 60 seconds ahead.

  :::only{opencti="<7.260811"}
  This version of OpenCTI signs the tokens of its calls to the XTM One assistant for one hour, with no issuer nor audience, and has no setting for that lifetime.
  :::

  :::only{opencti=">=7.260811"}
  On OpenCTI, `xtm:auth:token_ttl` (`XTM__AUTH__TOKEN_TTL`) sets that lifetime, in seconds, for the tokens it signs to call XTM One for a user. The default, `600`, is also the maximum: a higher value counts as `600`. Lower it to shorten the window in which a stolen token works.
  :::

:::verify
XTM One publishes the identity it signs with:

```bash
curl -s "http://localhost:$XTM_ONE_PORT/xtm/auth/metadata"
```
The `issuer` is the public URL of XTM One, such as `https://xtm-one.example.com`, whatever URL you reach it on.
:::

If the assistant answers but every action on a platform's data is refused, look for the reason in the logs of that platform. XTM One signs a token for each of these actions, and the platform checks it: OpenAEV refuses it with `401`, OpenCTI with an `AUTH_REQUIRED` error.

OpenCTI logs the reason at the `warn` level, which the `APP__APP_LOGS__LOGS_LEVEL=error` of xtm-docker hides. Set `warn` on the `opencti` service in `docker-compose.override.yml`, above the `# Pinned versions` line, run `docker compose up -d opencti`, then try the action again:

```yaml
services:
  opencti:
    environment:
      - APP__APP_LOGS__LOGS_LEVEL=warn
```

:::only{opencti=">=7.260811"}
OpenCTI logs the reason under `Error resolving user by JWT`:

```bash
docker compose logs opencti | grep "Error resolving user by JWT"
```
:::

:::only{opencti="<7.260811"}
This version of OpenCTI receives the `XTM One` API token instead, and logs the reason under `Error resolving user by token`:

```bash
docker compose logs opencti | grep "Error resolving user by token"
```
:::

XTM One logs `XTM JWT rejected` only for the tokens the platforms send to it, followed by the reason:

- The issuer it does not trust, or the key URL it could not read.
- `audience mismatch`, with the audiences XTM One accepts.
- `token expired`, which a platform whose clock runs behind also causes.
- `signature/claim validation failed`, which includes a token from a clock ahead.

## Link OpenCTI and OpenAEV

xtm-docker links the two platforms in both directions:

::::tabs
:::tab[OpenAEV to OpenCTI]
OpenAEV registers in OpenCTI as an enrichment connector named `OpenAEV Coverage - <tenant>`, which answers the security coverage requests of OpenCTI.

| Setting on `openaev` | Value in xtm-docker | Role |
| --- | --- | --- |
| `OPENAEV_XTM_OPENCTI_ENABLE` | `true` | Turns the link on |
| `OPENAEV_XTM_OPENCTI_URL` | The public URL of OpenCTI | Links to OpenCTI |
| `openaev.xtm.opencti.api-url`, passed in `SPRING_APPLICATION_JSON` | `http://opencti:8080/graphql` | The API OpenAEV calls. Without it, OpenAEV calls the public URL followed by `/graphql` |
| `OPENAEV_XTM_OPENCTI_TOKEN` | `${OPENCTI_ADMIN_TOKEN}` | The OpenCTI token OpenAEV registers with |

The `api-url` key holds a hyphen, which Spring does not read from an environment variable of that form, so xtm-docker passes it as JSON. These keys configure the default tenant of OpenAEV. With several tenants, each one has its own keys, `openaev.xtm.opencti.<tenant id>.enable`, `.url`, `.api-url` and `.token`: see [OpenAEV configuration](/reference/openaev/configuration/).
:::
:::tab[OpenCTI to OpenAEV]
OpenCTI reads one setting: `XTM__OPENAEV_URL`, the public URL of OpenAEV. The OpenAEV entry of the product switcher in the OpenCTI interface opens it, and shows **Platform connected** while it is set.

xtm-docker also sets `XTM__OPENAEV_API_URL=http://openaev:8080` and `XTM__OPENAEV_TOKEN=${OPENAEV_ADMIN_TOKEN}` on `opencti`. OpenCTI reads neither, and by default makes no call to OpenAEV, so no certificate setting applies to this link. The coverage data comes from OpenAEV, through the connector of the other tab.

:::only{opencti=">=7.261204"}
OpenCTI 7.261204.0 removes `xtm:openaev_token` from its configuration: `XTM__OPENAEV_TOKEN` matches no setting and changes nothing.
:::

xtm-docker also sets `APP__GRAPHQL__PLAYGROUND__FORCE_DISABLED_INTROSPECTION=false` on `opencti`. OpenAEV up to 3.261118.0 sent a GraphQL `__type` query before it registered its coverage connector, which OpenCTI 7.261109.0 to 7.261119.0 refuse by default. Without this setting, the connector of the other tab did not register with those versions. From 3.261126.1, OpenAEV sends no such query: its connector registers whatever the values of this setting and of `APP__GRAPHQL__SECURE_BY_DEFAULT`, and the setting no longer matters to it. See [Query OpenCTI with GraphQL](/develop/apis/graphql/).
:::
::::

:::verify
List the connectors OpenCTI knows:

```bash
curl -s "http://localhost:$OPENCTI_PORT/graphql" \
  -H "Authorization: Bearer $OPENCTI_ADMIN_TOKEN" -H 'Content-Type: application/json' \
  -d '{"query":"{ connectors { name active connector_scope } }"}'
```
The list holds `OpenAEV Coverage - 2cffad3a-0001-4078-b0e2-ef74274022c3`, the default tenant of OpenAEV, with the scope `security-coverage`.
:::

## Link OpenCRQ to OpenCTI and OpenAEV

OpenCRQ reads the threats of OpenCTI and the simulation results of OpenAEV, for each of its tenants separately. The connection of a tenant is two variables per platform on the `opencrq` service, keyed by the tenant's identifier, which its **Settings** > **Parameters** page in OpenCRQ shows under **Identifier**: see [Connect the first tenant](/deploy/configure/opencrq/#connect-the-first-tenant), and every connector in [Connectors of each tenant](/deploy/configure/opencrq/#connectors-of-each-tenant).

A connection set this way comes up enabled. For every tenant it holds with these variables, OpenCRQ does the following:

- **OpenAEV.** At each start, OpenCRQ creates the service account `OpenAEV (deployment)` in the tenant's **Connectors** group, and binds the OpenAEV connector to it. This step needs no answer from OpenAEV.
- **OpenCTI.** At each start, OpenCRQ queues a background job for the tenant, which a process that runs jobs picks up. The job creates the Live Stream `OpenCRQ threat feed` in OpenCTI, with the token of the connection, or brings its filter back to what OpenCRQ needs: the Intrusion Sets, Threat Actors, Campaigns and Reports, and the `targets`, `uses` and `attributed-to` relationships between them and what they target or use. It then binds that stream with the service account `OpenCTI (deployment)`.

The OpenCTI job tries up to 3 times when OpenCTI answers with a server error, refuses the connection or does not answer within 30 seconds, as an OpenCTI still starting does. A refused token fails the job at once. While the tenant has no binding, OpenCRQ queues the job again 5 minutes after the last run ended, checking every minute. An OpenCTI that starts after OpenCRQ, or a token granted the capability later, therefore connects the tenant without a restart.

xtm-docker also sets the other direction, from OpenAEV to OpenCRQ, for the default tenant of OpenAEV: on `openaev`, `OPENAEV_XTM_OPENCRQ_URL` (the public URL of OpenCRQ), `OPENAEV_XTM_OPENCRQ_TOKEN` (`OPENCRQ_ADMIN_TOKEN`) and `openaev.xtm.opencrq.api-url` (`http://opencrq:3002/trpc`, in `SPRING_APPLICATION_JSON`). With the URL and the token set, the OpenCRQ entry of the product switcher in the OpenAEV interface opens that URL and shows **Platform connected**. The same `SPRING_APPLICATION_JSON` turns on `BULK_SNAPSHOT_EXPORT`, the preview feature of OpenAEV that the OpenAEV connector of OpenCRQ reads the simulation results from: see [Read the snapshot export of OpenAEV](/opencrq/use/sources/openaev/#read-the-snapshot-export-of-openaev).

These steps never replace an account or a stream a tenant administrator bound in **Integrations**, nor an OpenCTI connector turned off. An OpenAEV connector whose **Service account** an administrator emptied in **Configure** is bound to `OpenAEV (deployment)` again at the next start: to stop it for good, remove its `CONNECTORS__OPENAEV__<tenant>__*` variables or set its **Frequency** to **Manual only**. A variable that names a tenant the platform does not hold is skipped. The binding OpenCRQ made itself is repaired: when its stream is deleted in OpenCTI, or the connector stops on an authentication failure, OpenCRQ queues the job again, moves the binding to the managed stream and turns the connector back on once the token answers. A tenant administrator who saves the connector with **Configure** makes the binding theirs, and OpenCRQ no longer touches it, unless it keeps the `OpenCTI (deployment)` account on the stream OpenCRQ manages: OpenCRQ then takes that binding over as its own, and repairs it the same way. xtm-docker sets these variables for the tenant OpenCRQ creates at its first start, `01a043da-ff47-72c2-aaa4-7da56d85c83e`, which is therefore connected from that start. For a tenant created later, in the Enterprise Edition, add its variables and run `docker compose up -d` so that OpenCRQ starts again and connects it.

To create or update its stream, the user of the OpenCTI token needs **Manage data sharing** or **Bypass all capabilities**: the admin token of OpenCTI holds the second. With another token, OpenCRQ creates and repairs nothing in OpenCTI. The stream OpenCRQ made, which it finds by the marker in its description, is still bound while its filter is intact or a newer release of OpenCRQ wrote it. A stream you create under the same name is not. Otherwise a connector nobody configured stays idle, its page saying which capability the token lacks. Grant the capability in OpenCTI, and OpenCRQ connects the tenant at its next attempt, about 5 minutes after the last one, without a restart. A tenant administrator can also choose a stream with **Configure**: see [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/). OpenCRQ finds its stream again by a marker in the stream's description, so a stream renamed in OpenCTI still counts; an edit to its filter is replaced at the next start. A stream whose marker a newer release of OpenCRQ wrote is left as it is, so two releases that share one OpenCTI do not undo each other's filter.

:::verify
Ask OpenCTI for its streams:

```bash
curl -s "http://localhost:$OPENCTI_PORT/graphql" \
  -H "Authorization: Bearer $OPENCTI_ADMIN_TOKEN" -H 'Content-Type: application/json' \
  -d '{"query":"{ streamCollections { edges { node { name stream_live } } } }"}'
```
The list holds `OpenCRQ threat feed`, with `stream_live` set to `true`. In OpenCRQ, the tenant's **Settings** > **Security** > **Service accounts** lists `OpenCTI (deployment)` and `OpenAEV (deployment)`.
:::

:::only{opencti=">=7.261127"}
In the other direction, OpenCTI links to OpenCRQ with one setting: `xtm:opencrq_url` (`XTM__OPENCRQ_URL`), the public URL of OpenCRQ. The **OpenCRQ** entry of the product switcher in the OpenCTI interface opens it, with the tooltip **Platform connected** while it is set. Unset, the entry, whose tooltip reads **Get OpenCRQ now**, opens the OpenCRQ page of the Filigran website. By default, OpenCTI makes no call to OpenCRQ, and xtm-docker leaves `xtm:opencrq_api_url` and `xtm:opencrq_token` unset: the link is in the interface only.

When `XTM__OPENCRQ_URL` is empty, OpenCTI reads `xtm:opengrc_url` (`XTM__OPENGRC_URL`) instead: the same URL under the former name of OpenCRQ, OpenGRC, now deprecated. xtm-docker sets `XTM__OPENCRQ_URL` only, to the public URL of OpenCRQ. The OpenCTI releases up to 7.261119.0 read only the former name: give them `XTM__OPENGRC_URL` in the `opencti` service of `docker-compose.override.yml`.
:::

:::only{opencti="<7.261127"}
In the other direction, OpenCTI reads `xtm:opengrc_url` (`XTM__OPENGRC_URL`), the URL of OpenCRQ under its former name, OpenGRC. OpenCTI passes it to the interface, but no screen of this version uses it, and it makes no call to OpenCRQ. xtm-docker sets only `XTM__OPENCRQ_URL`, which this version does not read: to pass the URL to this version, set `XTM__OPENGRC_URL` to the public URL of OpenCRQ in the `opencti` service of `docker-compose.override.yml`.
:::

## Give XTM Composer its tokens

XTM Composer deploys and runs the integrations that users choose in the interface of OpenCTI and OpenAEV. xtm-docker configures it from `.env`:

| Setting on `xtm-composer` | Value in xtm-docker | Role |
| --- | --- | --- |
| `MANAGER__ID` | `${XTM_COMPOSER_ID}` | The identifier of this XTM Composer, a UUID |
| `OPENCTI__ENABLE`, `OPENAEV__ENABLE` | `true`, `true` | It manages both platforms |
| `OPENCTI__URL`, `OPENAEV__URL` | `http://opencti:8080`, `http://openaev:8080` | The platforms, inside the stack |
| `OPENCTI__TOKEN`, `OPENAEV__TOKEN` | `${OPENCTI_ADMIN_TOKEN}`, `${OPENAEV_ADMIN_TOKEN}` | The token it uses on each platform |
| `OPENCTI__DAEMON__DOCKER__NETWORK_MODE`, `OPENAEV__DAEMON__DOCKER__NETWORK_MODE` | `${COMPOSE_PROJECT_NAME}_default` | The Docker network of the integrations it starts, so that they reach the platforms by service name |
| `MANAGER__CREDENTIALS_KEY_FILEPATH` | `/keys/private_key.pem` | The RSA key that the `rsa-key-generator` service creates at the first start, in the `rsakeys` volume |

Every other setting of XTM Composer is in [Configure XTM Composer](/deploy/integrations/configure-composer/).

:::only{opencti=">=7.261210"}
## Turn on the GraphQL CSRF prevention of OpenCTI

OpenCTI 7.261210.0 adds a protection against cross-site request forgery (CSRF) on its `/graphql` endpoint: `app:graphql:csrf_prevention:enabled` (`APP__GRAPHQL__CSRF_PREVENTION__ENABLED`). When it is on, OpenCTI refuses with HTTP 400 a request with no `Content-Type`, or with `multipart/form-data`, `text/plain` or `application/x-www-form-urlencoded`, unless the request carries an `apollo-require-preflight` or `x-apollo-operation-name` header. The WebSocket endpoint is not checked. The key takes the value of `app:graphql:secure_by_default` (`APP__GRAPHQL__SECURE_BY_DEFAULT`), `false` by default. xtm-docker sets neither key, so the protection is off.

The links of the modules react differently when you turn it on:

- OpenAEV, OpenCRQ and XTM Composer call OpenCTI with JSON requests: the protection lets them through.
- The connectors send `apollo-require-preflight` with their file uploads from the `pycti` of OpenCTI 7.261210.0. A connector built on an older `pycti` gets HTTP 400 on each upload: deploy the connector images of your OpenCTI version.
- XTM One sends its file uploads to OpenCTI without either header. OpenCTI refuses them, and the AI agent reports `OpenCTI upload failed (HTTP 400)`: a file attached to an entity, an intake form or a dashboard imported, an exclusion list created from values. Its other calls to OpenCTI go through.

Turn the protection on when no AI agent of XTM One uploads files to your OpenCTI, then run `docker compose up -d opencti`:

```yaml
services:
  opencti:
    environment:
      - APP__GRAPHQL__CSRF_PREVENTION__ENABLED=true
```

`APP__GRAPHQL__SECURE_BY_DEFAULT=true` turns it on too: set `APP__GRAPHQL__CSRF_PREVENTION__ENABLED=false` beside it to keep the uploads of XTM One working.
:::

## What's next

- [Configure XTM Composer](/deploy/integrations/configure-composer/), for its other settings.
- [Network and ports](/deploy/plan/network/), for every connection of the stack.
- [XTM Suite settings of OpenCTI](/reference/opencti/configuration/#xtm-suite), every key of its links to the other modules.
- [Compatibility matrix](/deploy/upgrade/compatibility/), for the versions that work together.
