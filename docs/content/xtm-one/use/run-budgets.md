---
title: Set what one agent run may spend
description: Cap the cost, tokens, tool calls and duration of one run of an XTM One agent on its Value tab, finish on a cheaper model instead of stopping, and understand how the platform budget applies.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
edition: ee
ee_adds: "You set the money, tokens, tool calls and time one agent run may use, and the run ends when it reaches any of them."
migrated_from:
  - xtm-one:/usage/agent-budgets/
---

A run budget caps what one run of an AI agent may spend: one chat answer, one assignment run, or one step of a flow. It bounds the run on four dimensions at once (money, tokens, tool calls and time) and ends the run when any of them is reached, with an answer written from the work done so far. Budgets exist because the other limits have the wrong shape: one round of an agent can fan out into a dozen tool calls, and a change of model can multiply the cost of the same work without any setting changing. This page sets an agent's budget and explains how it combines with the platform's.

::diagram{id=xtm-one-run-budgets-layers}

## Before you start

- You can edit the agent: you own it, or it is shared with you for editing.
- To raise a limit above the platform budget, you are an administrator. Anyone who can edit an agent may lower any limit.
- The platform budget is set by an administrator, with the `AGENT_LOOP_*` variables of the **Agent run budget** section of the [configuration reference](/reference/xtm-one/configuration/). By default every dimension is `0`, which means no limit.

## Where a budget comes from

There are up to three layers, and the nearest wins, dimension by dimension:

1. The **Run budget** of the agent's **Value** tab. It applies wherever the agent runs, chat included.
2. For an agent that is a member of a fleet, the **Run defaults** of that fleet's **Fleet settings**. They fill only the limits the agent leaves empty and, like the agent's run budget, only an administrator sets them above the platform budget.
3. The platform budget, the ceiling nobody but an administrator can exceed. Every assignment run inherits it. A chat answer or a flow step inherits it only when the agent, its fleet or the flow sets at least one field of the budget: otherwise, it runs with no budget.

In a flow, a **Budget** node wired to the agent adds a layer that can only tighten the limits of the agent and its fleet: where both set a limit, the lower one applies.

A run budget that pins only the cost does not lift the token limit: the fleet's or the platform's still applies. The fleet layer counts only for the fleet the agent is a member of: an agent that another fleet calls on runs on its own fleet's defaults. A ready-made fleet applies its run defaults only once one of its automations is switched on, and the built-in agents it gathered from earlier versions keep their own budgets. See [Run agents as a team with fleets](/xtm-one/build/fleets/).

| | Cost | Tokens |
| --- | --- | --- |
| Agent's **Run budget** | $2.00 | (empty) |
| Platform | $5.00 | 1,000,000 |
| **Effective** | **$2.00** | **1,000,000** |

## Set the agent's budget

:::steps
1. Open :menu[Orchestration > Agents], the agent, then its **Value** tab. The **Run budget** card follows the agent's return on investment (ROI); each of its fields shows the platform's value when it is empty. For a fleet member, the fleet's **Run defaults** fill an empty field instead, though the card does not show them.
2. Fill only the limits you want to pin for this agent:

   | Field | Bounds | Note |
   | --- | --- | --- |
   | **Max cost (USD)** | The priced model spend of one run | Needs a price for the model: with none, cost is not enforced and the other limits still apply |
   | **Max tokens** | The tokens of one run, prompt and completion together | |
   | **Max tool calls** | The tool calls of one run | Counts the calls of a round that fans out, which the maximum number of rounds does not |
   | **Max duration (seconds)** | The wall-clock time of one run | The tighter of this and the run's own timeout applies |

3. Leave the other fields empty. An empty field, or `0`, means inherit, not zero. Use **Inherit** next to a field to hand it back to the platform.
4. Click **Save budget**.

::screenshot{id=xtm-one-run-budgets-tab alt="The Run budget card of an agent before any limit is set: Max cost (USD), Max tokens, Max tool calls and Max duration (seconds) all on No limit, the Final-answer reserve at 10%, and Finish on a cheaper model below."}
:::

Leave a field empty rather than typing the platform's value to be explicit: a typed value freezes a copy that no longer follows the platform when an administrator changes it.

A field above the platform budget is flagged before you save, with the platform's value: **Above the platform budget of {value}. Only an administrator can set this.** Ask an administrator to set it. Once they have, the value stays: you can keep editing the rest of the agent, without being able to raise it further.

A budget you did not type yourself follows the same rule. Duplicating an agent or a fleet, importing an agent or adding one from the AI Catalog brings any limit above the platform budget down to it. Duplicating, importing or restoring an older version of a flow does the same to its **Budget** nodes. Restoring an older version of an agent leaves its run budget as it is. An administrator's copy keeps its values.

## Keep enough for the answer

A run that spends its whole budget on work would have nothing left for the call that writes the answer, and would return a raw digest of what its tools returned. The **Final-answer reserve** holds back a share of the cost and token ceilings for that closing call: work stops at the rest, and the answer may spend the full budget. The platform default is 10 %, and the slider goes up to 50 %. Leave the slider untouched to inherit, or click **Inherit** next to it to hand it back to the platform.

## Finish on a cheaper model instead of stopping

A cost ceiling usually means "do not spend more than this at this quality", not "abandon the task". With **Finish on a cheaper model** on (**Enable the failsafe**), a run that reaches its cost ceiling switches to a cheaper model, once, and carries on. The rest of the run, its answer included, is charged at that model's prices, so the ceiling still holds. The agent is told of the switch, and the run's trace records it.

- **Fallback model** chooses the model. **Platform fallback model** uses the **Fallback Model** an administrator sets in :menu[Administration > Settings > AI and models > Models]: see [Set up the platform in Settings](/xtm-one/administer/settings/#ai-and-models).
- With no **Fallback Model** set, **Platform fallback model** uses the fallback model that the Filigran AI Gateway marks, on a gateway the run's user may use. The **Fallback Model** card shows that model with the badge **Automatic**, and the option reads it in parentheses, such as **Platform fallback model ({value})**. With no gateway marking one, the run stops at its ceiling; on a gateway that marks none, the card reads **No fallback model**.
- It acts on cost only: a cheaper model buys no extra tokens, tool calls or time.
- The switch is refused, and the run stops at its ceiling, when the fallback has no known price, is the model the run already uses, cannot hold the agent's instructions in its context window, accepts fewer tools than the run offers, or is on another provider while the run depends on a structured output.

The reserve, the failsafe and the fallback model need no administrator: none of them can raise what a run spends. The failsafe is off on the platform by default; the **Finish on a cheaper model** card says what the agent inherits.

## What happens when a budget runs out

The run stops calling the model and writes its answer from the work it completed, using the reserve. The answer says which limit was reached, so you get a shorter result rather than a failure.

The page of an assignment run that a budget stopped shows the status **Incomplete**, and its **Result** card reads **The run budget cut this result short: it is partial.** A run its time limit or its maximum number of rounds stopped shows **Incomplete** too, with its own reason. An incomplete run is not counted as a failure in its fleet's health. A run that had already stored its whole result before the limit shows as completed.

A run's time limit, the tighter of **Max duration (seconds)** and the run's own timeout, keeps its last 35 seconds for that closing turn. A tool call made inside them is not started, and the agent reads that the time left is kept for closing. A tool call still running at that point is cut, and the agent is told that the run's time budget cut it, not the difficulty of the request. On a run of at least 210 seconds, the agent is also told, once, when fewer than 105 seconds remain, to record its state and follow-ups and then answer.

A consulted agent that would outlast the caller's tool call is stopped 30 seconds before that call times out. When an enabled assignment or an active flow trigger takes that agent's work items, the question becomes a work item of the consulted agent, which answers it there; a caller that was itself working a work item gets a follow-up item, which reopens with the answer. Otherwise no work item is created, and the caller reads that the call lacked time, not that the question was too hard. Work the consulted agent had already sent to an external partner agent is not lost: the work item lists those partner tasks, and the run that answers it collects their results instead of sending the work again. Without a work item, the caller reads the list, to pass on if it asks again.

When that closing call itself times out or fails, the answer says so, such as "The agent ran out of time while composing the final answer after using its tools.", followed by the partial results. The page of an assignment run that ends this way shows the status **Incomplete**, not a finished answer.

:::warning
A limit lower than the cost or tokens of a single model call makes every run stop at once and return a summary of tool output, unless the failsafe can start it on the cheaper model. The platform logs a warning at the start of each run. Raise the budget.
:::

:::example[Keep the night triage agent cheap, and let the weekly brief run long]
Sophie Laurent, the AI engineer of Grand Meridian Hotels, wants **Night shift triage** to answer each alert for a few cents, and the **Weekly Velvet Harbor brief** assignment of **Velvet Harbor watcher** to read every new report without stopping half-way. The platform budget, set by Marc Dupuis, is $5.00 and 1,000,000 tokens per run.

On **Night shift triage**, **Value** tab, **Run budget**:

| Field | Value |
| --- | --- |
| **Max cost (USD)** | `0.25` |
| **Max tool calls** | `40` |
| **Max tokens**, **Max duration (seconds)** | Empty: inherit 1,000,000 tokens and the platform duration |
| **Finish on a cheaper model** | **Enable the failsafe** on, **Fallback model** **Platform fallback model** |

On **Velvet Harbor watcher**, Sophie wants $8.00: the field shows **Above the platform budget of $5. Only an administrator can set this.** Hélène Marchetti, administrator, sets it. A long night alert now ends on the cheaper model instead of stopping at $0.25, and the Monday brief can spend up to $8.00.
:::

## Whose quota a run counts against

A run budget caps one run; the agentic quota counts the runs of a period. Whose quota a run counts against depends on how the run started, not on who owns the agent:

- **A run a person starts** counts against that person's quota and their groups' limits, whoever owns the agent: a chat turn, a manual run, the browser extension or an API call. The work it triggers counts for the same person: an agent it consults or transfers to, a task it delegates, an assignment it starts. When a colleague chats with an agent you own and shared with them, the turn counts against their quota, not yours. A company-managed agent follows the same rule.
- **A run nobody starts** counts against the quota of the agent's owner: a schedule, a webhook call, an event, a work item the agent picks up from its inbox. So does a channel message whose sender the platform did not verify, a message to an agent account that its owner did not write, and a run with no account behind it, such as a visitor of a public widget.
- **A built-in agent**, or an agent left without an owner, has no owner to charge: a run nobody starts counts against the quota of the account it acts as, or against the platform's limits alone when it acts as no account.

An administrator can charge an agent, or the fleet it belongs to, to another person in **Cost charged to**. That person's department then carries the whole cost of the agent. The quota does not follow by default: in the **Charge the cost** dialog, **Also move the quota of runs nobody starts**, off by default, moves the runs nobody starts to that person's quota, in place of the owner's or the acting account's. A run a person starts still counts against that person's own quota. See [Charge its cost to another person](/xtm-one/build/agents/#charge-its-cost-to-another-person) and [Charge a fleet to a person](/xtm-one/build/fleets/#charge-a-fleet-to-a-person).

When a run counts against your own quota and it is spent, you read that you reached your agentic execution quota. When it counts against someone else's, such as the owner's for a channel message the platform could not verify, you read "The agentic execution quota this agent is charged to is spent for the current period." and are asked to contact the agent's owner or an administrator, or to wait for the quota to reset. You never see the figures of the person who pays. See [Check your quota](/xtm-one/use/profile/#check-your-quota).

## What's next

- [Review what agents did](/xtm-one/use/work-history/), to read what a run spent and why it stopped.
- [Get answers about the platform's own activity](/xtm-one/use/platform-insights/), to see what each agent costs over a month.
- [Govern how AI is used](/xtm-one/administer/ai-governance/), for the platform's limits and quotas.
