---
title: Answer the first decisions of the CTEM loop fleet, in XTM One
description: Watch the CTEM loop fleet work its first cases at full human gates, answer its decisions, and see one case move to a ticket and two close as not relevant.
doc_type: journey
journey: ctem-first-decisions
products:
  - xtm-one
  - opencti
personas: [soc-manager, soc-analyst]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, the CTEM loop fleet has worked its first cases and every step that left XTM One waited for a person. At **Full human gates**, the fleet prepares each step of a case on its own: it reads the threat, scores its relevance, checks the versions the estate runs and drafts the next action. Each action that would write outside XTM One, or close a case, comes to you as one decision with its options and the option the fleet recommends. You answer, and the fleet goes on from your answer.

::diagram{id=journey-ctem-first-decisions}

## Who takes part

- **The SOC manager** answers the decisions the fleet raises on the cases (steps 2, 4 and 5).
- **The SOC analyst** reads the board and the cases the fleet works, and answers the evidence the fleet asks for (steps 1, 3 and 4).

## Why it spans two modules

- **OpenCTI** gives the fleet the vulnerabilities and the threats it scores, with their source.
- **XTM One** runs the fleet, its gates, the decisions and the cases, and opens the ticket through the ticketing integration of the fleet.

## What you need

- The CTEM loop fleet set up and switched on, at **Full human gates**: see [Set up the CTEM loop fleet and switch it on, in XTM One](/workflows/ctem-fleet-setup/).
- An account the fleet's decisions wait for: by default, the people who can decide on CTEM cases. See [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person).

## How it unfolds

The story: Grand Meridian Hotels has just switched its CTEM loop fleet on. The fleet takes the open cases P1 first, then the soonest SLA, and its first decisions reach the SOC.

### The fleet works the board

Open :menu[CTEM > Cases] ([step 1](/xtm-one/use/ctem-cases/#follow-the-ctem-loop)). The cases now move through the statuses of the loop without anyone pushing them: some read **Analyzing** while the fleet triages them, and most read **Waiting for decision**, where the **Waits on** column names who the next step waits for. In this run, about an hour after the switch, the board read 10 cases **New**, 7 **Analyzing**, 89 **Waiting for decision**, 1 **Remediating** and 2 closed.

### The P1 case: a ticket, once you say so

The case at the top patches CVE-2026-125350 in Microsoft Edge and Google Chrome on employee workstations: in KEV, P1. The fleet skipped its validation: Microsoft Intune already proved which workstations run an affected version, so no OpenAEV scenario had anything left to prove. The next step, mobilize, opens a ticket outside XTM One, so it waits ([step 2](/xtm-one/use/work-history/#read-a-work-item)).

The decision arrives whole: what is known and where it comes from, the options with what each one starts, and the recommended option, **Open the ticket**. Once the SOC manager answers it, the fleet opens the ticket in Jira with the fix, the due date and a link back to the case, records the ticket on the case, and moves the case to **Remediating** ([step 3](/xtm-one/use/ctem-cases/#read-a-case)). From here the ticket carries the fix, and a re-test closes the case.

### A threat case: the fleet asks for evidence first

A P2 case responds to ShadowSyndicate, a threat actor OpenCTI tracks. The fleet scored the actor's relevance to Grand Meridian at 17 out of 100, under the threshold of 50, and no priority intelligence requirement (PIR) of the organization names it. Before it proposes anything, it needs one fact it cannot read alone: whether the code the organization runs still pins a version of `aiohttp` below 3.9.2, the version the actor's exploit needs. It asks for that evidence as a work item, with the options to answer ([step 4](/xtm-one/use/work-history/#read-a-work-item)).

The answer, every repository already fixed, becomes evidence on the case, with the name of the person who gave it, and removes the last reason to keep the case. The fleet then raises the scoping gate, close as not relevant, which waits at **Full human gates**. The SOC manager answers **Close**, and the case closes as not relevant, with the relevance score, the evidence and the answer on its record ([step 5](/xtm-one/use/ctem-cases/#follow-the-ctem-loop)).

### A name match closes the same way

Another case came from CVE-2020-10148, a vulnerability whose product only shares its name with software in the inventory. The fleet scored its relevance at 4 out of 50 and raised the same scoping gate. The answer, close as not relevant, closed it. A gate the fleet raises always gives its reason and its recommended option; at **Full human gates**, it never closes a case alone.

### What waits, and what runs alone

Every step the fleet took alone stayed inside XTM One: reading the threat, scoring its relevance, checking the versions, drafting the decision. Every step that wrote outside XTM One, the ticket, or that closed a case waited for a person. To see these gates, and to let the low-impact ones run alone later, open the fleet's **Approval** tab ([step 6](/xtm-one/build/fleets/#choose-what-waits-for-a-person)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[The fleet scopes each case and drafts the next step, and you approve or refuse, instead of starting from a blank case.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 10 of 15: previous, [fleet setup](/workflows/ctem-fleet-setup/); next, [threat validation and re-test](/workflows/ctem-threat-validation/).
- [Prove a threat against your defenses with the CTEM fleet](/workflows/ctem-threat-validation/), a threat case kept open, tested on one machine and closed on its re-test.
- [Let the low-impact steps of the CTEM loop fleet run alone, in XTM One](/workflows/ctem-autonomy-medium/), the next notch of human approval.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), every gate of the loop and what each one does.
- [Follow one exposure as a case, from its signal to its fix, in XTM One](/workflows/ctem-case/), the P1 case before the fleet worked it.
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/), every action on a case.
