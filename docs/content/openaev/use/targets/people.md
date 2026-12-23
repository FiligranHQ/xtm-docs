---
title: Organize the people your injects target
description: Create the persons who receive emails, SMS and challenges, group them in teams, sort them by organization, and choose which persons of a team a scenario reaches.
doc_type: how-to
products:
  - openaev
personas: [exercise-planner, validation-engineer]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/people/
---

The human side of a simulation needs people to reach: the front-desk employees who receive a phishing email, the crisis cell that gets a journalist's call, the SOC that must answer a manual expectation. In OpenAEV, each of them is a person, persons are grouped in teams, and an inject reaches persons through their teams; only a chained scenario can also reach the persons placed in its **Scope**. Organizations sort persons and teams by company or subsidiary. This page creates them and adds them to a scenario. Why teams and not persons is explained in [How injects reach assets and people](/openaev/use/targets/).

::diagram{id=openaev-people-model}

## Before you start

- Your role has **Access teams & persons** to see :menu[Persons] and :menu[Teams], **Manage teams & persons** to create and change them, and **Delete teams & persons** to delete them.
- :menu[Organizations] needs **Access tenant settings** to be seen and **Manage tenant settings** to be changed.

## Add the persons

:::steps
1. Open :menu[Persons] and click **Create**. The **Create a new person** panel opens.
2. Enter the **Email address**. Emails and phishing injects go there, and it identifies the person: you cannot change it later.
3. Enter the **Firstname** and **Lastname**, then choose the **Organization** and the **Country**.
4. Enter the **Phone number (mobile)** if the person must receive SMS injects, starting with a plus sign and the country code. A **Phone number (landline)** is optional.
5. Paste the **PGP public key** if the person must receive encrypted emails.
6. Add **Tags**, then click **Create**.
:::

To keep the persons in step with your directory instead of typing them, run a collector that imports them, such as Microsoft Entra or Google Workspace: see [How collectors measure what your security tools saw](/openaev/use/collectors/).

A person is a user of OpenAEV without a password: they receive injects, and sign in only if an administrator gives them access. When the email address already belongs to a user, **Create** adds that user to your persons and keeps their own details. Only a platform administrator can add an account that is not yet a member of your tenant, or one that is a platform administrator: for anyone else, OpenAEV refuses with "This account can only be added to this tenant or changed by a platform administrator." Ask a platform administrator to add that person. To change or delete a person, open the menu at the end of their line. When an update fails, the **Update the player** panel stays open with the error, so you can correct the value. A platform administrator account, the bootstrap admin's or that of a user with **Bypass (user has all rights)** in a platform role, can be updated only by a platform administrator and never deleted, and you cannot delete your own account. Deleting a person removes them from your tenant, with their teams, tags and organization there; the account itself goes only when it belongs to no other tenant. It also needs every capability the roles of their groups in the tenant give, unless you hold **Bypass (user has all rights)**: a member of **Manager** cannot delete a member of the tenant's **Admin** group. To delete several persons, check them and click **Delete** in the toolbar. OpenAEV leaves out your own account and the platform administrators; when you lack the capabilities to delete one of the others, it deletes none of them. When you check the box of the header, which selects every person of the list, it skips the persons you cannot delete and deletes the rest. **Export this list** saves the persons of the page shown as a CSV file, with their email address, first and last names, mobile phone number and tags; move through the pages, or show up to 100 persons per page, to export them all.

::screenshot{id=openaev-person-create alt="The Create a new person panel: email address, first and last name, organization, country, phone numbers, PGP public key and tags."}

## Group them in teams

:::steps
1. Open :menu[Teams] and click **Create**. The **Create a new team** panel opens.
2. Enter the **Name**: **Create** refuses a name another team of the list already has, whatever its case. Renaming a team is not checked. Add a **Description**, the **Organization** and **Tags**.
3. Click **Create**.
4. Open the menu at the end of the team's line and choose **Manage persons**.
5. Click **Add players**, select the persons, and click **Add**.
:::

In **Manage persons**, the **Options** column shows three icons for each member: an email address, a PGP key and a phone number, green when the person has one and orange when not. Check it before a simulation: a person without a phone number cannot receive SMS injects, and one without a PGP key cannot receive encrypted emails. The members are sorted by **Email address**; click the **Organization** header to sort them by the name of their organization instead, for example to review one subsidiary's front desk at a time.

The list shows each team with the number of its **Persons**. Open a team to see, on its **Overview** tab, its persons, how many scenarios and simulations it takes part in, its expectations and score, its findings and the injects it played. The findings list of a team, a person or an organization gives, in **Sources**, the injectors that found each finding, and filters on them, as the [Findings page](/openaev/use/findings/#list-the-findings) does. Its **Graph** tab draws it with its members and its organization: see [See who belongs where in the graph](#see-who-belongs-where-in-the-graph).

A team created from inside a scenario or a simulation, with **Only in this context** checked, exists there only: it does not appear in :menu[Teams], and its name only has to be unique in that scenario. Use it for a role that makes sense in one exercise, such as the fake journalists of a crisis scenario. Creating a team with **Only in this context** needs the right to change that scenario or simulation besides **Manage teams & persons**: **Manage assessment**, or **Manage+Delete** on it in **Manage grants**. A team created there without it goes to :menu[Teams] at once, and adding it to the scenario or simulation needs that same right. Deleting a team of one context needs the same right on each scenario and simulation it belongs to. See [How access works in OpenAEV](/openaev/concepts/access/).

::screenshot{id=openaev-teams-list alt="The Teams list: Crisis cell, Front desk France and Front desk Spain of Grand Meridian Hotels, with 3, 3 and 2 persons and the front-desk tag on the two front desks, among other teams such as CEO and Head of Communications."}

## Sort them by organization

An organization groups the persons and teams of one company or subsidiary, such as each hotel chain a CERT serves.

:::steps
1. Open :menu[Organizations] and click **Create**. The **Create an organization** panel opens.
2. Enter the **Name**, a **Description** and **Tags**, then click **Create**.
3. Set the organization in the **Organization** field of its persons and teams.
:::

The organization's page lists, on its **Overview** tab, its **Members**, the findings of its teams and the injects that concern it, and counts its **Teams**. An organization belongs to one tenant, and a person who belongs to several tenants has one organization in each: setting it in one tenant leaves their organization in the others unchanged. An organization sorts and filters; it does not hide anything. To keep the people, scenarios and results of two subsidiaries apart, give each its own tenant: see [Give each organization its own tenant](/openaev/administer/multi-tenancy/).

## See who belongs where in the graph

The **Graph** tab of a person, a team or an organization draws it among the people it is linked to. It sits beside the **Overview** tab of its page, and shows, with the **Explore in graph** icon of the page's header, when your role has **Access assets**.

| Page | What the graph draws around it |
| --- | --- |
| Person | The teams the person is **In team** of, the organization the person **Works for**, and the assets of category **Identity** whose **Person** is them, linked by **Identity of** |
| Team | Its members (**In team**) and its organization (**Team of**) |
| Organization | Its persons (**Works for**) and its teams (**Team of**) |

The graph first shows up to 50 neighbours of each kind; when there are more, select the node and click **Load more** to show up to 200. Persons, teams and organizations appear in it only when your role can read them.

::screenshot{id=openaev-team-graph alt="The Graph tab of the team Front desk France: the team in the center, linked by In team to Paul Garnier, Camille Roux and Julien Bernard, and by Team of to Grand Meridian Hotels."}

- Select a node to open its panel: **Open** goes to its page, and **Expand** or **Expand by relation** adds what is linked to it. Double-click a node to expand it too.
- **Explore in graph**, the graph icon of the header, opens the same person, team or organization on the full :menu[Graph] page.

The graph links people to their teams, organizations and identity assets only, not to the injects that reached them: the **Injects played** section of the **Overview** tab lists those.

:::example[Check who a front-desk team reaches before a phishing exercise]
Before the phishing exercise of Grand Meridian Hotels, the exercise planner opens the team `Front desk France` and its **Graph** tab: Paul Garnier, Camille Roux and Julien Bernard are linked to the team by **In team**, and the team to `Grand Meridian Hotels` by **Team of**. The planner double-clicks Paul Garnier: the graph adds his organization and any other team he belongs to, so the planner checks that the team holds the front-desk staff of the French hotels and no one else before adding it to the scenario.
:::

## Add a team to a scenario

An inject can only target the teams of its scenario or simulation.

:::steps
1. Open the scenario and click **Configuration** in its header. The **Scenario configuration** panel opens on its **Teams** tab.
2. Add the teams the scenario reaches.
3. Click a team to see its persons. All of them are **Enabled** when the team joins the scenario: click **Enabled** beside a person to switch it to **Disabled**, and that person no longer receives the injects of this time-based scenario.
:::

The injects of the scenario can now target these teams under **Targeted teams**, or every team of the scenario with **All teams**. Each enabled person gets their own expectations, and so does a team with at least one enabled person: a team whose persons are all disabled gets none. When the scenario is launched, its simulation copies the teams and their enabled persons as they are at that moment. Only the members of the scenario's tenant are enabled, receive its injects and get expectations: OpenAEV ignores any other account a team names, and a person deleted from the tenant leaves its teams and scenarios with it.

A chained scenario has no **Configuration** button, and disabling a person does not hold there: each action enables every member of the tenant in the teams it targets when it runs. To keep a person out of a chained scenario, add them to the deny list of its **Scope**: see [Set the targets and limits of a chained scenario](/openaev/use/attack-chaining/scope/).

:::example[Prepare the front desk for a phishing exercise]
Grand Meridian Hotels wants to know whether its front desks report a fake booking request like the one Velvet Harbor sent on 9 January 2026. The exercise planner creates:

| What | Values |
| --- | --- |
| Organization | **Name** `Grand Meridian Hotels` |
| Person | **Email address** `paul.garnier@grand-meridian.example`, **Firstname** `Paul`, **Lastname** `Garnier`, **Organization** Grand Meridian Hotels, **Country** France, **Phone number (mobile)** `+33600000001`, **Tags** `night-shift` |
| Team | **Name** `Front desk France`, **Organization** Grand Meridian Hotels, **Tags** `front-desk`, with Paul Garnier, Camille Roux and Julien Bernard |
| Team | **Name** `Front desk Spain`, **Organization** Grand Meridian Hotels, **Tags** `front-desk`, with Lucía Ortega and Javier Morales |

In the scenario `Velvet Harbor replay`, the planner adds both teams, and disables in **Front desk France** the employee on leave that week. The email inject **Fake summit booking request** targets both teams, with the manual expectation `Reported to the SOC`: each front-desk employee must report the email to the SOC within the hour.
:::

## What's next

- [How a phishing exercise works](/openaev/use/phishing/): send a lure to your teams and score who reports it.
- [Add the assets your simulations target](/openaev/use/targets/assets/): the technical side of the targets.
- [How an attack becomes injects and expectations](/openaev/concepts/injects-expectations/): how the reactions of persons are scored.
