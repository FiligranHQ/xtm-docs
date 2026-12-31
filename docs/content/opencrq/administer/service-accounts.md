---
title: Let integrations sign in with service accounts
description: Create the service accounts OpenCRQ's connectors and your scripts write as, give them tokens with an expiry, and rotate, revoke or disable them.
sidebar_position: 3
doc_type: how-to
products:
  - opencrq
personas: [admin, developer]
owner: docs-opencrq
last_reviewed: 2026-12-27
---

A service account is the identity an integration uses in a tenant of OpenCRQ: the threats the OpenCTI connector streams in, the results it imports from OpenAEV, the requests a script sends to the API. It belongs to no person, so the work it does survives the departure of whoever set it up, and you can see, limit and cut off what each integration does. This page creates one for a connector, gives one a token for a script, and shows how to rotate, revoke and disable them.

## How a service account works

- **It belongs to one tenant.** It reads and writes that tenant's data like a member, and never sees another tenant. A token carries its tenant: a request made with it needs no `x-tenant-id` header. The address of an account the tenant does not hold opens **Service account unavailable**, with **See all service accounts** to go back to the list.
- **Its groups add capabilities.** Like a person, it gets the capabilities of the roles of its groups. The creation panel puts a new account in the tenant's **Connectors** group, which has no role: it can work on data, and cannot manage the tenant's security.
- **OpenCRQ's own connectors write as it, without a token.** The OpenCTI, OpenAEV, Microsoft Defender, Drata and CVE connectors run inside OpenCRQ: their **Configure integration** panel, and the panel of the same source in the steps of **Get started**, ask for a **Service account**, and what they import is recorded as that account's work. A connector without an account does not run its scheduled syncs. When the deployment configuration gives a tenant an OpenAEV connection, OpenCRQ creates the account `OpenAEV (deployment)` at start-up and binds the connector to it, unless an administrator already chose an account. For an OpenCTI connection, the background job `opencti-deployment-stream` creates `OpenCTI (deployment)` and binds the connector to it and to the Live Stream OpenCRQ manages in OpenCTI, unless an account or a stream is already bound. That job runs when a worker starts, then again every 5 minutes as long as the tenant is not connected: an OpenCTI that starts after OpenCRQ, or a token that gets its rights later, is connected without a restart. See [Follow the background jobs and run one again](/opencrq/administer/background-jobs/#how-a-run-comes-about). **OpenCRQ Default Threats** is the exception: it reads a public file, asks for no account, and writes as the platform.
- **The deployment's accounts come back at every start.** OpenCRQ restores `OpenAEV (deployment)` at every start, not only the first, while the deployment gives the tenant its OpenAEV connection. It gives the account back its name, its description and the **Connectors** group, and keeps its **Active** state, its tokens and the groups added to it. It binds the OpenAEV connector to it again whenever the connector has no account: see [Connect OpenAEV to your tenant](/opencrq/use/sources/openaev/#connect-openaev-to-your-tenant).
- **The deployment's admin token acts as a service account.** When the deployment sets `APP__ADMIN__TOKEN`, a request with that token acts as the service account `Deployment admin token`, in the **Admin** group of the initial tenant. OpenCRQ restores it the same way at every start: its name, its description and the **Admin** group come back, and its **Active** state stays as an administrator set it: a start never enables a disabled account again. See [Sign in the first time and keep an emergency account](/deploy/configure/first-access/#opencrq).
- **A script signs in with a token.** It sends `Authorization: Bearer` and the token to the [OpenCRQ API](/reference/opencrq/api/). Tokens start with `flgrn_ocrq_tkn_`. A procedure that changes data takes a POST with a JSON body, sent with `Content-Type: application/json`: with any other `Content-Type`, OpenCRQ refuses the call with "A mutation body must be application/json".
- **Its work is traced.** A run of a background job it started shows **Service account** under **Triggered by** in :menu[Settings > Jobs], and a file it stored shows its name under **Uploaded By** in :menu[Settings > File Storage] to a member whose role has **Manage Security**, and **Service account** to the other members. The tags and groups it sets on an asset through the API count as a push from XTM One: such a tag shows **XTM One** as its **Source** in :menu[Settings > Taxonomies > Tags], and a push replaces only what an earlier push set, never the tags and groups people set by hand. **Your tags**, in the form that edits an asset, leaves these tags out, as it does a connector's: a person who saves the asset does not make them their own. See [Manage the tags of your assets](/opencrq/configure/risk-taxonomies/#manage-the-tags-of-your-assets). The `firstSeenAt` and `lastSeenAt` dates it sends with an asset to `supportingAssets.upsertPushedAssets` count as XTM One's too: each push replaces the dates of the one before, and a push without them clears them. See [Assets XTM One pushes](/opencrq/concepts/asset-consolidation/#assets-xtm-one-pushes).

## Before you start

- Your role has **Manage Security** in the tenant. XTM One's administrator, who signs in to OpenCRQ as its super administrator, holds it in every tenant. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).

## Create a service account

:::steps

1. Open :menu[Settings > Security > Service accounts] and click **Create**.
2. In the **Create a new service account** panel, enter a **Name** that says which integration uses it, and a **Description**.
3. Under **Groups**, keep **Connectors**, which is chosen for you. Add a group whose role grants **Manage Security** only if the integration must manage groups, roles, service accounts, markings or integrations, read the runs and logs of :menu[Settings > Jobs], read or change the settings and the dependency rules of :menu[Settings > Engine], or merge the tenant's duplicate assets with `supportingAssets.dedupeAssets`, whether the groups an identifier proves or the ones its `survivorIds` input selects: OpenCRQ refuses these calls to an account without it. See [How OpenCRQ merges an asset several sources report](/opencrq/concepts/asset-consolidation/). Managing the tenant's members, attaching, deleting or setting aside a finding, a person's own preferences, platform administration and a few writes such as assessing a control need a signed-in person, whatever the account's groups: see the [OpenCRQ API](/reference/opencrq/api/) for the list.
4. Click **Save**. The account appears in the list as **Active**.

   ::screenshot{id=opencrq-service-accounts-list alt="The Service accounts list of the Grand Meridian Hotels tenant, under its Search service accounts box and its Status filter: the OpenCTI connector account, Active, in the Connectors group."}

5. To let a connector write as it, open **Integrations**, open the connector, and click **Configure**. In the **Configure integration** panel, choose **Use an existing service account**, pick the account under **Service account**, and click **Save**. For a connector bound to no account, the panel starts on **Create a new service account**, which creates one for you in the **Connectors** group. See [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/) for the OpenCTI connector.

:::

:::example[Give the OpenCTI connector its own account]
Grand Meridian Hotels streams the threats Example CERT publishes in OpenCTI into its tenant. Claire Morel, who administers the tenant, creates the account the connector writes as:

- **Name**: `OpenCTI connector`.
- **Description**: `Writes the threats of the OpenCTI Live Stream`.
- **Groups**: **Connectors** only. The connector writes threats; it never manages access.

In **Integrations**, the OpenCTI connector is configured with its **Live Stream** and this **Service account**. The threats of Velvet Harbor and Ember Tide then reach the tenant as the work of **OpenCTI connector**, and the account's page shows no capability under **Effective Permissions**: no token is needed, since the connector runs inside OpenCRQ.
:::

## Give a script a token

:::steps

1. Open the service account from the list, and click **Generate token** under **API Tokens**. In a long list, type part of its name in **Search service accounts...** to find it.
2. In the **Generate API token** panel, enter a **Token name** that says where the token is used, and choose its **Expiry**: **1 day**, **7 days**, **30 days**, **90 days** (the default), **1 year** or **No expiry**.

   ::screenshot{id=opencrq-service-accounts-token alt="The Generate API token panel: a Token name field and an Expiry selector set to 90 days by default."}

3. Click **Generate**. The **Your new API token** dialog shows the token once: click **Copy & close**, and store it in your secret store right away. OpenCRQ keeps only a hash of it.

:::

The **API Tokens** table lists each token by its name and the start of its value, with its **Status** (**Active**, **Revoked** or **Expired**), when it was **Last used**, when it **Expires**, and when it was **Created**. A token stops working at its expiry, when it is revoked, or while its account is disabled.

A token generated before 0.261120.0 starts with `ogrc_`, and OpenCRQ refuses it, although the table still lists it as **Active** with the new prefix. After the upgrade, generate a new token for each script, update the script, then revoke the old token.

:::example[Export the price of every scenario each week]
Grand Meridian's finance team loads the annualized loss of each risk scenario into its budget workbook every Monday. Claire Morel creates a service account **Name** `Weekly risk export` in the **Connectors** group, and generates a token **Token name** `Finance workbook`, **Expiry** **90 days**. The finance script keeps it in the variable `OPENCRQ_EXPORT_TOKEN` of its scheduler and calls:

```bash
curl -s -G https://crq.example.com/trpc/riskScenarios.getRiskScenariosOverview \
  -H "Authorization: Bearer ${OPENCRQ_EXPORT_TOKEN}" \
  --data-urlencode 'input={}'
```

The procedure takes an object, even empty: without `input`, OpenCRQ answers `400 Bad Request`.

The answer lists the scenarios of Grand Meridian France and Spain with their latest run. **Last used** shows the Monday of each export, and three months later the token expires: Claire generates the next one before it does.
:::

## Rotate, revoke or disable

- **Rotate** a token from its actions menu: OpenCRQ revokes it and shows a new token with the same name, once. In this version, the new token expires 24 hours after the rotation when the old one had an expiry date, whatever its length. To keep a longer expiry, generate a new token with the expiry you want, update the integration, then revoke the old one.
- **Revoke** a token from its actions menu and confirm: every integration that uses it loses access at once. A revoked token cannot be restored.
- **Disable** an account from its actions menu in the list, or with the **Active** switch of its **Manage** panel: its tokens stop working, and **Enable** brings them back. Disabling the account also stops what the connectors write as it: the OpenCTI stream does not run while its account is inactive. The other connectors' runs still start on their schedule, but can no longer read or write the tenant's data. To stop those runs too, set the connector's **Frequency** to **Manual only** (see [Set when it runs](/opencrq/use/sources/#set-when-it-runs)): the CVE feeds still run when a CVE enters the tenant. To have a connector write as another account, change its configuration on its own page. A service account cannot be deleted. To list the disabled accounts, set the **Status** filter of the list to **Inactive**: **Clear all** lifts the filter and the search at once.

Keep each integration on its own account and its own token, give each token the shortest expiry the integration tolerates, and revoke the tokens whose **Last used** date shows they are no longer used.

:::xtm-one[XTM One agents work as people, not as service accounts]
An XTM One agent that works in OpenCRQ acts as the person who asks it: XTM One signs each call with that person's XTM One identity, and OpenCRQ matches it to the account that person signs in with, never to an email address. No service account or token is needed for XTM One, and what an agent does is recorded as that person's work.
:::

## Check that it works

Open the service account: **Groups & Roles** and **Effective Permissions** show what it may do, and **API Tokens** shows when each token was **Last used**. For a connector, open its page under **Integrations**: it names the **Service account** it writes as and the groups of that account.

## What's next

- [Follow the background jobs and run one again](/opencrq/administer/background-jobs/), to follow the syncs a service account runs.
- [OpenCRQ API](/reference/opencrq/api/), every procedure a script can call.
- [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/), to bind the OpenCTI connector to its account.
