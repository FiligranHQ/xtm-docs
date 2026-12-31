---
title: Build dashboards of your validation results
description: Create a custom dashboard of your OpenAEV results, scope it to a scenario or a simulation, filter it by period, and make it the dashboard of Home or of the Statistics tab.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, soc-manager]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/dashboards/custom-dashboards/custom-dashboards/
---

The home dashboard shows your whole platform. A custom dashboard shows what matters to one audience: the detection rate of the SOC against one threat, the trend of a scenario run every week, a summary for the CISO. You build it from widgets, give it parameters so that it can follow any scenario or simulation, and choose where it opens: on :menu[Home], or in the **Statistics** tab of every scenario and simulation. This page creates the dashboard and decides where it shows; the widgets themselves are in [Create the widgets of a dashboard](/openaev/use/dashboards/widgets/).

::diagram{id=openaev-dashboards-defaults}

## Before you start

- Your role has **Access dashboards** to see the **Custom dashboards** of :menu[Dashboards], **Manage dashboards** to create dashboards, change them and add widgets, and **Delete dashboards** to delete them.
- To choose the dashboards every user gets by default, your role also needs **Manage tenant settings**.

## Create a dashboard

:::steps
1. Open :menu[Dashboards], on its **Custom dashboards** tab, and click **Create**. The **Create a custom dashboard** panel opens on its **General** tab.
2. Enter the **Name** and a **Description** that says who the dashboard is for.
3. To make the dashboard follow a scenario or a simulation, open the **Parameters** tab, click **Add**, and choose the **Parameter Type**: **scenario** or **simulation**. Give it a **Parameter Name**, the label the selector will show above the widgets.
4. Click **Create**. The dashboard opens, empty.
5. Click **Create** in the dashboard's header to add its first widget: see [Create the widgets of a dashboard](/openaev/use/dashboards/widgets/).
:::

::screenshot{id=openaev-dashboards-create-parameters alt="The Parameters tab of the Create a custom dashboard panel, with one parameter named Weekly run of the type simulation, and the Cancel and Create buttons."}

Drag a widget to move it, and drag its bottom right corner to resize it. The layout is saved as you go, for every user of the dashboard. Only the dashboard's own page can be arranged: on :menu[Home] and in the **Statistics** tab, it is read-only.

## Filter by period and by scenario

The top of a dashboard holds its filters:

- **Time range** applies to every widget that follows the dashboard: **Last 3 months** by default, from **Last 24 hours** to **All time**. **Custom range** adds a **Start date** and an **End date**. In a simulation's **Statistics** tab, no **Time range** shows: the widgets that follow the dashboard take **All time**.
- Each parameter adds a selector, named after it, with the scenarios or simulations to choose from. The widgets that use the parameter are computed for the one you pick.

A widget can also keep its own period instead of the dashboard's: see [Create the widgets of a dashboard](/openaev/use/dashboards/widgets/).

Click a bar, a slice, a cell or a number to open the list of what it counts, such as the expectations, findings or simulations behind it.

## Read the resilience gauges

A **Resilience Gauge** widget, such as the **Prevention**, **Detection**, **Logging** and **Vulnerability** gauges of the **Platform default** home dashboard (and **Human Response** when the period holds human expectations), sorts the expectations of its series by result. The **Logging** gauge always shows, between **Detection** and **Vulnerability**. While the period holds no Logging expectation, it shows greyed out under a **Sample** chip, like any gauge without data: OpenAEV creates a Logging expectation only when a collector of your security platforms can answer it (see [How expectations score an inject](/openaev/use/expectations/)). Its ring shows one arc per result: **Success** in green, **Failed** in red and **Pending** in grey. A score above zero but below the expected one counts as **Failed** here, where the **Results** gauges of a simulation can show it as **Partial**. The legend under the ring lists **Pending** only when there are some.

- The number in the middle, **Resilience**, is the share of successes among every expectation of the gauge, pending ones included. It matches the green arc.
- An expectation without a score counts as **Pending**. That includes a detection or prevention whose payload provably never ran on its target, or started too late for a security platform to report on it: OpenAEV closes it as untested instead of failing it, so it shows in the grey arc, not the red one. See [When an expectation expires](/openaev/use/expectations/#when-an-expectation-expires).
- Its color goes from red below 25 to green from 75. While no expectation has a result yet, every one still pending, the gauge stays grey instead of red.
- Click the ring to list every expectation behind it, or a result of the legend to list only those.

For example, after a weekly run of `Velvet Harbor replay`, a **Detection** gauge with 3 **Success**, 1 **Failed** and 2 **Pending** reads 50%. The **Results** gauges of a simulation compute the same number, so the home dashboard and the simulation agree: see [Read the results](/openaev/use/simulations/#read-the-results).

## Choose where a dashboard opens

| Where | Which dashboard it shows | Who chooses |
| --- | --- | --- |
| :menu[Home] | The user's own **Home dashboard**, else the tenant's **Home dashboard**, else the **Platform default** dashboard | Each user in their profile; an administrator for the tenant |
| **Statistics** tab of a scenario | The scenario's own dashboard, else the tenant's **Default scenario dashboard** | Anyone who can change the scenario and has **Access dashboards**; an administrator for the tenant |
| **Statistics** tab of a simulation | The simulation's own dashboard, else the tenant's **Default simulation dashboard** | Anyone who can change the simulation and has **Access dashboards**; an administrator for the tenant |

::screenshot{id=openaev-dashboards-home alt="The home dashboard of the tenant: the exposure command center with a score of 40 At risk, 1 prevention and 2 detections, the Prevention, Detection, Logging, Vulnerability and Human response gauges, and the performance by security domain, 75% for Endpoint."}

- The tenant's three defaults are in :menu[Settings > Parameters]: see [Set the name, look and home page of a tenant](/openaev/administer/parameters/).
- Your own home dashboard is the **Home dashboard** field of the **User Experience** card of your profile: see [Set up your profile](/openaev/use/profile/).
- To give one scenario or simulation its own dashboard, open its **Statistics** tab, click **Change dashboard** (or **Select a dashboard** when none shows), choose the **Dashboard**, and click **Continue**. The button shows when you can change that scenario or simulation, through **Manage assessment** or a grant on it, and your role has **Access dashboards**.

A simulation created from a scenario starts with the tenant's **Default simulation dashboard**. In a simulation's **Statistics** tab, a **Scenario** or **Simulation** parameter takes that simulation and its scenario by itself. In a scenario's, a **Scenario** parameter takes the scenario, and a **Simulation** parameter starts on its latest ended simulation, which you can change. One dashboard serves every scenario.

## Share and manage dashboards

The **Custom dashboards** tab of :menu[Dashboards] lists every dashboard of the tenant, as cards or as a list. The starter pack, which OpenAEV loads into each new tenant unless `openaev.starterpack.enabled` is `false`, brings six of them: **Technical home**, **Technical scenario** and **Technical simulation** for technical validation, and their **Tabletop Exercice** counterparts for table-top exercises.

:menu[Dashboards] gathers two tabs: **Custom dashboards** and **Reporting**, the reports of your simulations (see [Simulation reports](/openaev/use/simulations/reports/)). The menu entry shows when your role has **Access dashboards** or **Access reportings**, and opens the first tab you can open. With only one of the two capabilities, the page shows no tabs.

::screenshot{id=openaev-dashboards-list alt="The Custom dashboards tab of Dashboards, next to the Reporting tab: the dashboards of the tenant as cards, Tabletop Exercice home, scenario and simulation, and Technical home, scenario and simulation, with the Import a custom dashboard and Create buttons."}

The widgets of the **Technical** starter pack dashboards count assets. A widget that still names endpoints, the type assets replaced, is refused: it shows an error instead of a count. The upgrade to 3.261210.0 rewrites every widget that names endpoints and is on the platform at that time, those of the starter pack dashboards and of the dashboards imported from an older export, so that they count assets. A dashboard you import later from an export older than the rename is not rewritten.

The menu of a dashboard holds:

- **Update**: its name, description and parameters.
- **Export**: a ZIP file of the dashboard and its widgets, to load on another platform with **Import a custom dashboard** at the top of the list. The import is bounded: by default, OpenAEV refuses an archive whose files expand to more than 100 MB together, 20 MB for one file, or that holds more than 10,000 entries. OpenAEV also runs at most two uploaded archive imports at once, of any kind: a third is refused at once, and you send it again a moment later. Your administrator sets these limits in the [`openaev.import` block](/reference/openaev/configuration/#openaev-import) of the configuration.
- **Delete**: not offered for the dashboard the tenant uses as its **Home dashboard**. Choose another home dashboard first.

Before you confirm a delete, the dialog says where the dashboard is in use: how many scenarios and simulations show it, such as **Used by 1 scenario**, and **Default scenario dashboard** or **Default simulation dashboard** when the tenant uses it as one. OpenAEV does not refuse the delete for these. The scenarios and simulations that showed the dashboard fall back to the tenant's default in their **Statistics** tab, and a default that named it is left empty. A user whose own **Home dashboard** it was gets the tenant's again.

::screenshot{id=openaev-dashboards-delete-usage alt="The dialog to delete the Technical simulation dashboard: it says the dashboard is in use and lists where, the Default simulation dashboard among them, above the Cancel and Delete buttons."}

Deleted one of the six starter pack dashboards by mistake? An administrator with **Manage tenant settings** and **Manage dashboards** clicks **Restore starter pack dashboards** in the **Starter pack dashboards** card of :menu[Settings > Parameters]. OpenAEV creates again the ones the tenant no longer has, under their original names, and keeps the others as they are. When the **Default scenario dashboard** or the **Default simulation dashboard** is empty, it sets **Technical scenario** or **Technical simulation** back. See [Set the name, look and home page of a tenant](/openaev/administer/parameters/).

:::example[A dashboard of the Velvet Harbor replay for the SOC]
Grand Meridian Hotels runs `Velvet Harbor replay` every Wednesday. The SOC manager wants to follow what Meridian EDR misses, run after run. The validation engineer creates the dashboard:

| Field | Value |
| --- | --- |
| **Name** | `Velvet Harbor replay` |
| **Description** | Detection and prevention of each weekly run, for the SOC |
| Parameter | **Parameter Type** **simulation**, **Parameter Name** `Weekly run` |

Then three widgets: a **Security Coverage** matrix of the detection expectations, a **Posture Radar** by security platform, and a **Line** of failed expectations over time. In :menu[Settings > Parameters], the administrator makes it the **Default simulation dashboard**. From then on, the **Statistics** tab of each new simulation opens on it, scoped to that run: on 21 January 2026, the SOC sees that the collection of guest records on the booking database server, Data from Local System (T1005), is still not detected.
:::

:::xtm-one[Turn your results into a report :ee[]]
When OpenAEV is registered with XTM One, **Ask Ariane** in the top bar can turn your results into a report or a deck for a review meeting, which you download as PDF or PowerPoint. See [XTM One in OpenAEV](/xtm-one/use/in-openaev/).
:::

## What's next

- [Create the widgets of a dashboard](/openaev/use/dashboards/widgets/): choose what each widget shows.
- [How a scenario becomes a simulation](/openaev/concepts/scenarios-simulations/): what the **Statistics** tab compares.
- [How you validate your defenses in OpenAEV](/openaev/concepts/validation/): the home dashboard and its widgets.
