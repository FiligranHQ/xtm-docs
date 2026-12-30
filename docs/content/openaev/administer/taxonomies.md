---
title: Manage the tags, attack patterns and vulnerabilities
description: Keep the reference data of a tenant in order, its tags, attack patterns, kill chain phases and vulnerabilities, that classify scenarios, actions and assets.
doc_type: how-to
products:
  - openaev
personas: [admin, validation-engineer]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/administration/taxonomies/
---

Taxonomies are the reference data a tenant classifies its work with: tags on scenarios, assets and teams, attack patterns and kill chain phases on actions and injects, vulnerabilities on actions. Most of them come from collectors, MITRE ATT&CK for the attack patterns and the NVD for the vulnerabilities; you add your own tags and fix or complete the rest. This page shows what each taxonomy is for and how to keep it in order. Each tenant has its own taxonomies.

## Before you start

- To manage tags, your role has **Manage tags**, and **Delete tags** to delete one. The **Manager** group of a tenant has both.
- To manage attack patterns, kill chain phases and vulnerabilities, your role has **Manage tenant settings**, and **Delete tenant settings** to delete. The **Admin** group has them.
- Mitigations, the MITRE ATT&CK countermeasures that collectors import and link to the attack patterns they address, have no screen. Through the API, at `/api/tenants/{tenantId}/mitigations`, reading them takes **Access tenant settings**, writing them **Manage tenant settings**, and deleting one **Delete tenant settings**.
- The **Remediation** tab of a vulnerability needs an Enterprise Edition license.

## Where the taxonomies come from

::diagram{id=openaev-taxonomies-sources}

| Taxonomy | What it classifies | Where it comes from |
| --- | --- | --- |
| **Tags** | Scenarios, simulations, injects, threat arsenal actions, assets, asset groups, teams, persons, organizations, documents, challenges and findings, to filter them and drive the [default asset rules](/openaev/configure/asset-rules/) | You, and OpenAEV itself: it creates tags such as `opencti`, `vulnerability` or `security coverage: windows` for its starter content and the scenarios it builds from OpenCTI, and the tags of the assets that injects find |
| **Attack patterns** | Threat arsenal actions, and through them the injects and the coverage of a scenario, by technique of the MITRE ATT&CK matrices: Enterprise, PRE, Mobile and ICS | The MITRE ATT&CK collector, and your own entries |
| **Kill chain phases** | The attack patterns, by stage of the attack, such as Initial Access or Execution | The MITRE ATT&CK collector, and your own entries |
| **Vulnerabilities** | Threat arsenal actions, by Common Vulnerabilities and Exposures (CVE) identifier, with their score, their entry in the CISA catalog and the products they affect | The NVD CVE collector, and your own entries |

Collectors fill the tenant they work for. In xtm-docker, the MITRE ATT&CK and NVD CVE collectors fill the default tenant: a new tenant starts with seven sample vulnerabilities. Its attack patterns come from the MITRE ATT&CK collector once it runs for the tenant. Before that, the tenant holds only the techniques you add and those its content uses: the starter scenarios OpenAEV imports when it creates the tenant, the scenarios and payloads you import, and the payloads installed from the Filigran catalog. You install them from the **Available** tab of the [Threat Arsenal](/openaev/use/threat-arsenal/), and OpenAEV installs those of each new catalog release while its **Auto-install** switch is on, as it is by default. A payload from the catalog names a technique it adds by its identifier, until the collector completes it. See [Connect the integrations of a tenant](/openaev/administer/multi-tenancy/#connect-the-integrations-of-a-tenant).

## Add a tag

:::steps
1. Open :menu[Settings > Taxonomies > Tags] and click **Create**.
2. Enter the **Value**, the text of the tag, and its **Color** as `#RRGGBB`.
3. Click **Create**.
:::

Use tags for what the other taxonomies do not hold: an organization, a site, a campaign, a regulation. Keep one spelling per idea. OpenAEV stores a tag in lowercase and refuses a second tag of the same name, but two tags that differ by an accent or a hyphen split your filters in two. When OpenAEV refuses a tag you create or update, a second tag of the same name for instance, an error message shows and the form stays open with what you typed: change the **Value** and save again.

## Add or fix an attack pattern

:::steps
1. Open :menu[Settings > Taxonomies > Attack patterns]. Search by name or identifier, or filter on **External ID**, to check that the technique is not there already.
2. Click **Create**, or open the menu of an existing attack pattern and choose **Update**.
3. Fill in the **External ID**, such as `T1566.001`, the **Kill chain phases** it belongs to, the **Name** and the **Description**.
4. Click **Create** or **Update**.
:::

::screenshot{id=openaev-taxonomies-attack-patterns alt="The Attack patterns of the tenant sorted by External ID, PowerShell T1059.001 under the [mitre-attack] Execution phase and Valid Accounts T1078 under Persistence, with the Create button at the top right."}

A kill chain phase, under :menu[Settings > Taxonomies > Kill chain phases], has a **Phase name**, a **Phase short name**, the **Kill chain name** it belongs to, such as `mitre-attack`, an **External Id** and an **Order**, its position in the chain. The **Order** is required, and is a whole number, 0 or more: the form refuses another value with **Must be a whole number** or **Must be greater than or equal to 0**.

The MITRE ATT&CK collector creates or updates the attack patterns of its tenant by their **External ID** at each run: a change you make to one of its techniques lasts until the next run. Give the techniques you add yourself identifiers MITRE ATT&CK does not use.

An **External ID** is unique in a tenant. When OpenAEV refuses an attack pattern you create or update, one whose **External ID** already exists for instance, an error message shows and the form stays open with what you entered: correct it and save again.

When the list of attack patterns cannot load, its rows and pagination give way to an alert, **The attack patterns could not be loaded.**: click **Retry** to search again. The list of vulnerabilities does the same, with **The vulnerabilities could not be loaded.** A search that worked and found nothing reads **No results found**.

## Add a vulnerability

:::steps
1. Open :menu[Settings > Taxonomies > Vulnerabilities] and click **Create**.
2. On the **General** tab, enter the **VULNERABILITY ID**, such as `CVE-2024-3400`, and its **CVSS Version 3.1** score. Both are fixed once the vulnerability exists. Add the **Description**, the dates and the status from the NVD, the entry of **CISA's Known Exploited Vulnerabilities Catalog**, the weaknesses (CWE) and the references.
3. With the Enterprise Edition, on the **Remediation** tab, write the **Vulnerability Remediation**: what fixes it.
4. Click **Create**.
:::

::screenshot{id=openaev-taxonomies-vulnerability-create alt="The Add a new vulnerability panel on its General tab, with the required VULNERABILITY ID and CVSS Version 3.1 fields, then the Description, Quick Info and CISA's Known Exploited Vulnerabilities Catalog sections, and the Remediation tab next to General."}

Click a vulnerability in the list to read its details.

The NVD CVE collector also stores, with each CVE, the products it affects and their vulnerable version ranges, from the NVD configurations: vendor, product, Common Platform Enumeration (CPE) name and the bounds of each range. The screen neither shows nor edits them, and updating a vulnerability from the screen keeps them. A vulnerability you create by hand has none. OpenAEV reads them when it builds a scenario from an [OpenCTI security coverage](/opencti/use/analyze/security-coverage/). A CVE that no threat arsenal action covers, but that has affected products, gets a read-only check on each platform of the targeted endpoints among Windows, Linux and macOS (all three when no endpoint is targeted yet) where one of its products can be looked for. The check runs the built-in payload `Installed version check - Windows` (or `- Linux`, `- MacOS`), and needs an injector that runs payloads in the tenant, such as the OpenAEV Implant injector. The check changes nothing on the endpoint. For widely deployed software, such as Google Chrome, Microsoft Edge, Mozilla Firefox, Microsoft Office, Oracle Java from version 9, Adobe Acrobat, 7-Zip, VLC, Zoom, Notepad++ and WinRAR, it reads the installed version where the vendor installs it and compares it with the ranges. It searches any other product by name, lists what it finds and stays `INCONCLUSIVE` for it. It prints `VULNERABLE`, `NOT_VULNERABLE` or `INCONCLUSIVE` for each product and version range it looks for, up to 20 of them: a product it reads where the vendor installs it counts once per range, a product it searches by name counts once. A product the NVD lists at one affected version, not a range, is `VULNERABLE` when the installed version is that exact version and `INCONCLUSIVE` otherwise, never `NOT_VULNERABLE`: a version missing from such a list is not proven safe. Each check is titled with the CVE identifier in brackets, the CVE's name in the CISA catalog, then the name of the payload. A CVE outside the CISA catalog is named by its affected products as `vendor:product` instead, the first two named and the others counted, such as `oracle:jdk, oracle:jre +3`. OpenAEV creates each of these payloads once per tenant, the first time a check needs its platform. Each time it builds a check from one, it puts back the script of its version: a change you make to the script lasts until the next scenario OpenAEV builds from a security coverage. Without affected products, when none of them can be looked for, or when no injector of the tenant runs payloads, the CVE gets a disabled placeholder instead.

:::example[Classify the Velvet Harbor replay]
The security engineer of Grand Meridian Hotels builds the scenario that replays Velvet Harbor against the front-desk workstations, and the administrator of the tenant prepares its taxonomies first:

| Taxonomy | Entry |
| --- | --- |
| **Tags** | **Value** `velvet-harbor`, **Color** `#8C1D40`; **Value** `front-desk`, **Color** `#1E88E5` |
| **Attack patterns** | The MITRE ATT&CK collector, deployed for the tenant from its **Integrations** screen, has loaded Spearphishing Attachment (`T1566.001`), PowerShell (`T1059.001`), Valid Accounts (`T1078`), Data from Local System (`T1005`) and Web Protocols (`T1071.001`) |

The scenario and the front-desk assets carry the two tags, so a filter on `velvet-harbor` finds every simulation of the replay, and the actions of each inject show their technique in the coverage of the scenario.
:::

## What's next

- [Set the default asset rules](/openaev/configure/asset-rules/), which use the tags of a scenario.
- [Give each organization its own tenant](/openaev/administer/multi-tenancy/), and connect its collectors.
- [How access works in OpenAEV](/openaev/concepts/access/).
