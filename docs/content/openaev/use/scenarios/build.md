---
title: Build a scenario that replays an attack
description: Create a scenario, fill it with injects by hand or with the scenario assistant, aim it at your assets and teams, then launch it or schedule it to follow your posture.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, exercise-planner]
owner: docs-openaev
last_reviewed: 2026-12-01
migrated_from:
  - openaev:/usage/scenario/
---

A scenario is the attack you want to replay, written once: its injects, the techniques they run, the assets and teams they reach, and when. Each launch copies it into a simulation, so the same scenario run every week shows whether your defenses get better or worse. This page creates a scenario, fills it, and launches or schedules it. How scenarios, simulations and injects relate is in [Scenarios and simulations](/openaev/concepts/scenarios-simulations/).

::diagram{id=openaev-scenarios-build-lifecycle}

## Before you start

- Your role has **Manage assessment** to create and change a scenario, and **Launch assessment** to launch it. Scheduling it takes both. **Delete assessment** deletes it, with the articles of its **Media pressure**.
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

The scenario opens, on the scenario assistant when you selected it. A time-based scenario has the tabs **Overview**, **Injects**, **Tests**, **Execution**, **Findings** and **Statistics**, **Lessons learned** when it is enabled, **Graph** when your role has **Access assets**, and **Versions** for a scenario installed from the catalog. The **Findings** tab lists what the injects of all the scenario's simulations found, with the injectors that found each one under **Sources**: see [Review what your injects discovered](/openaev/use/findings/).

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

## Launch or schedule it

- To run it now, click **Launch**, then **Confirm**. OpenAEV creates a simulation from the scenario, starts it and opens it.
- To run it on a schedule, click **Scheduling**. Choose **Once**, **Hourly**, **Daily**, **Weekly** or **Monthly**, then the **Time**, or for **Hourly** the **Interval (hours)** and **At minute**, the **Day of week** or **Week of month** when they apply, a **Start date** and an **End date (optional)**, then **Save**. The dialog sums up the schedule in a sentence. **Only weekday** skips weekends for hourly and daily runs.

A scheduled scenario reads **Scheduled** in its header and in the list. Its header also names the last user who set its schedule, **Scheduled by** and their name: the simulations of the schedule are launched in their name. A scenario that OpenCTI schedules from a security coverage names the account that sent the coverage, until someone sets its schedule by hand. OpenAEV creates each simulation a minute before its time, never before the **Start date**. **Stop** removes the schedule; **Launch now** runs it once more without changing it.

Each simulation is a copy: changing its injects does not change the scenario, and changing the scenario changes only the simulations to come. Each inject keeps its schedule and its **Execution threshold (minutes)**. The teams of the platform and the documents are shared; a team created only for this scenario is copied into each simulation. See [Run a simulation and read its results](/openaev/use/simulations/).

Without the Enterprise Edition, a launch fails when an inject would run through an executor that requires it, such as a third-party EDR.

## Read the overview

The **Overview** shows the results of the latest simulation. Before the first run, it shows sample results, greyed, with **Launch simulation now**.

- **Latest run posture**: a gauge per expectation type, prevention, detection, vulnerability and human response. Its ring splits the expectations into **Success**, **Partial**, **Failed** and **Pending**, and its **Resilience** is the share of successes among all of them, pending ones included, so it matches the green part of the ring. Its number turns green from 75%, amber from 50%, orange from 25%, and red below. While every expectation of a type is still pending, its gauge stays grey: no result yet, not a failure.
- **Posture trend**: the scores of the successive simulations.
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

:menu[Scenarios] counts the **Active** scenarios of the tenant, and shows them as cards, the most recently updated first. A card gives the type, the first domain, the name, the author, the description, the date of the **Last run**, **Never** before the first one, the status and the platforms; its menu offers **Duplicate**, **Export** and **Delete**. **List view** and **Grid view** switch between the cards and a table, and the browser remembers your choice. The table has the columns **Name**, **Author**, **Domains**, **Status**, **Platforms**, **Tags** and **Last run**.

- **Status** reads **Scheduled** for a scenario with a schedule, **Not planned** otherwise. **Last run** is the start of its latest simulation.
- **Domains** are the [security domains](/openaev/concepts/security-domains/) of the actions of its injects.
- **Author** is the person who created, imported or duplicated the scenario. For a scenario OpenCTI creates from a security coverage, it is the account that sent the coverage, the service account of OpenCTI's connector. A scenario from an earlier version may have **No author**.

To find a scenario:

- On the left, tick values under **Domains**, **Platform**, **Type** and **Author**. **Type** is **Time-based** or **Chained**.
- Search by name, or filter on **Category**, **Severity**, **Recurrence**, **Kill chain phase**, **Tags** or **Updated at**. The list keeps your filters for your next visit.
- With the cards, choose **Name** or **Updated** under **Sort by**. With the table, click the **Name** column to sort.
- **Export this list** downloads the scenarios shown as a CSV file.
- In the table, tick scenarios, or the box of the header for all of them, then **Delete** to delete them at once. The boxes show with **Manage assessment**, and the delete needs **Delete assessment**.

::screenshot{id=openaev-scenarios-list alt="The Scenarios page as cards: the Velvet Harbor scenarios and the front-desk phishing, with their domains, their last run and their platforms, and the facets on the left."}

## Duplicate, export and import

The menu of the header offers **Update**, **Duplicate**, **Export** and **Delete**.

- **Export** downloads a `.zip`: the scenario and its injects with their files, and, if you tick them, the **Teams**, the **Persons** and the **Variable values**. The archive is named after the scenario, the time of the export and the options you ticked; the scenario is its `scenario.json`. Variable values can hold the addresses and other values your injects use: tick them only for a file you trust.
- To import it, click **Import a scenario**, the upload icon beside **Export this list** above the scenarios, and choose the `.zip`. It can be an export you unzipped, edited and zipped again with any archive tool: OpenAEV recognizes the scenario, its payloads and its files by their names and content. A file with the same content as a document of your tenant is linked to that document, not stored again. A `.zip` that holds no scenario, simulation or payload is refused. The import finds the persons of the file by their email address: an address no account has creates a person in your tenant. A person of another tenant of the platform joins yours only when you have **Manage teams & persons** in it; otherwise the import leaves that person out.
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
