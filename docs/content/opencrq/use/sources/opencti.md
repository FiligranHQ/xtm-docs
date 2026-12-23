---
title: Connect OpenCTI with a Live Stream
description: Feed OpenCRQ the threat actors, campaigns and techniques your OpenCTI knows, through a Live Stream OpenCRQ creates at start or one of your own, kept current as analysts change them.
sidebar_position: 1
doc_type: how-to
products: [opencrq, opencti]
personas: [admin, risk-manager, cti-lead]
owner: docs-opencrq
last_reviewed: 2026-11-30
---

OpenCRQ prices a risk scenario from the threat actors that target your sector and your country and pursue the scenario's outcome. The OpenCTI connector subscribes to an OpenCTI Live Stream and keeps those threats current: a threat created, edited, renamed, merged or deleted in OpenCTI changes the same way in OpenCRQ, and the scenarios it reaches are priced again. Once the deployment gives OpenCRQ the URL of your OpenCTI and a token, OpenCRQ creates its own stream there and binds it to your tenant, at start and again every few minutes until the tenant is connected. This page sets that up, shows how to bind a stream of your own instead, and checks what arrives. To see where threats weigh in the price, read [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).

::diagram{id=opencrq-connect-opencti}

## What the connector reads

The connector reads four kinds of object from the stream:

- **Threats**: intrusion sets, threat actors (groups and individuals) and campaigns. OpenCRQ stores a threat actor group and an individual threat actor as one threat type.
- **`uses` and `targets` relationships** of those threats: the techniques they use, and the sectors, countries and CVEs they target. These are the claims OpenCRQ scores.
- **`attributed-to` relationships** between two threats, such as a campaign attributed to an intrusion set. One toward anything else is ignored.
- **The identities that authored those relationships**, so that each claim is attributed to who made it.

When the stream carries them, the connector also reads the malware a threat `uses`, with its name and types, and the reports that cite a threat, with their title, labels, publication date and the start of their description. OpenCRQ reads them with the threat's own description, motivations and goals to give each threat a probability per attack outcome. A stream without them still delivers, and each threat is then assessed from less.

The labels of a threat count too. An analyst who knows that a group records encrypted traffic to read it later puts the label `harvest-now-decrypt-later` on it in OpenCTI, in upper or lower case: OpenCRQ then gives the threat a probability of 90 % for the **Harvest Now, Decrypt Later** outcome. A campaign that carries the label passes it to the threats it is attributed to. When the label is added to or removed from a campaign, or the campaign is deleted, OpenCRQ assesses those threats again. See [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

The connector asks OpenCTI for the relationships its rules engine inferred too, always: no setting turns this off. With the rules engine off in OpenCTI, there are none and nothing changes. With it on, the inferred relationships come with the ones analysts asserted: the stream carries more, and OpenCRQ stores more claims per threat. Whether a claim counts is decided by the confidence threshold of the tenant, in :menu[Settings > Engine > Threat Relevance]: see [Set how OpenCRQ weighs threats, controls and assets](/opencrq/configure/quantification-engine/).

## Before you start

- In OpenCTI, a user for OpenCRQ, with the **Access data sharing** capability and read access to every marking definition applied to the threats, their relationships and the identities that authored them. OpenCTI leaves out of the stream a relationship whose source or target this user cannot read, and OpenCRQ cannot tell that gap from a narrow filter.
- For OpenCRQ to create its Live Stream itself, the same user also has **Manage data sharing** (`TAXIIAPI_SETCOLLECTIONS`), or **Bypass all capabilities** (`BYPASS`). Without either, you create the stream and bind it yourself.
- For OpenCRQ to read OpenCTI as each person, to show them the marked threats OpenCTI lets them read and to look their threats, CVEs and assets up there, your OpenCTI is registered with the same XTM One as OpenCRQ, and the person has an OpenCTI account under the same email address as in OpenCRQ: see [Choose whose OpenCTI rights decide which threats members read](#choose-whose-opencti-rights-decide-which-threats-members-read) and [Open the same object in OpenCTI](#open-the-same-object-in-opencti).
- The deployment of OpenCRQ carries the OpenCTI URL and that user's token for your tenant. Set both together, with a valid URL: with one alone, OpenCRQ does not start. Until the deployment carries them, the connector page shows **Unavailable** and says **Add this connector to your deployment configuration to use it.** See [Give OpenCRQ the URL and the token](#give-opencrq-the-url-and-the-token).
- To bind a stream yourself, turn the connector on or off, reconnect it or reset it, your role in OpenCRQ has the **Manage Security** capability. To create a stream of your own, you have **Manage data sharing** in OpenCTI.

## Give OpenCRQ the URL and the token

The credentials are not stored in OpenCRQ's database: the deployment sets them per tenant, as two environment variables keyed by the tenant's id, and the connector reads that tenant's entry only. The tenant's id is the first segment of the address of OpenCRQ once you are signed in to that tenant. Until the deployment carries them, **Configure** on the **OpenCTI** tile of the **Threats** step of **Get started** shows both variables with that id filled in, and **Copy** copies them. For the tenant OpenCRQ creates at its first boot, the id is `INITIAL_TENANT__ID`, so you can write the variables before that boot: see [Run several tenants in one platform](/opencrq/administer/tenants/).

| Variable | What it holds |
| --- | --- |
| `CONNECTORS__OPENCTI__<tenant-uuid>__URL` | The base URL of the OpenCTI instance |
| `CONNECTORS__OPENCTI__<tenant-uuid>__TOKEN` | The API token of the OpenCTI user for OpenCRQ. Pass it through a secret store |

After a restart with both set, the **OpenCTI** card moves to the **Deployed** tab of :menu[Integrations], and OpenCRQ sets up its stream. See the [configuration reference](/reference/opencrq/configuration/#connectors) for every connector's variables.

## Let OpenCRQ create and bind its stream

At every start, for each tenant whose URL and token the deployment carries, a background job of OpenCRQ looks in that OpenCTI for the Live Stream it manages. While the tenant is not connected, OpenCRQ runs that job again every 5 minutes. An OpenCTI that starts after OpenCRQ, or a token granted **Manage data sharing** later, connects without a restart. Each run tries up to 3 times when OpenCTI is still starting; a refused token waits for the next run.

- **When there is none**, it creates it, named `OpenCRQ threat feed`, started and not public. Its filter is the one of [Create your own Live Stream in OpenCTI](#create-your-own-live-stream-in-opencti), with `Report` among the entity types and `Malware` among the targets of `uses`.
- **When its filter differs from OpenCRQ's**, because someone edited it in OpenCTI or an older version of OpenCRQ made it, OpenCRQ puts its own filter back. A stream made by a newer version of OpenCRQ is left as it is, so two versions sharing one OpenCTI do not undo each other. The stream's description in OpenCTI warns that edits to its filter are replaced at OpenCRQ's next start. OpenCRQ recognizes the stream by a marker in that description, not by its name: a renamed stream is still found.
- **When the tenant has no stream and no service account bound**, OpenCRQ binds that stream under a service account it creates, `OpenCTI (deployment)`, in the **Connectors** group, and turns the connector on. The stream then replays its history: see [What comes in, and when](#what-comes-in-and-when).
- **When the stream OpenCRQ bound is gone**, deleted in OpenCTI for instance, OpenCRQ creates its stream again, provided the token holds **Manage data sharing**, moves the binding to it, and reads it from its beginning. A connector you turned off stays off.
- **When the stream OpenCRQ bound stopped on a rejected token**, OpenCRQ turns the connector back on once the token answers again, from where the stream stopped.

Tenants that share one OpenCTI share its managed stream: OpenCRQ creates it once. A binding made in **Configure integration** is never moved nor turned back on, though OpenCRQ still creates or updates its own stream in OpenCTI. One exception: a binding that holds exactly what OpenCRQ would bind, the `OpenCTI (deployment)` account on OpenCRQ's own stream, is taken back as OpenCRQ's, and recovers as described in the last two cases. **Configure** binds any other stream at any time: see [Bind the stream to your tenant](#bind-the-stream-to-your-tenant). A tenant the deployment names but the platform does not hold is skipped.

Each run is an `opencti-deployment-stream` job, listed in :menu[Settings > Jobs]. While a tenant is not connected yet, the errors and logs of its last run say why: see [Follow the background jobs and run one again](/opencrq/administer/background-jobs/).

An earlier version of OpenCRQ may have left a second stream with its marker in the same OpenCTI. OpenCRQ manages the one made by the newest version, and does not delete the other. A binding OpenCRQ made on that other stream moves to the managed one; a binding made in **Configure integration** stays. Delete the duplicate in OpenCTI once no tenant reads it.

Every object the stream brings keeps its OpenCTI markings, so a person reads a threat only when OpenCTI lets them, or lets the connector's user, as the connector's **Threat visibility** decides: see [Choose whose OpenCTI rights decide which threats members read](#choose-whose-opencti-rights-decide-which-threats-members-read) and [Limit what people see with markings](/opencrq/administer/users-and-roles/#limit-what-people-see-with-markings).

When the token's user lacks **Manage data sharing**, OpenCRQ creates and updates nothing in OpenCTI. A managed stream that is already current is still bound, since OpenCRQ does not need to change it. Otherwise, on a tenant with nothing bound, the connector stays idle and its **Stream** tab says **OpenCRQ could not create its Live Stream in OpenCTI: the deployment's token lacks the Manage data sharing capability.** With **Manage Security**, the banner adds what to do: grant the capability to that token's user, and OpenCRQ connects within a few minutes, with no restart; or press **Configure** to choose a stream.

## Create your own Live Stream in OpenCTI

Create a stream yourself when the token cannot have **Manage data sharing**, or when you want a narrower filter than OpenCRQ's, such as intrusion sets alone. You then bind it in **Configure integration**.

OpenCRQ requests the stream without the objects each event depends on, so OpenCTI sends what the filter admits and nothing else. The filter must therefore admit the relationships, not only the threats. For each threat type it admits (`Intrusion-Set`, `Threat-Actor-Group`, `Threat-Actor-Individual`, `Campaign`), it admits:

- `uses` from that type to an `Attack-Pattern`,
- `targets` from that type to a `Location`, a `Sector` and a `Vulnerability`,
- and, when it admits two threat types or more, `attributed-to` from a campaign to an intrusion set or a threat actor, and from an intrusion set to a threat actor.

This filter is a group of alternatives, each one a set of conditions that all apply:

```json
{
  "mode": "or",
  "filters": [],
  "filterGroups": [
    {"mode": "and", "filterGroups": [], "filters": [
      {"key": ["entity_type"], "operator": "eq", "mode": "or", "values": ["Intrusion-Set", "Threat-Actor-Group", "Threat-Actor-Individual", "Campaign"]}
    ]},
    {"mode": "and", "filterGroups": [], "filters": [
      {"key": ["entity_type"], "operator": "eq", "mode": "or", "values": ["targets"]},
      {"key": ["fromTypes"], "operator": "eq", "mode": "or", "values": ["Intrusion-Set", "Threat-Actor-Group", "Threat-Actor-Individual", "Campaign"]},
      {"key": ["toTypes"], "operator": "eq", "mode": "or", "values": ["Location", "Sector", "Vulnerability"]}
    ]},
    {"mode": "and", "filterGroups": [], "filters": [
      {"key": ["entity_type"], "operator": "eq", "mode": "or", "values": ["uses"]},
      {"key": ["fromTypes"], "operator": "eq", "mode": "or", "values": ["Intrusion-Set", "Threat-Actor-Group", "Threat-Actor-Individual", "Campaign"]},
      {"key": ["toTypes"], "operator": "eq", "mode": "or", "values": ["Attack-Pattern"]}
    ]},
    {"mode": "and", "filterGroups": [], "filters": [
      {"key": ["entity_type"], "operator": "eq", "mode": "or", "values": ["attributed-to"]},
      {"key": ["fromTypes"], "operator": "eq", "mode": "or", "values": ["Campaign", "Intrusion-Set"]},
      {"key": ["toTypes"], "operator": "eq", "mode": "or", "values": ["Intrusion-Set", "Threat-Actor-Group", "Threat-Actor-Individual"]}
    ]}
  ]
}
```

To bring intrusion sets alone, keep only `Intrusion-Set` in the three lists of threat types and drop the `attributed-to` group. A relationship is named by `entity_type` and narrowed by `fromTypes` and `toTypes`: the stream filter has no `relationship_type` key.

The filter editor of the OpenCTI interface does not build groups inside a group, so create the stream with the GraphQL API of OpenCTI, as a user with **Manage data sharing**. The `filters` field takes the filter above as a string; `stream_live: true` creates the stream already started:

```graphql
mutation CreateRiskQuantificationStream($input: StreamCollectionAddInput!) {
  streamCollectionAdd(input: $input) { id name stream_live }
}
```

The stream then shows in **Data > Data sharing > Live streams** of OpenCTI, with its **Stream ID**. Leave it not public, as OpenCRQ's own stream is: anyone who has the address of a public stream reads it without a token. Leave out origin filters: OpenCTI does not replay the history of a stream that has them, so the threats already in OpenCTI would never reach OpenCRQ. For the rest of what a stream shares, see [Share knowledge with your security tools](/opencti/use/share/feeds/#create-a-live-stream).

## Bind the stream to your tenant

Bind a stream yourself when OpenCRQ could not create its own, when you created a stream of your own, or to change the stream a tenant reads. The connector writes the threats it receives as a service account of the tenant: the panel creates one with the integration, or binds one the tenant already has. See [Let integrations sign in with service accounts](/opencrq/administer/service-accounts/).

:::steps
1. Open :menu[Integrations], stay on the **Deployed** tab, and click the **OpenCTI** card, under **Threat intelligence**.
2. Click **Configure**. The **Configure integration** panel lists the Live Streams the token can read.
3. Choose the stream in **Live Stream**. OpenCRQ judges its filter before you save: **Delivers threat actors** when it admits the threats and every relationship of theirs OpenCRQ scores: `uses` to an attack pattern, `targets`, and `attributed-to`. The malware and the reports do not count in this judgment. The filter shows below, in a **Readable** and a **Raw** tab.
4. Under **Service account**, choose the account the connector writes as:
   - **Create a new service account**: OpenCRQ creates it in the **Connectors** group when you save, under the **Service account name** you enter, `OpenCTI connector` by default.
   - **Use an existing service account**: pick one of the tenant's accounts in **Service account**.

   A tenant with no account to reuse offers the new one alone. A connector that already writes as an account opens on that account.
5. Under **Threat visibility**, keep **By each member's rights in OpenCTI**, or choose **As the service account**: see [Choose whose OpenCTI rights decide which threats members read](#choose-whose-opencti-rights-decide-which-threats-members-read).
6. Click **Save**. The connector turns on and reads the stream from its beginning.

   ::screenshot{id=opencrq-opencti-configure alt="The Configure integration panel of the OpenCTI connector: the Enabled switch, the Live Stream Threats for risk quantification with the notice that its filter admits threat actors, its filter in readable form, one group of conditions per kind of object, under Service account, Use an existing service account chosen with the account OpenCTI connector, and under Threat visibility, As the service account chosen."}
:::

On a new tenant where OpenCRQ bound no stream at start, the **Threats** step of **Get started** offers the same fields: click **Configure** on the **OpenCTI** tile, choose the **Live Stream**, the **Service account** and the **Threat visibility**, and click **Save**. **Follow in Integrations** opens the connector's page. Without **Manage Security**, the panel it opens says **An administrator configures this connector.**

A judgment other than **Delivers threat actors** is advice, not a block: you can still save.

| Judgment | What it means | What to do |
| --- | --- | --- |
| **Incompatible filter** | The filter admits threats but leaves out at least one relationship the connector reads. The notice names which ones, and what will not arrive | Widen the filter in OpenCTI |
| **No threat actors** | The filter admits no threat type, so nothing would arrive | Choose another stream, or widen this one |
| **Stopped in OpenCTI** | The stream refuses connections | Start it in OpenCTI |
| **Cannot be judged** | The filter uses conditions OpenCRQ does not evaluate | Read the filter shown and decide |

A stream with origin filters also shows **This stream replays no history**: only what OpenCTI publishes from then on arrives.

Once the connector is configured, the panel shows an **Enabled** switch. Turning it off stops reading the stream and keeps its position.

:::example[Feed Grand Meridian the threats Example CERT tracks]
Grand Meridian Hotels prices the risk that Velvet Harbor and Ember Tide put on its hotels. Its OpenCTI instance, at `https://opencti.example.com`, holds what Example CERT shares about both intrusion sets.

In OpenCTI, the administrator creates the stream with the mutation above and these values: **Name** `Threats for risk quantification`, **Description** `Intrusion sets, threat actors and campaigns with what they use and target, read by OpenCRQ for Grand Meridian Hotels.`, not public, started, and the four-group filter of this page. A user `OpenCRQ reader` with **Access data sharing**, cleared for every marking Example CERT uses, holds the token. Example CERT does not grant it **Manage data sharing**, so OpenCRQ does not create a stream of its own.

The platform engineer sets the tenant's entry, `01a043da-ff47-72c2-aaa4-7da56d85c83e` being Grand Meridian's tenant id:

```yaml
services:
  opencrq:
    environment:
      - CONNECTORS__OPENCTI__01a043da-ff47-72c2-aaa4-7da56d85c83e__URL=https://opencti.example.com
      - CONNECTORS__OPENCTI__01a043da-ff47-72c2-aaa4-7da56d85c83e__TOKEN=${GRAND_MERIDIAN_OPENCTI_TOKEN}
```

After the restart, the connector's **Stream** tab says that the deployment's token lacks the **Manage data sharing** capability. In **Configure integration**, the administrator picks **Live Stream** `Threats for risk quantification`, judged **Delivers threat actors**, leaves the **Service account name** of the new account at `OpenCTI connector`, and saves.

The stream replays its history: Velvet Harbor arrives with its 10 techniques and Ember Tide with its 7, each with the sectors, countries and CVE it targets. OpenCRQ admits Velvet Harbor to the data breach scenarios, and Ember Tide and Velvet Harbor to the ransomware on the booking platform, and prices them. When Example CERT reports Operation Low Season, a campaign of Ember Tide against hotel chains in France and Spain, the campaign reaches OpenCRQ as OpenCTI publishes it, and the ransomware scenario is priced again.
:::

## What comes in, and when

- **The first connection replays the stream's history**, from its first event, then follows it live. While it replays, the **Stream** tab says **This stream is still replaying its history** and shows a **Backfill** bar between the date of the first event and the date the replay will reach. The connector imports what it receives in batches, so OpenCRQ's threats lag behind the stream until the bar is full. Meanwhile, the header of :menu[Threats > Threats] reads **Initial import from the OpenCTI Live Stream**, with how many objects the connector holds so far, marked or not.
- **Then each change arrives as OpenCTI publishes it.** The **Live tail** field reads **Reached**, and keeps reading it.
- **The markings come too.** When the connector starts, OpenCRQ adds to the tenant the markings its OpenCTI user can read, under the same Structured Threat Information Expression (STIX) ids and with OpenCTI's colour and order, then each marking the stream brings. See [Limit what people see with markings](/opencrq/administer/users-and-roles/#limit-what-people-see-with-markings).
- **A dropped connection** is retried, waiting longer between each attempt, and resumes from the last event the connector stored.
- **A rejected token** turns the connector off: the state reads **Failing** and the connection **Authentication failed**. Fix the token in the deployment, or the user in OpenCTI. On the stream OpenCRQ bound at start, the connector comes back on by itself within a few minutes of the token answering again. On a stream bound in **Configure integration**, turn **Enabled** back on there.
- **Saving the configuration again**, even with the same stream, reads the stream from its beginning once more. Nothing already imported is removed. A save that changes only **Threat visibility** leaves the stream where it is.

The threats show in :menu[Threats], where you can filter them by source. Which of them a scenario counts depends on the sectors and countries of its risk scope and on its outcome: see [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/).

## Choose whose OpenCTI rights decide which threats members read

A threat the stream brings keeps its OpenCTI markings, its organization sharing and its authorized members. **Threat visibility**, in **Configure integration**, decides whose rights in OpenCTI apply to them when a person of the tenant reads the threats:

| Choice | What members see |
| --- | --- |
| **By each member's rights in OpenCTI**, the default | Each member sees the threats they can read in OpenCTI, under their own account there |
| **As the service account** | Every member of the tenant sees what the connector reads in OpenCTI, whatever their own rights there |

Either way, a threat shows when all its markings are among those the account holds in OpenCTI, and its organization sharing and authorized members admit that account. The choice applies to every person of the tenant, administrators included, and only to the threats the stream brings: a threat imported from a STIX bundle or from **OpenCRQ Default Threats** follows the person's clearance in OpenCRQ. The prices do not change: OpenCRQ weighs every threat it mirrors.

With **By each member's rights in OpenCTI**, OpenCRQ asks XTM One for a short-lived token for the member, then asks OpenCTI with it which markings, organizations and groups the member holds there. OpenCTI recognizes the member by their email address. This works when your OpenCTI is registered with the same XTM One as OpenCRQ, and the member has an OpenCTI account under the same email address as in OpenCRQ. XTM One gives these tokens through its token exchange, `POST /xtm/auth/exchange`, which XTM One 1.261119.1 does not offer: with it, members read as when OpenCTI does not answer, and **As the service account** shows them the marked threats. With **As the service account**, OpenCRQ asks the same question with the connector's token.

XTM One addresses the member's token to the URL OpenCTI registered with it, the `platform_url` of OpenCTI's settings. OpenCRQ reads that URL from OpenCTI with the connector's token, at the connector's URL, and keeps it an hour. Set `APP__BASE_URL` on OpenCTI to its public URL. Without it, OpenCTI derives `platform_url` from the host of each request, so the URL OpenCRQ reads at an internal address such as `http://opencti:8080` can differ from the one OpenCTI registered, and XTM One refuses the exchange.

OpenCRQ keeps each member's answer for up to 6 hours, and serves it at once. Once the answer is a minute old, the member's next page asks OpenCTI again in the background, so a right changed in OpenCTI applies from the page after that refresh. A member back after less than 6 hours away first reads with the rights of their last visit. Only a member with no answer, or none for 6 hours, waits for OpenCTI, at most 5 seconds. When OpenCTI stops answering, OpenCRQ keeps the last answer until 6 hours after OpenCTI gave it. Each failed lookup logs `OpenCTI reader scope unresolved` with its `reason`, such as `XTM One refused the token exchange: HTTP 403, the product is not registered with it under that URL`. When it has no answer, the member sees only the threats of the stream that carry no marking and no sharing restriction, and the threat center says why the others are hidden: see [Read why some threats are hidden](/opencrq/use/threats/threat-center/#read-why-some-threats-are-hidden).

When the deployment no longer carries the URL and token of the tenant, the threats the stream brought stay in OpenCRQ, with no OpenCTI left to ask. Every member then sees only those that carry no marking and no sharing restriction, and the threat center says **Some threats are hidden because OpenCTI is no longer connected.** Give the deployment the URL and token again to show the others.

When XTM One answers that this OpenCTI is not registered with it, **By each member's rights in OpenCTI** is greyed in **Configure integration**, with **This OpenCTI is not linked to OpenCRQ's XTM One.** While the connector keeps that choice, its page also shows **Marked threats are hidden from members** above its tabs, and the **Threat visibility** field of its **Overview** marks the choice **Unavailable**. Register OpenCTI with the same XTM One, or choose **As the service account**.

To change the choice, your role has the **Manage Security** capability:

:::steps
1. Open :menu[Integrations], stay on the **Deployed** tab, and click the **OpenCTI** card.
2. Click **Configure**.
3. Under **Threat visibility**, choose **By each member's rights in OpenCTI** or **As the service account**.

   ::screenshot{id=opencrq-opencti-threat-visibility alt="The Threat visibility choice of the Configure integration panel of the OpenCTI connector: By each member's rights in OpenCTI, and As the service account, chosen, each with what members see."}

4. Click **Save**. The choice applies from each person's next page; the stream stays where it is and nothing is read again.
:::

:::example[Show every member of Grand Meridian the threats Example CERT marks]
Example CERT marks Velvet Harbor and Ember Tide **TLP:AMBER** in OpenCTI. Grand Meridian Hotels runs XTM One 1.261119.1, which gives OpenCRQ no token for its members, so with **By each member's rights in OpenCTI** nobody at Grand Meridian sees either threat: the threat center says **Some threats are hidden for now.**

Claire Morel, Cyber risk manager, holds **Manage Security**. She opens the **OpenCTI** card, clicks **Configure**, chooses **As the service account** under **Threat visibility**, and saves. The connector's user, `OpenCRQ reader`, is cleared for every marking Example CERT uses: from their next page, Claire and her colleagues find Velvet Harbor and Ember Tide in :menu[Threats], and the notice is gone. The stream did not replay, and the prices did not change.
:::

## Open the same object in OpenCTI

With the URL and the token set, OpenCRQ also asks OpenCTI which of its objects OpenCTI holds, stream or no stream. It finds a threat by its STIX id, a CVE by its identifier, and an asset by its hostname. It always asks as you, whatever the **Threat visibility**: with the token XTM One gives OpenCRQ for you, which OpenCTI resolves to its user with your email address, with that user's rights. A threat the stream brought is always found.

- The header of a threat, of a CVE's page and of an asset's page carries one XTM One emblem, first in its row of actions. In colour, at least one product holds the object; greyed, none does. Its hint reads **Across the XTM Platform**, **Some of the XTM Platform could not be read** or **Not found across the XTM Platform**. With nothing to show, the header has no emblem.
- Clicking the emblem opens the **Across the XTM Platform** panel, with a section for OpenCTI, one for OpenAEV and, for an asset, one for XTM One. The OpenCTI section reads:
  - **Found**: the object's type, name and facts there, and **Open in OpenCTI**, which opens it in a new tab.
  - **Not found**: how the object gets there, such as **It appears here once OpenCTI holds a machine with the same hostname.**
  - **Unavailable**: **OpenCTI could not be reached. Try again later.**
  - **No access**: OpenCRQ cannot look the object up as you, because OpenCTI is not linked to the platform's XTM One, or has no account for your email address. The section says which, and whom to ask.
  - **Not connected**: the deployment carries no URL and token for the tenant. Only a person with **Manage Security** sees this section, with **Connect OpenCTI**, which opens the connector's page.
- In :menu[Threats > Threats], the **Relevant Threats** of a scenario and the **Unique findings**, the OpenCTI mark beside a name shows only when OpenCTI holds the object: hover it to preview the object, click it to open it there.

See [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/), [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/#see-the-asset-in-xtm-one-opencti-and-openaev) and [Review the findings on your assets](/opencrq/use/attack-surface/findings/#see-the-cve-in-opencti-and-openaev).

## Check that it works

::screenshot{id=opencrq-integrations alt="The Integrations page: the figures of the connector pipeline, with one configured connector, the stream catch-up at 100% and 88 records ingested, above the Deployed connectors grouped by domain."}

1. In :menu[Integrations], the **OpenCTI** card reads **Syncing** while the history replays, then **Healthy**. The **Stream catch-up** figure at the top reaches 100%.
2. On the connector's **Stream** tab, **Connection** reads **Connected** and **Live tail** reads **Reached**. **Read from the stream** counts the objects received, **Held** the objects the connector keeps, all of them, whatever markings you can read. With **Manage Security**, the tab also shows the **Stream filter** and its judgment.

   ::screenshot{id=opencrq-opencti-stream alt="The Stream tab of the Healthy OpenCTI connector: connected, live tail reached, the stream filter judged as delivering threat actors, and the backfill bar full, with 6.4K objects read from the stream and 87 held."}

3. The **Logs** tab shows what the connector did with the stream.
4. :menu[Threats] lists the threats of the stream.

If nothing arrives, open the connector page: a banner names the problem, such as **This stream cannot supply the connector** with the relationships its filter leaves out, **This stream is stopped in OpenCTI**, or **This Live Stream no longer exists in OpenCTI** when the token can no longer see it. A stream OpenCRQ bound itself is replaced within a few minutes when the token still holds **Manage data sharing**: see [Let OpenCRQ create and bind its stream](#let-opencrq-create-and-bind-its-stream). When OpenCRQ bound no stream at start, the **Stream** tab names the capability the token lacks: see [Let OpenCRQ create and bind its stream](#let-opencrq-create-and-bind-its-stream). When the stream is right and threats are still missing, check the markings the OpenCTI user can read.

## Retire the default threats

**OpenCRQ Default Threats** is a connector under **Threat intelligence** that loads threat groups and campaigns derived from MITRE ATT&CK, so that scenarios have threats before any feed is connected. A new tenant starts with it switched off: it loads once someone with **Manage Security** clicks **Enable** in the **Threats** step of **Get started**, or turns on its **Enabled** switch. Once on, it stays on when you connect OpenCTI. Once the stream reaches its live tail, the OpenCTI connector's **Overview** says **Your OpenCTI stream has caught up, and OpenCRQ Default Threats is still enabled.**: the default threats are listed beside yours, and a group both know counts once in a simulation.

When your stream covers the threats you care about:

1. Click **Review Default Threats** on that notice, then **Configure**.
2. Turn the switch off. The confirmation says how many of its threats leave the tenant and how many from your other sources stay.
3. Click **Disable**. Your risk scenarios are simulated again without the default threats; past simulations keep the names of the threats they used.

On a tenant whose **Get started** is open, **Disable** on the **OpenCRQ Default Threats** tile of its **Threats** step asks the same confirmation.

Turning the switch back on loads the default threats again. The platform reads them from OpenCRQ's dataset repository: on a platform without internet access, `CONNECTORS__DEFAULT_THREATS__DATASET_URL` points it to a mirror of that folder, and an empty value turns the connector off for every tenant. See the [configuration reference](/reference/opencrq/configuration/#connectors).

## Reconnect or start over

Both actions require the **Manage Security** capability.

- **Reconnect**, in the connector's header, opens the stream again at its live edge. During a replay, it asks first: the events between where the replay got to and now are not imported.
- **Reset state**, in the **More actions** menu, reads the stream again from its beginning. Nothing already imported is removed.

## What's next

- [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/)
- [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/)
- [Import OpenAEV results](/opencrq/use/sources/openaev/), to measure how your controls hold against these threats
- [OpenCRQ connectors](/reference/opencrq/connectors/) and the [configuration reference](/reference/opencrq/configuration/#connectors)
