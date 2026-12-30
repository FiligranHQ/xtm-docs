---
title: CTEM end to end on XTM One
description: Walk the whole continuous threat exposure management workflow in order, from the platform and its signals to the cases, the fleet, the proof and the value, with the journey that covers each stage.
doc_type: journey
journey: ctem-end-to-end
products:
  - xtm-one
  - opencti
  - openaev
  - opencrq
personas: [executive, soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this path, you have walked the whole continuous threat exposure management (CTEM) workflow of the XTM platform, in the order it runs, and you know which journey to open for each stage. XTM One is the platform for AI agents, shared context and automation; inside it, OpenCTI knows the threat, OpenAEV proves your defenses and OpenCRQ puts the risk in money, each one feeding the others. Together they run one loop: scope what matters to the business, discover every exposure, prioritize what an attacker would really use, validate it safely, and mobilize the fix. A signal sets the loop in motion, a case follows each exposure to a proven fix, a fleet of agents does the work, and people decide every step that matters.

::diagram{id=journey-ctem-end-to-end}

## Who takes part

- **The administrator** of XTM One connects the modules, fills the organization context, sets up the CTEM loop fleet and chooses what waits for a person.
- **The CTI team** keeps the threats current in OpenCTI and writes the priority intelligence requirements (PIRs) they are scored against.
- **The risk manager** keeps the primary assets, the risk scenarios and the treatment plans in OpenCRQ.
- **The SOC manager** follows the signals and the cases, and answers the decisions of the fleet.
- **The validation engineer** owns the OpenAEV scenarios that prove an exposure and its fix.
- **The executive** reads the posture, the price of the risk and what the agents' work is worth.

## What you need

- **XTM One** in XTM One mode, with the CTEM menu, and **OpenCTI**, **OpenAEV** and **OpenCRQ** registered with it. See [Connect the modules to each other](/deploy/configure/connect-modules/).
- The Enterprise Edition with AI switched on for the stages with its badge: the CTEM loop fleet, your own agents and the Value page. Without it, XTM One still records the signals, gates them and opens the cases, and your team works each case itself.
- Each journey below names what it needs in its own **What you need**.

## The stages, in order

The story of every journey is the same organization, Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe. Each stage says what it achieves, who acts, and the journey to open.

### 1. The platform and the loop

**What it achieves**: one view of how exposed the organization is. The command center weighs the five stages of the lifecycle into one exposure posture, shows the modules that feed it and the funnel from the known vulnerabilities to the open cases, and the CTEM loop fleet waits, not set up, at **Full human gates**. **Who acts**: the executive and the SOC manager read it. **Open**: [Read where the CTEM loop starts, in XTM One](/workflows/ctem-command-center/).

### 2. Signals and the three lenses

**What it achieves**: every change in exposure becomes a signal, not one more alert, with where it came from and what it touches. The **inside** lens is what your own tools see, the **outside** lens what an attacker sees, and the **world** lens every threat that might concern you; each trigger path knows which sources feed it. **Who acts**: the administrator chooses the sources; the SOC manager follows the signals. **Open**: [From signal to fix with the CTEM loop](/workflows/ctem-loop/), the loop from one signal to its fix.

### 3. Threats, from OpenCTI

**What it achieves**: the world lens. The connectors bring the intelligence in, a PIR scores each threat against your priorities with its reason, and the PIR playbooks and the live trigger XTM One provisions in OpenCTI hand each relevant change to the loop. **Who acts**: the CTI team. **Open**: [Feed the CTEM loop with the threats that matter, from OpenCTI](/workflows/ctem-threat-informed-defense/).

### 4. The outside lens, from OpenAEV

**What it achieves**: the attack surface as an attacker sees it. OpenAEV discovers the exposed assets with scheduled scenarios, its live triggers hand each change to XTM One, and the outside pass of XTM One raises a signal for any host or port nobody declared. **Who acts**: the validation engineer and the administrator. **Open**: [See your attack surface from the outside, with OpenAEV and XTM One](/workflows/ctem-outside-lens/).

### 5. Organization context and inventory

**What it achieves**: scoping. The organization profile says who you are, where you operate and your risk appetite; the syncs feed the inventory from the platforms that already know the estate, asset matching merges their records into one asset, and a plain question, which versions of a software run and where, has an answer. **Who acts**: the administrator. **Open**: [Give the CTEM loop the context of your organization, in XTM One](/workflows/ctem-organization-context/).

### 6. The risk in money, from OpenCRQ

**What it achieves**: each primary asset carries its criticality and each risk its price: the likelihood, the loss magnitude and the annual loss to expect. Dependency rules link every supporting asset to its primary asset without a person making each link, and XTM One reads OpenCRQ's evidence as signals. **Who acts**: the risk manager. **Open**: [Read the true risk of your exposure in money, with OpenCRQ and XTM One](/workflows/ctem-true-risk-in-money/). To run the same five stages as a quarterly budget cycle led from OpenCRQ, open [Run a CTEM cycle across the platform](/workflows/ctem-cycle/).

### 7. The exposure gate

**What it achieves**: prioritization by rules, never by a model. Every signal is reconciled with the inventory, the primary assets and their risk scenarios, then the exposure policy decides: the signal stays unmatched, waits on the watchlist with its reason, or opens a case with a priority and a deadline. **Who acts**: the administrator writes the policy; the gate applies it. **Open**: [Read how the CTEM loop gates each signal, in XTM One](/workflows/ctem-exposure-gate/).

### 8. Cases

**What it achieves**: one case per fix, ranked by priority, each with its deadline, the signals that opened it, where it lands and why it is urgent, and the vulnerability one click away in OpenCTI. **Who acts**: the SOC manager. **Open**: [Follow one exposure as a case, from its signal to its fix, in XTM One](/workflows/ctem-case/).

### 9. Fleet setup :ee[]

**What it achieves**: the cases get a team. The CTEM loop fleet is a team of specialist agents led by an orchestrator; the guided setup reads the organization context and the modules, binds the security stack you already run, keeps the gates, and switches the automations on in one confirmation. **Who acts**: the administrator. **Open**: [Set up the CTEM loop fleet and switch it on, in XTM One](/workflows/ctem-fleet-setup/).

### 10. First decisions :ee[]

**What it achieves**: the fleet works the board on its own, and every step that writes outside XTM One or closes a case waits for a person, as one decision with its evidence, its options and the recommended one. A vulnerability the inventory already proves goes to a ticket; a threat case asks for the one fact it cannot read; a name match closes as not relevant. **Who acts**: the SOC manager answers. **Open**: [Answer the first decisions of the CTEM loop fleet, in XTM One](/workflows/ctem-first-decisions/).

### 11. Threat validation and re-test :ee[]

**What it achieves**: proof. A threat is not proven by the inventory, so the fleet drafts the threat package in OpenCTI, OpenAEV builds and runs a safe scenario on the machines a person chooses, the result flows back to the case and to OpenCRQ as evidence on the control, a detection fix is approved with its rollback, and only a passing re-test closes the case. **Who acts**: the SOC manager decides; the SOC analyst reviews the package and the scenario. **Open**: [Prove a threat against your defenses with the CTEM fleet](/workflows/ctem-threat-validation/).

### 12. Autonomy :ee[]

**What it achieves**: gates are where trust starts, not where they have to stay. Lowering the fleet's human approval one notch, to **Medium**, lets the low-impact steps run alone, recorded as validated by policy, while launching a test, choosing or mobilizing a fix, changing production and accepting a risk still wait. **Who acts**: whoever manages the fleet lowers the level; only an administrator raises it. **Open**: [Let the low-impact steps of the CTEM loop fleet run alone, in XTM One](/workflows/ctem-autonomy-medium/).

### 13. Surface cases

**What it achieves**: beyond software flaws, the attack surface drifts and assets age. A host no earlier pass saw and an asset its source no longer sees become cases of their own, with an owner, a deadline and a fix that waits for a person. **Who acts**: the SOC manager. **Open**: [Turn attack-surface drift and stale assets into cases, in XTM One](/workflows/ctem-surface-cases/).

### 14. Your own program :ee[]

**What it achieves**: agents of your own watch the loop next to the built-in fleet. Each wakes on a CTEM signal, a case event or a schedule, and an agent asked for in one plain sentence is live with its trigger and its instructions. **Who acts**: the SOC manager or the administrator. **Open**: [Build your own CTEM program with an agent, in XTM One](/workflows/ctem-own-program/).

### 15. Measure the value :ee[]

**What it achieves**: each piece of work an agent finishes counts as a unit of work against the time a person would spend on it, each fleet's return is read run by run, and the Value page compares every agent and fleet. **Who acts**: the administrator tunes the defaults; the executive reads the result. **Open**: [Measure how efficient your CTEM agents and fleets are, in XTM One](/workflows/ctem-measure-value/).

## The five proofs

Walked end to end, the workflow gives five proofs, on one platform:

1. **OpenCTI knows the threat**: who is behind it, how it is exploited, and whether it concerns you (stages 3 and 8).
2. **OpenAEV proves it reaches you**: on your own machines, prevented or detected or neither, and again after the fix (stages 4 and 11).
3. **OpenCRQ prices it**: the loss to expect, and what a fix removes from it (stages 6 and 11).
4. **The fleet mobilizes the fix**: the ticket, the owners, the change with its rollback, and the case open until the proof (stages 9 to 13).
5. **People make every call that matters**: at the level of autonomy you choose, each one on record (stages 10 and 12).

## The steps

Each step opens the journey of a stage; the first one starts the path, and every journey of it then shows where you are.

::journey-steps

::try-enterprise[A fleet of agents works each case from its signal to its tested fix, asks you before each step you want to decide, and shows what its work is worth.]

## Where to go next

- **First stage**: [Read where the CTEM loop starts, in XTM One](/workflows/ctem-command-center/).
- [Run agents as a team with fleets](/xtm-one/build/fleets/), every action on a fleet, the CTEM loop fleet included.
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/), every action on a case.
