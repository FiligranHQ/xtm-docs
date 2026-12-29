---
title: Connect XTM One to the XTM Hub
description: Register XTM One with your organization on the XTM Hub, like OpenCTI and OpenAEV, keep the registration alive, and unregister it.
doc_type: how-to
products:
  - xtm-one
  - xtm-hub
personas: [admin, platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-12-14
---

XTM Hub is Filigran's place for the platforms of your organization, its trials and its ready-made content. Once registered, XTM One appears among your organization's platforms on the XTM Hub, beside OpenCTI and OpenAEV, with its edition, and its own sidebar leads to the XTM Hub. This page registers the platform, explains what keeps the registration alive, and unregisters it. Letting the XTM Hub decide who signs in is a separate setting: see [Let the XTM Hub decide](/xtm-one/administer/sso/#let-the-xtm-hub-decide).

::diagram{id=xtm-one-administer-xtm-hub}

## Before you start

- You are an administrator of XTM One. Registering, checking and forgetting the registration are reserved to administrators; every user sees its status.
- You have an account on the XTM Hub, in the organization to register the platform with.
- Your browser allows pop-ups for XTM One: the XTM Hub opens in a window of its own.
- Both your browser and the platform reach the XTM Hub: the browser opens its page, and the platform confirms the registration with it, then checks it every hour. The XTM Hub is `https://hub.filigran.io` unless the platform engineer sets another in `XTM_HUB_DEFAULT_URL` (see the [XTM One configuration](/reference/xtm-one/configuration/#xtm-hub-registration)). When the platform reaches the XTM Hub on another address than your browser, see [Reach the XTM Hub on an internal address](#reach-the-xtm-hub-on-an-internal-address).
- The Community and the Enterprise Edition both register.

## Register the platform

:::steps
1. Open :menu[Administration > Settings > Platform]. The **XTM Hub** card reads **Not registered**.

   ::screenshot{id=xtm-one-administer-settings-parameters alt="The Platform tab of Settings: the Instance ID a license is generated for, the XTM Hub card Not registered with its Register on the XTM Hub button, and the Enterprise License card."}

2. To register with another XTM Hub than the default one, type its address in **XTM Hub URL**: an `https` address, `http` only for an XTM Hub on the same machine. Empty, the platform registers with the default XTM Hub, whose address the field shows in grey.
3. Click **Register on the XTM Hub**. The XTM Hub opens in a new window, and the card shows **Waiting for the XTM Hub window...** with **Cancel**.
4. In the XTM Hub's window, log in and choose the organization to register the platform with.
5. The window closes by itself, and XTM One says **This platform is registered with the XTM Hub**. The card now reads **Registered**, with the address of the **XTM Hub**, the date it was **Registered** and its **Last successful check**.
:::

XTM One sends the XTM Hub the platform's identifier, address, name, version and edition. The XTM Hub answers with a platform token, which XTM One keeps only once the XTM Hub confirms it, encrypted and bound to that XTM Hub and to the platform's identifier. XTM One never shows, logs nor audits the token.

XTM One also records who registered the platform, by the full name of the administrator who clicked **Register on the XTM Hub** (their email when the name is empty), and the name of the XTM Hub organization the platform is linked to. The XTM Hub gives that name when it confirms the registration, and each check that confirms it updates the name. The **XTM Hub** card does not show either: an administrator reads them through the API, in `connected_by_name` and `hub_organization_name` of `GET /api/v1/xtm-hub/registration`. Both go when XTM One forgets the registration.

When the browser blocks the window, XTM One says **The browser blocked the XTM Hub window. Allow pop-ups for this site and try again.** When the XTM Hub cannot send the token back to the page, it shows it instead: copy it, close the XTM Hub's window or click **Cancel**, then unfold **The XTM Hub showed a platform token instead**, paste it in **Platform token** and click **Save**. Closing the window or **Cancel** alone registers nothing.

## What the registration brings

| Where | What changes |
| --- | --- |
| The XTM Hub | XTM One appears among your organization's platforms, with its edition: Community or Enterprise. |
| The product switcher of XTM One's sidebar | Its **XTM Hub** entry opens the XTM Hub you registered with. Before the registration, the entry of an administrator says **Register on the XTM Hub** and leads to :menu[Administration > Settings > Platform]; the entry of other users opens the default XTM Hub. |
| The home dashboard | The XTM Hub pill of the overview, beside OpenCTI's, OpenAEV's and OpenCRQ's, gives the registration's health and opens the XTM Hub: see [Read the home dashboard](/xtm-one/use/dashboard/). |
| :menu[Administration > Audit logs] | Each registration, each check that changed the status, and each registration forgotten, as `xtm_hub_registration`. |

The registration gives no agent access to the XTM Hub. For agents to search the XTM Hub's public catalog, connect the XTM Hub integration: it needs no token. A personal XTM Hub API token adds the libraries its user reaches, private ones included, your organization's registered platforms and the download of resources; a read and write token adds publishing. An agent can narrow a search to the resources made for a module version, and it publishes a resource with the version it was made for. Both take two or three numbers, date-based versions such as `3.261216.0` for OpenAEV or `7.261210.0` for OpenCTI included. See [Connect agents to your tools with integrations](/xtm-one/build/integrations/).

## Keep the registration alive

Every hour, XTM One asks the XTM Hub whether it still knows the platform, and sends its edition again: a license installed or removed after the registration reaches the XTM Hub within the hour, without registering again. **Check now**, on the card, asks at once.

**Last successful check**, on the card, is the date of the last check the XTM Hub confirmed. A check that fails leaves it as it was, so it tells you how long the platform has gone without the XTM Hub: the status shows the answer of the latest check.

| Status | When | What to do |
| --- | --- | --- |
| **Registered** | The XTM Hub confirmed the registration at the last check. | Nothing. |
| **Connectivity lost** | The XTM Hub did not confirm it, or could not be reached. The registration is kept and checked again every hour. | Check that the platform reaches the XTM Hub, on `XTM_HUB_API_URL` when it is set, then **Check now**. |
| **Register again** | The platform's identifier changed since the registration: `PLATFORM_ID` set or changed afterwards, for example on the platform a database was restored or copied to. XTM One sends the XTM Hub nothing while the identifiers differ. | **Register on the XTM Hub**, as above, or set `PLATFORM_ID` back to the identifier the platform was registered with. |
| **Not registered** | Never registered, or the registration was removed on the XTM Hub: XTM One then forgets it at the next check. | Register the platform. |

## Get an email when the XTM Hub connection is lost

XTM One emails its administrators when its XTM Hub registration reads **Connectivity lost** and its **Last successful check** is 24 hours old or more. A registration no check has confirmed yet counts from its **Registered** date. The hourly check or **Check now** sends the email, with the subject `XTM One lost its connection to the XTM Hub`, the date of the last successful check and the address of the XTM Hub. There is no notification in the platform.

- **Who gets it**: every active account with the administrator role and an email address, in one message, in blind copy. The account of `ADMIN_EMAIL`, the platform's bootstrap account, never gets it. While it is the only administrator, XTM One sends nothing, and sends the email once another account becomes an administrator.
- **How often**: once. XTM One keeps checking every hour, and sends another email only after the XTM Hub has confirmed the registration again, then gone 24 hours without confirming it. A new registration starts ready to send it.
- **What to do**: its **Open the XTM Hub connection** button opens :menu[Administration > Settings > Platform] at the **XTM Hub** card. Check that the platform reaches the XTM Hub, then click **Check now**: the card reads **Registered** again.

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

The platform then calls that address for what it asks the XTM Hub itself: whether the XTM Hub answers, the confirmation of the platform token when you register, the hourly check and **Check now**, and the registration of a trial's platform. What people open keeps the XTM Hub URL: the XTM Hub's window, the address on the card, the product switcher and the home dashboard. XTM One never shows the internal address, nor returns it through its API.

| `XTM_HUB_API_URL` | What the platform calls |
| --- | --- |
| Empty, by default | The XTM Hub URL of the registration, or the default XTM Hub. |
| An `https` address, `http` only for an XTM Hub on the same machine, with no user name, password, query or fragment | That address, whatever XTM Hub URL the platform registered with. |
| Any other value | Nothing, and not the XTM Hub URL either. Registering fails with **XTM Hub registration failed**, a registered platform reads **Connectivity lost** at the next check, and XTM One logs `XTM_HUB_API_URL is not an https URL (http only for an XTM Hub on this machine): not used.` at most once an hour. A trial's platform is not registered. |

The variable is described with the other XTM Hub variables in [XTM Hub registration](/reference/xtm-one/configuration/#xtm-hub-registration).

## Unregister the platform

:::steps
1. Open :menu[Administration > Settings > Platform] and click **Unregister** on the **XTM Hub** card. The XTM Hub opens in a new window.
2. Confirm in the XTM Hub's window. It closes, and XTM One says **This platform is no longer registered with the XTM Hub**. The card reads **Not registered**.
:::

When the XTM Hub cannot be reached, **Forget locally** stops the checks and deletes the token on XTM One's side, after **Forget the XTM Hub registration?**: click **Forget**. The registration stays on the XTM Hub: remove it there with **Unregister** once the XTM Hub is reachable again, or register the platform again.

## A platform of an XTM Hub trial

A platform the XTM Hub deployed for a trial is registered without an administrator: its deployer registers it with the default XTM Hub, under the platform token the XTM Hub issued for it, and under the identifier it reported, which `PLATFORM_ID` must keep. Such a registration records no administrator as the one who registered it, and XTM One asks the XTM Hub for the organization's name right after. While its trial license is valid, the card shows the default XTM Hub without letting you change it, and offers neither **Unregister** nor **Forget locally**: the trial's platform stays on the XTM Hub, as an OpenCTI of a trial does.

:::example[Register Grand Meridian's XTM One with its XTM Hub organization]
Hélène Marchetti, administrator of `https://xtm-one.grand-meridian.example`, wants the platform listed beside Grand Meridian's OpenCTI on the XTM Hub. She opens :menu[Administration > Settings > Platform], leaves **XTM Hub URL** empty, and clicks **Register on the XTM Hub**. In the XTM Hub's window, she logs in with her Grand Meridian account and chooses the organization `Grand Meridian Hotels`. The window closes, and the card reads **Registered**, with `https://hub.filigran.io` and today's date.

Two weeks later, Marc Dupuis installs XTM One's Enterprise license. Within the hour, the hourly check tells the XTM Hub, which shows the platform in Enterprise Edition: nobody registers it again.

In March, a change of the outbound proxy blocks `hub.filigran.io`. The card reads **Connectivity lost**, and its **Last successful check** stays on the hour before the change. A day later, Marc Dupuis gets the email `XTM One lost its connection to the XTM Hub`. He has the proxy opened again, follows **Open the XTM Hub connection** and clicks **Check now**: the card reads **Registered**, with a new **Last successful check**.
:::

## What's next

- [Let the XTM Hub decide who signs in](/xtm-one/administer/sso/#let-the-xtm-hub-decide)
- [Set up the platform in Settings](/xtm-one/administer/settings/#platform)
- [What each edition of XTM One brings](/xtm-one/administer/editions/)
