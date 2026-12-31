---
title: Trust your certificate authority and proxy
description: Make OpenCTI, OpenAEV, OpenCRQ and XTM One trust your internal certificate authority, send their outgoing traffic through a proxy, and set how OpenAEV agents check certificates.
doc_type: how-to
products:
  - opencti
  - openaev
  - opencrq
  - xtm-one
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - openaev:/deployment/certificate-validation/
---

This page sets how the platforms of the XTM stack handle TLS certificates and proxies on their outgoing connections: to your services, to identity providers, to the tools they integrate with. You get each platform trusting your internal certificate authority (CA) without turning certificate checks off, the outgoing traffic of OpenCTI going through your proxy, and the OpenAEV agents set for your network. To publish the platforms over HTTPS, see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

::diagram{id=deploy-configure-certificates}

## Before you start

- The stack installed as [Install with Docker Compose](/deploy/install/docker-compose/) describes. The changes below go in `docker-compose.override.yml`: see [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml).
- The certificate of your CA in PEM format, the full chain if there are intermediate CAs. The examples use `./certs/internal-ca.pem` on the host, next to `docker-compose.yml`.

## Trust your internal certificate authority

Prefer trusting your CA to turning certificate checks off: wherever a check is on, the platform keeps rejecting every certificate that neither your CA nor a CA it already trusts signed. Some checks of OpenCTI are off by default: turn them on once your CA is trusted, as the OpenCTI tab says. Each platform reads its own setting: a CA that one platform trusts, the others do not.

::::tabs
:::tab[OpenCTI]
OpenCTI runs on Node.js, which reads extra CAs from the file named by `NODE_EXTRA_CA_CERTS`, in addition to its own. This covers its HTTPS calls, such as those to an OpenID Connect provider. Put several CAs in one PEM file, one after the other.

Add these lines to the `opencti` service in `docker-compose.override.yml`, then run `docker compose up -d`:

```yaml
services:
  opencti:
    volumes:
      - ./certs:/opt/opencti/certs:ro
    environment:
      - NODE_EXTRA_CA_CERTS=/opt/opencti/certs/internal-ca.pem
```

The connections to the shared services have their own settings. Each takes the path of a certificate in the container, or its PEM content. A CA set here replaces the system CAs for that connection.

| Connection | CA | Certificate check |
| --- | --- | --- |
| Elasticsearch or OpenSearch | `ELASTICSEARCH__SSL__CA`, or `ELASTICSEARCH__SSL__CA_PLAIN` for a PEM content OpenCTI uses when `ELASTICSEARCH__SSL__CA` is empty | `ELASTICSEARCH__SSL__REJECT_UNAUTHORIZED`, `true` by default |
| Redis, with `REDIS__USE_SSL=true` | `REDIS__CA`, a list | |
| RabbitMQ, with `RABBITMQ__USE_SSL=true` | `RABBITMQ__USE_SSL_CA`, a list | `RABBITMQ__USE_SSL_REJECT_UNAUTHORIZED`, off by default |
| RabbitMQ management API, with `RABBITMQ__MANAGEMENT_SSL=true` | | `RABBITMQ__MANAGEMENT_SSL_REJECT_UNAUTHORIZED`, off by default |
| Mail server | | `SMTP__REJECT_UNAUTHORIZED`, off by default |

Write a list as JSON, for example `'REDIS__CA=["/opt/opencti/certs/internal-ca.pem"]'`. The RabbitMQ and mail server checks are off by default: set them to `true` once the CA is in place.
:::
:::tab[OpenAEV]
OpenAEV adds to the CAs of Java the certificates it finds in the folder named by `OPENAEV_EXTRA-TRUSTED-CERTS-DIR`. Most of its outgoing HTTPS clients use them: the integrations, the calls to OpenCTI and XTM One, the Elasticsearch 9 client, and RabbitMQ when no `OPENAEV_RABBITMQ_TRUST-STORE` is set (with one, OpenAEV checks the AMQP connection against that trust store only, and its calls to the management API against that trust store or the folder). The Elasticsearch 8 client (for an Elasticsearch 8.x server: the Elasticsearch 9.5.7 of xtm-docker gets the Elasticsearch 9 client, which uses the folder), the OpenSearch client, the webhook notifiers and the calls to the AI provider trust only the CAs of Java: for those, add your CA to the trust store of Java in the image.

xtm-docker already sets `OPENAEV_EXTRA-TRUSTED-CERTS-DIR=/opt/openaev/additional_certs` but mounts nothing there. Add the folder to the `openaev` service in `docker-compose.override.yml`, then run `docker compose up -d`:

```yaml
services:
  openaev:
    volumes:
      - ./certs:/opt/openaev/additional_certs:ro
```

- OpenAEV reads only the files whose name ends with `.pem`, and only the first X.509 certificate of each, PEM-armoured or DER-encoded: split a chain into one file per CA.
- It skips an expired certificate, or a file whose content is not a certificate, and keeps the others. A `.pem` file it cannot open, such as one only root can read, stops OpenAEV at start: make the files readable by the user of the container.
- It reads the folder at start: restart OpenAEV after you add a certificate.

:::verify
```bash
docker compose exec openaev ls /opt/openaev/additional_certs
```
It lists `internal-ca.pem`.
:::
:::
:::tab[OpenCRQ]
OpenCRQ runs on Node.js too, and reads extra CAs from the file named by `NODE_EXTRA_CA_CERTS` on the `opencrq` service. Its worker processes inherit the variable, so one setting covers the HTTPS calls of every process. These are its calls to XTM One, at `XTM_ONE__URL`, and to OpenCTI and OpenAEV, at the URLs of their connectors. They also include the services it syncs from, such as Microsoft Graph, Drata and the CVE sources. The variable adds your CA to the public CAs, so these calls keep working.

In xtm-docker, these calls use plain HTTP on the network of the stack, such as `http://xtm-one:4000`. Your CA matters once one of these addresses is an `https://` one it signed. Without it, those calls fail on the certificate, and OpenCRQ shows **XTM One cannot be reached.** for its registration.

```yaml
services:
  opencrq:
    volumes:
      - ./certs:/opt/certs:ro
    environment:
      - NODE_EXTRA_CA_CERTS=/opt/certs/internal-ca.pem
```

- Node.js reads the file once, at start: restart OpenCRQ after you change it.
- Put the whole chain in that one file, one CA after the other.
- A path Node.js cannot read makes it log `Ignoring extra certs from` with the path at start. The calls then fail as if the variable were unset.
:::
:::tab[XTM One]
XTM One runs on Python and ignores `NODE_EXTRA_CA_CERTS`. Most of its HTTPS calls, such as those to OpenCRQ at `OPENCRQ_API_URL`, read the CA bundle named by `SSL_CERT_FILE`, or the folder named by `SSL_CERT_DIR`. Either replaces its default bundle of public CAs instead of adding to it. A few calls ignore both and trust only that default bundle: the calls to XTM Hub and to Supabase, the license requests of the agentic labs to `AGENTIC_LABS_LICENSING_URL`, and the **Test connection** of a custom integration. So does the fetch of the metadata document that an MCP client, such as VS Code, names when it signs in to XTM One. So does the read of XTM One's own client metadata document, at `/api/oauth/client-metadata.json` under `BASE_URL`, before it connects to a remote MCP server that accepts such a document: that read also needs a public address, and when it fails, XTM One registers itself on that server dynamically instead. So does the `web_fetch` of an AI agent that reads the preview of a service started in its sandbox workspace, an `https://` address when `OPENSANDBOX_PROTOCOL` is `https`.

In xtm-docker, XTM One calls OpenCRQ in plain HTTP, at `http://opencrq:3002`. Your CA matters once such an address is an `https://` one it signed. Build one file that holds a bundle of public CAs followed by your CA, so that the calls to public services keep working. Set it on both `xtm-one` and `xtm-one-worker`:

```yaml
services:
  xtm-one:
    volumes:
      - ./certs:/opt/certs:ro
    environment:
      - SSL_CERT_FILE=/opt/certs/ca-bundle.pem
  xtm-one-worker:
    volumes:
      - ./certs:/opt/certs:ro
    environment:
      - SSL_CERT_FILE=/opt/certs/ca-bundle.pem
```

The XTM One images run as the user `1001`, in the group `0`, not as `root`: the files of `./certs` must be readable by that user or that group, such as with `chmod 644`.

The web fetches of the AI agents have their own setting, `WEB_FETCH_TRUSTED_CA_CERTIFICATES`.
:::
::::

:::only{opencti=">=7.261109"}
## Check certificates on every outgoing connection of OpenCTI

`TLS__REJECT_UNAUTHORIZED` sets, in one place, whether OpenCTI checks the certificate of the servers it connects to. It applies to the connections below when they do not set their own check:

- the HTTPS proxy (`HTTPS_PROXY_REJECT_UNAUTHORIZED`), a value also passed to the integrations XTM Composer deploys;
- RabbitMQ and its management API (`RABBITMQ__USE_SSL_REJECT_UNAUTHORIZED`, `RABBITMQ__MANAGEMENT_SSL_REJECT_UNAUTHORIZED`);
- the mail server: the check of its certificate (`SMTP__REJECT_UNAUTHORIZED`) and STARTTLS required before OpenCTI sends its credentials (`SMTP__REQUIRE_TLS`);
- the remote credentials provider of a service;
- the other HTTPS calls that set no SSL verification of their own, such as a synchronization with a remote OpenCTI, or a CSV, RSS or TAXII feed. A JSON feed with no setting of its own checks the certificate whatever this value.

A variable of the list above, when you set it, wins over `TLS__REJECT_UNAUTHORIZED`. Elasticsearch and OpenSearch keep `ELASTICSEARCH__SSL__REJECT_UNAUTHORIZED`, `true` by default. Redis, the S3 file storage (with `S3__USE_SSL=true`, or `MINIO__USE_SSL=true` under the former name that xtm-docker still uses: see [S3 object storage](/deploy/configure/shared-services/#s3-object-storage)), the OpenID Connect providers, the webhook notifiers and the calls to the AI provider always check certificates, whatever its value. So does a JSON feed, unless its own SSL verification is off.

`TLS__REJECT_UNAUTHORIZED` is `false` by default, and OpenCTI logs a warning at each start while it is: `TLS certificate verification is disabled for the outgoing connections that do not set their own option`. xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides it: set `APP__APP_LOGS__LOGS_LEVEL=warn` to see it. A later version turns it on by default. Turn it on once your CA is trusted, so that the change of default does not cut a connection:

```yaml
services:
  opencti:
    environment:
      - NODE_EXTRA_CA_CERTS=/opt/opencti/certs/internal-ca.pem
      - TLS__REJECT_UNAUTHORIZED=true
```

After `docker compose up -d`, the warning is gone from the logs of `opencti` (at the `warn` level), and a connection to a server whose certificate your CA did not sign fails with a certificate error instead of going through.

Check your mail server before you turn it on. When OpenCTI logs in to it (a username, or OAuth2) without `SMTP__USE_SSL=true`, `TLS__REJECT_UNAUTHORIZED=true` also makes it require STARTTLS: a server that does not offer STARTTLS fails, OpenCTI logs `SMTP seems down, email notification may not work` at start, and no email goes out. Set `SMTP__USE_SSL=true` for a server that serves TLS on its port, or `SMTP__REQUIRE_TLS=false` for one that cannot. While STARTTLS is not required, OpenCTI logs at each start that `SMTP credentials may be sent over an unencrypted connection`. Both messages are at the `warn` level, which the `APP__APP_LOGS__LOGS_LEVEL=error` of xtm-docker hides: set `APP__APP_LOGS__LOGS_LEVEL=warn` to see them. A mail server set in :menu[Settings > Security > SMTP configuration], with **Use configuration in interface** on, has its own **Require STARTTLS** switch instead: see the [SMTP configuration](/opencti/administer/smtp/).
:::

The OpenCTI workers are Python processes with settings of their own. In xtm-docker they call the platform in plain HTTP on the network of the stack, at `http://opencti:8080`; these settings matter when `OPENCTI_URL` is an `https://` address, for workers that run elsewhere. Set them on the `worker` service:

| Variable | Default | Effect |
| --- | --- | --- |
| `OPENCTI_SSL_VERIFY` | `false` | `false` accepts any certificate from the platform, so anyone between the workers and the platform can read their token. `true` checks it against the public CAs the worker ships with. The path of a PEM file in the container checks it against the CAs of that file only |
| `HTTPS_CA_CERTIFICATES` | | A CA to trust in addition to the system CAs, as the path of a PEM file in the container or as its PEM content: your internal CA, or the CA of a proxy that inspects TLS. The worker checks the certificate of the platform against both, even when `OPENCTI_SSL_VERIFY` is `false`. The same CAs serve its calls to connectors over HTTPS when `WORKER_LISTEN_API_SSL_VERIFY` is `true` |

For example, for workers that reach `https://cti-ingest.example.com`, whose certificate your internal CA signed:

```yaml
services:
  worker:
    volumes:
      - ./certs:/opt/certs:ro
    environment:
      - OPENCTI_URL=https://cti-ingest.example.com
      - OPENCTI_SSL_VERIFY=true
      - HTTPS_CA_CERTIFICATES=/opt/certs/internal-ca.pem
```

At start, each worker logs `Proxy certificates configured`, whatever the CA is for. The other settings of the workers' calls to the platform are in [Scale](/deploy/operate/scale/#shape-the-calls-of-the-workers-to-the-platform).

XTM Composer and the integrations it runs have their own settings: see [Run integrations behind a proxy](/deploy/integrations/proxy/).

## Send OpenCTI traffic through a proxy

OpenCTI sends its outgoing HTTP and HTTPS requests through the proxy you set, except to the hosts you exclude. The webhook notifiers and the calls to the AI provider never go through it. An OpenID Connect provider goes through it only when its **Use proxy** option is on, and Elasticsearch has its own `ELASTICSEARCH__PROXY`. Add the variables to the `opencti` service in `docker-compose.override.yml`:

| Variable | Default | Set it to |
| --- | --- | --- |
| `HTTP_PROXY` | | The proxy for `http://` URLs, such as `http://proxy.example.com:3128` |
| `HTTPS_PROXY` | | The proxy for `https://` URLs |
| `NO_PROXY` | | The hosts reached directly, comma-separated: host names, patterns with `*`, IP ranges in CIDR notation |
| `HTTPS_PROXY_CA` | `[]` | The CA of a proxy that inspects TLS, as a JSON list of paths or PEM contents |
| `HTTPS_PROXY_REJECT_UNAUTHORIZED` | `false` | `true` to check the certificate of the HTTPS proxy |
| `AWS__PROXY_ENABLED` | `false` | `true` to send the AWS SDK traffic (STS credentials and S3) through the same proxy |

Inside the stack, the platforms call each other on their service names: exclude them, or those calls go to the proxy.

```yaml
services:
  opencti:
    environment:
      - HTTPS_PROXY=http://proxy.example.com:3128
      - HTTP_PROXY=http://proxy.example.com:3128
      - NO_PROXY=localhost,opencti,openaev,xtm-one,elasticsearch,redis,rabbitmq,rustfs
```

OpenCTI applies these values with its own HTTP agents, and clears the proxy variables of its process so that its libraries do not apply them a second time.

## Set how OpenAEV agents check certificates and proxies

Two settings of the OpenAEV instance do not act on the instance: OpenAEV writes them into the installation commands of its agents and into the commands its agents run. They decide how the agents on your endpoints reach the instance.

| Variable on `openaev` | Default | When `true` |
| --- | --- | --- |
| `OPENAEV_UNSECURED-CERTIFICATE` | `false` | The agents accept the certificate of the platform without checking it, for a platform with a self-signed certificate |
| `OPENAEV_WITH-PROXY` | `false` | The agents use the proxy set on the endpoint (`HTTP_PROXY`, `HTTPS_PROXY`). When `false`, they connect directly |

:::warning
`OPENAEV_UNSECURED-CERTIFICATE=true` lets anyone between the endpoints and the platform impersonate it. Prefer a certificate your endpoints trust.
:::

The installation command carries the values of the moment: reinstall an agent to change them on it.

## Serve HTTPS from a platform

A reverse proxy in front of the stack is the simpler way to serve HTTPS: see [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/). OpenCTI and OpenAEV can also serve HTTPS themselves. In xtm-docker, the health checks and the internal URLs (`http://opencti:8080`, `http://openaev:8080`) then all have to change to `https`.

| | OpenCTI | OpenAEV |
| --- | --- | --- |
| Certificate and key | `APP__HTTPS_CERT__CRT`, `APP__HTTPS_CERT__KEY`: paths or PEM contents. `APP__HTTPS_CERT__PASSPHRASE` when the key is encrypted | `SERVER_SSL_ENABLED=true`, with a keystore: `SERVER_SSL_KEY-STORE`, `SERVER_SSL_KEY-STORE-TYPE` (`PKCS12` by default), `SERVER_SSL_KEY-STORE-PASSWORD`, `SERVER_SSL_KEY-ALIAS` |
| Secure cookies | `APP__HTTPS_CERT__COOKIE_SECURE=true` | `OPENAEV_COOKIE-SECURE=true` |

Behind a reverse proxy that serves HTTPS, set the secure cookies too: the browser then sends the session cookie over HTTPS only.

OpenCRQ serves HTTPS on its own port too, with `HTTP_SERVER__HTTPS_CERT__KEY` and `HTTP_SERVER__HTTPS_CERT__CRT`: the paths or PEM contents of an unencrypted key and of its certificate. Its session cookie is always secure. In xtm-docker, every internal address of OpenCRQ then has to start with `https://`: `OPENCRQ_API_URL` on XTM One, and the OpenCRQ `api-url` (`http://opencrq:3002/trpc`) in the `SPRING_APPLICATION_JSON` of OpenAEV. OpenCRQ answers a plain HTTP request on that port with a redirection to HTTPS. See [HTTP and processes](/deploy/configure/opencrq/#http-and-processes).

OpenCTI needs to serve HTTPS itself for the **Client Certificate** login, which reads the user from the certificate the browser presents (see [Authentications](/opencti/administer/authentications/)). When that login is on at start, OpenCTI asks every client for a certificate:

| Variable | Default | Effect |
| --- | --- | --- |
| `APP__HTTPS_CERT__CA` | `[]` | The CAs that sign the client certificates, as a JSON list of paths or PEM contents |
| `APP__HTTPS_CERT__REJECT_UNAUTHORIZED` | `true` | OpenCTI refuses the TLS connection of a client without a certificate signed by one of those CAs. Workers, connectors, scripts and health probes then need a certificate too: set `false` to let them, and the users of other logins, connect without one. The **Client Certificate** login still accepts only a certificate signed by one of those CAs |

OpenCTI reads whether **Client Certificate** is on when it starts: restart it after you turn that login on or off. All settings: [Network and security](/reference/opencti/configuration/#network-and-security).

## What's next

- [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).
- [Configure the shared services](/deploy/configure/shared-services/), for the TLS settings of each service.
- [Run integrations behind a proxy](/deploy/integrations/proxy/), for XTM Composer and the integrations.
- [Harden the deployment](/deploy/operate/harden/).
