---
title: Manage login providers in the UI
description: Create and edit OpenCTI login providers (OIDC, SAML, LDAP, headers, certificate) in the Authentications screen, map groups, and set password and session policies.
sidebar_position: 7
doc_type: how-to
products:
  - opencti
personas: [admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/authentication-via-ui/
---

The **Authentications** screen holds every way users can log in to OpenCTI: the local form, the single sign-on (SSO) providers, and the platform-wide login policies. This page walks you through adding an OpenID Connect (OIDC), SAML or LDAP provider, mapping its groups, hardening the login, and recovering if you lock yourself out. Read [Configure single sign-on](/opencti/administer/sso/) first to choose a strategy.

## Before you start

- **Edition.** The **Local** provider works in every edition. The others need a license :ee[]: OIDC, SAML, LDAP, **HTTP headers** and **Client Certificate**. Without a license, you can still create providers, but their **Status** shows the Enterprise Edition chip and OpenCTI refuses the logins that go through them. The local form, the password policy, two-factor authentication, sessions and the IP allow list work without the license. See [Editions and licensing](/start/editions/).
- **Capabilities.** **Manage authentication** opens the screen. It lets you create, edit and delete OIDC, SAML and LDAP providers, and edit the IP allow list. Some settings check another capability:
  - editing **Local**, **HTTP headers** and **Client Certificate**, and **Enforce two-factor authentication**, also needs **Manage credentials**;
  - **Max concurrent sessions (0 equals no maximum)** needs **Manage parameters**.

  :::only{opencti=">=7.261204"}
  **Last logins shown in the user profile (0 to hide them)** needs **Manage parameters** too, and the Enterprise Edition license: OpenCTI reads the logins from the activity log.
  :::

- `app:base_url` is the URL users reach OpenCTI at (see [Basic parameters](/reference/opencti/configuration/#basic-parameters)). The callback URLs shown in the forms are built from it.
- You can register an application at your identity provider (IdP) and read the claims or attributes it returns.
- You know the password of a local account with **Manage authentication**, in case a provider fails. See [If you are locked out](#if-you-are-locked-out).

## Find your way in the screen

Open :menu[Settings > Security > Authentications]. From top to bottom, the screen shows:

- **Platform-wide settings**: **Two-factor authentication** and **Sessions**. See [Set platform-wide login policies](#set-platform-wide-login-policies).
- **Built-in strategies**: **Local**, **HTTP headers** and **Client Certificate**. They always exist: you can turn them on or off and edit them, not delete them. Their **Authentication type** is `FORM` for a login form and `SSO` for a login button.
- **SSO providers**: your OIDC, SAML and LDAP providers. **Authentication strategy** shows the protocol and the login type, such as `OIDC (SSO)` or `LDAP (FORM)`. Their **Status** is **Active**, **Disabled**, **Starting** while the provider loads, or **Error** when it is enabled but failed to start.

:::only{opencti=">=7.260811"}
The **IP access allow list** card sits under the platform-wide settings.
:::

::screenshot{id=opencti-sso-in-the-ui-authentications alt="The Authentications screen with the two-factor and session settings at the top, the Local, HTTP headers and Client Certificate strategies, then the list of SSO providers with their status and the Create Authentication button."}

If the screen shows a banner about environment variables instead of the list of SSO providers, `app:authentication:force_env` is on. The providers then come from the configuration file, and a change made here to a strategy is not taken into account, except the password policies of **Local**. The other settings of the screen still apply. See [Configure single sign-on](/opencti/administer/sso/#configure-the-providers).

## Add an OIDC provider

:::steps

1. Click **Create Authentication** and choose **Create OIDC**.
2. Enter a **Configuration name**. It names the provider in the list and, unless you set a **Login button label**, on the login button. Under the name, **Callback URL** shows `<base URL>/auth/<identifier>/callback`. The identifier is the name in lower case, with dashes in place of other characters.

   ::screenshot{id=opencti-sso-in-the-ui-oidc-form alt="The Create OIDC Authentication panel with its Configuration, Groups and Organizations tabs, the Configuration name field and, under it, the Callback URL line that fills in from the name."}

3. Register that callback URL as a redirect URI of a new client application at your IdP. To keep a URL that is already registered, open **Callback URL**:
   - **Override identifier** lets you type the **Provider identifier** yourself, in lower-case letters, digits and dashes. Renaming the provider then no longer changes its URL.
   - **Override callback URL** lets you type a **Callback URL override**, for example when a proxy in front of OpenCTI rewrites paths. It must still contain `/auth/<identifier>/callback`. Otherwise a red icon warns you, and the IdP sends users back to a URL that OpenCTI does not answer.
4. Fill in **Issuer** (the base URL of the IdP, where OpenCTI reads its discovery document), **Client ID** and **Client secret**. For the secret, choose **Set a new secret** or **Use external secret** (see [Keep secrets out of the database](#keep-secrets-out-of-the-database)).
5. Check the **User information mapping**. The defaults read the standard claims: `user_info.email`, `user_info.name`, `user_info.given_name` and `user_info.family_name`. **Email expression** and **Name expression** are required, and OpenCTI refuses a login that returns no email.
6. Open **Protocol & Scopes** if the IdP needs more than the defaults (see the table below).
7. Open the **Groups** tab and map the IdP groups (see [Map groups and organizations](#map-groups-and-organizations)). Do the same in **Organizations** if you segregate data by organization.
8. Leave **Enable OIDC authentication** on and click **Create**. The status turns **Starting**, then **Active** once OpenCTI has reached the issuer. **Error** means it could not: open **Logs**.

:::

| Setting in **Protocol & Scopes** | Default | Effect |
| --- | --- | --- |
| **Scopes (comma-separated, defaults to openid email profile)** | `openid email profile` | The scopes OpenCTI asks for. Add the one your IdP needs to return groups, for example `groups` |
| **Audience** | Empty | Sent as the `audience` parameter of the authorization request, for IdPs that require it |
| **Logout remote** | Off | On logout, OpenCTI also sends the user to the end-session endpoint of the IdP, which ends their IdP session. When it is off, only the OpenCTI session ends, and the next click on the login button may log the user back in without a password |
| **Logout callback URL** | Empty | Where the IdP sends the user after a remote logout (`post_logout_redirect_uri`). Register it at the IdP. Used only with **Logout remote** |
| **Use proxy** | Off | OpenCTI reaches the issuer through the outgoing proxy of the platform, `HTTPS_PROXY` or `HTTP_PROXY`, unless the IdP host is in `NO_PROXY`. Turn it on when the platform has no direct internet access. See [Network and security](/reference/opencti/configuration/#network-and-security) |

:::example[Log in with Microsoft Entra ID through OpenID Connect]
Grand Meridian Hotels signs its staff in with Microsoft Entra ID, and OpenCTI is reached at `https://opencti.example.com`. The platform reaches the internet only through the corporate proxy.

- **Configuration name**: `Entra ID`. **Callback URL** shows `https://opencti.example.com/auth/entra-id/callback`: register it as a web redirect URI of the app registration in Entra ID.
- **Login button label**: `Log in with Microsoft Entra ID`.
- **Issuer**: `https://login.microsoftonline.com/3f6c2a1e-8b4d-4e2a-9c71-5d0e8f2b7a14/v2.0`, the v2.0 endpoint of your tenant.
- **Client ID**: the application (client) ID of the app registration, for example `0b7e5c9d-2f41-4a8e-b6d3-91c4e7a20f55`.
- **Client secret**: **Use external secret**, then `entra_client_secret (env)`, defined as `SECRETS__ENTRA_CLIENT_SECRET__VALUE` in the platform configuration. The secret never reaches the database.
- **User information mapping**: keep the defaults. The userinfo endpoint of Entra ID returns `email`, `name`, `given_name` and `family_name`.
- **Protocol & Scopes**: **Use proxy** on, since `HTTPS_PROXY=http://proxy.example.com:3128` is set on the platform. **Logout remote** on, with **Logout callback URL** `https://opencti.example.com/`, so that logging out of OpenCTI on a shared front-desk workstation also ends the Entra session.
- **Groups** tab: see [the mapping example](#map-groups-and-organizations).

The login page then shows a `Log in with Microsoft Entra ID` button, and the first login of each employee creates their account.
:::

## Add a SAML provider

Click **Create Authentication**, choose **Create SAML**, and enter a **Configuration name** in the **Create SAML Authentication** panel. The callback URL is the assertion consumer service (ACS) URL to register at the IdP. It is built and overridden the same way as for OIDC. Then fill in:

| Field | What to enter |
| --- | --- |
| **Issuer** | The identifier of OpenCTI at the IdP (its entity ID). It must match the client registered there exactly |
| **SAML URL (entry point)** | The URL of the IdP where OpenCTI sends the login request |
| **IDP certificate** | The certificate of the IdP, in PEM format, used to check its responses |

The defaults read the user from the `email` and `name` attributes, the groups from `groups` and the organizations from `organizations`. Change them to the attribute names your IdP sends.

**Want assertion signed** and **Want authn response signed** make OpenCTI reject a response whose assertion, or whose whole response, the IdP did not sign. Turn on the one your IdP signs.

To sign the requests OpenCTI sends:

- Fill in **Private key**, under **IDP certificate**.
- In **Security & Signing**, fill in **Signing certificate** and register the same certificate at the IdP.
- Choose the **Signature algorithm** and enter the **Digest algorithm** the IdP expects, for example `sha256`. The algorithm is `sha1`, `sha256` or `sha512`; **None** leaves the choice to the SAML library. Prefer `sha256` or above.

To receive encrypted assertions, fill in **Decryption private key** in **Security & Signing**, and give the matching **Decryption certificate** to the IdP. On the IdP, choose AES-128 or AES-256 (CBC or GCM) for the assertion, and RSA-OAEP-MGF1P for the key.

**Identifier format (NameID)**, in **Security & Signing**, is the NameID format OpenCTI asks for, for example `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`. Leave it empty unless the IdP rejects the request because of its NameID policy.

**Request behavior** changes the login request itself. Leave every switch off unless your IdP needs it:

| Setting | Effect when on, or when filled |
| --- | --- |
| **Logout remote** | On logout, OpenCTI also sends a SAML logout request to the IdP, which ends the IdP session |
| **Force reauthentication** | The IdP asks for credentials at every login, even when the user already has an IdP session |
| **Disable requested authn context** | The request no longer states how the user must authenticate. Turn it on when the IdP refuses logins made in another way, for example with Windows integrated authentication or a passwordless method |
| **Authentication context (comma-separated)** | The authentication context classes to request instead, for example `urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport` |
| **Disable request ACS URL** | The request no longer carries the callback URL: the IdP uses the one registered for the client |
| **Skip request compression** | OpenCTI sends the request without deflate compression, for IdPs that cannot read it |
| **SSO Binding type** | `HTTP-Redirect` or `HTTP-POST`: how the request travels to the IdP |

Paste a key or a certificate with its `-----BEGIN` and `-----END` lines and its line breaks, or on one line without those two lines. If your IdP exports PKCS12, convert it: `openssl pkcs12 -in keystore.p12 -out newfile.pem -nodes`.

:::tip
When the IdP rejects a signed request, compare the certificate fingerprints on both sides with `openssl x509 -in signing-cert.pem -noout -fingerprint -sha256`. Then check the algorithm, the binding and the **Issuer**. Decryption fails with `oaep decoding error` when the key does not match the certificate at the IdP. It also fails when the IdP uses another OAEP digest: try SHA-1 there.
:::

:::example[Log in through the SAML provider of a sharing community]
The Harbor sharing community runs a SAML identity provider at `idp.example.com`, where OpenCTI is registered as the client `opencti`.

- **Configuration name**: `Harbor community SSO`, which gives the callback URL `https://opencti.example.com/auth/harbor-community-sso/callback` to register at the IdP.
- **Issuer**: `opencti`, exactly as the client is named at the IdP.
- **SAML URL (entry point)**: `https://idp.example.com/realms/cti/protocol/saml`.
- **IDP certificate**: the signing certificate from the metadata of the IdP, pasted with its `BEGIN` and `END` lines.
- **Want assertion signed**: on, so that OpenCTI refuses an assertion the IdP did not sign.
- **Request behavior**: **Logout remote** on, so that leaving OpenCTI also ends the community session.
- **Groups** tab: keep `groups` in **Groups expressions** and map `harbor-analysts` to **Platform group** Harbor analysts.

Leave **Enable SAML authentication** on and click **Create**. Members of the community then log in with the button, and land in Harbor analysts when the IdP lists them in `harbor-analysts`.
:::

## Add an LDAP provider

LDAP checks the login and password typed in the login form against your directory. Click **Create Authentication**, choose **Create LDAP**, enter a **Configuration name** in the **Create LDAP Authentication** panel, then fill in:

| Field | What to enter |
| --- | --- |
| **LDAP URL** | The directory server, for example `ldaps://dc.example.com:636` |
| **Bind DN** and **Bind credentials** | The account OpenCTI uses to search the directory |
| **Search base** and **Search filter** | Where and how to find the user. `{{username}}` is replaced by the login typed, for example `(mail={{username}})` |
| **Group base** and **Group filter** | Where and how to find the user's groups. `{{dn}}` is replaced by the user's distinguished name, for example `(member={{dn}})` |

The defaults read the email from `mail`, the name from `givenName` and the groups from `cn`. **Enable LDAP authentication** is on by default: the login page shows the form as soon as you click **Create**.

**Search & Authentication** holds the rest. Most directories need none of it:

| Setting | Default | Effect |
| --- | --- | --- |
| **Allow self-signed certificates** | Off | Accepts a directory certificate that no trusted authority signed. Only for a test directory: anyone on the network path could then impersonate the server and read passwords |
| **Search attributes (comma-separated)** | All | The user attributes to read. Keep the ones your mapping uses, such as `mail,givenName,sn` |
| **Group search attributes (comma-separated)** | All | The group attributes to read. Keep the one in **Groups expressions**, such as `cn` |
| **Username field** and **Password field** | `username` and `password` | The names of the form fields that carry the login and the password. The OpenCTI login form always sends `username` and `password`: leave both empty or set them to these names. Any other name makes every login fail |
| **Credentials lookup** | Empty | Stored with the provider, but this version does not use it to log in. Leave it empty |

:::example[Check logins against Active Directory]
The hotel group keeps its accounts in Active Directory, and people log in with their email address and directory password.

- **Configuration name**: `Corporate directory`.
- **LDAP URL**: `ldaps://dc.example.com:636`, so that passwords travel over TLS.
- **Bind DN**: `CN=svc-opencti,OU=Service Accounts,DC=example,DC=com`, a read-only account. **Bind credentials**: **Use external secret**, then `ldap_bind_password (env)`.
- **Search base**: `OU=Staff,DC=example,DC=com`. **Search filter**: `(mail={{username}})`, to match the email typed in the form.
- **Group base**: `OU=Groups,DC=example,DC=com`. **Group filter**: `(member={{dn}})`.
- **Search & Authentication**: **Allow self-signed certificates** off, since the domain controller has a certificate from the corporate authority, which the platform trusts.
- **Groups** tab: map `CTI-Analysts` to CTI analysts and `SOC-Analysts` to SOC analysts.

A member of the `CTI-Analysts` directory group who logs in with `ana.duval@example.com` lands in CTI analysts.
:::

## Map groups and organizations

The **Groups** and **Organizations** tabs work the same way for every provider except **Local**. Read [how a login provisions the account](/opencti/administer/sso/#how-a-login-provisions-the-account) for the rules behind them.

| Setting | What it does |
| --- | --- |
| **Groups expressions** | Where to read the groups in what the IdP returns. For OIDC, use `user_info.<claim>` for the userinfo endpoint, or `tokens.id_token.<claim>` and `tokens.access_token.<claim>` for a claim inside a token. Quote a claim that contains dots: `user_info."https://idp.example.com/groups"` |
| **Groups splitter** | The character that separates several groups in one value, such as `,` |
| **Groups mapping** | Pairs of **Provider group** and **Platform group**. The platform group must exist with this exact name, or OpenCTI refuses the login, unless **Auto create groups** is on |
| **Default groups** | Groups given to every user of this provider, whatever the IdP returns |
| **Auto create groups** | Creates a mapped group that does not exist yet. The new group has no role and no marking. Its maximum confidence level is `app:group_confidence_level:max_confidence_default`, 100 by default: see [Organize users in groups](/opencti/administer/groups/#confidence-levels) |
| **Prevent platform default groups association** | New users of this provider do not get the groups granted by default at user creation |

:::only{opencti=">=7.260811"}
**Extend platform groups** keeps the groups a user received in OpenCTI by hand. At login, OpenCTI adds the mapped groups and the provider's **Default groups**, and removes only the mapped groups the IdP no longer returns.
:::

The **Organizations** tab has the same settings for organizations: **Organizations expressions**, **Organizations splitter**, **Organizations mapping** (**Provider organization** and **Platform organization**), **Default organizations** and **Auto create organizations**. To put users in the platform organization, map the value to the exact name of that organization. The special value `settings_platform_organization` does not work as a target in this version: OpenCTI looks for an organization with that name, refuses the login when **Auto create organizations** is off. When it is on, the user does land in the platform organization, but OpenCTI also creates an empty organization named `settings_platform_organization`.

To find the right expression, log in once, click **Logs** on the row of the provider and open an entry. Its details show every claim the IdP returned. For example, groups in a custom claim of the ID token need the expression `tokens.id_token.<tenant-id>_groups`. A mapping then turns `Admin` into `Administrators`.

:::example[Map Entra ID groups found in the ID token]
With the groups claim turned on in the app registration, Entra ID puts the object IDs of the user's groups in the ID token, not their names:

```json
{
  "email": "ana.duval@example.com",
  "name": "Ana Duval",
  "groups": ["8d2f4c1a-6b3e-4f7d-9a21-0c5e7b9d3f48", "5a90e3d2-7c14-4f8b-a6e5-3b21d9c8f710"]
}
```

In the **Groups** tab of the Entra ID provider:

- **Groups expressions**: `tokens.id_token.groups`.
- **Groups mapping**: **Provider group** `8d2f4c1a-6b3e-4f7d-9a21-0c5e7b9d3f48`, **Platform group** `CTI analysts`. Add a second line for the Entra group of the SOC, mapped to `SOC analysts`.
- **Auto create groups**: off, so that a typing error blocks the login instead of creating an empty group.
- **Prevent platform default groups association**: on, so that Entra users get only the groups you mapped.

Ana lands in CTI analysts only: the second object ID has no mapping and is ignored.
:::

## Keep secrets out of the database

Client secrets, private keys and bind credentials can be stored in two ways:

- **Set a new secret** stores the value in the database, encrypted with the platform encryption key. When you edit the provider, **Keep existing secret** leaves it unchanged.
- **Use external secret** stores only the name of a secret defined in the OpenCTI configuration. OpenCTI reads its value when the provider starts.

Define an external secret as `SECRETS__<NAME>__VALUE`: it appears in the list as `<name> (env)`. To fetch it from CyberArk instead, set `SECRETS__<NAME>__CREDENTIALS_PROVIDER__SELECTOR=cyberark` and the CyberArk variables:

```bash
SECRETS__OIDC_CLIENT_SECRET__CREDENTIALS_PROVIDER__SELECTOR=cyberark
SECRETS__OIDC_CLIENT_SECRET__CREDENTIALS_PROVIDER__CYBERARK__URI=https://cyberark.example.com/AIMWebService/api/Accounts
SECRETS__OIDC_CLIENT_SECRET__CREDENTIALS_PROVIDER__CYBERARK__APP_ID=opencti
SECRETS__OIDC_CLIENT_SECRET__CREDENTIALS_PROVIDER__CYBERARK__SAFE=cti
SECRETS__OIDC_CLIENT_SECRET__CREDENTIALS_PROVIDER__CYBERARK__OBJECT=oidc
SECRETS__OIDC_CLIENT_SECRET__CREDENTIALS_PROVIDER__CYBERARK__FIELD_TARGETS=["client_secret"]
```

OpenCTI splits the CyberArk content on `:` and gives each part to a field of `FIELD_TARGETS`, in order. When a value itself contains `:`, choose another separator with `SECRETS__<NAME>__CREDENTIALS_PROVIDER__CYBERARK__DEFAULT_SPLITTER`. If CyberArk cannot be reached, OpenCTI logs `Remote credentials data fail to fetch, fallback`, and a provider whose required secret is missing shows the **Error** status. Each field then appears in the **Use external secret** list as `<name>:<field> (cyberark)`, here `oidc_client_secret:client_secret (cyberark)`.

## Add a setting the form does not show

Each OIDC, SAML and LDAP form ends with **Extra configuration**. Click **+**, choose a type, and enter the key and the value of an option of the underlying Passport library. OpenCTI passes it as is.

## Configure the built-in strategies

Click **Update** on the row of a built-in strategy to edit it, in the **Update Local Authentication**, **Update HTTP Headers Authentication** or **Update Client Certificate Authentication** panel.

**Local** is the email and password form. Its panel turns it off with **Enable local authentication** and sets the **Local password policies**. The policies set the minimum and maximum length, and the minimum number of symbols, digits, words, lowercase and uppercase characters. `0` means no constraint.

:::only{opencti=">=7.260811"}
**Password validity duration in days** makes passwords expire: above `0`, a password expires that many days after it was set. The user must then set a new one before doing anything else. When they do, their other sessions end. To force a change now, click **Force password change** in the user's **Password** tab. For several users, select them in the users list and update their **Force password change date**.

Changing the duration moves the expiry date of every local account by the difference: from 90 to 30 days, a password due in 80 days is then due in 20, and one due in 50 days has already expired. Going from `0` to a duration gives every local account that duration from now. Setting `0` clears every expiry date. The change leaves out the users created by single sign-on.
:::

:::only{opencti=">=7.261210"}
A user whose password has expired sets the new one on the login screen. After their email and password, or at their next request when the password expires during a session, the screen shows **New password** and **Confirmation**, with the password policies, and an **Update** button. With two-factor authentication, the one-time code comes first. Until the user clicks **Update**, the session can only change the password or log out: OpenCTI refuses every other request with `PASSWORD_CHANGE_REQUIRED`. Once the password is saved, the platform opens.

The expiry applies to the local password only:

- A user of single sign-on or LDAP changes it only after logging in with their local password, never when logging in through their provider or with an API token.
- The platform administrator defined by `app:admin:email` never has to change it, even though it gets an expiry date like the other local accounts: its password comes from the platform configuration.
- For a local account, an API token or [API Basic authentication](#make-scripts-use-api-tokens-instead-of-passwords) is refused until the password is changed.
:::

Before you turn local login off, log in through another provider and check the groups and organizations you got. The switch stays locked while no other provider is enabled, and without the Enterprise Edition license, which the other providers need.

:::only{opencti=">=7.261127"}
With `app:admin:secure_by_default` set to `true`, OpenCTI refuses a password policy that the password of the platform administrator, `app:admin:password`, does not meet. Saving it fails with `The configured admin password (app:admin:password) does not match this password policy, and app:admin:secure_by_default is enabled: the platform would refuse to start. Change the admin password first`. The same check runs at every start: while the key is `false`, the default, a mismatch only logs a warning; once it is `true`, the platform refuses to start. Neither check applies when `app:admin:externally_managed` is `true`. See [Basic parameters](/reference/opencti/configuration/#basic-parameters).
:::

**HTTP headers** logs users in from headers that a reverse proxy sets after authenticating them. Turn on **Enable header authentication**, then enter the header names in the **User information mapping** (by default `x-email`, `x-name`, `x-firstname` and `x-lastname`) and in the **Groups** tab. **Logout URI** is saved with the strategy, but this version does not use it: after logout, OpenCTI sends the user back to the page they came from, and the proxy headers can log them in again at the next click on the login button. **Headers audit**, filled with **Add** and a **Header name**, is saved with the strategy too, but this version does not use it either: OpenCTI records none of these headers. To record a header with every action, such as the `x-request-id` header that your proxy adds, list it in `app:audit_logs:trace_request_headers`, which holds `user-agent` and `x-forwarded-for` by default. See [Choose what activity is recorded](/opencti/configure/activity/configuration/#send-activity-to-your-log-pipeline). Only use this strategy behind a proxy that removes these headers from incoming requests: anyone who can send them directly can log in as anyone.

**Client Certificate** logs users in with a certificate chosen in the browser. Turn on **Enable client certificate authentication**. By default it reads the email from `subject.emailAddress`, the name from `subject.CN`, the groups from `subject.OU` and the organizations from `subject.O`. Leave the first and last name expressions empty when your certificates have no such fields. It needs OpenCTI to serve HTTPS itself (`app:https_cert:*`, see [Network and security](/reference/opencti/configuration/#network-and-security)). Otherwise its status stays **Disabled**, with the warning **Client certificate requires the platform to be configured with HTTPS**.

::::only{opencti=">=7.261117"}
## Stop users from reusing a password

**Number of recent passwords that cannot be reused (0 equals disabled)**, in the **Update Local Authentication** panel, refuses a new password that matches one of the last passwords of the account. The count includes the current password: `1` refuses only the current one, `5` the current one and the four before it. It accepts `0` to `24`; `0`, the default, turns the rule off.

::screenshot{id=opencti-authentications-password-history alt="The Update Local Authentication panel with Number of recent passwords that cannot be reused set to 5, under Password validity duration in days."}

The rule applies to every local account, whoever sets the password: the user in their profile, at a forced change or after a forgotten password, or an administrator in the user's **Password** tab. It leaves out the users of a single sign-on provider and the service accounts, which have no password of their own. Each password form lists the rule in its **Password security policies** box: **Must be different from your last {count} passwords** for the user, **Must be different from the last {count} passwords** for an administrator, with your count in place of `{count}`. A reused password gets **This password has already been used recently. Please choose a different one.**, and the password stays as it was.

OpenCTI stores one-way hashes of the old passwords, never the passwords themselves. It starts remembering when you turn the rule on: until then, it knows only the current password of each account. Lowering the count deletes the hashes no longer needed at once. `0` deletes every stored history, so turning the rule back on starts from scratch. An account that moves to single sign-on loses its history too.

While the rule is on, password changes are also limited per account and per person submitting them: 5 attempts in 15 minutes by default, successful ones included. Beyond that, the form shows **Too many password change attempts. Please try again in a few minutes.** One person's attempts never block another's: an administrator can still reset the password of an account someone is guessing on. Change the limit with `app:password_change:max_attempts` (`APP__PASSWORD_CHANGE__MAX_ATTEMPTS`) and `app:password_change:window_seconds` (`APP__PASSWORD_CHANGE__WINDOW_SECONDS`), see [Network and security](/reference/opencti/configuration/#network-and-security).

A refused reuse goes to the platform logs as `Password reuse refused`, and, with the Enterprise Edition, to the activity log with the `password_reuse` operation. Scripts that change passwords through the API must send the password on its own while the rule is on: an update that also changes another field fails with `The password must be changed on its own`.

:::example[Keep hotel staff from cycling back to an old password]
Grand Meridian Hotels makes local passwords expire every 90 days, and its auditors ask that a password not come back within a year and a half.

- **Password validity duration in days**: `90`.
- **Number of recent passwords that cannot be reused (0 equals disabled)**: `6`, the current password and the five before it, about 18 months of changes.
- The default limit of 5 attempts in 15 minutes stays: no setting to add to the platform configuration.

When Ana Duval's password expires, OpenCTI refuses the one she used last spring, and accepts a new one.
:::
::::

::::only{opencti=">=7.261127"}
## Make scripts use API tokens instead of passwords

**Allow API Basic authentication**, in the **Update Local Authentication** panel, decides whether the API accepts an email and a password in the `Authorization: Basic` header of a request. Basic authentication sends the password with every request, and cannot ask for a one-time code. Scripts and integrations should send an API token instead, in an `Authorization: Bearer` header: see [Create accounts for integrations](/opencti/administer/service-accounts/).

::screenshot{id=opencti-authentications-api-basic-auth alt="The Update Local Authentication panel with the Allow API Basic authentication switch under Enable local authentication, and its helper text asking scripts and integrations to use API tokens."}

- A new platform starts with the switch off. A platform upgraded from an earlier version keeps it on until you turn it off.
- Off, the API refuses Basic authentication to every account, the platform administrator and the users with **Bypass all capabilities** included. It does not check the password: the request is handled as unauthenticated, and the platform log records `Error resolving user by basic auth`, with the reason `API Basic authentication is disabled on this platform, use an API token`.
- On, an account authenticates this way only if one of its roles has **Allow basic auth usage** or **Bypass all capabilities**.

Two-factor authentication applies to an account when **Enforce two-factor authentication** is on, or when the user turned it on in their profile. While Basic authentication is allowed, the platform setting `app:authentication:secure_by_default` decides what happens to such an account:

| `app:authentication:secure_by_default` | Basic authentication of an account with two-factor authentication |
| --- | --- |
| `false`, the default | Accepted. After each successful login, the platform log warns `API Basic authentication used by an account with two-factor authentication`, with the ID of the user, at most once an hour per account on each platform node |
| `true` | Refused before the password is checked: the request is handled as unauthenticated, and the platform log gives the reason `Two-factor authentication applies to this account: API Basic authentication cannot ask for it, use an API token` |

The warning names the accounts whose scripts still send a password: move them to a token before you turn the switch off or set the key to `true`. These log lines, the reasons of a refusal included, are at `warn` level. The `error` level that xtm-docker sets (`APP__APP_LOGS__LOGS_LEVEL=error`) hides them: ask your platform engineer for the `warn` level while you look for these scripts.

:::example[Move the scripts of the SOC to API tokens]
Example CERT upgraded its platform, so **Allow API Basic authentication** is still on, and **Enforce two-factor authentication** is on. The platform log warns `API Basic authentication used by an account with two-factor authentication` for the user of `soc-automation@example.com`, the account of the nightly script that exports the Velvet Harbor indicators.

1. In :menu[Settings > Security > Users], open `soc-automation@example.com`, click **Generate Token**, and name the token `soc-nightly-export`. Check that a role of the account has **Allow token usage**.
2. Change the script to send `Authorization: Bearer` with that token, read from the `OPENCTI_SOC_TOKEN` variable of its host, instead of the email and password.
3. Once the warning has not come back for a week, open **Update** on the **Local** row, turn **Allow API Basic authentication** off, and save.

From then on, any script that still sends a password gets an unauthenticated response, and the platform log says why. A platform that must keep Basic authentication for an old tool whose account has no two-factor authentication can leave the switch on, and set `APP__AUTHENTICATION__SECURE_BY_DEFAULT=true` instead: only the accounts with two-factor authentication are then refused. With **Enforce two-factor authentication** on, as here, that is every account.
:::
::::

::::only{opencti=">=7.261204"}
## Lock accounts after failed logins

**Account lockout policy**, at the bottom of the **Update Local Authentication** panel, stops password guessing on local accounts. With **Lock accounts after repeated failed login attempts** on, OpenCTI counts the failed logins of each email address, and locks the account once they reach the maximum. A new platform starts with the policy on. A platform upgraded from an earlier version keeps it off until you turn it on.

::screenshot{id=opencti-authentications-account-lockout alt="The Account lockout policy section of the Update Local Authentication panel: Lock accounts after repeated failed login attempts turned on, the note about the built-in admin account, 5 failed attempts for users and 3 for administrators, the temporary lock action, a counter reset after 15 minutes and a temporary lock of 30 minutes."}

| Setting | Default | Effect |
| --- | --- | --- |
| **Maximum number of failed login attempts for users** | `10` | How many failures lock an account, from `1` to `100` |
| **Maximum number of failed login attempts for administrators** | `3` | The same for an account with **Bypass all capabilities**, **Manage credentials**, **Manage authentication** or **Manage parameters** |
| **Action when the maximum number of failed login attempts is reached** | **Lock for the temporary lock duration** | Or **Lock until an administrator unlocks the account**: see the list below |
| **Failed login attempts counter reset after (minutes) (0 = no time limit)** | `15` | The count starts at the first failure and starts over this many minutes later, up to `1440`. `0` keeps the failures until a successful login or the end of a temporary lock |
| **Temporary lock duration (minutes)** | `15` | How long a temporary lock lasts, from `1` to `1440`. Shown with the temporary action only |

OpenCTI counts a failure for a wrong password in the login form or in [API Basic authentication](#make-scripts-use-api-tokens-instead-of-passwords), and for a wrong two-factor code, at login or in the forgotten password flow. A successful login resets the count. For an account with two-factor authentication, only a valid code resets it. An email address that matches no account is counted too, against the maximum for users, so that a lock never tells whether an account exists. A login from an address that the IP allow list refuses is not counted.

The lock only refuses the local password. A login through another provider, such as LDAP or single sign-on, still works, and resets the count. What happens at the maximum depends on the action:

- **Lock for the temporary lock duration**: OpenCTI refuses every local login of the account until the duration ends, even with the right password, and the login form says how long to wait. The account stays **Active**: its open sessions and its API tokens keep working.
- **Lock until an administrator unlocks the account**: OpenCTI sets the account to **Locked**, which ends its sessions and stops its API tokens. The login form shows **Your account has been locked for security reasons. Please contact your administrator.** To unlock the account, open the user in :menu[Settings > Security > Users], click **Update** and set **Account Status** back to **Active**: this also clears its failures. Users created by single sign-on keep their status: the lock refuses their local logins until their next login through their provider.

With an LDAP provider enabled, the login form shows its usual error instead of these messages, since the email may belong to the directory.

The platform administrator defined by `app:admin:email` is never locked, and its failures are not counted: it is the account that unlocks the other administrators, as the note in the panel reminds you. See [If you are locked out](#if-you-are-locked-out).

When a lock hits an account, OpenCTI emails the administrators who can unlock it: the users with **Manage credentials** and, when the platform has a platform organization, the administrators of the organizations of the locked user. The locked user gets no email, and the administrators get at most one email an hour for the same account. The email uses the "Built-In Template For Locked Users" template, with the subject `OpenCTI account locked`, which you can adapt in the [email templates](/opencti/configure/email-templates/) with the Enterprise Edition. It needs a mail server: see [Send emails from OpenCTI](/opencti/administer/smtp/). With the Enterprise Edition, each lock also goes to the activity log, as an `authentication` event of scope `lock`: see [Activity events](/opencti/configure/activity/events/#event-types-and-scopes).

:::example[Stop password guessing on the front-desk accounts]
Grand Meridian Hotels gives its front-desk supervisors local accounts. Its auditors ask that an account lock after 5 failed passwords within 15 minutes, for half an hour. The platform was upgraded from an earlier version, so the policy is off.

1. Click **Update** on the **Local** row, and turn on **Lock accounts after repeated failed login attempts**.
2. **Maximum number of failed login attempts for users**: `5`. Keep `3` for administrators.
3. **Action when the maximum number of failed login attempts is reached**: keep **Lock for the temporary lock duration**, and set **Temporary lock duration (minutes)** to `30`.
4. Keep `15` in **Failed login attempts counter reset after (minutes) (0 = no time limit)**, and click **Update**.

After five wrong passwords for `night.manager@example.com` within 15 minutes, OpenCTI refuses that account for 30 minutes, even with the right password, and the administrators with **Manage credentials** get an email. A supervisor already logged in at the desk keeps working.
:::
::::

## Set platform-wide login policies

- **Enforce two-factor authentication** makes every user set up a one-time code application before they can use the platform.
- **Max concurrent sessions (0 equals no maximum)** limits how many sessions a user can have at the same time. When a login goes over the limit, OpenCTI ends the user's oldest sessions.

:::only{opencti=">=7.261215"}
A session whose user has not entered their one-time code yet, or has not set up two-factor authentication while it is enforced, reaches the GraphQL API only, to complete the login. OpenCTI handles its other requests as unauthenticated: file downloads, live streams, TAXII collections, feeds and Ask Ariane. A request sent with an API token never asks for the code.
:::

:::only{opencti=">=7.261127"}
**Maximum session lifetime**, under **Sessions**, shows how long a session lasts after its login, however active the user is. You cannot change it here: it is `app:session_max_lifetime` of the platform configuration, in milliseconds, and **Unlimited** stands for `0`, the default. The field writes it in the largest whole unit, such as **12 hours** for `43200000`. When a session reaches it, its next request ends it, and the user must log in again. [Cookies](/opencti/administer/cookies/#end-sessions-after-a-fixed-time) explains how it combines with the inactivity timeout.
:::

:::only{opencti=">=7.261204"}
**Logout when the last tab is closed**, under **Sessions**, ends a session once its user has closed every browser tab of the platform, for example by closing the browser. It is off by default. Each open tab keeps a WebSocket to the platform. When the last one closes, the session lasts the **Grace period before logout**, so that a page reload or a short network loss does not log the user out. The field shows `app:session_presence:grace_period` of the platform configuration, read-only: 30 seconds by default (see [Sessions](/deploy/operate/harden/#sessions)). A reverse proxy must forward the WebSocket on `/graphql`, or the tabs are not counted and no session ends this way: see [What the platforms expect](/deploy/install/reverse-proxy/#what-the-platforms-expect). With the Enterprise Edition, the activity log records each of these logouts as `logout (last tab closed)`.

While the switch is on, a warning tells you when no session can be logged out this way:

- **The session presence manager is disabled on every platform node: no session is logged out when its last tab is closed.** The session presence manager logs out the abandoned sessions: set `session_presence_manager:enabled` back to `true`, its default, on at least one node.
- **Several platform nodes serve the API: no session is logged out when its last tab is closed.** The sessions are kept in the memory of each node, because `app:session_manager` is not `shared`, its default. Set it back to `shared`, or serve the API from a single node.

**Last logins shown in the user profile (0 to hide them)** :ee[] adds a **Last logins** card to the profile of every user, with the date and the authentication provider of their last successful logins, up to `50`. `0`, the default, hides the card. Without a license, the field stays disabled, and only the logins made while the license was active show. See [Set up your profile](/opencti/use/profile/).
:::

:::only{opencti=">=7.260811"}
**Enable IP allow list**, in the **IP access allow list** card, rejects logins and requests from addresses outside **Allowed IP addresses (one per line, e.g. 192.168.1.0/24)**. Write single addresses or CIDR ranges, IPv4 or IPv6. At least one address is required.

When you turn the switch on, **Excluded from IP check** fills in so that you do not lock out what keeps the platform running: your own account, the `admin` account (a single entry when you are logged in as admin), and the **Default group for Service accounts** when one is set in [Set platform security policies](/opencti/administer/policies/). Add others with **Add user, group or organization**, for example the analysts who travel. Remove an entry with its cross. Removing your own account or the group of service accounts first asks you to confirm in **Remove exclusion**; any other entry goes at once. Nothing applies until you click **Save**. Turning the switch off and clicking **Save** also empties the address list and the exclusions.

::screenshot{id=opencti-authentications-ip-allow-list alt="The IP access allow list card with Enable IP allow list turned on, the Allowed IP addresses text area, and the Excluded from IP check list that OpenCTI filled with the admin account and the Connectors group."}
:::

:::only{opencti=">=7.260811 <7.261207"}
OpenCTI reads the client address from `X-Forwarded-For` when the reverse proxy reaches it from a loopback, link-local or private address. Behind a proxy at another address, add that address to `trust_proxy_addresses` (see [Network and security](/reference/opencti/configuration/#network-and-security)). Otherwise every request seems to come from the proxy.
:::

:::only{opencti=">=7.261207"}
The IP allow list checks the client address that OpenCTI reads from `X-Forwarded-For`, and OpenCTI reads that header only from a reverse proxy it trusts. Which proxies it trusts depends on `app:http:trust_only_listed_proxies` (`APP__HTTP__TRUST_ONLY_LISTED_PROXIES`), whose default is the value of `app:http:secure_by_default`, `false` unless you set it:

| `app:http:trust_only_listed_proxies` | Proxies OpenCTI trusts |
| --- | --- |
| `false` | A loopback, link-local or private address, and the entries of `trust_proxy_addresses` |
| `true` | A loopback address and the entries of `trust_proxy_addresses` only |

A request through a proxy that OpenCTI does not trust seems to come from the proxy, so the list allows or refuses the proxy's address instead of the user's. Before you set the key to `true`, list your reverse proxies in `trust_proxy_addresses` (`TRUST_PROXY_ADDRESSES`), for example `TRUST_PROXY_ADDRESSES=10.20.0.5`. See [Trust only your reverse proxies](/deploy/operate/harden/#trust-only-your-reverse-proxies).
:::

:::example[Harden the login of the hotel group platform]
Grand Meridian Hotels lets its staff in from the head office network only, and requires a second factor from everyone.

- **Enforce two-factor authentication**: on.
- **Max concurrent sessions (0 equals no maximum)**: `2`, one session on the workstation and one on a laptop.
- **Local password policies** of **Local**: minimum length `14`, at least `1` symbol, `1` digit and `1` uppercase character.
- **Enable IP allow list**: on. **Allowed IP addresses**: `198.51.100.0/24`, the head office range, and `203.0.113.17`, the VPN gateway.
- **Excluded from IP check**: keep the entries OpenCTI added, and add the SOC analysts group, whose members work from the outsourced SOC.

A login from the guest Wi-Fi of a hotel is then refused, unless the user belongs to SOC analysts, and the connectors in the Connectors group keep working.
:::

## Check that it works

1. Open the login page in a private window: each enabled provider shows its button, or the login form for LDAP.
2. Log in as a test user of each mapped IdP group, then check the user's groups in :menu[Settings > Security > Users].
3. If the login fails, click **Logs** on the row of the provider. It keeps the last 50 entries, each with **Timestamp**, **Level**, **Message** and **Details**. **Refresh** loads the new ones. **View full details** opens **Log details**, with everything the IdP returned, and **Previous log** and **Next log** move between entries.

## If you are locked out

Add the setting to the configuration file or as an environment variable, and restart. Log in, fix the cause, then remove the setting and restart again.

The platform administrator defined by `app:admin:email` and `app:admin:password` is the exception to the **Local** switch: OpenCTI accepts its email and password even while **Local** is disabled, but the sign-in page shows the form only while **Local** or an LDAP provider is enabled. On a stack deployed with xtm-docker, [Keep a break-glass account](/deploy/configure/first-access/#keep-a-break-glass-account) gives the steps with `docker-compose.override.yml`, and the line OpenCTI logs when it turns local authentication back on, at the `warn` level that xtm-docker's `error` level hides.

| Situation | Setting | Effect |
| --- | --- | --- |
| Local login is off, and you know the password of a local account that has **Manage authentication** | `app:authentication:force_local=true` | At start, OpenCTI turns **Local** back on and shows the local form. Remove the setting once you have fixed the cause |
| Same, but the platform administrator is locked by `app:admin:externally_managed` | `app:admin:externally_managed=false` and `app:authentication:force_local=true` | The administrator defined by `app:admin:email` and `app:admin:password` is active again and can use the local form |
| SSO worked before the upgrade to 7.260224 and fails since | `app:authentication:force_env=true` | Providers come from the configuration file again. OpenCTI deletes every provider stored in the database, those created in this screen included. At the next start without the setting, only the providers of the configuration file come back: note the settings of the others before you set it |

:::only{opencti=">=7.261215"}
`app:authentication:force_local=true` also gets you past an LDAP provider that blocks the login form, such as a directory that no longer answers. While the setting is on, OpenCTI checks the local password first, and asks the LDAP providers only when the local password is wrong. That failure counts toward the [account lockout](#lock-accounts-after-failed-logins) only when no LDAP provider accepts the login either.

Without the setting, OpenCTI asks the LDAP providers first, then checks the local password. An LDAP provider whose login fails with an error, such as an invalid **LDAP URL**, counts as a refused login: OpenCTI goes on to the next provider, then to the local password.
:::

:::only{opencti=">=7.260811"}
If the IP allow list locks you out, set `app:ip_whitelist_enabled=false` and restart: OpenCTI ignores the list until you remove the setting. See [Network and security](/reference/opencti/configuration/#network-and-security).
:::

:::only{opencti=">=7.261204"}
If the [account lockout policy](#lock-accounts-after-failed-logins) has locked every administrator, log in as the platform administrator defined by `app:admin:email` and `app:admin:password`, which the policy never locks. When `app:admin:externally_managed` is `true`, set it to `false` first, as in the table above. Then set the **Account Status** of the other administrators back to **Active** in :menu[Settings > Security > Users].
:::

## What's next

- [Configure single sign-on](/opencti/administer/sso/), how a login provisions the account and how to keep an emergency access.
- [Organize users in groups](/opencti/administer/groups/), to prepare the groups your providers map to.
- [Manage users](/opencti/administer/users/), to check the accounts your providers create.
- [Cookies](/opencti/administer/cookies/), for session duration and cookie security.
- [OpenCTI configuration reference](/reference/opencti/configuration/), for every key named on this page.
