---
title: Set how strong your controls are in the Defenses step
description: Assess the strength and coverage of your controls by hand, or bring them from Drata and OpenAEV, in the Defenses step of Get started, so OpenCRQ knows how much of an attack they stop.
sidebar_position: 5
doc_type: how-to
products: [opencrq]
personas: [risk-manager, admin]
owner: docs-opencrq
last_reviewed: 2026-11-20
---

**Defenses** is the fourth step of :menu[Get started]. Your controls decide how much of an attack is stopped, and a control left unassessed counts as absent: your losses are then overestimated. The step assesses the 52 controls of OpenCRQ's catalogue from three sources, which add up: Drata, OpenAEV, and the assessment you give yourself.

## Before you start

- You are a member of the tenant. Assessing a control needs no capability.
- To set up Drata, you have **Manage Security**, and a platform administrator has given OpenCRQ the Drata API key of the tenant. See [Import compliance readiness from Drata](/opencrq/use/sources/drata/#before-you-start).
- To set up OpenAEV, you have **Manage Security**, and a platform administrator has given OpenCRQ the URL and the token of your OpenAEV instance. See [Import OpenAEV results](/opencrq/use/sources/openaev/#before-you-start).
- You know what each control means for OpenCRQ: its **strength** and its **coverage**. See [What you declare](/opencrq/use/defenses/controls/#what-you-declare).

## The defense sources

Under **Defense sources**, the step reads "Use as many as you need, they add up." Beside it, how many controls of the catalogue the tenant has assessed, such as **12 of 52 capabilities assessed**, and **See all controls**, which opens the list of the controls.

::screenshot{id=opencrq-get-started-defenses alt="The Defenses step of Get started for Grand Meridian Hotels: under Defense sources, three tiles side by side, Drata Unavailable, OpenAEV with the state of its connector and the line Assesses the controls its simulations test., and Assess yourself with its Assess button."}

| Tile | What it brings | What it shows |
| --- | --- | --- |
| **Drata** | The strength and the coverage OpenCRQ derives from the Drata controls mapped to each of its controls | The state of the connector: **Unavailable**, **Not configured**, **Never synced**, **Syncing**, **Healthy** or **Failing**, then the progress of a run while one goes. **Configure** opens it |
| **OpenAEV** | What the tests of OpenAEV show of your controls. The tile reads "Assesses the controls its simulations test." | The same as Drata: the state of the connector, then the progress of a run while one goes. **Configure** opens it |
| **Assess yourself** | The strength and the coverage you declare for each control | How many controls you assessed by hand, such as **3 capabilities assessed by hand**, and **Active** once there is one. **Assess** opens the **Assess yourself** panel |

The **Drata** and **OpenAEV** tiles show no count: OpenCRQ does not tell which assessments a connector fed. A control with one axis set by hand counts on the **Assess yourself** tile, whatever set the other.

What OpenAEV brings to your controls comes in three ways. The results of its simulations audit your controls technique by technique: where a control held less often than declared, the price of a scenario reads it weaker. See [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/). The recurring vulnerability scans OpenAEV runs on your assets assess one control of the catalogue, **PATCH**, **Patch Management**, when OpenAEV serves its snapshot export. Of the assets OpenAEV knows, the share a scan reached in the last 35 days sets its coverage: **Full** from 80%, **Broad** from 50%, **Partial** below. The scans read **Intermediate** strength when at least 4 in 5 of those assets came back clean, **Basic** otherwise. They weigh like Drata, and a coverage Drata measures comes first. Without a scan in 35 days, they assess nothing. See [Import OpenAEV results](/opencrq/use/sources/openaev/).

OpenAEV's post-quantum TLS check, last, measures the coverage of **Post-Quantum Cryptography** asset by asset, in the scenarios where an attacker records your data today to decrypt it once a quantum computer can: an asset whose latest check passed counts as protected, and one that failed as unprotected, whatever you declared. It assesses no control, so the counts of the step do not move. See [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

The step is started once one control is assessed, and done once the 52 are. Any source counts: your own assessment, Drata, the OpenAEV scans, a published framework assessment, or a declaration the **Enterprise** risk scope makes on its own. A control assessed **Not deployed**, or **Absent** for **Post-Quantum Cryptography**, counts too. A started step is enough for Get started to finish.

## Assess your controls yourself

The panel writes the tenant's assessment of each control: it applies to every risk scope, except where a scope declares its own. It is the assessment the **Controls** page shows. The panel has no **Comment**, and a choice made in it keeps the comment the control holds. To declare a scope's own posture, see [Declare a control for a risk scope](/opencrq/use/defenses/controls/#declare-a-control-for-a-risk-scope).

:::steps
1. On the **Assess yourself** tile, select **Assess**. The panel opens on the controls grouped by domain, from **Endpoints and servers** to **AI**, with the first domain open. Each domain reads how many of its controls are assessed, such as **0 of 6 assessed**, and each control not yet assessed reads **Not assessed**.
2. On the row of a control, answer **How is the control implemented?**: **Not deployed**, **Basic**, **Intermediate** or **Master**. The icon beside the question, **What each strength rung demands**, gives the criteria of each level for that control. **PQC**, **Post-Quantum Cryptography**, under **Data**, names its own levels instead: **Absent**, **Hybrid offered**, **Hybrid offered, and exported backups protected** and **Hybrid enforced**.
3. Answer **How widely is it deployed?**: **None**, **Partial**, **Broad** or **Full**. The icon beside it, **What coverage measures**, reminds you that coverage says how much of the concerned perimeter the control is deployed on, not how well it works there.

   ::screenshot{id=opencrq-get-started-defenses-assess alt="The Assess yourself panel of Get started for Grand Meridian Hotels: Endpoints and servers open at 0 of 6 assessed, Endpoint Detection and Response with Intermediate chosen and the note Answer both questions to assess this control, the other controls Not assessed."}

4. Go on with the other controls and domains, then close the panel.
:::

The first assessment of a control needs both answers. After the first one, the row reads "Answer both questions to assess this control." and nothing is saved until you give the other. Once the control is assessed, each choice saves at once, on its own, except the level you already declared by hand, which saves nothing. No message confirms it: the counts of the domain, of the tile and of the step move on.

**Auto** beside a question marks an axis that Drata, the OpenAEV scans or a published framework assessment derives. Choosing a level, even the one the axis reads, declares that axis by hand instead, and no later sync changes it.

:::example[Assess Grand Meridian's endpoint controls]
Grand Meridian Hotels has not connected Drata yet. Claire Morel, its cyber risk manager, selects **Assess** and starts with **Endpoints and servers**:

- **EDR**, **Endpoint Detection and Response**: **Intermediate**, then **Broad**. The EDR runs on the workstations of the head office and of the hotels, not on every server. After her first choice, the row asks her to answer both questions; the second one saves it.
- **PATCH**, **Patch Management**: **Basic** and **Broad**.
- **MSEG**, **Microsegmentation**: **Not deployed** and **None**. The networks of the hotels are flat, and the control counts as assessed all the same.

The domain now reads **3 of 6 assessed**, the tile **3 capabilities assessed by hand** and **Active**, and the stepper shows **Defenses** started.
:::

## Bring your controls from Drata

Select **Configure** on the **Drata** tile. The **Drata** panel opens:

- When Drata is not set up for the tenant, the panel reads "A platform administrator enables Drata for this tenant: set the variables below in the platform's environment, then restart the platform." Below it, the variable to set, `CONNECTORS__DRATA__<tenant-id>__API_KEY=`, already holding the id of the tenant. **Copy** copies it, and **See the documentation** opens [Before you start](/opencrq/use/sources/drata/#before-you-start) of the Drata page, which also lists the optional variables.
- When it is set up and you have **Manage Security**, choose the account the connector runs as under **Service account**, and the **Schedule**, then select **Save**. **Create a new service account**, the default, creates the account with the integration, in the Connectors group: its **Service account name** is filled in with "Drata connector", which you can change. **Use an existing service account** runs the connector as an account the tenant already has. A tenant with no account to reuse is offered the new one only. Below the form, **Sync now** starts a run at once, once a service account is bound and no run is going; "Sync job enqueued successfully." confirms it. **Follow in Integrations** opens the connector in :menu[Integrations].
- When it is set up but you lack **Manage Security**, the panel reads "An administrator configures this connector." While it is not set up, everyone sees the variable, as above.

Each run sets the strength and the coverage of the controls that Drata controls are mapped to, on the axes left automatic. See [Where it shows, and what it changes](/opencrq/use/sources/drata/#where-it-shows-and-what-it-changes).

## Test your controls with OpenAEV

The OpenAEV tile of the Defenses step sets up the OpenAEV connector, the same one the **Assets** step shows. Select **Configure** on it. The **OpenAEV** panel opens:

- When OpenAEV is not set up for the tenant, the panel reads "A platform administrator enables OpenAEV for this tenant: set the variables below in the platform's environment, then restart the platform." Below it, the two variables to set, `CONNECTORS__OPENAEV__<tenant-id>__URL=` and `CONNECTORS__OPENAEV__<tenant-id>__TOKEN=`, already holding the id of the tenant. **Copy** copies them, and **See the documentation** opens [Before you start](/opencrq/use/sources/openaev/#before-you-start) of the OpenAEV page.
- When it is set up and you have **Manage Security**, choose the account the connector runs as under **Service account**, and the **Schedule**, then select **Save**. **Create a new service account** offers the name "OpenAEV connector"; a connector OpenCRQ already bound at start opens on its account, `OpenAEV (deployment)`. Below the form, **Sync now** starts a run at once, once a service account is bound and no run is going. **Follow in Integrations** opens the connector in :menu[Integrations].
- When it is set up but you lack **Manage Security**, the panel reads "An administrator configures this connector." While it is not set up, everyone sees the variables, as above.

Each run brings the results of the simulations OpenAEV finished, and the verdicts of its vulnerability scans when it serves its snapshot export. See [What the connector imports](/opencrq/use/sources/openaev/#what-the-connector-imports).

:::example[Let the phishing simulations test Grand Meridian's controls]
Grand Meridian's validation team simulates Velvet Harbor's phishing on the front-desk workstations in OpenAEV, and the platform engineer has set its URL and token for the tenant. In the **Defenses** step, Claire Morel, who holds **Manage Security**, selects **Configure** on the **OpenAEV** tile. **Service account** reads `OpenAEV (deployment)` and **Schedule** **Every hour**: she keeps both and selects **Sync now**.

The tile shows the progress of the run once it is known. Where the EDR did not prevent or detect a technique, the finding lands on the workstation it reached, and the scenarios that reach the front desks are priced on how the EDR held. Her own assessment of the EDR stays as she declared it.
:::

## Check that it works

- The count under **Defense sources** gives the controls the tenant assessed, and the **Assess yourself** tile those you assessed by hand.
- **See all controls** lists the controls you assessed with their strength, coverage and effectiveness.
- The stepper shows **Defenses** started, then a check once each of the 52 controls is assessed for the tenant or declared by the **Enterprise** scope.

## What's next

- Select **Next** to go on to the [Finances step](/opencrq/use/get-started/finances/).
- [Import the threats that target your company](/opencrq/use/get-started/threats/), the step before.
- [Set how strong your controls are and read how they held](/opencrq/use/defenses/controls/), to declare a scope's own posture and read what the tests of OpenAEV show.
- [Import compliance readiness from Drata](/opencrq/use/sources/drata/), to keep the controls in step with your compliance program.
- [Import OpenAEV results](/opencrq/use/sources/openaev/), to know what the OpenAEV connector brings and when it runs.
- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/), to see how the controls weigh in the price.
