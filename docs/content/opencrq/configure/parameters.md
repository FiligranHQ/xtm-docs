---
title: Set the platform's parameters and file storage
description: Read a tenant's identifier, OpenCRQ's version, edition and link to XTM One, choose the home dashboard and default language of members, and set up the object store for their files.
sidebar_position: 1
doc_type: how-to
products:
  - opencrq
personas: [admin, platform-engineer]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

:menu[Settings > Parameters] shows what identifies a tenant and the OpenCRQ it runs on, its edition, its link to XTM One and the state of its usage telemetry, and sets the dashboard its members see first and the language they see it in. :menu[Settings > File Storage] lists the files stored in the tenant, which the object store of the deployment keeps. This page sets the home dashboard, reads the identifier that the deployment settings need, checks the platform's status, and configures the file storage.

## Before you start

- Every member of the tenant can read both pages. Changing the home dashboard or the default language needs **Manage Security** in the tenant. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).
- The file storage is configured in the deployment of OpenCRQ, by whoever runs it.

## Read the tenant and platform parameters

Open :menu[Settings > Parameters]. Its first two cards describe the tenant and the platform:

- **Tenant**: its **Name**, its **Identifier**, its **Home dashboard** and its **Default language**.
- **OpenCRQ platform**: the **Version** of OpenCRQ that serves the page. Give it with any support request. When the server runs another version than the one a browser tab loaded, as after an upgrade, the tab reads "A new version is available. This tab still runs the previous version. Reload it to use the new one.": click **Reload** to load the version the server runs. A platform administrator with **Manage Users** also sees the **Instance identifier**, the identifier this OpenCRQ registers with XTM One under.

The **Usage telemetry**, **Filigran license** and **XTM One** cards under them say how the platform runs: see [Check the edition, XTM One and the usage telemetry](#check-the-edition-xtm-one-and-the-usage-telemetry).

The copy button next to the **Identifier**, the **Version** and the **Instance identifier** puts the value in your clipboard.

::screenshot{id=opencrq-parameters alt="The Parameters page of the Grand Meridian Hotels tenant: the Tenant card with its name, its identifier, the CISO home dashboard and the Automatic default language, and the OpenCRQ platform card with its version and its instance identifier."}

The **Identifier** is what the deployment settings of the tenant use: the connections to OpenCTI, OpenAEV, Microsoft Defender and Drata, and the NVD API key, are keyed by it (the `connectors` keys of the [configuration](/reference/opencrq/configuration/#connectors)). It never changes. The tenant's name is set when it is created, and a platform administrator with **Create Tenants** changes it with **Rename** on the platform's **Tenants** page; see [Run several tenants in one platform](/opencrq/administer/tenants/).

## The platform pages, before any tenant

Everything in OpenCRQ happens in a tenant. Whenever OpenCRQ starts and holds no tenant, it creates one, named **Default**, with a first risk scope **Enterprise** and its **Get started** wizard: a platform whose tenants were all deleted gets it back at its next restart. Its name and identifier come from the `initial_tenant` keys of the [configuration](/reference/opencrq/configuration/#initial-tenant), and it has no member yet. XTM One's administrator, signed in as the **Super Administrator**, reaches every tenant without being a member, and lands in it.

A person who signs in through XTM One lands in the first of the tenants they belong to. A platform administrator who belongs to none lands on the platform's **Tenants** page, at `/platform/security/tenants`, where one with **Create Tenants** creates more. More than one tenant needs a license :ee[]: on Community Edition, **Create** carries an **EE** mark and opens **Multiple tenants are an Enterprise Edition feature** instead. The platform's pages also hold its **Roles**, **Groups** and **Users**.

Once they belong to a tenant, a platform administrator reaches the same pages inside it: an address under `/platform/security` opens the page under the tenant's :menu[Settings > Security], with `?scope=platform`. A person who belongs to no tenant and has no **Platform Administration Access** reads **You don't have access to OpenCRQ yet** and "Ask your administrator for access.", with the XTM One account they signed in with and a **Sign out** button. While nobody is a member of a tenant or of a platform group, as on a new platform, they read **Nobody has access to OpenCRQ yet** instead: sign in with XTM One's platform administrator account, open :menu[Settings > Security > Users], click **Add members**, and add the team to the **Admin** group or to a group with fewer rights. See [Sign in to OpenCRQ](/deploy/configure/opencrq/#sign-in-to-opencrq). Without that access, an address under `/platform` leads back to the home page. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/#manage-the-platform-administrators) and [Run several tenants in one platform](/opencrq/administer/tenants/).

## Choose the home dashboard of the tenant

:::steps

1. Open :menu[Settings > Parameters].
2. In the **Tenant** card, choose a **Home dashboard**: **CISO** (the default), **Risk treatment**, **Risk (Sankey)**, **Findings & Assets** or **Remediation pace**.

:::

The change is saved at once, and **Home** shows that dashboard to every member who has not chosen their own. A member who chose one in their profile keeps it; see [Set your profile and follow your notifications](/opencrq/use/profile/). Members without **Manage Security** see the tenant's choice, and cannot change it. What each dashboard shows is in [Track cyber risk in money with dashboards](/opencrq/use/decide/dashboards/).

:::example[Open on the treatment view for the steering committee]
After the MFA rollout of March 2026, the steering committee of Grand Meridian Hotels opens OpenCRQ to see which controls to fund next, not the overall exposure. Claire Morel, the tenant's cyber risk manager, sets its **Home dashboard** to **Risk treatment**. Every member who has not chosen their own home now lands on each scenario's likelihood, annual loss exposure and the controls to improve first. A member who chose **CISO** in their profile still lands on it.
:::

## Choose the default language of the tenant

In the **Tenant** card, **Default language** sets the language of the interface for every member whose own **Language**, in their profile, is **Automatic**: **Automatic** (the default) leaves it to each member's browser, **English** or **French** sets it. The change is saved at once, and the page reloads when the language shown to you changes. How OpenCRQ chooses a member's language is in [Run several tenants in one platform](/opencrq/administer/tenants/#set-the-default-language-of-a-tenant).

## Check the edition, XTM One and the usage telemetry

Three cards of :menu[Settings > Parameters] tell every member of the tenant how the platform runs. They describe the whole platform, the same in every tenant: what they show is set in XTM One and in the deployment of OpenCRQ.

::screenshot{id=opencrq-parameters-status alt="The Usage telemetry, Filigran license and XTM One cards of the Parameters page: the state of the usage telemetry with its last successful export, the edition with the license type, its validity and its source, and the state of the link to XTM One with its last answer."}

**Usage telemetry** shows the state of the anonymous counts OpenCRQ sends to Filigran, and the date of the **Last successful export**:

| State | What it means |
| --- | --- |
| **Disabled** | `TELEMETRY__USAGE__ENABLED` is `false`: nothing is counted or sent |
| **Not sent yet** | No export has been attempted yet, as on a platform that started a few minutes ago |
| **Enabled** | The last export reached Filigran's collector |
| **Collector unreachable** | The last export could not reach the collector, as on a platform without internet access. OpenCRQ tries again 6 hours later |
| **Export failed** | The last export failed inside OpenCRQ. The log of the process that runs the background jobs holds the error |
| **Late** | No export was attempted for more than 6 hours and 15 minutes: no process that runs the background jobs seems to send |

What is sent, and how to stop it, is in [Check or stop the usage telemetry sent to Filigran](/opencrq/administer/telemetry/).

**Filigran license** shows the edition, **Enterprise Edition** or **Community Edition**. With an Enterprise Edition license, it gives the **License type**, the date in **License valid until**, with the days left, and its **Source**: **Distributed by XTM One**, or **Installed on this instance** for a license installed before OpenCRQ took its license from XTM One only. A platform administrator with **Manage Users** removes an installed license with **Remove**.

On a Community Edition platform, the **Filigran license** card says what keeps the platform from the Enterprise Edition:

| What the card reads | When |
| --- | --- |
| "Install the Filigran license in XTM One to switch this instance to Enterprise Edition." | XTM One answers and passes on no license. A member who is not a platform administrator with **Manage Users** reads "Ask an administrator to install the Filigran license in XTM One to switch this instance to Enterprise Edition." |
| **The Filigran license from XTM One does not entitle this instance** | The license XTM One passes on may have expired, or cover another product |
| **XTM One does not pass on the Filigran license** or **The Filigran license from XTM One cannot be verified** | XTM One keeps the license, as when the registration token is still the one shipped with the installation, or OpenCRQ cannot verify its signature. The description says why |
| **Ask Ariane and license activation are unavailable.** | XTM One is unreachable, refuses the registration or gives an unreadable answer |

In the first two cases, the card then offers the Enterprise Edition. A platform administrator with **Manage Users** gets an **Install the license in XTM One** link when XTM One answers without passing on a license: it opens XTM One's platform settings in a new tab. Every member reads "The free trial is for XTM One: its license is installed there, and covers OpenCRQ once this instance is connected to it.", then **Contact sales** and **Start free trial**, which open Filigran's contact page and its trial request form in a new tab. In the last two cases, the card offers nothing, because the fix is on XTM One's side. The card offers nothing either while XTM One has not answered yet, or on an Enterprise Edition platform.

How OpenCRQ takes and checks its license is in [Editions and licensing](/start/editions/) and [The edition](/deploy/configure/opencrq/#the-edition).

**XTM One** shows the state of OpenCRQ's registration with XTM One, **Connected**, **Unreachable**, **Registration refused**, **Unreadable answer** or **Checking**, and the time of XTM One's last answer. When the registration fails, a warning says since when, if OpenCRQ knows it, and the address of XTM One. For a refused registration or an unreadable answer, it also says what to check, such as `XTM_ONE__TOKEN` against `PLATFORM_REGISTRATION_TOKEN` on XTM One. **Open XTM One** opens XTM One unless the registration fails. A platform administrator with **Manage Users** clicks **Check now** to register again at once, instead of waiting for the next registration, every 5 minutes. What a failing registration takes away is in [When XTM One is down](/deploy/configure/opencrq/#when-xtm-one-is-down).

:::example[Check Grand Meridian's platform after an upgrade]
Example CERT upgrades its OpenCRQ to 0.261216.0. The administrator's tab, opened before the upgrade, offers **Reload**: they click it, then open :menu[Settings > Parameters] in the Grand Meridian Hotels tenant to check that nothing was lost:

- **Version** reads `0.261216.0`.
- **Filigran license** reads **Enterprise Edition**, with the **Source** **Distributed by XTM One**: the license installed in XTM One still covers OpenCRQ, so the other tenants of the CERT's members stay open.
- **XTM One** reads **Connected**, with a last answer a few minutes old.
- **Usage telemetry** reads **Disabled**, as the CERT decided for its stack, whose `opencrq` service sets:

  ```yaml
  TELEMETRY__USAGE__ENABLED: "false"
  ```

Had **XTM One** read **Registration refused**, the administrator would compare `XTM_ONE__TOKEN` with `PLATFORM_REGISTRATION_TOKEN` on XTM One, then click **Check now**.
:::

## Find the files of the tenant

Open :menu[Settings > File Storage]. The list shows each file stored in the tenant that you are cleared to read, with its **Name**, **Type**, **Size**, who uploaded it (**Uploaded By**: a person's email address or a service account's name) and when (**Uploaded At**). A download link appears on each row when the file storage is configured. It saves the file under its name, whatever the alphabet of that name, and never opens it in the browser. A bundle whose threats carry a marking you are not cleared for is not listed: see [Limit what people see with markings](/opencrq/administer/users-and-roles/#limit-what-people-see-with-markings).

To find a file, type in **Search files...**: the list keeps the files whose name, type or uploader holds the text, whatever its case and accents, and the count reads "2 of 14 entities" while the search narrows it. **Clear search** empties the box; a search that matches no file shows **No results**, with **Clear filters** to list every file again.

The files are the STIX bundles uploaded with **Analyze new bundle** on the threats page, which OpenCRQ analyzes into threats. See [Follow the threats that target your scopes](/opencrq/use/threats/threat-center/). It takes only a `.json` file: any other reads "Only .json STIX bundles can be uploaded." and is not stored. A bundle is listed with the **Type** `application/json`, and its name without the control characters it held; one uploaded before 0.261216.0 keeps the type the browser declared. A file cannot be deleted from this page.

## Configure the file storage

OpenCRQ keeps files in an S3-compatible object store, such as RustFS, MinIO or Amazon S3, in one bucket for all tenants. Without it, OpenCRQ starts normally, **Analyze new bundle** is turned off with "File storage is not configured", and the file list has no download link. In the `environment` of the `opencrq` service:

```yaml
FILE_STORAGE__ENDPOINT: https://s3.example.com
FILE_STORAGE__ACCESS_KEY: ${OPENCRQ_S3_ACCESS_KEY}
FILE_STORAGE__SECRET_KEY: ${OPENCRQ_S3_SECRET_KEY}
FILE_STORAGE__BUCKET: opencrq
FILE_STORAGE__REGION: eu-west-3
```

| Key | Default | Effect |
| --- | --- | --- |
| `FILE_STORAGE__ENDPOINT` | | The S3 API endpoint. Setting it turns the file storage on |
| `FILE_STORAGE__ACCESS_KEY` | | The access key. Required once the endpoint is set |
| `FILE_STORAGE__SECRET_KEY` | | The secret key. Required once the endpoint is set. Pass it from a secret store |
| `FILE_STORAGE__BUCKET` | `opencrq` | The bucket that holds the files of every tenant |
| `FILE_STORAGE__REGION` | `eu-west-3` | The region the S3 client sends. Any value for RustFS or MinIO |

Once any `FILE_STORAGE__` key is set, the endpoint and both keys are required: a missing one stops OpenCRQ at start with a configuration error. Create the bucket in the object store first: in production OpenCRQ does not create it, and stops at start when the bucket is missing or the keys are refused (`File storage is misconfigured` in its log). xtm-docker creates it with its `opencrq-bucket-init` service. Restart OpenCRQ after a change. See the `file_storage` keys of the [configuration](/reference/opencrq/configuration/#file-storage).

## Check that it works

Open the threats page: **Analyze new bundle** is enabled. Upload a bundle, then open :menu[Settings > File Storage]: the file is listed with your email under **Uploaded By**, and its download link returns it.

## What's next

- [Configure OpenCRQ](/deploy/configure/opencrq/), for every other deployment setting.
- [Set how OpenCRQ weighs threats, controls and assets](/opencrq/configure/quantification-engine/), the **Engine** settings of the tenant.
- [Read the risk catalogues and manage asset tags](/opencrq/configure/risk-taxonomies/), the **Taxonomies** of the tenant.
