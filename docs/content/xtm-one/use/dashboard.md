---
title: Read the home dashboard
description: Read the exposure posture on the XTM One home dashboard, the stages, your briefing, what to act on first, the cases and what agents did. Set its context, switch vertical and arrange its widgets.
doc_type: how-to
products: [xtm-one, opencti, openaev]
personas: [executive, soc-manager, cti-lead]
owner: docs-xtm-one
last_reviewed: 2026-12-31
migrated_from:
  - xtm-one:/usage/home-dashboard/
---

The home dashboard of XTM One, the **CTEM Command Center**, opens from :menu[Home] at the top of the left navigation, unless you chose a custom dashboard as your home with **Use as my dashboard**. It says at a glance how exposed the organization is across the XTM platform. It also says what to act on first, and what the AI agents already did about it. It scores each stage of continuous threat exposure management (CTEM), from the attack surface in scope to the fixes, from what OpenCTI and OpenAEV hold. It averages them into one exposure posture out of 100, read twice: as measured from the data, and in your organization context. This page reads each part, top to bottom, and arranges the dashboard your way. How OpenCRQ opens the same command center is in [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/).

::diagram{id=xtm-one-dashboard-posture}

## What you see depends on the platform

| Platform state | The dashboard shows |
| --- | --- |
| No OpenCTI or OpenAEV instance connected yet | A welcome page with **Connect OpenCTI** and **Connect OpenAEV**. An administrator connects them once, with a registration token: see [Set up the platform in Settings](/xtm-one/administer/settings/) |
| Community Edition, a platform connected | A one-time presentation of what the Enterprise Edition adds, then the command center with its figures, without AI: see [When AI cannot run](#when-ai-cannot-run) |
| With a license, a platform connected :ee[] | The full command center, with your briefing, the assessment of each stage and the work of your agents |
| AI switched off by an administrator | A page that says so: see [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/) |

The top of the command center says which edition the platform runs, and each part says which connected module its figures come from. A part whose module is not connected shows no figure, and a button to connect it, such as **Connect OpenAEV**.

Above it, notices say what waits for a person, and go away once it is done:

- the work items waiting for you, with their exact count. The notice lists the three waiting longest, one line each: the question the item asks, or its title, then the agent that owns it and the time since its last activity. Click a line to open its item and answer it there. **Review** opens the **Waiting for me** view of :menu[Work > Tasks], which lists every item the notice counts;
- a missing default model or AI provider, with **Configure** or **Configure AI Models** for an administrator;
- knowledge base documents that failed to index, or that are being indexed again, with **View Docs**;
- the agents you may edit that hold a deprecated handover: a handover to an agent they no longer reach stays inactive until that agent is shared back. The notice names up to five agents, each linking to its page; **Review** opens the agent when there is one;
- for an administrator, the critical findings open in Platform Health, naming the most recent: **Review** opens Platform Health;
- an integration of yours that shares your personal OAuth credentials: **Stop sharing** opens it, and its cross, **Keep sharing**, closes the notice on every device;
- in the Community Edition, **AI is not activated - this deployment runs Community Edition**, with **Start free trial**, **Contact sales** and, for an administrator, **Activate**. Its cross closes it for good, on every device.

The command center reads CTEM data: it shows to administrators and to the members of a group whose role carries a CTEM capability, such as **View CTEM signals**. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).

An XTM One administrator gets **Set up the CTEM loop** next to **Start chatting** while no CTEM work runs: neither the CTEM loop fleet nor a fleet the page shows has an automation on. The Community Edition leaves it out, since the same place offers **Start free trial** and **Activate License**; the setup stays on the page of the CTEM loop fleet. It opens the guided setup, from the organization profile to the first case: see [Set up the CTEM loop](/xtm-one/build/fleets/#set-up-the-ctem-loop). Its cross hides it from the command center for good, on every device; the setup stays on the page of the CTEM loop fleet.

An administrator also reads what the scores in your organization context still lack. The notice asks only for a field that is empty and would change a score: a stage that reads it has a measured score, and the module it comes from is connected. With one field missing, the notice is that field, with what it changes and its link:

| Notice | What it changes | Link |
| --- | --- | --- |
| **Your inventory has no software yet** | Known-exploited vulnerabilities are not matched to what you run, and the scores in your context are lower | **Add software**, or **Connect an inventory source** while no source fills the inventory: it opens the **Configuration** page of :menu[CTEM > Inventory] |
| **No primary asset is declared yet** | The scores cannot reflect what matters most to your business | **Add primary assets** |
| **Your sector is not set** | **Scoping** and **Discovery** are scored without your industry | **Set your sector** |
| **Your regions of operation are not set** | **Scoping** and **Discovery** are scored without the countries where you operate | **Set your regions** |
| **No priority intelligence requirement is followed** | **Discovery** and **Prioritization** are scored without the threats you want to follow. Asked only while OpenCTI is connected | **Choose requirements** |

With several fields missing, the notice reads **Tailor the scores to your organization**, and lists one line per field with its link. The same notice shows on the page of a stage, for the fields that stage reads, and on the full briefing. Other users never see it. **Dismiss until something else is missing** closes it on every page and every device: it comes back only when a field it did not ask for goes missing.

### When AI cannot run

In the Community Edition, while no default model is configured, or with AI switched off for your group, the command center keeps its exposure figures and leaves out what needs AI. With AI off for your group, :menu[Home] shows a page that says so; the command center, opened from **Open the dashboard** in the command palette, says "AI is disabled for your group. Ask an administrator if you need it."

- Where **Start chatting** would be, the way forward shows. In the Community Edition, an administrator reads why, with **Start free trial** and **Activate License**. While no default model is set, an administrator gets only **Configure a model**. Anyone else reads whom to ask, such as "Ask your administrator to activate a license."
- The posture line leaves out the agents watching. **Exposure briefing** keeps its greyed sample, and the **AI assessment** of each stage page shows the same sentence.
- **Act now** leaves out the rows that lead to the chat. The row of a gap in detection coverage opens the **Discovery** stage.
- **Add a widget** offers two exposure figures of the vertical in place of **Agents** and **Agentic executions**: **Critical CVEs** and **ATT&CK exercised** for **Cyber**, **Channels monitored** and **Open incidents** for **FIMI**, **Leaked credentials** and **Containment** for **Fraud**.

## Read the exposure posture

The **Posture overview** at the top gives the exposure posture out of 100, across how many CTEM stages. It also counts the agents watching and running, and the known-exploited exposures. A row of figures follows:

| Figure | What it gives |
| --- | --- |
| **Exposure posture** | The measured score, its band, and its change since the start of the period. Click it to read how it is computed |
| **Organization** | The score in your organization context, and its band. Without a context, it says "No organization context" |
| **Top risk** | In **Cyber**, the known-exploited exposures, those of your software when :menu[CTEM > Inventory] lists some, and their change. Click it to open the **Prioritization** stage. Without OpenCTI, it offers **Connect OpenCTI** |

Click the posture, in its ring or in the row, to read **How the Exposure Posture is computed**. The posture is two weighted averages of the five stage scores, one per reading:

- **Measured** reads the data of the connected modules alone.
- **In your context** weighs each measured score by how much of the organization context is filled in: 40%, plus 60% of the share filled in. For **Prioritization**, it also counts the known-exploited vulnerabilities of your software.

Each average is renormalized over the stages that have a score, so a stage with no connected module never lowers it. The weights depend on the vertical. Without an organization context, the dialog says to add it in Settings. Both scores read on one scale: under 40 is critical, then at risk, fair, good, and strong from 90. In a narrow overview, the score becomes a chip that opens the same dialog.

A stage whose score rests on OpenAEV simulations has no score until a simulation gives it a result. In **Cyber**, it can be **Discovery**, **Validation** or **Remediation**; in **Fraud**, **Validation**. Such a stage never lowers the posture either, and the dialog names it after **Not measured**. A simulation that ran and blocked nothing is a result: its stage scores 0. Until then, the column of the stage says what is missing: see [Read the stages](#read-the-stages).

The exposure data is collected once a day. **Last synced** says when, and when the next sync comes; **Syncing...** shows while the posture is computed again. **Force sync** fetches it again now, for you. **Start chatting** opens the chat. Under it, the pills of OpenCTI, OpenAEV, OpenCRQ and the XTM Hub give the edition, health and version of each; click one to open it. A module not connected yet, OpenCRQ included, shows **Connect OpenCRQ** or the like, which opens the steps to connect it.

## Set the context of the dashboard

The **Context** row, above the overview, sets what every widget reads:

- **Framework**, when the validation data of OpenAEV carries attack frameworks. The one with the most data is the default, marked **Most data**; each other one gives its technique count, or "no data". The **Validation** stage opens its matrix on it.
- **Period**: **Last 7 days**, **Last 30 days**, the default, or **Last 90 days**.

When some widgets keep a period of their own, a chip says how many: hover it to read which. **Reset** puts the default context back. The context is saved with your layout of the vertical. When the framework you saved has no data any more, a line says the one with the most data is shown instead. Once the organization context is complete, the row ends with "Scored against your organization context."

## Read the stages

**Exposure lifecycle**, under the number tiles, gives one column per stage, **Scoping**, **Discovery**, **Prioritization**, **Validation** and **Remediation**, and says how many stages are covered. Each column shows:

- two rings, the outer one for the **Measured** score and the inner one for the score **In your context**, each with its figure;
- the band, and the change over 30 days, such as "+4 / 30 d";
- the stage's key figure as a bar, with its change: breadth of the scope, detection coverage, critical exposures, attacks prevented, or fixes closed;
- a trend line over 30 days, once the stage holds two scores, and a dot when a recommended action for the stage waits;
- the open cases of the stage, and how many wait for a person, such as "3 open cases, 1 waiting": click the line to open them.

Hover a column to read every figure. A stage with no connected module gives a link such as **Connect OpenCTI**, or says **No data**. A stage with too little data says **Not enough data to score**. A stage that waits for a result of OpenAEV simulations has no score and is not counted as covered. Its column says why, with a link that opens the simulations in OpenAEV:

| The column says | When | Link |
| --- | --- | --- |
| **Not measured** | No simulation has finished yet | **Run a first simulation** |
| **Not measured** | Simulations have finished, none with a prevention or detection result yet. Or OpenAEV did not answer when its simulations were read | **Open the simulations** |
| **No result in this period** | No simulation has finished in the last 90 days | **Run a simulation** |

A stage measured without an organization context reads "No organization context" in place of its score in your context. A spinner shows while the posture or the stage's assessment is computed again. **Export CSV** downloads the posture, the stages and their figures as a CSV file, once the posture is computed from a connected instance. When the known-exploited count of your software is computed, the file also gives **Known-exploited in your software** and the products affected.

A stage nobody tested used to score 0. When this change of scoring moved your scores, a line beside the key of the rings reads "Scoring changed on" and its day, while the last 30 days hold that day. Hover it to read what changed. The changes of the posture and of the stages are read from that day on, never across it. The earlier scores stay in the history of each stage page.

Click a column to open the stage's page. Its header gives the **Stage score** and the score in your **Organization** context, with **Back to Command Center**. A stage waiting for a simulation result reads the state of its column instead. A frame under the header says why, with the same link to the simulations. Its figures from OpenAEV read "Not measured yet", followed by their names. **History** draws the scores over **30 days** or **90 days**. A dashed line marks the day the scoring changed, when it moved the stage: the values before and after it are not comparable. The **AI assessment** is the stage analyst agent's reading of the stage. When AI can run, it is written again on your visit once it is more than 7 days old, marked **Out of date** meanwhile. Opening the dashboard does the same for every covered stage. **Refresh** writes it now, and **Follow up in chat** continues it in a conversation. An agent may ask a stage analyst a single question, such as whether a source lists a device. That answer goes back to the agent only, and the stage keeps its latest assessment. The stage analysts are members of the CTEM loop fleet: while that fleet is paused, or the stage's analyst agent is turned off, the assessment is not written again, and the one on screen stays.

When a case of a CTEM fleet closes, the CTEM loop fleet writes again the assessment of each stage the case changed, at most once an hour per stage:

- a new or re-scored exposure changes **Discovery** and **Prioritization**, and a new asset changes **Scoping**;
- a test run changes **Validation**, and a fix, a ticket or a rule deployed changes **Remediation**.

The analyst of each of these stages reads the case itself first, and states it as of that read. What the case records, such as a run or a decision, wins over what they were told of it.

The stage assessments and the briefing name a case by its title, never by an internal id. An id an analyst still writes reads as the title of its case when you may read the CTEM cases; otherwise it is removed from the sentence.

A refresh of the stage assessment can fail on your access to a module: OpenCTI or OpenAEV refused your account while it read the stage, and it could not score it. The stage page then keeps the earlier assessment, without **Out of date**, and a line above it says why:

- your account lacks a permission in the module named, when the module answered that the action is forbidden: ask an administrator of that module;
- sign in to the module named once, then regenerate, when the module did not accept your account at all.

A stage card added with **Add a widget** says the same in a shorter line, such as "Last refresh failed: sign in to OpenAEV once, then regenerate."

The last column, **Governance & Risk**, sets your exposure posture against its target. It gives the two scores of the posture, measured and in your organization context, their change, and the posture target of the organization profile, or "No posture target yet". Once an OpenCRQ instance is registered, **Open in OpenCRQ** opens it, for the risk priced in money. While the posture has a measured score but none in your organization context, the column reads "No organization context" instead. Click the column to open the **Governance & Risk** page: see [Follow your exposure posture against its target](/xtm-one/use/governance/). The **Governance & Risk** card that **Add a widget** offers on its own gives **Open Governance & Risk**, and **Open in OpenCRQ**, or **Connect OpenCRQ** while no OpenCRQ instance is registered.

## Read your briefing :ee[]

Without a license, the widget keeps a greyed sample, and the scores, the funnel and **Act now** still tell you where you stand. **Exposure briefing** is written for you by the **Exposure Briefing Analyst** agent, scoped to what you can see in OpenCTI and OpenAEV. When AI can run, it is written again when you open the dashboard and yours is more than a day old. Its byline gives its agent and its age. **Out of date** marks it while the new one is written, and it stays on screen meanwhile. It gives:

- a headline, a summary and a **Cross-product insight**;
- the top three **Key findings**, each with its source and its action: **OpenCTI**, **OpenAEV**, **Correlated** or **CTEM case**;
- the top three **Next steps**, by priority: **Follow up in chat** hands a step to the analyst agent, in a conversation;
- the **Recommended focus**.

**Show more** draws every finding and step. The refresh button, **Generate my briefing**, writes yours now; **View full briefing** opens it on its own page, with **Refresh** and **Back to Command Center**. Until your first briefing is written, the widget shows a greyed sample marked **Sample**.

The **Exposure Briefing Analyst** is a member of the CTEM loop fleet. While an administrator has paused that fleet, or turned the agent off, no new briefing is written, neither on your visit nor with **Generate my briefing**: the briefing on screen stays as it is, and no error shows. **Resume**, on the fleet's page, lets it write again: see [Run agents as a team with fleets](/xtm-one/build/fleets/#switch-its-automations-on).

The analyst also reads the open cases you can see, the highest priority first, with the validations of up to five of them. A conclusive validation of a case outweighs the OpenAEV expectation score of the same simulation or asset. When OpenAEV scored a check as a success and a case citing that simulation holds a failed validation, the briefing reports the exposure the case recorded. It adds a **CTEM case** finding that names the conflict and links to the case. When a source cannot be read, the summary ends by naming it, and a finding of an earlier briefing from that source reads "not re-checked". A module that refused your account, with a 401 or a 403 answer, counts as a source not read: the briefing never claims it read that module in full.

The briefing's figures are yours, read with your own accounts in OpenCTI and OpenAEV. An empty read says what you can see, such as "no scenarios visible to you", never that the organization has none, and the briefing recommends no "first" scenario from it. The case figures come from a view of the cases that XTM One keeps for each reader:

- When that view is out of date or partial, the briefing names the CTEM cases among the sources it could not read, with the view's age, such as "case view 58 hours old".
- A case it cites is then read again, or its figures read "as of 58 hours ago". A partial count reads as a minimum.
- XTM One never hands the analyst a view of the cases older than an hour: past that, it waits a moment for a new view, else gives a partial count that leaves out the cases it could not judge.

While the organization profile was never saved, your briefing says **This briefing is generic**: "No organization context is set, so the analyst cannot rank findings by your sector, regions, primary assets or software." An administrator fills the fields the notice of the dashboard names, then generates the briefing again. See [Set up the platform in Settings](/xtm-one/administer/settings/#organization).

## Act on what comes first

**Act now** ranks what to do, the most urgent first, and marks the first row **Do first**. Under its title, each row says why it is there, and gives its priority. The queue holds:

- the work items waiting for you, and the runs waiting for your approval;
- the open cases of the CTEM loop, P1 first, up to five, and each case a fleet is working on, naming the fleet;
- what the connected modules found, one row per stage: known-exploited exposures to triage, failed OpenAEV expectations, a stage with a connected module but no data, a gap in detection coverage. One row gathers the stages waiting for a simulation result;
- the modules to connect and, for administrators while fewer than four integrations are connected, **Wire in your security stack**.

A bar above the rows splits the queue by source, each with its count: **Posture** (the cases count here too), Blind spots (the stages to connect), **Setup**, Waiting for you, and **Fleet working** while a fleet works on a case. A dot of its source's color leads each row. **Refreshing...** shows in the header while the posture or the stage assessments are computed again. When failed expectations of several types share the same count, their row names the types in one phrase.

The button of a row opens what to act on: the waiting work items, the executions, the page of its stage, or the connection steps. **Triage**, on the known-exploited row, opens the **Prioritization** stage, beside the top exposures. **Review**, on a failed expectation, opens the **Validation** stage, with the failed expectations per type and their simulations. The row of the stages waiting for a simulation result is titled by what to do, such as **Run a first simulation**. Its reason names the stages, such as "Validation: no score until a simulation gives a result", and its **Review** opens the **Validation** stage. Three rows show; **Show all** opens the others. The queue leaves the briefing's next steps to the briefing. With nothing to act on, it says "No recommended action yet".

When the **Software** tab of :menu[CTEM > Inventory] lists software, the known-exploited row counts only the known-exploited vulnerabilities of the listed software that OpenCTI knows: when OpenCTI knows none of it, the count is 0 and the row does not show. Its reason names up to three products of your software that OpenCTI knows, in the order of the list. With no software listed, it counts every known-exploited vulnerability in OpenCTI.

**Ask AI**, on the rows of what the connected modules found and on the setup rows, opens the chat with the row in the composer. The message gives the row's title, why it is there, its stage, and asks the agent for step-by-step guidance. Read it, then send it yourself. **Ask AI** is not offered when AI cannot run.

While none of these rows is tailored to the organization profile, **These actions are generic** says "They come from module-wide figures, not from your organization context." The notice above the dashboard tells an administrator which field to fill.

## Follow the funnel and the cases

**Exposure funnel**, right under the overview, follows the signals of the CTEM loop that you can see down to the cases open on them. Its four stages each hold part of the one before:

| Stage | What it counts |
| --- | --- |
| **Signals** | Every signal the loop received |
| **In scope** | The signals the scope gate kept for your organization: unmatched, on the watchlist, confirmed or in a case. The new and discarded signals drop, as "new or out of scope" |
| **Validated** | The signals confirmed as a real exposure, confirmed or in a case. The others drop, as "to validate or on the watchlist" |
| **In an open case** | The signals of a case still worked. The confirmed signals with no case yet and those of a closed case drop, as "confirmed, no open case" |

The "i" beside the title, **How the exposure funnel is counted**, gives these definitions. **By source**, the default, **By lens** and **By signal type** split the band of the funnel by the source, the lens or the signal type of the signals: hover a band to read its count. Click a stage to open :menu[CTEM > Signals] on the signals it counts. The funnel ends on the **Open cases**, split into those **Waiting for decision** and those in work, with the closed cases beside: these count cases, not signals, since several signals share one case. Click one to open the list of cases. With no signal yet, the funnel keeps its stages, each at 0, around a dashed outline, and its header reads **No signal yet** with **Connect a signal source**, which opens the **Sources** tab of **Signals configuration**. See [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/).

**Number tiles**, under the briefing, gives four figures, each with its context. **New signals in scope (72 h)** and **Cases resolved since yesterday** also give their change against the period before. Click a tile to open the list it counts:

| Tile | What it counts |
| --- | --- |
| **Waiting for your decision** | The open cases waiting for a decision |
| **Cases past their SLA** | The open cases past their SLA, out of every open case |
| **New signals in scope (72 h)** | The signals recorded in the last 72 hours and kept in scope, out of every signal received in 72 hours. It opens **Signals** on these signals |
| **Cases resolved since yesterday** | The cases resolved since yesterday, with the count of the last days |

The figures come from the cases and from the signal counts. Through the API, `GET /api/v1/ctem-signals/counts` counts the signals you can see, grouped by the dimensions you name in `group_by`, from the time you set in `recorded_since`.

**Prioritization funnel**, which **Add a widget** offers, narrows the vulnerabilities OpenCTI knows down to the cases open on them, one layer at a time. The layers go from the known vulnerabilities to those relevant to you, exploitable, exposed, with a business impact, and left after your policy. Each layer gives its count: click it to open its list in OpenCTI, or the cases. **Exposed** keeps the vulnerabilities found on an asset not proven unreachable, by an OpenAEV finding or by the software the asset runs, when that software is listed in the **Software** tab of :menu[CTEM > Inventory]. Hover it to read what each source found, such as "Found by: OpenAEV findings: 3, Software inventory: 10".

**After policy** applies the rules of your saved prioritization policy: the CVSS and EPSS minimums, the severity minimum, and the product and asset group exclusions. It also applies the risks accepted everywhere, and the criticality rule on the assets that support a primary asset. A saved policy always holds a severity minimum, high unless you change it. The rules that weigh a signal and its asset apply only when a case opens: internet exposure, a required risk scenario, tag exclusions, and criticality without a primary asset link. Hover the layer to read both lists, such as "2 policy rules applied: CVSS minimum and Accepted risks. Applied when a case opens, not in this count: Criticality."

A layer not configured yet is left out of the widget and counted under it, such as "2 layers not configured". On the **Prioritization** stage, it says **Not configured**, and its link opens the tab and card that set it:

| Link | Opens |
| --- | --- |
| **Add your software** (relevant to you, and the cases) | The **Software** tab of :menu[CTEM > Inventory] |
| **Add your assets and exposure** (exposed) | The **Assets** tab of :menu[CTEM > Inventory] |
| **Map primary assets to assets** (business impact) | The **Business** tab of :menu[CTEM > Inventory], on **Primary assets and business services** |
| **Set a prioritization policy** (after policy) | The **Exposure policy** tab of the **Configuration** of :menu[CTEM > Cases], on **Prioritization policy** |

On the stage, the "i" next to a layer with no count says why, such as "OpenCTI did not answer this count at the last read. It is read again at the next refresh." The count of vulnerabilities that need action, above the funnel, is never lower than what the open cases carry, even when a layer could not be read.

The widget ends with the open cases, then **In a case**: the vulnerabilities an open case carries, and how many cases were resolved in the last 30 days. Both open the list of cases. **Open Prioritization** opens the stage. Without OpenCTI, the widget shows a sample.

**Cases** counts the cases you can see, one row per status, the **Open cases** then the **Closed cases**, each with its count and a thin bar of its share of every case. Click a status to open the list of cases on it; **Open Cases** opens them all. To work on them, see [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/). Under the rows, a link opens the case that waits longest for a decision, such as "Waiting for a decision: 3, oldest 2 d". Two more links count the overdue cases and the accepted risks that expire within 14 days, each opening the list on them. A case is overdue past the earlier of its running service level agreement (SLA) and the due date chosen for it. The provisional SLA of a case not yet proven never makes it overdue. With no case yet, every status reads 0: the **Exposure funnel** says how signals come in.

## Read the coverage and the stats

**Stats and coverage** groups three tiles. **Change over the period** follows the period of the context, or the widget's own:

| Tile | What it gives |
| --- | --- |
| **Score by week** | A heat map of the five stages over the last 8 weeks: each cell is the week's mean score, in the color of its band. Hover a cell to read it; click a stage to open it |
| **Change over the period** | One bar per stage, green when its score went up and red when it went down, with the change at its end |
| **Findings** | The three headline figures of the vertical, each with its trend over 30 days. For **Cyber**: **Known-exploited** (actively exploited vulnerabilities, KEV), **Detection coverage** (the share of ATT&CK techniques with a detection) and **Validation success** (prevention and detection in OpenAEV). **Known-exploited** counts those of your software when :menu[CTEM > Inventory] lists some. A large figure is rounded, such as 1.3K: hover it for the exact one. Click a figure to open the page of its stage |

In **Cyber**, while **Known-exploited** is not tailored to your software, **These figures are module-wide** says it counts every such vulnerability in OpenCTI. **Your inventory has no software yet**, in the notice above the dashboard, tells an administrator how to tailor it.

## See what was done for you

**Done for you** places what ran over the last **7 days** or **30 days** on a timeline, one lane per source:

| Lane | What it holds |
| --- | --- |
| **Modules** | The events of the connected modules, such as a sync or a registration |
| **Automations** | The runs of the agents' assignments, and the digests |
| **Fleets** :ee[] | The runs of the fleets, only when a fleet ran in the period |
| **Outcomes** | What a run produced: the actions it took, a digest published |

Hover the point of a run to read its agent and its outcome, such as "Run outcome: incomplete" for a run a limit stopped before its work was done. The actions such a run took still show in **Outcomes**. Click the point of a run, or of what it produced, to open the run; a point of **Modules** gives its details on hover. When a lane holds more than three points on one day, they become a count: click it to list them, then **Open run** on one. **All executions** opens every run: see [Review what agents did](/xtm-one/use/work-history/).

**Fleets**, at the bottom, follows the fleets, teams of AI agents: how many show, their runs over 7 days and the share that succeeded. A fleet that is on gets a tile:

- its agents, and its health, such as **Healthy**, **Idle**, or an agent failing;
- its **Automations** on, its **Success rate** over 7 days and its **Open work items**;
- its runs of each of the last 7 days, succeeded and failed, then its last run.

Click the name of a fleet to open it. A fleet that is off is listed under the tiles: an administrator gets **Set up**, or **Resume** on a fleet marked **Paused**. The eye of a fleet hides it from the page. **Choose fleets** picks the fleets the page shows, the built-in ones first, marked **Built-in**; **Restore the built-in fleets** puts them back. Your choice is saved to your profile. **View all fleets** opens them all. With no fleet on the platform, the row says **No fleet yet**. While every CTEM fleet is off, **Add agentic work to this page** says what each fleet would add, and about how many runs a month it would take. An administrator clicks **Set up** to open the fleet: nothing runs until it is turned on there (see [Run agents as a team with fleets](/xtm-one/build/fleets/#switch-its-automations-on)). Close the invitation to keep a single sentence instead. In Community Edition, the row says "Fleets run with Enterprise Edition".

## Switch the vertical

The switcher at the top right moves the whole dashboard between three verticals: **Cyber** (the default), **FIMI** (foreign information manipulation and interference, disinformation) and **Fraud**. Each vertical has its own headline figures, weights and assessments: a **Fraud** view counts phishing assets, not known-exploited vulnerabilities. Your choice is kept for your next visit.

## Arrange the dashboard

:::steps
1. Click **Customize**, next to the vertical switcher. The widgets stay on screen, framed, and a bar lists what you can do.
2. Drag a widget to move it; drag its bottom right corner to resize it. A smaller widget shows fewer details, the most important ones staying.
3. Click the cross of a widget to remove it. **Add a widget** lists the widgets not shown: the ones you removed, and the ones the default layout leaves out.
4. To give **Posture overview**, **Stats and coverage**, **Exposure stats** or **Value band** a period of its own, click its gear. Choose its **Period**, then **Save**. The widget then shows **Overridden**.
5. Click **Done**. While you customize, the widgets open nothing.

::screenshot{id=xtm-one-dashboard-command-center alt="The CTEM Command Center of the Cyber vertical greeting Hélène. Above it, the Context row with the period, then Customize and the Cyber and FIMI switcher. The overview gives the exposure posture out of 100 and the CTEM stages it covers, the agents watching, Start chatting, the Exposure posture, Organization and Top risk figures, and OpenCTI, OpenAEV and OpenCRQ with their versions. The Exposure funnel starts below."}
:::

Each change is saved to your profile at once, so the dashboard looks the same on every device. Each vertical keeps its own layout, and your layout changes nobody else's. **Reset to default** puts the default layout back. In a narrow window, the widgets stack in the order of your layout. A layout you saved before a widget existed stays as it is: **Add a widget** offers the new ones, such as **Exposure funnel** and **Number tiles**.

While you customize, each widget shows its name. Three differ from their title: the stage columns are **Lifecycle band**, the four figures are **Number tiles**, and the fleets are **Fleets row**. **Add a widget** also offers the widgets the default layout leaves out:

- the widgets the exposure funnel replaced on the default layout: **Prioritization funnel**, **Stats and coverage**, **Done for you** and **Fleets row**;
- the single figures: **Exposure posture**, the three headline figures of the vertical, **Agents**, **Agentic executions** and **Value band**;
- the stage cards: **Exposure lifecycle**, one card per stage and **Governance & Risk**, each stage card with its **AI assessment**;
- the lists: **Recommended actions**, **Live Activity**, **Latest Results & Digests**, **Fleet activity** and **Fleet timeline**;
- the tiles on their own: **Coverage** and **Exposure stats**.

:::example[Hélène's Monday look at Grand Meridian's exposure]
On Monday 13 April 2026, Hélène Marchetti, CISO of Grand Meridian Hotels, opens `https://xtm-one.grand-meridian.example` before the crisis cell's meeting. OpenCTI and OpenAEV are connected, the vertical is **Cyber**. She reads:

| Where | What she checks |
| --- | --- |
| **Posture overview** | The exposure posture across 5 of 5 CTEM stages, and the **Organization** score in Grand Meridian's context |
| **Exposure lifecycle** | The **Validation** column: whether the weekly Velvet Harbor replay in OpenAEV scores better than 30 days ago |
| **Exposure briefing** | **Recommended focus**: the PowerShell loader still undetected on two front-desk workstations |
| **Act now** | The **Do first** row, which she sends to Julien Bernard's SOC |
| **Exposure funnel** | **By source**, how many OpenCTI signals reached **In an open case**, and the **Open cases** waiting for a decision |

She clicks **Customize**, moves **Act now** above **Exposure funnel**, and adds **Done for you** with **Add a widget**: her dashboard now opens on what to do, then on the cases, on her laptop and her phone.
:::

## What's next

- [Review what agents did](/xtm-one/use/work-history/), behind **All executions**.
- [Get answers from an agent in the chat](/xtm-one/use/chat/), behind **Start chatting** and **Follow up in chat**.
- [XTM One in OpenCTI](/xtm-one/use/in-opencti/) and [XTM One in OpenAEV](/xtm-one/use/in-openaev/), for the modules the posture is computed from.
