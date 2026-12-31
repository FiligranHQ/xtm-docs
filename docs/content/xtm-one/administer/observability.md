---
title: Follow what agents do and what they cost
description: Read Model usage, Outcomes, Traces and Sessions in XTM One to see what the AI costs and what the agents' work is worth, and to follow a failing or costly agent's run step by step.
doc_type: how-to
products: [xtm-one]
personas: [admin, soc-manager, ai-builder]
owner: docs-xtm-one
last_reviewed: 2026-11-29
---

XTM One records what every AI agent does: each answer in a chat, each assignment run, each piece of work one agent hands to another is a trace, with every model call and tool call inside it. :menu[Administration > Observability] reads that activity in four tabs. **Model usage** says what the AI costs, for which agents, people and models, how fast it answers and how often it fails. **Outcomes** says what the agents' work is worth: the hours it saved and its value once the model cost is paid. **Traces** lists the traces one by one, to find the run that went wrong, and opens each one step by step. **Sessions** groups them by conversation. This page reads the four tabs, then follows a costly agent from the dashboard to the call that explains it. What a trace keeps and for how long is set in [Settings](/xtm-one/administer/settings/#usage-and-quotas).

::screenshot{id=xtm-one-observability-analytics alt="The Model usage tab over the last 30 days: the six key figures with their change against the previous 30 days, then the Usage over time chart and the Top agents ranking that lists the agents by cost."}

## Before you start

- **The four tabs** are for administrators. A user who is neither an administrator nor a group manager does not see the **Observability** row, and its addresses take them back home.
- **A group manager** sees one row, **Model usage**, narrowed to the current members of the groups they manage, administrators excepted. They cannot open **Outcomes**, **Traces**, **Sessions** or a team member's trace. See [Group managers](/xtm-one/concepts/access/#group-managers).
- **An agent's owner**, and the people a personal agent is shared with as **Full access (incl. chats)**, read that agent's traces on its **Observability** tab and open each trace from there. Once an agent is company-managed, only an administrator and the owner it kept read its traces.
- **New traces are recorded** while **Enable local trace storage** is on. Turned off, it records no new trace, and the traces already stored stay until their retention deletes them. You set it in :menu[Administration > Settings], tab **Usage and quotas**, section **Observability**, with **Configure**. With **Store full payloads** off, a trace keeps timings, tokens, cost, model, status and failure cause, but no prompt, answer or tool result. Traces are deleted after **Trace retention (days)**, 90 by default.
- **Expired traces can be archived** rather than deleted. With **Archive expired traces** on, in the same section, XTM One copies each day's expired traces to the S3 bucket before it deletes them. They go under **Archive prefix**, `trace-archive/` by default. The archive keeps them for **Archive retention (days)**, 365 by default, from 1 to 3650, then deletes them. The switch needs object storage: without the S3 settings, it cannot be turned on. The section's **Store size** block, for administrators, gives the rows and size of the trace tables and an estimate of their size at the current retention, once 7 days of traces are recorded.
- **Costs** need a price for each model, set in the same tab, section **Model pricing**. When the deployment sets `OBSERVABILITY_COST_DATA_ENABLED=false`, every cost shows as `--$`: see the [configuration reference](/reference/xtm-one/configuration/#advanced-tuning).
- **Outcomes** counts the runs of the agents and fleets that declare a unit of work, and the deliverables finished in chats: see [Count what an agent produces](/xtm-one/build/agents/#count-what-an-agent-produces).

## Read Model usage

Open :menu[Administration > Observability], tab **Model usage**. Everything on the tab answers for the window and the filters at the top.

- **The window**: **24H**, **7D**, **30D** (the default), **90D**, **6M**, **1Y** or **Custom** dates. A window longer than 7 days is read from daily totals that XTM One keeps after the traces are deleted, so **6M** and **1Y** still answer with a 90-day retention.
- **The filters**: **All groups**, **All agents**, **All models** and **All sources** narrow every card at once. A group means its current members: a person who changes group takes their past usage along. **Clear filters** shows how many values are picked (each group, agent, model or source counts one, and a window other than **30D** one more), and resets them and the window. The window and the filters stay in the address, so you can send a view to a colleague.
- **Refresh Analytics**, for administrators, rebuilds the missing daily totals of the last 30 complete days in the background. "Analytics refresh started" confirms it, and you are notified when it ends. Use it when the tab says "Stats may be incomplete", with the age of the last build: the daily totals have not been built for more than 48 hours.

### The key figures

Each figure carries a badge with its change against the previous window of the same length (**vs previous 30 days**). On cost, latency and errors, a rise shows as bad news. A figure read short, here and in every card of the tab, gives its exact value on hover: $61.2K reads $61,176.89. The badge's tooltip gives the exact change, then the figure of the previous window, such as "Was $298.41 vs previous 30 days".

| Figure | What it measures | What to do with it |
| --- | --- | --- |
| **Total Cost** | What the model calls cost, in US dollars, with the cost per trace under it | A rise with the same number of traces means heavier runs: look at **Top agents** by **Cost / trace** |
| **Traces** | How many pieces of agent work ran | Follows adoption. A sudden rise often comes from one assignment that runs too often |
| **Total Tokens** | The tokens sent to and received from the models | Explains a cost on a model without a price |
| **Avg Latency** | How long a trace takes from start to end, on average | Read **Latency** for the slow tail, which an average hides |
| **Error Rate** | The share of traces that failed | Open **Top errors**, then the failed traces |
| **Avg Feedback (0-1)** | The average rating people gave the answers, from 0 to 1 | A drop after a change of prompt or model points at that change |

A run that ends on an error, a cancel or a stop of the platform costs what its model calls cost, with their tokens. The upgrade that brought this corrects, once and in the background, the past traces of such runs recorded at $0 with no tokens: each takes the sum of the costs its model calls recorded at the time, without pricing them again. It walks the oldest day first and rebuilds each day's totals, so the cost of past days, and the comparison with the previous window, can rise while it runs. The quotas do not change.

**N traces with unknown cost**, under the figures, counts the traces whose cost is not known: every cost total leaves them out. They are the traces of a model without a price, and the runs cut before any of their model calls reported its tokens, which no price fills. Add the price in **Model Pricing**, then **Reprice $0 traces** to fill the cost of the first ones. A confirmation first counts the traces and spans it will price; a cost already recorded never changes. The repricing then runs in the background, one at a time on the platform. The section reads **Repricing traces** with its counts so far, then **Traces repriced** with the days whose totals it rebuilt. On an error, it reads **Trace repricing failed** and what it repriced before.

### The cards

- **Usage over time**: the cost per model, or the traces per source, by **Day**, **Week** or **Month**. **Stacked** draws the six largest series and groups the others as **Other**; **Total** draws one bar. Click a series under the chart to hide it.
- **Top agents** ranks by **Cost**, **Traces**, **Cost / trace** or **Avg latency**; **Top models** and **Top users** by **Cost**, **Traces** or **Tokens**. Each shows the **Top 5**, **Top 10** or **Top 25**. A group manager reads **Top team members**. Click an agent to open its page, when you may open it. A deleted agent carries a **Deleted** chip, a disabled one **Disabled**. To read the whole tab for one agent, pick it in **All agents**.
- **Traces by source**: where the work came from. **Agent Chat** is a conversation with an agent, **General Chat** with the General Assistant, **Assignment** a scheduled or triggered run; the other sources gather the platform's own model calls, such as **Platform Health** for the explanations it writes of a module's open findings. Click a source to filter the page on it.
- **Latency**: **Percentiles** (P50 to P99 over the window), **Daily median**, or **By model** (the median and P95 of the ten busiest models). The headline reads "Median 4.2s, 95% under 12s": the second number is what the slowest answers cost your users.
- **Cost breakdown**: one table, **By agent**, **By user**, **By group** or **By model**. Click a row to open the agent, or, for an administrator, the person or the group.
  - **By agent** shows each agent's owner, or a **Company** badge for a company-managed agent. Its **Status** filter keeps the **Active**, **Disabled** or **Deleted** agents.
  - **By user** shows each person's groups and how many agents they used, with a **Groups** filter.
  - **By group** shows the active users out of the members, and the average cost per active user.
  - **By model** shows input and output tokens and cost, P50 and P95.

  Runs with no account behind them (an anonymous channel sender, a public widget visitor, the global MCP key, an assignment run without a user) show apart as **No user account**. A person in several groups counts in each, so the groups can add up to more than the total. When a view cannot be read, the card says "Could not load this breakdown." with **Retry**.
- **Top errors**: the failed traces of the window that recorded an error message, grouped by that message (its first 200 characters), agent and model, the most frequent first and up to 500 groups, with the **Count** and when each was **Last Seen**. Its **Agent** and **Model** filters narrow the list.

The tables sort on every column and search. They show 10, 25, 50 or 100 rows a page, hide columns with **Columns**, and **Clear all filters** resets their filters. Drag the right edge of a column's header to widen or narrow the column; a double click on that edge puts it back to its default width, and **Reset column widths**, in **Columns**, puts back every column of the table. Your browser keeps each table's page size, hidden columns and column widths for your next visit. In a narrow window, a few columns step aside (**Avg cost / trace**, **Avg latency** and **Avg feedback** of **By agent**, **Agents** and **Avg cost / trace** of **By user**, **Input Cost**, **Output Cost** and **P50** of **By model**): **Columns** brings them back. Large figures read short, such as $61.2K, with the exact figure on hover: costs to the cent, latencies in milliseconds, such as 1,234ms. **Export CSV** downloads every row that matches the search, with the exact figures.

## Read what the agents' work is worth in Outcomes

Open :menu[Administration > Observability], tab **Outcomes**. It says what the agents and fleets delivered over the window: the hours of work they saved people, and what that time is worth once the model calls are paid. It counts every agent or fleet that declares a unit of work, such as a threat report triaged or a detection rule written. Reading it never starts a run nor calls a model.

::screenshot{id=xtm-one-observability-outcomes alt="The Outcomes tab over the last 30 days: the Hours saved, Net value and Review rate cards, then the table of the agents and fleets that count a unit of work, with Velvet Harbor watcher and its runs, units, hours saved, cost and net value."}

- **The window**: **7D**, **30D** (the default), **90D** or **All**. **Export CSV** downloads the figures: the totals, each breakdown (by source, agent, fleet, unit of work, week and person) and the assumptions. **Export PDF** downloads the value report: the totals and the top 8 rows of each breakdown but the weeks. A new page then says how the figures are computed, with the assumptions.
- **Open Value** opens the **Value** tab of :menu[Work > Tasks] at the organization's scope. Every user reads there the value of the agents and fleets they can open.
- **An estimate**: while some minutes or rates are still the catalog's defaults, a note says "Estimated: some minutes or rates are catalog defaults. Set your own to replace them." **Units and rates** opens the place to set them, in [Settings](/xtm-one/administer/settings/#organization).

| Card | What it measures |
| --- | --- |
| **Hours saved** | The time people did not spend producing the units, review time deducted. Under it, the runs counted, the work items when a fleet counts them, and the chat deliverables when agents finished decks, reports or documents in conversations. A range from a low to a high estimate shows when the units carry one |
| **Net value** | What those hours are worth at the hourly rate of the role that would do the work, minus the model cost. Under it, the cost, or "no priced model or no run cost recorded" when the runs cost nothing |
| **Review rate** | The share of records a person reviewed, such as "Reviewed 3 of 12 records (optional)". Review is optional: a run nobody reviewed still counts |

When the deployment hides costs, every cost and net value reads **Hidden**.

The table lists the fleets and agents, the largest net value first: **Name**, **Type** (**Fleet** or **Agent**, with a **Type** filter), **Runs**, **Units**, **Hours saved**, **Cost**, **Net value** and **Reviewed**. Click a fleet's row to open the fleet's page, an agent's row to open the agent's **Value** tab, with its return on investment (ROI) and its run budget. Search the fleets and agents in the **Search fleets or agents...** box, hide the columns you do not need with **Columns**, and resize a column by dragging the right edge of its header, as on **Model usage**.

A built-in fleet reset to its factory state counts only what happened from its reset on, in its row and in the cards alike. The reset deletes nothing: its earlier runs keep their traces in **Traces**, and only leave the value figures.

The table ends with summed rows, so that it adds up to the cards; hover the icon next to each name for its meaning:

- **No agent (general chat)**: the value and cost no agent carries, such as the General Assistant's chats.
- **Other agents and fleets**: the agents and fleets you cannot open, or used by too few people to be shown apart.

Under the table, two lists say where each figure comes from, with this window's numbers:

- **How this is computed**: one line per source, such as "Automations: 12 h = $1,065", with **Automations**, **Chat (estimated)**, **Other AI usage** and **Other sources**. The lines add up to the total, which turns the minutes into hours, and the value minus the model cost into the net value. Then come the records reviewed, and the rejected runs, which count no time saved, only their cost.
- **Assumptions**: the manual and review minutes of each unit and the rate of each role, each marked as an assumption, a published estimate or your organization's own figure. "No baseline for" names the units without minutes: their cost counts, but no time saved.

With nothing to show, the tab says why:

- **On 7D, 30D or 90D**: "Nothing was counted in this period." **Widen the window** moves to the next longer window.
- **On All**: "No agent is measured yet." Pick a unit of work on an agent or a fleet: **Open agents** takes you to the agents.

For example, the Velvet Harbor watcher counts one **Threat report triaged for relevance** per run. The catalog puts it at 20 minutes of manual work and 3 of review, at the analyst's rate of $88.73 an hour. Each weekly brief saves 17 minutes, worth about $25 before its model cost.

## Find a trace in Traces

Open :menu[Administration > Observability], tab **Traces**. The newest traces come first, 50 a page.

::screenshot{id=xtm-one-observability-traces alt="The Traces list: the search and the Filters pill in the toolbar with the total at its end, and the traces of Night shift triage, Crisis briefer, Velvet Harbor watcher and the CTEM agents, each with its timestamp, name, agent, user, model, duration and tokens."}

- **Filters**: in the table's toolbar, the **Search trace name...** box, which also searches the model and the agent's name, then the **Filters** pill, which opens **Status** (**OK** or **Error**), **Time range** (**From** and **To**), a switch per provider type under **Sources** (`openai`, `anthropic`, `azure_openai`, `ollama`...), **Groups**, **Agents**, **Models** and **Failure cause**. The pill shows how many filters are in use, and **Clear all filters** resets them and keeps the sort. The total at the end of the toolbar then reads "n of N": the traces that match out of every trace you may read.
- **Columns**: **Timestamp**, **Name**, **Agent**, **User**, **Model** (**Platform default** when the agent uses the platform's default model), **Duration**, **Tokens (in/out)**, **Cost**, **Status** and **Score**, a check when someone rated the answer. Every column but **Agent**, **User** and **Score** sorts (**Cost** too, unless the deployment hides costs). **User**, **Tokens (in/out)** and **Score** step aside in a narrow window; **Columns** hides or brings back **User**. The list shows 10, 25, 50 or 100 traces a page.
- **A failed trace** names its cause in a tooltip on its status.
- **Times**: the **Timestamp** of a trace, the **Last Activity** of a conversation in **Sessions**, the **Last Seen** of **Top errors** and the times of a trace's page are in the time zone of your [profile](/xtm-one/use/profile/#your-account), or your browser's when your profile sets none. A time shifted from UTC shows in the accent color with a dotted underline; hover it for "UTC time:" and the stored time, then the zone it was converted to. Compare traces with a log or a ticket in UTC from that tooltip.
- **View Traces**, on an assignment or one of its runs, opens this list scoped to it: the scope shows as a chip after **Scoped to:**, which you remove to see every trace again.

Click a row to open the trace in a side panel, and **Open full page** for its own page.

### Failure causes

The **Failure cause** filter groups the causes by who the failure points at. The option reads "Provider · Provider rate limited".

| Group | Examples | Who acts |
| --- | --- | --- |
| **Configuration** | Agent missing or disabled, AI disabled, Integration resource missing, Pipeline tool refused or failed, Platform quota exceeded | You: the platform's setup stopped the run before or around the model call |
| **Request** | Context overflow, Request too large, Model declined to answer, Answer cut at the output limit | The agent's builder: shorten what the agent sends, or pick a model with a larger context. Answer cut at the output limit means the model answered, but what was asked is longer than it writes in one answer: the answer stopped at its output limit, and so did the retry with more room when the model had any left. Ask for a shorter answer, or pick a model that writes longer ones |
| **Provider** | Provider rate limited, Provider overloaded, Provider refused key or credits, Provider timed out, All providers failed | You or the provider: check the API key, the credits or budget of the provider account, the provider's limits, or add a fallback provider. Provider refused key or credits also marks a provider account out of credits: the same request succeeds once the account is topped up |
| **Run control** | Run budget exhausted, Cancelled | The run stopped as asked: raise the [run budget](/xtm-one/use/run-budgets/) if the work is legitimate |
| **Orchestration** | Never claimed by a worker, Attempts exhausted, Deadline exceeded, Never started in time | The platform engineer: the workers did not take or finish the work. Never started in time marks an assignment run or a background task that waited in the queue for a free worker longer than `ORCHESTRATION_MAX_QUEUE_WAIT_SECONDS`, 3600 seconds by default: nothing ran and nothing was charged. See [Monitor and troubleshoot XTM One](/deploy/operate/xtm-one/) |
| **Unattributed** | Unattributed, No cause recorded | Read the trace's error message |

## Follow one trace step by step

A trace's page, `/observability/traces/` followed by its identifier, shows the trace whole. The four tabs live under `/observability` too: `/observability`, `/observability/outcomes`, `/observability/traces` and `/observability/sessions`. A link saved under the former addresses (`/analytics`, `/traces`, `/trace-sessions`) opens **Page not found**: open the trace again from **Traces**.

::screenshot{id=xtm-one-observability-trace-detail alt="The trace of Night shift triage testing a Sigma rule: the header with its latency, agent, provider, cost and tokens, the tree of its iterations and tool calls on the left, and the code interpreter call selected on the right with its arguments and output."}

- **The header**: the trace's name, **Trace ID** and status, then badges: **Latency**, the **Session** (a link to the conversation) or the **Run** it belongs to, the **Agent**, the **Provider** and the **Provider config** that answered (marked `failover` when a fallback provider took over, `downgraded` when the run's budget moved it to another model), the cost, the tokens ("1.2K prompt to 350 completion", the exact count on hover), the model, the platform actions it counted against the [quotas](/xtm-one/administer/settings/#usage-and-quotas), and the **Started** and **Ended** badges with the trace's times, in the time zone of your profile (the UTC time on hover).
- **Session focus**, under the header, lists the other traces of the same conversation: click one to move to it. The **Conversation KPIs** then add up the whole conversation: traces and errors, tokens, cost, wall time and latency.
- **The left pane** draws the trace's steps as a **Tree** (each iteration of the agent, the model calls, the tool calls inside), a **Timeline**, a **Search** through the names, inputs, outputs and arguments, or a **Graph**. A failed iteration is marked.
- **The right pane** inspects the step you select: its type and level, latency, model, cost and tokens, then **Tool Arguments**, **Input**, **Output** and **Reasoning**, and the files it used or produced. A large payload shows a preview with **Load full payload**. A model call of the agent's loop stores only what changed since the previous call of the trace, and the system prompt and tools once per trace. Its **Input** reads "Showing what changed since the previous model call", with the number of earlier messages not shown. **Show full prompt** rebuilds the prompt the model received. When the earlier messages are no longer stored, the pane says so and shows the part it could rebuild. On a failed trace, **Agent View** names the **Failing iteration** and the **Trace Error**: the cause first, then the provider's message.

## Read a whole conversation in Sessions

Open :menu[Administration > Observability], tab **Sessions**, to start from a conversation rather than a trace. Each row is a conversation, named by its title in the **Conversation** column ("Untitled conversation" without one), with its **User**, **Last Activity**, **Traces**, **Agents**, **Models**, **Tokens**, **Cost** and **Errors**. It filters like **Traces**: the **Search conversation, model, agent...** box, which searches the conversation's identifier (not its title), the model and the agent, then the **Filters** pill with **Status**, **Time range**, **Sources**, **Groups**, **Agents** and **Models**, and **Clear all filters**. Click a row to open the conversation's latest trace with **Session focus** on, and **Back to Sessions** to return.

::screenshot{id=xtm-one-observability-sessions alt="The Sessions tab of Observability: one row per conversation, with its user, last activity, traces, agents, models, tokens, cost and errors."}

Use it when a person reports "the agent went wrong somewhere in our conversation": the **Errors** column finds the conversation, and **Session focus** walks through its turns.

:::example[Find why the SOC's AI bill went up in April]
On Monday 13 April 2026, Hélène Marchetti, CISO of Grand Meridian Hotels, sees **Total Cost** at $412 on **30D**, up 38 % **vs previous 30 days**, while **Traces** only rose 6 %. Heavier runs, not more of them.

1. In **Top agents**, she switches the metric to **Cost / trace**: **Crisis briefer** comes first at $1.90 a trace, ahead of **Night shift triage** at $0.31.
2. She picks **Crisis briefer** in **All agents**: every card now reads that agent alone. **Usage over time**, on **Cost**, shows the jump on 2 April in the new model's series. That day, Sophie Laurent moved the agent from the platform default to a larger model for the crisis cell's decks.
3. **Top errors** lists 14 failures of **Night shift triage**, all "Provider rate limited", last seen at 02:04. She opens the **Traces** tab and sets, in **Filters**:

   | Filter | Value |
   | --- | --- |
   | **Agents** | Night shift triage |
   | **Status** | **Error** |
   | **Failure cause** | Provider · Provider rate limited |
   | **From** | 6 April 2026 |

4. She opens the trace of 02:04: **Agent View** names the failing iteration, after a burst of five parallel calls during Paul Garnier's alert on FD-PAR-03.

She asks Sophie to keep the larger model for the decks only, sets a [run budget](/xtm-one/use/run-budgets/) on **Crisis briefer**, and adds a fallback provider for the night. The next week, **Cost / trace** of **Crisis briefer** is back under $0.80, and **Top errors** shows no rate limit.
:::

:::xtm-one[Ask instead of reading :ee[]]
An agent with the **Platform Insights** tool answers the same questions in the chat, from the same figures: "graph the cost of the SOC's agents over the last 90 days". A group manager gets their team's figures, as on this page. Every person who is not an administrator also gets the whole usage of the agents they own, whoever used them, for the days they owned them. See [Get answers about the platform's own activity](/xtm-one/use/platform-insights/).
:::

## What's next

- [Set up the platform in Settings](/xtm-one/administer/settings/#usage-and-quotas), to choose what traces keep and for how long.
- [Count what an agent produces](/xtm-one/build/agents/#count-what-an-agent-produces), so that its work shows in **Outcomes**.
- [Set what one agent run may spend](/xtm-one/use/run-budgets/), to bound the runs this page shows as costly.
- [Review who changed what on the platform](/xtm-one/administer/audit-logs/), to find who changed the agent behind a rise.
- [Monitor and troubleshoot XTM One](/deploy/operate/xtm-one/), for the health of the platform itself.
