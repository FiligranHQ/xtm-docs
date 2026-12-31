---
title: Script OpenCTI in Python
description: Script the OpenCTI API in Python with pycti - connect, read with filters, create objects with markings and relationships, import a STIX bundle, and run your own GraphQL queries.
doc_type: how-to
products:
  - opencti
personas: [developer]
owner: docs-develop
last_reviewed: 2026-11-01
no_screenshot: The tasks run in Python against the API; the results show on the usual entity screens, linked from each step.
migrated_from:
  - opencti:/development/python/
---

`pycti` is the official Python library of OpenCTI. Its `OpenCTIApiClient` wraps the GraphQL API: one attribute per entity type (`client.report`, `client.indicator`, `client.intrusion_set`...) with `list`, `read` and `create` methods, plus raw queries and STIX bundle import. This page does the common operations with examples. To build a connector, which sends bundles to the workers instead of calling the API for each object, follow [Build an OpenCTI connector](/develop/build/connector/).

::diagram{id=develop-build-python-client}

## Before you start

- Install the `pycti` version of your platform, such as `pip install pycti==7.261229.0` for OpenCTI 7.261229.0. The library and the platform are released together, with the same version number.
- Put the platform URL and an API token in `OPENCTI_URL` and `OPENCTI_TOKEN`. Every call runs as the token's user: their capabilities, markings and confidence level apply, as in the interface.

:::only{opencti=">=7.261224"}
`pycti` needs Python 3.11 or later since 7.261224.0: `pip` refuses to install it on Python 3.10 and earlier.
:::

## Connect

`OpenCTIApiClient` checks the URL and the token when you create it, and raises an error when the platform is unreachable or refuses the token.

```python
import os

from pycti import OpenCTIApiClient

# Checks the URL and the token at once: raises an error if either is wrong
client = OpenCTIApiClient(
    url=os.environ["OPENCTI_URL"],
    token=os.environ["OPENCTI_TOKEN"],
    log_level="error",
)
me = client.query("query { me { name user_email } about { version } }")["data"]
print(f"Connected to OpenCTI {me['about']['version']} as {me['me']['name']}")
```

```text
Connected to OpenCTI 7.261229.0 as admin
```

The constructor also takes `ssl_verify`, `proxies`, `custom_headers` and `requests_timeout`, in seconds (300 by default). `log_level="error"` keeps the client quiet; its default, `info`, logs each call of the entity methods (`list`, `read`, `create`...), while `query()` logs nothing.

:::only{opencti=">=7.261119"}
`ssl_verify` takes by default the value of the `OPENCTI_TLS_REJECT_UNAUTHORIZED` environment variable, `False` when it is unset: pass `True`, or the path of a CA bundle, for an HTTPS platform.
:::

:::only{opencti="<7.261119"}
`ssl_verify` is `False` by default: pass `True`, or the path of a CA bundle, for an HTTPS platform.
:::

When the `HTTPS_CA_CERTIFICATES` environment variable holds a CA certificate, or its path, `pycti` verifies the platform's certificate against it and the system's CA bundle instead, whatever `ssl_verify` says.

## Read with filters

`list()` takes a filter group: a `mode` (`and` or `or`), a list of `filters`, each with a `key`, `values` and an `operator` (`eq` by default), and nested `filterGroups`. The keys are the ones of the interface: the [filter keys reference](/reference/opencti/filter-keys/) lists them per entity type. `read()` returns the first match, or `None`.

This example finds the intrusion set Velvet Harbor, then the reports that contain it, published since January 1, 2026:

```python
import os

from pycti import OpenCTIApiClient

client = OpenCTIApiClient(os.environ["OPENCTI_URL"], os.environ["OPENCTI_TOKEN"], log_level="error")

velvet_harbor = client.intrusion_set.read(
    filters={
        "mode": "and",
        "filters": [{"key": "name", "values": ["Velvet Harbor"]}],
        "filterGroups": [],
    }
)
print("Intrusion set:", velvet_harbor["name"], velvet_harbor["standard_id"])

# The reports that contain Velvet Harbor, published since January 1, 2026
reports = client.report.list(
    filters={
        "mode": "and",
        "filters": [
            {"key": "objects", "values": [velvet_harbor["id"]]},
            {"key": "published", "values": ["2026-01-01T00:00:00Z"], "operator": "gte"},
        ],
        "filterGroups": [],
    },
    orderBy="published",
    orderMode="desc",
    getAll=True,
)
for report in reports:
    author = (report["createdBy"] or {}).get("name", "no author")
    print(f"{report['published'][:10]}  {report['name']}  ({author})")
```

```text
Intrusion set: Velvet Harbor intrusion-set--4e78bb64-59c9-51e3-b1b9-ac8133e1c8e0
2026-01-15  Velvet Harbor reuses guest Wi-Fi portal infrastructure  (Example CERT)
2026-01-14  Velvet Harbor phishing kit mimics hotel booking confirmations  (Example CERT)
2026-01-12  Velvet Harbor targets hotel booking systems  (Example CERT)
2026-01-09  Night-time exports from a hotel booking platform  (Grand Meridian Hotels)
```

`list()` returns one page: 500 objects by default for most types (`intrusion_set`, `indicator`, `identity`...), 100 for others (`report`, `note`, `stix_core_relationship`...). Set it with `first`. `getAll=True` follows the pages for you; `withPagination=True` returns the page information too, for your own paging with `after`.

## Create objects

Each `create()` returns the object with its `id`, the internal identifier, and its `standard_id`, the STIX identifier. OpenCTI computes the `standard_id` from the identifying properties of the object, such as the pattern of an indicator or the name of an intrusion set: create the same object twice and the second call updates the first, with the same identifiers.

This example creates an indicator authored by Example CERT, marked TLP:GREEN, and the relationship that says it indicates Velvet Harbor:

```python
import os

from pycti import OpenCTIApiClient
from stix2 import TLP_GREEN

client = OpenCTIApiClient(os.environ["OPENCTI_URL"], os.environ["OPENCTI_TOKEN"], log_level="error")

author = client.identity.create(type="Organization", name="Example CERT")
tlp_green = client.marking_definition.read(id=TLP_GREEN["id"])
velvet_harbor = client.intrusion_set.read(
    filters={"mode": "and", "filters": [{"key": "name", "values": ["Velvet Harbor"]}], "filterGroups": []}
)

indicator = client.indicator.create(
    name="checkin-velvet.example.net",
    description="Look-alike check-in page sent to hotel guests.",
    pattern_type="stix",
    pattern="[domain-name:value = 'checkin-velvet.example.net']",
    x_opencti_main_observable_type="Domain-Name",
    valid_from="2026-01-15T10:00:00Z",
    confidence=70,
    createdBy=author["id"],
    objectMarking=[tlp_green["id"]],
)
relationship = client.stix_core_relationship.create(
    fromId=indicator["id"],
    toId=velvet_harbor["id"],
    relationship_type="indicates",
    createdBy=author["id"],
    objectMarking=[tlp_green["id"]],
)
print("Indicator:", indicator["standard_id"])
print("Relationship:", relationship["standard_id"])
```

```text
Indicator: indicator--5bc47565-1eed-5022-9d7d-2892cceae172
Relationship: relationship--fb4d3042-a0dd-5079-9526-4d3ab0ed96e5
```

`x_opencti_main_observable_type` is required for an indicator: it is the observable type the pattern detects. The indicator then shows in :menu[Observations > Indicators], with Velvet Harbor in its relationships. The `confidence` you pass is capped at the user's maximum confidence level, or at its maximum for indicators when an override for this type applies: one of the user's own, or, when the user has no maximum confidence level of its own, the highest among its groups. A user that bypasses capabilities is never capped.

## Import a STIX bundle

`client.stix2.import_bundle_from_json()` writes a whole STIX 2.1 bundle through the API, object by object, referenced objects first. It returns two lists: the objects it sent, and the objects it left out: those with as many references as its `objects_max_refs` argument or more (no limit by default), and those the platform still could not take after 100 retries because of timeouts, locks or connection errors. An object whose references are still missing after 4 retries, or that the platform refuses outright, stays in the first list: check the log. `pycti` logs an error for it, except when the draft it writes to is locked (nothing) or the work of the import is no longer alive (an `info` line). A relationship without its source or target, a sighting without its references, or an object of a type `pycti` does not support, is in neither list. It runs in your process, as the token's user: use it for a few hundred objects. For more, or on a schedule, a connector sends the bundle to the workers instead.

:::only{opencti=">=7.261119"}
`pycti` logs a refusal caused by the data itself, such as an invalid pattern or a malformed observable, as a warning instead of an error.
:::

This example adds a note to the report "Velvet Harbor targets hotel booking systems":

```python
import os

import stix2
from pycti import Identity, Note, OpenCTIApiClient

client = OpenCTIApiClient(os.environ["OPENCTI_URL"], os.environ["OPENCTI_TOKEN"], log_level="error")

author = stix2.Identity(
    id=Identity.generate_id("Example CERT", "organization"),
    name="Example CERT",
    identity_class="organization",
)
report = client.report.read(
    filters={
        "mode": "and",
        "filters": [{"key": "name", "values": ["Velvet Harbor targets hotel booking systems"]}],
        "filterGroups": [],
    }
)
note_text = "Three member hotels confirmed the phishing pages on January 15, 2026."
note = stix2.Note(
    id=Note.generate_id(created="2026-01-15T12:00:00Z", content=note_text),
    created="2026-01-15T12:00:00Z",
    content=note_text,
    object_refs=[report["standard_id"]],
    created_by_ref=author.id,
    object_marking_refs=[stix2.TLP_GREEN.id],
)
bundle = stix2.Bundle(objects=[author, stix2.TLP_GREEN, note], allow_custom=True)

# Written at once by the platform, as the token's user: no queue, no worker
imported, too_many_refs = client.stix2.import_bundle_from_json(bundle.serialize())
for obj in imported:
    print("Imported", obj["type"], obj["id"])
```

```text
Imported identity identity--ac6f7b3a-7aa5-558d-a1bd-4a4f52840f9e
Imported marking-definition marking-definition--34098fce-860f-48ae-8e50-ebd3cc5e41da
Imported note note--2d4b50aa-e314-56b9-b221-92e4ceadcf41
```

The `generate_id` functions of `pycti` (`Note.generate_id`, `Identity.generate_id`, `Indicator.generate_id`...) compute the identifier OpenCTI would give the object, so a bundle sent twice merges instead of duplicating.

An object of the bundle can carry its labels in `labels`, in the `labels` of the OpenCTI extension, in `x_opencti_labels`, or in `x_opencti_tags`, whose entries also give a `color`. Its external references go in `external_references`, in the OpenCTI extension, or in `x_opencti_external_references`.

:::only{opencti=">=7.261127"}
`pycti` reads every one of these places and adds each label and each external reference once, even when an object holds the same one in two places. A label found in `x_opencti_tags` keeps its color.
:::

:::only{opencti="<7.261127"}
`pycti` reads the labels of one place only: `labels` (or the extension's when `labels` is absent), else `x_opencti_labels`, else `x_opencti_tags`. External references are read from `external_references` (or the extension's), else `x_opencti_external_references`. Put all of an object's labels in one place.
:::

An `x509-certificate` object of the bundle can carry its version 3 extensions, such as `key_usage`, `subject_alternative_name` or `crl_distribution_points`, as properties of the object itself.

:::only{opencti=">=7.261215"}
`pycti` also reads them from the `x509_v3_extensions` dictionary of STIX 2.1, where OpenCTI puts them when it exports a certificate. When an extension is in both places, the property of the object wins. The workers import the bundles of connectors with the same code, so a connector's certificates keep their extensions too.
:::

:::only{opencti="<7.261215"}
`pycti` reads them only there: the extensions of an `x509_v3_extensions` dictionary, the STIX 2.1 form that OpenCTI exports, are dropped. Move them to the object before you import the bundle.
:::

## Run your own GraphQL query

`client.query(query, variables)` sends any GraphQL query or mutation and returns the JSON response. Use it for a field or an operation the entity classes do not cover. The [GraphQL schema reference](/reference/opencti/graphql-schema/) lists the types and fields.

:::only{opencti=">=7.261229"}
The `externalReferences` field of an entity, an observable, a relationship or a sighting takes a `search` argument, besides `first` and `after`: it keeps the references that match the text, with the same full-text search as the `search` argument of the list queries. The search reads the source name, the URL and the description of a reference, not its external ID. The **External references** panel of an overview searches the same way. To find, on a report, the references of the hospitality threat feed that [Build an OpenCTI connector](/develop/build/connector/) imports:

```python
query = """
query ReportReferences($id: String!, $search: String) {
  report(id: $id) {
    externalReferences(first: 10, search: $search) {
      edges { node { source_name external_id url } }
    }
  }
}
"""
# report: read with client.report.read(), as in Import a STIX bundle
# "hospitality" matches the source name "Hospitality threat feed"
page = client.query(query, {"id": report["id"], "search": "hospitality"})
```
:::

When a variable holds a file, a `File` of `pycti.api.opencti_api_client` with its name, its data and its MIME type, `query()` sends the request as a multipart upload.

:::only{opencti=">=7.261210"}
`pycti` adds the `apollo-require-preflight` header to these uploads. The platform requires it, or `x-apollo-operation-name`, on a multipart request when its GraphQL cross-site request forgery (CSRF) prevention is on: `app:graphql:csrf_prevention:enabled` (`APP__GRAPHQL__CSRF_PREVENTION__ENABLED`), which takes the value of `app:graphql:secure_by_default` when unset, so off by default and in xtm-docker. See [Network and security](/reference/opencti/configuration/#network-and-security). A script that uploads files with its own HTTP client sends one of the two headers: otherwise the platform refuses the upload with an HTTP 400 error.
:::

When the platform answers with a GraphQL error, `query()` raises a `ValueError` whose argument is a dictionary: the error's `name`, its `error_message`, and the data the platform attached to it. When the HTTP response is not 200, such as a refused upload, the argument is the text of the response.

:::only{opencti=">=7.261127"}
The dictionary also holds `request_id`, the identifier the platform gives the request in its logs. When the platform hides the details of its internal errors (`app:graphql:show_error_details` set to `false`), `error_message` is generic: give the `request_id` to the platform administrator, who finds the full error in the logs.
:::

:::only{opencti=">=7.261207"}
`client.indicator.create()` raises the same way when the pattern does not parse: the dictionary holds the `doc_code` `INCORRECT_INDICATOR_FORMAT` and a `reason`, the error of the pattern validator, its class and its message, cut at 1,000 characters. Read the `reason` to correct the pattern. During a bundle import, the same text is in the warning that `pycti` logs for the refused object.
:::

This example pages through the indicators whose name contains "velvet", two at a time, with the cursor of each page:

```python
import os

from pycti import OpenCTIApiClient

client = OpenCTIApiClient(os.environ["OPENCTI_URL"], os.environ["OPENCTI_TOKEN"], log_level="error")

query = """
query Indicators($filters: FilterGroup, $first: Int, $after: ID) {
  indicators(filters: $filters, first: $first, after: $after, orderBy: name, orderMode: asc) {
    pageInfo { globalCount hasNextPage endCursor }
    edges { node { name x_opencti_score } }
  }
}
"""
# The indicators whose name contains "velvet", two per page
filters = {
    "mode": "and",
    "filters": [{"key": "name", "values": ["velvet"], "operator": "contains"}],
    "filterGroups": [],
}
after = None
while True:
    page = client.query(query, {"filters": filters, "first": 2, "after": after})
    indicators = page["data"]["indicators"]
    for edge in indicators["edges"]:
        print(edge["node"]["name"], edge["node"]["x_opencti_score"])
    if not indicators["pageInfo"]["hasNextPage"]:
        break
    after = indicators["pageInfo"]["endCursor"]
print("Total:", indicators["pageInfo"]["globalCount"])
```

```text
booking-confirm-velvet.example.net 20
booking-velvetharbor.example 90
checkin-velvet.example 85
checkin-velvet.example.net 20
https://booking-velvetharbor.example/login 100
https://wifi-portal-velvet.example.net/login 50
reservations-velvet.example 70
Total: 7
```

## Check that it works

Each example prints what the platform returned. In the interface, the objects appear where analysts look for them: the reports in :menu[Analyses > Reports], the indicator in :menu[Observations > Indicators], the note under **Notes about this entity** on its report. Their history shows the token's user as creator.

:::example[Add an indicator to the Velvet Harbor case]
An Example CERT analyst receives a look-alike check-in domain from a member hotel and records it from a script, as in [Create objects](#create-objects): `name` and `pattern` with `checkin-velvet.example.net`, `x_opencti_main_observable_type` `Domain-Name`, `confidence` 70, author `Example CERT`, marking TLP:GREEN, and an `indicates` relationship to the intrusion set Velvet Harbor. The script reads its connection from the environment, where the analyst's token is already in `OPENCTI_TOKEN`:

```bash
export OPENCTI_URL=https://cti.example.com
python create_indicator.py
```

The indicator appears in :menu[Observations > Indicators] and in the knowledge of Velvet Harbor. Running the script again changes nothing: the indicator and the relationship keep their identifiers.
:::

## What's next

- [Build an OpenCTI connector](/develop/build/connector/), to import a feed on a schedule.
- [Connectors](/develop/integration-model/connectors/), the types of connectors and the users they write as.
- [GraphQL schema reference](/reference/opencti/graphql-schema/), every type and field of the API.
- More examples are in the [client-python/examples](https://github.com/OpenCTI-Platform/opencti/tree/master/client-python/examples) folder of the OpenCTI repository.
