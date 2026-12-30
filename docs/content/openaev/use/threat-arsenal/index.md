---
title: Build the actions of your threat arsenal
description: Create, import, install and version the actions OpenAEV runs in injects, understand where they come from, revoke an unsafe version, and turn a selection into a scenario or an atomic test.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer]
owner: docs-openaev
last_reviewed: 2026-11-18
migrated_from:
  - openaev:/usage/build/threat-arsenals/threat-arsenals/
---

The **Threat Arsenal** is where you manage every action OpenAEV can run. An action is what happens when an inject executes on a target: a command, an executable, a file dropped on a host, or a host name resolved. It unifies what used to be payloads and injector contracts into one list, so a scenario, an atomic test or a chained scenario all draw their steps from the same place. This page explains where actions come from, creates one, installs those Filigran publishes, follows their versions, and turns a selection into a test. The fields of the form are in [Action properties](/openaev/use/threat-arsenal/action-properties/).

## Where actions come from

::diagram{id=openaev-threat-arsenal-sources}

An action has one of four sources, which decides what you may change:

| Source | What it is | What you can edit |
| --- | --- | --- |
| **User-created** | Built in the Threat Arsenal, run by the OpenAEV Implant Injector | Every field |
| **Injector-provided** | Added by an injector of the platform, such as Nuclei | Domains, attack patterns and tags only |
| **Collector-provided** | Added by a collector, such as Atomic Red Team | Nothing: the collector owns them |
| **Filigran** | Installed from the catalogue Filigran publishes, see [Install actions from the Filigran catalogue](#install-actions-from-the-filigran-catalogue) | Nothing: **Customize** makes a copy whose commands you change |

Under :menu[Threat Arsenal], the header counts the **Active** actions of your arsenal, whatever the filters, and what you can still add, **Not installed**: the Filigran payloads not installed yet and the actions of the integrations your tenant has not deployed. Click that count to open the **Available** tab. The **Active** tab lists your arsenal. The actions are grouped by domain: an action appears under the first of its domains in alphabetical order, and an action without a domain, **To classify**, under **Other**, at the end. Within a domain, the most recently updated come first; to order them by **Name**, use **Sort by** in the **Grid view**, or the column headers in the **List view**. The **Grid view** shows a card per action, with its author, its ATT&CK techniques, its status and its platforms. The card of an action with a payload adds its **Version**, such as `v1.0.0`, its **Source**, **Filigran**, **Customized** for a customized copy, or **Local** for the others, and when it was **Updated**. The **List view** shows the columns **Name**, **Domains**, **Platforms**, **Tags**, **Status** and **Updated**. OpenAEV remembers the view you chose, and loads more actions as you scroll. The **Status** says how far OpenAEV trusts the action:

- **Verified**: OpenAEV tested it and it works as expected.
- **Unverified**: OpenAEV has not tested it; it may or may not work.
- **Deprecated**: its source marked it deprecated; it stays for reference, with no guarantee.
- **Revoked**: the version the action runs is revoked, in your tenant or by Filigran, whatever its other status. It no longer runs, and **Run a test** is hidden. See [Revoke a version](#revoke-a-version).

Filter the list by **Domains**, **Platform**, **Status** and **Author** in the sidebar, and by **Action type**, **Tags** or **Updated at** with **Add filter**. **Matrix** opens the **Attack matrix**, which counts the actions of each ATT&CK technique: click a technique to keep the actions that cover it or one of its sub-techniques. The author of an action is a person or an organization, never a team: the person who created or duplicated it, the organization behind the injector or collector that provides it, or Filigran for an action of its catalogue. **No author** isolates the actions without one, such as those the platform creates on its own: `Installed version check - Windows`, `- Linux` and `- MacOS` appear under **Endpoint** the first time a scenario built from an OpenCTI security coverage checks a vulnerability on that platform, as [Add a vulnerability](/openaev/administer/taxonomies/#add-a-vulnerability) explains. Reading **Threat Arsenal** takes **Access threat arsenal**. A user without it still sees :menu[Threat Arsenal] when one of their groups has a grant on a single action, **Access** or **Manage+Delete**, in its **Threat Arsenal** grants: the list then shows only the actions granted to them.

::screenshot{id=openaev-threat-arsenal-list alt="The Threat Arsenal in the grid view of its Active tab, filtered on the Endpoint domain in the sidebar: the Active and Not installed counts in the header, and under the Endpoint section the four Velvet Harbor actions, booking attachment loader, local guest records collection, booking database export and booking web front discovery, each with its ATT&CK technique, the Verified status, its platform, its version v1.0.0 and the Local source."}

## Create an action

:::steps
1. Open :menu[Threat Arsenal] and click the create button.
2. On the **General** tab, set the **Name**, and add a **Description**, **Attack patterns**, **Tags**, **Domains** and the **Expectations** the action raises: **Prevention**, **Detection** and **Logging** by default, and **Vulnerability** when you add it. Under **Expected security platforms**, scope each one to the security platform types expected to fulfil it, or leave it empty for any. The platforms of **Logging** follow those of **Detection** until you change them.
3. On the **Commands** tab, choose the **Type**: **Command Line** (a command run through an executor such as PowerShell or Bash), **Executable** (a binary run as its own process), **File Drop** (a file placed on the host without running it) or **DNS Resolution** (host names resolved to IP addresses). Set the **Architecture**, which only a **Command Line** or **Executable** action lets you choose (**x86_64** or **arm64** for an executable), and the **Platforms**. Then set what the type runs: the **Executor** and command of the **Attack command**, the **Executable file**, the **File to drop** or the **Hostname**. Add a cleanup executor and command to undo what the action leaves behind.
4. On the **Output** tab, add output parsers to pull structured values from the raw output and, when you want, generate findings. See [Turn an action's output into findings](/openaev/use/threat-arsenal/output-parsers/). This tab is optional.
5. On the **Remediation** tab, write the detection rules a security platform would use to catch the action. This tab requires the Enterprise Edition. See [Action properties](/openaev/use/threat-arsenal/action-properties/#detection-remediation-properties).
6. Create the action. It appears in the list, with the **Verified** status.
:::

The **Name** must be free in your tenant: when another action built on a payload, yours or a collector's, already uses it, whatever its letter case and the spaces around it, OpenAEV refuses it with **A payload with this name already exists**. Renaming an action follows the same rule, but keeping its current name always works, even when an imported action shares it.

Creating an action with a payload also makes a new inject type available, when your implant supports it; the OpenAEV Implant does. Every field of every tab is in [Action properties](/openaev/use/threat-arsenal/action-properties/). Creating and editing actions takes **Manage threat arsenal**.

::screenshot{id=openaev-threat-arsenal-general alt="The Create a new action panel on its General tab: name, description, attack patterns, tags, domains and expectations, Prevention, Detection and Logging by default, and the security platforms expected to fulfil each, with the Commands, Output and Remediation tabs."}

## Update, duplicate or delete an action

What you may do depends on the source:

- **User-created**: open the action to edit any field, duplicate it, or delete it. Editing and duplicating take **Manage threat arsenal**; deleting takes **Delete threat arsenal**.
- **Injector-provided**: edit only its domains, attack patterns and tags. You cannot delete it unless its injector is gone.
- **Collector-provided**: read-only; the collector manages it. You can delete it once its collector marked it deprecated.
- **Filigran**: read-only, **Update** is greyed out; duplicate it, or **Customize** it to change its commands. See [Customize a Filigran action](#customize-a-filigran-action).

Without these capabilities, a group can still be given one action: a **Manage+Delete** grant on it, in the group's **Threat Arsenal** grants, shows **Update** and **Delete** in that action's menu. Duplicating always takes **Manage threat arsenal**. See [How access works in OpenAEV](/openaev/concepts/access/).

OpenAEV refuses to delete an action that injects still use, in a scenario, a simulation or an atomic testing: deleting it would delete those injects. The message names up to three of them; move their injects to another action or remove them, then delete the action. A bulk **Delete** from the toolbar skips such actions and deletes the others. An action left with neither an injector nor a payload is the exception: deleting it, from its menu or in bulk, also deletes the injects that still use it.

## Install actions from the Filigran catalogue

Filigran publishes payloads in a catalogue, and a collector of the tenant brings each new release: see [The collectors](/openaev/use/collectors/#the-collectors). The **Available** tab of :menu[Threat Arsenal] lists what you can add to your arsenal, by domain, under **Other** for an action without one:

- The Filigran payloads not installed yet, with their **Version**, their **Published** date and their platforms.
- The actions of the integrations of the catalogue that your tenant has not deployed, marked with the integration they come from: **Deploy this integration to use this action.** Click one to open the integration.

Filter them by **Domains**, platform and **Provider** in the sidebar. The **List view** shows the columns **Name**, **Domain**, **Description**, **Platforms** and **Published**.

:::steps
1. Open :menu[Threat Arsenal] and click the **Not installed** count, or the **Available** tab.
2. Click a payload to read it. Its **Version** list offers the older versions too, the latest first.
3. Click **Install** on its card, or **Install this version** in its panel. The card reads **Installed**, and the action joins the **Active** tab.
:::

Installing takes **Manage threat arsenal**. An installed action is **Verified**, its author is the Filigran organization, and the attack patterns it names that your tenant lacks are added by their ATT&CK ID. **Install all** installs every payload of the tab and reports `<count> actions installed`. **Auto-install**, with **Manage tenant settings**, installs each new Filigran action as soon as it is published, and the new versions of those you installed. It is on by default. Once everything is installed, the tab reads **Every catalog action is installed**.

## Follow the versions of an action

An action with a payload has versions, and each inject runs the version it was given: a new version changes nothing for your injects until you move them. See [Choose the version of the payload an inject runs](/openaev/use/injects/#choose-the-version-of-the-payload-an-inject-runs).

- **User-created**: saving a change to its content adds a version, numbered after the newest, `1.0.0` first, and a new major version when the change removes something. The content is the name, description, platforms, architecture, command and executor, cleanup, elevation, arguments, prerequisites, expectations and their security platforms, detection rules, output parsers and attack patterns: changing only its tags, domains or status adds no version. The upgrade to 3.261230.0 gives **Logging** to each user-created action that expects **Prevention** or **Detection**, with the security platforms of its **Detection**, without a new version number. The injects and chained steps that use the action and expect prevention or detection get it too, except those of finished or canceled simulations; past results stay as they were. See [Breaking changes](/deploy/upgrade/breaking-changes/#openaev-3-261230-0).
- **Filigran**: each release of the catalogue that changes the action brings a version. Without **Auto-install**, it waits in the **Versions** tab, **Not installed**, with **Install**.

Click an action with a payload: its **Action information** panel has three tabs.

- **Overview**: the action, with a version list on the right to read another version. A Filigran version not installed reads **This version is not installed**, with **Install**.
- **Versions**: each version, such as `v1.1.0`, with the number of injects that run it, those you cannot see included. Click a version to list its injects, with their **Inject**, **Scenario** and **Type**: **Inject**, **Atomic testing** or **Chained step**. Select some, choose another version in **Move to**, and click **Move**. The result counts what moved, and says why the others did not: **No longer on this version**, **You cannot update it**, or **This version needs fields it leaves empty**.
- **History**: what happened to each version, **Installed**, **Saved**, **Updated**, **Revoked**, **Revocation lifted**, **Rolled back** or **Uninstalled**, the fields it changed, the **User**, **Automatic** for the catalogue, and the **Date**.

While injects run an older version, the card reads `3 injects use an older version`, with **Move**, which opens the **Versions** tab. A save that adds a version opens that tab too, on **Saved as v1.1.0** and what the save changed. To leave the injects where they are, click **Keep them on v1.0.0**: the banner comes back with the next version. Moving takes **Manage threat arsenal**. Only the injects of scenarios, atomic tests and chained scenarios move: a simulation keeps the version it ran.

## Customize a Filigran action

A Filigran action is read-only, so that it keeps receiving the updates of Filigran. To adapt it, open its menu and click **Customize**, with **Manage threat arsenal**. OpenAEV creates a copy named `<name> (customized)`, shows **Customized copy created: it keeps receiving Filigran updates**, and opens it for edit. The copy reads **Customized** as its **Source**, and **Edit customization** in its menu.

On the copy, you change the **Tags** and, on the **Commands** tab, the platforms, the executor and command, the arguments, the prerequisites, and the cleanup executor and command. The name, description, attack patterns, domains, expectations, output parsers and detection rules stay those of Filigran. A field you changed offers **Revert to Filigran value**.

When a newer Filigran version of the action is installed, the **Overview** of the copy reads **Filigran v1.2.0 is available**, with **Update**. The dialog lists what is new in that version, and the edits the update keeps. When Filigran changed a field you edited, pick for each **Filigran version v1.2.0** or **Yours**. **Update** adds a version to the copy: **Updated to Filigran v1.2.0**. Only the latest version of the copy takes updates, and a revoked Filigran version is never offered.

## Revoke a version

Revoke a version of an action that you no longer trust: a revoked version does not run in your tenant, and an inject that still uses it ends in **Error**. See [A revoked payload version](/openaev/use/injects/status/#a-revoked-payload-version).

:::steps
1. Open the menu of the action and click **Revoke**.
2. In **Revoke a version**, pick the version. The dialog says what would fail: **Nothing fails: v1.0.0 isn't used.**, or the injects that use it.
3. To keep those injects running, check **Move them first to** and choose another version.
4. Write the **Reason**: why this version is unsafe.
5. Click **Revoke**, or **Move 3 injects and revoke**.
:::

The card then reads **Revoked: injects using it fail**, with **Versions** to move what still uses it, and the panel says who revoked the version, when, and why. Revoking takes **Revoke threat arsenal**: see [How access works in OpenAEV](/openaev/concepts/access/). **Lift revocation**, in the same menu, lets the version run again. Filigran revokes a version of its actions with a release of its catalogue: the panel then reads **Revoked by Filigran**, with the date, and you cannot lift it. To be told when a version you run is revoked, see [When a payload version or the Filigran catalogue changes](/openaev/configure/notifications/#when-a-payload-version-or-the-filigran-catalogue-changes).

## Run a test from the list

To test one action, click **Run a test** on its card, or in the header of the **Action information** panel that opens when you click the action. To test several, switch to the **List view**, select them with the checkboxes to open the toolbar, then click **Run a test**. Either way, **Run a test** shows only when your role has **Manage assessment**, and offers:

| Option | What it does |
| --- | --- |
| **Create a new scenario** | Asks for the name and details of a scenario, creates it, time-based, with the selected actions as injects, and opens its **Injects** tab |
| **Add to an existing scenario** | Adds the selected actions as injects to one or more existing scenarios; chained scenarios are not listed |
| **Run atomic test** | For a single selected action, asks for its targets, creates an atomic testing and opens it: launch it from there. OpenAEV refuses an action not made for atomic testing, such as `Manual`, `Publish challenges` or `Publish a media pressure`, with **This injector contract cannot be used for an atomic testing**: add it to a scenario instead |

The toolbar also **Delete**s the selected actions in bulk, with **Delete threat arsenal**. **Select orphaned actions**, beside the checkbox that selects every action, selects at once the actions left with neither an injector nor a payload, which can no longer run, to purge them. A chained scenario reuses actions too, as steps of its logic: see [Choose the actions of a chained scenario](/openaev/use/attack-chaining/actions/).

## Import and export actions

Export the current list as a **CSV (Comma-Separated Values)** file, which carries the type, name, domains, platforms, status, tags, attack patterns, description, source, origin and the creation and update dates of any action. Export an action with a payload, user-created or collector-provided, as a JSON ZIP archive instead, which carries the whole action, command, arguments and output parsers, to import on another platform. The archive also holds the file of an **Executable** or **File Drop** action, and importing it attaches that file to the new action. The import button takes such an archive. Import the archive as it was exported: a file changed or renamed inside it no longer matches its name, and the action is imported without it. The import is bounded: by default, OpenAEV refuses an archive whose files expand to more than 100 MB together, 20 MB for one file, or that holds more than 10,000 entries, and nothing is imported. It also runs at most two uploaded archive imports at once, of any kind: a third is refused at once with `Too many archive imports are running`, and you send it again a moment later. Your administrator sets these limits in the [`openaev.import` block](/reference/openaev/configuration/#openaev-import) of the configuration.

Importing a scenario or a simulation also brings the actions of its injects. An action a collector provides, such as Atomic Red Team, is matched by the identifier its collector gives it. Any other action is reused only when your tenant holds an identical one, and created otherwise. Identical means the same type, name, description, platforms, architecture, command, attached file or host name, cleanup, arguments, prerequisites, elevation required or not, expectations and the security platforms expected to fulfil them, output parsers, detection rules and attack patterns, on an action you can read. An action that differs in one detail, such as a changed command, is imported as a new one and never replaces yours.

## What you see when it worked

- The new action shows in the list under the first of its domains, **Verified**, with the type, domains and platforms you set.
- A new inject type matching the action is available when you build an inject.
- An action you install from the **Available** tab shows in the **Active** tab, **Verified**, with **Filigran** as its **Source**.
- Saving a change to the commands of a user-created action shows its next **Version** on its card.
- **Run a test** on the action, then **Run atomic test**, creates an atomic testing of it: launch it there to see its result.

:::example[A credential-search action for the front-desk test]
The validation team of Grand Meridian builds the step that looks for a saved booking credential on a front-desk workstation, to reuse in the night test against the booking database.

| Field | Value |
| --- | --- |
| **Name** | `Look for saved booking credentials` |
| **Domains** | **Endpoint** |
| **Attack patterns** | Credentials from Password Stores (T1555) |
| **Type** | **Command Line**, executor **Command Prompt**, command `cmdkey /list` |
| **Platforms** | **Windows** |
| **Expectations** | **Prevention**, **Detection**, **Logging** |
| **Output** | A parser of type **Username** on the output of `cmdkey`, **Create finding(s)** on |

Once created, the action shows under **Endpoint**. The team switches to the **List view**, selects it and three others, clicks **Run a test** and **Create a new scenario**: OpenAEV creates a time-based scenario with the four actions as injects, which the team then times from the front desk to the booking database.
:::

:::xtm-one[Generate rules and payloads with XTM One]
With OpenAEV connected to XTM One, the **Remediation** tab generates detection rules for CrowdStrike and Splunk with AI, and an autonomous attack lets the orchestrator build a payload on demand for a technique your arsenal does not cover. See [Set the properties of an action](/openaev/use/threat-arsenal/action-properties/#detection-remediation-properties) and [Let AI run a penetration test](/openaev/use/attack-chaining/autonomous/).
:::

## What's next

- [Set the properties of an action](/openaev/use/threat-arsenal/action-properties/): every field of the form.
- [Turn an action's output into findings](/openaev/use/threat-arsenal/output-parsers/): extract structured values from an execution.
- [Security control domains](/openaev/concepts/security-domains/): how domains classify actions.
- [Injects](/openaev/use/injects/) and [Atomic testing](/openaev/use/atomic-testing/): run an action.
- [Choose the version of the payload an inject runs](/openaev/use/injects/#choose-the-version-of-the-payload-an-inject-runs): the version of one inject.
- [Findings](/openaev/use/findings/): the data an action's output parsers extract.
