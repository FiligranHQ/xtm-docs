---
title: Set how CTEM cases are routed and ticketed
description: Choose who owns a new CTEM case, who decides its cards when the owner cannot, and where the tickets of each team open, in the configuration of the cases.
doc_type: how-to
products: [xtm-one]
personas: [admin, soc-manager]
owner: docs-xtm-one
last_reviewed: 2026-12-14
---

The configuration of :menu[CTEM > Cases] holds the settings every case follows: how cases are prioritized, routed and synced with your ticketing. Every person who sees the cases reads it, and admins edit it. Its **Response** tab sets who owns a new case, who decides when the owner cannot, and where each ticket opens.

## Before you start

- To read the configuration, you need **View CTEM cases**. To edit it, you need the admin role. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- To open tickets, [connect a Jira, ServiceNow or GitHub integration](/xtm-one/build/integrations/) to XTM One. Without one, the cases stay in XTM One.
- Set the owners of your assets and asset groups in :menu[CTEM > Inventory]: they route the cases first. See [Its owner](/xtm-one/use/ctem-asset/#its-owner).

## Open the cases configuration

:::steps
1. Go to :menu[CTEM > Cases].
2. Click **Configuration**. The page opens on the **Exposure policy** tab.
3. Click **Response** to set the routing and the tickets.

::screenshot{id=xtm-one-ctem-cases-configuration-response alt="The Response tab of the cases configuration for Hélène Marchetti: Case owner routing with one open case routed by its asset group owner and CTEM Operators as the CTEM decider, Decision routing with no fallback, and Tickets behaviors with only the Default, not configured."}
:::

**Back to Cases** returns to the list. Each tab has its own address, so a link opens the tab it names. A link to the former risk page of the organization profile opens **Validation & Risk**, and a link to its ticketing card opens **Response**.

## What each tab holds

The configuration of the cases spreads over three tabs:

- **Exposure policy** holds the owned domains, the outside lens, and the prioritization, intelligence and evidence health policies. See [Business and exposure policy](/xtm-one/use/ctem-inventory/#business-and-exposure-policy) and [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy).
- **Validation & Risk** holds the validation sample groups, the accepted risks, the risk appetite and costs, and the reference exchange rates. See [Choose where a broad case is validated](/xtm-one/use/ctem-inventory/#choose-where-a-broad-case-is-validated), [Accept a risk until a date](/xtm-one/administer/organization-profile/#accept-a-risk-until-a-date) and [Set the risk appetite and costs](/xtm-one/administer/organization-profile/#set-the-risk-appetite-and-costs).
- **Response** holds the routing of the cases and of their decision cards, and the ticket behavior of each team.

## Choose who owns a new case

The **Case owner routing** card of the **Response** tab lists the steps that give a new case its owner. The case takes the owner of the first step that finds one:

1. **Asset group owner**: the owner that most affected assets of the case share. Each asset brings the owner set on it, else the owner of its smallest owned asset group. On a tie, the owner of the most critical asset wins.
2. **Primary asset owner**: a primary asset gives no owner. This step counts only the open cases that an earlier version routed this way.
3. **Default case owner**: the team or person set on this card.
4. **CTEM decider**: the active members of the groups whose role carries **Decide on CTEM cases**. When only one such group has an active member, that group owns the case as a team. Otherwise, the oldest account among these members gets it, or the oldest active admin when no group decides.

When no step finds an owner, the case stays **Unassigned**. Each step counts the open cases it routed. The last line counts the open cases a person assigned, and those with no routed owner.

A case keeps the owner a person set or cleared. The sweep of the cases routes the other open cases again, without notifying anyone. The **History** of a case records an owner only when the sweep changes it. See [Who owns a case](/xtm-one/use/ctem-cases/#who-owns-a-case).

To set the default case owner:

:::steps
1. On **Case owner routing**, click **Edit**.
2. In **Default case owner**, type in **Search a team or a person**. Teams are listed under **Teams**, people under **People**.
3. To leave it empty, pick **None: the CTEM decider takes the case**.
4. Click **Save**.
:::

The open cases that a fallback routed move to the new owner at the next sweep of the cases. A team shows its number of members, and a person their email. Before you save one, the card can show the owner a platform engineer set in `CTEM_CASE_DEFAULT_OWNER`, marked "(from the deployment variable CTEM_CASE_DEFAULT_OWNER)". See the [configuration reference](/reference/xtm-one/configuration/).

## Choose who decides when the owner cannot

Every decision card of a case goes to its owner. The **Decision routing** card of the **Response** tab lists who gets each card, in this order:

1. **Case owner**: the owner of the case. When a team owns it, every member gets the card, and the first answer decides.
2. **Owning team deciders**: when the owner cannot decide, the members of the owning team who decide.
3. **Decision fallback**: else the person or team set on this card.
4. **CTEM Operators**: else the groups whose role carries **Decide on CTEM cases** and that have an active member.

An owner cannot decide without **Decide on CTEM cases**: the case then shows **Owner can't decide**. When the owner of a case changes, its pending cards move to the new owner. An owner an admin set stays when the routing runs again. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).

To set the decision fallback:

:::steps
1. On **Decision routing**, click **Edit**.
2. In **Decision fallback**, type in **Search a team that decides or a person**. Only the teams that decide are listed.
3. To leave it empty, pick **None: the CTEM Operators decide**.
4. Click **Save**. The next decision card follows it.
:::

A person or team that loses the right to decide is skipped.

## Choose where tickets open

The **Tickets behaviors** card of the **Response** tab sets where the ticket of a case opens and how it behaves. It holds the Default behavior, then at most one behavior per team. The table gives the **Name**, **Integration**, **Project**, **Default assignee** and **Record type** of each behavior, with a search and a CSV export.

XTM One routes each asset of a case to the behavior of the team that owns the asset. When that team has no behavior with an integration, the asset goes to the Default. A case opens one ticket per behavior, never one per asset:

- The ticket lists its affected assets by owner. Over 50 assets, it attaches them as a CSV file.
- A case with no asset takes the Default.
- The Default starts empty: its **Name** shows **Not configured** and its **Integration** reads **None: cases stay in XTM One**. Its assets open no ticket.

To add or change a behavior:

:::steps
1. On **Tickets behaviors**, click **Add a behavior**. To change a behavior, click **Edit** on its row.
2. In **Owning team**, pick the team. The teams that already have a behavior are not listed. The Default has no team.
3. In **Ticketing integration**, pick a connected Jira, ServiceNow or GitHub integration. On the Default, **Not set: cases stay in XTM One** leaves it empty.
4. In **Ticketing project**, pick or type the Jira project key or the ServiceNow assignment group, such as `SEC`. For GitHub, choose in **Files in** between **This repository**, given in **Repository** as owner/name, and **The repository the finding is on**.
5. Under **Ticket behaviour**, set how each ticket is filed and followed.
6. Under **Ticket eligibility**, choose which devices the tickets of agents list.
7. Click **Save**. The next case sync uses the behavior.
:::

On save, XTM One checks the project with the credential of the integration. A project that does not exist, or where the integration cannot create tickets, is refused on the field. A credential or network failure does not block the save.

**Ticket behaviour** holds these fields:

- **Case reopened**: **Reopen the same ticket**, the default, **Open a linked ticket**, or **Reopen nothing, note it on the case**.
- **Record type**: the Jira issue type, **Task** by default, or the ServiceNow table: `incident`, the default, `change_request` or `problem`.
- **Priority by severity**: the priority of the tickets of P1, P2 and P3 cases. By default, Highest, High and Medium in Jira, and 1, 2 and 3 in ServiceNow.
- **Labels**: the labels each ticket carries.
- **Status mapping**: **Map a status** ties a status of the ticketing system to **Open**, **In progress**, **Done** or **Cancelled**.
- **Resolution mapping**, for Jira: **Map a resolution** ties a Jira resolution to a status. Left empty, Won't Do, Cancelled, Declined and Duplicate mean cancelled.
- **Default assignee** and **Project fields by severity**, for Jira.
- **Done asks for the re-test**, on by default: a done ticket asks for the re-test of the case.
- **Due date from the SLA**, on by default: the ticket is due on the SLA of the case.
- **Lead after a breached SLA**: the business days, 0 to 30, given to a ticket opened once the SLA of its case is past. The default is 2.

**Ticket eligibility** applies to the tickets that agents open. A device left off a ticket stays on the case:

- **Devices seen within**: the number of days since an inventory source last saw the device. Left empty, there is no limit.
- **Owner account enabled**: leaves off a device whose primary user account is disabled.
- **Managed devices only**: leaves off a device the inventory reads unmanaged or personal.
- **Remediation steps required**: keeps for a person a ticket with no remediation step.

To remove the behavior of a team, click **Delete** on its row, then confirm. The cases of that team take the Default, and this cannot be undone. The Default is never deleted.

:::example[Grand Meridian Hotels routes its CTEM cases]
Hélène Marchetti, the CISO of Grand Meridian Hotels, opens the **Response** tab. The open gateway case belongs to the SOC team, the owner of the asset group Paris data center. **CTEM decider** names the group CTEM Operators, the only group that decides.

She sets the SOC team as **Default case owner**: a case on assets without an owner now goes to the SOC rather than to the CTEM Operators. She then picks herself as **Decision fallback**. A card that the SOC team cannot decide reaches her before the CTEM Operators.

The Default behavior stays empty until Grand Meridian connects its Jira. Hélène then edits it with that Jira and the project `SEC`, and maps P1 cases to Blocker in **Priority by severity**.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/): follow the cases this configuration routes.
- [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem): give the right to decide to a group.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/): set the owners of your assets and asset groups.
