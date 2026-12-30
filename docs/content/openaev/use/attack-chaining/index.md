---
title: How a chained scenario works
description: How a chained scenario runs each step only when the results of the earlier ones allow it, inside the targets and limits you set, and draws the attack path it took.
doc_type: explanation
products:
  - openaev
personas: [validation-engineer, soc-manager]
owner: docs-openaev
last_reviewed: 2026-11-07
edition: ee
ee_adds: "Each step starts from what the previous one found, instead of a list of injects played at fixed times."
migrated_from:
  - openaev:/usage/attack-chaining/overview/
---

A chained scenario runs an attack the way an intruder does: it starts with one step, reads what the step found, and decides from that result which steps come next. A time-based scenario plays a fixed list of injects at fixed times, whatever happens; a chained one only runs lateral movement once a reachable host is found, and only tries an account once one has been harvested. This page explains what a chained scenario is made of, how a run unfolds, and what bounds it. The pages under it walk through each task, and the attack path it draws shows how far an attacker got.

## What a chained scenario is made of

::diagram{id=openaev-attack-chaining-cycle}

You choose the type when you create the scenario, or a simulation without a scenario: **Chained scenario** (or **Chained simulation**) instead of **Time-based scenario** (or **Time-based simulation**). A chained scenario has its own tabs, **Overview**, **Scope**, **Logic**, **Attack Path**, **Execution**, **Findings**, **Lessons learned** (when lessons learned are enabled), **Graph** and **Statistics**, in place of **Injects** and **Tests**. **Graph** shows when your role has **Access assets**: see [Trace the runs of a scenario in the graph](/openaev/use/scenarios/build/#trace-the-runs-of-a-scenario-in-the-graph).

| Part | What it is | Where you set it |
| --- | --- | --- |
| **Scope** | The targets the run may touch (the allow list), those it must never touch (the deny list), variables, and the run's limits: a time out and a rate limit | **Scope** tab. See [Set the targets and limits of a chained scenario](/openaev/use/attack-chaining/scope/) |
| **Action** | A step that runs an action of the Threat Arsenal: a command on an endpoint, a scan, an email | **Logic** tab. See [Choose the actions of a chained scenario](/openaev/use/attack-chaining/actions/) |
| **Event** | A set of conditions on what the actions found, such as "a port equals 1433". When they hold, the event triggers the actions linked to it | **Logic** tab. See [Build the logic of a chained scenario](/openaev/use/attack-chaining/logic/) |
| **Attack path** | The graph of what really ran: actions, the endpoints they reached, the findings they produced and the events those findings triggered | **Attack Path** tab. See [Read how far a chained simulation got](/openaev/use/attack-chaining/attack-path-map/) |

Chained scenarios and simulations require the Enterprise Edition: without it, the **Chained scenario** card shows an **EE** chip and opens the Enterprise Edition dialog. See [Editions](/start/editions/).

::screenshot{id=openaev-attack-chaining-overview alt="The chained scenario Velvet Harbor path - front desk to booking database, not run yet: its tabs Overview, Scope, Logic, Attack Path, Execution, Findings, Graph and Statistics, the Normal and Autonomous launch buttons, and the button that counts what to fix before launch."}

## How a run unfolds

A chained scenario launches from **Normal**, in its header or on the overview of a scenario that has not run yet, or from the play icon **Launch now** while it is scheduled. Each opens the launch check, a drawer that lists what blocks the launch, such as a scope that is missing, and what may make actions fail, each with its fix. **Launch now** (**Launch anyway** when a check may make actions fail) then creates a simulation and starts its run:

1. The entries of the allow list and the scope variables become the first values of the run: the IP addresses, subnets, domains and endpoints the run may use.
2. The actions that wait on no event start on the targets of the allow list: its endpoints, and for an action without a payload, such as a scan, its IP addresses, subnets and domains too. An action aimed at people, such as an email, goes to the teams chosen in its drawer among those of the allow list, or, when it names none, to the teams and persons of the allow list. In both cases it reaches only members of the scenario's tenant, and never a person of the deny list.
3. When an action ends, OpenAEV keeps the ports, hosts, accounts or vulnerabilities its output parsers extracted. Its execution status and expectation results show on the attack path, but no event can test them. A value that the scope does not allow, such as an IP address of the deny list, is dropped.
4. Every event checks its conditions against those values. An event whose conditions hold triggers the actions linked to it, once for each combination of values they can use.
5. The run ends when no action is left to run, when you stop it, or at its time out.

An action runs only when the event before it holds: if no step finds a reachable database server, nothing tries to query one. An action does not run twice with the same values on the same target. The **Execution** tab follows the injects as they move from **Up next** to **In flight** to **Completed**; the list is not known in advance, unlike the injects of a time-based simulation.

A launched simulation keeps the logic and the scope it started with: its **Logic** tab is read-only. Only an autonomous run can have its scope and rate limit changed while it runs. To change the chain, reset the simulation, or change the scenario and launch it again.

## What keeps a run under control

| Safeguard | What it does |
| --- | --- |
| **Allow list** | A chained scenario cannot be launched without one, nor when its allow list lacks the kind of target its actions rely on: endpoints, asset groups, IP addresses, subnets or domains for an action on endpoints, teams or persons for an email. The launch button then stays disabled with **A chained scenario requires a defined scope.**, and the header's **1 to fix before launch** opens the launch check on **Scope definition is required**. A discovered IP address, domain or endpoint feeds the next steps only when the allow list allows it. The allow list restricts only the kinds it names: with no IP address or subnet it does not restrict discovered IP addresses, with no domain it does not restrict discovered domains, and with no endpoint it does not restrict discovered endpoints. Add what you allow of each kind, or deny what you don't |
| **Deny list** | Takes priority over the allow list: a target in both is never reached |
| **Simulation time out** | Ends the run after a total duration, one hour for a new scenario. Paused time does not count |
| **Simulation rate limit** | Caps how many injects start in a time window, to model a slow attacker or stay under a lockout threshold |
| **Read-only logic once launched** | What ran stays the record of what ran |

## Install a chained scenario from the catalogue

The Filigran catalogue offers chained scenarios ready to run, in the **Available** tab of :menu[Scenarios]: filter **Type** on **Chained**. A chained scenario of the catalogue comes with its logic, but not with your targets, so you choose its scope when you install it. Installing takes **Manage assessment**; the card's **Launch** button, which installs and launches, also takes **Launch assessment**.

1. On the card of the chained scenario, select **Install**, or **Launch** to launch it right after.
2. In the drawer, add the targets the run may touch to the **Allow list**, and those it must never touch to the **Deny list**. The drawer's **Install** (or **Install and launch**) button stays disabled, with **Add at least one entry to the allow list.**, until the allow list holds an entry.
3. Turn on **Simulation time out** and **Simulation rate limit** if the run needs them. Both start turned off in this drawer, the time out set to one hour.
4. When the drawer lists missing integrations, enable them, then select **Check again**: the button stays disabled until none is missing.
5. Select **Install**, or **Install and launch**.

The installed scenario keeps the safe mode and the scope variables the catalogue package sets, and its **Scope** tab shows what you chose: change it there later. **Install** opens the scenario; **Install and launch** opens the launch check. See [Set the targets and limits of a chained scenario](/openaev/use/attack-chaining/scope/) for what each kind of entry allows.

**Install all** and **Auto-install**, in the same tab, skip chained scenarios: each one waits until you install it with its scope. An installed chained scenario does not move to a newer catalogue version yet: it shows no **Update** button. To install a time-based scenario of the catalogue, see [Build a scenario](/openaev/use/scenarios/build/).

:::example[Install a catalogue chain for Grand Meridian Hotels]
Example CERT installs a chained scenario of the catalogue for Grand Meridian Hotels. In the install drawer, the **Allow list** gets the endpoints `booking-web-01` and `booking-db-01`, the **Deny list** stays empty, and **Simulation time out** is turned on at 1 hour. After **Install**, the scenario opens with that scope on its **Scope** tab, and **Normal** launches it on those two servers. A scan of the chain also reaches the IP addresses it discovers, since the allow list names no IP address: add their subnet to the allow list to bound them.
:::

## Chained scenarios and the alternatives

| You want to | Use |
| --- | --- |
| Replay a known attack at set times, step by step, whatever the results | A time-based scenario. See [Build a scenario](/openaev/use/scenarios/build/) |
| Make one inject wait for the result of another, in a time-based scenario | Inject chaining. See [Chain injects](/openaev/use/injects/chaining/) |
| Branch on what each step found, reuse its outputs, bound the run by a scope | A chained scenario, this page |
| Let an AI plan and adapt the chain toward an objective | An autonomous run of a chained scenario. See [Let AI run a penetration test](/openaev/use/attack-chaining/autonomous/) |

:::xtm-one[Build or drive the chain with XTM One]
With OpenAEV connected to XTM One, the **AI builder** of a chained scenario writes the logic for you from an objective in plain words, and the **Autonomous** launch lets the XTM One orchestrator drive the run live, adding steps from what it finds. See [Let AI run a penetration test](/openaev/use/attack-chaining/autonomous/).
:::

## What's next

- [Set the targets and limits of a chained scenario](/openaev/use/attack-chaining/scope/)
- [Choose the actions of a chained scenario](/openaev/use/attack-chaining/actions/)
- [Build the logic of a chained scenario](/openaev/use/attack-chaining/logic/)
- [Read how far a chained simulation got](/openaev/use/attack-chaining/attack-path-map/)
- [Let AI run a penetration test](/openaev/use/attack-chaining/autonomous/)
