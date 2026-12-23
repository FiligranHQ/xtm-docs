---
title: Risk scopes, primary assets and supporting assets
description: How a risk scope, its primary assets and the supporting assets behind them define what OpenCRQ prices.
doc_type: explanation
products:
  - opencrq
personas: [risk-manager]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

Before OpenCRQ can price a risk, it needs to know what you price it for and what an attacker can hit. A **risk scope** is the part of the organization you assess, such as a subsidiary or a country entity. Its **primary assets** are what the business would lose: a service, a data set, a process. **Supporting assets** are the estate that carries them: applications, servers, workstations, accounts. Links between the two say how each supporting asset serves a primary asset. Together they decide how often a scope is attacked, what an attack can reach, and what it costs.

::diagram{id=opencrq-risk-scopes-and-assets}

The terms follow ISO/IEC 27005: primary assets are business assets, supporting assets are the means that carry them. A [risk scenario](/opencrq/use/quantify/risk-scenarios/) then names an attack outcome and the primary assets it would hit, inside one risk scope.

## What each one holds and what it changes

| | Where you find it | What you set | What it changes in the price |
| --- | --- | --- | --- |
| Risk scope | :menu[All risk scopes], then the scope's **Details** | Identity, the estate it is measured over, its declared estate, the financial profile, the risk tolerance | How often attacks happen, which assets the attack run walks, how large the estate is beyond the assets listed, what each loss costs |
| Primary asset | The scope's **Primary Assets** | **Name**, **Owner**, **Description** and its **Business resources**; its security needs and recovery objectives; how long its data stays sensitive | Which loss drivers OpenCRQ recommends for a scenario aimed at it, and which supporting assets the attacks aim for. Its sensitivity lifetime bounds the loss of a harvest now, decrypt later scenario. Its security needs change no price: they raise the criticality of the supporting assets linked to it, which the finding scores read |
| Supporting asset | :menu[Assets], for the whole tenant | Its category, exposure and criticality, declared or imported; its primary assets can raise that criticality | Which attack techniques apply, and where the attacks get in |
| Link | The **Business dependencies** section of a primary asset's page, or a dependency rule of :menu[Settings > Engine > Dependency Rules] | The roles of each supporting asset toward the primary asset | Which supporting assets the attack run aims at: every supporting asset linked to one of the scenario's primary assets. The roles set the **Impact if compromised** of the **Targets** tab, which shows which supporting assets matter most to the scenario. They also set the criticality the supporting asset takes from the primary asset |

## A risk scope

A risk scope belongs to a tenant, and everything you price inside it reads its settings. A new tenant starts with one risk scope, **Enterprise**, measured over the whole estate: the **Company** step of :menu[Get started] gives it its name, sector, countries, revenue band and employee count. You create other scopes from :menu[All risk scopes] with **Create**, in five steps: **Identity**, **Estate**, **Declared estate**, **Financial profile** and **Review & Create**. Only the name is required, but a scope with blanks prices less precisely.

- **Sector**, **Countries** and **Employee Count** place the scope in the catalogue of attack frequencies, the size most of all. Without an employee count, the revenue band gives the size: the band the **Annual revenue** of the financial profile sets, or the one chosen in **Get started**. A sector left blank, or one the catalogue does not measure, reads the row of every sector; with neither an employee count nor a revenue band, every size weighs alike. See [Set the threat event frequency](/opencrq/use/threats/threat-event-frequency/).
- **Countries** takes as many countries as the scope operates in: pick them in **Select countries**, or pick a continent or a region in **Add a region** to add every country it holds. A threat targets the scope when it targets at least one of them. The frequency reads the catalogue for each country and mixes them alike, since the scope does not say how its activity splits between them; a country the catalogue does not measure, or none at all, reads the row of every country. When the financial profile leaves the cost of a day's work blank, the loss estimates take the average of the countries' benchmarks.
- **Containment time (MTTC)** is the delay, in hours, from your detection until the attacker can no longer progress: a best, typical and worst case. The attack run uses it to decide whether a detected attack is stopped before its objective (**Evicted in time**). All three values, or none: left blank, OpenCRQ uses a platform default.
- **Estate measured** says which supporting assets the scope's attack runs walk. **Whole estate** measures every asset of the tenant: the choice of a whole company, or of an entity that shares its estate. **Mapped assets only** measures the assets you map into the scope: the choice of a subsidiary or of a unit running its own estate. A scope on mapped assets that maps none and declares no estate cannot be priced: its scenarios read **No mapped asset**, and **Declare the estate** opens the scope's declared estate to answer.
- The **Declared estate** says how many assets of each kind the scope holds, whether you listed them or not: workstations and laptops, servers, user accounts, web applications, network devices, and seven more kinds. See [The declared estate](#the-declared-estate).
- The **financial profile** is a questionnaire on revenue, downtime, data held and contracts. Each scenario's loss estimates derive from it. See [Set what an attack costs with the financial profile](/opencrq/use/quantify/loss-drivers/).
- The **Risk tolerance** sets the annual loss the scope accepts and the highest probability of exceeding it. It applies to each scenario on its own, never to their sum, and a scenario can set its own.

## Primary assets

A primary asset belongs to one risk scope. To add one, open the risk scope in the sidebar, below **Budget Reviews**, click :menu[Primary Assets], then **Create**: the **Create a new primary asset** panel asks for its **Name**, an optional **Owner** and **Description**, and its **Business resources**. Its **Business resources** say what kind of value it holds: **Personal data**, **Payment card data**, **Operations and services**, **Services delivered to others under commitments**, and six more. At least one is required, and the choice matters: OpenCRQ recommends the loss drivers of a scenario from its attack outcome and its business resources. A scenario takes the business resources of its primary assets when you create it or change its primary assets; changing those of a primary asset later leaves the scenarios already aimed at it as they were. A ransomware scenario on **Operations and services** recommends lost margin from downtime; a data breach on **Personal data** recommends notification and regulatory fines. The [business resources reference](/reference/opencrq/business-resources/) lists each pairing.

The panel also records what a business impact analysis says of the asset: a **Reference** that no other primary asset of the scope uses, its **Business function**, its **Security needs** (**Availability**, **Integrity**, **Confidentiality** and **Traceability**, each **Not applicable** or from **Low** to **Very High**) and its **Recovery objectives** (**RTO**, **RPO** and **MTPD**). The list shows the highest of the four needs as the **Overall level** and filters on it and on the business function. The price does not read these fields. The security needs count elsewhere: they raise the criticality of the supporting assets linked to the asset, which the finding scores read. See [The criticality a supporting asset takes from its primary assets](#the-criticality-a-supporting-asset-takes-from-its-primary-assets).

Under **Security needs**, the price reads one field: **Sensitivity lifetime (years)**, how many years the asset's data stays worth protecting, in whole years from 1 to 100. A **Harvest Now, Decrypt Later** scenario prices a loss only in the worlds where a quantum computer can read the recorded data before that lifetime ends, and takes the longest lifetime of its primary assets. Left at **Not set**, the data stays sensitive forever. The list of primary assets shows it in the **Sensitivity lifetime** column. See [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

Click a primary asset in the list to open its page. The header shows its reference, its name and its business resources, with three tiles:

- **Security need**, the highest of its four needs;
- **MTPD**;
- **Supporting assets**, the number of supporting assets linked to it. Click it to scroll down to them.

Three cards follow: **Asset details**, **Security needs** and **Recovery objectives**. Each has its own **Edit**, which opens the fields of that card alone and saves only them. The name and the business resources are edited from **Asset details**. At the bottom, the **Business dependencies** section shows the links of the asset as a graph, or as a table with **List view**. Its **Edit** opens **Manage dependencies of primary asset**, where you pick the supporting assets and their roles.

::screenshot{id=opencrq-risk-scopes-and-assets-primary-asset alt="The page of the Guest records primary asset, reference GM-PA-02, Personal data: Security need Very High, MTPD 1 d, 4 supporting assets, then the Asset details, Security needs and Recovery objectives cards, each with its Edit button."}

## Supporting assets and the estate

Supporting assets live in the tenant's library, under :menu[Assets], shared by every risk scope. You declare them or import them, for example from Microsoft Defender. Your detection and prevention tools, such as an EDR or a SIEM, go under the **Security platform** category: you declare them, as OpenAEV's connector does not import them. The code your organization builds and ships goes under **Source code**: a **Code repository**, a **CI/CD pipeline**, a **Package registry** or a **Software package**. The attack run reads three things about each one:

- its category (web application, server, workstation, user account, network device, source code, point of sale...), which decides the techniques an attacker can play on it: a user account opens phishing and stolen credentials, a workstation drive-by compromise, and a code repository the theft of credentials left in code, and of the code itself;
- its exposure: an internet-facing asset opens initial access by exploiting a public service or an external remote service;
- its criticality, as declared or imported, and raised by its technical relations when nobody set it by hand. The level its primary assets give it does not change the price: see [The criticality a supporting asset takes from its primary assets](#the-criticality-a-supporting-asset-takes-from-its-primary-assets).

The assets linked directly to a scenario's primary assets weigh more when an attack reaches for its objective: the CRQ tab of a scenario shows this as **Target boost**. See [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/).

## The declared estate

The supporting assets you declare or import are rarely the whole estate: an integration covers part of it, and nobody lists two thousand workstations by hand. The **Declared estate** of a risk scope says how large the estate really is. For each of twelve kinds of asset, from **Host › Workstations and laptops** and **Host › Servers and virtual machines** to **Identity › User accounts**, **Web application** and **Network device**, you answer with a band (**None**, **1 to 10**, **11 to 50**, up to **More than 5,000**), or with **Specify** for an **Exact number** or a **Range**. For the kinds an attacker can reach from outside (servers, containers, cloud resources, web applications, AI targets, network devices), you also answer **At least one reachable from the Internet?**. A kind you leave unanswered declares nothing.

You answer it in the **Declared estate** step when you create the scope, or later from its **Details**: the **Declared estate** tab shows the answers, and **Answer the questionnaire** opens them for editing beside the number of assets of each kind already measured. The declaration changes the price in two ways:

- **The attack run** completes the assets it walks up to your answer. For each kind, it adds internal assets of **Unknown** criticality until the count reaches the lower bound of your answer, and each simulated world draws its own count within the range and keeps it for every year it plays. When you answer that at least one is reachable from the Internet and none of the measured ones is, one added asset faces the internet. The added assets support no primary asset.
- **The workstation and server counts** size the forensics and restoration loss drivers. Without them, OpenCRQ estimates the counts from the employee count and the size of the organization.

A scope measured over **Mapped assets only** that maps no asset is priced from its declaration alone. Under :menu[Assets], inside a risk scope, the card above the list sets the measured assets of each category beside the declared ones. The **Events** tab of the scope's **Details** keeps the history of its identity, mapped assets, financial profile and declared estate: who changed which answer, from what to what, and when.

## Links and their roles

A link from a supporting asset to a primary asset carries one or more roles. Each role says which security criteria of the primary asset the supporting asset shares: confidentiality (C), integrity (I), availability (A) and traceability (T).

| Role | C | I | A | T |
| --- | --- | --- | --- | --- |
| **Stores**, **Processes** | inherited | inherited | inherited | one notch lower |
| **Reads / renders** | inherited | one notch lower | one notch lower | not inherited |
| **Transmits** | inherited | inherited | inherited | not inherited |
| **Controls / administers** | inherited | inherited | inherited | inherited |
| **Logs / monitors** | one notch lower | not inherited | not inherited | inherited |
| **Supports availability** | not inherited | not inherited | inherited | not inherited |
| **Performs / executes** | one notch lower | inherited | inherited | one notch lower |
| **Unknown** | inherited | inherited | inherited | inherited |

A link with several roles keeps the strongest of each. **Unknown** inherits everything, so a link you have not qualified never counts for less than a qualified one. A link between two supporting assets (a web application running on a database server) carries no role: it passes on what its dependent inherits, halved at each step, up to five levels.

The **Impact if compromised** shows which supporting assets matter most to the scenario. To price it, the attack run aims at every supporting asset linked to the scenario's primary assets, whatever its roles, and weighs them 10 times more at the steps that reach for the objective (the **Target boost** of the CRQ tab). To have the attacks aim at an asset you reach through another supporting asset, such as a database server behind a web application, link it to the primary asset too.

A **Harvest Now, Decrypt Later** scenario reads the roles to know where its data can be recorded. Attacked from **Outside the perimeter**, or with **Access to the traffic assumed**, it harvests the supporting assets whose link to one of its primary assets says **Transmits** or **Stores**; from a foothold in the estate, only those whose link says **Transmits**. A link of another role, or one left **Unknown**, makes no harvest target. See [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

Integrations also observe relations between two supporting assets that are not links: a user account assigned to a device, from Microsoft Entra ID or Intune, and an attack path OpenAEV showed from one asset to the next, **Leads to** and **Reached from**, either **OpenAEV, proven by a test** or **OpenAEV, inferred**. They show on the asset's **Access relations** tab, carry no role, and make no asset a target of a scenario. The attack run reads one of them: a user account assigned to a device tells it which device a phished person works on. See [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/).

Each attack outcome breaches some criteria: ransomware reaches availability and confidentiality, and integrity in part; a data breach reaches confidentiality only. The share of those criteria a link passes on is the **Impact if compromised** that a scenario's **Targets** tab shows for each supporting asset. When the scenario names several primary assets, each counts for an equal part: an asset linked to one primary asset of two shows half its share.

:::example[Grand Meridian France and its booking platform]
Grand Meridian France is a risk scope of the Grand Meridian Hotels tenant: **Sector** Hospitality, **Countries** France, **Employee Count** 4,200, **Containment time (MTTC)** 4, 24 and 72 hours. It is measured over the **Whole estate**, six assets today, so its attack runs also walk the payment terminals of the Spanish hotels.

It holds two primary assets: the **Online booking platform** (**Operations and services**, **Services delivered to others under commitments**) and the **Guest records** (**Personal data**). The booking web application **Performs / executes** the booking platform and **Processes** the guest records, the booking database server **Stores** the guest records and **Supports availability** of the booking platform, and the shared night.audit account **Reads / renders** the guest records.

In the scenario Ransomware on the Booking Platform, the **Targets** tab reads 80% for the web application and 40% for the database server. Ransomware reaches availability and confidentiality in full and integrity in part; **Performs / executes** passes on all of availability and integrity but only part of confidentiality, which gives 80%. **Supports availability** passes on availability alone, which gives 40%.
:::

## The criticality a supporting asset takes from its primary assets

A supporting asset that serves a sensitive primary asset matters as much as that asset, whatever criticality it was declared with. OpenCRQ derives a level for it from the security needs of the primary assets it is linked to.

Each link passes the security needs of its primary asset through its roles, criterion by criterion, as the [table of roles](#links-and-their-roles) sets:

- a criterion the roles inherit passes the level of the need;
- a criterion one notch lower passes the level below: **Very High** passes **High**, and **Low** passes **Not applicable**;
- a criterion not inherited, or a need left unset, passes nothing.

The supporting asset takes the highest level its links pass, over the four criteria and all its primary assets. **Not applicable** makes no asset critical. Only a link to the primary asset passes a level: a supporting asset reached through another one takes nothing. OpenCRQ computes these levels in the background each time a link or a primary asset changes, so a new link passes its levels a moment later.

The criticality an asset reads as is the **Retained** one, the highest of three:

- the declared one, set by hand or reported by its integrations;
- the one derived from its business context, its primary assets as above;
- the one derived from its technical relations. A user account assigned to a device lifts the device one level below its own: a **Very High** account makes it **High**, a **High** one **Medium**. An account at **Medium** or below lifts nothing, and a criticality set by hand is not lifted.

On a tie, the declared one stays. The finding scores read the retained criticality, and so do the **Criticality** column of :menu[Assets], the dashboards and the dependency graphs. The price does not read the level derived from the business context: the attack run reads the declared criticality, raised by the technical relations when nobody set it by hand.

To read where a criticality comes from, select the information icon beside it, wherever it shows. The **Criticality** dialog sets the levels side by side, each with its **Source**:

- **Retained**: the level the asset reads as, and whether the declared level, the business context or the technical relations give it;
- **Declared**: who set it by hand and when, or the integrations that report it;
- **Derived from its business context**: one row per criterion, with the primary assets and the roles that pass the level;
- **Derived from its technical relations**: **Assigned to**, the user account assigned to the device at its own level, and whether the lift counts.

Its links open the asset's **Business dependencies** and **Access relations** tabs. On the asset's own page, **Derived** beside the criticality warns that the level shown is not the declared one, which the page edits. In the **List view** of the asset's **Business dependencies** tab, the **Support-to-Primary Dependencies** card shows the **Derived criticality** in its header. Its **Passes** column shows what each link passes, criterion by criterion.

::screenshot{id=opencrq-risk-scopes-and-assets-criticality alt="The Criticality dialog of the front-desk workstations: retained Very High from the business context, above the Medium declared by hand. The Guest records pass Very High on confidentiality, Medium on integrity and Not applicable on availability through Reads / renders. No identity is assigned to them."}

:::example[The front-desk workstations of Grand Meridian France]
The business impact analysis of the **Guest records** rates their **Confidentiality** **Very High**, their **Integrity** and **Traceability** **High**, and their **Availability** **Not applicable**: the booking platform carries it. The front-desk workstations, declared **Medium**, **Reads / renders** the guest records.

That role inherits confidentiality, passes integrity and availability one notch lower, and passes nothing of traceability. The link passes **Very High** on confidentiality, **Medium** on integrity and **Not applicable** on availability. The workstations retain **Very High**, from their business context, and their findings are scored at that level. Their page shows **Very High**, marked **Derived**.

The night.audit account, declared **High** with the same role, retains **Very High** too. The head-office VPN gateway keeps its declared **High**: it serves the workstations, not the guest records. The price of Data Breach on Guest Records does not move, since the attack run still reads **Medium** for the workstations.
:::

## Links a dependency rule makes

A dependency rule links supporting assets to a primary asset by what they are, rather than one by one. You write it in :menu[Settings > Engine > Dependency Rules], with **Manage Security**:

- the **Primary asset** it links to, and the roles of the links it makes;
- its **Conditions**: **Category**, **Subcategory**, **Name or hostname**, **Tag** and **Reported by**. A supporting asset matches when it meets every condition set, and a rule needs at least one.

The **Preview** counts the supporting assets a rule would link before you save it. See [Set how OpenCRQ weighs threats, controls and assets](/opencrq/configure/quantification-engine/), and [What a dependency rule reads on a merged asset](/opencrq/concepts/asset-consolidation/#what-a-dependency-rule-reads-on-a-merged-asset).

An enabled rule links the matching assets at once, then whenever a sync or an edit changes what it reads. OpenCRQ writes these links in the background. It removes a link once its asset stops matching or the rule is disabled. When several rules match the same pair, the first rule by name sets the roles. A link a rule made counts like any other: the attack run aims at its supporting asset, and its roles set the **Impact if compromised**.

A link made or removed by hand always wins over a rule:

- A pair you linked by hand stays yours: no rule changes its roles.
- Linking by hand a pair a rule holds makes it yours, with the rule's roles.
- Changing the roles of a rule's link with **Edit** makes it yours too.
- Deleting a rule's link stops the rules from ever linking these two assets again.

The **List view** of a primary asset's **Business dependencies** shows who made each link, in its **Linked by** column: **Manual**, or a chip with the rule's name. The **List view** of a supporting asset's **Business dependencies** tab shows the same column. Deleting a rule deletes its links; the links a person took over stay. A rule's link does not keep an asset that its integrations stopped reporting: see [One asset, one record per source](/opencrq/concepts/asset-consolidation/#one-asset-one-record-per-source).

## What's next

- [How OpenCRQ's objects connect, from a risk scope to its price](/opencrq/concepts/data-model/): the other objects OpenCRQ keeps, and what a change to one reaches.
- [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/) on these primary assets.
- [Set what an attack costs with the financial profile](/opencrq/use/quantify/loss-drivers/).
- [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/).
- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).
