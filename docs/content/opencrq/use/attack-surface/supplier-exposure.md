---
title: Check how your suppliers protect the data you send them
description: Choose a supplier's endpoints among the assets OpenAEV tests, see which data reaches it, read their post-quantum TLS checks, and copy a request asking the supplier to fix them.
sidebar_position: 4
doc_type: how-to
products: [opencrq, openaev]
personas: [risk-manager, validation-engineer]
owner: docs-opencrq
last_reviewed: 2026-12-16
---

Data you send to a supplier leaves your perimeter: a cloud company that runs your hotels' property management system receives your guest records and stores them on its own servers. In OpenCRQ, the page of a supplier lists its **endpoints**, the assets OpenAEV tests that carry your data to it, with the post-quantum TLS check of each one. It shows which primary assets reach the supplier, and prices what your **Harvest Now, Decrypt Later** scenarios gain if the supplier fixes its failing endpoints. You leave with a request to paste in an email to the supplier. The model behind the price is in [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

## Before you start

- You are a member of the tenant. Every member reads and changes the suppliers: no capability is needed.
- The [OpenAEV connector](/opencrq/use/sources/openaev/) imports the supplier's endpoints: only an asset OpenAEV reports can be an endpoint. The post-quantum TLS check of OpenAEV gives their verdicts.
- The supplier is recorded in :menu[Suppliers]: see [Track the suppliers your data reaches](/opencrq/use/attack-surface/suppliers/).
- The endpoints are linked to the primary assets whose data they carry, with the role **Transmits** or **Stores**. See [Link the asset to what it supports](/opencrq/use/attack-surface/assets/#link-the-asset-to-what-it-supports).

## Read the header of a supplier's page

:menu[Suppliers] lists the suppliers of the tenant with their **Threat intelligence organization** and their number of **Endpoints**: select one to open its page on its **Overview** tab. The header of a supplier's page gives its name and description, then one tile per reading. Each of the first five tiles opens the tab that details it, even at zero:

| Tile | What it reads | Opens |
| --- | --- | --- |
| **Post-quantum TLS check** | How many endpoints fail the check, out of those it passed or failed, such as "1 failed of 3". **Untested** while no check passed or failed any endpoint. The tile turns red when one fails | **Endpoints** |
| **Primary assets received** | How many primary assets an endpoint transmits or stores, with the longest **Sensitivity lifetime** among them, such as "up to 5 years" | **Received data** |
| **Times named as a victim** | How many times the threat intelligence names the supplier's organization as a victim, and the date of the latest. A dash while the supplier is matched to no organization | **Threat intelligence** |
| **Open CTEM cases in XTM One** | The CTEM cases XTM One holds on the endpoints, not yet resolved, mitigated or accepted | **XTM One** |
| **Harvest now, decrypt later scenarios** | The scenarios of that kind whose data an endpoint carries | **Overview** |

The last tile counts the sources of the page: OpenAEV once the supplier has an endpoint, OpenCTI once it is matched to an organization, and XTM One once it holds a case on an endpoint.

**Edit**, in the header, changes the supplier's name, description and **Threat intelligence organization**, and the menu beside it holds **Delete**: see [Record a supplier](/opencrq/use/attack-surface/suppliers/#record-a-supplier). Deleting a supplier keeps its endpoints in the inventory, with their links to primary assets.

## Choose the supplier's endpoints

An endpoint of a supplier is an asset the supplier operates for you, such as the API your bookings go through or the storage it keeps your data in. Only an asset synchronised from OpenAEV can be one, because the post-quantum TLS check of OpenAEV tests it.

:::steps
1. Open the supplier's **Endpoints** tab and select **Manage endpoints**. The **Manage the endpoints** panel opens.
2. In **Endpoints**, type part of an asset's name. The list shows the first 50 OpenAEV assets whose name contains it, each with its category, or the first 50 by name before you type.
3. Pick one or more assets. The search stays after a pick, so you can pick several among the same results. Remove an asset's chip from the field to drop that endpoint.
4. Select **Save**. The message "Endpoints saved successfully." confirms it.

   ::screenshot{id=opencrq-supplier-manage-endpoints alt="The Manage the endpoints panel of the Lanternway Hotel Cloud supplier: the Endpoints field searches an OpenAEV asset by name, and its helper text says that only assets synchronised from OpenAEV can be endpoints."}
:::

The list you save replaces the supplier's endpoints. An endpoint your clearance hides stays as it is, and the panel says how many there are. OpenCRQ refuses an asset that no OpenAEV connector reports.

## Read the post-quantum TLS check of each endpoint

The **Endpoints** tab of a supplier lists its endpoints in a card that counts them, and counts apart those your clearance hides. Each row gives:

- **Endpoint** and **Category**. Select the row to open the asset in OpenCRQ.
- **Post-quantum TLS check**: the latest verdict, **Passed**, **Failed** or **Skipped**, with its date, or **Untested**. Its **Where this verdict comes from** button says whether the check reported the asset itself or OpenCRQ deduced the verdict from the check's targets and findings. A skip changes nothing: when the latest check skipped the endpoint, the cell says which verdict still counts, and since when.
- **Open misconfigurations**: the defects the check found on the endpoint, with their port, that nobody dismissed. Each one opens its finding: see [Review the findings on your assets](/opencrq/use/attack-surface/findings/). A weakness that an OpenAEV injector or XTM One reports on the endpoint is not one of them, as it measures no control: see [Read the weaknesses that name no CVE](/opencrq/use/attack-surface/findings/#read-the-weaknesses-that-name-no-cve).
- **Data it carries**: the primary assets the endpoint transmits or stores, with the roles of each link.
- **Source**: **Asset** opens the asset in OpenAEV, for an asset OpenAEV holds as an endpoint, and **Test of** with a date opens the test the verdict comes from, both in a new tab. When OpenAEV no longer holds the test, only the asset's link stays.

An endpoint is failing when the latest check that passed or failed it failed it. The verdicts and their history are the asset's own: see [Read the post-quantum TLS check of an asset](/opencrq/use/attack-surface/assets/#read-the-post-quantum-tls-check-of-an-asset) and [How the post-quantum TLS checks measure Post-Quantum Cryptography](/opencrq/use/sources/openaev/#how-the-post-quantum-tls-checks-measure-post-quantum-cryptography).

## See which data reaches the supplier

The **Received data** tab of a supplier lists, in its **Data it receives or stores** card, each primary asset whose data an endpoint transmits or stores:

- **Primary asset** and its **Risk scope**. Select the row to open the primary asset.
- **Sensitivity lifetime**: how many years the data stays sensitive, or **Not set**. A harvest now, decrypt later scenario prices a loss only in the worlds where a quantum computer reads the data before that lifetime ends, counted from the year of the run. It takes the longest lifetime of its primary assets, and forever when one is **Not set**.
- **Received as**: the roles of the links, merged across the endpoints.
- **Through**: the endpoints that carry it.

Only a link with the role **Transmits** or **Stores** brings a primary asset here. An endpoint linked with **Processes** alone carries nothing to the supplier for OpenCRQ: on the endpoint's **Business dependencies** tab, select **Manage**, then give the link the right role in **Primary assets**. With no such link, the tab reads "No primary asset's data reaches this supplier: link its endpoints to the primary assets they transmit or store."

## Ask the supplier to fix its failing endpoints

The **Ask the supplier** card, on the **Overview** tab of a supplier, prices what each **Harvest Now, Decrypt Later** scenario gains when the supplier fixes its endpoints. The supplier's endpoints are theirs to fix, not yours: the card turns the gain into a request you send them. It lists each such scenario whose primary assets an endpoint transmits or stores, the largest gain first:

- **Risk scenario**: the scenario, which the name opens.
- **Failing endpoints carrying its data**: the endpoints carrying the scenario's data whose latest verdict other than a skip is **Failed**.
- **Gain if the supplier fixes them**: the annual loss exposure the scenario would lose if the supplier fixed every one of its failing endpoints, as a mean with its p10 to p90 band, and "If it fixes its 2 failing endpoints" below it. The newest run that computed the scenario's control levers prices it: a full run or **Recompute the levers** on the scenario. A hint says when the gain is older than the scenario's latest price.

A gain without a figure reads $0 or a dash, with **Why this gain has no figure**:

- $0: fixing the endpoints does not lower the simulated annual loss of the scenario.
- The latest simulation counted none of the supplier's endpoints failing: recompute the scenario's levers.
- The levers were computed while the scenario had no annual loss exposure: give it a threat event frequency and a loss magnitude, then recompute them.
- No simulation has priced the scenario's levers yet: select **Run CRQ** on the scenario. See [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/).

**Copy the request** copies a message to paste in an email to the supplier, and then reads **Request copied**. The button stays disabled while no endpoint fails. The message holds none of your figures:

- Its subject reads "Post-quantum key exchange on the endpoints you operate for us".
- It lists each failing endpoint, with the date of the check that failed it and its open misconfigurations, or "fails the post-quantum TLS check" when it has none.
- It explains that traffic recorded today could be decrypted once a quantum computer can break classical key exchange, and asks the supplier to enable a hybrid post-quantum key exchange (ML-KEM) over TLS 1.3, and say when it will be in place.

The **Findings** tab of a risk scenario also shows its suppliers: see [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/). When no endpoint carries the data of such a scenario, the card reads "None of this supplier's endpoints carries the data of a harvest now, decrypt later scenario."

## Read whether a supplier is named as a victim

The **Compromise signal** card, on the **Overview** tab of a supplier, tells whether the threat intelligence names the supplier as a victim. It reads the relationships of the intelligence [OpenCTI streams to the tenant](/opencrq/use/sources/opencti/) in which a threat targets the supplier's **Threat intelligence organization**.

- Matched to an organization, the card gives **Times named as a victim**, **First named** and **Last named**, and **See the Threat intelligence tab** opens the details.
- Matched to none, the card reads "Match the supplier to an organization of the threat intelligence to see whether it is named as a victim." See [Match a supplier to its organization](/opencrq/use/attack-surface/suppliers/#match-a-supplier-to-its-organization).

The signal informs you only: no price reads it. The threats and the reports behind it are in [Read the threat intelligence on a supplier](/opencrq/use/attack-surface/suppliers/#read-the-threat-intelligence-on-a-supplier).

:::xtm-one[Follow the CTEM cases on the supplier's endpoints]
The **XTM One** tab of a supplier lists the CTEM cases XTM One holds on the supplier's endpoints, with their state, priority and owner, and the header counts the open ones. See [Follow the CTEM cases on a supplier's endpoints](/xtm-one/use/in-opencrq/#follow-the-ctem-cases-on-a-supplier-s-endpoints).
:::

:::example[Ask the property management system's provider to protect the guest records]
Grand Meridian Hotels runs the property management system of every hotel on Lanternway Hotel Cloud, which receives the guest records. OpenAEV tests two of its endpoints, `pms-api.lanternway.example` and `pms-backup.lanternway.example`. Claire Morel, the cyber risk manager, has recorded the supplier in :menu[Suppliers] with the description "Runs the property management system of every hotel, and stores the guest records."

She opens Lanternway Hotel Cloud. On its **Endpoints** tab, she selects **Manage endpoints**, types `lanternway`, picks both assets and selects **Save**. On the **Business dependencies** tab of each asset, she links the Guest records under **Primary assets**: **Transmits** for the API, **Stores** for the backup storage.

The **Received data** tab now lists the Guest records of Grand Meridian France, **Received as** **Transmits** and **Stores**, through both endpoints. The API fails the post-quantum TLS check, so the header reads "1 failed of 2". On the **Overview**, **Ask the supplier** lists the harvest now, decrypt later scenario of the guest records with its gain, and she selects **Copy the request** to send it to Lanternway's security contact.
:::

## Check that it works

- The **Post-quantum TLS check** tile counts the endpoints you chose, and the **Endpoints** tab lists them with their verdicts.
- The **Received data** tab lists each primary asset an endpoint transmits or stores.
- Once the supplier fixes an endpoint and OpenAEV checks it again, the next synchronization of the OpenAEV connector reads it **Passed**. The scenario's next full run prices the gain again.

## What's next

- [Review the findings on your assets](/opencrq/use/attack-surface/findings/), including the misconfigurations of the supplier's endpoints.
- [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/) of the **Harvest Now, Decrypt Later** outcome on the data the supplier receives.
- [Import OpenAEV results](/opencrq/use/sources/openaev/) to keep the verdicts of the endpoints fresh.
