---
title: Build the attack surface from your assets
description: Declare the supporting assets an attacker can reach, set their exposure and criticality, and link them to the primary assets they carry, so OpenCRQ prices attacks on your real estate.
sidebar_position: 1
doc_type: how-to
products: [opencrq]
personas: [risk-manager, admin]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

OpenCRQ prices an attack on the estate it can reach: the applications, servers, workstations, network devices and accounts of your organization, which it calls **supporting assets**. This page builds that estate: you declare or import your supporting assets, set the two facts the price reads on each one, its exposure and its criticality, and link each asset to the primary assets it carries. If you are new to primary and supporting assets, read [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/) first.

## Before you start

- You are a member of the tenant. Every member works on its assets: no capability is needed.
- The risk scopes and their primary assets exist. See [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/).
- To import assets rather than declare them, the platform administrator gives the [OpenAEV](/opencrq/use/sources/openaev/) or [Microsoft Defender](/opencrq/use/sources/microsoft-defender/) connector its credentials in the deployment's configuration. OpenAEV then comes up connected; Microsoft Defender waits for an administrator with **Manage Security** to configure it in :menu[Integrations].

## What the price reads on an asset

Supporting assets belong to the tenant, not to a risk scope. A scope measured over the **Whole estate** walks every asset of the tenant; a scope measured over **Mapped assets only** walks the assets mapped into it. A scope that [declares its estate](/opencrq/concepts/risk-scopes-and-assets/#the-declared-estate) also counts the assets nobody listed, up to its declaration. The attack run reads three facts on each asset:

| Field | Values | What it changes |
| --- | --- | --- |
| **Category** and **Subcategory** | **Host**, **Web application**, **Network device**, **Identity**, **IoT / OT device**, **Cloud resource**, **SaaS application**, **Mobile device**, **Container / Workload**, **AI target**, **Security platform**, **Source code**, **Generic asset**; then a subcategory such as **Server**, **Workstation**, **Website**, **VPN gateway**, **User account**, **Point of sale**, **EDR**, **SIEM** or **Code repository** | The attack techniques that apply to the asset, which the list counts as **Category TTPs** and the asset's **TTP** tab reads one by one: see [Read how each technique holds on the asset](#read-how-each-technique-holds-on-the-asset). A **Security platform**, a detection or prevention tool such as an EDR or a SIEM, stays in the inventory but has no technique and carries no loss: the price never counts it as a target |
| **Exposure** | **Internet Facing**, **Internal**, **Unknown** (the default) | Where an attack gets in. Exploiting a public service or an external remote service, such as a VPN, needs an internet-facing asset. So does a denial of service, which a **Service Disruption** scenario launches without getting in first. Phishing, drive-by compromise and stolen credentials do not look at exposure. Past the door, each step weighs an asset by its exposure, 1 internet-facing and 0.4 internal, mixed with its criticality. It also sets how reachable the findings on the asset are |
| **Criticality** | **Very High**, **High**, **Medium**, **Low**, **Unknown** (the default) | How much an asset weighs once the attacker is inside and moves toward the target: 1 for **Very High**, 0.9, 0.7 and 0.4 below, mixed with its exposure, and counting more the deeper the step. It measures the blast radius of the asset, not its business value, which the primary assets carry. The attack run reads the criticality declared on the asset, by you or its integrations, which a user account assigned to it can raise. The score of the findings on the asset reads its retained criticality, which its primary assets can raise: see [Read where an asset's criticality comes from](#read-where-an-asset-s-criticality-comes-from) |

An asset left on **Unknown** is priced as the tenant setting says: **Internal** exposure and **Low** criticality by default, under :menu[Settings > Engine > CRQ Indicators] (**Unknown exposure** and **Unknown criticality**). An unknown left on a server that faces the internet prices it as internal: set the fields you know.

## Read where an asset's criticality comes from

The criticality :menu[Assets] shows for an asset is its **Retained** criticality: the highest of the one declared on it and the levels derived from what it serves. A supporting asset linked to a primary asset takes a level from that asset's security needs, through the roles of the link. A device takes one level below a **High** or **Very High** user account assigned to it, unless you set its criticality by hand. The account counts at its retained level, so the primary assets it serves can raise the device too. On a tie, the declared level stays. The finding scores, the dashboards and the sort of the **Criticality** column read the retained level. The price reads the declared one, raised by an assigned account, never by the business context. The rules are in [The criticality a supporting asset takes from its primary assets](/opencrq/concepts/risk-scopes-and-assets/#the-criticality-a-supporting-asset-takes-from-its-primary-assets).

The retained level shows in the **Criticality** column of the list, in the asset's header and **Overview**, in the **Relations** card of the assets related to it, in the nodes of the dependency graphs, and in the asset lists of a finding or a technique. On the asset's own page, **Derived** beside the level warns that it is not the declared one: **Edit** changes the declared level, which the retained one may still exceed.

:::steps
1. Go to :menu[Assets] and select the information icon beside an asset's criticality, named "Where the criticality of" the asset "comes from".
2. Read the **Criticality** dialog. Each line gives a **Level** and its **Source**: **Retained**, and whether the declared level, the business context or the technical relations give it; **Declared**, set by hand by whom and when, or reported by which integrations; then **Derived from its business context**, one line per security criterion with the primary asset and the roles that pass it; and **Derived from its technical relations**, the account the device is **Assigned to**.
3. Select **Business dependencies** or **Access relations** at the foot of the dialog to open the tab that holds the links behind a derived level.

   ::screenshot{id=opencrq-risk-scopes-and-assets-criticality alt="The Criticality dialog of the front-desk workstations: retained Very High from the business context, above the Medium declared by hand. The Guest records pass Very High on confidentiality, Medium on integrity and Not applicable on availability through Reads / renders. No identity is assigned to them."}
:::

:::example[Why the front-desk workstations read Very High]
Grand Meridian's risk manager declared the Front-desk workstations **Medium**, yet :menu[Assets] shows them **Very High**. She selects the information icon beside it. **Retained** reads **Very High**, "Business context, higher than the declared one"; **Declared** reads **Medium**, set by hand. Under **Derived from its business context**, **Confidentiality** reads **Very High** from "Guest records (Reads / renders)": the business impact analysis rates the guest records' confidentiality **Very High**, and a role that reads data inherits it in full.

She leaves the declared **Medium** as it is: the findings on the workstations are already scored at **Very High**, and the price of her scenarios still reads **Medium**.
:::

## Declare a supporting asset

:::steps
1. Go to :menu[Assets]. The card above the list counts the assets of each category, the largest first, and the list shows each asset with its **Exposure**, **Criticality**, **Category TTPs** and **Findings**. After an asset's name, a mark shows each module of the XTM platform that holds it: see [See the asset in XTM One, OpenCTI and OpenAEV](#see-the-asset-in-xtm-one-opencti-and-openaev). On a short screen, the card shows its first three categories, and **Show all categories** opens the rest. Once you scroll the rows, the card folds away and the list takes the page; it comes back when, at the first row, you keep scrolling up or press the Home, Page Up or up arrow key. Inside a risk scope, the card also sets the scope's [declared estate](/opencrq/concepts/risk-scopes-and-assets/#the-declared-estate) beside what is measured, and **Estimate my estate** (**Review my estimate** once the scope has one) leads to the risk scope to answer it.

   ::screenshot{id=opencrq-assets-list alt="The Assets list of Grand Meridian Hotels: six assets, from the internet-facing booking web application and VPN gateway to the internal database server, workstations, night.audit account and Spanish payment terminals, each with its exposure and criticality."}

2. Select **Create**. The **Create a new supporting asset** panel opens.
3. Enter the **Name** and, optionally, an **Owner** and a **Description**.
4. Choose the **Exposure**, the **Category** (**Host** by default) and the **Criticality**. Each category in the list says what it covers.
5. Choose a **Subcategory**, described in the list too, then fill the fields the category adds: a host takes a **Hostname**, a **Seen IP**, its **IP addresses**, a **Platform** and an **Operating system**; a web application takes its **URL**; an identity takes its **User principal name** and **Account name**.
6. Add **Your tags** if you sort your estate by tag, then select **Create**. The field holds only the tags a person sets: the tags an integration or XTM One sets later show on the asset's page, never in this field.

   ::screenshot{id=opencrq-assets-create alt="The Create a new supporting asset panel, with Exposure on Unknown, Category on Host and Criticality on Unknown, then the Subcategory and the first host fields, Hostname and Seen IP."}
:::

The asset opens on its **Overview**. Every value you set by hand carries the **Set by user** mark. When you create the asset from a risk scope's **Assets** page and that scope is measured over **Mapped assets only**, the asset is mapped into it too.

## Correct an imported asset

An integration sets the fields of the assets it imports, and updates them at each synchronization. To correct one, open the asset and select **Edit**: the value you set wins over the integration's and carries the **Set by user** mark, synchronization after synchronization. Each field's **What it means and how it is computed** button tells which rule or source the value comes from.

Tags work differently: each source keeps its own, and none wins over another. The asset's page shows one chip per tag name, whoever set it: a person, an integration or XTM One. In **Edit**, **Your tags** lists only the tags a person set on the asset. A tag that only an integration reports or XTM One pushed is left out, as the field's helper text says: it follows its own sync, and saving the form neither removes it nor turns it into yours. A tag that a person also set shows in the field, and removing it there removes only the person's link: its chip stays while the integration or XTM One still sets it.

To hand the asset back to its integrations, select **Resync with connectors** beside **Edit**, then **Resync**. The button shows only when a value was set by hand and an integration still observes the asset. Every field value you set by hand goes back to what the integrations report, and the next synchronization can update it again. Tags you added by hand stay.

The **Information** card of the asset's **Overview** dates it, and nobody edits these two dates. **First seen** is the earliest first sighting its sources report, and **Last seen** the latest last sighting. The **Set by hand** row counts for neither. The **Sources** card lists one row per source: its **About this source** hint gives the id that source knows the asset by, and the dates it reports, or **Unknown**. An integration's dates only widen, and a sync that reports none keeps the stored ones. The record [XTM One pushes](/opencrq/concepts/asset-consolidation/#assets-xtm-one-pushes) counts too, and each push replaces its two dates, or clears them when it carries none. XTM One 1.261230.0 sends no dates: its row reads **Unknown** for both, and the asset's dates come from its integrations alone.

Which source's value an asset shows when several report it, and when two reports become one asset, is in [How OpenCRQ merges an asset several sources report](/opencrq/concepts/asset-consolidation/).

## Find the assets of a group

An asset group is a named set of assets, such as the servers of the head office. OpenCRQ does not create groups from its own screens: they come from your other tools.

- **The OpenAEV connector** mirrors the asset groups of OpenAEV when OpenAEV serves its snapshot export: once a day, as it reads OpenAEV's inventory, with their static members and the members a dynamic group's filter finds at that moment. A member OpenCRQ did not import is left out. A group deleted in OpenAEV is deleted in OpenCRQ once every OpenAEV tenant has answered that read, so an OpenAEV outage never empties your groups. See [Read the snapshot export of OpenAEV](/opencrq/use/sources/openaev/#read-the-snapshot-export-of-openaev).
- **XTM One, or a script**, puts an asset in groups by name when it writes the asset through OpenCRQ's API, and creates a group that does not exist yet.

Each source keeps its own memberships: a sync replaces only the members its connector added, never those XTM One or a person added.

:::steps
1. Go to :menu[Assets]. The **Groups** column shows the groups of each asset on one line, with **+N** for the rest.
2. Open the **Group** filter, shown beside **Source** and **Category** once the tenant has groups, and choose a group: each one shows its number of assets. The filter then reads the group's name, such as **Group: Hotel front desks**. **All groups** shows the whole list again.

   ::screenshot{id=opencrq-assets-groups alt="The Assets list of Grand Meridian Hotels filtered on the Hotel front desks group: the front-desk workstations, the night.audit account and the Spanish payment terminals, each with Hotel front desks in its Groups column."}
:::

The group filter combines with the search and the other filters: **Source** keeps the assets one integration observed, or, with **Set by user**, those declared by hand; **Category** keeps one category, or, under **Match**, every category **Except** that one. The count of active filters shows after them, with **Clear all** to lift every filter and the search at once. When nothing matches, the list reads **No results**, with **Clear filters**. The filters stay in the page's address, so you can share the filtered list.

:::example[Review the front desks before the awareness campaign]
Grand Meridian's risk manager prepares the front desks' training budget. In :menu[Assets], she opens the **Group** filter and chooses **Hotel front desks (3)**. The list shows three assets: the Front-desk workstations, the night.audit account and the Front-desk payment terminals of Spain. The workstations and the account read a **Criticality** of **Very High**, which both take from the guest records they read: those are the assets she names in the training request.
:::

## Link the asset to what it supports

A primary asset is lost through the supporting assets that carry it. The links say which ones, and with which role.

:::steps
1. Open the asset and its **Business dependencies** tab. The graph shows the primary assets the asset supports, the assets it depends on and those it serves, with counters of the critical, exposed and unowned assets in the chain.
2. Select **Manage**. The **Manage dependencies of supporting asset** panel opens on **Depends on**, beside **Primary assets** and **Provides to**, each tab with its count of links.
3. Open **Primary assets** and pick one or more roles for each primary asset the asset serves, such as **Stores**, **Processes**, **Reads / renders** or **Performs / executes**. Removing the last role unlinks the primary asset.
4. In **Depends on**, check the assets this one runs on; in **Provides to**, the assets that run on it. Search by name, or filter by **Category** and **Source**: linked assets come first.
5. Select the save button, which counts your changes, such as **Save 3 changes**.

   ::screenshot{id=opencrq-assets-dependencies alt="The Business dependencies graph of booking.grand-meridian.example, Very High and Internet Facing with 45 category TTPs, counting 2 supporting assets, 2 critical and 1 exposed: the web application performs the online booking platform and processes the guest records, depends on the booking database server, and faces the internet."}
:::

Each role passes some security criteria of the primary asset to the supporting asset; [Links and their roles](/opencrq/concepts/risk-scopes-and-assets/#links-and-their-roles) gives the table. Through them, a link passes the primary asset's security needs as a level of criticality, which the asset's findings are scored with: see [Read where an asset's criticality comes from](#read-where-an-asset-s-criticality-comes-from). In the **List view** of the tab, the **Support-to-Primary Dependencies** card shows the asset's **Derived criticality** in its header, and its **Passes** column the level each link passes on each criterion, or **Nothing**. A scenario reads the links two ways. At initial access, the run tells apart the assets linked to the scenario's primary assets from the rest of the estate. And the **Targets** tab of the scenario ranks the supporting assets by the share of its loss each one carries, a share halved at each dependency step.

A dependency rule can also link the asset to a primary asset, from what the asset is, such as its category, its name or a tag: see [Links a dependency rule makes](/opencrq/concepts/risk-scopes-and-assets/#links-a-dependency-rule-makes). The **List view** of the tab tells the links apart, in the **Linked by** column of the **Support-to-Primary Dependencies** card: **Manual**, or a chip with the rule's name. A change by hand always wins over the rule:

- Changing the roles of a rule's link, with **Edit** in the row's menu or in **Manage**, makes the link yours: no rule rewrites or removes it.
- Deleting a rule's link, with **Delete** in the row's menu or by removing its last role in **Manage**, stops every rule from linking these two assets again. The **Delete dependency** dialog names the rule and warns about it.

## See the asset in XTM One, OpenCTI and OpenAEV

OpenCRQ shows where the same asset lives in the rest of the XTM platform: in the CTEM inventory of XTM One, in OpenCTI as a System or a Hostname, and in OpenAEV as an asset.

- In :menu[Assets], each row shows after the asset's name the mark of each module that holds it, in this order: XTM One, OpenCTI, OpenAEV. Hover over a mark to preview the object there, and select it to open it in that module, in a new tab. A module that does not hold the asset, that is not connected or that could not be read shows no mark on the row: the panel below says which.
- The asset's header starts its row of actions with one XTM One emblem, before **Edit**. Its mark is purple when at least one module holds the asset, grey otherwise. Hover over it to read **Across the XTM Platform**, **Not found across the XTM Platform** or **Some of the XTM Platform could not be read**.
- Select the emblem to open the **Across the XTM Platform** panel: a section for XTM One, then OpenCTI, then OpenAEV, each with a chip that gives its state.

An asset imported from OpenCTI or OpenAEV is found there from its import, whatever its kind in OpenAEV: an endpoint, and also a code repository, a package or a web application. Otherwise, OpenCRQ looks for it by every key the module may hold: the reference of its import from OpenAEV or OpenCTI, its **Hostname**, its name and the host of its **URL** when they read as a host name, its **Seen IP**, its **IP addresses** and its **MAC addresses**. A web application without a hostname is found by its name or its URL. OpenCRQ looks with your own account in each module, the one with your email address, so an asset you cannot see there is not found.

Each section of the panel reads one of these chips:

- **Found**: the module holds the asset. The section gives the object's type and name, the facts the module returns, such as the **Criticality** and **Category** XTM One gives the asset, and the button **Open in XTM One**, **Open in OpenCTI** or **Open in OpenAEV**, which opens it there in a new tab.
- **Not found**: the module does not hold the asset yet. For XTM One, the section reads "It appears here once a source of the XTM One inventory reports the same OpenAEV asset, name, hostname, URL or address."; for OpenCTI, "It appears here once OpenCTI holds a machine with the same hostname." (or OpenAEV).
- **No access**: OpenCRQ cannot look the asset up in OpenCTI or OpenAEV as you. Either the module is not linked to the platform's XTM One, and an administrator links it, or it has no account for your email, and an administrator of that module creates one.
- **Unavailable**: the module could not be reached; try again later.
- **Not connected**: the tenant's connector for OpenCTI or OpenAEV is not set. Only a member with **Manage Security** sees this section, with the button **Connect OpenCTI** or **Connect OpenAEV**, which opens the connector's page in :menu[Integrations]. The other members do not see the module in the panel. XTM One, which every OpenCRQ instance is connected to, always has its section.

An administrator sets the connectors: see [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/) and [Import OpenAEV results](/opencrq/use/sources/openaev/). OpenCRQ reads the modules as you through XTM One, which must support it: see the [Compatibility matrix](/deploy/upgrade/compatibility/).

## Read how each technique holds on the asset

The **TTP** tab of an asset gives each attack technique a verdict: whether a flaw on the asset opens it, and whether the tests of [OpenAEV](/opencrq/use/sources/openaev/) on the asset prevented or detected it. It lists the techniques the asset's category carries, and the techniques of an OpenAEV result on the asset that the category does not carry. The first rule that matches gives the verdict:

| Verdict | When |
| --- | --- |
| **Out of category** | The asset's category does not carry the technique. Its OpenAEV results do not count in the asset's reading |
| **Held** | OpenAEV tested the technique on the asset, and every prevention test, or every detection test, held |
| **Exposed** | A vulnerability opens the technique, and OpenAEV tested it: neither its prevention tests nor its detection tests all held |
| **Open, untested** | A vulnerability opens the technique, and OpenAEV never tested it on the asset |
| **Not held** | OpenAEV tested the technique, neither its prevention tests nor its detection tests all held, and no vulnerability opens it |
| **Not assessed** | The category carries the technique, with no vulnerability and no test on the asset |

A vulnerability opens a technique when an open vulnerability finding on the asset scores it: the finding's vector access, times its threat, times the impact its CVSS vector gives. The technique takes its worst finding. A user account has no such finding: when it is enabled, its phishing technique, T1566, takes the susceptibility of its people instead. That is the share of people your last phishing simulation caught, declared under :menu[Settings > Engine > CRQ Indicators], or 7 % without a declaration or once it has expired; see [Tune the simulation and the scores](/opencrq/configure/quantification-engine/#tune-the-simulation-and-the-scores). A user account counts as enabled unless every integration that reports it says it is disabled. Both readings come before any control: the effect of your controls shows on the **Controls** tab of a risk scenario.

:::steps
1. Open the asset and its **TTP** tab. Five tiles count its techniques by verdict: **Exposed**, **Open, untested**, **Not held**, **Held** and **Not assessed**. A technique **Out of category** stays visible but never counts in them. The tiles read the same for every member: a technique that a finding your clearance hides opens counts under the verdict that finding gives it, and the tile says how many of its techniques are "hidden by your clearance". The list shows such a technique without that finding, or not at all. The **What it means and how it is computed** button, titled **Technique verdict**, gives the rules.
2. Read the techniques in the matrix, where the tab opens, or in the **List view**. In the matrix, each technique takes the color of its verdict, with an icon for its **Vulnerability**, its **Prevention** and its **Detection**: a faint icon means no data, never a safe technique. A technique out of category has a dashed outline. The list sorts the techniques by verdict, the worst first, with their **Pertinence**, their **Vulnerability**, a CVE or **Susceptibility** with its score, or **No finding**, and their **Prevention** and **Detection**, such as **Prevented 2/3**, or **Never tested here**.
3. Select a tile to keep the techniques of that verdict only, and select it again to show them all. The filter stays in the page's address.

   ::screenshot{id=opencrq-assets-ttp-verdicts alt="The TTP tab of the night.audit account in the list view: the five verdict tiles, then Phishing on top as Open, untested with its susceptibility score of 7, and the techniques of the Identity category below it as Not assessed, never tested here."}

4. Select a technique to open its reading: its verdict, its tactics, then four cards, **Pertinence**, **Vulnerability**, **Prevention** and **Detection**. The **Vulnerability** section links the CVE that holds the score and gives its vector access, threat and impact, with signals such as its EPSS and its listing in CISA KEV. For a user account's phishing, the **Susceptibility** section gives the rate and where it comes from. The **Prevention** and **Detection** sections give the tests on the asset beside those of the whole tenant, then one line per **Security platform**, with its **Status**, its count **Here** and its **Last test**. A link such as **View the 2 results** opens the asset's **Findings** tab on those results.
:::

:::example[Read the night audit account before the next phishing drill]
Grand Meridian's risk manager opens night.audit, the shared front-desk account of the French hotels, and its **TTP** tab. One technique reads **Open, untested**: Phishing, T1566, whose **Vulnerability** reads **Susceptibility**, with a score of 7. No phishing simulation is declared, so the account reads the default 7 %, and OpenAEV has never tested it. The other techniques of the **Identity** category read **Not assessed**, and the **Exposed**, **Not held** and **Held** tiles count none.

Once the front desks' next phishing simulation is measured, she declares its rate under **Phishing simulations**, and the score of T1566 reads that rate.
:::

## Read the post-quantum TLS check of an asset

When OpenAEV ran its post-quantum TLS check on an asset, the asset's **Overview** shows a **Post-quantum TLS check** card, which the [OpenAEV connector](/opencrq/use/sources/openaev/) updates at each synchronization. An asset that no such check reached has no card.

- **Verdict**: **Passed** when the asset negotiates a hybrid post-quantum key exchange, **Failed** when it does not or the handshake failed, **Skipped** when the check did not test it. The other defects the check finds on the asset, such as a weak certificate, are findings: they never fail it.
- **Checked on**: the date the test finished.
- **Source**: "Reported by the check for this asset" when the check sent its own result for the asset. Otherwise "Deduced from the check's targets and findings": the latest check that targeted the asset says whether it was tested, and the key exchange findings that check reported on it give the verdict.
- **Test**: **Open in OpenAEV** opens the test the verdict comes from. While the OpenAEV connector is not configured, the field reads "Test in OpenAEV, link unavailable", with the test's id in its tooltip. A test relaunched since no longer exists in OpenAEV: the field says so, and **Open the asset in OpenAEV** opens the asset there instead.

Under **History**, the card lists the last 10 verdicts on the asset, the most recent first, each with its **Checked on**, its **Verdict**, whose question mark says where it comes from, and its **Test**.

In a **Harvest Now, Decrypt Later** scenario, the latest verdict decides whether the asset counts as protected by **Post-Quantum Cryptography**: see [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

## Read access relations and events

**Access relations** shows the relations that integrations observe between the asset and other assets of the inventory: people do not set them. The tab opens on a graph. Its list view, like the **Relations** card of the **Overview**, groups them by kind, each with the integration that reported it and the date it was last seen.

- Who uses which device: the user accounts that are the primary users of a device, as Microsoft Entra ID and Intune report them, under **Assigned devices** and **Assigned to**. The attack run reads them for phishing: a flaw on a device nobody uses opens nothing.
- Where an attack goes next: the attack paths of the OpenAEV simulations, from one asset of the inventory to the next, under **Leads to** and **Reached from**, and as **attack path** in the graph's legend. A step reads **OpenAEV, proven by a test** when an execution got through, and **OpenAEV, inferred** when OpenAEV drew it and no execution has proved it yet. A step that OpenAEV prevented is left out. The [OpenAEV connector](/opencrq/use/sources/openaev/) never deletes a step OpenAEV stops showing, so a purged simulation or an outage erases nothing: the date says how fresh it is. It imports attack paths only when OpenAEV serves its [snapshot export](/opencrq/use/sources/openaev/#read-the-snapshot-export-of-openaev). The price does not read attack paths.

Without such an integration, the tab says that no access relation is known, and the **Overview** has no **Relations** card.

Two other tabs say how the asset's findings moved and which controls cover it:

- **Events** is the history of the asset's **OpenCRQ Posture**, the score out of 100 its findings give it: 75 and above is **Strong**, then **Moderate**, **Weak** and **Critical** below 25. Each line says what moved it, such as a new worst finding or a finding resolved. An asset without findings has no posture, and the tab reads **No history yet.** The posture is the same for every member: when your clearance hides the finding that sets it, the **OpenCRQ Posture** of the **Overview** carries a crossed-out eye, **Worst finding hidden by your clearance**. See [Review the findings on your assets](/opencrq/use/attack-surface/findings/).
- **Protected by** lists the controls that cover the asset's category, with the posture each one has in your risk scopes. Select a control to read its declared posture and how OpenAEV's tests held on this asset and in the fleet; **Open the control** leads to its page. See [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/).

:::example[The booking web application of Grand Meridian France]
Grand Meridian Hotels declares the estate behind its booking platform by hand, from :menu[Assets] with **Create**:

- **Name** booking.grand-meridian.example, **Exposure** **Internet Facing**, **Category** **Web application**, **Subcategory** **Website**, **Criticality** **Very High**, and its URL https://booking.grand-meridian.example.
- **Name** Booking database server, **Exposure** **Internal**, **Category** **Host**, **Subcategory** **Server**, **Criticality** **Very High**.
- **Name** Head-office VPN gateway, **Exposure** **Internet Facing**, **Category** **Network device**, **Subcategory** **VPN gateway**, **Criticality** **High**.

Then, on the web application's **Business dependencies** tab, **Manage**: in **Primary assets**, **Performs / executes** for the Online booking platform and **Processes** for the Guest records; in **Depends on**, the Booking database server.

The list now reads 6 assets, two of them internet-facing: the web application and the VPN gateway are where an attack exploiting a public service gets in. The web application carries 45 **Category TTPs**, the server 537: a host is open to far more techniques than a website.
:::

## Check that it works

- The asset shows in :menu[Assets] with the exposure you set and its retained criticality, which a primary asset it serves may raise above the one you set, and the **Set by user** mark on each value you set.
- Its **Business dependencies** graph shows the primary assets it supports.
- OpenCRQ prices the tenant's scenarios again when what they read changes, and once a day: the **CRQ** tab of a scenario dates its latest run.

## What's next

- [Review the findings on your assets](/opencrq/use/attack-surface/findings/), the flaws an integration found on them.
- [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/) on the estate.
- [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/) on the primary assets they carry.
- [Import assets from Microsoft Defender](/opencrq/use/sources/microsoft-defender/) and [Import OpenAEV results](/opencrq/use/sources/openaev/).
