---
title: Find where a software runs
description: Open the page of a software in the XTM One inventory to read its type, vendor and CPE, its versions, the assets it is installed on and its dependencies.
doc_type: how-to
products: [xtm-one]
personas: [soc-analyst, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

The page of a software tells you where it runs: each of its versions, the assets it is installed on, and the software it depends on. When a vulnerability names a software, open its page to see which versions and assets it reaches.

::screenshot{id=xtm-one-ctem-software-detail alt="The page of the software Example Hospitality Property Suite with its description, 1 asset and 1 version, and Delete: its facts (Application, the vendor Example Hospitality, its CPE not resolved, entered by hand), the Versions table with version 8.4 on one asset, and the Installed on table with the Property management database at version 8.4."}

## Before you start

- You read the pages of the software as an administrator or as a user whose role carries a CTEM capability, such as **View CTEM signals**. Every new account joins the `CTEM Viewers` group, whose role grants it. Anyone else who opens one lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Only administrators add a software by hand, on an asset or with **Add a software** on the **Software** tab of the inventory. They alone remove it from an asset and delete it.

## Open a software

:::steps
1. Open :menu[CTEM > Inventory], then the **Software** tab.
2. Click a row. A row of the **Software** section of an asset page opens it too.
3. Read the header: the name of the software, its description, and how many assets and versions it has, such as "1 asset · 1 version".
4. Read its facts: its **Type**, its **Vendor**, its **CPE**, its **Package URL**, its **Origin**, its **Sources** and when it was **Last seen**.
:::

**Back to Software** returns to the tab. If a link opens **Software not found**, no source reports the software since the last sync, or someone deleted it.

The **CPE** fact gives the Common Platform Enumeration (CPE) name of the software, which XTM One matches against the software that OpenCTI relates to a vulnerability. Without a name, it says how far the name is resolved, such as **Not resolved**. A CPE set by an administrator, **Set by hand**, wins over the CPE that a source reports. The **Origin** is **Synced** or **Entered by hand**. The **Sources** name, with their logos, the integrations and the imports that report the software, such as Microsoft Intune or **SBOM**. A source XTM One does not know shows a plain sources icon. A software no source reports reads **Entered by hand** there too.

## Read its versions and installs

| Section | What it lists |
| --- | --- |
| **Versions** | Each **Version**, the number of **Assets** that run it, its **CPE**, its **Package URL** and when it was **Last seen**. |
| **Installed on** | Each **Asset** that runs the software, with its **Version**, the component it is **Bundled in**, its **Sources** and when it was **Last seen**. Click a row to open the asset. |

**Installed on** shows 25 rows per page. Type the name of an asset to find it.

## How a vulnerability reaches a software

A new vulnerability signal reaches the software of your inventory through the software that OpenCTI relates to its Common Vulnerabilities and Exposures (CVE) identifier, by name or by CPE. A signal that OpenCTI records from the relationship of a CVE with a software is decided on the products of that relationship only, never on the other software of the CVE. XTM One matches on three things:

- **The product.** A name matches as a whole name, not as one of its words. The version that closes a name is not part of it, nor its repeat in brackets: `Google Chrome 105.0.5176.1 (105.0.5176.1)` names `Google Chrome`. A build tag, `b` followed by four digits or more, is a version too: `ggml llama.cpp b3309 (b3309)` names `ggml llama.cpp`. So is a version after the word `version`: `Ollama version 0.40.21` names `Ollama`. An inventory software named only `Windows`, `Linux` or `Microsoft` matches only that name: never `Windows Server` nor `Microsoft Excel`. A CVE whose software is only `Windows` reaches the devices that report a Windows operating system, never a repository: a possible exposure, proven only when the device's OS build is below the fix of its release line, and not affected when the build is at or above it. The name of an installed program matches whatever its separators: `nodejs` names `Node.js`. A dot of the name itself never splits it: `Node.js` never names `js`. A package with a Package URL or a manifest, such as one of an SBOM, is compared as written. A generic word, such as `Client` or `Agent`, names only a software of that exact name. An operating system release, such as `Windows 10`, keeps its number: it never names `Windows 11`. Nor does it name a label that continues its number with a dotted version: Windows 11 also reports `10.0` builds, so `Windows 10` does not name `Windows 10.0.19041`. Nor does it name a software built for that system, such as an SDK, a runtime or a redistributable, nor a label that names it after `for`: `Dell Command | Update for Windows 10` is not `Windows 10`. XTM One reads the system from the operating system of the asset.
- **The platform.** A software built for one operating system, by its CPE or its name (`Office for Windows`), never reaches an asset that reports another one. When either side is unknown, the match stands. A code repository runs no operating system: a software built for one, or a CVE whose CPEs all name an operating system, such as a flaw of `HTTP.sys` in Windows, never reaches a repository through its SBOM. A one-word package of an SBOM names a dotted name only before an ecosystem suffix: `express` names `Express.js`, but `http` never names `HTTP.sys`.
- **The version.** An install verifies the version when it reports one: inside the version or range the CVE's software names, or below the CVE's fixed version when the CVE's software names no version, or only exact versions the install does not run. Its version counts only when its name carries the product of the CVE's software. A CPE's product is carried by its vendor and every product word, such as `Mozilla Firefox` for `mozilla:firefox`, or by a one-word product alone, such as `Firefox`. One word of a longer product never carries it: an install named `Console` takes no version from `veeam_service_provider_console`. When the CVE's software is one common word, and the signal, a fix or an affected range gives the longer product name, only an install of that longer product gives its version. A case already opened is not decided again. When OpenCTI states affected ranges for the CVE's software, often one per release line, a version inside any of them is affected. An install that only shares its name with the CVE's product gets no version verdict. When OpenCTI gives the CVE's software a vendor, a CPE or a Package URL that differs from the install's, its version proves nothing. That install opens no case and never marks the signal not affected: with no other version verified, the signal goes to a person to validate. The fixed version comes from the signal, else from the software that remediates the vulnerability in OpenCTI, else from a course of action that names a version. An open vulnerability finding of an endpoint source, such as Microsoft Defender XDR, verifies the version too: on the same CVE and asset, it records a running version below the fix. A product fixed on several release lines, such as Node.js 22.x and 24.x, has one fix per line: each version is compared with the fix of its own line. A version on a line no fix names is not compared: it stays to validate. A Mac is compared on the macOS version it runs, with the fix of its release line. An operating system build, four dotted numbers, is compared only with the fix of its own release line, its first three numbers: with the fix `10.0.17763.7000`, the build `10.0.17763.6000` is below it, while `10.0.19045.5371`, on a line no fix names, is not affected. A CVE that names a release line, such as `Windows 10 Version 1809`, counts no build of another line as affected.

A vulnerability that reaches assets by software name only, with no running version verified, opens no case. Its signal stops as **Unmatched**, with "Version not verified: matched on 1 asset by software name, no running version proven". It becomes a case once an asset reports the affected product with its version. Each sync of an endpoint source, such as Microsoft Intune, decides these signals again, oldest first, for the products it reported with a running version: a signal on another product waits. The same sync also decides again the signals left "Not in your inventory" that name a product it reported, with a version or not. A signal that names its asset, or whose source proves the exposure, keeps its path to a case. An AI agent's signal is the exception: when it names a host but states no running or installed version, and no install verifies one, it stops as **Unmatched** with "Version not verified" too, even for a vulnerability known to be exploited. A scanner or an endpoint source that names its host keeps its path.

A vulnerability whose assets all run the product at or above its fixed version opens no case either. Its signal goes to **Discarded**, with "Not affected" and the number of assets. It becomes a case if an asset reports a version below the fix. Before it discards the signal, XTM One compares every device of the inventory that runs the product, the devices linked to no primary asset included. It never discards it while it could not read in OpenCTI who makes the CVE's product. The signal stops as **Unmatched**, with "Version not verified", when a device the signal names is not in the inventory, when a device runs a version below the fix, or when no comparable version is read on a device.

A vulnerability that OpenCTI names in another catalogue than CVE, such as an EUVD or an advisory identifier, is read by its OpenCTI record. It is decided as its CVE when the record names one, and matched on the software the record names otherwise. With neither, its signal goes to **Watchlist**, with "No CVE and no affected product known for this vulnerability yet", and is decided again once OpenCTI names one. When another signal already follows the same vulnerability under its CVE, this one goes to **Discarded**, with "Same vulnerability as" that CVE. A vulnerability joins the open upgrade case of its fix only when one of its assets runs the product of that case: otherwise it waits for a case. See [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/#read-the-signals).

## How a threat reaches a software

A **Relevant new threat or actor** signal reaches the software of your inventory through the software names the threat lists, with the product and platform rules of a vulnerability, and two more:

- **One word is not a name.** A one-word software of your inventory, such as `react` or `open`, never reaches a longer name the threat lists by one of its words, such as `React Server Components` or `NGINX Open Source`. A product word followed only by edition words still names the product: `nginx` reaches `NGINX Open Source`.
- **No version, no case.** A threat that meets your software with no running version verified opens no case when its signal names no asset, group or repository, and no signal of another lens confirms it. The products the threat lists prove nothing about your hosts: only a version verified on an asset does. Its signal stops as **Unmatched**, with "Version not verified: matched on 1 asset by software name, no running version proven". A threat hunted for a priority intelligence requirement (PIR) is the exception: its case opens on the threat alone, its reach unproven.

An asset the threat meets by a software name alone stays in the signal's record as a possible exposure, never one of the assets of its case.

## Read its dependencies

An SBOM, the software bill of materials imported on an asset, can say what a software depends on:

- **Depends on** lists the software it needs, with its **Software**, **Version** and **Scope**. **Of this software** gives the version of this software that the dependency was reported for.
- **Used by** lists the other software that depends on it.

Without an SBOM, these sections say "No dependency reported. An SBOM with a dependencies block fills it." and "No other software is reported to depend on it." See [Import an SBOM](/xtm-one/use/ctem-asset/#import-an-sbom).

## Synced software and software entered by hand

- A synced software is one entry per product, whatever the number of sources that report it and however they spell its vendor: `Google LLC` and `Google, LLC` make one software. Two packages of the same name in two language ecosystems, told apart by their Package URL, stay two software. It leaves the inventory when no asset runs it any more.
- A Microsoft Store app synced from Intune reads with its product name, such as Microsoft Edge for `Microsoft.MicrosoftEdge.Stable`, and joins the software of the same product installed as a classic app.
- A software a source reports with its version in its name, such as `Ollama version 0.40.21` from Intune, reads as `Ollama`, with `0.40.21` as the version of the install when the source gave none. Every version of the product is then one software, and the entries an earlier release stored per version merge into it.
- A software entered by hand is one that administrators add on an asset page with **Add software**, when no source reports it: see [Add software by hand](/xtm-one/use/ctem-asset/#add-software-by-hand). It stays on the asset across syncs, until an administrator removes it from the asset with **Remove from this asset**. It follows the assets it is attached to when they merge, and stays in the inventory until an administrator deletes it.

The cryptographic components of a CycloneDX CBOM imported on an asset, its algorithms, certificates and protocols, are not software: they go to the cryptographic inventory of the asset, never to this page. See [Its cryptographic components](/xtm-one/use/ctem-asset/#its-cryptographic-components).

To delete a software entered by hand, click **Delete** next to its name, then confirm. It leaves the assets it was attached to, and XTM One confirms with "Software deleted". A synced software has no **Delete**: it leaves the inventory when no asset runs it.

:::example[Grand Meridian finds its property management system]
At Grand Meridian Hotels, the Infrastructure team entered its property management system by hand: Example Hospitality Property Suite, version 8.4, on the Property management database. A vendor bulletin mentions Property Suite, so Hélène Marchetti opens it on the **Software** tab.

The page reads "1 asset · 1 version". **Installed on** lists the Property management database at version 8.4. Its **CPE** is **Not resolved**, so XTM One matches a CVE on it by its product name, and checks version 8.4 against the version the CVE names. Hélène asks the Infrastructure team for the fixed version.
:::

## What's next

- [Read everything known about an asset](/xtm-one/use/ctem-asset/) that runs it.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
