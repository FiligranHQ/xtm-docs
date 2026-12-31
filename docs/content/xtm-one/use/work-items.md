---
title: Let an agent act later, at a time you choose
description: Ask any XTM One agent to post a message or run a task once, at a later time, then follow, cancel or reschedule that scheduled work item.
doc_type: how-to
products: [xtm-one]
personas: [cti-analyst, soc-manager]
owner: docs-xtm-one
last_reviewed: 2026-12-14
edition: ee
ee_adds: "You ask an agent once, and it does the work at the time you gave, as you."
migrated_from:
  - xtm-one:/usage/scheduled-work-items/
---

Ask any AI agent to do something once, later: "post this summary in the CTI team's channel tomorrow at 9:00", "check the open incidents on Friday at 17:00 and send me a recap". The agent stores a **scheduled work item**, and XTM One runs it at that time by itself, as you. There is nothing to set up. Work that repeats, every Monday or on every new alert, is not a scheduled work item but an assignment of the agent, added with **Add Assignment** on the agent's page: see [Create an agent](/xtm-one/build/agents/) and [Start an agent from another tool with a webhook](/xtm-one/use/webhook-triggers/).

::diagram{id=xtm-one-work-items-lifecycle}

## Before you start

- You can chat with the agent: see [Get answers from an agent in the chat](/xtm-one/use/chat/).
- Your time zone is set in your profile, so that "9:00" means 9:00 where you are: see [Set up your profile and API keys](/xtm-one/use/profile/).
- For a message to post, the agent has the integration that posts it, connected and usable by you (a Slack or Microsoft Teams integration, for example).

Every agent can schedule, list, cancel and reschedule its own one-off actions, whatever tools it was given: these tools cannot be removed from an agent. Only an administrator can turn scheduling off, for the whole platform (see [When scheduling is off](#when-scheduling-is-off)).

## Schedule an action from a chat

:::steps
1. In a conversation with the agent, say what to do and when, with the day and the time: "post this in #soc-night tomorrow at 07:30".
2. Read the card the agent shows in the conversation: the time in your time zone and in UTC, the action and where it goes, and a preview of the content.
3. Check the content and the time. Click **Cancel** to drop it, or **Reschedule** to pick another time.

   ::screenshot{id=xtm-one-work-items-schedule-card alt="Paul Garnier asks for a reminder at 7:30 Paris time, and Night shift triage answers with the card of the action: Check FD-PAR-03 before the front desk opens, Scheduled on Monday 13 April 2026 at 05:30 UTC, an Instruction for the SOC morning shift with its text, and the Reschedule and Cancel buttons."}
:::

The agent stores the action in one of two forms. It picks the one that fits your request; the card says which.

| Form | What runs at that time | Fits |
| --- | --- | --- |
| **Exact** | One of the agent's integration, channel or custom tools, exactly as prepared when you asked: the message, its mentions and its target are sent as stored, with no model involved. A tool of an MCP server cannot run this way: the agent schedules an instruction instead | Content that is final, such as a message you approved |
| **Instruction** | The agent runs the instruction in the background, with its tools, as if you asked it then | Work that depends on what is true at that time, such as "check the open incidents and post a summary" |

A time always carries its time zone. A time without one is refused rather than read as UTC. When the time an agent wrote is not your time zone on that date, for example across a daylight saving change, the agent is told, so it can correct it.

An action runs as you, so the agent schedules it only when you can use that agent yourself. An agent you reach only through another agent's handover may work for you without being yours to open. Asked to schedule for you, it schedules nothing, since the action would be refused at its time. It is told to file a work item for itself, to be taken from that time, instead. Moving an action to a new time is refused the same way once you can no longer use its agent.

## What happens at the time

XTM One checks every minute for actions that are due, and runs each one once:

1. It checks everything again: scheduling is on, the agent exists and is enabled, your account is active and can still use the agent, AI is available, and, for an exact action, the tool is still available to the agent for you: the integration connected, and shared with you or lent through the agent by its owner (see [Share agents and resources](/xtm-one/build/sharing/)), and the tool not denied or waiting for approval.
2. It runs the action, as you: with your rights on the agent and the integrations the agent uses for you.
3. It records the outcome. **Done** keeps what the tool or the agent returned as proof, such as the link of the posted message. **Blocked** keeps the reason: a check that failed, or the error of the tool.

The outcome is posted back in the conversation the action came from, and you receive a notification. The run shows in :menu[Work > Operations] under the action's title, and its page links back to the action with **View the scheduled work item**, which opens the work item's own page; **Back to Work Items** goes from there to the list.

An **Instruction** acts as you, but nobody starts it at its time, so its model calls count against the agentic execution quota of the agent's owner: yours when the agent is your own. When an administrator charged the agent to another person and moved its quota too, they count against that person's quota; a built-in agent's count against yours. When that quota is spent, the action is **Blocked** with the reason. See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).

An action is never sent again blindly. A failure is retried, at most a few times, only when the action provably did not reach its target (the model provider could not be reached, the target answered "too many requests"). If XTM One restarts while running an action, or its run moves to another worker of the platform, the action goes on by itself: an instruction resumes where it stopped, and an exact call that may have reached its target goes to the agent, which checks the target first and makes the call only if it was not done. Such an action cannot be rescheduled: schedule a new one if needed. Only an action stopped by the emergency stop, or whose run was cancelled or deleted, is **Blocked** as interrupted.

An agent can also schedule an action while it works on a task a partner's agent sent over A2A. At its time, the action runs within the limits of that task. In that task, the agent lists, cancels and reschedules only the actions that partner scheduled. When the partner's access through the integration was revoked meanwhile, the action is **Blocked**: "The exposure the partner scheduled it through was revoked, so it was not run." See [Let a partner's agents work with yours over A2A](/xtm-one/build/integrations/#let-a-partner-s-agents-work-with-yours-over-a2a).

An action runs up to 15 minutes late, when the platform is busy. Past that, it is **Missed**: it is not run at a time nobody chose, and you are notified. Reschedule it to run it, or cancel it.

## Schedule work on the files of a chat

An **Instruction** scheduled from a chat runs in that chat's sandbox workspace, where the agent's code interpreter keeps its files: at the time, the agent reads the files it prepared with you, and writes there. A one-off that this run schedules in turn keeps the same chat, its workspace and the posting of its outcome. The chat must still exist; the files are those its workspace holds at that time, and a chat's workspace is deleted after 7 days without use by default (see [Let an agent run code in a sandbox](/xtm-one/use/sandbox-workspace/#limits-and-clean-up)).

An instruction scheduled outside a chat, by an assignment run for example, starts with an empty workspace of its own. When its text names a `workspace/` file, the agent is warned that the run will not find it, and told to hand the file over another way: as a file of the conversation, as an attachment of the work item, or by scheduling from the chat that holds it.

:::example[Check the night's hosts again before the day shift]
On 12 April 2026 at 23:40, Paul Garnier has had **Night shift triage**, with its code interpreter, list the hosts that ran the Velvet Harbor loader in `workspace/velvet_harbor_hosts.csv`. He writes in the same conversation:

> Tomorrow at 06:30, check the hosts in workspace/velvet_harbor_hosts.csv for new EDR alerts, and give me the list of those still active.

The card shows an **Instruction** for Monday 13 April 2026, 06:30 (Europe/Paris). At 06:30, the agent opens the same `velvet_harbor_hosts.csv`, checks each host, and posts the list in Paul's conversation.
:::

## Follow, cancel or reschedule

A scheduled action shows only to the person who asked for it, whatever the agent, and to administrators when the agent works in a fleet. One more exception: in a chat with an agent you own, the agent can list and cancel the actions it, or another agent of yours it hands work to, scheduled for other people. A handover marked **Deprecated** no longer lets it cancel or reschedule the target's waiting actions: see [Create an agent](/xtm-one/build/agents/#share-it-with-a-team). You find your actions in four places:

| Where | What you see and do |
| --- | --- |
| The conversation | The card, then the outcome. Ask the agent "what did you schedule for me?" to list them |
| :menu[Orchestration > Agentic Flow], **Schedule** view of the **Agent-to-agent map** | Every action waiting, marked **One-off**, on the same timeline as the assignments, which are **Recurring**: see [Follow how agents hand work to each other](/xtm-one/use/agentic-flow/) |
| :menu[Work > Tasks], **Work Items** tab | Each action as a work item with a calendar badge naming its state (**Scheduled**, then **Done**, **Blocked** or **Missed**), its time, its tool and target, and **View the run** once it ran. Click it to open its own page, with the preview and the outcome; `Ctrl` + click (`Cmd` + click on a Mac), `Shift` + click or a middle click opens it in a new tab. The **Scheduled** filter shows them alone |
| The agent's **Overview** | The **Coming up** card: your actions on that agent and its next assignment runs |

**Cancel** and **Reschedule** work everywhere the action shows, and from the chat ("move it to 08:00"). Cancelling before the time runs nothing. A running action can no longer be moved, nor one that is **Done** or cancelled: schedule a new one. A **Blocked** or **Missed** action can be rescheduled, unless platform restarts cut its run.

An administrator cancels any person's action before it runs, whatever the agent. They click **Cancel** on it in **Work Items**, where they see the actions of every fleet's agents. They can also ask an agent in the web chat, with the action's ID and a reason. The action's result then reads "Cancelled on", the date and time in UTC, and "by an administrator, before it ran." An administrator does not reschedule another person's action.

Every scheduled action, each cancel and reschedule, and the run that executed it are recorded in the audit log. An administrator's cancel of another person's action is recorded as theirs, with the action's owner and the reason given.

## When scheduling is off

An administrator turns scheduling off for the whole platform in :menu[Administration > Settings > Access and security], under **Security options** (**Scheduled work items**), or with `SCHEDULED_WORK_ITEMS_ENABLED=false`, which wins: see the [configuration reference](/reference/xtm-one/configuration/). While it is off, agents answer that scheduling is disabled by the administrator, actions that come due are marked missed, and listing and cancelling keep working. The [emergency stop](/xtm-one/administer/emergency-stop/) also stops an action being run.

:::example[Post the morning handover in the SOC channel]
On 12 April 2026 at 23:10, Paul Garnier, SOC analyst on the night shift, has finished a summary of the night's Velvet Harbor alerts with **Night shift triage**. Julien Bernard, the SOC manager, wants it in the `#soc-night` Slack channel when the day shift arrives. Paul writes in the same conversation:

> Post this summary in #soc-night tomorrow at 07:30, and mention @julien.bernard.

The card shows:

| Field | Value |
| --- | --- |
| Time | Monday 13 April 2026, 07:30 (Europe/Paris), 05:30 UTC |
| Action | **Exact: send_slack_message** to the Slack channel `#soc-night` |
| Preview | The summary, with the mention of Julien Bernard |

At 07:30, XTM One checks that **Night shift triage** is still enabled and that Paul's Slack integration still reaches `#soc-night`, then posts the message as stored. The card in Paul's conversation turns to **Done**, with the link of the Slack message, and Paul gets a notification when he wakes up.
:::

## What's next

- [Follow how agents hand work to each other](/xtm-one/use/agentic-flow/), to see every one-off action and assignment on one timeline.
- [Review what agents did](/xtm-one/use/work-history/), to open the run of an action.
- [Create an agent](/xtm-one/build/agents/), to give an agent work that repeats.
