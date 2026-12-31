---
title: Build and price a risk scenario
description: Create a risk scenario on the primary assets of a risk scope, let OpenCRQ price it as an annualized loss, and read the price on its CRQ tab.
sidebar_position: 2
doc_type: how-to
products:
  - opencrq
personas: [risk-manager]
owner: docs-opencrq
last_reviewed: 2026-12-10
---

A risk scenario is one line of your risk register, priced in money: an attack outcome, such as ransomware or a data breach, on the primary assets of a risk scope. OpenCRQ prices it as an **Annualized Loss Expectancy** (ALE), with the range the expected annual loss takes as the uncertain inputs vary, and keeps the price current as threats, controls and assets change. This page creates a scenario, reads its price, and follows it in the scenario list. If you are new to the method, read [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/) first.

## Before you start

- You are a member of the tenant. Every member works on risk scopes, scenarios and assets; no capability is needed.
- The risk scope exists and holds at least one primary asset, with its business resources. See [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/).
- The scope's financial profile is answered, so the scenario's losses have amounts: see [Set what an attack costs with the financial profile](/opencrq/use/quantify/loss-drivers/).
- Threats reach the tenant from OpenCTI: see [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/). Without it, the threats of **OpenCRQ Default Threats** can stand in. A new tenant starts with them switched off: someone with **Manage Security** turns them on in the **Threats** step of **Get started**. OpenCRQ prices a scenario against the threats likely to lead to its outcome, weighed more when they target the scope's sector and country: see [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/). A scenario that no threat weighs on stays unpriced.

## Create the scenario

:::steps

1. In the left navigation, open your risk scope, which the menu lists after **Budget Reviews**, click :menu[Risk Scenarios], then **Create**. From the tenant's own :menu[Risk Scenarios], the wizard starts with a **Risk scope** step instead.

2. On **Outcome**, choose the attack outcome: what the attacker is after. You cannot change it after creation, because the scenario's timing assumptions and threat intelligence derive from it. The [attack outcomes reference](/reference/opencrq/attack-outcomes/) describes the eight. Click **Next**.

   ::screenshot{id=opencrq-risk-scenarios-create-outcome alt="The Create Risk Scenario wizard on its Outcome step, with the eight attack outcomes from Data Breach & Resale to Service Disruption, Harvest Now, Decrypt Later among them."}

3. For **Harvest Now, Decrypt Later** only, choose the **Framing** and the **Entry path** on **Attack entry**, then click **Next**. See [Price a harvest now, decrypt later scenario](#price-a-harvest-now-decrypt-later-scenario).

4. On **Target Assets**, select the primary assets the outcome would hit. The assets under **Suggested for this outcome** hold business resources the outcome has loss drivers for; the others come under **Other assets**. Click **Next**.

5. On **Review & Create**, check the **Name** that OpenCRQ built from the outcome and the assets, and change it to the wording of your risk register. Add a **Description** and an **Owner**, then click **Create Scenario**.

:::

The scenario opens on its **Overview** tab, and OpenCRQ runs its first simulation. When **No loss driver is recommended** shows on the last step, the outcome and the business resources of these assets have no pairing in the loss model: you can still create the scenario and price any driver by hand.

You can also start from a threat you follow. In :menu[Threats > Threats], the header of a threat offers **Quantify risk** when it names the outcome the threat best matches. It opens this wizard with that outcome chosen on **Outcome**, which you can still change. From the tenant's threat center, the wizard starts with the **Risk scope** step. See [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/).

## Check what the price rests on

A scenario's tabs hold its inputs. Two of them decide most of the price:

- **Threat** holds the **Threat Event Frequency (TEF)**, how many attack attempts a year the scenario faces. A new scenario takes it from the catalogue, in **Auto** mode. See [Set the threat event frequency](/opencrq/use/threats/threat-event-frequency/). The same tab lists the **Relevant Threats** that weigh on the scenario, whatever their source: click one to see why it weighs, and whether its probability on the outcome comes from OpenCRQ's model or from the judgment of **OpenCRQ Default Threats**. See [How a threat gets into a scenario](/opencrq/use/threats/threat-center/#how-a-threat-gets-into-a-scenario). When OpenCTI or OpenAEV is connected to the tenant and holds the same threat, its mark beside the threat's name opens it there, in a new tab. Hover the mark to preview what that module holds on the threat first. **Search threats...** above the list finds a threat by its name. When some threats are hidden from you, by your OpenCTI rights or because OpenCRQ cannot ask OpenCTI what you may see, a warning above **Relevant Threats**, and above **Most Active Threats** on the **Overview**, says why and who can change it: see [Read why some threats are hidden](/opencrq/use/threats/threat-center/#read-why-some-threats-are-hidden).
- **Financial Impact** holds the loss estimates, derived from the scope's financial profile. See [Set what an attack costs with the financial profile](/opencrq/use/quantify/loss-drivers/).

**Targets** shows the supporting assets behind the primary assets, **Findings** the vulnerabilities on them, **TTP** the techniques the scenario's threats use, and **Controls** how your controls stand against those techniques. When an input is missing, the scenario says which one, with a link to the tab that fills it.

On **Targets**, select a supporting asset in the dependency graph to read its **Criticality**: the retained one, the highest of the level declared on the asset and the levels derived from the primary assets it serves or an identity assigned to it. The information mark beside the level shows where it comes from: the declared level, the derived ones and the retained one. The finding scores use that retained level. See [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/). When the scenario's only primary asset declares no dependency yet, **Targets** offers to open that primary asset's page, where its **Business dependencies** section declares them.

On **Findings**, a CVE with no usable CVSS vector yet reads **Pending vector** instead of a score. It reads **No vector** when NVD has no record of the CVE, or rejected it: NVD will not score it, so check that the CVE id is correct. See [Review the findings on your assets](/opencrq/use/attack-surface/findings/).

To test the scenario's attackers against your defenses, click **Simulate in OpenAEV** in the scenario's header. It opens, in a new tab, the OpenAEV scenario built from one of the **Relevant Threats**: the one with the highest **Score** among those OpenAEV holds. The button shows only when OpenAEV is connected to the tenant and holds such a scenario. What the simulation proves about your controls comes back through the OpenAEV connector: see [Import OpenAEV results](/opencrq/use/sources/openaev/).

## Read the price on the CRQ tab

The **Overview** tab gives the headline: the **Annual Loss Exposure**, the mean ALE that the **CRQ** tab shows as **Annualized Loss Expectancy**, and the three factors it multiplies, the **Threat event frequency (TEF)**, the **Effective susceptibility** and the **Loss magnitude (LM)**. The **Effective susceptibility** is the share of an attack's loss that lands: an eviction counts 15 % of the loss magnitude, the response it cost, a noticed impact 75 %, an unnoticed impact 100 %, a blocked attack nothing. The **CRQ** tab shows the latest run in full.

::screenshot{id=opencrq-risk-scenario-crq alt="The CRQ tab of Data Breach on Guest Records: the attack run outcomes, nearly every attack blocked before the objective, the loss event frequency with its TEF input, the annualized loss expectancy with its p10 to p90 band, and what the run rests on, with its two admitted actors."}

| Section | What it tells you |
| --- | --- |
| **Attack run outcomes** | The share of attacks **Blocked before the objective**, **Evicted in time**, ending in an **Impact, noticed** or an **Impact, unnoticed (lower bound)**. The four sum to one |
| **Loss Event Frequency (LEF)** | How many loss events a year, with the **TEF input** the run drew from |
| **Annualized Loss Expectancy (ALE)** | The mean annual loss, with its p10 to p90 band: the range the expected annual loss takes in eight worlds out of ten, as the uncertain inputs vary. It is not the range of a single year's loss. The mean is the figure that adds up across scenarios, the band is not |
| **What this run rests on** | The run date, the **Worlds drawn**, the calibration and the control catalogue, the **Admitted actors**, the **Estate walked** and the **Target boost**. Two runs that differ here are not comparable |
| **Actors** | Each class of attacker the run weighed, its **Share**, how often it **Lands an impact**, and its ALE. When no asset of the scope can be attacked without initial access, the card names the attack path the run did not play |
| **Attacks the run could not score** | The technique and asset family pairs no control of yours contests (your gap), and those no control of the catalogue reaches (a modelling gap, absent from every figure) |
| **Technique values** | For each technique, what the ALE would drop by if a control stopped it every time (**By preventing it**), if its detection were fully covered (**By detecting it**), and the two added (**Value of interdicting**). Each is a ceiling for that technique alone: the amounts overlap and do not add up across techniques |
| **Simulation History** | Every run OpenCRQ stored, with its ALE mean, LEF mean and technique coverage. See [Keep the price current](#keep-the-price-current) for the runs it does not store or keep |

Every **What it means and how it is computed** button explains its figure, with its caveat. OpenCRQ works in US dollars: every amount you enter and every price it gives is in dollars.

## Price a harvest now, decrypt later scenario

A **Harvest Now, Decrypt Later** scenario prices encrypted data recorded today and read once a quantum computer can break its key exchange. [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced) explains the model. Its wizard adds an **Attack entry** step after **Outcome**, with two choices:

- **Framing**: **The full chain**, the default, prices how likely an adversary is to capture your traffic, then decrypt it. **Access to the traffic assumed** takes the capture as given and prices what the recorded traffic exposes.
- **Entry path**: where the attack starts. **Any initial access**, the default, plays whichever initial access the threat actors use. **A chosen initial access** plays the one technique you pick in **Initial access technique**. **Already inside the estate** starts from a foothold in the estate. **Outside the perimeter** records the traffic on its way, outside the estate, where none of its controls applies. With **Access to the traffic assumed**, the entry path is not used.

::screenshot{id=opencrq-risk-scenarios-create-entry alt="The Attack entry step of the Create Risk Scenario wizard for Harvest Now, Decrypt Later: The full chain selected under Framing, and Outside the perimeter under Entry path."}

Choosing another outcome puts both choices back to their defaults. The **Name** that OpenCRQ builds ends with the framing, such as `Harvest Now, Decrypt Later on Guest records, full chain`. **Review & Create** shows the **Framing** and the **Entry path** beside the outcome and the assets.

The scenario's header shows its framing and its entry path; the information mark beside the framing says what it answers. To change either, open **More actions** in the header and choose **Edit**: OpenCRQ prices the scenario again at once. The attack outcome stays fixed.

A harvest that succeeds is never detected, so no incident count gives its frequency. On **Threat**, the TEF in **Auto** mode is suggested from the scope's **Espionage** frequency. With **Access to the traffic assumed**, the TEF switches to **Manual**, prefilled with that suggestion: the frequency is yours to set. When the scope has no **Espionage** frequency, enter one by hand. See [Set the threat event frequency](/opencrq/use/threats/threat-event-frequency/).

On **Relevant Threats**, an actor counts toward the scenario through the first that applies:

- a judgment;
- the analyst label `harvest-now-decrypt-later`, on the actor or on a campaign attributed to it;
- the rule: a state-sponsored actor likely to lead to **Espionage** that uses a bulk collection technique, such as network sniffing or adversary-in-the-middle;
- the outcome counter, when it gives more.

The scenario's tabs add cards of their own:

- **Overview**: **Decrypted while still sensitive** gives the share of the simulated worlds where a quantum computer arrives before the data's **Sensitivity lifetime** ends. The loss counts in full in those worlds, and not at all in the others. A post-quantum control lowers the likelihood that a harvest is decrypted, not the amount of the loss. With **Outside the perimeter** and no internet-facing asset carrying the data, **No internet-facing asset carries this scenario's data** warns that every attack is blocked: the loss reads zero until you **Set the exposure of the assets carrying the data**.
- **Controls**: when the post-quantum TLS check of OpenAEV measures a control, its card adds "measured on this scenario's data" to its name. It gives the control's **Coverage** and **Strength**, and the **Passed**, **Failed** and **Untested** assets: see [How the post-quantum TLS checks measure Post-Quantum Cryptography](/opencrq/use/sources/openaev/#how-the-post-quantum-tls-checks-measure-post-quantum-cryptography). **Shorter retention** prices a **Shorter lifetime (years)** on the latest run, with the **Risk left** and the **ALE Reduction**: a what-if that changes no asset.
- **Targets**: **Assets to link or qualify** lists the assets the harvest cannot count yet, with **Set the exposure**, **Link to this scenario's data** or **Qualify the role**. An asset linked with no role counts in no harvest until you say it transmits or stores the data.
- **Findings**: **Misconfigurations to fix first** ranks the misconfigurations by their **Fix gain (share)**, with the **Data it carries**. It lists only the misconfigurations a measured control checks: a weakness that OpenAEV or XTM One reports has no fix lever, so the card leaves it out. **Ask the supplier** lists the suppliers whose **Failing endpoints** carry the data, with the **Gain if the supplier fixes them**; it judges the endpoints on the same checks.

:::example[Price the harvest of the guest records traffic]
Grand Meridian France fears that a state actor records the booking traffic of its guests, to read it in a few years. The guest records travel through booking.grand-meridian.example, which transmits them. The risk manager creates the scenario:

| Step | Value |
| --- | --- |
| **Outcome** | **Harvest Now, Decrypt Later** |
| **Framing** | **The full chain** |
| **Entry path** | **Outside the perimeter** |
| **Target Assets** | **Guest records** |

OpenCRQ names it `Harvest Now, Decrypt Later on Guest records, full chain` and suggests its TEF from the scope's **Espionage** frequency. Outside the perimeter, no control of the estate stops the recording. Post-quantum cryptography on the booking site, or a shorter retention of the records, lowers the price. See [Declare post-quantum cryptography](/opencrq/use/defenses/controls/#declare-post-quantum-cryptography).
:::

## See what changed between two runs

When a scenario has two runs or more, the **Overview** tab shows **What changed** beside the **Annual Loss Exposure**. Click it, or click the exposure or one of its three factors, to open the comparison on that figure. It compares two runs of the scenario: by default the latest one and the last one at least seven days older.

- The tabs choose the figure: **Annual Loss Exposure**, **Threat event frequency (TEF)**, **Effective susceptibility** or **Loss magnitude (LM)**. Each shows the figure **Before** and **After**, its change, and its curve over every run of the scenario.
- **Previous run**, **7 days**, **30 days**, **90 days** and **1 year** pick the two runs, ending on the latest. A click on the curve moves the nearer of the two onto that run. **Zoom in** fits the curve to the runs compared.
- The tiles below count the changes between the two runs by category: **Controls**, **Critical findings**, **High findings**, **Other findings**, **Critical assets**, **High assets**, **Other assets**, **Attack frequency**, **Attacker mixture**, **Run results** and **Model**. Each tab shows only the categories that can move its figure. Click tiles to keep only their categories; **Show all** brings the others back.
- **Attacker mixture** holds the attackers each run simulated: the share of each class of attacker, the **Admitted actors**, and **Actor repertoires**. **Actor repertoires** reads **The techniques, CVEs or weights of the admitted actors changed**: a change inside one class of attacker, such as an actor gaining techniques, which the class shares barely show. It sits on the first run that read the new repertoires, with a link to the **Threat** tab. A run stored before OpenCRQ recorded repertoires lists no such change. The figures a run computed, such as its TEF or its share of blocked attacks, stay under **Run results**.
- The chronology lists each change in order, from the **Earlier run** to the **Later run**, such as a control's strength or coverage that moved or a TEF switched from automatic to manual, with a link to the tab where it happened. The figures the engine computed differently come last, in a box under the **Later run** that names the dates of the two runs: "What the engine computed differently between the run of" one date "and the run of" the other.
- When the ALE moved by more than 0.1 % and the changes recorded do not account for it, the chronology says so on the later run: "Annualized loss expectancy (ALE) moved more than the input, model or estate changes recorded between these runs explain". That happens when no change is recorded. It also happens when the only changes are class shares moving by less than one percentage point, beside a change of the **Admitted actors** at most, while the ALE or the probability that an attack lands an impact moved by more than 5 %. The computed figures then show on the later run too. Weigh such a move as a real shift, not as noise.

::screenshot{id=opencrq-risk-scenario-changes alt="What changed for Data Breach on Guest Records, on its Annual Loss Exposure tab over 7 days: the exposure on the run of Mar 2, 2026 and on the run of Apr 12, 2026, its curve over every run since January, lower after March, and the changes between the two runs by category, one of them in Other findings."}

A change of **Model**, such as a new calibration or control catalogue, moves the figure without any change of your risk: weigh it before you report the change.

## Follow your scenarios

:menu[Risk Scenarios] lists the scenarios of the scope, or of every scope from the tenant's own entry, where each card names its risk scope above the scenario. The **Cards view** shows each scenario's ALE with its p10 to p90 band, the change over its history with a line of past prices, and its **Outcome**, **Targets**, **Owner** and last simulation. The **Lines view** shows the same as columns, with the **Status** of each scenario:

- **Ready**: every input is filled in and reflected by the latest simulation;
- **Stale**: inputs changed after the latest simulation;
- **Incomplete**: the **Financial Impact** was never filled in or comes to no loss at all, or the **Threat Event Frequency** in **Manual** mode was never filled in. A frequency in **Auto** mode always counts as filled in, even before OpenCRQ first computes it;
- **Not simulated**: no simulation has run yet;
- **No mapped asset**: the scope is measured over its mapped assets, maps none and declares no estate. Map assets into it, or declare its estate. The scenario's card offers **Manage assets**, and its **CRQ** and **TTP** tabs say it is not priced, with **Manage assets** and **Declare the estate**.

::screenshot{id=opencrq-risk-scenarios-list alt="The Risk Scenarios of Grand Meridian France as cards: Ransomware on the Booking Platform at $254K a year, down $9K, and Data Breach on Guest Records, down since January, each with its ALE, its p10 to p90 band and a line of past prices."}

## Keep the price current

OpenCRQ prices a scenario again on its own when something its price depends on changes: findings, supporting assets, controls, threats or loss estimates, and once a day for what changes with time alone, such as threat activity. These automatic runs update the price only. A full run also recomputes the what-ifs: the technique values, the CVE values, the control levers and the treatment plans. **Run CRQ**, a control's posture declared on the risk scope, and a financial profile change that moves the scenario's loss estimates each ask for one. A control's strength or coverage changed for the whole tenant recomputes that control's levers only. A card whose figures are older than the price says **Computed on** a date **before the current ALE**, and offers to recompute them. To price a scenario right away, click **Run CRQ** in its header: the run appears in the **Simulation History**. **Run CRQ** waits while OpenCRQ weighs the scenario's threats, after it is created or when its threats change: its tabs then say **Weighing the threats for this scenario. This page updates on its own once it is done.** The [background processes reference](/reference/opencrq/processes/) lists what runs when.

OpenCRQ stores a run only when it tells something new. A run you ask for with **Run CRQ** is always stored. An automatic price run stores nothing when the scenario's latest run was computed from the same inputs, or when its result equals the latest run's: the **Simulation History** then gets no new line, and the latest run stands for it. Runs older than 366 days are thinned by the daily retention: of each day, a scenario keeps its last run, besides its two latest runs, the runs its current figures are read from, and those a budget review reads.

To change the name, description, owner or primary assets, open **More actions** in the header and choose **Edit**. To delete a scenario, open **More actions** on its card and choose **Delete**. A link to a deleted scenario then opens **Risk scenario unavailable**, with **See all risk scenarios** to go back to the list.

:::example[Price the theft of the guest records]
On 9 January 2026, the shared night.audit front-desk account exported guest records from Grand Meridian's booking platform at night. The risk manager adds the risk to the register of Grand Meridian France:

| Step | Value |
| --- | --- |
| **Outcome** | **Data Breach & Resale** |
| **Target Assets** | **Guest records**, under **Suggested for this outcome** |
| **Name** | `Data Breach on Guest Records` |
| **Description** | Cybercriminals reach the guest records the booking platform holds, copy them and resell them: 2.4 million guests across the EU to notify, with the data protection authorities, and claims to answer. |

OpenCRQ prices it on 12 January, its TEF in **Auto** mode, read in the TEF catalogue for the scope's country, sector and size. After multi-factor authentication reaches every front-desk account on 2 March, the price falls, and stays there. On 12 April, the **CRQ** tab shows nearly every attack blocked before the objective. **What changed**, on its default **7 days**, compares the run of 2 March with the latest one: one new finding and no change of controls.

When attacks rarely land, the mean can sit above the p90: nearly every world prices an expected loss close to zero, and a rare one tens of millions. The ransomware scenario beside it reads $254K with p10 and p90 both at $0, for that reason. For such a scenario, report the mean and the loss exceedance curve of its **Overview**, not the band.
:::

:::xtm-one[Ask XTM One to build or explain a scenario :ee[]]
With the Enterprise Edition of XTM One, an AI agent can create a risk scenario, run a CRQ simulation and read its latest run, for example to explain why the ALE of a scenario moved between two runs. It can also tell how a CVE, such as `CVE-2024-3094`, would be exploited on the scenario's supporting assets: up to 30 of them, highest impact first, each with its exposure, the ATT&CK techniques in attack order and the primary assets behind it. For each, it says whether a mapping names the CVE or OpenCRQ derived the techniques from the CVE's weakness or its CVSS vector.

When the agent asks before running tools, its changes to a scenario, its loss estimates or the risk tolerance wait for a person to approve them, unless a rule lets them run: see the [tool approvals](/xtm-one/administer/ai-governance/#approve-what-agents-do). The built-in agents of XTM One's built-in fleets never ask before running a tool: their fleet's [human approval level](/xtm-one/build/fleets/#choose-what-waits-for-a-person) sets what waits for a person.
:::

## What's next

- [Set the threat event frequency](/opencrq/use/threats/threat-event-frequency/) of the scenario.
- [Set what an attack costs with the financial profile](/opencrq/use/quantify/loss-drivers/).
- [Choose the treatment plan that removes the most loss](/opencrq/use/decide/treatment-plans/).
- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).
