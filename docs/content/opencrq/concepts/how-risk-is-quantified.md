---
title: How OpenCRQ quantifies risk
description: How OpenCRQ prices a risk scenario as an annualized loss, from attack
  frequency, the attack run against your controls, and loss drivers.
doc_type: explanation
products:
  - opencrq
personas: [risk-manager]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

OpenCRQ expresses each cyber risk as an **Annualized Loss Expectancy** (ALE): the loss, in US dollars, that a risk scenario can be expected to cause over a year, with the probability of exceeding each amount. It answers three questions: how often attacks happen, how often one lands, and what it costs when it does.

## The building blocks

| Block | What it is |
| --- | --- |
| Risk scope | The part of the organization you assess. Its financial profile, such as revenue, scales the losses that depend on it |
| Primary assets | What the business would lose: the services, data and processes a scenario threatens |
| Assets | The estate that supports them: devices, identities, cloud resources, declared by hand, imported by a connector such as Microsoft Defender or OpenAEV, or pushed by XTM One. The primary assets they support can raise their criticality, which weighs the findings on them: see [The criticality the asset shows](/opencrq/concepts/asset-consolidation/#the-criticality-the-asset-shows) |
| Risk scenario | The outcome an attacker seeks and the primary assets it would hit. OpenCRQ weighs every class of attacker in your threats that seeks that outcome |
| Threat Event Frequency | How many attack campaigns a year the scenario faces, as a range: minimum, most likely, maximum. From the catalog, or set by hand |
| Loss drivers | What an impact costs, by loss category, each as a range |
| Controls | Your defenses, each with a declared strength and coverage. OpenAEV results show how they held when tested, and lower a declaration the tests do not bear out |

## How a scenario is priced

::diagram{id=opencrq-scenario-pricing}

1. **Frequency.** The Threat Event Frequency says how many campaigns the scenario faces in a year. It counts attack campaigns, not the exposure of your assets: exposure comes next.
2. **Initial access.** Most campaigns first have to get in, over the whole risk scope. They only use the techniques that apply to your estate: exploiting a public service needs an asset exposed to the internet, and phishing needs enabled user accounts, the people it is sent to. A drive-by compromise needs a workstation, a laptop or a host with no subcategory, a mobile device, or an enabled user account. An estate with no exposed service resists those campaigns instead of seeing them move to another technique. Two outcomes also have attacks that need no way in. Every attack of a **Service Disruption** scenario is a denial of service, launched straight at an internet-facing asset. When no asset of its scope faces the internet, the scenario has nothing to attack and prices at zero. An asset of unknown exposure counts as internal by default. A small share of financial fraud starts from a spoofed domain or an insider.
3. **The paths after it.** An attack that got in follows the paths toward the primary assets, and meets your controls on the way. Each control prevents or detects a technique as well as its strength and coverage say, less where OpenAEV's tests of that technique held less often.
4. **Outcome and cost.** Each attack ends one of four ways: **blocked**, **evicted** before any impact, **impact detected**, or **impact undetected**. The loss drivers give the loss magnitude, the full cost of one loss event. An eviction costs a response, priced at 15 % of it; a detected impact at 75 %; an undetected impact in full; a blocked attack nothing.

OpenCRQ evaluates this over many worlds. Each world draws the uncertain inputs from the ranges you gave and prices the expected loss of a year. Each world also draws ten simulated years, for the probability of exceeding each annual loss. The result is a distribution, not a single figure: the mean ALE, its p10 to p90 band, and the probability of exceeding each annual loss.

The band is the range the expected annual loss takes in eight worlds out of ten as the uncertain inputs vary. A single year's loss can fall far outside it. The mean also counts the few worlds with a heavy loss, so when attacks rarely land, it can sit above the p90. The means of several scenarios add up; their bands do not.

## How a harvest now, decrypt later scenario is priced

A **Harvest Now, Decrypt Later** scenario prices encrypted data recorded today, to be read once a quantum computer can break the key exchange that protects it. It breaches confidentiality only. Its price follows the same steps, with four differences.

1. **Frequency.** A harvest that succeeds is never detected, so no incident count measures it. OpenCRQ suggests the frequency the catalog reads for **Espionage** in the scenario's risk scope, and the frequency stays yours to set. When the risk scope has none to suggest, enter one by hand.
2. **Where the data is recorded.** The attack ends on a harvest step instead of an impact. Its targets are the supporting assets linked to the scenario's primary assets with the role **Transmits** or **Stores**: a link with no role is never harvested. The scenario's **Entry path** says where the attacker records the data:
   - **Any initial access**, **A chosen initial access** or **Already inside the estate**: from a foothold on the estate, the attacker captures the traffic of the assets that transmit the data, by network sniffing, adversary-in-the-middle or automated exfiltration. A store read from inside gives clear text, which an **Espionage** scenario prices.
   - **Outside the perimeter**: the traffic is recorded on its way outside the estate, on the internet-facing assets that transmit or store the data and on the supplier endpoints that carry it. None of the estate's controls prevents or detects that recording. With no such asset, every attack is blocked and the scenario prices at zero.

   With the **Framing** **Access to the traffic assumed** instead of **The full chain**, the recording is given whatever the entry path, and only the decrypt-later step plays. The figures then show what the recorded traffic exposes, not how likely the recording is.
3. **Decrypt later.** Each world draws the year a quantum computer able to break today's public-key exchange arrives. The draw follows the Global Risk Institute's Quantum Threat Timeline Report 2025, a survey of 26 experts, at the mid-point of its optimistic and pessimistic readings: about 10 % of the worlds by 2030, 38 % by 2035, 61 % by 2040, 77 % by 2045 and 87 % by 2055. The other 13 % draw no arrival at all, as the survey looks no further than 30 years ahead. A world prices a loss only when that year comes before the data stops being sensitive: the year of the run plus the longest **Sensitivity lifetime (years)** of the scenario's primary assets, or never when one of them sets none. Guest records given a lifetime of 5 years, priced in 2026, cost something only in the worlds whose quantum computer arrives before 2031.
4. **Controls that leave the capture unreadable.** A control linked to a technique as **Renders unusable** encrypts what that technique records, and a capture it leaves unreadable is a **blocked** attack. **Post-Quantum Cryptography** keeps it unreadable after the quantum computer arrives. Classical encryption, such as **Internal Traffic Encryption** or **Wi-Fi Security** against network sniffing, holds only until then: it counts only in the worlds where the data stops being sensitive first, which price no loss. In a scenario of another outcome, a classical encryption link blocks its technique, and **Post-Quantum Cryptography** lowers nothing.

The **Shorter retention** card, on the **Controls** tab of the scenario, prices the latest run's worlds with a shorter lifetime, from one year: a world whose quantum computer arrives after the shorter lifetime ends no longer prices a loss. The lifetime of the primary assets does not change. [Risk scenarios](/opencrq/use/quantify/risk-scenarios/) covers creating one, and [Risk scopes and assets](/opencrq/concepts/risk-scopes-and-assets/#links-and-their-roles) the roles of a link.

:::xtm-one[Ask XTM One about a scenario]
OpenCRQ runs with XTM One in both editions: people sign in through it, and AI clients such as Cursor or Claude Desktop read your risk scopes and scenarios through the MCP server XTM One exposes for OpenCRQ. With the Enterprise Edition of XTM One, its AI agents work on the same data too, and an XTM One administrator decides which of their changes wait for a person's approval. In the Enterprise Edition, the assistant **Ask Ariane** also explains what drives a loss from inside OpenCRQ. That edition comes from a Filigran license installed in XTM One that covers this OpenCRQ as a sub-license. It also allows more than one tenant.
:::

## Where the rest of the XTM platform comes in

- **OpenCTI** keeps the threats current: an OpenCTI Live Stream brings the threat actors, the sectors and countries they target, their techniques and the CVEs they exploit.
- **OpenAEV** shows how your controls held: its detection and prevention results, per ATT&CK technique and security platform, become findings on your assets, and audit each control's declaration technique by technique. These results can lower what you declared, never raise it. In a **Harvest Now, Decrypt Later** scenario, its post-quantum TLS check measures the coverage of **Post-Quantum Cryptography** on the assets that carry the scenario's data, supplier endpoints included. An asset whose latest check passed counts as protected and one that failed as unprotected, whatever you declared; an asset never checked counts at your declared coverage. Its vulnerability scans also measure **Patch Management** on the axes you did not declare by hand. The coverage follows the share of OpenAEV's assets scanned in the last 35 days, and the strength the share of those assets that came back clean. A weakness its scans name without a CVE becomes a misconfiguration finding on its asset, in OpenAEV's words, and measures no control.
- **CVE sources** (NIST, FIRST EPSS, CISA KEV) say which vulnerabilities are likely or known to be exploited.

## From risk to decisions

A **treatment plan** is the set of controls you would fund, each aimed at a posture. OpenCRQ prices the scope's scenarios again against that posture, so you read the loss a plan removes against what it costs. A **budget review** sets a fiscal year's security spend against the annual loss it avoided, line by line.

## What's next

- [How OpenCRQ's objects connect, from a risk scope to its price](/opencrq/concepts/data-model/): what each building block belongs to, and which prices a change reaches.
- [OpenCRQ overview](/opencrq/), and how it connects to the XTM platform.
- [Journeys across the platform](/workflows/), including a full CTEM cycle.
