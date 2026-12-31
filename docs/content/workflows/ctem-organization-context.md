---
title: Give the CTEM loop the context of your organization, in XTM One
description: Set the organization profile and its risk appetite, feed the inventory from the platforms you can plug in, merge their records into one asset, and read what the CTEM loop weighs.
doc_type: journey
journey: ctem-organization-context
products:
  - xtm-one
  - opencrq
personas: [admin, soc-manager, soc-analyst]
owner: docs-suite
last_reviewed: 2026-12-30
---

At the end of this journey, XTM One knows who you are, what you can lose and what you run. The CTEM loop weighs every signal against this context: a vulnerability on a software nobody runs stays a signal, the same vulnerability on an internet-facing asset that serves a primary asset opens a case. Two places hold the context. The organization profile says who you are, in Settings, and what an hour and a loss cost you, in the cases configuration. The inventory, under CTEM, says what you run, where it comes from and what it serves. The steps below are the pages to follow, in order; the [CTEM loop journey](/workflows/ctem-loop/) takes the signal from there to the fix.

::diagram{id=journey-ctem-organization-context}

## Who takes part

- **The administrator** of XTM One sets the organization profile, adds the syncs, chooses how records merge and when an unseen asset leaves the inventory (steps 1 and 2).
- **The SOC manager** reads the assets, the asset groups and the business context the loop applies (steps 3 to 5).
- **The SOC analyst** finds where a software runs when a vulnerability names it (step 6).

## Why it spans two modules

Each part lives where its data is:

- **XTM One** holds the organization profile and the inventory: the assets, asset groups and software your platforms report, and the exposure policy of the loop.
- **OpenCRQ** holds the business view: the primary assets and business services with their criticality. The **Business** tab of the inventory reads them from it, so that a case knows what it puts at risk.

The other platforms an organization can plug in, endpoint managers, EDR, a CMDB, code hosts and the Filigran modules, feed the assets and the software through the syncs.

## What you need

- **XTM One** in XTM One mode, with an administrator account to open Settings and to add syncs and change the cards of the inventory's **Configuration** page; every reader of the inventory can read that page. See [Set up the organization profile agents read](/xtm-one/administer/organization-profile/).
- **The platforms to feed the inventory**, connected as integrations. A sync of another platform reads it with the account of the administrator who sets it up. A sync of OpenCTI, OpenAEV or OpenCRQ acts as the user picked in a field such as **Act in OpenCTI as**: that administrator by default, or any active user with the module connected. See [Connect agents to your tools with integrations](/xtm-one/build/integrations/).
- **OpenCRQ** connected, for the primary assets and the business services.

## How it unfolds

The story: Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe, runs the CTEM loop of XTM One. Its administrator gives the loop the context it needs before the first signal arrives.

### The organization profile says who you are and what you can lose

Open :menu[Administration > Settings > Organization]. Each save updates the one profile in place and raises its revision; the audit log records who saved and which fields changed. No earlier version is kept. The **Identity** card holds the name, the sector, the regions of operation and the size of the organization, and the **Edit** button of its header opens the whole profile for editing.

The money the loop weighs sits in the cases configuration: open :menu[CTEM > Cases], click **Configuration**, then the **Validation & Risk** tab. In **Risk appetite and costs**, the **Currency of the amounts** comes first, then the **Loaded hourly rate**, the **Risk tolerance per scenario** and the **Escalation threshold**, each an amount in that currency. The relevance of a signal is computed against this context. The hourly rate values the time saved in the [value count](/xtm-one/use/value/) of XTM One, for every role with no rate of its own under **Rates by role**, when the value is shown in the profile's currency ([step 1](/xtm-one/administer/organization-profile/)).

### The sources say where the inventory comes from

Open :menu[CTEM > Inventory] and click **Configuration**: the inventory's **Configuration** page opens. The **Sources and syncs** table gives each source with the sections it feeds, its direction, who it runs as, its schedule, its last run and its next run. To follow the journey, read the table; never click **Run all syncs** from this walkthrough: it queues every enabled sync that is not paused, and they run one after the other.

**Add a sync** opens a wizard, with no AI in it: one section from one platform. Its first step chooses the direction, an import from a platform, or a push to a platform with XTM One as master where the platform supports it, and the section it feeds: assets, asset groups, software or primary assets. The next step lists the platforms an organization can plug in: endpoint managers, EDR, a CMDB, code hosts and the Filigran modules. Nothing is saved before the last button: **Import and keep in sync** on the default **Daily** schedule, **Import** on **Once**, **Save the sync** for a push. An assets import on **Once** has no next run, and its **Next run** cell reads **Repeat it to detect missing assets**: a single read never tells that an asset is gone. Rows typed by hand are kept, and leaving the dialog saves nothing ([step 2](/xtm-one/use/ctem-inventory/)). On an asset a sync writes, a person can still set the environment, the asset owner, the products, the group, the description, the criticality and tags: each sync run keeps them. The criticality that applies follows **Source of each field**, where OpenCRQ comes first by default, then the level a person typed. The switch that removes the rows the platform no longer returns is off by default: an asset the sync wrote and the platform stops returning stays in the inventory, and the **Last run** cell counts it as no longer returned. It stays until no source has seen it for the removal age of the **Stale and removed assets** card, see [Stale and removed assets say when an asset is gone](#stale-and-removed-assets-say-when-an-asset-is-gone). A sudden count there often means a changed filter or a lost permission on the platform.

### Asset matching merges the records of several sources into one asset

Under the table, the **Asset matching** card gives the **Identifiers, most reliable first**: the ordered list of the identifiers that merge two records into one asset, from the serial number down to the hostname. Two records with different values of an earlier identifier never merge on a later one, unless that identifier is the MAC address: it merges on a shared value and never blocks a merge. A shared MAC address still never merges two records that each hold a different serial number or device ID, such as two laptops that used the same dock, wherever these identifiers sit in the list. Two machines of one source with the same name stay two assets. One exception: the records an EDR such as Microsoft Defender for Endpoint lists one after the other under one device ID, each last seen before the next was first seen, are one computer it recorded again, and merge into one asset; the owner a person set on the old record follows it. An administrator can still merge two records by hand. A device ID that only repeats the source's own record ID, as Microsoft Intune answers for some computers, is no device ID: it merges that record with the copies other sources hold of it, and never tells two records apart. Such a record then merges on a shared name only when that name points to one device, and on a shared MAC address only with a shared host name too. The IP address never merges by itself. A record of category **Web application** and a device of another category never merge on a short host name alone, such as `booking` read from `booking.grandmeridian.example` and a server named `booking`: they need a shared FQDN or an identifier ranked higher, else an administrator merges them by hand. A record with no category joins either side, a device first. **Source of each field** then says which source wins for each field, the **Asset owner** and the **Device user** among them: the device user an endpoint manager reports comes before the one an EDR reports ([step 2](/xtm-one/use/ctem-inventory/#choose-how-records-merge)).

### Stale and removed assets say when an asset is gone

The **Stale and removed assets** card, under **Asset matching** on the inventory's **Configuration** page, decides when XTM One stops trusting that an asset still exists. Both of its ages count the days since the newest date any source of the asset saw it, and only an administrator changes them with **Edit**:

- **Stale after (days)**, 30 by default, from 1 to 365. A stale asset stays in the inventory with the **Stale asset** badge, and its signals and cases follow the same age.
- **Remove the assets no source sees any more**, on by default, removes an asset after **Removed after (days)**, 90 by default, from 2 to 3650 and always more than the stale age. Switched off, the unseen assets stay in the inventory, marked stale.

An unseen asset stays, whatever its age, when a person, a CSV import or an agent wrote it, when no source gives it a last seen date, or when a CMDB, a cloud, a code platform or an identity provider still lists it. It stays too when its source did not look for it since, or when that source named it in a finding or a signal since. The card counts the stale assets of today and those the check would remove. The check runs once a day, and a save starts it within minutes. A removed asset comes back by itself when a source sees it again, with the owner, groups and tags people had set. Each check that removed assets writes one `retention_purge` entry in the audit log, with the count and up to 50 names ([step 2](/xtm-one/use/ctem-inventory/)).

### The inventory says what you run

The tabs of :menu[CTEM > Inventory] each have their own address:

| Tab | What it shows |
| --- | --- |
| **Assets** | One asset per real thing, with its category, criticality, exposure to the internet, CTEM owner and sources; a **Stale asset** badge marks an asset past the stale age, and the **Last seen** filter keeps them. The **Asset owner**, **Device user**, **First seen** and **Last seen** columns are hidden by default; the first two are also filters |
| **Asset groups** | The groups of assets, such as a data center or a business unit, with their members |
| **Software** | Every software the assets run; search a product to see its versions, the assets that run it and the sources that reported it |
| **Business** | The primary assets and business services, with their criticality and the number of assets linked to them, read from OpenCRQ; the shipped products; the tracked organizations |

Three people can be named on an asset, and only one of them routes the work. The **CTEM owner**, an account or a team of XTM One, is the one the cases of the asset name to act. The **Asset owner**, which a CMDB, OpenCRQ or a person names, and the **Device user**, which an endpoint manager or an EDR reports, are there for information. See [Its CTEM owner](/xtm-one/use/ctem-asset/#its-ctem-owner) and [Its asset owner and device user](/xtm-one/use/ctem-asset/#its-asset-owner-and-device-user).

The rules the CTEM loop applies, the owned domains and the outside lens, the prioritization policy, the intelligence policy and the evidence health, sit on the **Exposure policy** tab of the cases configuration: open :menu[CTEM > Cases], then click **Configuration**.

Click an asset to read everything known about it, its sources and the software it runs ([step 3](/xtm-one/use/ctem-asset/)). The **Business** tab is where a primary asset meets the assets that support it: open one to read its supporting assets ([step 4](/xtm-one/use/ctem-primary-asset/)). The organizations you follow sit beside it ([step 5](/xtm-one/administer/tracked-organizations/)).

### A software page answers where a vulnerability lands

So a plain question has an answer: do we run this software, in which versions, and where. When a vulnerability names a software, type its name in **Search software by name or vendor** on the **Software** tab and open its row. The page lists its **Versions**, the assets it is **Installed on** and the **Sources** that reported it: the loop reads the same page to know which assets a signal reaches. A product a source reports with its version at the end of its name, such as `Example Agent version 4.2.1`, is listed under its plain name, and that version stands in when the source reported none ([step 6](/xtm-one/use/ctem-software/)).

Each signal then goes through the scope gate against this context: it stays **Unmatched**, is **Discarded**, goes to the **Watchlist**, or opens or joins a case. A signal bound for an open upgrade case reads **Waiting for a case** until one of its assets is seen running the product of that case. When an endpoint sync records a software, the loop decides again the **Unmatched** signals of any source that name it. An Aikido signal that names its repository without the owner matches the one code repository of the inventory with that name, never a fork. When two hold that name, the signal stays **Unmatched** and its reason names both. A signal that names an asset by a name several inventory assets share, when only one it does not single out is linked to a primary asset, stays **Unmatched** too: it is decided again once the inventory or a new sighting tells these assets apart. The dates the sources last saw each asset count too: a signal about a host no inventory source has seen for longer than **Stale after (days)**, 30 by default, is **Discarded** until a source sees it again, unless it is a **Blind spot or coverage gap**, **Stale or orphaned asset** or **Control or evidence decay** signal. That age sits on the **Stale and removed assets** card of the inventory's **Configuration** page.

The criticality of the assets a signal reaches decides the rest. In the **Prioritization policy** of the same tab, the **Minimum asset criticality**, High by default, holds the level set on the asset, else the one its asset groups give; the **Minimum primary asset criticality**, **Any criticality** by default, holds that of the primary assets it supports: left at **Any criticality**, it sets no minimum of its own and holds a primary asset to the **Minimum asset criticality**; **How the two combine** says whether **Either one is enough**, the default, **The asset's own level first** or **Both are required**. OpenCRQ can give a supporting asset a criticality derived from the primary assets it supports, such as "Derived from the availability need of Guest booking platform": the inventory shows it when it is higher than the level the sources state, unless a person set the level, and the rule counts it on the primary asset side. A signal the rule holds waits on the **Watchlist**, and a save that changes one of the three decides those signals again. See [The gate decides each signal by rules, in order](/workflows/ctem-exposure-gate/#the-gate-decides-each-signal-by-rules-in-order).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 5 of 15: previous, [the outside lens from OpenAEV](/workflows/ctem-outside-lens/); next, [the risk in money from OpenCRQ](/workflows/ctem-true-risk-in-money/).
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what XTM One does with a signal that reaches what you run.
- [See your attack surface from the outside, with OpenAEV and XTM One](/workflows/ctem-outside-lens/), the outside lens of the same loop.
- [Feed the CTEM loop with the threats that matter, from OpenCTI](/workflows/ctem-threat-informed-defense/), the world lens of the same loop.
