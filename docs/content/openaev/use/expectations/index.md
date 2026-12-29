---
title: How expectations score an inject
description: What each expectation type measures, who answers it, how OpenAEV combines the answers of agents, assets, persons and groups into a score, and when an unanswered expectation expires.
doc_type: explanation
products:
  - openaev
personas: [validation-engineer, exercise-planner, soc-analyst]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/expectations/overview/
---

An expectation says what must happen for an inject to count as a success: that Meridian EDR prevents the command, that the SOC detects it, that the night auditor reports the phishing email. OpenAEV creates one per target when the inject runs, collects the answers of your security tools and of your people, and turns them into the scores on the result of the inject. This page explains the types, who answers each one, how the answers add up, and when an expectation expires. To add expectations to an inject, see [Set the expectations of an inject](/openaev/use/expectations/management/); to answer them yourself, [Add expectation results by hand](/openaev/use/expectations/validation/).

## The types and who answers them

| Type | What it measures | Who answers |
| --- | --- | --- |
| **Prevention** | A security control blocked the action | Collectors of your security platforms, such as an EDR or an email security platform |
| **Detection** | A security tool raised an alert or an incident | Collectors of your security platforms, such as an EDR or a SIEM |
| **Vulnerability** | The target carries a vulnerability | The action itself, such as a vulnerability scanner, through its output |
| **Manual** | A person did what the exercise expects: decided, escalated, reported | An organizer of the exercise |
| **Article** | The targeted persons read the media pressure articles | The platform, when a person reads the article |
| **Challenge** | The targeted persons solved the challenges | The platform, when a person submits a right answer |

Prevention, detection and vulnerability are technical: they apply to assets and their agents. Manual, article and challenge measure a human response: they apply to persons and their teams. The actions of the Threat Arsenal say which types an inject can carry, and which it gets by default.

Each expectation can name the **Expected security platforms** that must answer it: EDR, XDR, SIEM, SOAR, NDR, EMAIL SECURITY and others. With none, any connected security platform may answer.

## The results you read

| Type | Success | Failure | In between | Not answered yet |
| --- | --- | --- | --- | --- |
| Prevention | **Prevented** | **Not Prevented** | **Partially Prevented** | **Pending** |
| Detection | **Detected** | **Not Detected** | **Partially Detected** | **Pending** |
| Vulnerability | **Not vulnerable** | **Vulnerable** | **Partially Vulnerable** | **Pending** |
| Manual, article, challenge | **Success** | **Failed** | **Partial** | **Pending** |

A result is a score from 0 to 100. Each expectation has a success score: a result at or above it is a success, below it a failure. The success score is 100 by default, manual expectations included. `openaev.expectation.manual.default-score-value` (50) only pre-fills the **Success score** of a manual expectation whose action proposes no score.

## How the answers add up

::diagram{id=openaev-expectations-scoring}

### On one agent or one person

An agent, or an asset without an agent, can receive several answers: one per security platform, plus the ones you add by hand.

- **Prevention and detection**: the expectation is settled as soon as one platform reaches the success score, without waiting for the others. A later answer is recorded but cannot lower it: a negative result never overrides a positive one. Without a success, OpenAEV waits for every expected platform, then keeps the highest score.
- **Vulnerability**: a **Vulnerable** answer settles the expectation at once, even while other sources have not answered, and wins over the others, even when they found nothing. Without one, OpenAEV waits for every source.
- **Manual, article and challenge**: a new answer replaces the previous one.

### On an asset, a group or a team

The scores then go up: from the agents to their asset, from the assets to their asset group, from the persons to their team. At each level, the **Validation mode** of the expectation decides:

| Validation mode | Success | Failure | Otherwise |
| --- | --- | --- | --- |
| **All assets (per group) must validate the expectation**, or **All persons (per team) must validate the expectation** | Every member succeeded | One member failed | **Pending** |
| **At least one asset (per group) must validate the expectation**, or **At least one person (per team) must validate the expectation** | One member succeeded | Every member failed | **Pending** |

A success gives the level the success score, a failure gives it 0. An asset targeted on its own, or a person, counts as a group of one. "All" suits a baseline that every workstation must meet; "at least one" suits a detection that one alert of the SOC is enough to prove.

Only the persons who receive the inject get an expectation: the members of its teams who are members of the inject's tenant, and in a simulation only the enabled ones. A team where none of them receives the inject gets no expectation, so it is not failed for an inject nobody in it received; in an atomic test, a team with no member at all still gets one. A chained simulation enables them itself: an action that targets chosen teams, not **All teams**, first enables the members of those teams who belong to the simulation's tenant, except the persons on the deny list of its **Scope**.

### When no security platform can answer

Only collectors of security platforms answer prevention and detection. When the inject runs, OpenAEV looks for a collector that answers this type of expectation, for one of the expected platform types, or for any type when none is set. A collector stopped in :menu[Integrations] does not count. If there is none, it fails the expectation at once, with a score of 0, instead of letting it wait. Its card reads **No automated security platform detected**. The check happens once, when the inject runs; vulnerability expectations are not concerned.

## When an expectation expires

An expectation waits for its answers for a set time, counted from the run of the inject. When the time is up, every target still without an answer gets one from the **Expectations Expiration Manager**, a collector built into OpenAEV that checks every 60 seconds (see [Collectors](/openaev/use/collectors/)):

- prevention and detection fail, **Not Prevented** and **Not Detected**, unless the payload provably never ran on the target: then they stay untested, see [When a payload never ran on its target](#when-a-payload-never-ran-on-its-target);
- manual, article and challenge fail: **Failed**;
- vulnerability succeeds, **Not vulnerable**, only when a test is proven to have completed on the target: no scanner reported anything after a test that ran, so nothing was found. Otherwise the target stays untested: see [When a vulnerability test never completed](#when-a-vulnerability-test-never-completed).

The **Expectations Expiration Manager** runs as one platform job that goes through the tenants in turn: each tenant where the manager is running in :menu[Integrations] gets its check, and a failure in one tenant does not stop the others. While a tenant's manager is stopped, its expectations do not expire.

| Expectation | Default | Configuration key, in seconds |
| --- | --- | --- |
| Prevention, detection, vulnerability | 1 hour | `openaev.expectation.technical.expiration-time` (3600), then `openaev.expectation.prevention.expiration-time`, `openaev.expectation.detection.expiration-time`, `openaev.expectation.vulnerability.expiration-time` for one type |
| Manual, article, challenge | 24 hours | `openaev.expectation.human.expiration-time` (86400), then `openaev.expectation.manual.expiration-time`, `openaev.expectation.article.expiration-time`, `openaev.expectation.challenge.expiration-time` for one type |

OpenAEV ships `openaev.expectation.technical.expiration-time` at `3600` seconds, and xtm-docker leaves it as is. Without that key, OpenAEV's code falls back to 6 hours (21600). A key for one type wins over the key of its family. Each expectation can also set its own **Expiration time** in the inject, and an expectation that already carries one keeps it. OpenAEV never lets a prevention or a detection expire before its collectors have polled twice: it extends the time to twice the longest polling period of the expected collectors. The keys are in the [configuration reference](/reference/openaev/configuration/#openaev-expectation).

A simulation finishes once every enabled inject has run and every expectation of the injects that did not fail is answered or expired. A chained simulation finishes when its run ends instead, when no action is left to run or at its time out: see [How a chained scenario works](/openaev/use/attack-chaining/).

### When a vulnerability test never completed

A vulnerability expectation reads **Not vulnerable** at expiration only when its target was tested: a source answered it, or the inject left a successful execution trace for that target. For a payload an OpenAEV agent runs, only the trace of that agent counts. For a scanner that runs without an agent, such as Nuclei, its trace counts for every target of the inject.

Without that proof, the expiration closes the expectation as untested instead of passing it:

- its card shows no result and no score, and it no longer counts as pending;
- a result line of the **Expectations Expiration Manager** says why: `Untested: never ran`, `Untested: execution error` or `Untested: timed out`;
- the score of its asset or asset group counts only the tested targets. When no target was tested, the group carries `Untested: no target tested` and no score.

`Untested: timed out` follows a **Timeout** trace, such as the one an inject gets when it stays pending past its execution threshold. That threshold is the inject's own **Execution threshold (minutes)**, else the default of its injector contract, else the platform's **Inject execution threshold**: see [Agents that do not report](/openaev/use/injects/status/#agents-that-do-not-report).

A vulnerability expectation does not expire while its inject is still queuing, pending or executing, unless the OpenAEV agent of its target has already sent the trace that completes its run. Untested is never final: a successful execution trace that arrives later scores the expectation again.

### When a payload never ran on its target

A prevention or detection expectation proves nothing when the payload never reached its target: no security platform had anything to block or to see. At expiration, OpenAEV closes it as untested instead of failing it when both are true:

- nobody answered it, neither a security platform nor a person by hand;
- the target only received closing traces in error, with no start, execution, prerequisite or cleanup trace. Examples: the OpenAEV agent never picked up the job before the execution threshold, or the executor could not send the payload before that threshold.

The expectation then reads as described in [When a vulnerability test never completed](#when-a-vulnerability-test-never-completed): no result and no score, a result line of the **Expectations Expiration Manager**, `Untested: timed out` or `Untested: execution error`, and its asset or asset group scored from the tested targets only, or `Untested: no target tested` when there are none.

A target that started the payload and then ended in error still fails at expiration: the error may be your EDR stopping the command. A target without any trace fails too, since nothing says the inject ended on it. Unlike a vulnerability expectation, an untested prevention or detection is not scored again by a later trace.

:::example[Score the PowerShell loader on the front-desk group]
The `PowerShell loader` inject of Grand Meridian Hotels runs on the asset group **Front desk workstations**, four endpoints with one agent each. It expects a **Prevention** with **At least one asset (per group) must validate the expectation**, and a **Detection** with **All assets (per group) must validate the expectation**, both from an **EDR**, success score 100.

The Nice workstation is off that night: its agent is inactive, so it gets no expectation. Meridian EDR's collector reports a block on `fd-madrid-02` and alerts on Madrid and Paris; Barcelona sends nothing. The group's prevention is **Prevented** at once: one asset is enough. Its detection stays **Pending** until the hour runs out, then Barcelona expires as **Not Detected**, and the group reads **Not Detected**. The SOC manager learns that one front desk raised no alert at all.

Had the Barcelona agent never picked up the job before the execution threshold, its only trace would be a **Timeout** that completes its run. Its detection would then close as `Untested: timed out`, and the group would read **Detected** from Madrid and Paris, the two tested workstations.
:::

## What's next

- [Set the expectations of an inject](/openaev/use/expectations/management/).
- [Add expectation results by hand](/openaev/use/expectations/validation/).
- [Read the result of an inject](/openaev/use/injects/results/).
- [Collectors](/openaev/use/collectors/): connect the security platforms that answer.
