---
title: Publish the platforms over HTTPS
description: Publish OpenCTI, OpenAEV, XTM One and OpenCRQ over HTTPS behind a reverse proxy, with HTTP/2, WebSockets, streamed responses, forwarded headers, secure cookies and the right public URLs.
doc_type: how-to
products:
  - suite
personas: [platform-engineer]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/installation/
---

This page puts a reverse proxy in front of the XTM stack, so that users reach each platform on its own host name over HTTPS. The proxy terminates TLS and forwards to the platforms, which keep calling each other inside Docker. The example uses Nginx; any proxy that serves HTTP/2, forwards WebSockets and does not buffer streamed responses works the same way.

::diagram{id=deploy-install-reverse-proxy}

## Before you start

- The stack installed as [Install with Docker Compose](/deploy/install/docker-compose/) describes, with the public URLs set (step 5) and the platforms published on local ports (step 6): OpenCTI on `127.0.0.1:8080`, OpenAEV on `127.0.0.1:8081`, XTM One on `127.0.0.1:8090`, OpenCRQ on `127.0.0.1:8082`.
- A DNS record for each host name, such as `opencti.example.com`, `openaev.example.com`, `xtm-one.example.com` and `opencrq.example.com`, pointing to the proxy.
- A TLS certificate and its key for each host name, or one certificate that covers them all.
- Nginx on the Docker host.

## What the platforms expect

| Need | Why |
| --- | --- |
| The public URL in `.env` | Each platform builds its links and signs its requests to the others with `*_EXTERNAL_SCHEME`, `*_HOST` and `*_PORT`. With TLS, set the scheme to `https` and the port to `443`. |
| WebSockets forwarded | OpenCTI serves its GraphQL subscriptions over a WebSocket on `/graphql`; OpenAEV streams its updates as server-sent events on `/api/tenants/<tenant id>/stream`, which the proxy must not buffer. In XTM One, the XTM One Desktop app, the runners and the relays connect over a WebSocket, and fall back to slower HTTP long-polling without it; the chat does not use one. A relay sends its key in the `Authorization` header of its WebSocket request, and every tab sends its session the same way on its activity stream: XTM One no longer reads either from a `token` parameter of the URL, so the proxy must pass that header on. OpenCRQ uses no WebSocket. The proxy must pass the `Upgrade` and `Connection` headers. |
| HTTP/2 to browsers, for XTM One and OpenCRQ | The XTM One chat streams its answers as server-sent events. Every signed-in tab of XTM One holds its activity stream, and a chat tab also the stream of its conversation and, while an answer is written, the stream of that message. Every signed-in tab of OpenCRQ holds a server-sent events stream too, `/trpc/events.onDataChanged`, which OpenCRQ pings every 10 seconds, and its **Ask Ariane** chat streams under `/api/xtm-one/chat/messages`. A browser opens at most 6 HTTP/1.1 connections per host: over HTTP/1.1, a few open tabs use them all and XTM One stops loading. HTTP/2 carries every stream on one connection. OpenCRQ stops loading the same way. The proxy still reaches XTM One and OpenCRQ over HTTP/1.1. OpenAEV works over HTTP/1.1: the tabs of one browser share one update stream for each user and tenant, which one tab holds and passes on to the others. A tab opens a stream of its own only while no other tab answers within 3 seconds, or in a browser that cannot share one. Each OpenAEV node holds at most 50 update streams per account, across tenants (`openaev.stream.max-per-principal`, in the [openaev.stream block](/reference/openaev/configuration/#openaev-stream)). Beyond, it answers `429` with `Retry-After: 30`: the tab shows **Too many live update connections are open for this account. Live updates will resume automatically.**, loads its pages without live updates, and every tab of that account in the browser waits 30 seconds before it tries again. A stream whose browser reads more slowly than events come is closed once about 1,000 events wait for it (`openaev.stream.buffer-size`): the tab reconnects and reloads. |
| No buffering | Responses that stream, such as subscriptions and the answers of AI agents, must reach the browser as they come. A proxy that buffers the XTM One chat shows each answer only once it is complete. The same goes for the **Ask Ariane** chat of OpenCRQ. |
| A read timeout well above 60 seconds | The XTM One chat streams write a keep-alive every 15 seconds; the **Ask Ariane** chat of OpenCRQ passes on them, and an agent's answer can run for several minutes. When a proxy cuts the connection of an **Ask Ariane** answer before its end, XTM One 1.261230.0 keeps writing the answer and stores it. OpenCRQ tells XTM One that **Stop** ends a turn with a request of its own, so a lost connection no longer stops one. The panel then follows the answer on the stream of the conversation, `/api/xtm-one/chat/conversations/<conversation id>/events`. When XTM One cannot pass the turn on to that stream, such as while its Redis is unreachable, a cut still stops the answer. The conversation then keeps what the agent had written, followed by `This answer was stopped before it was finished: Stop was pressed, or the chat lost its connection.`, and the user sends the message again. The activity stream every signed-in tab of XTM One holds writes its keep-alive only after about a minute without an event, close to Nginx's 60-second default. [Finish the setup of XTM One](/deploy/configure/xtm-one/#finish-the-setup-after-the-install) raises the timeout to 300 seconds, which also covers the long answers of AI agents, and the OpenCRQ server block of [Configure the proxy](#configure-the-proxy) does the same. |
| HTTPS, for OpenCRQ | In production, the session cookie of OpenCRQ is `Secure`, with `SameSite=Lax`, and its pages ask the browser to upgrade their requests to HTTPS. OpenCRQ works only over HTTPS, or on `localhost` or a loopback address such as `127.0.0.1`. |
| Forwarded headers | The platforms read the scheme and the client address from `X-Forwarded-Proto` and `X-Forwarded-For`, each with its own rule. OpenAEV reads them whatever the proxy's address (`server.forward-headers-strategy=framework`). After a single sign-on (SSO) sign-in, OpenAEV reopens the page the user came from only when that page is on its own origin: the one the `Host` and forwarded headers of the request give, or the one of `openaev.base-url` or `openaev.frontend-url`. Otherwise it opens its root, `/`, and logs `SSO return address ignored`, with the origins it compared. OpenAEV limits the requests that carry no session or token to 10 a second per client address, by default (`openaev.ratelimit.default-rps`), on the paths that start with `/api`, `/login`, `/csrf`, `/oauth2`, `/saml2`, `/actuator` or `/xtm`; the pages and static files of its web interface are not limited. It takes that address from the first value of `X-Forwarded-For`: behind a proxy that does not set the header, every user shares the proxy's address, and the sign-in requests of a busy instance answer `429`. See [Rate limiting in OpenAEV](/deploy/operate/harden/#rate-limiting-in-openaev). OpenCTI reads them only from the proxies it trusts, as [Let OpenCTI trust the proxy](#let-opencti-trust-the-proxy) describes. XTM One reads them only from the addresses `FORWARDED_ALLOW_IPS` names, `127.0.0.1` when it is unset, as in xtm-docker: the proxy reaches the container from the gateway of the Docker network. **Trust proxy headers** (`TRUST_PROXY_HEADERS`), in **Settings** > **Access and security** > **Security options**, makes XTM One read them from any peer instead, and take the client address from the leftmost `X-Forwarded-For` value, which a client can write: prefer `FORWARDED_ALLOW_IPS`. Until one of them covers the proxy, the agent-to-agent endpoints of XTM One refuse every request with `403`: set `FORWARDED_ALLOW_IPS` as step 3 of [Finish the setup of XTM One](/deploy/configure/xtm-one/#finish-the-setup-after-the-install) describes. OpenCRQ reads `X-Forwarded-Proto` only to warn about plain HTTP. Without it, OpenCRQ logs `OpenCRQ was opened at http://` with the host, even while users reach it over HTTPS and it works. |
| A public path, for XTM One | XTM One serves its client metadata document at `/api/oauth/client-metadata.json` under its `BASE_URL`, to anyone and without a session. It answers `404` while `BASE_URL` is not on HTTPS. A remote MCP server that accepts such documents reads it from its own network, and takes its URL as XTM One's client ID. Before XTM One presents it to a server, it reads it back itself, directly from its container, without `HTTPS_PROXY` or `SSL_CERT_FILE`. That read must get, within 5 seconds, a `200` answer in `application/json`, uncompressed and without a redirect. The host name must resolve only to public addresses, and its certificate must come from a public certificate authority. Behind a proxy that asks for a sign-in, filters paths or redirects, the read fails. XTM One then registers itself with the server instead, where the server allows it. The MCP server's page shows which, under **OAuth Client**: **Uses a client metadata document** or **Registered automatically with the server**. See [Let XTM One get its own client from remote MCP servers](/deploy/operate/harden/#let-xtm-one-get-its-own-client-from-remote-mcp-servers). |
| Large uploads | Nginx refuses request bodies over 1 MB by default. OpenAEV accepts files up to 5 GB, and writes each upload to disk before it reads it. The import of a scenario, a simulation, injects, a payload or a dashboard is a ZIP archive with tighter limits: OpenAEV refuses it with `400` when its file passes about 111 MB, when it expands past 100 MB, or when one of its files expands past 20 MB. It runs at most 2 of these imports at once, and answers `429` to the next one, with `Too many archive imports are running`. The [openaev.import block](/reference/openaev/configuration/#openaev-import) sets these limits. OpenCRQ accepts a Structured Threat Information Expression (STIX) bundle of up to 100 MB on the **Threats** page. The files attached in **Ask Ariane**, up to 10 in one request, go on to XTM One, which refuses each one over 40 MB. |

:::only{opencti=">=7.261204"}
OpenCTI also counts the open tabs of a session by their WebSocket on `/graphql`, which every signed-in tab keeps open. With **Logout when the last tab is closed** on, in the [authentication settings](/opencti/administer/authentications/), OpenCTI logs a session out once none of its tabs has held that WebSocket for the **Grace period before logout**, 30 seconds by default (`app:session_presence:grace_period`). A proxy that does not forward the WebSocket leaves the tabs uncounted: their session is not logged out when they close.
:::

## Configure the proxy

:::steps
1. Write one server block per platform in `/etc/nginx/conf.d/xtm.conf`. Replace the host names and the certificate paths with yours.

   ```nginx
   server {
       listen 443 ssl;
       server_name opencti.example.com;
       ssl_certificate     /etc/nginx/tls/opencti.example.com.crt;
       ssl_certificate_key /etc/nginx/tls/opencti.example.com.key;
       client_max_body_size 5g;

       location / {
           proxy_pass                  http://127.0.0.1:8080;
           proxy_http_version          1.1;
           proxy_set_header Upgrade    $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_set_header Host       $host;
           proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_cache                 off;
           proxy_buffering             off;
           chunked_transfer_encoding   off;
       }
   }

   server {
       listen 443 ssl;
       server_name openaev.example.com;
       ssl_certificate     /etc/nginx/tls/openaev.example.com.crt;
       ssl_certificate_key /etc/nginx/tls/openaev.example.com.key;
       client_max_body_size 5g;

       location / {
           proxy_pass                  http://127.0.0.1:8081;
           proxy_http_version          1.1;
           proxy_set_header Upgrade    $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_set_header Host       $host;
           proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_cache                 off;
           proxy_buffering             off;
           chunked_transfer_encoding   off;
       }
   }

   server {
       listen 443 ssl;
       http2 on;
       server_name xtm-one.example.com;
       ssl_certificate     /etc/nginx/tls/xtm-one.example.com.crt;
       ssl_certificate_key /etc/nginx/tls/xtm-one.example.com.key;
       client_max_body_size 5g;

       location / {
           proxy_pass                  http://127.0.0.1:8090;
           proxy_http_version          1.1;
           proxy_set_header Upgrade    $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_set_header Host       $host;
           proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_cache                 off;
           proxy_buffering             off;
           chunked_transfer_encoding   off;
       }
   }

   server {
       listen 443 ssl;
       http2 on;
       server_name opencrq.example.com;
       ssl_certificate     /etc/nginx/tls/opencrq.example.com.crt;
       ssl_certificate_key /etc/nginx/tls/opencrq.example.com.key;
       client_max_body_size 110m;

       location / {
           proxy_pass                  http://127.0.0.1:8082;
           proxy_http_version          1.1;
           proxy_set_header Upgrade    $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_set_header Host       $host;
           proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_cache                 off;
           proxy_buffering             off;
           chunked_transfer_encoding   off;
           proxy_read_timeout          300s;
       }
   }
   ```

   `http2 on;` serves XTM One over HTTP/2 to browsers, which its chat needs. The directive exists from Nginx 1.25.1; on an older Nginx, write `listen 443 ssl http2;` instead of the two lines. The OpenCRQ server block sets it too, for its streams. `client_max_body_size 110m` leaves room above the 100 MB of a STIX bundle for the rest of the request. An **Ask Ariane** upload carries up to 10 files in one request, each of up to 40 MB, the limit of XTM One: raise it, up to `410m`, if your users attach several large files at once.

2. Check the configuration and load it.

   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```

   :::verify
   `nginx -t` ends with `test is successful`. Each platform answers its health check through the proxy:

   ```bash
   set -a; . ./.env; set +a
   curl -fsS "https://$OPENCTI_HOST/health?health_access_key=$OPENCTI_HEALTHCHECK_ACCESS_KEY" >/dev/null && echo "OpenCTI OK"
   curl -fsS "https://$OPENAEV_HOST/api/health?health_access_key=$OPENAEV_HEALTHCHECK_KEY" >/dev/null && echo "OpenAEV OK"
   curl -fsS "https://$XTM_ONE_HOST/api/health" >/dev/null && echo "XTM One OK"
   curl -fsS "https://$OPENCRQ_HOST/trpc/health" | grep -q '"status":"ok"' && echo "OpenCRQ OK"
   curl -sS --http2 -o /dev/null -w 'XTM One over HTTP/%{http_version}\n' "https://$XTM_ONE_HOST/api/health"
   curl -fsS "https://$XTM_ONE_HOST/api/oauth/client-metadata.json" | grep -q '"client_id"' && echo "XTM One client metadata OK"
   ```
   Run it from the `xtm-docker` folder, where `.env` is. OpenCRQ does not publish its health check port, so its line calls its public `health` query, which answers `"status":"ok"` with the version of OpenCRQ. The line after it prints `XTM One over HTTP/2`; `HTTP/1.1` means the proxy does not serve HTTP/2 yet. The last line checks that the proxy serves the client metadata document of XTM One without a sign-in.
   :::

3. Mark the session cookies as secure, so that browsers send them over HTTPS only. In `docker-compose.override.yml`, add one variable to the `environment` of two services, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes:

   ```yaml
   services:
     opencti:
       environment:
         - APP__HTTPS_CERT__COOKIE_SECURE=true
     openaev:
       environment:
         - OPENAEV_COOKIE-SECURE=true
   ```

   OpenCRQ needs no variable: its session cookie is already secure in production.

   Then apply the change: Docker Compose recreates the two containers.

   ```bash
   docker compose up -d
   ```

   :::verify
   Sign in to OpenCTI and OpenAEV at their public URL. The sign-in holds when you open another page.
   :::
:::

On Kubernetes, the ingress controller takes the place of Nginx, and each platform's ingress must still meet [What the platforms expect](#what-the-platforms-expect). Give each ingress a `tls` block that names a Secret holding the certificate and its key, issued by a certificate authority the browsers trust. OpenCRQ works only over HTTPS:

```yaml
spec:
  tls:
    - hosts:
        - opencrq.example.com
      secretName: opencrq-tls
```

## Let OpenCTI trust the proxy

OpenCTI takes the client address of a request from `X-Forwarded-For`, and its scheme and host from `X-Forwarded-Proto` and `X-Forwarded-Host`, only when the request comes from a proxy it trusts. Behind a proxy it does not trust, OpenCTI sees every request as coming from the proxy: the activity and audit logs record the proxy's address, and the IP-based protections, such as rate limiting, apply to the proxy instead of to each user. The session cookie is not affected: once `APP__HTTPS_CERT__COOKIE_SECURE=true`, OpenCTI trusts `X-Forwarded-Proto` from any proxy to send its secure cookie.

::::only{opencti=">=7.261207"}
`APP__HTTP__TRUST_ONLY_LISTED_PROXIES` (`app:http:trust_only_listed_proxies`) decides which proxies OpenCTI trusts:

| Value | Proxies OpenCTI trusts |
| --- | --- |
| `false`, the default | A loopback, link-local or private address, and the entries of `TRUST_PROXY_ADDRESSES` (`trust_proxy_addresses`) |
| `true` | A loopback address and the entries of `TRUST_PROXY_ADDRESSES` only |

Its default is the value of `APP__HTTP__SECURE_BY_DEFAULT`, `false`: `APP__HTTP__SECURE_BY_DEFAULT=true` turns it on too, unless you set it to `false` yourself. xtm-docker sets neither. With `true`, the other containers and hosts of your private networks can no longer set the client address of their requests: turn it on once your proxies are listed. See [Harden the deployment](/deploy/operate/harden/).

`TRUST_PROXY_ADDRESSES` takes a JSON list, such as `["203.0.113.10","10.20.0.0/16"]`, or a comma-separated list, such as `203.0.113.10,10.20.0.0/16`. Each entry is an IP address, a CIDR range, or one of the names `loopback`, `linklocal` and `uniquelocal` (the private addresses). A host name, or any other entry, stops OpenCTI at start: it logs `[OPENCTI] Trusted proxies configuration is invalid`, with the entries it refused. Never list an address that every client comes through, such as a Kubernetes node: every client could then choose the address OpenCTI records.

While `APP__HTTP__TRUST_ONLY_LISTED_PROXIES` is `false`, OpenCTI logs two warnings that help you list your proxies first:

- At each start: `[OPENCTI] The client IP address, protocol and host (X-Forwarded-For, X-Forwarded-Proto, X-Forwarded-Host) are accepted from every link-local and private address`.
- For each address that is not listed but whose forwarded headers OpenCTI uses: `[HTTP] An address that is not listed in trust_proxy_addresses sets the client IP address, protocol or host`, with that address as `proxy_address`. OpenCTI logs each address at most once an hour, and at most 1,000 addresses an hour.

xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides both.

In xtm-docker, Nginx on the Docker host reaches OpenCTI from the gateway of the stack's network, a private address. To trust that proxy alone:

:::steps
1. Read the address of the gateway.

   ```bash
   docker network inspect xtm_default --format '{{(index .IPAM.Config 0).Gateway}}'
   ```

   `xtm` is the `COMPOSE_PROJECT_NAME` of `.env`. Step 6 of [Configure the stack](/deploy/install/docker-compose/#configure-the-stack) publishes OpenCTI on `127.0.0.1` only, so only the host reaches it through this gateway. Keep it so: on a port published on every interface, other clients could come through the gateway too.

2. List it, and show the warnings for a while. Under the `opencti` service of `docker-compose.override.yml`, above the `# Pinned versions` line:

   ```yaml
   services:
     opencti:
       environment:
         - TRUST_PROXY_ADDRESSES=172.18.0.1
         - APP__APP_LOGS__LOGS_LEVEL=info
   ```

   Apply it with `docker compose up -d opencti`, then open a few pages of OpenCTI at its public URL.

   :::verify
   ```bash
   docker compose logs opencti | grep -c 'not listed in trust_proxy_addresses'
   ```
   It prints `0`: every address whose forwarded headers OpenCTI uses is listed. Otherwise, the `proxy_address` of each line is another proxy to list, or a client to keep from reaching OpenCTI.
   :::

3. Trust only the listed proxies. Replace the log level line with `APP__HTTP__TRUST_ONLY_LISTED_PROXIES=true`, then apply it with `docker compose up -d opencti`.

   :::verify
   `docker compose ps` shows `opencti` healthy, and you still sign in at its public URL. When it restarts in a loop instead, `docker compose logs opencti` names the entries it refused, after `Trusted proxies configuration is invalid`.
   :::
:::
::::

:::only{opencti=">=7.260811 <7.261207"}
OpenCTI trusts a proxy on a loopback, link-local or private address. If your proxy reaches OpenCTI from a public address, add that address, or its CIDR range, to `TRUST_PROXY_ADDRESSES` (`trust_proxy_addresses`), as a JSON list such as `TRUST_PROXY_ADDRESSES=["203.0.113.10"]`.
:::

:::only{opencti="<7.260811"}
OpenCTI trusts a proxy on a loopback, link-local or private address only. No setting adds other addresses: keep the proxy on a private network with OpenCTI.
:::

All settings: [Network and security](/reference/opencti/configuration/#network-and-security).

::::only{opencti=">=7.261127"}
## Follow a request from the proxy to OpenCTI

OpenCTI answers every HTTP request with an `X-Request-ID` header. It keeps the id the request brings when that id has 1 to 128 letters, digits, dots, underscores or hyphens, and draws a UUID otherwise. It writes the same id, as `request_id`, in the log lines of the request and in its error responses, where the TAXII endpoints name it `error_id`; the errors of the GraphQL API carry it in their `extensions`. The GraphQL subscriptions, over a WebSocket, do not use the header: OpenCTI gives their errors an id of its own. Outside the GraphQL API, the message of a platform failure is only `An unexpected error occurred`: the id is what leads to the full error in the OpenCTI log.

Have Nginx send its own id, `$request_id` (32 hexadecimal characters, which OpenCTI keeps), and write it in its access log, so that one id leads from the proxy's log to OpenCTI's.

:::steps
1. In `/etc/nginx/conf.d/xtm.conf`, add a log format above the server blocks:

   ```nginx
   log_format xtm '$remote_addr [$time_local] "$request" $status request_id=$request_id';
   ```

2. In the server block of OpenCTI, add an access log under `client_max_body_size`, and the header under the other `proxy_set_header` lines of `location /`:

   ```nginx
   access_log /var/log/nginx/opencti.access.log xtm;
   proxy_set_header X-Request-ID $request_id;
   ```

3. Check the configuration and load it, as in step 2 of [Configure the proxy](#configure-the-proxy).

   :::verify
   ```bash
   set -a; . ./.env; set +a
   curl -sSI "https://$OPENCTI_HOST/health" | grep -i '^x-request-id'
   tail -n 1 /var/log/nginx/opencti.access.log
   ```
   Run it from the `xtm-docker` folder. The `curl` command prints the `X-Request-ID` header, and the last line of the access log ends with the same id.
   :::
:::
::::

## Serve a platform under a path

Give each platform its own host name in the XTM stack. OpenCTI, OpenAEV and XTM One can each be served under a path, such as `https://example.com/opencti`, but the other services of `docker-compose.yml` reach them at the root of their service name (`http://opencti:8080`, `http://openaev:8080`, `http://xtm-one:4000`), so every internal URL would have to change too.

| Platform | Setting | Public URL |
| --- | --- | --- |
| OpenCTI | `app:base_path`, environment variable `APP__BASE_PATH=/opencti` | Keep the base URL without the path: OpenCTI adds the base path to it. The WebSocket moves to `/opencti/graphql`. |
| OpenAEV | `server.servlet.context-path=/openaev` | Put the path in `openaev.base-url`: `https://example.com/openaev`. |
| XTM One | `BASE_PATH=/xtm-one`; `BASE_PATH_MODE`, `auto` by default, says whether the proxy keeps the path or strips it | Put the path in `BASE_URL` and `FRONTEND_URL`: `https://example.com/xtm-one`. See [Public URL and reverse proxy](/deploy/configure/xtm-one/#public-url-and-reverse-proxy). |

## Serve HTTPS from OpenCTI itself

Without a proxy, OpenCTI can serve HTTPS on its own port: set `APP__HTTPS_CERT__KEY` and `APP__HTTPS_CERT__CRT` (`app:https_cert:key` and `app:https_cert:crt`) to the paths of the key and the certificate inside the container, or to their PEM contents, and `APP__HTTPS_CERT__PASSPHRASE` if the key is encrypted. OpenCRQ can do the same with `HTTP_SERVER__HTTPS_CERT__KEY` and `HTTP_SERVER__HTTPS_CERT__CRT`: see [HTTP and processes](/deploy/configure/opencrq/#http-and-processes). A reverse proxy remains the simpler choice for the whole stack, since OpenAEV and XTM One need TLS too. To trust the certificates of the services the platforms call, see [Trust your certificate authority and proxy](/deploy/configure/certificates/).

## What's next

- [Connect the modules to each other](/deploy/configure/connect-modules/), to check that the platforms still reach each other with their public URLs.
- [Harden the deployment](/deploy/operate/harden/), for security headers, sessions and rate limiting.
- [Check that the platforms are healthy](/deploy/operate/health-probes/), to monitor the platforms through the proxy.
