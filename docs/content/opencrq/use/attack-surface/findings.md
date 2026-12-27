---
title: Review the findings on your assets
description: See the vulnerabilities and failed tests your integrations report on your assets, read how each one is scored, and set aside the ones you accept or that are not true.
sidebar_position: 2
doc_type: how-to
products: [opencrq, openaev]
personas: [risk-manager, validation-engineer]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

A **finding** is a flaw an integration reports on one of your supporting assets: a known vulnerability (a CVE) on a server, an attack technique that an OpenAEV simulation ran on a workstation without a security tool preventing or detecting it, or a misconfiguration, such as a weak certificate on one of its ports or another weakness that names no CVE. OpenCRQ scores each vulnerability from 0 to 100, from how reachable it is, how actively it is exploited and what it would damage, and the attack run uses the open ones as doors into your estate. This page reads the findings, explains their score, and sets aside the ones you accept or that are not true. Read [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/) first if your estate is not declared yet.

## Before you start

- You are a member of the tenant: every member can read findings, attach a CVE and set one aside. A service account cannot change a finding's state.
- A finding on a marked asset shows only to the members whose groups are cleared for all of the asset's markings. An unmarked finding shows to every member. An administrator sets the clearance: see [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).
- At least one integration brings findings in:
  - [OpenAEV](/opencrq/use/sources/openaev/): the CVEs it found on each asset, the result of each simulated technique, per security platform, the misconfigurations its post-quantum TLS check found on each port, and the other weaknesses its injectors report. OpenCRQ connects it at start-up for a tenant whose deployment sets OpenAEV's URL and token, as xtm-docker does for the first tenant.
  - [Microsoft Defender](/opencrq/use/sources/microsoft-defender/): the CVEs on each device, once the deployment sets its credentials and an administrator with **Manage Security** turns the connector on.
  - XTM One: the CVEs and the other weaknesses its scanners report, once it pushes its findings to OpenCRQ. See [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules).
- For the scores, the [CVE sources](/opencrq/use/sources/vulnerability-sources/) give each CVE its CVSS vector (NIST), its exploitation probability (FIRST EPSS) and whether it is known to be exploited (CISA KEV). The tenant's threats, such as those OpenCTI streams, tell which CVEs they cite.

## Where findings come from

| Kind | **Type** in the list | From | Scored |
| --- | --- | --- | --- |
| A CVE on an asset | **Vulnerability** | OpenAEV, Microsoft Defender, XTM One, or attached by hand | Yes, from 0 to 100 |
| A technique a simulation ran on an asset, not stopped | **Control Response: Detection**, **Control Response: Prevention** | OpenAEV | No: it measures your controls instead |
| A TLS defect on a port of an asset, such as a legacy protocol it accepts | **Misconfiguration** | OpenAEV's post-quantum TLS check | No: the control its check measures carries the risk |
| A weakness that names no CVE, in the words of the tool that found it | **Misconfiguration** | An OpenAEV injector, or a scanner through XTM One | No: it names no CVE to score |

A finding is one flaw on one asset. When two integrations report the same CVE on the same asset, it stays one finding with two sources: XTM One counts as one more source. A technique finding has no score and no history: its verdict counts in the success rate of the controls that should have stopped it. See [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/). A misconfiguration is one defect on one asset, on one port for a TLS defect, and has no score either: see [Read what fixing a misconfiguration is worth](#read-what-fixing-a-misconfiguration-is-worth) and [Read the weaknesses that name no CVE](#read-the-weaknesses-that-name-no-cve).

## Read the findings

:::steps
1. Go to :menu[Findings]. The cards count the **Findings**, the **Impacted assets**, those **New, last 7 days**, and the findings in each band: **Critical**, **High**, **Medium**, **Low**. The first three count the applicable vulnerabilities and technique findings, not the misconfigurations; hover over **Findings** to read how many of them are technique findings, which have no score and sit in no band. **Pending vector** counts the vulnerabilities whose CVE has no usable CVSS vector: they have no score and sit in no band. The CVE either waits for NVD to score it or has no usable NVD record, and the list's **Score** column says which; see [Spot a CVE that NVD has no record of](#spot-a-cve-that-nvd-has-no-record-of). Once you scroll the rows, the cards fold away and the list takes the page; they come back when, at the first row, you keep scrolling up or press the Home, Page Up or up arrow key.

   ::screenshot{id=opencrq-findings-list alt="The All findings tab of Grand Meridian Hotels: one applicable finding, CVE-2024-3400 on the head-office VPN gateway, counted under Pending vector rather than in a band, its score pending."}

2. Stay on **All findings** to see one line per asset and flaw, sorted by **Score**, the worst first. **Search findings...** keeps the findings whose CVE identifier or title, technique identifier or name, misconfiguration, check name or asset name holds what you type, such as `CVE-2024-3400`, `weak certificate` or `VPN`; when none does, the list reads **No finding matches this search.** The words of a weakness are not searched: type `weakness` to find every weakness that names no CVE. **Filter by state** shows the **Applicable** findings by default; choose **Set aside, no longer reported or not exposed** or **All states** to see the others. **Type** keeps the **Vulnerability**, **Control Response** or **Misconfiguration** findings; its menu marks **All types** by default. **Filter by source** keeps one integration, or **Set by user** for the CVEs attached by hand.
3. Open **Unique findings** to see one line per flaw across the estate: a CVE with its **Worst finding**, its **Affected assets** and its **KEV / EPSS** reading. The misconfigurations stay out of it. Its **Score** is the worst asset's score, raised when the CVE reaches other assets at a close level, and capped at 100. **Search findings...** works here too, on the CVE or the technique only. Select a CVE to open its page across the estate, with the tabs **Overview**, **Assets**, **Attack**, **Remediation** and **Events**.
4. Select a finding to open it. A vulnerability opens on **Overview**, with the tabs **Score**, **Attack**, **Controls**, **Remediation**, **Activity** and **Events**. A technique finding or a misconfiguration opens on a single page, without tabs.
:::

## See the CVE in OpenCTI and OpenAEV

OpenCRQ shows where the same CVE lives in OpenCTI and OpenAEV, matched by its identifier and looked up with your own account in each module:

- On the CVE's page, the header's row of actions starts with one XTM One emblem. Its mark is purple when at least one module holds the CVE, grey otherwise. Hover over it to read **Across the XTM Platform**, **Not found across the XTM Platform** or **Some of the XTM Platform could not be read**.
- Select the emblem to open the **Across the XTM Platform** panel: a section for OpenCTI, then one for OpenAEV, each with a chip that gives its state.
- On the page of a finding, the row of actions starts with the same emblem. A vulnerability is looked up by its CVE, a technique finding by its technique identifier.
- In **Unique findings**, a module mark beside a CVE's identifier shows only when that module holds the CVE. It opens the vulnerability there, and hovering over it previews the object's type, name and facts.

  ::screenshot{id=opencrq-findings-cve-counterparts alt="The page of CVE-2024-3400 across the estate of Grand Meridian Hotels, with the XTM One emblem first in the row of actions of its header."}

Each section of the panel reads one of these chips:

- **Found**: the module holds the CVE. The section gives the object's type and name, the facts the module returns, such as its **Findings**, **Affected assets**, **Simulations**, **Last simulation**, **Reports** or **Relationships**, and the button **Open in OpenCTI** or **Open in OpenAEV**, which opens the vulnerability there in a new tab.
- **Not found**: the module is connected but does not hold this CVE yet. The section reads "It appears here once OpenCTI holds the same CVE." (or OpenAEV).
- **No access**: OpenCRQ cannot look the CVE up as you. Either the module is not linked to the platform's XTM One, and an administrator links it, or it has no account for your email, and an administrator of that module creates one.
- **Unavailable**: the module could not be reached; try again later.
- **Not connected**: the tenant's connector for the module is not set. Only a member with **Manage Security** sees this section, with the button **Connect OpenCTI** or **Connect OpenAEV**, which opens the connector's page. For the other members, the panel leaves the module out, and when neither module is connected, they see no emblem at all.

An administrator sets the connectors: see [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/) and [Import OpenAEV results](/opencrq/use/sources/openaev/).

:::xtm-one[Open in XTM One a finding it pushed]
On the page of a finding XTM One pushed, the **Across the XTM Platform** panel starts with an XTM One section. It reads **Found**, with the type **Finding**, and **Open in XTM One** opens the finding's page in XTM One in a new tab. Below it, a count such as "2 cases" heads the CTEM cases the finding joined, each a link. OpenCRQ reads them with your own XTM One account.

XTM One 1.261222.0, the version this documentation describes, serves both the finding's page and its cases. An XTM One 1.261214.0 serves neither: **Open in XTM One** then reaches no page, and no case is listed. See [Compatibility matrix](/deploy/upgrade/compatibility/).
:::

## Read how a finding weighs

The **Score** tab breaks the score in two parts, each out of 100, and the score is their geometric mean.

- **Exploitability** is how likely the flaw gets used. It averages two factors and multiplies the result by the controls the attack meets on the way:
  - **Reachability**: the asset's exposure (internet-facing weighs 1, internal 0.4, as an administrator with **Manage Security** sets them under :menu[Settings > Engine > CRQ Indicators]) times how the CVSS vector says the flaw is reached.
  - **Threat intelligence**: each signal sets a floor, and the highest wins. A listing in CISA KEV sets 0.9; a threat of the tenant that cites the CVE through a relationship that has not ended and passes the **Confidence gate**, and that was observed in the last 90 days or that no source ever dated, sets 0.35; the EPSS probability sets its own value. When two or more of these signals speak, the factor rises a third of the way toward 1. A high attack complexity in the CVSS vector then scales it down to about 57%, and on CVSS 4.0, present attack requirements scale it down again. It never falls below 0.05.
  - **Controls**: the posture of the controls that prevent or detect the techniques exploiting the flaw. The weakest path decides.
- **Impact** is what the flaw would damage: the asset's retained criticality times the CVSS impact, reduced by the controls that stand on the impact techniques. The retained level is the highest of the one declared on the asset and those its primary assets or an assigned user account pass on to it. The score's explanation names it, such as "Criticality high, times the vector impact.", with a button that opens the asset's **Criticality** dialog. See [Read where an asset's criticality comes from](/opencrq/use/attack-surface/assets/#read-where-an-asset-s-criticality-comes-from).

The bands follow the score: **Critical** from 90, **High** from 70, **Medium** from 40, **Low** below. They are not the CVSS severity: a critical CVSS on an internal, low-criticality asset behind strong controls scores lower than a high one on the internet-facing booking site.

The finding score helps you choose what to fix first; it is not the price. The attack run does not read the score: it reads each applicable vulnerability as an opening into the asset, with its threat, and walks the paths from there. A finding you set aside is no longer an opening. See [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).

The other tabs explain the score's inputs:

- **Attack** lists the **Threats citing this CVE**, each linking to its page in OpenCRQ's threat center, and the ATT&CK techniques that exploit it. When OpenCTI is connected, the card's link **Open CVE-2024-3400 in OpenCTI**, for example, opens the vulnerability there. Each threat's badge says how long ago it was last observed: red under 14 days, yellow under 90 days, blue beyond, and **Not dated** when no source dated it. Only a threat observed in the last 90 days counts as active, but a **Not dated** one still weighs in the threat intelligence factor. When some threats of OpenCTI are hidden from you, an alert at the top of the tab says why, such as **Some threats are hidden because you have no OpenCTI account.**: the list then holds only the threats you may read. See [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/).
- **Controls** lists the **Controls standing on this finding**.
- **Remediation** shows what the vendor published. When the CVE is in the CISA KEV catalog, a banner gives the action CISA requires and its deadline, as CISA published them.
- **Activity** shows the finding's state over time and its sources; **Events** the history of its score.

OpenCRQ keeps a year of score history: each `finding-score-recompute` run deletes the changes of score older than 365 days, except the one still in force a year ago, so a score that has not moved for a year keeps its line. A platform engineer changes the period with `RECOMPUTE__SCORE_HISTORY_RETENTION_DAYS`.

## Spot a CVE that NVD has no record of

A vulnerability finding has no score until its CVE has a usable CVSS vector, which the NVD source of the [CVE sources](/opencrq/use/sources/vulnerability-sources/) brings. OpenCRQ tells two cases apart, in the **Score** column of **All findings** and **Unique findings**, in the header of the finding and of the CVE's page, and on the **Score** tab:

- **Pending vector**: NVD has not given the CVE a usable vector yet. The first recompute after a vector arrives scores the finding.
- **No usable NVD record**, shortened to **No vector** in the lists: the NVD source read the CVE and found no record of it, or a rejected one. No vector will come from NVD, so the finding stays unscored. On the **Overview** tab, the CVE's identifier carries the same mark.

Both count under **Pending vector** in the cards of :menu[Findings]. Before you wait for a score that will not come, check the identifier, as the mark's tooltip asks: NVD does not know a CVE attached by hand with a mistyped number. Delete that finding and attach the right CVE, as [Attach a CVE by hand](#attach-a-cve-by-hand) shows.

## Read what fixing a misconfiguration is worth

OpenAEV's post-quantum TLS check reports each defect it finds on a port of an asset as a misconfiguration finding: **TLS handshake failed**, **No hybrid post-quantum key exchange**, **Legacy TLS protocol accepted**, **TLS 1.3 not supported**, **Certificate authority on P-256**, **Key below the transition floor**, **Weak certificate**, such as an expired certificate or one signed with SHA-1, and **Not checked** when the check could not test the port. The list names each one with its port, such as **Weak certificate (port 443)**, under the check's name, `tls-pqc`.

A misconfiguration has no score and carries no risk of its own: the risk lies in the coverage of **Post-Quantum Cryptography**, the control the check measures, in your **Harvest Now, Decrypt Later** scenarios. So it shows in **All findings** and on the asset's **Findings** tab, but stays out of the cards of :menu[Findings], **Unique findings** and the dashboards. Only **TLS handshake failed** and **No hybrid post-quantum key exchange** fail the asset's post-quantum verdict, as [Read the post-quantum TLS check of an asset](/opencrq/use/attack-surface/assets/#read-the-post-quantum-tls-check-of-an-asset) shows.

:::steps
1. In :menu[Findings], on **All findings**, choose **Misconfiguration** under **Type**.
2. Select a misconfiguration. Its page has no tabs. The **Information** card gives the **Misconfiguration**, with the line the check wrote about it, such as the certificate's expiry date or key size, its **Port** and **Check**, the **Asset**, the **Source**, the **First Seen** and **Last Seen** dates, the OpenAEV simulation and inject it comes from, and its **State**.
3. Read **What fixing it is worth**, which only the misconfigurations of the post-quantum TLS check have: one line per **Harvest Now, Decrypt Later** scenario whose data the asset transmits or stores, the largest gain first, with the scenario's **Annual Loss Exposure** and the **Fix gain (share)**.
:::

The **Fix gain (share)** is a share, not an exact price of the asset. The latest simulation of the scenario priced the control's lever: the annual loss the scenario would lose if every asset that fails the check passed it. Each failing asset takes an equal share of it, whatever data it carries, so the card reads "Each gain is about 1/N of fixing all N failing assets of its scenario, and the shares do not add up exactly." The caption under the gain gives the lever it is a share of. When the asset is a supplier's endpoint, the share is of the lever of that supplier fixing all its failing endpoints, and the caption starts with **Ask** and the supplier's name.

A line can also read:

- A sentence instead of a gain, when the asset already negotiates a hybrid post-quantum key exchange: the risk reads the check's verdict, which fixing this defect does not change.
- $0: fixing every failing asset does not lower the scenario's simulated annual loss, so no single asset does either.
- **Not priced**: the latest simulation counted no failing asset for the control, as the check failed after it ran. Select **Run CRQ** on the scenario to price the fix.
- **Not computed**: no simulation has priced the scenario's control levers yet, or the scenario had no annual loss exposure when they were computed. Give the scenario a threat event frequency and a loss magnitude if it has none, then select **Run CRQ** on it.

When the asset carries the data of none of your harvest now, decrypt later scenarios, the card says that fixing it lowers none of their risk: link the asset to the primary assets whose data it transmits or stores. See [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

A misconfiguration of the post-quantum TLS check is reported only while the check still finds it: it is never **Not exposed**. You set it aside as you set a vulnerability aside.

:::example[A legacy protocol on the booking site]
The risk manager of Grand Meridian France prices a **Harvest Now, Decrypt Later** scenario on Guest records, and links booking.grand-meridian.example to them as **Transmits**, beside the Booking database server, which **Stores** them. OpenAEV's post-quantum TLS check reports two misconfigurations on port 443 of the site: **No hybrid post-quantum key exchange** and **Legacy TLS protocol accepted**. The site's verdict is **Failed**, and so is the database server's.

The risk manager sets **Type** to **Misconfiguration** in :menu[Findings] and opens **Legacy TLS protocol accepted (port 443)**. **What fixing it is worth** lists the scenario, its **Annual Loss Exposure**, and a **Fix gain (share)** whose caption says it is about half of fixing both failing assets. **No hybrid post-quantum key exchange (port 443)** shows the same gain: it is the worth of the site passing the check, and only the key exchange makes it pass. Once a check finds the site negotiating a hybrid post-quantum key exchange, its verdict is **Passed**, and the legacy protocol, if still there, reads that the asset already negotiates one: it no longer weighs on the scenario.
:::

## Read the weaknesses that name no CVE

OpenCRQ files a weakness that names no CVE as a misconfiguration finding of its own check, one per asset and weakness:

| Reported by | **Check** | Named by | Reason line |
| --- | --- | --- | --- |
| An OpenAEV injector other than the post-quantum TLS check | **OpenAEV injector weakness (openaev-weakness)** | The injector's own words, up to 500 characters | "Reported by OpenAEV in simulation" and the simulation's name |
| A scanner whose finding XTM One pushes without a CVE | **Scanner weakness through XTM One (xtm-one-weakness)** | The scanner's own words | "Reported by", the scanner, and "through XTM One" |

:::steps
1. In :menu[Findings], on **All findings**, choose **Misconfiguration** under **Type**, or type `weakness` in **Search findings...**.
2. Read the **Finding** column: the check's name, `openaev-weakness` or `xtm-one-weakness`, then the weakness. A long weakness is cut: hover over it to read it whole.
3. Select the weakness. Its page has no tabs. In the **Information** card, **Misconfiguration** gives the weakness, with the reason line below it, and **Check** names the check. A weakness has no **Port**.
:::

A weakness has no score and measures no control. Its page has no **What fixing it is worth** card, and no scenario lists it under **Misconfigurations to fix first**. The cards of :menu[Findings], **Unique findings** and the dashboards leave it out, as they leave out every misconfiguration. On a supplier's endpoint, it stays out of the **Open misconfigurations** the supplier is asked to fix.

A weakness reads **No longer reported** once OpenAEV stops reporting it or XTM One withdraws it, and **Not exposed** while XTM One reports it fixed. You set it aside as you set a vulnerability aside.

:::example[A weakness on the head-office VPN gateway]
An OpenAEV simulation of Grand Meridian France runs a network scan against the Head-office VPN gateway. Its injector reports a weakness on the gateway that names no CVE. After the next synchronization, the validation engineer types `weakness` in **Search findings...** and finds it under the check `openaev-weakness`, with the injector's words beside it. Its page reads "Reported by OpenAEV in simulation" and the simulation's name. Once the network team fixes the gateway and the next simulation no longer reports it, the finding reads **No longer reported**.
:::

## Attach a CVE by hand

When you know of a vulnerability no integration reports:

:::steps
1. Open the asset from :menu[Assets], then its **Findings** tab.
2. Select **Create**. The **Attach a CVE** panel opens.
3. In **CVE ID**, type the identifier in full, in the form `CVE-YYYY-NNNN`, such as `CVE-2024-3400`. Any published CVE identifier works, not only those the tenant already knows. Another form reads **Enter a CVE ID in the CVE-YYYY-NNNN format**, and a CVE the asset already carries reads **This CVE is already attached to this asset**.
4. Select **Save**.
:::

The finding is marked **Set by user** as its source. A CVE the tenant did not hold enters its scope with the finding, still without scores: the CVE sources fill it in on their next runs, and the finding shows **Pending vector** until then. When NVD has no record of the CVE, see [Spot a CVE that NVD has no record of](#spot-a-cve-that-nvd-has-no-record-of). Only a finding attached by hand can be deleted: on its page, open **More actions**, the ⋮ menu beside **Set aside** or **Mark applicable**, and select **Delete**. One an integration reports comes back at its next synchronization. A link to a finding that was deleted or that you can no longer read opens **Finding unavailable**, with **See all findings** back to the list. A link to the page of a CVE or a technique across the estate that OpenCRQ cannot find for you opens the same page, with **See all unique findings** back to **Unique findings**.

## Set a finding aside

A finding you accept or that is not true should not count in your risk. Setting it aside takes it out of the counters, the unique findings, the asset's posture and the attack run, and keeps the decision on record.

:::steps
1. Open the finding and select **Set aside**.
2. Choose the **Type**:
   - **Risk accepted**: the flaw is real and you live with it. Its **Reason** is one of **Won't fix**, **Patch unavailable**, **Downtime not permitted**, **Application incompatibility**, **Compensatory control applied**, **Technical debt or end of life**, **Not externally exposed**, **Business exception**, **Vendor dependency** or **Other**.
   - **False positive**: the flaw is not true here, and the integration needs fixing. Its **Reason** is **Detection error**, **Not applicable** or **Other**.
3. Write the **Rationale**, up to 2,000 characters, for whoever reviews the decision next.
4. Select **Set aside**. The finding leaves the default list; choose **All states** to find it again.
:::

Your decision stands over the integrations' reports. To undo it, select **Mark applicable**. When a connector (OpenAEV or Microsoft Defender) still reports the finding, **Resync with connector** hands the state back to it: its next synchronization decides again. A finding only XTM One reports cannot be handed back.

An integration sets a finding aside on its own when it no longer reports it (**No longer reported**), or when a test finds the technique cannot reach the asset (**Not exposed**). There is no "remediated" state: a fixed vulnerability is one no integration reports any more, or one XTM One reports fixed, which reads **Not exposed**.

:::example[CVE-2024-3400 on the head-office VPN gateway]
OpenCTI streams Ember Tide as a threat to Grand Meridian: it targets CVE-2024-3400, the flaw it enters hotel chains through. The risk manager of Grand Meridian France attaches it to the Head-office VPN gateway, which is internet-facing and **High** in criticality: on the gateway's **Findings** tab, **Create**, then **CVE ID** CVE-2024-3400.

On 12 April the finding is **Applicable**, with **Set by user** as its source, but it has no score: the tenant's CVE sources have not given CVE-2024-3400 a CVSS vector yet (**CVSS base** reads **Not scored**, **EPSS** **Unknown**, **CISA KEV** **Not listed**), so it counts under **Pending vector**. Its **Attack** tab lists the two **Threats citing this CVE**: Ember Tide, last observed on 8 April through Operation Low Season, in red, and Velvet Harbor, last observed on 9 January, more than 90 days ago, in blue. Ember Tide is active, so its citation will weigh in the threat factor, but only once the finding has a score. Without a vector the attack run has no opening to read for it either, and the scenario prices of 12 April did not move. Once the NIST source scores the CVE, the finding gets its score and becomes a door into the gateway, until the risk manager deletes it once the gateway is patched, or sets it aside with a **Rationale** the auditors can read.
:::

## Check that it works

- In :menu[Findings], the counters and the list show the findings of every integration, with **Set by user** for the ones you attached.
- A finding you set aside shows under **Set aside, no longer reported or not exposed**, and the decision in the **History** of its **Activity** tab.
- The asset's **Events** tab shows the change of its **OpenCRQ Posture**.
- With **Type** set to **Misconfiguration**, the list shows the defects OpenAEV's post-quantum TLS check reported, each with its port, and the weaknesses OpenAEV's injectors or XTM One reported, each under its check's name.

## What's next

- [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/): the technique findings measure them.
- [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/), whose citations raise a finding's score.
- [Import OpenAEV results](/opencrq/use/sources/openaev/).
- [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/): the **Findings** tab of a harvest now, decrypt later scenario lists its **Misconfigurations to fix first**.
