---
title: Give your decision from a Teams message or an email
description: Answer the decision an agent waits for with the signed links of its Microsoft Teams card, Google Chat message or email, and what the page of a link says when it answers nothing.
doc_type: how-to
products: [xtm-one]
personas: [soc-manager, soc-analyst]
owner: docs-xtm-one
last_reviewed: 2026-11-29
no_screenshot: The page opens only from a signed link sent to one person for one open decision, which the capture cannot receive.
---

When an agent waits for your decision, its question can reach you outside XTM One. A message that cannot carry buttons that answer by themselves carries one answer link per option instead. Click the option you choose: XTM One records your answer, and the agent goes on with it. This page explains where these links come from, what the page of a link shows, and why a link can refuse to answer.

::diagram{id=xtm-one-use-decision-links}

## Where answer links come from

Answer links come in the messages that XTM One sends through an account rather than a bot:

- A Microsoft Teams chat or channel message posted through a Microsoft integration, as a person, a service account or an [agent account](/xtm-one/administer/channels/agent-accounts/). An agent sends one with its `send_decision_card` tool, for a work item that waits for a person.
- A Google Chat message sent as a person.
- An email: the links are in its text.

The Teams card shows the question, its context, the options with the recommended one highlighted, and the deadline when the decision has one. It has one button per option, "Answer with text", buttons to the objects of the question, such as a pull request or a ticket, and "Open in XTM One".

Each link is signed for one decision, one option, one recipient and the channel it was sent on. It expires at the deadline of the decision, or after 7 days without a deadline. When the decision has a deadline and the work item that waits for it is due earlier, the due date becomes the deadline of the decision, on every card. A decision without a deadline keeps its links for 7 days, whatever the due date of its work item. Once the decision is answered, XTM One replaces the Teams card with the answer, who gave it and when, in UTC. A message XTM One cannot change, such as an email, keeps its links: they then open the answer.

## Before you start

- Open the link with the XTM One account it was sent to. Without a session, XTM One asks you to sign in first, then comes back to the link.
- Answering needs the Enterprise Edition with AI switched on. While AI is off for the platform or for your group, the page shows the decision read-only, with the reason.
- The rules of the decision still apply: only the people it waits for can answer it.

## Answer with a link

Click the button or the link of the option you choose. The page opens alone, without the menus of XTM One, and records your answer at once, with no second confirmation. It shows "Recording your answer:" with the option, then "Your answer is recorded." with the **Answer given**, who answered (**Answered by**) and when (**Answered at**). The agent goes on with your answer, unless its automations are off: see [When your answer waits for its agent](#when-your-answer-waits-for-its-agent).

To answer in your own words:

:::steps
1. Click "Answer with text". The page shows the card **Waiting for your decision**: the question, its context, the options with the **Recommended** one, and the date to answer by. When the context is too long for the card, **Full context** opens the whole of it.
2. Write under **Or answer in your own words**, then click **Send answer**. You can also click an option on the card.
3. If the option asks you to confirm, click **Confirm:** and the option, or **Back**.
:::

Under the card, **Open the source** opens what the decision is about in XTM One, such as the [work item](/xtm-one/use/work-history/#read-a-work-item) or the run.

## When your answer waits for its agent

An answer given with a link to the decision of a work item is recorded even when the agent that owns the work item cannot take it yet: none of that agent's automations that take the answer is on, such as when its fleet is paused or not set up. The page of the link still says "Your answer is recorded.", but the agent does not go on yet. The **Details** of the work item then carry a dated note, under the note of your answer: "ANSWER NOT APPLIED YET: no enabled automation of the owner agent takes this item; it is applied once its fleet or its listener is enabled."

Do not answer again. Once the fleet is enabled or resumed, or such an automation is switched back on, XTM One applies your recorded answer, once. See [Run agents as a team with fleets](/xtm-one/build/fleets/#switch-its-automations-on).

## When the CTEM case moved to another version

A decision of a CTEM upgrade case is filed for the fixed version the case holds then. When the case later moves to a higher fixed version, XTM One marks each of its open decisions filed for the old version: that version no longer closes the case. An answer to it, given with a link or in XTM One, is recorded but never applied while the case holds the other version. The decision stays open: the page of the link never reaches "Your answer is recorded."

The **Details** of the work item carry your answer with the reason, such as "ANSWERED by Julien Bernard: [ticket] Ticket the upgrade now (not applied: the case was retargeted from 4.17.20 to 4.17.21 after this decision was filed for 4.17.20; cancel it and file it again for 4.17.21)". Do not answer it again: answer the decision filed for the new version instead. See [Check the version match before you decide](/xtm-one/use/ctem-cases/#check-the-version-match-before-you-decide).

## When a link answers nothing

A link answers once. The page says why it records nothing:

| Message | Meaning | What to do |
| --- | --- | --- |
| "This decision is already answered." | Someone answered it, with a link, in XTM One or elsewhere. The page shows the answer, who gave it and when: "Opening the link again changes nothing." An agent an administrator [lets answer in their place](/xtm-one/administer/audit-logs/) answers under that administrator's name | Nothing |
| "This decision is closed: nobody needs to answer it any more." | The decision was cancelled | Nothing |
| "This answer link was sent to someone else." | You are signed in with another account than the recipient's. "Your answer was not recorded." | Sign in with the account the link was sent to |
| "This answer link has expired." | The deadline or the 7 days have passed | Answer from the platform instead, or ask for the decision to be sent again |
| "This answer link is not valid." | The link is incomplete, or the decision no longer exists | Open the original message again |
| "The decision could not be loaded." | XTM One could not be reached, or it answered with an error | Check your connection, then click **Try again** |

The links are signed with the `SECRET_KEY` of the platform, which is not changed once XTM One has started: it also encrypts the credentials XTM One stores (see [Secrets and the administrator](/deploy/configure/xtm-one/#secrets-and-the-administrator)). If it changes, the links already sent become not valid, unless `DECISION_LINK_PREVIOUS_SECRETS` keeps the former value until they expire. See the [configuration reference](/reference/xtm-one/configuration/).

:::example[Julien answers a decision from Teams]
Julien Bernard, of the CTEM Operators of Grand Meridian Hotels, gets a Teams message from the CTEM loop agent. It asks whether to ticket the upgrade of the Paris data center edge gateway now, with the first option marked as recommended.

He clicks that option on his phone. XTM One asks him to sign in, then shows "Your answer is recorded." In Teams, the card now gives his option, his name and the time. When a colleague reads the same message later, it shows his answer and has no answer button left.
:::

## What's next

- [Read a work item](/xtm-one/use/work-history/#read-a-work-item) and answer its decision in XTM One.
- [Follow the decisions waiting on cases](/xtm-one/use/governance/#follow-the-decisions-waiting-on-cases).
- [Let an agent answer from a real Microsoft account](/xtm-one/administer/channels/agent-accounts/).
- [Collect tool approvals in your own chat client](/xtm-one/administer/chat-approvals/), Slack and Teams included.
