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

A connector brings one kind of fact into a tenant: threats from OpenCTI, test results from OpenAEV with the assets it knows, their vulnerabilities, the weaknesses its injectors report and the post-quantum TLS weaknesses its checks find, assets and vulnerabilities from Microsoft Defender, CVE details from public sources, compliance evidence from Drata, and default threats derived from MITRE ATT&CK. Each runs for one tenant at a time, with that tenant's credentials when its source asks for some, so two tenants can read two different OpenCTI platforms. Every connector but **OpenCRQ Default Threats** also needs a service account bound in the tenant: the default threats run as the platform once switched on, from a dataset address set for the whole platform, and a new tenant starts with them off. The public CVE sources need no credentials; only NIST takes an API key, which is optional.

The OpenCTI binding OpenCRQ made itself is repaired by the job `opencti-deployment-stream`: when its stream is deleted in OpenCTI, or the connector stops on an authentication failure, the scheduler queues the job again, at most every 5 minutes, and the job moves the binding to the stream OpenCRQ manages or turns it back on once the token answers. A binding saved with **Configure** is never changed. See [OpenCTI](/opencrq/use/sources/opencti/).

The OpenAEV connector reads the test results of OpenAEV at every run, and the whole asset inventory of OpenAEV only when it is due: when the connector never completed one, when the last one is more than a day old, or when someone asked for one. A user with **Manage Security** asks for it with **Run inventory now**, in the actions menu of the connector's page: the next run reads every asset again, and OpenCRQ books that run at once. The **Details** of the connector's page show **Last inventory** and **Next inventory**. Each run of the connector records what each of its steps did: the assets the inventory read, wrote, skipped and removed, and the findings the results read, wrote, skipped and removed. See [OpenAEV](/opencrq/use/sources/openaev/) for what the connector imports.

The OpenAEV connector also reads, at every run, the post-quantum TLS checks (`tls-pqc`) that finished in OpenAEV, in atomic testings and in finished simulations. Each weakness a check reports on an asset OpenCRQ knows becomes a misconfiguration finding, and the latest check of an asset closes the findings it no longer reports. OpenCRQ also keeps the verdict of each check on each asset it reached. The reading resumes where the last completed one started, never more than 30 days back. When OpenAEV does not answer these reads for one of its tenants, that tenant keeps its misconfiguration findings and verdicts as they are, and the rest of the run goes on.

The OpenAEV connector reads the weaknesses OpenAEV reports on an asset in the same stream as its CVEs. Each weakness on an asset OpenCRQ knows becomes a misconfiguration finding of the check **OpenAEV injector weakness (openaev-weakness)**, whose detail is the weakness as OpenAEV words it, cut to 500 characters. The finding carries no CVE and no score. A weakness of the post-quantum TLS checks is not read here a second time: it comes from the reading of the `tls-pqc` checks only. An OpenAEV that puts no weakness in that stream adds no such finding: OpenAEV 3.261210.0 streams its CVE findings only.

The **Records ingested** figure of **Integrations** counts every asset and finding the connectors brought, those a marking hides from you included: a marking hides a record, not a count. The OpenCTI objects it adds are those your markings let you see.
