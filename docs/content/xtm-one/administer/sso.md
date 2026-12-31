---
title: Configure single sign-on
description: Sign people in to XTM One through OpenID Connect or SAML, decide who gets an account, map SAML groups, secure local sign-in and sessions, and show people their recent sign-ins.
doc_type: how-to
products:
  - xtm-one
personas: [admin, platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-12-28
migrated_from:
  - xtm-one:/deployment/authentication/
---

XTM One signs people in with a local password, through OpenID Connect (OIDC) with the Authorization Code flow, or through SAML 2.0 as a service provider. The sign-in methods and the account rules are set in :menu[Administration > Settings > Access and security > Authentication], stored in the database, and applied without a restart. The session bounds are in **Security options**, and a few switches (the XTM Hub gate, password resets while local sign-in is off, the Terms of Use) are deployment variables. This page connects an identity provider, decides who gets an account and with which role, and keeps the sign-in safe: local fallback, two-factor authentication, session lifetime and login history. Single sign-on and the login history require the Enterprise Edition; local sign-in, two-factor authentication and sessions do not. How roles and groups decide what people reach is in [How access works in XTM One](/xtm-one/concepts/access/).

::diagram{id=xtm-one-administer-sso-flow}

## Before you start

- Your account is an administrator.
- For single sign-on and the login history, XTM One is in Enterprise Edition, from a connected instance in Enterprise Edition or an XTM One license: see [Activate the Enterprise Edition](/xtm-one/administer/editions/#activate-the-enterprise-edition). Without it, the **Single Sign-On (SSO)** card reads "Single sign-on requires Enterprise Edition. Without a license no provider is offered and password sign-in stays on.", and the **OpenID Connect (OIDC)** and **SAML 2.0** switches cannot be turned on. See [Single sign-on without the Enterprise Edition](#single-sign-on-without-the-enterprise-edition).
- `BASE_URL` is the address people open XTM One at, `https://xtm-one.grand-meridian.example` for example: the addresses you register in the identity provider are built from it.
- For OIDC, an application registered in your identity provider, with its client ID and client secret. For SAML, the metadata URL of your identity provider.
- The client secret can be read from a vault instead of being stored: see [Keep secrets in your vault](/xtm-one/administer/secret-vaults/).

## Connect OpenID Connect :ee[]

:::steps

1. Open :menu[Administration > Settings > Access and security > Authentication] and click **Configure**.
2. In your identity provider, set the redirect URI shown under **Set the OIDC Redirect URI in your identity provider to:**, `{BASE_URL}/api/auth/oidc/callback`.
3. Turn on **OpenID Connect (OIDC)** and fill in the fields:

   | Field | What to enter |
   | --- | --- |
   | **Display Name** | The label of the sign-in button, **Microsoft** by default. Required |
   | **Discovery URL** | The provider's `/.well-known/openid-configuration` URL, not the issuer alone. For Keycloak, `https://<host>/realms/<realm>/.well-known/openid-configuration`. Required unless you fill the three manual endpoints |
   | **Client ID**, **Client Secret** | From the application of your identity provider, stored encrypted and never shown again. Required the first time; once one is stored, leave the field empty to keep it |
   | **Scopes** | `openid`, `email` and `profile` by default. Press Enter after each scope, and keep `openid` and `email` |
   | **Advanced: Manual endpoint URLs (if not using discovery)** | The **Authorization URL**, **Token URL** and **UserInfo URL**, all three, only for a provider without discovery |

4. Click **Test connection**. It fetches the discovery document and says what is missing; saving does not depend on it.
5. Decide **On-the-fly user creation** and **Automatically admin users** (below), then click **Save** in the bar at the bottom, which shows **Unsaved changes** while the form differs from what is stored.

:::

A method switched on is saved only with its required fields, marked with an asterisk: **Save** then moves to the first empty one, which reads "This field is required."

::screenshot{id=xtm-one-administer-sso-authentication alt="The OpenID Connect section in edit mode, filled for Grand Meridian: the Display Name, the Entra ID discovery URL with Test connection, the client fields, the redirect URI to register, and On-the-fly user creation on with Automatically admin users off."}

XTM One takes the email from the email claim or, when the provider sends none, from `preferred_username` (OIDC) or the NameID (SAML). Make sure that value is the person's real address: it matches and creates accounts. A sign-in with none of them is refused. The name and job title are updated from the provider's claims at each sign-in.

## Connect SAML 2.0 :ee[]

:::steps

1. Open :menu[Administration > Settings > Access and security > Authentication] and click **Configure**.
2. In your identity provider, create a SAML application with the values the screen shows:
   - **Identifier (Entity ID): Required**: `{BASE_URL}/api/auth/saml/metadata`, unless you set your own **SP Entity ID**.
   - **Reply URL (Assertion Consumer Service URL): Required**: `{BASE_URL}/api/auth/saml/acs`.
   - The email claim, used to match and create accounts, and optionally the display name, the job title and the group memberships.
3. Turn on **SAML 2.0**, give a **Display Name** (**Corporate SSO** by default) and the **IdP Metadata URL**, both required. Leave **SP Entity ID** empty unless your identity provider already knows XTM One under another identifier.
4. Leave **Requested Authentication Context** off to accept every authentication method of the provider (certificates, MFA, FIDO2). On, the request asks for password-based authentication.
5. Decide the account rules and the group mapping (below), then click **Save**.

:::

## Decide who gets an account

XTM One matches a single sign-on to an account in this order:

1. the account already linked to that identity (its SSO subject);
2. otherwise the account with the same email, local or not, which is then linked;
3. otherwise a new account, with the **User** role.

| Setting | Default | Effect |
| --- | --- | --- |
| **On-the-fly user creation** (OIDC and SAML, each its own) | On | Off, only existing accounts can sign in through that method: everyone else is refused until an administrator or an invitation creates their account. |
| **Allowed email domains** (**New accounts**) | Empty: any domain | New accounts, from local registration or single sign-on, only for an address at one of these domains. Exact match: `grand-meridian.example` does not admit `eu.grand-meridian.example`. Existing accounts keep signing in. |
| **Automatically admin users** (OIDC and SAML, each its own) | Off | On, everyone who signs in through that method is made an administrator at each sign-in, existing accounts included. Turning it off demotes nobody. |

:::warning[Keep Automatically admin users off]
On, it makes every person your identity provider lets in an administrator of XTM One. Promote administrators by hand on their page instead, and check the **Users** tab of :menu[Administration > Users and groups], filtered on the **Admin** role, after turning it off.
:::

The domain of a single sign-on comes from the email the identity provider asserts. With a multi-tenant provider, make sure it asserts verified addresses only.

A disabled account is refused before anything changes on it: no profile update, no new link, no group synchronization. The refusal is recorded in :menu[Administration > Audit logs] as `login_refused`.

### Map SAML groups

**Automatic Groups Mapping** (on by default; the summary of the section then reads **Auto-sync groups from IdP**) synchronizes the person's groups at each SAML sign-in: they join the XTM One groups named in the assertion and leave the groups the mapping put them in that it no longer names. A group an administrator added them to by hand stays until the assertion names it; the mapping then manages it. **Auto join** groups always stay. **Auto-create Groups** (on by default, available while the mapping is on) creates a group of the assertion that does not exist yet; off, the groups that do not exist in XTM One are ignored. Each group it creates is recorded in :menu[Administration > Audit logs], under the person who signed in. When the sync takes the last active member out of a group, the open decisions waiting on that group go to another recipient, the administrators last. XTM One reads the group claims of Microsoft Entra ID, Okta, ADFS and generic SAML providers. OIDC has no group mapping.

A group that keeps people off a model provider (an exclusion on its **Access**) follows your directory this way. See [Set up the platform in Settings](/xtm-one/administer/settings/#ai-and-models).

### Let the XTM Hub decide

When people reach XTM One through the XTM Hub, the XTM Hub can decide who may sign in through OIDC and who is an administrator. Set `XTM_HUB_ADMIN_GROUP` to the role that means administrator in the XTM Hub claim, and set `PLATFORM_ID`. It then wins over **Automatically admin users**: the XTM Hub also demotes. The bootstrap account of `ADMIN_EMAIL` (`admin@filigran.io` when unset) is never demoted, and while **Local Authentication** is on, local sign-in stays available if the gate is wrong. Like OIDC, the gate requires the Enterprise Edition. It does not depend on the registration of the platform on the XTM Hub, a separate step: see [Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/). See [XTM Hub sign-in gate](/reference/xtm-one/configuration/#xtm-hub-sign-in-gate).

## Keep local sign-in as a fallback

| Setting | Default | Effect |
| --- | --- | --- |
| **Local Authentication** (**Allow email & password login**) | On | Off, everyone signs in through single sign-on, administrators included. The very first account can always be created. Turning it off requires the Enterprise Edition, like single sign-on itself. |
| **Local Registration** (**Allow local registration**) | Off | On, anyone can create an account from the sign-in page, within the allowed domains. |

Before turning **Local Authentication** off, make sure an administrator signs in through single sign-on: an identity provider outage then locks everyone out. Accounts also come from an administrator or an invitation: see [How access works in XTM One](/xtm-one/concepts/access/#create-an-account).

A password reset link still works while **Local Authentication** is off, by default: **Forgot password?** sends one, an administrator can issue one, and the new password opens a session that does not go through the identity provider. Two-factor authentication is still asked where the account has it, and the **Security audit** warns. To refuse resets while local sign-in is off, set `PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN=true` on the platform: no link is sent, an administrator's request is refused, and a link already sent no longer works, the bootstrap administrator's included. Keep an administrator who signs in through single sign-on first. Without the Enterprise Edition, password sign-in is on, so resets work again. See [Security switches](/reference/xtm-one/configuration/#security-switches).

## Single sign-on without the Enterprise Edition

Single sign-on, OIDC and SAML alike, is in force only while XTM One is in Enterprise Edition. The XTM Hub sign-in gate goes through OIDC, so it stops with it. On a deployment without the Enterprise Edition, or once it ends, XTM One keeps the stored configuration but signs people in with these rules:

- The sign-in page offers no provider, and password sign-in is on, even where **Local Authentication** was turned off.
- **Local Registration** stays on only where **Local Authentication** and **Local Registration** were both on. **Allowed email domains** still apply.
- The overview of the **Single Sign-On (SSO)** card shows the rules in force, not the stored ones. You can still edit and save the stored configuration, but the **OpenID Connect (OIDC)** and **SAML 2.0** switches cannot be turned on, nor **Local Authentication** turned off.
- An account that signs in only through single sign-on has no password. Give it one with **Set** on its page in :menu[Administration > Users and groups], or let the person use **Forgot password?** on the sign-in page. That password stops working when the Enterprise Edition is back: the person signs in through the identity provider again.

The configuration applies again as it was stored as soon as the Enterprise Edition is back, with no restart.

When an XTM One license alone keeps the Enterprise Edition and single sign-on or SCIM depends on it (a provider on, **Local Authentication** off, or an active SCIM token), administrators see a banner on every page during the last 30 days before it ends, grace period included: "The license ends on {date}.". It adds "Single sign-on then stops: users sign in with a password." while a provider is on or **Local Authentication** is off, and "SCIM provisioning then only deactivates and deletes accounts." while a SCIM token is active. **Renew the license** opens :menu[Administration > Filigran Experience], where the license is entered. A connected instance in Enterprise Edition also keeps XTM One in Enterprise Edition: the banner then does not show. See [When the Enterprise Edition ends](/xtm-one/administer/editions/#when-the-enterprise-edition-ends).

## When a sign-in fails

After an OIDC failure, or when XTM One refuses the account, the person returns to the sign-in page with a short message and a marker in the address. The details go to the server log, never to the page. A SAML response XTM One cannot validate (signature, audience, expiry) or that carries no email stops instead on a bare error message of the server in the browser, such as `SAML IdP did not return an email`.

| `?sso_error=` | When |
| --- | --- |
| `cancelled` | They declined the consent screen of the identity provider. |
| `not_provisioned` | No account matches and none is created: on-the-fly creation is off, or the domain is not allowed. |
| `account_deactivated` | Their account is disabled. |
| `not_authorised` | The XTM Hub did not entitle them to this instance. |
| `misconfigured` | The discovery URL or the endpoints gave no usable authorization or token endpoint. |
| `failed` | Any other error, or the provider was unreachable, slow or rate-limiting. |

## Two-factor authentication

Each person can add a six-digit code from an authenticator app, in their profile. XTM One asks for it after the first factor whatever the method, local, OIDC or SAML, and the consent page of an MCP client too. It stacks with the identity provider's own multi-factor authentication. Enabling it gives 10 single-use recovery codes. API keys, channel bots and the tokens of OpenCTI, OpenAEV and OpenCRQ are not affected.

The code step of a sign-in lasts 5 minutes, checks five codes at most, recovery codes included, and completes one sign-in. After the fifth wrong code, or once the step has expired, the web app reads "Your verification session has expired. Please sign in again.", and the person starts again from their password or their identity provider.

When a person loses their device and their codes, **Reset two-factor** on their **Profile** tab clears the enrollment. Changing `SECRET_KEY` makes every enrollment unreadable: recovery codes still work, and administrators reset the others.

## Bound the sessions

A sign-in opens a web session. Two settings of :menu[Administration > Settings > Access and security > Security options] bound it, applied on every server within 5 seconds:

| Field | Variable | Default | Effect |
| --- | --- | --- | --- |
| **Absolute session lifetime (minutes)** | `JWT_EXPIRE_MINUTES` | `10080` (7 days) | The session ends this long after the sign-in, even while it is used. Lowering it ends the older sessions on their next request. |
| **Idle session timeout (minutes)** | `SESSION_IDLE_TIMEOUT_MINUTES` | `0` (off) | The session ends after this long without a click, a key or a scroll; 5 minutes at least. The web app warns a minute before. It needs Redis: while Redis is unreachable, sessions are not ended for inactivity. |

The variable wins over the field. A day or less for the lifetime and 5 to 30 minutes of idle time are what the **Security audit** counts as enforced. After a session ends, people using single sign-on choose their provider again on the sign-in page: XTM One never opens it on its own.

Signing out ends the web session on the server too, not only in the browser: its token is refused from then on, and the other tabs of that browser return to the sign-in page. Only that session ends, with an impersonation started from it. The person's other sessions, such as another browser or XTM One Desktop, their API keys and the MCP clients they authorized keep working. Each sign-out is recorded in :menu[Administration > Audit logs] as `logout`. A sign-out needs Redis: while Redis is unreachable, the browser forgets the session, but its token stays valid until its lifetime ends.

## Show people their recent sign-ins :ee[]

The login history lets each person check their own last successful sign-ins, in the **Recent sign-ins** card of **My Profile**, and report one they did not make. It requires the Enterprise Edition. The **Login history** card, under the single sign-on card of :menu[Administration > Settings > Access and security > Authentication], sets how many are shown, for everyone:

| Field | Default | Effect |
| --- | --- | --- |
| **Sign-ins shown** | `5` | From `0` to `50`, saved with **Save**. `0` hides the **Recent sign-ins** card. |

::screenshot{id=xtm-one-administer-sso-login-history alt="The Login history card under the single sign-on settings of Authentication, with Sign-ins shown set to 5 and its Save button."}

A sign-in is listed with its date and its method: **Password**, **SSO (OpenID Connect)**, **SSO (SAML)**, **XTM One Desktop** or **Password (MCP authorization)**. The history is read from :menu[Administration > Audit logs]: the purge of old audit entries keeps, for each person, as many listed sign-ins as the history shows, and at least the last one. What each person sees is described in [Set up your profile and API keys](/xtm-one/use/profile/).

## Terms of Use

Where AI is licensed, an administrator accepts Filigran's Terms of Use once for the whole platform, after signing in, and again when `TERMS_OF_USE_VERSION` changes. Until then, the web sessions of the other people stop on a screen asking them to contact their administrator. API keys, channel bots and the accounts of `TERMS_OF_USE_EXEMPT_EMAILS` are never gated. `TERMS_OF_USE_ENABLED=false` removes the screen, for a company that collects that acceptance elsewhere.

:::example[Sign the Grand Meridian staff in with Microsoft Entra ID]
Hélène Marchetti connects Microsoft Entra ID to `https://xtm-one.grand-meridian.example`. In Entra ID, she registers an application "XTM One" with the redirect URI `https://xtm-one.grand-meridian.example/api/auth/oidc/callback`, and puts its client secret in the company vault.

In :menu[Administration > Settings > Access and security > Authentication], **Configure**:

| Field | Value |
| --- | --- |
| **OpenID Connect (OIDC)** | On |
| **Display Name** | `Grand Meridian` |
| **Discovery URL** | `https://login.microsoftonline.com/grand-meridian.example/v2.0/.well-known/openid-configuration` |
| **Client ID** | The application ID of "XTM One" |
| **Client Secret** | **From a vault**: `vault://corp/secret/xtm-one/entra#client_secret` |
| **On-the-fly user creation** | On |
| **Automatically admin users** | Off |
| **Allowed email domains** | `grand-meridian.example` |
| **Local Authentication** | On, for the bootstrap account |

**Test connection** answers **The Discovery URL is usable.** Camille Roux signs in with **Grand Meridian** the next morning: her account is created with the **User** role, and Hélène adds her to **CTI team**. A contractor with an address outside `grand-meridian.example` is sent back with `?sso_error=not_provisioned`.

In the **Login history** card below, Hélène sets **Sign-ins shown** to `10`: Camille's **Recent sign-ins** then lists up to her last ten sign-ins, each marked **SSO (OpenID Connect)**.

Marc Dupuis sets the session bounds in the deployment:

```bash
JWT_EXPIRE_MINUTES=1440
SESSION_IDLE_TIMEOUT_MINUTES=30
```
:::

## What's next

- [How access works in XTM One](/xtm-one/concepts/access/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Security switches](/reference/xtm-one/configuration/#security-switches)
