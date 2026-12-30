---
title: Read where the CTEM loop starts, in XTM One
description: Read the exposure posture and how it is computed, the modules and their builds, the five stages and the funnel on the command center, then the CTEM loop fleet before its setup.
doc_type: journey
journey: ctem-command-center
products:
  - xtm-one
  - opencti
  - openaev
personas: [executive, soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, you know where the CTEM loop of XTM One starts: how exposed the organization is, which modules feed that reading, which stage needs work, and how many known vulnerabilities narrow down to the cases open on them. You also know the state of the CTEM loop fleet before anyone sets it up: it ships off, and nothing it would do runs until an administrator switches it on. Two places hold this. The **CTEM Command Center**, the home page of XTM One, reads the exposure from the connected modules. The **Fleets** page holds the fleet that will act on it. The steps below are the pages to follow, in order; the [organization context journey](/workflows/ctem-organization-context/) gives the loop what it weighs, and the [CTEM loop journey](/workflows/ctem-loop/) takes the signal from there to the fix.

One platform runs one loop. XTM One holds the context and the agents, and three modules feed it, each one feeding the others: OpenCTI knows the threat, OpenAEV proves the defenses, and OpenCRQ puts the risk in money. The loop runs the five stages of continuous threat exposure management, scope, discover, prioritize, validate and mobilize, and a signal sets it in motion. Each signal is seen through one of three lenses: **Inside**, what your own tools see, such as a flaw in your code; **Outside**, what an attacker sees, such as your attack surface drifting; and **World**, the threats that might concern you.

::diagram{id=journey-ctem-command-center}

## Who takes part

- **The executive** reads the exposure posture, how it is computed and how it stands against its target (steps 1 and 2).
- **The SOC manager** reads the stages and the funnel, to see which stage needs work and where the cases come from (steps 1 and 3).
- **The administrator** reads the CTEM loop fleet before its setup, and is the one who sets it up later (step 4).

## Why it spans three modules

Each figure comes from where its data is:

- **OpenCTI** holds the known vulnerabilities and the threats: the funnel starts from them, and the **Prioritization** stage reads them.
- **OpenAEV** holds the validation: the **Validation** stage reads its simulations and expectations.
- **XTM One** scores the stages, averages them into the exposure posture, opens the cases and runs the fleet of the loop.

## What you need

- **XTM One**, in either edition, with an account that reads CTEM data: an administrator, or a member of a group with a CTEM right. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- For the CTEM loop fleet (step 4), the exposure briefing and the AI assessment of each stage: the Enterprise Edition. The posture, the stages and the funnel are computed without a model.
- **OpenCTI and OpenAEV** connected to XTM One. A stage whose module is not connected shows no figure, and a button to connect it.

## How it unfolds

The story: Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe, starts the CTEM loop of XTM One. Its CISO opens the command center to read where the organization stands before the loop runs.

### The posture says how exposed the organization is

Open :menu[Home]: the **CTEM Command Center** opens. The **Posture overview** at the top gives the **Exposure posture** out of 100, measured from the data of the connected modules, and the score in your **Organization** context beside it.

Click the posture to read **How the Exposure Posture is computed**. The posture is two weighted averages of the five stage scores, one per reading: **Measured**, from the data alone, and **In your context**, each stage weighed by how much of the organization context is filled in. A stage with no connected module never lowers it. Under 40 is critical, then at risk, fair, good, and strong from 90 ([step 1](/xtm-one/use/dashboard/#read-the-exposure-posture)). The last column of the lifecycle band, **Governance & Risk**, sets the posture against the target of the organization profile ([step 2](/xtm-one/use/governance/)).

Under the overview, one pill per module, OpenCTI, OpenAEV, OpenCRQ and the XTM Hub, gives its edition, its health and the build it runs. Click a pill to open the module.

### The lifecycle band says which stage needs work

**Exposure lifecycle** gives one column per stage of continuous threat exposure management, in order: **Scoping**, **Discovery**, **Prioritization**, **Validation** and **Remediation**. Each column carries two rings, the measured score and the score in your context, its band, its change over 30 days and the stage's key figure. Click a column to open the page of its stage ([step 1](/xtm-one/use/dashboard/#read-the-stages)).

### The funnel narrows the known vulnerabilities down to the cases

**Prioritization funnel** starts from the **Known vulnerabilities** OpenCTI holds and narrows them one layer at a time: **Relevant to you**, **Exploitable**, **Exposed**, **Business impact**, then **After policy**. It ends with the open cases, the vulnerabilities **In a case**, and the cases resolved in the last 30 days. Click a layer to open its list in OpenCTI, or the cases. A layer not configured yet is left out and counted under the widget: its link opens the tab of :menu[CTEM > Inventory] that sets it ([step 1](/xtm-one/use/dashboard/#follow-the-funnel-and-the-cases)). The cases are where the loop works one fix at a time ([step 3](/xtm-one/use/ctem-cases/)).

### The CTEM loop fleet waits for its setup :ee[]

Without the Enterprise Edition, the fleet does not run, and your team works each case itself. With it, open :menu[Orchestration > Fleets]. The **CTEM loop** fleet is built in: Filigran ships it with the platform. Before anyone sets it up, its card reads:

| On the card | What it means |
| --- | --- |
| **Not set up** | None of the fleet's automations is on: the built-in fleets start there |
| **Full human gates** | Every action of the loop that writes outside XTM One waits for a person's approval; drafts and reads need none |
| **Last run**: **Never run** | No member of the fleet has run yet |
| **Set up CTEM loop** | The action that starts the guided setup, for an administrator |

To follow the journey, read the card; never click **Set up CTEM loop** from this walkthrough. Opening the setup switches nothing on: only its last confirmation does. The guided setup is read in [Set up the CTEM loop](/xtm-one/build/fleets/#set-up-the-ctem-loop) ([step 4](/xtm-one/build/fleets/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 1 of 15: previous, [the hub](/workflows/ctem-end-to-end/); next, [signals and the three lenses](/workflows/ctem-loop/).
- [Give the CTEM loop the context of your organization, in XTM One](/workflows/ctem-organization-context/), what the loop weighs each signal against.
- [Feed the CTEM loop with the threats that matter, from OpenCTI](/workflows/ctem-threat-informed-defense/), the world lens of the loop.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what XTM One does with a signal once the fleet is set up.
