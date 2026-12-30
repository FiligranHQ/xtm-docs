---
title: How access works in OpenAEV
description: How OpenAEV decides who can do what, through tenants, users, groups, roles, capabilities and grants, and where an administrator sets each of them.
doc_type: explanation
products:
  - openaev
personas: [admin, platform-engineer]
owner: docs-openaev
last_reviewed: 2026-11-26
migrated_from:
  - openaev:/administration/introduction/
  - openaev:/administration/users-and-rbac/
---

OpenAEV decides, for every user, which tenants they can open and what they can do in each of them. It uses role-based access control (RBAC): a user belongs to groups, each group holds roles, and each role is a list of capabilities. Grants then open a single scenario or simulation to a group. You set all of it under :menu[Settings > Security], and the rest of the platform under :menu[Settings]. This page explains the model, the roles a new tenant starts with, and the choices that keep the platform safe. The pages of the Administer tab then cover each task.

## What administration covers

| Menu | What you set there | Who sees it |
| --- | --- | --- |
| :menu[Settings > Parameters] | The name, theme, language and default dashboards of the tenant, and the version, services, execution and agent settings of the platform | **Access tenant settings** |
| :menu[Settings > Security] | Users, groups, roles, organizations, sessions and the login messages of the tenant; with the **Platform** scope, the users, groups and roles of the whole platform and its tenants | **Access tenant settings**, **Access tenant users, groups and roles**, **Access platform users, groups and roles**, **Access tenants**, **Manage tenant sessions** or **Manage platform sessions**, or **Access marking definition** when markings are turned on |
| :menu[Settings > Customization] | Default asset rules, custom domains, notifiers, lessons learned templates and, once XTM One is connected, autonomous attack | **Access tenant settings**, or **Access lessons learned** for the templates |
| :menu[Settings > Taxonomies] | Tags, attack patterns, kill chain phases and vulnerabilities | **Access tenant settings**, or **Access tags** for the tags |
| :menu[Settings > Data ingestion] | The XLS mappers that import injects into scenarios | **Access tenant settings** |
| :menu[Settings > Filigran Experience] | The Enterprise Edition license and the connection to XTM Hub | **Access platform settings** for the license, **Access tenant settings** for XTM Hub |

Deploying the platform, its configuration file and its shared services are in [Deploy & operate](/deploy/).

## How it works

::diagram{id=openaev-administer-access-model}

| Element | What it is | Where you set it |
| --- | --- | --- |
| Tenant | An isolated workspace: its own scenarios, simulations, assets, teams, findings, integrations and settings. A platform without the Enterprise Edition has one, the default tenant | :menu[Settings > Security > Tenants], with the **Platform** scope. See [Give each organization its own tenant](/openaev/administer/multi-tenancy/) |
| User | A person, a **Standard user**, or the account of an integration, a **Service account**. One account can belong to several tenants | :menu[Settings > Security > Users] |
| Group | A set of users that receives roles and grants. A tenant group counts in its tenant only; a platform group counts in every tenant its members belong to | :menu[Settings > Security > Groups] |
| Role | A named set of capabilities. A tenant role holds tenant capabilities, a platform role holds platform capabilities | :menu[Settings > Security > Roles] |
| Capability | The right to do one kind of action, such as **Launch assessment** or **Manage tenants** | On the **Capabilities** tab of a role. The [capabilities reference](/reference/openaev/capabilities/) lists them all |
| Grant | The right of a group on one scenario, simulation, atomic testing or threat arsenal action | **Manage grants** on a group |

Six rules explain most of what you will see:

1. **Membership comes first.** A user opens a tenant only when they are a member of it, whatever their roles, administrators included. Without it, OpenAEV shows **Tenant access denied**.
2. **Capabilities add up, and include the level below.** A user gets every capability of every role of the groups that count in the tenant they work in: the groups of that tenant and their platform groups. **Delete assessment** includes **Manage assessment**, which includes **Access assessment**. No capability removes another.
3. **The scope decides where a capability works.** A tenant role grants rights on the content of its tenant: scenarios, assets, the tenant's settings, its users and groups. A platform role grants the platform rights: **Manage tenants**, **Manage platform settings**, and the users, groups and roles of the platform. **Bypass (user has all rights)** in a tenant role gives every tenant right in that tenant only. In a platform role, it gives every platform right: tenants, platform settings, and the platform's users, groups, roles and sessions. It is not meant for the content of a tenant: to work there, give a tenant role, such as **Admin**. Keep it to people you would trust with the content of every tenant they are a member of.
4. **A grant opens one object, a capability opens them all.** A group with **Access assessment** sees every scenario, simulation and atomic testing of the tenant, and a group with **Access threat arsenal** every threat arsenal action. A group without them sees only the objects it has a grant on. A grant on a single scenario, simulation or atomic testing is enough to show the **Scenarios**, **Simulations** and **Atomic testings** menus to the group's members. Without **Access assessment** and without such a grant, the three menus are hidden, and their pages answer **You dont have the right access. Please contact your administrator.** A grant on a single threat arsenal action is enough to show the **Threat Arsenal** menu.
5. **You give or take away only what you hold.** In a role, a capability you do not hold shows with a padlock: you can neither add it nor remove it, and the role keeps it when you save your other changes. In the role picker of a group, a role that holds such a capability is locked the same way. You cannot delete a role that holds a capability you lack, nor a group whose roles hold one, and the members of a group whose roles you do not fully hold cannot be changed. These rules are the same in **This tenant** and with the **Platform** scope, and the API enforces them. A user with **Bypass (user has all rights)** in that scope holds everything, so nothing is locked for them.
6. **The administrator flag bypasses every check.** Only the bootstrap admin, set by `OPENAEV_ADMIN_EMAIL`, carries it. It cannot be set in the interface nor through the API, and single sign-on does not set it: it puts the administrators of your identity provider in the **Admin** group of their tenant. A platform role with **Bypass (user has all rights)** gives someone every platform right; to also work in the content of a tenant, add them to that tenant's **Admin** group. An account that held the flag from an earlier release loses it at the upgrade to 3.261201.0: it joins the platform **Administrators** group and, in each of its tenants, the **Admin** group when that group still grants **Bypass (user has all rights)**. Its sessions end, so it logs in again once. See [Breaking changes](/deploy/upgrade/breaking-changes/).

Some reference data is readable by every member of a tenant, whatever their roles: teams and persons, organizations, tags, attack patterns, kill chain phases, vulnerabilities, security domains, injectors, XLS mappers and notifiers. The forms of a scenario need them, to pick a team or a tag. Creating, changing or deleting them still needs the capability, such as **Manage teams & persons** or **Manage tags**. Do not count on roles to keep the names, email addresses or phone numbers of the persons of a tenant from its other members.

:menu[Home] checks a capability too, the one of the dashboard it opens. The user's own **Home dashboard**, or else the tenant's, needs **Access tenant settings**. The **Platform default** dashboard, shown when neither is set, needs **Access dashboards**. A user without it reads the same message as above. **Manager** and **Observer** hold **Access dashboards** but not **Access tenant settings**: once you choose a **Home dashboard** for the tenant, their members no longer see a dashboard on :menu[Home]. See [Set the name, look and home page of a tenant](/openaev/administer/parameters/).

## What a new tenant starts with

Each tenant you create gets three roles, each with a group of the same name. You, its creator, become a member of the tenant and of its **Admin** group.

| Group and role | Capabilities | For |
| --- | --- | --- |
| **Admin** | **Bypass (user has all rights)**, in this tenant | The administrators of the tenant |
| **Manager** | Access, manage and delete scenarios, simulations, atomic testings, teams and persons, assets, threat arsenal, findings, dashboards, reportings, documents, channels, phishing, challenges, lessons learned, security platforms, tags and credentials; **Launch assessment**, **Revoke threat arsenal** and **Approve content** | The people who build and run simulations |
| **Observer** | Access only, to the same content except teams, persons and tags | The people who read the results |

Neither **Manager** nor **Observer** holds the tenant settings or the tenant's users, groups and roles: only **Admin** manages the tenant itself. The default tenant has the same three groups, one of each: the bootstrap admin is a member of its **Admin** group, with the **Admin** role. A platform **Administrators** group, with a platform **Admin** role, holds the bootstrap admin too. An upgrade renames and deletes no group: a platform installed with an earlier release keeps the **Administrators** group of its default tenant, beside **Admin**, and the bootstrap admin stays in it.

**Revoke threat arsenal**, which **Manager** holds, lets a user revoke a version of a payload, so that it no longer runs in the tenant, and lift that revocation. See [Build the actions of your threat arsenal](/openaev/use/threat-arsenal/).

## Users, groups and roles in a tenant

The Security menu opens on **This tenant**. With the Enterprise Edition and **Access platform users, groups and roles** or **Manage platform sessions**, a switch at its top moves to **Platform**, where the same **Users**, **Groups** and **Roles** entries list the platform's own. A user who holds only platform capabilities lands on **Platform** directly.

- **Users.** **Create** asks for an **Email address**, the only required field, and optionally a **Firstname**, a **Lastname**, the **Organization**, **Tags**, phone numbers and **PGP public key** used by email injects. **Phone number (mobile)** and **Phone number (landline)** each start with a **Dial code**, picked from a list you search by country name or code. The number itself takes digits. The form starts on **Standard user**; the account type is described in [Tell people from service accounts](#tell-people-from-service-accounts). A new address gets an account, and OpenAEV emails a reset code so the person chooses a password. The bootstrap admin and the users with **Bypass (user has all rights)** in a platform role are platform administrators. An address that already has an account is attached to the tenant and keeps its password. Only a platform administrator can attach an account that is not yet a member of the tenant, or the account of a platform administrator; anyone else reads "This account can only be added to this tenant or changed by a platform administrator." The same rule holds when you create a person in :menu[Persons], and a scenario or simulation you import leaves such an account out of its teams. **Delete**, in **This tenant**, only detaches the user from the tenant and removes them from its groups; the account stays. It needs every capability of the roles of the user's groups in the tenant, as rule 5 of [How it works](#how-it-works) says for the members of a group; **Bypass (user has all rights)**, in the tenant or in a platform role, lifts this limit. A user who leaves a tenant, by **Delete** or through the **Tenants** field, also leaves its teams and the players of its scenarios and simulations. Only a platform administrator can change a platform administrator with **Update** or remove them with **Delete**, in either scope. In **Platform**, **Delete** removes the account and ends its sessions, and the **Tenants** field of a user sets the tenants it belongs to. The bootstrap admin cannot be deleted: OpenAEV answers "The root user cannot be deleted".
- **Groups.** A group has a name, a description and **Auto assign**: on, every user who joins the tenant joins the group, including a user single sign-on attaches to the tenant of their identity provider. A tenant that a group mapping of single sign-on attaches the user to adds them to no auto assign group, even when it is the tenant of their identity provider. Its menu holds **Manage users**, **Manage roles** and **Manage grants**.
- **Grants.** **Manage grants** opens a tab per kind of object: **Scenarios**, **Simulations**, **Atomic testings** and **Threat Arsenal**. Check **Access** to read the object, **Manage+Delete** to change and delete it, and **Launch** to run it. Each level includes the one before it; threat arsenal actions have no **Launch**. To add or remove a grant, you must yourself hold a grant on that object at least as high as that grant, whatever your capabilities. The same holds for every grant of a tenant group when you rename it, turn its **Auto assign** on, add members to it or delete it: a group mapping of single sign-on finds a group by its name, so a new name hands its grants to new people. **Bypass (user has all rights)** lifts this limit, whether it comes from a role of the tenant's groups or of your platform groups.
- **Roles.** A role has an **Overview** tab, its name and description, and a **Capabilities** tab, a tree where checking a capability checks the ones it includes.
- **Organizations.** The organizations of the tenant, such as a member company or a department, that users and teams belong to. They need **Access tenant settings**.
- **Sessions.** The open sessions, grouped by user, with their **Last activity** and when they were **Created**. **Kill session** signs one session out; **Kill all sessions**, shown for a user with several, signs that user out everywhere. It needs **Manage tenant sessions**, or **Manage platform sessions** with the **Platform** scope.

Some actions need two capabilities. To write a media pressure article in a scenario, a user needs **Manage assessment** and **Access channels**; without the second, the form says which capability is missing.

Some actions on teams and tests also check your right on the scenario or simulation they touch, the right a capability or a grant gives:

| Action | Right needed |
| --- | --- |
| Create a team linked to a scenario or a simulation | The right to change each of them: **Manage assessment**, or **Manage+Delete** in **Manage grants** |
| Delete a team created inside a scenario or a simulation | The right to change each scenario and simulation it belongs to |
| Export a scenario | The right to read it |
| Read the result of an inject test | The right to read the scenario or simulation of the inject |

The players of a team, and the players you enable in a team of a simulation, are members of the tenant: OpenAEV ignores the other accounts you name. A scheduled report emails only the recipients who are still members of its tenant.

Three capabilities serve integrations and OpenAEV agents rather than people. **Resolve inject secret** lets an integration read the secret of a credential its inject uses. **Resolve inject document** lets an OpenAEV agent or an integration download a document of its inject: an attached document, the payload's file or a document argument. Both work only while the inject runs, and only with the authorization code the inject came with. `SYNC_CATALOG`, which has no label in the role editor, lets a collector post the releases of Filigran's catalog to the tenant. OpenAEV gives **Resolve inject document** to the **Service integration** role of the OpenAEV agents and to the **Catalog connectors** role of the integrations deployed from the catalog, which also holds **Resolve inject secret** and `SYNC_CATALOG`.

:::example[Work out what Grand Meridian's people can do]
Example CERT runs one OpenAEV instance for its member hotel chains, with a tenant for each. In the **Grand Meridian Hotels** tenant:

- Hélène Marchetti, the CISO, is in **Observer**. She reads the results of every simulation, but cannot change or launch anything.
- The security engineer of Grand Meridian is in **Manager**. He builds the scenario that replays Velvet Harbor against the front-desk workstations, launches it and reads its expectations.
- A front-desk supervisor of the Paris hotel must run one simulation on the night shift without seeing the others. He joins a new group, **Paris night shift**, with no role. In **Manage grants**, **Simulations**, the group gets **Launch** on the simulation of the fake booking request for the European Hospitality Summit 2026. He sees that simulation, and nothing else.
- Example CERT's own analysts belong to the **Example CERT** tenant only. They see nothing of Grand Meridian until an administrator attaches them to that tenant and puts them in one of its groups.
:::

## Tell people from service accounts

Every OpenAEV account has a type, chosen once, when it is created. A **Standard user** is a person. A **Service account** is the account of an integration, a script or another module of the XTM platform: it calls the API, and nobody signs in with it using a password.

- **Choose the type when you create the account.** The **Create** form of :menu[Settings > Security > Users] starts on **Standard user**, in **This tenant** and with the **Platform** scope. Click **Service account** at its top: the form then hides the **Organization**, the phone numbers and the **PGP public key**, and empties what you typed in them.
- **A service account has no password.** OpenAEV emails it no reset code at creation, and sends it nothing when a password reset is asked for its address. A password never signs it in. Through the API, creating a service account with a password is refused: "A service account cannot have a password".
- **The type never changes.** In **Update**, the type is shown but cannot be changed. To give an integration the account a person used, create a service account and move the groups to it.
- **The lists tell them apart.** The users list shows a service account with its own icon, and its tooltip names the type. The page of a user shows its **Account type**; the page of a service account leaves out **Organization**, **Phone number** and **Administrator**.
- **OpenAEV's own accounts are service accounts.** OpenAEV creates as service accounts the accounts it provisions itself: those of the OpenAEV agents (group **Service integration**), of the integrations deployed from the catalog (**Catalog connectors**), of the OpenCTI connectors (**STIX bundle processors**) and of the other modules of the XTM platform that read OpenAEV (**XTM peers**). The upgrade to 3.261230.0 turns the existing ones into service accounts, found by their email address. Every other account keeps the **Standard user** type.

::screenshot{id=openaev-access-service-account alt="The page of the Meridian SOAR user, whose Information section shows Account type Service account, its email address, first name and last name, with no organization, phone number or administrator field."}

:::example[Give Grand Meridian's SOAR its own account]
Grand Meridian's SOC opens a ticket in its SOAR for each detection a simulation misses, and the SOAR reads the results from OpenAEV. In the **Grand Meridian Hotels** tenant, the administrator opens :menu[Settings > Security > Users] and clicks **Create**:

- **Service account**, at the top of the form.
- **Email address**: `soar@grand-meridian.example`.
- **Firstname**: `Meridian`; **Lastname**: `SOAR`.

Then, in :menu[Settings > Security > Groups], **Manage users** on **Observer** adds `Meridian SOAR`: the account reads every result of the tenant and changes nothing. OpenAEV sends no email to `soar@grand-meridian.example`, and nobody can sign in as `Meridian SOAR` with a password.
:::

## Secure choices first

| Choice | Why |
| --- | --- |
| Keep **Bypass (user has all rights)** to the **Admin** groups, and the platform one to a few named people | In a platform role it gives every platform right: tenants, platform settings, and the platform's users, groups and roles |
| Keep the bootstrap admin for emergencies | Its password comes from `OPENAEV_ADMIN_PASSWORD` and is applied at every start. See [Sign in the first time and keep an emergency account](/deploy/configure/first-access/) |
| Turn **Auto assign** on only for a group with a narrow role, such as **Observer** | Every user who joins the tenant gets it, including each user single sign-on brings into the tenant of their identity provider |
| Prefer grants to a broad capability for occasional users | A grant opens one simulation; **Launch assessment** opens them all |
| Map groups from your identity provider | Group memberships then follow the directory at each login. See [Configure single sign-on](/openaev/administer/sso/) |
| Give integrations their own account, a **Service account** | Its token then carries the rights of its own groups, not those of a person, and nobody signs in with it using a password. See [Tell people from service accounts](#tell-people-from-service-accounts) and [Run an integration without XTM Composer](/deploy/integrations/manual/) |

## The administration tasks

| To | Read |
| --- | --- |
| Separate the organizations you serve | [Give each organization its own tenant](/openaev/administer/multi-tenancy/) |
| Log users in with your identity provider | [Configure single sign-on](/openaev/administer/sso/) |
| Show a message and ask for consent on the login page | [Set the login message and the consent box](/openaev/administer/policies/) |
| Name and brand a tenant, choose its dashboards | [Set the name, look and home page of a tenant](/openaev/administer/parameters/) |
| Keep tags, attack patterns and vulnerabilities in order | [Manage the tags, attack patterns and vulnerabilities](/openaev/administer/taxonomies/) |
| Deploy content from XTM Hub | [Connect a tenant to XTM Hub](/openaev/administer/xtm-hub/) |
| Protect the links sent to players | [Protect the links in player emails](/openaev/administer/url-access-token/) |
| Start the platform without background work | [Start the platform in safe mode](/openaev/administer/run-modes/) |
| Record who logged in and who changed what | [Keep an audit log of who changed what](/openaev/administer/audit-log/) |
| Find what slows the platform down | [Turn on the debug mode to find slow requests](/openaev/administer/debug-mode/) |
| See what is sent to Filigran | [Check or stop the usage telemetry sent to Filigran](/openaev/administer/telemetry/) |
| Fix a problem | [Troubleshoot OpenAEV](/openaev/administer/troubleshoot/) |

## What's next

- [Give each organization its own tenant](/openaev/administer/multi-tenancy/), to set up the tenants first.
- [Configure single sign-on](/openaev/administer/sso/), so that accounts and groups follow your directory.
- The [capabilities reference](/reference/openaev/capabilities/), every capability a role can grant, by scope.
