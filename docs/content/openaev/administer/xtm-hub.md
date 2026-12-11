---
title: Connect a tenant to XTM Hub
description: Connect a tenant of OpenAEV to your organization in XTM Hub to deploy ready-made scenarios in one click, and keep the connection alive.
doc_type: how-to
products:
  - openaev
  - xtm-hub
personas: [admin]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/administration/hub/
---

XTM Hub is Filigran's place for ready-made content, trials and resources of the XTM platform. Once a tenant of OpenAEV is connected to your organization in XTM Hub, you deploy its scenarios into that tenant in one click. This page connects a tenant, checks the connection and disconnects it. Each tenant connects on its own, to the XTM Hub organization you choose.

## Before you start

- Your role has **Manage tenant settings** in the tenant. The **Admin** group of a tenant has it.
- You have an account in XTM Hub, in the organization to connect to.
- Both your browser and the platform reach XTM Hub, `https://hub.filigran.io` unless `openaev.xtm.hub.url` says otherwise. The integration is on by default, `openaev.xtm.hub.enable`. See the [openaev.xtm block](/reference/openaev/configuration/#openaev-xtm) of the configuration reference.

## Connect the tenant

::diagram{id=openaev-xtm-hub-connection}

:::steps
1. In the tenant to connect, open :menu[Settings > Filigran Experience]. The **XTM Hub** card of a tenant not connected reads **Extend and scale your OpenAEV experience** and offers **Connect to XTM Hub**.
2. Click **Connect to XTM Hub**. A dialog explains the steps; click **Continue**. XTM Hub opens in a new browser tab.
3. In XTM Hub, log in and choose the organization to connect the tenant to.
4. Confirm. Back in OpenAEV, a message says **Your OpenAEV platform is successfully connected**.
:::

::screenshot{id=openaev-xtm-hub-card alt="The XTM Hub card of Filigran Experience for a tenant not connected, with its four tiles, XTM Platform free trial, Pre-built content, XTM Platform Roadmap and Academy, and the Explore XTM Hub and Connect to XTM Hub buttons."}

Keep the dialog open while you work in XTM Hub: closing it stops the connection. The card now lists the connection, and offers **Go to the Hub**:

| Row | What it shows |
| --- | --- |
| **Connection status** | **Connected**, or **Connectivity lost** after a failed check |
| **Connection date** | When the tenant was connected |
| **Connected by** | The user who connected it |
| **Workspace** | The name of the XTM Hub organization the tenant is connected to |

The **Workspace** row shows once XTM Hub has sent the organization's name, when the tenant connects or at a later connection check. A tenant connected before XTM Hub sent the name gets the row at the next check that returns it.

**Connect to XTM Hub** stays greyed out while your browser cannot reach XTM Hub, when the platform could not reach it at its last start or `openaev.xtm.hub.enable` is `false`, and for users without **Manage tenant settings**. The platform tests XTM Hub only when it starts: once XTM Hub is reachable from it, restart the platform.

## Keep the connection alive

OpenAEV checks the connection when an administrator of the tenant opens :menu[Settings > Filigran Experience]. Each check also sends the edition of the platform, Community or Enterprise, so XTM Hub shows the right one after a license change, without connecting again.

To check every connection in the background, the platform engineer turns on `openaev.xtm.hub.collector.enable`, off by default. OpenAEV then checks every connected tenant every hour, `openaev.xtm.hub.collector.connectivity-check-interval` in seconds. A failed check turns the **Connection status** of the card to **Connectivity lost**. When XTM Hub answers that it no longer knows the tenant, OpenAEV removes the connection instead, and the card offers **Connect to XTM Hub** again.

When the connection stays lost for more than 24 hours after the last successful check, the background check emails the administrators of the tenant once, until the connection comes back. They are the users with **Manage tenant settings** or **Bypass (user has all rights)**. When every connected tenant has lost it for more than 24 hours, the platform administrators get an email too, once until a tenant reconnects. They are the bootstrap admin and the users with **Manage platform settings** or **Bypass (user has all rights)** in a platform role. Setting `openaev.xtm.hub.connectivity-email-enable` to `false` turns both emails off. The check of the **Filigran Experience** page sends no email.

If the connection does not come back by itself, connect the tenant again. While the card reads **Connectivity lost**, its **Disconnect XTM Hub** button opens the connection steps of [Connect the tenant](#connect-the-tenant): choosing the organization in XTM Hub connects the tenant anew.

## See the plan and usage of a cloud platform

When Filigran runs your platform in its cloud (SaaS), each connection check tells OpenAEV so. The **XTM Hub** card of a connected tenant then adds a block, **Your OpenAEV, by the numbers**, that points to the figures XTM Hub keeps for the platform:

| Item | What XTM Hub shows |
| --- | --- |
| **Your plan** | What you subscribed to |
| **Contract countdown** | The days left before renewal |
| **Storage & uptime** | The database space your data takes, and the uptime your service level agreement (SLA) guarantees |

**See my OpenAEV metrics** opens, in a new browser tab, the page of this tenant's registration on XTM Hub, or the home page of XTM Hub when it cannot find the registration. The figures stay in XTM Hub: OpenAEV shows none of them. A self-hosted platform does not show the block. When XTM Hub cannot be reached, the **Connection status** turns to **Connectivity lost**, but the card keeps the block and the **Workspace** that the last check returned.

## Disconnect the tenant

In :menu[Settings > Filigran Experience], click **Disconnect XTM Hub**, then **Continue**, and confirm in XTM Hub: a message says **Your OpenAEV platform is successfully disconnected**. This works while the card reads **Connected**; while it reads **Connectivity lost**, the button opens the connection steps instead. The content you deployed stays in the tenant. You can connect again at any time.

:::example[Connect Grand Meridian's tenant to its XTM Hub organization]
Grand Meridian Hotels wants the ready-made phishing and ransomware scenarios of XTM Hub in its own tenant of Example CERT's platform. The administrator of the tenant, working in the Grand Meridian Hotels tenant, opens :menu[Settings > Filigran Experience] and clicks **Connect to XTM Hub**, then **Continue**. In XTM Hub, she logs in with her Grand Meridian account and chooses the organization `Grand Meridian Hotels`. On the card, the **Connection status** reads **Connected** and the **Workspace** reads `Grand Meridian Hotels`. A scenario deployed from XTM Hub now lands in the Grand Meridian Hotels tenant only: Example CERT's own tenant, connected to Example CERT's organization, does not see it.

The platform engineer of Example CERT adds, so that a lost connection does not go unnoticed:

```yaml
services:
  openaev:
    environment:
      OPENAEV_XTM_HUB_COLLECTOR_ENABLE: "true"
```
:::

## What's next

- [Build a scenario](/openaev/use/scenarios/build/), from scratch or from XTM Hub.
- [Give each organization its own tenant](/openaev/administer/multi-tenancy/).
- [Editions and licensing](/start/editions/).
