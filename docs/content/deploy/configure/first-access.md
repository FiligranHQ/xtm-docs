---
title: Sign in the first time and keep an emergency account
description: Set the bootstrap admin of OpenCTI, OpenAEV and XTM One, and the admin token of OpenCRQ, sign in the first time, and keep a local account that still works when single sign-on fails.
doc_type: how-to
products:
  - opencti
  - openaev
  - opencrq
personas: [platform-engineer, admin]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - opencti:/deployment/authentication/
  - openaev:/deployment/authentication/
---

Each platform of the XTM stack creates its first administrator from `.env`: the bootstrap admin. This page explains how the three bootstrap admins behave, how to sign in the first time and change their passwords, and how to keep one of them as a break-glass account, a local account that still works when single sign-on (SSO) is down. OpenCRQ has no bootstrap admin: its users sign in through XTM One, and its optional admin token works on its API only. Configuring SSO itself is in [Configure single sign-on](/opencti/administer/sso/).

::diagram{id=deploy-configure-first-access}

## Before you start

- The stack installed as [Install with Docker Compose](/deploy/install/docker-compose/) describes.
- Shell access to the host, to read and change `.env`.

## The bootstrap admins

| Platform | Variables in `.env` | Passed to the platform as | Rules |
| --- | --- | --- | --- |
| OpenCTI | `XTM_ADMIN_EMAIL`, `OPENCTI_ADMIN_PASSWORD`, `OPENCTI_ADMIN_TOKEN` | `APP__ADMIN__EMAIL`, `APP__ADMIN__PASSWORD`, `APP__ADMIN__TOKEN` | A valid email address and a UUID token. OpenCTI does not start while the password or the token is `ChangeMe` |
| OpenAEV | `XTM_ADMIN_EMAIL`, `OPENAEV_ADMIN_PASSWORD`, `OPENAEV_ADMIN_TOKEN` | `OPENAEV_ADMIN_EMAIL`, `OPENAEV_ADMIN_PASSWORD`, `OPENAEV_ADMIN_TOKEN` | A valid email address and a UUID token |
| XTM One | `XTM_ADMIN_EMAIL`, `XTM_ONE_ADMIN_PASSWORD` | `ADMIN_EMAIL`, `ADMIN_PASSWORD` | One `XTM_ADMIN_EMAIL` for the three platforms: XTM One matches users by email. A password of 72 bytes at most |

Every platform applies these values again **at every start**: it creates the admin the first time, then resets it to the values of `.env`. OpenCTI and OpenAEV reset the email, the password and the token of their admin; OpenAEV skips a variable left empty. XTM One finds its admin by `XTM_ADMIN_EMAIL` and resets its password: a new address creates another admin, or takes over the account of XTM One that already has it, see the XTM One tab of [Keep a break-glass account](#keep-a-break-glass-account). Three consequences:

- A password changed in the interface lasts until the next restart. Change it in `.env`.
- Anyone who can read `.env` and restart the stack can take over the admin accounts. Keep `.env` readable by its owner only (`chmod 600 .env`) and out of version control.
- In xtm-docker, the admin tokens are also the credentials of the services that call the platforms: the OpenCTI worker and connectors, the OpenAEV collectors and injectors, XTM Composer, the link between OpenCTI and OpenAEV, the OpenCTI and OpenAEV connectors of OpenCRQ, and the link from OpenAEV to OpenCRQ, which uses `OPENCRQ_ADMIN_TOKEN`. They read the admin token variables of `.env`, so they follow a change of token. The three export connectors use `CONNECTOR_EXPORT_FILE_STIX_TOKEN`, `CONNECTOR_EXPORT_FILE_CSV_TOKEN` and `CONNECTOR_EXPORT_FILE_TXT_TOKEN` instead when you set them; empty, as in `.env.sample`, they use `OPENCTI_ADMIN_TOKEN`.

:::only{opencti=">=7.261127"}
### Checks of the OpenCTI admin password

At every start, OpenCTI also checks the value of `APP__ADMIN__PASSWORD` twice, unless `APP__ADMIN__EXTERNALLY_MANAGED=true`:

| Check | Fails when | Warning in the logs | Setting that stops the start instead |
| --- | --- | --- | --- |
| Default value | The password is `changeme`, ignoring case, such as `CHANGEME`. The exact `ChangeMe` of `.env.sample` stops OpenCTI anyway: see the table above | `Default credentials are configured, change them`, which names `app:admin:password` | `APP__CREDENTIALS__SECURE_BY_DEFAULT=true` |
| Password policy | The password fails the **Local password policies** of the **Local** strategy, in :menu[Settings > Security > Authentications] | `The admin password (app:admin:password) does not match the local password policy`, with the rules it fails | `APP__ADMIN__SECURE_BY_DEFAULT=true` |

Both settings are `false` by default: OpenCTI starts and logs the warning, never the password. xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides warnings. A later version turns both settings on by default. The default policy has no rule, so it accepts any password until an administrator sets one.

With `APP__ADMIN__SECURE_BY_DEFAULT=true`, OpenCTI also refuses to save a password policy that the admin password fails, with the message `The configured admin password (app:admin:password) does not match this password policy`. Change the admin password first, as [Change an admin password](#change-an-admin-password) describes, then the policy.

The default value check also covers the health check key, `OPENCTI_HEALTHCHECK_ACCESS_KEY`, except its exact value `ChangeMe`, which keeps `/health` closed, and the credentials of the shared services: see [Replace the default credentials of the services](/deploy/configure/shared-services/#replace-the-default-credentials-of-the-services).
:::

### OpenCRQ

OpenCRQ keeps no password and has no sign-in form: XTM One signs its users in, and the account of `XTM_ADMIN_EMAIL` is its super administrator. See [Sign in to OpenCRQ](/deploy/configure/opencrq/#sign-in-to-opencrq).

`APP__ADMIN__TOKEN` on the `opencrq` service is a token for the API, the counterpart of the admin tokens of OpenCTI and OpenAEV. It signs nobody in to the interface. xtm-docker sets it from `OPENCRQ_ADMIN_TOKEN` of `.env`, which `init-env.sh` draws as a UUID version 4.

| `APP__ADMIN__TOKEN` | What OpenCRQ does |
| --- | --- |
| Unset | Both uses below are off. `/api/xtm/peer-tokens` answers `404` |
| A UUID version 4 | A request with `Authorization: Bearer` and this token acts as the service account `Deployment admin token`, which OpenCRQ creates in the **Admin** group of the initial tenant, the tenant of `INITIAL_TENANT__ID`. The token also opens `/api/xtm/peer-tokens`, where a deployment manager gives another XTM module a service account and a token in that tenant, and `/api/xtm/peer-tokens/revoke` |
| Another value | OpenCRQ does not start, and names the key |

OpenCRQ applies it at every start, like the other platforms: it creates or updates the `Deployment admin token` account, and keeps no copy of the token, so a new value replaces the old one at the next start. The initial tenant is the one OpenCRQ creates at its first start, as [Configure OpenCRQ](/deploy/configure/opencrq/#connectors-of-each-tenant) describes. If it does not exist when OpenCRQ starts, OpenCRQ refuses the token on the API. After the initial tenant was deleted, the next start recreates it, with the same identifier, only when no tenant is left: the token then works again. While other tenants remain, it is not recreated, and the token stays refused.

To cut the token off the API at once, choose **Disable** for the `Deployment admin token` service account of the initial tenant: see [Let integrations sign in with service accounts](/opencrq/administer/service-accounts/). No restart is needed, and a restart does not enable it again. The account does not guard `/api/xtm/peer-tokens`: only unsetting `APP__ADMIN__TOKEN` and restarting OpenCRQ closes it.

A script that provisions another module calls these two endpoints with `Authorization: Bearer` and the value of `APP__ADMIN__TOKEN`, without a session or a tenant:

| Call | Body | Answer |
| --- | --- | --- |
| `POST /api/xtm/peer-tokens` | `consumer`, `name`, `email` and `token_name`, such as `{"consumer": "openaev", "name": "OpenAEV", "email": "openaev@example.com", "token_name": "opencrq-link"}` | `200` with `user_id`, `email`, `name`, `token_name` and `token`. OpenCRQ finds the account by its email, in lower case, creates it or renames it, and puts it in the **Connectors** group. It revokes the account's live tokens of that `token_name`, then issues a new one, which never expires and starts with `flgrn_ocrq_tkn_`. The answer is the only place the token shows |
| `POST /api/xtm/peer-tokens/revoke` | `email` and `token_name` | `200` with `revoked`, the number of tokens revoked |

A call again with the same email gives the same account and replaces its token. A missing or wrong token answers `401`, and an invalid body `400`, with the faults in `issues`.

## Sign in the first time

:::steps
1. Read the admin accounts in `.env`.

   ```bash
   grep -E '^(XTM_ADMIN_EMAIL|(OPENCTI|OPENAEV|XTM_ONE)_ADMIN_PASSWORD)=' .env
   ```

2. Open each platform at its public URL, `http://localhost:8080` for OpenCTI, `http://localhost:8081` for OpenAEV and `http://localhost:8090` for XTM One with the values of `.env.sample`, and sign in with `XTM_ADMIN_EMAIL` and the password of the platform.

   :::verify
   Each platform opens with the admin signed in.
   :::
:::

## Change an admin password

:::steps
1. Set the new password in `.env`. For OpenCTI:

   ```bash
   NEW=$(openssl rand -hex 24)
   sed -i.bak "s/^OPENCTI_ADMIN_PASSWORD=.*/OPENCTI_ADMIN_PASSWORD=${NEW}/" .env
   ```

   Use `OPENAEV_ADMIN_PASSWORD` or `XTM_ONE_ADMIN_PASSWORD` for the other platforms.

   :::only{opencti=">=7.261127"}
   The new password of OpenCTI must pass its **Local password policies**: see [Checks of the OpenCTI admin password](#checks-of-the-opencti-admin-password). `openssl rand -hex 24` draws lowercase letters and digits only. When the policy also asks for uppercase letters or symbols, add them, such as with `NEW="$(openssl rand -hex 24)-X"`. With `APP__ADMIN__SECURE_BY_DEFAULT=true`, a password the policy refuses stops OpenCTI at step 2, and `docker compose logs opencti` shows `The admin password (app:admin:password) does not match the local password policy`.
   :::

2. Recreate the container so that it reads the new value.

   ```bash
   docker compose up -d
   ```

   :::verify
   After the platform is healthy again (`docker compose ps`), the new password signs you in and the old one is refused.
   :::
:::

## Keep a break-glass account

When users sign in through SSO only, an outage, a misconfiguration or an expired certificate of the identity provider locks everyone out, administrators included. A break-glass account is a local administrator kept for that case, and used only then. The bootstrap admin is that account: its password is in `.env`, and the platforms apply it at every start.

To keep it usable, leave local authentication on next to SSO. The sign-in page then shows the email and password form with the SSO buttons. Regular users sign in through SSO; the bootstrap admin uses the form when SSO fails.

::diagram{id=deploy-configure-first-access-break-glass}

::::tabs
:::tab[OpenCTI]
Local authentication is the **Local** strategy of :menu[Settings > Security > Authentications]. Leave it enabled. The interface lets you turn it off only while the Enterprise Edition is active and another strategy is enabled.

The sign-in form checks an email and a password against each enabled LDAP provider first, then against the local accounts. The bootstrap admin is the exception to the **Local** switch: OpenCTI accepts its email and password even while **Local** is disabled. The sign-in page shows the form only while **Local** or an LDAP provider is enabled. So with an LDAP provider in place, the bootstrap admin can still sign in through the form when the directory is down.

If local authentication was disabled and SSO no longer works:

1. Add this variable to the `opencti` service in `docker-compose.override.yml`, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes:

   ```yaml
   services:
     opencti:
       environment:
         - APP__AUTHENTICATION__FORCE_LOCAL=true
   ```

2. Run `docker compose up -d`. At start, OpenCTI turns local authentication back on and logs `[MIGRATION-SAFETY] No other provider available, forcing local_auth to enabled`, at the `warn` level: xtm-docker sets `APP__APP_LOGS__LOGS_LEVEL=error`, which hides it.

   :::only{opencti=">=7.261215"}
   While `APP__AUTHENTICATION__FORCE_LOCAL=true` is set, the sign-in form checks the local accounts first, then the LDAP providers. An LDAP provider that never answers or fails on its configuration, such as an invalid URL, no longer keeps the bootstrap admin out. For another account, a wrong local password counts toward the **Account lockout policy** only when every LDAP provider refuses the sign-in too.
   :::

3. Sign in with `XTM_ADMIN_EMAIL` and `OPENCTI_ADMIN_PASSWORD`, fix the SSO strategy, and check that the **Local** strategy is enabled.
4. Remove the variable from `docker-compose.override.yml`, then run `docker compose up -d` again.

OpenCTI also turns local authentication back on by itself at start when no other way to sign in is usable, for example after the Enterprise Edition license that SSO needs has expired.

:::only{opencti=">=7.261204"}
The **Account lockout policy** of the **Local** strategy never locks the bootstrap admin: OpenCTI counts none of its failed passwords or two-factor codes. When repeated failures have locked the other administrators, the bootstrap admin signs in and unlocks them. The policy is off on a platform upgraded to 7.261204.0 and on for a new one: see [Authentications](/opencti/administer/authentications/).
:::

:::only{opencti=">=7.261210"}
The password of the bootstrap admin never expires: the **Password validity duration in days** of the **Local** strategy does not apply to it, as `.env` sets that password. OpenCTI never stops the bootstrap admin at sign-in to ask for a new password.
:::

For the other ways back in (a platform administrator locked by `app:admin:externally_managed`, providers that fail since the upgrade to 7.260224, the IP allow list), see [If you are locked out](/opencti/administer/authentications/#if-you-are-locked-out).

:::warning
`APP__ADMIN__EXTERNALLY_MANAGED=true` locks the bootstrap admin at every start. Set it only if another administrator can always sign in: it removes the break-glass account.
:::
:::
:::tab[OpenAEV]
Local authentication is a setting of the platform, `OPENAEV_AUTH-LOCAL-ENABLE`. xtm-docker sets it to `true` in the `openaev` service. Keep it when you enable SSO with `OPENAEV_AUTH-OPENID-ENABLE=true` or `OPENAEV_AUTH-SAML2-ENABLE=true`: the three settings are independent, and the sign-in page shows the form above one button per SSO provider.

If local authentication was turned off, set `OPENAEV_AUTH-LOCAL-ENABLE=true` again in the `openaev` service of `docker-compose.override.yml`, run `docker compose up -d`, and sign in with `XTM_ADMIN_EMAIL` and `OPENAEV_ADMIN_PASSWORD`.
:::
:::tab[XTM One]
Local authentication is the **Allow email & password login** switch, under **Local Authentication** in **Settings** > **Access and security** > **Authentication** of XTM One, on by default. While it is off, nobody can sign in with a password: leave it on to keep the bootstrap admin as a break-glass account.

Single sign-on and SCIM provisioning :ee[] come with a Filigran license in XTM One, or with a connected OpenCTI or OpenAEV instance whose Enterprise Edition license XTM One validated. Without it, XTM One offers no SSO button and accepts passwords whatever the **Allow email & password login** switch says, and the switch cannot be turned off. When the license ends, the bootstrap admin therefore signs in with its password, even on a platform that was SSO only, and SCIM only reads and deactivates accounts: an account the identity provider removes is deactivated, not erased. An administrator can then give a password to an account that signed in through SSO only, on its page of **Users and groups**: that password stops working when the license is back. While SSO or a SCIM token is in use and the Filigran license alone keeps the Enterprise Edition, administrators see a banner from 30 days before it ends, "The license ends on" with its date, and the link **Renew the license**, which opens the **Enterprise Edition** card of :menu[Administration > Filigran Experience]. A connected OpenCTI or OpenAEV whose Enterprise Edition XTM One validated keeps the edition: no banner then. See [What each edition of XTM One brings](/xtm-one/administer/editions/).

XTM One refuses to demote, disable or delete the account of `XTM_ADMIN_EMAIL`, and at every start gives it back the administrator role and re-enables it. When XTM Hub decides who is an administrator of XTM One, it never demotes this account.

No account of XTM One changes its own email in **My Profile**, and XTM One refuses any change of the email of this account, on its page of **Users and groups** or through System for Cross-domain Identity Management (SCIM): whoever holds that address is the platform administrator. To use another address, change `XTM_ADMIN_EMAIL` in `.env` and run `docker compose up -d`: XTM One then creates an admin account with that address, or, when an account already has it, gives that account the password of `.env`, the administrator role, and enables it again. It leaves the account of the previous address as it was, an administrator still. OpenCTI and OpenAEV, which read the same variable, change the email of their admin instead.
:::
:::tab[OpenCRQ]
OpenCRQ has no local account to keep: **Sign in with XTM One** is its only way in, and the account of `XTM_ADMIN_EMAIL` is its super administrator. The break-glass account of XTM One is therefore the one of OpenCRQ too: once it has signed in to XTM One with its password, it opens OpenCRQ.

When XTM One does not answer, the sign-in page of OpenCRQ shows **XTM One is unavailable** and nobody can sign in to the interface until XTM One is back. The token of `APP__ADMIN__TOKEN` does not depend on XTM One and still works on the API: see [OpenCRQ](#opencrq).
:::
::::

:::tip
Store the passwords of the bootstrap admins in your secret store, with the procedure to use them, and review the audit logs after each use.
:::

## What's next

- [Configure single sign-on](/opencti/administer/sso/), for the identity provider of each platform.
- [SSO migration from environment variables to UI](/deploy/upgrade/breaking-changes/opencti/7-260224-sso-migration/), if OpenCTI still takes its SSO from the environment.
- [Harden the deployment](/deploy/operate/harden/), for sessions and the other security settings.
