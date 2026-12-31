---
title: Prove a threat against your defenses with the CTEM fleet
description: Keep a threat case open, have the fleet build and run its OpenAEV scenario on one machine, read the result in OpenCRQ, approve a detection fix and close on the re-test.
doc_type: journey
journey: ctem-threat-validation
products:
  - xtm-one
  - opencti
  - openaev
  - opencrq
personas: [soc-manager, soc-analyst]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, a threat the CTEM loop fleet would have closed has been tested against your defenses, on one machine, and the case closes only on proof. A vulnerability matched on the versions your assets run is already exposure: the inventory proves it, and no simulation is needed. A threat is different: nothing in the inventory says whether your defenses would see it, so the fleet has to prove it. It drafts the threat in OpenCTI, turns it into an OpenAEV scenario, runs it where you say, and brings the result back to the case and to OpenCRQ. Every step that runs something or changes production waits for a person.

::diagram{id=journey-ctem-threat-validation}

## Who takes part

- **The SOC manager** keeps the case open, answers the decisions of the fleet and approves the fix (steps 1, 3, 4, 7 and 8).
- **The SOC analyst** reviews the threat package in OpenCTI and the scenario in OpenAEV (steps 2 and 5), and reads the result (step 6).

## Why it spans four modules

- **OpenCTI** holds the threat and the threat package the fleet drafts: the techniques the threat uses.
- **OpenAEV** turns the package into a scenario, runs it on the machines you choose and scores prevention and detection.
- **OpenCRQ** reads the OpenAEV results as evidence on your controls, and prices a plan that would raise one.
- **XTM One** runs the fleet, its gates and the case that records each step.

## What you need

- The CTEM loop fleet set up and switched on, at **Full human gates**: see [Set up the CTEM loop fleet and switch it on, in XTM One](/workflows/ctem-fleet-setup/).
- OpenCTI, OpenAEV and OpenCRQ connected to XTM One, and an OpenAEV agent on at least one machine the scenario can run on.
- An EDR connected as an integration of the fleet, for the fix: see [Choose the integrations of each capability](/xtm-one/build/fleets/#choose-the-integrations-of-each-capability).

## How it unfolds

The story: Grand Meridian Hotels runs its CTEM loop fleet at **Full human gates**. On Tuesday 14 April 2026, OpenCTI publishes a new report on Chisel, a public tunnelling tool attackers use to move quietly inside a network. A playbook of OpenCTI sends the threat to XTM One as a signal.

### A threat case the fleet would close

The signal touches primary assets Grand Meridian rates **High** criticality, the employee workstations among them, so the scope gate lets it through and opens a case. The fleet scopes it: Chisel exploits no vulnerability, no asset of the inventory names it, and nothing ties it to Grand Meridian yet. It recommends closing the case at scoping as not relevant.

A recommendation is not proof. Hélène Marchetti, the CISO, answers the scoping decision without closing the case and asks the fleet to test the threat instead ([step 1](/xtm-one/use/ctem-cases/#validate-a-threat-case)).

### The fleet drafts the threat package and the scenario

The fleet drafts the threat package in OpenCTI, inside a draft: a grouping that ties Chisel to the techniques it uses, from the transfer of the tool to an internal proxy, an encrypted channel and protocol tunnelling. Nothing is published while the draft waits for review: an analyst approves it, which publishes it and sends its coverage to OpenAEV, or refuses it, which deletes the draft ([step 2](/opencti/use/ingest/drafts/)).

From that coverage, OpenAEV builds a scenario with one step per technique ([step 3](/openaev/use/scenarios/from-opencti/)). When the arsenal holds no payload for a technique, its step is a placeholder, and the case reads that the scenario is not playable, with how many techniques have no payload. The fleet does not launch a scenario of placeholders: it stops and asks, with three options, test by hand, drop the test, or build the steps, and it links the package and the scenario for review.

### The fleet builds the steps, then stops again

Hélène answers **build the steps**. The fleet writes a payload for each technique, safe by design: no command and control, no real malware, nothing left behind, and a cleanup that reverts what each command did. The tunnelling step, for example, opens a local listener and sends a single request through it: the technique, without a real tunnel. Once the steps are built, the fleet stops a second time and links the scenario for review ([step 4](/openaev/use/scenarios/build/)).

### Where to run waits for a person

Launching a scenario runs commands on real machines and cannot be undone, so the validation gate always waits at **Full human gates**. Its decision names the scenario and offers where to run it: every machine of a platform, a recurring run, or one sample machine first.

Hélène answers: one laptop, the scenario exactly as built. The launch starts on that machine alone, while the rest of the company keeps working ([step 5](/xtm-one/use/ctem-inventory/#choose-where-a-broad-case-is-validated)).

### The attack ran unseen

OpenAEV plays the four steps on that laptop. The actions ran and nothing stopped them: prevention did not react. The EDR raised no alert either: detection did not react. The fleet records the result on the case as a failed validation, with the simulation it ran and where it ran, and the case reads "Validated on 1 asset (sample)" ([step 6](/openaev/use/simulations/)). Bad news, written as it is.

### OpenCRQ reads the result as evidence

In OpenCRQ, Grand Meridian France had declared its Endpoint Detection and Response by hand at **Basic** strength. The OpenAEV results now come in as evidence: on the control's **Validation** tab, each tested technique reads **Not prevented** and **Not detected**, and the **Detection** tab lists the techniques **Lowered by the tests**. The tests never raise a declaration; here they lower it ([step 7](/opencrq/use/defenses/controls/#read-how-a-control-held)).

The fleet proposes a treatment plan that raises the Endpoint Detection and Response one level, from **Basic** to **Intermediate**. OpenCRQ prices it against the scope's scenarios: on Ransomware on the Booking Platform, the annual loss falls from $254K to $246K a year. The plan is recorded on the case once a person chooses it, through the remediation decision.

### The fix: detection rules, with their rollback

On that evidence, the fleet proposes the fix: two detection rules in the EDR, on the tested laptop only, with no blocking. Applying a change on production through an integration is its own gate, so it waits ([step 8](/xtm-one/build/fleets/#choose-what-waits-for-a-person)). Julien Bernard of the SOC approves it. The fleet deploys the rules through the EDR integration and records them on the case as an applied change: the integration, what was pushed, the identifiers the EDR returned and the rollback. A change without its rollback is refused, and the applied change only moves the case to remediation: the re-test closes it. See [how the detection reaches production](/workflows/ctem-loop/#the-detection-reaches-production-with-its-rollback).

### The re-test proves the detection, not the prevention

The fleet asks to run the same scenario again, on the same laptop. The launch waits again, and Hélène says go. This time the EDR raises an alert on all four techniques, the tunnelling step included. Prevention is still at zero: the fix was detection only, and the case says so.

The fleet records the passing re-test, and the loop resolves the case. Its **History** keeps both runs, the failed validation and the passing re-test, and the applied change between them. A pass that the fleet records as proving only a mitigation moves the case to **Mitigated, watching** instead, with the re-test still on. In OpenCRQ, the re-test counts as evidence too: the Endpoint Detection and Response now reads **Detected** on the four techniques, on that laptop ([step 9](/xtm-one/use/ctem-cases/#follow-the-ctem-loop)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[The fleet builds and runs the test of a threat on one machine, and the case closes only on the proof.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 11 of 15: previous, [first decisions](/workflows/ctem-first-decisions/); next, [autonomy](/workflows/ctem-autonomy-medium/).
- [Answer the first decisions of the CTEM loop fleet, in XTM One](/workflows/ctem-first-decisions/), the decisions a case raises before any test.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), every gate of the loop and what each one does.
- [Check your defenses against the threats you track](/workflows/threat-informed-validation/), the same validation run from OpenCTI and OpenAEV alone.
- [Read the true risk of your exposure in money, with OpenCRQ and XTM One](/workflows/ctem-true-risk-in-money/), how OpenCRQ prices the plan.
