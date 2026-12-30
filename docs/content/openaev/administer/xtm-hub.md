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

XTM Hub is Filigran's place for ready-made content, trials and resources of the XTM platform. Once a tenant of OpenAEV is connected to your organization in XTM Hub, you deploy its scenarios into that tenant in one click, and its users get the news of XTM Hub in OpenAEV. This page connects a tenant, checks the connection and disconnects it. Each tenant connects on its own, to the XTM Hub organization you choose. The **Enterprise Edition** card of the same screen holds the license of the platform: see [Editions and licensing](/start/editions/).

## Before you start

- Your role has **Manage tenant settings** in the tenant. The **Admin** group of a tenant has it.
- You have an account in XTM Hub, in the organization to connect to.
- Both your browser and the platform reach XTM Hub, `https://hub.filigran.io` unless `openaev.xtm.hub.url` says otherwise. When the platform reaches XTM Hub on another address than your browser, set that address in `openaev.xtm.hub.override-api-url`. The integration is on by default, `openaev.xtm.hub.enable`. See the [openaev.xtm block](/reference/openaev/configuration/#openaev-xtm) of the configuration reference.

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

OpenAEV also checks every connected tenant in the background, every hour, `openaev.xtm.hub.collector.connectivity-check-interval` in seconds. The background check is on by default: `openaev.xtm.hub.collector.enable` is `true` in the platform, and xtm-docker does not set it. Setting it to `false` stops the background check, and with it the news of [Follow XTM Hub news in OpenAEV](#follow-xtm-hub-news-in-openaev). A failed check turns the **Connection status** of the card to **Connectivity lost**. When XTM Hub answers that it no longer knows the tenant, OpenAEV removes the connection instead, and the card offers **Connect to XTM Hub** again.

When the connection stays lost for more than 24 hours after the last successful check, the background check emails the administrators of the tenant once, until the connection comes back. They are the members of the tenant with **Manage tenant settings** or **Bypass (user has all rights)**, and the bootstrap admin when it is a member of the tenant. When every connected tenant has lost it for more than 24 hours, the platform administrators get an email too, once until a tenant reconnects. They are the bootstrap admin and the users with **Manage platform settings** or **Bypass (user has all rights)** in a platform role. Setting `openaev.xtm.hub.connectivity-email-enable` to `false` turns both emails off. The check of the **Filigran Experience** page sends no email.

If the connection does not come back by itself, connect the tenant again. While the card reads **Connectivity lost**, its **Disconnect XTM Hub** button opens the connection steps of [Connect the tenant](#connect-the-tenant): choosing the organization in XTM Hub connects the tenant anew.

## Deploy a scenario from XTM Hub

A scenario you deploy from XTM Hub opens OpenAEV in the tenant you work in, which imports it once and then shows :menu[Scenarios], where the new scenario is listed. When the import leaves out part of the file, a message says so. When XTM Hub cannot hand the file over, OpenAEV shows :menu[Scenarios] with an error message.

When the tenant you work in is not connected, or its card reads **Connectivity lost**, a **Connectivity lost** dialog opens instead of the import, **XTM Hub Connection Unavailable**. A user with **Access tenant settings** reads **Please reconnect platform**. **Reconnect** opens :menu[Settings > Filigran Experience] for a user with **Manage tenant settings**, who connects the tenant there, as in [Connect the tenant](#connect-the-tenant). A user without it lands on the home page instead, where a **Permission required** dialog says they cannot connect the product. Other users read **Please contact OpenAEV platform admin**. **Cancel** goes back to :menu[Scenarios].

## Follow XTM Hub news in OpenAEV

XTM Hub publishes news for OpenAEV users: new scenarios in its library, blog posts, and OpenAEV releases, both product releases and GitHub releases. OpenAEV fetches them while the background check of [Keep the connection alive](#keep-the-connection-alive) is on, as it is by default with `openaev.xtm.hub.collector.enable`. It fetches them every hour, `openaev.xtm.hub.collector.news-feed-interval` in seconds, with the token of a connected tenant, and gives each item to the users of the connected tenants who receive its kind of news. A user reads them while working in a connected tenant; the users of a tenant that is not connected receive none.

Every user reads the news from the **News feed** button of the top bar, a megaphone with the count of unread items. It opens the **XTM Hub News Feed** page:

| Tab | What it shows |
| --- | --- |
| **Blogpost** | The latest six blog posts of Filigran, as cards; **See all** opens the blog. The tab shows when XTM Hub provides blog posts |
| **Last releases** | The latest 100 OpenAEV releases, newest first, with their **Type**, **Title** and **Release date**. A **Product release** row groups under it the **GitHub release** rows of the versions it lists; a GitHub release that no product release lists has a row of its own, titled with its version. **Search releases** keeps the releases whose title or version matches. A product release opens in XTM Hub, a GitHub release on GitHub, and **See all GitHub releases** opens the list on GitHub. The tab shows when XTM Hub provides product or GitHub releases |
| **Settings** | A switch per group of news turns the whole group on or off: **Enable XTM Hub News Feed notifications**, for the new scenarios of the library, with its **Scenario** switch; **Enable Last releases notifications**, with a **Product release** and a **GitHub release** switch; **Enable Blogposts notifications**. A group shows when XTM Hub provides its kind of news. The switches stay greyed out while the tenant is not connected |

Opening **Blogpost** or **Last releases** marks its items as read; until then, each tab shows the count of its unread items. A kind of news that an upgrade of OpenAEV adds, such as the product releases, reaches every user except those who had turned every kind off. A new item also pops up at the top right of the screen, with a button to open it in XTM Hub, on the Filigran blog or on GitHub; **Dismiss all** closes them. A new scenario of the XTM Hub library shows only that way, as **New scenario**. When you log in, your unread items pop up the same way.

OpenAEV cleans up old news at the end of each fetch, for every user, read or not: it deletes the items dated more than 180 days ago in XTM Hub. Blog posts stay until XTM Hub removes them. The platform engineer changes the age with `openaev.xtm.hub.collector.news-feed-cleanup-interval-value` and its unit, `openaev.xtm.hub.collector.news-feed-cleanup-interval-unit`: `seconds`, `minutes`, `hours`, `days`, `weeks`, `months` or `years`. A value that is not a positive whole number, or an unknown unit, keeps 180 days. OpenAEV logs it at startup at `warn` level, which the `error` level the shipped `application.properties` sets for `io.openaev` hides: set `LOGGING_LEVEL_IO_OPENAEV=warn` to see it. See the [openaev.xtm block](/reference/openaev/configuration/#openaev-xtm) of the configuration reference.

While the tenant is not connected, or its card reads **Connectivity lost**, the page says **XTM Hub is disconnected**. Users with **Manage tenant settings** get the **Connect product to XTM Hub** button there. While the tenant is not connected, they also get a banner at the top of every screen: **New feeds are available.** **Connect your product to access and deploy these feeds in one click.** A tenant whose card reads **Connectivity lost** does not show it. The banner's **Connect Product** button opens :menu[Settings > Filigran Experience] to connect the tenant. The banner shows only while both your browser and the platform reach XTM Hub. Once you close it, it stays hidden for this tenant in this browser. When the platform cannot reach XTM Hub, connected tenant or not, the line under **XTM Hub is disconnected** reads **XTM Hub is unreachable and connection can't be established**, without the button.

## Check the public key of a tenant

OpenAEV holds an Ed25519 key pair for each tenant, for XTM Hub. It derives the key from `openaev.admin.encryption_key` and the tenant's identifier, and stores nothing: every node of a cluster derives the same key, and a restart keeps it. Changing `openaev.admin.encryption_key` gives every tenant another key. In this version, OpenAEV signs nothing with it yet.

The public key is served, without authentication, as a JSON Web Key Set (JWKS) at `/api/tenants/{tenantId}/xtmhub/jwks` on the platform's URL. An unknown or deleted tenant gets a `404`. The key needs an `openaev.admin.encryption_key` of at least 32 characters: with a shorter one, the endpoint answers an error. See the [openaev.admin block](/reference/openaev/configuration/#openaev-admin) of the configuration reference.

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

The platform engineer of Example CERT leaves the background check on, as it is by default, so that a lost connection does not go unnoticed. Example CERT keeps the news of its users for 90 days instead of 180:

```yaml
services:
  openaev:
    environment:
      OPENAEV_XTM_HUB_COLLECTOR_NEWS-FEED-CLEANUP-INTERVAL-VALUE: "90"
      OPENAEV_XTM_HUB_COLLECTOR_NEWS-FEED-CLEANUP-INTERVAL-UNIT: days
```

Every hour, the users of the Grand Meridian Hotels tenant find the new blog posts and releases behind the **News feed** button of the top bar, and the new scenarios pop up at the top right of the screen; the releases and scenario news older than 90 days leave their feed.
:::

## What's next

- [Build a scenario](/openaev/use/scenarios/build/), from scratch or from XTM Hub.
- [Give each organization its own tenant](/openaev/administer/multi-tenancy/).
- [Editions and licensing](/start/editions/).
