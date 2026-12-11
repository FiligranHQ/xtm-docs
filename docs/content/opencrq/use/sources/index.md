---
title: Connect the sources that feed OpenCRQ
description: Find OpenCRQ's connectors in Integrations, read the state of each, bind its service account, set when it runs, and run, retry or reset it.
sidebar_position: 0
doc_type: how-to
products: [opencrq]
personas: [admin, platform-engineer, risk-manager]
owner: docs-opencrq
last_reviewed: 2026-12-10
---

OpenCRQ prices a risk scenario from what its sources bring: the CVEs on your assets and how likely they are to be exploited, the assets and findings of your estate, the results of your simulations, the readiness of your controls, and the threats that target your company. Each source is a connector, listed in :menu[Integrations]. This page finds a connector, reads its state, turns it on, sets when it runs and runs it. The page of each connector gives what it imports and the credentials it needs.

## The connectors

| Connector | Domain | What it brings | Default schedule | Shortest schedule |
| --- | --- | --- | --- | --- |
| NIST NVD CVE | Vulnerability | CVE details | Every day at 06:00 UTC | Every 6 hours |
| FIRST EPSS | Vulnerability | How likely each CVE is to be exploited | Every day at 06:00 UTC | Every 12 hours |
| CISA Known Exploited Vulnerabilities (KEV) | Vulnerability | The CVEs exploited in the wild | Every day at 06:00 UTC | Every 6 hours |
| [Microsoft Defender](/opencrq/use/sources/microsoft-defender/) | Vulnerability | Supporting assets and findings | Every 6 hours | Every hour |
| [OpenAEV](/opencrq/use/sources/openaev/) | Simulation | Supporting assets and findings | Every hour | Every hour |
| [Drata](/opencrq/use/sources/drata/) | Compliance | Capability assessments | Every day at 06:00 UTC | Every 6 hours |
| [OpenCTI](/opencrq/use/sources/opencti/) | Threat intelligence | Threats, from a live stream | None: it reads the stream as it comes | None |
| OpenCRQ Default Threats | Threat intelligence | Threat groups and campaigns derived from MITRE ATT&CK | Every day at 06:00 UTC | Every hour |

The three CVE feeds are public: every tenant has them, with no credentials to set. They enrich the CVEs a tenant already holds and never bring one into its scope: CVEs come from the connectors that report findings, from the threats that name them, or from a finding added by hand. [How CVE sources weigh your vulnerabilities](/opencrq/use/sources/vulnerability-sources/) explains what each one changes in the score.

Microsoft Defender, OpenAEV, Drata and OpenCTI connect to a service of your own: the deployment sets their credentials, per tenant, in `CONNECTORS__<SOURCE>__<tenant-uuid>__...` variables, as each connector's page explains. OpenCRQ Default Threats reads OpenCRQ's public threat dataset, or the mirror the deployment points to in `CONNECTORS__DEFAULT_THREATS__DATASET_URL`, and is off when that variable is set empty: [Retire the Default Threats](/opencrq/use/sources/opencti/#retire-the-default-threats) when OpenCTI brings your threats.

## Before you start

- In OpenCRQ, your role has the **Manage Security** capability: :menu[Integrations] shows only to it.
- For Microsoft Defender, OpenAEV, Drata or OpenCTI, the deployment has set the credentials of your tenant: see the [configuration reference](/reference/opencrq/configuration/#connectors).

## Find a connector

Open :menu[Integrations]. It opens on the **Deployed** tab: the connectors the deployment gives your tenant. The **Available** tab holds the others, each with the note "Add this connector to your deployment configuration to use it."; the page of such a connector reads **Unavailable**.

::screenshot{id=opencrq-integrations alt="The Deployed tab of Integrations: the figures of the connectors above their cards, grouped by domain, each card with its mechanism, its state, the objects it counted, its last run and its next run."}

Above the cards, **Configured connectors** counts the connectors that are set up and switched on, apart from OpenCRQ Default Threats, and **Queued runs**, **Running now**, **Ingestion rate**, **Stream catch-up** and **Records ingested** follow what they import. **Records ingested** counts every CVE the tenant holds, and the assets, findings and Drata assessments the connectors brought, those your markings hide from you included. Of the threats read from OpenCTI, it counts only the ones your markings let you read. The banner "No worker is answering. Queued runs will not advance." means the process that runs the jobs is down: no run starts until it is back.

To narrow the list, choose in the panel on the left a **Domain**, a **Scope** or, on the **Deployed** tab, a **Status**, or search by name and description. **Needs attention first** sorts the failing connectors to the top, then the ones that never synced. **Cards view** and **Lines view** switch the layout.

Each card gives the connector's mechanism, **Scheduled pull** or **Live stream**, its state, and three figures:

- **Objects**: what the last run counted, as done and total when the total is known.
- **Last run**: how long ago the last run happened, **Running** while one is under way, or **Never**.
- **Next run**: when the schedule starts the next one, or **Manual** when it runs only on demand.

Click a card to open the connector's page: its **Overview**, its runs on **Works** (**Stream** for OpenCTI), and its **Logs**.

## Read a connector's state

The state on the card and on the connector's page tells what to do next. Hover it for the hint.

| State | What it means | What to do |
| --- | --- | --- |
| **Unavailable** | The deployment has no credentials for this connector in your tenant | Ask the platform engineer to add them |
| **Not configured** | No service account is bound to it | Click **Configure** and bind one |
| **Never synced** | Nothing has been imported yet, or the connector is switched off | Click **Sync now**, or turn it on with **Configure** |
| **Syncing** | A run is under way | Wait for it to end |
| **Healthy** | The last run went through, even when it ended **Partial** or was cancelled | Nothing |
| **Failing** | The last run landed in the dead-letter queue: it failed its last attempt, or met an error another attempt cannot fix | Read the **Logs**, fix the cause, then click **Retry** |

The OpenCTI stream reads **Failing** when OpenCTI refuses its token, **Syncing** while it catches up with the stream, and **Healthy** once it reads the live events.

## Turn a connector on

:::steps
1. Open :menu[Integrations], stay on the **Deployed** tab, and click the connector's card. Its state reads **Not configured**.
2. Click **Configure**. OpenCTI and OpenCRQ Default Threats have their own form: see [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/).
3. Under **Service account**, keep **Create a new service account**, named after the connector in **Service account name**, or choose **Use an existing service account** and pick it in **Service account**. The new account is created with the integration, in the **Connectors** group. The connector writes what it imports as this account.
4. Under **Schedule**, keep the default in **Frequency** or choose another (see [Set when it runs](#set-when-it-runs)).
5. Click **Save**, then **Sync now** to run it without waiting for the schedule.
:::

::screenshot{id=opencrq-sources-nist-configure alt="The Configure integration drawer of NIST NVD CVE: a new service account named NIST NVD CVE connector, and a schedule of every day at 06:00 UTC with the date of its next run."}

When the deployment gives a tenant an OpenCTI or an OpenAEV connection, OpenCRQ binds the connector nobody configured by itself: these connectors may already read **Never synced** or **Healthy**. OpenCRQ binds `OpenAEV (deployment)` at each start. For OpenCTI, the background job `opencti-deployment-stream` binds `OpenCTI (deployment)` when a worker starts, then again every 5 minutes while the tenant is not connected: an OpenCTI that starts after OpenCRQ, or a token granted its rights later, connects without a restart. A service account an administrator binds is never replaced. To unbind Microsoft Defender, OpenAEV, Drata or a CVE feed, choose **Use an existing service account** and empty **Service account**. An OpenAEV connection the deployment provides is bound to `OpenAEV (deployment)` again at the next start: to stop it for good, remove its `CONNECTORS__OPENAEV__<tenant-uuid>__...` variables, or set its **Frequency** to **Manual only**.

## Set when it runs

**Frequency** offers **Manual only**, **Every hour**, **Every 6 hours**, **Every 12 hours**, **Every day** and **Every week**, from the shortest schedule the connector allows (see [The connectors](#the-connectors)).

- **Every day** and **Every week** take a **Time**, as `HH:MM`, and a **Time zone**; **Every week** also takes a **Day**. The run keeps that time on the clock when the time zone changes to or from daylight saving time.
- The shorter ones run at fixed times of the UTC day, counted from midnight: **Every 6 hours** runs at 00:00, 06:00, 12:00 and 18:00 UTC, whenever the last run happened.
- **Manual only** runs on **Sync now** alone.

**Next run** shows when the schedule starts the next run. Until you save a schedule, the connector runs on its default.

The CVE feeds also run when a CVE enters the tenant, whatever brings it, and even on **Manual only**: each feed with a service account bound starts one minute later, triggered by **Data change**, and reads the CVEs that entered in between too. See [How a run comes about](/opencrq/administer/background-jobs/#how-a-run-comes-about).

## Run, retry or reset a connector

The connector's page holds the actions on its runs:

- **Sync now** runs it at once. It is unavailable while a run is in flight, or while the connector is switched off or cannot run.
- **Cancel** stops the run in flight. **Manage Security** or **Platform Administration Access** cancels any run. Without them, you cancel only a run you started, and only until other requests wait on it: **Cancel** then stays greyed out, and its hint reads "Other requests are waiting on this run, so you can no longer cancel it."
- **Retry** queues again a run that landed in the dead-letter queue: "Run queued for another attempt."
- **Reconnect** opens the OpenCTI stream again: see [Reconnect or start over](/opencrq/use/sources/opencti/#reconnect-or-start-over).
- In the menu (⋮), **Reset state** makes the next run read everything the connector can see, not only what changed since the last run. Nothing already imported is removed. For the OpenCTI stream, it reads the stream again from its beginning.
- In the same menu, **Run inventory now**, for OpenAEV, makes the next run read every asset again: see [Import OpenAEV results](/opencrq/use/sources/openaev/).

A run stops at the connector's time limit, and a failed run is tried again up to its number of attempts. [Follow the background jobs and run one again](/opencrq/administer/background-jobs/) gives every run of every connector.

:::example[Turn on the NIST NVD CVE feed for Grand Meridian]
Grand Meridian Hotels imports the findings of its booking servers from OpenAEV into its tenant, Grand Meridian France. The risk manager wants each CVE on those servers to carry its details from NIST, refreshed every morning before the team's 08:00 review in Paris.

The administrator opens :menu[Integrations], chooses **Vulnerability** under **Domain**, and clicks NIST NVD CVE, which reads **Not configured**. In **Configure integration**, they keep **Create a new service account**, named `NIST NVD CVE connector`, keep **Every day**, set **Time** to `07:00` and **Time zone** to `Europe/Paris (UTC+01:00)` (`UTC+02:00` in summer), and click **Save**, then **Sync now**.

The card reads **Syncing**, then **Healthy**. Each morning at 07:00 Paris time, summer and winter, the feed refreshes the CVEs. When OpenAEV reports a new CVE in the afternoon, the feed runs one minute later, and the finding carries its NIST details at the next review.
:::

## Check that it works

1. On the connector's card, the state reads **Healthy** and **Last run** gives the time of the run.
2. On the connector's page, **Works** lists the run under the completed works, and **Details** on **Overview** gives its status, duration and how much it processed.
3. If the state reads **Failing**, the **Logs** tab gives the error of the run.

## What's next

- [How CVE sources weigh your vulnerabilities](/opencrq/use/sources/vulnerability-sources/)
- [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/), [Import OpenAEV results](/opencrq/use/sources/openaev/), [Import assets from Microsoft Defender](/opencrq/use/sources/microsoft-defender/) and [Import compliance readiness from Drata](/opencrq/use/sources/drata/)
- [Let integrations sign in with service accounts](/opencrq/administer/service-accounts/)
- [Follow the background jobs and run one again](/opencrq/administer/background-jobs/)
- [OpenCRQ connectors](/reference/opencrq/connectors/) and the [configuration reference](/reference/opencrq/configuration/#connectors)
