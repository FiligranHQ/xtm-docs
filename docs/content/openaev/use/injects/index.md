---
title: Add injects to scenarios and simulations
description: Create the injects of a scenario or simulation from the Threat Arsenal, set when they run, whom or what they target and what they expect, then manage them in the Injects tab.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, exercise-planner]
owner: docs-openaev
last_reviewed: 2026-11-26
migrated_from:
  - openaev:/usage/inject-overview/
---

An inject is one action of a simulation: an email to a team, a command on endpoints, a network scan, a media article. Each one comes from an action of the Threat Arsenal, runs at a set delay after the start of the simulation, reaches its targets, and is scored by its expectations. This page adds injects to a scenario or a simulation and manages them in the **Injects** tab. To run a single inject on its own, use an [atomic test](/openaev/use/atomic-testing/). The ideas behind injects are in [Injects and expectations](/openaev/concepts/injects-expectations/).

::diagram{id=openaev-injects-anatomy}

## Before you start

- Your role has **Manage assessment**, or the right to manage the scenario or simulation.
- The action you need is in the Threat Arsenal, and its injector or executor is connected. See [The Threat Arsenal](/openaev/use/threat-arsenal/).
- The targets exist: teams and persons for injects to people, assets and asset groups for injects on endpoints, each with an [OpenAEV agent](/openaev/use/agents/). See [Targets](/openaev/use/targets/).

A scenario is the plan, and each simulation launched from it takes a copy of its injects. An inject you add to a simulation stays in that simulation; one you add to the scenario reaches the simulations launched afterwards. A scenario or simulation built with attack chaining, an Enterprise Edition feature, has no **Injects** tab: its actions are in **Logic**. See [Attack chaining](/openaev/use/attack-chaining/).

## Create an inject

:::steps

1. Open the scenario or the simulation, then its **Injects** tab, and click **Create**. The **Create a new inject** picker opens on the actions of the Threat Arsenal. It lists only the actions whose injector is registered in your tenant: an action without one would fail at launch, so it does not show.
2. Find the action: type in the search bar part of its name, of its payload's description, or a technique, by its ID (`T1555.003`) or its name (`Credentials from Web Browsers`), or a CVE ID. A parent technique also finds the actions of its sub-techniques: `Boot or Logon Autostart Execution`, like `T1547`, finds an action linked only to `T1547.001`. Or filter by **Domains**, **Platform**, **Status** or **Author**. Switch between **Grid view** and **List view** to compare **Attack patterns** and **Kill chain phase**.
3. Click the action's card. Its configuration form opens. When the action's payload has several installed versions, the card at the top of the form has a **Version** list: see [Choose the version of the payload an inject runs](#choose-the-version-of-the-payload-an-inject-runs).
4. Under **General**, give the inject a **Title**, and optionally a **Description** and **Tags**.
5. Under **Scheduling**, set the **Days**, **Hours** and **Minutes** after the start of the simulation when the inject runs. The total of the three cannot be negative: OpenAEV refuses the inject with the message `inject_depends_duration: The value must be positive`, and does not save it.
6. Under **Execution**, leave **Execution threshold (minutes)** on **Default**, or set how long this inject waits for its result: see [Set how long an inject waits for its result](#set-how-long-an-inject-waits-for-its-result).
7. Choose the targets. For an action on people, under **Targeted teams**, click **Modify target teams** and pick the teams, or turn on **All teams**. For an action on endpoints, pick the **Assets** or **Asset groups** under **Inject data**. A required field left empty does not block the creation: the inject is saved and shows **Missing content** until you fill it.
8. Under **Inject data**, fill in what the action needs: the subject and body of an email, the arguments of a command. The body of an email is a rich text field, where you can also color the text and its background. Click **Available variables**, then click a variable, such as the first name of each person, to copy it, and paste it in the field. The email editor may turn a pasted variable such as `${user.email}` into a link: OpenAEV removes the link inside the variable and replaces the variable as usual when it sends the email. An argument that takes a file is a list of the platform's [documents](/openaev/use/components/documents/): pick the file there. Some actions ask for asset groups or tags as an argument: pick them in their list. Asset groups picked there are a value passed to the action, not targets: OpenAEV computes no expectation on their assets. When the action signs in with an account or a cloud access, the form adds a field to pick it among your :menu[Credentials]: click **Update credentials**, or **Update credential** when the action takes only one, and pick it. The button shows when your role has **Access credentials**. A required credential left empty does not keep you from saving the inject: the field shows **Required** when you update it. See [Credentials are not targets](/openaev/use/targets/#credentials-are-not-targets). The reset button puts back the action's defaults. For a command that runs in `cmd`, an argument value cannot hold a double quote (`"`): see [When a command is refused](#when-a-command-is-refused).
9. Under **Inject expectations**, check the expectations the action proposes, and change or add some. See [Set the expectations of an inject](/openaev/use/expectations/management/).
10. Under **Inject documents**, attach files when the action sends them.
11. Click **Create**.

:::

The inject appears in the list with the status **Enabled** when all its mandatory fields are filled, **Missing content** otherwise. To add several actions at once, tick their cards in the picker and click **Add 2 injects**, or the number you selected: they are created with the action's defaults and show **Missing content** until you fill in their mandatory fields.

## Set how long an inject waits for its result

An inject of a scenario or a simulation waits a limited time for its result once it is sent: its execution threshold. Past it, each agent that did not report gets a **Timeout** trace. An inject sent to an injector without an agent, such as an Nmap scan of endpoints, traces each endpoint it sends with `Sent to the injector`: past the threshold, each endpoint the injector did not report on gets a **Timeout** trace of its own. An inject with neither agents nor endpoints gets one **Timeout** trace. Then OpenAEV computes the status of the inject. See [Agents that do not report](/openaev/use/injects/status/#agents-that-do-not-report). A **Timeout** can prove that the payload never ran on a target: a prevention or a detection already failed there, by a collector or at its expiration, is then closed as untested, see [When a payload never ran on its target](/openaev/use/expectations/#when-a-payload-never-ran-on-its-target). OpenAEV takes the first value set among:

1. The inject's own **Execution threshold (minutes)**, under **Execution** in its form.
2. The **Default execution threshold (minutes)** of its action's injector contract: see [Create your own actions from an injector's contracts](/openaev/use/injectors/#create-your-own-actions-from-an-injector-s-contracts).
3. The platform's **Inject execution threshold**, 10 minutes by default: see [Tune inject execution and agents](/openaev/administer/parameters/#tune-inject-execution-and-agents).

**Execution threshold (minutes)** takes a whole number from 1 to 1440. Out of that range, the form shows **The value must be between 1 and 1440**. Empty the field to come back to **Default**. A simulation launched from the scenario takes the value of each inject, and **Duplicate** copies it. An [atomic test](/openaev/use/atomic-testing/) has no such field: it follows its contract's default, then the platform's value.

Raise the value for an inject whose injector takes long to answer, such as an Nmap scan of a large network. It gives no more time to the OpenAEV implant that runs an action on an endpoint: the implant stops at the platform's **Inject execution threshold**, as set when the platform last started. An EDR executor, though, follows this inject's value: it stops trying to send the payload one minute before it. For a long action on endpoints, raise the platform's value too. Lower the value when you want a quicker verdict: an agent that does not report gets its **Timeout** sooner.

An inject does not wait for its threshold when the external injector that runs it, such as Nmap, restarts meanwhile: as soon as the injector registers again with its new start time, the inject ends in **Error**, with the trace `The injector <name> restarted at <time> while executing this inject: the execution was lost. Relaunch the inject.` An injector that does not send its start time leaves the inject to its threshold. See [How an injector gets its injects](/openaev/use/injectors/#how-an-injector-gets-its-injects).

:::example[An hour for the network scan, five minutes for the beacon]
Example CERT's platform keeps the **Inject execution threshold** of 10 minutes. In **Velvet Harbor replay**, the validation engineer adds a scan of the 300 hosts of Grand Meridian's front-desk network, from the Nmap injector. Under **Execution**, they set **Execution threshold (minutes)** to `60`: the scan gets an hour, and the other injects keep 10 minutes.

The **HTTPS beacon** calls the look-alike booking domain and gives up after 5 seconds. The engineer opens it with **Update** and sets `5`: a front-desk workstation that has not reported after 5 minutes gets its **Timeout** then, not after 10.
:::

::screenshot{id=openaev-injects-execution-threshold alt="The Execution section of the HTTPS beacon inject, between Scheduling and the targets: Execution threshold (minutes) set to 5, with the helper that says an empty field uses the injector contract default, then the platform setting."}

## Choose the version of the payload an inject runs

The Threat Arsenal keeps the versions of a payload: each version Filigran publishes in its catalogue, and, for a payload you created, a new version each time you save a change to its content. The **Create a new inject** picker lists an action once, at its latest installed version. An inject keeps the version it was created with: a newer version of the payload does not change it.

When the action's payload has several installed versions, the card of the action, at the top of the inject's form, shows a **Version** list, the newest first, such as `v1.1.0 · Latest version` then `v1.0.0`:

- When you create an inject, in a scenario or a simulation, pick an earlier version to run it instead of the latest. When the version you pick needs a field the previous one did not, and the field has no default value, the form warns **This version needs values for**, followed by the fields to fill.
- On an inject of a scenario that you can manage, **Update** opens **Update the inject** with the same list. Pick another version and click **Update**: the simulations launched afterwards run it. The form of an inject of a simulation has no **Version** list: the inject keeps its version.

A revoked version is not offered. The version the inject runs stays in the list even when it is revoked, marked **Revoked**, so that you can move the inject to another version. A revoked version does not run: the inject ends in **Error** with the trace `Payload revoked: <reason>`. See [A revoked payload version](/openaev/use/injects/status/#a-revoked-payload-version). To move at once every inject that runs a version, open the action in the Threat Arsenal: see [The Threat Arsenal](/openaev/use/threat-arsenal/).

:::example[Run both versions of the Velvet Harbor loader]
In **Velvet Harbor replay**, the `PowerShell loader` inject runs `v1.0.0` of **Velvet Harbor - booking attachment loader**. The validation engineer changes the command of that payload in the Threat Arsenal, to replay a variant of the loader: saving it makes `v1.1.0`, and `PowerShell loader` keeps `v1.0.0`.

To check that Meridian EDR stops both, the engineer clicks **Create** in the **Injects** tab and picks the same action, which the picker shows at `v1.1.0`. Its card reads `v1.1.0 · Latest version`: the engineer keeps it, names the inject `PowerShell loader variant`, schedules it at 20 minutes on **Front desk workstations**, and clicks **Create**. The next simulation of the scenario runs `v1.0.0` at 15 minutes and `v1.1.0` at 20 minutes on the front-desk workstations.
:::

## Manage the injects

The **Injects** tab lists the injects with their **Type**, **Title**, **Domains**, **Trigger** delay, **Platform(s)**, **Status** and **Tags**. Change the view with the buttons at its top: **List view** or **Interactive view**, a timeline where you can also chain injects. A simulation also has **Distribution view**: charts of the injects by type and by team, and of the scores of the expectations as they come in. The team charts read the expectations of this simulation only. A team's expected score is the sum of its team expectations: the expectations of its players roll up into them and are not counted again. **Distribution of injects by team** gives that total per team, and **Distribution of expected total score by team** draws, over time, the share of it the team reached. **Distribution of expected total score by inject type** counts every kind of inject: a team's result for an email, the result of each asset group or directly targeted asset for a command, each counted once.

The menu at the end of a line holds:

| Action | What it does |
| --- | --- |
| **Update** | Opens the inject's form, with its **Logical chains** tab. See [Run injects on conditions and move them between scenarios](/openaev/use/injects/chaining/) |
| **Duplicate** | Creates a copy |
| **Test** | Sends an email or SMS inject to you alone. See [Try email and SMS injects on yourself before a simulation](/openaev/use/injects/tests/) |
| **Exporter (JSON)** | Downloads the inject as a ZIP archive, to import it elsewhere |
| **Disable** / **Enable** | A disabled inject stays in the list, editable, and never runs |
| **Delete** | Deletes the inject |

Tick several injects to act on them together: the toolbar exports them, adds, replaces or removes their assets, asset groups or teams, tests them or deletes them. The **Import injects** button at the top of the list brings injects from an export, with **Import JSON**, or from a spreadsheet, with **XLS import (mapper)**. Both need only the right to manage the scenario or simulation: an XLS mapper is created in the settings, but any editor of the scenario or simulation can pick it. A file of the export that your tenant already holds, with the same content, is linked to the imported injects rather than added again. An export holds no asset group, so an imported inject comes with its asset group arguments empty: pick them again. An export past the platform's archive limits is refused with a message that names the limit, and nothing is imported: see [OpenAEV refuses an archive import with HTTP 400](/deploy/operate/troubleshoot/#openaev-refuses-an-archive-import-with-http-400). Each node imports 2 archives at once by default: one more is refused at once with `Too many archive imports are running`, and you import it again a moment later. See [Run injects on conditions and move them between scenarios](/openaev/use/injects/chaining/#reuse-injects-elsewhere) and [Import a timeline of injects from a spreadsheet](/openaev/use/scenarios/import/).

When the action of an inject changed in the Threat Arsenal after you created it, the header shows **Review expectations**. See [Set the expectations of an inject](/openaev/use/expectations/management/#realign-expectations-with-their-action).

### When a command is refused

OpenAEV passes the arguments of a command to the shell as variables, so that a value never changes the command itself. A `cmd` command cannot carry a double quote in such a value, so OpenAEV refuses to prepare it. The agent then gets an **Error** trace that starts with `Unable to prepare the command.` and names the argument, and its execution ends at once. It counts as a failure: when every agent is refused, the inject ends in **Error**. Remove the double quote from the argument, or use an action that runs in PowerShell. How the status of an inject is computed is in [Inject execution statuses](/openaev/use/injects/status/).

:::example[Replay Velvet Harbor against the front desks]
Example CERT builds the scenario **Velvet Harbor replay** for Grand Meridian Hotels, to check Meridian EDR and the Meridian email gateway against the techniques of the 9 January 2026 intrusion. The validation engineer adds, in the **Injects** tab:

| Title | Action searched in the picker | Scheduling | Targets |
| --- | --- | --- | --- |
| `Fake summit booking request` | An email action | 0 days, 0 hours, 0 minutes | **Targeted teams**: **Front desk France**, **Front desk Spain** |
| `PowerShell loader` | `T1059.001` | 0 days, 0 hours, 15 minutes | **Asset groups**: **Front desk workstations** |
| `Local guest records` | `T1005` | 0 days, 0 hours, 30 minutes | **Asset groups**: **Front desk workstations** |
| `HTTPS beacon` | `T1071.001` | 0 days, 0 hours, 45 minutes | **Asset groups**: **Front desk workstations** |

Each inject keeps the expectations its action proposes; for the three commands, Meridian EDR must prevent and detect them, and the actions also expect **Logging**, which OpenAEV measures only when a collector of the tenant answers logging. When the simulation runs, the email goes out at the start, then the three commands after 15, 30 and 45 minutes.
:::

::screenshot{id=openaev-injects-list alt="The Injects tab of Velvet Harbor replay: the email Fake summit booking request at 0 minutes, then the PowerShell loader, the local guest records and the HTTPS beacon at 15, 30 and 45 minutes, each with its domain and Enabled."}

## What's next

- [Read the result of an inject](/openaev/use/injects/results/).
- [Run injects on conditions and move them between scenarios](/openaev/use/injects/chaining/).
- [Set the expectations of an inject](/openaev/use/expectations/management/).
- [Inject execution statuses](/openaev/use/injects/status/).
