---
title: Check or stop the usage telemetry sent to Filigran
description: What anonymous usage counts OpenCRQ sends to Filigran, how and how often, what it never contains, where to see whether it is sent, how to tag it and how to stop it.
sidebar_position: 5
doc_type: how-to
products:
  - opencrq
personas: [admin, platform-engineer]
owner: docs-opencrq
last_reviewed: 2026-11-30
---

OpenCRQ sends anonymous usage telemetry to Filigran: totals over the whole instance, daily counts of a few actions and one on/off flag, which show how OpenCRQ is used, so that Filigran can decide what to improve. No name, no content of your tenants, assets or risk scenarios, and no figure of any one tenant leaves the instance. This page lists what is sent, how and how often, where to see whether it is sent, how to tag your instance, and how to stop it. It is not about observability metrics, the OpenTelemetry metrics you collect to watch your own deployment: see [Observability metrics](/deploy/operate/metrics/) for those.

## Before you start

- The **Usage telemetry** card of :menu[Settings > Parameters] shows whether usage telemetry is sent: every member of a tenant can read it. The log of the `opencrq` container gives the details.
- To tag or stop it, you control the environment of the `opencrq` service and can recreate it, or you control the outbound network of the instance.

## How it is sent

::diagram{id=opencrq-telemetry-flow}

| | |
| --- | --- |
| Destination | `https://telemetry.ocrq.filigran.io/v1/metrics`, over HTTPS |
| Format | OpenTelemetry metrics (OTLP over HTTP, JSON encoding), every value a gauge, with delta temporality |
| Sender | The process that runs the jobs: `worker` in the default `split` profile, or the one process of the `monolith` profile. The `http` process only counts |
| Frequency | One export every 6 hours for the whole instance. The sender checks every 5 minutes whether an export is due, and takes a lease in the database that lasts 6 hours: whatever the number of processes or containers that share the database, one export goes through every 6 hours, and a restart does not bring the next one forward. The next export comes at the first check 6 hours after the previous attempt, so up to 6 hours and 5 minutes later. The first export comes about 5 minutes after the first start |
| Check before each export | OpenCRQ posts an empty payload to the destination and waits up to 10 seconds for an HTTP 200 answer. Without it, nothing is sent: OpenCRQ records the attempt, and tries again 6 hours later |

One export covers the whole instance, every tenant together. The image of OpenCRQ sets `NODE_ENV=production`, which sends to the destination above. An instance run without it, from the source code for example, sends to Filigran's test collector, `telemetry.ocrq.staging.filigran.io`, instead, and every 3 hours when `NODE_ENV` is `development`.

The process that serves an event counts it as it happens, the `http` process for most of them, and adds it to the count of the day in the database: a restart loses none. The sender reads the totals and the daily counts just before each export, then records how the export went, which the **Usage telemetry** card shows (see [See whether it is sent](#see-whether-it-is-sent)).

## What is sent

Every export carries the identity of the instance, as OpenTelemetry resource attributes:

- `service.name`: always `opencrq-telemetry`.
- `service.version`: the version of OpenCRQ, such as `0.261216.0`.
- `service.instance.id`: a random identifier OpenCRQ creates at its first start and keeps in its database, across restarts and upgrades. It is no name of your organization, but it is the identifier OpenCRQ also registers with XTM One as its `platform_id`, and the one an XTM license names when it covers this instance alone.
- `service.instance.creation`: the time of that first start.
- `filigran.telemetry.tags`: the tags of `TELEMETRY__USAGE__TAGS`, only when you set them (see [Tag your instance](#tag-your-instance)).

Then the totals, each over every tenant of the instance, read from the database just before the export:

- **Edition**: `is_enterprise_edition`, `1` when the process that sends runs the Enterprise Edition, `0` otherwise. In the `split` and `monolith` profiles, that is the edition of the instance. A `worker` process started without the process manager that runs the `http` process beside it, in a container of its own for example, knows only a Filigran license installed on the instance: under a grant of XTM One alone, it sends `0`.
- **Platform**: `total_users_count`, `service_accounts_count`, `total_tenants_count`, `organizations_count`, `groups_count`, `roles_count` (tenant roles) and `platform_roles_count`. `active_users_7d_count` and `active_users_30d_count` count the users who signed in or renewed their session in the last 7 or 30 days: a person added who has never signed in is not one. `running_workers_count` counts the processes that run jobs and sent their heartbeat recently: the one process of the `monolith` profile is one, an `http` process never is.
- **Controls and findings**: `control_capabilities_count`, `control_capability_assessments_count` and `findings_count`.
- **Risk**: `risk_scenarios_count`, `crq_indicator_runs_count`, `loss_drivers_count`, `attack_outcomes_count` and `scenario_loss_estimates_count`. `crq_indicator_runs_count` counts the price runs OpenCRQ keeps. A run asked with **Run CRQ** is always stored. A run OpenCRQ books by itself after a change stores nothing when the scenario's latest run already answers it from the same inputs. The pass that reprices every scenario of a tenant (`crq-price-recompute`) stores nothing when the latest run was computed from the same inputs, or when its result equals the latest run's. Past a year, the runs are thinned to the last of each day, with a few exceptions (see [How long runs and logs are kept](/opencrq/administer/background-jobs/#how-long-runs-and-logs-are-kept)).
- **Assets**: `primary_assets_count`, `supporting_assets_count`, `attack_surfaces_count`, and the dependencies between assets, `support_to_primary_links_count` and `support_to_support_links_count`.
- **Integrations**: `integration_settings_count`, the integrations configured, and `integration_<source>_count`, one value per source: `integration_first_count`, `integration_nist_count`, `integration_cisa_count`, `integration_microsoft_graph_count`, `integration_openaev_count` and `integration_drata_count`. `opencti_connections_count` counts the tenants whose connection to OpenCTI is on: one that OpenCTI refuses is not.
- **Get started**: `get_started_wizards_by_step_count`, the **Get started** wizards per step, with the attributes `step` (`company`, `assets`, `threats`, `defenses`, `finances`, `tolerance`, `protect` or `scenarios`) and `status`: `done`, or `started` for the three steps made of several answers, `assets`, `defenses` and `finances`. `get_started_wizards_by_steps_done_count`, the wizards per number of steps done, from `0` to `8`, in the attribute `steps_done`. `tenants_by_time_to_first_scenario_count`, the tenants per time from their creation to the first price of one of their risk scenarios, in the attribute `range`: `under_1h`, `under_1d`, `under_7d`, `under_30d` or `over_30d`. See [Get started](/opencrq/use/get-started/).

Then the daily counts, one value per UTC day, with the day in the attribute `date`. Each export carries the last 30 days, so it makes up for an export that failed, and OpenCRQ keeps the counts in its database for 41 days, the current day included. It deletes the older days at each export, so only while usage telemetry is on. A day without the event has no value.

- `user_sign_ins_by_day`: the sign-ins through XTM One. The renewal of a session is not one, and no user is named.
- `risk_scenarios_created_by_day`: the risk scenarios created.
- `risk_scenarios_updated_by_day`: the changes to a risk scenario, one per request whatever the number of fields it changes, a request that changes no value included.
- `crq_simulations_launched_by_day`: the simulations launched on a risk scenario with **Run CRQ**, from the interface or through the API. The first simulation the interface starts by itself, for a scenario that has no run yet, does not count, nor do the **Recompute the levers**, **Recompute the technique values** and **Recompute the CVE values** buttons, nor the recomputations OpenCRQ books by itself.
- `connector_syncs_launched_by_day`: the connector runs asked with **Sync now**, one asked while a run is under way included. The scheduled runs, and those **Run inventory now** starts, do not count.
- `xtm_one_calls_by_day`: the requests XTM One sends to OpenCRQ with its token, a batch of calls counting once.
- `pages_opened_by_day`: the pages of OpenCRQ its users open, the page in the attribute `page`: its route, with its parameters named and never valued, such as `/$tenantId/{-$organizationId}/risk-scenarios/$riskScenarioId/crq`. The browser sends these counts to OpenCRQ every minute and when its tab is hidden, and OpenCRQ refuses a page outside the list of its own.
- `risk_scenarios_quantified_by_day`: the risk scenarios priced for the first time. OpenCRQ reads them from the price runs it keeps, so they include the days when usage telemetry was off.

A total or a daily count that fails to read is left out of that export, and the log shows `Telemetry count failed, leaving it out of the export` or `Telemetry series failed, leaving it out of the export`.

## What is never sent

- No names and no content: no user, email address, tenant, asset, risk scenario, control or document, only their numbers.
- No figure of a tenant: no breakdown per tenant, and no identifier of a tenant. The counts per step, per number of steps or per range add up every tenant.
- No address and nothing typed: a page is named by its route, `$riskScenarioId` standing for any risk scenario, never by the address the user opened.
- No user identity behind a sign-in, and no host name or IP address among the attributes.
- No secrets and no configuration values, beyond the edition, the integrations configured and the tags you set.

## See whether it is sent

Open :menu[Settings > Parameters] in any tenant. The **Usage telemetry** card shows the state of the usage telemetry of the whole instance, the same in every tenant, with a sentence that explains it, and under **Last successful export**, the date and time of the last export the collector took, empty until there is one. The card reads them again every minute, and shows no count, identifier or tag.

| State | What it means |
| --- | --- |
| **Enabled** | The last export reached the collector |
| **Not sent yet** | No export has been attempted yet, as in the first 5 minutes after the first start |
| **Late** | No export has been attempted for more than 6 hours and 15 minutes: no process that runs jobs seems to send, as when the `worker` process is stopped |
| **Collector unreachable** | The last export could not reach the collector, as on an instance without internet access. The next attempt comes 6 hours later |
| **Export failed** | The last export failed inside OpenCRQ, not because of the collector. The next attempt comes 6 hours later, and the log of the worker gives the error |
| **Disabled** | `TELEMETRY__USAGE__ENABLED` is `false`: nothing is counted or sent |

::screenshot{id=opencrq-usage-telemetry-card alt="The Usage telemetry card of Settings > Parameters on an instance whose usage telemetry is turned off: the Disabled state, the sentence saying that nothing is counted or sent, and no date under Last successful export."}

The process that runs the jobs writes these lines in its log:

| Line | What it means |
| --- | --- |
| `Anonymous usage telemetry export attempted` | One line per export, with the destination (`endpoint`) and how it went (`outcome`): `sent`, or `unreachable` when the check or the sending failed |
| `Anonymous usage telemetry export failed` | An error, given under the line, stopped the export. The card reads **Export failed** |
| `Anonymous usage telemetry is disabled by TELEMETRY__USAGE__ENABLED=false, nothing is counted or sent` | At start: you turned it off |

Any process can also log `Usage telemetry counter not incremented`, with the name of the daily count: an event it could not add, which the count of that day misses.

To find them in the reference deployment:

```bash
docker compose logs opencrq | grep -iE "usage telemetry|telemetry (count|series)"
```

## Tag your instance

`TELEMETRY__USAGE__TAGS` gives the instance tags, separated by commas, sent with every export, so that Filigran can tell a production instance from a test one, or one region from another. It is empty by default. OpenCRQ trims the tags, puts them in lowercase, removes the duplicates and sorts them: `Production, EU-West` is sent as `eu-west,production`. Set it in the environment of the `opencrq` service, then recreate the container: the next export carries the tags. Neither the card nor the log shows them.

Earlier builds gave this variable another name, which now stops the instance at start: see the [Telemetry](/deploy/configure/opencrq/#telemetry) settings of OpenCRQ for the names to change.

## Stop it

Set `TELEMETRY__USAGE__ENABLED` to `false` in the environment of the `opencrq` service, then recreate the container with `docker compose up -d`. OpenCRQ then counts nothing and makes no connection to Filigran at all, not even the check, and the browsers stop sending it their page counts. The **Usage telemetry** card reads **Disabled**, and the worker logs `Anonymous usage telemetry is disabled by TELEMETRY__USAGE__ENABLED=false, nothing is counted or sent` at start. It defaults to `true`, and xtm-docker does not set it.

The setting holds for the whole instance: set for one process, under `PROCESS_MANAGER__<profile>__<process>__TELEMETRY__USAGE`, it stops OpenCRQ at start with `telemetry.usage cannot be set per process: set it in the global configuration`.

To turn usage telemetry back on, remove the variable and recreate the container. The next export comes 6 hours after the last one, about 5 minutes after the start at the earliest. It carries the daily counts of the last 30 days, those counted before you turned it off included.

Blocking the outbound access of the instance to `telemetry.ocrq.filigran.io`, at your firewall or by DNS, stops what leaves the instance, without a restart: the check before each export fails, the card reads **Collector unreachable**, and OpenCRQ tries again every 6 hours. It goes on counting in its database. An instance without internet access never sends usage telemetry.

:::example[Tag Example CERT's instance, then stop its telemetry]
Example CERT runs OpenCRQ with xtm-docker, for Grand Meridian Hotels and its other member hotel chains. Its platform engineer first tags the instance, so that Filigran can tell it apart from the CERT's test instance. In `docker-compose.override.yml`, under the `opencrq` service:

```yaml
    environment:
      - TELEMETRY__USAGE__TAGS=Production,EU-West
```

After `docker compose up -d`, the next export, up to 6 hours and 5 minutes after the one before, carries the tags `eu-west,production`. `docker compose logs opencrq | grep -i "usage telemetry"` then shows a line `Anonymous usage telemetry export attempted` with the endpoint `https://telemetry.ocrq.filigran.io/v1/metrics` and the outcome `sent`, and the **Usage telemetry** card of :menu[Settings > Parameters] reads **Enabled**, with the time of that export under **Last successful export**.

The security policy of Grand Meridian Hotels later forbids any outbound flow to a vendor from the instance that holds its figures. The platform engineer adds a line under the same `environment`:

```yaml
      - TELEMETRY__USAGE__ENABLED=false
```

After `docker compose up -d`, the worker logs `Anonymous usage telemetry is disabled by TELEMETRY__USAGE__ENABLED=false, nothing is counted or sent`, the card reads **Disabled**, and the instance no longer contacts `telemetry.ocrq.filigran.io`.
:::

## What's next

- [Set the platform's parameters and file storage](/opencrq/configure/parameters/), the other cards of :menu[Settings > Parameters].
- [Observability metrics](/deploy/operate/metrics/), to watch your own deployment.
- The [Telemetry](/deploy/configure/opencrq/#telemetry) settings of OpenCRQ, and the [telemetry block](/reference/opencrq/configuration/#telemetry) of the configuration reference.
- [Run several tenants in one platform](/opencrq/administer/tenants/), whose counts the usage telemetry adds up.
