---
title: Get notified of score drops and changes
description: Set triggers that alert you in OpenAEV, by email or webhook, when a scenario's score drops, a simulation, finding or asset changes, a payload is revoked or the Filigran catalogue changes.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, exercise-planner, admin]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/notifications/
---

OpenAEV tells you when something you follow happens, so you do not have to check every scenario after each run. A scenario scores lower than its previous simulation, a simulation of your exercise is updated, a finding appears, a payload your scenarios run is revoked, the Filigran catalogue brings new scenarios. You set what to watch in triggers; each notification reaches you in the **Notification center**, by email, or in another tool through a webhook. This page subscribes to a scenario in one click, creates triggers and digests, reads the alerts, and, for administrators, sets the notifiers.

## Before you start

- In the interface, triggers are personal: every user creates their own, and they notify only them. Through the API, an administrator can also send a trigger to other users or to groups. To watch scenarios, simulations, injects, teams, players or vulnerabilities, no capability is needed; to watch findings, assets or the other types, your role must let you list them, such as **Access findings** or **Access assets**; to watch payloads, your role has **Bypass (user has all rights)**, since the role editor no longer offers the payload capability a **Payload** trigger checks; to watch the **Filigran catalog**, your role has **Access tenant settings**. A trigger only tells you about what you can read: see [Who gets notified](#who-gets-notified).
- To subscribe from a scenario's page, your role has **Manage assessment**, or your group holds the scenario's **Manage+Delete** or **Launch** grant.
- The notifiers you can choose are set by an administrator, with **Manage tenant settings**: see [Set the notifiers](#set-the-notifiers). Every tenant has two built-in notifiers: **User interface** and **Default mailer**.

## How a notification is made

::diagram{id=openaev-notifications-flow}

A **live trigger** watches one **Resource type**, such as **Scenario** or **Finding**, for the events you choose: **Create**, **Update**, **Delete**, for a scenario **Score degradation**, for a simulation **Critical asset reached**, and for scenarios, payloads and the **Filigran catalog** the events of [When a payload version or the Filigran catalogue changes](#when-a-payload-version-or-the-filigran-catalogue-changes). Each matching event sends a notification through the trigger's notifiers at once. A trigger with **Filters** is not told of deletions, except on scenarios, simulations and atomic tests (an **Inject** trigger).

A **regular digest** watches nothing itself: it gathers what some of your live triggers caught, and sends it as one notification every hour, day, week or month. A period without any event sends nothing.

The notifier decides where the notification goes:

| Notifier | Where the notification goes |
| --- | --- |
| **User interface** | The **Alerts** tab of your **Notification center**, and the dot on the bell of the top bar |
| An **Email** notifier, such as **Default mailer** | Your email address, through the platform's mail server |
| A **Webhook** notifier | An HTTP request to another tool, such as a chat or a ticketing system |

Only a trigger with the **User interface** notifier fills the **Alerts** tab.

### When a score counts as degraded

When a simulation of a time-based scenario ends on its own, OpenAEV compares its results with those of the previous finished simulation of the same scenario. A chained scenario raises no **Score degradation**. OpenAEV waits one hour by default, so that expectations have time to be scored: the delay is `openaev.notification.simulation-completed-delay-seconds`, in the [configuration reference](/reference/openaev/configuration/#openaev-notification). A lower score of any technical expectation, prevention, detection, vulnerability or logging, raises **Score degradation**. The players' expectations, such as reading an article or completing a challenge, are not compared.

OpenAEV compares only the injects both simulations played. For each type of expectation, an inject counts when it has a score of that type in both simulations: an inject you added to the scenario or removed from it since the previous run does not count, nor one whose result is still pending or untested in either simulation. A change in what the scenario contains is then not read as a drop of your defenses. A simulation launched by an earlier version of OpenAEV does not record the scenario inject each of its injects comes from: when one of the two simulations is such a simulation, OpenAEV compares everything each of them measured, and skips a type still pending in either.

The message of **Score degradation** shows the prevention and detection scores, and the logging one when the simulations have logging expectations. When the comparison leaves out part of a simulation, it adds the number of injects compared. It reads, for example, `[scenario] Velvet Harbor replay: score degradation detected - prevention 80% -> 60%, detection 70% -> 70% on the 3 injects with a result in both simulations`, followed by the dates of the two simulations; the **Alerts** tab shows it without the `[scenario]` prefix.

### When a simulation reaches a critical asset

**Critical asset reached** :ee[] concerns chained simulations, the ones that draw an attack path. When a chained simulation finishes on its own, OpenAEV reads its attack path. If an endpoint of the path is an asset whose **Criticality** is **High** or **Very high**, the event fires once for the simulation. A simulation you stop yourself raises nothing, nor a time-based one, which draws no attack path. The message names the simulation and the attack path, never the asset: `[simulation] Velvet Harbor chained run: attack path reached a critical asset`, followed by the address of the attack path in the API. Set the criticality of your assets as [Add the assets your simulations target](/openaev/use/targets/assets/) explains, and read the path as [Read how far a chained simulation got](/openaev/use/attack-chaining/attack-path-map/) shows.

### When a payload version or the Filigran catalogue changes

OpenAEV keeps versions of the payloads of its Threat Arsenal, receives the scenarios and payloads Filigran publishes in its catalogue, and stops a revoked payload version from running: see [Build the actions of your threat arsenal](/openaev/use/threat-arsenal/). Triggers on **Scenario**, **Payload** and **Filigran catalog** tell you when this affects what you run:

| **Resource type** | Event | When it fires | What the message says |
| --- | --- | --- | --- |
| **Scenario** | **Revoked** | A catalogue release revokes a scenario you installed from the catalogue | The scenario's name, then `revoked by Filigran` |
| **Scenario** | **Payload revoked** | A payload version that injects of the scenario run is revoked, by Filigran or by a user of your tenant | The scenario, the payload and its version, `revoked by Filigran` or the reason given, and how many injects can no longer run |
| **Scenario** | **New action version available** | A newer version of a payload is installed and becomes the latest one, while injects of the scenario still run an older one | The scenario, the new version, and how many injects still run an older version |
| **Payload** | **Revoked** | A version of the payload is revoked | The payload and its version, then `revoked by Filigran` or `revoked:` and the reason given |
| **Payload** | **Revocation lifted** | A revoked version of the payload may run again | The payload and its version, then `revocation lifted` |
| **Payload** | **Filigran update available** | The payload is your customized copy of a Filigran payload, and a newer Filigran version than the one it was built on is installed | Your copy, then the Filigran version available |
| **Filigran catalog** | **Release received** | A catalogue release brings new scenarios, updates of scenarios you installed, or new actions. The first release a tenant receives fills the catalogue and sends nothing | The release, then what it brings: new scenarios and installed scenarios with an update, by name, and the number of new actions |
| **Filigran catalog** | **Installed automatically** | **Auto-install** installed actions or scenarios of a release, or failed to install some | The release, the number of actions installed, the scenarios installed and the items that failed |
| **Filigran catalog** | **Sync blocked** | OpenAEV refused a catalogue release, or some of its items | The release and the number of items refused, then one line per item with its version and the reason. For a release refused whole, the release, then `refused:` and the reason |

For example, when a user revokes version 2 of the local payload `Velvet Harbor - booking database export`, with the reason `Exports real guest records`, a **Payload** trigger receives `[payload] Velvet Harbor - booking database export v2 revoked: Exports real guest records`, and a **Scenario** trigger on `Velvet Harbor replay`, whose two injects run that version, receives `[scenario] Velvet Harbor replay: Velvet Harbor - booking database export v2 revoked: Exports real guest records, 2 injects can no longer run`.

A trigger on **Filigran catalog** has no **Filters**: it watches every release your tenant receives.

### Who gets notified

A trigger notifies you only of what you can read. For each event, OpenAEV checks that your role, or a grant of your group, lets you read the object, as the rest of the interface does: an event on a scenario you cannot open never reaches you, in the interface, by email or by webhook. A digest checks each event again when it is sent.

A deleted simulation, from its page or from the list of simulations, sends a **Deletion** to the triggers that watch **Delete** on it, if their owner could read it before. Its message names the simulation by its identifier, not by its name: `[simulation] 9b7d2c4e-5a1f-4e3b-8c6d-2f0a1b3c4d5e deleted`.

When you lose access to a scenario or a simulation, because an administrator removed a grant of your group, removed you from the group, or deleted the group, a trigger that watches **Delete** on it sends you a **Deletion**: `Restricted is no longer visible`, without the object's name.

## Subscribe to a scenario in one click

:::steps

1. Open the scenario and click the bell with a plus sign in its header, **Subscribe to notifications on this entity**.
2. OpenAEV creates a live trigger named **Instance trigger:** followed by the scenario's name. It watches this scenario only, for every event, **Score degradation**, **Revoked**, **Payload revoked** and **New action version available** included, and notifies you in the **User interface**.

:::

The bell then shows a badge. Click it again, **Manage notifications on this entity**, to change the trigger, for example to add **Default mailer**, or to delete it and unsubscribe.

## Create a live trigger

:::steps

1. Click the bell of the top bar, **Notifications**, then the **Triggers** tab of the **Notification center**.
2. Click **Create Live trigger**.
3. Fill in the **Name**: it shows on every notification the trigger sends.
4. Choose the **Resource type**: **Scenario**, **Simulation**, **Inject**, **Finding**, **Asset**, **Asset group**, **Team**, **Player**, **Payload**, **Vulnerability**, **Security platform**, **Document**, **Challenge** or **Filigran catalog**.
5. Check the events to watch: **Create**, **Update**, **Delete**, **Score degradation** for a scenario, **Critical asset reached** for a simulation, and the events of [When a payload version or the Filigran catalogue changes](#when-a-payload-version-or-the-filigran-catalogue-changes) for a scenario, a payload or the **Filigran catalog**, which offers only its own three. Choose at least one.
6. Optionally, add **Filters** to watch only some of these resources, for example the simulations with a given tag. Without filters, the trigger watches them all. With filters, it misses **Delete**, except on scenarios, simulations and atomic tests. The **Filigran catalog** has no filters.
7. Choose one or more **Notifiers**.
8. Click **Create**.

:::

::screenshot{id=openaev-notifications-trigger-catalog alt="The Create a live trigger panel with the Resource type Filigran catalog: its three events, Release received, Installed automatically and Sync blocked, and no Filters field."}

On a **Finding**, a filter on the value of a sensitive finding, such as a credential, matches its masked form only. **Create** also fires for a finding that an outside source, such as XTM One, reports through the API without any inject. On a trigger without **Filters**, **Delete** fires when someone deletes a finding, from its page or from the list of :menu[Findings]: see [Review what your injects discovered](/openaev/use/findings/).

## Group alerts in a digest

:::steps

1. On the **Triggers** tab, click **Create Regular digest**.
2. Fill in the **Name**.
3. Under **Composed triggers**, choose the live triggers to gather. A digest cannot contain another digest.
4. Choose the **Period**: **Hour**, **Day**, **Week** or **Month**. For a week, choose the **Day of week**; for a month, the **Day of month**. Except for **Hour**, set the **Time (UTC)**.
5. Choose one or more **Notifiers**.
6. Click **Create**.

:::

A live trigger in a digest still notifies on its own. A live trigger needs at least one notifier: to get its events by email only in the digest, give it the **User interface** notifier alone; they still show in your **Alerts**. A disabled live trigger records nothing, so the digest gets nothing from it either.

## Manage your triggers

The **Triggers** tab lists your triggers with their **Name**, **Type**, **Resource type**, **Events**, and whether they are **Enabled**. The menu of a line offers **Update**, **Disable** or **Enable** to pause a trigger without losing it, and **Delete**.

::screenshot{id=openaev-notifications-triggers alt="The Triggers tab of the Notification center: the live triggers Velvet Harbor replay score drop on Scenario for Score degradation and Front-desk simulations on Simulation for Create and Update, and the digest Monday validation summary composing 2 triggers every week, all three Enabled."}

## Read your alerts

The **Alerts** tab lists what your triggers sent to the **User interface**, the unread ones marked with a dot. Each line gives:

- **Operation**: **Creation**, **Modification**, **Deletion**, **Score degradation**, **Critical asset reached**, one of the events of [When a payload version or the Filigran catalogue changes](#when-a-payload-version-or-the-filigran-catalogue-changes), or **Multiple** for a digest.
- **Message**: what happened, without the resource type in brackets that starts the message, such as `[simulation]`, or for a digest, the number of events it holds. Only the first line of the message shows: hover one cut short to read that line whole, and open a **Sync blocked** alert to read the refused items below it.
- **Original creation date**: when the notification reached the interface, so for a digest, when it was sent.
- **Trigger name**: click it to list only that trigger's alerts.

Click a line to open what it is about, which also marks it as read: the scenario whose score dropped, the finding that appeared, the simulation that reached a critical asset. A payload opens in the **Threat Arsenal**, and an alert of the **Filigran catalog** opens its **Available** tab. A deletion opens nothing, nor a vulnerability, document or challenge. Click a digest to list its events in **Digest details**; each event opens what it is about, as a line does. Click a **Sync blocked** alert to read, in **Details**, each refused item with its version and the reason.

**Mark all as read** clears the dots. Select lines to mark them as read or unread, or to delete them, together.

::screenshot{id=openaev-notifications-alerts alt="The Alerts tab of the Notification center: the unread alerts of the trigger Front-desk simulations, a Creation for each new simulation and a Modification for each change, with their message and original creation date."}

## Set the notifiers

An administrator with **Manage tenant settings** adds email and webhook notifiers for the whole tenant. Users then choose them in their triggers.

:::steps

1. Open :menu[Settings > Customization > Notifiers] and click **Create**.
2. Fill in the **Name**, as users will choose it, and a **Description**.
3. Choose the **Type**: **Email** or **Webhook**.
4. For an email, fill in the **Subject template** if the default, the trigger's name after `[OpenAEV]`, does not suit you. Fill in the **Body template (FreeMarker, empty = default template)** if the default body does not suit you.
5. For a webhook, fill in the **URL**, which starts with `https://` or `http://`, and the **Verb**, **POST** by default. Add the **Headers** the receiving tool expects, and the **Body template (FreeMarker, empty = default JSON payload)**.
6. Click **Create**.

:::

::screenshot{id=openaev-notifications-notifiers alt="Settings, Customization, Notifiers: the two built-in notifiers, User interface and Default mailer, with the Create button."}

Templates use the variables `${notification_name}`, the trigger's name, `${notification_type}`, `${platform_url}`, `${user_email}`, `${user_name}` and `content`. `content` is the list of event groups, each with its `title` and its `events` (`operation`, `message`, `resource_type`, `resource_id`). Loop over it with `<#list content as group>`, as the default email does: `${content}` alone writes that text as it is. Without a body template, a webhook sends all these variables as JSON. An email notifier writes to the trigger owner's own address. A webhook to an internal or private address is refused, unless the platform allows it with `openaev.notification.webhook-allow-internal-targets`: see the [configuration reference](/reference/openaev/configuration/#openaev-notification).

:::example[Be told when the Velvet Harbor replay scores lower]
Example CERT replays Velvet Harbor against the front-desk workstations of Grand Meridian Hotels every week, after each change of the Meridian EDR policy. The validation engineer wants an email the day the replay scores lower, and a Monday summary of the week. They create a live trigger:

| Field | Value |
| --- | --- |
| **Name** | `Velvet Harbor replay score drop` |
| **Resource type** | **Scenario**, every scenario of the tenant: no filter |
| Events | **Score degradation** |
| **Notifiers** | **Default mailer**, **User interface** |

A second live trigger, `Front-desk simulations`, watches **Simulation** for **Create** and **Update**, with **User interface** alone. Then a regular digest, `Monday validation summary`, composes both, with **Period** **Week**, **Day of week** **Monday**, **Time (UTC)** `07:00`, and **Default mailer**.

On 16 January 2026, the replay after the EDR update scores 60% in prevention instead of 80%. One hour later, the engineer receives the email; the Monday summary repeats it with the four simulations of the week. Meanwhile, the exercise planner of the crisis exercise subscribes to the scenario **Velvet Harbor crisis night** with its bell, and sees each change of its timeline in their **Alerts**.

The engineer also runs a chained scenario against the booking servers, whose database server has the **Criticality** **Very high**. A third live trigger, `Booking database reached`, watches **Simulation** for **Critical asset reached**, with **Default mailer**: the first chained run whose attack path gets to that server sends one email, and the engineer opens the attack path to see which step led there.

Last, the engineer subscribes to `Velvet Harbor replay` with the bell of its header: the trigger watches **Payload revoked** and **New action version available** with the other events, and the engineer adds **Default mailer** to it. When a colleague revokes version 2 of `Velvet Harbor - booking database export` with the reason `Exports real guest records`, the engineer receives `[scenario] Velvet Harbor replay: Velvet Harbor - booking database export v2 revoked: Exports real guest records, 2 injects can no longer run`, and moves the two injects to another version before the next weekly run.
:::

## What's next

- [Run a simulation](/openaev/use/simulations/) and [Simulation reports](/openaev/use/simulations/reports/).
- [Findings](/openaev/use/findings/), which triggers can watch.
- The [configuration reference](/reference/openaev/configuration/#openaev-notification) for the notification settings.
