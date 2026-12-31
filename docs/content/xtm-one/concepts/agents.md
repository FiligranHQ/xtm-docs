---
title: What agents are made of
description: The building blocks of an XTM One AI agent, what each one adds, where you find it, and the order in which to put them together.
doc_type: explanation
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-14
migrated_from:
  - xtm-one:/usage/resources/index/
---

An XTM One AI agent is a persona and a model, given what it needs to know and what it may act through. The agents themselves are listed in :menu[Orchestration > Agents], and you build both halves in two places of the left navigation: **Agent Studio** holds what agents are made of (knowledge, prompts, templates, skills), and **Tools & Integrations** holds what they act through (MCP servers, tools, integrations, and the **Connections** row, whose tabs are browser profiles and relays, plus variables once an administrator turns them on). This page explains each block, how the blocks fit together, and where to start.

::diagram{id=xtm-one-build-overview-blocks}

::screenshot{id=xtm-one-build-overview-studio alt="The Agent Studio group of the left navigation, with Knowledge, Prompts, Templates and Skills."}

## The blocks

| Block | What it adds to an agent | Where |
| --- | --- | --- |
| [Agent](/xtm-one/build/agents/) | The persona (its system prompt), guardrails, the model, memory, and the blocks below bound to it. | **New Agent** in :menu[Orchestration > Agents], or the **Create an agent** card of :menu[Agent Studio] |
| [Knowledge base](/xtm-one/build/knowledge-bases/) | Your documents, searched while the agent answers, so it cites your policies instead of guessing. | :menu[Agent Studio > Knowledge] |
| [Prompt](/xtm-one/build/prompts/) | A wording written once, inserted in a chat or attached to an agent's system prompt. | :menu[Agent Studio > Prompts] |
| [Template](/xtm-one/build/templates/) | The brand of the decks, reports and dashboards agents produce. | :menu[Agent Studio > Templates] |
| [Skill](/xtm-one/build/skills/) | A procedure the agent loads only when a task calls for it, such as writing a Sigma rule. | :menu[Agent Studio > Skills] |
| [Integration](/xtm-one/build/integrations/) | A connection to a service with its credentials: the agent gets the service's tools. The OpenCTI, OpenAEV and OpenCRQ registered with XTM One are integrations created for you. | :menu[Tools & Integrations > Integrations] |
| [MCP server](/xtm-one/build/mcp-servers/) | A whole server of tools speaking the Model Context Protocol (MCP), such as your internal booking tools. | :menu[Tools & Integrations > MCP Servers] |
| [Tool](/xtm-one/build/tools/) | A built-in capability (web fetch, browser, code interpreter) or a function of your own run in a sandbox, written in XTM One or synced from a GitHub or GitLab repository. The code interpreter and custom tools are off by default on XTM One, until an administrator turns them on in :menu[Administration > Settings > Access and security > Security options]. | :menu[Tools & Integrations > Tools], tab **Repositories** for the synced ones |
| [Browser profile](/xtm-one/build/browser-profiles/) | A saved sign-in the agent's browser uses, without the agent seeing the credentials. | :menu[Tools & Integrations > Connections], tab **Browser profiles** |
| [Variable](/xtm-one/build/variables/) | A named value, secret or not, resolved at runtime in prompts, personas, skills and tools, and, a secret one, in an integration's credential. | :menu[Tools & Integrations > Connections], tab **Variables**, once an administrator turns variables on in :menu[Administration > Settings > Access and security] (off by default on XTM One) |
| [Relay](/xtm-one/build/relays/) | A path to the services inside your network, opened from inside, with no inbound flow. | :menu[Tools & Integrations > Connections], tab **Relays** |
| [Runner](/xtm-one/build/runners/) | A computer on which XTM One Desktop lets an agent run commands and open files. | The user menu, **Get XTM One Desktop** |

Creating a block takes the capability your groups' roles give you: **Create agents** for an agent, **Create knowledge bases** for a knowledge base, **Create integrations and tools** for an integration, an MCP server or a custom tool. Without **Create agents**, XTM One hides the buttons that create an agent, the **Create an agent** card included. Without the other capabilities, the create actions stay on screen and XTM One refuses the request. The built-in `Default` role, which every account gets through the `All users` group, carries every creation capability, and an administrator holds them all. See [How access works in XTM One](/xtm-one/concepts/access/).

The other way round, XTM One also serves MCP: other clients reach OpenCTI, OpenAEV, OpenCRQ and XTM One itself through it. See [Use XTM One's own MCP servers from other clients](/xtm-one/build/platform-mcp-servers/).

## How the blocks fit together

- **The persona decides, the blocks enable.** A knowledge base the agent is not told to use is rarely searched; a tool its persona does not mention is called by chance. Say in the persona when to use each block.
- **What the agent reaches depends on the integration.** A registered OpenCTI is bound through a platform-managed integration: every call carries a token of the person the agent works for, so the agent reads only what that person may read in OpenCTI. An integration bound to the agent acts with its own credential in every run of the agent, whoever it works for: chats, assignments, channels and the public link. XTM One does not swap it for the person's own integration of the same service. An integration on which each person uses their own account or API key is the exception: it acts with that person's credential, and a person who has not connected theirs gets none of its tools. An [MCP server](/xtm-one/build/mcp-servers/) signed in with OAuth does the same with **One shared account**. Set to **Each person's own account**, its calls carry the account of the person the agent works for, and fail until that person connects theirs.
- **Give the fewest tools that do the job.** Every tool is something the agent can act through. Narrow an integration to the tools the agent needs, or mark it read-only for that agent: [Create an agent](/xtm-one/build/agents/) shows how.
- **Sharing an agent lends what it carries.** People you share an agent with run it with the integrations, MCP servers and tools bound to it. The owner's personal integrations bound to the agent act with the owner's account everywhere the agent runs for them, chats included; a per-user one keeps each person's own account. Anyone who may edit the agent can withhold one with its switch under **Lent to the people this agent is shared with**, in the agent's general configuration. The agent then runs without it for every person who may not use that integration in their own right, and nothing replaces it. Only the owner can lend it again. The same holds in the agent's assignments run for those people, even one that lists the integration among its own integrations; an integration only removed from the agent, not withheld, keeps working for the assignments that list it. A shared agent also reads its knowledge bases, skills and prompts for them, even those not shared with them. XTM One asks before every change that lends something to new people, with **Don't lend it through this agent** beside each integration it would lend: see [Share agents and resources](/xtm-one/build/sharing/).
- **The owner of an agent carries its cost; the person who starts a run spends their quota.** Whoever uses the agent and however it starts (a chat, an assignment, a channel, the public link), its cost counts for its owner's department, company-managed agents included. The agentic quota follows who starts the run. A chat turn, a manual run, the browser extension or an API call counts on the quota of the person who starts it, whoever owns the agent. The work it hands on, such as a consulted or delegated agent, counts for the same person. A run nobody starts, such as a schedule, a webhook call, an event or a work item an agent picks up, counts on the owner's quota. So does a run with no account behind it, such as one from the public link. An administrator can charge an agent or a fleet to someone else in **Cost charged to**, in the agent's general configuration. That person's department then carries the whole cost, and their quota also takes the runs nobody starts when **Also move the quota of runs nobody starts** is on. A built-in agent has no owner: its cost counts for the person behind each use, unless an administrator charges it to someone. See [Charge its cost to another person](/xtm-one/build/agents/#charge-its-cost-to-another-person) and [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).

## What needs the Enterprise Edition

Agents and the **Agent Studio** blocks are AI areas: they work when AI is switched on and the platform runs the Enterprise Edition, from an XTM One license or a registered OpenCTI or OpenAEV in Enterprise Edition. Otherwise they stay listed and readable, marked unavailable: on the **Agent Studio** page their cards carry an **AI off** or **Unlicensed** badge and no **Create**, and creating one from its list shows why. **Tools & Integrations** stays usable with AI off, except **MCP Servers**, an AI area too, so you can still connect services, answer a sign-in prompt or manage relays. See [What each edition of XTM One brings](/xtm-one/administer/editions/) and [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/).

## Grid and list views

The **Agents** list and the lists of knowledge bases, prompts, skills, MCP servers, tools and, once turned on, variables show cards by default. The **Grid view** and **List view** toggle, at the right end of the toolbar, switches to a sortable table, which compares a whole fleet at once: which model each agent runs, how many documents each knowledge base holds. Click a column header to sort, again to reverse; items without a value stay at the bottom. The cards sort too: pick a column in **Sort by**, and the arrow beside it switches between **Ascending** and **Descending**. Both views share one order, one search and one pager, so switching keeps your place. The table adds **Columns**, to hide or bring back a column. Drag the right edge of a column header to widen or narrow the column, and double-click that edge to give it back its width; **Reset column widths**, at the end of **Columns**, does it for every column. A click on a row opens the item; Ctrl+click (Cmd+click on macOS), Shift+click or a middle click opens it in a new tab and keeps the list. XTM One remembers the view, the page size, the shown columns and their widths per page. On **Integrations**, the grid view is the catalog of services to connect. On **Agents**, the star of a card pins it above the others, for you only.

## Where to start

1. Put the documents the agent needs in a [knowledge base](/xtm-one/build/knowledge-bases/).
2. Check that the services it reads are [integrations](/xtm-one/build/integrations/): the registered modules already are.
3. [Create the agent](/xtm-one/build/agents/), test it in the chat, and [share it](/xtm-one/build/sharing/) with the team that uses it.
4. Give it recurring work with an [assignment](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment): a prompt it runs on a schedule, on a webhook call or on an event.
