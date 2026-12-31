---
title: Protect your data and approve what agents do
description: What XTM One sends to an AI provider and keeps, how to scope what agents reach, and how to make agents ask a person before running a tool that changes something.
doc_type: how-to
products:
  - xtm-one
personas: [admin, ai-builder]
owner: docs-xtm-one
last_reviewed: 2026-11-08
edition: ee
ee_adds: "You decide what each agent may read and do, and an agent can stop before a sensitive tool call until a person approves it."
migrated_from:
  - xtm-one:/administration/ai-governance/
---

An agent sends what it needs to answer to the AI provider you configured, and acts through the tools it is given. Governing AI in XTM One is deciding three things: which provider sees the prompts, what each agent may reach, and which of its actions wait for a person. This page explains what leaves the platform and what stays, then turns on tool approvals, the gate that stops an agent before a tool call until someone approves it.

::diagram{id=xtm-one-administer-ai-governance-approval}

## What an AI provider receives

A call to a model carries what the model needs to answer:

- the agent's persona, instructions and guardrails;
- when the organization context is on for the agent, your organization's identity from its profile (name, sector, regions, size, risk appetite) and the list of what else the profile holds, which the agent reads with `get_organization` when it needs it: see [Choose what every agent receives](/xtm-one/administer/organization-profile/#choose-what-every-agent-receives);
- the conversation or the assignment's prompt, with the recent messages;
- what the agent pulled in to answer: the passages of a knowledge base it retrieved, tool results, the payload of a trigger;
- the definitions of the tools it may call.

What never goes into a call: the stored credentials of integrations and channels, passwords and session tokens, and the full knowledge bases. Only the retrieved passages travel at question time. The whole text of a document goes once to the embedding model, when it is added to a knowledge base, and so do an agent's saved memories.

:::warning[Your provider sees your prompts]
XTM One does not anonymize or redact prompts before sending them, and stores them in your own deployment. Whether the provider keeps or trains on what it receives is decided by its terms, not by XTM One. XTM One itself never trains or fine-tunes a model on your data.
:::

Where prompts are processed is the provider's choice:

- **A hosted provider** (OpenAI, Anthropic, Gemini, Mistral...) processes them on its own infrastructure.
- **A local provider** (Ollama, or an OpenAI-compatible server on your network) keeps them inside your perimeter. The embedding model can be a local one even when chat runs on a hosted provider, so that documents never leave the network.

Choose the providers, and who may use each one, in :menu[Administration > Settings > AI and models > Models]: see [Set up the platform in Settings](/xtm-one/administer/settings/#ai-and-models).

A failed call can reach another provider. When a chat or run model still fails after its retries (a rate limit, an overload, a provider error), XTM One tries the **Fallback Model** of the same **Models** section first, then the default models of the other configured providers. It only fails over to providers the person may use, never to another team's. With no **Fallback Model** set, the fallback model your AI Gateway marks takes its place: the card shows it with the badge **Automatic**. To keep prompts on one provider, make it the only chat provider people may use.

A **Fallback Model** of image, video, speech or music generation, in :menu[Administration > Settings > AI and models > Media], may be on another provider. When the default model cannot serve a generation (the provider does not answer, a quota runs out, the model is no longer served), the fallback's provider receives that request instead. For image, speech and music, a fallback on a provider the person may not use is skipped. On **None**, image and speech generation still fail over to the fallback model your AI Gateway marks, when it marks one among the providers the person may use; music stays on the default model's provider. To keep every image and speech generation on one provider, make it the only one people may use.

## Scope what each agent reaches

An agent only sends what it can reach. Keep each one to what its task needs:

- the knowledge bases it reads, and the integrations, MCP servers and tools it calls;
- per assignment, a narrower set of tools and knowledge bases than the agent's;
- its **Guardrails**, the rules it always follows ("never send external email"), kept apart from its persona so that an edit to its tone cannot erase them.

On a public chat widget, anyone who opens a page carrying it talks to the agent without an account, and the calls the agent makes for them leave from your platform's network. There, the agent calls only the MCP servers its owner turned on under **MCP servers on the widget**, in the **Web Exposure** card of its **Configuration** > **Channels & Bots**, with the tools selected for each server on the agent. Only a remote server at a public address, with no authentication, no stored header, no relay group and no credential in its URL, can be turned on; one that gains any of them later is left out. No one can approve there: on an agent that asks before running tools, a gated tool stops and the widget tells the visitor so. The **Security audit**, in :menu[Administration > Settings > Access and security], lists the widgets that call MCP servers.

XTM One watches for attempts to make an agent ignore its rules (prompt injection, jailbreak). From a person with an account, it records them as security events in the audit log and lets the message through. From an anonymous person, on the public chat or in a channel, it writes them to the application log only, and blocks those of high severity. XTM One also adds its own protections to every run: it wraps what agents fetch from outside (web pages, webhook payloads) so that it reads as data and not as instructions, adds fixed security instructions to every agent, and corrects the links to modules an answer gives. To block such attempts, connect Nova: see [Protect agents from prompt injection with Nova](/xtm-one/administer/prompt-safety/).

## Approve what agents do

On an agent that asks before running tools, a tool call stops until a person approves it. It runs without asking when a tool rule lets that tool run, when its integration, connected platform or bot is set not to ask, or when the person allowed it for themselves: see [Which tools ask first](#which-tools-ask-first) and [Answer an approval](#answer-an-approval). The platform checks each call before it runs: the model cannot talk its way past it. Tool approvals are opt-in: until you turn them on, no agent asks, except before a NodeZero tool that starts an attack on live systems (see [Which tools ask first](#which-tools-ask-first)) or before filing a conversation into a workspace other people can see. A fleet that an administrator set, through the API, to enforce its gates at tool level (`enforce_at_tool_level`) also pauses its members' tool calls that its [human approval level](/xtm-one/build/fleets/#choose-what-waits-for-a-person) makes wait, whatever the agent's own setting, until **Suspend all approvals**.

### Before you start

- Your account is an administrator, for the platform settings. Whoever manages an agent can set the agent's own choice.
- The agents run with AI switched on.

::screenshot{id=xtm-one-administer-tool-approvals alt="The Tool approvals section of Settings > Access and security marked Not in use: no agent asks before running tools, and Every agent asks by default is off, with Tool rules below."}

### Turn approvals on

:::steps

1. Open :menu[Administration > Settings > Access and security > Tool approvals]. The top says whether approvals are **In use**, **Not in use** or **Suspended**, and lists the agents that ask.
2. To make every agent ask, turn on **Every agent asks by default** and confirm. Agents left on **Follow the platform default** follow it, the General Assistant included where chat is available.
3. To make one agent ask, open the agent, then **Configuration** > **Tooling**, and set **Ask before running tools** to **Ask**. **Don't ask** exempts one agent from the default. This works on the built-in agents too: it is part of what an administrator may change on them, with their integrations, knowledge bases, skills, model and organization notes, and every release keeps it. The built-in agents of the built-in fleets are the exception: they never ask, whatever this setting, and their fleet's [human approval level](/xtm-one/build/fleets/#choose-what-waits-for-a-person) sets what waits for a person.
4. Review **Tool rules** (below). Every change applies at once: there is nothing to save.

:::

Every tool call is recorded with why it ran:

- a tool rule let it run, or its integration, connected platform or bot is set not to ask;
- a saved approval or the person's **Allow every tool for me** covered it;
- a person approved it;
- it ran while the agent did not ask, or while approvals were suspended.

Changes to the default, the suspension and the tool rules are recorded in :menu[Administration > Audit logs]; the **Approval for connected platforms** choices are not.

### Which tools ask first

On an agent that asks, a tool asks first unless a rule lets it run. XTM One ships rules that let the tools that only read (search, list, fetch) run without asking, including the read tools of your integrations, of the company-managed MCP servers and of the connected modules. The read tools of a newly connected integration run without asking at once. A tool its MCP server marks as one that changes something is never taken for a read, whatever its name. A tool nobody considered yet, such as a custom tool, asks.

**Tool rules** lists every tool and whether it asks first:

- **Let it run without asking** trusts a tool for everyone, even one that deletes: XTM One warns but does not refuse. The few tools that always ask, whose every call changes something a person must see first, keep asking whatever the rule. **Add a tool by name** does it for a tool not connected yet.
- **Make it ask first** gates a read tool XTM One ships as trusted. The choice survives upgrades. **Back to the default** undoes it.
- **Make all its reads ask first** gates every read tool of a connected platform at once.

Some tools ask on purpose even though they only read: those that download a file into the agent's context (an attachment, a shared file), and the `manage_…` tools of the modules, which can list or delete depending on the call. `code_interpreter` runs without asking by default: make it ask first if a person must see generated code before it runs.

A NodeZero tool that starts an attack on live systems, such as a pentest or a 1-Click Verify, asks a person at every call. No setting lets it run alone, whether **Don't ask**, a tool rule, **Yes, always** or a suspension. In a chat, it shows the approval prompt even on an agent that does not ask. Where no one can approve, it is refused and nothing starts: in a bot, on the public chat widget, or from an MCP client. It is also refused in an assignment run of an agent that does not ask, or while approvals are suspended. The Picus Security and AttackIQ tools that launch a test do the same only in a fleet whose validation waits for a person. Elsewhere, they ask like any other tool that changes something. A fleet whose validation an administrator let run without approval starts any of them without a person: see [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person).

The tools of a Slack, Teams or Discord bot are never trusted automatically, since reading a channel reads people's conversations. A bot cannot show an approval prompt: a gated tool asked for there stops, and the bot says so. Each bot has its own **Ask before running tools** switch in :menu[Administration > Settings > Integrations > Channels & Bots] to let it run its tools. See [Collect tool approvals in your own chat client](/xtm-one/administer/chat-approvals/).

**Approval for connected platforms** has one switch per connected OpenCTI, OpenAEV or OpenCRQ: on, its tools that change data ask first; off, they run without asking. Without an administrator's choice, a platform's tools that change data ask, whether or not it can show approval prompts. Only a platform that does not say it can show them runs them without asking when `TOOL_APPROVALS_PLATFORM_DEFAULT=skip` was set at its first connection. Once an administrator chooses, the choice holds, and the card offers **Require approval** when the platform later can show prompts. Any other integration has its own **Ask for approval before running its tools** switch, on its **Configuration** tab: off, every tool of that connection runs without asking.

### Answer an approval

The reviewer sees the tool, what it does and each argument with its description, then answers **Yes**, **No** (the agent is told and can propose something else) or **Yes, always**. They answer on the run itself, or in :menu[Work > Operations], where **Awaiting input** filters the paused runs and several can be answered at once. **Reject** over several runs asks for one reason, applied to each. The notification bell says a run is waiting and links to it.

- **Yes, always** saves a preference for that person only, which also covers their scheduled runs. Another person is still asked. It is dropped when the tool's parameters change. It covers the tool of one MCP server or one custom tool: a tool of the same name on another server asks again. An approval of an MCP tool given before 1.261110.2 names no server, so the person is asked once more.
- **Allow every tool for me**, in each person's **Tool approvals** of their profile, stops asking them, tools that delete included, except for the tools that always ask and in the runs of company-managed agents. It is recorded in **Audit logs**.
- A scheduled run that reaches a gated tool pauses and waits, without time limit, and its owner is notified. To let an agent's scheduled work run unattended, let its tools run without asking, or set the agent to **Don't ask**.

### Suspend all approvals

**Suspend all approvals**, at the bottom of **Tool approvals**, lets every tool call run without asking, for everyone, until **Resume approvals**. The rules stay saved. Runs already paused stay paused: answer or dismiss them in :menu[Work > Operations]. The NodeZero tools that start an attack on live systems are the exception: they still ask in a chat, and an assignment run refuses them. Use it for an emergency, such as an outage of the people who approve.

## How long XTM One keeps what agents did

Everything lives in your own deployment.

| Data | Kept | How to control it |
| --- | --- | --- |
| Conversations and messages | Until deleted | Delete the conversation, or its agent |
| Assignment runs and results | 90 days by default after the run ended | **Runs (days)**, from 0 (kept forever) to 3650, under **Coordination retention** in :menu[Administration > Settings > Usage and quotas > Observability]. `ASSIGNMENT_RUN_RETENTION_DAYS` only sets the window a platform starts with: once the **Observability** section has been saved, **Runs (days)** wins. An hourly pass deletes the finished runs past it; a run still working or waiting for a person is kept. Or delete the run, or the assignment |
| Language model traces | 90 days by default | **Trace retention (days)**, from 1 to 365, in :menu[Administration > Settings > Usage and quotas > Observability]. **Store full payloads** off keeps no prompt, answer or tool content; **Enable local trace storage** off stores no new trace; the traces already stored stay until the retention deletes them. **Archive expired traces**, which needs object storage (S3), copies the traces past the retention to your bucket, under **Archive prefix** (`trace-archive/` by default), before deleting them |
| Archived traces | Off by default; once on, 365 days by default after they leave the trace store | **Archive retention (days)**, from 1 to 3650, in the same **Observability** section. The archive holds the prompts and answers of those traces. It is emptied past that window even after archiving is turned off |
| Daily usage aggregates | Without limit | Counts, tokens, cost and latency per day, agent, model and person, so that **Model usage**, in :menu[Administration > Observability], covers long periods. No prompt nor answer |
| Audit logs | 90 days by default | **Audit log retention (days)**, from 30 to 3650, in the same **Observability** section. Older entries are deleted every hour. Each person's last sign-in is kept past the window, and so are the sign-ins their login history lists: as many as **Sign-ins shown**, 5 by default, in the **Login history** card of :menu[Administration > Settings > Access and security > Authentication]. So is every transfer of an agent's ownership, so that past usage keeps counting for the owner of that time. Read by administrators; anyone else reads, through the **Platform Insights** tool, only the entries filed under their own account |
| Webhook calls | 90 days by default, like the audit logs | The same **Audit log retention (days)** deletes them every hour. Each call received on a webhook URL keeps its sender address, whether the sender was verified and what it started, never its content. Read by administrators, in :menu[Administration > Audit logs], tabs **Webhook calls** and **Webhook senders**: see [Trace the calls received on webhook URLs](/xtm-one/administer/audit-logs/#trace-the-calls-received-on-webhook-urls) |

Application logs and metrics are kept by your own log and monitoring systems. See [Monitor and troubleshoot XTM One](/deploy/operate/xtm-one/).

:::example[Make the SOC triage agent ask before it changes anything]
"Night shift triage" helps Paul Garnier triage the night's alerts. It reads OpenCTI and OpenAEV, and can create tickets in Jira and post in the Slack channel #soc-night. Hélène Marchetti wants a person to approve anything it changes, without slowing its reads.

1. Sophie Laurent opens "Night shift triage", **Configuration** > **Tooling**, and sets **Ask before running tools** to **Ask**.
2. In :menu[Administration > Settings > Access and security > Tool approvals], Hélène checks **Tool rules**: the OpenCTI and OpenAEV reads run without asking, the Jira ticket creation asks first. She clicks **Make it ask first** on `code_interpreter`.
3. **Every agent asks by default** stays off: "Crisis briefer" and "Velvet Harbor watcher" only draft text.

At 2:40, the agent proposes to create a Jira ticket for an alert on the PowerShell loader of Velvet Harbor. The run pauses; Paul reads the summary and priority it proposes in :menu[Work > Operations], **Awaiting input**, and answers **Yes**. Its OpenCTI searches never stopped.
:::

## What's next

- [Protect agents from prompt injection with Nova](/xtm-one/administer/prompt-safety/)
- [Collect tool approvals in your own chat client](/xtm-one/administer/chat-approvals/)
- [Stop every agent at once](/xtm-one/administer/emergency-stop/)
- [Review what agents did](/xtm-one/use/work-history/)
