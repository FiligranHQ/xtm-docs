---
title: Review what agents did
description: Follow the runs of XTM One agents in Operations, answer a run that waits for you, read and rate a result, and follow delegated work, partners' tasks and the work items agents queue in Tasks.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, soc-manager, auditor]
owner: docs-xtm-one
last_reviewed: 2026-12-30
migrated_from:
  - xtm-one:/usage/work-history/
---

**Operations** is the record of what AI agents did on their own: every run an assignment started on a schedule, a webhook or an event, every task an agent handed to the background, and the state agents share. **Tasks** holds the work items agents queue for each other and for you. Open them to check whether a task still runs, read a result before acting on it, answer an agent that waits for your decision, or understand why a run failed. Both read work already done, so they keep working when AI is switched off.

::diagram{id=xtm-one-work-history-operations}

## Before you start

Both pages open in every edition. The agents whose work they record run only with a license :ee[]: see [What each edition of XTM One brings](/xtm-one/administer/editions/).

You see your own runs and the runs of company-managed agents, unless an administrator hid an agent's activity from non-admins. The runs of an agent someone shared with you stay private to their owner, so **Shared** stays empty on **Executions**. An administrator also sees the work items and shared state of every fleet, whoever owns the fleet. Deleting runs and the administrator's clean-up depend on your rights.

## Find a run

:::steps
1. Open :menu[Work > Operations]. The page opens on the **Executions** tab.
2. Choose whose runs you see: **Mine**, **Company**, **Shared** or **All**. Each segment shows how many runs it holds, and the tab opens on the first one that holds a run. When **Mine** is empty while others are not, **Show all** moves to every run you can see.
3. Narrow the list. **Running**, first on the toolbar, keeps the runs under way in one click. **Status** next to it takes one or more of **Running**, **Awaiting input**, **Completed**, **Failed** and **Cancelled**, each with how many runs it holds under your other filters; **Clear** empties it. Type in **Search runs...**, or open **Filters** for the run type (**All** or **Assignments**), the view, the fleet and the agent. The badge on **Filters** counts the filters in use, and **Clear all filters**, which shows as soon as a status, a search or a filter narrows the list, resets them all at once.
4. Read the runs. In **Grid view**, where the tab opens, each row gives the run's title, usually its assignment, its status, one line with its result, its question or its error, its agent, and when it last changed. Hover the title for the whole record: the assignment, the agent that delegated the run, the tokens it used, and when it was created, started and ended. **List view** shows a table of **Run**, **Status**, **Agent**, **Started** and **Duration**, newest first: click a column header to sort, and choose the columns shown under **Columns**. In grid view, **Sort by** sorts the rows.

::screenshot{id=xtm-one-work-history-executions alt="The Executions tab: the Running chip and the Status filter, the Search runs field, the Mine, Company, Shared and All segments with their counts, and the Filters button. Below, the row of Weekly Velvet Harbor brief, Completed, with the start of its summary and its agent, Velvet Harbor watcher."}
:::

**Rows per page** shows 10, 25, 50 or 100 runs at a time, 25 by default, and keeps your choice. Click a run to open it; `Ctrl` + click (`Cmd` + click on a Mac), `Shift` + click or a middle click opens it in a new tab and keeps the list. The view under **Filters** offers **All**, **Notifications** and **Digests**: **Notifications** and **Digests** keep the runs that sent updates or digests apart from the other tasks, and hide **Status** while chosen. A run cut by the [emergency stop](/xtm-one/administer/emergency-stop/) says **Stopped by an emergency stop**.

The fleet filter shows when you can open a fleet. With a fleet chosen, the list holds the assignment runs of the fleet's own members, and **ROI review** set to **Unreviewed** keeps the runs whose outcome nobody reviewed yet. The fleet you choose stays selected when you move to another tab of **Operations**; the agent, which only **Executions** filters by, does not. Fleets are described in [Run agents as a team with fleets](/xtm-one/build/fleets/).

The other tabs of **Operations** hold what agents coordinate through:

| Tab | What it lists |
| --- | --- |
| **Background Tasks** | The work agents delegated to the background, from chats and runs |
| **Shared State** | The values agents keep across runs |
| **Worksets** | The corpora agents build to reason over more material than fits in one answer |

Work items and workspaces are in :menu[Work > Tasks], beside **Value**: see [Read a work item](#read-a-work-item) and [Share a workspace with your team](/xtm-one/use/workspaces/).

Each tab has its own address: `/operations/executions` (`/operations` alone opens it too), `/operations/background-tasks`, `/operations/shared-state` and `/operations/worksets`. A link saved under a former address, such as `/background-tasks`, `/operations/state` or `/operations/work-items`, opens **Page not found**: open the tab from the menu.

**Background Tasks** has the same toolbar as **Executions**: **Running**, then **Status** with **Pending**, **Running**, **Completed**, **Incomplete**, **Failed** and **Cancelled**, then **Search tasks...**. **Filters** holds the fleet and the execution: **No live execution** keeps the tasks still marked in flight that no execution runs. **List view** shows **Task**, **Status**, **Delegated by**, **Delegated to**, **Created** and **Updated**. Click a task to open the run it belongs to, or open that run in a new tab as from **Executions**; a task delegated from a chat has no page. On its row, **Kill task** stops a pending or running task and **Delete** removes it; once your own chat task is finished, rate it with a thumbs up or down. Select tasks to delete several at once.

**Shared State** opens on its **Active** entries. **Status** on the toolbar switches to **Stale**, **Resolved** or **All**, each with its count. Search with **Search key or label...**, and filter under **Filters** by **Owner**, the agents that wrote the entries, and by fleet. **List view** shows **Key**, **Label**, **Status**, **Owner**, **Size** in characters and **Updated**, newest first. Click an entry to unfold its value and its **Notes**. Hover its title in the grid view for its **Contents**, its **Size** with the length of its longest list, its latest note and its dates. On its row, **Resolve** closes an active entry and **Delete** removes it; only administrators manage the company-managed ones. **Export CSV** downloads the rows as filtered and sorted. Like **Executions**, the tab filters by **Mine**, **Company**, **Shared** or **All**.

An administrator also finds under **Shared** and **All** the entries of every fleet, whoever owns it. These are the entries the fleet's own members keep outside a workspace, and those of the fleet's workspace while it is not archived. An administrator resolves and deletes them too: each change to another person's entry is recorded in the [audit logs](/xtm-one/administer/audit-logs/).

::screenshot{id=xtm-one-work-history-shared-state alt="The Shared State tab on its Active entries: Velvet Harbor watch list, owned by the Velvet Harbor watcher, unfolded on its value, the reports already briefed and the indicator to block, with its note of 12 April under Notes."}

An entry is **Stale** when its value has not changed for 14 days, notes aside, or its end date has passed; a banner counts the active ones, and **Show stale** lists them. An archive, an entry that holds archived items or that another entry's retention fills, goes stale only past its end date: it waits for the next items. **Oversized** marks an entry over 32,768 characters: the agent that writes it is warned at each write. A write is refused when it takes the value over 65,536 characters, unless it makes the value smaller, or when it leaves a list in it over 500 items and longer than it was. The warning, and the refusal over 65,536 characters, name what takes the room: the largest lists, with how many of their newest items would fit, and the objects that fill the value, to archive once finished. When nothing named is enough, they tell the agent to shorten the longest texts or split the entry over several keys. Ask its owner agent to bound its longest list, archive its finished objects or old items, or split the entry; archived items are kept 14 days.

An archive entry has the same limits. When an agent moves items into an archive that would only fit by pushing out items it already holds, nothing is written, the source entry included. The agent archives to a new entry instead, or accepts the loss: the archive's **Notes** then name each item pushed out, with its source key, the date it was archived and its size. An archive that an entry's retention fills still drops its oldest items without asking.

A company-managed entry outside a workspace exists once per owner agent and key, whatever person its runs act for. The upgrade that brought this rule merged the entries that already shared a key. The one updated last, an active one first, keeps the key: it takes the top-level fields it lacked from the others, and their notes. Each other entry stays readable, **Resolved**, under its key followed by `#dup-` and the first 8 characters of its ID, until **Resolved shared state (days)** has passed. See [Breaking changes](/deploy/upgrade/breaking-changes/#xtm-one-1-261129-0).

A personal entry that an agent of a fleet creates without naming a workspace goes to the workspace of the agent's home fleet, when the person the run acts for **Can configure** that workspace: every run of that agent then reads and writes the same entry, whatever person it acts for. Without that right, the entry stays personal. An entry created before stays where it is.

Every hour, XTM One tidies shared state without calling a model. It resolves the active entries whose work item is done, cancelled or deleted, and those past their end date. It shortens an entry over 65,536 characters or 500 list items by dropping its oldest list items. Each of these leaves a note on the entry.

For each active fleet whose orchestrator is enabled and whose entries are oversized or stale, the same hourly pass files one low-priority work item for that orchestrator, titled "Shared-state hygiene" with the counts. It counts only the entries the orchestrator can read, and an archive as oversized only over 65,536 characters. The item names up to 20 keys of each kind, the stale entries left unchanged longest first and the oversized ones largest first, so that the orchestrator acts on those entries. Nothing is filed when no inbox of the orchestrator, and no assignment or flow triggered by work items, would take the item.

No other hygiene item is filed while that one stays open: each hour brings its title, counts and keys up to date, and keeps what people and agents wrote on it. It closes as **Done** once nothing is left. It is cancelled when the fleet is archived or deleted, has no enabled orchestrator or changed orchestrator, or when nothing takes the item any more. The fleet's health findings count the same entries: see [Act on the fleet's suggestions](/xtm-one/build/fleets/#act-on-the-fleet-s-suggestions). An item that an agent holds, that asks a person or that carries a person's answer is left as it is.

**Worksets** is a table you read as a list or as cards (**List view**, **Grid view**). Search it with **Search worksets...**, filter it under **Filters** by **Status** (**Active**, **Resolved**), by **Scope** (**This run**, **This flow**, **Global**) and by fleet, and sort it by name, items, size or last update. In the list view, **Columns** picks the columns shown. Drag the right edge of a column's header to widen or narrow the column; a double click on that edge puts it back to its default width, and **Reset column widths**, in **Columns**, puts back every column. **Export CSV** downloads the rows as filtered and sorted. Click a workset to unfold its coverage and its items. An active workset says how its collection stands: **Still collecting** while more items may come, **Rolling** for the corpus XTM One keeps open for an agent's chat or assignment, and **Sealed** once closed.

Like **Executions**, the tab splits the worksets between **Mine**, **Company**, **Shared** and **All**: you read your own worksets and the company-managed ones. An unfolded workset shows what its agents read about it: a sentence on its coverage, **Complete** or **Not complete**, how many items failed, and how many were evicted to stay within its size budget, whose summaries remain but are no longer searchable. **Summary budget spent** says it used all its automatic summarizing calls: what is left unsummarized needs an agent or a larger budget. Up to 50 of its items follow, each with its summary, never the source text.

On a row, **Resolve** closes an active workset once you confirm **Resolve this workset?**: it stays readable until **Resolved worksets (days)** has passed, then XTM One deletes it (see [Clean up](#clean-up)). **Delete** removes its items, summaries and stored documents for good, after **Delete this workset?**; the documents it only referenced from other knowledge bases stay. Only administrators resolve or delete a company-managed workset, and **Delete** is greyed out while AI is switched off.

## Answer a run that waits for you

Some runs pause to ask a person: an approval before an action, a clarification. Such a run shows under **Awaiting input**, its row saying **Approval needed** or the question. Click **Answer** on the row: the card **Waiting for your decision** unfolds under it. The run's page shows the same card. This is where the approvals and questions of autonomous work reach you in XTM One; the ones asked in Slack and Teams are in [Approve agent actions from Slack and Teams](/xtm-one/administer/chat-approvals/).

When the run waits to call a tool, the card asks "Approve this action?", or "Approve these 3 actions?", with the tools' names under it. **Technical details** unfolds each tool and its arguments. Your answer decides every call the run waits on:

- **Approve** runs the call once: the tool asks again next time.
- **Approve always** runs it now and stops asking you for this tool, scheduled runs included, until you revoke it in your profile.
- **Reject** does not run it. The agent is told, with your reason if you give one, and can adapt.

**Approve always** opens a warning and **Reject** a field, "Why not? (optional: the agent sees this and can adapt)". Click **Confirm: Approve always** or **Confirm: Reject** to send, or **Back**. A call that needs your own consent offers no **Approve always**, and its **Approve** asks you to confirm: the action cannot be undone.

When the run asks a question, the card shows it. Write under **Your answer** and click **Send answer**, or **Discard** the question when it is no longer needed. A question that asks you to reply `APPROVE` with a code offers a button **Approve** with the code, or **Approve all (2)** for two codes. It asks you to confirm, since the action cannot be undone, and XTM One checks your reply against the code before anything runs. Your own words then fold behind **Answer differently**, under **Or answer in your own words**.

When you cannot answer, the card reads **Waiting for a decision** and says who can: "Waiting for approval from someone with access to this run.", or "Only admins can respond to company-managed agent requests."

Someone who cannot answer a run can ask the people who can, from the card of its link in Microsoft Teams: its owner, or the administrators when the run is company-managed or its owner is deactivated. They get a notification, and the run's page lists the requests under **Requests to act on this run**. Answering or discarding the run closes them; **Dismiss** closes one request and leaves the run waiting.

## Read a result

Click a run to open its page: its title, its state, its agent, the trigger that started it, when it was created, started and completed, and links to its agent, its assignment or its parent run. On a run that a call to a webhook URL started, an administrator also finds **Webhook call that started this run**: it opens that call in the audit logs, as described in [Trace the calls received on webhook URLs](/xtm-one/administer/audit-logs/#trace-the-calls-received-on-webhook-urls). The run's address is `/operations/executions/` followed by the run's id: a link to a run that was deleted, or that you cannot open, shows **Page not found**. A finished run shows, depending on what it did, its final summary, the actions of its tools, its steps, what it sent to another system, and the runs it started by delegating. Under **Generated Files**, the files it delivered show as cards; its working files, such as scratch files, stay folded under one line. Its times read in the time zone of your profile: see [Your account](/xtm-one/use/profile/#your-account).

::screenshot{id=xtm-one-work-history-run-page alt="The page of a run of Weekly Velvet Harbor brief, Completed, by the Velvet Harbor watcher, with View Assignment in its header, its overview, and its Result card: the brief of the week of 6 April 2026, with the thumbs to rate it beside Show Full Prompt."}

A file whose content was deleted keeps its place, greyed out, with its name, its size and why it went: "Deleted on Mar 12, 2026 by the retention policy", "Deleted on Mar 12, 2026 by an administrator", or "Deleted on Mar 12, 2026 with what it belonged to". It no longer opens nor downloads. An administrator sets how long agents' files are kept, under **Storage & retention** in [Settings](/xtm-one/administer/settings/); [Find the files agents created and received](/xtm-one/use/files/) lists them.

A run of a company-managed agent works as the user it runs as, who may read more than you. Its whole transcript shows only to administrators and to that user. Anyone else reads the names of the tools it called, without their arguments, the text the model wrote beside them or what they returned, and its final answer; **Show Full Prompt** reads "No rendered prompt available for this run." Its **Generated Files** show only to administrators.

The page says how the run ended:

- **Incomplete**, as the run's state, in the list and on its page: the run completed, but a limit stopped it before its agent finished. It used all its **Max iterations**, reached its timeout or its budget, the model did not answer in time or kept repeating itself, or tasks it delegated were still running. A notice in the **Result** card says which. Under **Status**, the run counts among **Completed**. A run that stored its whole result before the limit reads **Completed**, with no notice, and so does a run that completed the work item it was started for. A run stopped this way before version 1.261230.0 reads **Incomplete** even when it had stored its result.
- **Partial result**, next to the run's state: the run completed, but its JSON answer did not match the agent's output schema, even after one correction, or could only be read by dropping part of it. The **Result** card reads "This run stopped before the agent finished: the result is partial."
- **Not assessable**, in place of **Partial result**: the agent finished, but none of the integrations it relies on could be read, so its result says nothing. The **Result** card says so.
- **Interrupted**: the platform restarted or stopped the process running it. **Details** shows the platform's message.
- **Cancelled**: the run was cancelled, with the reason, such as who cancelled it.
- **Skipped**: the run never started, and nothing was charged. A **Skipped** card says why in plain words, such as "Skipped: the case "Upgrade Example Networks Example Edge Gateway to a fixed version" was closed before the run started (status: resolved). No model call." When XTM One recorded a reason code too, such as `case_not_open`, a **Reason code** line under it gives the code to quote to support. In the list, the line under the run's title reads the same reason; when a code was recorded, hovering the title shows the reason as **Reason** and the code as **Reason code**. For a scheduled run, "Scheduled fire skipped" means the assignment's previous run was still under way at that time, and names that run. "Scheduled fire missed" means the scheduler fell behind and never reached that time, with the cause when known. "Scheduled fire lost" means the run could not be created, and "Scheduled fire superseded" that it waited for a free worker until the next time replaced it. When several times are skipped at once, each gets its own run, up to three; past three, one run counts them all. An event an integration pushed while a started run held every slot of the assignment, such as a Slack event or a provider's webhook, reads "Skipped: the assignment was busy with a run already started and its event queue is off; the delivery is listed with the lost runs of Platform Health, where it can be re-run." See [Re-run a lost assignment run](/xtm-one/administer/platform-health/#re-run-a-lost-assignment-run). An event assignment a built-in agent ships with never skips such an event: it queues it and runs it once a slot frees. See [Give it recurring work with an assignment](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment).
- **Error**: the run failed, with its cause. **Never started in time** means the run waited for a free worker longer than allowed, one hour unless its assignment sets otherwise. When nothing queued such a run again, Platform Health lists it for a day under **Runs lost before start**, where an administrator can re-run it once. A run's timeout counts from when it starts, not from when it was queued. A run that had already worked, then reached its timeout after restarts of the platform's workers, fails with "Assignment run lost its deadline to restarts": the message counts the resumes and the tool calls completed before them, and warns that partial work may be staged. XTM One queues it once more as a new run with a full timeout, once per trigger, unless its owner is deactivated or may no longer open it. A run started by a work item is not queued again this way. A run the orchestration engine gave up on, past its deadline or after losing its worker with no attempt left, still shows the tool calls it made. Its transcript ends with "Run stopped at its deadline: the calls above are what it did before it was stopped." or "Run stopped by the orchestration engine: the calls above are what it did before it was stopped."

A run that met obstacles, such as tool errors or retries, has a card titled **Frictions** with their count, such as **Frictions (2)**: what it struggled with, how many times, and what carries each fix, or **Undisposed** while nothing does. **Evidence** unfolds what was recorded.

Once a run has completed or failed, the **Result** card asks **Was this result useful?** with a thumbs up and a thumbs down. A thumbs down lets you say what went wrong; when administrators have defined feedback criteria, you can also score each one. Rating again replaces your rating. The people who manage the agent read every rating in its **Feedback** tab.

When the run counts a unit of work for its agent, its assignment or its fleet, the **ROI outcome** row under the result records what a person made of it: **Accepted**, **Modified** or **Rejected**, with an optional note in **Note (optional)**. **Modified** asks for the **Review time**, the minutes spent checking or fixing the result, then **Save review**. Click the chosen outcome again to clear it. Until someone reviews it, "Unreviewed: counted as delivered in ROI until someone reviews it." The row shows to administrators, to the run's owner unless the run is company-managed, and to those who read the fleet's ROI. The figures it feeds are in [Follow what agents do and what they cost](/xtm-one/administer/observability/).

## Follow delegated work :ee[]

One run can start others when its agent hands work to another agent. In the list, such a run counts its delegation steps on its row, and a delegated run reads **Delegation** when it has no assignment. The run's page links its child runs and its parent: follow them to see where the work started, which agent took it over, and which parts succeeded or failed. How agents hand work to each other is drawn in [Follow how agents hand work to each other](/xtm-one/use/agentic-flow/).

## Follow a task a partner's agent sent :ee[]

An agent outside the platform, at a partner or on another XTM One, can send a task to one of your agents through an agent-to-agent (A2A) integration: see [Let a partner's agents work with yours over A2A](/xtm-one/build/integrations/#let-a-partner-s-agents-work-with-yours-over-a2a). Each task runs as a run of your agent. Its page shows where the task came from in its overview: **Source** reads **A2A**, with the **Client ID** the partner presented and the **A2A Provider**, the kind of integration the task came through, such as **OAuth A2A**.

Your agent can ask the partner's agent a question before it goes on. Its run then ends, and the task waits for the answer:

- The run reads **Waiting on caller**, in the list and on its page, rather than **Completed**. Under **Status**, it counts among **Completed**.
- Its page shows the card **Waiting on its caller**, with the question under **The agent asked**. The **Result** card says "No result yet: the task is waiting for its caller to answer the question above."
- Nobody answers it from XTM One: the agent that sent the task answers, and the page updates on its own when it does.

The answer continues the task in a new run of the same agent. The run that asked then shows **Asked its caller** with the badge **Answered**, and **View the run that continued it**. The new run shows the card **Continues the task after its caller answered**, with **The agent asked** and **The caller answered**, and **View the run that asked**. When the partner cancels the task before answering, or the task outlives its maximum lifetime, four hours by default, the run that asked shows **Cancelled before an answer**. A linked run you cannot open is not linked.

## Read a work item

Open :menu[Work > Tasks]: it opens on **Work Items**. **About work items**, the "i" on its toolbar, says what a work item is. Like **Executions**, the tab filters by **Mine**, **Company**, **Shared** or **All**, and searches with **Search title or key...**.

An administrator also finds under **Shared** and **All** the items of every fleet, whoever owns it. These are the items the fleet's own members own, created or took outside a workspace, and those of the fleet's workspace while it is not archived. An item of no fleet stays out of the lists, but an administrator opens and changes any agent's item from its address. Each change to another person's item, an answer included, is recorded in the [audit logs](/xtm-one/administer/audit-logs/). An agent working for an administrator in the web chat, an assignment run or a scheduled one-off action reads these items too, unless **Strict admin access for agent tools** is on.

**Status**, on the toolbar, opens on the open work: **Open**, **Claimed**, **In progress** and **Blocked**. Pick any of these and **Done** or **Cancelled**, each with its count; **Open work** goes back to the open ones and **All** shows every status. Hover **Blocked** for how many items wait on other items and how many need an action.

Next to it, **Waiting for me** and **Stale** each give their count and keep those items in one click; a second click lets them go. **Waiting for me** also clears the status, the search, the owner and the fleet, and moves to **All**: the rows shown are the ones it counts. When nothing waits for you, the tab says "Nothing is waiting for you", with **Clear all filters**. **Filters** holds:

- the view: **All items**, **Waiting for me**, **Stale** or **Scheduled**;
- the fleet, and the owner agent (**Any owner agent**).

**List view** shows **Title**, **Status**, **Priority**, **Owner**, **Due**, **Created** and **Updated**, newest first. With only **Done** or **Cancelled** chosen, the items sort by when they ended, until you sort a column. **Export CSV** downloads the rows as filtered and sorted. An item that waits for you carries **Waiting for you**, in every view.

**Graph view** draws the filtered items and what they wait for: other items, pull requests, issues, deployments, workflow runs, tags, tasks sent to a partner's agent, and people. An arrow goes from what an item waits for to the item it unblocks. **Group by** gathers the items by **Program**, **Owner agent**, **Fleet**, **Key prefix**, **Status** or **Priority**, or **None**. Finished items stay out until you click **Show done and cancelled**.

Click a node to follow its chain: **Highlight** dims the rest, **Show only** hides it, and **Clear focus** goes back. A red border marks an item only a person can release, and a dashed border one outside your filters. The line under the graph counts the items, the links and the items waiting for a person. The graph draws up to 500 items. "No dependency to draw" means none of the filtered items waits for anything. Click the open button of an item node to open the item.

**Waiting for me** gathers the decisions agents ask of you, and your own items that no agent owns and are past due. Such an item is a **Past due** row, its title under **Decision** and its due date under **Answer by**. It has nothing to answer: click it to open the item's page. **Stale** lists the items that need a look, each badge saying why: **Past due**, **Never released** (it waits for a deployment the platform does not watch), **Reference quiet** (its pull request, issue or deployment has seen no activity for days) or **Quiet for a day** (taken or blocked, then quiet for over a day). **Scheduled** lists the actions people scheduled for later.

Each row gives the item's title, its status, its priority, its owner agent (the one expected to act on it, or "nobody"), and what it waits for, else its summary. Hover the title for the rest: the agent that created it, the chat or run it came from, the person it acts for, the agents its completion reaches (**Impacts**), the run or agent that holds it (**Held by**), its key and its dates. An agent, chat or run you cannot open is shown without its name. A badge says what will act on it:

| Badge | Meaning |
| --- | --- |
| **Picked up automatically** | An assignment or flow triggered by work items takes it within about a minute. **Picked up once due** is the same, for an item with a due date to come |
| **No automatic pickup** | Nothing takes the owner agent's items: the item waits until someone asks that agent to process its work items, or completes it by hand |
| **Not picked up: filtered out** | The owner agent has an inbox, but its minimum priority or prefix leaves this item out |
| **Unassigned: nothing picks it up** | No owner agent is set |
| **Blocked on other items** | It waits for the items listed under **Waits for**, and goes back to the queue by itself once none of them is unfinished: every one done, or one cancelled |
| **Waiting for a change** | It waits for a pull request to be merged or closed, an issue to be closed, a deployment to reach production, or another instance whose address it names, a workflow's next run to succeed or, when the agent asks so, to end whatever its result, a tag cut from a change, or a task sent to a partner's agent to end. It goes back to its owner agent by itself |
| **Waiting for a decision** | It waits for a person's answer, and goes back to its owner agent once the decision card is answered |
| **Waiting for AI** | Its answer is recorded while AI is switched off: once AI is available, its owner agent goes on with it, with nothing for you to do |
| **Waiting for CI** | The CI of its pull request is running: when it completes, the platform hands the item to its owner agent at once |
| **Being worked on**, **Blocked: not picked up** | An agent holds the item, or it was blocked, for example after repeated failed attempts. Nothing picks up a blocked item until someone puts it back in the queue |

A blocked item reads **Waiting** while items, changes or a person's decision it waits for are pending: it reopens by itself. It reads **Blocked** when someone has to act: a restart cut the run that held it, or someone blocked it by hand. XTM One refuses to block an item on a cancelled one. Hover the chip for the items, or the reason. A blocked item that does not say what it waits for carries **No reason**; a red count on the toolbar says how many, and lists them when you click it.

What an item waits for outside XTM One shows on its row as one reference each, with the icon of its kind. A pull request or an issue reads `owner/name#12`, the deployment of a commit `owner/name@1a2b3c4`, a workflow `owner/name: release.yml`, and a tag the pattern a new tag must match, such as `owner/name: *.*.*`. A task sent to a partner's agent has no repository: it reads the first 8 characters of its ID. In **Graph view**, each reference node names its kind, such as **Tag** or **Partner task**, and its state; a kind this version does not know reads **External reference**. On the item's page, **Who acts on it** adds one sentence per kind of reference the item still waits for, such as "A tag releases it once a matching tag carries the change.", "A workflow releases it once its next run ends." or "A partner task releases it once it ends." A row that fails to display keeps its title and reads "This work item could not be shown.": the other rows and the page stay usable.

An item whose pull request waits in its repository's merge queue on GitHub stays parked until the queue merges it: no run starts only to find the merge still pending. When the queue drops the pull request without merging it, a note at the top of the item's **Details** says so and why. The item goes back to the queue for its owner agent to fix the pull request, or stays blocked while other items it waits for are unfinished.

An item that follows a pull request goes back to its owner agent once for each CI result that says something new. On a commit already green, a passing check that the base branch does not require does not hand it back again. A green after a red always does. Once the pull request moves to a new commit, the CI results of the commits left behind no longer count. When the order of two commits is unclear, the platform reads the pull request's current commit before it hands the item back.

Click a row, or **View details** in its menu, to open the item on its own page; `Ctrl` + click (`Cmd` + click on a Mac), `Shift` + click or a middle click opens it in a new tab. Its title, its badges and the actions you may take head the page, and **Back to Work Items** returns to the list with the filters you had. Below come its **Details**, its **Result**, its payload and its timeline, who created it and where, and its dates. Its address is `/tasks/work-items/` followed by the item's ID: an item that was deleted, or that you cannot see, reads "This work item is no longer available." Once you mark the item done, cancel it, answer it, ask its agent, put it back in the queue or delete it, the page goes back to the list. On the **Operations** tab of a fleet or a workspace, the item opens over the list instead, with the same content. **Files** lists the files its creator attached to it and those an agent added while working on it or completing it, each with its type, its size and **Download**; a line counts the files no longer stored. **Who acts on it** says what acts on it next, the agents its completion reaches, what holds it, its pull requests and what it waits for. When the item counts a unit of work, its **Result** carries the same **ROI outcome** row as a run.

An item that waits for a person's decision is **Blocked** from the moment an agent asks, so its owner agent does not take it before someone answers; under what it waits for, its row reads **a person's decision**. When an agent waits for your decision, the item opens on **Waiting for your decision**: the question, one button per option with what it does, the option the agent suggests marked **Recommended**, and the deadline, if any. When the item is due earlier, its due date is the deadline. A decision on an open CTEM case takes the case's deadline when it is filed with no date or a later one, and follows that deadline when it moves, with a note in its **Details**. An earlier date an agent gave stays, and so does any date a person set. A context too long for the card, over 800 characters, is cut: **Full context** unfolds it, up to 8,000 characters. For a CTEM case, **Open the case** sits under the question, before the options, beside the case's title, urgency, status and SLA. An item that serves several cases, such as a card to approve an OpenCTI draft that holds content of several, gives each case its own **Open the case**. A case that cannot be read at that moment reads "Case details are loading. Reload to see them." A card that approves an OpenCTI draft for a priority intelligence requirement (PIR) offers **Open the draft**, which opens the draft in OpenCTI. When the draft serves no CTEM case, the card says **No CTEM case** in place of the case, with **Open the PIR** beside **Open the draft** when it names its PIR. Click an option, or unfold **Answer differently**, write under **Or answer in your own words** and click **Send answer**. An option that ends the work asks you to confirm: the agent acts on it as soon as it is sent, and it cannot be changed. Once sent, **Answer sent** confirms it: the item goes back to the queue, and its owner agent takes it with your answer. The run that filed the card cannot block the item again on the same question with the same options, nor can a run started by **Re-check** or **Do it** before you answered: XTM One refuses it, and the agent reads your answer instead. Only an administrator answers a company-managed item.

A CTEM decision whose case changed after it was filed is the exception: your answer is recorded in its **Details**, not applied, and the item keeps waiting. The toast and the card then read **Answer recorded, not applied yet**, with a warning icon. The card gives your option, who answered and when, and why:

- When the case moved to another fixed version: "The version to install changed after this card was filed, so this answer is not applied." Answer the decision filed for the new version instead: see [When the CTEM case moved to another version](/xtm-one/use/decision-links/#when-the-ctem-case-moved-to-another-version).
- When signals joined the case and your answer closes it, the card counts them: "1 new signal joined the case after this card was filed, so this answer is not applied. The case is being checked again." See [When a signal joined the CTEM case after the question](/xtm-one/use/decision-links/#when-a-signal-joined-the-ctem-case-after-the-question).

Do not answer it again: the options fold behind **Change the answer**, to send another answer only. The decision leaves **Waiting for me**, its count, the notification bell and the **Waiting for you** mark: the case's agent checks the case again, with nothing for you to do. While no agent may run, AI switched off or no Enterprise Edition license, it stays in each of them, since only you can end it. A close whose words ask for another scope gets the same toast, but the card keeps its options and stays in **Waiting for me**: see [When your close asks for another scope](/xtm-one/use/decision-links/#when-your-close-asks-for-another-scope).

An answer is refused when the platform added more to the card since you opened it, such as a re-test that joined a launch approval. Nothing is sent, and the toast reads **This decision changed**: "More was added to it since you opened it, so your answer was not sent. Read the card again, then answer." The same goes for **Do it** and for an answer sent from **Waiting for me**.

The context of a decision card reads as the agent wrote it: its lists, indentation and code blocks are kept, and each code block has **Copy**. A card that approves a drafted rule, such as a detection rule an agent wrote for a CTEM case, shows each rule under **Drafted rules**, up to 50. Each one gives its title, else **Drafted rule**, its technique, its language, and the rule itself with its indentation; a long rule scrolls inside its frame. **Copy** puts the rule on your clipboard, and **Download** saves it as a file named after the rule and its language, such as `.kql`, `.spl`, `.yml` for Sigma or `.yar` for YARA. When other cards' drafts were folded into the decision, or a folded draft is asked again on its own card, the context names each rule in one line rather than repeating it: "Drafted text of", the rule's key, then ": shown as an artifact on this card."

While your answer travels, the options give way to one line, "Sending your answer:" and the option, and **Ask the agent** is hidden. When the answer fails or is refused, the options come back. A refused answer, your own words included, shows why on the card.

Some options need a value only you can read, such as a version read on a device or a ticket number. Clicking one opens a required field, worded by the agent or reading "Type the value for" and the option. The option is sent only with a value, and the words you already typed under **Answer differently** fill the field. A card that asks a fact only you know, such as "Did you send the notice?", marks no option **Recommended**: the agent cannot know the answer.

On the remediation decision of a CTEM case, the option that accepts the risk asks what **Accept risk** on the case page asks. Write the **Reason**, and pick the day the acceptance **Expires on**, tomorrow at the earliest. The field opens on the end date the option carries, else on the day 90 days away. The case returns to **New** on that day. When the option's end date has passed, the field opens empty and reads "The end date on this decision has passed. Pick a new one." Another card of a CTEM case whose option carries a passed end date asks a new day the same way. An option that carries no end date asks no day, only to confirm: "It never ends by itself: a person ends it." A day before tomorrow, or a refused answer, shows why in the panel, such as "The expiry date must be after today." Once sent, your answer moves the case to **Accepted risk**: it keeps its owner, or you become its owner, and the decision ends done. The toast gives the end date, such as "The risk is accepted until Jun 30, 2026.", or "The risk is accepted with no end date.", with **Open the accepted risk**: it opens the risk on the **Accepted risks** page of the cases, or that page while the risk is not listed yet. See [Accept the risk](/xtm-one/use/ctem-cases/#accept-the-risk).

You can also answer in your own conversation with the agent that owns the item: see [Answer a decision in your conversation with its agent](/xtm-one/use/chat/#answer-a-decision-in-your-conversation-with-its-agent).

An answer reaches the owner agent even when none of its automations takes the item, its fleet not enabled after a factory reset for instance. XTM One then starts a run of that agent to apply the answer, as the person who answered. That run gets the tools to claim, read, note and complete that one work item, even when the agent holds no work item tool of its own; its other tools stay as configured. A dated note in the item's **Details** says so: "ANSWER SENT to" the agent, with the attempt. It starts 3 such runs at most for one answer, 10 minutes apart at least. When the run completes the item, the item's **Result** keeps the run's final answer. An answer that no run applies after 2 minutes becomes one of the fleet's health findings, whose fix starts such a run: see [Act on the fleet's suggestions](/xtm-one/build/fleets/#act-on-the-fleet-s-suggestions).

No further run starts once those 3 runs ended without completing the item, or once the CTEM case records a change applied for that decision, so that the change is never made twice. The item then stays open, with a note in its **Details** that starts with "ANSWER NEEDS A CHECK" and says which of the two happened. Check whether the change was made, then complete the item or hand it to another agent.

While AI is switched off, or no Enterprise Edition license is active, you still answer a decision that only records your choice: an item no agent owns, or a decision on a CTEM case. An answer that would start or resume an agent is refused: a paused run, a tool approval, a flow run that needs a model, and any other item an agent owns. Without a license, every flow run is refused. When AI is off for your group only, a CTEM case decision is refused too, since its agent would start at once. Such a card is read only and says why, such as "Answering this starts an agent, and AI is disabled on this platform. You can answer once an administrator enables AI."

Your answer on a CTEM case is then recorded, and the toast reads **Answer recorded**: "Once AI is available on this platform," the agent's name, "goes on with your answer." The item reads **Waiting for AI** until then, with nothing for you to do.

In **Waiting for me**, a decision you cannot answer for this reason shows **Read only** next to its question. Open it: when it is addressed to you, **Dismiss decision** ends it without an answer. The line beside the button says how: "Dismissing ends the run with no action taken.", "Dismissing cancels the flow run." or "Dismissing cancels the work item." A flow run is dismissed only by someone who may cancel it. Dismissing needs neither AI nor a license, and the toast reads **Decision dismissed**.

With AI available, an answer waits in four cases only:

- the owner agent is disabled or deleted;
- the account that owns the agent is deactivated. A company-managed agent does not stop with its owner's account;
- the agent's tool deny list, set through the API, holds a tool that claims, reads or completes a work item;
- the agent is a personal agent and the item is company-managed: a personal agent only reads it.

The toast then reads **Answer recorded, not applied yet**, with why, such as "The account that owns" the agent "is deactivated. Your answer is applied once it is reactivated or the work item goes to another agent.", or the agent's name followed by "may only read this work item. Your answer is applied once the work item goes to a company-managed agent." The item stays open with your answer, and a note in its **Details** starts with "ANSWER NOT APPLIED YET". XTM One applies the answer, once, when the agent is enabled again, its owner's account is reactivated, those tools leave its deny list, or the item goes to another agent, a company-managed one for a company-managed item.

Only an answer releases the item: no agent puts it back to work before someone answers, though an agent can still cancel it, complete it or keep it blocked. This does not limit what a person does with the item.

An administrator can let an agent answer decisions on their behalf, for one fleet or one workspace. For a fleet, the delegation covers the work items, paused runs and tool approvals of the fleet's own members, and the items of the fleet's workspace. For a workspace, it covers those of the workspace. The agent answers with one of the options, as that administrator, under the same rules as a person. The answer reads "answered by agent", with the agent's name, "on behalf of" the administrator. An administrator grants a delegation through the API, while agentic AI is on: `POST /api/v1/decisions/delegations` with `scope_type` (`fleet` or `workspace`), `scope_id`, `delegate_agent_id` and an optional `note`. `GET` on the same path lists the delegations, and `DELETE` on the path followed by `/` and a delegation's ID revokes it. A revoked delegation is kept for the audit: `GET` lists it only with `?include_revoked=true`. The agent can no longer answer once the delegation is revoked, or its administrator is no longer an active administrator. A delegation never changes a fleet's autonomy level. Grants, revocations and delegated answers are recorded in the [audit logs](/xtm-one/administer/audit-logs/).

Some options let the item keep waiting. The card then reads **Answer recorded**, with who answered and when, and the toast says "Your answer is recorded; the work item keeps waiting." **Change the answer** unfolds the options again. When the agent asks again, the card asks you anew. When nothing happens on the item for 3 days after such an answer, and it waits on no other work item, XTM One sets the answer aside. A dated note at the top of its **Details** says so, and the card is back under **Waiting for me**.

An execution fault is the card the Detection validation desk fleet files when the injects of a CTEM case's validation simulation end in error or time out in OpenAEV. It files one card per injector and case. Its option that routes the fault for repair files a repair item, "Repair the execution of" the injector "on the case" and the case's name, for the same people. Meanwhile the fault card leaves your lists. The repair item asks "Is the execution fault repaired, so the case can be re-tested?", with no option recommended:

- **Repaired** ends the repair: the fault card comes back, to answer it fixed, accept the fault or route it again.
- **Cannot repair**, after you confirm, ends the repair too: the fault card comes back recommending to accept the fault, so the re-test runs without this injector.

When the repair ends another way, done or cancelled, the fault card comes back as well. The case's re-test waits until the fault is answered fixed or accepted.

An item you can read but not change shows its actions greyed out; hover one for why, such as "Read-only for you: it was created in another person's chat." The person a decision waits for can still **Cancel work item**.

On an unfinished item, **Ask the agent** offers:

| Button | What the agent does |
| --- | --- |
| **Explain** | Opens a chat with the agent, which says where the item stands and what it waits for |
| **Re-check** | Checks live whether the wait is over, and closes the item if it is |
| **It's solved** | Checks that the problem is gone, then closes the item or says what is missing. Add **What changed (optional)**, then click **Send** |
| **Do it** | Acts on the item now and records what it did |

**Re-check**, **It's solved** and **Do it** go straight to the item's agent, its owner agent or else the one that created it, with no chat. A note records it on the item, "Sent to" and the agent's name confirms it, and the agent records the outcome on the item. For ten minutes, or until the agent moves, the buttons say "Already sent, waiting for" the agent. While AI is switched off, all four buttons are greyed out, and the line under them says why, unless the decision card above already does.

When no inbox of the agent takes the item and no run holds it, XTM One starts a run of the agent for it, as you. That run gets the tools to claim, read, note and complete that one item, like the run that applies an answer. XTM One sends nothing when such a run could not use them, and the toast **Not sent** says what to change:

- the agent's tool deny list holds a tool that claims, reads or completes a work item: "Its agent is not allowed to change this work item. Allow the work item tools for it, or hand the item to another agent.";
- the agent is a personal agent and the item is company-managed: "Its agent may only read this work item. Hand the item to a company-managed agent."

The row's menu sends **Ask the agent to re-check** and **Tell the agent it's solved** the same way.

On an item that waits for your decision with options, the decision card is the answer. **It's solved** is greyed out: "This work item waits for your decision: choose one of its options on the decision card." From the row's menu, **Tell the agent it's solved** is refused with **Pick an option on the card**. **Do it** answers the decision with the option marked **Recommended**, which its hover names, and the agent then applies it: the toast reads "Answered:" with the option. That answer waits in the same four cases as an option clicked on the card, such as a disabled owner agent, and its toast says which. Without a recommended option, **Do it** is greyed out too. **Re-check** still goes to the agent.

When your answer is recorded but not applied yet, because its CTEM case changed, **It's solved** and **Do it** are both greyed out: "Your answer is already recorded. To send another one, use Change the answer on the card." The line under the buttons reads "Your answer is recorded, not applied yet: nothing more to send.", and names the agent that **Re-check** goes to.

The hand actions say what they do to the owner agent, and **Mark done** and **Cancel work item** ask for confirmation and let you record why:

- **Mark done** closes the item: its owner agent does not run it again, and its completion still reaches the agents it impacts. It is not offered while the item waits for unfinished items or changes, but stays offered while it waits for a person's decision. When the problem is gone but the agent should check, ask it with **It's solved** instead.
- **Cancel work item** closes it without completion work: nothing reaches the agents it impacts.
- **Put back in the queue** reopens a claimed, blocked or finished item: its owner agent runs it again at its next pickup, and any wait it had is cleared.

Work items and shared state written by a company-managed agent are company-managed: everyone who can use that agent sees them, and only company-managed agents and administrators change them.

## When an assignment stops on its own

- **A missing resource**: when an integration reports the same resource missing in two runs (a Notion database deleted, or no longer shared with the integration), the run fails with the cause **Integration resource missing**, and the assignment's owner is notified once. After a few failed scheduled runs in a row (three by default), the assignment pauses. Share the resource with the integration again, or change the assignment, then click **Resume** on the assignment's page.
- **A deactivated owner**: while an administrator has disabled the account that owns an assignment, nothing starts it, unless it is company-managed. It resumes as it was when the account is enabled again. To keep it running meanwhile, an administrator transfers its agent to an active owner or makes it company-managed.

## Clean up

**Delete this run**, on a run's row, deletes that run. To clear test runs or old records, select runs and click **Delete**, or select every run matching the current filters; flow runs cannot be selected. When the selection holds runs awaiting approval, you can keep only those and approve or reject them together. Administrators have two more buttons, icons whose name shows on hover:

- **Cleanup Stale Runs**, at the end of the filter row, marks as failed the runs left running, pending or delayed past their timeout, after a restart for instance, so the history is accurate again.
- **Cancel runs not started**, next to the agent picker in **Filters**, cancels every pending, delayed or queued run of the agent chosen there; it stays greyed out until you choose one. XTM One counts the runs and asks to confirm with **Cancel runs**, or **Keep them**. Running runs are not touched; the cancelled ones stay in the history, and **Status** switches to **Cancelled** to show them.

With a fleet chosen, neither button shows, and you cannot select every run matching the filters.

XTM One also deletes old records by itself, every hour. Administrators set how long it keeps them in [Settings](/xtm-one/administer/settings/#usage-and-quotas), under **Usage and quotas**, **Observability**, group **Coordination retention**:

| Setting | What it deletes, and when | Default |
| --- | --- | --- |
| **Closed work items (days)** | Done or cancelled work items, after their last update | 90 |
| **Unclaimed open work items (days)** | Open work items nobody took: they are cancelled after their last activity. An item that asks a person, is about an open CTEM case or holds an answer waiting for AI is kept | 14 |
| **Resolved shared state (days)** | Resolved shared state entries | 90 |
| **Archived shared state items (days)** | The items archived out of shared state entries | 14 |
| **Resolved worksets (days)** | Resolved worksets | 7 |
| **Runs (days)** | Finished runs, after they ended. A run still working or waiting for a person is kept, and so is a run that holds an unfinished work item or a shared state entry, still has delegated work running, or is the parent of a kept run | 90 |
| **Discarded CTEM signals (days)** | CTEM signals the scope gate discarded, after they were last seen | 30 |
| **Watchlist CTEM signals (days)** | Watchlist CTEM signals, after they were last seen | 90 |
| **Unmatched CTEM signals (days)** | Nothing: a CTEM signal that matches nothing in your inventory stays until the scope gate places it, whatever this field says | 30 |

Each takes 0 to 3650 days; 0 reads **Kept forever**. A CTEM signal that a person dismissed, or that belongs to a case, is never deleted: see [How signals are recorded](/xtm-one/use/ctem-signals/#how-signals-are-recorded).

:::example[Check the Monday brief, and answer the agent that waits]
On Monday 13 April 2026 at 08:20, Camille Roux, CTI analyst at Grand Meridian Hotels, checks the morning run of the **Weekly Velvet Harbor brief**, an assignment of **Velvet Harbor watcher**. She opens :menu[Work > Operations], keeps **Executions**, chooses **Completed** under **Status**, and picks **Velvet Harbor watcher** in the agent filter. The run of 08:00 shows the trigger **Scheduled**, the summary of two new reports on Velvet Harbor, and the message it posted to the CTI team. She rates it with a thumbs up.

Under **Awaiting input**, a second run of the same agent waits for approval to add the indicators of the new report to the watch list. Camille clicks **Answer**, reads the indicators under **Technical details**, and clicks **Approve**: the run goes on. In :menu[Work > Tasks], on **Work Items**, the item **Check the Madrid booking platform** that **Night shift triage** created for **Velvet Harbor watcher** shows **No automatic pickup**: Camille asks the agent in the chat to process its work items.
:::

## What's next

- [Follow how agents hand work to each other](/xtm-one/use/agentic-flow/), for the live view of the same activity.
- [Let an agent act later, at a time you choose](/xtm-one/use/work-items/), for the scheduled items of **Work Items**, in Tasks.
- [Find the files agents created and received](/xtm-one/use/files/), for the outputs of runs.
