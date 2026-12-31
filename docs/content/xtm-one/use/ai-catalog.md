---
title: Add ready-made agents from the AI Catalog
description: Browse the agents, skills, prompts, MCP servers and custom tools your colleagues published to the XTM One AI Catalog, review one, add it to your account and finish its setup.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, cti-analyst]
owner: docs-xtm-one
last_reviewed: 2026-11-16
migrated_from:
  - xtm-one:/usage/ai-catalog/
---

The **AI Catalog** is the library of AI resources published on your XTM One platform: agents, skills, prompts, MCP servers and custom tools that a colleague built and chose to offer. Instead of building an agent from scratch, you review one, add it to your account as your own copy, and finish what only you can set up, such as your integrations and secrets. This page browses the catalog, adds a resource, and lists what the copy carries and what it does not.

::diagram{id=xtm-one-ai-catalog-copy}

## Before you start

- An administrator has turned the catalog on with `AI_CATALOG_ENABLED=true`: see the **Advanced tuning** section of the [configuration reference](/reference/xtm-one/configuration/). Until then, the catalog is not offered.
- Adding a resource to your account needs AI switched on. The agents that use it run only with a connected instance in Enterprise Edition or a Filigran license :ee[]: see [What each edition of XTM One brings](/xtm-one/administer/editions/).
- Adding an agent takes the **Create agents** capability; adding an MCP server or a custom tool takes **Create integrations and tools**. The roles of your groups give them. The built-in `Default` role holds both, and every account carries it through the built-in `All users` group. A role from another of your groups that gives capabilities other than CTEM ones takes its place, and an administrator may narrow either. The catalog still shows **Add to my account** without them: XTM One refuses the copy and names the missing capability. See [How access works in XTM One](/xtm-one/concepts/access/).

## Browse and review

:::steps
1. Click **AI Catalog** in the top bar. The catalog opens in a new tab.
2. Choose **All**, or one category: **Agents**, **Skills**, **Prompts**, **MCP Servers** or **Tools**.
3. Search by name or description. Each card shows the resource's name, a short description (an MCP server's transport), up to three of its tags and the last person who changed it.
4. Open a resource to review it before you add it:

   | Resource | What its page shows |
   | --- | --- |
   | Agent | Its persona, integrations, knowledge bases, MCP servers, custom tools, skills, prompts, built-in tools, variables, and its assignments |
   | Skill | Its content |
   | Prompt | Its full text |
   | MCP server | Its transport, its command or URL with its arguments, and the tools it exposes |
   | Custom tool | Its input parameters, its code and runtime (JavaScript or Python), its number of lines and its timeout |

:::

::screenshot{id=xtm-one-ai-catalog-agent alt="The AI Catalog page of Velvet Harbor watcher, shared by Sophie Laurent: its persona, the OpenCTI integration, knowledge base, prompt and built-in tool a copy brings, its two assignments, and the Download JSON and Add to my account buttons."}

**Download JSON** downloads the resource's definition, to keep or import elsewhere.

## Add a resource to your account

:::steps
1. On the resource's page, click **Add to my account**. For an agent, the button opens **Install Agent**. For a skill, a prompt, an MCP server or a custom tool, **Add to my account** makes the copy at once and confirms with **Added to your account**.
2. For an agent, give your copy a **Name**, then pick, for each integration it uses, one of your connected integrations. Company-managed integrations are connected for you. You can skip and connect one later.
3. For an agent, click **Install**. When your copy carries everything, XTM One confirms with **Installed successfully** and opens it. Otherwise, the **Installed successfully** window counts, kind by kind, the parts your copy does not carry or carries only in part, with the reason, and names the variables that need a value.
4. For an agent, in that window, click **Open agent** to finish its setup, or **Set values in Variables** when it names variables to fill.
:::

What is copied depends on the kind of resource:

| Resource | What your account gets |
| --- | --- |
| Agent | A usable agent. Its assignments are installed disabled: turn on the ones you want |
| Skill, prompt | A copy of your own. A skill's copy that has content starts its version history with an `Initial version` |
| MCP server | A copy without its secrets: the catalog shows a credential in its arguments or URL masked, and never shows its environment variables or headers. Set them, and the masked credentials, on your copy. A stdio server is refused while the platform turns stdio servers off, which it does by default, or keeps them to administrators and you are not one: see [Connect an MCP server](/xtm-one/build/mcp-servers/) |
| Custom tool | A copy, which may need setup. Its version history starts with `Installed from the catalog`: see [Compare and restore versions of a tool](/xtm-one/build/tools/#compare-and-restore-versions-of-a-tool) |

An agent that uses one of its publisher's own stdio MCP servers cannot be added while stdio servers are off, or kept to administrators and you are not one: the installation stops and names the server.

Company-managed resources you can use are bound as they are, not copied. A resource restricted to a group you are not in is left out (an MCP server, a custom tool, a skill, a prompt), recreated empty (a knowledge base), or left unconnected until you pick one of your own in **Install Agent** or later (an integration).

## What an agent's copy never carries

At the end of an agent's installation, XTM One counts, kind by kind, the integrations, knowledge bases, MCP servers, custom tools, skills, prompts, handovers, channel settings, and the MCP servers and integration bindings of its assignments left out or copied in part. It never names them. The agent's page shows a notice until its variables have values. The sharing, run-as identity, **Writes** choices, run budget and cost department in the list below are not reported there.

- The publisher's own integrations, channel bots, sharing, run-as identity and handovers. Connect your own integrations; set handovers on your copy.
- The publisher's **Writes** choice on each OpenCTI binding: your copy follows the **Live writes** setting of the OpenCTI integration it uses. That setting is off by default: writes then go to a draft for review. See [Connect agents to your tools with integrations](/xtm-one/build/integrations/).
- Knowledge bases not shared with you, recreated empty: add their documents.
- The values of secret variables: the variables are created in your account, and you fill them.
- A run budget above what applies to you: it is lowered to your limits. See [Set what one agent run may spend](/xtm-one/use/run-budgets/).
- The publisher's **Cost department**, a department of the publisher's organization, and the person an administrator charged the publisher's agent to. Your copy is yours: whoever uses it, its whole cost counts for your department, until an administrator charges it to another person. Its runs nobody starts, such as its scheduled assignments, count on your agentic quota; a person who chats with it or runs it counts on their own. See [Charge its cost to another person](/xtm-one/build/agents/#charge-its-cost-to-another-person) and [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).
- The publisher's personal custom tools: only the company-managed tools you may use are bound. The publisher's choice to include their code affects only **Download JSON**.

To publish your own agent, switch on **Include in AI Catalog** on its configuration: see [Share agents and resources](/xtm-one/build/sharing/). Only an administrator publishes a company-managed agent.

:::example[Start the SOC's triage agent from the CTI team's]
On 12 April 2026, Julien Bernard, SOC manager at Grand Meridian Hotels, wants an agent like **Velvet Harbor watcher** for the Spanish hotels' SOC. Sophie Laurent has published it. Julien opens **AI Catalog** > **Agents**, opens **Velvet Harbor watcher**, reviews its persona and its assignment **Weekly Velvet Harbor brief**, and clicks **Add to my account**:

| Field | Value |
| --- | --- |
| **Name** | `Velvet Harbor watcher (Spain)` |
| Slack integration | His own Slack integration, connected to the Grand Meridian workspace |
| Microsoft Teams integration | Skipped, to connect later |

**Installed successfully** says that one integration was not connected and how many handover agents his copy does not carry, and lists the variable `SOC_ESCALATION_EMAIL`, which needs a value. He clicks **Set values in Variables**, fills it, opens the agent and turns on its assignment, which was installed disabled.
:::

## What's next

- [Create an agent](/xtm-one/build/agents/), to adapt the copy: its persona, tools and assignments.
- [Store values agents reuse in variables](/xtm-one/build/variables/), for the variables it needs.
- [Connect agents to your tools with integrations](/xtm-one/build/integrations/), for the integrations to connect.
