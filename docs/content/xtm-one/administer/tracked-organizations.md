---
title: Track the organizations your company depends on
description: List the providers, customers, partners and subsidiaries XTM One agents should know about, link each one to its organization in OpenCTI, and see where agents read them.
doc_type: how-to
products: [xtm-one]
personas: [admin]
owner: docs-xtm-one
last_reviewed: 2026-11-26
---

Your organization's profile tells agents who you are. Tracked organizations tell them who you depend on and who you serve: the providers whose breach can reach you, the customers whose breach is your exposure, your partners and your subsidiaries. This page adds them one by one, links each one to its organization in OpenCTI, and says where agents read them.

::screenshot{id=xtm-one-administer-tracked-organizations alt="The Tracked organizations card of the Business tab of CTEM > Inventory, with Add an organization at the top right, and four organizations of Grand Meridian Hotels: Tidewell Payments, Lanternway Hotel Cloud, Grand Meridian Iberia and Example CERT, each with its relationship, criticality, OpenCTI link and Monitoring off."}

## Before you start

- Your account is an administrator. Every user whose role carries a CTEM capability reads the list on :menu[CTEM > Inventory], without its buttons; see [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem). Only administrators add, change or archive a tracked organization.
- To link an organization to OpenCTI, the platform has a company-managed OpenCTI integration, and it gives you a token: the search runs on that OpenCTI, as you. See [Connect agents to your tools](/xtm-one/build/integrations/).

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

The organization joins the list with **Monitoring off**. Search the list, and filter it by **Relationship**, **Criticality** and **OpenCTI**: **Linked to OpenCTI** or **Not linked to OpenCTI**. **Columns** hides the columns you do not need, or brings back the ones a narrow window set aside. Your browser keeps your choice for your next visit.

Monitoring is off for every tracked organization: nothing is watched in OpenCTI for it, and no run is counted. The platform offers no way to switch it on.

## Change or archive an organization

In the list, click the edit icon of a row to change its name, relationship, criticality or OpenCTI organization, then click **Save**.

Click the archive icon to archive it. It leaves the list, and agents no longer read it. Its profile is kept.

## How agents read them

On a fleet's **Members** tab, **Organizations** sets the organizations each member reasons about: as a fleet default, or for one member. Your own organization is always in. Add the tracked organizations the fleet works for, or switch on **All monitored organizations**: every tracked organization with monitoring on. Before you apply, a line estimates the runs a month they add to the fleet. See [Run agents as a team with fleets](/xtm-one/build/fleets/).

A member's run then receives the profile of each tracked organization in its scope, after your organization's own.

:::example[Grand Meridian lists the providers behind its hotels]
Hélène Marchetti, CISO of Grand Meridian Hotels, adds the organizations a breach would reach the hotels through. Tidewell Payments takes the card payments of every hotel: **Provider**, **High**. Lanternway Hotel Cloud runs the property management system of every hotel: **Provider**, **Critical**. Grand Meridian Iberia runs the hotels of Madrid and Barcelona: **Subsidiary**, **High**. The national CERT the SOC shares indicators with is a **Partner**, linked to its organization in OpenCTI.

The purchasing team then sends her its supplier export. She adds Corvane Guest Wi-Fi, which runs the guest Wi-Fi of every hotel, as a **Provider** with the criticality **High**. She waits for purchasing to confirm who Harbourline Linen Services is before she adds it. Corvane Guest Wi-Fi joins the list with **Monitoring off**, like every tracked organization.
:::

## What's next

- [Run agents as a team with fleets](/xtm-one/build/fleets/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/)
