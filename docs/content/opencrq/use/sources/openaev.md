---
title: Import OpenAEV results
description: Bring the assets OpenAEV knows and the outcome of its simulations into OpenCRQ, so that your controls are priced on how they held when tested.
sidebar_position: 2
doc_type: how-to
products: [opencrq, openaev]
personas: [admin, validation-engineer, risk-manager]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

A control declared strong is an assumption until an attack tests it. The OpenAEV connector imports the outcome of the simulations OpenAEV ran on your assets: which technique was prevented or detected, by which kind of security platform, which CVEs OpenAEV found, what its post-quantum TLS check found, and the other weaknesses its injectors report. OpenCRQ lands them as findings on your assets and audits your controls with them, technique by technique: where a control held less often than you declared, the price of a scenario reads it weaker. This page connects an OpenAEV instance to a tenant and says what comes in. For the model behind the price, read [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).

## What the connector imports

- **The asset inventory of OpenAEV**: every asset it knows, whatever its category and whether or not a simulation targeted it, except its security platforms, which detect rather than get attacked. Each comes with its name, category, criticality, internet exposure and tags; an endpoint with its hostname, addresses, platform and architecture, and the cloud provider, type and region when it has them; an AI target with its provider, endpoint, model and modality. The assets OpenAEV tags `github-state:archived` or `github-state:deleted`, those of a GitHub repository archived or gone from GitHub, are left out, and an asset that gets one of these tags leaves OpenCRQ as a deleted asset does: see [What goes stale, and when](#what-goes-stale-and-when).
- **The results of finished simulations**, per asset, scenario, technique and expectation (prevention or detection), one per type of security platform that reported on it, such as an EDR or a SIEM. A technique counts as exposed on a prevention result when a platform type did not prevent it, and on a detection result when it did not detect it. When no security platform type reported on an expectation, OpenCRQ records one result under the type `unknown`, exposed unless OpenAEV marked the expectation a success. With the snapshot export off, only an expectation OpenAEV marked a success or a failure brings a result: one still pending, or partial, brings nothing. Each result keeps the link to its simulation and its inject. A result on a technique that OpenCRQ's MITRE ATT&CK catalog does not hold is skipped. A simulation that is scheduled, running, paused or canceled brings nothing yet.
- **The CVEs OpenAEV found on each asset**, from its findings. A finding counts when its type is `CVE` and its value, trimmed and put in upper case, is a well-formed CVE identifier, such as `CVE-2024-1234`. With the snapshot export off, a finding of type `Vulnerability` whose name holds a CVE identifier counts too, unless its status says not vulnerable. OpenAEV brings no CVSS score and no exploit information with a CVE. Each CVE finding reads `Reported by OpenAEV in simulation <name>`, or `Reported by OpenAEV` when an atomic testing found it. With the snapshot export, OpenAEV keeps reporting a CVE whose finding was deleted there, so the CVE stays on the asset in OpenCRQ. With it off, the CVE stays until a run brings another CVE for that asset.
- **The post-quantum TLS checks OpenAEV ran on your assets**, with or without the snapshot export: the atomic testings and the injects of finished simulations whose injector is `openaev_tls_pqc`. Each defect a check found on a port of an asset becomes a misconfiguration finding, such as **Weak certificate (port 443)**: see [Read what fixing a misconfiguration is worth](/opencrq/use/attack-surface/findings/#read-what-fixing-a-misconfiguration-is-worth). Each check also leaves a verdict on each asset it reached, which measures the **Post-Quantum Cryptography** control, as [How the post-quantum TLS checks measure Post-Quantum Cryptography](#how-the-post-quantum-tls-checks-measure-post-quantum-cryptography) describes.
- **The other weaknesses OpenAEV's injectors report on each asset**, when OpenAEV serves its snapshot export: each finding of type `Weakness`, except those of the post-quantum TLS check, whose defects the previous item brings. Each becomes a misconfiguration finding of the check **OpenAEV injector weakness (openaev-weakness)**, one per asset and weakness, named in the injector's own words, such as `SMB signing not required`, cut at 500 characters. It has no port, reads `Reported by OpenAEV in simulation <name>`, and has no score. No control measures it, so its page shows no **What fixing it is worth**: see [Read the weaknesses that name no CVE](/opencrq/use/attack-surface/findings/#read-the-weaknesses-that-name-no-cve). The export of OpenAEV 3.261210.0 carries CVE findings only: with that version, no weakness arrives.
- **The verdict of the vulnerability scans OpenAEV ran on each asset**, when OpenAEV serves its snapshot export: whether the latest scan of each scenario came back clean. They make no finding; they measure the **Patch Management** control, as [How the vulnerability scans measure Patch Management](#how-the-vulnerability-scans-measure-patch-management) describes.
- **The markings of each asset**, when OpenAEV enforces markings, that is when its `MARKING` preview feature is on, alone or with every preview feature (`*`). OpenCRQ copies the marking definitions the OpenAEV user is cleared for, and a member reads an asset only when cleared for all its markings: see [Limit what people see with markings](/opencrq/administer/users-and-roles/#limit-what-people-see-with-markings). A marking OpenCRQ cannot match hides the asset from everyone but the super administrator. With markings off in OpenAEV, its default, every asset comes unmarked, and every member of the tenant reads it, as every user of OpenAEV does. A run that reads the inventory first asks OpenAEV's public settings whether markings are on. An OpenAEV that answers `404` there counts as markings off. Any other failure, such as an error, a refusal or no answer in time, fails the run before it writes an asset, rather than import the assets unmarked.

Two things are not imported:

- **The posture score** of an asset. OpenCRQ computes the **OpenAEV Posture** of an asset's page from what the sync stored: how many of its OpenAEV findings held at their latest test, and how many found it exposed. It never asks OpenAEV live, and the asset's page shows no **OpenAEV Posture** tile until an OpenAEV test reports on the asset.
- **Credentials of AI targets**: their token and configuration are never read into OpenCRQ.

A machine that OpenAEV and Microsoft Defender both report becomes one asset in OpenCRQ when it recognizes it in both reports, such as through the Defender device id the OpenAEV agent of a Defender executor carries, or the same fully qualified host name when no other machine of that name tells them apart. An asset XTM One pushes, such as a web application or an endpoint OpenAEV also reports, joins the asset OpenAEV reports the same way, or first through the OpenAEV record it names: see [How OpenCRQ recognizes one asset in two reports](/opencrq/concepts/asset-consolidation/#how-opencrq-recognizes-one-asset-in-two-reports) and [Import assets from Microsoft Defender](/opencrq/use/sources/microsoft-defender/). When one asset XTM One pushes names records of OpenAEV or of another integration that sit on two assets or more, OpenCRQ merges those assets for good, unless it finds a reason to keep them apart, such as two different hardware UUIDs: see [Assets one XTM One push names as the same](/opencrq/concepts/asset-consolidation/#assets-one-xtm-one-push-names-as-the-same).

## How often it runs

The connector is a job of the tenant, run **Every hour** by default. You can set another schedule, down to every hour, or **Manual only**, and **Sync now** runs it at any time. With OpenAEV's default settings, each run:

1. reads the whole inventory of OpenAEV again,
2. reads the CVE findings updated since the last completed run, never more than 7 days back,
3. reads the simulations finished since the last completed run, the oldest first, never more than 7 days back. The first run therefore reads the CVE findings and the simulations of the last 7 days, not older ones,
4. retires what a newer simulation of the same scenario no longer reports on an asset it played: the finding is dismissed as **No longer reported by OpenAEV**, and comes back by itself if OpenAEV reports it again,
5. reads the finished post-quantum TLS checks that changed since the start of the last reading that completed, never more than 30 days back: the first run reads those of the last 30 days,
6. fetches the description of the assets OpenAEV serves one by one, such as web applications and identities, within a budget of 500 calls per run: see [Limits on a large estate](#limits-on-a-large-estate).

A run stops after 30 minutes and is tried again, up to 3 attempts, each going on from where the previous one stopped. When the third stops too, the run lands in the **Dead-letter queue**, and the next run reads again from the last completed run. A run that fails because OpenAEV did not answer, or answered with an error of its own, is tried again, up to 3 attempts. A refusal from OpenAEV, such as a `401` or a `403`, fails the run at once. A result on an asset the inventory did not return is dropped, not imported on an asset created on the spot.

When OpenAEV serves its snapshot export, the connector reads it instead, at the same schedule. OpenAEV serves it only with a preview feature on, which it leaves off by default and xtm-docker turns on: see [Read the snapshot export of OpenAEV](#read-the-snapshot-export-of-openaev).

## Before you start

- In OpenCRQ, your role has the **Manage Security** capability, to change the connector's account or schedule.
- In OpenAEV, a user for OpenCRQ whose role has these capabilities:
  - **Access assets**, to read the inventory. Without it, the run fails.
  - **Access findings**, to read the CVEs. Without it, the run brings no CVE, and the next run reads the same window again.
  - **Access assessment**, so that it sees every scenario, simulation and atomic testing of each OpenAEV tenant the user is a member of, the post-quantum TLS checks included. Without it, the user sees only the simulations and atomic testings it was granted, and no result or check arrives for the others, with no error to say why.

  When OpenAEV serves its snapshot export, the role needs another capability: see [Read the snapshot export of OpenAEV](#read-the-snapshot-export-of-openaev).
- In OpenAEV, that user is a member only of the OpenAEV tenants that should feed this OpenCRQ tenant. At each run, the connector lists every OpenAEV tenant its user is a member of. It imports the assets, results and CVEs of each of them into this one OpenCRQ tenant, and prices its scenarios on them all. A user of several OpenAEV tenants therefore mixes their assets in one OpenCRQ tenant, and two OpenCRQ tenants given the same token each import all of them. To attach a user to a tenant or detach it, see [Give people access](/openaev/administer/multi-tenancy/#give-people-access). xtm-docker gives the first tenant, `01a043da-ff47-72c2-aaa4-7da56d85c83e`, the token of OpenAEV's admin user: every OpenAEV tenant that admin is a member of feeds it, the default one and those it created or was added to.
- The deployment of OpenCRQ carries the OpenAEV URL and that user's token for your tenant:

  | Variable | What it holds |
  | --- | --- |
  | `CONNECTORS__OPENAEV__<tenant-uuid>__URL` | The base URL of the OpenAEV instance |
  | `CONNECTORS__OPENAEV__<tenant-uuid>__TOKEN` | The API token of the OpenAEV user. Pass it through a secret store |

  The tenant's id is the first segment of the address of OpenCRQ once you are signed in to that tenant. Set both together, with a valid URL: with one alone, OpenCRQ does not start. Until the deployment carries them, the connector page shows **Unavailable** and says **Add this connector to your deployment configuration to use it.** **Configure**, on the **OpenAEV** tile of the **Assets** or **Defenses** step of **Get started**, shows both variables with the tenant's id filled in, and **Copy** copies them. See the [configuration reference](/reference/opencrq/configuration/#connectors).

## Connect OpenAEV to your tenant

Once the variables are set, OpenCRQ binds the connector at its next start, under a service account it creates, `OpenAEV (deployment)`, in the **Connectors** group. The **OpenAEV** card, under **Simulation** on the **Deployed** tab of :menu[Integrations], then reads **Never synced**, and the connector runs **Every hour**. An account you bound yourself is never replaced at start.

OpenCRQ does this at every start, not only the first, as long as the variables are set. A start gives `OpenAEV (deployment)` back its name, its description and the **Connectors** group, and keeps its **Active** state, its tokens and the groups you added. A start also binds the OpenAEV connector again whenever it has no account: after you clear its **Service account** in **Configure**, the next start binds `OpenAEV (deployment)` again. The connector then runs on its **Frequency** again: a start never changes the **Frequency**.

To stop the OpenAEV connector for good, set its **Frequency** to **Manual only**, which a restart keeps, or remove its variables from the deployment. Clearing its account stops its runs only until the next start.

To change the account or the schedule:

:::steps
1. Open :menu[Integrations], stay on the **Deployed** tab, and click the **OpenAEV** card, under **Simulation**.
2. Click **Configure**.
3. Under **Service account**, keep the account the connector writes the findings as, such as `OpenAEV (deployment)`, or choose another: **Use an existing service account** picks one of the tenant's accounts, and **Create a new service account** creates one with the integration, in the **Connectors** group, `OpenAEV connector` by default.
4. Under **Schedule**, keep **Every hour** in **Frequency**, or choose another. **Next run** shows when the schedule runs next.

   ::screenshot{id=opencrq-openaev-configure alt="The Configure integration panel of the OpenAEV connector: the Service account to choose, and the Schedule with Every hour as the frequency and the next run on Apr 12, 2026, 11:00 AM (UTC)."}

5. Click **Save**. The state reads **Never synced**.
6. Click **Sync now** to run it without waiting for the schedule. The state reads **Syncing**, then **Healthy**.
:::

On a tenant whose **Get started** is open, the **Assets** and **Defenses** steps offer the same fields: click **Configure** on the **OpenAEV** tile, keep or choose the **Service account** and the **Schedule**, and click **Save**. The tile of the **Assets** step counts the assets OpenAEV brought in; the tile of the **Defenses** step says **Assesses the controls its simulations test.** and carries no count. **Follow in Integrations** opens the connector's page. Without **Manage Security**, the panel says **An administrator configures this connector.**

:::example[Price the front desks on the latest phishing simulation]
Grand Meridian's validation team simulates Velvet Harbor's phishing and credential theft on the front-desk workstations of its French hotels, in an OpenAEV instance at `https://openaev.example.com`. The risk manager wants the data breach on guest records priced on what those results show, not on declared strengths alone.

In OpenAEV, the administrator gives a user `OpenCRQ reader` a role with **Access assets**, **Access findings** and **Access assessment**, and generates its token. The platform engineer sets the entry of Grand Meridian's tenant, `01a043da-ff47-72c2-aaa4-7da56d85c83e`:

```yaml
services:
  opencrq:
    environment:
      - CONNECTORS__OPENAEV__01a043da-ff47-72c2-aaa4-7da56d85c83e__URL=https://openaev.example.com
      - CONNECTORS__OPENAEV__01a043da-ff47-72c2-aaa4-7da56d85c83e__TOKEN=${GRAND_MERIDIAN_OPENAEV_TOKEN}
```

After the restart, the **OpenAEV** card reads **Never synced**, bound to `OpenAEV (deployment)`. The administrator opens it and clicks **Sync now**.

The first run imports the workstations OpenAEV knows, the CVEs it found or updated on them in the last 7 days, and the simulations finished in the last 7 days. Each technique the EDR did not prevent, or did not detect, becomes a finding on the workstation it reached. On those techniques, the EDR's **Engine efficacy** falls below its declaration, by as much as the tests fell short and in proportion to the share of the scope's hosts they ran on. The scenarios that reach the front desks are priced again on that efficacy. Every hour after that, a new simulation of the same scenario updates the findings.

This is OpenAEV with its default settings. xtm-docker turns on OpenAEV's snapshot export: there, the role takes **Access observation snapshots** instead of **Access findings**, and the first run reads the whole export, not the last 7 days (see [Read the snapshot export of OpenAEV](#read-the-snapshot-export-of-openaev)).
:::

## Check that it works

1. On the connector page, the state reads **Healthy**, and the **Details** card of the **Overview** tab shows the **Last run**, its **Status**, its **Duration** and the number **Processed**. It also shows the **Last inventory**, when the last read of the whole inventory ended, and the **Next inventory**: a day after it, or **At the next run** when one is due or asked for.
2. The **Works** tab lists each run, and the **Logs** tab what it did. When the connector reads the snapshot export, each run of the **Works** tab also counts what each step read: under **Inventory, full read**, the **Assets read**, **Assets written**, **Assets removed** and **Assets skipped**; under **Observations, incremental read**, or **Observations, full read**, the same counts of results, CVEs and weaknesses, from **Findings read** to **Findings skipped**. An observation is skipped when it wrote nothing, such as a result on an asset the inventory does not hold. **Findings written** also counts the misconfiguration findings of the post-quantum TLS checks, which **Findings read** does not count: it can exceed it. See [Follow the background jobs and run one again](/opencrq/administer/background-jobs/).
3. :menu[Assets] lists the assets of OpenAEV, and :menu[Findings] the results, the CVEs and the misconfigurations. An asset a post-quantum TLS check reached shows a **Post-quantum TLS check** card on its **Overview**: see [Read the post-quantum TLS check of an asset](/opencrq/use/attack-surface/assets/#read-the-post-quantum-tls-check-of-an-asset).

If no result arrives while the inventory does, check that the user's role has **Access assessment**: without it, OpenAEV returns no simulation and no error.

## Start over

**Reset state**, in the **More actions** menu of the connector page, makes the next run read again everything the connector can see, instead of what changed since the last run: the CVE findings and the simulations of the last 7 days, or the whole snapshot export when OpenAEV serves it, and the post-quantum TLS checks of the last 30 days. It requires the **Manage Security** capability.

No asset and no finding already imported is removed. The verdicts are, until the next run reads them again: those of the vulnerability scans, which the whole export brings back, and those of the post-quantum TLS checks, of which only the last 30 days come back. An asset whose only checks are older loses its **Post-quantum TLS check** card, and counts again at your declared coverage of **Post-Quantum Cryptography**.

## Read the inventory again now

When the connector reads the [snapshot export](#read-the-snapshot-export-of-openaev), it reads the whole inventory of OpenAEV once a day. To bring in the assets OpenAEV added, and let go of the ones it deleted, without waiting for that read:

:::steps
1. Open :menu[Integrations], stay on the **Deployed** tab, and click the **OpenAEV** card, under **Simulation**.
2. Open the **More actions** menu and click **Run inventory now**. OpenCRQ says **Inventory requested. The next run reads every asset again.** and books a run at once.
3. On the **Overview** tab, **Next inventory** reads **At the next run**. Once that run has read the inventory, **Last inventory** gives the time it ended, and **Next inventory** a day later.
:::

**Run inventory now** requires the **Manage Security** capability, and shows only on a connector switched on. When a run is already booked or under way, that run reads the inventory, or the next one when it has already read its assets. Unlike **Reset state**, it reads nothing else again: the results and the CVEs carry on from where the last run stopped. With the snapshot export off, every run reads the whole inventory already.

## Read the snapshot export of OpenAEV

When OpenAEV's `BULK_SNAPSHOT_EXPORT` preview feature is on (`openaev.enabled-dev-features=BULK_SNAPSHOT_EXPORT` in OpenAEV's configuration), OpenAEV serves a snapshot export of its results and CVEs. OpenAEV leaves it off by default; xtm-docker turns it on. The connector then reads that export instead of the simulations and the findings. Nothing is set in OpenCRQ: each run asks OpenAEV for the export first, so turning the feature on or off in OpenAEV takes effect at the next run.

A `404` on the snapshot routes means the feature is off: the run reads the simulations and the findings, as in [How often it runs](#how-often-it-runs), and the log says `OpenAEV answers 404 on the snapshot routes, its BULK_SNAPSHOT_EXPORT preview feature is off: reading exercises and findings instead`. A `403` is not taken for a feature that is off: see the capability below.

While a run is in progress, the **Current step** of its row in the **Works** tab says which way it reads: a run that reads the simulations and the findings starts with `OpenAEV snapshot export is off, reading exercises and findings`, and a run that reads the export shows `Reading OpenAEV attack observations of tenant …` when it reaches the results, then `Reading OpenAEV tls-pqc checks of tenant …` when it reaches the post-quantum TLS checks.

The role of the OpenAEV user then needs:

- **Access observation snapshots**, to read the export. OpenAEV shows this capability in its role screen only while the feature is on. Without it, OpenAEV answers `403`: the run fails at once, without a new attempt and without falling back to the simulations and the findings, and says `OpenAEV refused the snapshot request: the account lacks the ACCESS_SNAPSHOT_OBSERVATION capability`.
- **Access assets** and **Access assessment**, as in [Before you start](#before-you-start). **Access findings** is not used.

Each run then:

1. rebuilds the inventory once a day, not at every run, or when you ask for it with **Run inventory now** (see [Read the inventory again now](#read-the-inventory-again-now)). With it, the connector imports the asset groups of OpenAEV with their members, and the attack paths of its simulations: see [Find the assets of a group](/opencrq/use/attack-surface/assets/#find-the-assets-of-a-group) and [Read access relations and events](/opencrq/use/attack-surface/assets/#read-access-relations-and-events). A run also rebuilds it when the export names an asset the connector does not have on file; an observation whose asset is still unknown afterwards is skipped, and the run moves on: it arrives once OpenAEV updates it, or at the next full read,
2. reads the results and the CVEs that changed since the previous run, from where it stopped, with no 7-day window,
3. reads the whole export again every 7 days. That full read retires the assets, scenarios and techniques OpenAEV deleted only when, at its end, OpenAEV reports its snapshot ready. Otherwise nothing is removed, and the connector reads the whole export again a day later,
4. reads the post-quantum TLS checks of each OpenAEV tenant, which the export does not carry, as with the export off: see [How the post-quantum TLS checks measure Post-Quantum Cryptography](#how-the-post-quantum-tls-checks-measure-post-quantum-cryptography).

The first run, and the first run after **Reset state**, read the whole export: results and CVEs older than 7 days arrive too. On a large estate, this takes several runs. The post-quantum TLS checks still go back 30 days at most.

## How the vulnerability scans measure Patch Management

OpenAEV runs vulnerability scans on your assets as recurring scenarios. When the connector reads the [snapshot export](#read-the-snapshot-export-of-openaev), it keeps, for each asset and each scenario, the verdict of the latest finished scan: clean when OpenAEV marks its vulnerability expectation a success, found something for any other verdict, a partial one included. A scan still waiting for its verdict counts for nothing, and an older scan that arrives late never replaces a newer one. A verdict makes no finding in OpenCRQ. With the snapshot export off, the connector reads no verdict.

From these verdicts, OpenCRQ reads the **Patch Management** control of the tenant, on the axes left on **Auto**: the coverage is the share of the assets OpenAEV knows that a scan reached in the last 35 days, and the strength depends on how many of them came back clean. A tenant that never assessed **Patch Management** gets its axes from the scans, on **Auto**. An axis you set by hand is never changed. [Declare a control for a risk scope](/opencrq/use/defenses/controls/#declare-a-control-for-a-risk-scope) gives the levels the scans read and how they weigh beside Drata and your compliance answers.

OpenCRQ reads the scans again as soon as a run brings a new verdict, and once a day, so a scan older than 35 days stops counting within a day. The scenarios **Patch Management** protects are then priced again.

## How the post-quantum TLS checks measure Post-Quantum Cryptography

OpenAEV's post-quantum TLS check tests, port by port, whether the services of an asset negotiate a hybrid post-quantum key exchange. The connector reads it at every run, whether or not OpenAEV serves its [snapshot export](#read-the-snapshot-export-of-openaev): the atomic testings, and the injects of the simulations OpenAEV marks finished, whose injector is `openaev_tls_pqc`. It reads those that changed since the start of the last reading that completed, never more than 30 days back. An inject still in draft, queued, pending or running brings nothing yet.

A check reached the assets it reported a defect on, and those it left an execution trace on in OpenAEV. A check that left no trace at all is taken to have also reached the assets it targeted, and the members of the asset groups it targeted when it is the latest check of that group. A check that ended in error reached only the assets it reported a defect on. An asset OpenCRQ does not hold, and a target that is no asset, such as a manual one, are skipped.

For each asset a check reached, the connector records a verdict:

- **Failed** when the check found no hybrid post-quantum key exchange, or a failed TLS handshake, on any port of the asset.
- **Skipped** when it found neither, but OpenAEV says the check did not test the asset, or did not check one of its ports.
- **Passed** otherwise. The other defects, such as a legacy TLS protocol accepted or a weak certificate, are findings: they never fail the asset.

The defects of the latest check of each asset become its misconfiguration findings, and those that check no longer reports are dismissed. A check older than the one the asset already holds is not read as its latest.

In a **Harvest Now, Decrypt Later** scenario, OpenCRQ measures **Post-Quantum Cryptography** on the assets that carry the scenario's data, whatever you declared. The latest verdict that passed or failed an asset decides whether it counts as protected: a skipped check changes nothing, and an asset no check passed or failed counts at your declared coverage. A strength declared **Absent** reads **Hybrid offered** in that scenario as soon as one of these assets passes. See [Declare post-quantum cryptography](/opencrq/use/defenses/controls/#declare-post-quantum-cryptography), and [Read the post-quantum TLS check of an asset](/opencrq/use/attack-surface/assets/#read-the-post-quantum-tls-check-of-an-asset) for the verdicts of one asset.

When OpenAEV deletes the test a verdict came from, such as an atomic testing relaunched since, a later run notes it, and the verdict then links to the asset in OpenAEV instead of the test. A reading that fails for an OpenAEV tenant leaves its misconfigurations and verdicts as they were, without failing the run, and writes `OpenAEV tls-pqc checks could not be read, leaving the misconfigurations and verdicts of this tenant untouched` in its **Logs**: the next run reads the same window again.

## What goes stale, and when

A result, a CVE or a misconfiguration that OpenAEV no longer reports is not deleted, unless its asset leaves OpenCRQ: its finding is dismissed as **No longer reported by OpenAEV**, or **No longer reported by the latest OpenAEV tls-pqc check** for a misconfiguration of a post-quantum TLS check, and comes back by itself if OpenAEV reports it again. What dismisses it depends on what changed in OpenAEV, and on whether the connector reads the [snapshot export](#read-the-snapshot-export-of-openaev):

| What changed in OpenAEV | Snapshot export off | Snapshot export on |
| --- | --- | --- |
| A scenario was played again | Once the new simulation has finished, the results it no longer reports on the assets it played are dismissed | The same: only a finished simulation that started later replaces the results of an earlier one, and a replay still running retires nothing |
| A CVE or a weakness is no longer found on an asset | A run that brings at least one CVE for an asset dismisses the CVEs of that asset it did not bring. An asset that brings no CVE at all keeps the ones it had. No weakness arrives with the snapshot export off | The same between two full reads, a weakness counting as a CVE: a run that brings at least one CVE or weakness for an asset dismisses the CVEs and weaknesses of that asset it did not bring. A full read that ends with the snapshot ready dismisses every CVE and weakness it did not bring |
| An asset was deleted | The next complete inventory, at every run, dismisses its CVEs and removes OpenAEV's record of the asset. The asset then leaves OpenCRQ with its findings, unless it is kept. A kept asset keeps its results | The same, at the inventory read once a day or asked with **Run inventory now**, its weaknesses dismissed with its CVEs. The results of a kept asset are dismissed by the next full read that ends with the snapshot ready |
| A GitHub repository was archived or deleted | Its assets, which OpenAEV tags `github-state:archived` or `github-state:deleted`, go as a deleted asset does, at the next inventory, complete or not | The same |
| A scenario was deleted | Its results stay | Its results are dismissed by the next full read that ends with the snapshot ready |
| A post-quantum TLS check ran again on an asset | Once the new check has finished, the misconfigurations it no longer reports on that asset are dismissed | The same |

An inventory is complete when it read every page, listed at least one asset, and listed as many assets as OpenAEV counted. The connector then asks OpenAEV by id for each asset it no longer listed, and takes for deleted only those OpenAEV no longer finds. When the count changed while the inventory was read, the log says `OpenAEV asset inventory changed while it was read: no unlisted asset is unregistered in this run`, and no asset missing from the listing goes in that run.

A deleted asset is kept when another integration still reports it, such as Microsoft Defender: it then takes its values from that one. It is also kept when a person put something into it, such as an owner, a value or a tag set by hand, a link made by hand, a mapping into a risk scope, or a finding attached or changed by hand: it then keeps the last values OpenAEV reported. See [One asset, one record per source](/opencrq/concepts/asset-consolidation/#one-asset-one-record-per-source).

## Limits on a large estate

- **The inventory reads at most 1,000 pages of 100 assets** per OpenAEV tenant. Past 100,000 assets it is truncated, the log says `OpenAEV asset inventory truncated: pagination reached max pages`, and the results and CVEs of the assets left out are dropped. A truncated inventory dismisses nothing for a missing asset.
- **The descriptions of the assets OpenAEV serves one by one** are fetched 8 calls at a time, within 500 calls per run, shared evenly among the OpenAEV tenants, what one tenant leaves going to the next. The assets never described come first, then the ones described longest ago; an asset described less than 24 hours ago waits. With one OpenAEV tenant, N such assets take about N/500 runs to be described.
- **A run stops after 30 minutes**. With the snapshot export, the next run resumes where it stopped, so the first sync of a large estate takes several runs. With it off, only the attempts of the same run, up to 3, go on from where it stopped. After them, the next run reads again from the last completed run.
- **The post-quantum TLS checks go back 30 days at most**: after an outage longer than that, or a **Reset state**, a check older than 30 days is never read. A reading that the 30-minute limit cuts short is read again in full by the next run.

## What's next

- [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/)
- [Review the findings on your assets](/opencrq/use/attack-surface/findings/)
- [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/)
- [OpenCRQ connectors](/reference/opencrq/connectors/) and the [configuration reference](/reference/opencrq/configuration/#connectors)
