---
title: Connect XTM One to the XTM Hub
description: Connect XTM One to your organization on the XTM Hub from the Filigran Experience page, like OpenCTI and OpenAEV, keep the connection alive, and disconnect it.
doc_type: how-to
products:
  - xtm-one
  - xtm-hub
personas: [admin, platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-12-28
---

XTM Hub is Filigran's place for the platforms of your organization, its trials and its ready-made content. Once connected, XTM One is registered among your organization's platforms on the XTM Hub, beside OpenCTI and OpenAEV, with its edition, and its own sidebar leads to the XTM Hub. The connection lives in the **XTM Hub** section of :menu[Administration > Filigran Experience], beside the **Enterprise Edition** card of the license. This page connects the platform, explains what keeps the connection alive, and disconnects it. Letting the XTM Hub decide who signs in is a separate setting: see [Let the XTM Hub decide](/xtm-one/administer/sso/#let-the-xtm-hub-decide).

::diagram{id=xtm-one-administer-xtm-hub}

## Before you start

- You are an administrator of XTM One. Connecting, checking and disconnecting are reserved to administrators, on :menu[Administration > Filigran Experience]; every user sees the connection's health in the product switcher and on the home dashboard.
- The platform runs in its XTM One mode: `PLATFORM_MODE=xtm_one`, the default, or `ai_disabled`. In another mode, such as `copilot`, :menu[Administration > Filigran Experience] does not show, and XTM One offers no way to connect the platform.
- You have an account on the XTM Hub, in the organization to connect the platform to.
- Your browser allows pop-ups for XTM One: the XTM Hub opens in a new tab.
- Both your browser and the platform reach the XTM Hub: the browser opens its page, and the platform confirms the registration with it, then checks it every hour. The XTM Hub is `https://hub.filigran.io` unless the platform engineer sets another in `XTM_HUB_DEFAULT_URL` (see the [XTM One configuration](/reference/xtm-one/configuration/#xtm-hub-registration)): the card has no field for another address. When the platform reaches the XTM Hub on another address than your browser, see [Reach the XTM Hub on an internal address](#reach-the-xtm-hub-on-an-internal-address).
- The Community and the Enterprise Edition both connect.

## Connect the platform

:::steps
1. Open :menu[Administration > Filigran Experience]. The **XTM Hub** card first reads **Checking the XTM Hub connection...**, then **Extend and scale your XTM One experience**, with **Not connected** in its **Connection status**.

   ::screenshot{id=xtm-one-administer-xtm-hub-card alt="The XTM Hub card of Filigran Experience for a platform not connected: Extend and scale your XTM One experience, the Connection status Not connected, the tiles XTM Platform free trial, Pre-built content, XTM Platform Roadmap and Academy, then the Open XTM Hub and Connect to XTM Hub buttons."}

2. Click **Connect to XTM Hub**. Its tooltip names the XTM Hub it connects to, such as `Connects this platform to https://hub.filigran.io.` The XTM Hub opens in a new tab, and the card shows **Waiting for the XTM Hub window...** with **Cancel**.
3. In the XTM Hub's tab, log in and choose the organization to connect the platform to.
4. The tab closes by itself, and XTM One says **This platform is registered with the XTM Hub**. The card now reads **Connected**, with its **Connection date**, its **Last successful check**, who connected it in **Connected by**, and the XTM Hub organization in **Workspace**.
:::

XTM One sends the XTM Hub the platform's identifier, address, name, version and edition. The XTM Hub answers with a platform token, which XTM One keeps only once the XTM Hub confirms it, encrypted and bound to that XTM Hub and to the platform's identifier. XTM One never shows, logs nor audits the token.

**Connected by** is the full name of the administrator who clicked **Connect to XTM Hub**, their email when the name is empty. **Workspace** is the name of the XTM Hub organization the platform is linked to: the XTM Hub gives it when it confirms the connection, and each check that confirms the registration updates it. It stays empty while the XTM Hub names none. An administrator also reads them through the API, in `connected_by_name` and `hub_organization_name` of `GET /api/v1/xtm-hub/registration`. Both go when XTM One forgets the registration.

**Connect to XTM Hub** stays greyed while XTM One or your browser cannot reach the XTM Hub: the card then says **Connect and Disconnect are unavailable until the XTM Hub can be reached.**, followed by **XTM One cannot reach the XTM Hub.**, **Your browser cannot reach the XTM Hub.** or both. Once the XTM Hub answers again, open the page again.

When the tab does not bring the token back, or the XTM Hub does not confirm it, nothing is connected, and the toast **XTM Hub registration failed** says why:

| Message | What happened |
| --- | --- |
| **The browser blocked the XTM Hub window. Allow pop-ups for this site and try again.** | The browser refused to open the tab. |
| **The XTM Hub window closed or stopped answering. Try again.** | The tab was closed, or lost its link to XTM One, as on an XTM Hub sign-in through an identity provider that cuts that link. |
| **The XTM Hub did not answer in time. Try again.** | The tab gave no answer within 10 minutes. XTM One closes it. |
| **The XTM Hub did not answer with a registration. Try again.** | The tab answered with a disconnection instead. |
| **The XTM Hub could not be reached. Retry shortly.** or **The XTM Hub did not confirm this registration. Register again from the XTM Hub page.** | XTM One could not confirm the token with the XTM Hub. |

Cancelling in the XTM Hub's tab, or **Cancel** on the card, connects nothing and shows no message. **Cancel** also closes the tab.

## What the connection brings

| Where | What changes |
| --- | --- |
| The XTM Hub | XTM One appears among your organization's platforms, with its edition: Community or Enterprise. |
| The product switcher of XTM One's sidebar | Its **XTM Hub** entry opens the XTM Hub the platform is connected to. Before the connection, the entry of an administrator, whose tip reads **Register on the XTM Hub**, leads to the **XTM Hub** section of :menu[Administration > Filigran Experience]; the entry of other users opens the default XTM Hub. |
| The home dashboard | The XTM Hub pill of the overview, beside OpenCTI's, OpenAEV's and OpenCRQ's, gives the connection's health and opens the XTM Hub. Before the connection, the pill of an administrator leads to the **XTM Hub** section of :menu[Administration > Filigran Experience], unless they see an XTM Hub integration: the pill then shows that integration, healthy only while it is connected. See [Read the home dashboard](/xtm-one/use/dashboard/). |
| :menu[Administration > Audit logs] | Each registration, each check that changed the status, and each registration forgotten, as `xtm_hub_registration`. |

The connection gives no agent access to the XTM Hub. For agents to search the XTM Hub's public catalog, connect the XTM Hub integration: it needs no token. A personal XTM Hub API token adds the libraries its user reaches, private ones included, your organization's registered platforms and the download of resources; a read and write token adds publishing. An agent can narrow a search to the resources made for a module version, and it publishes a resource with the version it was made for. Both take two or three numbers, date-based versions such as `3.261216.0` for OpenAEV or `7.261210.0` for OpenCTI included. See [Connect agents to your tools with integrations](/xtm-one/build/integrations/).

## Keep the connection alive

Every hour, XTM One asks the XTM Hub whether it still knows the platform, and sends its edition again: a license installed or removed after the connection reaches the XTM Hub within the hour, without connecting again. Each time an administrator opens :menu[Administration > Filigran Experience], the **XTM Hub** card also asks at once, while it reads **Checking the XTM Hub connection...**. When that check fails, the toast **XTM Hub registration failed** says why, and the card keeps what it last knew.

**Last successful check**, on the card, is the date of the last check the XTM Hub confirmed. A check that fails leaves it as it was, so it tells you how long the platform has gone without the XTM Hub: the **Connection status** shows the answer of the latest check.

| Connection status | When | What to do |
| --- | --- | --- |
| **Connected** | The XTM Hub confirmed the connection at the last check. | Nothing. |
| **Connectivity lost** | The XTM Hub did not confirm it, or could not be reached. The connection is kept and checked again every hour. The card keeps the last **Workspace** it knew, and offers **Connect to XTM Hub** instead of **Disconnect from XTM Hub**. | Check that the platform reaches the XTM Hub, on `XTM_HUB_API_URL` when it is set, then open the page again. Or click **Connect to XTM Hub**: the new connection replaces the old one. |
| **Not connected**, with the warning **This platform's identifier changed since it was registered. Register it again to keep it on the XTM Hub.** | The platform's identifier changed since the connection: `PLATFORM_ID` set or changed afterwards, for example on the platform a database was restored or copied to. XTM One sends the XTM Hub nothing while the identifiers differ. | **Connect to XTM Hub**, as above, or set `PLATFORM_ID` back to the identifier the platform was connected with. |
| **Not connected** | Never connected, disconnected, or removed on the XTM Hub: XTM One then forgets the connection at the next check. | Connect the platform. |

The card shows **Connection date** and **Connected by** only while it reads **Connected**.

## Get an email when the XTM Hub connection is lost

XTM One emails its administrators when its XTM Hub connection reads **Connectivity lost** and its **Last successful check** is 24 hours old or more. A connection no check has confirmed yet counts from the date it was made. The hourly check, or the check the card runs when an administrator opens the page, sends the email, with the subject `XTM One lost its connection to the XTM Hub`, the date of the last successful check and the address of the XTM Hub. There is no notification in the platform.

- **Who gets it**: every active account with the administrator role and an email address, in one message, in blind copy. The account of `ADMIN_EMAIL`, the platform's bootstrap account, never gets it. While it is the only administrator, XTM One sends nothing, and sends the email once another account becomes an administrator.
- **How often**: once. XTM One keeps checking every hour, and sends another email only after the XTM Hub has confirmed the connection again, then gone 24 hours without confirming it. A new connection starts ready to send it.
- **What to do**: check that the platform reaches the XTM Hub, then follow the email's **Open the XTM Hub connection** button. It opens the **XTM Hub** section of :menu[Administration > Filigran Experience], whose card checks at once: it reads **Connected** again.

The email needs a mail server. Neither xtm-docker nor the module's Compose file sets one: until the platform engineer sets `SMTP_HOSTNAME`, XTM One sends nothing. A send that fails leaves the warning `The XTM Hub connectivity-loss email was not sent` in the log, at most once an hour, and the next check tries again, unless the message may have gone out: the warning then adds `(it may have been delivered)`, and XTM One does not send it twice. A failed email never fails the check. On an instance that loses its registration on purpose, such as a demo instance reset every day, `XTM_HUB_CONNECTIVITY_EMAIL_ENABLED=false` turns this email off, and only it: the hourly check and the status go on. See [Mail](/deploy/configure/xtm-one/#mail) and [XTM Hub registration](/reference/xtm-one/configuration/#xtm-hub-registration).

## Reach the XTM Hub on an internal address

Your browser and the platform may reach the XTM Hub on different addresses: an XTM Hub of your own network can answer the platform on an internal name, and people on its public one. The platform engineer then gives the platform the internal address in `XTM_HUB_API_URL`, on `xtm-one` and `xtm-one-worker`. xtm-docker does not pass the variable: add it to `docker-compose.override.yml`, above the `# Pinned versions` line, as [Change the stack without editing docker-compose.yml](/deploy/install/docker-compose/#change-the-stack-without-editing-docker-compose-yml) describes, then run `docker compose up -d`.

```yaml
services:
  xtm-one:
    environment:
      - XTM_HUB_API_URL=https://hub.internal.example
  xtm-one-worker:
    environment:
      - XTM_HUB_API_URL=https://hub.internal.example
```

The platform then calls that address for what it asks the XTM Hub itself: whether the XTM Hub answers, the confirmation of the platform token when you connect, the hourly check and the check of the card, and the registration of a trial's platform. What people open keeps the XTM Hub URL: the XTM Hub's tab, **Open XTM Hub** on the card, the product switcher and the home dashboard. Your browser also checks that it reaches the XTM Hub URL before the card offers **Connect to XTM Hub**. XTM One never shows the internal address, nor returns it through its API.

| `XTM_HUB_API_URL` | What the platform calls |
| --- | --- |
| Empty, by default | The XTM Hub URL of the registration, or the default XTM Hub. |
| An `https` address, `http` only for an XTM Hub on the same machine, with no user name, password, query or fragment | That address, whatever XTM Hub URL the platform registered with. |
| Any other value | Nothing, and not the XTM Hub URL either. The card says **XTM One cannot reach the XTM Hub.** and keeps **Connect to XTM Hub** greyed, a connected platform reads **Connectivity lost** at the next check, and XTM One logs `XTM_HUB_API_URL is not an https URL (http only for an XTM Hub on this machine): not used.` at most once an hour. A trial's platform is not registered. |

The variable is described with the other XTM Hub variables in [XTM Hub registration](/reference/xtm-one/configuration/#xtm-hub-registration).

## Disconnect the platform

:::steps
1. Open :menu[Administration > Filigran Experience]. The **XTM Hub** card reads **Connected**.
2. Click **Disconnect from XTM Hub**. The dialog **Disconnect from the XTM Hub?** says that XTM One forgets the stored token, who connected the platform and the workspace once the XTM Hub confirms.
3. Click **Disconnect**. The XTM Hub opens in a new tab.
4. Confirm in the XTM Hub's tab. It closes by itself, and XTM One says **This platform is no longer registered with the XTM Hub**. The card reads **Not connected**.
:::

**Disconnect from XTM Hub** shows only while the card reads **Connected**, and stays greyed while XTM One or your browser cannot reach the XTM Hub, with the same reasons as **Connect to XTM Hub**. Cancelling or closing the XTM Hub's tab changes nothing, and XTM One says **XTM Hub disconnection cancelled. This platform is still connected.** **Cancel** on the card closes the tab and shows no message. Otherwise, the toast **XTM Hub disconnection failed** says why, and the platform stays connected:

| Message | What happened |
| --- | --- |
| **The browser blocked the XTM Hub window. Allow pop-ups for this site and try again.** | The browser refused to open the tab. |
| **The XTM Hub did not answer in time. Try again.** | The tab gave no answer within 10 minutes. XTM One closes it. |
| **The XTM Hub did not answer with an unregistration. Try again.** | The tab answered with a connection instead. |

The card has no way to forget the connection on XTM One's side only. When the XTM Hub cannot be reached for good, an administrator can call `DELETE /api/v1/xtm-hub/registration`: XTM One stops the checks, deletes the token, who connected the platform and the workspace, and audits it as `xtm_hub_registration`. The platform stays listed on the XTM Hub until someone removes it there.

## Connect from the XTM Hub

The XTM Hub also offers to connect XTM One from its own pages. Its link opens XTM One on `/redirect/connect-xtm-hub`, after the sign-in page when you are signed out:

- An administrator lands on the **XTM Hub** section of :menu[Administration > Filigran Experience], with the dialog **Authorize connection**: XTM One opens the XTM Hub in a new tab, and nothing is connected until you confirm there. Click **Connect to XTM Hub** and go on from step 3 of [Connect the platform](#connect-the-platform). The dialog does not open when the card already reads **Connected**.
- While XTM One or your browser cannot reach the XTM Hub, the dialog keeps **Connect to XTM Hub** greyed and says **Connecting is unavailable until the XTM Hub can be reached.** When the XTM Hub address XTM One holds is not one it connects to, the dialog says **The XTM Hub address on record cannot be used for a connection.**
- Any other user lands on the home page, under **Contact your administrator**: **Only an administrator can connect XTM One to the XTM Hub. Ask your administrator to connect this platform from Administration > Filigran Experience.**

The dialog always names the XTM Hub XTM One connects to, `XTM_HUB_DEFAULT_URL` by default, never the address of the page that sent you.

## A platform of an XTM Hub trial

A platform the XTM Hub deployed for a trial is registered without an administrator: its deployer registers it with the default XTM Hub, under the platform token the XTM Hub issued for it, and under the identifier it reported, which `PLATFORM_ID` must keep. Such a registration records no administrator as the one who connected it: **Connected by** reads **Not applicable**. XTM One asks the XTM Hub for the organization's name right after. While its trial license is valid, the card offers neither **Connect to XTM Hub** nor **Disconnect from XTM Hub**, only **Open XTM Hub**: the trial's platform stays on the XTM Hub, as an OpenCTI of a trial does. The XTM Hub's link to connect then brings an administrator to the **XTM Hub** section without the **Authorize connection** dialog, and other users to the home page.

:::example[Connect Grand Meridian's XTM One to its XTM Hub organization]
Hélène Marchetti, administrator of `https://xtm-one.grand-meridian.example`, wants the platform listed beside Grand Meridian's OpenCTI on the XTM Hub. She opens :menu[Administration > Filigran Experience]: the **XTM Hub** card reads **Not connected**. The tooltip of **Connect to XTM Hub** names `https://hub.filigran.io`, and she clicks it. In the XTM Hub's tab, she logs in with her Grand Meridian account and chooses the organization `Grand Meridian Hotels`. The tab closes, and the card reads **Connected**, with today's date in **Connection date**, `Hélène Marchetti` in **Connected by** and `Grand Meridian Hotels` in **Workspace**.

Two weeks later, Marc Dupuis installs XTM One's Enterprise license. Within the hour, the hourly check tells the XTM Hub, which shows the platform in Enterprise Edition: nobody connects it again.

In March, a change of the firewall blocks `hub.filigran.io` for the platform. The card reads **Connectivity lost**, with **Connect to XTM Hub** greyed and **XTM One cannot reach the XTM Hub.**, and its **Last successful check** stays on the hour before the change. A day later, Marc Dupuis gets the email `XTM One lost its connection to the XTM Hub`. He has the firewall opened again and follows **Open the XTM Hub connection**: the card checks at once and reads **Connected**, with a new **Last successful check**.
:::

## What's next

- [Let the XTM Hub decide who signs in](/xtm-one/administer/sso/#let-the-xtm-hub-decide)
- [Set up the platform in Settings](/xtm-one/administer/settings/#platform)
- [What each edition of XTM One brings](/xtm-one/administer/editions/)
