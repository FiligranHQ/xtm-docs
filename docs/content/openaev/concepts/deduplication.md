---
title: How OpenAEV recognizes what it already has
description: When OpenAEV matches an incoming endpoint, finding, payload, tag, person or STIX bundle to an object it already has, by which properties, and what it then updates, merges or refuses.
doc_type: explanation
products: [openaev]
personas: [admin, validation-engineer]
owner: docs-openaev
last_reviewed: 2026-11-27
---

OpenAEV has no single rule that makes two objects one. Each kind of object is recognized by properties of its own, and only some ways in look for an existing object: agents and executors that report machines, injects and XTM One that report findings, collectors that bring payloads and vulnerabilities, imports of scenarios, the security coverages of OpenCTI. Most of what you create by hand, an endpoint, an organization, a scenario, is a new object, and some names the platform refuses twice. Knowing which way in matches what tells you why a machine shows once with two agents, why a tag you typed in capitals is lowercase, and why an imported scenario reuses your teams but brings new injects. Every match stays inside one tenant, except persons: an account is recognized by its email across the whole platform.

::diagram{id=openaev-deduplication-endpoints}

## Endpoints: one machine, one endpoint

A machine reaches OpenAEV through the OpenAEV agent installed on it, through the EDR that manages it, or both. OpenAEV keeps one endpoint per machine, with one agent per way it is reached:

- **An agent it already knows.** Each agent reports the identifier it was installed with. When an agent with that identifier exists, with the same user, the same mode (service or session) and the same privilege (administrator or standard), it is that agent, and it is updated. With another user, mode or privilege, it is a new agent on the same endpoint: the OpenAEV agent installed as a service and as a user session shows twice on one endpoint.
- **A machine it already knows.** An agent with an identifier OpenAEV does not know joins the endpoint that has at least one of its MAC addresses. When that endpoint already has an agent of the same executor, user, mode and privilege, as after a reinstall, that agent takes the new identifier: no second agent is added. The hostname is not compared, so two machines with the same hostname stay two endpoints. MAC addresses are compared in lowercase, without separators, and the addresses no network card has, such as all zeros or the broadcast address, are ignored.
- **An EDR's hosts.** The CrowdStrike Falcon, SentinelOne, Tanium, Microsoft Defender for Endpoint and Palo Alto Cortex executors sync the hosts they manage: a host is matched by its device identifier among the executor's own agents, then by a shared MAC address with an endpoint that has no agent of that executor yet. A host whose MAC addresses lead to an endpoint that already holds an agent of the same executor, such as a host the EDR registered again under a new identifier, gets a new endpoint. An endpoint where the OpenAEV agent already runs gets the EDR's agent as a second agent. The groups of the EDR become asset groups, recognized by their identifier: the host groups of CrowdStrike Falcon, the computer groups of Tanium, the accounts, sites and groups of SentinelOne, and the device groups of Microsoft Defender for Endpoint. The groups of Palo Alto Cortex are recognized by their name. See [Choose between the OpenAEV agent and your EDR](/openaev/use/executors/).
- **Caldera's agents** are recognized by their identifier, then by the same hostname and at least one IP address in common, when exactly one endpoint has them.

When an endpoint is matched, its hostname and architecture take the reported values, its IP and MAC addresses gain the new ones, and its agent gets its last seen date. CrowdStrike Falcon never changes the hostname, which it cuts at 15 characters, and Palo Alto Cortex never changes the architecture. When the OpenAEV agent registers, or an EDR executor syncs a host, the endpoint gets the tag `source:` followed by the name of the executor, in lowercase. The tag stays after the agent goes inactive: it goes when an inject is launched on that inactive agent, or when the executor is removed. Caldera's agents add no tag.

An endpoint you create in :menu[Assets], or import from a CSV file, is always a new one, even with the hostname of another. To feed endpoints from a script without duplicates, use the API's upsert, which matches by external reference, then by the same hostname and an IP address, then by the same hostname and a MAC address: see [REST API](/develop/apis/rest/). The CVEs that XTM One pushes from scanners find their endpoint the same way, or create it.

## Findings: one per value and place

A finding is recognized by its type, its value as OpenAEV normalizes it, and the place it was found: an asset, a person, or no known place. The value of a CVE is its identifier in capitals, a password policy its setting whatever its value, a Windows account in lowercase. A CVE finding reads the vulnerability with the same identifier in the tenant: its card in :menu[Findings] shows that vulnerability's CVSS v3.1 score, and its page shows the vulnerability's details. A CVE the tenant has no vulnerability for, or no score for, shows no score. In one tenant, the same CVE on the same endpoint is one finding, whatever inject, scanner or run reported it. An asset or a person the tenant does not have counts as no known place: the finding is kept, without a target.

When a finding is reported again, the latest report gives its name, its **First seen** and **Last seen** widen, and its tags add up. Each inject adds one occurrence: the same inject reporting it twice adds nothing, and the next run, whose injects are copies, adds its own. Resetting a simulation or relaunching an inject unlinks its occurrences: they read **No longer linked to an inject**, and the finding keeps them.

:menu[Findings], the **Findings** tab of a scenario or a simulation and the **Findings** section of an endpoint show one line per finding, so the same CVE on two endpoints is two lines. The page of a finding counts its **Occurrences** and gives its **First seen** and **Last seen**. So a credential found on the same workstation every week is one line, with one occurrence per run.

XTM One pushes the CVEs that scanners found on your assets. Each one becomes an occurrence named after its source, on the finding of its asset and CVE. The occurrence is passive: the scanner reported the CVE, no inject observed it. A scanner and a simulation that found the same CVE on one endpoint make one finding. An occurrence is recognized by its source and the scanner's own identifier, so a push sent twice adds nothing. See [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules).

The asset of a pushed CVE is the one XTM One names, when the tenant has it. Otherwise, it is the endpoint matched by external reference, then by hostname and an IP address, then by hostname and a MAC address. The external reference is the scanner's cloud identifier, else the hostname in lowercase. With no match, a new endpoint is created, of unknown platform and architecture. A CVE pushed with no asset, hostname, address or cloud identifier is refused.

When a source withdraws a CVE, its occurrence closes. A finding whose occurrences are all closed is resolved: an occurrence of an inject never closes, so a finding a simulation found is never resolved this way. A resolved finding that a source reports again opens again. The API gives this status as `finding_status`.

Deleting a finding deletes its occurrences, and keeps the injects, simulations and assets it was found on. The next inject or source that reports it creates a new finding.

## What collectors and connectors bring

| Object | Recognized by | When it comes again |
| --- | --- | --- |
| Payload of a collector | Its external identifier, given by the collector | Its properties, tags and attack patterns are replaced; its domains are added up |
| Vulnerability | Its CVE identifier | Its attributes and weaknesses (CWE) are replaced; its affected products too, unless the collector leaves them out |
| Attack pattern | Its external identifier, such as `T1059.001` | Its name, description, platforms, kill chain phases and parent are replaced |
| Kill chain phase | Its STIX identifier, then its kill chain and short name | Its name, description and short name are replaced |
| Inject type of an injector | Its identifier, when the injector registers | Its labels, form, platforms and attack patterns are replaced; a type the injector no longer declares is deleted with the injects that use it, unless it is a custom type created in OpenAEV |
| Security platform | Its external reference, then its name in any case and its type | Updated. Two platforms of one type cannot share a name |

The author of a collector's payloads is an organization, recognized by its name in any case. See [How collectors measure what your security tools saw](/openaev/use/collectors/).

## Names the platform keeps unique

| Object | What makes it the same | What happens |
| --- | --- | --- |
| Tag | Its name, always stored in lowercase | An import, a CSV file or a collector that brings `Hotel-Sector` reuses `hotel-sector` and keeps its color. Creating a tag of that name again is refused |
| Person | Their email address, in any case | Adding a person with an email that exists adds that person to the tenant, unchanged: an account is one person across tenants. An account that is not a member of the tenant yet, or that is a platform administrator, takes a platform administrator to add; anyone else gets `This account can only be added to this tenant or changed by a platform administrator.` |
| Team | Its name, in any case | A second global team with the name of another is refused, and so is a contextual team with the name of another of the same scenario or simulation |
| Document | Its content | Uploading a file whose content exists reuses the document and adds the new tags to it |
| Organization | Nothing, when you create one | Two organizations may share a name; an import or a collector reuses the one of the same name, in any case |

## What an import or a duplicate creates

Importing a scenario or a simulation, deploying one from XTM Hub, or loading the starter pack always creates a new scenario or simulation, with new injects and articles. An import is named after the original followed by ` (Import)`; the starter pack keeps its names. What they point to is reused when the tenant has it: tags by name, attack patterns and kill chain phases by identifier, organizations, channels and challenges by name, persons by email, global teams by name, payloads by identifier or by content. A person whose account is not a member of the tenant yet, or is a platform administrator, is reused only when a platform administrator imports: otherwise the import leaves that person out of its teams. Importing the same file twice gives two scenarios that share the same global teams; their injects target no asset until you choose their targets. See [Import a scenario or injects from a file](/openaev/use/scenarios/import/).

**Duplicate**, on a scenario, an inject or a payload, creates a new object named after the original followed by ` (duplicate)`. A duplicated scenario gets its own copies of its injects, contextual teams, articles and variables, of its objectives and lessons learned questions when lessons learned are on, and of the logic of a chained scenario; it shares the rest. A duplicated payload loses the identifier of its collector, so the collector never updates the copy.

## Security coverages from OpenCTI

A security coverage that OpenCTI sends is recognized by its STIX identifier, and is the same scenario from one update to the next. OpenAEV ignores a bundle identical to the last one, and a bundle not newer than the last it processed: OpenCTI's enrichment shows the request and its message. A newer bundle updates the scenario: its name and description take the coverage's, its severity is set to high, and its tags become `security coverage:` followed by each platform the coverage names, such as `security coverage: windows`. The placeholders and installed-version checks are built again each time. The injects that still test a technique of the coverage on the platform and architecture of an endpoint of the scenario's asset groups are kept with their targets. An inject of a CVE, a domain name or a file is kept while the coverage still names that CVE, domain name or file. The others are deleted, and only the missing ones are built. The asset groups are those the rules of the scenario's tags list; with none, a technique counts as tested on any platform. See [Turn an OpenCTI security coverage into a scenario](/openaev/use/scenarios/from-opencti/).

:::example[One front-desk workstation, two agents]
The platform engineer of Grand Meridian Hotels installs the OpenAEV agent as a service on `fd-paris-07` on 8 January 2026. The next day, Meridian EDR, a CrowdStrike Falcon tenant, syncs its host group `Front desk - Paris`, which holds `fd-paris-07`.

- The Falcon host has a MAC address of the endpoint the OpenAEV agent created: the endpoint gets a second agent, of the CrowdStrike executor, and the tag `source:` followed by the executor's name in lowercase. :menu[Assets] shows `fd-paris-07` once.
- The asset group `Front desk - Paris` is created; the next sync updates its members instead of creating another.
- A night auditor's laptop, renamed `fd-paris-07` by mistake, has none of these MAC addresses: it stays an endpoint of its own, and the injects aimed at the asset group reach the right machine.
:::

## What's next

- [How OpenAEV keeps what you test and what it finds](/openaev/concepts/data-model/)
- [Install the OpenAEV agent on your endpoints](/openaev/use/agents/)
- [Choose between the OpenAEV agent and your EDR](/openaev/use/executors/)
- [Add the assets your simulations target](/openaev/use/targets/assets/)
