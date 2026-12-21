---
title: Delete old data automatically
description: Delete old OpenCTI knowledge, import files, workbenches, logs and drafts automatically with retention policies, and check what a policy will delete first.
sidebar_position: 4
doc_type: how-to
products:
  - opencti
personas: [admin, platform-engineer]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/retentions/
---

A retention policy deletes data older than a given time: knowledge that matches your filters, imported files and workbenches once they have not changed for that long, and, in recent versions, history and activity log entries and drafts created that long ago. It keeps the platform lean and enforces your data retention rules. This page shows how to set up a policy safely.

:::warning
Retention deletes for good. What a policy deletes does not go to the [trash](/opencti/use/delete-restore/) and cannot be restored. Always click **Verify** to see how many elements a policy would delete before you save it.
:::

## Before you start

- Your role has the **Manage customization** capability.
- The retention manager is running. It is on by default (`retention_manager:enabled` in the [configuration reference](/reference/opencti/configuration/)); when it is off, the page says so and no policy runs.

## What a policy can delete

The **Scope** of a policy says what it deletes. The **Apply on** column of the list shows the filters of a knowledge policy, or what a policy without filters covers: **Everything** for a knowledge policy, **Global files** (the **Files contained in** Data/Import), **All workbenches**, **Knowledge history logs** or **Activity logs**.

:::warning
A knowledge policy that reads **Everything** has no filters: it deletes every entity, observable, relationship and sighting of the platform, reports included, that has not been updated for its maximum retention. Labels, markings and external references stay. Check the **Apply on** column of every knowledge policy.
:::

:::only{opencti=">=7.260811"}
| Scope | Deletes | Filters |
| --- | --- | --- |
| Knowledge | Entities and relationships that match the filters and have not been updated for the maximum retention | Yes |
| File | Files in :menu[Data > Import] not modified for longer than the maximum retention, once their upload and every import from them are complete or timed out | No |
| Workbench | Workbenches not updated for the maximum retention, global ones and those attached to an entity | No |
| History | History log entries of knowledge older than the maximum retention | No |
| Activity | Activity log entries, such as logins, logouts and security events, older than the maximum retention | No |

You create Knowledge policies, as many as you need. The other four scopes have one built-in policy each: **Global files retention**, **All workbenches retention**, **History retention** and **Activity retention**. On a new platform, they are set to 30 days and inactive. On an upgraded platform, **Global files retention** and **All workbenches retention** keep their duration and keep running if they had already run: check their **Status** column. Edit them and activate the ones you want. They cannot be deleted.

Before you activate **Activity retention**, check how long your security policy requires you to keep logins and administration events: the policy deletes them from the platform for good. Forward them to your SIEM first if they must be kept longer.
:::

:::only{opencti=">=7.261215"}
**History retention** also deletes the history entries written before OpenCTI 5.3.0, still found on platforms installed long ago. Earlier versions could not delete them, and they stayed in the **Remaining** count of the policy.
:::

:::only{opencti=">=7.260811 <7.261215"}
On a platform installed before OpenCTI 5.3.0, **History retention** cannot delete the history entries written then: they stay in its **Remaining** count, which never reaches 0.
:::

:::only{opencti=">=7.261204"}
A sixth scope, **Draft**, deletes the drafts created longer ago than the maximum retention, with their content and files. A Draft policy takes filters, and reads **All drafts** in the **Apply on** column without them. The built-in **Draft retention** policy, set to 30 days and inactive, is created on new platforms and on upgraded ones. Unlike the four other built-in policies, it can be deleted, and you can create more Draft policies: see [Delete old drafts](#delete-old-drafts).
:::

:::only{opencti="<7.260811"}
| Scope | Deletes | Filters |
| --- | --- | --- |
| Knowledge | Entities and relationships that match the filters and have not been updated for the maximum retention | Yes |
| File | Files in :menu[Data > Import] not modified for longer than the maximum retention, once their upload and every import from them are complete or timed out | No |
| Workbench | Workbenches not updated for the maximum retention, global ones and those attached to an entity | No |

Two policies come with the platform and run from the start: **Global files retention** and **All workbenches retention**, both set to 30 days. Change their duration if you keep imported files or workbenches longer.
:::

The retention manager never deletes an individual that stands for a user, the platform main organization, or an organization that still has members or administrators: such objects are skipped and drop out of the **Remaining** count.

## Create a knowledge policy

:::steps

1. Open :menu[Settings > Customization > Retention policies] and click **Create Retention Policy**. The **Create a retention policy** panel opens.
2. Give the policy a **Name** that says what it deletes, for example "Indicators older than a year".
3. Choose the **Unit** (minutes, hours or days) and the **Maximum retention**: an object not updated for that long is deleted. The default is 31 days.
4. Add filters to target the objects to delete, for example an entity type and a label. Without filters, the policy applies to every entity, observable, relationship and sighting of the platform and reads **Everything** in the list.
5. Click **Verify**. A message tells you how many elements the policy would delete now.
6. Adjust the filters until the count is what you expect, then click **Create**. **Create** stays disabled until you verify.

   ::screenshot{id=opencti-retention-create alt="The Create a retention policy panel with its Name, Unit, Maximum retention set to 31 and filters, and the Create button disabled next to Verify until the policy has been verified."}

:::

::screenshot{id=opencti-retention-list alt="The Retention policies list showing the policies created on the platform and the built-in policies, with their maximum retention, last execution, remaining count, scope and status."}

:::example[Purge scanner indicators after a year]
The Example Scanner Feed creates thousands of indicators a week, all labelled `scanner`. Decay revokes them within days, but revoked indicators still fill the search engine. Example CERT keeps them one year for investigations, then deletes them. Every other indicator, and every report, stays.

- **Name**: `Scanner indicators older than a year`
- **Unit**: `days`
- **Maximum retention**: `365`
- Filters, combined with AND:

```text
Entity type = Indicator
AND Label = scanner
```

Click **Verify** before **Create**: the message counts the scanner indicators not updated for a year. Compare it with the number of indicators labelled `scanner` in :menu[Observations > Indicators]: a count above it means a filter is missing. Once created, the policy deletes in batches at each run, and the **Remaining** column falls to 0. An indicator that the feed sends again with a change, such as a new label, is updated, which restarts its year; one sent again unchanged keeps its age.
:::

:::only{opencti=">=7.260811"}
A policy you create is active as soon as you save it: deletion starts at the next run of the retention manager. To prepare a policy without running it, deactivate it right after creating it, from the menu of its row.
:::

::::only{opencti=">=7.261204"}
## Delete old drafts

A Draft policy deletes the drafts created longer ago than its maximum retention. It counts from the creation date of the draft, not from its last change: a draft still in use is deleted once it is old enough. The policy deletes the draft, the objects in it and its files, and takes the users working in it out of the draft. The knowledge a validated draft already brought into the platform stays.

The built-in **Draft retention** policy has no filters: once activated, it deletes every draft older than 30 days, open or validated. To delete some drafts only, create your own policy.

:::steps

1. Open :menu[Settings > Customization > Retention policies] and click **Create Retention Policy**.
2. Give the policy a **Name**, then choose the **Unit** and the **Maximum retention**: a draft created longer ago than that is deleted.
3. Set **Scope** to **Draft**. Changing the scope clears the filters, and the policy must be verified again.
4. Add filters on drafts, for example their **Processing status** or their **Creators**.
5. Click **Verify**, check the number of drafts the policy would delete now, then click **Create**.

   ::screenshot{id=opencti-retention-draft-create alt="The Create a retention policy panel with the Scope set to Draft and a maximum retention of 30 days, above the filters and the Verify and Create buttons."}

:::

:::example[Clear validated drafts after a month]
Example CERT analysts review each partner report on the hospitality sector in a draft before validating it. Validated drafts pile up in :menu[Data > Import > Drafts], while open drafts are reviews still in progress, which must stay.

- **Name**: `Validated drafts older than 30 days`
- **Unit**: `days`
- **Maximum retention**: `30`
- **Scope**: **Draft**
- Filter:

```text
Processing status = validated
```

**Verify** counts the validated drafts created more than 30 days ago. Once created, the policy deletes them at each run of the retention manager, and open drafts stay, however old. Leave the built-in **Draft retention** inactive: it would delete the open drafts too.
:::
::::

## Activate, pause or change a policy

Open the menu of a policy in the list:

- **Update** changes its name, duration and filters. Click **Verify** again before **Update**, which stays disabled until you do.

:::only{opencti=">=7.260811"}
- **Deactivate** pauses a policy without deleting it, for example during a migration or after an unexpected deletion; **Activate** resumes it. The **Status** column shows which policies run. The update panel has the same **Active** switch.
:::

:::only{opencti=">=7.260811 <7.261204"}
- **Delete** removes a knowledge policy. Built-in policies cannot be deleted; deactivate them instead.
:::

:::only{opencti=">=7.261204"}
- **Delete** removes a knowledge or draft policy, the built-in **Draft retention** included. The other built-in policies cannot be deleted; deactivate them instead.
:::

:::only{opencti="<7.260811"}
- **Delete** removes the policy.
:::

The list shows, for each policy, the **Last execution** and the **Remaining** count: the elements the policy matched when that run started, the batch it then deleted included. The retention manager deletes in batches, so a policy that matches many elements catches up over several runs, and the count reaches 0 one run after the last deletion.

:::only{opencti=">=7.261127"}
### Find out why a policy does not delete

When a run fails to delete an element, a red error icon appears next to the **Remaining** count of the policy. Hover the icon, or reach it with the keyboard, to read the **Last error**: the identifier of the element, then the error message. The element stays in the **Remaining** count, and the policy tries it again at the next run. The next run of the policy without an error removes the icon. A paused policy does not run, so its icon stays.

The platform logs give the same information at the `warn` level: one `Retention manager error` line per element that failed, then `Retention manager rule executed with errors` with the number of elements deleted and failed. Each run also logs `Retention manager executing rule` at the `info` level, with the number of elements the policy matches.

With the Enterprise Edition, each run that deletes something, or fails to, is recorded in the [activity log](/opencti/configure/activity/events/#audit-events), whatever the scope. The message gives the policy name, the number of entries deleted and, when some failed, the number that failed. For a knowledge policy, the event also counts the deleted elements per entity type.
:::

:::only{opencti=">=7.260811 <7.261127"}
Deletions of history and activity entries are themselves recorded in the activity log, with the number of entries deleted.
:::

## Tune the retention manager

The retention manager runs on one node of a cluster at a time. At each run, it takes every active policy in turn and deletes up to one batch of what the policy matches.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `retention_manager:enabled` | `RETENTION_MANAGER__ENABLED` | `true` | Turns the retention manager on or off. Off, no policy runs |
| `retention_manager:interval` | `RETENTION_MANAGER__INTERVAL` | `30000` | Time between the starts of two runs, in milliseconds. A run that lasts longer is followed at once by the next |
| `retention_manager:batch_size` | `RETENTION_MANAGER__BATCH_SIZE` | `1500` | Maximum number of elements one policy deletes in one run |
| `retention_manager:max_deletion_concurrency` | `RETENTION_MANAGER__MAX_DELETION_CONCURRENCY` | `2` | Number of elements deleted in parallel |

A new policy on a large knowledge base can match millions of elements: with the defaults, it deletes at most 1,500 elements per run, and a run starts at most every 30 seconds, so at most 180,000 an hour. Raise `batch_size` or `max_deletion_concurrency` to catch up faster, at the cost of more load on the search engine. The **Remaining** column shows how much is left.

## What's next

- [Delete and restore](/opencti/use/delete-restore/), for deletions you can undo.
- [Audit who did what](/opencti/configure/activity/), what the activity logs record.
- [Engines, Schedules and Managers](/reference/opencti/configuration/#engines-schedules-and-managers) in the configuration reference, for every `retention_manager` key of your version.
