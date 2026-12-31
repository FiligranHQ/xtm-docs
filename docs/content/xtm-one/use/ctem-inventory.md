---
title: Keep the inventory of what your organization runs
description: Read and fill the XTM One inventory of your assets, asset groups and software, by hand or from your platforms, and the business and exposure inputs the CTEM loop applies.
doc_type: how-to
products: [xtm-one]
personas: [admin, soc-manager]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

The inventory lists what your organization runs: one asset per real thing, even when several of your platforms know it. XTM One merges the records of several sources into one asset when they share an identifier, such as a serial number or a hostname, and you merge the others by hand. The CTEM loop reads the inventory: the [scope gate](/xtm-one/use/ctem-cases/#how-cases-are-built) weighs each signal by the criticality of the assets it touches, and the cases name the assets that run the affected software. Agents query the inventory to tie what they find to your assets.

::screenshot{id=xtm-one-ctem-inventory-assets alt="The Inventory page of Hélène Marchetti on its Assets tab, with Configuration and Add an asset at the top right and the Asset groups, Software and Business tabs. The table lists four assets entered by hand with their category, criticality, exposure to the internet and CTEM owner: Guest Wi-Fi controller and Madrid VPN gateway without one, Paris data center edge gateway and Property management database owned by SOC, inherited from Paris data center."}

## Before you start

- Reading the inventory needs a role with a CTEM capability, **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**, or the admin role. Every new account joins `CTEM Viewers`, whose role gives the two view capabilities. The **CTEM** menu shows the inventory in XTM One mode; without a CTEM capability, its address `/ctem/inventory` sends you to the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Every reader opens the **Configuration** page of the inventory, read only. Only administrators add, update, delete and merge entries, set their CTEM owners, and change the syncs and cards.
- To feed the inventory from OpenCTI, OpenAEV or OpenCRQ, [connect the platform](/xtm-one/build/integrations/) with your own account. A sync of these platforms reads them as the user it runs as, yourself by default. That user needs no admin role. A sync of another platform reads it as the administrator who sets it up.
- The inventory works in every edition. Imports and syncs call no model: they work with AI switched off. Only the agents that query the inventory need the Enterprise Edition.

## Read the inventory

Open :menu[CTEM > Inventory]. Its tabs each have their own address, so you can bookmark them:

| Tab | Address | What it lists |
| --- | --- | --- |
| **Assets** | `/ctem/inventory` | The hosts, devices, cloud resources, applications and other things you run |
| **Asset groups** | `/ctem/inventory/asset-groups` | The groups of assets, such as a data center or a business unit |
| **Software** | `/ctem/inventory/software` | Every software the assets run, with its versions |
| **Business** | `/ctem/inventory/business` | The primary assets, business services, shipped products and tracked organizations |

The former address `/ctem/inventory/tech-stack` opens **Software**, and `/ctem/inventory/exposure` opens the exposure policy, now in the configuration of the cases. The **Assets** and **Software** lists are searched and paged on the server, the **Asset groups** list in the page. You can export each one as CSV.

### Assets

Each row gives the **Asset**, its **Category**, **Criticality**, whether it is **Internet facing**, its **CTEM owner**, **OS** and **Software**, and the **Sources** that know it. The **Asset owner**, **Device user**, **First seen** and **Last seen** columns are hidden by default: show them from the columns menu. **First seen** and **Last seen** give the dates the sources of the asset first and last saw it, or "-" when no source gives one. A first click sorts them newest first. The rows are sorted by name, 50 per page. Type in **Search assets by name** to find one.

**Stale asset**, beside the name of an asset, means that no source has seen it for longer than the stale limit, 30 days by default: see [Mark and remove the assets no source sees any more](#mark-and-remove-the-assets-no-source-sees-any-more).

The filters narrow the rows by **Category**, **Criticality**, **Internet facing**, **Last seen**, **Source**, **Asset group**, **Asset owner** and **Device user**, each value with its count. **Last seen** keeps the stale assets with its value **Stale asset**. The two last filters list the names as their sources wrote them. On a screen at least 1536 pixels wide, they sit beside the table. Otherwise, click **Filters**. The values of one filter add up, and the filters combine.

Click a row to open the page of the asset. With no asset yet, the tab says "No asset yet. Add a source to the inventory to fill it."

The **CTEM owner** of an asset is an account or a team of XTM One, the one its CTEM cases name to act. Under the name, the column reads where it comes from: **Set on the asset**, **Inherited from** its asset group, or **Default case owner**. An asset without a CTEM owner of its own takes the one of its smallest owned group, else the default case owner. See [Its CTEM owner](/xtm-one/use/ctem-asset/#its-ctem-owner).

The **Asset owner** is the person or group accountable for the asset, and the **Device user** the person who uses a device, as Intune or Defender reports it. Both are information only: they never route a case. See [Its asset owner and device user](/xtm-one/use/ctem-asset/#its-asset-owner-and-device-user).

### Asset groups

Each row gives the **Asset group**, its **Environment**, **Exposure** and **CTEM owner**, its **Assets**, its **Software** and its **Source**. When the source of a group names members that are not in the inventory yet, **Assets** adds their number, such as "+3 not in the inventory". Filter the rows by **Source**, **Environment** and **Exposure**.

Click a row to open the page of the group. Its name is the title, and the "i" beside it gives its description, **About this asset group**. **Back to Inventory** returns to the list. The page gives the **Source** of the group, its **Environment**, **Exposure**, **CTEM owner** and **Software**. A synced group also gives the time of its **Members last synced**. Under the owner, "Its assets inherit it unless set on the asset" recalls that its members take it. Administrators set it with **Change**, in the same picker of teams and people as on the page of an asset.

The **Assets** section lists the members, 25 per page, with their **Asset**, **Category**, **Criticality**, **Internet facing** and **Sources**. Type in **Search assets by name** to find one. A note counts the members that its source names but the inventory does not hold yet.

**Cases** and **Findings** gather those of every asset of the group, each case once, as on [the page of an asset](/xtm-one/use/ctem-asset/#its-findings). Both open on what is left to do, through a filter you see and can remove. **Cases** lists the cases from **New** to **Validating**: its **State** filter also offers **Mitigated, watching**, **Resolved** and **Accepted risk**. It also lists a case that names no asset of the group in its issues, when one of its checks ran on one of them. A line under its title then gives that check: "Check pending on" the asset, "Check result:" with its result and the asset, such as **Passed** or **Not exposed**, or "Check of the whole case failed", the asset "not named". A passed check thus never reads as an exposure. Type in **Search fix, product or version** to find one. **Findings** lists the findings whose **Finding state** is **Open**: the filter of the same name also offers **Ignored**, **Deleted** and **Fixed**, in that order. A finding that its source ignored or deleted is not proven fixed. Each finding names its **Asset**, and a click on its row opens the page of the finding.

The heading of each section counts the rows its table lists, and its CSV export follows its filters. The address keeps the filters you change: going back, a reload or a shared link opens the table as you left it. With none at all, the sections say "No open case on the assets of this group." and "No finding on the assets of this group." With only closed cases or no open finding, the tables say "No open case on the assets of this group." or "No open finding.": change the filter to read the others.

An asset is a member of a group when it names the group, or when the source of a synced group names it as a member. The membership rule of a group also counts a matching asset in the group at the scope gate, but the page of the group does not list it. At the scope gate, an asset with no criticality of its own takes the highest criticality of the groups it names or whose membership rule it matches. A member that only the source of a synced group names does not take it.

::screenshot{id=xtm-one-ctem-inventory-asset-group alt="The page of the asset group Paris data center: Back to Inventory, its name with Update and Delete, its facts (entered by hand, Production, its exposure and the CTEM owner SOC, a team of 2 members its assets inherit), then its Assets section with two assets, Paris data center edge gateway and Property management database."}

If a link opens **Asset group not found**, its source removed the group, or someone deleted it.

### Software

Each row gives the **Software**, its **Type**, the **Assets** that run it, its **Versions**, its **CPE** and its **Sources**. The type is **Application**, **Operating system**, **Library**, **Firmware**, **Container image** or **SaaS application**. **Versions** includes the installs whose version is unknown.

The **CPE** column gives the Common Platform Enumeration (CPE) name of the software, or how far it is resolved: **Set by hand**, **Reported by a source**, **High confidence**, **Medium confidence**, **Low confidence** or **Not resolved**. OpenCTI matches a software to its vulnerabilities by this CPE name, or by its product and vendor.

One product is one software when its sources spell the vendor with or without its company form, such as `Google LLC` and `Google, LLC`. A source that names no vendor joins the software of the one vendor known for that product. Intune reports a Microsoft Store app by its package identity and the certificate that signs it. The inventory reads a readable name and vendor from them: `Microsoft.MicrosoftEdge.Stable` reads Microsoft Edge. A Store app and the classic install of the same product thus make one software.

A source can also put the version in the name of the software, as Intune does for some Windows apps. The inventory reads `Ollama version 0.40.21` as the software `Ollama`, and takes `0.40.21` as the version of the install when the source reports none. Every version of the product is thus one software. An inventory built by an earlier release is rebuilt once in the background to fold these names.

Type in **Search software by name or vendor** to find one. Filter the rows by **Type**, by **Origin**, **Synced** or **Entered by hand**, by **Source** and by **CPE state**. Administrators add a software that no source reports with **Add a software**, at the top right of the tab. They select rows and click **Delete** to remove software entered by hand: the synced software is skipped. With no software yet, the tab says "No software yet. It fills from the software your sources report and the software you add."

### Business and exposure policy

The **Business** tab holds **Primary assets and business services**, **Shipped products** and the [tracked organizations](/xtm-one/administer/tracked-organizations/).

A primary asset you rename there stays the same primary asset. Once you save, its links follow the new name, whether entered by hand, by a rule or from OpenCRQ. Until then, its row keeps its number of linked assets. See [Where the links come from](/xtm-one/use/ctem-primary-asset/#where-the-links-come-from).

The rules of the CTEM loop sit on the **Exposure policy** tab of the cases configuration: open :menu[CTEM > Cases], then click **Configuration**. Everyone who reads the cases reads its cards, and administrators change each one with its own **Edit**. See [Read the cases configuration](/xtm-one/use/ctem-cases/#read-the-cases-configuration). Its cards:

- **Owned domains and outside lens**: the **Owned domains** of your organization, also the scope of the leaked credentials at the scope gate, and its **Owned address ranges**, as IP addresses or CIDR ranges. The **Outside lens** watches them with an attack surface provider. Its **Pass cadence (hours)** is 24 by default. The age at which an asset is stale is no longer set here: see [Mark and remove the assets no source sees any more](#mark-and-remove-the-assets-no-source-sees-any-more).
- **Prioritization policy**: the thresholds, the **Minimum asset criticality**, the **Minimum primary asset criticality** and **How the two combine**, the **Threat relevance minimum**, the **Vulnerability severity minimum**, how to weigh **Development dependencies** and whether to **Hold signals with no score**. The asset's level is the one typed or sent on the asset, else the one its asset groups give. See [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy). The accepted risks are no longer part of it: they have their own page, **Accepted risks**, beside **Configuration** on :menu[CTEM > Cases]. See [Accept a risk until a date](/xtm-one/administer/organization-profile/#accept-a-risk-until-a-date).
- **Intelligence policy**: the priority intelligence requirements (PIRs) of every OpenCTI integration your company manages, refreshed every hour. An OpenCTI connected with a personal account gives none. PIRs need an OpenCTI in Enterprise Edition: for one in Community Edition, the card says "PIRs need OpenCTI Enterprise Edition", with **Contact sales** for administrators, and its PIRs appear within an hour once it is upgraded. Each PIR has a **Minimum score**, from 0 to 100, and an **Enabled in signals** switch. Click a PIR to read its **Question**, **Owner**, **Review cadence** and **Primary assets served**. Administrators click **Refresh now** to read the PIRs at once.
- **Evidence health**: the OpenCRQ pass that finds decayed evidence and blind spots. **Evidence health pass** records them as signals. It is on by default when one OpenCRQ is connected. **Run as** gives the user the pass reads OpenCRQ as: by default, the owner of the integration. Administrators pick another one in **Act in OpenCRQ as**. **Re-test delay (days)** is 30 by default, and **Pass cadence (hours)** 24.

When the outside lens or the evidence health pass feeds several signal types, saving it off asks first, such as "Turn off the outside lens?". The message lists the signal types that stop receiving its signals: click **Turn off** to confirm.

## Add or change assets and groups

To add an asset by hand:

:::steps
1. On the **Assets** tab, click **Add an asset**.
2. Enter the **Name**. Use the name OpenCTI, OpenAEV and OpenCRQ know, so the agents match their data to this asset.
3. Choose the **Category**: **Host**, **Container workload**, **Cloud resource**, **Web application**, **Network device**, **Mobile device**, **IoT or OT device**, **Identity**, **SaaS application**, **AI system**, **Security platform**, **Source code** or **Other asset (to classify)**. An asset of the last category matches no finding by its type.
4. Optionally, enter the **Description**: what the asset does and why it matters, 1,000 characters at most. The page of the asset shows it, and no sync changes it.
5. Choose the **Criticality**, from **Low** to **Very high**, or **Criticality unknown**.
6. Choose the **Exposure**: **Internet-facing**, **Not internet-facing** or **Exposure unknown**. Choose the **Environment**, such as **Production** or **Staging**.
7. Pick the **CTEM owner**, a team or a person of XTM One, in **Search a team or a person**. CTEM cases name the CTEM owner as the one to act. Left empty, the asset takes the CTEM owner of its group, else the default case owner: see [Who owns a case](/xtm-one/use/ctem-cases/#who-owns-a-case).
8. Optionally, enter the **Asset owner**, the person or group accountable for the asset. Pick a user or a group of your directory, or type any name, 200 characters at most. The asset page shows it and the CTEM agents read it, but it never assigns a case.
9. Pick the **Asset group**. Optionally, add **Tags**, words that gather assets, such as `pci`: an asset group whose membership rule names one of them counts the asset. Then click **Add**.
:::

To add a group, click **Add an asset group** on the **Asset groups** tab. Its **Name** must be unique. Give its **Description** and its **Criticality**: at the scope gate, an asset with no criticality of its own takes it when it names the group or matches its rule. Then give its **Exposure**, **Environment** and **CTEM owner**. In **Membership rule**, an asset that carries one of the **Tags**, is of one of the **Categories** or holds the **Name contains** text, case ignored, counts in the group at the scope gate; the page of the group does not list it. Without a rule, the group holds the assets that name it and, for a synced group, the members its source names.

The menu of a row offers **Update** and **Delete**. To change several assets at once, select them and click **Update**: in "Update the selected assets", the fields left on **Keep as is** do not change, and **Remove the CTEM owner set on the rows** clears their own CTEM owner. As the dialog recalls, a synced row keeps the exposure its source sends. An **Asset owner** left empty keeps the asset owner of each row. One update writes 1,000 source records at most, a merged asset counting each of its records. A record that refuses the change is named with its reason, and the others are written. On the page of a group, **Update** changes it and **Delete** removes a group entered by hand: its assets stay in the inventory.

On a synced asset, you still set its **Description**, **Criticality**, **Environment**, **CTEM owner**, **Asset owner**, **Asset group** and **Tags**. On a synced group, you set its **Description**, **Environment** and **CTEM owner**. Each sync keeps what you set, and the tags you add stay beside those the source sends. The source owns the other fields, which are locked: "Sent by" the source, "which keeps it up to date.", or "Only" the source "can set it, and it sends no value." A synced row cannot be deleted: exclude it from its sync instead. **Delete** asks "Delete these entries?" first.

On a synced asset, **Criticality** says where the level comes from, such as "Set by a person", or "Sent by" the source with the level a person set that "does not apply". When the [Source of each field](#choose-how-records-merge) puts the source first, its level applies. Choose **Criticality unknown** to give the asset the level of its source back. With no level of its own, the field says "Not set here: the asset takes" the level of its asset group. "Changes saved" then names the assets whose source level stays, such as "2 assets keep the criticality OpenCRQ sends." A change of the criticality, the group or the tags also checks again the signals held on the watchlist for these assets, such as "12 signals on the watchlist will be checked again. Cases open a few at a time."

If the form answers "Another entry entered by hand already has this name.", choose another name.

### Merge assets

When two rows are the same thing, select them, two at least, and click **Merge into one asset**. Confirm with **Merge** in "Merge these assets?". One merge takes 50 source records at most. The merge is audited and lasts across the syncs: XTM One confirms with "Assets merged into one".

## Feed the inventory from your platforms

Click **Configuration**, at the top right of :menu[CTEM > Inventory], to open the **Configuration** page, at `/ctem/inventory/configuration`. The former address `/ctem/inventory/sources` opens it too. Every reader follows it, and only administrators change it. Its **Sources and syncs** table gives each **Source**, the **Sections fed**, its **Direction**, **Schedule**, **Last run**, **Next run** and **State**. A source is a sync of a platform, an agent or a partner writing through the API, the API, or a CSV import. The rows entered by hand are no source: the filters of each inventory tab show them. A CSV file gives the asset owner in its `asset_owner` column and the device user in `device_user`; the former `owner` column still reads as the asset owner. **Run all syncs** runs every enabled sync that is not paused, one after the other.

For a sync of OpenCTI, OpenAEV or OpenCRQ, **Runs as** names the user it reads the platform as, or shows **Not set**. If that user is deactivated or loses the connection, the sync stops until you choose another one.

Some runs change what the scope gate reads: the links of the primary assets from OpenCRQ, or the software that Intune, Defender, Tanium, GitHub or GitLab reports. After such a run, the scope gate decides again the signals it held on the watchlist for their scope. If this step fails, or leaves held signals for later, the rows still land and the state of the sync does not change: those signals stay held.

One run confirms at most 50 held signals, which then open or join cases. The others stay held, and the next run of the sync goes on from them. A platform engineer changes the number with `CTEM_RECHECK_HELD_OPEN_CAP`, where 0 or less removes the limit: see the [configuration reference](/reference/xtm-one/configuration/).

XTM One saves the rows of a run before it decides the signals again, so a worker that stops never loses them. Deciding the signals takes at most 4 minutes per run: what is left waits for the next run.

A run of an **Assets** sync that adds an asset also decides again the [signals](/xtm-one/use/ctem-signals/#how-signals-are-recorded) of the same source left **Unmatched** with "Not in your inventory". A run that only updates assets decides none of them again. An OpenAEV signal about an asset that OpenAEV has just created thus meets that asset once the next OpenAEV sync brings it in. A run that writes the software of devices also decides again the signals of any source whose subject was not resolved, when they name one of the products it wrote. If this step fails, the rows still land, and the next run of the sync takes those signals again.

When a scheduled run fails on a timeout, a busy platform or a dropped connection, the sync tries again after 5, 15, then 30 minutes. It never waits past its next scheduled run. A scheduled sync with no finished run for too long runs again: after 3 hours for an hourly sync, 26 hours for a daily one and 8 days for a weekly one. XTM One retries it at most every 30 minutes, and also when a worker starts.

The menu of a sync offers **Run now**, **Edit**, **Disable** or **Enable**, **View history** and **Delete**. In **Edit**, the field such as **Act in OpenCTI as** changes the user a sync runs as, from its next run. New filters are saved as they are, with **Save**: the next run applies them. Deleting a sync asks "Delete the sync of" the source first. For a scheduled import, **Keep the rows as they are**, then **Delete the sync**, stops it: it stays listed as **Once** with its rows. **Purge the rows it wrote** removes the sync and its rows. A sync that runs once is deleted with its rows. The rows a person wrote or another source also feeds stay. A deleted sync leaves the **Sources and syncs** table at once, its last import with it, unless that import is still running.

**Last run** counts what the last run did, such as "2 hours ago: 3 added, 12 updated, 0 removed". **View history** gives the same counts for each run and save of the sync, newest first. From 1,000, a count reads short, such as 1.2K. Hover the **Last run** cell, or the **Exact numbers** tip of the history, to read the exact figures.

An **Assets** sync that does not remove the rows its platform no longer returns keeps them. Each complete read then marks the records the sync wrote and no longer reads, with the date of the first read that missed them. **Last run** counts the records the run newly marked, first, such as "2 hours ago: 3 no longer returned, 0 added, 12 updated, 0 removed". The history counts them last. A sudden number can mean a changed filter or a lost permission in the platform. The mark is no edit: the version, author and change log of the record stay as they were. A later read that returns the record clears the mark. A read cut short or failed marks nothing. Only the records that this sync wrote last are marked: never those of another sync or of a person. The cases read this mark to judge the devices last read below the fix: see [Read the state of each asset](/xtm-one/use/ctem-cases/#read-the-state-of-each-asset).

Once a day, a record unseen for longer than the stale limit, 30 days by default, raises a **Stale or orphaned asset** signal, only when its sync looked for it since. The limit is **Stale after** on the **Stale and removed assets** card: see [Mark and remove the assets no source sees any more](#mark-and-remove-the-assets-no-source-sees-any-more). That sync repeats, is enabled, and its last run did not fail. Its last good run is recent, within 3 hours for an hourly sync, 26 hours for a daily one and 8 days for a weekly one, and started after the record was last seen. A sync that failed, is off, is late or runs once says nothing of the asset: its records raise no signal. A finding or a signal that the same source gave on the asset within the threshold counts as a sighting. The pass also takes back the stale asset signals raised while no sync looked, or whose asset its source saw since: those without a case are discarded, and a case made only of them closes. After you raise the limit, the next daily pass also takes back the signals that are no longer stale, the same way. The records of one computer make one case, whatever name each source gives it: once that case is resolved, the same silence opens none again. In **Sources and syncs**, the **Next run** of an **Assets** import that runs once reads "Repeat it to detect missing assets".

To import one section from a platform:

:::steps
1. Click **Add a sync**. "Import from a platform" opens: it saves nothing before **Import**, and keeps the rows typed by hand.
2. In **What to import**, choose the section: **Assets**, **Asset groups**, **Software** or **Primary assets**. When the platform takes pushes, the **Direction** can also be **Push to a platform**.
3. In **Source**, pick the platform. Type in **Search platforms by name or category**, such as `edr` or `cmdb`, or show only the **Connected** or **Not connected** ones. The platforms you cannot read sit under "Not connected (3)", each with its reason and **Connect** or **Authorize again**.
4. Narrow the rows with the **Filters** of the platform. A filter whose values the platform does not list, such as AWS regions or Kubernetes namespaces, takes one value at a time: press Enter after each one. For the assets of OpenCTI, **Type when OpenCTI gives none** sets the category of the rows without one. For Intune and Defender, **Device user** keeps the person who uses each device as its device user.
5. Check the **Mapping**: each field of the inventory, and the field of the platform that fills it.
6. On the **Import** step, XTM One reads the whole platform, page by page, whatever its size. The rows no longer in the platform stay, unless you turn on "Remove the rows OpenCTI no longer returns". It removes only the rows a previous import from that platform wrote.
7. To sync the section on a schedule, set its **Schedule**. A sync of OpenCTI, OpenAEV or OpenCRQ also asks who it acts as, such as **Act in OpenCTI as**: you by default. XTM One then uses the connection, markings and rights of that user in the platform. Only a user with the platform connected can be picked.
8. Click **Import**, or **Import and keep in sync**. The dialog closes at once and XTM One confirms with "Import started".
:::

The import runs in the background: the row of the platform in **Sources and syncs** shows its progress, and XTM One notifies you when it ends. One import of a platform runs at a time: a second one says "An import from" the platform "is already running". A failed import offers **Retry the import** on its row.

The catalog of step 3 groups the platforms by kind:

| Kind | Platforms |
| --- | --- |
| **Filigran platforms** | OpenCTI, OpenAEV, OpenCRQ |
| **Endpoint, EDR and MDM** | Intune, Defender, Tanium, CrowdStrike, SentinelOne |
| **Cloud and CNAPP** | Wiz, AWS, Microsoft Azure, Google Cloud, Kubernetes, Prisma Cloud |
| **Vulnerability scanners** | Tenable, Qualys, Rapid7 InsightVM |
| **Identity** | Microsoft Entra ID, Okta |
| **CMDB and IT asset management** | ServiceNow, runZero |
| **Code** | GitHub, GitLab, Snyk |

Each section lists only the platforms that fill it. Every platform fills **Assets**. OpenAEV, ServiceNow, runZero and most endpoint, cloud and scanner platforms also fill **Asset groups**, such as the Wiz projects or the Kubernetes namespaces. **Software** comes from OpenAEV, **Primary assets** from OpenCRQ. Under the catalog, a line names what the picked platform fills and its last sync. Once you have read the notice of the dialog, **Fold this notice** keeps it folded on this browser.

The import keeps every entry typed by hand. A row of **Asset groups**, **Software** or **Primary assets** is skipped when another entry has its name, typed by hand or from any source: that entry stays as it is. An **Assets** row is skipped only when another row of the same source has its name. A synced asset named like one typed by hand is added beside it, and the two merge into one asset when they share an identifier.

To push a section, choose **Push to a platform** in step 2. The steps become **What to push**, **Target platform**, **Filters** and **Schedule**, and **Save the sync** saves it. Each run writes the selected rows, whatever their number. Later runs update and remove only what the sync created. An **Assets** sync pushes to OpenCTI or OpenCRQ, and only its AI systems to OpenAEV. OpenCRQ receives them as supporting assets and matches the ones it already knows instead of adding them twice. It receives the asset owner of each one as its owner, never the device user. An OpenCRQ that takes them also receives the **Operating system** and **OS version** of each asset, as the **Source of each field** order picks them. It can also receive when the sources of the asset other than OpenCRQ first and last saw it: the earliest first seen date and the latest last seen date. A date no source gives is not sent. The documented OpenCRQ version takes the operating system, its version and both dates: see [Constraints between modules](/deploy/upgrade/compatibility/#constraints-between-modules). The supporting assets the sync withdraws leave OpenCRQ in batches of 200.

OpenCTI receives each asset as a System, each software it runs as a Software, and a `uses` relationship between them. A System or a relationship that someone else also wrote in OpenCTI is never deleted: the sync lets go of it. Nor is a Software, which a connector may also report. A deletion is done once a later run no longer finds the object in OpenCTI: until then, each run sends it again. When objects are still there after 3 sends, the run fails: "Check that the OpenCTI workers run, and that the user of the integration may delete knowledge and has a confidence level at least as high as these objects."

### Choose how records merge

The **Asset matching** card, under the syncs table, sets which identifier merges the records of several sources into one asset, and which source each field is taken from.

::screenshot{id=xtm-one-ctem-inventory-asset-matching alt="The Asset matching card with its Edit button: the identifiers, most reliable first, from 1. Serial number to 7. Hostname, then the source of each field, from Operating system to Device user, each with its order of sources."}

**Identifiers, most reliable first** lists, by default, the **Serial number**, **Cloud resource ID**, **Repository**, **Device ID**, **MAC address**, **FQDN** and **Hostname**. Two records with different values of an earlier identifier never merge on a later one. The MAC address is the exception: sources often see different network adapters of one machine, so different MAC addresses do not stop a merge on the FQDN or the hostname. The IP address never merges by itself.

A website and a device are never one asset on a short host name alone, such as `booking` for `booking.example.com`. A record of category **Web application** joins a record of another category only on a shared **FQDN** or an identifier above it. Otherwise, they stay two assets: [merge them](#merge-assets) by hand if they are one thing. A record without a category joins either side, a device first. An inventory built by an earlier release is rebuilt once in the background to part the websites and devices it merged this way.

Two records that one source lists under different IDs stay two assets. An EDR that dates the first and last report of each record, as Defender does, is the exception. It can record one computer again under the same device ID, and keep the old record for weeks. While **Device ID** is on, its records of one device ID that follow each other in time merge into one asset: each one was last seen at or before the first report of the next. The OpenAEV asset that names one of these EDR records joins them. The records stay apart when their serial numbers or cloud resource IDs differ, when an administrator split them, or when their dates overlap, as for two live clones of one image. The all-zero device ID that an Entra device reports before it joins never merges. An inventory built by an earlier release is rebuilt once in the background to apply these rules.

For some devices, Intune gives the ID of its own record where the device ID belongs. XTM One holds such a value as the record's own ID, not as a device ID. The Intune record and the copies other sources hold of it make one asset, even when one source lists the copy next to an asset of its own. The value tells no two assets apart. While the real device ID of such an asset stays unknown, a shared name or MAC address merges it with another asset only when the value names one device: no source lists two assets under it, and nothing tells its holders apart. A MAC address also needs a shared host name, since a dock or an adapter lends its MAC address to the machines it serves. A row a person types or a CSV file imports keeps the device ID it gives.

A record that a later one replaced gives a field only when no current record knows it. It never gives its state, such as its status or its first and last seen dates, nor the software the computer runs today. The **Findings** of the asset leave out those its EDR listed on the replaced record: see [Read the finding](/xtm-one/use/ctem-finding/#read-the-finding).

When a sync joins assets into one, their findings and the CTEM owner a person set on them follow. The CTEM owner a person set on the asset they join stays; otherwise, the one set last wins. When the records part again, each asset gets its own CTEM owner back.

**Source of each field** gives, for each field, the order of the sources: a field shows the value of the first source that knows it. By default:

| Field | Sources, first to last |
| --- | --- |
| **Operating system**, **OS version**, **OS build** | **Endpoint manager**, **EDR**, OpenAEV, **Typed by a person**, **Any other source** |
| **Software** | **Endpoint manager**, **EDR**, OpenAEV, **Any other source** |
| **Criticality** | OpenCRQ, **Typed by a person**, OpenAEV, OpenCTI, **Any other source** |
| **Internet facing** | OpenAEV, OpenCRQ, **Typed by a person**, **Any other source** |
| **Category**, **Subcategory** | **Typed by a person**, OpenAEV, OpenCRQ, OpenCTI, **Endpoint manager**, **EDR**, **Any other source** |
| **Asset owner** | **Typed by a person**, OpenAEV, OpenCRQ, OpenCTI, **Any other source** |
| **Device user** | **Endpoint manager**, **EDR**, **Any other source** |

For a code repository, the code platforms, GitHub, GitLab and Snyk, come first for **Internet facing**, then **Typed by a person**, OpenAEV and OpenCRQ. A code platform knows whether the repository is public or archived, so a scan that sees nothing does not override it.

A criticality a person sets on a synced asset is kept beside the one its source sends, at each sync, and this order picks the one that applies: by default, OpenCRQ before the person, the person before OpenAEV and OpenCTI.

OpenCRQ can also derive the criticality of an asset from the security needs of the primary assets it serves. The page of the asset reads such a level as derived, such as "Derived from the availability need of" the primary assets. With the default order, the levels the sources state settle first. A higher derived level then shows instead, unless a person's level settled it: a derived level never replaces one typed in XTM One. Once you change the order of **Criticality**, it is followed as it is, derived levels included. The pushes to OpenCRQ and OpenAEV, and the outbound filters on criticality, read the stated level only: a derived level alone starts no push.

The environment, the group, the description and the business service are set by a person only, and so are the tags a person adds.

To change the matching, click **Edit** on the card. Turn each identifier on or off with its switch, and move the identifiers and the sources up or down. An identifier turned off shows "(never merges)". Keep at least one identifier on, or every record stays an asset of its own. **Reset to the defaults** restores the orders above. Save: the next sync merges with the new rules, and the card shows **Changed from the defaults**.

### Mark and remove the assets no source sees any more

The **Stale and removed assets** card, under **Asset matching**, sets when an asset that no source sees any more is marked stale, and when it leaves the inventory. Every reader reads it, and only administrators change it. The card works in every edition.

::screenshot{id=xtm-one-ctem-inventory-stale-removed alt="The Stale and removed assets card with its Edit button: Stale after 30 days unseen, Removed after 90 days unseen, then No asset is stale today. and No asset would be removed at the next daily check."}

**Stale after** gives the age of a stale asset, 30 days unseen by default, counted from the newest date any of its sources saw it. A stale asset stays in the inventory with **Stale asset** beside its name, and its signals and cases follow the same limit. An asset that no source dates, such as one entered by hand, is never stale. **Removed after** gives the age at which a stale asset leaves the inventory, 90 days unseen by default, or reads **Never**.

Under them, the card counts what these ages do to the inventory today, such as "No asset is stale today." and "No asset would be removed at the next daily check." When some assets unseen for as long stay, a third line counts them: "a person added them, a source still lists them, or their source has not looked since." While it counts, the card reads "Counting the assets concerned". A count cut short starts with "At least".

To change the ages:

:::steps
1. Click **Edit** on the **Stale and removed assets** card.
2. In **Stale after (days)**, enter a number of days unseen, from 1 to 365.
3. Leave **Remove the assets no source sees any more** on, or turn it off: the assets then stay in the inventory, marked stale.
4. In **Removed after (days)**, enter more days than the stale limit, up to 3,650. With fewer, the card answers "An asset is removed after it is stale: enter more than" the stale limit.
5. Read the counts, which follow what you type, such as "3 assets will be removed within minutes of saving.", then click **Save**.
:::

XTM One confirms with "Stale and removed assets saved. The check starts within minutes.": the save runs the daily check at once.

Once a day, before it raises the stale asset signals, XTM One removes the assets unseen for longer than **Removed after**. It judges the whole asset, on the newest date any of its sources last saw it. A date that OpenCTI, OpenAEV or OpenCRQ only gives back after another source is not counted: XTM One feeds these platforms, so they may echo it. An asset unseen for as long stays in the inventory when one of its records says it may still be there:

- A person, a CSV import or an agent wrote one of its records.
- A source that lists what exists still lists it: a cloud, a code platform, a configuration management database or an identity provider. A device manager, an EDR or a scanner goes on listing what it last saw long ago: there, the date decides.
- A source gives no date for it.
- Its sync has not looked for it since, as for a [stale asset signal](#feed-the-inventory-from-your-platforms).
- Its source gave a finding or a signal on it since, or saw its device under another record.

A removed asset leaves the inventory as a row its source no longer returns: its cases and findings end the same way, and the outbound syncs withdraw what they pushed of it. Each pass that removes assets writes one entry in the audit log, by `system:asset-retention`, such as "Removed 12 asset(s) no source had seen for 90 days from the inventory": see [What the log records](/xtm-one/administer/audit-logs/#what-the-log-records).

A removed asset comes back by itself when a source sees it again, with a newer last seen date: a source that still lists it with its old date does not bring it back. It comes back with what people had set: its owner, groups, tags and primary asset links. XTM One keeps these for 365 days after its source stops listing the asset. A new ID at the source is a new asset, judged on its own date. If you raise **Removed after** or turn removal off, the assets removed under the stricter setting come back at the next read of their sync.

A source can name a CTEM owner for an asset or an asset group, as text. The text never replaces a CTEM owner a person set. Otherwise, when that text matches the email of an active account or the name of a team, XTM One takes it as the CTEM owner. When it matches neither, administrators find the row in **Suggested CTEM owners to map**, at the bottom of the inventory **Configuration** page, shown only while it lists rows. A text from OpenAEV or OpenCRQ that matches neither is never listed: these platforms often send back the names XTM One pushed to them.

Each row gives the **Asset or group**, the **Suggested CTEM owner** and "Suggested by" its source. Pick the team or the person it stands for in **Set CTEM owner**: it becomes the CTEM owner of the asset or the group, and the suggestion leaves the list. Select rows to dismiss them, or to restore dismissed ones. With nothing left, the card says "No suggested CTEM owner to map."

## Choose where a broad case is validated :ee[]

The agents of the CTEM loop use this choice when they validate a case. Without a license, you pick the assets yourself, in the simulation you launch from OpenAEV. A case that names 50 assets at most is validated on its own assets, or on the validation sample group of each platform they run. The decision suggests the sample when it covers every one of those platforms, else the case's own assets. It recommends the sample when the agent recommends no option, and over any other run when the gate runs without a person. Otherwise, the agent's recommendation stands. On a broad case, with more assets or none listed, the person who validates it can choose a sample. The **Validation sample groups** card sets the OpenAEV asset group that sample runs on. It sits on the **Validation & Risk** tab of the cases configuration: open :menu[CTEM > Cases], then click **Configuration**.

::screenshot{id=xtm-one-ctem-inventory-validation-sample alt="The Validation sample groups card with its Edit button: its description, then the Windows, Linux, macOS and Generic rows, each with None: the agent samples 3 assets."}

The card has one row per platform: **Windows**, **Linux**, **macOS** and **Generic**. Each row gives the group, its number of assets and **Open in OpenAEV**. A platform without a group shows **None: the agent samples 3 assets**: the agent then picks 3 assets of that platform. "Not in the inventory: sync OpenAEV asset groups to see its assets" means the inventory holds no copy of the group yet.

To choose the groups:

:::steps
1. Click **Edit** on the **Validation sample groups** card.
2. For each platform, pick one of the OpenAEV asset groups of the inventory, shown with its number of assets, or **None: the agent samples 3 assets**.
3. If a group created in OpenAEV is missing, click **Refresh from OpenAEV**. It imports the asset groups of OpenAEV at once and removes none.
4. Click **Save**. XTM One confirms with "Validation sample groups saved."
:::

An agent can also propose a change of these groups. XTM One refuses a group that the inventory does not hold.

:::example[Grand Meridian maps its Paris data center]
Grand Meridian Hotels runs the property management and booking systems of every hotel from its Paris data center. Hélène Marchetti, its CISO, opens :menu[CTEM > Inventory], where the Paris data center edge gateway is already listed.

On **Asset groups**, she adds "Paris data center", **High**, **Production**, and picks the SOC team as its **CTEM owner**. On **Assets**, she puts the edge gateway in the group Paris data center, and adds the Property management database, a **Host** of criticality **Very high**, not internet-facing, in the group Paris data center. She also adds the Madrid VPN gateway and the Guest Wi-Fi controller.

The page of the group now lists its two assets. Both read the CTEM owner SOC, "Inherited from Paris data center": a case on either of them names the SOC to act. With its criticality, **Very high**, a signal on the property management database passes the scope gate.

On the **Configuration** page, the **Stale and removed assets** card reads **Stale after** 30 days unseen and **Removed after** 90 days unseen, with "No asset is stale today.": she entered every asset by hand, and no source dates them, so none ever turns stale or leaves the inventory. Once she syncs the hotel laptops from Intune, a laptop that no source sees for 90 days will leave the inventory, and come back with the CTEM owner she set if Intune sees it again.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
- [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) that weighs the signals.
- [Track the organizations](/xtm-one/administer/tracked-organizations/) you depend on.
- [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- [Follow the funnel and the cases](/xtm-one/use/dashboard/#follow-the-funnel-and-the-cases) on the dashboard.
