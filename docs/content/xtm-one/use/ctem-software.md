---
title: Find where a software runs
description: Open the page of a software in the XTM One inventory to read its type, vendor and CPE, its versions, the assets it is installed on and its dependencies.
doc_type: how-to
products: [xtm-one]
personas: [soc-analyst, admin]
owner: docs-xtm-one
last_reviewed: 2026-11-26
---

The page of a software tells you where it runs: each of its versions, the assets it is installed on, and the software it depends on. When a vulnerability names a software, open its page to see which versions and assets it reaches.

::screenshot{id=xtm-one-ctem-software-detail alt="The page of the software Example Hospitality Property Suite with its description, 1 asset and 1 version, and Delete: its facts (Application, the vendor Example Hospitality, its CPE not resolved, entered by hand), the Versions table with version 8.4 on one asset, and the Installed on table with the Property management database at version 8.4."}

## Before you start

- You read the pages of the software as an administrator or as a member of a group with **View signals and cases** or **View and decide**. Every new account joins the `CTEM Viewers` group, which grants the first. Anyone else who opens one lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Only administrators delete a software entered by hand.

## Open a software

:::steps
1. Open :menu[CTEM > Inventory], then the **Software** tab.
2. Click a row. A row of the **Software** section of an asset page opens it too.
3. Read the header: the name of the software, its description, and how many assets and versions it has, such as "1 asset · 1 version".
4. Read its facts: its **Type**, its **Vendor**, its **CPE**, its **Package URL**, its **Origin**, its **Sources** and when it was **Last seen**.
:::

**Back to Software** returns to the tab. If a link opens **Software not found**, no source reports the software since the last sync, or someone deleted it.

The **CPE** fact gives the Common Platform Enumeration (CPE) name of the software, which XTM One matches against the software that OpenCTI relates to a vulnerability. Without a name, it says how far the name is resolved, such as **Not resolved**. A CPE set by an administrator, **Set by hand**, wins over the CPE that a source reports. The **Origin** is **Synced** or **Entered by hand**.

## Read its versions and installs

| Section | What it lists |
| --- | --- |
| **Versions** | Each **Version**, the number of **Assets** that run it, its **CPE**, its **Package URL** and when it was **Last seen**. |
| **Installed on** | Each **Asset** that runs the software, with its **Version**, the component it is **Bundled in**, its **Sources** and when it was **Last seen**. Click a row to open the asset. |

**Installed on** shows 25 rows per page. Type the name of an asset to find it.

## Read its dependencies

An SBOM, the software bill of materials imported on an asset, can say what a software depends on:

- **Depends on** lists the software it needs, with its **Software**, **Version** and **Scope**. **Of this software** gives the version of this software that the dependency was reported for.
- **Used by** lists the other software that depends on it.

Without an SBOM, these sections say "No dependency reported. An SBOM with a dependencies block fills it." and "No other software is reported to depend on it." See [Import an SBOM](/xtm-one/use/ctem-asset/#import-an-sbom).

## Synced software and software entered by hand

- A synced software is one entry per vendor and product, whatever the number of sources that report it. It leaves the inventory when no asset runs it any more.
- A software entered by hand stays until an administrator deletes it. It follows the assets it is attached to when they merge.

To delete a software entered by hand, click **Delete** next to its name, then confirm. It leaves the assets it was attached to, and XTM One confirms with "Software deleted". A synced software has no **Delete**: it leaves the inventory when no asset runs it.

:::example[Grand Meridian finds its property management system]
At Grand Meridian Hotels, the Infrastructure team entered its property management system by hand: Example Hospitality Property Suite, version 8.4, on the Property management database. A vendor bulletin mentions Property Suite, so Hélène Marchetti opens it on the **Software** tab.

The page reads "1 asset · 1 version". **Installed on** lists the Property management database at version 8.4. Its **CPE** is **Not resolved**, so XTM One matches it by its product name. Hélène asks the Infrastructure team for the fixed version.
:::

## What's next

- [Read everything known about an asset](/xtm-one/use/ctem-asset/) that runs it.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
