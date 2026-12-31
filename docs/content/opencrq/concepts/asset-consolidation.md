---
title: How OpenCRQ merges an asset several sources report
description: How OpenCRQ makes one supporting asset of what Defender, OpenAEV, XTM One and people report, which value wins, when two reports are one asset, and how to merge older duplicates.
doc_type: explanation
products:
  - opencrq
personas: [risk-manager, admin]
owner: docs-opencrq
last_reviewed: 2026-12-16
no_screenshot: "The Sources card of an asset two integrations report needs Microsoft Defender, which the capture stack does not run: the diagram shows how the reports become one asset."
---

When Microsoft Defender and OpenAEV both report the booking database server, OpenCRQ shows one supporting asset, not two, and prices attacks on it once. Each integration keeps its own record of the asset, a value you set by hand outranks them all, and one rule per field picks what the asset shows. This page explains how OpenCRQ recognizes the same asset in two reports, and how to merge the duplicates made before. It also covers which value wins, what **Set by user** and **Resync with connectors** do, and where the name of an asset nobody named comes from. To import the assets, see [Import assets from Microsoft Defender](/opencrq/use/sources/microsoft-defender/) and [Import OpenAEV results](/opencrq/use/sources/openaev/); to correct one, [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/#correct-an-imported-asset).

::diagram{id=opencrq-asset-consolidation}

## One asset, one record per source

Every integration that reports an asset keeps a record of it: the id its tool gives the asset, and what it reports, such as the name, category, exposure, criticality, description, first and last sightings, and the properties of its kind (host name and addresses for a machine, account names for an identity). A sync updates only the records of its own integration. After each sync, OpenCRQ computes the asset's values again from all its records, with the rules of [Which value wins](#which-value-wins). What the screens, the findings and the price read is that result.

On the asset's **Overview**, the **Sources** card lists one row per integration reporting the asset. Its **About this source** hint gives the id the integration knows the asset by, its first and last sightings, and what it reports. A row **Set by hand** stands for the properties a person typed. An asset created by hand that no integration reports, and with no typed property, reads "This asset was created by hand."

A record stays when its integration stops reporting the asset: the asset keeps what that source last said. Two integrations remove records of their own:

- Microsoft Defender removes some records of its accounts, as [its page](/opencrq/use/sources/microsoft-defender/#what-the-connector-imports) says.
- OpenAEV, after a complete inventory, removes its record of an asset that the inventory no longer lists and that OpenAEV no longer finds by its id.
- OpenAEV also removes its record of an asset tagged `github-state:archived` or `github-state:deleted`, such as an archived GitHub repository, whatever its inventory lists. See [Import OpenAEV results](/opencrq/use/sources/openaev/).

When an integration removes its record, an asset another integration still reports takes its values again from the records left. An asset that no integration reports any longer is deleted, unless a person put something into it:

- a pinned value, a typed property, an owner, or a tag a person added or [XTM One pushed](#assets-xtm-one-pushes);
- a link to a primary asset a person made, a link between two supporting assets, or a mapping into a risk scope;
- a finding a person attached or changed, or a relation another integration reports.

A link a [dependency rule](#what-a-dependency-rule-reads-on-a-merged-asset) made does not keep the asset. An asset kept this way keeps the last values its integrations reported.

### Assets XTM One pushes

OpenCRQ's API also takes assets pushed by XTM One, outside any integration of the tenant, up to 200 assets per call. A pushed asset is one more record, keyed by XTM One's own id for the asset, so a second push updates that record instead of adding one. OpenCRQ recognizes the asset with the rules of [How OpenCRQ recognizes one asset in two reports](#how-opencrq-recognizes-one-asset-in-two-reports), from the identifiers XTM One sends: a host XTM One pushes and Microsoft Defender already reports becomes one asset, not two.

XTM One often reads the same assets as the integrations of the tenant, such as the endpoints of OpenAEV. A pushed asset can name up to 32 integration records behind it (`sameAs`), each by its source and the id that integration gives the asset. A new XTM One record lands first on the asset an integration of the tenant reports under one of those ids, before any rule applies. A record XTM One pushed before stays on its asset. When the records it names sit on two assets or more, OpenCRQ then merges them: see [Assets one XTM One push names as the same](#assets-one-xtm-one-push-names-as-the-same).

- In **Sources**, the record shows as a row **XTM One**, with the XTM One mark and no link to open the asset elsewhere.
- On a machine, such as a host, a cloud resource or a network device, XTM One's record carries the operating system and its version. They fill the **Operating system** and **OS version** of the **Machine** card as another source's would. OpenCRQ stores a value of `unknown`, `n/a` or `-`, from any source, as no value. The evidence health of a risk scenario, which OpenCRQ's API answers to XTM One, then no longer counts that machine among those whose OS version no source reports.
- XTM One's record stays until XTM One withdraws it. A withdrawal removes only that record: the asset takes its values again from the records left, and an asset no source reports any longer is deleted on the conditions of [One asset, one record per source](#one-asset-one-record-per-source).
- A push can carry when XTM One's sources first and last saw the asset, as an ISO 8601 date and time with its time zone, such as `2026-01-09T08:15:00Z`. OpenCRQ refuses a call whose date has another form with "Expected an ISO 8601 date and time with its time zone", and writes none of its assets. An integration's sightings only widen, and a sync that reports no date keeps the stored one. A push instead replaces both dates of XTM One's record, and a push without them clears them.
- A date more than 5 minutes ahead of OpenCRQ's clock is dropped, since nobody saw the asset then; a date ahead by less reads as the time of the push. The dates XTM One sends show in the **About this source** hint of its row, and count in the asset's **First seen** and **Last seen**. XTM One 1.261230.0 sends no dates: its row reads **Unknown** for both.
- The person XTM One names as the asset's owner fills the asset's **Person**, as a source reports it, never its **Owner**.
- XTM One's tags and groups are its own, beside those of the integrations and of people.

XTM One pushes findings the same way, each on one asset. A CVE that XTM One, Microsoft Defender and OpenAEV all report on one asset is one finding with three sources. A weakness that no CVE names becomes a misconfiguration finding of the check **Scanner weakness through XTM One (xtm-one-weakness)**, named in the scanner's own words, one per asset and weakness.

In XTM One, an **Assets** sync whose **Direction** is **Push to a platform**, to OpenCRQ, pushes the assets of XTM One's inventory: see [Feed the inventory from your platforms](/xtm-one/use/ctem-inventory/#feed-the-inventory-from-your-platforms). The OpenCRQ card of the **Destinations** tab of **Signals configuration** pushes the findings, each with the asset it sits on: see [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules). The finding push sends only the asset's name, category, identifiers and integration records: it leaves the owner, criticality, exposure, tags and groups to the inventory push. XTM One does not push back an asset whose only source is OpenCRQ. See [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/).

### Assets one XTM One push names as the same

When one asset XTM One pushes names, in its `sameAs`, integration records that sit on two assets or more, OpenCRQ merges those assets into one, for good, once the push is written. A computer re-enrolled in Microsoft Defender is such a case: Defender reports it under a new device ID, OpenCRQ makes a second asset of it, and XTM One knows both records as one machine.

The asset kept is the oldest one an integration reports, else the oldest. The merge moves what [Merge the duplicates already made](#merge-the-duplicates-already-made) says, it cannot be undone, and OpenCRQ scores the findings again afterwards. OpenCRQ keeps the assets apart, and writes the warning `Assets one push names as the same kept apart` to its log, when:

- another asset of the same push names one of them, or was written on one of them;
- one of them holds the record of another asset XTM One pushed;
- their categories belong to different families;
- their hardware UUIDs differ, or their cloud resource IDs differ.

Different Microsoft Defender device IDs do not keep them apart, since a re-enrolled computer gets a new one. A merge that fails is tried again at the next push.

## Which value wins

A value someone pinned by hand wins over every rule (see [Values you set by hand](#values-you-set-by-hand)). Otherwise, each field follows its own rule, and the **What it means and how it is computed** button beside the field names the rule and what each source reports.

| Field | The value shown |
| --- | --- |
| **Name**, **Description**, **URL**, **Person** | The value of the source active most recently that reports one. A source's activity is the later of its last change and its last sighting of the asset, so a source that stopped seeing the asset loses to one still seeing it. On a tie, the higher-ranked source wins |
| **Category** and **Subcategory** | Both from one source, so the pair never disagrees: the highest-ranked source, Microsoft Defender, then OpenAEV, then a record [XTM One pushes](#assets-xtm-one-pushes), then any other; on a tie, the one active most recently. A subcategory that does not belong to the category shown is dropped, even one set by hand |
| **Exposure** | The most severe any source reports: **Internet Facing**, then **Internal**, then **Unknown** |
| **Criticality** | The highest band any source reports, from **Very High** down to **Low**, **Unknown** counting least, and at least the band the device's user gives it. The asset's business context can raise it further: see [The criticality the asset shows](#the-criticality-the-asset-shows) |
| **First seen**, **Last seen** | The earliest first sighting and the latest last sighting of every integration and of the record [XTM One pushes](#assets-xtm-one-pushes). The **Set by hand** row counts for neither |

The **Owner** never comes from a source: only a person, or a push through OpenCRQ's API, sets it. The tenant setting that prices an **Unknown** exposure or criticality applies after these rules: see [What the price reads on an asset](/opencrq/use/attack-surface/assets/#what-the-price-reads-on-an-asset).

### The criticality a device takes from its user

A device takes a floor from the account that uses it. When Microsoft Entra ID or Intune, through the [Microsoft Defender connector](/opencrq/use/sources/microsoft-defender/), name an account as the primary user of a device, a **Very High** account makes the device at least **High**, and a **High** account at least **Medium**. An account of **Medium** or below adds nothing. With several users, the highest floor wins. The account's criticality counts as the account shows it, set by hand or raised by its business context included, and a criticality pinned on the device outranks the floor. OpenCRQ applies it again whenever a sync or an edit changes an account's criticality or a device's primary user. The **What it means and how it is computed** button of the device's **Criticality** then names the account and the band it gives.

### The criticality the asset shows

A supporting asset shows its retained criticality, the highest of three:

- The declared criticality: the one set by hand, else the highest band its sources report.
- The criticality derived from its technical relations: the floor its user gives a device, as [The criticality a device takes from its user](#the-criticality-a-device-takes-from-its-user) explains. A criticality set by hand leaves it out.
- The criticality derived from its business context: the security needs that the primary assets linked directly to the asset pass on to it.

The retained criticality keeps the declared one on a tie, and an **Unknown** that nothing raises stays **Unknown**. The lists, the asset's page, the dependency graphs and the dashboard widgets show the retained criticality, and the finding scores use it.

A primary asset passes each of its security needs through the roles of its link: inherited, one notch lower, or not inherited, as [Links and their roles](/opencrq/concepts/risk-scopes-and-assets/#links-and-their-roles) gives them. A need of **Not applicable** passes nothing, and a supporting asset reached only through another supporting asset derives nothing. The highest need passed, on any criterion, reads as the criticality of the same name: a **High** availability need passed whole gives **High**.

On the asset's page, **Derived** shows beside the **Criticality** when its business context or its user raised it above the declared one. **Edit** changes the declared criticality, never the one derived.

The "i" button beside a criticality, wherever one shows, opens **Criticality**: where the criticality of that asset comes from. The dialog gives a **Level** and a **Source** for each row:

- **Retained**, with the criticality it comes from, and **Declared**, with the person who set it by hand or the sources that report it.
- **Derived from its business context**: one row per security criterion, with the primary assets that pass it and the roles of their links, such as "Guest records (Stores)". Without one, it reads "No direct link to a primary asset with security needs."
- **Derived from its technical relations**: the **Assigned to** row names the account and its criticality, such as "night.audit (High), one level lower". It adds "not counted: the criticality is set by hand" when a person pinned one. Without an account, it reads "No identity is assigned to it."

**Business dependencies** and **Access relations**, at the foot of the dialog, open the asset's tabs of those names.

## Values you set by hand

When you change a field with **Edit**, OpenCRQ pins your value: it keeps it, synchronization after synchronization, whatever the sources report, and the field carries the **Set by user** mark. You can pin the **Name**, **Description**, **Exposure**, **Category**, **Subcategory**, **Criticality**, **URL** and **Person**. Except for the **Subcategory**, the field's **What it means and how it is computed** button says who set it and when. Emptying a text field, such as the **Description**, removes its pin: the sources' value takes over again at their next synchronization.

An asset you create by hand has every value you give it pinned the same way, except an **Exposure** or a **Criticality** left on **Unknown**: when an integration later recognizes the asset, it fills those two.

The properties you type in the cards of the **Overview** (**Network**, **Machine**, **Cloud**, **Identity** or **AI target connection**, depending on the category) are one more record, the **Set by hand** row of **Sources**, ranked above every integration, field by field. A property you type wins and carries **Set by user**; a property you leave empty shows what the integrations report. The integrations' lists, such as **IP addresses** and **MAC addresses**, are joined together, but a list you type replaces them rather than adding to them, so an address you removed does not come back. Typed properties never set the name, category, exposure or criticality. They can give the asset its [shown name](#the-name-of-an-asset-nobody-named), and they are what lets an integration [recognize an asset you created](#an-asset-you-created-by-hand).

**Resync with connectors**, beside **Edit**, hands the asset back to its integrations. It shows only when a value is pinned or a property typed, and an integration still reports the asset. Its confirmation names the fields edited by hand; **Resync** removes every pin and every typed property at once, and the asset takes the values its integrations report. It cannot be undone. Tags, groups, the owner and the links to primary assets stay as they are.

## How OpenCRQ recognizes one asset in two reports

OpenCRQ decides which asset a record belongs to once, when a source reports an asset for the first time. The record then stays on that asset: a later change of name or address does not move it. Two assets already on file merge only when an XTM One push names them as one, as [Assets one XTM One push names as the same](#assets-one-xtm-one-push-names-as-the-same) explains, or when someone merges them through the API. There is no similarity score: what no rule joins stays apart. To merge the assets made apart before, see [Merge the duplicates already made](#merge-the-duplicates-already-made).

The rules apply within one family of categories, read from the category each source reports, never across families: a laptop is never compared to a SaaS application.

| Family | Categories | Joined on, the strongest first |
| --- | --- | --- |
| Machine | **Host**, **Container / Workload**, **Cloud resource**, **Mobile device**, **Network device**, **IoT / OT device** | 1. The Microsoft Defender device ID, which an OpenAEV agent deployed by OpenAEV's Microsoft Defender executor also carries.<br>2. The hardware UUID, then the Microsoft Entra device ID, then the cloud VM ID, then the cloud resource ID.<br>3. A shared MAC address.<br>4. The same fully qualified host name and the same platform, with a shared IP or MAC address.<br>5. The same host name in the same category, fully qualified between two integrations, when no two machines of that name tell each other apart |
| Identity | **Identity** | The Microsoft Entra object ID, or a security identifier (SID), cloud and on-premises counting as one key |
| AI target | **AI target** | The same endpoint URL and the same model, both present |
| Application | **Web application**, **SaaS application**, **Source code** | 1. The same URL in the same category, read without its scheme, query, fragment or trailing slash, its host in lower case.<br>2. The same name in the same category, when the name is an address: a host name such as `kibana.grand-meridian.example`, or a repository such as `acme/platform`. A URL's host also matches such a name, except for **Source code**. A free label such as `Payroll portal` never joins, and two different URLs refuse the name |
| Security platform | **Security platform** | Never joined: a detection tool never becomes a target by sharing a host name |
| Unclassified | **Generic asset** | Never joined |

For the four families that join, the external reference, the identifier your own system gave the asset in OpenAEV, comes after the rules of the table. Only a machine's host name alone comes after it. Every rule but the first refuses a join that an identifier of a stronger rule contradicts, as the list says for each:

- A hardware, directory or cloud identifier never joins two machines whose Microsoft Defender device IDs differ. A MAC address or a host name never joins two machines whose device IDs, or whose identifiers of the same kind, differ.
- A placeholder that firmware writes when nobody set a serial number is no hardware UUID: `To be filled by O.E.M.`, `Default string`, `System Serial Number`, `1234567890`, `N/A`, `None` or `Unknown`, for example, or one character repeated. OpenCRQ drops it when a record arrives, ignores it on the records stored before, and never joins two machines on it.
- A shared MAC address also needs the host names to agree when both sides have one, compared on their first label: `bkdb01` and `bkdb01.grand-meridian.example` agree. A docking station or a recycled network card does not merge two machines.
- An IP address alone never joins two machines.
- A host name alone joins machines reported in the same category, compared without case or a trailing dot. An IP address written as a host name never counts. OpenCRQ judges every machine that carries the name in that category at once: when any two of them cannot be one machine, the name joins none of them, whichever was reported first. A default host name that two different computers keep joins neither.
- Two machines cannot be one when their device IDs or identifiers of the same kind differ, when their MAC addresses share none, or when their platforms differ. Two machines that each hold a record of an integration cannot be one either, unless they share a fully qualified host name: a short name such as `bkdb01` joins only when one side holds nothing but records of XTM One or of a person.
- A machine is joined only by the name it goes by now. When one of its records reports another name seen more recently, an older name joins it to nothing, though it still counts against the others. A short name and its fully qualified form, such as `bkdb01` and `bkdb01.grand-meridian.example`, count as one name there.
- When a sync or a push arrives, the host name only places the records that would otherwise make a new asset: it never merges two assets already on file. Among several assets, OpenCRQ prefers an asset an integration reports.
- Two accounts whose object IDs differ, or whose SIDs of the same kind differ, are never joined. The user principal name (UPN) is never a key: a mailbox handed from a leaver to a joiner keeps its UPN.
- The external reference never joins two assets that a stronger identifier tells apart: the device ID, or a hardware, directory or cloud identifier of the same kind, for machines; the object ID or a SID of the same kind for accounts; the endpoint URL and model, both present, for AI targets; the URL for applications. Different host names or MAC addresses do not stop it: two machines with different host names and one external reference become one asset.

In this version, the identity rules join the accounts Microsoft Defender sees twice, such as an account first met in a sign-in event, known by its SID, and its directory record. They also join an account XTM One pushes with its object ID or SID. OpenAEV reports no object ID or SID for its identities, so an identity it reports is never merged with one Defender reports. AI targets come from OpenAEV and XTM One. For example, OpenAEV names a web application by its host `kibana.grand-meridian.example`, and XTM One pushes it with the URL `https://kibana.grand-meridian.example/`. Both report **Web application**, so the application rules make one asset.

### An asset you created by hand

An integration recognizes an asset you created only through the properties you typed. You cannot type a device ID, a hardware or cloud identifier, an object ID or a SID: those come from the tools that assign them.

- A machine joins through its **MAC addresses**, or through its **Hostname** with a domain, its **Platform** and a shared address.
- A machine also joins through its **Hostname** alone, short or fully qualified, when the integration reports the same category and no other integration reports your asset yet. **MAC addresses** or a **Platform** you typed that disagree with the report keep the two apart, and so do any two machines of that name that cannot be one, as the host name rule of [How OpenCRQ recognizes one asset in two reports](#how-opencrq-recognizes-one-asset-in-two-reports) says.
- An AI target joins through its **Endpoint URL** and its **Model**.
- An identity, an application and an asset with no typed property are never recognized: the integration's report becomes an asset of its own. No card of the **Overview** takes the URL or the properties of an application.

A **Hostname** you typed that differs from the one the integration reports blocks the MAC address rule, and the integration's report becomes another asset. When the join happens, the integration's record lands on your asset, your pinned values stay, and the integration fills the rest.

### Merge the duplicates already made

OpenCRQ applies its recognition rules when a record arrives, so the assets made apart before stay apart. Such duplicates come, for example, from applications and machines that the rules of this version join for the first time. The `supportingAssets.dedupeAssets` call of the [OpenCRQ API](/reference/opencrq/api/) runs the rules again over every record of the tenant. No screen offers it, and it needs **Manage Security** in the tenant.

The call finds two kinds of groups, each kept by its oldest asset an integration reports, else by its oldest asset:

- A group an identifier proves: each duplicate joins it by a rule of the table of [How OpenCRQ recognizes one asset in two reports](#how-opencrq-recognizes-one-asset-in-two-reports) other than the host name alone.
- A group a host name alone holds together, marked `nameOnly`. Two machines that share a name can still be two computers, so a person decides: such a group merges only when you select it.

Two inputs decide what the call does:

- `dryRun`: `true` answers the plan and changes nothing; `false` merges.
- `survivorIds`, optional: the ids of the assets kept of the groups to merge. Without it, the call merges every group an identifier proves and no group held by a host name alone. With it, the call merges exactly the groups whose asset kept it lists, held by a name alone or not, and no other: list the groups an identifier proves too when you want them merged. An asset can keep one group of each kind, and listing it selects both.

The answer gives the assets read (`assetsRead`), every group found, merged or not (`groups`), and the duplicates this call merges, or would merge without the dry run (`assetsMerged`). For each group, `report` gives the asset kept, its duplicates, `nameOnly`, and `selected`, whether this call merges the group. Each duplicate names, in `joinedBy`, what joined it: `defenderId`, `hardwareUuid`, `directoryDeviceId`, `cloudVmId`, `cloudResourceId`, `macAddress`, `hostnameAndAddress`, `aiEndpoint`, `applicationAddress`, `directoryAccount`, `externalReference`, or `hostname` for a name alone.

The merge moves the duplicates' records, findings, tags and groups to the asset kept. Their links to primary assets and to other supporting assets, relations, risk scope mappings and supplier endpoints move too. A pinned value moves too, unless the asset kept pinned the same field. The asset kept takes a duplicate's owner when it has none, or when its own came from a push and the duplicate's was set by a person. A finding both assets carried becomes one finding with both sources, and it closes only once none of them reports it. OpenCRQ then deletes the duplicates, scores their findings again on the asset kept, and records the change in the estate's history. The merge cannot be undone. A second run with the same input merges nothing more; the groups a run leaves unmerged show again in the report of the next one.

:::xtm-one[Merge the duplicates with XTM One]
XTM One's tool `dedupe_opencrq_supporting_assets` runs the same merge, for its AI agents, which need an XTM One license :ee[], and for the AI clients of its MCP server, in both editions. It acts in OpenCRQ as the person who asks, who needs **Manage Security**. Its dry run answers the number of groups per category and the 15 largest groups, each with the asset kept and up to 5 duplicates. The tool tells the AI agent to run the dry run first, and to merge only once you confirm, since the merge cannot be undone. The tool never sends `survivorIds`, so it never merges a group held by a host name alone. It still counts and lists such groups among the others without telling them apart: its "Merged … into … survivor(s)" can name more groups than it merged. To merge them, call `supportingAssets.dedupeAssets` with `survivorIds`. See [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/).
:::

## The name of an asset nobody named

When no source reports a name and nobody typed one, OpenCRQ builds a name from the asset's properties, typed ones first. It shows in grey italics, and its hint says the name was deduced from the asset's properties. The lists sort and search on it, it is never pinned, and it follows the properties when they change.

- A machine shows its host name. Without one, its vendor and model, then one address: the seen IP, else the lowest IPv4 address, else an IPv6 address, else a MAC address, such as `Cisco C9300-48P · 10.20.0.1`. The vendor is left out when the model starts with it.
- An identity shows its UPN, else `domain\account` or the account name alone, else its object ID, else its SID.
- An AI target shows its model, else its endpoint URL.
- A **Generic asset** that an integration could not classify is named from the first properties it carries, those of a machine, an identity, then an AI target.

An asset with none of these reads **Unnamed asset**, in grey.

## What a dependency rule reads on a merged asset

A dependency rule of :menu[Settings > Engine > Dependency Rules] links the supporting assets that match its conditions to a primary asset. It reads the merged asset, never the records of one source alone:

- **Category** and **Subcategory** match the values the asset shows, a pinned value included.
- **Name or hostname** matches the name the asset shows, a [deduced name](#the-name-of-an-asset-nobody-named) included, or any host name a record reports, a typed one included. Case does not count.
- A wildcard pattern must match the whole name; a regular expression can match any part of it.
- **Tag** matches a tag the asset carries, whichever source put it there.
- **Reported by** matches any integration that reports the asset. Neither the **Set by hand** record nor a record XTM One pushes is an integration.

When a sync or an edit changes what a rule reads, OpenCRQ links or unlinks the asset in the background. A pinned name or category can move an asset into a rule or out of it, and so can **Resync with connectors**. See [Links a dependency rule makes](/opencrq/concepts/risk-scopes-and-assets/#links-a-dependency-rule-makes).

## Tags and groups

A tag is one tag of the tenant, whichever source reports it. When an integration such as OpenAEV reports a tag whose name already exists, it joins that tag: a `booking-platform` tag a person made and the `booking-platform` tag of OpenAEV are one. Each source keeps its own tags on an asset: a person's edit replaces only the person's tags, a sync only its integration's, an XTM One push only XTM One's, and the asset shows each tag once. OpenCRQ records who put each tag on the asset, a person, XTM One or an integration, and the **Your tags** field of the asset's form offers only the tags a person set: "Tags reported by a connector or pushed by XTM One aren't shown here: they follow their own sync and can't be edited by hand."

When an integration renames a tag in its own tool, OpenCRQ follows:

- The integration is the tag's only source: the tag is renamed.
- Other sources still report the old name: a new tag is made for the integration, and the old one stays for the others.
- The new name is already another tag: the integration moves to it, and the old tag is deleted if no other source reports it.

A tag a person renamed or merged in :menu[Settings > Taxonomies > Tags] stays as the person left it: an integration's rename never undoes it. A tag takes its colour from the source that began reporting it last, among those that give one. See [Manage the tags of your assets](/opencrq/configure/risk-taxonomies/#manage-the-tags-of-your-assets).

Groups follow the same principle: each source keeps its own memberships, and a sync replaces only those of its integration, an XTM One push only XTM One's. See [Find the assets of a group](/opencrq/use/attack-surface/assets/#find-the-assets-of-a-group).

:::example[The booking database server of Grand Meridian Hotels]
In January 2026, Grand Meridian's risk manager creates the Booking database server by hand: **Category** **Host**, **Subcategory** **Server**, **Criticality** **Very High**, and **Exposure** left on **Unknown**. She also types the **Hostname** `bkdb01.grand-meridian.example`, the **MAC addresses** `00:15:5D:4A:21:07` and the tag `booking-platform`. Every value but the exposure is pinned.

The administrator then connects Microsoft Defender. Its first run reports the device `bkdb01.grand-meridian.example`, with the same MAC address, **Internal**, and **High** from the asset value set in Defender. The MAC address is shared and the host names agree, so Defender's record joins her asset. Next, OpenAEV reports its endpoint `BKDB01`, **Internal** and **Medium**, with the description "PostgreSQL primary of the booking platform" and the tag `booking-platform`. Its agent was deployed by OpenAEV's Microsoft Defender executor and carries Defender's device ID: it joins the same asset.

The asset reads:

- **Name** Booking database server, **Category** **Host**, **Subcategory** **Server** and **Criticality** **Very High**, each with **Set by user**.
- **Exposure** **Internal**, the most severe the two sources report, since nobody pinned it.
- **Description** from OpenAEV, the only source that reports one.
- The `booking-platform` tag once, shared by the person's tag and OpenAEV's.
- In **Sources**, three rows: Microsoft Defender, OpenAEV and **Set by hand**.

**Resync with connectors** would remove the pins and the typed properties: the name would become one of the names the integrations report, and the **Criticality** **High**, the highest of Defender's **High** and OpenAEV's **Medium**.
:::

## What's next

- [How OpenCRQ's objects connect, from a risk scope to its price](/opencrq/concepts/data-model/): where a supporting asset sits among the other objects.
- [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/), to correct an imported asset or hand it back.
- [Import assets from Microsoft Defender](/opencrq/use/sources/microsoft-defender/) and [Import OpenAEV results](/opencrq/use/sources/openaev/).
- [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/), what the price reads on these assets.
- [Manage the tags of your assets](/opencrq/configure/risk-taxonomies/#manage-the-tags-of-your-assets).
