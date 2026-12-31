---
title: Test your defenses with a first simulation
description: Install OpenAEV agents, run one attack technique, then a scheduled scenario, and read what your defenses prevented and detected, with the Community Edition.
doc_type: journey
journey: community-first-simulation
products: [openaev]
personas: [validation-engineer, soc-manager]
owner: docs-openaev
last_reviewed: 2026-12-30
sidebar_position: 81
---

At the end of this journey, you know whether your defenses stop an attack, because you ran it. OpenAEV agents run the actions of an attacker on endpoints you choose, your security tools' alerts say which ones were prevented and which were detected, and the same scenario runs again every week. A security validation engineer drives it, with the Community Edition of OpenAEV: no step needs a license. The steps below are the pages to follow, in order.

::diagram{id=journey-community-first-simulation}

## Who takes part

- **Security validation engineers** install the agents, run the collector, and build and launch the tests (steps 1 to 5).
- **SOC managers** read the results of each run and follow the trend (steps 6 and 7).
- The owner of the endpoints agrees to the tests before the first one runs.

## Why it starts with one technique

A scenario that fails can fail for many reasons: an agent that does not answer, a collector that reads nothing, or a defense that did not work. One atomic test on one endpoint settles the first two in minutes. When it scores, the chain works from the endpoint to the alert, and what a scenario then reports is about your defenses. What prevention and detection mean is in [How you validate your defenses in OpenAEV](/openaev/concepts/validation/).

## What you need

- **OpenAEV**, with the Community Edition. See [Deploy the XTM platform](/workflows/deploy-the-suite/).
- A few endpoints on Windows, Linux or macOS that stand for the others, and the rights to install a program on them. With the Community Edition, actions run through the OpenAEV agent: running them through CrowdStrike Falcon, Microsoft Defender or another commercial EDR needs a license.
- The API key of your EDR or your SIEM, and a host that runs Docker for its collector: see [Run an integration without XTM Composer](/deploy/integrations/manual/).
- The capabilities, by their label in OpenAEV's role editor: **Install agent**, **Manage assets**, **Manage assessment** and **Launch assessment**, and **Manage dashboards** for the last step.

## How it unfolds

The story: Velvet Harbor reached a front desk of Grand Meridian Hotels with a PowerShell loader. The validation engineer checks whether Meridian EDR would stop it today.

### Prepare the ground

The engineer installs the agent on a few front-desk workstations, which register themselves as assets ([step 1](/openaev/use/agents/)), and gathers them in an asset group ([step 2](/openaev/use/targets/assets/)). The collector of the EDR starts as a Docker service and reads its alerts ([step 3](/openaev/use/collectors/)).

### Check one technique

An atomic test runs one PowerShell action on one workstation. Its page says whether Meridian EDR prevented it and whether it detected it ([step 4](/openaev/use/atomic-testing/)).

### Replay the attack

A time-based scenario strings the techniques of Velvet Harbor together, on the asset group, and is scheduled every week ([step 5](/openaev/use/scenarios/build/)). Each launch is a simulation: its page scores prevention and detection, and lists the actions nothing caught ([step 6](/openaev/use/simulations/)).

### See whether you improve

A dashboard puts the weekly scores side by side: the SOC manager sees the effect of a new rule, or the day a defense stops working ([step 7](/openaev/use/dashboards/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## With the agents

The same work with the Enterprise Edition: attacks run through your EDR, without the OpenAEV agent, and an XTM One agent writes the detection rule for what was missed. See [Keep your detections tested every week](/workflows/validate-detections/).

::try-enterprise[Run attacks through the EDR you already have, and have an agent write the detection rule for what it missed.]

## Where to go next

- [Track the threats that target your organization](/workflows/community-track-threats/), to choose the next attack to replay.
- [Put a price on your exposure](/workflows/community-price-exposure/), to say what an attack that gets through could cost.
