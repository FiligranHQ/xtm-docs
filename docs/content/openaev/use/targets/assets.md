---
title: Add the assets your simulations target
description: Register your endpoints with agents, describe your other assets by category, import them, gather them in asset groups by hand or by rule, link them to each other and explore them in the graph.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer]
owner: docs-openaev
last_reviewed: 2026-12-01
migrated_from:
  - openaev:/usage/assets/
---

An asset is a system an inject acts on: a workstation, a server, a web application, a cloud resource, an AI agent. Hosts where an OpenAEV agent runs register themselves; you describe the others by hand or import them. Asset groups then gather the assets an inject should hit together, such as every front-desk workstation, either by hand or with a rule that keeps the group current. This page builds that inventory. How targets reach injects is explained in [How injects reach assets and people](/openaev/use/targets/).

::diagram{id=openaev-assets-sources}

## Before you start

- Your role has **Access assets** to see :menu[Assets] and :menu[Asset groups], **Manage assets** to create, import and change assets and groups and to link assets to each other, and **Delete assets** to delete them.
- To register endpoints with an agent, the agent is installed on them: see [Install the OpenAEV agent on your endpoints](/openaev/use/agents/). **Install simulation agents** in the top bar shows the commands to the roles that have **Install agent**.

## Let agents register your endpoints

When an OpenAEV agent starts on an endpoint, the endpoint appears in :menu[Assets] as a **Host**, named after its hostname, with its **Platform**. The agent then keeps its **Hostname**, **IP Addresses**, **MAC Addresses**, **Architecture** and **Seen IP address** up to date. An agent that reports a MAC address OpenAEV already knows updates that asset instead of creating another one. Addresses you add by hand stay; the agent only adds its own.

An inject can add hosts too: when its injector reports the hosts it found, OpenAEV creates each one it does not know yet as an asset of the tenant. A host is known when its external reference matches, or its hostname with one of its IP or MAC addresses. Two injects that report the same host at the same time, such as two discovery scans of one simulation, create it once.

The **Status** column tells whether the asset can run injects that need an agent:

| Status | Meaning |
| --- | --- |
| **Active** | At least one of its agents contacted OpenAEV in the last hour |
| **Inactive** | Its agents have been silent for more than an hour: check the agent's service on the endpoint |
| **Agentless** | No agent runs on it: injects that run commands through an agent cannot act on it, while injects that work from outside, such as a scan, can |
| **Stale** | Its agents have not reported for longer than your tenant's threshold, whatever their own status: hover the icon next to it for the last contact and the threshold |

**Stale** is off by default. An administrator turns it on for a tenant through the API, with the tenant setting `asset_stale_after_days`, a number of days. The status turns **Stale** as soon as the threshold passes; every hour, OpenAEV also sends one update event per asset that just turned stale, for notifications and the stream. Only agents mark an asset as seen, so an asset without an agent never turns **Stale**. A stale asset leaves that status as soon as one of its agents reports again.

The same host can run several agents, for example the OpenAEV agent as a service and as a user session, or an EDR used as executor. Its page lists each one under **Agents**: the account it runs as, its executor, its status, then its **Privilege**, **Deployment**, **Version** and **Last Seen**.

OpenAEV tells agents apart by host, executor, account, **Privilege** and **Deployment**. Installing the agent again with the same account and mode updates the existing agent; installing it with another account or mode adds one to the host. Agents of the Caldera executor are the exception for the host: OpenAEV matches them by hostname and IP address instead of MAC address.

::screenshot{id=openaev-assets-list alt="The Assets list, by name: the booking database server booking-db-01, then the front-desk workstations fd-barcelona-03, fd-madrid-02, fd-nice-04 and fd-paris-01, each a host."}

## Describe an asset by hand

Describe the assets no agent registers: a web application to scan, a cloud resource, a network device, an account, an AI agent to test.

:::steps
1. Open :menu[Assets] and click **Create**. The **Create a new asset** panel opens on the **Category** step.
2. Choose the category of the asset. It decides the fields of the next step:

   | Category | For | Its own fields |
   | --- | --- | --- |
   | **Host** | A physical or virtual machine, server or workstation | **Platform** and **Architecture** (required), **Hostname**, **IP Addresses**, **MAC Addresses**, **Internet-facing**, **End of Life** |
   | **Web application** | A website, web API or web service | **URL** (required), **Hostname**, **IP Addresses**, **Internet-facing** |
   | **Cloud resource** | A compute, storage, database, network or serverless resource | **Cloud provider** and **Native type** (required), **Region**, **Account ID**, **Resource ID / ARN**, **URL**, **IP Addresses**, **Internet-facing** |
   | **Container / Workload** | A container, an image, a Kubernetes object, a serverless function | **Image**, **Architecture**, **Hostname**, **IP Addresses**, **Internet-facing** |
   | **Network device** | A router, switch, firewall or load balancer | **IP Addresses** (required), **Vendor**, **Model**, **Hostname**, **MAC Addresses**, **Internet-facing** |
   | **Mobile device** | A smartphone or a tablet | **Platform** (iOS or Android, required), **OS version**, **IP Addresses**, **MAC Addresses** |
   | **IoT / OT device** | A sensor, camera, PLC or SCADA system | **IP Addresses** (required), **Vendor**, **Model**, **Protocol**, **MAC Addresses** |
   | **Identity** | A user, service account, group or role | **Person**, **Identity provider**, **Principal / email** |
   | **SaaS application** | A software-as-a-service application or tenant | **Vendor**, **URL**, **Internet-facing** |
   | **AI target** | A language model, AI agent, MCP server or RAG pipeline to test | **Provider** (required), **Modality**, **Model**, **Endpoint URL**, **System prompt (optional)**, **API token credential** |
   | **Source code** | A code repository, pipeline or package your teams build and ship | **URL**, **Internet-facing** |
   | **Generic asset** | Anything that fits no other category yet | **Hostname**, **URL**, **IP Addresses**, **Internet-facing** |

3. Enter the **Name**, and optionally a **Description** and a **Subcategory** (required for a cloud resource; an AI target and a generic asset have none), such as **Server** or **Workstation** for a host, or **Code repository**, **CI/CD pipeline**, **Package registry** or **Software package** for source code.
4. Fill in the fields of the category. On a host, **Platform** starts at Linux and **Architecture** at x86_64: set them to the real ones, because injects that run commands pick their command by platform and architecture. Turn on **End of Life** for a host its vendor no longer supports: it changes nothing in how injects run, but a dashboard list widget can show it as a column, to find the hosts to replace among those a simulation got through. The endpoint pickers of injects can filter on it; the list of assets cannot.

   On an AI target, **API token credential** holds the token that reaches it: click **Choose a credential** and pick a credential of **Type** **API**, whose **API token** field holds the token, created first in :menu[Credentials] (see [Credentials are not targets](/openaev/use/targets/#credentials-are-not-targets)). The list offers no other kind, and the field shows only when your role has **Access credentials**. Leave it empty for a target that needs no authentication. The asset keeps only a reference to the credential: an injector that tests AI targets gets the token from OpenAEV when the inject runs. An AI target that had a token before the upgrade to 3.261221.0 lost it: choose a credential for it, as [AI target tokens replaced by credentials](/deploy/upgrade/breaking-changes/#openaev-3-261221-0) explains.

   On a category with both a **Hostname** and **IP Addresses**, the button beside **IP Addresses**, **Resolve IP from hostname**, looks the hostname up from the OpenAEV server and adds the addresses it finds to the list. Its tooltip reads **Set a hostname to resolve its IP** until you enter one. An administrator can limit it to public addresses with `openaev.asset.hostname-resolution-allow-internal-targets` set to `false`: private, loopback, link-local and other internal addresses are left out, and a hostname with no public address adds nothing. OpenAEV defaults to `true`, and xtm-docker does not set it. See the [configuration reference](/reference/openaev/configuration/#openaev-asset).
5. Set the **Criticality**: **Very High**, **High**, **Medium**, **Low** or **Unknown**, the default. It ranks the assets in lists and filters, and asset groups can select by it.
6. Add **Tags**, then click **Create**.
:::

The asset appears in the list with its **Category**, its **Criticality** and, once injects have run on it, its **Posture score**: among its expectations that succeeded or failed, the share that succeeded (pending and partial ones do not count). A host created by hand shows as **Agentless** until an agent reports one of its **MAC Addresses**: an agent whose MAC address OpenAEV does not know creates a new asset instead, so enter the MAC addresses of a host before installing the agent on it.

To change or delete an asset, open the menu at the end of its line and choose **Update** or **Delete**. Select several lines to delete them together.

When you update an asset, its **Category** field moves it to another category. The form then shows the fields of the new category, required ones included, and clears a **Subcategory** of the old one. The update form of an AI target has no **Category** field, and no other asset can become one. **Edit classification** does move an AI target to the category you choose when the selection includes it: leave AI targets out of the selection.

### Reclassify several assets at once

Fix the category, subcategory, URL, criticality or tags of many assets in one go, such as hosts imported without their real category.

:::steps
1. In :menu[Assets], select the lines of the assets, or **Select all** to take every asset of the filtered list.
2. Click **Edit classification** in the toolbar above the list.
3. Set the fields to change: **Category**, **URL**, **Criticality** and **Tags to add**. **Subcategory** shows once you choose a category. A field you leave empty keeps each asset's own value.
4. Click **Update**.
:::

Set at least one field. **Tags to add** adds tags to each asset and removes none. An asset moved to **Web application** without a **URL** asks for one the next time you update it.

The dialog has no **Internet-facing** field. To mark many assets as internet-facing at once, use the bulk update of the API (`PUT /api/assets/bulk`, with `asset_internet_facing`), or import them from a CSV file with that column: see [Import hosts from a CSV file](#import-hosts-from-a-csv-file).

::screenshot{id=openaev-assets-edit-classification alt="The Edit classification dialog for two selected front-desk workstations: it counts the selected assets, then shows the Category, URL, Criticality and Tags to add fields, empty so that each asset keeps its values."}

## Import hosts from a CSV file

To create many hosts at once, click **Import** above the list and choose a CSV file. Each line becomes an asset, with the columns `asset_name`, `asset_description`, `asset_hostname`, `asset_ips`, `endpoint_platform`, `endpoint_arch`, `asset_mac_addresses`, `asset_tags` and `endpoint_is_eol`. IP and MAC addresses are JSON lists, and tags a JSON list of names and colors.

Five optional columns follow: `asset_category`, `asset_subcategory`, `asset_url`, `asset_internet_facing` and `asset_marking_definitions`. The first two take the values of the API, such as `WEB_APPLICATION` and `WEBSITE`; `asset_internet_facing` takes `true` or `false`. A line without a category becomes a **Host**. Leave `asset_marking_definitions` empty unless markings are turned on: with markings off, a file that fills it is refused. The simplest way to get the format right is to export a few hosts first with **Export this list**, and edit that file. **Export this list** needs **Access assets** in every tenant the list covers: read across several tenants, a role that lacks it in one of them gets an error instead of the file. The export writes a text cell that starts like a spreadsheet formula, such as with `=`, `+`, `-` or `@`, behind a single quote, so that a spreadsheet shows it as text; the import takes that quote off again.

With markings off, the default, OpenAEV checks every line of a UTF-8 CSV file before it creates any asset, and one line it cannot read refuses the whole file. The **Import endpoints** dialog then reads **The file was not imported.**, followed by the line, the reason and the column, such as `Row 3 cannot be imported: invalid value in asset_hostname`. A line is refused when:

- its `asset_name` is empty;
- its hostname, when set, is not a valid host name, with letters, digits, hyphens and dots only;
- its IP addresses are not a JSON list of valid IPv4 or IPv6 addresses, or its MAC addresses not a JSON list: an empty cell is refused, an empty list `[]` is not;
- its tags are not a JSON list of tags that each have a name;
- its subcategory does not belong to its category, or its platform, architecture or category is not a value OpenAEV knows.

Fix the line in your file and import it again: with markings off, nothing of the refused file was created.

When an administrator turns markings on (`MARKING` in `openaev.enabled-dev-features`), OpenAEV creates every valid line instead, and the dialog lists the skipped ones with their reason and values. Click **Download skipped rows** to get them as a file: fix and import only those lines again, since the others were created.

## Gather assets in an asset group

An asset group is what most injects target: one inject on a group runs on each of its assets. A group takes its members in two ways, which add up: the assets you add by hand, and the assets that match its rule.

:::steps
1. Open :menu[Asset groups] and click **Create**. The **Create a new asset group** panel opens.
2. Enter the **Name**, and optionally a **Description** and **Tags**.
3. Under **Rule**, add the filters that select the assets. Leave the rule empty to choose every member by hand. A rule can filter on:
   - what describes the asset: **Tags**, **Name**, **Description**, **External reference**, **Category**, **Subcategory**, **Criticality** and **Status** (**Active**, **Inactive**, **Agentless** or **Stale**)
   - its exposure and its cloud: **Internet-facing**, **Cloud provider**, **Cloud region** and **Cloud native type**
   - its network: **Hostname**, **IP addresses**, **Seen IP Address**, **MAC Addresses** and **URL**
   - its system: **Platform** and **Architecture**. Hosts have both, mobile devices a platform and containers an architecture; the other assets you describe by hand hold Unknown, and AI targets are left out of a rule on them.
4. Click **Create**.
5. To add assets by hand, open the menu at the end of the group's line, choose **Manage assets**, and add them.
:::

Open the group to check its members: the list shows both kinds. The rule is evaluated each time the group is read, so a host that registers tomorrow and matches it joins the group, and the scenarios that target the group, without anyone editing them. A rule selects the hosts of the group's own tenant. Read from a view that covers several tenants, the group can also show the matching assets of the other tenants, so keep a rule's tags and names specific to its tenant.

A rule on **Tags** follows the way your team already labels its assets: tag a server `velvet-harbor`, and every group whose rule selects that tag gets it, whatever its category.

::screenshot{id=openaev-asset-group-tag-rule alt="The page of the asset group Velvet Harbor targets: its rule selects the tag velvet-harbor, and its assets list holds the two servers carrying that tag, booking-db-01 and booking-web-01."}

A new tenant already holds asset groups by platform and architecture, such as **All Windows x86_64** or **All Linux arm64**, which the default asset rules of OpenCTI scenarios use. See [Set default asset groups by scenario tag](/openaev/configure/asset-rules/).

::screenshot{id=openaev-asset-group-create alt="The Create a new asset group panel, with its name, description and tags, and the rule that adds every endpoint matching a filter."}

## Read an asset

Click an asset to open its page. Its header counts its **Agents** (on a host, a mobile device or an asset an agent runs on), **Findings**, **Injects played** and **Expectations tested**. The **Overview** tab gives its **Asset Information**, its network details, the **Asset groups** it belongs to, its **Relationships** with other assets (see [Link assets to each other](#link-assets-to-each-other)), its agents, and the findings, expectations and injects that concern it. Its findings list shows, under **Sources**, the injectors that found each finding: see [Findings](/openaev/use/findings/). The **Graph** tab draws the asset among what is linked to it: see [Explore an asset or an asset group in the graph](#explore-an-asset-or-an-asset-group-in-the-graph). The **Statistics** tab draws its **Posture score over time** and **Injects played over time**: the asset that keeps failing is the one to look at.

**Injects played** holds the atomic tests and simulation injects that concern the asset. An inject counts when it targeted the asset, directly or through a group it was added to by hand. It also counts when it left proof of a run there: its expectations on the asset, a run that one of the asset's agents completed, or a run where an injector reached the asset and got an answer. An agent that was inactive, or a run that ended in an error or a timeout, is no proof. That proof covers the asset groups that take the asset through their rule, and the injects that have no expectations, such as a scan. **Injects played** can then count more injects than **Expectations tested** and the **Posture score**, which come from expectations only.

A script reads the same addresses through the API: the asset and endpoint searches, `POST /api/assets/search` and `POST /api/endpoints/search`, return the `asset_ips`, `asset_seen_ip` and `asset_mac_addresses` of each asset.

:::example[Prepare the assets of the Velvet Harbor replay]
At Grand Meridian Hotels, the OpenAEV agent runs on the front-desk workstations of its hotels in France and Spain, from `fd-paris-01` to `fd-barcelona-03`, and on the booking servers `booking-db-01` and `booking-web-01`, tagged `velvet-harbor`: they appear as **Host** assets, **Active**. The validation engineer then adds by hand:

| Field | Booking portal | Shared night audit account |
| --- | --- | --- |
| Category | **Web application** | **Identity** |
| **Name** | `Booking portal` | `night.audit` |
| **Subcategory** | Website | User account |
| **URL** | `https://booking.grand-meridian.example` | |
| **Identity provider** | | `Active Directory` |
| **Principal / email** | | `night.audit@grand-meridian.example` |
| **Criticality** | **Very High** | **High** |
| **Internet-facing** | On | |
| **Tags** | `velvet-harbor` | `velvet-harbor` |

Then the asset group **Front desk workstations**, with the **Rule** hostname starts with `fd-`. When the new hotel in Lyon installs the agent on `fd-lyon-01` next month, the workstation joins the group, and the weekly Velvet Harbor simulation covers it.

Last, the asset group **Velvet Harbor targets**, with the **Rule** **Tags** contains `velvet-harbor`. It gathers the booking servers `booking-db-01` and `booking-web-01`, the **Booking portal** and the `night.audit` account: the hosts and the assets described by hand, in one group, from the tag alone.
:::

::screenshot{id=openaev-asset-detail alt="The page of fd-barcelona-03 on its Overview tab, beside the Graph and Statistics tabs: one agent, no injects played yet, its description, criticality Medium and tag front-desk, its network details, the asset groups it falls in, Front desk workstations among them, no linked asset under Relationships, and its Active OpenAEV agent."}

## Link assets to each other

A link records how two assets relate: the booking web front reaches the database server, an account has a session open on a workstation. OpenAEV shows it on the page of both assets and draws it in the graph, where **Find a path from here** can follow it from one asset to the other.

:::steps
1. Open the asset and, on its **Overview** tab, click **Manage links** in the **Relationships** section. The **Manage links** panel opens.
2. Choose the **Link type**, read from this asset to the one you pick next. The asset at the other end reads the link the other way round:

   | **Link type** | This asset | The other asset reads |
   | --- | --- | --- |
   | **Connects to** | Reaches the linked asset over the network | **Connected from** |
   | **Depends on** | Needs the linked asset to work | **Depended on by** |
   | **Hosts** | Runs the linked asset on its own hardware or hypervisor | **Hosted by** |
   | **Logged on** | Has a user session open on the linked asset | **Has a session from** |
   | **Runs on** | Is installed and executed on the linked asset | **Runs** |
   | **Uses** | Calls a service the linked asset provides | **Used by** |

3. In **Linked asset**, type the beginning of a name and pick the asset. Every asset of the tenant but the security platforms can be linked, whatever its category. The list leaves out the asset itself and the assets it already has a link of this type to.
4. Click **Add link**.
:::

The link joins **Linked assets** in the panel. On the **Overview** of each asset, **Relationships** lists the links by type and direction, outgoing first, with the other asset as a chip that opens its page; a line shows five assets, and a button shows the others. To remove a link, click **Remove link**, the trash icon at the end of its line in **Manage links**, from either asset. Deleting an asset deletes its links. Without **Manage assets**, **Relationships** is read-only.

In the graph, a link is a **Linked to** arrow from the asset you added it from. Several links between the same two assets draw one arrow; their types are on the asset pages.

::screenshot{id=openaev-asset-links alt="The Manage links panel of booking-web-01: the Link type Connects to, the Linked asset booking-db-01 picked, the Add link button, and no linked asset yet."}

:::example[Record how the booking web front reaches the database]
The discovery of the Velvet Harbor path found that `booking-web-01` reaches the PostgreSQL port of `booking-db-01`, `10.20.8.15:5432`. The validation engineer of Grand Meridian Hotels opens `booking-web-01`, clicks **Manage links**, keeps the **Link type** **Connects to**, picks `booking-db-01` in **Linked asset** and clicks **Add link**. They then open the `night.audit` account and add a **Logged on** link to `fd-paris-01`, the workstation where the night auditor's session stays open. The **Relationships** of `booking-db-01` now read **Connected from** `booking-web-01`, and those of `fd-paris-01` **Has a session from** `night.audit`.
:::

## Read the results of an asset group

An asset group's page shows how the group held up against the injects that targeted it, in simulations and atomic tests. Open :menu[Asset groups] and click the group. Its header counts its **Assets**, **Findings**, **Injects played** and **Expectations tested**. The **Overview** tab gives its **Rules**, its **Assets**, then the **Findings**, **Expectations** and **Injects played** that concern it; the **Graph** tab draws the group among its assets and the injects that targeted it, as in [Explore an asset or an asset group in the graph](#explore-an-asset-or-an-asset-group-in-the-graph); the **Statistics** tab draws its **Posture score over time** and **Injects played over time**.

The **Expectations** list gives each run of an inject one row per member asset, and one highlighted row whose **Target** reads **Asset group (overall)**: the result of the group as a whole, computed from the rows of its assets. The **Inject** comes first, then the **Target**, which tells the rows apart, the **Security platforms** whose results scored the row, the **Type**, the **Result**, the **Score** out of the expected score, and the **Date**. On the **Asset group (overall)** row, **Security platforms** gathers the platforms that reported on its assets, agentless assets included. Click a row to open the result of its inject on that target.

::screenshot{id=openaev-asset-group-expectations alt="The Expectations of the asset group Booking servers after the booking database export: a highlighted Asset group (overall) row and a row for booking-db-01 for each of prevention and detection, with Meridian EDR in their Security platforms."}

:::example[Check the booking servers after the export test]
The validation engineer of Grand Meridian Hotels runs the atomic test `Booking database export on Booking servers` on the asset group **Booking servers**, which holds `booking-db-01`. Once Meridian EDR has answered, the group's **Expectations** show, for **Prevention** and for **Detection**, a row whose **Target** is `booking-db-01` and a highlighted **Asset group (overall)** row, all with Meridian EDR under **Security platforms**. When `booking-web-01` joins the group, the next run adds its own rows, so a server the EDR missed is named on its row, not hidden in the group's result.
:::

## Explore an asset or an asset group in the graph

The **Graph** tab of an asset or an asset group draws it in the center of what is linked to it, so that you see at once where it stands and what hit it. The tab and the **Explore in graph** button of the header show when your role has **Access assets**.

| Page | What the graph draws around it |
| --- | --- |
| Asset | The asset groups it belongs to, by hand or by rule (**Member of**), the person of an identity (**Identity of**), the assets it's linked to (**Linked to**), the steps of attack paths that reach it (**Attack step**), the findings found on it (**Found on**), and the injects that targeted it (**Targets**) |
| Asset group | Its assets, added by hand or selected by its rule, and the injects that targeted it |

An inject is colored by the worst result of its expectations on that target, so the injects that got through stand out.

::screenshot{id=openaev-asset-graph alt="The Graph tab of booking-web-01: the server in the center, linked to the asset groups it belongs to, Velvet Harbor targets among them, to the inject Discover the booking web front that targeted it, and to the findings found on it."}

- Select a node to open its panel: its type, its **Failed expectations** and **Findings** counts, **Open** to go to its page, and **Expand** to add what is linked to it. Double-click a node to expand it too.
- **Expand by relation** adds one kind of neighbor only, and **Find a path from here** links two nodes, through the links between assets among others.
- **Open in full screen**, at the top right of the tab, and **Explore in graph**, the graph icon of the header, open the same asset or group on the full :menu[Graph] page.

:::example[See what surrounds the booking web front]
After the chained run `Velvet Harbor path - booking web front to database`, the validation engineer of Grand Meridian Hotels opens `booking-web-01` and its **Graph** tab. Around the server are the asset groups it belongs to, among them **Velvet Harbor targets**, which takes it through its tag, the inject **Discover the booking web front**, which targeted it, and the findings found on it. The **Connects to** link recorded earlier draws `booking-db-01` beside it. The engineer selects `booking-db-01` and clicks **Expand**: the database server brings its own groups, findings and injects, and the engineer sees whether the run went past the web front.
:::

## What's next

- [Organize the people your injects target](/openaev/use/targets/people/): the other half of the targets.
- [Set default asset groups by scenario tag](/openaev/configure/asset-rules/): target groups without picking them on each inject.
- [Build a scenario that replays an attack](/openaev/use/scenarios/build/): aim injects at your assets.
