---
title: Map JSON APIs to knowledge
description: Build an OpenCTI JSON mapper that turns the response of a partner's API into linked entities and relationships with JSON paths and identifiers, then use it in a JSON feed.
sidebar_position: 2
doc_type: how-to
products:
  - opencti
personas: [cti-lead, developer, admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/json-mappers/
---

A JSON mapper turns what a partner's API returns, such as the threats it tracks and the addresses they use, into knowledge in OpenCTI: entities, the relationships between them, their dates and markings. You describe the layout of the response once: where the items are, which attribute each field fills, and how the items relate to each other. Then a [JSON feed](/opencti/use/ingest/json-feed/) calls the API on a schedule and applies the mapper to each response. Build one mapper per JSON layout. If you have not built a [CSV mapper](/opencti/configure/mappers/csv/) yet, skim it first: representations, reference attributes and default values work the same way.

## Before you start

- Your role has the **Manage data mappers** capability.
- You have a sample of the API response, a JSON file of 1 MB at most, to test the mapper. Ask the provider for one, or save one from their documentation.

## The JSON paths you need

A JSON path says where a value sits in the document. Four forms cover most feeds:

| Path | Reads |
| --- | --- |
| `$` | The whole document, or the current item |
| `$.name` | The field `name` |
| `$.threats[*]` | Every element of the array `threats` |
| `$.threats[*].addresses[*].ip` | The field `ip` of every address of every threat |

OpenCTI evaluates the paths with the [JSONPath-Plus](https://github.com/JSONPath-Plus/JSONPath) library, so filters such as `$.threats[?(@.score > 50)]` work too.

## How a mapper reads JSON

A JSON document is a tree, while a mapper is a flat list of **representations**, one per kind of object. Three paths connect the two:

1. The **Entity path mapping** of a representation selects the items it turns into objects, for example `$.threats[*]` for every element of a `threats` array.
2. Each attribute has a **JSON Path** that reads its value inside one item: `$` is the item itself.
3. The **Identifier** of a representation is a path to a value that names each item, such as `$.name`. Other representations use it to find that item when they refer to it: a relationship, or an attribute such as the author. When several items share an identifier, a reference finds the first one read. The items still make separate objects, unless their key attributes, such as the name of an intrusion set, are the same.

::diagram{id=opencti-json-mapper-paths}

The identifier is what CSV mappers do not need: in a CSV file, everything on a row belongs together; in JSON, a relationship must say which items it links.

## An example

:::example[Read the threats and addresses of a partner API]
The partner API `https://api.example.com/v1/threats` returns the threats it tracks, with the IP addresses each one uses. Each address repeats the name of its threat:

```json
{
  "threats": [
    {
      "name": "Velvet Harbor",
      "first_seen": "2025-03-04T00:00:00Z",
      "addresses": [
        { "ip": "203.0.113.31", "threat": "Velvet Harbor" },
        { "ip": "198.51.100.44", "threat": "Velvet Harbor" }
      ]
    }
  ]
}
```

To create an Intrusion Set, two IPv4 addresses and a relationship between each address and the intrusion set, the mapper `Threats and addresses` has three representations:

| Representation | Entity path mapping | Identifier | Attributes |
| --- | --- | --- | --- |
| Intrusion Set | `$.threats[*]` | `$.name` | name: `$.name`; first seen: `$.first_seen` |
| IPv4 address | `$.threats[*].addresses[*]` | `$.ip` | value: `$.ip` |
| Relationship **related to** | `$.threats[*].addresses[*]` | | `from`: the IPv4 address representation, identifier `$.ip`; `to`: the Intrusion Set representation, identifier `$.threat` |

The relationship reads each address. Its `from` path returns the IP address, which matches the identifier of one IPv4 object; its `to` path returns the name of the threat, which matches the identifier of the Intrusion Set. The test finds three entities, Velvet Harbor, 203.0.113.31 and 198.51.100.44, and two relationships: each address related to Velvet Harbor.

A `from` or `to` path must return one value per item. Read from a threat, `$.addresses[*].ip` returns two: OpenCTI joins them with a comma, finds no object, and makes no relationship.
:::

An identifier can combine several paths separated by commas, when one value is not enough to tell items apart.

If you leave the identifier of a reference empty, the reference points to every object of that representation. That suits a single author for the whole document, for example.

## Create a mapper

::::steps

1. Open :menu[Data > Processing > JSON Mappers] and click **Create a JSON mapper**.
2. Give the mapper a **Name**. The form requires it, and OpenCTI creates the mapper only once it is valid: see [Check and test the mapper](#check-and-test-the-mapper).
3. Next to **Representations for entity**, click the add button, expand the new representation and pick its **Entity type**.
4. Fill the **JSON Path** of **Entity path mapping**, and the **JSON Path** of **Identifier** if other representations refer to this one.
5. Fill the **JSON Path** of each attribute. Mandatory attributes are marked with an asterisk.
6. For an attribute that points to another representation, such as the author, pick it in **Representation entity**. Then fill the **JSON Path** that, read from the current item, returns the identifiers of the items to link.

   :::only{opencti=">=7.260811"}
   Each representation you pick gets its own path, under it, labelled **Identifier** followed by the name of the representation: until you pick one, the attribute shows **Select a representation first**.
   :::

   :::only{opencti="<7.260811"}
   The attribute has one **JSON Path** for its identifier, whatever the representations you pick.
   :::

7. Next to **Representations for relationship**, add each relationship: its type, its entity path, and the representations and identifiers at each end in `from` and `to`.
8. Click **Create**.

::::

::screenshot{id=opencti-json-mapper-form alt="The JSON mapper edition panel with an IPv4 address representation, its entity path mapping, its identifier path and the JSON path of its value."}

## Read dates and lists, fill missing values

The settings button next to the path of an attribute opens **Attribute mapping configuration**, with the same options as in CSV mappers: a **Date pattern** when dates are not in ISO 8601, in [Luxon](https://moment.github.io/luxon/#/parsing?id=table-of-tokens) tokens such as `dd/MM/yyyy`; and a **Default value** for when the field is missing. A multiple attribute also shows a **List separator**, but a JSON mapper does not split strings with it: a multiple attribute such as the labels needs a path that returns an array, and takes every value of it. Markings take a policy: **Use default marking definitions of the user** or **Let the user choose marking definitions**. See [Map CSV files to knowledge](/opencti/configure/mappers/csv/#fill-missing-values).

## Check and test the mapper

The list shows the **Validity** of each mapper. A JSON mapper is valid when:

- It has at least one representation.
- Each representation has an **Entity path mapping** and an entity type OpenCTI knows.
- Every attribute the data model requires has a JSON path or a default value, set in the mapper or in the settings of the entity type.
- A reference that holds one object, such as the author, points to one representation.
- No representation refers to itself, or to a representation that refers back to it.

A JSON feed lists every mapper, valid or not: check the validity before you pick one.

:::only{opencti=">=7.261229"}
A mapper with variables or complex attributes is not valid either while formulas are turned off, which is the default: see [Allow formulas in JSON mappers](#allow-formulas-in-json-mappers).
:::

:::steps

1. In the creation or edition panel, click **Test**. The **Testing JSON mapper** dialog opens.
2. Select your sample file and click **Test**.
3. Read the number of **Entities** and **Relationships** under **Objects found**, and the STIX 2.1 objects the mapper made.

:::

:::only{opencti=">=7.261210"}
The JSON mapper test maps a sample of the file for each representation. Each representation reads only the first 50 items its **Entity path mapping** selects, and stops once it has made 50 objects. The relationships, which the mapper makes last, therefore show in the result even when the file holds hundreds of entities. The numbers under **Objects found** count every object of the sample, and the dialog shows them all.

A relationship whose ends sit after the first 50 items of their representations finds no object in the test, though the feed, which maps the whole response, makes it.
:::

:::only{opencti=">=7.260811 <7.261210"}
The test stops after the first 50 objects the mapper makes: the numbers under **Objects found** count those objects only, and the dialog shows them. The mapper reads the representations in order, entities first and relationships last, so a file with many entities can fill the 50 objects before any relationship.
:::

:::only{opencti="<7.260811"}
The test maps the whole file: the numbers under **Objects found** count every object, and the dialog shows the first 50.
:::

If a relationship is missing from the result, check that its identifier paths return exactly the values the identifiers of the other representations return, one value per item. A reference that can hold only one object, such as the author, finds nothing when its path returns several values. It fails when its identifier is empty and the representation it points to made several objects.

:::warning
The test checks the mapping only, not the values or the settings of the entity types, so an object of the test result can still be refused when the feed runs. Keep the sample small: the dialog refuses a file over 1 MB.
:::

## Use the mapper

Pick the mapper when you create a [JSON feed](/opencti/use/ingest/json-feed/). The feed calls the API on a schedule and applies the mapper to each response.

The menu of each mapper in the list offers **Update**, **Duplicate**, **Delete** and **Export**. When the provider changes its API, **Duplicate** the mapper first: the **Duplicate a JSON mapper** panel opens prefilled, so you can adapt and test the copy while the feed keeps running on the original. Load an exported mapper on another platform with **Import a JSON mapper**.

::::only{opencti=">=7.261229"}
## Allow formulas in JSON mappers

A JSON mapper written outside the form, in an exported file or through the API, can compute values with formulas: variables, and complex attributes (`complex_path`) whose value a JavaScript expression computes. The form builds neither: it gives each attribute a JSON path or a representation.

OpenCTI refuses formulas unless the `json_mapper:enable_formulas` setting (`JSON_MAPPER__ENABLE_FORMULAS`) is `true`. It is `false` by default, and xtm-docker does not set it. While it is `false`:

- Creating, editing, importing or testing a mapper that has variables or a complex attribute fails with `JSON mapper variables are disabled. Use simple paths instead.` or `Complex JSON mapper attributes are disabled. Use simple paths or references instead.`
- A mapper already stored with them shows a red cross under **Validity** and refuses every change, its name included. You can still export it, and delete it once no feed uses it.
- Every run of a [JSON feed](/opencti/use/ingest/json-feed/) that uses such a mapper fails, and so does importing a JSON feed or a configuration preset that carries one.

To keep such a mapper working, rebuild it with JSON paths and references, as the form does, or ask the platform engineer to turn formulas on. With formulas on, each formula must be a single JavaScript expression, without the `<?` and `?>` template delimiters: otherwise creating, editing, importing or testing the mapper fails, and so does running it.

:::example[Keep a partner's computed mapper running after the upgrade]
Example CERT imports the scores of a partner API with a mapper the partner wrote by hand: a complex attribute computes the confidence of each indicator from two fields of the item. After the upgrade, the mapper shows a red cross in :menu[Data > Processing > JSON Mappers], and its feed fails at each run. The team keeps the mapper while it rebuilds it with JSON paths, and the platform engineer adds the setting to the `opencti` service of the compose file:

```yaml
services:
  opencti:
    environment:
      - JSON_MAPPER__ENABLE_FORMULAS=true   # accept variables and complex attributes in JSON mappers
```

Once OpenCTI restarts, the mapper shows a green check again and the next run of the feed imports the indicators. When the rebuilt mapper replaces it in the feed, the engineer removes the line.
:::
::::

## What's next

- [Import from a JSON API](/opencti/use/ingest/json-feed/), which run the mapper.
- [Map CSV files to knowledge](/opencti/configure/mappers/csv/), for CSV files.
- [Customize entity types](/opencti/configure/entities/) for the platform-wide default values.
