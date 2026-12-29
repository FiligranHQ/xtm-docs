---
title: Follow the background jobs and run one again
description: Follow the runs, the queue, the health and the logs of OpenCRQ's background jobs in a tenant, find why one failed, and start a run again.
sidebar_position: 4
doc_type: how-to
products:
  - opencrq
personas: [admin, platform-engineer]
owner: docs-opencrq
last_reviewed: 2026-11-30
---

Most of what OpenCRQ shows is computed in the background: the price of each risk scenario, the score of each finding, the threats OpenCTI streams in, the imports of each connector. :menu[Settings > Jobs] shows every run of these jobs in a tenant, what waits in the queue, the health and logs of each kind of job, and when each one is due. This page reads them to answer the usual questions: did the figures take the last change into account, why did an import fail, and how do I run it again. What each kind of job does is in [OpenCRQ background processes](/reference/opencrq/processes/#job-kinds).

## Before you start

- Your role has **Manage Security** in the tenant, or your platform role has **Platform Administration Access**. XTM One's administrator, who signs in to OpenCRQ as its super administrator, holds both. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).
- Jobs belong to a tenant: :menu[Settings > Jobs] shows the runs of the tenant you are in.

## How a run comes about

A run is booked for one kind of job in one tenant. Its **Triggered by** says why:

| Triggered by | When |
| --- | --- |
| **Data change** | Something the kind reads has changed: a scenario saved, a control posture declared, a threat streamed in. The changes of a burst fold into one run. A CVE new to the tenant also books, one minute later, the syncs of **NIST NVD CVE**, **FIRST EPSS** and **CISA Known Exploited Vulnerabilities (KEV)** that are configured: they read the CVEs that came in meanwhile too |
| **Scheduler** | The daily run of the platform's recomputes, a connector's sync on its schedule, or another try at connecting the tenant to the OpenCTI the deployment provides |
| **User** | A person asked for it: **Run** on a risk scenario, **Sync now** or **Run inventory now** on a connector |
| **Service account** | An integration asked for it, as its service account |
| **System** | OpenCRQ asked for it itself, such as the connection to the OpenCTI the deployment provides when a worker starts |

A worker takes the run from the queue. When an attempt fails, the run waits and tries again, up to its number of attempts (**1 / 3** reads first attempt of three). When the last one fails, the run lands in the **Dead-letter queue** and stays there. An error another attempt cannot fix sends it there at once, whatever attempts remain, such as a connector not configured, credentials the remote service refuses, or a file that is not a valid STIX bundle. Some kinds run one at a time per tenant: a second run waits until the first ends.

A failed attempt that gets another one writes the line `Job failed, retry scheduled`, a warning in OpenCRQ's own logs and a **trace** line in the run's **Logs**. Of these two lines, only the move to the dead-letter queue is an **error** line, `Job failed, moved to DLQ`. A job can also write **error** lines of its own during a run that succeeds, such as a threat the OpenCTI rebuild could not process, or `OpenAEV tls-pqc checks could not be read, leaving the misconfigurations and verdicts of this tenant untouched` when the OpenAEV sync cannot read the post-quantum TLS checks of an OpenAEV tenant: the rest of the sync goes on, and that tenant's misconfiguration findings stay as they were.

Some kinds work through a long pass in segments: the price of every scenario (`crq-price-recompute`, at most 5 minutes of pricing per run), the read of the NVD catalogue (`cve-cvss-sync`), and the rebuild of the OpenCTI threats (`opencti-mirror-rebuild`, at most 20 batches or one minute per run). A segment that stops at its bound books the next one itself, with the same **Triggered by**, and ends as **Partial**, never as **Succeeded**. Its logs end with `Segment ended partial: the rest of the pass continues in run` and the id of that run, or with `the continuation already booked` when a run of the pass was already queued, instead of `Job completed successfully`. Only the last segment of the pass ends as **Succeeded**.

A run under way when its worker stops, during an upgrade or a restart, goes back to the queue without spending an attempt; a run someone asked to cancel ends as **Cancelled** instead. OpenCRQ first gives the run's work up to 15 seconds to stop. Work still going after that goes back to the queue on hold: no worker takes it for 15 more seconds, the time the stopping process needs to be gone, and OpenCRQ logs the warning `Handler still running at shutdown, job released for after this process has stopped`. Meanwhile the **Queue** tab shows it as **Waiting for schedule**.

A tenant given an OpenCTI connection in the deployment configuration (`CONNECTORS__OPENCTI__<tenant-uuid>__URL` and `__TOKEN`, which xtm-docker sets for its tenant) gets an `opencti-deployment-stream` run when a worker starts, triggered by **System**. That run connects the tenant to the OpenCTI Live Stream OpenCRQ manages there, as the service account `OpenCTI (deployment)`. It has 3 attempts: an OpenCTI still starting is tried again within them, while a token OpenCTI refuses sends the run to the dead-letter queue at once. As long as the tenant is not connected, the scheduler books another run every 5 minutes, triggered by **Scheduler**, so an OpenCTI that starts after OpenCRQ is connected without a restart. At the same pace, it replaces a last run that did not succeed on a connection the deployment made, so the kind does not stay **Failing**. A connection an administrator made with **Configure** is kept. See the [connectors](/reference/opencrq/connectors/).

The price of a scenario (`crq-simulation`) can start before the weights of the attackers of its outcome are computed. It then goes back to the queue without an error and without spending an attempt, and tries again from 2 to 30 seconds later. It waits so for at most `recompute.debounce_cap_ms` plus five minutes from its first start, 10 minutes by default; past that, it lands in the dead-letter queue.

## Follow the runs

:::steps

1. Open :menu[Settings > Jobs]. The **Runs** tab lists every run of the tenant, the newest first, with its **Kind**, **Status**, **Triggered by**, what it is **Related to**, its **Parameters**, when it was **Queued at** and **Finished at**, and its **Attempts**.

   ::screenshot{id=opencrq-background-jobs-runs alt="The Runs tab of the Grand Meridian Hotels tenant on 12 April 2026, all Succeeded: opencti-mirror-rebuild, finding-score-recompute, crq-price-recompute and threat-list-projection-recompute triggered by Data change, then daily runs such as jobs-retention and attack-outcome-mixture-recompute triggered by the Scheduler with their date as parameter."}

2. Narrow the list with the filters above it: **Status**, a date window on **Queued at**, **Started at** or **Finished at**, **Kind**, **Triggered by**, or a search.
3. Click a run to open it. Its page shows its **Identity** (kind, status, attempt, priority), its **Chronology** (when it was queued, started, claimed and finished, how long it **Waited** and **Ran for**), its **Trigger**, its **Parameters**, and its **Errors** and **Logs**.

:::

The **Status** of a run is **Queued**, **Running**, **Succeeded**, **Partial** (a segment that handed the rest of its pass to the next run, see [How a run comes about](#how-a-run-comes-about)), **Cancelled** or **Dead-letter queue**. An info mark next to it, **Absorbed an ask**, means that another request arrived while the run was working: a follow-up run answers it. A run that counts its work shows a **Progress** bar in its **Chronology**: the scenarios a `crq-price-recompute` walked, the findings a `finding-score-recompute` scored, the links a `dependency-rules-apply` added, rewrote or removed.

## Read the queue

The **Queue** tab shows the tenant's runs in four lists:

- **Pending**: the runs waiting, in the order the workers take them, with the time they may **Run after** and their **Claimability**. **Next** is taken first; **Waiting for schedule** waits for its time; **Blocked by sibling** waits for a run of the same kind to end, or, for `crq-simulation` and `crq-price-recompute`, which share one slot per tenant, for a run of the other.
- **Running**: the runs a worker has **Claimed at** a time.
- **Failed** and **Succeeded**, with when they **Finished at**: **Failed** lists the runs in the dead-letter queue; **Succeeded** lists the runs that went through, with the **Partial** ones: its **Status** column tells them apart. A cancelled run shows only in **Runs**.

A run that stays in **Pending** with **Next** means no worker takes it. The **Integrations** page then says "No worker is answering. Queued runs will not advance.": the worker process is down or has jobs turned off (`jobs.enabled` and the `process_manager` profile in the [configuration](/reference/opencrq/configuration/#jobs)).

## Check the health of each kind

The **Kinds** tab lists every kind of job with its **Health**, its **Last run**, its **Duration** and its **Attempts**:

| Health | Meaning |
| --- | --- |
| **Healthy** | The last run went through, ended **Partial**, or was cancelled on purpose |
| **Failing** | The last run landed in the dead-letter queue |
| **Running** or **Queued** | A run is under way, or booked and waiting for a worker |
| **Never ran** | No run was ever recorded for this kind in this tenant, such as the sync of a connector not configured |

When OpenCRQ is registered with XTM One (the `xtm_one` keys of the [configuration](/reference/opencrq/configuration/#xtm-one)), its registration, every 5 minutes, also sends XTM One the health of each kind in each tenant, with the id and the name of the tenant: at most 200 kind-and-tenant pairs in all, sorted by kind then tenant; the pairs past that bound are not sent. A kind whose last run landed in the dead-letter queue in one tenant is sent as failing for that tenant only.

Click a kind to open it. **Observed** marks a kind whose reads are recorded, so that a change of that data books it again; **Daily** marks a kind also booked once a day. Its **Overview** tab shows its last run, and for a connector's sync, a link to the connector: **Open the connector**. Its **Runs** tab lists its runs in progress and its most recent completed ones, each with what it counted. Its **Logs** tab shows the lines its last runs wrote, filtered by text or by **Levels** (**trace**, **error**).

::screenshot{id=opencrq-background-jobs-logs alt="The Logs tab of the daily jobs-retention job, Healthy: its runs of 12 and 10 April 2026, both Succeeded, each with the five lines Attempt 1 of 3 started, Job runs purged, CRQ runs purged, CVEs out of scope purged and Job completed successfully, and the note that older runs are not kept."}

In the kind's **Runs** tab, a count of 1,000 or more reads short, such as 1.4K: hover it for the exact figure. A run of the OpenAEV sync (`openaev-findings-sync`) also counts each step of its read, here and on the connector's page: under **Inventory, full read**, the **Assets read**, **Assets written**, **Assets removed** and **Assets skipped**; under **Observations, incremental read** (or **full read**), the same counts of findings, from **Findings read** to **Findings skipped**. **Findings written** also counts the misconfiguration findings written from OpenAEV's post-quantum TLS checks (`tls-pqc`), which **Findings read** does not count: it can exceed it. An observation on an asset OpenCRQ holds that names a weakness rather than a CVE counts in **Findings written**, as an `openaev-weakness` misconfiguration finding, not in **Findings skipped**. A sync that went through with nothing new reads so at a glance.

## See when each job is due

The **Schedules** tab lists the kinds that run on a schedule, with their **Origin**, their **Schedule**, their **Next run** and their **Last run**. Type part of a kind's name in **Search job kinds...** to find it.

- **Platform**: the daily recomputes, at `recompute.daily_at` (03:00 UTC by default). Each tenant starts at its own minute within the hour that follows. It is set in the deployment configuration (`RECOMPUTE__DAILY_AT`), not here. A platform that was down at that time runs the recompute once when it comes back, rather than skipping the day. A daily run that does not succeed is booked again, after a delay that grows with each failure, until the next day's run replaces it: OpenCRQ then logs `Daily recompute gave up for the day after repeated failures`.
- A connector (**OpenAEV**, **Microsoft Defender**, **Drata**, **NIST NVD CVE**, **FIRST EPSS**, **CISA Known Exploited Vulnerabilities (KEV)**, **OpenCRQ Default Threats**): its sync, every hour, every 6 hours or every day at 06:00 UTC by default. Change it with **Frequency**, **Day**, **Time** and **Time zone** in the connector's **Configure integration** panel. A connector without a configuration has no **Next run**. **OpenCRQ Default Threats** needs no configuration. A tenant created from the platform, and the tenant OpenCRQ creates at its first boot, start with it switched off: the scheduler skips it until someone with **Manage Security** clicks **Enable** in the **Threats** step of **Get started**, or turns on the **Enabled** switch of its **Configure integration** panel. Switching it on books its `default-threats-sync` at once, triggered by **User**. A tenant where it is on but none of its threats is loaded yet also gets that run at once from the scheduler, instead of waiting for its schedule. Switched off, it has no **Next run**.

## Run a job again

The jobs pages only read. You start a run again where its work is:

| To run again | Do this |
| --- | --- |
| A connector's sync | Open **Integrations**, open the connector, click **Sync now**. While a run is under way, **Cancel** stops it |
| A connector's failed sync | On the connector's page, click **Retry**, shown while no run is under way: its last run, which landed in the dead-letter queue, goes back to the queue with all its attempts again |
| The full read of the OpenAEV assets, done once a day | On the OpenAEV connector's page, open the **More actions** menu and click **Run inventory now** (with **Manage Security**, on a connector switched on). A run is booked at once and reads every asset again. When a run is already queued or under way, that run reads them, or the next one if it has passed its read of the assets. See [OpenAEV](/opencrq/use/sources/openaev/) |
| The price of a risk scenario | Click **Run** on the scenario. See [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/) |
| A recompute (scores, prices, threats, reach, dependency rules) | Nothing to do: it runs again at the next change of the data it reads, and every day for the **Daily** kinds |

**Cancel** and **Retry** are for those who hold **Manage Security** in the tenant or **Platform Administration Access**. A member without them sees these buttons only on a run they started themselves with **Sync now**. Once another request has joined that run, its **Cancel** stays greyed out with the hint "Other requests are waiting on this run, so you can no longer cancel it.": an administrator can still cancel it.

## How long runs and logs are kept

| What | Kept | Setting |
| --- | --- | --- |
| Finished runs, with their errors and logs | 30 days, deleted each day by the `jobs-retention` job, except the last run of each kind, kept whatever its age | `jobs.run_retention_days` |
| Log lines of a kind | Those of its last 3 runs, per tenant | `jobs.log_retention_runs` |
| Log lines of the OpenCTI stream | The last 500 | `jobs.log_retention_lines` |
| Price runs of a risk scenario | All of them for 366 days, then the last of each day (UTC), thinned each day by the `jobs-retention` job. The two latest runs of each scenario, the newest run carrying each figure the scenario shows, and the runs a budget review reads are kept whatever their age | None |
| CVEs of the tenant | As long as a finding, a threat, a current score, a score history line of the last 365 days or a CVE what-if of the tenant refers to them, deleted each day by the `jobs-retention` job otherwise | None |

The `jobs-retention` job deletes at most 10,000 price runs per tenant each day: a longer backlog waits for the following days. A run whose lines are no longer kept shows "Older runs are not kept." at the end of its logs. A link to a run already deleted opens **Run unavailable**, with **See all runs** to go back to the **Runs** tab. To keep 90 days of runs and the lines of the last 10 runs of each kind, add two lines to the `environment` list of the `opencrq` service:

```yaml
      - JOBS__RUN_RETENTION_DAYS=90
      - JOBS__LOG_RETENTION_RUNS=10
```

See the `jobs` keys of the [configuration](/reference/opencrq/configuration/#jobs).

:::example[Check that Ember Tide's return reached the prices]
On 10 April 2026, OpenCTI reports Ember Tide's new campaign against hotel chains. Claire Morel, cyber risk manager of Grand Meridian Hotels, checks that the ransomware scenario took it into account.

- In **Runs**, with **Triggered by** set to **Data change**, the runs of 10 April come in order: `opencti-mirror-rebuild` (the threat streamed in), `threat-activity-recompute`, `threat-list-projection-recompute` and `attack-outcome-mixture-recompute` (Ember Tide's activity, and its weight among the attackers of each scenario), then `finding-score-recompute` and `crq-price-recompute` (the scores and the prices). Each is **Succeeded** on attempt **1 / 3**.
- In **Kinds**, `opencti-mirror-rebuild` is **Healthy**, and its **Logs** show, for each run, "OpenCTI mirror rebuilt" and "Job completed successfully".

The price of the ransomware scenario is current. For its quarterly audit, Example CERT also wants three months of run history instead of 30 days: its platform engineer sets `jobs.run_retention_days` to `90` in the deployment configuration of OpenCRQ. The runs already deleted, those before 11 March, do not come back: from then on, the `jobs-retention` job keeps each run 90 days, so the history reaches three months in early June.
:::

## Check that it works

After a change, open **Runs**: the runs it booked appear as **Queued**, then **Running**, then **Succeeded** (or **Partial**, for a segment of a long pass), from under a second to a few minutes later depending on how long the last run of each kind took. OpenCRQ waits before it books a run, so that a burst of changes makes one run: as long as the last run of that kind in that tenant took, times `RECOMPUTE__DEBOUNCE_FACTOR` (`1` by default), never less than 500 milliseconds (`RECOMPUTE__DEBOUNCE_FLOOR_MS`) and never more than 5 minutes (`RECOMPUTE__DEBOUNCE_CAP_MS`). The changes that arrive while it waits join the run already booked, without delaying it. See the `recompute` keys of the [configuration](/reference/opencrq/configuration/#recompute). A kind whose **Health** stays **Failing** has its reason in the **Errors** of its last run.

## What's next

- [OpenCRQ background processes](/reference/opencrq/processes/), what each kind of job does and when it runs.
- [Let integrations sign in with service accounts](/opencrq/administer/service-accounts/), the accounts the connectors' syncs run as.
- [Configure OpenCRQ](/deploy/configure/opencrq/), for the worker and the retention settings.
