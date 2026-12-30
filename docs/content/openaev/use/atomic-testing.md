---
title: Check one attack technique with an atomic test
description: Run a single action of the Threat Arsenal on chosen endpoints, read at once whether it was prevented and detected, and replay it on a schedule to check that a defense keeps working.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, soc-analyst]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/atomic/
---

An atomic test runs one action, such as a PowerShell payload or a phishing email, on the targets you pick, and scores it alone: was it prevented, was it detected, was it logged. It answers a precise question in minutes, without a scenario: does the new EDR rule block this technique, does this payload work before I add it to a scenario. Scheduled, it replays the same action every day or week, so you know when a defense stops working. To replay a whole attack, build a scenario instead: see [Build a scenario that replays an attack](/openaev/use/scenarios/build/).

::diagram{id=openaev-atomic-testing-flow}

## Before you start

- Your role has **Manage assessment** to create an atomic test, and **Launch assessment** to launch, relaunch or stop it. Scheduling it takes both: **Manage assessment** shows **Scheduling**, and **Launch assessment** saves the schedule. **Delete assessment** deletes it.
- The action exists in the Threat Arsenal: see [Threat arsenal](/openaev/use/threat-arsenal/).
- The endpoints run an OpenAEV agent or another executor, and a collector reads the security tool to measure. See [OpenAEV agents](/openaev/use/agents/) and [Collectors](/openaev/use/collectors/).

## Create and launch an atomic test

:::steps

1. Open :menu[Atomic testings] and click **Create**. The **Create a new atomic test** page lists the actions an atomic test can run. An action whose injector is not registered in your tenant is not listed, since it would fail at launch.
2. Find the action: filter on the left by **Domains**, **Platform**, kill chain phase or author, or search by name or MITRE ATT&CK ID. **Grid view** and **List view** switch the display.
3. Click the action. A panel opens with its **Title**, filled with the action's name.
4. Fill in the targets and the content: the endpoints or asset groups for an action on endpoints, the **Targeted teams** for an email, and the **Inject data** the action needs, such as a command argument. When the action signs in with an account or a cloud access, the panel adds a field to pick it among your :menu[Credentials]: see [Credentials are not targets](/openaev/use/targets/#credentials-are-not-targets).
5. Under **Inject expectations**, keep the expectations to score, such as prevention, detection and logging.
6. Click **Create**. The atomic test opens.
7. Click **Launch now**, then **Confirm** in the dialog. The action runs at once.

:::

When the action is not ready, for example when a required field is empty, **Configure** shows instead of **Launch now**: it opens the panel to complete it. In the panel, a required field that takes several values, such as a list to pick from, reads **Required** while nothing is picked. OpenAEV refuses as well to launch or relaunch a test whose required field is empty, such as one created through the API: the error names the empty fields.

An atomic test runs only an action made for atomic testing, the ones the **Create a new atomic test** page lists. OpenAEV refuses to create, update, launch or relaunch a test on another action, such as one created through the API with an action meant for scenarios only, with the error **This injector contract cannot be used for an atomic testing**.

An expectation you removed under **Inject expectations** comes back with **Add expectations**. When the action declares several expectations of one type, such as the three steps of a phishing action, all **Manual**, the list offers each one by its type and name, such as **Manual - Link not clicked**, and the step takes back its place in the order of the results.

::screenshot{id=openaev-atomic-testing-create alt="The Create a new atomic test page: the actions of the Threat Arsenal to pick from, with the filters by domain and platform."}

## Test another version of the payload

The Threat Arsenal keeps the versions of a payload, such as each version Filigran publishes in its catalogue. The **Create a new atomic test** page lists an action once, at its latest installed version. When its payload has other installed versions, the panel of step 3 shows a **Version** list at the top, on the card of the action: the newest first, such as `v3 · Latest version`. Pick an earlier one to test it, for example to check whether your EDR blocks both versions of a loader. A revoked version is not offered. When the version you pick needs a field the previous one did not, and the field has no default value, the panel warns **This version needs values for**, followed by the fields to fill.

On a test you can manage, **Update**, in the menu of the header, offers the same **Version** list. The version the test runs stays in it even when it is revoked, marked **Revoked**, so that you can move the test to another version. See [Build the actions of your threat arsenal](/openaev/use/threat-arsenal/).

## Stop a running atomic test

While the test is **Queued**, **Pending** or **On-going**, you can stop it, for example when you launched it on the wrong endpoints.

:::steps

1. In the header of the atomic test, click **Stop execution**.
2. Read the warning and click **Stop execution** again to confirm.

:::

The agents no longer receive the jobs still waiting for them, and the test ends with the status **Error**. A command an agent already started is not interrupted: it runs to its end. The **Execution details** tab keeps an **Interrupted** trace that names who stopped it: `Atomic testing stopped by <name>.`, with the user's email when their first or last name is empty. A test that ended meanwhile can no longer be stopped: OpenAEV tells you so with an error.

## Read the result

The **Overview** tab scores the test like a simulation: a gauge per axis, and each target with its results. The test is done when every expectation is answered or has expired: 1 hour by default for detection, prevention and logging, as [When an expectation expires](/openaev/use/expectations/#when-an-expectation-expires) explains. See [Read the results](/openaev/use/simulations/#read-the-results).

A **Logging** score shows when the test has logging expectations. Logging checks whether a security platform recorded the action on the endpoint, even without raising an alert: the score reads **Logged**, **Partially Logged** or **Not Logged**. A logging expectation needs a collector of your tenant able to answer it for the security platforms it expects. Without one, OpenAEV creates no logging expectation at all, while a prevention or a detection without a collector fails at once.

A prevention or a detection does not fail on a target where the payload never ran, or ran too late to be seen. OpenAEV closes it as untested instead of **Not Prevented** or **Not Detected**: it gets no score, and its asset group counts only the tested endpoints. The payload never ran when no security platform reported it prevented or detected, and one of these holds:

- The target received only errors that end its run, without a start, such as an agent that never picked up the job before the threshold.
- An action that runs without an agent, such as a scan, stopped on a failed prerequisite on that target, without any success.
- PowerShell refused the syntax of every command of the payload, so no line of it ran.

A **Not Detected** or **Not Prevented** that a collector reported counts for nothing then: a collector answers without knowing whether the payload ran. When the proof comes after that answer, such as the error that ends the target's run or its timeout, OpenAEV takes the failure back and closes the expectation as untested. A result a user entered by hand is kept.

The payload ran too late when it started on the target less than 20 minutes before the expectation expired, or in the second half of a window shorter than 40 minutes: the security platforms had no time to report it. With the default hour, when a payload starts more than 40 minutes after the launch and no security platform answered by the expiration, the expectation closes as untested, with the result `Untested: ran too late`.

A payload that started in time and was then stopped, by the EDR for example, still fails when nothing answers.

An atomic test waits a limited time for its agents to report, its execution threshold. The atomic test form has no field for it, unlike an inject of a scenario. The test follows the **Default execution threshold (minutes)** of its action's injector contract, when the contract sets one, else the platform's **Inject execution threshold**, 10 minutes by default. Past it, each agent that did not report gets a **Timeout** trace, and the test takes its final status. An action that runs without an agent, such as an Nmap scan of endpoints, traces each endpoint it sends to the injector with `Sent to the injector`: past the threshold, each endpoint the injector did not report on gets a **Timeout** trace of its own. When an external injector, such as Nmap, restarts while it runs the test, OpenAEV does not wait for the threshold: as soon as the restarted injector registers again, the test ends in **Error** with the trace `The injector <name> restarted at <time> while executing this inject: the execution was lost. Relaunch the inject.` To give a long action more time, such as an Nmap scan of a large network, run it as an inject of a scenario and set its **Execution threshold (minutes)**. See [Time limits](/openaev/use/injects/status/#time-limits).

A revoked payload version does not run. When the version the test runs is revoked, by Filigran or by a user with **Revoke threat arsenal**, the test ends in **Error** with the trace `Payload revoked: <reason>`, such as `Payload revoked: Revoked by Filigran`. An agent that picks up the job after the revocation gets the same trace instead of the payload. Choose another version with **Update**, as [Test another version of the payload](#test-another-version-of-the-payload) shows, then relaunch.

The header of the test names who ran it, **Launched by**, next to the start date, the end date and the duration of the run.

::screenshot{id=openaev-atomic-testing-booking-db alt="The atomic test Booking database export on booking-db-01: Prevented and Detected by Meridian EDR, its status Error because the EDR killed the payload as it ran, with who launched it, its start and end dates and its duration."}

The **Targets** pane lists what the action aimed at, one tab per kind: **Asset groups**, **Teams**, **Assets**, **Persons**, **Agents**, and **Manual targets**. Click a target to read its expectations in **Results by target**. An action that aims at no target, such as an HTTP request, has nothing to list per target: the **Targets** pane reads **This inject has no target. Its results are in the Execution details tab.** Read its traces there.

In **Results by target**, the answer of a security platform that prevented, detected or logged the action gives the number of its alerts, in the **Alerts** column, or for a logging expectation, of its log events, in the **Log events** column. Click the number to read them: its tooltip reads **Show alerts** or **Show log events**. When the collector found more than it sent, the number ends with a plus sign, such as `25+`, and the list holds only what it sent. A target an injector reaches without an agent, such as an endpoint that Nmap or NetExec scans, shows its number and its list too.

A network scan such as Nmap or Nuclei can aim at addresses typed by hand instead of assets: **Type of targets** set to **Manual**, and the IP addresses, subnets or hostnames in **Manual targets (comma-separated)**. The **Manual targets** tab lists each of them once, in the order typed. A manual target carries no expectation and no execution trace of its own, since the scan reports for all of them at once: read what it found in the **Findings** tab.

- **Execution details**: the start date, end date and duration of the run, and the traces of the whole inject. The expectations of each target are in **Results by target**, with the command run on an endpoint and its output under **Execution** and **Terminal view**.
- **Action details**: the payload that ran, for a payload action.
- **Findings**: what the action found, such as open ports or credentials, one line per value and asset: its **Asset**, its **Sources**, and when it was **First seen** and **Last seen** there, by this test or another inject. **Sources** shows the icon of each injector that found it, with its name on hover, and the filters can keep the findings of one injector. The most recently seen come first by default. A port open on two endpoints makes two lines.
- **Remediations**: the detection rules that would catch the action, for a payload action. It requires the Enterprise Edition.

:menu[Atomic testings] lists every test with its **Execution status**, its **Target** and its **Global score**, to see at a glance which techniques your tools handle.

## Relaunch it or run it on a schedule

- **Relaunch now** runs it again. The new run replaces the previous one: its results are deleted, but the findings it produced are kept, no longer linked to the test, and the **Findings** tab lists only what the new run finds. When the expectations of the test no longer match those its action proposes now, in their type, validation mode or expected security platforms, because the action changed in the Threat Arsenal or because you changed or removed them, and you can manage the test, the dialog shows **Realign expectations to the current action before relaunching**, ticked by default. Untick it to keep the expectations you customized.
- **Scheduling** opens the same dialog as for a scenario: **Once**, **Hourly**, **Daily**, **Weekly** or **Monthly**, a **Start date** and an **End date (optional)**. The header then reads **Scheduled**, and **Stop** removes the schedule. **Scheduled by** names who saved the schedule, and each scheduled run is **Launched by** them. OpenAEV launches the test a minute before each time, unless the previous run is still **Queued** or **Pending**: waiting to start, or waiting for the reports of its agents.

To schedule a test through the API, give its recurrence as a Spring cron of six fields, seconds first, read in UTC, such as `0 0 2 * * *`, or as an ISO 8601 period such as `P1D`. OpenAEV refuses another expression, such as a five-field Unix cron, with an error that names these two forms.

Each scheduled run replaces the results of the one before. To keep the history of a technique's results, run it in a scheduled scenario instead: each simulation keeps its own results.

The menu of the header also offers **Update**, **Duplicate**, the JSON export and **Delete**. Deleting a test keeps the findings it produced, no longer linked to it. **Import JSON**, at the top of :menu[Atomic testings], imports an exported test.

:::example[Check every night that Meridian EDR blocks the Velvet Harbor loader]
After the night of 9 January 2026, the SOC of Grand Meridian Hotels added a Meridian EDR rule against the PowerShell loader Velvet Harbor ran on a front-desk workstation. The validation engineer wants to know the night that rule stops working.

| Field | Value |
| --- | --- |
| Action | **Velvet Harbor - booking attachment loader**, the PowerShell (T1059.001) action of the Threat Arsenal that replays the loader |
| **Title** | `Velvet Harbor loader on the front desks` |
| Asset groups | `Front desk workstations` |
| **Inject expectations** | Prevention and detection: the rule blocks and alerts, so remove logging |
| **Scheduling** | **Daily**, **Time** 03:00, from 15 January 2026 |

The first run reads **Prevention** 100 and **Detection** 100. On the morning a Meridian EDR update reverts the rule, the **Overview** shows **Not Prevented** on the workstations it reached, and the SOC knows before an attacker does.
:::

:::xtm-one[Get a detection rule for what was missed]
With the Enterprise Edition, the **Remediations** tab of a payload action offers **Generate with AI** when XTM One is connected: an XTM One agent writes a detection rule for the action, for the security platforms that support it. Review it before you deploy it. See [XTM One in OpenAEV](/xtm-one/use/in-openaev/).
:::

## What's next

- [Build a scenario that replays an attack](/openaev/use/scenarios/build/), to add the action to a whole attack.
- [Inject results](/openaev/use/injects/results/), for every part of a result.
- [Share simulation results in a report](/openaev/use/simulations/reports/), with **Atomic testing** as the subject.
