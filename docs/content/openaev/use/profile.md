---
title: Set up your profile
description: Set your name, theme, language and home dashboard in OpenAEV, the phone and PGP key injects use, change your password or email address, and renew your API token.
doc_type: how-to
products:
  - openaev
  - xtm-one
personas: [validation-engineer, exercise-planner]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/administration/profile/
---

Your profile holds what you decide for yourself in OpenAEV: your name, the theme and language of the interface, the dashboard **Home** opens on, the phone numbers and PGP key injects use when you are a target, your password and email address, and the token your scripts call the API with. Your theme, language and home dashboard are yours alone. Your email address, name, organization, country, phone numbers and PGP key also reach every member of the tenants you belong to, whatever their roles. Those who have **Manage teams & persons** can change them all but your email address. Your notifications have their own page: see [Get notified of score drops and changes](/openaev/configure/notifications/).

## Before you start

Every user has a profile: no capability is needed. The default administrator account, whose address and password come from the platform configuration (`openaev.admin.email` and `openaev.admin.password`, see the [admin settings](/reference/openaev/configuration/#openaev-admin)), has no **Password** and **Email** sections: change them in the configuration.

## Open your profile

In the top bar, open the account menu and click **Profile**. The page holds these sections:

| Section | What it holds |
| --- | --- |
| **Profile** | **Firstname**, **Lastname**, **Organization**, **Country**, **Phone number (mobile)**, **Phone number (landline)** and **PGP public key** |
| **User Experience** | **Theme**, **Language** and **Home dashboard** |
| **Password** | The change of your password |
| **Email** | The change of your email address |
| **API access** | Your API token, under **Token key** |
| **XTM One MCP server** | Shown only when OpenAEV is connected to XTM One |

## Set your preferences

:::steps
1. In **Profile**, check your **Firstname** and **Lastname**: they name you wherever OpenAEV shows a person, such as the members of a team. Click **Update** in that section.
2. In **User Experience**, choose the **Theme**: **Default** follows the one your administrators set, or force **Dark** or **Light**.
3. Choose the **Language**: **Automatic** follows the one your administrators set, or your browser's when they set none.
4. Choose the **Home dashboard**: the custom dashboard :menu[Home] opens on for you. **Platform default** keeps the one your administrators chose for everyone. See [Build dashboards of your validation results](/openaev/use/dashboards/).
5. Click **Update** in **User Experience**.
:::

Each section has its own **Update**, which saves only the fields of that section. When you save **Profile** or **User Experience**, what you typed in the other one and did not save yet stays in its fields.

::screenshot{id=openaev-profile alt="The profile page of the signed-in user: the Profile section with the names, organization, country, phone numbers and PGP key, above the User Experience section with the theme, language and home dashboard."}

## Set how injects reach you

When a scenario targets a team you belong to, injects use the contact details of the **Profile** section:

- **Phone number (mobile)** receives SMS injects.
- **Phone number (landline)** is kept with your details.
- **PGP public key** encrypts the **Send individual mails** injects whose **Encrypt this email** switch is on. Without a key, such an inject cannot reach you. An inject that also lists addresses in **Recipients** goes unencrypted to everyone, whatever the switch.

Each phone number has a **Dial code** list next to it. Type a country's name or its code in the list to find it: it shows each country with its code, such as `France (+33)`. Then type the number without the dial code, in digits. OpenAEV saves the two together, such as `+33612345678`. An empty number takes the dial code of your **Country**. When you change the **Country**, a number that has the previous country's code takes the new one. A number typed without a dial code is refused with **Pick a dial code and use digits only**. A number saved before, in another format, stays valid as long as you do not change it.

Click **Update** in **Profile** to save them.

::screenshot{id=openaev-profile-phone alt="The Profile section with France as country: the Dial code of the mobile phone number shows +33, followed by the number typed in digits."}

## Change your password

:::steps
1. In **Password**, enter your **Current password**.
2. Enter the **New password**, then again in **Confirmation**.
3. Click **Update**.
:::

Your other sessions of OpenAEV, in other browsers or on other devices, are signed out. The session you made the change in stays open.

## Change your email address

::diagram{id=openaev-profile-email-change}

:::steps
1. In **Email**, enter your **Current password** and the new **Email**.
2. Click **Update**. Your other sessions are signed out.
3. Open the email OpenAEV sends to your new address, and follow its link within 10 minutes. Your current address gets a notice of the request, without the link.
:::

Until you follow the link, your address does not change. Once you follow it, the new address applies, your other sessions are signed out again, and OpenAEV sends a confirmation to the new address and a notice to the previous one. An address that already belongs to another account is refused. If the link expired, start again from step 1.

## Use your API token

**API access** shows your **Token key**. A script or an integration that calls the OpenAEV API sends it in the `Authorization` header, as `Bearer` followed by the token, and acts with your rights. **API specifications** opens the description of every endpoint.

Click **RENEW** when the token may have leaked, or when someone who knew it leaves: OpenAEV deletes the token and creates a new one at once. Every script that used the old token stops working until you give it the new one. The default administrator's token comes from the setting `openaev.admin.token`, which the collectors, injectors and other XTM modules of the reference deployment use. To replace that token, change the setting and restart OpenAEV: each start sets the token back to the configured one.

:::example[Point a reporting script at OpenAEV]
The validation engineer of Grand Meridian Hotels sets **Country** to `France`: the **Dial code** of **Phone number (mobile)** shows `+33`. They type `612345678` and click **Update** in **Profile**: the SMS injects of the simulations that target their team reach `+33612345678`. In **User Experience**, they set **Language** to French, **Theme** to **Dark**, and **Home dashboard** to `Velvet Harbor replay`, then click **Update**. For the weekly report to Hélène Marchetti, the CISO, a script reads the simulations through the API, with the token stored in the variable `OPENAEV_TOKEN` of the script's vault:

```bash
curl -s https://openaev.example.com/api/exercises \
  -H "Authorization: Bearer $OPENAEV_TOKEN" \
  -H "Content-Type: application/json"
```

When the engineer leaves the team in March 2026, their successor gives the script the **Token key** of their own profile: the script runs with the rights of the person who owns the token. The departed engineer's token keeps working until their account is deleted: by a platform administrator, or, when the account belongs to this tenant only, by a user with **Delete teams & persons**.
:::

:::xtm-one[Use OpenAEV from an AI client]
When OpenAEV is connected to XTM One, the **XTM One MCP server** section gives the **MCP endpoint URL** that AI clients, such as Claude Desktop or Cursor, connect to. They work with scenarios, simulations, payloads and findings with your own rights, authenticated with a personal API key of XTM One, or by signing in with your XTM One account. A client that registers itself with XTM One to sign in is refused, unless an XTM One administrator allows self-registration or registers the client by hand in the **MCP clients** settings of XTM One. **Manage in XTM One** opens the **MCP Endpoint** tab of your XTM One profile, with the client configuration to copy; you create the key itself in the **API Keys** tab. Its **Authorized applications** card lists the clients that still hold an access you gave by signing in: one that does not renew its access for 30 days leaves the list. For each client, the card shows where it comes from, such as **Registered by an administrator** for a client registered by hand, what it can reach, such as `OpenAEV`, and when it was last used. **End access** signs a client out at once, and it must ask for your authorization to connect again. A client that uses an API key is not listed there: delete the key instead.
:::

## What's next

- [Get notified of score drops and changes](/openaev/configure/notifications/): choose what OpenAEV tells you, and how.
- [Build dashboards of your validation results](/openaev/use/dashboards/): build the dashboard your **Home** opens on.
