---
title: OpenCRQ connectors
description: The connectors of this version of OpenCRQ, what each brings, how and when it reads, the
  settings it reads and what a tenant needs before it runs, generated from the source code.
sidebar_label: Connectors
doc_type: reference
products:
  - opencrq
personas: [admin, platform-engineer]
generated: true
generator: reference:opencrq:connectors
---

::diagram{id=reference-opencrq-connectors}

A connector brings one kind of fact into a tenant: threats from OpenCTI, test results from OpenAEV with the assets it tests and their vulnerabilities, assets and vulnerabilities from Microsoft Defender, CVE details from public sources, compliance evidence from Drata, and default threats derived from MITRE ATT&CK. Each runs for one tenant with that tenant's credentials and service account, so two tenants can read two different OpenCTI platforms.

The OpenAEV connector reads the test results of OpenAEV at every run, and the whole asset inventory of OpenAEV only when it is due: when the connector never completed one, when the last one is more than a day old, or when someone asked for one. A user with **Manage Security** asks for it with **Run inventory now**, in the actions menu of the connector's page: the next run reads every asset again, and OpenCRQ books that run at once. The **Details** of the connector's page show **Last inventory** and **Next inventory**. Each run of the connector records what each of its steps did: the assets the inventory read, wrote, skipped and removed, and the findings the results read, wrote, skipped and removed. See [OpenAEV](/opencrq/use/sources/openaev/) for what the connector imports.
