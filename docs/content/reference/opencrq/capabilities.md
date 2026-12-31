---
title: OpenCRQ capabilities
description: The capabilities a role grants in this version of OpenCRQ, in a tenant and on the platform,
  generated from the source code.
sidebar_label: Capabilities
doc_type: reference
products:
  - opencrq
personas: [admin]
generated: true
generator: reference:opencrq:capabilities
---

::diagram{id=reference-opencrq-capabilities}

Every member of a tenant works on its data: risk scopes, scenarios, assets, suppliers, plans. A capability adds what only some should do: manage who belongs to the tenant and what they may do (**Manage Security**, which also opens **Integrations**, :menu[Settings > Engine] and :menu[Settings > Jobs]), or administer the platform itself. The API refuses the three tabs of :menu[Settings > Engine] to a member without **Manage Security**: **Threat Relevance**, **CRQ Indicators** and **Dependency Rules**. It also keeps to **Manage Security** the procedure that merges the tenant's duplicate assets, `supportingAssets.dedupeAssets`, which no screen calls. **Platform Administration Access** also opens :menu[Settings > Security] and :menu[Settings > Jobs] in the tenants you open.
