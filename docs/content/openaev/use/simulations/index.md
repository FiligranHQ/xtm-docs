---
title: Run a simulation and read its results
description: Start a simulation from a scenario or on its own, follow it while it runs, and read which attacks your defenses prevented and detected and how your teams responded.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, exercise-planner, soc-manager]
owner: docs-openaev
last_reviewed: 2026-12-01
migrated_from:
  - openaev:/usage/simulation/
---

A simulation is one run of an attack or an exercise on your environment: its injects run at their time, your security tools and your teams react, and OpenAEV scores the result per type of expectation: prevention, detection, vulnerability, logging and human response. Most simulations come from a scenario, launched by hand or on its schedule, so that successive runs can be compared. This page starts a simulation, follows it, and reads its results. To build what it runs, see [Build a scenario that replays an attack](/openaev/use/scenarios/build/).

## Before you start

- Your role has **Launch assessment** to start, pause, stop or reset a simulation, and **Manage assessment** to create or change one. **Access assessment** is enough to read the results.
- Collectors read your security tools, so that prevention, detection and logging can be scored: see [Collectors](/openaev/use/collectors/). When no collector answers that type of expectation for the security platforms an inject expects, its prevention or detection expectation fails at once, and reads **No automated security platform detected**. A Logging expectation is not created at all then: nothing could tell whether your tools logged the attack, so the run has no **Logging** result rather than a **Not Logged** one. A collector you **Stop** in :menu[Integrations] no longer counts for the injects that run afterwards.

## Start a simulation

- **From a scenario**: click **Launch** in its header, or let its schedule create the simulations. A scenario with no results yet also offers **Launch simulation now** on its overview, or **Normal** for a chained scenario: both open the same check. Each simulation is a copy of the scenario at that moment. **Launch** opens a drawer that checks the scenario first: injects on a revoked payload version, injects with no target, missing requirements and health checks, each with its fix. **Launch now** starts the simulation and opens it; it reads **Launch anyway** when a check may only make injects fail, and stays disabled while something blocks the launch. Targets you choose there with **Set targets** go to this simulation only, never to the scenario. See [Launch or schedule it](/openaev/use/scenarios/build/#launch-or-schedule-it).
- **On its own**, for a one-off exercise: open :menu[Simulations], click **Create**, choose **Time-based simulation**, and fill in the same fields as a scenario, plus a **Start date (optional)** in the future. Choose **Chained simulation** :ee[] for an attack where each step starts from what the previous one found.
- **From a file**: click **Import a simulation** at the top of :menu[Simulations] and choose an export.

A simulation without a start date is a **Draft**; with one, it is **Scheduled** and starts on its own. **Start now** starts it at the next full minute.

Its header names who started it: **Scheduled by** while it waits for its start date, then **Launched by**. That is the user who clicked **Start now**, set its start date in **Scheduling**, or clicked **Launch** on the scenario. When a scenario's schedule creates the simulation, it is the user who set that schedule.

Before you start it, you can still change it without touching the scenario: its injects on the **Injects** tab, and its teams, variables and media pressure articles in **Configuration**. Each inject keeps the **Execution threshold (minutes)** it had in the scenario; see [Follow it while it runs](#follow-it-while-it-runs). When you add an inject whose payload has at least two installed versions that are not revoked, a list at the top of its form, such as `v2 · Latest version`, chooses the version it runs. The form of an inject already in the simulation does not offer it. See [Injects](/openaev/use/injects/). The teams of the platform and the documents are shared with the scenario: a change to one of them applies to both. A team created only for the scenario is a copy in the simulation.

## Follow it while it runs

::diagram{id=openaev-simulations-statuses}

| Status | What happens | Actions in the header |
| --- | --- | --- |
| **Draft**, **Scheduled** | Nothing runs yet | **Start now**, **Scheduling** |
| **On-going** | The injects run at their time; collectors and players answer the expectations | **Pause**, **Stop** |
| **Paused** | The injects wait | **Resume**, **Stop** |
| **Finished** | Every enabled inject ran or failed, and every expectation of those that ran is answered or expired | **Reset** |
| **Canceled** | Stopped by hand; the results collected so far are kept | **Reset** |

::screenshot{id=openaev-simulations-execution alt="The simulation Velvet Harbor crisis night On-going, with the user who launched it, Pause and Stop in its header, its three injects, one team, three persons, a media pressure and a challenge, and under Results the human response still at 0 % with one validation needed."}

Every action asks for a confirmation. A simulation does not finish when its last inject is sent: it stays **On-going** until each expectation is answered, or expires. By default, a prevention, detection, logging or vulnerability expectation expires 1 hour after its inject runs, and an expectation of people after 24 hours, set by `openaev.expectation.technical.expiration-time` and `openaev.expectation.human.expiration-time`. A prevention, a detection or a logging never expires before two polls of the collectors it expects: with the default hour, a collector that polls less often than every 30 minutes pushes its expiry back. See [When an expectation expires](/openaev/use/expectations/#when-an-expectation-expires) and the [configuration reference](/reference/openaev/configuration/#openaev-expectation).

An inject sent to its agents, or to an injector without agents, waits for its result for a limited time, then ends with **Timeout** traces. That wait is the **Execution threshold (minutes)** of the inject, set in the **Execution** section of its form. Left empty, it is the **Default execution threshold (minutes)** of its injector contract, else the **Inject execution threshold** of :menu[Settings > Parameters], 10 minutes by default. Give a long action, such as a network scan of a hundred hosts, a longer wait on its inject. The actions of a chained simulation do not time out this way while its run goes on. See [Time limits](/openaev/use/injects/status/#time-limits).

The **Execution** tab follows the run, with a menu on the right:

- **Overview**: the timeline of the injects, with a cursor on the current time, and the injects to come, running and done.
- **Mails**: the emails of the injects, sent and replied, as OpenAEV reads them from its mailbox over IMAP, by inject, player and team. IMAP is off by default; it is set in the [`openaev.mail` block](/reference/openaev/configuration/#openaev-mail). Its **Distribution view** charts these mails over time and by team, player and inject; see [Count the mails of a simulation](#count-the-mails-of-a-simulation).
- **Validations**: the expectations of people waiting for an evaluator. See [Validate expectations](/openaev/use/expectations/validation/).
- **Simulation logs**: notes the animation team writes during the run.

::screenshot{id=openaev-simulations-mails alt="The Mails menu of the Execution tab: the inject Call the crisis cell to the bridge, sent to three persons, with its five mails, the three sent and the two replies of the crisis cell."}

:::warning
**Reset** deletes the results of the simulation: inject statuses, expectations, lessons learned answers, and its files. On a chained simulation, it also deletes its run and all its actions. Its findings stay in :menu[Findings] with their dates, but leave its **Findings** tab until a new run finds them again. **Stop** keeps the results collected so far; on an [autonomous run](/openaev/use/attack-chaining/autonomous/), it also removes the injects that never started. To keep a run's results and run it again, launch a new simulation from the scenario instead.
:::

### Count the mails of a simulation

The **Distribution view** of the **Mails** menu counts the mails OpenAEV read for the simulation, sent and replied. **Distribution of mails by inject** gives each inject its own mails. **Distribution of mails by team** and **Sent mails over time by team** give each team the mails of the injects that target it; an inject sent to all teams counts for every team of the simulation. The bar charts show the ten teams, players or injects with the most mails. A chart with no mail to count shows greyed sample data.

::screenshot{id=openaev-simulations-mails-distribution alt="The Distribution view of the Mails menu of Velvet Harbor crisis night: the mails over time, and the five mails of the inject Call the crisis cell to the bridge, counted for the team Crisis cell and for the inject."}

## Read the results

The **Overview** tab has up to four parts:

- **Information**: the fields of the simulation and its scenario.
- **Results**: a gauge for each axis the injects expect, among **Prevention**, **Detection**, **Logging**, **Vulnerability** and **Human response**; greyed sample gauges until the simulation has an expectation. Each gauge reads its **Resilience**: the share of all its expectations that succeeded, pending ones included, so the figure rises while successes come in. Under the ring, the gauge counts its **Success**, **Partial**, **Failed** and **Pending** expectations, only those it has. The **Human response** gauge counts a partial answer as **Pending**. A gauge's color goes from red below 25 to green from 75, and stays grey while every expectation is pending.
- **Kill chain results**, when the injects carry attack patterns: the techniques of the injects on the matrix, colored by their results.
- **Injects results**, once the simulation has started: each inject with its targets and its results; click one to open its details, its execution traces and what each security platform saw. See [Inject results](/openaev/use/injects/results/).

Each expectation counts as **Success** when its score reaches the expected score, and **Pending** until it is answered. Below the expected score, an expectation of a team counts as **Failed**. Another one counts as **Failed** at 0 and **Partial** in between. Per axis, the results read:

| Axis | Success | Partial | Failed |
| --- | --- | --- | --- |
| **Prevention** | Prevented | Partially Prevented | Not Prevented |
| **Detection** | Detected | Partially Detected | Not Detected |
| **Logging** | Logged | Partially Logged | Not Logged |
| **Vulnerability** | Not vulnerable | Partially Vulnerable | Vulnerable |
| **Human response** | Successful | Partial | Failed |

A prevention, a detection or a logging that expires unanswered fails: a technique that no collector reported counts as not detected. Before you conclude that an attack went unseen, check on the inject that the collector of that security platform ran.

A prevention or a detection whose payload provably never ran on its target does not fail: no security platform had anything to block or to see. The payload never ran when its target received only closing traces in error, such as a payload that could not be sent before the inject's execution threshold, or when PowerShell refused the syntax of every command. OpenAEV closes the expectation as untested, with no result and no score, and its gauge counts it as **Pending**. A **Not Prevented** or **Not Detected** that a collector gave in the meantime is withdrawn, since the collector could not know whether the payload ran; an answer entered by a person is kept. A target that started the payload and then ended in error still fails, since the error may be your EDR stopping it. See [When a payload never ran on its target](/openaev/use/expectations/#when-a-payload-never-ran-on-its-target).

A prevention or a detection whose payload started too late to be observed is untested too: the payload started on its target after the expectation expired, or less than 20 minutes before, which leaves a collector no time to report it. For an expectation that lasts less than 40 minutes, that margin is half its duration. See [When a payload started too late to be seen](/openaev/use/expectations/#when-a-payload-started-too-late-to-be-seen).

A vulnerability expectation that expires reads **Not vulnerable** only when the test is proven to have run on its target. Otherwise it is closed as untested, with no result and no score, and the **Vulnerability** gauge keeps counting it as **Pending**; a successful run that reports later scores it. See [When a vulnerability test never completed](/openaev/use/expectations/#when-a-vulnerability-test-never-completed).

The other tabs complete the picture:

- **Injects**, in its **Distribution view**: charts of the injects and their expectations by type and by team. **Distribution of expected total score by inject type** draws one line per inject type, such as **Send individual mails**, with the score its results add up over time, technical injects included, each result counted once. Two charts score each team as a percentage: the bars of **Distribution of expectations by inject type (%)** give its **Percent of reached score**, and **Distribution of expected total score by team** draws that percentage over time. Both add up the scores of the team's expectations, into which the answers of its players roll up, and divide them by the expected score of all of them, answered or not.
- **Attack Path**, for a chained simulation: the endpoints the chain reached, what it found on each, and which finding triggered the next step. Its colors give the verdict of each action, from green for prevented, through yellow for **Logged only**, to red for **Not prevented, detected or logged**. Its **Export** menu downloads the results, the chokepoints or the graph for a report. See [Read how far a chained simulation got](/openaev/use/attack-chaining/attack-path-map/).
- **Findings**: what the injects found, such as open ports, credentials, vulnerabilities or weaknesses. Its **Sources** column shows the icons of the injectors that found each one, with their names on hover. See [Findings](/openaev/use/findings/).
- **Lessons learned**: the players' answers, when enabled. See [Lessons learned](/openaev/use/components/lessons/).
- **Graph**: the simulation as a graph, with its injects, the scenario it ran from and, for a chained simulation, the steps of its attack path from one asset to the next. See [Trace a simulation in the graph](#trace-a-simulation-in-the-graph).
- **Statistics**: the simulation's own dashboard, else the tenant's **Default simulation dashboard**. **Change dashboard** chooses another one; it shows when you can change the simulation and your role has **Access dashboards**. See [Choose where a dashboard opens](/openaev/use/dashboards/#choose-where-a-dashboard-opens).

**View in scenario** opens the scenario, whose overview compares the runs.

:::example[Read the weekly Velvet Harbor run on the front desks]
On Wednesday 11 February 2026 at 06:00, the scenario `Velvet Harbor replay` creates its weekly simulation: the email **Fake summit booking request** to the two front-desk teams, then three actions on the five front-desk workstations of Grand Meridian Hotels. It stays **On-going** until 06:50, when the last detection expectation of the Meridian EDR collector is answered, then reads **Finished**.

| Inject | Prevention | Detection |
| --- | --- | --- |
| PowerShell loader (T1059.001) | Prevented | Detected |
| Local guest records (T1005) | Prevented | Detected |
| HTTPS beacon (T1071.001) | Not Prevented | Detected |

The **Results** gauges read **Prevention** 67 and **Detection** 100. The validation engineer opens the HTTPS beacon inject: Meridian EDR raised an alert on the command and control traffic but let it through. They send the inject's details to the SOC, which adds a blocking rule; next Wednesday's run shows whether **Prevention** reaches 100.
:::

:::xtm-one[Explain a run with XTM One :ee[]]
With XTM One connected, **Ask Ariane** in the top bar reads the simulation you are on, as you. Ask it which techniques were not prevented and why, or to turn the run into a readout or a slide deck for the CISO, which you download as PDF or PowerPoint. See [XTM One in OpenAEV](/xtm-one/use/in-openaev/).
:::

## Trace a simulation in the graph

The **Graph** tab of a simulation draws the run as a graph: the simulation in the center, its injects around it, the scenario it ran from, and, for a chained simulation, an arrow from one asset to the next for each step of its attack path. The tab and the **Explore in graph** button show when your role has **Access assets**.

::screenshot{id=openaev-simulations-graph alt="The Graph tab of the chained simulation Velvet Harbor path - booking web front to database: the simulation linked to the scenario it ran from and to its actions, among them Discover the booking web front."}

- Select a node to open its panel: its type, its **Failed expectations** and **Findings** counts, **Open** to go to its page, and **Expand** to add what is linked to it. An inject expands to the assets and asset groups it targeted, the findings it produced and its simulation.
- **Expand by relation** adds one kind of neighbor only, and **Find a path from here** links two nodes.
- **Explore in graph**, the graph icon of the header, opens the same simulation on the full :menu[Graph] page. The header of the **Attack Path** tab has it too.

:::example[Follow the Velvet Harbor path from the web front to the database]
After the chained run `Velvet Harbor path - booking web front to database`, the validation engineer opens its **Graph** tab. The simulation sits between its scenario and its actions. The engineer selects the inject **Discover the booking web front** and clicks **Expand**: `booking-web-01`, its target, joins the graph with the findings the discovery produced, among them `10.20.8.15:5432`, the PostgreSQL port of `booking-db-01`. The panel of each node counts its **Failed expectations** and **Findings**, so the engineer sees where to look before opening the inject.
:::

## Find a simulation in the list

:menu[Simulations] lists every simulation of the tenant, those created by scenarios included, the most recently updated first. Each line gives its **Start time**, **Status**, **Target**, **Global score** and **Tags**, so the running ones and the latest scores show at a glance.

- Search by name, or filter on **Scenario**, **Status**, **Severity**, **Start date**, **Kill chain phase**, **Tags** or **Updated at**. A filter on **Scenario** lists the runs of one scenario. The list keeps your filters for your next visit.
- **Export this list** downloads the simulations shown as a CSV file.
- Tick simulations, then **Delete** to delete them at once, with **Delete assessment**. Deleting an **On-going** or **Paused** simulation stops it. Its findings stay in [Findings](/openaev/use/findings/), no longer linked to it.

## What's next

- [Share simulation results in a report](/openaev/use/simulations/reports/).
- [Validate expectations](/openaev/use/expectations/validation/), for the answers of people.
- [Check one attack technique with an atomic test](/openaev/use/atomic-testing/), to check a fix without the whole scenario.
- [Scenarios and simulations](/openaev/concepts/scenarios-simulations/), for the model behind them.
