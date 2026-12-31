---
title: Track the suppliers your data reaches
description: Record the suppliers your data reaches, match each one to its OpenCTI organization to see the threats that target it and the reports that name it, and follow its CTEM cases.
sidebar_position: 3
doc_type: how-to
products: [opencrq, opencti]
personas: [risk-manager, cti-lead]
owner: docs-opencrq
last_reviewed: 2026-12-10
---

Data you send to a supplier leaves your perimeter: a guest Wi-Fi provider carries your guests' traffic, a payment processor receives the card data of every payment. OpenCRQ keeps a list of these suppliers. You record each one, choose its endpoints, the assets OpenAEV tests that carry your data to it, and match it to its organization in the threat intelligence of OpenCTI. Each supplier's page then shows which threats target that organization, which OpenCTI reports name it, and the CTEM cases XTM One holds on its endpoints. This page records a supplier, matches it and reads what the threat intelligence says about it.

## Before you start

- You are a member of the tenant. Every member records and changes the suppliers: no capability is needed. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).
- To follow the CTEM cases on a supplier's endpoints, the supplier has endpoints, chosen among the assets the [OpenAEV connector](/opencrq/use/sources/openaev/) reports: see [Check how your suppliers protect the data you send them](/opencrq/use/attack-surface/supplier-exposure/).
- To match a supplier to its organization, the [OpenCTI connector](/opencrq/use/sources/opencti/) reads a Live Stream that delivers that organization. The stream OpenCRQ creates, and the filter of [Create your own Live Stream in OpenCTI](/opencrq/use/sources/opencti/#create-your-own-live-stream-in-opencti), admit `targets` toward a location, a sector or a vulnerability only: they bring no threat that targets an organization, and an organization only when it authored what they deliver. Create a stream of your own whose filter also admits `targets` from each threat type to an `Organization`, which brings each targeted organization with it, then [bind it to your tenant](/opencrq/use/sources/opencti/#bind-the-stream-to-your-tenant). Do not edit the stream OpenCRQ manages: OpenCRQ puts its own filter back at its next start.
- To read the reports that name a supplier, your OpenCTI is linked to the same XTM One as OpenCRQ, and you have an OpenCTI account under the same email address as in OpenCRQ: OpenCRQ reads the reports as you.

## Record a supplier

:::steps
1. Go to :menu[Suppliers], between **Assets** and **Findings**. The list shows each supplier with its **Threat intelligence organization**, its number of **Endpoints** and its **Description**. **Search suppliers...** looks in the name, the organization's name and the description.

   ::screenshot{id=opencrq-suppliers-list alt="The Suppliers list of Grand Meridian Hotels: Corvane Guest Wi-Fi, Harbourline Linen Services, Lanternway Hotel Cloud and Tidewell Payments, each with its description, no threat intelligence organization yet and no endpoint."}

2. Select **Create**. While the tenant has no supplier, the list reads **Record your first supplier**: select **Create a supplier**. The **Create a supplier** panel opens.
3. Enter the **Name** and, optionally, a **Description**: what the supplier does for you, and which data it receives.
4. Optionally, type at least two characters of a name in **Threat intelligence organization**, and choose the supplier's organization among those the tenant's OpenCTI stream delivered: see [Match a supplier to its organization](#match-a-supplier-to-its-organization).
5. Select **Create**.

   ::screenshot{id=opencrq-suppliers-create alt="The Create a supplier panel: the Name and Description fields, then the Threat intelligence organization field with its Search an organization by name placeholder and its help text."}
:::

The supplier opens on its page, with one tile per reading in its header and five tabs: **Overview**, **Endpoints**, **Received data**, **Threat intelligence** and **XTM One**. To choose its endpoints and see which of your data reaches it, follow [Check how your suppliers protect the data you send them](/opencrq/use/attack-surface/supplier-exposure/), which also reads the tiles of the header.

To change the supplier, select **Edit** in its header: the **Edit the supplier** panel takes the same fields, and **Save** keeps them. To delete it, select **Delete** in the menu of its header, or in the menu of its row in the list, then confirm in **Delete supplier**. Its endpoints stay assets of the inventory, with their links to primary assets. To delete several suppliers, check their rows and delete them together.

## Match a supplier to its organization

A supplier matched to its organization in OpenCTI shows what the threat intelligence says about that organization. The match is the organization's STIX id: renaming the organization in OpenCTI does not break it.

:::steps
1. Open the supplier and select **Edit**. On its **Threat intelligence** tab, while the supplier is matched to no organization, **Match an organization** opens the same panel.
2. In **Threat intelligence organization**, type at least two characters of the organization's name. The list shows the organizations whose name holds them, up to 50, whatever the accents and the case. **No organization found** means the tenant's stream has not delivered one with that name: see [Before you start](#before-you-start).
3. Choose the organization, then select **Save**.
:::

OpenCRQ refuses an organization its stream has not delivered. A supplier keeps its organization when OpenCTI deletes it later: the tab then shows the organization's STIX id without its name, and the list a dash.

## Read the threat intelligence on a supplier

Open the supplier and its **Threat intelligence** tab. It holds three cards.

- **Threat intelligence organization**: the organization's name and STIX id. **Open in OpenCTI** opens it there, in a new tab, when OpenCRQ knows the address of your OpenCTI.
- **Threats that target it**: each `targets` relationship of the threat intelligence from a threat to the organization, the most recent first, with its **Threat**, its **Type**, such as an intrusion set, a campaign or **Malware**, **Since**, the relationship's start date or else its creation date, its **Author**, and under **Source** the **Relationship**, which opens it in OpenCTI. Select a row to open the threat in the [threat center](/opencrq/use/threats/threat-center/) when OpenCRQ holds it. A threat you may not read stays in the list without its name. When OpenCTI keeps some threats from you, a warning mark beside the card's title says why: see [Which threats you see](/opencrq/use/threats/threat-center/#which-threats-you-see). With no such relationship, the card reads "The threat intelligence names no threat that targets this organization."
- **Reports that name it**: the OpenCTI reports that contain the organization, read from OpenCTI as you when you open the tab, the latest published first, with their **Report**, **Published on**, **Author** and **Cited threats**, and under **Source** a **Report** link that opens it in OpenCTI. Up to 100 reports show: beyond, a line says that OpenCTI holds more, and the organization's page in OpenCTI lists them all. When OpenCTI does not answer within 5 seconds, refuses you or is not connected, the card reads "OpenCTI could not be read, so the reports that name this organization are unknown. Try again later." With no report you may read, it reads "No report you may read in OpenCTI names this organization."

**Times named as a victim** in the header counts these `targets` relationships, those whose threat you may not read included, and dates the latest. These claims inform you only: no price reads them. A threat that targets the supplier changes no scenario's frequency or loss.

## Follow the CTEM cases on its endpoints

The **XTM One** tab lists the CTEM cases XTM One holds on the supplier's endpoints, read from XTM One as you, with their state, priority and owner, and the header counts the open ones. A supplier with no endpoint has none to show. See [Follow the CTEM cases on a supplier's endpoints](/xtm-one/use/in-opencrq/#follow-the-ctem-cases-on-a-supplier-s-endpoints).

:::example[Record the guest Wi-Fi provider of the hotels]
Claire Morel, cyber risk manager at Grand Meridian Hotels, lists the suppliers the hotels' data reaches. Lanternway Hotel Cloud, which runs the property management system, is recorded already. In :menu[Suppliers], she selects **Create** three times:

- **Name** Corvane Guest Wi-Fi, **Description** "Runs the guest Wi-Fi of the hotels: the guests' traffic crosses its network."
- **Name** Harbourline Linen Services, **Description** "Collects and delivers the hotels' linen, and receives the daily list of occupied rooms."
- **Name** Tidewell Payments, **Description** "Processes the card payments of the Spanish front desks, and receives the card data of each one."

The list reads four suppliers, with no organization and no endpoint yet. Grand Meridian's OpenCTI stream delivers no organization, so **Threat intelligence organization** finds no Corvane. Claire asks the CTI lead to bind a stream that also admits the threats that target organizations. Once it has delivered Corvane's organization, she matches Corvane Guest Wi-Fi to it and reads its **Threat intelligence** tab before the contract renewal.
:::

## Check that it works

- The supplier shows in :menu[Suppliers], with its organization in **Threat intelligence organization** once you matched it.
- Its **Threat intelligence** tab shows the organization card, then the threats that target it and the reports that name it, or the line that says there are none.
- **Times named as a victim** in its header reads a number, not a dash.

## What's next

- [Check how your suppliers protect the data you send them](/opencrq/use/attack-surface/supplier-exposure/): choose a supplier's endpoints among the assets [OpenAEV](/opencrq/use/sources/openaev/) reports, and see which of your data reaches it.
- [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/) that delivers the organizations of your suppliers.
- [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/), such as a harvest now, decrypt later scenario, whose **Ask the supplier** card names the suppliers to ask for a fix.
- [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/), to ask Ariane about a supplier and follow its CTEM cases.
