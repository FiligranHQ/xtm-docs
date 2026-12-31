---
title: How OpenCTI infers new relationships
description: How the OpenCTI rules engine derives new relationships from existing ones, how to recognize inferred knowledge, and what the inference rules do.
sidebar_position: 2
doc_type: explanation
products:
  - opencti
personas: [cti-analyst, soc-analyst]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/inferences/
---

Some relationships in OpenCTI were written by no one: the rules engine deduced them from the knowledge you entered. If an intrusion set targets France and France is located in Europe, the engine states that the intrusion set targets Europe, so a search for threats against Europe finds it. This page explains how these inferences work, how to tell them from what analysts entered, and why you cannot edit them. Administrators turn each rule on or off in :menu[Settings > Customization > Rules engine]; analysts read the result.

## What it is good for

| Goal | Example |
| --- | --- |
| Complete victimology | Targeting of a country rolls up to its region, targeting of a subsidiary to its parent organization |
| Follow attributions | What an intrusion set uses or targets is also true of the threat actor it is attributed to |
| Turn sightings into alerts | A sighting of a valid indicator in your systems raises an incident |
| Keep reports self-contained | A report that contains an indicator also gets the observable it is based on |

:::only{opencti=">=7.261030"}
Vulnerability propagation rules also give a vulnerability to the systems that use a vulnerable software and to the infrastructures that consist of it.
:::

:::only{opencti=">=7.261215"}
Three more rules follow ownership, narratives and origins. An organization gets the vulnerabilities of the infrastructures it owns. What uses a sub-narrative also uses its parent narrative. An intrusion set, a campaign or an incident attributed to a threat actor originates from where that threat actor is located.
:::

## How it works

::diagram{id=opencti-inferences-rule}

A rule is a statement of the form IF these relationships exist, THEN create this one. When an administrator activates a rule, a background task first applies it to the existing knowledge that analysts and connectors entered, not to what rules inferred. The engine then applies it to every change as it happens. Both need the rules engine manager, which runs by default.

Three behaviors surprise people:

1. **Inferred knowledge follows its facts.** When a relationship a rule relied on is deleted, the inferred relationship is deleted too. You cannot edit or delete an inferred relationship yourself; change the facts instead.
2. **Inferred relationships combine their sources.** They carry the markings of all the facts they come from. Their confidence level does not come from those facts: an inferred relationship shows 100, the level of the rules engine.
3. **One relationship can have several explanations.** When two rules, or the same rule from two sets of facts, lead to it, it stays as long as one explanation holds. The platform records up to 100 explanations per rule: beyond, the relationship can disappear while an explanation it did not record still holds.

## Recognize inferred knowledge

- **In graphs**, an inferred relationship is a dashed line in the warning color, and an inferred entity carries a wand badge. See [Work with graphs](/opencti/use/analyze/graphs/).
- **In lists**, a wand icon marks an inferred relationship: at the end of the line in the relationships of an entity, and in place of the type icon at the start of the line in :menu[Data > Relationships].
- **On the relationship page**, the description reads **Inferred knowledge**, there is no edit button, and the **Inference explanation** section shows the rule and draws the facts that produced it.

:::only{opencti=">=7.261030"}
The **Relationships** tab of a container marks an inferred relationship the same way as :menu[Data > Relationships], with the wand in place of the type icon.
:::

::screenshot{id=opencti-inferences-explanation alt="The page of an inferred targets relationship, with Inferred knowledge as its description and the Inference explanation section drawing the two relationships the rule used."}

:::only{opencti=">=7.261223"}
The **Inference explanation** section draws only the facts you can read. A fact deleted since, and not yet cleaned up by the rules engine, or one you are not allowed to see, is left out of the drawing.
:::

## The inference rules

Each rule is off until an administrator activates it. The rules fall into categories that match the goals above: alerting, correlation, parent-child propagation, victimology and report propagation.

:::only{opencti=">=7.261030"}
A sixth category, vulnerability propagation, spreads a vulnerability from a software to the systems that use it and the infrastructures that consist of it.
:::

Three examples:

| Rule | IF | THEN |
| --- | --- | --- |
| Location propagation | Location A is located at B, and B at C | A is located at C |
| Usage propagation via attribution | A uses B, and A is attributed to C | C uses B |
| Observables propagation in reports | A report contains an indicator based on an observable | The report also contains the observable and the relationship |

:::only{opencti=">=7.261215"}
Three rules extend the vulnerability and parent-child propagation categories. Like the others, each stays off until an administrator activates it:

| Rule | Category | IF | THEN |
| --- | --- | --- | --- |
| Vulnerability propagation via infrastructure ownership | Vulnerability propagation | Organization A owns infrastructure B, and B has vulnerability C | A has C |
| Usage propagation of parent narratives | Parent-child propagation | A uses narrative B, and B is a sub-narrative of narrative C | A uses C |
| Origin propagation via attribution | Parent-child propagation | Intrusion set, campaign or incident A is attributed to threat actor B, and B is located at location C | A originates from C |
:::

Report propagation rules apply to reports only, not to other containers.

:::example[Find Velvet Harbor among the threats against Europe]
Your reports say that Velvet Harbor targets France and Spain, and nobody wrote that it targets Europe. An administrator has activated **Targeting propagation via location**. Open Velvet Harbor in :menu[Threats > Intrusion sets], then **Knowledge** and **Victimology**, and switch the list to its relationships view: a **targets** relationship to Europe shows with the wand icon. Open it: its description reads **Inferred knowledge**, and **Inference explanation** draws the facts behind it, Velvet Harbor targets France and Spain, both located in Europe. A colleague who lists the threats targeting Europe now finds Velvet Harbor. If an analyst deletes the targeting of France as wrong, the relationship to Europe stays, explained by Spain. It disappears only when no explanation is left, and inferences chain: Velvet Harbor also targets the booking database server of Grand Meridian Hotels, located in France, so the platform still infers that it targets France, and from there Europe.
:::

The [inference rule reference](/reference/opencti/inference-rules/) lists every rule of your version with what it infers.

## Rules and the alternatives

| You want to | Use |
| --- | --- |
| Derive the same kind of relationship everywhere, always | An inference rule |
| Run the active rules again on some objects | A **Rule rescan** [background task](/opencti/use/automate/background-tasks/) |
| Add the indicators, observables or neighbors of objects to a playbook's bundle | **Apply predefined rule** in a playbook, which uses its own rules, not the inference rules |
| Add knowledge from an external source | An [enrichment connector](/opencti/use/enrich/connectors/) |

## What's next

- [Turn inference rules on or off](/opencti/configure/rules/), to activate rules and follow their progress.
- The [inference rule reference](/reference/opencti/inference-rules/), every rule and its pattern.
- [Work with graphs](/opencti/use/analyze/graphs/), where inferred knowledge is drawn.
- [Automate with playbooks](/opencti/use/automate/playbooks/), to add related objects to a bundle with predefined rules.
