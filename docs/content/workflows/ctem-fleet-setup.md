---
title: Set up the CTEM loop fleet and switch it on, in XTM One
description: Read the CTEM loop fleet before its setup, set it up step by step, switch its automations on, and see the fleet take the cases over.
doc_type: journey
journey: ctem-fleet-setup
products:
  - xtm-one
  - opencti
  - openaev
  - opencrq
personas: [admin, soc-manager]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, the CTEM loop fleet of XTM One is on and works the cases. The fleet ships off: until an administrator sets it up, nothing it would do runs, and a case says that no active fleet owns it. The guided setup reads the context of the organization and the connected modules, chooses the tools the loop's agents act through, sets which actions wait for a person, and switches every automation on in one confirmation. From that switch on, the cases read **Owned by CTEM loop**.

::diagram{id=journey-ctem-fleet-setup}

## Who takes part

- **The administrator** sets the fleet up and switches it on (steps 1 to 5).
- **The SOC manager** reads, on a case, that the fleet now works it (step 6).

## Why it spans four modules

The fleet works where the data is:

- **OpenCTI** gives the loop its threat and vulnerability signals.
- **OpenAEV** validates the exposures and re-tests the fixes.
- **OpenCRQ** gives the risk figures in money the gate and the decisions read.
- **XTM One** runs the fleet, its gates and the cases.

The loop runs with any of the three modules connected, and says what it cannot do without the others.

## What you need

- **XTM One** in the Enterprise Edition, AI switched on, and an XTM One administrator: only an administrator sets up a built-in fleet. See [Switch its automations on](/xtm-one/build/fleets/#switch-its-automations-on).
- **OpenCTI**, **OpenAEV** and **OpenCRQ** connected to XTM One: see [Connect an integration](/xtm-one/build/integrations/).
- The context of your organization filled in: see [Give the CTEM loop the context of your organization, in XTM One](/workflows/ctem-organization-context/).

## How it unfolds

The story: Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe, runs the CTEM loop of XTM One. The gate has opened cases, and none of them has an owner yet. Its administrator sets the CTEM loop fleet up, so the loop works them.

### The fleet waits for its setup

Open :menu[Orchestration > Fleets] and click the **CTEM loop** fleet ([step 1](/xtm-one/build/fleets/#read-a-fleet-s-page)). Before the setup, its **About** tab says what the fleet does, that it is not set up yet, and about how many runs a month it takes. The fleet ships at **Full human gates**. The **Graph**, **Data flow** and **Approval** tabs show its members, what starts each of them and which of their actions would wait for a person. The fleet is a team of specialist agents led by an orchestrator, each with its own role, tools and limits; every link of the graph says who hands work to whom.

### The setup reads the organization and the modules

Click **Set up**. The guided setup opens, one step at a time; each step is saved on its own, and **Back**, **Skip** and **Continue** move between them ([step 2](/xtm-one/build/fleets/#set-up-the-ctem-loop)):

| Step | What it shows |
| --- | --- |
| **Organization context** | The primary assets and the software entries the loop ranks every signal against |
| **Modules** | OpenCTI, OpenAEV and OpenCRQ, each **Connected**, and what the loop cannot do without a module |
| **Security stack** | The tools the loop's agents act through, one capability per row |
| **Gates and autonomy** | Which actions of the loop wait for a person |
| **What the fleet will do** | The automations the fleet switches on, and the runs a month to expect |
| **Turn on the CTEM loop** | The one switch that turns them on |

Opening the setup switches nothing on: only its last confirmation does.

### Choose the tools of each capability

On **Security stack**, the fleet chooses one integration per capability, for every member at once ([step 3](/xtm-one/build/fleets/#choose-the-integrations-of-each-capability)). At Grand Meridian Hotels:

| Capability | Fleet choice |
| --- | --- |
| Ticketing | Jira |
| EDR/XDR, SIEM, Vulnerability scanner | Microsoft Defender XDR |
| Vulnerability intelligence | OpenCTI |
| External attack surface | Shodan |
| Source code | GitHub |
| Search engine | Brave |
| Notification, Asset inventory | Built in |
| Application security | None connected |

A capability left empty only limits what the agents can do; nothing breaks.

An integration offered on several capabilities, such as Microsoft Defender XDR for EDR / XDR, SIEM and Vulnerability scanner, stays chosen on each capability you pick it for. Removing it from one capability also removes it from the other capabilities of the same agents, so the setup asks first (**Remove** or **Keep it**). The **Capabilities** card on the fleet's **Members** tab shows, for each capability, the integration it uses.

### Choose what waits for a person

On **Gates and autonomy**, the step offers three choices: **Full autonomous**, **Recommended gates** and **Add gates**. With **Recommended gates**, the destructive gates wait: launching a validation in OpenAEV and mobilizing a fix; every other gate runs and the case records it. At Grand Meridian, the administrator keeps **Full human gates** ([step 4](/xtm-one/build/fleets/#choose-what-waits-for-a-person)): every action of the loop that writes outside XTM One waits for a person's approval, and drafts and reads need none. A gate that waits is one decision between two steps of a case, never a pause inside a run, and you change it later on the fleet's **Approval** tab.

### Switch the fleet on

**What the fleet will do** lists the 33 automations the fleet switches on. On **Turn on the CTEM loop**, click **Review and enable** ([step 5](/xtm-one/build/fleets/#switch-its-automations-on)). The review says as whom the loop acts in OpenCTI, OpenAEV and OpenCRQ, a named person per module, and gives the estimate of runs a month, before anything runs. Click **Enable 33 automations**, then **Finish setup**.

The fleet's header now reads **On**, its prerequisites are all met, and its automations read 33 of 33 on.

### The fleet owns the cases

Open :menu[CTEM > Cases] and open the case at the top ([step 6](/xtm-one/use/ctem-cases/#read-a-case)). Its header, which read "No active fleet owns this case" before the switch, now reads **Owned by CTEM loop**, and its history shows each step as **Worked by Loop Orchestrator**, the orchestrator of the fleet. From here, the loop takes the case to its fix with your gates: see [From signal to fix with the CTEM loop](/workflows/ctem-loop/).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[Agents work the cases XTM One opens, with the approvals you choose. In the Community Edition, your team works each case itself.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 9 of 15: previous, [cases](/workflows/ctem-case/); next, [first decisions](/workflows/ctem-first-decisions/).
- [Follow one exposure as a case, from its signal to its fix, in XTM One](/workflows/ctem-case/), the case the fleet now works.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what the loop does with a case.
- [Run agents as a team with fleets](/xtm-one/build/fleets/), every action on a fleet.
