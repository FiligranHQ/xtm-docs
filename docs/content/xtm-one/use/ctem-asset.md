---
title: Read everything known about an asset
description: Open the page of an asset of the XTM One inventory to read its facts and sources, its open cases, the primary assets it supports, its groups and its software.
doc_type: how-to
products: [xtm-one]
personas: [soc-analyst, soc-manager, admin]
owner: docs-xtm-one
last_reviewed: 2026-11-26
---

The page of an asset gathers what XTM One knows about one real thing. You read its facts with the source of each one, its open cases, the primary assets and asset groups it belongs to, and its software. It also lists the source records merged into it. Open it before you fix an asset, to see what else depends on it.

::screenshot{id=xtm-one-ctem-asset-detail alt="The page of the asset Paris data center edge gateway, entered by hand, with Update: its facts (Network device, Very high, internet-facing, Production, the asset group Paris data center), Open cases with no open case on this asset, the primary asset Guest booking platform it supports, and its asset group Paris data center."}

## Before you start

- Reading the pages of the assets needs a CTEM right, **View signals and cases** or **View and decide**, or the admin role. Anyone else who opens one lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Only administrators update or delete an asset, import a software bill of materials (SBOM) and keep two records apart.

## Open an asset

:::steps
1. Open :menu[CTEM > Inventory], then click a row of the **Assets** tab. The **Installed on** rows of a software and the supporting assets of a primary asset open it too.
2. Read the header: the name of the asset, its category icon and the sources that know it. The "i" beside the name, **How this asset was matched**, explains why records merged into it.
3. Read the facts: the **Category**, **Operating system**, **Criticality**, **Internet facing**, **Environment**, **Owner** and **Asset group** of the asset. Hover a fact to read the source it comes from.
4. Read its identifiers: **Hostname**, **FQDN**, **IP addresses**, **MAC addresses**, **Serial number** and **Device id**, then **Last seen**, which names each source with its date.
:::

A fact that no source knows is hidden. When no source knows any, the card says "No source says more about this asset yet." **Back to Inventory** returns to the list.

If a link opens **Asset not found**, a newer sync, a merge or a split replaced the asset.

### Its cases, primary assets and groups

| Section | What it lists |
| --- | --- |
| **Open cases** | The cases on the asset that are not resolved, with their **Case**, **State**, **Priority** and **Due** date. Click a row to open the case. |
| **Primary assets it supports** | The primary assets that name this asset itself. Click one to open its page. |
| **Asset groups** | The groups the asset is a member of: the group its **Asset group** names, or one whose sync lists it. A group it matches only by its membership rule is not listed. Click one to open its page. |

A primary asset that reaches the asset through an asset group lists it on [its own page](/xtm-one/use/ctem-primary-asset/) only.

### Its software and sources

The **Software** section lists what runs on the asset, 25 rows per page: each **Software** with its **Version**, the component it is **Bundled in**, its **Sources** and when it was **Last seen**. **Version** reads **Unknown** when no source knows it. Click a row to open the page of the software.

For a code repository, the section is **Dependencies**: each **Package** adds its **Package URL**, the identifier the matching of vulnerabilities reads.

The **Sources** section lists the records merged into the asset: each **Source**, the ID of the asset there in **Its id there**, and **Last seen**. A record typed in XTM One reads **Entered by hand**.

## Update or delete the asset

Administrators see **Update** and, for an asset entered by hand only, **Delete** next to the name.

- **Update** opens the form of the asset. The fields that a source syncs are locked.
- **Delete** shows when every record of the asset was entered by hand. After you confirm, the asset leaves the inventory and its asset groups, and XTM One confirms with "Asset deleted". A synced asset comes back with its next sync: exclude it from the sync instead.

## Import an SBOM

An SBOM lists the components of a software or an image. Import one to fill the **Software** section of the asset.

:::steps
1. In the **Software** section, click **Import SBOM**.
2. Choose the JSON file of a CycloneDX or Software Package Data Exchange (SPDX) SBOM.
3. XTM One confirms with the number of components imported, such as "12 components imported".
:::

Importing the same document again replaces its components, and another document adds its own. XTM One refuses a file that is not JSON, not CycloneDX or SPDX, larger than 20 MB, or with more than 10,000 components. "The SBOM was not imported" then gives the reason.

## Keep two records apart

XTM One merges the records of several sources when they share an identifier, such as a serial number or a hostname. When two of these records are in fact two things, split them:

:::steps
1. In the **Sources** section, select the two records, exactly two.
2. Click **Keep apart**.
3. Confirm with **Keep apart** in **Keep these two records apart?**.
:::

XTM One confirms with "The two records are kept apart" and returns to the inventory, where they are two assets. The split is audited and lasts across the syncs, whatever their identifiers say. To join two assets instead, see [Merge assets](/xtm-one/use/ctem-inventory/#merge-assets).

:::example[Julien checks the gateway behind a case]
On Monday 13 April 2026, Julien Bernard, of the security operations center (SOC) of Grand Meridian Hotels, takes the case "Upgrade Example Networks Example Edge Gateway to a fixed version". Before the change, he opens the Paris data center edge gateway in :menu[CTEM > Inventory].

The facts read **Network device**, **Very high**, internet-facing and **Production**. **Open cases** reads "No open case on this asset": the upgrade case comes from a vulnerability OpenCTI reads on the gateway's software, which names no host, so it shows on the case's page, where the gateway is among the affected assets. **Primary assets it supports** names the Guest booking platform: the gateway carries the online bookings of every hotel. **Asset groups** lists Paris data center, the group its **Asset group** fact names. Julien plans the upgrade outside the evening peak of bookings.
:::

## What's next

- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- [Find which assets support a primary asset](/xtm-one/use/ctem-primary-asset/).
- [Find where a software runs](/xtm-one/use/ctem-software/).
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
