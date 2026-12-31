---
title: Run agents as a team with fleets
description: Group XTM One agents into a fleet that works in one workspace, read its page, switch its automations on or pause them, choose what waits for a person, transfer, export or import it.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
edition: ee
ee_adds: "Several agents share a job and hand work to each other, and you choose which of their actions wait for a person."
---

A fleet is a team of agents. Its agents hand work to each other, and it works in one workspace, which keeps everything they produce. This page creates a fleet from agents you built, reads what its page shows, switches its automations on, and chooses which of its actions wait for a person's approval. The platform also ships ready-made fleets: you turn them on the same way.

::screenshot{id=xtm-one-build-fleets-list alt="The Fleets page of Sophie Laurent on All: Create with a prompt, Import and New fleet at the top right, the search, the Mine, Company, Shared and All segments, filters and sort above the cards, and one card per fleet: the built-in CTEM loop and Platform Health, and her Velvet Harbor response."}

## Before you start

- The platform runs the Enterprise Edition. Otherwise **Fleets** only says that fleets need the agentic AI license.
- AI is switched on, for the fleet's agents to run. With AI off, you still open and read the fleets.
- The agents exist, and you manage them: see [Create an agent](/xtm-one/build/agents/). An agent has one home fleet, so an agent already in a fleet cannot join another one as a member.
- You hold the **Create fleets** capability. Without it, **Create with a prompt**, **Import** and **New fleet** are hidden, and XTM One refuses to create, duplicate or import a fleet. It also refuses to add members to a fleet, or to change several members at once. Administrators hold every capability: see [How access works in XTM One](/xtm-one/concepts/access/).
- A new fleet is private to its creator until shared. Only an administrator makes a fleet **Company-managed fleet**, seen by every user.

## Create a fleet

Open :menu[Orchestration > Fleets]. The page lists the fleets you can see: yours, the ones shared with you, and the fleets the platform ships, marked **Built-in**, [Platform Health's fleet](#read-platform-health-s-fleet) among them. Search them, filter them by owner, workspace or orchestrator, and sort them by **Name**, **Status**, **Last run** or **Net value (30d)**, which reads **Value (30d)** when the deployment hides costs from you.

The page opens on **Mine** when you own a fleet. Under **Company**, the built-in fleets are hidden once your organization has company-managed fleets of its own, and the tooltip of **Company** says how many are hidden. Tick **Built-in** in the **Properties** filter to list them again: your browser remembers the choice for this list. A search that only matches built-in fleets lists them anyway. At the right of the toolbar, a line counts the agents in no fleet, and its link **Show in Agents** lists them.

:::steps
1. Click **New fleet**.
2. Fill **Name**, as people and agents will read it in the fleet list, and **Description (optional)**, what the fleet is for in a sentence or two.
3. In **Workspace**, keep **A new workspace named after the fleet**, or pick a workspace you manage. Everything the fleet's agents produce is kept there: its work items, shared state and knowledge.
4. In **Orchestrator**, pick the member that receives work from other fleets and hands it on. It is optional, and always exposed to other fleets.
5. In **Members**, pick the other agents whose home is this fleet. Only the agents you manage that are in no fleet are listed.
6. Optionally, in **Connected agents**, add agents outside the fleet that it works with. For each one, choose in **Conversation shared** what it receives with each task: **Nothing** (the default, the task only), **A summary** or **The full conversation**. Then write in **Collaboration instruction** when the fleet calls it and what to expect, for example `Ask for a review before any screen change ships.`
7. In **Exposed to other fleets**, pick the home members other fleets may call directly. Left on **Only the orchestrator**, they reach the orchestrator only.
8. Click **Create fleet**. The fleet's page opens, on **About**: XTM One writes the fleet's documentation from its members, in the background.
:::

::screenshot{id=xtm-one-build-fleets-new alt="The New fleet dialog as Sophie Laurent starts it: Velvet Harbor response in Name, the Description, A new workspace named after the fleet in Workspace, then the Orchestrator, Members and Connected agents fields, with Cancel and Create fleet."}

A new fleet runs nothing yet: its members' automations stay as they were until you enable the fleet.

:::xtm-one[Set up a fleet in a chat interview]
**Create with a prompt** opens the chat on an assistant that manages fleets, and starts a setup interview at once. The assistant asks one question at a time: what the fleet is for, which agents it needs, its orchestrator, its workspace, then the integrations and knowledge its agents need. It proposes the whole configuration, and creates the fleet only once you confirm, as you, with the same checks as the dialog. In the same step, it can give each member its role and the member it reports to, and create the fleet at the [human approval level](#choose-what-waits-for-a-person) you asked for rather than **Full human gates**: check it on **Approval** once the fleet exists. Then it walks you through each prerequisite still missing, such as an integration to connect. Leave the chat and ask again later: it resumes at the next step the fleet needs. On a fleet's page, **Modify with AI** opens the same chat beside the page, to change that fleet.
:::

## Read a fleet's page

Under the fleet's name, the header shows its orchestrator, its workspace, and a status:

| Status | Means |
| --- | --- |
| **Not set up** | None of the fleet's automations is on. The built-in fleets start there, and a fleet [set back to not set up](#start-the-setup-over) returns there. |
| **Partially on** | Some of its automations are on. |
| **On** | Every automation that can start is on. An automation whose module nobody connected does not count: see [Run a fleet without some modules](#run-a-fleet-without-some-modules). |
| **Paused** | None of its automations is on, and at least one was switched off after being set up: by **Pause all**, by a person, by an emergency stop, or by the platform, after repeated failures for example. None of them starts until it is resumed. |

**Archived** shows on an archived fleet, and a copy says which fleet it was duplicated from.

::screenshot{id=xtm-one-build-fleets-page alt="The page of the built-in fleet Threat-informed exposure response, as an administrator sees it: its orchestrator, status and workspace under its name, Modify with AI, Duplicate, Settings and the setup button at the top right, the About, Graph, Data flow, Members, Approval, Schedule, Operations and ROI tabs, and About opening on Written by Filigran, shipped with the platform."}

| Tab | What it is for |
| --- | --- |
| **About** | What the fleet does, how its members work together, what it needs before it runs and about how many runs a month it takes. A built-in fleet's is written by Filigran; yours is generated by AI, and **Regenerate documentation** brings it up to date after a change. A generation keeps running if you leave the page. **Version history** and **Export PDF** are beside it. Whoever manages the fleet also sees its suggestions there: see [Act on the fleet's suggestions](#act-on-the-fleet-s-suggestions). |
| **Graph** | The members and the handovers between them, with the agents of other fleets they work with, the partners they work with outside the platform ([See its A2A partners](#see-its-a2a-partners)), and what runs now. Whoever manages the fleet draws a handover between two members, or drags a member onto another to make it report to it. |
| **Data flow** | What starts each member, and where its work goes. |
| **Members** | One row per member and connected agent, with its settings: inherited from the fleet, or its own. A member's badge reads **Incomplete run** when its latest run stopped at a limit, such as its budget or its deadline, before its work was done: such a run never counts as a failure. The tab's **Capabilities** card chooses the integrations the members use: see [Choose the integrations of each capability](#choose-the-integrations-of-each-capability). |
| **Approval** | Which of the fleet's actions wait for a person: see [Choose what waits for a person](#choose-what-waits-for-a-person). |
| **Schedule** | What the fleet will do, and when. |
| **Operations** | The fleet's runs, delegations, work items, shared state and worksets. |
| **ROI** | What the fleet's work is worth against what it costs, for the people who manage it. It counts the runs of the fleet's own members only. An agent outside the fleet whose **Trace supervision allow-list** names one of its members supervises it: the tab says how many do, and what they cost, but their runs count in the organization total only. After a [reset to its factory state](#reset-a-built-in-fleet-to-its-factory-state), the tab says from which date it measures. To someone who is not an administrator, when fewer people than the **Smallest group shown apart** set in Settings used the fleet in the period, the tab shows only their own use of it, or says that the totals are hidden. See [Follow what agents do and what they cost](/xtm-one/administer/observability/). |

### Read Platform Health's fleet

**Platform Health** is the fleet of the platform's built-in supervisor: its orchestrator, also named Platform Health, the Memory Steward, Quality Analyst, Flow Lab and Experimenter, and the OpenCTI, OpenAEV and OpenCRQ Health Checkers, working in a company-managed workspace also named Platform Health. Every user sees it, and nobody changes it, administrators included. Its header shows **Read-only**, whose tooltip reads "Platform Health is built in and read-only.", and **Settings** is its only action, besides **Export** under **More actions**: no **Modify with AI**, no **Duplicate**, no **Enable fleet** and no **ROI** tab. **Fleet settings** open with every field locked, and **About** lists the fleet's prerequisites without a fix or a **Set up**, except while Platform Health is off in Settings: an administrator's **Fix it** then opens Settings. The platform writes the fleet's whole definition again at every start, so a change would not last anyway.

Its automations start from Platform Health's own cycles, never from this page: an administrator turns on **Platform Health for XTM One**, off by default, in the **Status** block at the top of :menu[Administration > Settings > Agents and automations > Platform Health], and sets its schedules and budget below it. See [Set up the platform in Settings](/xtm-one/administer/settings/#agents-and-automations).

::screenshot{id=xtm-one-build-fleets-platform-health alt="The page of Platform Health's built-in fleet, as an administrator sees it: the Built-in and Read-only badges under its name, Settings as the only action at the top right, besides Export under More actions, no Duplicate, Modify with AI or Enable fleet, and the tabs up to Operations, without ROI."}

## Switch its automations on

A fleet is opt-in: opening it, even a built-in one, switches nothing on. The owner of a personal fleet and the people it is shared with for editing enable it; a company-managed or built-in fleet, only an administrator; Platform Health's fleet, nobody from its page.

:::steps
1. On the fleet's page, click **Set up**, or **Enable fleet**. When some automations are already on, the button reads **Enable N more**.
2. For each connected module the automations act in, **Act in OpenCTI as**, **Act in OpenAEV as** or **Act in OpenCRQ as** picks the user whose connection, markings and rights XTM One uses there. It starts on you when you have that module connected. An administrator can pick any active user, such as a service account; a user without the module connected is listed but cannot be picked.
3. Untick the automations to leave off. An automation marked **Needs OpenCTI**, or another module, needs a module connected on the platform that the chosen user has no access to: connect it from **Open Integrations**, pick another user, or leave the automation out. An automation that reads **Starts when OpenCRQ is connected**, or another module, cannot be ticked: see [Run a fleet without some modules](#run-a-fleet-without-some-modules).
4. Check the estimate, from the fleet's documented triggers, of how many runs a month it takes, and click **Enable N automations**.
:::

The setup shows these choices one screen at a time, in this order:

1. What the fleet does, its triggers and its estimate of runs a month.
2. The integrations of each capability, a step you can leave for later: see [Choose the integrations of each capability](#choose-the-integrations-of-each-capability).
3. Its [human approval level](#choose-what-waits-for-a-person).
4. Who XTM One acts as in each module, and which automations to switch on.
5. **Review and enable**: what switches on, and what is still missing.

Opening the setup switches nothing on: only its last confirmation does. The end screen says what runs and what is missing. The fleet's automations are not switched on while a module they act in has nobody chosen: **Review and enable** then reads **Nobody chosen for** that module, and **Choose who XTM One acts as** goes back to the field. On a built-in fleet, an automation it ships that acts in no module runs as the person who enables the fleet. The automations of your own agents keep running as the user they were set up with; the [weekly health check](#let-the-orchestrator-check-the-fleet-s-health-every-week) and its listeners take the person who enables the fleet only when they run as nobody yet. When the chosen user is deactivated or loses the module's connection, the automations that act as them stop until you pick another user.

**Pause all** switches off every automation of the fleet that is on; the runs already started finish. **Resume** switches back on exactly those. On the Fleets page, select several fleets you manage to pause or resume them at once.

A person can still answer a decision that a member of a paused or not set up fleet waits for, and XTM One applies the answer anyway. When no automation of that member takes it, XTM One starts a run of the member to apply it, as the person who answered, and notes that run on the work item. That run counts as one nobody starts: against the quota of the member's owner, or, for a built-in member, of the person who answered. It gets the tools to claim, read, note and complete that one work item, even when the member holds no work item tool of its own; its other tools stay as configured. XTM One starts 3 such runs at most for one answer. No further run starts once those runs ended without completing the item, or once the CTEM case records a change applied for that decision, so the change is never made twice. The work item then stays open with a note that starts with "ANSWER NEEDS A CHECK": check whether the change was made, then complete the item or hand it to another agent.

Besides while AI is off, the answer waits in four cases only:

- The member is disabled.
- The account that owns the member is deactivated, a company-managed member excepted.
- The member's tool deny list holds a tool that claims, reads or completes a work item.
- The member is a personal agent and the work item is company-managed: a personal agent only reads it.

The toast then reads **Answer recorded, not applied yet**, with the reason, such as "Night shift triage may only read this work item. Your answer is applied once the work item goes to a company-managed agent.". Enabling the member, reactivating the account, taking those tools off its deny list or handing the work item to another agent applies the answer, once. In the last two cases, a **Re-check**, **It's solved** or **Do it** that would start a run of the member is refused: the toast **Not sent** says what to change, such as "Its agent may only read this work item. Hand the item to a company-managed agent.".

While AI is off on the platform, or the license does not cover agents, nothing starts a run. A person can still answer a decision of a CTEM case: the toast **Answer recorded** says that its agent goes on with the answer once AI is available, and XTM One applies it then, with no further step. A decision whose answer would start or resume an agent waits instead: see [Choose what waits for a person](#choose-what-waits-for-a-person).

:::warning
**Pause every fleet automation**, on the Fleets page, is for administrators: it pauses the automations of every fleet at once, and the runs in flight continue. To stop every agent and every run now, use the emergency stop: [Stop every agent at once](/xtm-one/administer/emergency-stop/).
:::

### Run a fleet without some modules

OpenCTI, OpenAEV and OpenCRQ are each optional: a fleet runs with the modules connected on the platform. A module counts as connected when one of its integrations is connected, or when at least one person connected their own account to a per-user one. An automation of a built-in fleet needs a module only when an event of that module starts it, or when Filigran ships it as needing it. A module that its agent only reads is used when it is connected, and never keeps the automation off.

In the setup, an automation whose module nobody connected is listed after the others, reads **Starts when OpenCRQ is connected**, or another module, and cannot be ticked. A line under the list, such as "Connect OpenCRQ to add 2 more automations.", offers **Open Integrations**, and no **Act in OpenCRQ as** field is asked. Such an automation never keeps the others from switching on: **Review and enable** counts it apart, such as "2 start when their modules are connected", and the end screen says how many automations stay off until their modules are connected. Switching it on by its own switch, or through the assistant, is refused with its name and the module to connect in Integrations.

The fleet reads **On** without these automations. Once the module is connected, each of them counts as an automation that is off, and nothing switches it on by itself: **Enable N more**, or **Enable fleet**, offers it. On **About**, the prerequisite of a module nobody connected reads **Optional**, with the members that use it and a **Connect** link, and never counts as missing. The agents of the CTEM loop work with the modules there and say what an absent one leaves out: without OpenAEV, they propose a manual validation or closing on evidence; without OpenCRQ, they leave the price out.

### Set up the CTEM loop

On the built-in CTEM loop fleet, **Set up** gives an XTM One administrator a guided setup instead, **Set up the CTEM loop**. It has six steps, and each one is saved on its own: **Back**, **Skip** and **Continue** move between them.

:::steps
1. **Organization context**: check the primary assets, the software entries and the ticketing target the loop works from. **Open primary assets**, **Open software** and **Open ticketing** open the page that changes each of them; the ticketing target is a **Tickets behaviors** entry of the **Response** tab, behind the **Configuration** button of :menu[CTEM > Cases].
2. **Modules**: read which modules are **Connected** or **Not connected**. Under **Run agentic checks as**, pick the user Platform Health reads the modules as to check them, one with access to every connected module, and click **Save**.
3. **Security stack**: choose the integrations of each capability, on the same card as the fleet's **Members** tab.
4. **Gates and autonomy**: choose which of the loop's actions wait for a person.
5. **What the fleet will do**: read how many automations switch on, and how many start when their modules are connected.
6. **Turn on the CTEM loop**: click **Review and enable** to read the estimate of runs, leave any automation out and switch the others on. Then click **Finish setup**.
:::

When the loop is on, **The CTEM loop is set up** offers **Send a test signal**, which opens **Signals** on the trace of that signal, and **Open the command center**. Otherwise, **The setup is saved, the CTEM loop is off**, and **Review and enable** switches it on when you are ready.

Once the loop is on, it reminds the person a gate still waits on, each time its next check of the case falls due. It adds one note on the decision, naming it and its SLA, which the person reads on the decision card. A decision that one of the loop's desks owns gets that note through the desk's automation "Gate reminder". The desks are the **PIR Desk Orchestrator**, the **Detection Orchestrator** and the **Risk Desk Orchestrator**. This automation writes nothing on a decision already answered, done or cancelled, and never answers one. When the desk has no automation on to take the reminder, the loop cancels it. The loop's work item for the case then notes that it could not hand the reminder over, naming the decision and the person waited on. On a loop already on, a desk's "Gate reminder" follows one of its automations. It is on, as the same user, when "PIR match created", "Simulation finished" or "Weekly investment review" is on.

The CTEM loop also goes on by itself when a step it held behind another work item is free again. A hold lifted, another member's decision done, or a gate or blocker cancelled sets the loop's work item back from blocked to open, with no person's answer. The automation "Work item released" of the **Loop Orchestrator** then takes the item. Its run claims it, and carries out the step it holds, or completes it with why it no longer applies, such as a case already closed. A validation launch first checks the case's validations and the scenario's last run, so it never launches twice. A step that cannot finish yet keeps the item blocked, with its reason. The items of one case run one at a time; those of up to 5 cases run side by side. A person's answer stays with the automation "Gate answered", and the re-test items with their own inbox. On a loop already on, "Work item released" follows "Case opened or reopened": after the upgrade, it is on, as the same user, when that automation is on.

When a person asks for a check of one open case from its page, the automation "Case check requested" of the fleet that owns the case reads the case's source again and records what it says, without waiting for the case's planned check. When the read shows every open device fixed, it closes the case on that evidence, as the loop would. It launches nothing else: when the case now needs a simulation, a ticket or a change, it asks the loop, which does it under its usual approvals. A decision already waiting stays as it is, and the planned check keeps its date. It follows "Case opened or reopened" the same way: on a loop already on, it is on after the upgrade. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

### Start the setup over

A fleet still being built can read **Paused** or **Partially on** after a few tries. To start over, ask the assistant of **Modify with AI** to set the fleet back to not set up. It says how many automations it would switch off, and acts only once you confirm. Every automation is then off and the fleet reads **Not set up** again, but nothing is deleted: **Enable fleet** switches them back on. The runs already started finish, and an automation an emergency stop holds stays as it is. The same people as for **Pause all** may do it: on a built-in fleet, an administrator only.

### Reset a built-in fleet to its factory state

Setting a fleet back to not set up only switches its automations off. On a built-in fleet, an administrator can also put everything else back as a fresh install ships it: the fleet is off and not set up, and its agents keep only the integrations it ships with.

:::steps
1. On the fleet's page, open **More actions** at the top right and click **Reset to factory state**.
2. Read **What is reset**, one line per change with how many: the automations switched off, the users they ran as cleared, the bindings removed from the members, the approval pins and the gates you added removed, and the human approval level, the members' definitions, the fleet's settings and its documentation back to what ships. It always ends with **Value (ROI) restarts from now**.
3. Type the fleet's name, and click **Reset fleet**.
:::

**What is kept** reads "Run history, cases and findings, the audit trail and the workspace.", and the members' open work items stay too. The fleet's **ROI** then counts only what happens from the reset on, and the earlier runs keep their traces. The fleet's health, the last run on its card of the Fleets page and the run figures of **About** count from the reset too: a run that failed before it is no longer reported. A fleet that reads "The fleet is already in its factory state." can still be reset, to make its value start again. The reset is refused during an emergency stop: when the stop holds some of the fleet's automations, the dialog names them, to resume from the emergency stop first.

An administrator can also ask the assistant of **Modify with AI** to reset the fleet. It first says what would be reset, and resets only once you confirm with the fleet's exact name, under the same rules.

## Choose the integrations of each capability

The members of a fleet need tools, such as an asset inventory or a ticketing system. The **Capabilities** card, on the fleet's **Members** tab and in its setup, chooses them once for the whole fleet. Its header counts the capabilities connected, for example "4 of 6 capabilities connected".

| Column | What it shows |
| --- | --- |
| **Capability** | The kind of tool the members need. |
| **Members** | How many members use it. |
| **Status** | **Connected**, **Partial** when only some members have a usable integration, **Not bound** when none is chosen, **Not usable**, or **None connected** when the platform has no integration of that kind. **Not configured** on the Ticketing row while no ticketing target is set. |
| **Integration** | The integrations chosen for the whole fleet. |

The Ticketing capability is not chosen on this card: it follows the ticketing targets of the CTEM cases, the integrations of the **Tickets behaviors** on the **Response** tab, behind the **Configuration** button of :menu[CTEM > Cases]. Its row offers no picker, only the link **Set in CTEM settings > Response > Ticketing targets**, and XTM One refuses a ticketing choice made for the fleet or a member. Changing a ticket behaviour's integration changes what the members file tickets through.

The **Device management** capability, for the configuration and compliance policies of a workstation fix, such as Intune, is bound read-only: the members read the policies, and the tools that would change one are withheld from them. Removing the integration from a member removes the mark. To let a member push a policy, make the integration writable on it by asking the General Assistant in the chat, as for any [read-only integration](/xtm-one/build/agents/#give-it-only-the-opencti-tools-it-needs).

The **Identity provider** capability, the directory of the organization such as Microsoft Entra ID or Okta, is bound read-only the same way: resetting a password, revoking sessions or changing a group's members stays your choice. On the CTEM loop, the members of the Mobilization role use it, the Remediation Coordinator among them. Before a device policy change assigned to a group, the Remediation Coordinator lists the members of that group and of every group whose policy sets the same control to another value, nested groups included. It pushes the change only when the group holds the intended devices and no other, none of them in a conflicting group. When neither it nor another member of the fleet holds an identity provider, the change stays proposed, not pushed, its group members written as not read. To fill the capability, connect Entra ID or Okta, then pick it in the row's **Choose an integration**.

:::steps
1. In a capability's row, open **Choose an integration** and pick one integration, or several: two EDR integrations, for example. A built-in option, such as **XTM One inventory (built in)**, comes first when XTM One has one.
2. When no integration of that kind exists yet, click **Connect one** to add it.
3. Expand the row to see its members, each with its own choice. Pick another integration for a member: its row reads **Custom**, and **Reset to fleet choice** gives it the fleet's choice back.
:::

When you change the fleet's choice while some members have their own, **Replace the custom choices?** asks what to do: **Replace** gives them the new choice, **Keep their choice** leaves them as they are.

On a built-in fleet, the members, their handovers and the shipped gates stay as the product ships them, but the integrations of its capabilities, its human approval level, which of its actions wait and the gates you add are yours. Every release keeps your choices, until an administrator [resets the fleet to its factory state](#reset-a-built-in-fleet-to-its-factory-state).

## Choose what waits for a person

On **Approval**, **Human approval** sets which of the fleet's actions wait for a person before they run. The tab lists those actions, and which wait at each level.

| Level | What waits |
| --- | --- |
| **Full human gates** | Every action the tab lists waits for approval, whatever its impact. Drafts and reads need none. The level of every fleet created with **New fleet**, and the level the built-in fleets ship with. |
| **Medium** | Low-impact writes run without approval; launches and deployments still wait. |
| **Low** | Only destructive actions and actions on production assets wait. |
| **Full autonomous** | Nothing waits for approval, except two remediations of the CTEM loop: one that rates an OpenCRQ control capability beyond its case, and, when the organization set an **Escalation threshold**, one whose expected loss is above it, or unknown, unless it is a pre-approved runbook. An action set to **Always waits** waits too. Every action is still logged and reported in **Operations**. |

Each action the tab lists is on **Follows the level** until you change its setting. Set to **Always waits**, it waits at every level, **Full autonomous** included; set to **Always runs alone**, it no longer waits for the level. The CTEM loop's remediation decision still waits in some cases. A fix that archives, decommissions or deletes an asset, or that carries preconditions the organization requires, waits at any level but **Full autonomous**. A fix that rates an OpenCRQ control capability beyond its case always waits. When the organization set an **Escalation threshold**, one whose expected loss is above it, or unknown, waits too, unless it is a pre-approved runbook: see [Set the risk appetite and costs](/xtm-one/administer/organization-profile/#set-the-risk-appetite-and-costs).

Closing a CTEM case without a passing re-test, the gate `ctem.close_without_retest`, follows the level of the fleet that owns the case, its setting included: at **Low** and **Full autonomous**, the case closes as resolved without a person; at the other levels, it waits for one. It still waits at any level when the newest re-test failed, when a person's newest answer declined the close, such as "Test the untested techniques first", when a decision card on this close is still open, when no fleet owns the case, and while the case is in scoping or a request for evidence is open. A person's newest answer wins either way: a close chosen on another decision card of the case counts, and the case history names what decided, the person or the fleet with its level. To keep a person on this decision at **Low** or **Full autonomous**, set it to **Always waits**.

Whoever manages the fleet can make it more supervised; only an administrator makes it more autonomous. To set the level of several fleets at once, select them on the Fleets page and click **Human approval...**.

A decision already waiting for a person keeps waiting when you change the level: the new level applies to the decisions filed after the change.

Under **Waiting for approval now**, the tab lists the runs of the fleet's members paused until a person decides. Click a row, or its **Review**, to decide there; **Open run** in the decision panel opens the whole run.

While AI is off, on the platform or for your group, or without the license, a decision whose answer would start or resume an agent reads **Read only**: a paused run, a tool approval, a flow that needs a model, or a work item an agent owns. Its card says why, such as "Answering this starts an agent, and AI is disabled on this platform. You can answer once an administrator enables AI.". The person it is addressed to can end it with **Dismiss decision** instead, a flow run only when they may cancel it: the run ends with no action taken, the flow run or the work item is cancelled, and the toast reads **Decision dismissed**. A decision that only records a choice stays open to an answer: a work item no agent owns and, while AI is off on the whole platform, a decision of a CTEM case, as [Switch its automations on](#switch-its-automations-on) says.

## Act on the fleet's suggestions

Whoever manages the fleet sees, in the hero of **About**, a chip that counts its suggestions. The platform checks good practices each time the page opens, without calling a model, and adds what the AI noted while writing the fleet's documentation. A fleet without an orchestrator gets no good-practice suggestion. On a built-in fleet, only the suggestions on what you can change there show, its gates and its members' integrations: the CTEM loop has none.

| Suggestion | What it checks |
| --- | --- |
| **Member cannot consult the orchestrator** | A member has no Consult handover to the orchestrator, for a route, scope or context question. |
| **Member open to chat** | A member other than the orchestrator takes chats: people usually reach a fleet through its orchestrator. |
| **Work items without an inbox** | A member owns open work items, and none of its automations that are on is triggered by its work items. |
| **Orchestrator without listeners** | The orchestrator has no automation on that starts when a work item completes, or a run fails or is orphaned. |
| **No working knowledge base** | No knowledge base is read by the orchestrator and every member, and none the orchestrator writes is read by any member. A fleet whose only member is its orchestrator never gets it. |
| **Orchestrator cannot write the knowledge base** | The whole fleet reads a knowledge base the orchestrator cannot write. |
| **Member without the working knowledge base** | A member does not read the knowledge base the orchestrator writes for the fleet. |
| **Knowledge base with several writers** | Members write the fleet's knowledge base besides the orchestrator. |

:::steps
1. On the fleet's page, open **About** and click the suggestions chip. **Suggestions for this fleet** lists each one with the member it concerns and a suggested fix.
2. Click **Apply** to make the change in one click: it shows what changes, and you confirm with **Apply**. Three suggestions offer it: a missing Consult handover, write access for the orchestrator, and a member to bind, read-only, to the fleet's knowledge base. The change is recorded in the member's version history.
3. For another suggestion, click **Fix with AI** to ask the assistant in the chat, or **Open** to go to the agent it concerns. **Fix all with AI** sends every suggestion in one request.
4. For a suggestion that needs nothing, click **Dismiss**, pick a **Reason (optional)**: **Standing decision**, **False positive**, or **Other reason** with one line of your own. **Dismiss all** dismisses every suggestion with the same reason.
:::

A dismissal holds for 90 days at most, while the part of the member it is about is unchanged: its handovers, whether it takes chats, its automations, its knowledge bases, its tools or its description. Editing a member's name, description or persona brings back only a suggestion about its description. **Show dismissed (N)** lists who dismissed what, when and why, and **Restore** brings a suggestion back. A suggestion you fix goes away the next time the page opens.

::screenshot{id=xtm-one-build-fleets-suggestions alt="Suggestions for this fleet on Sophie Laurent's fleet Velvet Harbor response: each suggestion names its kind and member, the finding and the suggested fix, such as Crisis briefer that cannot consult Night shift triage, with Fix with AI or Apply, Open and Dismiss below, and Show dismissed, Fix all with AI and Dismiss all at the top."}

### Let the orchestrator check the fleet's health every week

Every fleet orchestrator, except Platform Health's, gets an automation named "Weekly fleet health check", unless the fleet does without it, switched off until you enable the fleet: **Enable fleet** lists it with the others. It runs on Mondays at 07:00 UTC, and only when the fleet has a health finding, so a healthy fleet costs no model call. The findings include a member whose latest run of the last 24 hours failed, leaving aside a run the platform interrupted and a run a limit stopped before its work was done, a schedule that let one of its times pass by more than an hour with nothing recorded, an overdue work item, a decision a person answered at least 2 minutes ago that no run of its owner is applying, a shared state entry over its size limit, a shared state entry unchanged for 14 days, by default, or past the date that ends it, a member that used, in the last day, at least 200,000 tokens and more than three times its daily average of the week before, once it used tokens on at least 3 of those 7 days, and a member shared with people who run it without its owner's personal integrations, because the owner withholds them under **Lent to the people this agent is shared with** (see [Share it with a team](/xtm-one/build/agents/#share-it-with-a-team)). A schedule counts only the times it was on for, so a monthly schedule between two runs, or one switched back on after its time, is not reported.

The check also reports:

- The members' runs of the last 24 hours that ended before any worker started them. An expired run that an event started is replayed once, else its event is lost: redo that work by hand. A schedule whose every run of the day ended so counts as a missed time.
- A work item that a person sent to its owner's inbox, with **Re-check**, **It's solved** or **Do it**, at least 15 minutes ago, and that no automation took.
- A decision a person answered that stays open while no further run starts for it: the runs started for the answer ended without completing it, or a change is already recorded for the decision. Read the item's note and its last run, check whether the change was made, then complete the item or hand it to another agent.
- A decision a person answered at least 15 minutes ago that waits behind its owner's queue: a run for it is queued or running, or the owner's inbox takes it next. No automation is missing, so there is nothing to enable: if it stays, check the owner's queued runs and the platform's workers.
- A shortage of the platform's workers, which nothing in the fleet fixes: an administrator checks the workers.
- On a fleet whose automations follow CTEM cases, the case deliveries dropped because an automation's queue was full, and the CTEM passes that ran past their budget or decided nothing.

A work item late only because it waits on an open decision of its CTEM case is not reported: that decision gets a note that the item is late instead. An archive in the shared state is reported only past the hard size limit, as the platform bounds it, and never as unchanged. For a shared state entry unchanged for long, the advisory asks to resolve the entries that have concluded, and to give the others what ends them: their work item, or a date. An answer kept while AI is off is not reported as unapplied.

The orchestrator releases the work items still claimed by runs that ended, on its own. It also hands each answer that nothing applied to a run of the owner agent, unless the answer waits for one of the reasons of [Switch its automations on](#switch-its-automations-on): the agent disabled, its account deactivated, its work item tools denied, or a personal agent on a company-managed item. For an answer no further run starts for, it only writes the note on the work item, when the last run left none. For everything else, it sends the fleet's owner one advisory, through the channel its automation names or else as a work item, and does not repeat a finding already sent. A decision overdue for a person is named in the advisory with a link to its card. Nobody reminds that person: the card, raised once when the decision was filed, is their only notice, and the orchestrator files no second decision about it.

An overdue work item that waits on a blocker, on a person or on no owner gets a decision for you instead. Its options carry their value: "New due date: +3 days", "New due date: +7 days" or "New due date: +14 days", a new owner named, or a cancellation, and a date you type in your answer is read too. The orchestrator applies your answer to that work item, then says what it applied. When the item moved on since, it applies nothing; when your answer gives no readable date or agent, the decision comes back to you, naming what is missing.

When a finding needs nothing, such as a cost spike you accept, tell the assistant of **Modify with AI**, with your reason: it dismisses the finding, and the weekly check no longer counts it. A finding dismissed alone comes back when its evidence changes.

To do without the weekly check, delete its automation, or ask the assistant of **Modify with AI** to switch the fleet's health check off: either way, XTM One does not create it again. The assistant can also make an automation of one of the fleet's members its health check instead, or bring the weekly check back.

## Work with other fleets

- Another fleet reaches yours through its orchestrator, and through the members you add to **Exposed to other fleets**. A handover from another fleet's agent to a member you do not expose is refused.
- A connected agent stays in its own fleet, or in none: your fleet calls it on the terms of its **Conversation shared** and **Collaboration instruction**. The **Members** tab sets these for several connected agents at once.
- On **Graph**, the agents of other fleets are drawn apart from your members, and a dotted line marks a handover to an agent its fleet does not expose.

A handover stays in its agent's configuration when that agent no longer reaches its target: its owner lost access to the target, or the target of a company-managed agent is no longer company-managed. Such a handover is deprecated, and inactive until the target is shared back: see [Share it with a team](/xtm-one/build/agents/#share-it-with-a-team). On **Graph**, it is drawn dotted too, and a target you cannot open shows as **An agent you cannot open**, marked **Unreachable**, which opens nothing. After a [transfer](#give-a-fleet-to-another-person), the handovers of the agents that moved, and those to them, are judged again: one whose agent no longer reaches its target is kept, deprecated. A member whose Consult handover to the orchestrator is deprecated gets the suggestion **Member cannot consult the orchestrator**.

### See its A2A partners

An agent of the fleet can work with an agent outside the platform through an agent-to-agent (A2A) integration. On **Graph**, these partners are drawn outside the fleet, each marked **Inbound A2A partner** or **Outbound A2A partner**, and a pink dash-dot line joins each one to its agent:

- **Tasks** runs from an inbound partner to the agent: the partner sends the agent work.
- **Delegates** runs from the agent to an outbound partner: the agent hands work to that partner agent. An outbound integration gets one node per partner agent it lists, or a single node while it lists none.

The tooltip of an outbound partner agent names its integration and the address of its agent card; a partner named after its integration, such as an inbound partner, shows that name alone. Click a partner to open its integration, and **Back to the fleet** to come back. These lines are not handovers: you cannot draw, change or remove one on the graph. They come from binding the integration to the agent, on the agent's **Configuration** > **Tooling** or on the integration's page: see [Connect agents to your tools with integrations](/xtm-one/build/integrations/). The graph shows only the integrations you can see, and no partner while AI is off.

An inbound partner works with the agent alone, by default. To let it read the fleet too, open the agent's **Configuration** > **Tooling** and, under the A2A integration it exposes, turn on **Partners read this agent's fleet**. A partner's task then also reads the agent's home fleet, its health, its work items and the build that runs. It never reads another fleet, and never writes.

To let it read further, turn on **Partners read fleets and runs as this user** under the same integration. A partner's task then reads the fleets and fleet health that the user its work runs as can read, that user's own runs and the company-managed ones, and the build that runs. That user is the agent's owner, or the user an administrator chose for a company-managed agent. It still never writes, and each of these reads writes an entry in the audit logs naming the partner's task. With both switches on, this one wins.

Both switches are off by default, and cannot be changed while AI is off. Switching one off narrows the next read of a task already running.

On a company-managed agent, an administrator chooses that user under the same integration. **Change**, beside the line that says who external work runs as, opens **Change who external work runs as**. Picking another user in **Run external work as** and clicking **Change user** switches **Partners read fleets and runs as this user** off. Switch it on again if partners may read that user's runs. A task started before the change keeps the user it started with, and never reads the runs of the user chosen since.

## Change, copy or delete a fleet

- **Settings** opens **Fleet settings**: the name, description, icon and colour, the workspace, the orchestrator, **Exposed to other fleets**, **Visibility and sharing**, **Cost department** for an administrator, and **Run defaults**, what one run of a member may spend when the agent sets no limit of its own (the agent's own limit wins, see [Set what one agent run may spend](/xtm-one/use/run-budgets/)).
- To share the fleet and its workspace in one step, ask the assistant of **Modify with AI**: name the people, by email, or the groups, and whether they view or edit. It adds them to both, and can also remove people, replace the whole list, or say who has access. Only an administrator, or the owner of the fleet's workspace, shares this way. A company-managed fleet that every user sees needs no sharing.
- Adding a group or a person, in **Fleet settings** or through the assistant, needs the **Share with groups and people** capability. The grants already saved stay, whatever your roles.
- An administrator can also ask the assistant of **Modify with AI** to make the fleet company-managed, or personal again. It refuses while a home member or the fleet's workspace is personal, and names them: make them company-managed first.
- **Hide activity from non-admins**, in **Fleet settings**, is for administrators, on a company-managed fleet: the runs, traces, work items and shared state of its members and of its workspace become visible to administrators only. An administrator can still change it on a built-in fleet, whose other settings are read-only, except on Platform Health's fleet.
- **Cost charged to**, in **Fleet settings**, is for administrators: see [Charge a fleet to a person](#charge-a-fleet-to-a-person).
- **Cost department**, in **Fleet settings**, is for administrators. It applies to the built-in home members only, since the owner of any other agent carries its whole cost with their department. It names the department that pays for their runs nobody started: assignments, webhooks, channels and fleet runs. A member agent that sets its own cost department keeps it. Left empty, the field reads **Each owner's**. When no home member is a built-in agent, or a person is charged for the fleet, the line under the field says that it is not applied. The choice applies to the usage stored from then on. Past usage moves only after **Apply the mapping to history**, in :menu[Administration > Settings > Organization > Departments]: see [Set up the platform in Settings](/xtm-one/administer/settings/#organization). An administrator also sets it on a built-in fleet, except Platform Health's, or through the assistant of **Modify with AI**.
- **Duplicate** makes a copy you own and can change, of any fleet you see, built-in ones included, except Platform Health's. Duplicate a built-in fleet to adapt it: the built-in one stays as Filigran ships it.
- **Archive the fleet**, at the bottom of **Fleet settings**, hides it from the Fleets page and freezes its members. Turn on **Show archived** in the page's filters to find it, then **Restore the fleet** brings it back.
- **Delete the fleet** deletes no agent: the members go back to being in no fleet, with their handovers and assignments, and the workspace is kept.

:::example[Put the Velvet Harbor agents in one fleet]
Sophie Laurent, the AI engineer of Grand Meridian Hotels, built three agents around Velvet Harbor: **Night shift triage** consults **Velvet Harbor watcher** and passes a crisis to **Crisis briefer**. She wants them to work as one team, in one place.

In :menu[Orchestration > Fleets] she clicks **New fleet** and names it **Velvet Harbor response**, described as "Triages the SOC's Velvet Harbor alerts, keeps the CTI team informed and briefs the crisis cell." She keeps **A new workspace named after the fleet**, picks **Night shift triage** as **Orchestrator**, and adds **Velvet Harbor watcher** and **Crisis briefer** in **Members**. She clicks **Create fleet**.

The fleet stays at **Full human gates**: whatever its agents would write outside XTM One waits for a person. Its **Operations** tab now gathers the runs of the three agents, and the CTI team's Monday brief keeps running as before.

Once XTM One has written the documentation, **About** shows a suggestions chip. **Member cannot consult the orchestrator** says that Crisis briefer cannot consult Night shift triage: she clicks **Apply**, reads that Crisis briefer gets a Consult handover, and confirms. **Member open to chat** says that Velvet Harbor watcher takes chats: the CTI analysts ask it questions directly, so she clicks **Dismiss** with the reason **Standing decision**.
:::

## Give a fleet to another person

When a colleague takes over the fleet's work, transfer the fleet to them: they become its owner. Its workspace is not moved. The owner of a personal fleet can transfer it, and an administrator can transfer any fleet. Nobody transfers a built-in fleet or Platform Health's: duplicate it, then transfer the copy.

:::steps
1. On the fleet's page, click **More actions** at the top right, then **Transfer ownership**.
2. In **New owner**, type at least two letters of the person's name or email, then pick them. Only active accounts are listed.
3. Keep **Transfer its agents too** on to move with it every personal member agent its owner owns, with their automations. Turned off, the agents stay with their owner, and the new owner may not be able to edit them. A member someone else owns, or a company-managed one, always stays.
4. To keep editing the fleet, turn on **Keep edit access**. Turned off, you lose access unless the fleet is shared with you another way, such as through a group.
5. Click **Transfer**. If XTM One shows **Before you save**, read what the new owner gains use of through the moving agents, then click **Transfer**.
:::

::screenshot{id=xtm-one-build-fleets-transfer alt="The Transfer fleet dialog of Velvet Harbor response: New owner, to search by name or email, Transfer its agents too turned on, Keep edit access turned off, and Cancel and Transfer."}

Once you pick the new owner, **What stops working** checks what the agents that move could no longer use, hear or read once they run for that person, before anything changes: the workspace the new owner cannot open, each integration no longer lent with the agents that use it, the handovers switched off, the automations that stop hearing their events, and the open work items and shared state entries that stay with the former owner. A handover between two connected fleets keeps working. When the transfer stops nothing, it reads "Nothing stops working.". Under it, the agents' runs of the last 30 days sit beside the new owner's agentic quota for the period. From the transfer on, the new owner carries the agents' cost and the quota of their runs nobody starts, unless an administrator charged them to someone. **Transfer** waits for this check; **Check again** reads it again once you have shared what is listed.

**Fleet transferred** names the new owner and how many agents moved with the fleet. It lists the members that stay with their owner, and says whether you keep edit access. Without edit access, you go back to the Fleets page, unless you are an administrator. The dialog says why a transfer is refused, such as "You are not allowed to transfer this fleet.".

:::example[Sophie Laurent hands Velvet Harbor response over to Camille Roux]
In December 2026, Camille Roux takes over the Velvet Harbor work from Sophie Laurent. Sophie opens **Velvet Harbor response**, clicks **More actions**, then **Transfer ownership**, and picks Camille Roux in **New owner**. She keeps **Transfer its agents too** on and turns on **Keep edit access**.

She clicks **Transfer**, reads in **Before you save** which integrations Camille gains use of, and confirms. **Fleet transferred** says that the three agents moved with the fleet: their automations now run as Camille.
:::

## Charge a fleet to a person

The owner of each agent carries its cost, and the quota of its runs nobody starts. An administrator can charge every home agent of a fleet to one person instead, such as the head of the team the fleet serves. That person's department then carries the whole cost of those agents. The quota stays apart. A run a person starts, such as a chat, always counts against that person's quota. The runs nobody starts, such as schedules, webhooks, events and work items, move to the person charged only when the administrator says so. The owners, the access and the accounts the runs act as do not change.

:::steps
1. On the fleet's page, open **Settings**.
2. Under **Cost charged to**, which reads **Nobody chosen** until someone is, click **Change**.
3. In **Person**, type at least two letters of the person's name or email, then pick them.
4. In **Starts**, keep **From now**, or pick **From a past day** and set the **First day**, whose stored cost moves to the person in Platform Insights. Quota already spent does not move.
5. To make the person's agentic quota carry the runs nobody starts too, turn on **Also move the quota of runs nobody starts**, off by default. Check that their quota covers the fleet's automations: once it is spent, they start nothing until it resets.
6. Click **Charge this person**. The choice is saved at once, apart from the rest of **Fleet settings**.
:::

A home agent charged to a person of its own keeps that choice: see [Charge its cost to another person](/xtm-one/build/agents/#charge-its-cost-to-another-person). Without anyone chosen, each home agent counts for its owner, a built-in one for whoever uses it. Under the field, a line says since when the person pays, and whether their quota carries the runs nobody starts. **Change** opens the dialog on the person charged, so you can turn the quota switch on or off alone.

**Clear**, then **Stop charging**, gives the cost of each home agent back to its owner, or to whoever uses a built-in one, from now on. The quota of the runs nobody starts goes back too, when it had moved. Past usage does not change. When the person's account is deactivated, the field warns it. Until you choose someone else, each home agent then counts for its owner, a built-in one for whoever uses it. Through the API, it is `PUT /api/v1/insights/carriers` with `kind` `fleet`, and `quota` `true` to move the quota of the runs nobody starts.

## Move a fleet to another platform

**Export**, under **More actions** on the fleet's page, downloads the fleet as one file, without any secret. The member agents you manage travel with their configuration, the others as a reference only: the import adopts an agent you manage under that reference, or lists the member under **This platform cannot resolve:**. Anyone who sees the fleet exports it, Platform Health's included. **Fleet exported** names the file.

To create or update a fleet from that file, on this platform or another one:

:::steps
1. In :menu[Orchestration > Fleets], click **Import**.
2. Click **Pick a fleet file, or drop one here**, and choose the `.json` or `.yaml` file, of 2 MB at most. XTM One checks it and writes nothing yet.
3. Read the plan: each fleet, workspace, member and agent the import creates, adds, updates, removes or leaves unchanged. On a platform where you already own the fleet, the import updates it and takes out of it the members the file does not list; the agents themselves are kept.
4. If XTM One lists what **This platform cannot resolve:**, turn on **Import the rest** to import the fleet without those references, and add them later. Turned off, nothing is imported while one is unresolved.
5. Click **Import**. The fleet's page opens.
:::

::screenshot{id=xtm-one-build-fleets-import alt="The Import fleet dialog: Pick a fleet file, or drop one here, for a .json or .yaml file exported from a fleet page, with Cancel and Import, Import disabled until a file is checked."}

The fleet and its agents become yours. Every imported automation is switched off until you turn it on. Secrets are never in the file: connect the integrations again on this platform. **Fleet imported** says how many changes were applied and, after "Left out:", what was not imported. When AI is turned off on the platform, the import is unavailable.

:::example[Camille Roux brings Velvet Harbor response to the staging platform]
Grand Meridian Hotels tests its changes on a staging XTM One platform. Camille Roux opens **Velvet Harbor response**, clicks **More actions**, then **Export**, and gets the fleet's file.

On the staging platform, she clicks **Import** in :menu[Orchestration > Fleets] and drops the file. The plan creates the fleet, its workspace and its three agents. She clicks **Import**, binds the OpenCTI integration again on each agent, then enables the fleet.
:::

## What's next

- [Follow how agents hand work to each other](/xtm-one/use/agentic-flow/), fleets included.
- [Share a workspace with your team](/xtm-one/use/workspaces/): the fleet's workspace keeps what its agents produce.
- [Read the home dashboard](/xtm-one/use/dashboard/): the **Fleets** row says which CTEM fleets are on.
