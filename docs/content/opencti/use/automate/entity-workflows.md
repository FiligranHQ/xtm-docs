---
title: Track the progress of reports and cases
description: Track the progress of reports, cases and other OpenCTI entities with statuses and workflows, and assign the people responsible for them.
sidebar_position: 5
doc_type: how-to
products:
  - opencti
personas: [cti-lead, cti-analyst, admin]
owner: docs-opencti
last_reviewed: 2026-12-10
migrated_from:
  - opencti:/usage/workflows/
---

::::only{opencti="<7.261210"}
An entity workflow gives an entity type a list of statuses, such as `NEW`, `IN_PROGRESS`, `ANALYZED` and `CLOSED`, so your team sees where each report, case or other entity stands. Together with assignees and participants, it tells everyone who works on what. This page shows how to set up the statuses of an entity type, use them day to day, and get notified of what you are assigned.

For drafts, which follow a stricter workflow with transitions and actions, see [Approve drafts step by step](/opencti/use/automate/draft-workflow/).

## How statuses work

- Each status of an entity type reuses a **status template**, a name and a color defined once in :menu[Settings > Taxonomies > Status templates]. The same template can serve several entity types, so `IN_PROGRESS` means the same everywhere.
- The **Order** of the statuses sets the order in which users see them. Users can move an entity to any status of its type: the order is not enforced.
- An entity type has a workflow as soon as it has one status. Its entities then show a **Processing status** in their overview, and a **Status** field in their edition form.
- Reports come with four statuses on a new platform: `NEW`, `IN_PROGRESS`, `ANALYZED` and `CLOSED`. Other types have none until you add them.

Workflows exist for domain objects, such as reports, cases, malware or intrusion sets, and for relationships and sightings.

## Before you start

- Your role has the **Manage customization** capability to set up the statuses of an entity type.
- To create or rename status templates, your role has the **Manage status templates** capability.

## Set up the statuses of an entity type

:::steps

1. Check that the status templates you need exist in :menu[Settings > Taxonomies > Status templates], and create the missing ones with a name and a color.
2. Open :menu[Settings > Customization > Entity types] and choose the entity type, for example **Incident response**.
3. On the **Workflow** tab, click the edit button of the **Workflow** card. The **Workflow of** panel lists the current statuses.

   ::screenshot{id=opencti-entity-workflows-statuses alt="The Workflow of Report panel lists the NEW, IN_PROGRESS, ANALYZED and CLOSED statuses in order, with the button to create a status."}

4. Click the create button to open **Create a status**, choose a status template and set its **Order**. Repeat for each status.
5. To change or remove a status, open the menu on its line.

:::

:::example[Add a peer review step to reports]
The CTI team of Grand Meridian Hotels wants a second analyst to read every report before it is marked as analyzed.

1. In :menu[Settings > Taxonomies > Status templates], check that `IN_REVIEW` exists, or create it with the **Color** `#ff9800`.
2. In :menu[Settings > Customization > Entity types], choose **Report**, then edit the **Workflow** card.
3. In **Create a status**, choose `IN_REVIEW` and set **Order** to `3`.
4. Open the menu of `ANALYZED` and choose **Update**: set **Order** to `4`. Do the same for `CLOSED` with `5`.

Reports now show `NEW`, `IN_PROGRESS`, `IN_REVIEW`, `ANALYZED` and `CLOSED`, in that order. When Ana Duval finishes the report *Night-time exports from a hotel booking platform*, she sets its **Status** to `IN_REVIEW` and adds Leo Martin to its **Participants**. Leo Martin is notified, reads the report, and sets it to `ANALYZED`. The order guides users: nothing stops someone from moving a report from `IN_PROGRESS` straight to `ANALYZED`. For a step nobody can skip, use the [draft workflow](/opencti/use/automate/draft-workflow/).
:::

::::

::::only{opencti=">=7.261210"}
An entity workflow gives an entity type statuses, such as `NEW`, `IN_PROGRESS` and `CLOSED`, and the transitions that move an entity from one status to the next, so your team sees where each report, case or other entity stands and follows the steps you planned. Together with assignees and participants, it tells everyone who works on what. This page shows how to design and publish the workflow of an entity type, move entities through it day to day, and get notified of what you are assigned.

Drafts follow a workflow of their own, with an action that sends their content to the knowledge base: see [Approve drafts step by step](/opencti/use/automate/draft-workflow/).

## How workflows work

- A **status** reuses a **status template**, a name and a color defined once in :menu[Settings > Taxonomies > Status templates]. The same template can serve several entity types, so `IN_PROGRESS` means the same everywhere.
- A **transition** links two statuses and carries the name users click, such as `Submit for review`. An entity moves from one status to another only through a transition, so nobody skips a step you did not plan. Only users with the **Bypass all capabilities** capability can set any status.
- The starting status is the status of every new entity of the type, unless the entity arrives with another status of the workflow, from a connector, the API or a synchronization. It is the one status no transition leads to, unless a loop leads back to it.
- You edit a draft of the workflow. Entities follow the published version until you click **Publish** again.
- Once a workflow is published, the **Processing status** of each entity shows its status and the transitions it can take, and the **Status** field of its edition form is read-only.

| Feature | Edition |
| --- | --- |
| Statuses, transitions and closing reasons | Community and Enterprise |
| Conditions, comments, organization sharing and authorized members actions | :ee[] |

A type without a published workflow keeps its legacy statuses, the statuses of versions before 7.261210: users pick any of them in the **Status** field, in any order, and OpenCTI no longer offers to add or change them. On a new platform, reports have the legacy statuses `NEW`, `IN_PROGRESS`, `ANALYZED` and `CLOSED`, requests for information have the `NEW`, `APPROVED` and `DECLINED` statuses of their request access workflow, and other types have no status until you design their workflow. How an upgrade, or the **Migrate statuses** button, turns legacy statuses into a workflow is in [Turn legacy statuses into a workflow](/opencti/configure/entities/#turn-legacy-statuses-into-a-workflow).

Workflows exist for domain objects, such as reports, cases, malware or intrusion sets. Relationships and sightings keep their legacy statuses.

## Before you start

- Your role has the **Manage customization** capability to design and publish the workflow of an entity type.
- To create or rename status templates, your role has the **Manage status templates** capability.
- To move an entity through its workflow, users need the **Create / Update knowledge** capability, the right to edit that entity, and a maximum confidence level at least that of the entity. Transitions are not available inside a draft.

## Design the workflow of an entity type

:::steps

1. Check that the status templates you need exist in :menu[Settings > Taxonomies > Status templates], and create the missing ones with a name and a color.
2. Open :menu[Settings > Customization > Entity types], choose the entity type, for example **Incident response**, then the **Workflow** tab. A type without a workflow invites you to add a first status.
3. Click **Add Status**, choose the status template every new entity starts in, and click **Add**.
4. To add the next step, click the box under a status and choose a template: OpenCTI adds the status and a transition from the previous one. To link two existing statuses, drag an arrow from the status where the transition starts to the status where it ends.
5. Click each transition and give it a **Transition name** that users read on the button, for example `Start investigation`. Click **Update**.

   ::screenshot{id=opencti-entity-workflows-editor alt="The Workflow tab of the Incident response type shows the NEW, IN_PROGRESS, IN_REVIEW and CLOSED statuses linked by named transitions, with the Publish button."}

6. Click **Publish**.

:::

Changes save as you go. The order of the statuses follows the transitions: there is no order to set. The canvas works as for drafts, see [Design the workflow](/opencti/use/automate/draft-workflow/#design-the-workflow).

:::only{opencti=">=7.261223"}
To design a workflow of many statuses, click **Set full screen** at the bottom right of the canvas, beside the zoom buttons and **Fit view**: the editor covers the window, and **Leave full screen** or the Escape key brings it back. On a request for information, the **Global** and **Request access** buttons, which switch between its two workflows, are hidden in full screen: leave it to switch.
:::

## Set what a transition asks for

Click a transition to set what users give when they trigger it.

**Closing reason.** On a transition into a final status, a status no transition leaves, turn on **Enable closing reason** to prompt users for the reason they close the entity, and **Required** to make it mandatory, except for users whose role has the **Bypass mandatory fields** capability. Users pick the reason from the closing reason vocabulary: `true-positive`, `false-positive`, `duplicate`, `indeterminate` or `other`. The entity then shows its **Closing reason** under its status. This setting exists for domain objects and works in Community Edition.

**Conditions, comments and actions** :ee[]. A transition can also show only to some users with **Conditions**, ask for a comment with **Enable comment**, share or unshare the entity with organizations, and change its authorized members; a status can run actions under **On enter actions** and **On exit actions**. These settings work as for drafts: see [Restrict and automate transitions](/opencti/use/automate/draft-workflow/#restrict-and-automate-transitions). Authorized members actions exist only for the types that have authorized members, such as reports, groupings, notes, cases and organizations.

## Publish the workflow

The **Publish** button reads **Published**, in green, when entities follow the version you see. It turns orange when you have changes to publish, and red when the workflow has errors: click it to see them. A workflow can be published when:

- it has exactly one starting status, and every status can be reached from it through transitions;
- every transition has a source and a target, and two transitions that leave the same status have different names;
- closing reasons are only on transitions into a final status;
- every condition is a filter OpenCTI can evaluate, and authorized members actions are only on types that have authorized members;
- on a request for information, the request access workflow has its **Approved** and **Declined** statuses, as [Let users request access](/opencti/administer/request-access/) describes;
- it keeps every status that entities of the type currently have, in the knowledge base or inside a draft. To remove such a status, first move those entities to another status.

:::only{opencti=">=7.261224"}
Your changes save even when they remove a status that thousands of entities still have. Click **Publish** to see what still uses it: OpenCTI checks the entities again, and the error names the status and lists the objects that still hold it, by type and identifier.
:::

:::only{opencti=">=7.261223"}
A status you add to a saved workflow without any transition does not become its starting status, even when every status of the workflow is reached by a transition, as in a review loop. The errors of the **Publish** button name that status until you connect it or delete it.
:::

Once the workflow is published, a new entity of the type starts in the starting status. An entity created before keeps its status when that status is in the workflow. Otherwise its **Processing status** shows the starting status until someone moves it, with **Status out of sync with the workflow** when its old status is not in the workflow.

To undo your unpublished changes, open **More workflow options** and choose **Restore published version**. **Reset workflow** starts again from an empty canvas, and entities keep following the published version.

:::example[Make incident responses go through review before they close]
The CTI team of Grand Meridian Hotels wants every incident response to be reviewed before it closes, with the reason it closes.

1. In :menu[Settings > Taxonomies > Status templates], check that `NEW`, `IN_PROGRESS`, `IN_REVIEW` and `CLOSED` exist.
2. In :menu[Settings > Customization > Entity types], choose **Incident response**, then the **Workflow** tab. Add `NEW` as the starting status, then `IN_PROGRESS`, `IN_REVIEW` and `CLOSED`, with these transitions:

   | Transition name | From | To | Settings |
   | --- | --- | --- | --- |
   | `Start investigation` | `NEW` | `IN_PROGRESS` | None |
   | `Submit for review` | `IN_PROGRESS` | `IN_REVIEW` | None |
   | `Back to investigation` | `IN_REVIEW` | `IN_PROGRESS` | **Enable comment** and **Required** on :ee[] |
   | `Close` | `IN_REVIEW` | `CLOSED` | **Enable closing reason** and **Required** on |

3. Click **Publish**.

Ana Duval opens the incident response *Booking system intrusion at a hotel chain* and clicks `Start investigation`. When her analysis is done, she clicks `Submit for review` and adds Leo Martin to its **Participants**. Leo Martin is notified and reads the case. He either sends it back with a comment, or clicks `Close` and picks `true-positive`. Only a user with **Bypass all capabilities** can close a case that was not reviewed.
:::

## Move an entity through its workflow

:::steps

1. Open an entity of a type that has a published workflow. Its **Processing status**, in the overview, shows its current status.
2. Click the transition button, or **Next status** when several transitions are available: in that menu, a transition that runs actions shows how many it requires.
3. If the transition asks for it, fill **Comment**, choose a **Closing reason** or the organizations to share with, and click **Confirm**.

:::

A transition that runs actions in the background shows as pending, with a progress counter, until they finish. If an action fails, the **Processing status** reports **Transition failed**; a user with the **Bypass all capabilities** capability clicks **Clear** to release the entity. **View last comment** shows the comment of the last transition.

Users with the **Bypass all capabilities** capability can also choose any status in the **Processing status**. When the statuses have actions, the **Update status** dialog lets them run these actions, with **Apply actions**, or skip them, with **Update status only**.

To move many entities of one type at once, select them in a list and use **Workflow transition** in the **Update** action of the toolbar. See [Change many objects at once](/opencti/use/automate/background-tasks/#run-a-bulk-action).

::::

:::only{opencti=">=7.261030"}
The **Entity status sync** switch, on the **Workflow** tab of the entity type, decides what happens to the status of entities that arrive through a stream synchronization from another OpenCTI instance, for example from a partner CERT. On, OpenCTI gives them the local status of the same name, such as `IN_PROGRESS`; off, which is the default, it keeps the reference of the remote status, which matches no local status. The switch is set per entity type, and is grayed out for the types it does not apply to.
:::

Requests for information of the request access type follow their own workflow, with the statuses to apply when a request is approved or declined. See [Let users request access](/opencti/administer/request-access/).

## Use statuses and assignments

::::only{opencti="<7.261210"}
:::steps

1. Open an entity of a type that has a workflow and click **Update**.
2. Choose its new **Status**.
3. Set its **Assignees**, the people responsible for it, and its **Participants**, the people who contribute. These attributes exist on reports, cases, tasks and other entities that people work on.

:::
::::

:::only{opencti=">=7.261210"}
Click **Update** on an entity to set its **Assignees**, the people responsible for it, and its **Participants**, the people who contribute. These attributes exist on reports, cases, tasks and other entities that people work on. For a type without a published workflow, the same form sets its **Status**; with a published workflow, the field is read-only and the entity moves through its **Processing status**.
:::

To follow the work of the team, filter lists by **Status**, **Assignees** or **Participants**, or build a [dashboard](/opencti/use/dashboards/) with the same filters.

Administrators can make **Assignees** or **Participants** mandatory, or give them a default value, in the **Attributes** tab of the entity type. See [Customize entity types](/opencti/configure/entities/).

## Get notified of assignments

OpenCTI notifies you, through the **Personal notifiers** of your profile, when you become an assignee or a participant of an object, and then of every change to that object, status changes included, as long as you stay on it. You need no trigger for that.

:::only{opencti=">=7.260811"}
An administrator can turn these automatic notifications off for the whole platform with **Automatically notify users when they are assigned as participant or assignee**, in :menu[Settings > Customization > Notifiers]. Users then need a live trigger on **Modification** with a filter on **Assignees** to be told.
:::

To follow the status of objects you are not assigned to, create a live trigger on **Modification** with a filter on **Status**, or subscribe to the entity. See [Get alerted when knowledge changes](/opencti/use/automate/notifications/).

## For administrators

Every change to an entity, a status change included, takes a lock on it, so that two users, or a user and a playbook, cannot change it at the same time. A change that cannot get the lock is retried, then fails. By default it is retried 100 times, every 250 milliseconds give or take up to 100 milliseconds at random, so a change waits about 25 seconds, 35 at most. These defaults suit almost every platform. Change them only when users report failed updates under heavy automation: the retry count, delay and jitter are the concurrency keys of [Technical customization](/reference/opencti/configuration/#technical-customization) in the configuration reference.

:::only{opencti=">=7.261030"}
The same section holds `workflow:disable_read_repair` (`WORKFLOW__DISABLE_READ_REPAIR`), `false` by default. It applies to the objects that follow a published workflow, such as drafts with the [draft workflow](/opencti/use/automate/draft-workflow/): when the status an object shows differs from its position in the workflow, for example after an interrupted transition, OpenCTI corrects the status the next time someone opens the object, at most once every five seconds per object on each platform node, and not while a transition or a synchronization is writing its status. With `true`, OpenCTI no longer corrects it: an object whose status diverged keeps showing that status, and users may act on a stage the object has left. Keep the default, and turn it off only for the time you examine an object whose status keeps changing back.
:::

## What's next

- [Approve drafts step by step](/opencti/use/automate/draft-workflow/): approval steps for drafts.
- [Customize entity types](/opencti/configure/entities/): attributes, mandatory fields and default values.
- [Status templates](/opencti/configure/taxonomies/): the names and colors statuses reuse.
