---
title: How access works in XTM One
description: The two roles of XTM One, how accounts are created, changed and disabled, what groups and group managers do, who reads and acts on CTEM, and how sharing decides who reaches each agent and resource.
doc_type: explanation
products:
  - xtm-one
personas: [admin]
owner: docs-xtm-one
last_reviewed: 2026-11-26
migrated_from:
  - xtm-one:/administration/introduction/
---

XTM One has two roles, **Administrator** and **User**, and no finer permission set: what a user reaches is decided by who owns a resource and with whom it is shared, and, for the CTEM signals and cases, by the right their groups grant. As an administrator, you create the accounts, organize them in groups, choose who follows a team's AI usage and who acts on exposures, and decide what the whole company may use. This page explains that model, the **Users and groups** screen of the **Administration** menu, and what to check after a change.

::diagram{id=xtm-one-administer-access}

## Two roles

| Role | What it gives |
| --- | --- |
| **User** | Chats with the agents they may reach, builds their own agents, knowledge bases, prompts and tools, and shares them. Sees no administration menu. |
| **Administrator** | Everything a user does, plus the **Administration** menu (**Observability**, with **Model usage**, **Outcomes**, **Traces** and **Sessions**, then **AI Adoption**, **Platform Health**, **Users and groups**, **Objects**, **Audit logs** and **Settings**) and, on a platform in its XTM One mode, **Intents** in the **Orchestration** menu. Only an administrator edits a company-managed resource. |

The role is the only switch. **Promote** and **Demote**, on a user's page, change it, and every change is recorded in **Audit logs**.

Four ways give the administrator role without an administrator choosing it:

- **The bootstrap account.** The account of `ADMIN_EMAIL` (`admin@filigran.io` when unset) is created at the first start and reset at every start: its password goes back to `ADMIN_PASSWORD`, its role to administrator, and the account is enabled again. It shows a **Platform Admin** badge, and nobody can demote, disable or delete it. Change its password in the deployment, never on the screen.
- **The first account.** Whichever way the first account of the platform is created, it is an administrator.
- **Single sign-on, when you ask for it.** With **Automatically admin users** on, everyone who signs in through that method becomes an administrator at each sign-in. See [Configure single sign-on](/xtm-one/administer/sso/).
- **The XTM Hub, when it decides.** With `XTM_HUB_ADMIN_GROUP` set, each OIDC sign-in takes its role from the XTM Hub, which demotes too, and **Audit logs** records each change. See [Let the XTM Hub decide](/xtm-one/administer/sso/#let-the-xtm-hub-decide).

:::warning[Keep an administrator who can always sign in]
The bootstrap account keeps working when the identity provider is down, as long as **Local Authentication** stays on. Store its password where your emergency procedures are.
:::

## Users

:menu[Administration > Users and groups] opens on the **Users** tab, a table of every account with its email, its role (**Admin** or **User**, and **Platform Admin** for the bootstrap account) and its creation date, then, on a wide screen, its **Status** (**Active** or **Disabled**) and **Sign-in method**. **Columns** brings in how many integrations, MCP servers, agents and knowledge bases the person owns, and the columns a narrow screen hides. Search by name or email, filter by **Role**, **Status**, **Created** (the last 24 hours, 7, 30 or 90 days) and **Groups**, and download the list with **Export CSV**. With a filter on, the total shows how many accounts match out of all of them. Clicking a row opens the person's page.

The screen lives at `/users-and-groups`, with the **Groups** tab at `/users-and-groups/groups` and a person's page at `/users-and-groups/users/` followed by their id. A link saved under a former address, such as `/users` or `/groups`, opens **Page not found**: open the page again from the menu.

::screenshot{id=xtm-one-administer-users alt="The Users tab of Users and groups: the accounts in a table with their email, role and creation date, Hélène Marchetti with the admin shield and the Admin badge."}

### Create an account

Four ways bring a person in:

- **New User** creates the account now, from a form at `/users-and-groups/users/new`. Under **Account Type**, choose **Local Account** to set an email and a password yourself, or **SSO Pre-provision** to create it without a password: the person's first single sign-on links to it by email, with the role you set. **SSO Pre-provision** is offered once OpenID Connect or SAML is on. Fill in **Email** and **Full Name**, and the **Password** of a local account. Turn on **Administrator** to create an administrator. **Create User** opens the new person's page. XTM One refuses an email another account already has, whatever its capitals.
- **Invite user** emails a single-use link bound to one address and one role. The invitee sets their own password, and you never see it. The link lasts 7 days by default (`INVITATION_EXPIRE_HOURS`, at most 30 days). An invitation works even while **Local Registration** is off or the email domain is not allowed. **Pending invitations**, in the same dialog, lists the links not used yet, and revokes one.
- **Single sign-on** creates the account at the first sign-in, unless you turned on-the-fly creation off. See [Configure single sign-on](/xtm-one/administer/sso/).
- **SCIM provisioning** lets an identity provider such as Microsoft Entra create, update and deactivate accounts through System for Cross-domain Identity Management (SCIM), from a token you generate in :menu[Administration > Settings > Access and security > Provisioning]. It creates a **User** without a password, and links an account that already has the same email instead of creating a second one. See [Set up the platform in Settings](/xtm-one/administer/settings/#access-and-security).

A local password has at least 8 characters by default (`MIN_PASSWORD_LENGTH`), with a letter and a digit. Invitations and password reset emails need an SMTP server: when it refuses the message, the dialog says so and the link stays pending.

::screenshot{id=xtm-one-administer-new-user alt="The New User form with Local Account selected, the email and full name of Lucie Fontaine filled in, the Password field and the Administrator switch off."}

### A user's page

| Tab | What it holds |
| --- | --- |
| **Profile** | Name, role, sign-in method, the **Email** card (see [Change the email of an account](#change-the-email-of-an-account)), the password (**Set a password directly** or **Email a reset link**) and **Two-factor authentication** |
| **Groups** | The groups the person belongs to: **Add to Group**, **Remove from group** |
| **Objects** | What the person owns: integrations, MCP servers, agents, knowledge bases, custom tools |
| **API Keys** | Their personal API keys, with **Revoke** |
| **Quotas** | Their own agentic limit, which wins over their groups' and the platform default. Requires the Enterprise Edition |
| **Activity** | Their entries of the audit log, in the table of [Audit logs](/xtm-one/administer/audit-logs/): search them and filter them by **Action**, **Entity** and **Time range** |

The secret of an authenticator app and its recovery codes are never readable, not even by an administrator. When a person loses their device, **Reset two-factor** clears the enrollment: they sign in with their password alone until they enroll a new one.

### Change the email of an account

OpenCTI, OpenAEV and OpenCRQ find a person's account by its email, so people cannot change their own: only an administrator does. In the **Email** card of the **Profile** tab, type the **New email** and click **Change**. The card works for an account that signs in through single sign-on too, to align it with the identity provider.

- The address must not belong to another account, and must be in the **Allowed email domains** when that list is set.
- When an SMTP server is configured, the old and the new address both get a notice. The password reset links already sent stop working.
- **Audit logs** records the change with the old and the new address.
- The bootstrap account keeps the address of `ADMIN_EMAIL`: its card has no field, and no other account can take that address.

A script signed in as an administrator does the same with `PUT /api/v1/users/{user_id}/email`.

### Disable, impersonate, delete

- **Disable** stops the person from signing in and stops everything that runs as them. It first opens **Disable {name}?**, which lists under **What happens** what the account will lose, then **Disable account** does it. See [What disabling an account does](#what-disabling-an-account-does).
- **Enable** gives the account back its sign-in, its private agents, its paused assignments and the objects moved away from it. See [Enable an account again](#enable-an-account-again).
- **Impersonate** signs you in as the person, to see what they see. A banner shows it the whole time, and the impersonation ends with your own session. What you do meanwhile is recorded in [Audit logs](/xtm-one/administer/audit-logs/) under the person's email: only the **Impersonate** entry that starts it is yours. A disabled account cannot be impersonated.
- **Delete** removes the account and everything it owns privately: agents, assignments, runs, conversations, integrations, knowledge bases, MCP servers, custom tools, API keys and audit entries. Its company-managed resources pass to you, the administrator who deletes it. It cannot be undone. Transfer what the team still needs first.

You cannot disable or delete your own account, nor the bootstrap account. Disable rather than delete when someone leaves: the account, its history and its shares stay, and nothing runs as the person any more.

### What disabling an account does

Every way of disabling an account runs the same steps: **Disable** on the person's page, the identity provider through SCIM (an account set inactive, or removed: XTM One then deactivates it and purges nothing), and an AI agent with the **User Administration** tools. The dialog counts each step before you confirm:

| Step | What happens |
| --- | --- |
| Sign-in and keys | The person can no longer sign in, and their personal API keys are revoked. |
| Live work | Their running and queued runs stop, their armed timers and their scheduled actions are cancelled. |
| Private agents | The agents they own that are neither shared nor company-managed are disabled, with their assignments. |
| Shared objects | Their shared and company-managed agents, fleets, workspaces and integrations move to the platform administrator: the `ADMIN_EMAIL` account when it is active, else the oldest active administrator. |
| Assignments run as them | On a moved agent, the assignments that run as the person are paused; the others keep running as the new owner. |
| Integrations | Their private integrations are disconnected, and their personal sign-ins to shared integrations are removed. |

Their group memberships and the shares that name them are kept, for audit and for a later **Enable**. Their private fleets and workspaces stay with them: nothing in them runs. When no other active administrator exists, the shared objects stay with the account, and the dialog warns about it.

Every active administrator gets a notification, and an email when an SMTP server is configured. Each object the steps moved, paused, disconnected or had to keep with the account, and another person's agent that used one of the disconnected integrations, waits in the **Deactivation review** card of :menu[Administration > Settings > Access and security > Provisioning]. **Mark as kept**, **Mark as reassigned** or **Mark as deleted** records what you decided, once you have done it: marking an object changes nothing else.

On your own page, the dialog only says "Cannot deactivate yourself", and **Disable account** stays off. The bootstrap account, marked **Platform Admin**, has no **Disable** at all.

::screenshot{id=xtm-one-administer-user-disable alt="The Disable Sophie Laurent? dialog: under What happens, the count of shared agents that move to the platform administrator, then the Disable account button."}

### Enable an account again

**Enable** runs no dialog. It gives back the sign-in, turns the private agents on again, resumes the assignments paused because of the person, and returns the moved objects to them. An object comes back only if the successor still owns it and no administrator marked it in **Deactivation review**. Revoked API keys, cancelled timers and scheduled actions, stopped runs and disconnected integrations stay ended: the person creates new keys and connects their integrations again.

## Groups

A group gathers people to share resources with them at once, to give them a quota, to let a manager follow their AI usage, to switch AI off for them, or to let them read and act on CTEM. The **Groups** tab of :menu[Administration > Users and groups] lists the groups with their description, number of members and creation date, and their **Kind** on a wide screen. An **Auto join** badge marks a group single sign-on users join. Search by name or description, filter by **Kind** and **Members** (**Has members** or **Empty**), and download the list with **Export CSV**.

::screenshot{id=xtm-one-administer-groups alt="The Groups tab of Users and groups: the groups sorted by name with their member counts, CTEM Viewers marked with the Auto join badge, and the New Group button above the table."}

**New Group** asks for a **Name** and an optional **Description**, then **Create Group** opens the new group's page. The name must be unique: XTM One refuses one another group already has. A new group starts empty and **Not classified**, with **AI disabled for this group** off, **No CTEM access** and **Single sign-on users join this group** off: change them on its **Overview**.

A group's page has four tabs:

- **Overview**: its name, description and **Kind**, then the **AI access** card, the **CTEM access** card on a platform in its XTM One mode, and the **Auto join** card. **Kind** gives no access: it labels the group in the **Kind** filter of the **Groups** tab, offers the **Org unit** groups as departments in Settings, and lets an agent with the platform insights tools split AI usage by kind. It is **Org unit**, **Access list**, **Distribution list** or **Not classified**.
- **Members**: a table of the members with their email, role, a **Manager** badge for the group's managers, and the date they were **Added**. Search it and filter it by **Role** and **Manager** (**Managers** or **Other members**); a row opens the person's page. **Add a member...**, above the table, picks a person who is not in the group yet. **Remove from group**, on a row, takes one out. Before you add or remove someone, XTM One lists what the group's shares lend them or take from them.
- **Managers**: the people who follow the group's AI usage.
- **Quotas**: an agentic limit for each member, which a member's own limit overrides. Requires the Enterprise Edition.

With SAML, groups can follow your directory: the groups of the assertion are synchronized at each sign-in, and created when missing. See [Configure single sign-on](/xtm-one/administer/sso/#map-saml-groups).

### Group managers

A group manager follows the AI usage of the group's current members in **Model usage**: the agents they use, the costs, the errors, exported as CSV. A manager does not have to be a member, and gets no other right: the **Administration** menu shows them **Model usage** only, narrowed to the groups they manage. Add one with **Add a manager...** on the **Managers** tab.

### Switch AI off for a group

The **AI access** card of a group's **Overview** turns AI off for its members alone, where the platform switch turns it off for everyone (see [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/)). Turn on **AI disabled for this group**: the change applies at once, without **Save changes**, and **Audit logs** records it as "Switched AI off for group" with the group's name.

::screenshot{id=xtm-one-administer-group-ai-access alt="The AI access card of the Outside auditors group, with AI disabled for this group turned on."}

- **What members lose.** No chat, no agents, and nothing runs a model on their behalf: the work done for them in the background, such as an assignment run acting as them or a task they delegated, is held as on a platform with AI off. This holds whatever their other groups say, and administrators who are members are held to it too.
- **What keeps working.** Everything that needs no model: their agents, knowledge bases, flows, runs and traces stay readable, flows without an AI step keep running, and an administrator held by it still reaches every setting.
- **What members see.** Their home reads **AI is switched off for your group**, and the AI actions are disabled with "AI is disabled for your group. Ask an administrator if you need it.".

AI comes back for a person when you turn the switch off, remove them from the group, or delete the group.

### Choose who reads and acts on CTEM

Continuous Threat Exposure Management (CTEM) signals and cases belong to the whole organization, not to one owner, so groups decide who reaches them. On a platform in its XTM One mode, the **CTEM access** card of a group's **Overview** grants its members one right, saved as soon as you pick it:

| Right | What the members get |
| --- | --- |
| **No CTEM access** | Nothing through this group: no **CTEM** menu, signals, cases, CTEM agent tools or triggers. The default of a new group. |
| **View signals and cases** | Every signal and case of the organization, read only. |
| **View and decide** | Also triage signals, change cases (owner, due date, state, accepted risk) and answer the case decisions. |

::screenshot{id=xtm-one-administer-group-ctem-access alt="The Overview of the CTEM Operators group: the CTEM access card set to View and decide with Notify the members of case decisions on, and the Auto join card below it with its switch off."}

- **The strongest right wins.** A person in several groups gets the strongest of their rights. Administrators keep full access whatever their groups.
- **Without a right, no CTEM.** The **CTEM** menu is hidden, the home page is not the CTEM command center, and the API refuses the signals and cases. An agent acts with the right of the person it works for, so it gets no CTEM tool either.
- **Case decisions go to the deciders.** With **View and decide**, **Notify the members of case decisions** (on by default) sends the members the decisions of the cases. A decision a company-managed fleet asks waits for every such group with an active member; whoever answers first decides for all. Turned off, the members still answer from the case page, without a notification. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).
- **A group can own cases.** When the owner of an asset group or of a primary asset is the name of a platform group with an active member, the cases opened on those assets belong to that group. Its first active manager leads them, else its first active member by account creation, and the case's **Why this owner** names the team. Owning a case grants no CTEM right: the members still need one through a group.

A platform in its XTM One mode comes with two groups, which you may rename:

- `CTEM Viewers`, **View signals and cases**: every account joins it once, when it is created, whatever the way. When the group first appears, every active account joins it. Remove someone and they stay out: nothing adds them back at their next sign-in.
- `CTEM Operators`, **View and decide**: empty. Add the people who answer for exposures.

A seeded group you delete comes back at the next start, as it was first seeded. To keep CTEM from people, empty the group or set it to **No CTEM access** instead.

### Add single sign-on users to a group automatically

The **Auto join** card of a group's **Overview** has one switch, **Single sign-on users join this group**. While it is on, everyone who signs in through OpenID Connect or SAML joins the group at every sign-in: an account created at that sign-in, a pre-provisioned account and an existing one alike. A local, SCIM or API account joins the first time it signs in through single sign-on.

- Members added by hand, by SAML group mapping or by SCIM stay as they are, and the SAML group mapping never removes a member auto join added.
- You can remove such a member, but their next single sign-on adds them back while the switch is on.
- **Audit logs** records each membership auto join adds.
- `CTEM Viewers` has the switch on, but serves it once, at the creation of the account, never at a sign-in.

See [Configure single sign-on](/xtm-one/administer/sso/).

## Sharing decides what a user reaches

Every agent, knowledge base, prompt, skill, integration, MCP server, custom tool and variable has an owner, and is private to them until it is shared. Each list of the platform shows three tiers, administrators included: your own items, the items shared with you, and the items the company publishes.

- **Shared with people and groups**: the owner picks each person or group and their access, **Read only** (view and use), **Can configure** (also edit the configuration) or **Full access (incl. chats)** (also the other users' chat history and the agent's traces). A person reached both directly and through a group gets the stronger access.
- **Company-managed**: visible to every user, and edited by administrators only. **Restrict access** keeps a company-managed resource to the people and groups you list.
- **Built-in**: the agents XTM One ships are company-managed. Their persona, handovers, gates and assignments are locked by the product; an administrator changes only their integrations, MCP servers, knowledge bases, skills, custom tools, organization notes, model and tool approvals, and turns them off or on. The agents of Platform Health are read-only for everyone. See [The agent's page](/xtm-one/build/agents/#the-agent-s-page).

An owner changes with **Transfer ownership**, in the page menu of an agent or a fleet. The owner of a personal one gives it to another active account, and an administrator transfers any one but the built-in agents and fleets and those of Platform Health. People with **Can configure** access manage an agent or a fleet without owning it, so they cannot transfer it. With **Keep edit access**, the former owner keeps editing it, without its chats. On every other resource, only an administrator changes the owner. See [Give it to another person](/xtm-one/build/agents/#give-it-to-another-person) and [Give a fleet to another person](/xtm-one/build/fleets/#give-a-fleet-to-another-person).

Sharing a resource can lend what it carries, such as an integration's credential. XTM One says so before the change: see [Share agents and resources](/xtm-one/build/sharing/).

Administrators find any item, whoever owns it, fleets included, in :menu[Administration > Objects]. Search its table and filter it by **Type**, **Owner**, **Status** and **Scope** (**Company-managed** or **Personal**); a row opens the item. Opening another person's agent shows it whole, with what it is bound to. Reading the delegations of another user's agent, or the command history of another person's machine, is recorded in **Audit logs** as a `break_glass` entry.

## Check after a change

- **Audit logs** records every role change, email change, account toggle, impersonation, group change, the AI access of a group included, and sharing change, with who did it.
- A user's **Objects** tab shows what they own before you disable or delete them, and **Disable {name}?** counts what disabling will stop and move.
- The **Deactivation review** card of :menu[Administration > Settings > Access and security > Provisioning] lists what each deactivation moved, paused, disconnected or kept, until you mark it.
- The **Security audit** of Settings lists the active accounts nobody signed in to for 30 days that still own an automation. See [Set up the platform in Settings](/xtm-one/administer/settings/#access-and-security).

:::example[Organize the security teams of Grand Meridian Hotels]
Hélène Marchetti, the CISO, administers XTM One at `https://xtm-one.grand-meridian.example`, which signs people in through Microsoft Entra ID.

1. On the **Groups** tab of :menu[Administration > Users and groups], she creates **CTI team**, **SOC** and **Crisis cell**, and sets the **Kind** of each to **Org unit**.
2. On the **Users** tab, she adds Camille Roux to **CTI team**, Paul Garnier to **SOC**, and Julien Bernard to **SOC** and **Crisis cell**. Sophie Laurent, the AI engineer, gets no group: she builds the agents.
3. On the **Managers** tab of **SOC**, she adds Julien Bernard, the SOC manager: he follows the night shift's AI costs in **Model usage**, and nothing more.
4. On the **Members** tab of `CTEM Operators`, she adds Julien Bernard too: he triages the signals and answers the decisions of the CTEM cases, notified in the bell. Camille and Paul stay in `CTEM Viewers` and read the cases without changing them.
5. Sophie shares her agent "Night shift triage" with **SOC**, **Read only**, and "Velvet Harbor watcher" with **CTI team**, **Read only**. Paul and Camille chat with them; neither can change their instructions.
6. Hélène makes "Crisis briefer" company-managed, with **Restrict access** and **Crisis cell** as its only audience.
7. For the firm that reviews the hotels' access controls each quarter, she creates **Outside auditors** and turns on **AI disabled for this group** in its **AI access** card: the auditors read what is shared with them, and no model runs on their behalf.

When Paul leaves the night shift, Hélène removes him from **SOC**: XTM One first lists what the group's shares stop lending him, "Night shift triage" included.

When Sophie leaves Grand Meridian Hotels, Hélène opens her page and clicks **Disable**. Under **What happens**, **Disable Sophie Laurent?** counts the shared agents that move to the platform administrator. Hélène clicks **Disable account**, then finds "Night shift triage" and "Velvet Harbor watcher" in **Deactivation review**, marked **Moved**, and clicks **Mark as kept** on each: the SOC and the CTI team keep chatting with them.
:::

## What's next

- [Configure single sign-on](/xtm-one/administer/sso/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Share agents and resources](/xtm-one/build/sharing/)
- [Route requests to the right agent with intents](/xtm-one/administer/intents/)
