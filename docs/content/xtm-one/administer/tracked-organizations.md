---
title: Track the organizations your company depends on
description: List the providers, customers, partners and subsidiaries your company depends on, link each one to OpenCTI and to your primary assets, and monitor the reports and incidents that name it.
doc_type: how-to
products: [xtm-one]
personas: [admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

Your organization's profile tells agents who you are. Tracked organizations tell them who you depend on and who you serve: the providers whose breach can reach you, the customers whose breach is your exposure, your partners and your subsidiaries. This page adds them one by one, links each one to its organization in OpenCTI, turns on the monitoring of the reports and incidents that name it, and says where agents read them.

::screenshot{id=xtm-one-administer-tracked-organizations alt="The Tracked organizations card of the Business tab of CTEM > Inventory, with Add an organization at the top right, and four organizations of Grand Meridian Hotels: Tidewell Payments, Lanternway Hotel Cloud, Grand Meridian Iberia and Example CERT, each with its relationship, criticality, OpenCTI link and its monitoring Off."}

## Before you start

- Your account is an administrator. Every user whose role carries a CTEM capability reads the list on :menu[CTEM > Inventory], with the monitoring state of each organization, without its buttons; see [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem). Only administrators add, change, archive or monitor a tracked organization.
- To link an organization to OpenCTI, the platform has a company-managed OpenCTI integration, and it gives you a token: the search runs on that OpenCTI, as you. See [Connect agents to your tools](/xtm-one/build/integrations/).
- To monitor an organization, the OpenCTI live listener is turned on in the signals configuration, and the **Third-party or sub-processor event** path uses it: see [Monitor the reports and incidents that name an organization](#monitor-the-reports-and-incidents-that-name-an-organization).

## Add an organization

:::steps
1. Open :menu[CTEM > Inventory], then the **Business** tab. The **Tracked organizations** card is the last one, under **Primary assets and business services** and **Shipped products**. Its address, `/ctem/inventory/business`, opens that tab directly.
2. Click **Add an organization**.
3. In **Name**, type the name agents will use for it in briefs and reports.
4. In **Relationship**, pick what it is to your organization: **Provider** (it supplies a product or a service you depend on), **Customer**, **Partner** or **Subsidiary**. Agents word their briefs from it: a provider's breach can reach you, a customer's breach is your exposure.
5. In **Criticality**, pick what a breach there would do to you, from **Low** (it barely affects you) to **Critical** (it stops your core business). **Medium** is the default.
6. Optionally, in **OpenCTI organization**, search the connected OpenCTI by name or alias and pick its organization. Threats and reports about it are then read from there. Left empty, nothing is read from OpenCTI for it.
7. Click **Create**.
:::

The organization joins the list with its monitoring **Off**: nothing is watched in OpenCTI for it until you turn it on. Search the list, and filter it by **Relationship**, **Criticality**, **OpenCTI** (**Linked to OpenCTI** or **Not linked to OpenCTI**) and **Monitoring**. **Columns** hides the columns you do not need, or brings back the ones a narrow window set aside. Your browser keeps your choice for your next visit.

## Change or archive an organization

In the list, click the edit icon of a row to open **Edit** and the name of the organization. Change its name, relationship, criticality, OpenCTI organization or monitoring, then click **Save**.

Click the archive icon to archive it. It leaves the list, and agents no longer read it. Its profile is kept, and its monitoring is turned off.

## Link the primary assets that depend on an organization

The primary assets of your organization that a breach of a tracked organization would hit decide what an event about it does. An event about a tracked organization opens a case only when a primary asset depends on it, and the case takes the criticality of that primary asset. With none linked, the event stays on the watchlist of the signals, with the reason **No primary asset depends on this organization**.

:::steps
1. Click the edit icon of the organization's row. The field is not offered while you add an organization: create it first.
2. In **Primary assets that depend on it**, pick the primary assets of your inventory: the secrets vault for a password manager, the booking platform for a payment provider.
3. Click **Save**.
:::

When past events about the organization wait on the watchlist because no primary asset was linked, the field says how many. Linking one decides them again, a few at a time. A primary asset renamed or merged in the inventory stays linked under its new name, and a deleted one leaves the list. A linked name the inventory no longer holds reads **No longer in the inventory**.

## Monitor the reports and incidents that name an organization

Monitoring a tracked organization watches, in OpenCTI, the reports that contain its OpenCTI organization and the incidents that target it, and records each one as an exposure event on the **Third-party or sub-processor event** path. Monitoring is off by default, for every organization. XTM One watches them all through one trigger of the OpenCTI live listener, created with the first monitored organization and removed with the last. For the signals and the cases these events open, see [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/).

An organization can be monitored when all of these hold. Otherwise its **Monitor this organization** switch cannot be turned on, and the window says what is missing, with a link to the page that fixes it:

| What it needs | What the window says when it is missing | Link |
| --- | --- | --- |
| An OpenCTI integration | "OpenCTI is not connected." | **Connect OpenCTI** |
| The OpenCTI live listener turned on: see [Turn a source on or off](/xtm-one/use/ctem-signals/#turn-a-source-on-or-off) | "The OpenCTI live listener is off." | **Turn on the OpenCTI source** |
| The **Third-party or sub-processor event** path using the OpenCTI live listener | "Reports and incidents naming a tracked organization are set to not used." | **Change this setting** |
| The organization linked to an OpenCTI organization | "It is not linked to an OpenCTI organization." | **Choose its OpenCTI organization** |

On a platform started outside its XTM One mode, such as with `PLATFORM_MODE=copilot`, :menu[CTEM > Inventory] does not exist and its address opens the home page: tracked organizations are not monitored there.

To monitor one organization:

:::steps
1. Click the edit icon of its row. The **Monitoring** card is at the bottom of the window.
2. Read what monitoring would bring: the card counts the reports and incidents that named the organization in OpenCTI in the last 30 days. XTM One counts them in OpenCTI as the user the live listener acts as, with the selection of its trigger. After choosing a new **OpenCTI organization**, save first to see the count.
3. Turn on **Monitor this organization**, then click **Save**.
:::

::screenshot{id=xtm-one-administer-tracked-organizations-monitoring alt="The Edit Tidewell Payments window: Guest booking platform picked in Primary assets that depend on it, and the Monitoring card at the bottom, with the Monitor this organization switch and the requirement it still waits for."}

XTM One then reads the trigger in OpenCTI. When it watches the organization, the window closes with "Organization saved", and the row reads **Connected**. When it does not, the window stays open with "Saved, but the organization is not watched yet" and the reason, such as an error OpenCTI gave.

To turn the monitoring of several organizations on or off, tick their rows, then click **Turn on monitoring** or **Turn off monitoring**. To turn it on, the window lists each organization with what monitoring would bring, or what it is missing. Click **Turn on** or **Turn off**: the window then says how many organizations changed, with the state of each. An organization that cannot be watched is left as it is, and the others change. Turning monitoring off stops OpenCTI sending the reports and incidents that name the organization; the events already recorded are kept. Clearing the **OpenCTI organization** of a monitored organization turns its monitoring off.

The **Monitoring** column gives the state of each organization. Hover over a state other than **Off** or **Connected** to read why:

| State | Meaning |
| --- | --- |
| **Off** | Monitoring is off: nothing is watched. |
| **Connected** | The trigger was read in OpenCTI and watches this organization. |
| **Not watched** | Monitoring is on, but a requirement is missing, such as the live listener turned off: nothing arrives. |
| **Error** | The trigger could not be set up or read in OpenCTI, it is missing, or it no longer watches this organization: opening the organization reads the trigger in OpenCTI again. With monitoring off, OpenCTI refused to take the organization out of the trigger, which still sends the reports and incidents that name it. |

## How agents read them

On a fleet's **Members** tab, **Organizations** sets the organizations each member reasons about: as a fleet default, or for one member. Your own organization is always in. Add the tracked organizations the fleet works for, or switch on **All monitored organizations**: every tracked organization with monitoring on. Before you apply, a line estimates the runs a month they add to the fleet. See [Run agents as a team with fleets](/xtm-one/build/fleets/).

A member's run then receives the profile of each tracked organization in its scope, after your organization's own.

:::example[Grand Meridian lists the providers behind its hotels]
Hélène Marchetti, CISO of Grand Meridian Hotels, adds the organizations a breach would reach the hotels through. Tidewell Payments takes the card payments of every hotel: **Provider**, **High**. Lanternway Hotel Cloud runs the property management system of every hotel: **Provider**, **Critical**. Grand Meridian Iberia runs the hotels of Madrid and Barcelona: **Subsidiary**, **High**. The national CERT the SOC shares indicators with is a **Partner**, linked to its organization in OpenCTI.

The purchasing team then sends her its supplier export. She adds Corvane Guest Wi-Fi, which runs the guest Wi-Fi of every hotel, as a **Provider** with the criticality **High**. She waits for purchasing to confirm who Harbourline Linen Services is before she adds it. Corvane Guest Wi-Fi joins the list with its monitoring **Off**, like every new tracked organization.

A breach at Tidewell Payments would reach the guests who book online, so Hélène opens **Edit Tidewell Payments**:

| Field | Value |
| --- | --- |
| **Primary assets that depend on it** | **Guest booking platform** |
| **OpenCTI organization** | Tidewell Payments, the organization the CTI team keeps in OpenCTI |
| **Monitor this organization** | On, once the OpenCTI live listener is on and the organization saved with its link |

After **Save**, the row of Tidewell Payments reads **Connected**. A report about Tidewell Payments that the CTI team adds to OpenCTI is then recorded as an exposure event. It can open a case, which takes the criticality of the Guest booking platform, critical, instead of waiting on the watchlist.
:::

## What's next

- [Run agents as a team with fleets](/xtm-one/build/fleets/)
- [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/)
