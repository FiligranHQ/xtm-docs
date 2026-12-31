---
title: Create an agent
description: Build an XTM One AI agent with the wizard - persona, guardrails, model, OpenCTI tools, knowledge - then share it, test it, make it a decision agent or transfer it.
doc_type: how-to
products: [xtm-one, opencti]
personas: [ai-builder]
owner: docs-xtm-one
last_reviewed: 2026-12-31
edition: ee
ee_adds: "You give a recurring job to an agent that works with your tools and your knowledge, on demand or on a schedule."
migrated_from:
  - xtm-one:/usage/agents/
---

An AI agent is an assistant focused on one job: its persona says what it does and how, its model does the reasoning, and the tools, integrations and knowledge bases bound to it decide what it can read and change. This page builds one end to end with the agent wizard, narrows its OpenCTI access to reading, shares it with a team and tests it in the chat. What an agent is made of is in [What agents are made of](/xtm-one/concepts/agents/).

::diagram{id=xtm-one-build-agents-watcher}

## Before you start

- AI is switched on and the platform runs the Enterprise Edition. Otherwise **Create New Agent** shows why it is unavailable.
- You hold the **Create agents** capability. Without it, the buttons that create an agent are hidden, such as **New Agent** and **Import**, and XTM One refuses to create, copy or import one. You get the capabilities of your groups' roles, else those of the roles of the `All users` group, else those of the platform default role: `Default` at first, which holds every creation capability until an administrator narrows it. Administrators hold every capability. See [How access works in XTM One](/xtm-one/concepts/access/).
- A new agent is private to its creator until shared. Only an administrator can make an agent **Company-managed agent** (open to every user, editable by administrators only).
- The integrations the agent acts through are connected. An OpenCTI registered with XTM One is already an integration, named after the platform, for example **OpenCTI - Cyber Threat Intelligence Platform**: see [Connect agents to your tools with integrations](/xtm-one/build/integrations/).
- The knowledge bases it searches exist and hold their documents: see [Give agents your documents with knowledge bases](/xtm-one/build/knowledge-bases/).

## Choose how to build it

Open :menu[Orchestration > Agents] and click **New Agent**, or click **Create an agent** on the :menu[Orchestration] or :menu[Agent Studio] page. **Create New Agent** offers three ways:

| Card | Use it when |
| --- | --- |
| **Wizard** | You build an agent step by step, with an explanation at each step and a canvas that draws the agent as you go. This page uses it. |
| **Advanced** | You know what you want: pick a template or **From Scratch**, then fill the persona and the required integrations in one form. |
| **Import** | You have an agent file: an XTM One native bundle, or a Microsoft AgentSchema document, in JSON or YAML. See [Import or copy an agent](#import-or-copy-an-agent). |

## Build it with the wizard

The wizard creates nothing until its last click: each step fills a draft, and the canvas on the right shows the agent taking shape. The **Tutorial** button of each step explains it. If you leave the wizard, for example to connect a missing integration, the draft is kept for your session and restored when you come back (**Your unsaved draft was restored.**).

:::steps
1. Pick a starting point. **From Scratch** gives an empty agent; a template gives a persona, default skills and pre-configured assignments, and may require an integration of a given type, shown **required** until you bind one.
2. **Identity**: fill **Agent name**, pick an icon, and write **Description (optional)**. The name and icon show in the agent list, the chat picker, the traces and the audit log, and the description helps colleagues choose the right agent. Under the description, the step may suggest a unit of work, the catalog's closest match to the name and description: click **Use this unit** to count one unit per finished run in ROI once the agent exists, or leave it and pick one later (see [Count what an agent produces](#count-what-an-agent-produces)). Click **Next**.
3. **Persona**: write **Persona / System Prompt**, the standing instructions every chat and run starts from. Say who the agent is, its scope, what it must produce, and when to use each tool and knowledge base. **Generate with AI** drafts a first version from the name and your notes, and reads **Improve with AI** once the field holds text, to rework it; **Prompt library** copies a saved prompt's text into the persona. Click **Next**.

   ::screenshot{id=xtm-one-build-agents-wizard-persona alt="Step 2 of 6 of the agent wizard, Persona: the system prompt of the Velvet Harbor watcher in Persona / System Prompt, Improve with AI above it now that the field holds text, and the Prompt library below."}

4. **Tools**: in **Tools the agent can call**, pick the built-in and custom tools the job needs. Pick nothing to start with the platform's default tool set. Click **Next**.
5. **Integrations**: click each connected integration the agent acts through. Its chip turns to the accent color when bound. An integration gives the agent all its tools until you narrow them on the agent's page. Click **Next**.
6. **Knowledge bases**: in **Knowledge bases to search**, pick the collections the agent should search when it answers. Click **Next**.
7. **Review & create** sums up the agent. Under **Advanced options**, open the ones you need; each returns to the review with **Done**:
   - **Model**: keep **Platform default**, the chat model your administrator chose, which the agent follows when it changes, or search for a model to pin. Pin one only when the agent needs it: a stronger reasoner, or a cheaper model for high-volume work.
   - **Guardrails**: hard rules added after the persona with high priority, such as what the agent must never write. Keep them short and absolute.
   - **Memory**: the four tiers (**Short-term Memory**, **Medium-term Memory**, **Persistent Memory**, **User Memory**) are on by default. Turn them off for an agent that must keep nothing between runs.
   - **Skills**, **Handovers** and **Budget**: procedures the agent loads on demand ([skills](/xtm-one/build/skills/)), the agents it may pass a conversation to, and caps on what one run spends ([run budgets](/xtm-one/use/run-budgets/)). Empty budget fields inherit the platform limits.
8. Click **Create the agent**. The button stays disabled, with the steps still missing, until the agent has a name and a persona and the template's required integrations and knowledge bases are bound. The agent's page opens on **Overview**.
:::

## Give it only the OpenCTI tools it needs

An integration bound to an agent brings all its tools: for OpenCTI, the tools that search and read knowledge, but also those that create, change and delete it. An agent that only reads should get only the reading tools.

The registered OpenCTI integration is managed by the platform: every call carries a token of the person the agent works for. In a chat, that is the person chatting; in a scheduled run, the person the run acts as, the agent's owner by default. The agent therefore never reads more in OpenCTI than that person may. Narrowing its tools limits what it may try, whoever uses it.

:::steps
1. On the agent's page, open **Configuration**, then **Tooling**.
2. In the **Integrations** card, click **Edit**. **OpenCTI - Cyber Threat Intelligence Platform** is marked as bound.
3. Click **All tools** under it. The **Tool Scope: OpenCTI - Cyber Threat Intelligence Platform** dialog lists every tool of the integration.
4. Click **None**, then type `search_opencti` in **Search tools…** and click **Select matching**. Do the same with `get_opencti` and `list_opencti`, so only the tools that search, get and list stay selected.
5. Click **Apply**, then **Save** in the card. The button under the integration now reads the number of tools selected.
:::

::screenshot{id=xtm-one-build-agents-tool-scope alt="The Tool Scope dialog of OpenCTI - Cyber Threat Intelligence Platform for the Velvet Harbor watcher, opened on All tools: every tool of the integration, each with its checkbox and description, their count, the search, the All tools and None buttons, and Apply."}

To make the integration read-only for this agent instead, ask the General Assistant in the chat, for example "Make the OpenCTI - Cyber Threat Intelligence Platform integration read-only on the Velvet Harbor watcher agent". A read-only integration keeps its tools that only read, those named to list, get, search, fetch, query, download and the like, and loses every other one, including a tool whose name does not say it reads and tools added to it later. XTM One enforces it when the agent runs: a write tool is not offered to the agent, and a call that names one is refused, whatever the prompt says. The same integration can stay writable on another agent. Removing the integration from the agent removes the mark.

By default, an agent that may write to OpenCTI does not change the knowledge directly: its changes wait in an OpenCTI [draft](/opencti/use/ingest/drafts/) that a person reviews and approves. The integration decides it with its own Live writes setting, off by default (see [Connect agents to your tools with integrations](/xtm-one/build/integrations/)), and each agent can override it. In the **Integrations** card, click **Edit**, then choose **Writes** under each bound OpenCTI integration:

- **Inherit**: the agent follows the integration, as the line under the field says, or each person's own integration when the agent uses everyone's.
- **Live**: the agent's changes go straight to the knowledge, without review, and the agent also gets `apply_opencti_draft` and `create_opencti_label`. Only an administrator or the person who manages the integration can choose it; for an agent that uses each person's own integration, only an administrator.
- **Draft only**: the agent's changes always wait in a draft for review.

Out of edit mode, the card reads **Writes: Live** or **Writes: Draft only** under the integration when the agent does not inherit. A read-only integration never writes, whatever **Writes** says.

Out of edit mode too, the icon at the end of each bound integration gives its state, and its tip says why it is not connected. When the integration cannot serve the agent, a line under it says why, such as "You have not connected your own account on this integration yet.", or adds "Ask an administrator to authorize it." when you cannot. Its button signs in from the card when you may: **Authorize**, **Re-authorize**, or, for your own account, **Connect your account with** followed by the provider. Otherwise, **Open the integration** opens its page.

An agent that works in a draft stays in it when it consults another agent, hands it a background task or passes it the conversation: that agent reads and writes in the same draft. A draft holds knowledge only, not the platform's settings: while the agent works in one, its tools refuse to change the entity type settings, vocabularies, status templates, decay and retention rules or exclusion lists of OpenCTI, and write nothing. Reading them stays open.

Knowledge bases start read-only too: under **Configuration** > **Knowledge**, each bound knowledge base reads **Read-only (search only)** until you turn on writing for it.

## Choose what it knows about your organization

An agent can start each chat and run with a short profile of your organization, and read the rest of the profile when its work needs it. The profile gives its name, sector, regions, size and risk appetite, then an index of the profile's categories, such as the primary assets and the PIRs, with the size of each and the fields not filled. The agent reads a category with `get_organization`. Nothing else of the profile is loaded into its prompt. The inventory and the CTEM settings are not categories of the profile: the agent reads them with their own tools.

An agent bound to the **Inventory and findings** tools also starts with one line that gives the size of your inventory (assets, software, asset groups and primary assets) and names the functions that query it, such as `search_assets` or `find_assets_running`. That line comes with the tools, whatever the agent's organization context setting.

Your administrator sets the default for every agent, on unless changed, in **Organization context in agents**, under :menu[Administration > Settings > Organization] (see [Choose what every agent receives](/xtm-one/administer/organization-profile/#choose-what-every-agent-receives)). Each agent can override it, and each assignment can override its agent.

:::steps
1. On the agent's page, open **Configuration** > **General**, and click **Edit**.
2. In **Organization context**, choose **Inherit** to follow the platform, **Always** to give the agent the profile whatever the platform says, or **Off** to remove the profile and `get_organization`. **Off** leaves the inventory line of an agent bound to **Inventory and findings**. The line under the field says what is in effect and where it comes from, such as "On, from the platform".
3. Click **Save**.
:::

Give the profile to an agent that ranks, scopes or estimates for your company, and turn it off for one whose job does not depend on it, to keep its prompt short. The **Advanced** form of **Create New Agent** asks it as one switch, **Organization context**, on by default: turned off, the agent is created with **Off**. On an assignment's page, the **Parameters** card of **Overview** has the same field; set to **Inherit**, the assignment follows the agent, then the platform.

## Share it with a team

A new agent is private. To let a group use it:

:::steps
1. Open **Configuration** > **General**, and find the sharing card under **Guardrails**.
2. Turn on **Share with people and groups**, then type in **Search people or groups…** and pick the group.
3. Choose its level: **Read only** (view and use, without editing the configuration), **Can configure** (also edit it), or **Full access (incl. chats)** (also read the other users' chats with the agent and its traces).
4. If XTM One shows **Before you save**, read who newly gets what, and confirm.
:::

Adding a group or a person needs the **Share with groups and people** capability; the grants already saved stay, whatever your roles. Only the agent's owner or an administrator changes who it is shared with and at which level: with **Can configure**, you read the sharing card without changing it, and it says "Only the owner or an admin can change who this agent is shared with and their access level."

The members find the agent in their **Agents** list and can chat with it at once, when their roles hold **Chat with agents**. Sharing lends what the agent carries: they run it with its integrations, MCP servers and custom tools, and with the knowledge bases, skills and prompts attached to it, even those not shared with them. **Before you save** lists them all. With a platform-managed integration such as the registered OpenCTI, each member still reads only what their own OpenCTI rights allow.

A run of a shared agent counts against the agentic quota of the person who starts it, whoever owns the agent: the chats, the **Run Now** clicks, the browser extension and the API calls of the people you share it with spend their own quota, company-managed agents included. The work such a run triggers, such as an agent it consults, a conversation it transfers or a task it delegates, counts for the same person. The runs nobody starts count against your quota and your groups' limits, as the owner: schedules, webhooks, events and the work item inbox. So do a channel message from a sender the platform did not verify, and a run with no account behind it, such as the public widget's or an A2A partner's task. When your quota stops such a run, a person it answers reads "The agentic execution quota this agent is charged to is spent for the current period. Please contact the owner of the agent or your administrator, or wait for the quota to reset.", never your figures; a visitor with no account reads that the service is at capacity.

The cost of every use of your agent counts for your department in [Platform Insights](/xtm-one/use/platform-insights/), whoever starts it and however the agent is reached. An agent that yours consults or hands work to counts its cost for its own owner. A built-in agent has no owner: each use counts for the person behind it. An administrator can charge an agent's cost to another person instead, and move the quota of the runs nobody starts with it: see [Charge its cost to another person](#charge-its-cost-to-another-person). Administrators set the quotas in [Settings](/xtm-one/administer/settings/#usage-and-quotas).

Your personal integrations bound to the agent are lent too: the members act with your account wherever the agent runs, in chats, assignments, flows and channels. Under the sharing card, **Lent to the people this agent is shared with** has one switch per integration. Turn one off to withhold it: the agent then runs without it for them, in their chats and in the runs they start, and nothing takes its place. An assignment does not lend it either through its own integrations of **Prompt & Bindings**. **Before you save** offers the same choice with **Don't lend it through this agent**. Anyone who can edit the agent withholds an integration; only you lend it again. Levels, company-managed agents and the confirmation are explained in [Share agents and resources](/xtm-one/build/sharing/).

On a company-managed agent, an administrator can also turn on **Hide activity from non-admins** in **Configuration** > **General**: the agent's runs, traces, work items and shared state are then visible only to administrators and to its owner. The other users still use the agent and see the runs made as them.

When the agent's owner loses access to a bound integration, for example because its share was revoked, the sharing card warns that the owner no longer has access to it. The agent's runs then refuse that integration's tools until the owner gets access back. Whoever can edit the agent clicks **Remove binding** to unbind it, or opens the integration from its name.

A handover lapses the same way. When the agent no longer reaches an agent it hands work to, because its owner lost access to that agent, or because the target of a company-managed agent is no longer company-managed, XTM One keeps the handover and marks it **Deprecated**. It grants nothing until the target is shared back, then works again on its own. The people who can edit the agent read "A handover of this agent is deprecated" on its page, with the target, or "An agent you cannot open", and **Remove handover**. A person who may open the target still reaches it in their own chats; the others read in the chat that the handover is inactive. On an assignment's page, a notice says when the person its runs act as cannot reach the target, and a run that went without it says so in its result, under "Inactive handovers". A handover to an agent whose fleet does not expose it reads **Refused** instead: ask the fleet's owner to expose the target, or remove the handover.

## Give it to another person

When a colleague takes over the agent's work, transfer the agent to them: they become its owner, and its assignments follow it. The owner of a personal agent can transfer it, and an administrator can transfer any agent. Nobody transfers a built-in agent: duplicate it, then transfer the copy. An agent of Platform Health can be neither transferred nor duplicated.

:::steps
1. On the agent's page, click **More actions**, then **Transfer ownership**.
2. In **New owner**, type at least two letters of the person's name or email, then pick them. Only active accounts are listed.
3. To keep editing the agent, turn on **Keep edit access**: you stay in its sharing with **Can configure**, without its chats. Turned off, you lose access unless the agent is shared with you another way, such as through a group.
4. Click **Transfer**. If XTM One shows **Before you save**, read what the new owner gains use of, then click **Transfer**.
:::

::screenshot{id=xtm-one-build-agents-transfer alt="The Transfer agent dialog of the Velvet Harbor watcher: New owner, to search by name or email, Keep edit access turned off, and Cancel and Transfer, Transfer disabled until a person is picked."}

**Agent transferred** names the new owner and says whether you keep edit access. The automatic runs of a private agent act as its owner, so its assignments now run as the new owner. From the transfer on, the new owner also carries the agent's cost and the quota of its runs nobody starts, such as its scheduled assignments, unless an administrator charged them to someone; the usage before it stays counted for you. Without edit access, you go back to the agents list, unless you are an administrator. When the person already owns the agent, XTM One shows **Nothing changed**.

The dialog says why a transfer is refused: "You are not allowed to transfer this agent.", "That person was not found." or "That person's account is deactivated.". When AI is turned off on the platform, **Transfer ownership** is unavailable. An administrator can also pick another person in the **Owner** field of the sharing card, in **Configuration** > **General**. Through the API, the transfer is `POST /api/v1/agents/{id}/transfer`.

:::example[Sophie Laurent hands the Velvet Harbor watcher over to Camille Roux]
In December 2026, Sophie Laurent moves to the AI platform team, and Camille Roux takes over the monitoring of Velvet Harbor. Sophie opens the Velvet Harbor watcher, clicks **More actions**, then **Transfer ownership**. In **New owner**, she types `cam` and picks Camille Roux.

She turns on **Keep edit access**, to tune the persona while Camille settles in, and clicks **Transfer**. **Agent transferred** reads "Camille Roux now owns "Velvet Harbor watcher". Its automations follow it." The watcher's assignments now run as Camille.
:::

## Test it in the chat

:::steps
1. On the agent's page, click **Chat with Agent**. The chat opens with the agent selected.
2. Ask what the agent is for, the way its users will ask it. While it works, the chat shows **Using tools…**.
3. Hover the answer and click the icon next to its time. **Reasoning details** counts the iterations and the tool calls, and lists each tool called: open one to see what it was given and what it returned. Check that the agent searched the knowledge base when the question needed it, and called only the tools you expected. An administrator also gets **View trace**, the whole trace of the run, when traces are recorded.
4. Rate the answer with **Helpful response** or **Not helpful**. The ratings of everyone who uses the agent gather in its **Feedback** tab.
5. Change the persona from **Configuration** > **General** (**Edit**, then **Save**) and ask again until the answers hold.
:::

::screenshot{id=xtm-one-build-agents-chat-test alt="Camille Roux tests the Velvet Harbor watcher: asked what changed in Velvet Harbor's infrastructure this winter, it names the two reports of Example CERT, the look-alike booking domains of 16 December 2025 and the new hosting of 23 December, and suggests blocking the domains at the mail gateway."}

Every saved change of the persona is a version in **Versioning**, to compare and roll back. The general settings also hold the **Platform routing model** choice: a lightweight model your administrator sets, suited to an agent that takes a narrow, repeated decision such as classifying or routing.

The **Model** field of **Configuration** > **General** warns when a provider is retiring a model. The model's row shows a warning icon and reads "Retires on" with the date, followed by "replaced by" and the replacement model when the provider names one; without a date, it reads "Being retired", or "Being retired by its provider" when the provider names no replacement either. Once picked, the field adds "retires on" and the date, or "being retired", after the model's name. Dates are in Coordinated Universal Time (UTC). Only the Filigran AI Gateway reports retirements, so a model of another provider never shows the warning, and the wizard's **Model** option does not show it either. Move the agent to the replacement, or to **Platform default**, before that date.

## Make it answer with one decision

A decision agent answers one closed question with one of the labels you declare, instead of writing a reply. Each turn hands its input to the **Decision Model** your administrator set in [Settings](/xtm-one/administer/settings/#ai-and-models), with the persona as the question. It calls no tools and runs no reasoning loop, so it answers fast and the same way every time. Use it as a gate in front of the agents that do the work: another agent consults it, a person asks it in the chat, or an OpenCTI playbook step calls it.

:::steps
1. On the agent's page, open **Configuration** > **General**, and click **Edit**.
2. In **Model**, pick **Decision model**. **Temperature**, **Max Iterations** and **Reasoning Effort** leave the card: a decision agent does not use them.
3. In **Decision labels**, give each answer a label and a description that tells the model when to pick it. A label is the value callers branch on, such as `still_malicious`: letters, digits, `_`, `-` or `.`, without spaces. Click **Add label** for more, up to 16; two at least.
4. In **Confidence floor**, type a number from 0 to 1, such as `0.8`, or leave it empty to always get the best label. Under the floor, the agent answers `uncertain`, so the caller can hand the case to a person or another agent. No label can be named `uncertain`.
5. Choose the **Answer format**:
   - **Decision as JSON**, the default, answers the label, its confidence and the probability of each label.
   - **Label on the STIX bundle** answers the STIX bundle of the input unchanged, with a label naming the decision on its objects, for the next filter of an OpenCTI playbook. **Label prefix** goes before the decision: `decay-` gives `decay-still_malicious`, and the field lists every label it can add. **Label these object types** names the STIX types to label, such as `indicator`; left empty, the first object of the bundle gets it, the base element of the playbook.
6. In **Persona / System Prompt**, write the question, such as "Is this indicator still malicious?". Left empty, the agent asks "Pick the label that best describes the input."
7. Click **Save**. It stays disabled while a field is wrong, such as a label declared twice, and the field says why.
:::

::screenshot{id=xtm-one-build-agents-decision alt="The General card of the decision agent Hotel sector relevance in edit mode: Decision model in Model, the labels hotel_sector and other with their descriptions, Add label, 0.8 in Confidence floor, Label on the STIX bundle in Answer format, and relevance- in Label prefix, which adds relevance-hotel_sector, relevance-other or relevance-uncertain."}

A decision as JSON reads `{"decision": "still_malicious", "confidence": 0.93, "probabilities": {...}}`. Under the floor, `decision` is `uncertain` and `model_choice` keeps the label the model picked. An input too long for the model is cut, and the answer adds `"input_truncated": true`.

Every way of reaching the agent gets this answer: the chat, another agent that consults it or hands it the conversation, an AI feature of a connected platform, an A2A partner, a messaging channel and the API. An assignment never runs it: its runs fail with "A decision agent answers one choice question per turn and runs no assignment: consult it from another agent, or call it from a playbook or a chat."

A turn answers an error instead of a decision when the input is empty, when the call to the model fails, and when no **Decision Model** is set on the platform: that error says where an administrator sets it. With **Label on the STIX bundle**, an input without a STIX bundle answers "This decision agent labels a STIX bundle, and the input carries none.", and a bundle with no object to label errors too.

Out of edit mode, the **Model** of the card reads **Decision model**, and **Decision labels** lists the labels, the floor and the answer format. The agent list and the **Overview** show **Decision model** as its model too. An agent that needs a quick judgement inside its own work keeps its model instead, and consults a decision agent through a handover of type **Consult**.

:::example[Sophie Laurent gates the triage playbook with a decision agent]
Camille Roux's OpenCTI playbook asks the built-in **CTI STIX Transformer** to add the `hotel-sector` label to the new reports about hotels: a full agent run for each report. On 20 April 2026, Sophie Laurent replaces it with a decision agent. She creates **Hotel sector relevance** with the **Advanced** form, then sets in **Configuration** > **General**:

| Field | Value |
| --- | --- |
| **Model** | **Decision model** |
| **Decision labels** | `hotel_sector`: `The report names hotels, hotel booking systems, front desks or hotel guests as targets or victims.` |
| | `other`: `The report is about another sector, or names hotels only in passing.` |
| **Confidence floor** | `0.8` |
| **Answer format** | **Label on the STIX bundle** |
| **Label prefix** | `relevance-` |
| **Label these object types** | Empty: the report, base element of the playbook |
| **Persona / System Prompt** | `Is this report about the hotel sector?` |

She shares it with the **CTI team** group, and Hélène Marchetti binds it to `cti.stix_transformer` (see [Choose which agent answers each AI feature](/xtm-one/administer/intents/)). Camille picks **Hotel sector relevance** as the **AI agent** of the **Transform with AI agent** step. Each report now leaves the step labelled `relevance-hotel_sector`, `relevance-other` or `relevance-uncertain`. A **Match knowledge** step sends the first to the triage and the last to Camille, who reads the report herself.
:::

## Give it recurring work with an assignment

An assignment is a task the agent runs on its own: a prompt, and a trigger that says when. An agent can carry several, each with its own history of runs. Creating one needs the **Create automations** capability.

:::steps
1. On the agent's **Overview**, click **Add Assignment**. The **New Assignment** panel opens.
2. Fill **Assignment name**.
3. Choose the trigger:
   - **Schedule**: on a cron expression. Pick a preset, such as **Monday at 9 AM**, or type it in **Custom cron**. The expression is read in Coordinated Universal Time (UTC), not in your time zone: Monday 08:00 in Paris is `0 6 * * 1` in summer and `0 7 * * 1` in winter.
   - **Webhook**: when another tool calls the assignment's own URL, generated after creation. See [Start an agent from another tool with a webhook](/xtm-one/use/webhook-triggers/).
   - **Event**: when a bound integration reports an event, such as a new email, a Slack message, or a Jira issue created, assigned or moved to another status. Offered only when one of the agent's integrations sends events: pick it in **Integration**, then the event in **Event Type**. XTM One reads Jira every minute, from the moment the assignment exists, and runs once per change. Jira can also call XTM One as soon as an issue changes: see [Advanced tuning](/reference/xtm-one/configuration/#advanced-tuning) in the configuration reference. Once its calls arrive, XTM One reads Jira every 15 minutes only, as a safety net.
   - **Manual**: only when someone clicks **Run Now**. Manual input fields, shown in a form at each run, are added later under **Input Parameters**. A **Select** field lists its choices in **Options**: press Enter after each one. Its **Default value** is one of them, or **No default**.
   - **Work item**: the agent's inbox, which picks up the work items due for this agent. See [Give agents recurring work](/xtm-one/use/work-items/).
   - **CTEM signal**: when the CTEM loop records a signal or its scope gate changes the signal's verdict. In **Starts a run when a signal is**, pick **Recorded**, **Triaged** or **Recorded or triaged**. The optional **Trigger path**, **Verdict**, **Lens**, **Subject kind** and **Source** narrow the signals; left empty, each takes **Every signal**. The agent reads the signal with `list_ctem_signals`, within the permissions of the identity it runs as. A signal recorded by an integration reaches only an assignment that runs as an administrator. Offered only when the platform runs in its XTM One mode.
   - **CTEM case**: when a CTEM case changes. In the optional **Starts a run on**, pick the events, such as **CTEM case opened**, **CTEM case resolved**, **CTEM case past its SLA**, **CTEM case validation finished** or **CTEM case check asked for**, when a person asks for a check of an open case; left empty, it reads **Every case event**, all 14 of them. Each matching event starts a run, within the runs the assignment allows in parallel, for a case the identity it runs as can see. The agent reads the case with `get_ctem_case`, within that identity's permissions. Offered only when the platform runs in its XTM One mode. Through the API, it is a `platform_event` trigger on case events, such as `ctem_case.opened`.
4. In **Action prompt**, write what the agent must do at each run. It comes on top of the persona: say the period, the output and who it is for.
5. On a company-managed agent, an administrator chooses in **Run as** whose identity the automatic runs use: their integrations, model and memory. A private agent's automatic runs act as its owner. A manual run always acts as the person who clicks **Run Now**.
6. Click **Create Assignment**. Its page opens from the **Assignments** list of the agent's **Overview**.
:::

A CTEM case that no automation works offers **Add a case automation**: pick the agent, and **Continue** opens this panel on its page. The panel comes filled with the name **Work CTEM cases** and the **Platform event** trigger on a case opened or reopened. Once created, its trigger reads **CTEM case**, as does any trigger on case events alone without a filter. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

On the assignment's page, **Overview** holds the trigger, the run-as identity and the parameters. Under **Output visibility**, **Show as notification** (off by default) sends a bell notification when a run completes, and **Show in latest results** lists the result in the dashboard digest. Under **Safety & reliability**, **Simulate without executing actions** stubs every tool call, so the runs only describe their plan: use it to try an assignment that writes, and turn it off once the plan is right. **Prompt & Bindings** narrows the integrations and knowledge bases the assignment uses, **Channels & Bots** posts its result to a messaging channel, and **Activity** lists its runs. **Run Now** starts a run at once; **Pause** and **Resume** stop and restart its trigger.

An event an integration pushes to a busy assignment, such as a Slack event, a Microsoft Graph notification or a provider's webhook, waits behind the runs no worker has started yet. When a started run holds every slot of the assignment, the event runs only if the deployment queues such events, which it does not by default (`INTEGRATION_EVENT_QUEUE_ENABLED`, see [Webhook delivery](/reference/xtm-one/configuration/#webhook-delivery) in the configuration reference). The event is then not lost: **Activity** lists a skipped run, "Skipped: the assignment was busy with a run already started and its event queue is off", and an administrator re-runs it from [Platform Health](/xtm-one/administer/platform-health/).

The event assignments a built-in agent ships with, such as the CTEM listeners **New relevant threat** and **OpenAEV results into cases**, always queue such an event, whatever `INTEGRATION_EVENT_QUEUE_ENABLED` says, and start it once a slot frees. The assignments you add follow the variable, those you add to a built-in agent included. On those built-in assignments, when the run of an entity's event has not started yet, a later event of the same entity replaces its event instead of queuing a second run: an OpenCTI creation or update of the same object, or the same OpenAEV event on the same resource. The run then reads the entity as the latest event gives it. An OpenCTI deletion keeps a run of its own.

::screenshot{id=xtm-one-build-agents-assignment alt="The Overview of the assignment Weekly Velvet Harbor brief, shared by Sophie Laurent: Active, Scheduled on 0 6 * * 1 with 2 runs, an AI-generated label turned on, and every knowledge base of the agent read through RAG."}

An assignment run that hands work to background tasks gathers their results the way a chat does. The agent merges the results of its finished tasks into one store of the run, `$collected`, with `collect_task_results`, and passes it whole to a write tool, such as `create_opencti_indicators_from_collected`, instead of retyping it. The store lasts two hours after its last change, so a run resumed after a pause still holds it. While the run holds it, a write call that carries a long collected field retyped with changes is refused and not run: the agent passes the field by its path, such as `$collected.rules[3].pattern`, and XTM One writes the collected text as it is. The run cannot pass its work on through a **Transfer** handover until the agent releases the data with `clear_collected`.

### Skip the runs with nothing to do

An assignment woken by every event or every schedule often has nothing to do. Two gates, on its **Prompt & Bindings** tab, stop such a run before it spends anything. Click **Edit** on the **Action Prompt** card to set them:

- **Tool check** calls one read-only tool of the agent, such as `list_work_items`, with the JSON object of **Tool arguments (JSON)**, and says when the run goes ahead: **Runs when the result is not empty** (the default), **Runs when the result is empty**, or **Runs when a field matches**: a **Field path** such as `$.status` that **is one of**, **is none of** or **contains** the **Values**. The platform calls the tool without any model: a run whose check fails is skipped, with no tokens spent. A check whose tool fails, or returns nothing to test, never blocks the run. A check that names a tool the agent does not have, or an object that no longer exists, skips every run as misconfigured, and the run's summary says so. When the agent holds the tool through several integrations of one kind, such as two Slack workspaces, a run started by an integration's event checks the tool of the integration that sent the event.
- **Gate prompt** asks the model whether to run, after the tool check, for example "Is this a question I should answer? YES or NO."

The card sets one check. From the chat, the General Assistant can add up to three more to it, in one of two ways: checks that must all pass, or alternatives, where the run goes ahead as soon as one check passes and is skipped only when every one fails. Saving the card keeps them. A skipped run's summary starts with "Skipped: gate check" and names each check that failed.

A tool that may answer plain text instead of data gives the check nothing to test. The assignment is still saved, and its **Tool Check** card warns "This check may never be evaluated", naming the tool: every run then starts. When other checks of the chain still decide, it reads "Part of this check may never be evaluated". Use a tool that answers data, or a gate prompt. A tool of an MCP server or a custom tool is never named, as XTM One cannot tell what it answers.

## Charge its cost to another person

The owner of an agent carries its cost, and the quota of the runs nobody starts. When another person should pay for it, such as the head of the team that uses it, an administrator charges the agent to them. Their department then carries the whole cost of the agent: chats, assignments, the agent's accounts and the calls of other agents. The quota stays apart: a run a person starts always counts against that person's quota, and the runs nobody starts, such as schedules, webhooks, events and the work item inbox, move to the person charged only when the administrator says so. The owner, the people who may use the agent and the account its runs act as do not change.

:::steps
1. On the agent's page, open **Configuration** > **General**, and click **Edit**.
2. Under **Organization context**, **Cost charged to** names who pays now. Click **Change**.
3. In **Person**, type at least two letters of the person's name or email, then pick them. Only active accounts are listed.
4. In **Starts**, keep **From now**, or pick **From a past day** and set the **First day**, today or earlier, in Coordinated Universal Time (UTC).
5. To make the person's agentic quota carry the runs nobody starts too, turn on **Also move the quota of runs nobody starts**, off by default. Check that their quota covers those runs: once it is spent, they start nothing until it resets. Off, those runs count against the owner's quota, or for a built-in agent against the quota of the account the run acts as.
6. Click **Charge this person**.
:::

::screenshot{id=xtm-one-build-agents-cost-carrier alt="The Charge the cost dialog of the Velvet Harbor watcher: its whole cost counts for this person's department, Person to search by name or email, Starts on From now as past usage does not change, Also move the quota of runs nobody starts turned off, and Cancel and Charge this person, disabled until a person is picked."}

The choice is saved at once, apart from the rest of the form, and recorded in the [audit log](/xtm-one/administer/audit-logs/). With **From now**, only the new usage counts for the person. With **From a past day**, [Platform Insights](/xtm-one/use/platform-insights/) also moves to them the cost stored since that day, which can take a few hours; a choice made after that day is replaced. The quota moves from now on only, whatever the day: the quota already spent does not move.

Under the field, a line says since when the person pays, and whether the quota follows: "Their department carries the whole cost, and their quota the runs nobody starts." or "Their department carries the whole cost. The quota does not follow." **Change** opens the dialog on the person charged, so you can turn the quota switch on or off alone; **Charge this person** stays disabled until something changed. When nobody is charged on the agent, the field names the person chosen on its [fleet](/xtm-one/build/fleets/#charge-a-fleet-to-a-person), with "Chosen on its fleet. A choice here wins over it.", else the owner. When the fleet's choice moved the quota too, the line reads "Chosen on its fleet, with the quota of the runs nobody starts. A choice here wins over it." On a built-in agent, it reads **Whoever uses it**: each use counts for the person behind it.

**Clear** stops charging the person. Confirm with **Stop charging**: the cost goes back to the person chosen on the fleet, else to the owner, or to whoever uses a built-in agent, and so does the quota of the runs nobody starts when it had moved. Past usage does not change. When the account of the person charged is deactivated, the field warns that the owner pays until you choose someone else.

Only administrators see the field, and only in edit mode. An agent with the **Platform Insights** tools can charge an agent for an administrator too. Through the API, `GET /api/v1/insights/carriers` lists the agents and fleets charged to someone, and `PUT /api/v1/insights/carriers` charges one, with `kind` (`agent` or `fleet`), `id`, `person` (an account's id or email, empty to stop charging), an optional `since` day and `quota` (`true` to move the quota of the runs nobody starts, `false` when absent).

:::example[Hélène Marchetti charges the Velvet Harbor watcher to Camille Roux]
In May 2026, the CTI team chats with the Velvet Harbor watcher every day, and its Monday brief runs every week. Each analyst's chats spend their own quota, but the whole cost counts for the department of Sophie Laurent, its owner, and the brief, which nobody starts, spends her quota. On 4 May, Hélène Marchetti decides that Camille Roux, who leads the monitoring of Velvet Harbor, pays for it.

She opens the watcher's **Configuration** > **General**, clicks **Edit**, then **Change** under **Cost charged to**. In **Person**, she types `cam` and picks Camille Roux. In **Starts**, she picks **From a past day** and sets 1 May 2026 in **First day**. She turns on **Also move the quota of runs nobody starts**, and clicks **Charge this person**.

Within a few hours, the watcher's cost since 1 May counts for Camille's department in Platform Insights, while the quota Sophie spent stays spent. From now on, the Monday brief spends Camille's quota, and each analyst's chats still spend their own. Sophie still owns the watcher, and the brief still runs as her.
:::

## Charge its automatic runs to a department

[Platform Insights](/xtm-one/use/platform-insights/) splits the cost of the models by department. The whole cost of an agent counts for the department of the person who carries it: the person an administrator charged it to, else its owner. An owner with no department counts in **Unassigned**.

A built-in agent has no owner, so each use counts for the person behind it: the person chatting, the person who clicks **Run Now**, or the person an administrator picked in **Run as**. The usage nobody started counts for its **Cost department** instead: an assignment run acting as the administrator account the built-in agents belong to, a webhook call or a channel bot's answer. Without one, it counts for the cost department of the [fleet](/xtm-one/build/fleets/#change-copy-or-delete-a-fleet) the agent belongs to, else for that account's department.

:::steps
1. On the agent's page, open **Configuration** > **General**, and click **Edit**.
2. In **Cost department**, after **Cost charged to**, pick the department. The list holds the departments of :menu[Administration > Settings > Organization > Departments]. Without any, it says to create them there.
3. Click **Save**.
:::

Only administrators see **Cost department**, and only in edit mode. On any other agent, a department set there is kept but not applied, and the line under the field says why: "Not applied: this agent has an owner, whose department carries its whole cost." or, once the agent is charged to a person, "Not applied: the person charged for the cost carries it all, with their department." Clear the field to fall back on the fleet's department. Deleting the department in the settings clears it too. A built-in agent keeps its cost department across releases. The General Assistant can also set it by the department's name, when an administrator asks.

The department is recorded with each usage when it happens, so a change counts from then on. To move the usage already stored, an administrator clicks **Apply the mapping to history** in the departments settings, then **Apply to history**. Every stored usage is then counted again with today's departments and cost departments, for the person who carried it at the time. An agent with the **Platform Insights** tools can do it for an administrator, from a given day on. See [Set up the platform in Settings](/xtm-one/administer/settings/#organization).

## Count what an agent produces

To count an agent's work in ROI, declare the unit of work its runs deliver, such as one threat report triaged. Its finished runs then count in the **ROI** section of the agent's **Value** tab, on the [Value page](/xtm-one/use/value/) and in the **Outcomes** tab of [Observability](/xtm-one/administer/observability/). The catalog gives each unit the minutes it takes a person by hand and the hourly rate of the role: [How XTM One computes the value of agents' work](/xtm-one/concepts/value-methodology/) explains the figures. Declaring a unit and reading the figures start no run and call no model.

:::steps
1. On the agent's page, open **Configuration**, then **Outcomes**. Until a unit is declared, the card says that the agent is not counted in ROI.
2. Click **Pick a unit**, then search **Unit of work**: the catalog's **Security units** come first, then the **Custom** units of your organization. An administrator also gets **Manage units**, to change the catalog in [Settings](/xtm-one/administer/settings/#organization).
3. Choose the **Counting mode**:
   - **Per run**: each finished run counts **Units per run**, a whole number from 1 to 10,000.
   - **Per output item**: each item of the list at **Output path** in the run's JSON output counts one unit, for example `result.contracts`. Offered only to an agent that answers with a JSON output schema; otherwise it reads **Needs a JSON output schema.**
   - **Per work item**: each work item the run completes counts one unit.
4. Click **Save outcomes**.
:::

The card then shows the unit and the counting mode, with **Edit** and **Stop counting**; only the people who can edit the agent see them. An agent in a fleet counts the fleet's unit, marked as inherited from the fleet, until you click **Customize**; **Reset to inherited** returns to the fleet's. A built-in agent ships with its own unit, of **Origin** **Default**: an administrator can **Customize** it, and **Reset to default** brings it back. An assignment counts the agent's unit unless it declares its own, in the same card under **Prompt & Bindings** on the assignment's page. The agents of a built-in fleet [reset to its factory state](/xtm-one/build/fleets/#reset-a-built-in-fleet-to-its-factory-state) count only from the reset: their earlier runs and their cost leave the figures, and keep their traces.

On the agent's **Value** tab, the **ROI** section comes first, above the run budget. It reads its figures over **Last 7 days**, **Last 30 days** (the default) or **Last 90 days**:

| Card | What it says |
| --- | --- |
| **Hours saved** | The time the counted runs and chat deliverables spared people, with how many of each. |
| **Net value** | What that time is worth minus what the agent's model calls cost over the window, chat included, with the cost under it. |
| **Review rate** | The share of the counted runs a person reviewed. Click it to list the ones nobody reviewed yet under the agent's **Activity**, and review them as in [Review what agents did](/xtm-one/use/work-history/). |

Under the cards, **How this is computed** gives the formula with the agent's own numbers, and **Assumptions** the minutes and rates behind them. While some of them are still the catalog's defaults, a note says the figures are estimated, with a link to **Units and rates**. When the window counted nothing, **Widen the window** moves to a longer one. An agent without a unit shows **Pick a unit**, which opens **Outcomes**, to the people who can manage it; the others are told to ask its owner. What the agent finished in a chat, such as a deck, counts in the same figures: **How this is computed** shows it as the **Chat (estimated)** line, and the **From chat, estimated** card under the section details it. See [Count what agents finished in a chat](/xtm-one/use/value/#count-what-agents-finished-in-a-chat).

An administrator always reads the agent's totals. Anyone else reads them once enough people used the agent over the window: as many as **Smallest group shown apart**, five by default, which an administrator sets in [Settings](/xtm-one/administer/settings/#organization) under **Rates by role**. Below that, the section shows only your own use, under **Your use of this agent**, without the review link and the assumptions; if you did not use the agent, it says that the totals are hidden.

::screenshot{id=xtm-one-build-agents-roi alt="The ROI section of the Velvet Harbor watcher's Value tab over the last 30 days: the hours its weekly brief saved, its net value after the model cost, its review rate, the note that some minutes and rates are catalog defaults, and how the figures are computed."}

In the list view of :menu[Orchestration > Agents], the **Net value (30d)** column gives each agent's figure over the last 30 days, or **Value (30d)** when the deployment hides costs. An agent without a unit reads "-", with **Declare a unit** for the people who can edit it. An agent whose totals are hidden from you also reads "-": its tip gives your own use, and the row sorts after the figures.

:::example[Sophie Laurent builds the Velvet Harbor watcher]
At Grand Meridian Hotels, Camille Roux and the CTI team want a summary of every new OpenCTI report on Velvet Harbor, the intrusion set behind the fake summit booking of 9 January 2026. Sophie Laurent, the AI engineer, builds the agent on 12 April 2026. In the wizard she picks **From Scratch**, then:

| Step | Field | Value |
| --- | --- | --- |
| **Identity** | **Agent name** | `Velvet Harbor watcher` |
| | **Description (optional)** | `Summarizes new OpenCTI reports on Velvet Harbor for the CTI team.` |
| **Persona** | **Persona / System Prompt** | `You are the Velvet Harbor watcher of Grand Meridian Hotels' CTI team. When asked about Velvet Harbor, search OpenCTI for the reports on the intrusion set published since the date given, read each one, and write a summary: what is new, the techniques and indicators named, and whether our hotels in France and Spain are named or exposed. Check the incident response policy in the knowledge base to say whether the finding must be escalated, and quote the policy section. Link each report in OpenCTI. Say clearly when you found nothing new.` |
| **Tools** | **Tools the agent can call** | Nothing picked: the default set |
| **Integrations** | | **OpenCTI - Cyber Threat Intelligence Platform** |
| **Knowledge bases** | **Knowledge bases to search** | **Grand Meridian security policies** |
| **Model** | | **Platform default** |
| **Guardrails** | | `Never create, change or delete anything in OpenCTI. Never copy guest personal data into a summary.` |

After **Create the agent**, she narrows **OpenCTI - Cyber Threat Intelligence Platform** to the tools matching `search_opencti`, `get_opencti` and `list_opencti`, and shares the agent with the **CTI team** group in **Read only**. In **Chat with Agent** she asks "What is new on Velvet Harbor since 1 April 2026?". The answer lists the new reports with their OpenCTI links, quotes the escalation section of the incident response policy, and **Reasoning details** shows calls to `search_opencti` and the knowledge base search only. Camille Roux now finds **Velvet Harbor watcher** in her **Agents** list.

Last, Sophie clicks **Add Assignment** and creates **Weekly Velvet Harbor brief**: trigger **Schedule**, **Custom cron** `0 6 * * 1` (Monday 08:00 in Paris in summer time), **Action prompt** `Summarize what is new on Velvet Harbor in OpenCTI over the last seven days for the CTI team, with the escalation the incident response policy requires.` She turns on **Show as notification** and posts the result to the CTI team's channel from **Channels & Bots**. Every Monday morning, the brief runs as Sophie and the CTI team reads it before the weekly meeting.

To show what the brief is worth, Sophie opens **Configuration** > **Outcomes**, clicks **Pick a unit** and picks **Threat report triaged for relevance** in **Unit of work**, with **Per run** and **Units per run** `1`, then **Save outcomes**. From the next brief on, the **ROI** section of the agent's **Value** tab counts each run: 20 minutes of an analyst's work by hand, minus 3 of review, at the catalog's rate of $88.73 an hour, about $25 a week before the model cost.
:::

:::xtm-one[Build or change an agent from the chat]
The General Assistant builds agents too. Describe the agent in the chat: it creates it with its model, tools, read-only integrations and knowledge bases in one step, lists the integrations it bound, and runs it once on a prompt so you see an answer before anything is scheduled. To try an agent that sends or writes, ask for a dry run: its reads run live, and each write is logged and answered as not executed. It can also share an agent with a group or with named colleagues who have an account. It acts as you, with the same checks as the screens.
:::

## See who uses it

The **Adoption** view of an agent's **Observability** tab says who uses the agent, how much, and who has access but does not use it. Check it once you have shared the agent, before you change its persona or its sharing. It reads what is already recorded: it starts no run and calls no model.

:::steps
1. On the agent's page, open **Observability**, then **Adoption**. The tab is there for the agent's owner, the administrators and the people it is shared with in **Full access (incl. chats)**.
2. Pick the window: **7D**, **30D** (the default), **90D**, **6M** or **1Y**.
3. Read the cards, then who is behind them in the lists.
:::

::screenshot{id=xtm-one-build-agents-adoption alt="The Adoption view of the Velvet Harbor watcher's Observability tab on 30D: one active user of the two people with access, her messages and conversations, no rating yet, the cost per request and the agentic executions, then the daily activity, and Camille Roux in Top users."}

The people with access are the agent's owner, the people and the members of the groups it is shared with, active accounts only. On a company-managed agent open to every user, they are every active account, and **Active users** reads **Every user may use it**.

| Card | What it counts over the window |
| --- | --- |
| **Active users** | The people who sent the agent at least one message, out of the people with access, and the change against the previous window. |
| **Adoption rate** | The share of the people with access who were active. |
| **New users** | The people whose first message to the agent falls in the window. Under it, how many used it before and not since. |
| **Not using it** | The people with access who sent it no message. |
| **Messages** | The messages people sent to the agent, their conversations, and the change against the previous window. |
| **Avg messages / user** | The messages per active user. Messages of a conversation with no account behind it are counted apart, such as "Plus 3 anonymous messages". |
| **Satisfaction** | The share of positive ratings among the agent's rated answers, with how many ratings and comments. |
| **Avg cost / request** | The model cost of the agent's traces, divided by their number. Hidden when the deployment hides costs. |
| **Agentic executions** | What the agent counted against the agentic quotas. Quotas count by period, monthly by default, so the card adds whole periods, "Since" the first day of the first one. |

**Daily activity** draws the messages and the active users of each day, in Coordinated Universal Time (UTC). **Top users** and **Least active users** rank the five most and least active people by messages. On a private or shared agent, **Not using it** names up to 50 people with access, each with "Last used" and the date, or "Never used"; on a company-managed agent open to every user, it gives only their number. **Channels** splits the messages by where they were sent, such as the chat or a messaging app, and **Users** lists the active people, up to 500, with their messages, conversations, ratings, last and first use. Through the API, the view is `GET /api/v1/agents/{id}/adoption?period=30d`.

:::example[Sophie Laurent checks that the CTI team uses the watcher]
On 12 April 2026, Sophie Laurent shares the Velvet Harbor watcher with the **CTI team** group. In the afternoon, she wants to know whether the analysts use it: she opens the watcher, then **Observability** > **Adoption**, and keeps **30D**.

**Top users** puts Camille Roux first, with her two conversations of the morning: whether 203.0.113.10 is known, and what changed in Velvet Harbor's infrastructure. **Satisfaction** reads "0 ratings, 0 comments": nobody has rated an answer yet. Sophie asks the CTI team to rate each answer with **Helpful response** or **Not helpful**, which tells her what to change in the persona. A month later, she opens **Adoption** again to read the ratings, and **Not using it** for the analysts who never asked it anything.
:::

## Let Platform Health improve it

Platform Health is the platform's built-in supervisor. Its own agents read the agents you opt in: they diagnose them from their conversations, ratings and costs, consolidate their memories, and measure a better persona, skill or assignment prompt on copies before proposing it. Nothing changes on your agent until one of its managers approves a proposal.

Platform Health works only once an administrator turns on **Platform Health for XTM One**, off by default, under **Status** in :menu[Administration > Settings > Agents and automations > Platform Health], and only on the agents its **Supervision scope** covers. See [Set up the platform in Settings](/xtm-one/administer/settings/#agents-and-automations).

:::steps
1. At the bottom of the agent's **Overview**, under its configuration, find the **Improvement by Platform Health** row.
2. Turn on **Opt in to improvement**. Only the people who can manage the agent change it; the others read "Only the agent's managers can change this."
3. **Let Platform Health improve this agent?** says what Platform Health reads once the agent is opted in, and who sees it. Click **Turn on**.
:::

::screenshot{id=xtm-one-build-agents-health-opt-in alt="The Improvement by Platform Health row at the bottom of the Velvet Harbor watcher's Overview: Opt in to improvement turned on, the badge No proposal awaits approval, and the Proposals and cycles button."}

Once the agent is opted in, Platform Health reads its memories and the content of its conversations. Excerpts of those conversations become evaluation cases, unredacted, which the agent's managers and the administrators can see. A person who turns on **Opt out of Platform Health** in their [profile](/xtm-one/use/profile/) is left out: their memories and conversations are never read, and the cases already built from them are deleted. Turning **Opt in to improvement** off asks nothing: it stops every read at once, and withdraws the cases built from the agent's content.

For the people who can manage the agent, the row also counts the proposals waiting for approval, such as "2 proposals await approval". **Proposals and cycles** opens the rest in a dialog: the notice on what Platform Health reads, what it proposes for the agent, and its **Cycles**, each investigation it ran. **Improve with Platform Health** asks it to investigate the agent now; the button takes the name your administrator gave Platform Health. When it cannot start, a message says why: Platform Health is not enabled, the agent is outside its supervision scope, it is already working on the agent, or its budget is reached.

Each proposal shows its type (**Persona**, **Skill**, **Assignment prompt**), what its experiment measured (**Measured gain**, **No measured change**, **Measured regression** or **Unmeasured**) and its status: **Awaiting your decision** on a proposal you can decide, **Awaiting approval** for the others until someone decides. Expand it to read the change as a diff, the figures under **Measured** and the traces, ratings and runs it rests on, then click **Approve** or **Reject**. An approved change is applied and watched: one that measures worse afterwards is rolled back.

The built-in tools of **Configuration** > **Tooling** list **Platform Health** too: it reads its signals, cycles and digests, and asks it to investigate an agent or a flow. In a person's chat, it reads only the agents and flows that person manages.

The tools of Platform Health's own agents, **Platform Health specialists**, are internal: diagnosis, experiments and evaluations on sandbox copies, the Flow Lab, memory consolidation, module checks and improvement proposals. They are listed only on those agents, and their writes refuse any caller but Platform Health: neither a tool picker, a chat nor :menu[Tools & Integrations > Tools] offers them.

:::example[The CTI team rates the watcher's answers down]
In May 2026, Camille Roux and the CTI team rate several answers of the Velvet Harbor watcher **Not helpful**: its summaries leave out the indicators. Hélène Marchetti, the CISO, has turned on **Platform Health for XTM One**. Sophie Laurent opens the watcher's **Overview**, turns on **Opt in to improvement** in **Improvement by Platform Health** and confirms with **Turn on**. She then clicks **Proposals and cycles**, then **Improve with Platform Health**.

A few days later, the row reads "1 proposal awaits approval". In **Proposals and cycles**, Sophie finds a **Persona** proposal with **Measured gain**, **Awaiting your decision**. She expands it: the diff adds a line that asks for the indicators of each report, in a table, and **Measured** compares the current persona and the variant on the conversations the team rated. She clicks **Approve**. The next summaries list the indicators, and Platform Health keeps watching the ratings in case the change measures worse.
:::

## Clean up what it remembers

The agent's **Memory** tab lists what it learned from its chats and runs. When a run leaves wrong entries, such as a test on bad data, the people who can manage the agent retire or delete them together.

:::steps
1. On the agent's page, open **Memory**.
2. Narrow the list to what the run left: set **Time range** to the time of the run, and filter by **Type**, **Source** or **State** (**Current** or **Superseded**) if needed.
3. Select the entries, then click **Retire**, **Restore** or **Delete** in the selection bar. **Retire** is offered for current entries, **Restore** for superseded ones.
4. In **Reason (optional)**, say why, such as "Left by an unwanted run", then confirm.
:::

A retired entry stays in the list, marked **Superseded**: the agent no longer receives it, and **Restore** gives it back, retiring any current entry on the same subject in its place. **Delete** is permanent. The reason is kept in the [audit log](/xtm-one/administer/audit-logs/) with your name, never shown to the agent. The message that follows counts the entries changed, and why the others were not, such as already superseded or no longer in the agent's memory. **Clear** drops the selection. Through the API, the change is `POST /api/v1/agents/{id}/memory/change`, with `action` (`retire`, `restore` or `delete`), up to 200 `entry_ids`, an optional `reason` and `dry_run`.

An administrator cleans up any agent's memory from the chat too, private agents included: an agent bound to the **User Administration** tools lists, retires, restores and deletes memory entries, and lists and deletes work items, with a dry run first and a reason. Only an administrator adds these tools to an agent, and they run only when the agent acts for an administrator.

## The agent's page

:menu[Orchestration > Agents] opens on **Mine** when you have agents of your own, otherwise on the first of **Company**, **Shared** and **All** that lists agents. **Company** holds the company-managed agents and the built-in agents of the platform. Once your organization has company-managed agents of its own, **Company** hides the built-in ones: its count leaves them out, and its tooltip says how many are hidden. To list them, check **Built-in** in the **Properties** filter; XTM One keeps your choice for your next visits. A search that matches only built-in agents lists them anyway. Click an agent to open its page:

| Tab | What it is for |
| --- | --- |
| **Overview** | What the agent does and what is bound to it, at a glance, and its assignments. Its **Fleet** card names the [fleet](/xtm-one/build/fleets/) the agent belongs to, the agent it reports to and the fleets that connect it, with **Open the fleet** and how many of its automations are on; an agent in no fleet says **In no fleet: this agent is in the playground.** The **Improvement by Platform Health** row, at the bottom, opts the agent in to Platform Health and opens its proposals: see [Let Platform Health improve it](#let-platform-health-improve-it). |
| **Configuration** | **General** (persona, guardrails, model, organization context, who pays its cost, cost department, sharing), **Tooling** (built-in tools, integrations, MCP servers, custom tools), **Knowledge** (knowledge bases, memory, prompts, skills), **Channels & Bots**, which lets the agent answer in Slack, Microsoft Teams and other messaging apps ([Talk to agents from your messaging apps](/xtm-one/administer/channels/)), and **Outcomes**, the unit of work its runs count in ROI. A built-in tool this deployment switched off shows **Unavailable**. |
| **Value** | What the agent returns, then what one run may spend. Its **ROI** comes first ([Count what an agent produces](#count-what-an-agent-produces)), then the caps on a run's spend. Lowering a limit is open to whoever edits the agent; raising one above the platform's own is an administrator's. See [Limit what an agent run may spend](/xtm-one/use/run-budgets/). |
| **Versioning** | Every version of the persona and the tracked settings, to compare and roll back. |
| **Memory** | What the agent learned, for the people who can manage it, to retire, restore or delete: see [Clean up what it remembers](#clean-up-what-it-remembers). |
| **Observability** | For the people who can read its chats. **Performance**, the default view, gives the agent's traces, cost, latency, error rate and feedback over the last 7 days, its recent traces and its cost by model. **Adoption** says who uses it: see [See who uses it](#see-who-uses-it). |
| **Chats**, **Delegations** | Its conversations, and the work it sent to or received from other agents. A conversation opens read-only, drawn as in the chat, with **Back to Chats** above it. |
| **Feedback** | Every rating and comment given on its answers and runs, for the people who can manage it. |
| **Activity** | Its run history, to spot failures. |

Another agent can call this one, to consult it or hand it a background task, and ask for the answer in a format of its own. By default such a call is refused before the agent runs, so the agent always answers in its configured format. To accept it, turn on **Accept a format requested by the caller** in the **Pipeline** card of **Configuration** > **General**: the caller's format then replaces the agent's for that call. Only the people who can manage the agent change it.

A disabled agent stays listed, dimmed: its chat is limited and its assignments do not run. **Disable agent** and **Enable agent** are in the page header.

The agents of Platform Health's own [fleet](/xtm-one/build/fleets/) ship with the platform and are read-only for everyone, administrators included: their header shows **Read-only**, whose tip reads "Platform Health is built in and read-only.", and nobody changes, disables, duplicates or deletes them. An administrator tunes Platform Health in :menu[Administration > Settings > Agents and automations > Platform Health] instead.

In XTM One mode, the other built-in agents keep a part that is your organization's. Their banner reads "Its persona, handovers and gates are locked; its organization notes and integrations stay yours." **Configuration** > **General** starts with **What you can change on this built-in agent**:

- **Locked by the product**: the persona, the role and handovers, the gates and their defaults, the assignments and their prompts, and the built-in tools. Each release rewrites them. To change them, [duplicate the fleet](/xtm-one/build/fleets/#change-copy-or-delete-a-fleet).
- **Yours**: the integrations and their tools, MCP servers, knowledge bases, skills and custom tools, organization notes, model and tool approvals. Each one shows **Set** once someone changed it, and every release keeps it. Only an administrator changes them.
- **Organization notes**: what every run reads after the product's persona, never in its place, such as who owns which asset, how tickets are routed and what to leave alone. Up to 4,000 characters. An administrator writes them and clicks **Save**; the others read them.
- **Learned skill**: the lessons the agent recorded while working for your organization, read on every run, and its latest changes with the run behind each. The skill is created with the first lesson. **Open its history** opens the skill's **Versioning**, where an administrator edits, clears or rolls back a lesson. Tagged `learned-frozen`, the skill shows **Frozen** and the agent writes nothing more to it. A lesson that fits leaves the rest of the skill as it is. When one does not fit, the platform first removes repeated lines and lines starting with a date or a run ID, nothing else. **Versioning** keeps that step as its own version, whose message starts with `consolidated by the harness`. The agent is told which lines went, to write back a rule one of them held. When that frees too little, the lesson is refused and nothing changes: the agent first merges or removes some of its sections.

The assignments of a built-in agent keep the product's prompt and trigger, but how they run is your organization's to tune. On the **Overview** of such an assignment, under its trigger, **Execution settings of this built-in assignment** compares, for each setting, the **Product value** and the one **In effect**: **Runs in parallel**, **Max iterations** (empty reads **Inherited**), **Timeout** in seconds (0 reads **No limit**), **Retry on failure**, **Max retries** and **Wait policy**. Everyone who can open the assignment reads the card; an administrator clicks **Edit**, changes the values within the range under each field, and clicks **Save** (**Execution settings saved**). Each changed value shows **Set by your organization**, and every release keeps it while it rewrites the rest of the assignment. **Reset** brings one setting back to the product's value, and **Reset all to the product's values** all of them. **Wait policy** is shown only: it is set, like the others, through `PUT /api/v1/assignments/{id}` or by asking the General Assistant. Through the API too, `DELETE /api/v1/assignments/{id}/override/{field}` resets a setting, `*` all of them.

An administrator can also give a built-in agent assignments of its own, through the API or by asking the General Assistant, under a name the product does not use. Releases keep them. The agent's page lists them read-only: they are changed and deleted the same way they were added.

Access to a built-in agent cannot be changed: its sharing card is read-only.

Deleting an agent, from the bin icon of the page header, removes it and all its assignments for good; its conversations are kept with their whole history. On a narrow screen, **Duplicate**, **Export** and **Delete agent** are under **More actions**, which holds [**Transfer ownership**](#give-it-to-another-person) at every width. In **Continue its conversations with**, pick an enabled agent to take them over: the conversations of the people who can use it continue with that agent, which reads the earlier answers. With **No agent**, each owner can continue a conversation with an agent of theirs from its menu. Click **Delete**; for a shared agent, click **Continue**, then type its name in **Delete Shared Agent** to confirm.

## Import or copy an agent

- **Duplicate** makes a private copy you can change without touching the original. When you copy someone else's agent, what you could not bind yourself (their integrations, MCP servers, knowledge bases, tools, skills, prompts) is left out, and the confirmation says how many of each. Copied assignments start disabled.
- **Export** downloads the agent as an **XTM One native bundle** (everything, for backups and moving between XTM One platforms) or a **Microsoft AgentSchema** document (an open format other platforms read; what it cannot hold is kept in an XTM One section of its metadata and listed before the download). A credential in an MCP server's URL or arguments is masked, and variables come without their values.
- **Import** recognizes the format itself. Integration bindings, knowledge bases and links to other agents are not imported, a custom tool from an AgentSchema document arrives without its code, an MCP server as a placeholder, and assignments start disabled. The report says what to fill in before enabling the agent.

## What's next

- [Start an agent from another tool with a webhook](/xtm-one/use/webhook-triggers/).
- [Share agents and resources](/xtm-one/build/sharing/).
- [Teach agents a procedure with skills](/xtm-one/build/skills/).
- [Let an OpenCTI playbook call the agent](/opencti/use/automate/playbooks/create/), or make it answer inside OpenCTI: [Choose which agent answers each AI feature](/xtm-one/administer/intents/).
