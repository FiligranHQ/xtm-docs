---
title: Prepare changes in a draft
description: Create and change OpenCTI knowledge in a draft, separate from the knowledge base, review every change it holds, and approve it to send its content for ingestion.
sidebar_position: 13
doc_type: how-to
products:
  - opencti
personas: [cti-analyst, cti-lead, admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/draftWorkspaces/
---

A draft is a workspace where you create, change and delete knowledge without touching the knowledge base. You use it to check what an import found in a vendor report before your colleagues see it, to propose changes that a senior analyst approves, or to prepare a large update in one go. Everything done in it waits until someone approves the draft, which sends its changes for ingestion. This page shows how to work in a draft, review it and approve it. File imports and forms create drafts for you; you find the drafts in :menu[Data > Import], tab **Drafts**. A draft created from an entity is listed in the **Drafts** section of that entity's **Data** tab instead.

## Before you start

- Your role has the **Create / Update knowledge** capability, to create a draft and change data in it.
- Your role has the **Delete knowledge** capability, and you can edit the draft, to approve or delete it.
- Your role has the **Import knowledge** capability, to import files inside a draft.
- An administrator can grant capabilities that only apply inside drafts, for example to let a junior analyst propose changes that someone else approves. See [Grant rights with roles](/opencti/administer/roles/).

:::only{opencti=">=7.261204"}
A role that grants any knowledge capability inside drafts, even **Access knowledge** alone, shows the **Drafts** tab of :menu[Data > Import]. Its users list the drafts and review what they hold, but need **Create / Update knowledge** to create one.
:::

## How a draft works

::diagram{id=opencti-ingest-drafts-lifecycle}

Inside a draft you see the whole platform as it is, plus the changes of the draft. The rules of the platform still apply:

1. **Your rights do not change.** Capabilities, [confidence levels](/opencti/concepts/reliability-confidence/), [markings](/opencti/administer/markings/) and [organization segregation](/opencti/administer/organizations/) apply in a draft as they do outside it. Something shared with you after the draft was created stays hidden in that draft.
2. **Each change has an operation.** A draft records what it does to each object:

   | Operation | Meaning |
   | --- | --- |
   | Create | The object is new and exists only in the draft |
   | Update | The object exists in the knowledge base and the draft changes it |
   | Delete | The object exists in the knowledge base and the draft deletes it |
   | Update linked | The object is not changed, but something linked to it is, for example a new relationship to it or its addition to a container |
   | Delete linked | The object is not deleted, but it will be, because an object it depends on is |

3. **What does not change does not appear.** When an import brings an object that already exists, identical, the draft does not list it. The same object imported by another user appears, because its creators change.
4. **Approval sends only the changes.** Created objects are ingested whole. For updated objects, only the changes made in the draft are applied, so updates made meanwhile in the knowledge base are kept. Deleted objects are deleted; linked deletions are not applied.

:::only{opencti=">=7.261127"}
When an import in the draft renames an object the knowledge base already has, such as an Attack Pattern imported with its MITRE ID under a new name, the draft adds the previous name to its aliases. Approval keeps that alias, so a search for the old name still finds the object.
:::

## Create a draft and work in it

:::steps

1. Open :menu[Data > Import], tab **Drafts**, and click **Create Draft**.
2. Enter a **Name** and, if you want, a description, assignees, participants and an author. To restrict the draft to some people, set its authorized members. Click **Create**.
3. Click the draft in the list. You enter draft mode: a bar with the draft name stays at the top of every screen, as a reminder that what you do only changes this draft.

   ::screenshot{id=opencti-ingest-drafts-toolbar alt="In draft mode, a bar at the top of the screen shows the draft name, the processes running in it, and the Exit draft and Approve draft buttons."}

4. Work as usual: create an entity, an observable or a relationship, edit fields, add objects to containers, run enrichment connectors, import files. Every change goes to the draft.
5. Click **Exit draft** to return to the knowledge base. Click the draft name in the bar to come back to its overview.

:::

To enter a draft from the list without opening it, open its actions menu (⋮), choose **Switch to Draft**, and confirm in **Switch to Draft Mode**. A draft that is no longer open, such as a validated draft, cannot be entered from this menu.

### Who works on a draft

The draft's **Overview** shows its **Details**, its name and description, and its **Basic information**: the **Assignees** who must review it, the **Participants** who contribute, and its **Author**. Add people with **Add new assignees** and **Add new participants**, so that the team knows who reviews the draft. The edit button opens **Update a Draft**, to change its name and description. When the draft has authorized members, only they can open it. To change them after creation, click the lock button **Authorized members** in the draft bar: it shows when your role has **Manage authorized members** and your access right on the draft is **can manage**.

### Other ways a draft is created

| From | What the draft holds |
| --- | --- |
| A [file import](/opencti/use/ingest/files/), with the validation mode **Draft** | What the import connector found in the file |
| A [form](/opencti/use/ingest/forms/) set to create a draft | The entities and relationships of the submission |
| An [analyst workbench](/opencti/use/ingest/workbench/), with **Convert to draft** | The content of the workbench |
| The **Drafts** section of an entity's **Data** tab, with **Add** | Changes about that entity. After approval, OpenCTI opens the entity |

## Review a draft

Open the draft from the list, or click its name in the draft bar. The draft opens on its **Entities** tab. One tab per kind lists the changes with their operation, and shows their number in its name: **Entities**, **Observables**, **Relationships**, **Sightings** and **Containers**. In the **Files** tab, you upload and import files that only exist in this draft: click **Import data**, and what the connector finds goes to this draft. Follow each run with **Show the imports**, where a failed run shows **Error**, as in [Import from files](/opencti/use/ingest/files/#run-an-import-again).

::::only{opencti=">=7.260811"}
The **Review** tab compares the draft with the knowledge base. On the left, it lists the changed entities, observables and containers, which you filter by type, operation or name. A relationship or sighting created or deleted in the draft shows in the **Relations** of the objects it links. Select an object to see its changes on the right:

- for a created or deleted object, all its fields and its **Relations**, plus, for a container, the objects it contains;
- for an updated object, each changed field with its **Original Value** and its new value, then its **Relations** and the **Containers** it belongs to;
- for a linked update, the relationships and containers that changed, without fields.

::screenshot{id=opencti-ingest-drafts-review alt="The Review tab of a draft lists the changed objects on the left; on the right, an updated report shows each changed field with its original and new value."}
::::

The draft bar shows how many processes run in the draft, such as enrichments and background tasks. Click the count to see them in **Draft processes**, with their **Works** and **Tasks**.

:::only{opencti=">=7.261210"}
The count of the draft bar includes the background tasks that every user started in the draft, not only yours, so **No processes running** means that no task of a colleague still changes the draft.
:::

## Remove a change from a draft

Removing an object from a draft undoes what the draft did to it, and keeps the other changes of the draft. Use it to drop the wrong part of an import before you approve the rest. The knowledge base is not touched: only the draft changes.

:::steps

1. Open the draft and the tab that lists the object: **Entities**, **Observables**, **Relationships**, **Sightings** or **Containers**.
2. Select the objects to remove.
3. Click **Remove from draft** in the toolbar. The button shows when your role has **Create / Update knowledge**.
4. Click **Launch** in **Launch a background task**, and follow the task in **Draft processes**.

:::

::screenshot{id=opencti-ingest-drafts-remove alt="The Observables tab of the draft Hotel IOC review lists two IPv4 addresses with the operation create; with 203.0.113.22 selected, the toolbar shows the Remove from draft button."}

What the removal does depends on the operation of the object, which the first column of the list shows by its code, such as `update_linked` for Update linked (see [How a draft works](#how-a-draft-works)):

| Operation | What removing it does |
| --- | --- |
| Create | Deletes the object from the draft, with the relationships created in the draft to or from it |
| Update | Puts back the values the object has in the knowledge base. If a relationship created or deleted in the draft still links it, the object stays in the draft as `update_linked` |
| Delete | Restores the object, and the relationships its deletion took with it, unless their other end is deleted in the draft too. While such a relationship remains, the object stays as `update_linked` |

:::only{opencti=">=7.261223"}
An object with the operation `update_linked` can be removed too: OpenCTI removes it when no relationship created or deleted in the draft links it any longer, and keeps it otherwise. Removing a created object or relationship, or a deletion, also removes from the draft the objects that were `update_linked` only because of it, so you do not clean them up one by one.
:::

:::only{opencti="<7.261223"}
An object with the operation `update_linked` cannot be removed from the draft.
:::

An object with the operation `delete_linked` cannot be removed: remove the deletion it comes from instead.

:::example[Drop an address that belongs to a booking provider]
In the draft `Hotel IOC review`, a junior analyst created the IPv4 address `203.0.113.22` and linked it to the intrusion set Velvet Harbor with a `related-to` relationship. The **Entities** tab therefore lists Velvet Harbor with the operation `update_linked`. The senior analyst finds that the address belongs to a hotel booking provider.

1. In the **Observables** tab of the draft, the senior analyst selects `203.0.113.22`.
2. The analyst clicks **Remove from draft**, then **Launch**.

The address and its relationship leave the draft, and so does Velvet Harbor, which nothing else of the draft links. In versions before 7.261223, Velvet Harbor stays in the **Entities** tab as `update_linked`; approval sends no change for it.
:::

## Approve a draft

:::steps

1. Enter the draft and check that **No processes running** shows in the draft bar.
2. Click **Approve draft**. The button is available once the draft holds at least one change.
3. Confirm with **Approve**. OpenCTI warns you when processes still run: what they would have changed is lost.

:::

The draft becomes read-only and its content is sent for ingestion. Open the draft from the list to follow the **Validation progress** and to see the changes it held.

:::example[Review new phishing indicators before they reach the SOC]
Your SOC blocks every indicator of the knowledge base with a score above 60. A junior analyst found new infrastructure of the Velvet Harbor phishing campaign and must not push it to the SOC before a senior analyst checks it.

1. **Create Draft** with the **Name** `Hotel IOC review` and the **Description** `New indicators of the hotel-booking phishing campaign, before they reach the knowledge base.`
2. In the draft, the junior analyst creates the IPv4 addresses `203.0.113.21` and `203.0.113.22` with a score of 70, and the indicator `frontdesk-booking-confirm.example` with a score of 85, all authored by Example CERT. The analyst links `203.0.113.22` to the intrusion set Velvet Harbor with a `related-to` relationship.
3. Still in the draft, the analyst opens the report "Velvet Harbor targets hotel booking systems", adds the new domain to its description and the label `under-review`.
4. The senior analyst opens the draft: its tabs list three objects and the relationship with the operation Create, the report with Update, and Velvet Harbor with Update linked. From version 7.260811, the **Review** tab also shows the new description of the report next to its **Original Value**.
5. The senior analyst finds that `203.0.113.22` belongs to a hotel booking provider and removes it from the draft, as in [Remove a change from a draft](#remove-a-change-from-a-draft). Then the analyst clicks **Approve draft**, then **Approve**.

Only the address `203.0.113.21`, the indicator and the change to the report reach the knowledge base, and the SOC starts blocking them. The provider's address and its relationship never do.
:::

::::only{opencti=">=7.260811"}
When your administrator has set up a [draft workflow](/opencti/use/automate/draft-workflow/), the draft bar shows its status and the transitions you can take instead of **Approve draft**. A transition with the **Validate draft** action approves the draft. In :menu[Data > Import], tab **Drafts**, the **Status** column shows the workflow status of each draft, so the team sees which drafts wait for review.

:::only{opencti=">=7.261204"}
A validated draft shows `validated` in the **Status** column instead of a workflow status: once approved, it no longer moves through the workflow.
:::

:::only{opencti=">=7.261223"}
While a draft workflow is published, only a transition with the **Validate draft** action approves a draft. Any other approval, such as a call to the API, fails with `This draft must be approved through the draft workflow`.
:::
::::

## Delete a draft

Deleting a draft discards everything it holds: its objects, its changes and its files never reach the knowledge base, and the users working in it leave it. Delete a draft you no longer need, such as the import of a wrong file. Like approval, it needs the **Delete knowledge** capability and the right to edit the draft.

From the drafts list, delete a draft outside draft mode only: click **Exit draft** first if the draft bar shows. Then, in :menu[Data > Import], tab **Drafts**, open the actions menu (⋮) of the draft, choose **Delete**, and click **Confirm**.

:::only{opencti=">=7.261210"}
The draft's **Overview** has a **Delete** button, next to the edit button, so you delete a draft from the screen where you reviewed it. Click **Delete**, then **Confirm**. When you are in that draft, OpenCTI exits it first, deletes it, and opens the drafts list; a draft created from an entity's **Data** tab opens that entity instead. A capability that your role grants only inside drafts does not count here: the button shows only when your role has **Delete knowledge** outside drafts.

OpenCTI does not enter a validated draft when you open it, so you may still be working in another draft. The dialog then warns: **You are working in another draft: it will be exited before this draft is deleted.**

::screenshot{id=opencti-ingest-drafts-delete alt="The Overview of the draft Hotel IOC review shows a Delete button next to the edit button, above the Details and Basic information of the draft."}
:::

:::example[Discard a draft that holds the wrong file]
An analyst of Example CERT imported a bundle of the Saltmarsh CERT into the draft `Saltmarsh CERT IOCs`, then found that it was last year's edition, which the knowledge base already holds. Nothing of the draft should reach the SOC.

1. The senior analyst opens the draft from :menu[Data > Import], tab **Drafts**, and checks its **Review** tab: only last year's indicators.
2. On the **Overview** of the draft, the analyst clicks **Delete**, then **Confirm**. In a version without that button, the analyst clicks **Exit draft**, then chooses **Delete** in the actions menu (⋮) of `Saltmarsh CERT IOCs` in the list.

The draft disappears from the list, with its objects and files. The knowledge base is unchanged, and the analyst imports the right file in a new draft.
:::

## What a draft cannot do

Some actions are not available in a draft, because they act beyond the data or have no draft version yet:

- running playbooks and inference rules, and enrolling entities in a playbook;
- sharing with organizations and changing authorized members of an entity;
- generating and downloading exports, and disseminating files;
- merging entities;
- creating an analyst workbench.

::::only{opencti=">=7.260811"}
:::xtm-one[AI agents propose, people approve]
Drafts are where XTM One AI agents put their work. A playbook that ends with **Send to AI agent** gives data to an agent, which writes what it creates to a draft. Import connectors that hand files to an AI agent also fill a draft. In both cases a person reviews the proposal in the **Review** tab and approves it. See [Automate with playbooks](/opencti/use/automate/playbooks/) and [XTM One in OpenCTI](/xtm-one/use/in-opencti/).
:::
::::

## Check that it works

After approval, the **Status** column of the drafts list shows `validated` for the draft, and its validation progress completes. The created and changed objects appear in the knowledge base.

:::only{opencti=">=7.260811 <7.261204"}
With a [draft workflow](/opencti/use/automate/draft-workflow/), the **Status** column shows the workflow status of the approved draft instead of `validated`.
:::

## What's next

- [Approve drafts step by step](/opencti/use/automate/draft-workflow/), to control who can move a draft to approval.
- [Import from files](/opencti/use/ingest/files/) and [Create knowledge with forms](/opencti/use/ingest/forms/), which fill drafts.
- [Grant rights with roles](/opencti/administer/roles/), for the capabilities granted only in drafts.
