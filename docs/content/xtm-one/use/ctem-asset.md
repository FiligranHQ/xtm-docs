---
title: Read everything known about an asset
description: Open an asset of the XTM One inventory to read its facts and sources, its CTEM owner, asset owner and device user, its cases and findings, primary assets, groups, software and cryptography.
doc_type: how-to
products: [xtm-one]
personas: [soc-analyst, soc-manager, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

The page of an asset gathers what XTM One knows about one real thing. You read its facts with the source of each one, the CTEM owner who receives its cases, the people accountable for it and using it, its cases and exposure findings, the primary assets and asset groups it belongs to, its software and its cryptographic components. It also lists the source records merged into it. Open it before you fix an asset, to see what else depends on it.

::screenshot{id=xtm-one-ctem-asset-detail alt="The page of the asset Paris data center edge gateway, entered by hand, with Update: its facts (Network device, Very high set by a person, internet-facing, Production), its CTEM owner SOC, Team, 2 members, inherited from Paris data center, with Change, its asset owner Infrastructure team, its asset group Paris data center, and a First seen that no source gives; Cases with no open case on this asset, Findings with no finding on this asset, the primary asset Guest booking platform it supports, linked directly and through the asset group Paris data center, both entered by hand, and its asset group Paris data center."}

## Before you start

- Reading the pages of the assets needs a role with a CTEM capability, **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**, or the admin role. Anyone else who opens one lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Only administrators change the CTEM owner or the asset owner of an asset, update or delete it, add or remove software by hand, import a software bill of materials (SBOM) and keep two records apart.

## Open an asset

:::steps
1. Open :menu[CTEM > Inventory], then click a row of the **Assets** tab. The **Installed on** rows of a software and the supporting assets of a primary asset open it too.
2. Read the header: the name of the asset, its category icon and the sources that know it, after a **Stale asset** badge when no source has seen it for a while. The "i" beside the name, **How this asset was matched**, explains why records merged into it.
3. Read the facts: the **Category**, **Operating system**, **Criticality**, **Internet facing**, **Environment**, **CTEM owner**, **Asset owner**, **Device user**, **Asset group**, **Description** and **Tags** of the asset. Hover the **Category**, **Operating system**, **Internet facing**, **Environment**, **Asset owner**, **Device user** or **Asset group** to read the source it comes from. The **Criticality** names it on a line under the level.
4. Read its identifiers: **Hostname**, **FQDN**, **IP addresses**, **MAC addresses**, **Serial number** and **Device id**, then **First seen** and **Last seen**, each with one date and the source that gives it.
:::

A fact that no source knows is hidden, except **CTEM owner**, which every reader sees, and **First seen**, which then reads "No source gives this date".

When Microsoft Defender for Endpoint still sees a device check in but reports its sensor without data or with impaired communication, the **EDR sensor** fact says so, after the name of the source: "The EDR still sees this device check in, but its sensor has sent no activity since" the date of its last activity, when XTM One read one. A check-in alone does not prove that the sensor watches the device. **Back to Inventory** returns to the list.

A host that OpenAEV and OpenCRQ both hold is one asset: XTM One reads the hostname and FQDN of an OpenCRQ supporting asset and matches it to the other records.

If a link opens **Asset not found**, a newer sync, a merge or a split replaced the asset, or XTM One removed it because no source had seen it for too long.

### When the asset was first and last seen

The **First seen** of an asset is the earliest date any of its sources first saw it, and its **Last seen** the latest date any of them last saw it. Each fact names the source that gives the date, and the **Sources** section gives the dates of every source: see [Its software and sources](#its-software-and-sources). Sources such as Microsoft Defender for Endpoint, Tenable, CrowdStrike Falcon or ServiceNow give a first seen date. Neither the day XTM One imported the asset nor a last seen date ever stands in for a first seen date: an asset that only a person entered reads "No source gives this date", and has no **Last seen**.

The same two dates are optional columns of the assets list in :menu[CTEM > Inventory]. XTM One also sends them to OpenCRQ with the asset, when the connected OpenCRQ takes them.

### When the asset is stale

The **Stale asset** badge shows when the newest date at which any source saw the asset is older than **Stale after (days)**, 30 by default. An asset with no date is never stale. A stale asset stays in the inventory, marked, and its signals and cases follow the same limit.

By default, XTM One removes an asset that no source has seen for 90 days. An asset unseen for that long stays in the inventory in these cases:

- One of its records is not owned by a platform sync, such as a record entered by hand.
- A source that lists what exists still lists it: a cloud, a code platform, a configuration management database or an identity provider.
- A source gives no date for it, or its source has not looked since.
- Its source reported a finding or a signal on it since, or saw its device under another record.

A removed asset comes back by itself when a source sees it again, with the owner, groups and tags people had set, unless its source had stopped listing it for more than a year. Administrators set both ages on the **Stale and removed assets** card of the inventory's **Configuration**: see [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).

### Where its criticality comes from

Under the **Criticality** of the asset, a line says where its level comes from:

| Line | The level is |
| --- | --- |
| "Set by a person" | The one a person set on the asset, in its form. |
| "Set by a person, and sent by" a source | The one a person set, which the source sends too. |
| "Sent by" a source, such as OpenAEV | The one the source sends. |
| "Derived from the availability need of" a primary asset, or the integrity, confidentiality or traceability need | The one OpenCRQ derives from the security needs of the primary assets the asset supports. The line names two of them and counts the others, or reads "Derived" when OpenCRQ names none. XTM One shows it when it is higher than the level the sources state, unless the level that applies is a person's. |
| "From the asset group" and the name of the group | The highest level of the asset groups of the asset, when neither a source nor a person gives it one. |

When a person and a source both give a level, the order of the sources for the **Criticality** decides which one applies, and a second line names the other. "OpenAEV sends High, which does not apply" reads under a level set by a person. "Medium, set by a person, does not apply" reads under the level of a source that comes first. By default, OpenCRQ comes before a person, and a person before OpenAEV and OpenCTI: see [Choose how records merge](/xtm-one/use/ctem-inventory/#choose-how-records-merge). To set the level, see [Update or delete the asset](#update-or-delete-the-asset).

### Its CTEM owner

The **CTEM owner** of an asset is an account or a team of XTM One: the one that receives the CTEM cases and tickets of the asset. It is the only person on the asset who routes a case. Under the name, the fact reads the email of a person or the size of a team, such as "Team, 2 members", then where the CTEM owner comes from:

| Origin | The CTEM owner is |
| --- | --- |
| **Set on the asset** | The owner an administrator chose for this asset, or the owner a source such as ServiceNow names, when that name is the email of an active account or the name of a team. A sync never replaces an administrator's choice. When the asset merges into another one, the owner an administrator chose follows it, unless the other asset has its own chosen owner. |
| **Inherited from** a group | The CTEM owner of the asset group of the asset. In two owned groups, the smallest one wins, the one with the fewest assets. |
| **Default case owner** | The default case owner of the platform, when neither the asset nor its groups have a CTEM owner. |

The fact reads **No owner** when none applies, and **Owner unknown** when XTM One could not read it. An account deactivated or deleted since, or a team deleted since, no longer owns the asset. The fact then reads the CTEM owner of its smallest owned group, else the default case owner.

To set the CTEM owner, as an administrator:

:::steps
1. Click **Change** beside **CTEM owner**.
2. In **Search a team or a person**, pick a team under **Teams** or a person under **People**. XTM One saves it at once and confirms with "Owner saved".
3. To remove the owner set on the asset, pick the first choice, which names what the asset then takes, such as **Use the inherited owner (SOC, from Paris data center)**. It reads **No owner** when nothing remains.
:::

**Cancel** closes the picker. When the save fails, XTM One says "The CTEM owner was not saved" with the reason.

### Its asset owner and device user

Two other people can be named on an asset. The device user and an asset owner typed in XTM One are for information only: neither routes a case nor receives a ticket. An asset owner that a sync sends can do more: when it is the email of an active account or the name of a team, it also becomes the CTEM owner set on the asset, unless an administrator chose one. Each fact shows only when a source or a person gave a name, and its "i" says what it is for.

| Fact | Who it is | Where it comes from |
| --- | --- | --- |
| **Asset owner** | The person or group accountable for the asset. | The **Asset owner** field of the asset's form, a CSV import, or a source that names one, such as OpenCRQ. A name an administrator types wins over a synced one. |
| **Device user** | The person who uses the device. | Microsoft Intune or Microsoft Defender for Endpoint, when their sync has **Device user** on, or a CSV import. When Intune and Defender both report one, Intune's wins. |

When the name matches a user or a group of your directory that the inventory holds, such as an Entra ID user, the fact links to the page of that identity, with "Account inactive" when its account is disabled or inactive. Otherwise, the name shows as the source sent it. The CTEM agents read both facts.

Intune and Microsoft Defender report the device user only when their sync has **Device user** on, off by default because it copies personal data. Intune gives the primary user of the device. Defender gives the account seen logged on whose most-used machine it is, else the one seen last, for 5,000 machines at most per run.

### Its cases, findings, primary assets and groups

| Section | What it lists |
| --- | --- |
| **Cases** | The CTEM cases whose issues are about the asset. It opens on the open ones. See [Its cases](#its-cases). |
| **Findings** | The exposure findings of the asset that sources report. It opens on the open ones. See [Its findings](#its-findings). |
| **Primary assets it supports** | Each primary asset the asset supports, once, with every path that leads to it. Click one to open its page. With none, it says "This asset is linked to no primary asset." |
| **Asset groups** | The groups the asset is a member of: the group its **Asset group** names, or one whose sync lists it. A group it matches only by its membership rule is not listed. Click one to open its page. |

The **Primary assets it supports** section reads the links of the asset, the same ones as the **Supporting assets** of [the primary asset's page](/xtm-one/use/ctem-primary-asset/). Beside each primary asset, one line per path:

- How the asset reaches it: **Linked directly**, or **Through the asset group** followed by the name of the group. An asset merged from records of several names reads **Linked directly as** the name of the record linked.
- Who made the link: **Rule**, **Entered by hand** or **OpenCRQ**.
- **Roles:** the roles the link gives, such as stores or processes, when it has any.

A primary asset whose list of assets, in the organization context, names the asset but holds no link to it reads **Named by a person**. A link kept under a name that the organization context no longer holds shows the name without a link: its page no longer exists.

### Its cases

The **Cases** section lists the CTEM cases whose issues are about the asset, as :menu[CTEM > Cases] reads them. An issue that holds a device by its ID lists its case on that device only, never on another asset of the same name.

The section opens on the open cases: its **State** filter keeps **New**, **Analyzing**, **Waiting for decision**, **Remediating** and **Validating**, each with its count. Remove the filter, or add **Mitigated, watching**, **Resolved** or **Accepted risk**, to read the closed cases too. The count beside the title is the number of cases the list holds under its filters. The toolbar reads it out of every case of the asset, such as "2 of 5".

Each row gives the **Case**, its **State**, **Priority** and **Due** date, the highest priority first, 25 per page. Click a header to sort on it. Type in **Search fix, product or version** to find a case, then click a row to open it. The filter, the search, the sort and the page stay in the address of the page: Back, a reload or a link you share opens the list as you left it. The CSV export holds every case the filters keep, not only the page.

With no case on the asset, or none open while the filter keeps the open states, the section says "No open case on this asset." With another filter or a search and nothing left, it says "No case matches these filters".

The section also lists a case whose issues do not name the asset when one of the case's checks ran or is planned on it, the check that proves the exposure or the one made after the fix. A line under the title of the case says why, with the result first, so that a check the asset passed never reads as an exposure:

| Line | The check |
| --- | --- |
| "Check result: Failed, on" the asset | Proved the weakness on the asset. Other results read **Passed**, **Not exposed**, **Passed on a mitigation** or **Inconclusive**. |
| "Check pending on" the asset | Is planned and has not answered yet. |
| "Check of the whole case failed," the asset "not named" | Failed on the case without naming the asset among those it proved exposed. |

Such a case changes no device count of the case.

### Its findings

The **Findings** section lists the vulnerabilities, misconfigurations, code flaws, secrets and exposures that the scanner, EDR, cloud and code sources report on the asset, the newest sighting first, 25 per page. It opens on the open findings, with the **Finding state** filter on **Open**: remove it, or add **Fixed**, **Ignored** or **Deleted**, to read the others. The count beside the title is the number of findings the list holds under its filters. The toolbar reads it out of every finding of the asset, such as "3 of 6". The filters, the search, the sort and the page stay in the address of the page: Back, a reload or a link you share opens the list as you left it.

| Column | What it reads |
| --- | --- |
| **Finding** | The finding itself, such as a CVE, with the title its source gives under it. |
| **Software** | The software the finding hits, with its installed version. |
| **Finding state** | **Open** while the source still reports it, **Fixed** once the source no longer lists it or names it resolved. **Ignored** or **Deleted** when the source ignored or deleted it: nothing proves it fixed. See [the page of a finding](/xtm-one/use/ctem-finding/). |
| **Kind** | **Vulnerability**, **Misconfiguration**, **Code flaw**, **Secret** or **Exposure**. |
| **Severity**, **Source**, **First seen** and **Last seen** | How severe it is, the source that reports it, and when that source first and last saw it. |

Search in **Search findings**, or filter on **Finding state**, **Kind** and **Severity**. The CSV export holds every finding the filters keep. With no finding on the asset, the section says "No finding on this asset." With findings but none open, the list says "No open finding.", and with another filter or a search and nothing left, "No finding matches these filters".

Click a row to open the page of the finding, a link you can share. Its header gives the finding, its caption and its state; when OpenCRQ or OpenAEV holds the same finding, an icon opens it there. The page groups what the source gives: **Affected software**, with the **Installed version** and **Fixed version**, then **Risk**, with the **CVSS**, **EPSS**, **KEV** and **Fix available**. **Detection** dates it, and **Location** links to the asset and to every case its signals joined, each with its state. A field the source leaves empty is left out. **Back** returns to the asset. A link to a finding XTM One no longer holds opens **Finding not found**.

### Its software and sources

The **Software** section lists what runs on the asset, 25 rows per page: each **Software** with its **Version**, the component it is **Bundled in**, its **Sources** and when it was **Last seen**. **Version** reads **Unknown** when no source knows it. Click a row to open the page of the software.

- A software reads under its readable name. When a source reported it under a raw vendor and product name, hover the name to read "Reported by the source as" that name.
- A name that ends with its version after the word `version`, as Intune reports some Windows apps, reads as the product alone: `Ollama version 0.40.21` reads `Ollama`, and every version of it is one software. When the source gives no version of its own, the one in the name stands in. Hover the name to read the name the source reported.
- The search box finds a software among all the rows of the asset, and the count then reads how many match, such as "3 of 120".
- A software entered by hand has a trash icon, **Remove from this asset**, for administrators. See [Add software by hand](#add-software-by-hand).

For a code repository, the section is **Dependencies**: each **Package** adds its **Package URL**, the identifier the matching of vulnerabilities reads.

The **Sources** section lists the records merged into the asset: each **Source**, the ID of the asset there in **Its id there**, and when that source saw it, **First seen** and **Last seen**. **Columns** hides **First seen** or **Last seen**. A record typed in XTM One reads **Entered by hand**. When XTM One knows the address of a record on its platform, an icon beside its ID, such as **Open in GitHub**, opens it in a new tab. Records of GitHub, GitLab, Snyk code repositories, Microsoft Intune and Microsoft Defender for Endpoint have one, and those of OpenCTI, OpenAEV and OpenCRQ when the platform is connected to XTM One.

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

- Tenable, with its scanner sync, Wiz, CrowdStrike Falcon and Cloudflare, read once a day. An integration whose sync is off in the signal sources of CTEM is not read.
- The latest post-quantum TLS probe of OpenAEV.
- A cryptography bill of materials (CBOM) imported on the asset. See [Import an SBOM](#import-an-sbom).

The cases of a post-quantum migration list the same components. See [Read a post-quantum case](/xtm-one/use/ctem-cases/#read-a-post-quantum-case).

## Update or delete the asset

Administrators see **Update** and, for an asset entered by hand only, **Delete** next to the name.

- **Update** opens the form of the asset. The fields that a source syncs are locked, and their help names the source, such as "Sent by OpenAEV, which keeps it up to date." or "Only OpenAEV can set it, and it sends no value." Its **CTEM owner** is the same picker of teams and people as on the page. **Asset owner** suggests the users and groups of your directory that the inventory holds as you type, and takes any other name, up to 200 characters; it stays editable on a synced asset.
- **Delete** shows when every record of the asset was entered by hand. After you confirm, the asset leaves the inventory and its asset groups, and XTM One confirms with "Asset deleted". A synced asset comes back with its next sync: exclude it from the sync instead.

On a synced asset, the form also takes three fields that every sync keeps, as it does on an asset entered by hand:

- **Criticality**: the level you set stays beside the one the source sends, and the order of the sources decides which one applies. By default, the level of OpenCRQ applies over yours, and yours over those of OpenAEV and OpenCTI. Under the field, the help says where the saved level comes from, as on the page. Without a level, it reads "Not set here: the asset takes" the level of its asset group, or that the source "sends no criticality. The one you set is kept at each sync." When the source keeps its own level, the confirmation says so, such as "1 asset keeps the criticality OpenCRQ sends."
- **Description**: what the asset does and why it matters, up to 1,000 characters. No source sends it, so a sync never changes it. The page shows it as the **Description** fact.
- **Tags**: the tags you add, such as `pci`, stay at each sync, beside those the source sends. An asset group whose membership rule names one of them counts the asset at the scope gate.

When you change the **Criticality**, the **Asset group** or the **Tags** of an asset, the scope gate decides again the signals that wait on the watchlist for it. The confirmation says how many, such as "3 signals on the watchlist will be checked again. Cases open a few at a time."

## Add software by hand

Sources report most of the software of an asset. Add one by hand when no source reports it, so that XTM One matches its vulnerabilities, in every edition. The **Dependencies** of a code repository come from its sync and its SBOMs only.

:::steps
1. In the **Software** section, click **Add software**.
2. In **Software**, search a software entered by hand, or pick **New software** to type one. A software that a source reports isn't in the list: it comes with its source.
3. For a new software, fill **Product**, such as Kibana, and **Vendor**, such as Elastic. XTM One matches vulnerabilities on the vendor, the product and the version.
4. Type the **Version** installed on the asset, such as 8.15.0. Left empty, the version is unknown, and XTM One matches the product alone.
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

The facts read **Network device**, **Very high** "Set by a person", internet-facing and **Production**. **First seen** reads "No source gives this date": a person entered the gateway by hand, and no sync reports it, so it never turns stale. **CTEM owner** reads SOC, "Team, 2 members · Inherited from Paris data center": the case names his team to act. **Asset owner** reads Infrastructure team, accountable for the gateway: Julien warns them of the change window, but the case stays with the SOC. **Cases** reads "No open case on this asset": the upgrade case comes from a vulnerability OpenCTI reads on the gateway's software, which names no host, so it shows on the case's page, where the gateway is a row of the **Assets** table. **Primary assets it supports** names the Guest booking platform twice over, **Linked directly** and **Through the asset group** Paris data center, both **Entered by hand**: the gateway carries the online bookings of every hotel. **Asset groups** lists Paris data center, the group its **Asset group** fact names. In **Software**, Example Networks Example Edge Gateway reads version 11.1, entered by hand. Julien plans the upgrade outside the evening peak of bookings: once it is done, an administrator adds the fixed version by hand and removes 11.1.
:::

## What's next

- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- [Find which assets support a primary asset](/xtm-one/use/ctem-primary-asset/).
- [Find where a software runs](/xtm-one/use/ctem-software/).
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
