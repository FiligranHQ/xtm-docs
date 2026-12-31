---
title: Set how CTEM cases are routed and ticketed
description: Choose who owns a new CTEM case, who decides its cards when the owner cannot, and where the tickets of each team open, in the configuration of the cases.
doc_type: how-to
products: [xtm-one]
personas: [admin, soc-manager]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

The configuration of :menu[CTEM > Cases] holds the settings every case follows: how cases are prioritized, routed and synced with your ticketing. Every person who sees the cases reads it, and admins edit it. Its **Response** tab sets who owns a new case, who decides when the owner cannot, and where each ticket opens.

## Before you start

- To read the configuration, you need a CTEM capability: **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**. To edit it, you need the admin role. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- To open tickets, [connect a Jira, ServiceNow or GitHub integration](/xtm-one/build/integrations/) to XTM One. Without one, the cases stay in XTM One.
- The routing and the tickets work in every edition. The agents that file decision cards and open tickets on their own need the Enterprise Edition. Without them, a person opens the ticket of a case with **Open a ticket**, on the case page: see [Work a case without agents](/xtm-one/use/ctem-cases/#work-a-case-without-agents).
- Set the CTEM owners of your assets and asset groups in :menu[CTEM > Inventory]: they route the cases first. The asset owner and the device user of an asset never route a case. See [Its CTEM owner](/xtm-one/use/ctem-asset/#its-ctem-owner).

## Open the cases configuration

:::steps
1. Go to :menu[CTEM > Cases].
2. Click **Configuration**. The page opens on the **Exposure policy** tab.
3. Click **Response** to set the routing and the tickets.

::screenshot{id=xtm-one-ctem-cases-configuration-response alt="The Response tab of the cases configuration for Hélène Marchetti: Case owner routing with one open case routed by the CTEM owner of its asset group and CTEM Operators as the CTEM decider, Decision routing with no fallback, and Tickets behaviors with only the Default, not configured."}
:::

**Back to Cases** returns to the list. Each tab has its own address, so a link opens the tab it names. A link to the former risk page of the organization profile opens **Validation & Risk**, and a link to its ticketing card opens **Response**. A link to the former accepted risks card, on this configuration or on that risk page, opens the **Accepted risks** page of the cases.

## What each tab holds

The configuration of the cases spreads over three tabs:

- **Exposure policy** holds the owned domains, the outside lens, and the prioritization, intelligence and evidence health policies. The prioritization policy sets the **Minimum asset criticality** of an asset, the **Minimum primary asset criticality** of the primary assets it supports, and **How the two combine**: by default, **Either one is enough**. See [Business and exposure policy](/xtm-one/use/ctem-inventory/#business-and-exposure-policy) and [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy). The age after which an asset is stale, which the cases follow too, sits with its removal age on the **Stale and removed assets** card of the inventory's **Configuration**: see [When the asset is stale](/xtm-one/use/ctem-asset/#when-the-asset-is-stale).
- **Validation & Risk** holds the validation sample groups, the risk appetite and costs, and the reference exchange rates. See [Choose where a broad case is validated](/xtm-one/use/ctem-inventory/#choose-where-a-broad-case-is-validated) and [Set the risk appetite and costs](/xtm-one/administer/organization-profile/#set-the-risk-appetite-and-costs).
- **Response** holds the routing of the cases and of their decision cards, and the ticket behavior of each team.

The accepted risks have a page of their own, **Accepted risks**, beside **Configuration** on :menu[CTEM > Cases]. See [Review the accepted risks](/xtm-one/use/ctem-cases/#review-the-accepted-risks) and [Accept a risk until a date](/xtm-one/administer/organization-profile/#accept-a-risk-until-a-date).

## Choose who owns a new case

The **Case owner routing** card of the **Response** tab lists the steps that give a new case its owner. The case takes the owner of the first step that finds one:

1. **CTEM owner of the asset group**: the CTEM owner that most affected assets of the case share. Each asset brings the CTEM owner set on it, else the CTEM owner of its smallest owned asset group, else the default case owner. The assets without a CTEM owner of their own or of a group count for the default case owner, which competes in this majority like any other owner. With no default case owner set, they do not count. On a tie, the owner of the most critical asset wins. A criticality that OpenCRQ derives from the primary assets an asset supports never counts in this tie: the level declared under it does, so a derived level never moves a case to another owner. When the most critical assets of the tied owners rank the same, this step finds no owner and the case goes to the next step. XTM One counts hosts, not names: a host the issues name twice, such as `web-01` and `web-01.example.com`, or a host on two inventory assets not yet reconciled, counts once.
2. **CTEM owner of the primary asset**: a primary asset gives no owner. This step counts only the open cases that an earlier version routed this way.
3. **Default case owner**: the team or person set on this card.
4. **CTEM decider**: the active members of the groups whose role carries **Decide on CTEM cases**. When only one such group has an active member, that group owns the case as a team. Otherwise, the oldest account among these members gets it, or the oldest active admin when no group decides. The bootstrap account of `ADMIN_EMAIL` gets it only when it is the only candidate.

When no step finds an owner, the case stays **Unassigned**. Each step counts the open cases it routed. The last line counts the open cases a person assigned, and those with no routed owner.

A case keeps the owner a person set or cleared, and the owner the CTEM owners of its assets gave it. When the CTEM owners or the default case owner change, the sweep of the cases routes again the open cases a fallback routed, without notifying anyone. A case the sweep finds no owner for keeps its owner. The **History** of a case records the sweep when it changes the owner, or the step that gives it. See [Who owns a case](/xtm-one/use/ctem-cases/#who-owns-a-case).

To set the default case owner:

:::steps
1. On **Case owner routing**, click **Edit**.
2. In **Default case owner**, type in **Search a team or a person**. Teams are listed under **Teams**, people under **People**.
3. To leave it empty, pick **None: the CTEM decider takes the case**. When a platform engineer set `CTEM_CASE_DEFAULT_OWNER`, the cases go to that owner instead, even after you save None.
4. Click **Save**.
:::

The open cases that a fallback routed move to the new owner at the next sweeps of the cases, 100 cases a sweep. A team shows its number of members, and a person their email. While no default case owner is saved, the card shows the owner a platform engineer set in `CTEM_CASE_DEFAULT_OWNER`, marked "(from the deployment variable CTEM_CASE_DEFAULT_OWNER)". See the [configuration reference](/reference/xtm-one/configuration/).

## Choose who decides when the owner cannot

Every decision card of a case goes to its owner: the remediation decision, and the cards the agents file on the case, such as a review, a validation, a production change, an accepted risk or a close without re-test. The **Decision routing** card of the **Response** tab lists who gets them, in this order:

1. **Case owner**: the owner of the case. When a team owns it, every member gets the card, and the first answer decides.
2. **Owning team deciders**: when the owner cannot decide, the members of the owning team who decide.
3. **Decision fallback**: else the person or team set on this card.
4. **CTEM Operators**: else the groups whose role carries **Decide on CTEM cases** and that have an active member.

An owner who is neither an admin nor holds **Decide on CTEM cases** cannot decide: the case then shows **Owner can't decide**. An agent that names a person on a decision card of a case does not choose who decides: the card follows this order and notes the person the agent named, as context. When the owner of a case changes, each of its pending decision cards moves to the new owner, unless it already moved in the last 30 minutes. When nobody can take a card, it stays where it is. An owner an admin set stays when the routing runs again. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).

To set the decision fallback:

:::steps
1. On **Decision routing**, click **Edit**.
2. In **Decision fallback**, type in **Search a team that decides or a person**. Only the teams that decide are listed.
3. To leave it empty, pick **None: the CTEM Operators decide**.
4. Click **Save**. The next decision cards of the cases follow it.
:::

A person or team that loses the right to decide is skipped.

## Choose where tickets open

The **Tickets behaviors** card of the **Response** tab sets where the ticket of a case opens and how it behaves. It holds the Default behavior, then at most one behavior per team. The table gives the **Name**, **Integration**, **Project**, **Default assignee** and **Record type** of each behavior, with a search and a CSV export.

XTM One routes each asset of a case to the behavior of the team that is its CTEM owner. When that team has no behavior with an integration, or a person or nobody is the CTEM owner, the asset goes to the behavior of the team that owns the case, else to the Default. A case opens one ticket per behavior, never one per asset:

- Once a team has a behavior with an integration, the ticket lists its affected assets by CTEM owner, and each asset the inventory holds links to its asset page. It lists the devices the case counts, each once: the former names of one computer make one entry, and two devices that share a name make two. Each device takes the CTEM owner of its inventory asset, never of another asset of the same name. A coverage case lists only its devices still open.
- Over 50 assets, the ticket lists the first 50, then a line such as "12 more assets, listed on the case (62 in all).", and attaches every asset as a CSV file, `affected-assets-<date>.csv`. That file holds the assets of the day the ticket opened: the current list is on the case. On GitHub, the CSV goes in a comment of the issue, "Affected assets on <date> (CSV), when this ticket was opened.", cut at the end of a row to the size of a comment. The comment then gives the number of the assets it leaves out, on the case.
- When the devices of a case cannot be read, XTM One routes, lists, opens and moves nothing for it, and the case keeps its ticket until a later sync reads them. It never takes them for a case with no asset.
- A case with no asset takes the behavior of the team that owns the case, else the Default.
- The Default starts empty: its **Name** shows **Not configured** and its **Integration** reads **None: cases stay in XTM One**. Its assets open no ticket.

An agent can move the ticket of a case to the behavior of another team: it opens the ticket there, and the former one gets a comment that points to the new one. XTM One cancels the former ticket only when it created it: otherwise, its owner closes it. An agent can also link to a case a ticket written outside XTM One, from its address or its key. The ticket gets a comment that names the case and gives its XTM One reference and, in Jira and GitHub, the label `xtm-ctem` and the labels of its behavior. Either way, the case keeps that ticket with that team, and the routing never moves it back. A ticket an agent records on a case by its key joins, at the next sync, the behavior of the case that uses its integration, and stays there too.

When an agent records a ticket by its key on a case that already has a live ticket, the case keeps following the former one. XTM One reads its status at each sync and writes nothing to it. The **History** of the case records each change of its status. Once the former ticket is done, it asks for the re-test of the assets it covers. When its owner closes it without the work done, it leaves the case. The former ticket leaves the case at once only when it is cancelled, closed by its owner, detached or no longer found, or when the agent asks to replace it. A person who links another ticket from the page of the case replaces the former one.

The ticket takes the title of its case, and the severity goes to its priority. Its text reads the same in GitHub, as Markdown, in Jira, as formatted text, and in ServiceNow, as plain text:

- A first line gives the severity, the due date when the ticket has one, and the trigger of the case, in words.
- The sections "Why", "Steps", "Affected assets", "Done when" and "Links" follow.
- When a person approved remediation steps at the Mobilize gate, they are the only instruction of the ticket. "Steps" gives the version to reach as "Target version", when the case has one, the conditions your organization sets before applying the fix, then "Remediation steps (approved at Mobilize)": the steps every option shares, then those of the option the person picked. "Done when" reads "The approved steps are done; XTM One then checks the case again." Steps that do not fit end with "The remaining steps are on the case.", and a text with no room for one step reads "The approved steps are on the case." instead.
- Steps that an agent gives and no person approved go under "Remediation steps", and "Done when" reads "The steps are done; XTM One then checks the case again."
- Without steps, "Steps" gives the fix and the conditions before applying it, and "Done when" reads "The fix is applied on every affected asset; XTM One re-tests it and closes the case."
- The ticket keeps the steps it was written with, so a later rewrite of its text never swaps in other ones.
- "Links" holds "Open the case in XTM One". This link and the links to the assets start with the `FRONTEND_URL` of the deployment: see [Public URL and reverse proxy](/deploy/configure/xtm-one/#public-url-and-reverse-proxy).
- The last line gives the XTM One reference of the case: XTM One finds the ticket by it.

In Jira and GitHub, every ticket the sync follows carries the label `xtm-ctem`, with the labels of its behavior. XTM One searches the tickets of that label for the reference their text ends with, and ServiceNow for the correlation ID that holds the reference. The labels of one case that former versions wrote, which start with `xtm-ctem-`, are taken off the tickets, open or closed, a few at each sync, while no other version of XTM One runs on the platform. Only the exact labels XTM One gave go, and a ticket a case follows gets `xtm-ctem` when it lacks it. Nothing is said on the ticket. On GitHub, a label of a case that no other issue carries is deleted from the repository.

XTM One writes the text, the title, the fields and the status of a ticket only when it created that ticket. The sync record of the case says so, from what the sync did. For a record older than that, the ticket proves it: it carries both the line of the XTM One reference and a correlation that starts with `xtm-ctem-`, a label in Jira and GitHub, or the correlation ID in ServiceNow. Any other ticket belongs to a person, such as a ticket linked from its address or its key. XTM One still reads its status at each sync, but only comments on it, once for each change:

- When its case closes, a comment says so, and that the text, the fields and the status of the ticket are left to its owner.
- When its case opens again, or a re-test fails after the ticket is done, a comment gives the reason. The ticket keeps its status.
- When an agent brings new approved steps, one comment gives them, with the affected assets routed to the team of the ticket. A long list ends with the number of the other assets, listed on the case, and no CSV file is attached.

An open ticket that XTM One created follows its open case: its text, title, priority, due date and mapped Jira fields change with the case at the next syncs. A field or a title a person set stays as they set it. In a text a person edited, XTM One replaces on a ticket of one case only the parts still as it wrote them: the severity and due date line, the title under "Why" and the affected assets. An open ticket that XTM One created in the former layout is rewritten once in this one at its next sync. When an agent brings new approved steps, XTM One rewrites the "Steps" of an open ticket it created, in Jira, ServiceNow and GitHub. On a shared ticket, it rewrites the section of that case alone. XTM One never replaces the words of a person, so it keeps the text of a ticket it created as it is when:

- It was edited by hand since XTM One wrote it.
- It holds lines or steps the new text would drop.
- The description of this ticketing system cannot be read.
- Its fix, its version or its steps are not the ones of the case.
- It lists steps nobody approved.

One comment then says "XTM One left the description of this ticket as it is:" with the reason, names the case and gives its steps. While the text of a ticket no longer says what its case says, the ticket of the case page shows **Description outdated**, with the reason: a text XTM One does not replace, an update left to an upcoming sync, a text the ticketing system refused, or a case that lists no affected asset now, whose assets stay on the ticket as they are. A ticket that is no longer open gets no steps. When the ticketing system refuses them, the case shows **Sync error**, and the next sync hands them over again.

Several open cases can follow one ticket, when a person relinks them to the same key or an agent records the same ticket on each. XTM One then writes one text for all of them, whichever case syncs it:

- The title is the title of the oldest case, followed by "(and 2 more CTEM cases)" for three cases.
- The text opens with "This ticket covers 3 XTM One CTEM cases, one section each. Each case closes on its own re-test; closing this ticket reaches every case below." Each case then has its own section, "Case:" and its title linked to its page, with its own "Why", "Steps", "Done when" and "Links". The "Steps" of each case list its approved steps, in the room the cases share. Its conditions before the fix and its affected assets stay on the page of each case.
- The priority, the due date, the Jira fields and the labels are those of the most severe case.
- Past the description limit of the ticketing system, whole sections go, the last first. Their headings stay with the link to their case, and the line "The sections left out are on the page of each case." says so. A cut title always keeps its "(and 2 more CTEM cases)".

XTM One reads a shared ticket once per sync cycle and writes that read to every open case that follows it. A read that fails shows on each of these cases.

A case resolved or closed as an accepted risk leaves a shared ticket instead of closing it: the ticket keeps its status, and a comment says which case no longer follows it and which ones still do. The text is then written again for the cases left, and a case left alone gets its own text back. An agent can take one case off the ticket the same way, by detaching the ticket from that case. A shared ticket that its owner closes without the work done leaves every case that follows it, each at its next sync. In Jira, an issue that is already in the status a case asks for takes no transition, so a second case never fails on the same move.

To add or change a behavior:

:::steps
1. On **Tickets behaviors**, click **Add a behavior**. To change a behavior, click **Edit** on its row.
2. In **Owning team**, pick the team. The teams that already have a behavior are not listed. The Default has no team.
3. In **Ticketing integration**, pick a connected Jira, ServiceNow or GitHub integration. On the Default, **Not set: cases stay in XTM One** leaves it empty.
4. In **Ticketing project**, pick or type the Jira project key or the ServiceNow assignment group, such as `SEC`. For GitHub, choose in **Files in** between **This repository**, given in **Repository** as owner/name, and **The repository the finding is on**.
5. Under **Ticket behaviour**, set how each ticket is filed and followed.
6. Under **Ticket eligibility**, choose which devices the tickets of agents list. :ee[]
7. Click **Save**. The next case sync uses the behavior.
:::

On save, XTM One checks the project with the credential of the integration. A project that does not exist, or where the integration cannot create tickets, is refused on the field. A credential or network failure does not block the save.

**Ticket behaviour** holds these fields:

- **Case reopened**: **Reopen the same ticket**, the default, **Open a linked ticket**, or **Reopen nothing, note it on the case**. On a ticket XTM One did not create, **Reopen the same ticket** only adds a comment. **Open a linked ticket** always opens a ticket that XTM One creates, with the steps the former one was written with.
- **Record type**: the Jira issue type, **Task** by default, or the ServiceNow table: `incident`, the default, `change_request` or `problem`.
- **Priority for P1 cases**, **Priority for P2 cases** and **Priority for P3 cases**: the priority of the tickets of each severity. By default, Highest, High and Medium in Jira, and 1, 2 and 3 in ServiceNow. GitHub issues carry no priority. A case with no severity from the CTEM loop takes the severity of the priority its page shows: P1 for **Critical**, P2 for **High**, P3 for **Medium** and **Low**. Its ticket then gives the severity followed by "(default policy)".
- **Labels**: the labels each ticket carries.
- **Status mapping**: **Map a status** ties a status of the ticketing system to **Open**, **In progress**, **Done** or **Cancelled**.
- **Resolution mapping**, for Jira: **Map a resolution** ties a Jira resolution to a status. Left empty, Won't Do, Cancelled, Declined and Duplicate mean cancelled.
- **Default assignee** and **Project fields by severity**, for Jira.
- **Done asks for the re-test**, on by default: a done ticket asks for the re-test of the case.
- **Due date from the SLA**, on by default: the ticket is due on the SLA of the case.
- **Lead after a breached SLA**: the business days, 0 to 30, given to a ticket opened once the SLA of its case is past. The default is 2.

The SLA only sets the due date of the ticket: a due date that passes asks nobody for a decision. While a case waits on its tickets, the CTEM loop asks its owner only on a new fact: a ticket closed, reopened or cancelled, an exposure that grows, a new exploitation, or a re-test that failed after the ticket closed. A ticket left unchanged for 7 days while the exposure is not reduced brings one decision at most, and the answer to keep waiting asks again 7 days later.

**Ticket eligibility** applies to the tickets that agents open, so it changes nothing without a license. A device left off a ticket stays on the case:

- **Devices seen within**: the number of days since an inventory source last saw the device. Left empty, there is no limit.
- **Owner account enabled**: leaves off a device whose person has only inactive or disabled identities in the inventory. XTM One takes its device user, else its asset owner, and looks for the identities of that name. A device with no such identity stays on.
- **Managed devices only**: leaves off a device the inventory reads unmanaged or personal.
- **Remediation steps required**: keeps for a person a ticket with no remediation step.

To remove the behavior of a team, click **Delete** on its row, then confirm. The cases of that team take the Default, and this cannot be undone. The Default is never deleted.

:::example[Grand Meridian Hotels routes its CTEM cases]
Hélène Marchetti, the CISO of Grand Meridian Hotels, opens the **Response** tab. The open gateway case belongs to the SOC team, the CTEM owner of the asset group Paris data center. **CTEM decider** names the group CTEM Operators, the only group that decides.

She sets the SOC team as **Default case owner**: a case on assets without a CTEM owner now goes to the SOC rather than to the CTEM Operators. She then picks herself as **Decision fallback**. A card that the SOC team cannot decide reaches her before the CTEM Operators.

The Default behavior stays empty until Grand Meridian connects its Jira. Hélène then edits it with that Jira and the project `SEC`, and types Blocker in **Priority for P1 cases**.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/): follow the cases this configuration routes.
- [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem): give the right to decide to a group.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/): set the CTEM owners of your assets and asset groups.
