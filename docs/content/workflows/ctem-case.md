---
title: Follow one exposure as a case, from its signal to its fix, in XTM One
description: Open the cases board, read one case from the signal that opened it to the fix that closes it, choose who works it, and see what the work is worth.
doc_type: journey
journey: ctem-case
products:
  - xtm-one
  - opencti
  - openaev
personas: [soc-manager, soc-analyst, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, you know what a case is, who works it and what the work is worth. A case of the CTEM loop of XTM One is one exposure followed from its signals to the proof that the fix worked. XTM One groups the open issues by the fix that closes them, so one case is one remediation, with a priority, a due date and an owner. The case calls no model: the chat and the agents read it, and a person or an automation works it.

::diagram{id=journey-ctem-case}

## Who takes part

- **The SOC manager** reads the board, opens the case that matters most and chooses who works it (steps 1, 2 and 4).
- **The SOC analyst** checks the vulnerability in OpenCTI and asks the chat about the case (steps 3 and 5).
- **The administrator** owns the units of work that give each kind of work its value (step 6).

## Why it spans three modules

Each part lives where its data is:

- **OpenCTI** holds the vulnerability: its scores, whether it is in the Known Exploited Vulnerabilities (KEV) catalog of CISA, and the software it affects.
- **OpenAEV** holds the findings it proved on a device, which can reach the loop as their own signals.
- **XTM One** holds the case: the signals that opened it, the assets and primary assets it reaches, its priority, its service-level agreement (SLA) and who works it.

## What you need

- **XTM One**, in either edition, with an account that reads CTEM data: an administrator, or a member of a group with a CTEM right. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- For the chat (step 5) and the fleet that can work the case: the Enterprise Edition, with AI switched on. The board, the case and **Work it yourself** need neither.
- **OpenCTI** connected to XTM One, and **OpenAEV** for the findings: see [Connect an integration](/xtm-one/build/integrations/).
- The inventory of what your organization runs: see [Give the CTEM loop the context of your organization, in XTM One](/workflows/ctem-organization-context/).

## How it unfolds

The story: Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe, runs the CTEM loop of XTM One. The gate has opened cases. Its SOC manager wants to take the most urgent one in hand and decide who works it.

### The board holds one case per fix

Open :menu[CTEM > Cases] ([step 1](/xtm-one/use/ctem-cases/#open-the-cases)). Right after the gate opened them, every case waits in the first lane, **New**, each with its priority and its due date. **List view** sorts the rows by priority, so the most urgent case comes first.

### A case is one exposure, from its signal to its fix

The case at the top is "Patch CVE-2026-125350 in Microsoft Edge and Google Chrome (Chromium, KEV) on employee workstations". Open it ([step 2](/xtm-one/use/ctem-cases/#read-a-case)):

| What the page shows | In this case |
| --- | --- |
| The fix, as the title | Patch the browsers that run on employee workstations |
| Priority and SLA | P1, due within 24 hours |
| **Assets** | 25 workstations run an affected version |
| **KEV** and **Max CVSS** | In KEV, CVSS 8.8 |
| Primary assets | One, inferred: Employee workstations |
| **Opened by** | A **New vulnerability on a running version** signal |

The header also says who runs the case: here, "No active fleet owns this case". **Why this case needs attention now** gives the dates, and the **Issues** table lists each issue with its source, its scores and its fixed version.

### The vulnerability, read in OpenCTI

From the **Issues** table, the link next to the CVE opens it in OpenCTI ([step 3](/opencti/use/explore/arsenal/#assess-a-vulnerability)). OpenCTI shows the same facts at their source: the vulnerability is in CISA KEV, its CVSS score is 8.8, and it affects Microsoft Edge, Google Chrome and Chromium. The case did not guess them: it reads them from OpenCTI with your own access.

### Choose who works the case

When automations exist for the case but none is on, the page says "The automations that can work this case are switched off", names each one with its agent and fleet, and offers **Switch on**. It then gives three ways forward, none of them the default ([step 4](/xtm-one/use/ctem-cases/#read-a-case)):

- **Use the built-in CTEM loop** :ee[]: the CTEM loop fleet works every case end to end, with your gates, once it is set up. An administrator gets **Set up the CTEM loop**; anyone else gets **Open the CTEM loop fleet**.
- **Use your own fleet or agent** :ee[]: **Add a case automation** picks the agent that starts on the case events.
- **Work it yourself**: **Start** makes you the owner and moves the case to **Remediating**. You then resolve it with evidence, or accept the risk.

### Ask the chat about the case :ee[]

Without the Enterprise Edition, the analyst reads these facts on the page of the case. With it, the analyst asks the [chat](/xtm-one/use/chat/) to explain the case ([step 5](/xtm-one/use/chat/)). The answer comes from the live data of the case, read with her own access: its priority and SLA, the assets that run an affected version, and the fixed versions of the browsers.

### The work has a value

Open :menu[Administration > Settings > Organization > Units of work] ([step 6](/xtm-one/administer/settings/#organization)). The unit "CVE assessed against the estate (KEV, EPSS, asset match)", with the origin **Default**, gives this kind of work 20 manual minutes as its likely estimate and 3 review minutes. Its label says where the figures come from: "low: published estimate; likely and high: assumption". An agent that declares this unit counts each case it assesses in the value of its work: see [How XTM One computes the value of agents' work](/xtm-one/concepts/value-methodology/).

### When one CVE opens two cases

The same CVE can open two cases today. A finding OpenAEV proved on one device opens a case to close that exposure, and the vulnerability signal from OpenCTI opens a case to patch the software. The two cases share the CVE but not the fix the loop computed for each. Asked about them, the chat names them as candidates to merge. To keep one, select both in the list, click **Merge** and choose the **Case to keep**: see [Split or merge cases](/xtm-one/use/ctem-cases/#split-or-merge-cases).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[Agents scope each case and prepare its fix, and the chat explains it from its live data, with your own access.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 8 of 15: previous, [the exposure gate](/workflows/ctem-exposure-gate/); next, [fleet setup](/workflows/ctem-fleet-setup/).
- [Read how the CTEM loop gates each signal, in XTM One](/workflows/ctem-exposure-gate/), why this signal opened a case.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what the loop does with a case once someone works it.
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/), every action on a case.
