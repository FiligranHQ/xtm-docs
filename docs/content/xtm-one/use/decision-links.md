---
title: Give your decision from a Teams message or an email
description: Answer the decision an agent waits for with the signed links of its Microsoft Teams card, Google Chat message or email, and what the page of a link says when it answers nothing.
doc_type: how-to
products: [xtm-one]
edition: ee
ee_adds: "An agent asks you in Teams, Google Chat or an email, and goes on with its work once you click your answer."
personas: [soc-manager, soc-analyst]
owner: docs-xtm-one
last_reviewed: 2026-12-30
no_screenshot: The page opens only from a signed link sent to one person for one open decision, which the capture cannot receive.
---

When an agent waits for your decision, its question can reach you outside XTM One. A message that cannot carry buttons that answer by themselves carries one answer link per option instead. Click the option you choose: XTM One records your answer, and the agent goes on with it. This page explains where these links come from, what the page of a link shows, and why a link can refuse to answer.

::diagram{id=xtm-one-use-decision-links}

## Where answer links come from

Answer links come in the messages that XTM One sends through an account rather than a bot:

- A Microsoft Teams chat or channel message posted through a Microsoft integration, as a person, a service account or an [agent account](/xtm-one/administer/channels/agent-accounts/). An agent sends one with its `send_decision_card` tool, for a work item that waits for a person.
- A Google Chat message sent as a person.
- An email: the links are in its text.

The Teams card shows the question, its context, the options with the recommended one highlighted, and the deadline when the decision has one. A question about a fact only you know, such as whether you sent a notice or which version a device runs, recommends no option. The card has one button per option, "Answer with text", buttons to the objects of the question, such as a pull request or a ticket, and "Open in XTM One".

Under an option, a line can say what choosing it does. On the remediation decision of a CTEM case, that line also gives the steps of the fix the agent wrote, after "how:", or after "pre-approved runbook" for a pre-approved one. Read there who applies the fix, and whether it needs a ticket, before you choose. The recommended option is always the agent's choice. On a validation decision, a failed or unread OpenAEV health check opens the context with that check: it never moves the recommendation.

Each link is signed for one decision, one option, one recipient and the channel it was sent on. It expires at the deadline of the decision, or after 7 days without a deadline. When the decision has a deadline and the work item that waits for it is due earlier, the due date becomes the deadline of the decision, on every card. A decision without a deadline keeps its links for 7 days, whatever the due date of its work item.

A decision of a CTEM case is due at the deadline of the case, unless it was filed with an earlier date. When the deadline of the case moves, its open decisions follow it: their due date, and their deadline when they have one. The **Details** of the work item then carry a dated note that starts with "Due date moved from" and ends with "it follows the deadline of the case." A due date that a person set never moves. A link already sent keeps the expiry it was sent with.

Once the decision is answered, XTM One replaces the Teams card with the answer, who gave it and when. A message XTM One cannot change, such as an email, keeps its links: they then open the answer.

The Teams card writes the deadline, and the time of the answer, in the time zone of the recipient's [profile](/xtm-one/use/profile/#your-account), such as "2026-12-29 18:00 (Europe/Paris)". When the profile sets no time zone, or one XTM One does not know, they read in UTC, such as "2026-12-29 17:00 UTC".

## Before you start

- Open the link with the XTM One account it was sent to. Without a session, XTM One asks you to sign in first, then comes back to the link.
- An answer that starts or resumes an agent needs the Enterprise Edition, with AI on for the platform and for your group. Otherwise, the page shows the decision read-only, with the reason, such as "Answering this starts an agent, and AI is disabled for your group. Ask an administrator if you need it."
- A decision that only records your choice takes your answer all the same: a work item no agent owns and, while AI is off on the whole platform or without the license, a decision of a CTEM case. See [When your answer waits for its agent](#when-your-answer-waits-for-its-agent).
- In XTM One, you can end a read-only decision with **Dismiss decision**, under **Waiting for me**: see [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person).
- The rules of the decision still apply: only the people it waits for can answer it.

## Answer with a link

Click the button or the link of the option you choose. The page opens alone, without the menus of XTM One, and shows the card of that option only. Most options are recorded at once, with no second confirmation. The page shows "Recording your answer:" with the option, then "Your answer is recorded." with the **Answer given**, who answered (**Answered by**) and when (**Answered at**). The agent goes on with your answer, unless it cannot run: see [When your answer waits for its agent](#when-your-answer-waits-for-its-agent).

Two kinds of options send nothing until you confirm them. The page of their link opens on the option's panel instead:

- An option that asks you to confirm shows "The agent acts on this answer as soon as it is sent, and it cannot be changed afterwards." Click **Confirm:** and the option, or **Back**.
- An option answered by a value you type, such as the version you read on a device, shows a required field. The decision words its label, else it reads "Type the value for" followed by the option. **Confirm:** stays unavailable until you type the value.

Some options record your answer and keep the work item waiting on purpose, such as routing the repair of a failed simulation step to its owner until the repair is done. The page then says "Your answer is recorded; the work item keeps waiting." with the **Answer given**.

When a CTEM case changed after its card was filed, the page shows the warning **Answer recorded, not applied yet** instead, and says why. See [When the CTEM case moved to another version](#when-the-ctem-case-moved-to-another-version) and [When a signal joined the CTEM case after the question](#when-a-signal-joined-the-ctem-case-after-the-question).

A CTEM case can merge into another one while its decision is still open. Your answer to that decision then goes to the history of the open case that took it, in your name, and its CTEM loop reads it. The answer accepts no risk and closes nothing by itself: the card was about the merged case only. When that decision ends without an answer instead, the case that took it stops waiting on it, and returns to **Analyzing** when no other decision of it is open.

To answer in your own words:

:::steps
1. Click "Answer with text". The page shows the card **Waiting for your decision**: the question, its context, the options with the **Recommended** one, and the date to answer by. The context keeps its lists, indentation and code blocks. When it is too long for the card, **Full context** opens the whole of it.
2. Write under **Or answer in your own words**, then click **Send answer**. You can also click an option on the card.
3. If the option asks you to confirm, click **Confirm:** and the option, or **Back**. An option answered by a value you type first opens its required field: **Confirm:** stays unavailable until you type the value.
:::

When the decision approves rules that an agent drafted, such as detection rules, the card shows them under the context, in **Drafted rules**. Each rule shows its title, else **Drafted rule**, its technique and its language, then its text with its indentation kept. A long rule scrolls inside its frame. **Copy** copies the text, then reads **Copied**. **Download** saves it in a file named after the title and the language, such as `encoded-powershell-launch-kql.kql`, or `.yml` for a Sigma rule. The context names each of these rules in one line ending with "shown as an artifact on this card." instead of repeating its text.

When XTM One refuses an answer for a rule of the decision, such as a missing value, the card stays on the page and says why in red, such as "This answer needs the value typed in the text field: type it, then send again." or "Your answer was not recorded. Try again." Correct it if needed, then send it again or click the option again. An answer refused because the agent cannot run, without AI or without the Enterprise Edition, also stays on the card with its reason. An example is "Answering this starts an agent, and AI is disabled on this platform. You can answer once an administrator enables AI." Any other refusal of access replaces the card with a message of [When a link answers nothing](#when-a-link-answers-nothing) instead. There, "This answer link was sent to someone else." can also mean that XTM One does not let your account answer. "This answer link is not valid." can also mean that the decision is not one you may answer.

Under the card, **Open the source** opens what the decision is about in XTM One, such as the [work item](/xtm-one/use/work-history/#read-a-work-item) or the run.

## When your answer waits for its agent

XTM One applies an answer given with a link even when no automation of the agent that owns the work item takes it. Its fleet may be paused or not set up, for instance. XTM One then starts a run of that agent to apply your answer, acting as you. That run gets the tools to claim, read, note and complete this one work item, even when the agent holds no work item tool of its own. The **Details** of the work item carry a dated note under the note of your answer: it starts with "ANSWER SENT to" and the agent's name, and ends with the attempt, such as "(attempt 1 of 3)". Once the run completes the item, the result of the item keeps what the run answered too.

That run acts as you, but you did not start it: like a run of a work item inbox, it counts against the agentic quota of the agent's owner, not yours. When an administrator charged the agent, or its fleet, to another person with **Also move the quota of runs nobody starts** on, it counts against that person's quota. A built-in agent, or an agent without an owner, counts it against yours. See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).

XTM One starts 3 such runs at most for one answer. It starts no further run when the 3 runs did not complete the item, or when the case records a change applied by a run for this decision while the item is still open. The note then starts with "ANSWER NEEDS A CHECK:": check whether the change was made, so that it is never made twice, then complete the item or hand it to another agent.

Your answer waits only while the agent cannot run, or cannot be given the tools of that run:

- the agent is disabled;
- the account that owns it is deactivated, a company-managed agent excepted;
- the agent's tool deny list, set through the API, holds a tool that claims, reads or completes a work item;
- the agent is a personal agent and the work item is company-managed: a personal agent may only read it.

The page of the link still says "Your answer is recorded.", but the agent does not go on yet. Under it, the page says why, such as "Analyst is disabled. Your answer is applied once it is enabled or the work item goes to another agent." The dated note then starts with "ANSWER NOT APPLIED YET:", followed by why the agent cannot run. An answer given on the decision card in XTM One gets the warning **Answer recorded, not applied yet** instead, with the same reason.

While AI is off on the whole platform, or without the Enterprise Edition, XTM One starts no run at all. A decision of a CTEM case still takes your answer: the case records your choice at once. The page says "Your answer is recorded." and, under it, "Once AI is available on this platform, Analyst goes on with your answer." In XTM One, the decision card says **Answer recorded** with the same line. Once AI is back, XTM One hands each of these answers to its agent, once.

Do not answer again. XTM One applies your recorded answer, once, as soon as the agent can take it: the agent is enabled, its owner's account is reactivated, those tools leave its deny list, or the work item is handed to another agent (a company-managed agent for a company-managed item). See [Run agents as a team with fleets](/xtm-one/build/fleets/#switch-its-automations-on).

## When your answer accepts the risk of a CTEM case

The remediation decision of a CTEM case can offer to accept the risk instead of fixing it, and some decisions ask only whether to accept it. When you choose to accept with a link, XTM One accepts the risk on the case as **Accept risk** on the case page does. The case moves to **Accepted risk**, keeps its owner or makes you its owner, and returns to **New** on the expiry date, if the risk has one. On a case already in **Accepted risk**, your accept replaces its reason and expiry date. See [Accept the risk](/xtm-one/use/ctem-cases/#accept-the-risk).

A card that offers to accept the risk lists what accepting covers, the devices a check of the case proved exposed included. Your accept covers what the card listed, never more. When a check proved another device of the case exposed after the card was filed, the case does not move to **Accepted risk**. The part you accepted holds until its end date, the case stays open on the devices left out, and it returns to **Analyzing** when no other decision waits for a person. Those devices then need a decision of their own.

The risk you accept is listed under :menu[CTEM > Cases], on the **Accepted risks** page, in your name: see [Review the accepted risks](/xtm-one/use/ctem-cases/#review-the-accepted-risks). The case resolves by itself once everything the acceptance covers is proven fixed.

On a decision that asks only whether to accept the risk, the option that carries an end date accepts it, whatever its words. Its end date can also be "no end date". No other option of that card accepts the risk, such as an option that closes the case. On an older card whose options carry no end date, the words of the option still decide.

Your own words, sent from "Answer with text" without an option, accept the risk at once when they say so, such as "We accept the risk" or "This is acceptable". A refusal, a question or a condition in them, such as "We do not accept the risk" or "Accept the risk if it stays internal", accepts nothing at once: the CTEM loop reads them instead.

A link asks for neither a reason nor an expiry date, so XTM One takes them from your answer:

- The reason is the words you typed, else the reason the card proposes, else the label of the option. A decision that asks only whether to accept the risk proposes its context as the reason. The text under the label of the option says what the option does: it is never the reason. On any other decision, such as a mobilization decision, the label is never the reason either: without your words or a proposed reason, the reason says that you gave none.
- The expiry date is the end date the option carries, at the end of that day in UTC. An option that says the risk has no end date accepts it without one: the case then never returns to **New** by itself.
- An option that carries no end date sets the end of the day, in UTC, as many days ahead as it names, such as "Accept the risk for 30 days". No number of days is too many. Without a number, it is 90 days ahead.

The decisions of a CTEM case that do not ask only about the risk, such as the remediation decision, date their accept options too. An option that accepts the risk gets its end date when the card is filed or rewritten. The date falls as many days after the filing as the option names, else 90 days after. A rewritten card keeps the earlier date of the option while that date is still to come. Unless its label or the text under it already gives the date, that text then opens with "Risk accepted until 2027-03-29." or "Risk accepted with no end date." The date you read is the date XTM One stores.

An end date that has passed accepts nothing. The page of the link then says "The end date on this decision has passed, so nothing was accepted. Open the source and pick a new end date." In XTM One, the decision card asks the date in **Expires on**: the field opens empty, with "The end date on this decision has passed. Pick a new one."

Only a person accepts a risk: an agent that answers in an administrator's place records the answer, never the accepted risk.

An option that names the risk, such as "Accept the risk for 30 days", accepts it on any other decision of the case too, such as a mobilization decision. There, an option that only says "Accept" accepts what the card proposes, such as a close or a change, never the risk. Your own words accept the risk there only when they name it, such as "We accept the risk".

Your own words that XTM One does not read as an accept go to the CTEM loop. When no other decision or evidence request of the case waits for a person, the case returns to **Analyzing**. The loop's agent then reads your words by their meaning, whatever their spelling, phrasing or language, and applies the decision they give, once. When they accept the risk, the case moves to **Accepted risk** in your name, with your words as the reason. An evidence request that an agent reads, or that no connected source can read, waits for no person.

The first time XTM One starts on a version that brings a new repair of these answers, it applies, once, the accepted risks answered earlier that their case never recorded. It returns to **Analyzing** an open case that still waits though all of its decisions are answered. It also has the CTEM loop read again an answer a person gave in their own words in the last 30 days, when it is the newest answer of an open case. The loop applies the decision those words give, once, without asking the person again. It also corrects the reason of a risk accepted earlier on a decision that asks only whether to accept it. When that reason is the label of the option or the text under it, the case takes the reason its card proposed. A note on the case then says "Accepted reason corrected: the card's proposed reason replaces the option text recorded at the accept.", followed by that reason. Later restarts, and upgrades that bring no new repair, run none of this.

## When your answer closes a CTEM case

A close you choose on a decision of a CTEM case is your decision, whichever decision of the case asked it: a validation, a remediation, an evidence request or any other card the CTEM loop filed for the case. When you choose an option that closes the case, such as "Close as not relevant now" or "Not relevant, close the case", the CTEM loop's agent can close it as resolved, not relevant, in your name. Your answer stands for the re-test or the scoping proof that an agent's own close would need. The evidence of the close, in the case history, adds that the agent set it on your behalf, and names your decision.

An option counts as the close only when it closes the case now:

- An option that puts the close off or sets a condition, such as "Keep it open until patched, then close as not exposed", closes nothing now.
- An option that refuses the close, such as "Do not close", and the close of something else, such as "Close port 443" or "Close the ticket", are not the close of the case.
- On the gates of the CTEM loop and on its evidence requests, another option you chose leaves an agent's close to its own evidence. On any other decision of the case, the agent cannot close the case from another option you chose: XTM One refuses that close and names the option you answered.

A close option you chose counts for a close as not relevant only. When a close as fixed, or a move to **Mitigated, watching**, waits for a passing re-test, your option does not stand for it. Your own words, sent from "Answer with text" and read by the agent, can.

## When the CTEM case moved to another version

A decision of a CTEM upgrade case is filed for the fixed version the case holds then. When the case later moves to a higher fixed version, XTM One marks each of its open decisions filed for the old version: that version no longer closes the case. An answer to it, given with a link or in XTM One, is recorded but never applied while the case holds the other version. The decision stays open. The page of the link shows a warning, **Answer recorded, not applied yet**, and says "The version to install changed after this card was filed, so this answer is not applied." In XTM One, the decision card gives the same warning.

Opening "Answer with text" of that decision again shows your answer, who gave it and when, and the same reason, instead of the options. Opening an option link again sends that answer again: XTM One does not record the same answer twice, and the page shows the warning again.

While AI is off on the whole platform, or without the Enterprise Edition, no agent can check the case again. The warning then adds "No agent can check the case again while AI is not available on this platform. To finish it yourself, choose Dismiss as not relevant or another action on the case page." The decision stays in your waiting lists until you do. See [Work a case without agents](/xtm-one/use/ctem-cases/#work-a-case-without-agents).

The **Details** of the work item carry your answer with the reason, such as "ANSWERED by Julien Bernard: [ticket] Ticket the upgrade now (not applied: the case was retargeted from 4.17.20 to 4.17.21 after this decision was filed for 4.17.20; cancel it and file it again for 4.17.21)". Do not answer it again: answer the decision filed for the new version instead. See [Check the version match before you decide](/xtm-one/use/ctem-cases/#check-the-version-match-before-you-decide).

## When a signal joined the CTEM case after the question

A decision of a CTEM case counts the signals the case held when it was filed. When a confirmed signal joins the case while it waits for a decision or is analyzed, XTM One marks each open decision of the case filed earlier. A signal that joins while the run that files the decision goes on marks that decision too. The **Details** of the work item carry a dated note that names the signal: "A close answered on it is recorded, not applied; the case runs again to file it anew naming the joined signal."

An answer that closes the case, such as reject and close, not relevant, accept the risk or resolve, is then recorded but not applied. The decision stays open. The page of the link shows a warning, **Answer recorded, not applied yet**, with how many signals joined, such as "1 new signal joined the case after this card was filed, so this answer is not applied. The case is being checked again." In XTM One, the decision card gives the same warning. Opening "Answer with text" of that decision again shows your answer, who gave it and when, and that reason, instead of the options. Do not answer it again.

While AI is off on the whole platform, or without the Enterprise Edition, the case is not checked again. The warning then ends with "No agent can check the case again while AI is not available on this platform. To finish it yourself, choose Dismiss as not relevant or another action on the case page." See [Work a case without agents](/xtm-one/use/ctem-cases/#work-a-case-without-agents).

The note of your answer ends with "not applied:", the signals that joined, and "the case is analysed again. A not-relevant close then applies when nothing changed, else the decision is filed anew naming them". The case returns to **Analyzing**, and the CTEM loop checks it again with the signals that joined. Any other answer, such as an approval, applies as usual.

When you chose to close the case as not relevant, XTM One applies your answer by itself, in your name, if the new check finds that nothing changed:

- the check counts every signal that joined, and the relevance score stays under the bar;
- the signals bring no new advisory, package or version, asset, file, branch, exploitation report or CVE, and no exposure was proven since.

What the check cannot read counts as a change. The case history then says "Recorded answer applied by the platform:", who chose which option and when, and the score of the check under the bar. XTM One never applies this way an accepted risk, a resolve, your own words, or an answer an agent gave in your place.

Otherwise, the decision is cancelled and the CTEM loop files it again, naming the signals that joined: answer that one. Its context starts with "Previous answer:", your option, who gave it, and "not applied:", then how many signals joined. After "What changed:", it names up to 3 changes, and counts the others. A close held before XTM One applied held closes this way never applies by itself: answer its card again.

## When your close asks for another scope

The decision that asks where to run the validation of a CTEM case can offer to close the case. On a case of 50 assets or fewer, the card also offers "Run on another scope" and "Run on the sample", each while it has room for another option. "Run on the sample" needs a group of **Validation sample groups** that the inventory knows, for a platform the case's assets run, with a member whose OpenAEV executor is active. When you choose to close with words that ask for another scope, XTM One records your answer but does not apply it. Words such as "sample", "scope", "other hosts" or "run it on" ask for another scope.

The case stays open and keeps its threat package. The page of the link shows a warning, **Answer recorded, not applied yet**, and says "The case is not closed: your words ask for another scope. Pick the new scope, or send the same answer again to confirm it." The card keeps its options. The note of your answer in the **Details** ends with "not applied: the answer closes the case but its words ask for another scope; choose 'Run on another scope', or answer the same close again to confirm it". To run elsewhere, choose "Run on another scope" and type the assets, the group or the sample to run on. To close the case anyway, choose the same close option again. See [Choose where a broad case is validated](/xtm-one/use/ctem-inventory/#choose-where-a-broad-case-is-validated).

## When a link answers nothing

A link answers once. The page says why it records nothing:

| Message | Meaning | What to do |
| --- | --- | --- |
| "This decision is already answered." | Someone answered it, with a link, in XTM One or elsewhere. The page shows the answer, who gave it and when: "Opening the link again changes nothing." An agent an administrator [lets answer in their place](/xtm-one/administer/audit-logs/) answers under that administrator's name | Nothing |
| "This decision is closed: nobody needs to answer it any more." | The decision was cancelled. XTM One can also cancel the open remediation decision of a CTEM case when other cases of the same fix merge into it, and the CTEM loop then files a new one for the merged case | Nothing. After a merge, answer the new decision of the case |
| "This answer link was sent to someone else." | You are signed in with another account than the recipient's. "Your answer was not recorded." | Sign in with the account the link was sent to |
| "This answer link has expired." | The deadline or the 7 days have passed | Answer from the platform instead, or ask for the decision to be sent again |
| "This answer link is not valid." | The link is incomplete, or the decision no longer exists | Open the original message again |
| "The decision could not be loaded." | XTM One could not be reached when the page opened the link | Check your connection, then click **Try again** |

The links are signed with the `SECRET_KEY` of the platform, which is not changed once XTM One has started: it also encrypts the credentials XTM One stores (see [Secrets and the administrator](/deploy/configure/xtm-one/#secrets-and-the-administrator)). If it changes, every link already sent reads "This answer link is not valid.": XTM One accepts no link signed with a former value. Answer those decisions from the platform instead.

:::example[Julien answers a decision from Teams]
Julien Bernard, of the CTEM Operators of Grand Meridian Hotels, gets a Teams message from the CTEM loop agent. It asks whether to ticket the upgrade of the Paris data center edge gateway now, with the first option marked as recommended.

He clicks that option on his phone. XTM One asks him to sign in, then shows "Your answer is recorded." In Teams, the card now gives his option, his name and the time, in the Europe/Paris time zone of his profile. When a colleague reads the same message later, it shows his answer and has no answer button left.
:::

## What's next

- [Read a work item](/xtm-one/use/work-history/#read-a-work-item) and answer its decision in XTM One.
- [Follow the decisions waiting on cases](/xtm-one/use/governance/#follow-the-decisions-waiting-on-cases).
- [Let an agent answer from a real Microsoft account](/xtm-one/administer/channels/agent-accounts/).
- [Collect tool approvals in your own chat client](/xtm-one/administer/chat-approvals/), Slack and Teams included.
