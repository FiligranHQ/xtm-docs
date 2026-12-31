---
title: Script OpenAEV and XTM One with their REST APIs
sidebar_label: REST API
description: Authenticate to the REST APIs of OpenAEV and XTM One with a token of your user, find every endpoint in their API reference, page through results and read the errors.
doc_type: how-to
products:
  - openaev
  - xtm-one
personas: [developer, platform-engineer]
owner: docs-platform
last_reviewed: 2026-12-30
sidebar_position: 2
migrated_from:
  - openaev:/reference/apis/rest-api/
---

Two modules of the XTM platform have a REST API: OpenAEV, under `/api`, and XTM One, under `/api/v1`. Their interfaces call the same endpoints, so a script can do what a person does on screen, with the rights of the user whose token it sends. This page gets a token for each, sends a first request, and covers what both APIs share: the API reference, pagination, tenants and errors. OpenCTI has a GraphQL API instead: see [Query OpenCTI with GraphQL](/develop/apis/graphql/). OpenCRQ exposes its procedures through its own API: see the [OpenCRQ API reference](/reference/opencrq/api/).

::diagram{id=develop-apis-rest}

| Module | Base path | Credential | API reference |
| --- | --- | --- | --- |
| OpenAEV | `/api`, and `/api/tenants/{tenantId}` for one tenant | The API token of a user, from **Profile** > **API access** | Swagger UI at `/swagger-ui/index.html`, OpenAPI document at `/api-docs` |
| XTM One | `/api/v1` | A personal API key (`fcp-...`), from **My Profile** > **API Keys** | `/api/reference`, OpenAPI document at `/api/openapi.json` |

## Before you start

- A user account for the script, with the rights of the operations it calls. A token never does more than its user: give an integration its own account, not a person's.
- `curl` and `jq` for the examples. Any HTTP client works: both APIs take and return JSON.
- The examples read the addresses and tokens from environment variables. In a shell, `read -rs` reads a token without showing it or writing it in the history:

  ```bash
  export OPENAEV_URL=https://openaev.example.com
  export XTM_ONE_URL=https://xtm-one.example.com
  read -rs OPENAEV_TOKEN && export OPENAEV_TOKEN
  read -rs XTM_ONE_API_KEY && export XTM_ONE_API_KEY
  ```

## Call the OpenAEV API

### Get a token

Each OpenAEV user has one API token. Open the profile from the account menu at the top right, then **Profile**: the **API access** section shows the **Token key**, and **API specifications** opens the Swagger UI. **RENEW** deletes the token and creates a new one at once: every script that used the old one stops working until you give it the new one. See [Set up your profile](/openaev/use/profile/#use-your-api-token).

::screenshot{id=openaev-profile-api-access alt="The API access section of the OpenAEV profile: the Token key, the RENEW button, an example request to /api/exercises that passes the token in its Authorization header, and API specifications."}

### Send a first request to OpenAEV

Send the token in the `Authorization` header, with the `Bearer` scheme. A request with a token is stateless: OpenAEV keeps no session for it.

```bash
curl -s "$OPENAEV_URL/api/exercises" \
  -H "Authorization: Bearer $OPENAEV_TOKEN" \
  -H "Content-Type: application/json" | jq '.[0] | {exercise_id, exercise_name, exercise_status}'
```

This list leaves the scores of the simulations out: its `exercise_global_score` is always empty. `POST /api/exercises/search` returns them, one page at a time.

Send no cookie from a script, only the `Authorization` header. A request that carries any cookie, even one a load balancer set, is checked like a browser request, and its `POST`, `PUT` and `DELETE` need the cross-site request forgery (CSRF) token the interface sends.

### Work in one tenant

A platform can hold several tenants, each with its scenarios, simulations, assets and teams. Most resource endpoints exist twice: under `/api/...`, and under `/api/tenants/{tenantId}/...` for one tenant. The tenant identifier is the segment after the host in the address of the tenant in your browser. A user who does not belong to the tenant gets `403`. See [Give each organization its own tenant](/openaev/administer/multi-tenancy/).

### Search and page through results

Search endpoints take a `POST` with the page, the sort and the filters in the body, such as `POST /api/scenarios/search`:

| Field | Effect |
| --- | --- |
| `page` | Page number, from `0`. Default `0` |
| `size` | Items per page. Default `20`, at most `1000` |
| `textSearch` | Free text matched on the searchable attributes |
| `sorts` | A list of `{"property": ..., "direction": "asc"}`; `asc` when the direction is left out |
| `filterGroup` | A filter group: see [Filters](/develop/apis/filters/) |

The answer is a page: the items in `content`, the total in `totalElements`, and `totalPages`, `number` and `size`.

:::example[List the Velvet Harbor scenarios of Grand Meridian Hotels]
For the weekly report to Hélène Marchetti, the CISO, a script of the validation team lists the scenarios of the Grand Meridian Hotels tenant that mention Velvet Harbor, by name. The tenant's identifier, read from its address, is in `GRAND_MERIDIAN_TENANT_ID`:

```bash
curl -s "$OPENAEV_URL/api/tenants/$GRAND_MERIDIAN_TENANT_ID/scenarios/search" \
  -H "Authorization: Bearer $OPENAEV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"page": 0, "size": 20, "textSearch": "Velvet Harbor",
       "sorts": [{"property": "scenario_name", "direction": "asc"}]}' \
  | jq '{total: .totalElements, scenarios: [.content[] | {scenario_name, scenario_severity, scenario_recurrence}]}'
```

The same script creates the scenario for the next replay. Only `scenario_name` is required; `scenario_severity` takes `low`, `medium`, `high` or `critical`:

```bash
curl -s "$OPENAEV_URL/api/tenants/$GRAND_MERIDIAN_TENANT_ID/scenarios" \
  -H "Authorization: Bearer $OPENAEV_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"scenario_name": "Velvet Harbor booking lure, May 2026",
       "scenario_description": "Replays the fake booking request of the European Hospitality Summit 2026 on the front desks.",
       "scenario_severity": "high"}' | jq '{scenario_id, scenario_name}'
```

The scenario appears in the tenant's list, owned by the user of the token, ready for its injects.
:::

### Read the errors of OpenAEV

| Code | Meaning |
| --- | --- |
| `400` | The input is invalid: a validation error lists the fields at fault, other errors carry a `message`, such as an archive past the import limits |
| `401` | No token, or an unknown one |
| `403` | The user lacks the capability or the grant, or does not belong to the tenant. A request that adds an existing account to a tenant, or changes a platform administrator, needs a platform administrator: otherwise, a user or player created with the email of an account outside the tenant gets `This account can only be added to this tenant or changed by a platform administrator.` |
| `404` | The resource does not exist, or the user cannot see it |
| `409` | The change conflicts with the stored data, or another request holds a lock on the resource. A duplicate that OpenAEV checks itself, such as a team name already used, gets `400` |
| `429` | The request went over a rate limit, opened one live stream too many, or sent an archive to import while every import slot was taken. Wait the number of seconds `Retry-After` gives, or a moment when it gives none, then send it again |

OpenAEV limits the rate of requests by default. A request with a valid token counts for its user, on each endpoint apart: 300 a second per user and per endpoint (`openaev.ratelimit.authenticated-rps`). A request without a valid user, such as a sign-in, counts for its client IP address: 10 a second across `/api`, `/login`, `/csrf`, `/oauth2`, `/saml2`, `/actuator` and `/xtm` (`openaev.ratelimit.default-rps`). A refused request gets `429` with the headers `RateLimit-Limit` (the requests allowed a second), `RateLimit-Remaining` and `RateLimit-Reset`, and `Retry-After`, both in seconds. A script that loops over many items, such as a bulk import, waits for `Retry-After` on a `429` instead of failing. The administrator sets the limits, or turns them off with `openaev.ratelimit.enabled`: see the [openaev.ratelimit block](/reference/openaev/configuration/#openaev-ratelimit) of the configuration reference.

OpenAEV also limits the live streams each user keeps open, `GET /api/stream` and `GET /api/tenants/{tenantId}/stream`: 50 on each OpenAEV node, across the user's tenants (`openaev.stream.max-per-principal`). Every open stream counts, even one that only receives pings. One stream more gets `429` with `Retry-After: 30`, without a body or the `RateLimit-*` headers. `openaev.ratelimit.enabled` does not turn this limit off. A script that follows the stream keeps one open for each tenant, closes it when it ends, and waits for `Retry-After` before it reconnects. See the [openaev.stream block](/reference/openaev/configuration/#openaev-stream) of the configuration reference.

OpenAEV imports at most 2 uploaded ZIP archives at once on each node, whoever sends them (`openaev.import.archive.max-concurrent-imports`). The limit covers these endpoints, and their variants under `/api/tenants/{tenantId}`:

- `POST /api/scenarios/import` and `POST /api/exercises/import`, for a scenario or a simulation.
- `POST /api/scenarios/{scenarioId}/injects/import`, `POST /api/exercises/{simulationId}/injects/import` and `POST /api/atomic-testings/import`, for injects.
- `POST /api/threat_arsenals/import`, for a payload or an action, and `POST /api/custom-dashboards/import`, for a dashboard.

One upload more gets `429` at once, with `Too many archive imports are running (at most 2 at once). Try again in a moment.` in `message`, and no `Retry-After`. An archive past the size or entry limits gets `400`, whose `message` names the limit, and nothing is imported. A script that imports several archives sends them one after the other, and sends one again a few seconds after a `429`. See the [openaev.import block](/reference/openaev/configuration/#openaev-import) of the configuration reference.

## Call the XTM One API

### Get an API key

In XTM One, open **My Profile** from the user menu, then the **API Keys** tab, and click **Create Key**. Keep **Platform API** in **Surfaces**, choose **Read-only** for a script that only reads, and an **Expiry**. Copy the key when it shows: it is never shown again. See [Set up your profile and API keys](/xtm-one/use/profile/#create-an-api-key).

::screenshot{id=xtm-one-profile-api-key alt="The top of the New API key dialog: the Name of the key, and its two Surfaces, Platform API for the REST API under /api/v1 and MCP endpoints, both on."}

A read-only key sends only `GET`, `HEAD` and `OPTIONS` requests: any other method is refused, even a `POST` that only searches. A key limited to agents reaches only the routes of those agents and their conversations. Its own **Requests per minute** and **Quota** count on top of the quotas of its user.

### Send a first request to XTM One

```bash
curl -s "$XTM_ONE_URL/api/v1/agents" \
  -H "Authorization: Bearer $XTM_ONE_API_KEY" | jq '.[] | {name, slug, enabled}'
```

The answer lists the agents the key's user can see: their own, those shared with them or their groups, and those of the company. The [XTM One API reference](/reference/xtm-one/api/) lists every route; your platform serves them with their fields at `/api/reference`, generated from the code of your version. To talk to an agent with an API key, create a conversation with `POST /api/v1/chat/conversations`, then send each message with `POST /api/v1/chat/conversations/{conversation_id}/messages`, which answers once the agent has replied. A message a script sends counts on the agentic quota of the key's user, whoever owns the agent: see [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against). The routes under `/api/v1/web/chat`, which stream the answer as server-sent events to the chat screen, take a signed-in session only and refuse an API key with `403`: see [XTM One chat API](/develop/apis/chat/).

### Read the platform configuration

`GET /api/v1/platform/config` answers without a key, for the sign-in page. From 1.261228.0, such a caller reads only what the sign-in page needs: the branding, the language, the license gate, the edition and the feature switches. `platform_version` is empty, the OpenCTI and OpenAEV entries of `integration_status` read `not_registered`, and `linked` is `false`. A script that reads the version or the connection status sends its API key, as the first request does. A key with the **Platform API** surface is enough, **Read-only** included, unless it is limited to agents: such a key is refused here, and a refused key counts as no key. `/api/health` and `/api/health/ready` need none: see [What the answers mean](/deploy/operate/health-probes/#what-the-answers-mean).

From 1.261230.0, the lists of integration types and events need a key too: `GET /api/v1/integrations/types` and `GET /api/v1/integrations/events`. Without a signed-in session or an API key, they answer `401`.

### Read the errors of XTM One

XTM One answers an error with a JSON body whose `detail` says why.

| Code | Meaning |
| --- | --- |
| `422` | The body or a parameter does not match the route's schema: `detail` lists each field at fault, with its location and the reason |
| `400` | XTM One read the value and refuses it, and `detail` says why |
| `401` | No key, or a revoked or expired one, or a deactivated user |
| `403` | The key does not cover this surface or method, the user lacks the permission, or AI may not run for an operation that needs it |
| `429` | The key or its user reached a rate limit or a quota |
| `503` | XTM One, or a service it needs, cannot complete the request for now, and `detail` says why |

From 1.261230.0, a change to CTEM cases refuses the fields it does not know with `422`, instead of ignoring them. That covers `PATCH /api/v1/ctem-cases/{case_id}` and `POST /api/v1/ctem-cases/bulk`: a script that sends an extra field fails until it drops it.

Creating a work item, `POST /api/v1/work-items`, tells a script whether to send it again. A `503` reads "the work item could not be stored (transient backend error); nothing was created, a retry is safe": the database connection failed before the item was saved. A value the database refuses gets `400`, whose `detail` says that nothing was created and that the same request is refused the same way. A refused reference names its field and value, such as an `owner_agent_id` that is no agent of this instance: take an agent's `id` from `GET /api/v1/agents`.

Answering a decision, `POST /api/v1/work-items/{work_item_id}/answer`, takes `ask_revision`: the `revision` of the `ask` that `GET /api/v1/work-items/{work_item_id}` returned, `0` when it carries none. `POST /api/v1/work-items/{work_item_id}/ask` takes it too, with the action `do`. When more was added to the decision since that read, the answer gets `409`. Its `detail` reads "this decision changed since you read it: more was added to it. Read it again, then answer", and nothing is applied. An answer that accepts a risk with no end date sends `no_end_date` set to `true`, never with `accepted_until`.

From 1.261230.0, an answer that would start or resume an agent gets `403` while AI may not run. That happens when AI is off on the platform or for the user's group, or without an Enterprise Edition license. `detail.code` reads `ai_disabled` or `license_required`. `GET /api/v1/work-items/{work_item_id}` tells it before you answer: `answer_blocked` gives the `code` and the `scope`, `platform` or `group`, and is `null` otherwise. An item no agent owns still takes the answer. So does a decision of a CTEM case, unless AI is off for the user's group: XTM One records the answer, and the case's agent applies it once AI is back.

## What's next

- [APIs and integration options](/develop/apis/), to choose between the APIs, the streams and the MCP servers.
- [MCP servers](/develop/apis/mcp/), to let an AI client call the modules.
- [Filters](/develop/apis/filters/), the filter group format of OpenAEV searches.
