---
title: Keep indicators from decaying
description: Keep some OpenCTI indicators out of decay, such as detection rules or feeds that manage their own lifecycle, with decay exclusion rules.
sidebar_position: 1
doc_type: how-to
products:
  - opencti
personas: [soc-manager, admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/decay-exclusion-rules/
---

A decay exclusion rule keeps the indicators it matches at creation out of decay: their score does not fall and decay does not revoke them; they expire only when their **Valid until** passes. Use one for indicators that must stay active, such as YARA or Sigma detection rules, and for sources that already manage the lifecycle of their indicators. Read [Age indicators with decay rules](/opencti/configure/decay/) first for how decay works.

## Before you start

- Your role has the **Manage customization** capability.
- You know how to recognize the indicators to exclude: their author, creator, marking, label, main observable type, indicator type or pattern type.

:::warning
Once an indicator falls under an exclusion rule, it stays there: deleting the rule or changing its filters does not bring the indicator back into decay. Test your filters before you activate a rule.
:::

## Create an exclusion rule

:::steps

1. Open :menu[Settings > Customization > Decay rules] and select the **Decay exclusion rules** tab.
2. Click **Create Decay Exclusion Rule**. The **Create a decay exclusion rule** panel opens.
3. Give the rule a **Name** and a **Description** that says why these indicators are excluded.
4. Add at least one filter. The keys are **Creator**, **Author**, **Marking**, **Label**, **Main observable type**, **Indicator types** and **Pattern type**.

   :::only{opencti=">=7.261117"}
   The keys also offer the [custom fields](/opencti/configure/taxonomies/#custom-fields) added to the **Indicator** type, by their label.
   :::

   :::only{opencti=">=7.261204"}
   A filter group, added with **Add Filter Group** and opened from its chip, offers the same keys. OpenCTI checks the filters when it saves the rule, and refuses a filter on a custom field that no longer exists.
   :::

   :::only{opencti=">=7.261210"}
   A filter on a date custom field compares the date the indicator is created with, or the one a source sends with it again: a field the source does not send counts as empty. **Within**, the operator a date filter starts with, takes a **From** and a **To**: dates, or relative dates such as `now-30d` and `now`, counted in UTC from the moment OpenCTI checks the rules. **Empty** selects the indicators without a value in the field, **Not empty** those with one.
   :::

5. Leave **Active** off for now and click **Create**. A rule is created inactive unless you turn on **Active**.
6. Check the filters once more, then open the menu of the rule in the list and choose **Enable**.

:::

::screenshot{id=opencti-decay-exclusion-create alt="The Create a decay exclusion rule panel, with its warning about rules without filters, the filter selector and the Active switch turned off."}

:::warning
A rule without filters matches every indicator created or sent again from then on, so no new indicator would decay any more. The creation panel warns you about it.
:::

:::example[Keep Example CERT detection rules active]
Example CERT writes YARA and Sigma rules for the files and logs of Velvet Harbor intrusions. A rule stays valid as long as the malware does not change, so its score must not fall like the score of an IP address.

- **Name**: `Example CERT detection rules`
- **Description**: `YARA and Sigma rules written by our analysts: reviewed by hand, never expired`
- Filters: **Pattern type** is `yara` or `sigma`, and **Author** is `Example CERT`
- **Active**: off at creation, then **Enable** from the row menu once the filters are checked

YARA rules from other authors keep decaying under the built-in files and artifact rule, Sigma rules under the built-in default rule, and STIX indicators of Example CERT, such as the IP addresses of Velvet Harbor, still expire. On a Velvet Harbor YARA rule created afterwards, the **Lifecycle** button opens **Lifecycle details**, which names **Example CERT detection rules**.
:::

## How exclusion rules apply

- **No order.** Exclusion rules are not ranked like decay rules. An indicator that matches any active exclusion rule is excluded, so several rules add up as alternatives.
- **Before decay rules.** When an indicator matches both an exclusion rule and a decay rule, the exclusion rule wins.
- **Revoked or not.** An indicator is checked against exclusion rules even when its source creates it revoked.

When OpenCTI evaluates the rules depends on what happens to the indicator:

| Event | What happens |
| --- | --- |
| Creation | The indicator falls under an exclusion rule if it matches one; otherwise under a decay rule |
| Upsert: a source sends the same indicator again | An indicator moves under an exclusion rule when what the source sends now matches it, for example a label the source adds, or the creator in your filter sending it. A label added in OpenCTI does not count. An indicator already excluded stays excluded |
| Update by a user | Nothing changes: an indicator under a decay rule stays under it, even if it now matches an exclusion rule. A playbook that sends the indicator with **Send for ingestion** acts as a source: the upsert row applies |

:::only{opencti=">=7.261119"}
On upsert, the indicator moves under an exclusion rule only when the confidence level of the source allows it to update the indicator.
:::

For example, with a rule that filters on the creator of a trusted feed, an indicator first created by another source decays normally, until the trusted feed sends it too. From then on it is excluded, but its score keeps falling under its decay rule, as [What your detection tools receive](#what-your-detection-tools-receive) explains.

## What your detection tools receive

An indicator excluded at creation keeps the score its source or an analyst sets: no reaction point lowers it. An indicator that was already decaying when it moved under an exclusion rule keeps the reaction points of its decay rule: its score still falls, and it is revoked when it reaches the revoke score.

:::only{opencti=">=7.261127"}
Decay never revokes an indicator excluded at creation and computes no **Valid until** for it. A **Valid until** that its source sets still applies, and the indicator is revoked when that date passes. When a source sends the indicator again without a **Valid until** and what it sends still matches an active exclusion rule, the indicator keeps the date it has, including the one decay gave it before it moved under the rule. Only a new **Valid from** after that date removes it: the indicator then has no end date. When what the source sends matches no active exclusion rule and carries another score, the indicator gets the **Valid until** of the decay rule it would fall under. A synchronizer set to **Use perfect synchronization** replaces the date with the one it receives when it also sends a new score; with the same score, the indicator keeps its date.
:::

:::only{opencti="<7.261127"}
It still gets a **Valid until**: the one its source sets or, without one, its **Valid from** plus the lifetime of the decay rule that would otherwise apply to it. The indicator is revoked when that date passes.
:::

So an exclusion rule keeps indicators in every feed and stream that selects them until someone revokes them, their **Valid until** passes or, for an indicator that was already decaying, its decay rule revokes it. Filter those feeds on the author or the label if some consumers must not get them.

## See which rule applies to an indicator

On an indicator, the **Lifecycle** button next to its score has another color when the indicator is excluded. Click it: **Lifecycle details** shows the name of the exclusion rule and, if you can manage customization, **View rule** opens the **Decay exclusion rules** tab.

## Change, disable or delete a rule

Open the menu of a rule in the list: **Update** opens **Update a decay exclusion rule**, where you change its name, description and filters, **Disable** (or **Enable**) switches it, **Delete** removes it. None of these change indicators that are already excluded; they only affect indicators evaluated from then on.

:::only{opencti=">=7.261204"}
**Update a decay exclusion rule** saves the name, the description and the filters together when you click **Update**. When a filter of the rule names a custom field deleted since, the panel still shows it so that you can remove it: until you do, OpenCTI refuses the update, with an error that names the key of that field.
:::

## What's next

- [Age indicators with decay rules](/opencti/configure/decay/) for the indicators that should decay.
- [Indicator lifecycle](/opencti/use/analyze/indicators-lifecycle/), what analysts see on an indicator.
