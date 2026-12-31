---
title: Let agents sign in to web applications
description: Save a web application and its sign-in as a browser profile, sign it in once, and let an agent's browser open it signed in without ever seeing the credentials.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
migrated_from:
  - xtm-one:/usage/resources/browser-profiles/
---

A browser profile is a web application and its sign-in, kept by XTM One: the address to open, the account to use, and the session that sign-in saved. Give a profile to an agent and the browser of its **Web** tool opens the application signed in, to read a dashboard, check a ticket or collect what a report needs, while the agent never sees the password. This page creates a profile, signs it in, gives it to an agent, and covers multi-factor authentication and private networks.

::diagram{id=xtm-one-build-browser-profiles-signin}

## Before you start

- Browser profiles are not an AI feature: creating one and signing it in work with AI switched off. The agent that uses it needs the **Web** built-in tool, with its browser functions (see [Write custom tools](/xtm-one/build/tools/#the-built-in-tools)).
- Only an administrator can make a profile **Company-wide**.
- Profiles reach public addresses only. For an application on a private network, an administrator turns on **Browser profiles on private networks** in :menu[Administration > Settings > Access and security > Security options] (or sets `BROWSER_PRIVATE_TARGETS`, see [Browser profiles](/reference/xtm-one/configuration/#browser-profiles) in the configuration reference), and the profile lists the hosts it may reach. Loopback, link-local and cloud metadata addresses stay refused either way. XTM One checks the address each connection of the browser actually opens to, not only the host name of the page: a public name that resolves to a refused address is refused too. Behind an outbound proxy of your environment, the proxy makes the connections instead.

## Create a profile

:::steps
1. Open :menu[Tools & Integrations > Connections]: it opens on the **Browser profiles** tab. Click **New browser profile**.
2. Fill **Name**, then **Start URL**: the application's home page, where every session opens and is checked.
3. Fill **Sign-in URL (optional)** when the sign-in starts on another page, such as the page the application's single sign-on button opens.
4. Fill **Username**, **Password** and **TOTP secret (base32 or otpauth:// URI)**. They are stored encrypted and never shown again: a blank field later keeps what is stored, the **×** button beside it (**Clear the stored value**) removes it. With a secret vault granted, **From a vault** reads a credential from the vault at each sign-in instead, so a password rotated there is followed (see [Secret vaults](/xtm-one/administer/secret-vaults/)).
5. When the same sign-in opens other applications, for example through the same single sign-on, click **Add application** under **Also signs in (optional)** for each, and fill **Application name** and **Application URL**. See [Open several applications with one sign-in](#open-several-applications-with-one-sign-in).
6. For a private application, list its hosts in **Private-network hosts (optional)**.
7. Choose **Keep the session alive**: how often XTM One refreshes the saved session so it does not expire between uses, from **Never** to **Every day**. A new profile starts at **Every 4 hours**.
8. As an administrator, turn on **Company-wide** to let everyone use the profile, with their agents, without seeing its credentials.
9. Click **Save**.
:::

::screenshot{id=xtm-one-build-browser-profiles-new alt="The New browser profile dialog filled for the booking back office: the start and sign-in URLs, the service account in Username, the empty Password and TOTP secret fields, the guest loyalty portal under Also signs in, and Keep the session alive set to Every 2 hours."}

Credentials are typed on this page only, never in a conversation.

## Sign it in

Click **Sign in** on the profile's card. The sign-in runs in XTM One's own browser, in the profile's session: signing in to the application in a tab of your browser does not sign the profile in.

- **Single sign-on**: an application that sends you to an identity provider (SAML or OpenID Connect) signs in like a form. The sign-in follows the whole way back and succeeds only when the start URL shows the signed-in application.
- **Multi-factor authentication**: with the account's TOTP secret, the sign-in answers the code prompt by itself. Without it, the sign-in pauses on the prompt for 5 minutes by default, from 60 to 900 seconds with **MFA window (s)** under **Sign-in selectors and timeouts (unusual sign-ins only)**: type the code on the card. For a push approval, approve it in your authenticator app: when the site asks you to match a number, the card shows it. The sign-in continues once you approve.
- **Passkeys and security keys** cannot be used by a server's browser: the sign-in chooses another method, an authenticator code when the profile has the TOTP secret.

<!-- shot: xtm-one-build-browser-profiles-card -->

The card then reads **Signed in**. When the application could not be checked after the sign-in, the session is saved anyway: the message reads **Signed in, not checked** and the card **Saved, not checked**. A profile XTM One can sign in again with no person shows **Renews by itself**: XTM One signs it in again when the session expires, so agents keep working unattended. That is a profile with a username, a password and a valid TOTP secret, a profile whose username and password sign in without asking a person for anything, or, with a **Sign-in URL (optional)**, a saved identity-provider session. New credentials count as renewing by themselves until a sign-in has to ask a person for a code or an approval. **Check the session** checks it now; **Test sign-in** runs the whole sign-in once without saving anything and shows the steps it took, to see where an unusual sign-in stalls. **Sign-in selectors and timeouts (unusual sign-ins only)** holds the settings for applications whose sign-in the defaults do not follow. Its `confirm_selector` names a button the sign-in clicks when it shows, such as a **Continue with SSO** button: on a page that also offers its own password form, the sign-in clicks that button and leaves the form empty. When the application itself does not answer (it restarts, or refuses with an HTTP 408, 425, 429 or 5xx), the card reads **Saved, not checked** rather than **Session expired (lands on login page)**, and nothing signs in again until it answers.

## Open several applications with one sign-in

A browser profile signs in at one application, but its session often opens others: every application behind the same single sign-on accepts the identity provider's session. **Also signs in (optional)**, in the profile's dialog, lists those other applications, up to 20, one row each with an **Application name** and an **Application URL** (an `http` or `https` address). A row without a URL is left out, a second row on the same host is dropped, and a row without a name shows its host.

The profile then stands for those applications too:

- The card reads **Also signs in:** with the first two names, and a count of the others; hover it for the whole list.
- The agent's browser opens them signed in through the profile's identity-provider session, and a session saved from the agent's browser on one of their pages keeps their cookies.
- An agent that looks for a profile by an address finds this profile for any of their pages.
- With **Browser profiles on private networks** on, their hosts count as hosts of the profile: no need to repeat them in **Private-network hosts (optional)**.

The sign-in itself still runs at the profile's **Start URL** and **Sign-in URL (optional)**. A session check on another application judges that application's page alone: `signed_in_selector` and `signed_in_url_pattern`, in **Sign-in selectors and timeouts (unusual sign-ins only)**, describe the profile's own application and are not applied there.

## Give it to an agent

On the agent's page, open **Configuration**, then the **Tooling** section. With the **Web** tool on, browser functions included, the **Browser profiles** card lists the profiles the agent may sign in with: click **Edit**, select the profile and **Save**. An agent never reaches a login it was not given.

- Turn on **Read-only** for the binding when the agent only needs to read: it can open pages, read their text and take screenshots, never click, type or run a script. A page reached by a link can still change something in an application that acts on a simple visit, so give such applications to agents you trust.
- A run opens a profile only for a person who may use it: its owner, the people and groups it is shared with, or everyone for a company-wide profile. An administrator's role does not widen that, and a run that acts for nobody opens none. See [Share agents and resources](/xtm-one/build/sharing/).
- When the agent's session closes, or after five idle minutes, XTM One saves the refreshed session if it still opens the application, or unchecked when the application does not answer. A session saved meanwhile, by a new sign-in, the keep-alive or another agent, is never overwritten.

Every time an agent opens a profile, the audit log records it with the agent and the person it acted for. Your own General Assistant uses the profiles you choose under **General Assistant Tools** in **My Profile** (the user menu), once its **Web** tool is on.

:::example[Let the night shift agent read the booking back office]
Paul Garnier, on the SOC night shift, checks whether a guest record was viewed from an unusual account, as Velvet Harbor did on 9 January 2026. Sophie Laurent, the AI engineer, gives **Night shift triage** read access to the booking back office:

| Field | Value |
| --- | --- |
| **Name** | `Booking back office` |
| **Start URL** | `https://backoffice.grand-meridian.example/reservations` |
| **Sign-in URL (optional)** | `https://backoffice.grand-meridian.example/sso/start` |
| **Username** | `svc-xtm-night@grand-meridian.example`, a read-only service account |
| **Password**, **TOTP secret** | **From a vault**: the item `xtm-one/booking-back-office` of the vault Hélène Marchetti granted |
| **Also signs in (optional)** | `Guest loyalty portal`, `https://loyalty.grand-meridian.example/`, behind the same single sign-on |
| **Keep the session alive** | **Every 2 hours** |
| **Company-wide** | Off: shared with the **SOC** group |

She clicks **Sign in**; the card reads **Signed in**, **Renews by itself** and **Also signs in:** `Guest loyalty portal`. In the **Browser profiles** card of **Night shift triage**, she selects it with **Read-only** on. At 03:00, Paul asks the agent who opened the record of the guest named in an alert: the agent opens the back office signed in, reads the access history, and answers, without ever holding the password.
:::

## Check that it works

The card reads **Signed in**. In a chat with the agent, ask for something only the signed-in application shows: the agent's browser opens it without a sign-in page. If the session expired and the profile cannot renew by itself, the agent says so: sign in again on the card, then ask again.

## What's next

- [Write custom tools](/xtm-one/build/tools/), for an application with an API the agent can call directly.
- [Reach on-premise tools through a relay](/xtm-one/build/relays/).
- [Secret vaults](/xtm-one/administer/secret-vaults/).
