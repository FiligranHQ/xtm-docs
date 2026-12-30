---
title: Monitor and troubleshoot playbooks
description: Check that the OpenCTI playbooks of your team run, read their
  execution traces, and fix the most common reasons a playbook stops early or
  does not change data.
sidebar_position: 3
doc_type: how-to
products:
  - opencti
edition: ee
ee_adds: "You see what each automated run did, step by step, with the data every step produced."
personas: [cti-lead, cti-analyst, admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/playbook-creation/#monitor-playbook-activity
---

Once your team relies on a playbook, you need to know that it runs, and why when a report was not triaged as expected. The playbook list shows which playbooks run and how much work waits for them; the execution traces show what a playbook did on each run, step by step, with the data each step produced.

## Before you start

- Your platform has an Enterprise Edition license.
- Your role has the **Manage Playbooks** capability.

## Check that your playbooks run

Open :menu[Data > Processing > Automation]. For each playbook, the list shows:

- **Playbook running**: **Yes** while the playbook is started. A stopped playbook ignores every event, and does not catch up on them when you start it again.
- **Messages**: the number of bundles waiting in the playbook's queue, mostly what **Send for ingestion** handed to the platform's workers. It goes back to zero within seconds on a quiet platform. A number that keeps growing means the workers do not keep up: tell your administrator, and check that the playbook's filters are not wider than needed.

::screenshot{id=opencti-playbooks-list alt="The playbook list, with the Messages column at zero for every playbook and the Playbook running column showing Yes for the manual triage playbook and No for the others."}

Inside a playbook, the header repeats both: **Playbook is running** or **Playbook is stopped**, and the number of **messages in queue**.

## Read the execution traces

:::steps

1. Open the playbook in :menu[Data > Processing > Automation].
2. Click **Open last execution traces**, the icon next to the message counter, at the top right. The **Last execution traces** panel lists the runs in the order of their last recorded step, the oldest at the top and the latest at the bottom, each with its **Execution at** time and the number of **steps executed**.
3. Click a run to see its steps. A green icon marks a step that succeeded, a red icon a step that failed; each line gives its message and the time the step ended.
4. Click a step to open its **Raw data**: the error when the step failed. Otherwise the entry point, **Log data in standard output** and **Send for ingestion** show the whole bundle; every other step shows only the changes it made to the bundle it received, as JSON patch operations, or an empty list `[]` when it changed nothing.

:::

The panel keeps the last 20 runs of the playbook, for up to 90 days.

:::only{opencti=">=7.260811"}
A **Send to AI agent** step shows the whole bundle in its **Raw data** too.
:::

:::only{opencti=">=7.261215"}
A **Run XTM One flow** step shows in two times. While the flow runs, its line is green and reads *XTM One flow run … started, waiting for its end*, with no step after it. When XTM One reports the end of the run, or after 7 days, the same line changes: *… successfully executed in …*, and the next steps follow, or a red *… failed in …, the playbook goes on through unmodified*. Click the line: **Raw data** gives the reason of the failure.
:::

::screenshot{id=opencti-playbook-traces alt="The Last execution traces panel with one run expanded: three steps, from the manual entry point to Send for ingestion, each marked as successfully executed."}

## Fix common problems

| What you see | Likely cause | What to do |
| --- | --- | --- |
| A red step, its message ending in *fail execution in …* | The step failed and the run stopped there | Open its **Raw data** to read the error |
| The run ends on the step before an **Enrich through connector**, every step green, with no line for the connector | The connector failed on the element or skipped it, for example because it is outside its scope. The connector then never calls the playbook back, so the run stops there without a trace | Check the logs of the connector. Connectors skip or fail on elements outside their scope: filter them out before the step with **Reduce knowledge** |
| The run stops before the end, every step green | The step took an output with nothing attached: `no-match` of **Match knowledge**, `unmodified` of **Manipulate knowledge** or **Transform with AI agent** | Expected when the data did not match. If it should have matched, open the step's **Raw data** and compare it with the filters or actions |
| The run stops at an **Apply predefined rule** step, every step green | A rule only works on the main element, and leaves through `unmodified` when the main element is not of the type it handles, for example a container rule on an indicator, or when it found nothing to add | Put the rule right after an entry point that starts on the right entity type. To apply a rule to the objects a first rule added, do it in a second playbook, linked by a label |
| **Manage access restrictions** fails with *It should have at least one valid member with admin access* | None of the members it sets has the **can manage** access right, or none of the users behind them has the **Manage authorized members** capability | Give **can manage** to a group or a user who keeps managing the container, in addition to the dynamic members such as the assignees |
| The data does not change | Missing **Send for ingestion**, a wrong action, or a scope that excludes the elements | Check that the branch ends with **Send for ingestion**. In **Manipulate knowledge**, check the **Action type**, the **Field**, the value and the scope |
| Not sure which branch the bundle took | Several outputs look alike in the trace | Name each component after what it does, or temporarily add a **Manipulate knowledge** step on each branch that adds a distinctive label |
| The playbook never runs | It is stopped, or the entry point filters match nothing | Check that the header says **Playbook is running**, then loosen the filters |
| The playbook runs again and again on the same objects | Two playbooks change data the other listens to | Narrow the filters of one of them, for example on a label the other does not set. A playbook never reacts to its own changes |

:::only{opencti="<7.261215"}
In these versions, the rule **Resolve observables an indicator is based on (add in bundle)** of **Apply predefined rule** adds the indicator to the bundle again instead of its observables. Use **Resolve neighbors relations and entities (add in bundle)** instead: it adds the relationships and the neighbors of the main element, its observables included, which you narrow down in the next steps.
:::

:::only{opencti=">=7.261215"}
### When a Run XTM One flow step fails

A failed **Run XTM One flow** step does not stop the run: the bundle the step received goes on through `unmodified`. Open the step's **Raw data** for the reason.

| Reason in **Raw data** | What to do |
| --- | --- |
| *No flow is configured.* | Choose the flow in the **XTM One flow** list of the step. An empty list means that XTM One offers no active flow that starts from a connected platform, or cannot be reached |
| *XTM One is not configured.* | Tell your administrator: XTM One is no longer connected to the platform |
| *No XTM One identity to run the flow as.* | OpenCTI found no email address for the **Run as** user, nor for the platform's initial administrator it falls back to. Set **Run as** to yourself or to a service account with an email address, the one of its account in XTM One |
| *XTM One answered HTTP 404: Flow not found, not active, or not shared with you.* | The flow was deactivated or deleted in XTM One, or is not shared with the **Run as** account. Other refusals follow the form *XTM One answered HTTP …: …* with the reason XTM One gives |
| *XTM One could not be reached: …* | Tell your administrator, then let the next events run the playbook again |
| *The flow output is not a STIX bundle.* | The last step of the flow must return a STIX bundle: fix the flow in XTM One |
| *The flow run ended failed.* or *The flow run ended cancelled.* | Open the run in XTM One to see which step of the flow failed or who cancelled it. When the flow gives its own error, the reason is that error |
| *XTM One reported no end of the flow run in time.* | The run took more than 7 days. Check the flow in XTM One |

A line that still reads *started, waiting for its end* is a flow still running. When XTM One cannot call the platform back, OpenCTI asks it for the end 15 minutes after the start, then every 15 minutes, so the end can show up to 15 minutes late. Stopping the playbook or deleting the step before the end drops the result, while the flow goes on in XTM One.
:::

::::example[Find why hotel reports keep the NEW status]
The CTI team receives an alert for every new `hotel-sector` report from the playbook `Triage new hospitality reports`, but the reports keep the `NEW` status and have no assignee.

1. Open the playbook and click **Open last execution traces**. Pick the run of the last report, *Night-time exports from a hotel booking platform*.
2. The run lists three steps, all green: `Listen to new reports`, `Mark as in progress` and `Notify the CTI team`. Click `Mark as in progress`: its **Raw data** lists the changes the step made to the report, the JSON patch operations on its `workflow_id` and `assignee_ids` that set the `IN_PROGRESS` status and Ana Duval as assignee, by their ids. The change was made in the bundle.
3. No **Send for ingestion** step follows: the change was never written. On the canvas, `Mark as in progress` leads only to `Notify the CTI team`.
4. Use **Add a sibling node** on `Notify the CTI team` and choose **Send for ingestion**.

   :::only{opencti=">=7.261119"}
   The playbook is running, so it opened in view only: turn on **Edit mode** in its header first. **Add a sibling node** is in the menu of the step, behind its three dots.
   :::

The next report shows four steps in its run, and opens with the `IN_PROGRESS` status and Ana Duval as assignee.
::::

To see the full bundle on the server side, an administrator can add a temporary **Log data in standard output** step; it writes the bundle to the platform logs at the **Log level** you choose, shortened when it is large. The platform drops messages below its own log level, `info` by default: the step's default level, `debug`, never shows. xtm-docker sets the platform to log errors only: choose `error` there.

## When a playbook does not run on an entity

**Enroll in playbook** lists the running playbooks that can start on the entity when you open it. When **Trigger this playbook now** answers with an error, the playbook, the entity or the license changed in the meantime: someone stopped the playbook, changed its entry point or removed the label its filters look for, or the Enterprise Edition license ended. The run buttons of the panel stay disabled after the error: close the panel and open **Enroll in playbook** again before you retry.

:::only{opencti=">=7.261127"}
The message names the reason:

| Message | Reason | What to do |
| --- | --- | --- |
| *Playbook does not exist* | The playbook is stopped or deleted | Ask its author whether it should run again |
| *Playbook … does not allow manual enrollment* | Its entry point no longer accepts manual enrollment: its `canEnrollManually` switch is off | Use another playbook, or ask its author to turn the switch back on |
| *Playbook … cannot be run manually (its entry component is …)* | Its entry point was replaced by one that analysts cannot enroll in, such as **Query knowledge on a regular basis** | Use a playbook that starts with **Listen knowledge events** or **Available for manual enrollment / trigger** |
| *Entity does not match the entry filter of playbook …* | The entity no longer matches the filters of the entry point, for example after its label was removed | Check the entity against the filters of the entry point |
| *Playbook … cannot be run manually: Enterprise Edition is not enabled* | The platform has no Enterprise Edition license anymore | Tell your administrator |

For example, Ana opens **Enroll in playbook** on the report *Night-time exports from a hotel booking platform* while a colleague removes its `hotel-sector` label. Her click on `Triage new hospitality reports` answers *Entity does not match the entry filter of playbook Triage new hospitality reports*: she adds the label back, then enrolls the report again.
:::

:::only{opencti="<7.261127"}
The message is always *Playbook does not exist for this entity*, whatever the reason.
:::

## What's next

- [Create a playbook](/opencti/use/automate/playbooks/create/) to review the build steps.
- [Playbook components reference](/reference/opencti/playbook-components/) for the outputs of each component.
