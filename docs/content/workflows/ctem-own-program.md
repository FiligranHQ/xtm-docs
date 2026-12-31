---
title: Build your own CTEM program with an agent, in XTM One
description: Run your own CTEM program next to the CTEM loop fleet, as an agent you can ask for in one sentence, whose assignments start on a schedule, a case event or a CTEM signal.
doc_type: journey
journey: ctem-own-program
products:
  - xtm-one
  - opencti
personas: [ai-builder, soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, your organization runs a CTEM program of its own, written as an agent, next to the CTEM loop fleet. The agent is company-managed and stays outside the fleet: the fleet keeps its gates and its level of human approval, and your agent adds the rhythm and the checks your team wants. Each piece of its work is an assignment, a prompt and a trigger, and the trigger says what starts it: a schedule, an event on a CTEM case, or a CTEM signal. You can write the agent by hand, or ask for it in one sentence.

::diagram{id=journey-ctem-own-program}

## Who takes part

- **The AI builder** writes the agent and its assignments, by hand or from one sentence (steps 1, 2 and 5).
- **The SOC manager** says what the program must watch and when (steps 2, 3 and 4).
- **The administrator** makes the agent company-managed and chooses whose identity its automatic runs use (step 1).

## Why it spans two modules

- **OpenCTI** gives the CTEM loop the threats and vulnerabilities that become signals and cases.
- **XTM One** runs the agent, starts its assignments on their triggers, and holds the signals and the cases they read.

## What you need

- The CTEM loop fleet switched on: see [Answer the first decisions of the CTEM loop fleet, in XTM One](/workflows/ctem-first-decisions/).
- To make an agent company-managed and choose its **Run as**: the administrator role. See [Build an agent](/xtm-one/build/agents/).
- To create the agent from a sentence: the General Assistant with the **Platform** built-in tool, the agent builder. See [Get answers from an agent in the chat](/xtm-one/use/chat/).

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

With **Platform event**, the run starts when something happens to a CTEM case ([step 3](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment)). The case events are `ctem_case.opened`, `ctem_case.opening_changed`, `ctem_case.owner_changed`, `ctem_case.reopened`, `ctem_case.resolved`, `ctem_case.retest_requested`, `ctem_case.sla_breached`, `ctem_case.stalled` and `ctem_case.validation_finished`; the signals have `ctem_signal.recorded` and `ctem_signal.triaged`. An assignment on `ctem_case.stalled` or `ctem_case.sla_breached` is the one that answers a case nobody moves,, `ctem_case.opened` the one that sees each new case, and `ctem_case.owner_changed` the one that follows a case to its new owner. It is raised when a person starts the case, reassigns it or clears its owner, and when another fleet takes over the case work; an owner written unchanged raises nothing, and neither does the first owner of a new case, which `ctem_case.opened` already announces.

### Start a run on a CTEM signal

With **CTEM signal**, the run starts before any case exists, when the CTEM loop records a signal or its scope gate triages it ([step 4](/xtm-one/use/ctem-signals/#read-the-signals)). In **Starts a run when a signal is**, pick **Recorded**, **Triaged** or **Recorded or triaged**. The optional **Trigger path**, **Verdict**, **Lens**, **Subject kind** and **Source** narrow the signals the program reacts to; left empty, each takes every signal.

Under **Action prompt**, **Generate with AI** writes the prompt from the assignment's name; it never picks the trigger. The team only reads the form here: it leaves with **Cancel**, nothing is saved, and the agent still holds 9 assignments, all active. A new assignment is saved with **Create Assignment**, and its runs are listed in its **Activity**.

### Ask for an agent in one sentence

The SOC manager would rather not fill the form. In the chat, with the **General Assistant** and its **Platform** tool, she writes one sentence: "Watch new critical cases, check the owner and due date, leave a triage note." The assistant uses the agent builder ([step 5](/xtm-one/use/chat/)): it creates the agent with its persona, then its assignment with `create_assignment`. It picks the trigger itself, here a **Platform event** on `ctem_case.opened`, and writes the **Action prompt**. The trigger is checked when it is saved: an event or a filter the platform does not know is refused, and the assistant says so. A few seconds later, the agent's **Overview** lists the assignment, active, with its trigger and its prompt.

The assistant acts as the person who asks, with that person's rights: an agent it creates is theirs, and making it company-managed still takes an administrator. In the **New Agent** wizard, the **Assistant** panel (marked **Experimental**) fills the wizard's steps, such as the identity, the persona, the tools and the knowledge, but not the assignments.

### What every agent of the program shares

The program reuses what the platform already holds, installed once:

- **Integrations**: threat intelligence feeds, SIEM and EDR, ticketing, exposure management and validation tools. An integration is installed once and shared with the agents that need it: see [Connect agents to your tools with integrations](/xtm-one/build/integrations/).
- **MCP**: your teams' own AI assistants, such as Claude, Cursor or VS Code, reach XTM One as an MCP server, as themselves: see [Use XTM One's own MCP servers from other clients](/xtm-one/build/platform-mcp-servers/).
- **Built-in tools**: CTEM, reports, threat intelligence and the agent builder, given to any agent: see [Give agents built-in and custom tools](/xtm-one/build/tools/).
- **Fleets that own cases**: any fleet, not only the CTEM loop, can own the cases of the trigger paths it declares, with its own roles; an administrator gives it the case work, and a fork of the CTEM loop takes over from it. See [Run agents as a team with fleets](/xtm-one/build/fleets/).
- **Decision gates**: each fleet keeps the actions that wait for a person at the level of human approval you choose: see [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person).

To measure what the program is worth, see [Measure how efficient your CTEM agents and fleets are, in XTM One](/workflows/ctem-measure-value/).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[An agent of your own runs the checks and reports your team wants, on your schedule, next to the CTEM loop fleet.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 14 of 15: previous, [surface cases](/workflows/ctem-surface-cases/); next, [measure the value](/workflows/ctem-measure-value/).
- [Measure how efficient your CTEM agents and fleets are, in XTM One](/workflows/ctem-measure-value/), the value of the program.
- [Build an agent](/xtm-one/build/agents/), every trigger of an assignment and the gates that skip the runs with nothing to do.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what the fleet does on its own.
- [Let the low-impact steps of the CTEM loop fleet run alone, in XTM One](/workflows/ctem-autonomy-medium/), the level of human approval the fleet keeps.
