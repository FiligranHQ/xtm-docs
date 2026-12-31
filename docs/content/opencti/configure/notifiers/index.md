---
title: Send notifications by email or webhook
description: Create OpenCTI notifiers that send notifications by email or to a webhook, write their EJS templates, test them and choose who can use them.
sidebar_position: 3
doc_type: how-to
products:
  - opencti
personas: [admin, developer]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/notifiers/
  - opencti:/administration/tips-to-create-a-custom-notifier/
---

A notifier is the channel a notification goes through: the notification center of the interface, an email, or an HTTP call to another tool such as a chat or a ticketing system. This page shows how to create your own notifiers and write their templates, so that users can pick them in their triggers and digests, and playbooks can use them.

Two notifiers are built in and cannot be changed: **User interface**, which writes to the notification center, and **Default mailer**, which sends the standard OpenCTI email. Everything else is a custom notifier.

:::only{opencti=">=7.261117"}
A third built-in notifier, **Ingestion health default mailer**, sends ingestion health activity events to the recipient's email address. It cannot be changed either. The platform records these events with the Enterprise Edition only.
:::

## Before you start

- Your role has the **Manage customization** capability.
- For email notifiers, the platform can send email. See [SMTP](/opencti/administer/smtp/).
- For a webhook, you have the URL of the receiving service and know the JSON body it expects.

## Choose a connector

Each custom notifier is built on one of three connectors:

| Connector | Sends | You set |
| --- | --- | --- |
| Platform mailer | An email whose HTML you write, to the recipient's address | `title` (the subject) and `template` (the body), both EJS templates, required; `url_suffix`, optional, which your template reads as a variable |
| Simple mailer | An email in the standard OpenCTI layout, to the recipient's address | `title`, the subject as an EJS template, required; then, all optional: `header`, a line under the platform title, and `footer`, a line above the copyright, both inserted as HTML, where one `[text](https://...)` at the end of the line becomes a link: only the last link is converted, and any text after it is dropped; `logo`, an image you upload in the form, shown at the top; `background_color`, a CSS color for the band above it; `url_suffix`, added to the **View** link of each event, after `?source=email&` |
| Generic webhook | An HTTP request with a JSON body | `verb` (`GET`, `POST`, `PUT` or `DELETE`), `url` and `template` (the JSON body, as an EJS template), required; `params` (query string) and `headers`, optional, as name and value pairs |

`url_suffix` tags the traffic the email brings, for example `utm_source=opencti&utm_medium=email`.

::::only{opencti="<7.261204"}
:::warning
The **DELETE** verb of the Generic webhook is stored with a leading space in this version, and the call fails. Use `POST` or `PUT`.
:::
::::

:::only{opencti=">=7.261204"}
A Generic webhook saved with the `DELETE` verb before 7.261204 sends `DELETE` too.

OpenCTI stores and sends the `headers` of a Generic webhook the way the HTTP request needs them. It removes the spaces around each name and value, and the colons at the end of a name, so `Authorization:` copied from a curl command becomes `Authorization`. A name may then hold only letters, digits and the characters ``!#$%&'*+.^_`|~-``, and a value only tabs, printable ASCII characters and Latin-1 characters such as `é`, with no line break inside it. Otherwise **Test** shows an error that names the header, such as `Invalid webhook header "X API Key"`, and the notifier cannot be saved. A header whose name is empty is refused too: remove the empty row before you save.
:::

:::only{opencti=">=7.261127"}
A webhook whose `url` points to your internal network, such as a chat server on a private address, works by default: OpenCTI logs a warning, once for that destination. When your platform engineer blocks internal destinations (`outbound_requests:block_internal_destinations`), the call fails unless `outbound_requests:allow_list` holds its host, its domain, its IP address or a range that contains it, and **Test** shows an error that names the host. See [Block the destinations on your internal network](/deploy/plan/network/#block-the-destinations-on-your-internal-network).
:::

A notifier works per recipient. When a trigger or a digest has several recipients, for example a group, OpenCTI renders the template and sends once for each of them, with the data that recipient is allowed to see. A mailer then reaches each analyst. A webhook on a live trigger is called for the first recipient only, with the data that recipient sees. On a digest or an activity alert, it is called once per recipient, so a chat channel would get the same message several times. Attach a webhook notifier to a trigger with a single recipient, such as the user who owns the channel.

:::only{opencti=">=7.261119"}
That recipient can be a service account, through webhook notifiers only: OpenCTI sends a service account no email and no notification in the interface. A service account receives the notifications of a trigger that names it as a recipient; a group or an organization that a trigger targets reaches its human users only.
:::

:::only{opencti="<7.261119"}
Not a service account: OpenCTI sends no notification to a service account, whatever the notifier.
:::

## Create a notifier

:::steps

1. Open :menu[Settings > Customization > Notifiers] and click **Create Notifier**.
2. Fill **Name** and **Description**. Users see them when they choose a notifier.
3. Pick the **Notification connector**. Its fields appear under the form.
4. In **Accessible for**, add the users, groups or organizations that may use the notifier. Users with **Manage customization** always see every notifier.
5. Fill the fields of the connector. For a template, see [Write a template](#write-a-template).
6. Click **Test**. In the **Testing notifier** dialog, pick a sample in **Choose target** (**Sample Notification**, **Sample Digest** or **Sample Activity Alert**) and click **Test** again. A mailer sends the sample to your own email address; a webhook calls its URL. The dialog shows **OK** or the error.
7. Click **Create**.

:::

::screenshot{id=opencti-notifier-test-dialog alt="The Testing notifier dialog with the Choose target list set to Sample Notification and the Test button."}

::screenshot{id=opencti-notifiers-list alt="The Notifiers page with the Configuration card on top and the list of custom notifiers, including the two Microsoft Teams samples."}

The notifier now appears in the notifier lists of triggers, digests and activity alerts for the users of **Accessible for**, and in the **Send to notifier** playbook component for everyone who edits playbooks, whatever **Accessible for** holds. To change it, open the menu of its row and choose **Update**: the **Notifier edition** panel opens, with the same fields and **Test** button; click **Save**. To remove it, choose **Delete**: triggers that used it stop sending through it.

:::only{opencti=">=7.260811"}
The **Configuration** card at the top of the page has one platform setting: **Automatically notify users when they are assigned as participant or assignee**. When it is on, users are notified, through the **Personal notifiers** of their profile, when they become an assignee or a participant of an object, then of every change to it and of its deletion.
:::

The platform also comes with two webhook notifiers for Microsoft Teams, ready to adapt. See [Microsoft Teams notifier samples](/opencti/configure/notifiers/samples/).

## Write a template

Templates use [EJS](https://ejs.co/), HTML or JSON with tags that insert data:

| Tag | Does |
| --- | --- |
| `<%= value %>` | Inserts the value, escaped: for HTML in a mailer, for a JSON string in a webhook |
| `<%- value %>` | Inserts the value as it is, for example `<%- JSON.stringify(data) %>` |
| `<% code %>` | Runs JavaScript without output, for loops and conditions |

### The data a template receives

| Variable | Contains |
| --- | --- |
| `content` | A readable summary: a list of `{title, events}`, where each event has `operation`, `message` and `instance_id`. `notification_content` is the same list |
| `data` | The full events: a list of `{notification_id, type, message, instance}`, where `instance` is the STIX 2.1 object, with its OpenCTI extension; in an activity alert, it is the context data of the event, such as `id`, `entity_type`, `entity_name` and `input` |
| `notification` | The trigger: `id`, `name`, `trigger_type` (`live` or `digest`), `period` for a digest (`hour`, `day`, `week` or `month`) and `created` |
| `user` | The recipient, as `user.user_email` |
| `settings` | The platform: `platform_title`, `platform_email`, `platform_base_url` and `platform_theme` |
| `platform_uri` | The base URL of the platform, to build links such as `<%= platform_uri %>/dashboard/id/<%= content[0].events[0].instance_id %>` |
| `doc_uri`, `background_color` | The documentation URL, and a dark background color without its `#`: `0a1929`, or the dark background a platform customized before custom themes, whatever the theme in use. Write `#<%= background_color %>` in CSS |

Anything else is removed before rendering: a template cannot read other fields of the trigger, the user or the settings.

:::only{opencti=">=7.261210"}
`doc_uri` holds `https://filigran.io/docs/opencti/`, the OpenCTI space of this documentation.
:::

:::only{opencti="<7.261210"}
`doc_uri` holds `https://docs.opencti.io`.
:::

The `message` of an update says who made it, for example ``[report] Velvet Harbor infrastructure moves to new hosting - `jdoe` adds `hotel-sector` in `Label` ``.

:::only{opencti="<7.261117"}
A test sends samples: `instance` then holds only an `id`, and `notification` only `created`, so guard optional fields with `|| ''`.
:::

:::only{opencti=">=7.261117"}
A test sends samples that exist nowhere in the platform. Each `instance` holds `id`, `type`, `entity_type`, `name` and an empty `objectMarking`, plus `input`, the edited fields, in **Sample Activity Alert**: the report `[TEST] Sample report`, plus the malware `[TEST] Sample malware` in **Sample Digest**, or the synchronizer `[TEST] Sample synchronizer` in **Sample Activity Alert**. `notification` holds `created`, `trigger_type` and a `name`, such as `[TEST] Sample live trigger` or `[TEST] Sample digest trigger`. Guard the other fields with `|| ''`.
:::

:::only{opencti=">=7.261030"}
Each `instance` of `data` from a trigger on knowledge also carries `objectMarking`: its markings, each with `definition_type`, `definition`, `x_opencti_color` and `x_opencti_order`, limited to the markings the recipient can see. In an activity alert, `objectMarking` is always empty. Use it to print the TLP in the message: `<%= (data[0].instance.objectMarking || []).map(function(m) { return m.definition; }).join(', ') %>`.
:::

`content` and `data` are lists. A live trigger sends the events of one entity: by default, OpenCTI gathers those that happen within 60 seconds (`publisher_manager:buffering_seconds`), so even a live notification can hold several events. A digest groups the events of a period. Loop over them.

```ejs
<% content.forEach(function(item) { %>
  <h3><%= item.title %></h3>
  <ul>
  <% item.events.forEach(function(event) { %>
    <li><%= event.operation %>: <%= event.message %></li>
  <% }) %>
  </ul>
<% }) %>
```

In the Platform mailer and the title of the Simple mailer, `octi.markdownToHtml()` turns a Markdown text into HTML, for example a description: `<%- octi.markdownToHtml(data[0].instance.description) %>`.

::::only{opencti=">=7.261117"}
### Title variables

The `title` of a Platform mailer, the subject of its email, also takes variables, shorter to write than EJS tags. When you pick **Platform mailer**, the form says so above the `title` field, with a **See the available variables** link, suggests `e.g. New alert: $notification.name` in the empty field, and reminds you under it that a missing value is left empty.

:::only{opencti=">=7.261210"}
The **See the available variables** link opens this section, **Title variables**, of the OpenCTI documentation.
:::

- A variable starts with `$` and one of the variables of [the data a template receives](#the-data-a-template-receives): `notification`, `notification_content`, `content`, `data`, `user` or `platform_uri`. `.field` and `[index]` go further down: `$notification.name`, `$notification_content[0].title`, `$data[0].instance.name`.
- A text, a number or a true or false value is inserted as it is. A list of such values is joined with commas, for example `$data[0].instance.labels`. `.length` gives the size of a list, for example `$data.length`, the number of events.
- A path that leads nowhere, or to an object, gives an empty text: the email is sent anyway.
- Any other `$`, such as `$settings` or a price, stays as written. Variables are read outside EJS tags only, and a title can mix both.
- The subject is plain text: neither variables nor `<%= %>` escape HTML characters, so `&` stays `&`. Line breaks and runs of spaces become a single space.

The Simple mailer's title takes EJS only.

:::example[Name the trigger and the report in the email subject]
The CTI lead of Example CERT receives the alerts of the trigger "New hotel-sector reports" by email, and wants to sort them in the mailbox without opening them. The administrator creates a Platform mailer with this `title`:

```text
[OpenCTI] $notification.name: $notification_content[0].title
```

When the report "Velvet Harbor infrastructure moves to new hosting" matches the trigger, the subject reads `[OpenCTI] New hotel-sector reports: Velvet Harbor infrastructure moves to new hosting`. **Test** with **Sample Notification** sends `[OpenCTI] [TEST] Sample live trigger: [TEST] Sample report`. For a daily digest, where the first entity says little, `[OpenCTI] $notification.name: $data.length events` counts the events instead.
:::

::screenshot{id=opencti-notifier-title-variables alt="The Create a notifier panel with the Platform mailer connector, its title field holding two variables, the See the available variables link above it and the EJS hint under the template."}
::::

### A webhook body

The rendered webhook template must be valid JSON, because OpenCTI parses it before sending. Inside a JSON string, use `<%= %>`: it escapes quotes and line breaks for you.

```ejs
{
  "text": "<%= content[0].events[0].message %>",
  "link": "<%= platform_uri %>/dashboard/id/<%= content[0].events[0].instance_id %>",
  "labels": <%- JSON.stringify(data[0].instance.labels || []) %>
}
```

To see everything a template receives, test a notifier whose template prints the variables, such as `<%- JSON.stringify(data) %>` in a mailer.

:::example[Post new hotel-sector reports to the SOC chat]
The SOC of Example CERT works in a chat tool whose incoming webhook takes a JSON body with a `title` and a list of `events`. The SOC lead attaches it to their own trigger "New hotel-sector reports", live or in a daily digest, so that the channel gets each message once, with one line per report, its labels and a link.

- **Name**: `SOC chat webhook`
- **Description**: `Posts notifications to the SOC channel of the chat tool`
- **Notification connector**: **Generic webhook**
- **Accessible for**: the **SOC analysts** group, so that only the SOC can post to its channel
- `verb`: `POST`
- `url`: `https://chat.example.com/hooks/soc-cti`
- `headers`: `Content-Type` set to `application/json`
- `template`:

```ejs
{
  "title": "<%= notification.name || 'OpenCTI notification' %>",
  "events": [<% data.forEach(function(entry, index) { %><% if (index > 0) { %>,<% } %>
    {
      "operation": "<%= entry.type %>",
      "message": "<%= entry.message %>",
      "name": "<%= entry.instance.name || '' %>",
      "labels": <%- JSON.stringify(entry.instance.labels || []) %>,
      "link": "<%= platform_uri %>/dashboard/id/<%= entry.instance.id %>"
    }<% }) %>
  ]
}
```

The template loops over `data`, so it works whether `data` holds one event or many, from a live trigger or a digest; the comma goes between events only, which keeps the JSON valid. Each `|| ''` covers a field that some events lack: the test samples carry no labels, so **Test** with **Sample Notification** or **Sample Digest** returns **OK** too. When an analyst labels the report "Velvet Harbor infrastructure moves to new hosting" with hotel-sector, the report starts to match the trigger, so the event reads as a creation, and the channel receives:

```json
{
  "title": "New hotel-sector reports",
  "events": [
    {
      "operation": "create",
      "message": "[report] Velvet Harbor infrastructure moves to new hosting",
      "name": "Velvet Harbor infrastructure moves to new hosting",
      "labels": ["hotel-sector"],
      "link": "https://opencti.example.com/dashboard/id/report--5f1a5e3c-7b8d-4c2e-9a41-3d6f0b2c8e17"
    }
  ]
}
```
:::

### Keep templates light

Templates run in a sandbox, with a time limit of 5 seconds and a memory limit. A template that loops for too long or builds very large strings fails, and its notification is not sent: the platform logs `Publisher manager notification processing error`, or `Publisher manager buffered notification processing error` for a live trigger or an activity alert. Use `content` for readable text and `data` only for the fields you need, and test with **Sample Digest**, the largest sample.

:::only{opencti=">=7.261229"}
The log line of a failed notification, at the `warn` level, names its notifier, in `notifierName` and `notifierId`, beside its connector (`notifierType`), the recipient (`userId`) and the `cause`. OpenCTI logs from the `info` level by default; xtm-docker sets the `error` level, which hides these lines. Raise `APP__APP_LOGS__LOGS_LEVEL` to `warn` while you investigate, as [Raise the log level](/deploy/operate/troubleshoot/#raise-the-log-level) shows, then search the logs for the notifier's name.

OpenCTI checks a template in the program EJS compiles it into, so a template EJS accepts is read as EJS reads it, whitespace tags such as `<%_` and `-%>` included. The check refuses these, whatever the data:

- `this`, `super`, `with` and `import`, and `await` or `yield` outside an `async` function or a generator of the template.
- `eval`, `Function`, `Proxy`, `Reflect`, `globalThis`, and any other name that is neither a variable of the data nor one the template declares. Standard objects such as `JSON`, `Math`, `Date`, `String` and `Array` stay available; `Object` offers only `keys`, `values`, `entries`, `fromEntries` and `assign`.
- Properties such as `constructor`, `prototype` and `__proto__`.

Saving does not render the template: click **Test**, which shows the error, such as `Access to 'this' is forbidden`.
:::

::::only{opencti=">=7.260811"}
For platform engineers, these settings bound what a notifier may take:

- `publisher_manager:webhook_timeout` (`PUBLISHER_MANAGER__WEBHOOK_TIMEOUT`), 300000 ms by default: how long OpenCTI waits for a webhook to answer.
- `notification_manager:max_digest_content_size` (`NOTIFICATION_MANAGER__MAX_DIGEST_CONTENT_SIZE`), 500 MB by default: beyond it, a digest is cut and a warning is logged.

:::only{opencti=">=7.261030"}
- `safe_ejs:resource_limits:max_old_generation_size_mb` (`SAFE_EJS__RESOURCE_LIMITS__MAX_OLD_GENERATION_SIZE_MB`), 50 MB by default: the memory of each template render. Raise it if large digests fail to render. See [Technical customization](/reference/opencti/configuration/#technical-customization).
:::

:::only{opencti=">=7.261204"}
- `safe_ejs:max_pool_size` (`SAFE_EJS__MAX_POOL_SIZE`), 4 by default: how many templates render at the same time, each with its own memory. When all are busy, the next render waits for a free one, and the wait does not count in its 5 seconds. Raise it if many notifications go out at once and the platform has memory to spare.
:::

The first two are in [Engines, schedules and managers](/reference/opencti/configuration/#engines-schedules-and-managers).
::::

## What's next

- [Microsoft Teams notifier samples](/opencti/configure/notifiers/samples/), two Microsoft Teams templates to start from.
- [Get alerted when knowledge changes](/opencti/use/automate/notifications/), where users create triggers and digests.
- [Get alerted on security events](/opencti/configure/activity/triggers/), alerts on user activity.
- [Playbook components reference](/reference/opencti/playbook-components/) for **Send to notifier**.
