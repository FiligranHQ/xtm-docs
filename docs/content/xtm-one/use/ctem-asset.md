---
title: Read everything known about an asset
description: Open the page of an asset of the XTM One inventory to read its facts and sources, its owner, its open cases and findings, the primary assets it supports, its groups, its software and its cryptography.
doc_type: how-to
products: [xtm-one]
personas: [soc-analyst, soc-manager, admin]
owner: docs-xtm-one
last_reviewed: 2026-11-26
---

The page of an asset gathers what XTM One knows about one real thing. You read its facts with the source of each one, its owner, its open cases and exposure findings, the primary assets and asset groups it belongs to, its software and its cryptographic components. It also lists the source records merged into it. Open it before you fix an asset, to see what else depends on it.

::screenshot{id=xtm-one-ctem-asset-detail alt="The page of the asset Paris data center edge gateway, entered by hand, with Update: its facts (Network device, Very high, internet-facing, Production), its owner SOC, Team, 2 members, inherited from Paris data center, with Change, and its asset group Paris data center; Open cases with no open case on this asset, Findings with no finding on this asset, the primary asset Guest booking platform it supports, and its asset group Paris data center."}

## Before you start

- Reading the pages of the assets needs a role with a CTEM capability, **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**, or the admin role. Anyone else who opens one lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Only administrators change the owner of an asset, update or delete it, add or remove software by hand, import a software bill of materials (SBOM) and keep two records apart.

## Open an asset

:::steps
1. Open :menu[CTEM > Inventory], then click a row of the **Assets** tab. The **Installed on** rows of a software and the supporting assets of a primary asset open it too.
2. Read the header: the name of the asset, its category icon and the sources that know it. The "i" beside the name, **How this asset was matched**, explains why records merged into it.
3. Read the facts: the **Category**, **Operating system**, **Criticality**, **Internet facing**, **Environment**, **Owner** and **Asset group** of the asset. Hover a fact to read the source it comes from.
4. Read its identifiers: **Hostname**, **FQDN**, **IP addresses**, **MAC addresses**, **Serial number** and **Device id**, then **Last seen**, which names each source with its date.
:::

A fact that no source knows is hidden, except **Owner**, which every reader sees. **Back to Inventory** returns to the list.

A host that OpenAEV and OpenCRQ both hold is one asset: XTM One reads the hostname and FQDN of an OpenCRQ supporting asset and matches it to the other records.

If a link opens **Asset not found**, a newer sync, a merge or a split replaced the asset.

### Its owner

The **Owner** of an asset is an account or a team of XTM One: the one a CTEM case on the asset names to act. Under the name, the fact reads the email of a person or the size of a team, such as "Team, 2 members", then where the owner comes from:

| Origin | The owner is |
| --- | --- |
| **Set on the asset** | The owner an administrator chose for this asset. |
| **Inherited from** a group | The owner of the asset group of the asset. In two owned groups, the smallest one wins, the one with the fewest assets. |
| **Default case owner** | The default case owner of the platform, when neither the asset nor its groups have an owner. |

The fact reads **No owner** when none applies, and **Owner unknown** when XTM One could not read it. An account or a team removed since reads "Deleted account" or "Deleted team". The person that an endpoint manager or an EDR reports on a device, such as Microsoft Intune, Tanium, Microsoft Defender, CrowdStrike or SentinelOne, is the **Device user**, never the owner. Intune and Microsoft Defender report it only when their sync has **Device owner** on, off by default because it copies personal data. Intune gives the primary user of the device. Defender gives the account seen logged on whose most-used machine it is, else the one seen last, for 5,000 machines at most per run.

To set the owner, as an administrator:

:::steps
1. Click **Change** beside **Owner**.
2. In **Search a team or a person**, pick a team under **Teams** or a person under **People**. XTM One saves it at once and confirms with "Owner saved".
3. To remove the owner set on the asset, pick the first choice, which names what the asset then takes, such as **Use the inherited owner (SOC, from Paris data center)**. It reads **No owner** when nothing remains.
:::

**Cancel** closes the picker. When the save fails, XTM One says "The owner was not saved" with the reason.

### Its cases, findings, primary assets and groups

| Section | What it lists |
| --- | --- |
| **Open cases** | The cases not resolved yet whose issues name the asset, 25 per page, with their **Case**, **State**, **Priority** and **Due** date. A mitigated case and an accepted risk stay listed. Search a title in **Search cases by title**, then click a row to open the case. With none, it says "No open case on this asset." |
| **Findings** | The exposure findings of the asset that sources report. See [Its findings](#its-findings). |
| **Primary assets it supports** | The primary assets that name this asset itself. Click one to open its page. |
| **Asset groups** | The groups the asset is a member of: the group its **Asset group** names, or one whose sync lists it. A group it matches only by its membership rule is not listed. Click one to open its page. |

A primary asset that reaches the asset through an asset group lists it on [its own page](/xtm-one/use/ctem-primary-asset/) only.

### Its findings

The **Findings** section lists the vulnerabilities, misconfigurations, code flaws, secrets and exposures that the scanner, EDR, cloud and code sources report on the asset. Open findings come first, the newest sighting first, 25 per page. The count beside the title adds the open and the fixed ones.

| Column | What it reads |
| --- | --- |
| **Finding** | The finding itself, such as a CVE, with the title its source gives under it. |
| **Software** | The software the finding hits, with its installed version. |
| **Finding state** | **Open** while the source still reports it, **Fixed** once the source no longer lists it or names it resolved. |
| **Kind** | **Vulnerability**, **Misconfiguration**, **Code flaw**, **Secret** or **Exposure**. |
| **Severity**, **Source**, **First seen** and **Last seen** | How severe it is, the source that reports it, and when that source first and last saw it. |

Search in **Search findings**, or filter on **Finding state**, **Kind** and **Severity**. With none, the section says "No finding on this asset."

Click a row to read the whole finding. Its dialog groups what the source gives: **Affected software**, with the **Installed version** and **Fixed version**, then **Risk**, with the **CVSS**, **EPSS**, **KEV** and **Fix available**. **Detection** dates it, and **Location** names the asset and the **Case** that holds the finding, with its state. A field the source leaves empty is left out.

### Its software and sources

The **Software** section lists what runs on the asset, 25 rows per page: each **Software** with its **Version**, the component it is **Bundled in**, its **Sources** and when it was **Last seen**. **Version** reads **Unknown** when no source knows it. Click a row to open the page of the software.

- A software reads under its readable name. When a source reported it under a raw vendor and product name, hover the name to read "Reported by the source as" that name.
- The search box finds a software among all the rows of the asset, and the count then reads how many match, such as "3 of 120".
- A software entered by hand has a trash icon, **Remove from this asset**, for administrators. See [Add software by hand](#add-software-by-hand).

For a code repository, the section is **Dependencies**: each **Package** adds its **Package URL**, the identifier the matching of vulnerabilities reads.

The **Sources** section lists the records merged into the asset: each **Source**, the ID of the asset there in **Its id there**, and **Last seen**. A record typed in XTM One reads **Entered by hand**. When XTM One knows the address of a record on its platform, an icon beside its ID, such as **Open in GitHub**, opens it in a new tab. Records of GitHub, GitLab, OpenCTI, OpenAEV, OpenCRQ, Microsoft Intune and Microsoft Defender for Endpoint have one.

::screenshot{id=xtm-one-ctem-asset-software alt="The Software, Cryptography and Sources sections of the Paris data center edge gateway: Add software and Import SBOM, the firewall operating system Example Networks Example Edge Gateway at version 11.1 with its Remove from this asset icon, no cryptographic component known yet, and the record entered by hand."}

### Its cryptographic components

The **Cryptography** section, between **Software** and **Sources**, lists the algorithms, certificates, protocols and keys found on the asset. When some of them are at risk, a line above the list counts them, such as "3 components a quantum computer would break".

| Column | What it reads |
| --- | --- |
| **Component** | The name of the component with its key size, and below it the certificate it belongs to. |
| **Kind** | **Algorithm**, **Certificate**, **Protocol** or **Key**. |
| **Quantum** | **Quantum-vulnerable**, **Quantum-safe** or **Not known**. |
| **Location**, **Source** and **Last seen** | Where the component was found, by which source, and when. |

The vulnerable components come first, then those not known, then the safe ones. The section shows 200 components at most, 25 per page, and its search box reads the component, its certificate, its location and its source. With none, it says "No cryptographic component known on this asset yet."

XTM One fills the section from three kinds of source, matched to the asset on its name, FQDN, hostname, IP addresses and cloud ID:

- Tenable, with its scanner sync, Wiz and CrowdStrike Falcon, read once a day. An integration whose sync is off in the signal sources of CTEM is not read.
- The latest post-quantum TLS probe of OpenAEV.
- A cryptography bill of materials (CBOM) imported on the asset. See [Import an SBOM](#import-an-sbom).

The cases of a post-quantum migration list the same components. See [Read a post-quantum case](/xtm-one/use/ctem-cases/#read-a-post-quantum-case).

## Update or delete the asset

Administrators see **Update** and, for an asset entered by hand only, **Delete** next to the name.

- **Update** opens the form of the asset. The fields that a source syncs are locked. Its **Owner** is the same picker of teams and people as on the page.
- **Delete** shows when every record of the asset was entered by hand. After you confirm, the asset leaves the inventory and its asset groups, and XTM One confirms with "Asset deleted". A synced asset comes back with its next sync: exclude it from the sync instead.

## Add software by hand

Sources report most of the software of an asset. Add one by hand when no source reports it, so that the CTEM agents match its vulnerabilities. The **Dependencies** of a code repository come from its sync and its SBOMs only.

:::steps
1. In the **Software** section, click **Add software**.
2. In **Software**, search a software entered by hand, or pick **New software** to type one. A software that a source reports isn't in the list: it comes with its source.
3. For a new software, fill **Product**, such as Kibana, and **Vendor**, such as Elastic. The CTEM agents match vulnerabilities on the vendor, the product and the version.
4. Type the **Version** installed on the asset, such as 8.15.0. Left empty, the version is unknown, and the agents match the product alone.
5. Click **Add**.
:::

::screenshot{id=xtm-one-ctem-asset-add-software alt="The Add software dialog of an asset: Software entered by hand stays on this asset across syncs, until you remove it, the Software picker of the software entered by hand, the Version left empty for an unknown version, and Cancel and Add."}

XTM One confirms with "Software added to" the asset, or says that the asset already has this software at this version. A new software whose vendor and product already exist is refused with "A software with this vendor and product already exists": search it instead. The addition is audited, and the software stays on the asset across syncs and merges, until you remove it.

To remove it, click the trash icon of its row, **Remove from this asset**, then confirm with **Remove from this asset**. Only the software entered by hand at this version leaves the asset: the software itself stays in the inventory. XTM One confirms with "Software removed from this asset". A software that a source reports has no trash icon. See [Synced software and software entered by hand](/xtm-one/use/ctem-software/#synced-software-and-software-entered-by-hand).

## Import an SBOM

An SBOM lists the components of a software or an image. Import one to fill the **Software** section of the asset. A CycloneDX 1.6 document that lists cryptographic assets, a CBOM, fills the **Cryptography** section too.

:::steps
1. In the **Software** section, click **Import SBOM**.
2. Choose the JSON file of a CycloneDX or Software Package Data Exchange (SPDX) SBOM, or of a CycloneDX CBOM.
3. XTM One confirms with the number of software components imported, such as "12 components imported". A CBOM without software reads "0 components imported", and its components show in **Cryptography** with the source **CBOM**.
:::

Importing the same document again replaces its components, and another document adds its own. The last CBOM of the asset replaces the cryptographic components of the CBOM before it. XTM One refuses a file that is not JSON, not CycloneDX or SPDX, larger than 20 MB, or with more than 10,000 components. "The SBOM was not imported" then gives the reason.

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

The facts read **Network device**, **Very high**, internet-facing and **Production**. **Owner** reads SOC, "Team, 2 members · Inherited from Paris data center": the case names his team to act. **Open cases** reads "No open case on this asset": the upgrade case comes from a vulnerability OpenCTI reads on the gateway's software, which names no host, so it shows on the case's page, where the gateway is among the affected assets. **Primary assets it supports** names the Guest booking platform: the gateway carries the online bookings of every hotel. **Asset groups** lists Paris data center, the group its **Asset group** fact names. In **Software**, Example Networks Example Edge Gateway reads version 11.1, entered by hand. Julien plans the upgrade outside the evening peak of bookings: once it is done, an administrator adds the fixed version by hand and removes 11.1.
:::

## What's next

- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- [Find which assets support a primary asset](/xtm-one/use/ctem-primary-asset/).
- [Find where a software runs](/xtm-one/use/ctem-software/).
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
