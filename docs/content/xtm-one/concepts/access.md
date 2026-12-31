---
title: How access works in XTM One
description: Administrators, users and the roles that decide what each person may create, how accounts are created and disabled, what groups do, who acts on CTEM, and how sharing decides who reaches what.
doc_type: explanation
products:
  - xtm-one
personas: [admin]
owner: docs-xtm-one
last_reviewed: 2026-12-14
migrated_from:
  - xtm-one:/administration/introduction/
---

Each XTM One account is an **Administrator** or a **User**, and the roles of a person's groups decide what they may create. What a person reaches is decided by who owns a resource and with whom it is shared, and, for the CTEM signals and cases, by the CTEM capabilities of those roles. As an administrator, you create the accounts, organize them in groups and choose the roles of each group. You also choose who follows a team's AI usage and who acts on exposures, and decide what the whole company may use. This page explains that model, the **Users and groups** screen of the **Administration** menu, and what to check after a change.

::diagram{id=xtm-one-administer-access}

## Administrators and users

Each XTM One account is a user or an administrator:

| Account | What it gives |
| --- | --- |
| **User** | Chats with the agents they may reach, builds their own agents, knowledge bases, prompts and tools, and shares them, within the capabilities of their groups' roles. Sees no administration menu. |
| **Administrator** | Everything a user does, with every capability whatever their groups, plus the **Administration** menu (**Observability**, with **Model usage**, **Outcomes**, **Traces** and **Sessions**, then **AI Adoption**, **Platform Health**, **Users and groups**, **Objects**, **Audit logs** and **Settings**) and, on a platform in its XTM One mode, **Filigran Experience** before **Settings** and **Intents** in the **Orchestration** menu. Only an administrator edits a company-managed resource. |

This switch alone opens the **Administration** menu. The roles of the groups decide what a user may create, never the menu: see [Choose what each person may create](#choose-what-each-person-may-create). **Promote** and **Demote**, on a user's page, change it, and every change is recorded in **Audit logs**.

Three ways make an account an administrator without an administrator choosing it:

- **The bootstrap account.** The account of `ADMIN_EMAIL` (`admin@filigran.io` when unset) is the platform's first account: XTM One creates it at its first start, before anyone can register or sign in. It is reset at every start: its password goes back to `ADMIN_PASSWORD`, its role to administrator, and the account is enabled again. It shows a **Platform Admin** badge, and nobody can demote, disable or delete it. Change its password in the deployment, never on the screen.
- **Single sign-on, when you ask for it.** With **Automatically admin users** on, everyone who signs in through that method becomes an administrator at each sign-in. See [Configure single sign-on](/xtm-one/administer/sso/).
- **The XTM Hub, when it decides.** With `XTM_HUB_ADMIN_GROUP` set, each OIDC sign-in takes its role from the XTM Hub, which demotes too, and **Audit logs** records each change. See [Let the XTM Hub decide](/xtm-one/administer/sso/#let-the-xtm-hub-decide).

:::warning[Keep an administrator who can always sign in]
The bootstrap account keeps working when the identity provider is down, as long as **Local Authentication** stays on. Store its password where your emergency procedures are.
:::

## Users

:menu[Administration > Users and groups] opens on the **Users** tab, a table of every account with its email, its role (**Admin** or **User**, and **Platform Admin** for the bootstrap account) and its creation date, then, on a wide screen, its **Status** (**Active** or **Disabled**) and **Sign-in method**. **Columns** brings in how many integrations, MCP servers, agents and knowledge bases the person owns, and the columns a narrow screen hides. Search by name or email, filter by **Role**, **Status**, **Created** (the last 24 hours, 7, 30 or 90 days) and **Groups**, and download the list with **Export CSV**. With a filter on, the total shows how many accounts match out of all of them. Clicking a row opens the person's page.

The screen lives at `/users-and-groups`, with the **Groups** tab at `/users-and-groups/groups`, the **Roles** tab at `/users-and-groups/roles`, and a person's page at `/users-and-groups/users/` followed by their id. A link saved under a former address, such as `/users` or `/groups`, opens **Page not found**: open the page again from the menu.

::screenshot{id=xtm-one-administer-users alt="The Users tab of Users and groups: the accounts in a table with their email, role and creation date, Hélène Marchetti with the admin shield and the Admin badge."}

### Create an account

Four ways bring a person in:

- **New User** creates the account now, from a form at `/users-and-groups/users/new`. Under **Account Type**, choose **Local Account** to set an email and a password yourself, or **SSO Pre-provision** to create it without a password: the person's first single sign-on links to it by email, with the role you set. **SSO Pre-provision** is offered once OpenID Connect or SAML is on, which requires the Enterprise Edition. Fill in **Email** and **Full Name**, and the **Password** of a local account. Turn on **Administrator** to create an administrator. **Create User** opens the new person's page. XTM One refuses an email another account already has, whatever its capitals.
- **Invite user** emails a single-use link bound to one address and one role. The invitee sets their own password, and you never see it. The link lasts 7 days by default (`INVITATION_EXPIRE_HOURS`, at most 30 days). An invitation works even while **Local Registration** is off or the email domain is not allowed. **Pending invitations**, in the same dialog, lists the links not used yet, and revokes one.
- **Single sign-on** :ee[] creates the account at the first sign-in, unless you turned on-the-fly creation off. It requires the Enterprise Edition: without it, people sign in with a password. See [Single sign-on without the Enterprise Edition](/xtm-one/administer/sso/#single-sign-on-without-the-enterprise-edition).
- **SCIM provisioning** :ee[] lets an identity provider such as Microsoft Entra create, update and deactivate accounts through System for Cross-domain Identity Management (SCIM), from a token you generate in :menu[Administration > Settings > Access and security > Provisioning]. It creates a **User** without a password, and links an account that already has the same email instead of creating a second one. It requires the Enterprise Edition: without it, the identity provider only reads, deactivates and deletes accounts, and no token can be generated. See [Provision accounts from Microsoft Entra](/xtm-one/administer/settings/#provision-accounts-from-microsoft-entra).

A local password has at least 8 characters by default (`MIN_PASSWORD_LENGTH`), with a letter and a digit. Invitations and password reset emails need an SMTP server: when it refuses the message, the dialog says so and the link stays pending. While **Local Authentication** is off, a deployment that sets `PASSWORD_RESET_REQUIRES_LOCAL_SIGN_IN` to `true` refuses **Email a reset link**, and the links already sent stop working: see [Keep local sign-in as a fallback](/xtm-one/administer/sso/#keep-local-sign-in-as-a-fallback).

::screenshot{id=xtm-one-administer-new-user alt="The New User form with Local Account selected, the email and full name of Lucie Fontaine filled in, the Password field and the Administrator switch off."}

### A user's page

| Tab | What it holds |
| --- | --- |
| **Profile** | Name, role, sign-in method, the **Email** card (see [Change the email of an account](#change-the-email-of-an-account)), the password (**Set a password directly** or **Email a reset link**) and **Two-factor authentication** |
| **Groups** | The groups the person belongs to: **Add to Group**, **Remove from group** |
| **Objects** | What the person owns: integrations, MCP servers, agents, knowledge bases, custom tools |
| **API Keys** | Their personal API keys, with **Revoke** |
| **Quotas** :ee[] | Their own agentic limit, which wins over their groups' and the platform default |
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
- **Delete** removes the account and everything it owns that is not company-managed, the items it shared with others included: agents, assignments, runs, conversations, integrations, knowledge bases, MCP servers, custom tools, API keys and audit entries. Its company-managed resources pass to you, the administrator who deletes it. It cannot be undone. Transfer what the team still needs first.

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

A group gathers people to share resources with them at once, to give them roles, to give them a quota, to let a manager follow their AI usage, or to switch AI off for them. The roles decide what the members may create and what they may do with CTEM. The **Groups** tab of :menu[Administration > Users and groups] lists the groups with their description, number of members and creation date, and their **Kind** on a wide screen. An **Auto join** badge marks a group single sign-on users join. Search by name or description, filter by **Kind** and **Members** (**Has members** or **Empty**), and download the list with **Export CSV**.

::screenshot{id=xtm-one-administer-groups alt="The Groups tab of Users and groups: the groups sorted by name with their member counts, All users and CTEM Viewers marked with the Auto join badge, and the New Group button above the table."}

**New Group** asks for a **Name** and an optional **Description**, then **Create Group** opens the new group's page. The name must be unique: XTM One refuses one another group already has. A new group starts empty, **Not classified** and with no role, with **AI disabled for this group** and **Single sign-on users join this group** off: change them on its **Overview**, and give it roles on its **Roles** tab.

A group's page has five tabs:

- **Overview**: its name, description and **Kind**, then the **AI access** card and the **Auto join** card. **Kind** gives no access: it labels the group in the **Kind** filter of the **Groups** tab, offers the **Org unit** groups as departments in Settings, and lets an agent with the platform insights tools split AI usage by kind. It is **Org unit**, **Access list**, **Distribution list** or **Not classified**.
- **Members**: a table of the members with their email, role, a **Manager** badge for the group's managers, and the date they were **Added**. Search it and filter it by **Role** and **Manager** (**Managers** or **Other members**); a row opens the person's page. **Add a member...**, above the table, picks a person who is not in the group yet. **Remove from group**, on a row, takes one out. Before you add or remove someone, XTM One lists what the group's shares lend them or take from them.
- **Managers**: the people who follow the group's AI usage.
- **Roles**: the roles the group carries, which give its members their capabilities, CTEM included. See [Give roles to a group](#give-roles-to-a-group).
- **Quotas**: an agentic limit for each member, which a member's own limit overrides. Requires the Enterprise Edition.

**Delete**, in the header of a group's page, removes the group after a confirmation. XTM One refuses it while a model provider keeps the group off with **Never use for people and groups**: take the group out of that provider's exclusions in :menu[Administration > Settings > AI and models > Models] first. It also refuses it while open decisions wait on the group, and says how many: name another recipient on each first. A script deletes it despite the open decisions with `DELETE /api/v1/groups/{group_id}?force=true`. Each waiting decision then goes to its other groups that still have an active member, else to the groups that decide on CTEM cases, the owner of its agent's fleet, the active person it belongs to, or the administrators, with a note naming the change. When a group loses its last active member, removed by hand, by SCIM or by the SAML group mapping, its waiting decisions move the same way. **Audit logs** records each move.

The groups XTM One creates itself show a **Built-in** badge instead of **Delete**: see [The built-in groups](#the-built-in-groups).

With SAML, groups can follow your directory: while **Automatic Groups Mapping** is on, the default, the groups of the assertion are synchronized at each sign-in, and created when missing unless you turned **Auto-create Groups** off. See [Configure single sign-on](/xtm-one/administer/sso/#map-saml-groups).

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

Continuous Threat Exposure Management (CTEM) signals and cases belong to the whole organization, not to one owner, so roles decide who reaches them. Three capabilities of a role give the members of its groups their CTEM access:

| Capability | What the members get |
| --- | --- |
| **View CTEM signals** | Every signal of the organization, read only. |
| **View CTEM cases** | Every case of the organization, read only: the lists, the case page and its history. |
| **Decide on CTEM cases** | Also triage signals, change cases (CTEM owner, due date, state, accepted risk) and answer the case decisions. Their agents get the same reach. |

On a platform in its XTM One mode, two built-in roles carry them: `CTEM Viewer`, with the two view capabilities, and `CTEM Operator`, which adds **Decide on CTEM cases**. The built-in groups `CTEM Viewers` and `CTEM Operators` carry them: see [The built-in groups](#the-built-in-groups). The `Default` role carries the two view capabilities too, never the decision.

- **Capabilities add up.** A person gets every CTEM capability of the roles of their groups. Either view capability opens both the signals and the cases, read only, and **Decide on CTEM cases** opens them too. Administrators keep full access whatever their groups.
- **Without a CTEM capability, no CTEM.** The **CTEM** menu is hidden, the home page is not the CTEM command center, and the API refuses the signals and cases: "You have no CTEM access: an administrator gives one of your groups a role with a CTEM capability." An agent acts with the capabilities of the person it works for, so it gets no CTEM tool or trigger either.
- **CTEM access does not follow the creation capabilities.** A role with no CTEM capability, such as one that narrows what its members create, changes nothing to their CTEM access. A person whose groups carry no role with a CTEM capability gets those of the roles of `All users`, else of the platform default role: `Default` in both cases at first, so everyone reads CTEM. See [Choose what each person may create](#choose-what-each-person-may-create).
- **To keep CTEM from a person**, take them out of `CTEM Viewers` and of every group whose role carries a CTEM capability. Then take the two view capabilities off the roles of `All users` and off the platform default role: the members of `CTEM Viewers` keep reading through its role.
- **Case decisions go to the case owner.** Every decision card of a case goes to its owner. A group that owns a case and carries **Decide on CTEM cases** sends the card to every member, and the first answer decides for all. An owner who cannot decide hands it to the members of the owning group who can, else to the **Decision fallback**, a person or a group set on the **Response** tab behind the **Configuration** button of :menu[CTEM > Cases], else to the groups whose role carries **Decide on CTEM cases** and that have an active member. The case then shows **Owner can't decide**. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).
- **A group can own cases.** The **CTEM owner** of an asset or of an asset group, in the inventory, is a person or a platform group. When a group is the CTEM owner of the largest share of the hosts a case affects, the case belongs to that team. A host the case names twice, such as `pms-paris-01` and `pms-paris-01.grand-meridian.example`, counts once. Its active managers and members then act for it, and the case's **Why this owner** names the team. A group with no active manager or member never owns a case. Owning a case grants no CTEM capability: the members still need one through a role.
- **Only the CTEM owner routes.** An asset also shows an **Asset owner**, who is accountable for it, and a **Device user**, the person an endpoint manager or an EDR, such as Intune or Defender, reports on the device. Both are information only: neither receives a case, a decision card or a ticket.

### Add single sign-on users to a group automatically

The **Auto join** card of a group's **Overview** has one switch, **Single sign-on users join this group**. While it is on, everyone who signs in through OpenID Connect or SAML joins the group at every sign-in: an account created at that sign-in, a pre-provisioned account and an existing one alike. A local, SCIM or API account joins the first time it signs in through single sign-on.

- Members added by hand, by SAML group mapping or by SCIM stay as they are, and the SAML group mapping never removes a member auto join added.
- You can remove such a member, but their next single sign-on adds them back while the switch is on.
- **Audit logs** records each membership auto join adds.
- `All users` and `CTEM Viewers` have the switch on, but serve it once, at the creation of the account, never at a sign-in.

See [Configure single sign-on](/xtm-one/administer/sso/).

### The built-in groups

XTM One creates these groups itself, each with a built-in role:

| Group | Role | Members |
| --- | --- | --- |
| `All users` | `Default` | Every account. Its role counts only for a person no other group gives a role of that kind. |
| `CTEM Viewers` | `CTEM Viewer` | Every account. On a platform in its XTM One mode. |
| `CTEM Operators` | `CTEM Operator` | Nobody at first: add the people who answer for exposures. On a platform in its XTM One mode. |

- **Every account joins `All users` and `CTEM Viewers` once.** When a group first appears, every active account joins it. Each account created afterwards joins both at its creation, whatever the way: a form, an invitation, SCIM or single sign-on. Remove someone and they stay out: nothing adds them back at their next sign-in.
- **You manage them as any group.** Rename them, and change their members, managers, roles and switches. XTM One gives each its role once, when it creates the group, and never puts back a role you take off.
- **They cannot be deleted.** Their page shows a **Built-in** badge instead of **Delete**, and the API refuses with "A built-in group cannot be deleted. Rename it, change its members and managers, or take its roles off instead."

On a platform upgraded from a version where each group held its own CTEM right, each group carries the built-in CTEM role that matches its former right, and `Default` gets the two view capabilities.

## Choose what each person may create

An XTM One role lists the capabilities its groups' members get, each opening one kind of creation:

| Capability | What the members may do |
| --- | --- |
| **Create agents** | Create an agent from scratch, a template, an import or a copy. |
| **Create fleets** | Create a fleet and add members to it. |
| **Create automations** | Create assignments, flows, triggers and webhooks. |
| **Create integrations and tools** | Create integrations, MCP servers and custom tools. |
| **Create knowledge bases** | Create knowledge bases. |
| **Share with groups and people** | Share an object with a group or with people. |
| **Chat with agents** | Chat with the agents shared with them. |
| **Create API keys** | Create personal API keys. |

Three more capabilities, **View CTEM signals**, **View CTEM cases** and **Decide on CTEM cases**, decide what the members do with CTEM: see [Choose who reads and acts on CTEM](#choose-who-reads-and-acts-on-ctem).

The **Roles** tab of :menu[Administration > Users and groups] lists the roles with their **Capabilities** and the **Groups** that carry them. Search it, filter it by **Kind** (**Built-in** or **Custom**), and download it with **Export CSV**.

::screenshot{id=xtm-one-administer-roles alt="The Roles tab of Users and groups: the built-in Administrator role with every capability, the built-in CTEM Operator, CTEM Viewer and Default roles with their capabilities, Default marked Platform default, and the Auditor role with no capability, carried by Outside auditors."}

- **The roles of a person's groups add up.** A person gets every capability of the roles of their groups.
- **Creation and CTEM count apart.** For the creation capabilities, XTM One reads the roles of the person's groups that carry one of them, or no capability at all. For the CTEM capabilities, it reads those that carry a CTEM one. When none of their groups carries such a role, the person gets the capabilities of that kind of the roles of `All users`, else of the platform default role, marked **Platform default**. A role with CTEM capabilities alone narrows no creation, and a role that narrows creation keeps the person's CTEM access.
- **Four roles come built in.** `Administrator` always carries every capability: nobody changes its capabilities. `Default`, the role of `All users` and the platform default role at first, carries every creation capability and the two CTEM view capabilities, never **Decide on CTEM cases**: everyone creates and reads CTEM until you narrow a role. On a platform in its XTM One mode, `CTEM Viewer` carries the two view capabilities, and `CTEM Operator` adds **Decide on CTEM cases**. You may change the capabilities of every built-in role but `Administrator`, and delete none.
- **Administrators hold every capability**, whatever their groups. Giving the `Administrator` role to a group gives its members every capability, not the **Administration** menu.
- **The server checks each creation.** Without the capability, XTM One refuses the request and names the capability: "Your roles do not include it: ask an administrator to grant it to one of your groups." The check covers what an agent creates for the person too, in chat, through MCP or A2A. **Audit logs** records each refused creation.
- **The screens hide only two kinds of button.** Without **Create agents**, the buttons that create an agent are hidden, and without **Create fleets**, those that create a fleet. The other actions stay on screen, and XTM One refuses them.
- **Sharing keeps the grants already made.** **Share with groups and people** is needed to add a person or a group to a resource. The people and groups already on its list keep their access, and can still be changed or removed.
- **Chatting needs a capability too.** Without **Chat with agents**, XTM One refuses each message, from any chat.

**New role** opens a dialog: type a **Name**, unique, and a **Description (optional)** saying who the role is for. Under **Capabilities**, check what the members may do: a new role starts with **Chat with agents** alone. Under **Groups**, pick the groups whose members get the role, then click **Create role**. A click on a row opens **Edit role**, where you change the same fields and click **Save**. A change applies within about 5 seconds.

**Make default**, the star on a row, makes the role the platform default role. **Delete**, the trash icon, removes a role after a confirmation: the members of its groups lose its capabilities. The built-in roles and the platform default role cannot be deleted: make another role the default first. **Audit logs** records each creation, change, new default, change of groups and deletion of a role.

### Give roles to a group

The **Roles** tab of a group's page lists the roles the group carries, each with its capabilities, and a **Built-in** badge for a built-in role. Its members get the capabilities of every role it carries.

::screenshot{id=xtm-one-administer-group-roles alt="The Roles tab of the CTEM Operators group: the Built-in badge in the header, and the built-in CTEM Operator role with View CTEM signals, View CTEM cases and Decide on CTEM cases."}

- **Add a role...** picks a role the group does not carry yet.
- **Remove role**, on a row, takes a role off after a confirmation: the members lose its capabilities unless another of their groups carries it.
- A group with no role reads "No role yet. Its members get the platform default role unless another of their groups carries one."

A change applies within about 5 seconds, and **Audit logs** records how many roles each change added and removed. The dialog of a role does the same from the role's side, under **Groups**.

## Sharing decides what a user reaches

Every agent, knowledge base, prompt, skill, integration, MCP server, custom tool and variable has an owner, and is private to them until it is shared. Each list of the platform shows three tiers, administrators included: your own items, the items shared with you, and the items the company publishes.

- **Shared with people and groups**: the owner picks each person or group and their access, **Read only** (view and use), **Can configure** (also edit the configuration) or **Full access (incl. chats)** (also the other users' chat history and the agent's traces). A person reached both directly and through a group gets the stronger access. On an agent, only the owner or an administrator changes who it is shared with and their access: a person with **Can configure** edits the agent, never its sharing. On every other resource, whoever can configure it shares it at their own level or below, and its owner and the administrators give any level: see [Share agents and resources](/xtm-one/build/sharing/).
- **Company-managed**: visible to every user, and edited by administrators only. **Restrict access** keeps a company-managed resource to the people and groups you list.
- **Built-in**: the agents XTM One ships are company-managed. Their persona, handovers, gates and assignments are locked by the product; an administrator changes only their integrations, MCP servers, knowledge bases, skills, custom tools, organization notes, model and tool approvals, and turns them off or on. The agents of Platform Health are read-only for everyone. See [The agent's page](/xtm-one/build/agents/#the-agent-s-page).

An owner changes with **Transfer ownership**, in the page menu of an agent or a fleet. The owner of a personal one gives it to another active account, and an administrator transfers any one but the built-in agents and fleets and those of Platform Health. People with **Can configure** access manage an agent or a fleet without owning it, so they cannot transfer it. With **Keep edit access**, the former owner keeps editing it, without its chats. On every other resource, only an administrator changes the owner. See [Give it to another person](/xtm-one/build/agents/#give-it-to-another-person) and [Give a fleet to another person](/xtm-one/build/fleets/#give-a-fleet-to-another-person).

Sharing a resource can lend what it carries, such as an integration's credential. XTM One says so before the change: see [Share agents and resources](/xtm-one/build/sharing/).

Administrators find any item, whoever owns it, fleets included, in :menu[Administration > Objects]. Search its table and filter it by **Type**, **Owner**, **Status** and **Scope** (**Company-managed** or **Personal**). A click on a row opens the item; Ctrl+click (Cmd+click on macOS), Shift+click or a middle click opens it in a new tab and keeps the list. Opening another person's agent shows it whole, with what it is bound to. Reading the delegations of another user's agent, or the command history of another person's machine, is recorded in **Audit logs** as a `break_glass` entry.

## Check after a change

- **Audit logs** records every promotion and demotion, email change, account toggle, impersonation, group change, the AI access and the roles of a group included, role change and sharing change, with who did it.
- **Audit logs** also records each creation a missing capability refused, as a `capability_refused` entry naming the capability: it shows who needs a role you have not given them.
- A user's **Objects** tab shows what they own before you disable or delete them, and **Disable {name}?** counts what disabling will stop and move.
- The **Deactivation review** card of :menu[Administration > Settings > Access and security > Provisioning] lists what each deactivation moved, paused, disconnected or kept, until you mark it.
- The **Security audit** of Settings lists the active accounts nobody signed in to for 30 days that still own an automation. See [Set up the platform in Settings](/xtm-one/administer/settings/#access-and-security).

:::example[Organize the security teams of Grand Meridian Hotels]
Hélène Marchetti, the CISO, administers XTM One at `https://xtm-one.grand-meridian.example`, which signs people in through Microsoft Entra ID.

1. On the **Groups** tab of :menu[Administration > Users and groups], she creates **CTI team**, **SOC** and **Crisis cell**, and sets the **Kind** of each to **Org unit**.
2. On the **Users** tab, she adds Camille Roux to **CTI team**, Paul Garnier to **SOC**, and Julien Bernard to **SOC** and **Crisis cell**. Sophie Laurent, the AI engineer, gets no group: she builds the agents.
3. On the **Managers** tab of **SOC**, she adds Julien Bernard, the SOC manager: he follows the night shift's AI costs in **Model usage**, and nothing more.
4. On the **Members** tab of `CTEM Operators`, she adds Julien Bernard too. The group's **Roles** tab shows its `CTEM Operator` role: Julien triages the signals, changes the cases and answers the case decisions their owners cannot take. Camille and Paul stay in `CTEM Viewers` and read the cases without changing them.
5. Sophie shares her agent "Night shift triage" with **SOC**, **Read only**, and "Velvet Harbor watcher" with **CTI team**, **Read only**. Paul and Camille chat with them; neither can change their instructions.
6. Hélène makes "Crisis briefer" company-managed, with **Restrict access** and **Crisis cell** as its only audience.
7. For the firm that reviews the hotels' access controls each quarter, she creates **Outside auditors** and turns on **AI disabled for this group** in its **AI access** card: the auditors read what is shared with them, and no model runs on their behalf.
8. On the **Roles** tab, she clicks **New role**, names it `Auditor`, unchecks **Chat with agents**, picks **Outside auditors** under **Groups**, and clicks **Create role**. The auditors create nothing, not even an API key, and still read CTEM through `CTEM Viewers`: `Auditor` carries no CTEM capability. Everyone else keeps the `Default` role of `All users` and creates as before.

When Paul leaves the night shift, Hélène removes him from **SOC**: XTM One first lists what the group's shares stop lending him, "Night shift triage" included.

When Sophie leaves Grand Meridian Hotels, Hélène opens her page and clicks **Disable**. Under **What happens**, **Disable Sophie Laurent?** counts the shared agents that move to the platform administrator. Hélène clicks **Disable account**, then finds "Night shift triage" and "Velvet Harbor watcher" in **Deactivation review**, marked **Moved**, and clicks **Mark as kept** on each: the SOC and the CTI team keep chatting with them.
:::

## What's next

- [Configure single sign-on](/xtm-one/administer/sso/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Share agents and resources](/xtm-one/build/sharing/)
- [Route requests to the right agent with intents](/xtm-one/administer/intents/)
