---
title: How collectors measure what your security tools saw
description: How OpenAEV collectors read the alerts and logs of your EDR, SIEM and other tools to score detection, prevention and logging, the reference data other collectors import, and how to run them.
doc_type: explanation
products:
  - openaev
personas: [validation-engineer, platform-engineer, soc-analyst]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/collectors/
---

A collector is the integration that reads data from another system for OpenAEV. Most collectors read your security tools, an endpoint detection and response (EDR) tool, a security information and event management (SIEM) system or an email gateway, to tell whether each attack of a simulation was detected, prevented or logged: they fill the detection, prevention and logging expectations. Others import what you build simulations from: attack techniques, payloads, vulnerabilities, assets and people. This page explains how a collector matches an alert to an inject, which collectors exist, and how to run them. Where collectors sit among agents, executors and injectors is in [How OpenAEV works](/openaev/concepts/architecture/#collectors).

::diagram{id=openaev-collectors-matching}

## How a collector scores detection, prevention and logging

1. **The inject sets what to look for.** When an inject runs on an endpoint, OpenAEV creates its expectations, such as **Detection**, **Prevention** and **Logging**, for each agent that runs it. A **Logging** expectation is created only when a collector of the tenant answers logging, as [Run a collector](#run-a-collector) explains. Each expectation carries signatures: the IP addresses of the endpoint, the time window of the execution, and the name of the implant's process, `oaev-implant-<inject>-agent-<agent>`, which no other process has. When the payload targets another asset, they add that asset's host name or IP address.
2. **The collector asks for the expectations it has not filled yet.** At each run, a collector of a security tool reads from the API the pending detection and prevention expectations, and the pending logging ones when it declares that it answers logging. A collector that declares no expectation type answers detection and prevention only.
3. **It searches its tool.** An EDR collector looks for alerts on that host whose parent process is the implant: the alert then belongs to this inject, on this endpoint. A SIEM collector searches the alerts the SIEM raises. Some rely on the EDR whose alerts the SIEM gathers: Microsoft Sentinel needs the EDR collectors you list in `COLLECTOR_MICROSOFT_SENTINEL_EDR_COLLECTORS`, such as `defender` or `crowdstrike`. Others match on their own: Elastic Security follows an alert back to its process events to find the implant.
4. **It fills the expectation.** A match marks the expectation detected, or prevented when the tool blocked the action, with the alert as its evidence. A logging expectation reads **Logged** when the tool holds log events of the attack, listed as its evidence. Each collector of a security tool is tied to a security platform, listed in :menu[Security platforms], and the result carries its name.
5. **What nobody filled expires.** A built-in collector, **Expectations Expiration Manager**, closes the expectations nobody filled before their expiration time. For detection, prevention and logging, that time is 1 hour by default, unless the inject sets its own: the platform ships `openaev.expectation.technical.expiration-time` at `3600` seconds, in the [`openaev.expectation` block](/reference/openaev/configuration/#openaev-expectation). Without that key, OpenAEV's code falls back to 6 hours. OpenAEV raises the time to at least twice the period of the slowest collector expected to answer, so each collector gets two runs first. The attack then counts as **Not Detected**, **Not Prevented** or **Not Logged**.
6. **What never ran is not scored.** A detection or prevention expectation whose payload never ran on its endpoint is closed as untested, with no score. The payload never ran when no source answered with a success, and its target only got closing traces in error, such as an agent that never picked the job up before the execution threshold. Nor did the check of an agentless scanner that stopped on a failed prerequisite, or a payload whose every command PowerShell refused for its syntax. A collector's negative answer, such as **Not Detected**, then becomes an untested line too, even when it came before the trace that proves the payload never ran; a result a user entered is kept. A payload that started too late is untested as well, with the line `Untested: ran too late`: it started after the expiration, or less than 20 minutes before it, a margin capped at half the expiration time. A payload that started in time and then failed is still scored, since the security tool may have stopped it. A logging expectation is not covered: it expires to **Not Logged** whether or not the payload ran. See [Expectations](/openaev/use/expectations/).

So a collector needs the inject to run through an implant, with the OpenAEV agent or an executor of your EDR, and the tool to keep the process tree of its alerts. How each expectation is scored and shown is in [Expectations](/openaev/use/expectations/).

To read what one tool caught, open its platform in :menu[Security platforms]. Its header gives its **Prevention rate**, **Detection rate** and **Logging rate**, the share of those expectations it met, each shown only once the platform has results of that type: a SIEM, which detects but does not block, shows no **Prevention rate**. Next come **Expectations tested**, **Missed expectations** and its posture score. **Posture score over time** draws its trend, and **Latest expectations** lists the expectations it failed, newest first: remove the status filter to see every result.

## The collectors

The catalog, in :menu[Integrations], **Available** tab, lists the collectors the platform knows, by what they are for:

| Use | Collectors |
| --- | --- |
| Security response: fill detection and prevention expectations, and logging expectations for those that declare it | CrowdStrike, Microsoft Defender, Microsoft Defender for Office 365, Microsoft Sentinel, SentinelOne, Palo Alto Cortex XDR, Palo Alto Cortex XSOAR, Tanium Threat Response, Splunk Enterprise Security, Elastic Security, IBM QRadar, LogRhythm, NetWitness |
| AI security: score the defenses of AI applications | Cisco AI Defense, HiddenLayer AIDR, Lakera Guard, Palo Alto Prisma AIRS, Prompt Security, XTM One (its prompt-injection detections) |
| Attack knowledge | MITRE Att&ck, MITRE ATLAS, NVD NIST (vulnerabilities) |
| Payloads for the Threat Arsenal | Atomic Red Team, OpenAEV Library |
| Assets, as endpoints without an agent | Microsoft Intune, Microsoft Azure, Amazon Web Service Resources, OVHcloud, XTM One (its AI agents, as AI targets) |
| Source-code assets | GitHub: the repositories of your organizations and users, their GitHub Actions workflows as CI/CD pipelines, and their GitHub Packages as software packages |
| Players | Microsoft Entra, Google Workspace |
| Scenarios | OpenAEV Scenarios, which follows the releases of the OpenAEV scenarios repository |

Two collectors are built into the platform and need nothing: **Expectations Expiration Manager**, above, and **Expectations Vulnerability Manager**, which scores the vulnerability expectations against the findings.

The **Expectations Expiration Manager** shows as a built-in integration of each tenant, started with the platform. One platform job does the work: every 60 seconds (`collector.expectations-expiration-manager.interval`), it closes up to 1,000 expired expectations (`collector.expectations-expiration-manager.batch-size`) of each tenant whose manager is running, one tenant after the other; the rest wait for the next run. A failure in one tenant is logged and does not stop the others. An administrator who sets `collector.expectations-expiration-manager.enable` to `false` leaves it **Stopped** in :menu[Integrations]: expired expectations then stay pending. These keys are in the [`collector.expectations-expiration-manager` block](/reference/openaev/configuration/#collector-expectations-expiration-manager) of the configuration reference.

::screenshot{id=openaev-integrations-collectors-deployed alt="The Active tab of Integrations filtered on collectors: Meridian EDR, the CrowdStrike Falcon collector, running next to the built-in Expectations Expiration Manager and Expectations Vulnerability Manager."}

## Run a collector

Collectors other than the two built-in ones are Python programs, published as `openaev/collector-*` images. Run one in either of two ways:

- **With XTM Composer**, from :menu[Integrations], **Available** tab: open the collector, click **Deploy**, fill in its settings and start it. This requires an Enterprise Edition license, the **Manage tenant settings** capability and a running [XTM Composer](/deploy/integrations/composer/). XTM Composer then runs the container and shows its logs.
- **Yourself**, with Docker or Python, with `OPENAEV_URL`, `OPENAEV_TOKEN` and a `COLLECTOR_ID` of your own, plus the settings of the collector in its `README.md`: see [Run an integration without XTM Composer](/deploy/integrations/manual/). With several tenants, also set `OPENAEV_TENANT_ID`.

A collector registers with the platform along with its icon, which the platform keeps in its file storage. The two built-in collectors register in each tenant as the platform starts, and in a new tenant when it is created. When the file storage refuses an icon, the platform logs `Failed to upload icon for collector` and registers the collector all the same, so neither the platform's start nor the collector fails on it.

A collector deployed from the catalog does not sign in with your token. OpenAEV gives it the token of the tenant's **Catalog connectors** service account, created at the first deployment in the tenant, in the group of the same name. Its **Account type** is **Service account**: it has no password and cannot log in with one. Its role holds what the integrations call: **Manage tenant settings**, **Manage assessment**, **Manage documents**, **Manage security platforms**, **Manage tags**, **Manage assets**, **Manage teams & persons**, **Manage payloads**, **Manage threat arsenal**, **Delete threat arsenal**, **Resolve inject secret**, **Resolve inject document** and `SYNC_CATALOG`, which has no label in the role editor. **Resolve inject document** lets an integration download a document of an inject while that inject runs: an attached document, the file of its payload or a document argument of the payload, with the authorization code the inject sent it. Its role and group cannot be edited or deleted. Every integration the tenant deployed from the catalog, injectors included, shares this account, so it keeps working when the person who deployed it leaves. The integrations deployed before the upgrade move to this account when the platform starts. To replace the token, a user with **Manage tenant users, groups and roles** calls `POST /api/catalog-connector/token/rotate`: OpenAEV revokes the old token and pushes the new one to every integration the tenant deployed from the catalog.

In the catalog, the settings of Elastic Security show how it matches alerts. The description of `ELASTIC_QUERY_TEMPLATE` gives the collector's built-in query: leave the setting empty to keep that query as the collector is updated, or copy it and edit it to fit your fields. `ELASTIC_EVENTS_INDEX`, the index of process events the collector reads to find the implant behind an alert, defaults to `logs-windows.sysmon_operational-*,logs-endpoint.events.process-*,logs-system.security-*`: Sysmon, Elastic Defend and the Windows Security channel, with process creation auditing (event 4688). A host with no process-creation event in that index is matched on its host name, IP addresses and time window only.

The **OVHcloud** collector registers your OVHcloud servers as endpoints without an agent, so simulations can target them. By default it registers the dedicated servers (bare metal). Public Cloud instances, VPS and Hosted Private Cloud (VMware) virtual machines join them when you turn on `COLLECTOR_OVHCLOUD_COLLECT_PUBLIC_CLOUD`, `COLLECTOR_OVHCLOUD_COLLECT_VPS` or `COLLECTOR_OVHCLOUD_COLLECT_HOSTED_PRIVATE_CLOUD`. It reads the OVHcloud API of `COLLECTOR_OVHCLOUD_ENDPOINT` (`ovh-eu` by default, `ovh-ca` or `ovh-us`). It signs in with an application key, secret and consumer key granted GET calls only, or with the client id and secret of an OAuth2 service account. Regions, name patterns and IAM tags narrow what it registers. By default it skips suspended, expired, deleted or errored resources (`COLLECTOR_OVHCLOUD_SKIP_INACTIVE`) and imports the IAM tags of a resource as OpenAEV tags (`COLLECTOR_OVHCLOUD_IMPORT_TAGS`). It runs every hour (`COLLECTOR_PERIOD`, `PT1H`).

A collector only opens outbound connections, to the OpenAEV URL and to the tool it reads: OpenAEV never connects to it. So it can run next to the tool, for example beside an on-premises SIEM while OpenAEV runs as a service. In :menu[Integrations], **Active** tab, each collector's card shows its state and, under **Last Seen**, when the platform last heard from it:

| State | When |
| --- | --- |
| **Running** | A built-in collector that is started, whose **Last Seen** reads **Always on**. A collector that called the platform within the last 2 minutes |
| **Not responding** | A collector deployed with XTM Composer and started, that has not called the platform for more than 2 minutes |
| **Stopped** | A collector stopped in XTM Composer, a collector you run yourself that has not called the platform for more than 2 minutes, or the **Expectations Expiration Manager** turned off in the configuration |

A collector you **Stop** in :menu[Integrations] no longer counts for the injects that run afterwards, from the moment it is stopping. Their detection, prevention and logging expectations wait only for the other collectors of the tenant. When no other collector answers that type of expectation for the security platforms the inject expects, a detection or prevention expectation fails at once, without waiting for its expiration time. It reads **No automated security platform detected**. A logging expectation is not created at all in that case: the inject has no **Logging** result, rather than a **Not Logged** that nothing measured. Before you launch, the **Security System Collector** health check of the scenario or inject warns about such an expectation, a logging one included. A collector you run yourself, without a deployment in :menu[Integrations], always counts.

:::example[Score the Velvet Harbor simulation with Meridian EDR]
Meridian EDR, the endpoint detection of Grand Meridian Hotels, is CrowdStrike Falcon. The platform engineer deploys the **CrowdStrike** collector from the catalog, with a Falcon API client that reads detections, and it shows as **Running** in the **Active** tab.

The validation engineer runs the Velvet Harbor simulation on the front-desk workstations. Its PowerShell (T1059.001) inject runs on `fd-paris-01` at 02:14, through the implant `oaev-implant-<inject>-agent-<agent>`. Falcon raises a detection on `fd-paris-01` whose parent process is that implant, and kills the process. The CrowdStrike collector matches it on its next run: `fd-paris-01` reads **Detected** and **Prevented**, with the Falcon alert as evidence. On `fd-paris-02`, where the policy only detects, it reads **Detected**, and **Not Prevented** once the prevention expectation expires 1 hour later: a gap the SOC closes in the Falcon prevention policy.
:::

:::xtm-one[Turn an undetected attack into a detection rule]
When OpenAEV is connected to XTM One, with an Enterprise Edition license, an AI agent you pick drafts the detection rules of a CrowdStrike or Splunk security platform from a payload: its command or DNS host name, platforms and attack techniques. It gives the rule your SOC was missing when a collector found nothing. Other security platforms are not supported, and only command and DNS resolution payloads are offered. The XTM One collector also imports the AI agents of XTM One as targets, so simulations can test them. Connecting OpenAEV to XTM One is in [Connect the modules](/deploy/configure/connect-modules/).
:::

## What's next

- [Expectations](/openaev/use/expectations/): how detection, prevention and the other expectations are scored.
- [Choose between the OpenAEV agent and your EDR](/openaev/use/executors/): the executors whose implants collectors match.
- [How integrations run](/deploy/integrations/how-they-run/): deploy collectors with or without XTM Composer.
- [Build a collector](/develop/build/collector/): write your own.
