---
title: Share agents and resources
description: Share an agent, a knowledge base or a connection with people and groups at the right level, know what sharing lends with it, and read who can use what.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-28
migrated_from:
  - xtm-one:/usage/resources/sharing-and-access/
---

Everything you build in XTM One starts private: an agent, a knowledge base, a prompt, an integration. Sharing gives it to people and groups at a level you choose, and an administrator can open it to every user. Sharing also lends what the resource carries: the people who use a shared agent run it with its integrations, MCP servers and tools. This page shares a resource, explains what it lends, and shows where XTM One tells you who can use what.

::diagram{id=xtm-one-build-sharing-levels}

## The levels

| Level | Who uses it | Who changes it | Set by |
| --- | --- | --- | --- |
| Private | Its owner | Its owner | The default |
| Shared, **Read only** | The people and groups you name: they see it and use it | Its owner | Whoever can configure it; for an agent, its owner or an administrator |
| Shared, **Can configure** | The same | Also the people and groups at this level | Whoever can configure it; for an agent, its owner or an administrator |
| Shared, **Full access (incl. chats)** (agents only) | The same | The same, who also read the other users' chats with the agent and its traces | The agent's owner or an administrator |
| Company-managed | Every user, or only the people and groups named in **Restrict access** | Administrators only | An administrator |

An agent's sharing stays with its owner and the administrators. A person at **Can configure** edits the agent's configuration, but sees its sharing card read-only, with "Only the owner or an admin can change who this agent is shared with and their access level." XTM One refuses any change of its people, groups or levels from them, through the General Assistant too, so nobody raises their own level to **Full access (incl. chats)** to read the chats held with the agent.

Every other resource follows one rule: whoever can configure it shares it at their own level or below, and its owner and the administrators give any level. A person at **Can configure** gives **Read only** or **Can configure**, never a stronger level. XTM One refuses a stronger one, from the screen, the API or the General Assistant, with "You can share this at your own access level or below. Only the owner, an admin or someone who holds a higher level can give it. Nothing was changed."

Agents, knowledge bases, prompts, skills, templates, MCP servers, integrations, custom tools and relay groups are shared this way. Variables have no sharing card: what a variable reaches is shown in its edit dialog. An administrator can also transfer the ownership of a resource to another user, from the same card. The owner of a personal agent or fleet can give it away too, with **Transfer ownership** in its page menu, as can an administrator; a built-in agent never changes hands. A company-managed agent accepts only company-managed integrations, knowledge bases, MCP servers and handover agents. Custom tools are the exception: a personal custom tool can be added to it. In the evaluations module, which only administrators open, evaluations, datasets and training jobs have a **Share** dialog too: every administrator opens them whatever their sharing, which only decides whose lists show them.

## Share a resource

Adding a person or a group to a resource takes the **Share with groups and people** capability, which a role gives to the groups you belong to (see [How access works in XTM One](/xtm-one/concepts/access/)). Administrators hold every capability, and the built-in `Default` role carries this one. Every account joins the built-in `All users` group, which carries `Default`, so everyone can share until an administrator gives their groups narrower roles. Without the capability, XTM One refuses the save and names the missing capability; the people and groups already on the list stay, you can still change their level or remove them, and the General Assistant is refused the same way.

:::steps
1. Open the resource. For an agent, open **Configuration** > **General**. For a knowledge base, a prompt, a template, an MCP server, an integration or a custom tool, open its **Configuration** and click **Edit**; for a skill, the **Configuration** card is on its **Catalog** tab.
2. Turn on **Share with people and groups**.
3. Click **Search people or groups…**: the groups are listed at once; type at least two characters to find a person with an account. Pick one.
4. Choose the level next to each one.
5. For an agent, the change is saved at once. For the other resources, click **Save changes**.
6. If XTM One asks **Share a resource with other people?** (or **Stop sharing a resource?**), read it and confirm, or click **Keep things as they are** (**Keep sharing** when you take access away).
:::

::screenshot{id=xtm-one-build-sharing-agent-card alt="The sharing card of the Velvet Harbor watcher: Share with people and groups on, visible to the people and groups below, with the CTI team group listed."}

To stop sharing with someone, remove them from the list, or turn **Share with people and groups** off: the people concerned lose access at once. When one of their agents hands work over to an agent you stop sharing with them, XTM One keeps that handover and marks it **Deprecated**: it grants nothing until you share the agent back, then works again on its own (see [Share it with a team](/xtm-one/build/agents/#share-it-with-a-team)). A handover between connected fleets is the exception: it stays live while the fleet of the agent it hands over to lists the other agent, or that agent's fleet, as connected. As an administrator, **Company-managed agent** (or the switch of the resource's kind) opens it to every user; turning on **Restrict access** then narrows it to the people and groups you list.

## What sharing lends

A resource that stores something others act with lends it to everyone it reaches:

| Resource | What its users act with |
| --- | --- |
| Integration | Its credential: a connected account, a token, an API key |
| MCP server | Its headers, its environment variables, or its own OAuth token |
| Custom tool | Its code, run on their behalf |
| Variable | Its value, secret or not, when something they use references it |
| Channel bot | Its bot token (bots are managed by administrators) |

It reaches them directly, when it is shared with them, or through something that carries it: an agent bound to it, an assignment, a knowledge base import source, a prompt or skill that references a variable. An agent's audience is also wider than its shares: the people who message it on a messaging channel, its agent-to-agent (A2A) partners, and anyone holding the address of one of its webhook assignments.

A shared agent lends its cost, and its quota only for the runs nobody starts. The cost of every run counts for the agent's owner, or for the person an administrator charges the agent, or its fleet, to in **Cost charged to** (see [Create an agent](/xtm-one/build/agents/)). The agentic execution quota follows whoever starts the run:

- A run a person starts, such as a chat turn, a manual run, a request from the browser extension or an API call, counts on that person's quota, whoever owns the agent. The work it triggers counts for the same person: an agent it consults or transfers to, a delegated task, an assignment.
- A run nobody starts counts on the owner's quota: a schedule, a webhook, an event, a work item inbox, its public link, an A2A partner, a channel message from a sender the platform did not verify, a message to its agent account that its owner did not write. When an administrator charges the agent to someone else with **Also move the quota of runs nobody starts** on, these runs count on that person's quota instead.
- A built-in agent, or an agent left without an owner, counts on the quota of the identity it acts for.

When the quota spent is someone else's, the people the agent answers read "The agentic execution quota this agent is charged to is spent for the current period.", never that person's figures.

The owner of an integration, or an administrator, can share it without its credential: **Don't share my connected account** for an OAuth integration, **Don't share my API key** for an integration with an API key. Everyone it is shared with then connects their own account, or enters their own key, and the owner's stays theirs. In its **Who can use it** card, each of its **Direct shares** then reads "Shared without the API key: they enter their own.", or "Shared without the connected account: they connect their own." How each person adds theirs is in [Share it](/xtm-one/build/integrations/#share-it).

The integrations that platform-managed authentication backs, such as the registered OpenCTI, lend nothing: every call carries a token of the person the agent works for, so each person reads only what their own rights allow.

## A shared agent and its integrations

Sharing an agent lends the personal integrations of its owner that the agent is bound to. The people it is shared with, directly or through a group, use them everywhere the agent works for them: in their chats with it, in the assignments and flows they start, on its channels. They act with the owner's connected account, under the agent's persona, guardrails and tool scoping. Every run of the agent uses an integration it is bound to as bound, whoever the run works for: XTM One never swaps it for the person's own integration of the same service. The integration never shows in their own list, they cannot bind it to their own agents, and they never see the credential. A company-managed agent lends nothing: it is bound to company-managed integrations only.

The settings of a shared agent show what it lends. In **Configuration** > **General**, under the sharing card, **Lent to the people this agent is shared with** lists each personal integration of the owner that the people it is shared with do not get otherwise. An integration already shared with every person and group of the agent is theirs, and is not listed. Each row reads **lent**, **lent, no per-user form** for an integration connected from an OpenAPI document, or **withheld: they use their own**.

- Turn off the switch of an integration to withhold it. Anyone who can configure the agent can withhold one; only the agent's owner can lend it again.
- **Switch to per-user** binds the agent to each person's own integration of the same service instead, on every path. A person with none uses a company-managed integration of that service they may use, if there is one; otherwise they get none of its tools.

::screenshot{id=xtm-one-build-sharing-lent-integrations alt="The card Lent to the people this agent is shared with, under the sharing of Escalation ticketer: Jira lent, its switch on, and Switch to per-user."}

A withheld integration is no longer used for the people the agent is shared with, in their chats and in the runs they start, unless it is theirs to use by their own rights: shared with them, with a connected account they may act with. Nothing takes its place, even when they have their own integration of the same service: to have each person act with their own account, click **Switch to per-user** instead. The owner's own runs keep it, and so do the callers no account names: the agent's public link, the people who message it on a channel without an account, and its A2A partners. An integration connected from an OpenAPI document has no per-user form: once withheld, the people get none of its tools.

A withheld integration is withheld from the agent's assignments too, even when an assignment lists it in its own **Integrations** setting: their runs for anyone but the owner go without it. Removing an integration from the agent, without withholding it, is different: the assignments that list it keep using it. The security audit, in :menu[Administration > Settings > Access and security > Security audit], then warns that they "use an integration their agent no longer binds" and names them: remove the integration from their **Integrations** setting, or bind it to the agent again if they need it.

When a reply goes without an integration, a note under it names each integration not used in this reply and why (not shared with you, or its owner's connected account not shared with you), and the agent is told too, so it can say what it cannot do. What the agent is told concerns that one integration, never its whole service: when another integration of the same service gave the reply its tools, the agent is told it can still call them. An integration the owner holds only through someone else's share is not listed under **Lent to the people this agent is shared with**: the agent uses it as bound for everyone it works for. To give the people an integration everywhere, not only through the agent, share the integration itself with them from its own page.

:::note
XTM One 1.261203.0 lends a shared agent's integrations unless they are withheld, where earlier versions used them in chats only once the owner chose to. On upgrade, each owner whose shared agents now lend integrations in chats gets one notification naming those agents and integrations, which opens the settings of the first agent.
:::

## When XTM One asks

Before a change that lends something to new people, or takes it from people who use it, XTM One asks **Share a resource with other people?**, **Stop sharing a resource?** or **Delete a resource other people use?**, and lists each resource concerned: whose it is, who newly gets it or loses it, through what, and how to avoid it (a company-managed resource instead of a personal one, per-user integrations). Nothing is refused: one click goes ahead. When the change lends a personal integration through an agent to new people, its card has a **Don't lend it through this agent** switch: turned on before you confirm, the agent withholds that integration from the start. The dialog opens when someone other than you and the resource's owner is concerned, or when XTM One could not check everything the change reaches: it then says so, under **Before you save** when it lists nothing. It opens when you:

- share a resource, or something that carries one: an agent, a flow, a knowledge base, a transfer of ownership;
- bind a resource to something shared: an integration, an MCP server, a custom tool, a knowledge base, a prompt or a skill on a shared agent, a variable in its persona;
- open a public entry point: a webhook assignment, a channel bot that answers people without an account;
- change the members of a group, as an administrator: you are told what the group's shares lend them;
- unshare, unbind or delete something others use: the dialog says who loses what, with **Unshare** and **Keep sharing**, and replaces the usual confirmation.

## See who can use what

The people who can manage a resource see:

- a **Shared - N ways** badge on its card, with the breakdown in its tooltip;
- a **Who can use it** card on the overview of an integration: who holds its credential and who can use it, then its **Direct shares** (a group with its number of members, people, company-managed), the **Agents bound to it**, each with whom it reaches and what runs with it (chats, assignments, its public link, channels), and the paths **Through other entities** (an assignment, a flow, a knowledge base, a prompt, a skill);
- a **Sharing and access** card on the overview of an MCP server or a custom tool (in the edit dialog of a variable), listing the same paths.

Something you cannot open is named by its owner, without its name. Both follow every change as soon as it is saved. When an administrator deletes an account or a group, it leaves the sharing of everything it was given.

When the owner of an agent bound to an integration can no longer see that integration, the agent's row shows **Owner no longer has access**: its runs refuse the integration's tools until its owner gets access back or the agent is unbound. If you can configure that agent, **Unbind** removes the integration from it in one click.

::screenshot{id=xtm-one-build-integrations-who-can-use-it alt="The Who can use it card of the OpenCTI integration: the Agents bound to it section lists Crisis briefer, Night shift triage and Velvet Harbor watcher."}

:::example[One agent per team at Grand Meridian Hotels]
Sophie Laurent shares the agents she built:

| Agent | Shared with | Level | Why |
| --- | --- | --- | --- |
| **Velvet Harbor watcher** | **CTI team** | **Read only** | Camille Roux and the analysts use it; only Sophie changes it. Its OpenCTI integration is platform-managed, so each analyst reads only what their OpenCTI rights allow. |
| **Night shift triage** | **SOC** | **Read only** | Paul Garnier uses it at night. Julien Bernard, the SOC manager, gets **Can configure** as a person, to adjust its persona. |
| **Crisis briefer** | **Crisis cell** | **Read only** | Hélène Marchetti then makes it **Company-managed agent**, with **Restrict access** on the **Crisis cell** group. |

The booking tools of **Night shift triage** come from the **Hotel booking platform** MCP server, whose secret headers XTM One names when Sophie binds it, under **Share a resource with other people?**: she confirms, since the SOC is the audience that server was set up for.

Julien Bernard builds **Escalation ticketer**, bound to `Jira SOC`, the Jira integration connected with his own account, and shares it with **SOC**, **Read only**. Under the sharing card, **Lent to the people this agent is shared with** shows **Jira** as **lent**: Paul Garnier's escalations open tickets as Julien. When the SOC moves to personal Jira accounts, Julien clicks **Switch to per-user**: Paul's escalations then open tickets with Paul's own Jira integration, and a SOC analyst with none gets no Jira tools from the agent.
:::

:::xtm-one[Share from the chat :ee[]]
The General Assistant shares an agent for you: "share the Night shift triage agent with the SOC group, read-only". It names only people who already have an account, says who the agent is shared with afterwards, each group with its number of members, and takes access away at once when you ask.

It shares an integration, a knowledge base, a prompt or a skill the same way, with people and groups, at **Read only** or **Can configure**. It also gives a resource to another person: an agent when its owner or an administrator asks, the others when an administrator asks. When it gives away an agent, an integration or a knowledge base, ask it to let the former owner keep access: they keep **Can configure**.
:::

## What's next

- [Create an agent](/xtm-one/build/agents/).
- [Connect agents to your tools with integrations](/xtm-one/build/integrations/).
- [How access works in XTM One](/xtm-one/concepts/access/).
