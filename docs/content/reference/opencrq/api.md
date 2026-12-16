---
title: OpenCRQ API
description: Every procedure of the OpenCRQ API in this version, its kind and its input, generated
  from the source code.
sidebar_label: API
doc_type: reference
products:
  - opencrq
personas: [developer]
generated: true
generator: reference:opencrq:api
---

::diagram{id=reference-opencrq-api}

The interface of OpenCRQ and the agents of XTM One call the same procedures. A script authenticates as a service account, created by an administrator in its tenant, with the token it gets: it then acts in that tenant with the rights of the account's groups. `health`, `isLoggedIn` and `authStatus` answer without authentication.

Some procedures act for a signed-in person and refuse a token, whatever the account's groups:

- `getMe`, `signOut`, and those of `edition`, `xtmOne`, `events`, `usageTelemetry`, `members` and `platformMembers`.
- In `tenants`: the procedures of the tenant's members (`getTenantUsers`, `listTenantUsers`, `getTenantUserNamesByIds`, `getTenantUserProfile`, `updateTenantUserProfile` and `removeTenantUser`), the creation, renaming and deletion of tenants (`createTenantsTransaction`, `renameTenant` and `deleteTenantsTransaction`), and `setTenantDefaultLocale`.
- In `users`, a person's own preferences: `getUserTheme`, `getUserLocale`, `getUserHomeDashboard` and `updateUser`.
- The writes of `cwe` and `controlCapabilities`, and the evidence writes of `supportingAssets`: `createAssetEvidence`, `deleteAssetEvidence`, `updateEvidenceState` and `resetEvidenceState`.
- `dashboard.setTenantHomeDashboard`, `organizations.setOrganizationPinned` and `opencti.setThreatVisibility`.

Platform administration needs a platform capability, which a service account never holds: `platformGroups`, `platformRoles`, `platformCapabilities.getUserPlatformEffectivePermissions`, and the platform users of `users` (`listPlatformUsers`, `getPlatformUsers` and `getPlatformUser`).

When the deployment gives OpenCRQ a certificate (`HTTP_SERVER__HTTPS_CERT__KEY` and `HTTP_SERVER__HTTPS_CERT__CRT`, in the [configuration](/reference/opencrq/configuration/#http-server)), the API answers over `https://` on the same port. A plain `http://` call to that port gets a `308` redirect to the same path over `https://`, or a `400` "This address requires HTTPS." without a usable `Host` header: call `https://` directly.

A few HTTP routes live outside `/trpc` and are not listed here: the STIX bundle upload (`/api/threats/upload`), file downloads, the sign-in through XTM One, the chat with its agents (`/api/xtm-one/chat/...`) and the peer token provisioning (`/api/xtm/peer-tokens`, see `APP__ADMIN__TOKEN` in the [configuration](/reference/opencrq/configuration/)). Their responses carry `Cache-Control: no-store` too, unless the route sets its own. The STIX bundle upload takes a file whose name ends in `.json`, in any case, and answers any other with a `400` whose `reason` is `UNSUPPORTED_FILE_TYPE`. A file download (`/api/file-storage/<id>/download`) comes as `application/octet-stream`, with its stored name in the `Content-Disposition` header, whatever characters it holds.
