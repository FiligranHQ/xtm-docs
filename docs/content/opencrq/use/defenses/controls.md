---
title: Set how strong your controls are and read how they held
description: Declare how strong and how widely deployed each of your controls is, per risk scope, and read how OpenAEV's tests and your compliance answers confirm or correct it.
sidebar_position: 1
doc_type: how-to
products: [opencrq, openaev]
personas: [risk-manager, validation-engineer]
owner: docs-opencrq
last_reviewed: 2026-11-04
---

Every attack OpenCRQ simulates meets your controls on its way to your primary assets: your email security, your EDR, your identity platform, your backups. How far it gets depends on what you declare for each control: its **strength** and its **coverage**. This page declares them, for the whole tenant or for one risk scope, and reads how they held when OpenAEV tested them. A control nobody declares, and that no source feeds (a published compliance assessment, Drata, the vulnerability scans that feed **Patch Management**, or OpenAEV's post-quantum TLS check), counts as not deployed, so the price of a scenario is only as good as these declarations. For the model behind the price, read [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).

## Before you start

- You are a member of the tenant: every member declares control postures.
- The controls are those of OpenCRQ's catalogue, 52 of them, each covering the ATT&CK techniques it prevents, detects or renders unusable. See the [control catalogue](/reference/opencrq/controls/). A link to a control the catalogue does not hold, or with a malformed identifier, opens **Control unavailable**, with **See all controls** back to the list.
- To read how the controls held, OpenAEV is connected to the tenant: OpenCRQ connects it at start-up when the deployment sets OpenAEV's URL and token for the tenant, as xtm-docker does for the first tenant. See [Import OpenAEV results](/opencrq/use/sources/openaev/).

## What you declare

Each control has two axes. You answer each with a level, from L0 to L3.

| Axis | The question | Levels |
| --- | --- | --- |
| **Strength** | How is the control implemented? | **Not deployed**, **Basic**, **Intermediate**, **Master**. Each level includes the ones below; **What each strength rung demands** gives the criteria of each level for that control. **Post-Quantum Cryptography** names its own levels: see [Declare post-quantum cryptography](#declare-post-quantum-cryptography) |
| **Coverage** | How widely is it deployed? | **None**, **Partial**, **Broad**, **Full**: the share of the perimeter the control concerns, not how well it works there |

You do not declare whether a control works when an attack comes: OpenAEV's tests answer that, technique by technique, and lower what you declared where they show less (see [Read how a control held](#read-how-a-control-held)).

A control not declared anywhere, and fed by no source, has no strength and no coverage: the attack run prices it as absent.

The **Effectiveness** of a control sums the two axes in one figure: the strength (**Basic** counts 0.55, **Intermediate** 0.84, **Master** 1), times the coverage (**Partial** counts 0.4, **Broad** 0.7, **Full** 1). It reads **Marginal** up to 30%, **Moderate** up to 55%, **Solid** up to 80%, **Strong** above; **Not deployed** at **Not deployed** strength, **Inactive** when the coverage is **None**. It helps compare controls at a glance; the attack run reads the two axes themselves, technique by technique, as audited by the tests.

## Declare a control for a risk scope

The tenant's declaration applies to every risk scope; a scope can declare its own, axis by axis, when its estate differs.

:::steps
1. Open the risk scope in the sidebar, then **Controls**. The list groups the 52 controls by domain (**Endpoints and servers**, **Network**, **Identities**, **Email and SaaS**...) with their **Strength**, **Coverage**, **Effectiveness** and **Last declared** date, and counts the controls not assessed.

   ::screenshot{id=opencrq-controls alt="The controls of Grand Meridian France grouped by domain, 46 of 52 not assessed: EDR Intermediate and Broad at 59% Solid, Patch Management Basic and Broad at 39% Moderate, both declared on January 12, 2026."}

2. Select a control. Its **Overview** gives its definition, the asset families it protects, its **Assessment** and the effectiveness over time.
3. Select **Edit assessment**.
4. For each axis, select a level. An axis the scope does not declare reads **Inherited from the tenant**, with the tenant's level selected; on an axis the scope declares, **Revert to the tenant value** drops that declaration.
5. Check the **Effectiveness** line under the two axes: once a change moves the effectiveness, it shows the old value struck through and the new one.
6. Write a **Comment**, which appears once you change a level: what is deployed, where, since when. It stays in the control's **Events**. Then select **Save**.

   ::screenshot{id=opencrq-controls-assessment alt="The assessment of the identity platform for Grand Meridian France: strength Intermediate, coverage Full, effectiveness Strong at 84%."}
:::

To declare for the whole tenant, open :menu[Controls] in the sidebar, outside any risk scope, instead. There, each axis also offers **Auto**, which takes the value from the control's sources: the published compliance assessments and Drata. **Auto** is only available when a source feeds the axis, and shows what it reads today. Switching an axis between **Auto** and a value you choose renames the **Comment** field **Justification**: say why there, though OpenCRQ saves without it.

**Patch Management** has one more source: the recurring vulnerability scans OpenAEV runs on your assets. OpenCRQ also counts as a scan a finding XTM One pushes through its API from a tool that reads installed versions: XTM One 1.261214.0 marks so a finding that carries the installed version of its software, when its sync to OpenCRQ pushes findings, which it does not by default. OpenCRQ reads, for each asset, its latest scan, and counts the assets scanned in the last 35 days:

- **Coverage** is the share of the assets OpenAEV knows that a scan reached in those 35 days: **Full** from 80%, **Broad** from 50%, **Partial** below.
- **Strength** is **Intermediate** when at least four in five of those assets came back clean, **Basic** otherwise. Scans alone never read **Master**.

The scan reading weighs on the strength as much as Drata's, and twice as much as your compliance answers. It sets the coverage unless Drata measures it. When no asset was scanned in the last 35 days, the scans feed nothing, and an **Auto** axis that only they fed is left unassessed rather than kept at its last value. To bring the scans in, see [Import OpenAEV results](/opencrq/use/sources/openaev/).

## Declare post-quantum cryptography

**Post-Quantum Cryptography** keeps what an attacker records today unreadable once a quantum computer can break classical encryption. Its strength levels have names of their own, in the list, the **Edit assessment** drawer and the **Events**:

| Level | Strength | What it means |
| --- | --- | --- |
| L0 | **Absent** | Classical key exchange only: every session recorded today becomes readable once a quantum computer breaks it |
| L1 | **Hybrid offered** | The hybrid exchange is accepted, but sessions that fall back to classical stay recordable |
| L2 | **Hybrid offered, and exported backups protected** | As offered, with the keys of exported backups protected too |
| L3 | **Hybrid enforced** | Classical key exchange is refused, so every session uses the hybrid exchange |

Under **Assessment**, its **Overview** shows the four levels, filled up to the one you declared, marked **Declared**.

The control counts only in **Harvest Now, Decrypt Later** scenarios. There, OpenAEV's post-quantum TLS check measures it on the assets that carry the scenario's data, whatever you declared:

- An asset whose latest check passed counts as protected, and one whose check failed as unprotected.
- An asset no check reached counts at your declared coverage.
- A strength declared **Absent**, or not declared, reads **Hybrid offered** as soon as one asset passes.

So, unlike the other controls, the tests can raise this one. The **Assessment** of the **Overview** and the **Edit assessment** drawer count the tested assets of your tenant that negotiate a hybrid post-quantum key exchange. When some do, the tests confirm at least **Hybrid offered** on those. Until a check reaches one of your assets, the count reads **No OpenAEV test has reached one of your assets yet.**

To read the verdict of one asset, see [Read the post-quantum TLS check of an asset](/opencrq/use/attack-surface/assets/#read-the-post-quantum-tls-check-of-an-asset). For the price, see [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

## Read how a control held

Declarations are what you believe. OpenAEV's simulations show what happened when an attack came.

- **Validation**, on a control that a security platform family can test, appears once OpenAEV is connected. Each line is a technique a simulation played: its **Scenario**, the **Platform family** that answered, the **Function** tested, the **Result** (**Prevented** or **Not prevented**, **Detected** or **Not detected**) and the **Tested assets**. Filter the lines by technique, function, result (**Held on every asset** or **Gave way on an asset**) and platform family. **Open in OpenAEV** opens the simulation.
- **Prevention** and **Detection** show the **Proof coverage** and **Success rate** of the tests, and how the success rate moved over time; the **Overview** repeats both figures, with **Open prevention** and **Open detection**. See [Read the success rate and the proof coverage](#read-the-success-rate-and-the-proof-coverage). They list the techniques the control covers, as a matrix or a table. Each technique shows its **OpenAEV result** and its **Engine efficacy**, the figure the attack run reads: on **Prevention**, the chance the control stops the technique when an attacker uses it; on **Detection**, how strongly it signals it. To read its calculation, select the information icon beside the figure in the table, or the technique in the matrix. Filter the techniques by **Confirmed by the tests**, **Lowered by the tests**, **Not tested** and **Tested, not covered**.
- **Renders unusable**, on a control that encrypts what an attack takes, lists the techniques whose data stays unreadable, as a matrix or a table. Its **Unreadable** column tells for how long. **Internal Traffic Encryption** and **Wi-Fi Security** hold **Until a quantum computer can decrypt**. **Post-Quantum Cryptography** holds **Beyond the day a quantum computer can decrypt**. A classical link also counts as a block in a scenario of another outcome, so **Prevention** lists it too. **Post-Quantum Cryptography** prevents and detects nothing: its **Prevention** and **Detection** tabs point to this tab. Select a row of the table to open the technique in the settings' ATT&CK taxonomy. The **Overview** counts these techniques, with **Open renders unusable**.

  ::screenshot{id=opencrq-controls-renders-unusable alt="The Renders unusable tab of Post-Quantum Cryptography: 12 techniques whose data stays unreadable, among them Network Sniffing and Adversary-in-the-Middle, highlighted on the ATT&CK matrix."}

- **Risk Scenarios** lists the scenarios whose techniques the control covers, each followed by its risk scope, with the number of **Shared TTP**. The search box finds a scenario by its name or by the name of its risk scope.
- **Events** records every change of the posture, its author and its comment. A save that changes the comment alone reads **Comment changed.**

The attack run reads a control technique by technique. On a technique OpenAEV has not tested, the efficacy is the declaration: what your strength and your coverage give on that technique. On a tested technique, the tests audit the declaration, they never raise it:

> Engine efficacy = declaration − tested share × (declaration − rate the tests held)

The tested share is the part of the risk scope's hosts the tests ran on, and the term in brackets counts only when the tests held less often than you declared. A test cannot create coverage nobody declared, so a control declared absent stays absent, and a test that does better than the declaration leaves it as it is. The test results count for as long as the **Validity of a test result** set in the [quantification engine](/opencrq/configure/quantification-engine/) allows. **Post-Quantum Cryptography** is the exception: its check sets the coverage asset by asset, as [Declare post-quantum cryptography](#declare-post-quantum-cryptography) explains.

OpenAEV may test a control on a technique the catalogue does not credit it with. Its **Engine efficacy** reads **Not declared** in the table, and **Tested, not declared** in the matrix; the **Tested, not covered** filter lists it, and the attack run leaves its tests out. If your deployment does act on it, select **Link** at the end of its row, or **Declare on** the control at the bottom of its calculation: the technique joins the control for your tenant, and its tests count. **Link a technique** adds any other technique, **Unlink** takes one out, and **Reset prevention links** or **Reset detection links** discards your changes and goes back to the catalogue. The **Assessment evidence** of a control lists the compliance answers that feed it; see [Measure your compliance maturity against a framework](/opencrq/use/defenses/compliance/).

## Read the success rate and the proof coverage

The **Prevention** and **Detection** figures of a control, on its tabs of those names and on its **Overview**, answer two questions in two units. Read them together: a high success rate on a few techniques proves little.

- **Proof coverage** counts techniques: the techniques an OpenAEV simulation reached, out of those the control covers for that function. It reads, for example, `10% (15 / 147)`.
- **Success rate** counts OpenAEV tests. A test is the result of one technique on one host of your estate. It held when its latest result did not find the host exposed. The rate reads, for example, `9% (3 / 32 tests)`. Below it come the tests that gave way, such as `29 tests not prevented` or `29 tests not detected`, and the date of the last proof.

Each test counts on its own, so a partial success shows: a technique that held on one host out of three adds one held test out of three, even though the technique as a whole gave way. A few rules decide what counts as a test:

- Only a result on a host is a test. A result on another kind of asset, such as a web application, still counts in the proof coverage, but not in the success rate.
- A test on a sub-technique counts once: under the sub-technique when the control covers it, otherwise under its parent.
- A result older than the **Validity of a test result** counts no test.
- A function that no test reached shows no success rate, only its proof coverage.

The **Evolution** chart beside the figures draws the success rate and the proof coverage over the period you choose. Hover a mark where the rate changed to read its date, the rate and its change, then a line such as `3 of 32 tests held` and the proof coverage. The chart comes from a daily recording, so its last point can lag the figures by up to a day. The upgrade to OpenCRQ 0.261216.0 clears that history; the next daily recording rebuilds it from the stored test results, counted in tests.

:::example[MFA for the front-desk accounts]
On 12 January 2026, Grand Meridian France declares its identity platform (IDP) as it is: single sign-on, MFA for the head-office staff only. **Strength** **Basic**, **Coverage** **Partial**, with the **Comment** "Single sign-on; MFA for head-office staff only, not the front-desk accounts".

The treatment plan MFA for the front-desk accounts is completed on 27 February. On 2 March, the risk manager opens **Controls** under Grand Meridian France in the sidebar, selects the identity platform, then **Edit assessment**: **Strength** **Intermediate**, **Coverage** **Full**, and the **Comment** "MFA on every account, the front desks included, since 2026-02-27".

The control now reads 84%, **Strong**. Its **Events** tab shows both declarations, from **Basic** to **Intermediate** and from **Partial** to **Full**, and its **Risk Scenarios** tab the two French scenarios it stands on: Data Breach on Guest Records and Ransomware on the Booking Platform. OpenCRQ prices them again on the new posture, and their annual loss falls.
:::

## Check that it works

- The scope's **Controls** list shows the new levels and a **Last declared** date of today.
- In the status filter above the list, which reads **All assessment statuses**, **Overrides on this scope** lists the controls the scope declares itself.
- The scenarios the control stands on are priced again: their **CRQ** tab dates the run.

## What's next

- [Choose the treatment plan that removes the most loss](/opencrq/use/decide/treatment-plans/): a plan sets target levels for controls and prices the difference.
- [Measure your compliance maturity against a framework](/opencrq/use/defenses/compliance/), whose published answers feed the controls.
- [Import OpenAEV results](/opencrq/use/sources/openaev/).
- [Prove a threat against your defenses with the CTEM fleet](/workflows/ctem-threat-validation/), where a test lowers a declared control and a re-test proves its fix.
