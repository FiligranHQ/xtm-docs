---
title: How injectors deliver your injects
description: What an OpenAEV injector does, the built-in, catalog and external injectors, how they get their injects, and where to see each injector and its inject types.
doc_type: explanation
products:
  - openaev
personas: [validation-engineer, platform-engineer, exercise-planner]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/injectors/
---

An injector is the integration that delivers an inject: it sends the email to the players, publishes the article, calls the API, runs the scan, or hands an attack action to the endpoints. Each injector brings its contracts, the inject types you pick when you add an inject to a scenario, a simulation or an atomic test. This page explains the kinds of injectors, how each one gets its injects, and where to see them, so you know which ones your scenarios can use and what to deploy for the others. Where injectors sit among agents, executors and collectors is in [How OpenAEV works](/openaev/concepts/architecture/#injectors).

::diagram{id=openaev-injectors-kinds}

## Three kinds of injectors

| Kind | Where it runs | Examples | What you do |
| --- | --- | --- | --- |
| Built in | Inside the platform, always present | Email, Media pressure, Challenges, Manual, Phishing, OpenAEV Implant | Nothing, besides the platform's mail server: the email and phishing injectors send through it, and so do the media pressure and challenge injectors when they notify the players. See [Built-in injectors and their injects](/openaev/use/injectors/built-in/) |
| From the catalog, in the platform | Inside the platform, once deployed | OpenCTI, OVHCloud SMS Platform | Deploy it from :menu[Integrations], with its settings. It requires an Enterprise Edition license |
| External | As its own container or Python program | Nmap, Nuclei, HTTP query, Shodan, NetExec | Run it with XTM Composer from :menu[Integrations], which requires an Enterprise Edition license, or run it yourself |

The catalog, in :menu[Integrations], **Available** tab, lists the external injectors the platform knows: reconnaissance (Censys, DNS Enumeration, Nmap, Shodan), vulnerability scanning (Nuclei), TLS posture (TLS and post-quantum readiness), attack simulation (HTTP query, Amazon Web Service, NetExec, Stratus Red Team), cloud security assessment (Prowler), communication (Microsoft Teams, Slack, email through Microsoft 365, Google Workspace or SMTP) and AI security (AI Red Team).

## How an injector gets its injects

The platform decides when each inject runs. Then:

- A **built-in** injector runs the inject in the platform: it sends the email through the platform's mail server, or publishes the article on the player interface.
- An **external** injector registers with the platform when it starts, with its URL, token and identifier. The platform answers with the connection details of RabbitMQ, and puts each inject in the injector's own queue. So the injector must reach RabbitMQ under the host name and port the platform gives it. When the inject carries documents or credentials, the message also holds a code issued for that inject: with it, the injector downloads the inject's documents and reads its credentials, and only while the inject is in progress. Deployed from the catalog with XTM Composer, it registers with the token of the tenant's **Catalog connectors** service account, which every integration of the catalog shares: see [Run a collector](/openaev/use/collectors/#run-a-collector). How an external integration reaches its platform, with XTM Composer or without it, is in [How integrations run](/deploy/integrations/how-they-run/).

An external injector sends its contracts each time it registers again. When they changed since its last registration, the platform applies them at once. Unchanged, they are applied again at the first registration after 15 to 20 minutes, which links a technique the platform did not know the time before. Each time, a contract's name, content, platforms and attack patterns come back to what the injector declares, and a contract it no longer declares is deleted, with the injects built on it. The actions you made from its contracts are kept: see [Create your own actions from an injector's contracts](#create-your-own-actions-from-an-injector-s-contracts).

A contract can also declare a default execution threshold: how many minutes its injects wait for their result before they time out, from 1 to 1440. The platform records it when the registration creates the contract; a later registration does not change it. Without one, the injects follow the platform's **Inject execution threshold**, unless an inject sets its own: see [Set how long an inject waits for its result](/openaev/use/injects/#set-how-long-an-inject-waits-for-its-result).

A contract also lists the expectations its injects can carry, and marks those a new inject starts with. An external injector can declare **Logging** among them, next to **Prevention**, **Detection** or **Vulnerability**: an inject built on the contract then offers it, and starts with it when the contract marks it. When the inject runs, OpenAEV creates the logging expectation only if a collector of the tenant answers logging: see [When no security platform can answer](/openaev/use/expectations/#when-no-security-platform-can-answer).

An external injector runs its injects in its own process, so a restart loses the injects it had taken and not finished. Each time it registers, it can give the time its process started. When that time is later than the one the platform recorded, those injects, still **Pending**, end in **Error** at once, with the trace `The injector <name> restarted at <time> while executing this inject: the execution was lost. Relaunch the inject.` The first time an injector gives its start time, the platform only records it. An injector that gives none leaves those injects to their execution threshold, past which they end with a **Timeout** trace. See [Inject execution statuses](/openaev/use/injects/status/).

The inject picker of scenarios, simulations and atomic tests offers only the contracts of an injector registered in the tenant. A contract whose injector has not registered would fail at launch, so it stays hidden until its injector registers.

## Injectors that act on endpoints

Some contracts run on endpoints: the attack actions of the Threat Arsenal, run by the **OpenAEV Implant** injector, and the contracts of external injectors built for endpoints. An injector of this kind does not reach the endpoint itself. When it registers, it tells the executors how to start it on Windows, Linux and macOS, and an executor starts it on each target: the OpenAEV agent or your EDR. So these injects need an executor on their targets. When the inject carries documents or credentials, the command the executor runs hands the implant the inject's code too, so that it fetches them from the platform while the inject is in progress. See [Choose between the OpenAEV agent and your EDR](/openaev/use/executors/).

## See your injectors and their inject types

Open :menu[Integrations], **Active** tab. Each injector card shows its status and, under **Last Seen**, when the platform last heard from it:

- **Running**: the injector runs inside the platform and is started, or it is external and the platform heard from it in the last two minutes. An injector that runs inside the platform shows **Always on** under **Last Seen**.
- **Not responding**: XTM Composer started the external injector, but the platform has not heard from it for more than two minutes. Check its container and its **Logs** tab.
- **Stopped**: the injector was stopped from its page, whether XTM Composer or the platform runs it, or the external injector you run yourself has not called the platform for more than two minutes. A stopped injector, whether it runs inside the platform or not, shows **Never updated** under **Last Seen**, even when it ran before.

Open an injector to see its contracts, with their **Kill chains**, **Domains** and **Attack patterns**. On the page of a built-in injector, the health dot reads **Runs inside the platform** when you hover it. An injector from the catalog also shows, in its **Overview**, the **Commit hash** of the build it reported when it registered and, when XTM Composer runs it, the **Image digest** of its container: the digest tells which build runs behind a moving tag such as `latest`. An injector deployed by XTM Composer also has a **Logs** tab, with the last lines of its container and the lines XTM Composer adds, which start with `[XTM Composer]`: how the previous container ended after a crash or a restart, the last lines of the previous container after a redeployment, and `[XTM Composer] Image updated:` with the old and the new image digests when XTM Composer redeploys the injector on a new image of its `rolling` tag.

:::example[What Grand Meridian's Velvet Harbor scenario uses]
The scenario that replays Velvet Harbor against Grand Meridian Hotels uses four injectors:

| Inject | Injector | Kind |
| --- | --- | --- |
| The fake booking request for the European Hospitality Summit 2026, sent to the front desks | Phishing | Built in |
| The loader's PowerShell actions on the front-desk workstations | OpenAEV Implant, through the OpenAEV agent or Meridian EDR | Built in, needs an executor |
| A scan of the booking database server's exposed services | Nmap | External, run by XTM Composer |
| The incident case for the CERT, in OpenCTI | OpenCTI | From the catalog |

Only Nmap needs a container: the platform engineer deploys it from the **Available** tab, and it shows as **Running** in the **Active** tab. Once it has registered, its scan contracts appear in the inject picker of the scenario.
:::

::screenshot{id=openaev-integrations-injectors-deployed alt="The Active tab of Integrations filtered on injectors: the built-in Challenges, Email, Manual, Media pressure, OpenAEV Implant and Phishing injectors, all Running and Always on."}

## Create your own actions from an injector's contracts

Some injectors, the built-in **Manual** injector among them, accept contracts of your own, built from one of theirs: an action with its own name, attack patterns and domains, whose fields start with the values you set. Their contract list then has a **Create** button. Your role needs **Manage threat arsenal** to create and update an action, and **Delete threat arsenal** to delete one. The menu on the line of an action shows only when your role also has **Manage tenant settings**.

:::steps

1. Open :menu[Integrations], **Active** tab, then the injector.
2. Click **Create**. The **Create a new action** panel opens on **Select the template**: click the contract to start from.
3. In **Create the action**, enter the **Name** and pick at least one of the **Domains**. Add **Attack patterns** if the action plays a technique.
4. Optionally, set **Default execution threshold (minutes)**, from 1 to 1440: how long the injects of this action wait for their result before they time out. An inject that sets its own **Execution threshold (minutes)** overrides it. Left on **Default**, the injects follow the platform's **Inject execution threshold**, 10 minutes by default. A value out of range shows **The value must be between 1 and 1440**.
5. Each field of the template shows its **Type**. Set its **Default value**, the value an inject of this action starts with, and turn on **Read only** to keep it from being changed in the inject.
6. Click **Create**.

:::

The action shows in the injector's list of contracts. Its menu, on the right of the line, has **Update**, which opens **Update the action** with the same fields, its **Default execution threshold (minutes)** included, and **Delete**, which asks **Do you want to delete this action?**. Deleting an action also deletes the injects built on it, in every scenario, simulation and atomic test. On a contract the injector brings, **Delete** is greyed out, and **Update** changes only its **Attack patterns**, **Domains** and **Tags**.

::screenshot{id=openaev-injector-manual-create-action alt="The Create a new action panel of the Manual injector, on its first step, Select the template, with the Manual contract to start from."}

:::example[A duty manager call for the Velvet Harbor drills]
The exercise planner of Grand Meridian Hotels adds the same manual step to every Velvet Harbor drill: the front desk calls the hotel's duty manager. In :menu[Integrations], **Active** tab, the planner opens the **Manual** injector, clicks **Create**, then the **Manual** contract. The **Name** is `Call the duty manager`, the domain **Tabletop**. **Create** adds it to the injector's list, where the planner can rename it later with **Update**.

After the January 2026 drills, the team replaces this step with a crisis cell call. Before deleting the action, the planner checks that no scenario still needs it: **Delete** also removes every inject built on it.
:::

## What's next

- [Built-in injectors and their injects](/openaev/use/injectors/built-in/)
- [Install the OpenAEV agent on your endpoints](/openaev/use/agents/), for the injects that run on endpoints.
- [How integrations run](/deploy/integrations/how-they-run/) and [XTM Composer](/deploy/integrations/composer/), to deploy external injectors.
- [Build an injector](/develop/build/injector/), to write your own.
