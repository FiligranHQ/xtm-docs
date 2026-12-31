---
title: Find which assets support a primary asset
description: Open the page of a primary asset in XTM One to read its criticality and owner, the inventory assets that support it, and the open cases that reach it.
doc_type: how-to
products: [xtm-one]
personas: [executive, soc-manager]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

A primary asset is what your business cannot lose, such as a booking platform or the guest data. Its page lists the assets of the inventory linked to it directly, the members of the asset groups linked to it, and the open cases that reach it. An asset that joins a group only by its membership rule is not listed. Read it to see what an exposure puts at risk, or what a fix protects.

::screenshot{id=xtm-one-ctem-primary-asset-detail alt="The page of the primary asset Guest booking platform: Critical, owned by Hélène Marchetti, business service Online booking, entered by hand, 1 linked directly and 2 through asset groups. Its Supporting assets table lists the Paris data center edge gateway, linked directly and through the asset group Paris data center, and the Property management database, through the group. Below, its Cases section, filtered on the open states, lists Upgrade Example Networks Example Edge Gateway to a fixed version."}

## Before you start

- The **Business** tab of :menu[CTEM > Inventory] lists the primary assets in **Primary assets and business services**. See [Where the primary assets come from](#where-the-primary-assets-come-from).
- You open the pages of the primary assets as an administrator, or with a role that carries **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**. Every new account joins the `CTEM Viewers` group, whose `CTEM Viewer` role carries the two view capabilities. Anyone else who opens one lands on the home page. **Cases** lists the cases of which you see an issue that reaches the primary asset: a signal of XTM One, which everyone who opens the page sees, or an issue of OpenCTI or OpenAEV that your own account there can read. Two people can thus read different cases on the same primary asset. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).

## Open a primary asset

:::steps
1. Open :menu[CTEM > Inventory], then the **Business** tab.
2. In **Primary assets and business services**, click a primary asset. The page of an asset and the page of a case also open it.
3. Read its facts: its **Criticality**, from **Low** to **Critical**, its **Owner**, its **Business service** and its **Source**.
4. Read **Supporting assets**: how many inventory records are linked to it directly, and how many reach it as members of a linked asset group. The table's search and filters do not change them. An asset in two linked groups counts in each.
:::

The page opens at `/ctem/inventory/primary-assets/` followed by the name of the primary asset. **Back to Inventory** returns to the **Business** tab. If a link opens **Primary asset not found**, the primary asset was renamed or removed. A renamed primary asset keeps its links: open it again from the **Business** tab.

## Where the primary assets come from

A primary asset of XTM One can come from several sources at once: a person types it on the **Business** tab, a CSV import or the API adds it, an AI agent writes it, or a sync brings it from a platform such as OpenCRQ. Each source keeps its own record, and the records that carry the same name, whatever its case, make one primary asset.

- **Values.** A record that a person, an import, the API or an agent wrote wins over a platform's record. Among records of the same kind, the first filled value wins, and an empty value never erases a filled one. A primary asset that states no criticality reads **High**.
- **Name.** The name a person gave wins over the name of a platform. A platform that renames its record keeps the same primary asset.
- **Source.** The **Source** column of the **Business** tab names every source of the primary asset, and its filter counts the primary asset under each. The **Source** of its page names one: the first record a person, an import, the API or an agent wrote, else the first record.

OpenCRQ works both ways. An inbound sync brings in the primary assets of OpenCRQ, and a primary asset whose name matches exactly one of them is that primary asset. An outbound sync creates in OpenCRQ the primary assets that its filters keep, that no platform holds and whose name OpenCRQ does not already carry: their name, business service, and the four security needs at their criticality. It updates and deletes only the primary assets it created, and the inbound sync never brings them back. To set up either sync, see [Feed the inventory from your platforms](/xtm-one/use/ctem-inventory/#feed-the-inventory-from-your-platforms).

## Read the supporting assets

The **Supporting assets** section gives one row per inventory record and per way it reaches the primary asset, 25 rows per page. An asset merged from several records can have a row for each:

| Column | What it gives |
| --- | --- |
| **Asset** | The name of the asset. Click the row to open its page. |
| **Reaches it** | **Linked directly**, or **Through the asset group** followed by the name of the group. |
| **Roles** | The roles of the asset for the primary asset. |
| **Inherited security needs** | How much of each need of the primary asset the asset inherits: **Availability**, **Integrity**, **Confidentiality** and **Traceability**, each **Not inherited**, **Inherited lower** or **Inherited in full**. |
| **Criticality** | The criticality of the asset, as its page shows it. A level that OpenCRQ derives from the security needs of a primary asset never replaces one typed in XTM One. Sort on it to read the most critical first. |
| **Link source** | Who made the link: **Rule**, **Entered by hand** or **OpenCRQ**. |

When a link gives no roles or needs, the cell reads **None**. An asset in a linked group that is also linked directly has two rows.

Type in **Search assets or asset groups by name** to find a row, and filter the rows by **Reaches it** and **Link source**. The search, the filters, the sort and the page stay in the address. So the back button of your browser returns from an asset to the same rows, and you can share the link.

The section says "No asset of the inventory supports this primary asset yet." when nothing links to it.

### Where the links come from

A person links the assets and asset groups that the primary asset runs on: their links read **Entered by hand**. The OpenCRQ sync adds its own, as **Rule** or **OpenCRQ**. A person's choice wins: a synced link that a person removes stays removed, and the sync never adds it back.

The sync reads the supporting assets of the primary assets that come from OpenCRQ, up to 5,000 links per sync. It links each supporting asset to the inventory asset that carries its OpenCRQ identifier, whatever source synced that asset. Otherwise, it looks for the name, hostname or FQDN that OpenCRQ gives. A supporting asset that names no asset of the inventory, or several, gets no link. Import the source that holds it, merge the assets, or link it by hand.

A sync that stops at 5,000 links removes none. Otherwise, a link that OpenCRQ no longer lists leaves the page at the next sync.

Renaming a primary asset on the **Business** tab keeps it the same primary asset. When you save, every link it has follows the new name, whatever made it. Before you save, its row keeps its number of linked assets in the **Assets** column. Other cases:

- Two primary assets that swap their names swap their links.
- A primary asset renamed to a name the list already holds becomes that primary asset, and its links go to it.
- A primary asset you remove loses its links.
- Each link moved or deleted is an entry of the change log.
- The [tracked organizations](/xtm-one/administer/tracked-organizations/) that name it among the primary assets that depend on them follow too: they read the new name, or the primary asset it became. A primary asset you remove leaves them.

The name of a row that a platform brings never renames a primary asset. A save through the API that names no rename counts as one only when exactly one name is gone and one is new. Both must come from the same source, with every other field equal. Otherwise, XTM One removes the old primary asset and creates the new one. Names compare whatever their case, so `Straße` and `STRASSE` are one name.

## Read the cases

The **Cases** section lists the cases of which an issue reaches the primary asset, each case once. A [copy made for a demo](/xtm-one/use/ctem-cases/#copy-a-case-for-a-demo) is never listed, even for an administrator.

The section opens on the open cases: its **State** filter keeps **New**, **Analyzing**, **Waiting for decision**, **Remediating** and **Validating**, each with its count. Remove the filter, or add **Mitigated, watching**, **Resolved** or **Accepted risk**, to read the closed cases too. The count beside the title is the number of cases the list holds under its filters.

Each row gives the **Case**, its **State**, **Priority** and **Due** date, the highest priority first, 25 per page. Click a header to sort on it. Type in **Search fix, product or version** to find a case, then click a row to open it. The filter, the search, the sort and the page stay in the address of the page: Back, a reload or a link you share opens the list as you left it. The CSV export holds every case the filters keep, not only the page.

A case opened from a signal reaches the primary assets that its decision recorded. A case that holds an issue of OpenCTI or OpenAEV reaches every primary asset that the inventory links reach from the issue's product or assets. A match by name, Common Platform Enumeration (CPE) or operating system family counts too: a case listed here can be a possible exposure, not a proven one. When the vulnerability gives several affected ranges for one product, often one per release branch, an installed version is judged on all of them, and a preview build such as `7.6:preview4` comes before version 7.6. The name of a language package matches whole: `validator` is not `Nu.Validator`.

With no case, or none open while the filter keeps the open states, the section says "No open case reaches this primary asset." With another filter or a search and nothing left, it says "No case matches these filters". To see how a case ties a signal to the primary assets, see [How cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

:::example[Hélène sees what the gateway case puts at risk]
Grand Meridian Hotels takes its online bookings on the Guest booking platform, a **Critical** primary asset. Hélène Marchetti, its chief information security officer (CISO), owns it. She opens it from the **Business** tab.

**Supporting assets** reads "1 linked directly" and "2 through asset groups". The Paris data center edge gateway supports it directly and through the asset group Paris data center, and the Property management database through the group. **Cases** holds "Upgrade Example Networks Example Edge Gateway to a fixed version", **Critical**. Until the gateway is upgraded, the bookings of every hotel are exposed.
:::

## What's next

- [Read everything known about an asset](/xtm-one/use/ctem-asset/) that supports it.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
- [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) that weighs the signals.
