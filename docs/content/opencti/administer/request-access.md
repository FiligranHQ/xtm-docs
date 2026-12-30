---
title: Let users request access
description: Let OpenCTI users ask for knowledge they cannot see because of organization segregation, and set who validates or declines these requests.
sidebar_position: 24
doc_type: how-to
products:
  - opencti
edition: ee
ee_adds: "When knowledge exists but is hidden from a user's organization, the user asks for it and a validator answers, instead of stopping at an error."
personas: [admin, cti-analyst]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/request-access/
---

With organization segregation, some knowledge exists in OpenCTI but is not shared with every organization. A user who tries to create it again gets an error, because it already exists out of their sight. Request access turns that dead end into a workflow: the user asks for the knowledge, a validator of the owning organization accepts or declines, and on acceptance the knowledge is shared with the user's organization. This page shows how to set it up and how requests are handled. Read [Separate data between organizations](/opencti/administer/organizations/) first if it is new to you.

## Before you start

- Your platform has an Enterprise Edition license.
- A platform main organization is set in [Set platform security policies](/opencti/administer/policies/): request access only works with organization segregation on.
- Your role has the **Manage customization** capability, to configure the Request for information entity type.
- A group exists for the people who will validate requests, for example the analysts of the platform main organization. Their role needs **Restrict organization access**.

## Set up the workflow

Requests are a special kind of request for information (RFI), with their own statuses.

::::only{opencti="<7.261210"}
:::steps

1. Open :menu[Settings > Customization > Entity types] and choose **Request for information**.

   :::only{opencti=">=7.260811"}
   Open its **Workflow** tab.
   :::

2. Next to **Specific Workflow for Request Access**, click the edit icon and add the statuses a request goes through. A new request takes the first status of the list.
3. Next to **Request access actions configuration**, click the edit icon. In **Request Access Configuration**, set:
   - **On approval move to status:** the status of an accepted request;
   - **On decline move to status:** the status of a declined request;
   - **Validator group membership:** the group whose members can validate or decline requests.
4. Click **Update**. The card now shows both statuses and the **Validator membership:** instead of **Disabled**.

:::

::screenshot{id=opencti-request-access-workflow alt="The Specific Workflow for Request Access card with the NEW, APPROVED and DECLINED statuses, and the Request access actions configuration card showing APPROVED on approval, DECLINED on decline and the Harbor analysts validator group."}

:::example[Let the analysts of Example CERT answer access requests]
Example CERT is the platform main organization, and its analysts, in the Harbor analysts group, decide what member hotels may see.

- **Specific Workflow for Request Access**: `NEW`, `APPROVED` and `DECLINED`, in this order, so that a new request starts as `NEW`.
- **On approval move to status:** `APPROVED`.
- **On decline move to status:** `DECLINED`.
- **Validator group membership:** Harbor analysts, whose role you extend with **Restrict organization access**.

Leo Martin, of Grand Meridian Hotels, then tries to create the intrusion set Velvet Harbor, which Example CERT has not shared with the hotel. He clicks **Request Access** and writes `Our web proxy saw booking-velvetharbor.example; we need the related indicators`. Lena Ortiz, of Example CERT and Harbor analysts, opens the request and clicks **Validate**: Velvet Harbor is shared with Grand Meridian Hotels, and Leo is notified.
:::
::::

::::only{opencti=">=7.261210"}
The **Workflow** tab of the Request for information type holds two workflows: **Global**, for the other RFIs, and **Request access**, for requests. A request follows the published request access workflow. While none is published, requests use the legacy request access statuses, such as `NEW`, then `APPROVED` or `DECLINED`, and validators answer them with **Validate** and **Decline**.

When an Enterprise Edition platform is upgraded from a version before 7.261210, OpenCTI turns its request access statuses into a published request access workflow. A new platform, or a platform whose conversion failed, keeps the legacy statuses until you migrate them; the platform logs say why a conversion failed.

:::steps

1. Open :menu[Settings > Customization > Entity types], choose **Request for information**, then its **Workflow** tab.
2. Click **Request access**, next to **Global**, above the canvas.
3. In **Validator group membership:**, choose the group whose members validate or decline requests. The choice saves at once, with the message "Request access configuration successfully updated".
4. If the canvas says that the type has legacy statuses, click **Migrate request access statuses**.

   ::screenshot{id=opencti-request-access-workflow-scope alt="The Request access workflow of the Request for information type, with Harbor analysts as the validator group, the message that the type has legacy statuses, and the Migrate request access statuses button."}

5. The dialog lists the **States** and the **Transitions** it creates. The first request access status becomes the starting status, the approval status the **Approved** outcome, and the decline status the **Declined** outcome. The transitions into these outcomes are named `Accept` and `Reject`, and no transition leaves them. When the dialog says it cannot migrate the approved or declined status, pick them under **Request access outcome statuses**, in **On approval move to status:** and **On decline move to status:**, and click **Update**: neither can be the starting status.
6. Keep **Publish immediately** on and click **Migrate**. New requests follow the workflow at once, and requests already open keep their status.
7. To adapt the workflow, click **Add Status** and link the statuses with transitions, as in [Approve drafts step by step](/opencti/use/automate/draft-workflow/#design-the-workflow). Click a status to set its **Request outcome**: **None**, **Approved** or **Declined**. Then click **Publish**.

:::

:::only{opencti=">=7.261223"}
The canvas of a workflow with statuses has **Zoom in**, **Zoom out**, **Fit view** and **Set full screen** buttons in its bottom-right corner. In full screen, the **Global** and **Request access** switch does not show: click **Leave full screen**, or press Escape, to go back to the other workflow of the type.
:::

OpenCTI publishes a request access workflow when it has exactly one **Approved** status and one **Declined** status, both reachable from the starting status, and no transition that leaves them. When a request enters the **Approved** status, OpenCTI shares the requested knowledge with the requesting organization: the **On enter actions** of that status show **Share requested entities on enter**, which you cannot turn off. While requests are in the **Approved** or **Declined** status, that status keeps its outcome. The **Publish** button reads **Published** once requests follow your last changes.

:::example[Let the analysts of Example CERT answer access requests]
Example CERT is the platform main organization, and its analysts, in the Harbor analysts group, decide what member hotels may see. The platform is a new installation, so its request access statuses are still the legacy `NEW`, `APPROVED` and `DECLINED`.

- **Validator group membership:** Harbor analysts, whose role you extend with **Restrict organization access**.
- **Migrate request access statuses**: `NEW` becomes the starting status, `APPROVED` the **Approved** outcome and `DECLINED` the **Declined** outcome, with the transitions `Accept` and `Reject` from `NEW`. **Publish immediately** stays on.

Leo Martin, of Grand Meridian Hotels, then tries to create the intrusion set Velvet Harbor, which Example CERT has not shared with the hotel. He clicks **Request Access** and writes `Our web proxy saw booking-velvetharbor.example; we need the related indicators`. Lena Ortiz, of Example CERT and Harbor analysts, opens the request, clicks `Accept` in the **Processing status** card, and confirms: Velvet Harbor is shared with Grand Meridian Hotels, and Leo is notified.
:::
::::

## How a request goes

:::steps

1. A user creates an entity that already exists but is not shared with their organization. When the validator group has access to all the markings of that entity, the error says "Restricted entity already exists, you can request access", with a **Request Access** button. Otherwise it says only "Restricted entity already exists", with no button.
2. The user clicks it, explains why they need the knowledge, chooses one of their organizations, and sends the request.
3. OpenCTI creates a request for information that contains the requested knowledge and carries its markings. The request is restricted to the members of the validator group who belong to an organization the knowledge is shared with, or to the platform main organization when it is shared with none, and to the platform's initial administrator. Users with **Bypass all capabilities** see it too. Each validator gets a notification, through their own notifiers, as soon as the request is created.
4. A validator opens the request and answers it in the **Processing status** card.

   :::only{opencti="<7.261210"}
   They click **Validate** or **Decline**. On validation, the knowledge is shared with the requesting organization. The request moves to the configured status, and the requester is notified of the result.
   :::

   :::only{opencti=">=7.261210"}
   With a published request access workflow, the card shows the status of the request and one button per transition it can take, such as `Accept` and `Reject`. A transition to the **Approved** or **Declined** status asks for a confirmation that says what follows: on approval, the knowledge is shared with the requesting organization, and in both cases the requester is notified. Once the request has one of these statuses, no button is left. Without a published workflow, the card shows **Validate** and **Decline**, which move the request to the approval or decline status.
   :::

:::

To validate or decline, a user must be able to edit the request and have the **Restrict organization access** capability, which allows sharing with organizations.

:::only{opencti=">=7.261210"}
With a published request access workflow, this applies to the transitions to the **Approved** or **Declined** status: other users see them grayed out, with the reason in a tooltip. The buttons of the other transitions show to every user with **Create / Update knowledge** who can edit the request.
:::

## Limits

- Knowledge restricted with authorized members cannot be requested: only organization sharing can be requested. See [Restrict one object to chosen people](/opencti/administer/sharing/).
- Requests cannot be made or answered from inside a draft.
- The **Request Access** button only shows when the whole configuration is in place: Enterprise Edition, a platform main organization, both statuses and a validator group.

:::only{opencti="<7.261210"}
- Once configured, request access cannot be turned off from the form. Clearing **Validator group membership:** leaves the feature on with no valid validator: new requests then reach only the users who bypass all capabilities. Change the validator group instead of clearing it.
:::

:::only{opencti=">=7.261210"}
- Once configured, request access cannot be turned off from the **Workflow** tab: **Validator group membership:** takes another group, but cannot be emptied.
- The migration only replaces a request access workflow that was never published, after you confirm it. Once a request access workflow is published, **Migrate request access statuses** no longer shows: change the workflow in the editor.
:::

## What's next

- [Separate data between organizations](/opencti/administer/organizations/), to share knowledge with organizations.
- [Restrict one object to chosen people](/opencti/administer/sharing/), for restrictions on single objects.
- [Configure entity types](/opencti/configure/entities/), for the other workflow settings.
