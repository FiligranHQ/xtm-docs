---
title: Review what Platform Health finds and proposes for your agents
description: Read the health score and the findings of each module, approve or reject the improvements Platform Health proposes for your agents, and read the cycles it ran and the signals that started them.
doc_type: how-to
products: [xtm-one]
personas: [admin, ai-builder]
owner: docs-xtm-one
last_reviewed: 2026-12-30
edition: ee
ee_adds: "Agents find what weakens your agents and flows, test a better variant on a copy, and propose the change for you to decide."
---

Platform Health is the supervisor built into XTM One. Its checks score the health of each module without any model call. A fleet of AI agents consolidates memories, diagnoses the agents and flows their managers opted in, measures a variant on sandbox copies, and proposes the change that earned it. On XTM One, its Health Checkers also read OpenCTI, OpenAEV and OpenCRQ through their integrations.

Its page, :menu[Administration > Platform Health], is where an administrator reviews that work: the score and the findings of each module on **Overview**, the proposals to approve or reject on **Improvements**, what each run found and spent on **Cycles**, and the measures that started a run on **Signals**.

::screenshot{id=xtm-one-administer-platform-health alt="The Platform Health page under Administration: its title with the About Platform Health info button, Platform Health settings at the top right, and the Overview, Improvements, Cycles and Signals tabs, Overview open."}

## How Platform Health works

Platform Health's checks run on their own, every few minutes, and fill **Overview**: see [Read the health of each module](#read-the-health-of-each-module). An improvement of an agent or a flow goes through these steps:

1. An administrator turns Platform Health on, and the manager of an agent or a flow opts it in.
2. A cycle starts: on a schedule, when a signal crosses its threshold, or on demand from the agent's page.
3. Its specialists read the target's runs, ratings and memories, and record each finding once, with its evidence.
4. The Experimenter runs the current configuration and a variant as sandbox copies, on the same production cases, and measures both.
5. The change becomes a proposal, with its diff and its measured result. Nothing changes until a person who manages the target approves it.
6. After an approval, Platform Health watches the target, and rolls the change back when it regresses.

## Before you start

- XTM One runs the Enterprise Edition with AI switched on. Otherwise the menu entry is marked unavailable: the page still opens on past work, but no new cycle starts. The checks of **Overview** call no model: they run in every edition, AI switched off included. Only the checks of the **Agents** card pause while AI is off: they read nothing, and their findings stay as they were.
- Your account is an administrator. The page lists every finding, proposal, cycle and signal of the platform. A person who manages an agent decides its proposals from the agent's page: see [let Platform Health improve an agent](/xtm-one/build/agents/#let-platform-health-improve-it).
- **Platform Health for XTM One** is on, in **Status**, at the top of the [Platform Health settings](/xtm-one/administer/settings/#agents-and-automations). It is off by default; the **Platform Health settings** button, at the top right of the page, leads there, and **Open Platform Health** in the settings leads back. The checks of **Overview** run even while it is off. **Status** holds every switch of Platform Health, each with a line that says why it cannot run when something is missing, such as "Cannot run: no run-as user is set below."
- The agents and flows to supervise are opted in by their managers, and inside the **Supervision scope** of the settings. Until then, **Improvements**, **Cycles** and **Signals** stay empty. The checks of the **Agents** card also read only the agents opted in, one by one or as members of an opted-in fleet. The **Fleets** card has no check of its own in this version.

An administrator who turns on **Show the companion** in their [profile](/xtm-one/use/profile/) also sees the open findings of Platform Health in the companion's bubble, where **Open Platform Health** leads to this page.

## Read the health of each module

:menu[Administration > Platform Health] opens on **Overview**: one card per module, with its score from 0 to 100, or **Not checked**.

- **Agents** and **Fleets** show on every platform, and **XTM One** on XTM One. **OpenCTI**, **OpenAEV** and **OpenCRQ** show on XTM One only once an instance of that module is registered with it. A module with no registered instance has no card, no score and no finding: the findings it had resolve at the next pass.
- A module starts at 100 and loses 25 points per open critical finding, 8 per warning and 1 per info, down to 0. A dismissed finding costs nothing.
- Under the score, the card says how many of its checks ran, such as "9 of 9 checks run". It then counts the open findings by severity, and compares with the score of 7 days before, such as "0 critical, 1 warning, 0 info · -8 in 7 days".
- A module whose checks have not run, and that has no open finding, reads **Not checked**, with "No check has run yet" or the checks that ran, never a score of 100 nobody measured. The **Agents** card reads so until an agent is opted in. **Not checked** is left out of the lowest score of the platform.

The checks a card counts are those that had something to read. A check that could read nothing, such as a module that sent no fresh heartbeat data, or that failed, counts as not run. On **OpenCTI**, **OpenAEV** and **OpenCRQ**, the checks of the last round of their Health Checker come first, when one ran: see [Let the Health Checkers read OpenCTI, OpenAEV and OpenCRQ](#let-the-health-checkers-read-opencti-openaev-and-opencrq). The **Fleets** card counts the checks of the **Agents** card once an opted-in fleet has members.

::screenshot{id=xtm-one-administer-platform-health-overview alt="The Overview tab of Platform Health: one card per module, each with its score from 0 to 100 and the checks run behind it, or Not checked, and its open findings by severity, above the Score history header and its 7, 30 and 90 days buttons."}

**Score history** draws the daily score of each module over 7, 30 or 90 days, 30 by default. Scores are kept 90 days. A day a module was not checked, or had no registered instance, has no point.

Below, the findings table gives the **Severity** (**Critical**, **Warning** or **Info**), the **Finding**, the **Module**, the **Category** and when the check **Last seen** it. **Open findings**, **Dismissed findings** and **Resolved findings** switch the list, each with its count. **Search...**, the **Severity**, **Module** and **Category** filters, and the CSV export work as on the other tabs. A list shows its 200 most severe and most recent findings; an info mark in the toolbar counts the others.

Click a row to open its detail:

- **Recommendation**: what to do, such as "Add OpenCTI workers or slow the connectors that fill the queue."
- **Evidence**: the values the check read, and the **Threshold** they crossed. A date that never happened reads **Never**, such as the **Last triggered** of a schedule that never fired.
- The identifier of the check, such as `opencti.queue_depth`, and **Documentation**, which opens this page.
- **Dismiss finding** on an open finding, **Restore** on a dismissed one. A dismissed finding also says who set it aside, and why.

How a finding opens and closes:

- The checks of XTM One and of the modules run every 5 minutes; the version and the certificate checks run once a day, the ticketing project check once an hour. The checks of agents run every 15 minutes.
- A finding opens after two failing reads in a row, and resolves after two passing reads.
- For 10 minutes after XTM One or a module restarts, a service that does not answer opens nothing. A module reads as restarted when it reports a new build, or sends a heartbeat after more than 8 minutes of silence. During a rolling upgrade, its processes may report two builds at once: a build another process reported in the last 10 minutes is not a restart.
- The checks of OpenCTI, OpenAEV and OpenCRQ read what each registered instance sends XTM One with its heartbeat. An instance that stops sending raises only its heartbeat finding.
- An OpenAEV or an OpenCRQ with several tenants reports per tenant. **OpenCRQ job failing** then opens one finding per tenant. Its **Evidence**, and that of **OpenAEV integration silent**, names the **Tenant**. Once the list holds such a finding, a **Tenant** filter joins the others. A renamed tenant keeps its findings. **OpenAEV agents offline** stays one finding for the instance, since the inventory does not say which tenant a server belongs to: see [Find the OpenAEV servers that went offline](#find-the-openaev-servers-that-went-offline).

| Card | Finding | Opens when |
| --- | --- | --- |
| **OpenCTI** | **OpenCTI heartbeat missing** | No heartbeat for 15 minutes: critical |
| **OpenCTI** | **OpenCTI connector stale** | An active connector has not reported for 30 minutes |
| **OpenCTI** | **OpenCTI connector keeps restarting** | A connector started 6 times or more in the last hour |
| **OpenCTI** | **OpenCTI connector in error** | A connector has more than 10 works in error |
| **OpenCTI** | **OpenCTI queue backlog** | More than 100,000 messages wait in the broker |
| **OpenCTI** | **OpenCTI queue without consumer** | Messages wait in the broker and nothing reads them: critical |
| **OpenCTI** | **OpenCTI search engine unhealthy** | The search engine is yellow, or red: critical |
| **OpenCTI** | **OpenCTI search disk filling up** | The search engine's disk is more than 85 % full |
| **OpenCTI** | **OpenCTI ingestion lagging** | Ingestion lags by more than 15 minutes |
| **OpenAEV** | **OpenAEV heartbeat missing** | No heartbeat for 15 minutes: critical |
| **OpenAEV** | **OpenAEV health check failing** | OpenAEV reports a failing health check: critical for an error |
| **OpenAEV** | **OpenAEV integration silent** | An injector, a collector or an executor has been silent for 60 minutes |
| **OpenAEV** | **OpenAEV agents offline** | The OpenAEV agent of a server has been offline for more than 24 hours |
| **OpenCRQ** | **OpenCRQ heartbeat missing** | No heartbeat for 15 minutes: critical |
| **OpenCRQ** | **OpenCRQ job failing** | The last run of a kind of job ended in the dead-letter queue |

The other findings of the table are warnings. The thresholds of the OpenCTI connectors, queue backlog, search disk and ingestion, and of the silent OpenAEV integrations, are defaults. Change them in the [Platform Health settings](/xtm-one/administer/settings/#agents-and-automations), under **Health checks**. The 15 minutes of the heartbeats, the 6 starts of a restarting connector and the 24 hours of an offline server are fixed.

### Find the OpenAEV servers that went offline

**OpenAEV agents offline**, on the **OpenAEV** card, names the servers whose OpenAEV agent stopped answering, so that a simulation does not wait on a machine that is down. A closed laptop is no outage: the check warns for servers only, whatever the share of other machines offline.

- The check reads the asset inventory of XTM One, as the OpenAEV assets sync fills it: see [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/). Without an OpenAEV assets sync, it never opens.
- A machine is offline when OpenAEV last saw its agent more than 24 hours before the sync last looked, not before now: a daily sync read late says nothing of the hours since its run.
- A server is a machine the inventory types as a server, a hypervisor or a mainframe, from a source that states it. A type guessed from the operating system alone, Windows included, counts as unknown.
- A machine tagged `retired`, `decommissioned` or `archived` in the inventory is left out, and so is one unseen for longer than **Stale after (days)**, 30 by default: the stale asset evaluation covers it. That age sits on the **Stale and removed assets** card: click **Configuration** at the top right of :menu[CTEM > Inventory].
- A sync that failed or is late changes nothing: the finding stays as it was, since a failed read is no proof that a server is back.

Its **Evidence** gives the **Servers offline**, then the **Servers**, up to 10, each with when it was last seen, and "and 3 more" past them. Then come **User devices offline**, **Unknown type, offline**, the **Offline** and **Total** agents OpenAEV counts, and the **Threshold**, "24 h". With several OpenAEV tenants, **OpenAEV tenant known** reads "No". Start each server, or restart the agent on it. Tag a server that is gone for good as retired in the inventory, and it leaves the finding.

The **XTM One** card checks the platform itself, such as **No default model**, **Worker absent**, **License expiring** or **Certificate expiring**. **No default model**, **No embedding model**, **Worker absent**, **Dependency unreachable**, **Registration token not valid** and **License not valid** are critical. **Email server unreachable**, **XTM Hub registration failing** and **Version behind** are info; a version two releases behind is a warning. The **Agents** card watches the opted-in agents, such as **Assignment failing**, **Run failures rising** or **Owner account disabled**. **Schedule not firing**, **Cost per run drifting**, **Model changed** and **Work item blocked with no blocker** are info. The other findings of both cards are warnings.

- **Ticketing project not usable**, on the **XTM One** card, opens for one ticket behavior: its project does not exist or cannot be read, or its integration's account may not create issues in it. The ticket behaviors sit on the **Response** tab, behind the **Configuration** button of :menu[CTEM > Cases]: see [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/). XTM One reads each project with its integration's account, so the gap shows before a case waits for its ticket. A credential that fails, or a ticketing system that cannot be reached, neither opens nor resolves it. A ticket behavior removed closes its finding.
- **Findings destination failing**, on the **XTM One** card, opens for an outbound sync that pushes the exposure findings to a module. Its last push failed, the module rejected findings or kept objects whose deletion it was sent several times, the sync is paused, or no push succeeded in time: 3 hours for an hourly sync, 2 days for a daily one, 8 days for a weekly one. Its **Evidence** gives the **Destination**, the cause, **Findings pushed**, **Findings withdrawn**, **Findings rejected**, **Last good push** and the **Last error**. A module that does not take this push yet, "Module does not support this push yet", never opens it. Fix the module connection or the rights of the sync's run-as user, then run the sync again.
- **Worker restarting**, on the **XTM One** card, opens when the worker started more than 3 times in the last hour, or once after a stop without its shutdown step, such as a container killed for lack of memory (OOMKilled). A stop without shutdown shows when a worker with the same host name starts again within 15 minutes. Its **Evidence** gives **Restarts in the last hour**, **Stops without shutdown** and the **Threshold**, 3. Under a container memory limit, it adds **Memory used at the last stop (%)**, the share of the limit the stopped worker last reported. Read the worker's container events. Give an OOMKilled worker a higher memory limit, 4 GB at least, or a lower `WORKER_CONCURRENCY`, 20 jobs at once by default, and read its memory for a leak. The deployment guide sizes both, in [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit).
- **Worker memory high**, on the **XTM One** card, opens when a worker's memory stays at or above 80 % of its container memory limit for 10 minutes. The worker counts its memory without the file cache the kernel can reclaim, and keeps claiming work whatever that memory. A worker without a memory limit reports no share and never opens it: xtm-docker sets none on `xtm-one-worker`. A worker silent for 5 minutes no longer counts. Its **Evidence** gives the **Workers** above the line and the highest **Memory used (%)**, then **High for** and the **Threshold** as durations, such as "14 min" against "10 min". Give the worker a higher memory limit or a lower `WORKER_CONCURRENCY`, and read its memory over the last hours for a leak.
- **Worker busy**, on the **XTM One** card, opens when a worker is there but its event loop runs 1 second or more late: its work waits behind a busy loop, and is not lost. Each worker measures the delay of its loop every second and reports it with its presence, from a thread of its own. A busy worker therefore no longer reads as gone, and **Worker absent** stays closed; a loop blocked for 2 minutes or more stops reporting, and the worker reads as absent. Its **Evidence** gives the **Workers**, the **Busy workers**, the longest **Event loop delay (seconds)** and the **Threshold**, 1. Give the worker more CPU or another replica, and read its logs: the worker logs each stall of 1 second or more, with the work that held its loop. The deployment guide explains how the worker uses its CPUs, in [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker).
- **Assignment queue waiting**, on the **XTM One** card, opens when the oldest queued assignment run has waited more than 10 minutes for a worker. Its **Evidence** gives the **Queued runs**, then the **Oldest wait** and the **Threshold** as durations, such as "12 min" against "10 min". A queue held behind a run that waits for a person's answer is left out of the oldest wait. Check that the workers run and do not restart (**Worker restarting**), then add workers or raise `MAX_CONCURRENT_RUNS` if they are only busy.
- **Runs lost before start**, on the **XTM One** card, opens when an assignment run of the last 24 hours lost its trigger, and nothing queued it again. Its **Evidence** gives the number of **Runs**, and the open finding lists them under **Lost runs**, each with a **Re-run**: see [Re-run a lost assignment run](#re-run-a-lost-assignment-run).
- **CTEM source signals not resolved**, on the **XTM One** card, opens one finding per signal source. It counts only the CTEM signals that name an asset: an asset or a code repository as subject, or hosts, addresses, URLs, MAC addresses or source identifiers in their evidence. Out of at least 5 such signals the source recorded in the last 24 hours, half or more match nothing of the inventory, and wait for validation. A vulnerability or a threat that names no asset, such as the world intelligence of OpenCTI about products you do not run, never counts. Nor does a finding its source linked to no asset, nor an asset the source created since the last run of its asset sync, while that sync runs well. Its **Evidence** names the **Source** by its integration name, such as Aikido Security, with its **Signals** and **Unresolved signals**. Open :menu[CTEM > Signals] filtered on that source and read the signals that name an asset. Either the source names its assets by an identifier the inventory does not know, or the asset sync that brings them in has not run. A source with no such signal in 24 hours closes its finding.
- **No account can read OpenCTI**, on the **XTM One** card, opens when new CTEM signals wait for an OpenCTI read that no account XTM One can act as may make. Its **Evidence** gives the **Signals** waiting. Open :menu[CTEM > Signals], then **Configuration** and **Sources**: give the **Run as** user of the OpenCTI source an OpenCTI account that can read its knowledge, or choose another user. The waiting signals are then decided on their own. While no OpenCTI is connected, it never opens.
- **Schedule not firing**, on the **Agents** card, opens when an enabled schedule missed a slot due more than an hour ago, with nothing recorded for it. Its **Evidence** gives **Last triggered**, **Last re-enabled** and the **Missed slots**, counted up to 3. A slot due while the schedule was turned off never counts, and a monthly schedule between two slots is not late.

### Dismiss a finding you accept

:::steps

1. Click the row of the finding, then **Dismiss finding**. To set several aside at once, select their rows: the button of the toolbar counts them. Without a selection, **Dismiss all** takes every finding of the list.
2. In **Reason**, say why, such as `Backfill of the Example CERT feed, ends on Friday`. The reason is required, up to 500 characters, and recorded in the audit trail.
3. In **For how long**, choose 7, 30 or 90 days, or **Until it resolves**. 30 days is the default.
4. Click **Dismiss finding**.

:::

The finding moves to **Dismissed findings** and leaves the score. How long it stays there depends on **For how long**:

- A dismissal of 7, 30 or 90 days holds until its end date, even when the check passes and fails again in between: a new outage of the same size stays hidden. At the end date, the finding opens again if its check still fails, and resolves if it passes.
- A dismissal of 7, 30 or 90 days ends early only when the problem gets clearly worse than the one you dismissed, on two failing reads in a row: a higher severity, or a measured value at least twice the one dismissed, such as a queue backlog of 182,000 messages that reaches 364,000. A percentage comes back at twice its value or halfway from it to 100, whichever is lower, and always 10 points higher: a search disk dismissed at 86 % full comes back at 96 %. A finding whose check measures no value, such as a missing heartbeat, comes back only on a higher severity. A finding of a Health Checker comes back at once on a more severe verdict. The finding then opens as a new episode.
- **Until it resolves** ends as soon as the check passes again, two reads in a row. A later failure opens the finding again.

The detail of a dismissed finding gives its end date: "Dismissed until" the date, "unless the problem gets clearly worse", or, when its check passes now, that it stays dismissed until that date, then resolves if the check still passes. **Restore**, or **Restore all** on **Dismissed findings**, puts it back in the open list at once. The [audit logs](/xtm-one/administer/audit-logs/) record each dismissal and restore, such as "Dismissed Platform Health finding opencti.queue_depth".

### Re-run a lost assignment run

An assignment run is lost when its trigger is gone and nothing sends it again. Platform Health lists the lost runs of the last 24 hours in the finding **Runs lost before start**, on the **XTM One** card. A run is lost when:

- No worker started it within its queue wait: 1 hour by default (`ORCHESTRATION_MAX_QUEUE_WAIT_SECONDS`), or the wait its assignment sets.
- Worker restarts used up its deadline, and it never resumed.
- An integration pushed its event to a busy assignment you added, such as a Slack event, a Microsoft Graph notification or a provider's webhook, and XTM One skipped it.

An event pushed to a busy assignment waits behind the runs no worker has started yet. When a started run holds every slot of the assignment, XTM One queues the event only when `INTEGRATION_EVENT_QUEUE_ENABLED` is on. That setting is off by default, and xtm-docker leaves it off: see [Webhook delivery](/reference/xtm-one/configuration/#webhook-delivery) in the configuration reference. While it is off, XTM One records a skipped run, "Skipped: the assignment was busy with a run already started and its event queue is off". It also emits the platform event **Delivery not run, assignment busy**.

The assignments XTM One seeds for its built-in agents, triggered by an integration event, always queue a pushed event, whatever `INTEGRATION_EVENT_QUEUE_ENABLED` says: being busy never makes them skip one. An assignment you add, to your own agent or to a built-in one, follows the setting.

A run XTM One already queued again on its own leaves the list, such as an event run replayed once after its wait ran out. Nothing in the list is re-run automatically: you decide whether its trigger still holds.

:::steps

1. Open :menu[Administration > Platform Health], and click the row **Runs lost before start** in **Open findings**.
2. Read **Lost runs**, the 20 oldest lost runs. Each gives its trigger, such as **Scheduled**, **Webhook** or **Integration event**, then its assignment, which its name opens, then its correlation key or event. A run without either reads "Ended", followed by when it ended.
3. Click **Re-run** on a run whose work is still needed. The button reads "Re-running", then the row says "Re-run queued".

:::

The re-run is a new run of the assignment, with the payload of the lost trigger, a fresh budget and a fresh queue wait. It runs as the lost run would have. Each lost run is re-run once, then leaves the list, and the finding resolves after two passing reads. The [audit logs](/xtm-one/administer/audit-logs/) record each re-run, with the identifiers of the lost run and of its new run.

- When the run cannot be re-run, its row says "Not lost any more, or its assignment no longer runs". The run was already re-run, its assignment is deleted or disabled, its agent is disabled, or its owner is deactivated.
- Any other failure shows "Could not re-run this run:" with the reason, and keeps **Re-run** to try again.
- **Re-run** starts an agent run: it needs an administrator's account, and the Enterprise Edition with AI switched on. While AI cannot run, the runs stay listed without **Re-run**, and a line under the list says why.
- A fleet that drives the assignment can also start that work again, by the correlation key the row gives.
- An AI agent with the built-in tool suite **Platform Health** re-runs a lost run too, once, for an administrator or for a person who manages the run's assignment. The [audit logs](/xtm-one/administer/audit-logs/) record its re-run like the one of this page.

After a re-run, check that the workers take the runs: **Worker restarting** and **Assignment queue waiting** say when they do not.

### Let the Health Checkers read OpenCTI, OpenAEV and OpenCRQ

On XTM One, with the Enterprise Edition and AI switched on, the cards of **OpenCTI**, **OpenAEV** and **OpenCRQ** also show the work of AI agents:

- **OpenCTI Health Checker**, **OpenAEV Health Checker** and **OpenCRQ Health Checker** run a check round on each registered instance of their module. They read it through the integration its registration created, with read tools only, and never write to it.
- A round runs once a day on every instance, and again when the open findings of an instance change, at most every 2 hours. **Run checks now**, in the card's menu, starts one on each instance of the module.
- Each check of a round passes, warns, fails or does not run. A warning opens an **Agentic** finding as a warning, a failure as a critical, at once. A pass resolves it.
- A round judges the version of the instance against the oldest release XTM One supports: OpenCTI 7.260306.0, OpenAEV 2.4.0 and OpenCRQ 0.261120.0. A version behind it fails.
- A round also reads how complete the data is. On OpenCTI, the objects without an author or without a marking warn past 5 % of all objects, and fail past 20 %. On OpenAEV, the scenarios with no inject, the simulations with no target, the assets in no asset group and the injects with no expectation warn past 10 % and fail past 30 %, and an asset duplicated by hostname or by IP warns. An OpenAEV that does not report these figures leaves those checks not run.
- A Health Checker also attaches a recommendation to the findings of its module. The finding's detail shows it under **Module Analyst**, with its confidence and the reads it rests on, such as "Based on 3 reads of the module".

The card's block gives the **Last check round**: its status, its date and its trigger, **Daily**, **Findings changed** or **On demand**. Under it, **Agentic checks** counts the checks of the last rounds, such as "9 passed, 2 warnings, 1 failed", and **Show the checks** lists them with their verdict.

The rounds run as the **User** chosen in **Run agentic checks as**, right below **Status** in the Platform Health settings. Until then, the card says "Checks need a run-as user with OpenCTI access.", and **Set the run-as user** leads to the setting. That user must reach every registered module. The model calls of the rounds are not counted in the agentic quotas: they spend the **Module Analyst** ceilings of the settings instead.

The rounds run only while **Platform Health for XTM One** and **Platform Health for the modules** are both on, in **Status**. **Platform Health for the modules** is on by default. Turning it off stops the rounds; the checks that read what the modules send with their heartbeat still run.

When **Analyse the findings** is on, in **Status** in the settings, a module with open findings also gets an **AI summary**: once a day at most, when its findings changed. It runs on the **Routing Model** set in the [AI and models settings](/xtm-one/administer/settings/#ai-and-models); without one, on the **Fallback Model** of **Models**, else on the platform's default model. **Analyse now**, in the card's menu, runs it at once, and **Show more** reads it whole, with the model it ran on, such as "Model gpt-4.1-mini". An analysis that could not run says why, such as "No model is available for the analysis: set a routing or default model in Settings > AI and models." While no model is available, the card's menu also offers **Open the model settings**. A model without a price is named, so that you know which price to add: "gpt-4.1-mini has no price, so its cost cannot be held under the ceiling." While the switch is off, the card's menu offers **Turn on the analysis** instead, which opens it in the settings.

## Decide a proposal

:::steps

1. Open :menu[Administration > Platform Health] and click **Improvements**: newest proposals first, 25 per page, with the columns **When**, **Type**, **Verdict**, **Status** and **Summary**.
2. Narrow the list: **Search proposals...** searches the summaries, and the **Type** and **Status** filters keep the kinds you want. **Export CSV** downloads the rows of the page shown.
3. Look for the status **Awaiting your decision**: you may decide those proposals. A proposal that another person decides shows **Awaiting approval**.
4. Click the row. It opens in place, with the full summary, the diff of the change, what was **Measured**, and the **Evidence** the finding rests on. **Open the target** opens the agent or the flow.
5. Click **Approve** or **Reject**. The message "Proposal approved" or "Proposal rejected" confirms it; "The decision was not recorded" says why it failed.

:::

An opened proposal shows:

- The diff of the change: lines added start with `+`, lines removed with `-`. A change without text says "This change has no text diff."
- The writes the experiment intercepted, when it ran a flow: "3 writes were simulated during the experiment."
- **Measured**: the figures of the experiment, as it filed them. Once the change is applied and watched, **Re-evaluation** adds the score before and after, with the difference, such as `71.0 → 78.5 (+7.5)`.
- **Evidence**: the traces, ratings, runs, flow runs and evaluation runs the finding comes from.

The **Type** says what the change is: **Persona** or **Skill** of an agent, **Assignment prompt**, **Flow repair**, **Flow optimization**, **New flow**, or **Agent to flow**, an assignment replaced by a flow. The **Verdict** is the result of the experiment: **Measured gain**, **No measured change**, **Measured regression**, or **Unmeasured**. An unmeasured proposal says why, and never reads as a gain.

## What happens after your decision

- **Approve** writes the change as a new version of the target, recorded in the [audit logs](/xtm-one/administer/audit-logs/), such as "Applied an approved persona rewrite to agent 'Velvet Harbor watcher' as v4". The status turns **Watching**.
- For 7 days by default, Platform Health measures the target again. A regression rolls the change back as a new version: **Rolled back**. When a person edited the target in the meantime, their edit stays: **Kept after a human edit**.
- A watch that ends without regression gives **Kept**. When nothing could be measured, the status is **Failed** and the change stays: roll it back from the target's version history if you need to.
- A proposal whose target changed since it was filed cannot be approved, for example "The persona changed since this rewrite was proposed. Reject it and ask for a new one."
- **Reject** leaves the target as it is, and is recorded in the audit logs. Platform Health does not propose the same change on the same evidence again; new evidence can bring it back.
- An **Agent to flow** proposal first runs **In shadow**, beside the assignment it replaces, then is watched like the others.

The watch goes on to its end even after Platform Health or AI is turned off.

## Who decides a proposal

- Administrators read every proposal of the platform.
- On a company-managed agent or flow, administrators decide.
- On a private one, its owner decides, and the people it is shared with at **Can configure** or **Full access (incl. chats)**. An administrator sees **Awaiting approval** there, and cannot decide.

## Read a cycle

**Cycles** lists the 50 newest cycles. Each row gives the status, the specialist that ran it, its target, the trigger and the date:

- Status: **In progress**, **Completed**, **Partly completed**, **Budget reached**, **Failed** or **Cancelled**.
- Specialist: Platform Health itself, **Memory Steward**, **Quality Analyst**, **Flow Lab**, **Experimenter**, or the Health Checker of a module, such as **OpenCTI Health Checker** followed by the name of the instance it read.
- Trigger: **Schedule**, **Signal** with the signal's kind, or **On demand**.

Click a row to read its digest: **Findings**, **Experiments**, **Proposals** ("1 filed · 0 applied · 0 rolled back"), **Consolidations** for the memory work, **Budget spent**, **Writes logged in dry-run, not executed**, **Skipped or not completed**, and the specialist's report. **Open the target** opens the agent or the flow. A cycle still open says "The cycle is still running; its digest is written when it ends."

- The digest of a Health Checker gives **Recommendations attached**, with their confidence, and the **Agentic findings** it opened and resolved, instead of **Findings** and **Experiments**. Its spend reads **Spent on the Module Analyst ceiling**.
- The weekly digest adds **Module checks**: per module, the rounds and the instances they read, the checks passed, warned and failed, and the checks that **Failed most**.

- A target has one open cycle at a time. A cycle still open after 24 hours closes as **Failed**.
- The schedules run in the **Timezone** of the settings, UTC by default: memory every day at 02:00, quality on Mondays at 03:00, flows on Mondays at 04:00, and a weekly digest on Mondays at 07:00.
- By default, a cycle spends at most 500,000 tokens or $5, and Platform Health at most 10,000,000 tokens or $100 a month. A cycle that reaches its cap ends as **Budget reached**. The Health Checkers spend the **Module Analyst** ceilings instead, such as 600,000 tokens per cycle, cached tokens included. Each model call of a Health Checker is checked against its ceilings before it is made. A call over a ceiling, or on a model with no price, is not made: the cycle ends as **Ceiling reached**, with the verdicts already stored.
- In dry run, with **Log every write instead of executing it** on in **Status**, Platform Health files no proposal: the digest counts the writes it would have made.

## Read the signals

**Signals** lists the crossed signals that took a cycle: one started, or its start was refused for a reason a retry would not change. A **Model change** starts its cycle and is not listed. The columns are **Signal**, **Target**, **Reading**, **Cycle** and **Fired**. **Reading** gives the baseline, then the value now; a feedback score reads on 100, such as 82 → 64. For a **Failure spike**, it gives the threshold, then the failure rate now, such as 5 → 15. **Cycle** says **Started**, or why no cycle started. **Search...**, the **Signal**, **Target** and **Cycle** filters, and **Export CSV** work as on **Improvements**. Click a row to open the target.

| Signal | Crosses when | Checked |
| --- | --- | --- |
| **Feedback drop** | The rating falls by 10 points over the last 3 days against the 3 days before, with at least 10 ratings | Every 15 minutes |
| **Failure spike** | More than 5 % of the last 20 runs failed | Every 15 minutes |
| **Cost drift** | The cost per run rose by 20 % or more over the last 7 days against the 7 before, with at least 10 runs in each | Every hour |
| **Model change** | The model of the target changed | Every hour |

These are the default thresholds: an administrator changes them, or turns a signal off, in the [Platform Health settings](/xtm-one/administer/settings/#agents-and-automations). Signals come from figures only, with no call to a model. A signal starts one cycle when it crosses: staying crossed starts nothing more, and clearing it re-arms it. A start refused for the budget, the license, or because Platform Health is off is tried again at the next pass that reads the target: for a **Failure spike**, once another of its runs ends. A start refused because a cycle is already open is not.

The reasons **Cycle** may give:

- "Platform Health is already working on this target."
- "This target is outside Platform Health's supervision scope."
- "Platform Health could not start this work."
- "Target not found."

A start refused for a reason that may pass, such as the budget, the license or Platform Health being off, shows no row until a later pass starts its cycle.

The **Name** setting renames Platform Health in these messages and in the page's content. The menu entry and the page's title keep Platform Health.

:::xtm-one[Ask Platform Health from the chat]
The built-in tool suite **Platform Health** lets an agent list the signals and the cycles, read a cycle's digest, and request a cycle. It also reads the findings of **Overview**, and re-runs a lost run once, as **Re-run** does: for an administrator, or for a person who manages the run's assignment. In an administrator's chat with one of Platform Health's own agents, it acts as Platform Health: every cycle, and the signals of the whole scope. Otherwise it reaches only the agents and flows the person manages. Ask "which signals are crossed on Velvet Harbor watcher?", "start a cycle on Velvet Harbor watcher" or "re-run the lost run of the Weekly Velvet Harbor brief".
:::

:::example[Follow the improvement of the Velvet Harbor watcher]
In May 2026, Hélène Marchetti, CISO of Grand Meridian Hotels and administrator of XTM One, turned on **Platform Health for XTM One**. Sophie Laurent opted her agent "Velvet Harbor watcher" in, and clicked **Improve with Platform Health** on its page. The agent is private, shared with the group **CTI team** at **Read only**.

1. A few days later, Hélène opens :menu[Administration > Platform Health] and clicks **Cycles**. The top row is **Completed**, Platform Health, **On demand**.
2. She clicks the row. Its digest gives **Proposals** "1 filed · 0 applied · 0 rolled back" and **Budget spent** "212,480 tokens · $1.64".
3. On **Improvements**, the new row is **Persona**, **Measured gain**, **Awaiting approval**. The diff adds a line that asks for the indicators of each report, in a table.
4. Hélène cannot decide: the agent is Sophie's. Sophie opens the agent's page, clicks **Proposals and cycles** on its **Improvement by Platform Health** row, and approves the proposal.

The status turns **Watching**, then **Kept** 7 days later, when no regression shows.
:::

:::example[Set aside an OpenCTI backlog during a backfill]
On a Monday of June 2026, the CTI team of Grand Meridian Hotels loads a year of reports from the Example CERT feed into OpenCTI. Hélène Marchetti opens :menu[Administration > Platform Health].

1. On **Overview**, the **OpenCTI** card reads 92, with "0 critical, 1 warning, 0 info · -8 in 7 days" after the checks run.
2. She clicks the row **OpenCTI queue backlog**. **Evidence** gives **Queued messages** 182,000 and **Threshold** 100,000, and the **Recommendation** says "Add OpenCTI workers or slow the connectors that fill the queue."
3. The backlog is expected: she clicks **Dismiss finding**, types `Backfill of the Example CERT feed, ends on Friday` in **Reason**, and chooses 7 days in **For how long**.
4. She clicks **Dismiss finding**.

The **OpenCTI** card is back at 100. The finding stays dismissed all week, even if the backlog clears and comes back, unless it reaches twice its size, 364,000 messages, on two reads in a row. If more than 100,000 messages still wait the next Monday, the finding opens again.
:::

:::example[Re-run the Monday brief a worker outage lost]
On a Monday of June 2026, the worker of XTM One at Grand Meridian Hotels is down from 07:50 to 09:10, in Paris: its container is killed for lack of memory at each start. No worker starts the **Weekly Velvet Harbor brief**, due at 08:00, within the hour its run may wait. Hélène Marchetti opens :menu[Administration > Platform Health] at 09:30.

1. On **Overview**, the **XTM One** card reads 84, with "0 critical, 2 warning, 0 info · -16 in 7 days" after the checks run.
2. She clicks the row **Worker restarting**: **Stops without shutdown** reads 4. She asks the platform team to raise the worker's memory limit from 2 GiB to 4 GiB.
3. She clicks the row **Runs lost before start**. **Evidence** gives **Runs** 1, and **Lost runs** gives the trigger **Scheduled**, the **Weekly Velvet Harbor brief** and when the run ended.
4. The CTI team wants the brief before its weekly meeting: she clicks **Re-run**, and the row says "Re-run queued".

The brief runs as Sophie Laurent, its owner, and reaches the CTI team a few minutes later. **Runs lost before start** resolves at the next two reads.
:::

## What's next

- [Set up the platform in Settings](/xtm-one/administer/settings/#agents-and-automations)
- [Create an agent](/xtm-one/build/agents/#let-platform-health-improve-it)
- [Read Platform Health's fleet](/xtm-one/build/fleets/#read-platform-health-s-fleet)
- [Audit logs](/xtm-one/administer/audit-logs/)
