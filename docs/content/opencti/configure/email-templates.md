---
title: Customize the emails OpenCTI sends
description: Write email templates for administrative messages to OpenCTI users, such as onboarding or maintenance notices, and send them on creation, in bulk or one by one.
sidebar_position: 10
doc_type: how-to
products:
  - opencti
edition: ee
ee_adds: "You write the emails OpenCTI sends to its users and send them from the platform, to one user or to a selection."
personas: [admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/email-templates/
---

An email template is a one-time message to OpenCTI users: a welcome email with the platform address and, when needed, an API token, a notice about a process change, a warning before maintenance. This page shows how to write a template, test it, and send it to new users, to a selection of users or to one user. Templates are not used for knowledge notifications or for disseminating reports: those go through [notifiers](/opencti/configure/notifiers/) and dissemination lists.

## Before you start

- Your platform has an Enterprise Edition license.
- Your role has the **Manage credentials** capability.
- The platform can send emails: see [Send emails from OpenCTI](/opencti/administer/smtp/).

:::only{opencti=">=7.261204"}
OpenCTI comes with two templates: "Built-In Template For Onboarding", that you can adapt rather than start from scratch, and "Built-In Template For Locked Users", the email the administrators get when the account lockout policy locks an account. See [Adapt the email of a locked account](#adapt-the-email-of-a-locked-account).
:::

:::only{opencti="<7.261204"}
OpenCTI comes with one template, "Built-In Template For Onboarding", that you can adapt rather than start from scratch.
:::

## Create a template

:::steps

1. Open :menu[Settings > Security > Email templates] and click **Create Email template**. The **Create a template** panel opens.
2. Fill in the fields, then click **Create**. The template opens in the **Template Editor**.

   | Field | What to enter |
   | --- | --- |
   | **Name** | How you find the template in lists |
   | **Description** | Optional: when to use it |
   | **Email subject** | The subject line users see |
   | **Display name of the sender** | The sender name shown next to the platform's sender address |

3. Write the body in the editor. Format the text and insert images as in any rich text editor.
4. Add variables from the side panel, which lists them under **Attributes of the user** and **Attributes of the platform**: click **Copy attribute name to clipboard** next to a variable and paste it where the value should appear.

   :::only{opencti=">=7.261204"}
   The side panel also lists **Attributes of the locked user** and **Attributes of the lock**, the variables of the email of a locked account.
   :::
5. Click **Save template**. The tab shows **You have unsaved changes** until you do.

   ::screenshot{id=opencti-email-template-editor alt="The Built-In Template For Onboarding open in the Template Editor, with the body on the left and the side panel listing the attributes of the user and of the platform."}

:::

## Variables

| Variable | Replaced by |
| --- | --- |
| `$user.firstname` | First name of the recipient |
| `$user.lastname` | Last name |
| `$user.name` | User name |
| `$user.user_email` | Email address |
| `$user.account_status` | Account status, such as Active |
| `$user.objectOrganization` | The organizations the user belongs to, separated by commas |
| `$user.account_lock_after_date` | The date the account expires, empty if none |
| `$user.api_token` | A new API token, created for the recipient when the email is sent |
| `$settings.platform_url` | The URL of the platform |

:::only{opencti=">=7.261204"}
The variables of **Attributes of the locked user** and **Attributes of the lock** are filled in the email of a locked account, described in [Adapt the email of a locked account](#adapt-the-email-of-a-locked-account), and with an example account in a test email. In any other email, they are empty.
:::

:::warning
Each email that contains `$user.api_token` creates a new token, named `Template generated token`, for its recipient, test emails included. Use it only in onboarding emails, remind users to keep it secret, and revoke the tokens your tests create. The side panel lists this variable as `$user.token_user`; write `$user.api_token`, which is the name OpenCTI replaces.
:::

:::example[Welcome analysts from member hotel chains]
Example CERT opens its platform to the security teams of the hotel chains it serves. Each new account should get a welcome email that says where to log in and which organization the account belongs to.

- **Name**: `Member onboarding`
- **Description**: `Sent when an account is created for a member hotel chain`
- **Email subject**: `Your access to the Example CERT threat intelligence platform`
- **Display name of the sender**: `Example CERT`

The body, with the variables pasted from the side panel:

```text
Hello $user.firstname,

Your account on the Example CERT threat intelligence platform is ready.

Log in at $settings.platform_url with the address $user.user_email.
Your account belongs to: $user.objectOrganization.

Start with the reports labelled hotel-sector, such as the latest analyses of
the Velvet Harbor intrusion set. Questions go to cti@example.com.

The Example CERT team
```

For Leo Martin of Grand Meridian Hotels, created with the template chosen in **Email template**, the email reads "Hello Leo," and gives the platform address and "Grand Meridian Hotels". The template leaves out `$user.api_token` on purpose: members log in through the interface and need no API token.
:::

## Test a template

Click the **Send test email** button in the template's header. OpenCTI sends the email to your own address, with the variables filled with your account's values, so you see it as a recipient will.

:::only{opencti=">=7.261204"}
A test email fills the variables of the locked user and of the lock with an example: the account `jdoe` (John Doe, `john.doe@example.com`), locked now by the account lockout policy of your platform, with its action, its maximum of failed attempts for users and its temporary lock duration.
:::

## Change or delete a template

Open the template from the list. In the menu of its header, **Update** opens **Update a template**, where you change the name, the description, the subject and the sender name; the body stays in the **Template Editor**, saved with **Save template**. **Delete** removes the template.

## Send a template

| To | Do this |
| --- | --- |
| A new user, when you create the account | In the user creation form of :menu[Settings > Security > Users], choose the template in **Email template** |
| Several users | In :menu[Settings > Security > Users], select the users, click **Send email** in the toolbar, choose the template, click **Send**, then **Launch** in the **Launch a background task** dialog. The toolbar shows **Send email** only if your role also has the **Create / Update knowledge** capability |
| One user | Open the user, click **Send email**, choose the template and click **Send** |

A playbook can also send a template, with the **Send email from template** component: see [Create a playbook](/opencti/use/automate/playbooks/create/). Every email sent is recorded in the [activity events](/opencti/configure/activity/events/).

:::only{opencti=">=7.261127"}
[Organization administrators](/opencti/administer/organizations/#delegate-user-management-to-organization-administrators) see the **Email templates** menu too. They can open and read the templates, and send one from the page of a user they manage. Creating, changing, testing or deleting a template still needs **Manage credentials**: the platform refuses these actions to an organization administrator without it.
:::

:::only{opencti="<7.261127"}
Organization administrators can send a template from the page of a user they manage, but only users with **Manage credentials** see the **Email templates** menu and create, change or delete templates.
:::

::::only{opencti=">=7.261204"}
## Adapt the email of a locked account

When the account lockout policy locks a local account, OpenCTI emails the administrators who can unlock it, with the template "Built-In Template For Locked Users": subject `OpenCTI account locked`, sender name `OpenCTI Administrator`. Who gets the email, and how often, is in [Lock accounts after failed logins](/opencti/administer/authentications/#lock-accounts-after-failed-logins). Open the template from :menu[Settings > Security > Email templates] to change its words, as any other template.

::screenshot{id=opencti-email-template-locked-user alt="The Built-In Template For Locked Users open in the Template Editor: the body names the locked account, the date and the failed attempts, and the side panel lists the attributes of the locked user and of the lock."}

In this email, the `$user` variables describe the administrator who receives it, and `$user.api_token` stays empty: a lock email never creates a token. The locked account and its lock have their own variables:

| Variable | Replaced by |
| --- | --- |
| `$locked_user.firstname` | First name of the locked account |
| `$locked_user.lastname` | Last name of the locked account |
| `$locked_user.name` | User name of the locked account |
| `$locked_user.user_email` | Email address of the locked account |
| `$lock.date` | When the account was locked, in UTC, such as `2026-01-15 09:42 UTC` |
| `$lock.attempts` | The number of failed attempts that locked the account |
| `$lock.type` | `temporary` or `permanent` |
| `$lock.end_date` | The end of a temporary lock, in UTC; empty for a permanent lock |
| `$lock.unlock` | A sentence that fits the lock: `The account is locked until 2026-01-15 09:57 UTC.` for a temporary lock, `The account is locked until an administrator unlocks it.` for a permanent one |

A template has no condition: write `$lock.unlock` rather than `$lock.end_date` in a sentence, so that the email reads well for both kinds of lock.

OpenCTI finds the template by its exact name: keep it. A renamed or deleted template does not stop the email, which then goes with the default content, and the next start of the platform creates the template again with that content. Without an Enterprise Edition license, the email always goes with the default content.

:::example[Ask administrators to check with the SOC before unlocking]
Example CERT wants the administrators of the platform to confirm a lock with its SOC before they unlock an account of a member hotel chain.

1. Open "Built-In Template For Locked Users" from :menu[Settings > Security > Email templates].
2. In the **Template Editor**, after the line that holds `$lock.unlock`, add: `Before you unlock $locked_user.name, write to soc@example.com with the subject "Lock of $locked_user.user_email on $lock.date".`
3. Click **Save template**, then **Send test email**.

The test email names the example account `jdoe` and asks you to write about the lock of `john.doe@example.com`. When the policy locks the account of Leo Martin of Grand Meridian Hotels, the administrators get the same sentence with his user name, his address and the date of the lock.
:::
::::

## Rendering limits

OpenCTI fills the variables of a template in an isolated worker thread, with a memory limit and a 5-second timeout, so that a faulty template cannot slow down the platform. A template that exceeds them fails to render, and the email, test emails included, is not sent. Notifier templates and the platform's own emails go through the same workers.

::::only{opencti=">=7.261030"}
The limits are configuration keys. Raise them, then restart the platform, only if large templates or large notification digests fail to render:

| Key (environment variable) | Default | Effect |
| --- | --- | --- |
| `safe_ejs:idle_pool_size` (`SAFE_EJS__IDLE_POOL_SIZE`) | `2` | Workers kept ready between renders. A render beyond them starts a new worker |
| `safe_ejs:max_renders_per_worker` (`SAFE_EJS__MAX_RENDERS_PER_WORKER`) | `1000` | Renders after which a worker is replaced by a fresh one |
| `safe_ejs:resource_limits:max_old_generation_size_mb` (`SAFE_EJS__RESOURCE_LIMITS__MAX_OLD_GENERATION_SIZE_MB`) | `50` | Main memory of a worker, in MB |
| `safe_ejs:resource_limits:max_young_generation_size_mb` (`SAFE_EJS__RESOURCE_LIMITS__MAX_YOUNG_GENERATION_SIZE_MB`) | `10` | Memory for short-lived objects, in MB |
| `safe_ejs:resource_limits:code_range_size_mb` (`SAFE_EJS__RESOURCE_LIMITS__CODE_RANGE_SIZE_MB`) | `10` | Memory for compiled code, in MB |
| `safe_ejs:resource_limits:stack_size_mb` (`SAFE_EJS__RESOURCE_LIMITS__STACK_SIZE_MB`) | `4` | Stack size, in MB |

:::only{opencti=">=7.261204"}
`safe_ejs:max_pool_size` (`SAFE_EJS__MAX_POOL_SIZE`, default `4`) caps the workers that render at the same time. When they are all busy, the next render waits for a free worker, in arrival order, and the wait does not count in the 5-second timeout. Each worker holds its own memory, up to the limits of the table, so raise this cap with the memory of the platform in mind.
:::

They are in the [Technical customization](/reference/opencti/configuration/#technical-customization) section of the configuration reference.
::::

:::only{opencti="<7.261030"}
In this version, the limits are fixed: 50 MB of main memory, 10 MB for short-lived objects, 10 MB for compiled code and a 4 MB stack per render.
:::

## What's next

- [Access control](/opencti/administer/access-control/) to create users and organize them in groups.
- [Notifiers](/opencti/configure/notifiers/) for notifications about knowledge.
