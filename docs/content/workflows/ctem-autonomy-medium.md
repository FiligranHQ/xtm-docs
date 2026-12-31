---
title: Let the low-impact steps of the CTEM loop fleet run alone, in XTM One
description: Lower the human approval of the CTEM loop fleet one notch, to Medium, and see the next low-relevance case close at scoping on its own, recorded as validated by policy.
doc_type: journey
journey: ctem-autonomy-medium
products:
  - xtm-one
  - opencti
personas: [soc-manager, soc-analyst]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, the CTEM loop fleet closes a case that is not relevant without asking anyone, and the case records that the policy allowed it. You lower the fleet's human approval one notch, from **Full human gates** to **Medium**. Two low-impact steps then run alone: closing a case at scoping as not relevant, and reviewing a threat package. Every step that writes outside XTM One, launches a scenario or accepts a risk still waits for a person.

::diagram{id=journey-ctem-autonomy-medium}

## Who takes part

- **The SOC manager** manages the fleet and lowers its level of human approval (step 1).
- **The SOC analyst** reads the next case the fleet closes, its history and the board (steps 2, 3 and 4).

## Why it spans two modules

- **OpenCTI** gives the fleet the threats it scores, with their source.
- **XTM One** runs the fleet, its level of human approval, its gates and the cases, and records who or what validated each step.

## What you need

- The CTEM loop fleet switched on, at **Full human gates**, its first decisions answered: see [Answer the first decisions of the CTEM loop fleet, in XTM One](/workflows/ctem-first-decisions/).
- To manage the fleet: whoever manages it can lower its level, only an administrator raises it. See [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person).

## How it unfolds

The story: Grand Meridian Hotels has run its CTEM loop fleet at **Full human gates** and has answered its first decisions. Several of them closed cases the fleet had already scored as not relevant. The SOC manager decides that this step no longer needs a person.

### Lower the approval one notch

Open the CTEM loop fleet, then its **Approval** tab ([step 1](/xtm-one/build/fleets/#choose-what-waits-for-a-person)). In **Human approval**, choose **Medium** instead of **Full human gates**. The confirmation names what changes before anything does: "Reduce human approval to Medium? 2 actions will run without approval", closing a case at scoping as not relevant and reviewing a threat package. Confirm, and the new level applies to the next step the fleet takes.

### The next case closes alone

A few minutes later the fleet takes its next case, a threat case on HexStrike, from the threats OpenCTI gives it. It scores the relevance of the threat to Grand Meridian at 42 out of 100, under the threshold of 50, and concludes the organization is not affected. At **Full human gates**, the scoping gate, close as not relevant, would have waited for a person. At **Medium**, it passes on its own: the case goes from **Analyzing** to **Resolved** in about two and a half minutes, and no decision reaches anyone ([step 2](/xtm-one/use/ctem-cases/#follow-the-ctem-loop)).

### The case says the policy decided

Open the case and read its history ([step 3](/xtm-one/use/ctem-cases/#read-a-case)). The gate reads **Validated by policy**, with "No person was needed: the policy allowed the step". The relevance score and the verdict stay on the record, as they would after a person's answer, so anyone can review the closure and reopen the case if it was wrong.

### What still waits

Open :menu[CTEM > Cases] in the **Kanban view** ([step 4](/xtm-one/use/ctem-cases/#group-save-and-switch-views)). The **Waiting for decision** column held 96 cases before the change and still holds 96 after it: the decisions already raised stay until a person answers them, and the level does not answer them for you. What changed is what comes next: since the switch, the fleet has asked no new scoping decision and no new analyst review. The low-impact steps run alone and are logged as policy: closing a case at scoping as not relevant and reviewing a threat package. Launching a test in OpenAEV, choosing the remediation option, mobilizing a fix, changing production, accepting a risk and closing a case without a passing re-test still wait for a person.

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[The fleet closes the cases that are not relevant on its own, and keeps asking you before anything it writes outside XTM One.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 12 of 15: previous, [threat validation and re-test](/workflows/ctem-threat-validation/); next, [surface cases](/workflows/ctem-surface-cases/).
- [Build your own CTEM program with an agent, in XTM One](/workflows/ctem-own-program/), a program of your own next to the fleet.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), which gates run alone at each level.
- [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person), every level of human approval.
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/), every action on a case.
