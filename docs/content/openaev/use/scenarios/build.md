---
title: Build a scenario that replays an attack
description: Create a scenario or install one from the Filigran catalogue, fill it with injects, aim it at your assets and teams, then launch it after its launch check or schedule it.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, exercise-planner]
owner: docs-openaev
last_reviewed: 2026-12-21
migrated_from:
  - openaev:/usage/scenario/
---

A scenario is the attack you want to replay, written once: its injects, the techniques they run, the assets and teams they reach, and when. Each launch copies it into a simulation, so the same scenario run every week shows whether your defenses get better or worse. This page creates a scenario, or installs a ready-made one from the Filigran catalogue, fills it, launches or schedules it, and keeps an installed one up to date with the catalogue. How scenarios, simulations and injects relate is in [Scenarios and simulations](/openaev/concepts/scenarios-simulations/).

::diagram{id=openaev-scenarios-build-lifecycle}

## Before you start

- Your role has **Manage assessment** to create and change a scenario, or to install and update one from the catalogue, and **Launch assessment** to launch it. Scheduling it takes both. **Delete assessment** deletes it, with the articles of its **Media pressure**.
- The assets to attack have an OpenAEV agent or another executor, and belong to asset groups: see [Assets](/openaev/use/targets/assets/). For tabletop and crisis exercises, the teams and persons exist: see [People](/openaev/use/targets/people/).

## Create the scenario

:::steps

1. Open :menu[Scenarios] and click **Create**. The **Create a new scenario** panel opens.
2. Choose the type:
   - **Time-based scenario**: each inject runs at a delay after the start. Use it for an attack replay, a phishing exercise or a crisis timeline.
   - **Chained scenario**: each step starts the next according to the result of the previous one, across a scope of assets. It requires the Enterprise Edition. See [Chain attacks across your network](/openaev/use/attack-chaining/).
3. Under **General**, give a **Name**, the only required field. The other fields describe the scenario and filter the list:

   | Field | Default | Purpose |
   | --- | --- | --- |
   | **Category** | **Attack Scenario** | **Global Crisis**, **Attack Scenario**, **Media Pressure**, **Data Exfiltration**, **Capture The Flag**, **Vulnerability Exploitation**, **Lateral Movement**, **URL Filtering** |
   | **Main focus** | **Incident Response** | The defense the scenario tests: **Endpoint Protection**, **Web Filtering**, **Incident Response**, **Standard Operating Procedures**, **Crisis Communication**, **Strategic Reaction** |
   | **Severity** | **High** | **Low**, **Medium**, **High**, **Critical** |
   | **Default kill chain** | **Automatic** | The kill chain the results are shown on |
   | **Description**, **Tags** | Empty | Tags also apply the [default asset rules](/openaev/configure/asset-rules/) of their tag to the injects |

4. Under **Modules**, turn on **Enable lessons learned** to collect the players' feedback after each run. See [Lessons learned](/openaev/use/components/lessons/).
5. For a time-based scenario, check **Emails & SMS**: **Sender email from**, **Reply to**, the **Messages header** that opens every email and SMS, and the **Messages footer** that follows the body of every email and SMS, `SIMULATION HEADER` and `SIMULATION FOOTER` by default. Empty a field to leave it out of the messages.
6. To build the injects from techniques right away, select the **Scenario assistant** card at the end of the form.
7. Click **Create**.

:::

The scenario opens, on the scenario assistant when you selected it. A time-based scenario has the tabs **Overview**, **Injects**, **Tests**, **Execution**, **Findings** and **Statistics**, **Lessons learned** when it is enabled, **Graph** when your role has **Access assets**, and **Versions** for a scenario installed from the Filigran catalogue. The **Findings** tab lists what the injects of all the scenario's simulations found, with the injectors that found each one under **Sources**: see [Review what your injects discovered](/openaev/use/findings/).

::screenshot{id=openaev-scenarios-create alt="The Create a new scenario panel over the scenarios list, where the three Velvet Harbor scenarios show: the choice between a chained scenario and a time-based scenario."}

## Add the injects

Each inject is one action of the attack: a payload run on endpoints, an email, an SMS, a media article, a manual step. Three ways fill a scenario:

- **By hand**: on the **Injects** tab, click **Create** and pick an action from the Threat Arsenal. See [Injects](/openaev/use/injects/). Under **Execution**, an inject can wait longer, or less, than the platform's time limit for its result, such as a scan of a large network: see [Set how long an inject waits for its result](/openaev/use/injects/#set-how-long-an-inject-waits-for-its-result).
- **With the scenario assistant**, from techniques: below.
- **From a spreadsheet**: see [Import a timeline of injects from a spreadsheet](/openaev/use/scenarios/import/).

### Generate injects from techniques

The scenario assistant creates one or more injects per MITRE ATT&CK technique you select, with actions that fit the platforms and architectures of your targets. It needs actions in the Threat Arsenal linked to the techniques.

:::steps

1. In the header of the scenario, click **Scenario assistant**.
2. Under **Target**, click **Modify assets** or **Modify asset groups** and choose the endpoints to attack.
3. Under **Configuration**, set the **Number of injects by TTP**, from 1 to 5. With more than one, the assistant picks different actions for the same technique.
4. On the matrix, select the techniques. The matrix shows parent techniques only, such as T1566, and each one also matches the actions of its sub-techniques. **With actions** shows only the techniques that have an action; **Search a technique** finds a technique by its ID or name, not a sub-technique.
5. Click **Create injects**, then **Access these injects**.

:::

For each technique, the assistant first looks for an action that runs on every platform, and gives it all your targets. Otherwise, it groups the targets by platform and architecture, and looks for an action that covers them all, then group by group. A technique also matches the actions of its sub-techniques. An endpoint whose platform and architecture has no action gets a placeholder. An asset group gets an action that covers every platform and architecture of its endpoints. When none does, the group gets no inject: at most a placeholder for its most common platform and architecture. Keep one platform and architecture per asset group. The placeholder is disabled, named `[T1078] Placeholder - Windows x86_64`: its description says which payload is missing. Create the payload in the [Threat Arsenal](/openaev/use/threat-arsenal/), then delete the placeholder and generate again.

Each inject the assistant creates keeps the expectations of its action, with the platform's default expiration time for their type rather than the action's own: see [When an expectation expires](/openaev/use/expectations/#when-an-expectation-expires).

:::xtm-one[Find the techniques of a threat report]
With XTM One connected and the Enterprise Edition, **Suggest TTPs with XTM One** in the scenario assistant reads a text you paste, or up to five `.txt` or `.pdf` files, and adds the techniques it finds to your selection. Check them on the matrix before you click **Create injects**. See [XTM One in OpenAEV](/xtm-one/use/in-openaev/).
:::

### Set the teams and variables

For injects that reach people, click **Configuration** in the header. The **Scenario configuration** panel has three tabs: **Teams**, the teams and persons the scenario targets; **Variables**, values that injects reuse; **Media pressure**, the articles injects publish. See [People](/openaev/use/targets/people/) and [Custom variables](/openaev/use/components/variables/).

## Install a scenario from the Filigran catalogue

Filigran publishes ready-to-run scenarios in a catalogue, and a collector of the tenant brings each new release of it to OpenAEV: see [The collectors](/openaev/use/collectors/#the-collectors). The **Available** tab of :menu[Scenarios] lists them, installed or not, as cards or as a table. A card gives the name, the author, the description, the **Version**, the number of **Injects**, the **Published** date and the platforms, with **Installed**, **Update available**, or the integrations it needs that your tenant lacks. The table has the columns **Name**, **Type**, **Category**, **Description**, **Platforms** and **Published**.

- On the left, tick values under **Installation** (**Installed**, **Not installed**, **Update available**), **Type**, **Platform**, **Category** and **Author**. When no scenario matches your filters, **Reset filters** clears them.
- Click a card to read the scenario before you install it: its version, number of injects and date, what is **Missing to run it**, its **Payloads** with their versions, and what is new in its version.
- A scenario installed already offers **Open**, and **Update** when a newer version is out: see [Update or roll back a scenario from the catalogue](#update-or-roll-back-a-scenario-from-the-catalogue).

To install a time-based scenario, your role has **Manage assessment**:

:::steps

1. On its card, click **Install**, or **Launch** to launch it right after, which also takes **Launch assessment**.
2. When the drawer lists missing integrations, enable them, then click **Check again**: the install stays disabled until none is missing.
3. Optionally, add targets: **Assets and asset groups** for the injects that run on endpoints, **Manual targets** for the injects that take addresses, such as `10.0.0.12, 10.20.0.0/24, app.example.com`, and **Teams and players** for the emails, SMS and challenges. They are added to every inject that takes this kind of target, and saved on the installed scenario.
4. Click **Install**, or **Install and launch**.

:::

OpenAEV installs the scenario with its injects and the payload versions they run, and confirms `<name> v<version> installed`. **Install** opens the scenario; **Install and launch** opens its launch check. A scenario installed once is not installed again: its card offers **Open**. An installed scenario names the author the catalogue gives, not you. A chained scenario of the catalogue takes its scope when you install it: see [Install a chained scenario from the catalogue](/openaev/use/attack-chaining/#install-a-chained-scenario-from-the-catalogue).

Two buttons of the tab act on the whole catalogue:

- **Install all**, with **Manage assessment**, installs the latest version of every time-based scenario never installed, and reports `<count> scenarios installed`. It skips the chained scenarios, those that miss an integration, and those you installed then deleted.
- **Auto-install**, with **Manage tenant settings**, installs each new Filigran scenario as soon as it is published. It is on by default. The **History** of a scenario installed this way names **Automatic** as its user.

The catalogue starts empty, with **No catalog scenario yet**, until the collector brings its first release.

## Launch or schedule it

- To run it now, click **Launch**, then **Launch now** in the launch check that opens: see [Check a scenario before it launches](#check-a-scenario-before-it-launches). OpenAEV creates a simulation from the scenario, starts it and opens it.
- To run it on a schedule, click **Scheduling**. Choose **Once**, **Hourly**, **Daily**, **Weekly** or **Monthly**, then the **Time**, or for **Hourly** the **Interval (hours)** and **At minute**, the **Day of week** or **Week of month** when they apply, a **Start date** and an **End date (optional)**, then **Save**. The dialog sums up the schedule in a sentence. **Only weekday** skips weekends for hourly and daily runs.

A scheduled scenario reads **Scheduled** in its header and in the list, and one without a schedule **Not planned**: hover the chip of the header to read the schedule in words. Its header also names the last user who set its schedule, **Scheduled by** and their name: the simulations of the schedule are launched in their name. A scenario that OpenCTI schedules from a security coverage names the account that sent the coverage, until someone sets its schedule by hand. OpenAEV creates each simulation a minute before its time, never before the **Start date**. **Stop** removes the schedule; **Launch now** runs it once more without changing it, after the launch check.

Each simulation is a copy: changing its injects does not change the scenario, and changing the scenario changes only the simulations to come. Each inject keeps its schedule and its **Execution threshold (minutes)**. The teams of the platform and the documents are shared; a team created only for this scenario is copied into each simulation. See [Run a simulation and read its results](/openaev/use/simulations/).

Without the Enterprise Edition, a launch fails when an inject would run through an executor that requires it, such as a third-party EDR.

### Check a scenario before it launches

The launch buttons of a scenario open its launch check: **Launch** in its header (**Normal** for a chained scenario), or **Launch now** when it is scheduled, **Launch simulation now** on its **Overview** before the first run, **Launch** on its card in :menu[Scenarios], and **Install and launch** from the catalogue. The check, titled with the name of the scenario, reads its enabled injects and sums up what it finds: **Ready to launch**, the number of things to fix before the scenario can launch, or the number of checks that may make injects fail.

| What the check finds | Effect on the launch | Fix it with |
| --- | --- | --- |
| Injects with no target, such as **1 inject has no target** | Blocked | **Set targets** |
| An integration the injects need that is not running, or missing on this platform | Blocked: the injects that need it cannot run | **Enable integration**, with **Manage tenant settings** |
| For a chained scenario, a scope that is not ready | Blocked | Its **Scope** tab: see [Check the scope](/openaev/use/attack-chaining/scope/#check-the-scope) |
| Injects that run a revoked payload version, such as **1 inject uses a revoked version** | Allowed, but they will fail | **Open the injects**, then, for each action, a version and **Move to this version**, or remove them |
| A health check of the injects that fails, such as **Agent or executor**, **IMAP** or **Injectors** | Allowed, but injects may fail | The button of the check, such as **Setup an agent** or **Setup SMTP** |

**Set targets** adds targets for this simulation only: the scenario keeps its own. Pick **Assets and asset groups** for the injects that run on endpoints, **Manual targets** for those that take addresses, and **Teams and players** for the emails, SMS and challenges. The list of the injects marks each one **Targeted** or **Missing target**, and the panel's **Launch** stays disabled until every inject that takes a target has one.

After a fix, **Check again** runs the checks again. **Launch now**, or **Launch anyway** when only warnings remain, creates the simulation, starts it and opens it, with `New simulation successfully created and started`; a chained scenario opens on its attack path. A user who cannot change the scenario reads **Only someone who can edit this scenario can fix these**: ask a scenario owner or your administrator, then check again.

Between launches, the header of the scenario shows what the check would find to the users who can change or launch it, such as **1 to fix before launch**, **1 to check before launch** or **1 inject will fail**. Click it to open the check. Nothing shows when the scenario is ready.

::screenshot{id=openaev-scenarios-launch-check alt="The launch check of the scenario Velvet Harbor replay: what it found before the launch, with the buttons to check again, cancel or launch."}

## Read the overview

The **Overview** shows the results of the latest simulation. Before the first run, it shows sample results, greyed, with **Launch simulation now**, which opens the launch check as **Launch** does.

- **Latest run posture**: a gauge per expectation type, prevention, detection, logging, vulnerability and human response. Its ring splits the expectations into **Success**, **Partial**, **Failed** and **Pending**, and its **Resilience** is the share of successes among all of them, pending ones included, so it matches the green part of the ring. Its number turns green from 75%, amber from 50%, orange from 25%, and red below. While every expectation of a type is still pending, its gauge stays grey: no result yet, not a failure.
- **Posture trend**: the scores of the successive simulations, per expectation type.
- **Kill chain results**: the techniques of the scenario on the matrix, colored by their results.
- **Simulations**: every simulation of the scenario, with its status and scores.
- **Information**: the scenario's fields, and **Open in OpenCTI** when the scenario comes from an OpenCTI security coverage.

The **Statistics** tab shows a custom dashboard of the scenario: **Select a dashboard** to choose it, **Change dashboard** to replace it. Choosing one takes the right to change the scenario, such as **Manage assessment**, and **Access dashboards**.

## Trace the runs of a scenario in the graph

The **Graph** tab of a scenario, time-based or chained, draws the scenario linked to the simulations run from it, the latest 50 first. For a scenario with more, **Expand** its node, then **Load more**, to show up to 200. A scenario never launched reads **Nothing to show in the graph yet**. The tab, and the **Explore in graph** button of the header, show when your role has **Access assets**.

::screenshot{id=openaev-scenarios-graph alt="The Graph tab of the scenario Velvet Harbor path - booking web front to database: the scenario linked by Run of to the simulation it launched."}

- Select a node to open its panel: its **Failed expectations** and **Findings** counts, **Open** to go to its page, and **Expand** to add what is linked to it. Double-click a node to expand it too.
- A simulation expands to its injects, and, for a chained run, the steps of its attack path from one asset to the next. An inject expands to the assets and asset groups it targeted, each link colored by the worst result of its expectations there, the findings it produced, and its simulation. Teams and persons are not targets in the graph.
- **Explore in graph**, the graph icon of the header, opens the scenario on the full :menu[Graph] page.

:::example[Follow a run of the booking path to the database server]
After the run of `Velvet Harbor path - booking web front to database`, the validation engineer opens the scenario's **Graph** tab: the scenario sits beside the simulation it launched. They double-click the simulation, then the inject `Export the booking database`: `booking-db-01` joins the graph as its target, its link colored by the result of the prevention and detection expectations, so the engineer sees whether Meridian EDR stopped the export without leaving the scenario.
:::

## Find a scenario in the list

:menu[Scenarios] opens on three counts: the **Active** scenarios of the tenant, the catalogue scenarios **Not installed**, and the installed ones with **Updates available**. Click a count to open its list. The **Active** tab shows your scenarios as cards, the most recently updated first; the **Available** tab shows the catalogue: see [Install a scenario from the Filigran catalogue](#install-a-scenario-from-the-filigran-catalogue). A card gives the type, the first domain, the name, the author, the description, the **Version**, such as `v2`, and the **Source**, **Filigran** for a scenario of the catalogue or **Local**, the date of the **Last run**, **Never** before the first one, the status and the platforms, and **Launch** when your role has **Launch assessment**. An installed scenario with a newer version reads **Update available**, with **Update** for a role with **Manage assessment**; one whose version Filigran revoked reads **Version revoked**. The menu of the card offers **Duplicate**, **Export** and **Delete**, and **Roll back last update** after an update. **List view** and **Grid view** switch between the cards and a table, and the browser remembers your choice. The table has the columns **Name**, **Author**, **Domains**, **Status**, **Platforms**, **Tags** and **Last run**.

- **Status** reads **Scheduled** for a scenario with a schedule, **Not planned** otherwise. **Last run** is the start of its latest simulation.
- **Domains** are the [security domains](/openaev/concepts/security-domains/) of the actions of its injects.
- **Author** is the person who created, imported or duplicated the scenario. For a scenario OpenCTI creates from a security coverage, it is the account that sent the coverage, the service account of OpenCTI's connector. For a scenario installed from the catalogue, it is the author the catalogue names. A scenario from an earlier version may have **No author**.

To find a scenario:

- On the left, tick values under **Domains**, **Platform**, **Type** and **Author**. **Type** is **Time-based** or **Chained**.
- Search by name, or filter on **Category**, **Severity**, **Recurrence**, **Kill chain phase**, **Tags** or **Updated at**. The list keeps your filters for your next visit.
- With the cards, choose **Name** or **Updated** under **Sort by**. With the table, click the **Name** column to sort.
- **Export this list** downloads the scenarios shown as a CSV file.
- In the table, tick scenarios, or the box of the header for all of them, then **Delete** to delete them at once. The boxes show with **Manage assessment**, and the delete needs **Delete assessment**.

::screenshot{id=openaev-scenarios-list alt="The Active tab of the Scenarios page as cards, under the counts of active, not installed and updatable scenarios: the Velvet Harbor scenarios and the front-desk phishing, with their domains, version, source, last run and platforms, their Launch button, and the facets on the left."}

## Update or roll back a scenario from the catalogue

A time-based scenario installed from the Filigran catalogue keeps its versions in its **Versions** tab. A chained one does not move to a newer version yet. The tab has three panels:

- **Versions**: each version of the catalogue, with its **Status**, such as **Current version**, **Latest version**, **Not installed**, **Deprecated**, **Revoked** or **No longer listed**, its **Changelog**, its **Published** date, and the number of **Simulations** run from the current one. A newer version offers **Update**, with **Manage assessment**.
- **Revisions**: a copy of the scenario saved at each change, numbered `#1`, `#2`, with its **Reason**, **Installed**, **Before update** or **Before rollback**, its **Version**, **User** and **Date**. **Roll back to this revision** puts it back.
- **History**: what happened to the scenario, such as **Installed**, **Updated**, **Rolled back**, **Revoked** or **Revocation lifted**, with the **User**, **Automatic** for the catalogue, and the **Date**.

An update, from **Update** on the **Versions** tab or on the card, and a rollback, from **Roll back to this revision** or **Roll back last update** on the card, open a dialog that shows what applying it does before you apply it:

- **What changes**: the version, such as `Version: v1 → v2`, the payload versions installed with it, the changelogs, the injects that **Will be added** or **Will be deleted**, and each field before and after. A version that runs a revoked payload version warns that its injects will fail.
- **What stays**: your own edits, **Kept**, and the **Targets, teams, schedule and tags** of the scenario.
- **What you need to do**: when Filigran changed things you edited, pick the version to keep for each, Filigran's or **Yours**, or **Edit** a value of your own; **Keep all mine** and **Take all** choose for all of them. For an inject Filigran removed and you changed, choose **Delete it** or **Keep it as my own inject**. The dialog also tells you when new injects need targets after the update, and when injects lose a dependency. Otherwise it reads **Nothing to decide before applying.**

**Update**, or **Roll back**, applies it once every conflict has a choice, and confirms `Scenario updated to v<version>.` or `Scenario rolled back.`, with a link to roll back. Every update keeps a revision of the scenario before it: you can roll back later from **Versions**. When someone changed the scenario since the dialog opened, nothing is applied: **Show the latest preview** reloads it.

## Duplicate, export and import

The menu of the header offers **Update**, **Duplicate**, **Export** and **Delete**.

- **Export** downloads a `.zip`: the scenario and its injects with their files, and, if you tick them, the **Teams**, the **Persons** and the **Variable values**. The archive is named after the scenario, the time of the export and the options you ticked; the scenario is its `scenario.json`. Variable values can hold the addresses and other values your injects use: tick them only for a file you trust.
- To import it, click **Import a scenario**, the upload icon beside **Export this list** above the scenarios, and choose the `.zip`. It can be an export you unzipped, edited and zipped again with any archive tool: OpenAEV recognizes the scenario, its payloads and its files by their names and content. A file with the same content as a document of your tenant is linked to that document, not stored again. A `.zip` that holds no scenario, simulation or payload is refused, and so is one past the platform's archive limits, with a message that names the limit: see [OpenAEV refuses an archive import with HTTP 400](/deploy/operate/troubleshoot/#openaev-refuses-an-archive-import-with-http-400). Each node imports 2 archives at once by default: one more is refused at once with `Too many archive imports are running`, and you import it again a moment later. The import finds the persons of the file by their email address: an address no account has creates a person in your tenant. A person of another tenant of the platform joins yours only when you have **Manage teams & persons** in it; otherwise the import leaves that person out.
- **Import from Hub**, beside **Create** at the top of :menu[Scenarios], opens the scenario library of XTM Hub when the platform is registered with it: deploy a scenario from XTM Hub and it appears in your list. See [Connect to XTM Hub](/openaev/administer/xtm-hub/).

:::example[Replay Velvet Harbor on the front desks every week]
The validation engineer of Grand Meridian Hotels wants to know each week whether Meridian EDR still stops what Velvet Harbor did on the night of 9 January 2026: a fake booking request opened at the front desk, a PowerShell loader, the shared `night.audit` account, and guest records copied from the booking database server.

| Where | Value |
| --- | --- |
| Type | **Time-based scenario** |
| **Name** | `Velvet Harbor replay` |
| **Category**, **Main focus**, **Severity** | **Attack Scenario**, **Endpoint Protection**, **High** |
| **Tags** | `velvet-harbor` |
| **Scenario assistant**, **Asset groups** | `Front desk workstations`: the five Windows x86_64 workstations of the French and Spanish hotels |
| **Number of injects by TTP** | 1 |
| Techniques | Phishing (T1566), Command and Scripting Interpreter (T1059), Valid Accounts (T1078), Data from Local System (T1005), Application Layer Protocol (T1071): their sub-technique actions, such as a spearphishing attachment or a PowerShell loader, match them |
| **Scheduling** | **Weekly**, **Day of week** Wednesday, **Time** 06:00, from 14 January 2026 |

The assistant creates four injects and one placeholder, `[T1078] Placeholder - Windows x86_64`: no action of the arsenal signs in with a valid account on Windows. Every Wednesday morning, a simulation runs the four techniques on the workstations, and the **Posture trend** shows whether Meridian EDR prevented and detected them.
:::

## What's next

- [Run a simulation and read its results](/openaev/use/simulations/).
- [Check one attack technique with an atomic test](/openaev/use/atomic-testing/), to try an action before you add it.
- [Turn an OpenCTI security coverage into a scenario](/openaev/use/scenarios/from-opencti/), to let the threat intelligence build the scenario.
- [Import a timeline of injects from a spreadsheet](/openaev/use/scenarios/import/).
