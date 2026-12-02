---
title: Build your own CTEM program with an agent, in XTM One
description: Run your own CTEM program next to the CTEM loop fleet, as a company-managed agent whose assignments start on a schedule, on a case event or on a CTEM signal.
doc_type: journey
journey: ctem-own-program
products:
  - xtm-one
  - opencti
personas: [ai-builder, soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-01
---

At the end of this journey, your organization runs a CTEM program of its own, written as an agent, next to the CTEM loop fleet. The agent is company-managed and stays outside the fleet: the fleet keeps its gates and its level of human approval, and your agent adds the rhythm and the checks your team wants. Each piece of its work is an assignment, a prompt and a trigger, and the trigger says what starts it: a schedule, an event on a CTEM case, or a CTEM signal.

::diagram{id=journey-ctem-own-program}

## Who takes part

- **The AI builder** writes the agent and its assignments (steps 1 and 2).
- **The SOC manager** says what the program must watch and when (steps 2, 3 and 4).
- **The administrator** makes the agent company-managed and chooses whose identity its automatic runs use (step 1).

## Why it spans two modules

- **OpenCTI** gives the CTEM loop the threats and vulnerabilities that become signals and cases.
- **XTM One** runs the agent, starts its assignments on their triggers, and holds the signals and the cases they read.

## What you need

- The CTEM loop fleet switched on: see [Answer the first decisions of the CTEM loop fleet, in XTM One](/workflows/ctem-first-decisions/).
- To make an agent company-managed and choose its **Run as**: the administrator role. See [Build an agent](/xtm-one/build/agents/).

## How it unfolds

The story: Grand Meridian Hotels runs its CTEM loop fleet at **Medium**. Its SOC manager wants more than the fleet does by default: a daily safety net over the cases, a close watch on the loop during the working day, a weekly review every Monday, and an answer the moment a case stalls or misses its SLA. Rather than change the fleet, the team builds its own program as one agent.

### The program is one agent

Open :menu[Orchestration > Agents], tab **Company** ([step 1](/xtm-one/build/agents/#the-agent-s-page)). The program is a company-managed agent, here **Filigran CTEM Orchestrator**, and it is not a member of the CTEM loop fleet. Its **Overview** lists 9 assignments, all 9 active: 3 on a schedule, 5 on a platform event and 1 on its work item inbox.

- The **scheduled** ones give the rhythm: a safety net every day at 06:00, a supervision of the loop every 15 minutes, and a sweep every Monday.
- The **platform event** ones answer what happens to the cases.
- The **work item** one picks up the work items addressed to the agent.

### Add an assignment and choose its trigger

On the agent's **Overview**, click **Add Assignment** ([step 2](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment)). The **New Assignment** panel offers its triggers: **schedule**, **webhook**, **Event**, **manual**, **Work item**, **Platform event** and **CTEM signal**. Write in **Action prompt** what the program must do at each run, on top of the agent's persona.

### Start a run on a case event

With **Platform event**, the run starts when something happens to a CTEM case ([step 3](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment)). The case events are `ctem_case.opened`, `ctem_case.opening_changed`, `ctem_case.reopened`, `ctem_case.resolved`, `ctem_case.retest_requested`, `ctem_case.sla_breached`, `ctem_case.stalled` and `ctem_case.validation_finished`; the signals have `ctem_signal.recorded` and `ctem_signal.triaged`. An assignment on `ctem_case.stalled` or `ctem_case.sla_breached` is the one that answers a case nobody moves.

### Start a run on a CTEM signal

With **CTEM signal**, the run starts before any case exists, when the CTEM loop records a signal or its scope gate triages it ([step 4](/xtm-one/use/ctem-signals/#read-the-signals)). In **Starts a run when a signal is**, pick **Recorded**, **Triaged** or **Recorded or triaged**. The optional **Trigger path**, **Verdict**, **Lens**, **Subject kind** and **Source** narrow the signals the program reacts to; left empty, each takes every signal.

The team only reads the form in this journey: it leaves with **Cancel**, nothing is saved, and the agent still holds 9 assignments, all active. A new assignment is saved with **Create Assignment**, and its runs are listed in its **Activity**.

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- [Build an agent](/xtm-one/build/agents/), every trigger of an assignment and the gates that skip the runs with nothing to do.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what the fleet does on its own.
- [Let the low-impact steps of the CTEM loop fleet run alone, in XTM One](/workflows/ctem-autonomy-medium/), the level of human approval the fleet keeps.
