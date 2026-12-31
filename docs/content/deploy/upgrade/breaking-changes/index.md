---
title: Breaking changes
description: The changes of OpenCTI, OpenAEV, XTM One and the XTM Docker deployment that need an action when you upgrade, per version, with the guide for each.
doc_type: reference
products:
  - suite
  - opencti
  - openaev
  - xtm-one
personas: [platform-engineer, developer]
owner: docs-platform
last_reviewed: 2026-12-31
migrated_from:
  - opencti:/deployment/breaking-changes/
  - openaev:/deployment/breaking-changes/
---

This page lists, per module and version, the changes that need an action when you upgrade: a setting to add, a script to update, a module to upgrade at the same time. Read the entries between your current version and the one you upgrade to, newest first, before you follow [Upgrade](/deploy/upgrade/).

::diagram{id=deploy-upgrade-breaking-changes}

A change is **deprecated** in the version that announces it, while the old behavior still works, and **changed** in the version where the old behavior stops.

## XTM Docker deployment

| Change | What to do |
| --- | --- |
| Generation 1 of xtm-docker, its first release, writes `XTM_STACK_GEN=1` in `.env`, and changes the data of the volumes and the keys of `.env`: S3 storage in the `rustfs` service with `S3_ACCESS_KEY` and `S3_SECRET_KEY`, PostgreSQL on the `pgdata` volume, a PostgreSQL role of its own for OpenAEV, one `XTM_ADMIN_EMAIL`, Elasticsearch 9. A stack of generation 0, whose `.env` has no `XTM_STACK_GEN`, does not start on them as it is | Run `upgrade/gen-0-to-1.sh` after `git pull` and before the first start: [Upgrade a stack of generation 0](/deploy/upgrade/#upgrade-a-stack-of-generation-0) |
| xtm-docker pins every image to the version it tests the stack with, instead of `latest`: `git pull` brings the new versions, and `docker compose up -d` downloads them | Upgrade with `git pull`, then `docker compose up -d --remove-orphans`. Images you pinned in `docker-compose.override.yml` stay on their version: [Stay on a version or an LTS line](/deploy/upgrade/#stay-on-a-version-or-an-lts-line) |
| `docker-compose.yml` includes one file per shared service, in `infra/`, and one per module, in `modules/`. A `git pull` over a changed `docker-compose.yml` refuses to merge | Move your changes to `docker-compose.override.yml` before you pull: [Stay on a version or an LTS line](/deploy/upgrade/#stay-on-a-version-or-an-lts-line) |
| Every module always starts, and XTM Composer always manages both OpenCTI and OpenAEV; only the optional OpenSandbox server of XTM One waits for its profile, `opensandbox`, now in `infra/opensandbox.yml`. A `COMPOSE_PROFILES` line that names modules, `XTM_COMPOSER_OPENCTI_ENABLE` or `XTM_COMPOSER_OPENAEV_ENABLE` left in `.env` does nothing | `upgrade/gen-0-to-1.sh` drops these lines from `.env`, and `COMPOSE_PROFILES=opensandbox` with them: add it again if you run the OpenSandbox server, as step 4 of [Upgrade a stack of generation 0](/deploy/upgrade/#upgrade-a-stack-of-generation-0) says |
| OpenAEV and XTM One share one PostgreSQL instance. A stack that still has the `pgsqldata` or `pgsqlxtmonedata` volume starts with empty OpenAEV and XTM One databases unless you move the data | Dump both databases before you pull the new version: [Move to the shared PostgreSQL instance](/deploy/upgrade/#move-to-the-shared-postgresql-instance) |
| OpenCRQ's OpenCTI and OpenAEV connectors feed the tenant `01a043da-ff47-72c2-aaa4-7da56d85c83e`, the identifier OpenCRQ gives the tenant it creates at its first start, unless `INITIAL_TENANT__ID` sets another one on the `opencrq` service. `OPENCRQ_TENANT_ID` no longer exists | For another tenant, set its connector variables in `docker-compose.override.yml`: [Connect the first tenant](/deploy/configure/opencrq/#connect-the-first-tenant) |
| OpenCTI no longer gets `XTM__OPENGRC_URL`, the former name of the OpenCRQ URL. OpenCTI 7.261119.0 and earlier read only that name; later releases read `XTM__OPENCRQ_URL`, which xtm-docker sets, and fall back to the former name | With such a release, set it in `docker-compose.override.yml`: [Link OpenCRQ to OpenCTI and OpenAEV](/deploy/configure/connect-modules/#link-opencrq-to-opencti-and-openaev) |

## OpenCTI

:::only{opencti=">=7.261207"}
| Change | Deprecated in | Changed in |
| --- | --- | --- |
| [JSON mapper formulas off by default](#opencti-7-261229-0) | | 7.261229.0 |
| [Python 3.11 for pycti and the connectors](#opencti-7-261224-0) | | 7.261224.0 |
| [Public collections without a public user](#opencti-7-261207-0) | 7.261207.0 | |
| [Proxies trusted only when listed](#opencti-7-261207-0) | 7.261207.0 | 7.261207.0, with `app:http:secure_by_default` on |
| [Templates refuse HTML comment markers in their code](#opencti-7-261204-0) | | 7.261204.0 |
| [Removal of the filter script](#opencti-7-260401-0) | | 7.260401.0 |
| [SSO in the Enterprise Edition, configured in the UI](/deploy/upgrade/breaking-changes/opencti/7-260224-sso-migration/) | | 7.260224.0 |
| [Encryption key, tokens, XTM Composer and OpenAEV versions](#opencti-7-260224-0) | | 7.260224.0 |
| [Metrics renamed in client-python](/deploy/upgrade/breaking-changes/opencti/6-8-client-python-metrics/) | | 6.8 |
| [Scenario generation placeholders](/deploy/upgrade/breaking-changes/opencti/6-5-scenario-generation/) | 6.5 | 6.8 |
| [Promote to indicator](/deploy/upgrade/breaking-changes/opencti/6-2-promote-to-indicator/) | 6.2 | 6.8 |
| [Stream connectors data import](/deploy/upgrade/breaking-changes/opencti/6-3-stream-connectors/) | 6.3 | 6.6 |
| [Functions allowed in webhook templates](#opencti-6-4-11) | | 6.4.11 |
| [SAML authentication](/deploy/upgrade/breaking-changes/opencti/6-2-saml-authentication/) | | 6.2 |
| [New filter API](/deploy/upgrade/breaking-changes/opencti/5-12-filters/) | | 5.12 |
:::

:::only{opencti="<7.261207"}
| Change | Deprecated in | Changed in |
| --- | --- | --- |
| [Templates refuse HTML comment markers in their code](#opencti-7-261204-0) | | 7.261204.0 |
| [Removal of the filter script](#opencti-7-260401-0) | | 7.260401.0 |
| [SSO in the Enterprise Edition, configured in the UI](/deploy/upgrade/breaking-changes/opencti/7-260224-sso-migration/) | | 7.260224.0 |
| [Encryption key, tokens, XTM Composer and OpenAEV versions](#opencti-7-260224-0) | | 7.260224.0 |
| [Metrics renamed in client-python](/deploy/upgrade/breaking-changes/opencti/6-8-client-python-metrics/) | | 6.8 |
| [Scenario generation placeholders](/deploy/upgrade/breaking-changes/opencti/6-5-scenario-generation/) | 6.5 | 6.8 |
| [Promote to indicator](/deploy/upgrade/breaking-changes/opencti/6-2-promote-to-indicator/) | 6.2 | 6.8 |
| [Stream connectors data import](/deploy/upgrade/breaking-changes/opencti/6-3-stream-connectors/) | 6.3 | 6.6 |
| [Functions allowed in webhook templates](#opencti-6-4-11) | | 6.4.11 |
| [SAML authentication](/deploy/upgrade/breaking-changes/opencti/6-2-saml-authentication/) | | 6.2 |
| [New filter API](/deploy/upgrade/breaking-changes/opencti/5-12-filters/) | | 5.12 |
:::

:::only{opencti=">=7.261229"}
### OpenCTI 7.261229.0

**JSON mapper formulas off by default.** No migration. A JSON mapper written outside the form, in an exported file or through the API, can compute its variables and its complex attributes with formulas: JavaScript expressions that OpenCTI evaluates on its server. `json_mapper:enable_formulas` (`JSON_MAPPER__ENABLE_FORMULAS`) now allows them, and is `false` by default; xtm-docker does not set it. While it is `false`, OpenCTI refuses a mapper that has variables, with `JSON mapper variables are disabled. Use simple paths instead.`, and a mapper that has a complex attribute, with `Complex JSON mapper attributes are disabled. Use simple paths or references instead.` After the upgrade, a mapper saved with formulas:

- Shows as not valid in the list of mappers, and its test fails.
- Cannot be edited, even to rename it. Its export still downloads, but OpenCTI refuses to import that file, or a JSON feed that embeds the mapper or reuses its name.
- Makes the JSON feeds that use it fail at each run. OpenCTI logs `[OPENCTI-MODULE] INGESTION - Json ingestion execution` at `warn` level, and the **Logs** tab of the feed shows `Feed execution failed` with the error of the mapper. The feed imports nothing until you fix the mapper or turn formulas on.

Before you upgrade, export your JSON mappers and look for formulas: a `variables` list that is not empty, or an attribute with `"mode": "complex"` or a `complex_path`. Rewrite each such mapper with simple paths and references, and point its feeds to the new one. If your feeds need the formulas, turn them on, on the `opencti` service:

```yaml
services:
  opencti:
    environment:
      - JSON_MAPPER__ENABLE_FORMULAS=true
```

See [JSON mapper formulas](/deploy/operate/harden/#json-mapper-formulas) and [Map JSON APIs to knowledge](/opencti/configure/mappers/json/).

### OpenCTI 7.261224.0

**Python 3.11 for pycti and the connectors.** pycti, the Python client of OpenCTI, now needs Python 3.11 or later: `pip` no longer installs it on Python 3.10 or earlier. The connectors you run with Python, outside Docker, and your scripts that use pycti need it too. Before you upgrade, check the Python of their hosts with `python3 --version`. See [Run it with Python](/deploy/integrations/manual/#run-it-with-python).
:::

:::only{opencti=">=7.261207"}
### OpenCTI 7.261207.0

**Public collections without a public user.** No migration. A public CSV feed, TAXII collection or live stream is read with the rights of its public user. A collection made public before that setting existed may have none: OpenCTI still serves it with full access to the platform data, ignoring markings and organizations, and an upcoming version refuses it by default. At each start, OpenCTI logs `[OPENCTI] Some public collections have no public user`, then one `[OPENCTI] Public collection without public user` line for each, with its type, ID and name. These warnings need `APP__APP_LOGS__LOGS_LEVEL=warn` at least: xtm-docker sets `error`, which hides them. Choose a user for each collection, then set `APP__DATA_SHARING__SECURE_BY_DEFAULT=true` to refuse the ones left without a user now, with `The public <type> <id> has no public user: an administrator must configure one to serve it`. See [Public collections without a public user](/deploy/operate/harden/#public-collections-without-a-public-user).

The same release changes the edits of these collections through the API:

- An edit that clears the user of a collection that is public is refused, with `A user must be configured when the feed is public`, or the same message for a Taxii collection or a stream collection. Before, only an edit that made a collection public without a user was refused.
- An edit of a TAXII collection or a live stream that sets its public switch, or its public user, twice in one input list is refused, with `<key> can only be set once per edit`, such as `taxii_public_user_id can only be set once per edit`.

**Proxies trusted only when listed.** OpenCTI takes the client address from `X-Forwarded-For`, and the protocol and host from `X-Forwarded-Proto` and `X-Forwarded-Host`, only from a proxy it trusts. `app:http:trust_only_listed_proxies` (`APP__HTTP__TRUST_ONLY_LISTED_PROXIES`) decides which ones:

| Value | Proxies trusted |
| --- | --- |
| `false` | Loopback, every link-local and private address, and `trust_proxy_addresses`, as before |
| `true` | Loopback and `trust_proxy_addresses` only |

Its default is the value of `app:http:secure_by_default`, `false` unless you set it; xtm-docker sets neither key. While it is `false`, OpenCTI logs a warning at each start, and an upcoming version turns it on by default. It also logs `[HTTP] An address that is not listed in trust_proxy_addresses sets the client IP address, protocol or host` for each unlisted link-local or private address whose headers it uses, with that address in `proxy_address`: each address at most once an hour, and at most 1,000 addresses an hour.

A platform that already sets `APP__HTTP__SECURE_BY_DEFAULT=true` trusts only the listed proxies after the upgrade. A reverse proxy on a private address that `TRUST_PROXY_ADDRESSES` does not list then becomes the client address of every request: in the rate limiting, the IP access allow list and the activity logs. Before you upgrade, list your reverse proxies in `TRUST_PROXY_ADDRESSES`, which now also takes a comma-separated list, such as `10.20.0.5,10.20.1.0/24`. To keep the old trust until then, set `APP__HTTP__TRUST_ONLY_LISTED_PROXIES=false`. An entry that is not an IP address, a CIDR range, `loopback`, `linklocal` or `uniquelocal` stops OpenCTI at start, with `[OPENCTI] Trusted proxies configuration is invalid`. See [Trust only your reverse proxies](/deploy/operate/harden/#trust-only-your-reverse-proxies).
:::

### OpenCTI 7.261204.0

**Templates refuse HTML comment markers in their code.** No migration. OpenCTI runs the templates of the email and webhook notifiers, the email templates and the formulas of JSON mappers in a sandbox. Inside a template tag, such as `<% %>` or `<%= %>`, `<!--` and `-->` are now refused, in a string too, or in an expression such as `count-->0`. Only a JavaScript comment, or a `<%# %>` comment tag, may still hold them. The render fails with `HTML comment markers (<!-- and -->) are not allowed inside template tags`, and the notification is not sent. An HTML comment in the text of a template, outside its tags, still works. Before you upgrade, search your templates for these markers inside tags. Build such a string from two parts, such as `'<!' + '--'`.

:::only{opencti=">=7.261229"}
A JavaScript block comment can open in one template tag and close in a later one, such as `<% /* %>` and `<% */ %>` around a part of the template: as in EJS, that part is then not rendered. A block comment that no tag closes fails with `Invalid javascript`.
:::

:::only{opencti="<7.261229"}
A JavaScript block comment opened in one template tag and closed in another fails with `Invalid javascript`. Close each block comment in the tag that opens it.
:::

### OpenCTI 7.260401.0

**Removal of the filter script.** The GraphQL API refuses the filter script option by default, for security. A script that uses it gets the error `Filter script is not allowed`. To allow it again, at your own risk, set `elasticsearch:unsecure_script_filter_enabled` to `true`: `ELASTICSEARCH__UNSECURE_SCRIPT_FILTER_ENABLED=true` as an environment variable.

### OpenCTI 7.260224.0

**SSO needs the Enterprise Edition and moves to the UI.** A Community Edition platform can no longer sign in with an SSO configured in the configuration file. Local authentication, with password policies and two-factor authentication, stays available. OpenCTI converts the authentications of the configuration file into authentications managed in the UI. See [SSO migration from environment variables to UI](/deploy/upgrade/breaking-changes/opencti/7-260224-sso-migration/).

**OpenAEV and XTM Composer versions.** OpenCTI 7.260224.0 needs OpenAEV 2.2 or later and XTM Composer 2 or later. XTM Composer 2 supports the new token management and the JSON Web Token (JWT) authentication of OpenCTI 7. See the [compatibility matrix](/deploy/upgrade/compatibility/).

**An encryption key is mandatory.** Set `app:encryption_key` to a random key of at least 32 bytes, encoded in base64, and keep it secret. Generate one with `openssl rand -base64 32` and set it as `APP__ENCRYPTION_KEY`. xtm-docker sets it from `OPENCTI_ENCRYPTION_KEY` in `.env`.

**Tokens.** Each user can have several API tokens, stored hashed (HMAC), with expiration and usage tracking. The platform signs JSON Web Tokens with an Ed25519 key it derives from the encryption key. The workers send them to the connectors that listen over HTTP, which check them with the keys they get when they register. Connectors still call the platform with an API token. OpenCTI migrates the existing tokens; after the migration, a user can no longer read their token back. Update the scripts that read or renew tokens:

| Before | Now |
| --- | --- |
| GraphQL `User.api_token` (`String!`) | `User.api_tokens` (`[ApiToken!]!`) |
| GraphQL `MeUser.api_token` | `MeUser.api_tokens` |
| GraphQL `meTokenRenew` and `UserEditMutations.tokenRenew` | Removed |
| Python client `user.me()` and its `api_token` | `user.read()` or `user.list()` with `include_tokens=True`, whose `api_tokens` give the ID and name of each token |
| Python client `token_renew()` | `create_token()` and `remove_token()` |

**Python 3.9.** Python 3.9 is no longer supported. Review the scripts that still run with it.

### OpenCTI 6.4.11

**Functions allowed in webhook templates.** A webhook template can only use the functions of an allowed list. In 6.4.11, OpenCTI refused to save a template that used another function. In the versions this documentation describes, templates run in a sandbox whose list is fixed: the standard JavaScript objects and functions, such as `Date`, `JSON`, `Math`, `String`, `Array`, `parseInt` and `encodeURIComponent`. The `APP__NOTIFIER_AUTHORIZED_FUNCTIONS` setting of 6.4.11 no longer exists: remove it from your configuration. A template is now saved as written, and the sandbox checks it when it renders: a template that uses another name fails with `Forbidden variable access`. Click **Test** before you save. See [Write a template](/opencti/configure/notifiers/#write-a-template).

## OpenAEV

| Change | Deprecated in | Changed in |
| --- | --- | --- |
| [Archive imports limited](#openaev-3-261230-0) | | 3.261230.0 |
| [Logging expectations out of preview, added to manual payloads](#openaev-3-261230-0) | | 3.261230.0 |
| [`GET /api/exercises` returns no scores](#openaev-3-261230-0) | | 3.261230.0 |
| [AI target tokens replaced by credentials](#openaev-3-261221-0) | | 3.261221.0 |
| [Existing accounts added to a tenant by a platform administrator only](#openaev-3-261221-0) | | 3.261221.0 |
| [Document route `agent-file` removed](#openaev-3-261221-0) | | 3.261221.0 |
| [Live streams limited per account](#openaev-3-261221-0) | | 3.261221.0 |
| [XTM Hub collector on by default](#openaev-3-261221-0) | | 3.261221.0 |
| [Catalog out of preview, its flag ignored](#openaev-3-261221-0) | | 3.261221.0 |
| [Rate limiting on by default](#openaev-3-261216-0) | | 3.261216.0 |
| [S3 settings renamed `openaev.s3`](#openaev-3-261216-0) | 3.261216.0 | |
| [Graph and news feed always on, their flags ignored](#openaev-3-261210-0) | | 3.261210.0 |
| [SMTP calls time out](#openaev-3-261210-0) | | 3.261210.0 |
| [Atomic testings refuse the contracts not made for them](#openaev-3-261210-0) | | 3.261210.0 |
| [Database connections released after 20 minutes stuck](#openaev-3-261204-0) | | 3.261204.0 |
| [SSO return address on the platform's origin only](#openaev-3-261204-0) | | 3.261204.0 |
| [Administrators moved to admin groups, signed out once](#openaev-3-261201-0) | | 3.261201.0 |
| [Technical expectations expire after 1 hour](#openaev-3-261201-0) | | 3.261201.0 |
| [`openaev.tenant.active-tables` removed](#openaev-3-261201-0) | | 3.261201.0 |
| [One tenant for the agent installer and the user reads of the API](#openaev-3-261201-0) | | 3.261201.0 |
| [CSRF token enforcement](/deploy/upgrade/breaking-changes/openaev/2-3-4-csrf-token-enforcement/) | | 2.3.4 |
| [Scenario generation from OpenCTI security coverage](/deploy/upgrade/breaking-changes/openaev/2-2-0-security-coverage/) | | 2.2.0, fixed in 2.2.1 |
| [Password encryption](/deploy/upgrade/breaking-changes/openaev/2-1-0-password-encryption/) | | 2.1.0 |
| [OpenAEV renaming](/deploy/upgrade/breaking-changes/openaev/2-0-0-openaev-renaming/) | OpenBAS 1.18.20 | 2.0.0 |

- **2.3.4**: `POST`, `PUT`, `PATCH` and `DELETE` calls to the API must carry a Cross-Site Request Forgery (CSRF) token, unless they authenticate with an `Authorization: Bearer` header and send no cookie. Upgrade the collectors, injectors, OpenAEV agents and custom integrations together with the platform.
- **2.2.0**: OpenAEV 2.2.0 works only with OpenCTI 7, and OpenCTI 7 only with OpenAEV 2.2.0 or later. OpenAEV 2.2.1 works with older OpenCTI versions again.
- **2.1.0**: two settings become mandatory, `openaev.admin.encryption_key` and `openaev.admin.encryption_salt`, to encrypt the secrets of the integrations stored in the database.
- **2.0.0**: OpenBAS becomes OpenAEV. Images, configuration variables, the default bucket, queues and indices are renamed.

### OpenAEV 3.261230.0

**Archive imports limited.** No migration. OpenAEV now limits the ZIP archives it imports, and the uploads it imports at once. Before, only the 5 GB limit of every upload applied. The limits cover the upload of a scenario, a simulation, injects, a payload, an action of the threat arsenal or a custom dashboard. They also cover the archives OpenAEV imports itself, from the catalog and the starter pack. xtm-docker sets none of the four keys, so these defaults apply:

| Key | Default | What it limits |
| --- | --- | --- |
| `openaev.import.archive.max-entry-size` | `20MB` | One file of the archive, once expanded |
| `openaev.import.archive.max-total-size` | `100MB` | All the files of the archive, once expanded. The archive file may hold this size, plus 1 KB for each allowed entry and 1 MB: about 111 MB by default |
| `openaev.import.archive.max-entries` | `10000` | Entries of the archive, folders included |
| `openaev.import.archive.max-concurrent-imports` | `2` | Uploads each OpenAEV node imports at once. The archives of the catalog and the starter pack take no slot |

Each key must be at least 1, else OpenAEV does not start. An archive past a limit gets `400`, and nothing is imported: its `message` names the limit, such as `The archive expands to more than 104857600 bytes`. An upload while every slot is taken gets `429` at once, with `Too many archive imports are running (at most 2 at once). Try again in a moment.`, and no `Retry-After`. `openaev.ratelimit.enabled` does not turn this limit off. With lower limits, a starter pack file past them is skipped when a tenant installs the pack, and is not imported later.

Before you upgrade, check the size of the exports your teams and scripts import, such as scenarios with large documents. To import larger ones, raise the limits on the `openaev` service, and give it the memory to hold them:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_IMPORT_ARCHIVE_MAX-TOTAL-SIZE=250MB
```

A script that imports many archives sends them one after the other, and sends one again a moment after a `429`. See [Archive imports in OpenAEV](/deploy/operate/harden/#archive-imports-in-openaev) and the [openaev.import block](/reference/openaev/configuration/#openaev-import) of the configuration reference.

**Logging expectations out of preview, added to manual payloads.** The Logging expectation no longer waits for the `LOGGING_EXPECTATION` preview flag. At its first start, OpenAEV runs the migration `V20261119_Add_logging_expectation_to_manual_payloads` in each tenant, unless it already ran in 3.261221.0 with the flag on:

- Each payload created by hand that expects Detection or Prevention, without Logging, gets Logging, with the security platforms of its Detection. Every version of the payload changes in place, without a new version number.
- The injects and the steps of the chaining logic maps that use such a payload, and expect Detection or Prevention, get its Logging expectation, with a score of 100. Those of finished or canceled simulations keep theirs.

Past results do not change. The payloads that collectors import and the contracts of external injectors are left out: they get Logging when their collector or injector adds it. A tenant without a payload injector is skipped, and the migration runs for it again at the next start. OpenAEV logs `Added Logging to` with the counts of each tenant, at `info` level, which the `error` level of `io.openaev` hides.

An inject creates a Logging expectation only when a collector of its tenant declares that it answers Logging. Without such a collector, the results of the simulations do not change. With one, they get a **Logging** result beside Prevention and Detection. After the upgrade, remove Logging from the payloads and injects where you do not want it. `LOGGING_EXPECTATION` left in `openaev.enabled-dev-features` (`OPENAEV_ENABLED-DEV-FEATURES`) does nothing. OpenAEV logs `Ignoring unknown feature flag in openaev.enabled-dev-features:` with the name, at `warn` level, which the `error` level of `io.openaev` hides: remove it from the variable. See [Expectations](/openaev/use/expectations/).

**`GET /api/exercises` returns no scores.** No migration. The list of simulations, `GET /api/exercises` and `GET /api/tenants/{tenantId}/exercises`, no longer computes their scores: `exercise_global_score` is always an empty list. The interface does not read the scores from it. Before you upgrade, move the scripts that read them there to `POST /api/exercises/search`, whose items carry `exercise_global_score`. `POST /api/exercises/global-scores` returns them for the simulations whose IDs you send in `exercise_ids`. See [Script OpenAEV and XTM One with their REST APIs](/develop/apis/rest/#search-and-page-through-results).

### OpenAEV 3.261221.0

**AI target tokens replaced by credentials.** The migration `V6_20261217100000000` adds a credential reference to the AI targets and drops the column of their API tokens. It does not move the tokens: an AI target that had one has no authentication after the upgrade. The migration `V6_20261217100100000` also removes `target_token` from the content of the injects. Before you upgrade, note the targets that have a token, and where to find each token. After the upgrade, create a credential for each token, of type `API` with the `API_TOKEN` authentication method, in the **Credentials** menu. Then choose it in **API token credential** on the target. The users who see that field need **Access credentials**. Update the scripts that write the AI targets, under `/api/ai_targets` and `/api/tenants/{tenantId}/ai_targets`:

- `ai_target_credential` takes the ID of the credential. Another type of credential gets `400` with `An AI target needs an API token credential`.
- A caller who cannot read the credential gets `403` with `The caller may not use this credential`.
- `ai_target_token` is refused with `400` and `ai_target_token was removed: use ai_target_credential`.

**Existing accounts added to a tenant by a platform administrator only.** No migration. When a request creates a user or a player of a tenant with the email of an existing account, OpenAEV now attaches that account only for a platform administrator. A platform administrator holds the administrator flag, or **Bypass (user has all rights)** in a group of the platform. Before, any caller with the right to create players attached the account. Another caller gets `403` with `This account can only be added to this tenant or changed by a platform administrator.` in two cases:

- The account is not a member of the tenant yet.
- The account is a platform administrator.

The same applies to the creation and the upsert of players through the API. An upsert of a player who is already a member, and not a platform administrator, still works. The import of a scenario or a simulation file skips such players, and logs `Import skips the user entry` with its ID, at `info` level. The update and the deletion of a platform administrator, as a user or as a player, also need a platform administrator now, else they get `403`. Before you upgrade, run with a platform administrator's account the scripts and imports that add the same people to several tenants.

**Document route `agent-file` removed.** No migration. `GET /api/tenants/{tenantId}/documents/{documentId}/agent-file` no longer exists. It was a temporary route that let a service account's token read the file of a document, for the implants. To read the document of an inject, call `POST /api/tenants/{tenantId}/injects/{injectId}/attachment/document`, with the document's ID in `attachment_id` and the authorization code of the inject in `authorisation`. Before you upgrade, move the scripts and integrations that call the former route to this one.

**Live streams limited per account.** No migration. OpenAEV now limits the live streams an account keeps open, under `/api/stream` and `/api/tenants/{tenantId}/stream`. An account holds at most 50 streams on each OpenAEV node, across its tenants, and every open stream counts. One stream more gets `429` with `Retry-After: 30`, without the `RateLimit-*` headers and without a body. The interface then shows `Too many live update connections are open for this account. Live updates will resume automatically.`, and tries again after 30 seconds. A browser normally keeps one stream for each tenant, shared by its tabs. A browser that cannot share it between tabs opens one for each tab. Two keys set the limits, and each must be at least 1, else OpenAEV does not start:

| Key | Default | What it does |
| --- | --- | --- |
| `openaev.stream.max-per-principal` | `50` | Open streams of one account on one node |
| `openaev.stream.buffer-size` | `1000` | Events queued for one stream. Past that, OpenAEV closes the stream, and the client reconnects and reloads its data |

Before you upgrade, give its own account to each person or script that shares one, or raise the limit on the `openaev` service:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_STREAM_MAX-PER-PRINCIPAL=100
```

`openaev.ratelimit.enabled` does not turn this limit off. See [OpenAEV refuses requests with HTTP 429](/deploy/operate/troubleshoot/#openaev-refuses-requests-with-http-429) and the [openaev.stream block](/reference/openaev/configuration/#openaev-stream) of the configuration reference.

**XTM Hub collector on by default.** No migration. The `application.properties` that OpenAEV ships now sets `openaev.xtm.hub.collector.enable` to `true`. xtm-docker does not set it, so the collector runs after the upgrade, every hour:

- It checks that XTM Hub still knows each registered tenant. A tenant that XTM Hub no longer knows loses its registration, and OpenAEV logs `Platform was not found on XTM Hub for tenant` at `warn` level. With `openaev.xtm.hub.connectivity-email-enable` on, its default, the administrators get an email once the connection has been lost for more than 24 hours.
- It reads the news feed of XTM Hub for the registered tenants, then deletes the news feed items older than 180 days, except the blog posts.

Without a registered tenant, it reads no news feed, but still deletes the old items. It then logs `No tenant is registered on XTM Hub, the news feed items are not consumed` at `info` level. The `error` level of `io.openaev` hides its `warn` and `info` lines, unless you raise it: see [Raise the log level](/deploy/operate/troubleshoot/#raise-the-log-level). To keep it off, set it on the `openaev` service:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_XTM_HUB_COLLECTOR_ENABLE=false
```

`openaev.xtm.hub.collector.news-feed-cleanup-interval-value` and `-unit` set the age of the deleted items, 180 days by default. An invalid value keeps 180 days, with a warning. See the [openaev.xtm block](/reference/openaev/configuration/#openaev-xtm) of the configuration reference.

**Catalog out of preview, its flag ignored.** No migration. The catalog of OpenAEV no longer waits for the `CATALOG` preview flag: its synchronization, installation, settings, versions and revocation always run. `CATALOG` left in `openaev.enabled-dev-features` (`OPENAEV_ENABLED-DEV-FEATURES`) does nothing. OpenAEV logs `Ignoring unknown feature flag in openaev.enabled-dev-features:` with the name, at `warn` level, which the `error` level of `io.openaev` hides: remove it from the variable. Each catalog release the scenarios collector brings now installs, in each tenant, the newer versions of its installed payloads, whatever its switches. Two **Auto-install** switches add the rest, both on by default. The one of the **Available** tab of the **Threat Arsenal** menu installs the payloads the tenant never installed. The one of the **Available** tab of the **Scenarios** menu installs the scenarios it never installed, with their payloads. Before you upgrade, turn off the switch of **Scenarios** in the tenants that must not receive these scenarios: the users with **Manage tenant settings** see it.

The same release no longer stops the initialization of a tenant's integrations when the upload of a catalog logo to the S3 storage fails. OpenAEV still checks its bucket at start, and does not start while the S3 storage does not answer: see [The stack does not start](/deploy/operate/troubleshoot/#the-stack-does-not-start).

### OpenAEV 3.261216.0

**Rate limiting on by default.** No migration. OpenAEV now limits the requests of each client by default: `openaev.ratelimit.enabled` (`OPENAEV_RATELIMIT_ENABLED`) defaults to `true`, and no preview flag is needed. Before, the limit applied only with this key and a preview flag both on. xtm-docker sets no `openaev.ratelimit` key, so these defaults apply:

| Requests | Limit | Key |
| --- | --- | --- |
| Without a session or a token, to a path that starts with `/api`, `/login`, `/csrf`, `/oauth2`, `/saml2`, `/actuator` or `/xtm` | 10 a second for each client IP address | `openaev.ratelimit.default-rps` |
| Of a signed-in user or of a token, to any operation of the API | 300 a second for each user and each operation | `openaev.ratelimit.authenticated-rps` |

The requests without a session or a token count against the second limit too, all together as one user: whatever their address, they share 300 a second for each operation, such as the one that loads the landing page of a phishing campaign.

A refused request gets `429 Too Many Requests`, with `RateLimit-Limit`, `RateLimit-Remaining`, and the seconds to wait in `RateLimit-Reset` and, new in this release, `Retry-After`. Each OpenAEV node counts in its own memory, with at most 100,000 counters, one for each client address or for each user and operation: past that, it drops the counters it estimates least used, and a dropped counter starts again with its full allowance.

Before you upgrade, check the clients that send many requests:

- The clients that share the token of one account share its 300 requests a second for each operation. Raise `OPENAEV_RATELIMIT_AUTHENTICATED-RPS` when a script or an integration needs more.
- OpenAEV takes the client address from `X-Forwarded-For`, then from other proxy headers, then from the connection. A reverse proxy that sends none of these headers puts all the clients that are not signed in behind one address, which shares the 10 requests a second: make it send `X-Forwarded-For`.
- The players of a simulation and the targets of a phishing campaign open their pages without a session: behind one public address, such as the one of a company network, they share its 10 requests a second. Raise `OPENAEV_RATELIMIT_DEFAULT-RPS` before a large exercise.
- To leave the limit to a proxy in front of OpenAEV, set `OPENAEV_RATELIMIT_ENABLED=false`.

```yaml
services:
  openaev:
    environment:
      - OPENAEV_RATELIMIT_AUTHENTICATED-RPS=600
```

`RATE_LIMITING` left in `openaev.enabled-dev-features` (`OPENAEV_ENABLED-DEV-FEATURES`) does nothing, and neither does `CREDENTIAL_ASSET`: the credentials are out of preview too, and the users whose role grants **Access credentials** see the **Credentials** menu. OpenAEV logs `Ignoring unknown feature flag in openaev.enabled-dev-features:` with each name, at `warn` level, which the `error` level of `io.openaev` hides: remove both names from the variable. See the [openaev.ratelimit block](/reference/openaev/configuration/#openaev-ratelimit) of the configuration reference.

**S3 settings renamed `openaev.s3`.** No migration. The settings of OpenAEV's S3 storage move from `minio` to `openaev.s3`: `endpoint`, `port`, `bucket`, `access-key`, `access-secret` and `secure`, with their environment variables, such as `OPENAEV_S3_ENDPOINT` for `MINIO_ENDPOINT`. Their defaults stay `localhost`, `9000`, `openaev`, the placeholders `<key>` and `<secret>`, which you must replace, and `false`. OpenAEV still reads the former names. For each setting, the source of highest priority that sets either name wins: the command line, then the environment variables, then your configuration files, then the `application.properties` packaged in OpenAEV. Within one source, the `openaev.s3` name wins.

At each start, OpenAEV lists the names that matter at `warn` level. The shipped `application.properties` lets these lines through even with `io.openaev` at `error`:

| Log line, followed by the names | What it means |
| --- | --- |
| `[S3] The minio configuration section is deprecated, rename it to openaev.s3:` | OpenAEV reads these settings from their former names |
| `[S3] Former minio configuration ignored, the openaev.s3 name is set:` | These former names are set, but an `openaev.s3` name of the same source or of a higher one wins |
| `[S3] openaev.s3 configuration ignored, a minio name of higher priority is set:` | These `openaev.s3` names are set, but a former name in a source of higher priority wins, such as `MINIO_ENDPOINT` in the environment over `openaev.s3.endpoint` in a configuration file |

xtm-docker still sets `MINIO_ENDPOINT`, `MINIO_ACCESS-KEY` and `MINIO_ACCESS-SECRET` on the `openaev` service. They keep working, and OpenAEV logs the first line, with `[minio.endpoint, minio.access-key, minio.access-secret]`: nothing to do there. An `OPENAEV_S3_*` variable you add in `docker-compose.override.yml` wins over its `MINIO_*` name, and OpenAEV logs the second line. On another deployment, rename the variables and the keys of your configuration files to silence the warning. See [S3 object storage](/deploy/configure/shared-services/#s3-object-storage) and the [openaev.s3 block](/reference/openaev/configuration/#openaev-s3) of the configuration reference.

### OpenAEV 3.261210.0

**Graph and news feed always on, their flags ignored.** No migration. The exploration graph and the XTM Hub news feed no longer wait for a preview flag: every user sees the **News feed** button of the top bar, users with **Access assets** see the **Graph** entry of the left menu, and nothing turns them off. `EXPLORATION_GRAPH` or `XTM_HUB_NEWS_FEED` left in `openaev.enabled-dev-features` (`OPENAEV_ENABLED-DEV-FEATURES`) does nothing, and the instance still starts. OpenAEV logs `Ignoring unknown feature flag in openaev.enabled-dev-features:` with the name, once per name after each start, at `warn` level: the `error` level the shipped `application.properties` sets for `io.openaev` hides it, unless you set `LOGGING_LEVEL_IO_OPENAEV=warn`. Remove the two names from the variable. See [Raise the log level](/deploy/operate/troubleshoot/#raise-the-log-level).

**SMTP calls time out.** No migration. The `application.properties` that OpenAEV ships now bounds the calls to the SMTP server: 5 seconds to connect (`spring.mail.properties.mail.smtp.connectiontimeout`, `5000` milliseconds) and 60 seconds for each read of its answer (`spring.mail.properties.mail.smtp.timeout`, `60000` milliseconds). Before, a call to a server that did not answer waited for the timeout of the operating system, about 2 minutes. xtm-docker sets neither key, so these defaults apply. An email sent through a server slower than these bounds now fails: raise them, in milliseconds, on the `openaev` service:

```yaml
services:
  openaev:
    environment:
      - SPRING_MAIL_PROPERTIES_MAIL_SMTP_CONNECTIONTIMEOUT=15000
      - SPRING_MAIL_PROPERTIES_MAIL_SMTP_TIMEOUT=120000
```

The check of the SMTP server no longer runs while the platform starts: it runs right after, then every 10 seconds, so an unreachable server no longer delays the API. See the [spring.mail block](/reference/openaev/configuration/#spring-mail) of the configuration reference.

**Atomic testings refuse the contracts not made for them.** No migration. An injector contract carries whether it can be used for an atomic testing. Creating, updating or launching an atomic testing with a contract that cannot now answers `400`, with `This injector contract cannot be used for an atomic testing`. An atomic testing created before the upgrade with such a contract, such as through the API, can no longer be launched: use that contract in a scenario or a simulation instead.

### OpenAEV 3.261204.0

**Database connections released after 20 minutes stuck.** No migration. The `application.properties` that OpenAEV ships now passes three properties to the PostgreSQL driver for the connections of the platform's pool:

| Property | Value | Effect |
| --- | --- | --- |
| `options` | `-c idle_in_transaction_session_timeout=20min` | PostgreSQL ends a transaction that stays open more than 20 minutes without sending a statement, and releases its locks. The code that held it gets an error at its next statement |
| `socketTimeout` | `1200` | A statement that waits more than 1,200 seconds, 20 minutes, for the answer of PostgreSQL fails, instead of holding its connection until the platform restarts |
| `tcpKeepAlive` | `true` | Keepalive probes detect a connection the network dropped |

A parameter set in `spring.datasource.url` wins over these properties. The migrations of an upgrade run on their own connection, from `spring.flyway.url`, which takes the same URL by default but not these properties. To give the platform's statements more time, add `socketTimeout` to `SPRING_DATASOURCE_URL`, and give the migrations the URL without it, so that a long migration is not cut:

```yaml
services:
  openaev:
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://pgsql:5432/openaev?socketTimeout=3600
      - SPRING_FLYWAY_URL=jdbc:postgresql://pgsql:5432/openaev
```

See the [spring.datasource block](/reference/openaev/configuration/#spring-datasource) of the configuration reference.

The same release bounds the outgoing HTTP calls that go through the platform's shared HTTP client, such as the calls to XTM One, OpenCTI, XTM Hub or Caldera. A call that sets no timeout of its own gets 10 seconds to connect, with the TLS handshake, and 5 minutes for each read of the answer. These bounds are not configurable.

**SSO return address on the platform's origin only.** No migration. After a sign-in through OpenID Connect or SAML, OpenAEV reopens the page the user started from only when its address is a path on the platform, or has the scheme, host and port of the request, of `openaev.base-url` or of `openaev.frontend-url`. Otherwise, the user lands on the default page, and OpenAEV logs a warning: `SSO return address ignored: origin … is not one of …; check openaev.base-url / frontend-url`. Behind a reverse proxy, check that `OPENAEV_BASE-URL` is the address your users open. See [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

### OpenAEV 3.261201.0

**Administrators moved to admin groups, signed out once.** Before, any user could hold the administrator flag, which bypasses every access check. Now only the bootstrap admin, the account of `OPENAEV_ADMIN_EMAIL` (`XTM_ADMIN_EMAIL` in xtm-docker), keeps it. At the upgrade, a migration moves every other holder to two kinds of group:

- The platform **Administrators** group, whose **Admin** role holds **Bypass (user has all rights)** for the platform.
- The **Admin** group of each tenant they belong to, when one of its roles holds **Bypass (user has all rights)**.

The migration creates the platform group, and the **Admin** group of the default tenant, when they are missing. It then clears the flag and deletes the sessions of these users: they sign in again once, with the rights of their groups. A tenant whose **Admin** group is missing, or no longer grants **Bypass (user has all rights)**, is skipped, and OpenAEV logs `No Admin group granting BYPASS in tenant` with the tenant and the user. After the upgrade, check the members of the platform **Administrators** group, and add the skipped users to an admin group of their tenant. See [How access works in OpenAEV](/openaev/concepts/access/).

**Technical expectations expire after 1 hour.** The `application.properties` that OpenAEV ships sets `openaev.expectation.technical.expiration-time` to `3600` instead of `21600`. Detection, prevention, vulnerability and logging expectations therefore wait 1 hour for a result by default, instead of 6, before they expire. A vulnerability expectation also waits while its execution on the target still runs. An inject saved with its own time keeps it, and an inject saved without one takes the new default. A prevention or detection expectation still waits for two polls of its collectors. A collector that polls less often than every 30 minutes stretches the wait to twice its period. A security platform that reports after that wait misses its expectations. To keep 6 hours, set the key back, or set one type alone with `openaev.expectation.detection.expiration-time`, `openaev.expectation.prevention.expiration-time`, `openaev.expectation.vulnerability.expiration-time` or `openaev.expectation.logging.expiration-time`:

```yaml
services:
  openaev:
    environment:
      - OPENAEV_EXPECTATION_TECHNICAL_EXPIRATION-TIME=21600
```

See [When an expectation expires](/openaev/use/expectations/#when-an-expectation-expires) and the [openaev.expectation block](/reference/openaev/configuration/#openaev-expectation) of the configuration reference.

**`openaev.tenant.active-tables` removed.** No migration. Before, this key could limit tenant isolation to the tables it named. Now OpenAEV isolates every table that carries a tenant, whatever the key says, except `tenants`, `users_tenants` and `attackpath_graph_version`, which the code guards on its own. A value left in your configuration does nothing, and OpenAEV logs a warning at each start: `openaev.tenant.active-tables is ignored`. Remove `OPENAEV_TENANT_ACTIVE-TABLES` from the environment of the `openaev` service. A request whose database statement the isolation refuses answers `500`, and OpenAEV logs `Refused a statement on a scoped table` with the statement, its literal values blanked.

**One tenant for the agent installer and the user reads of the API.** No migration. This concerns the scripts that call the API without `/api/tenants/{tenantId}` in the route:

- `GET /api/agent/installer/openaev/token` and `GET /api/agent/installer/openaev/{platform}/{installationMode}` answer for one tenant. That tenant is the one the `X-Tenant-Ids` header names, else the caller's only tenant, else the default tenant when the caller belongs to it. Before, they always answered for the default tenant. A caller of several tenants, none of them the default one, gets `400` with `TENANT_SELECTOR_REQUIRED`. A header that names several of the caller's tenants gets `400` with `TENANT_SINGLE_SCOPE_REQUIRED`.
- A script that accepts only `text/plain`, such as an agent install script, gets these codes, and `TENANT_ACCESS_DENIED` with a `403`, as plain text instead of JSON.
- The user reads under `/api/users` answer `400` with `TENANT_MEMBERSHIP_REQUIRED` to a caller who belongs to no tenant. Before, they read the default tenant.

Name the tenant in these scripts: call `/api/tenants/{tenantId}/...`, or send `X-Tenant-Ids` with one tenant.

## XTM One

| Change | Deprecated in | Changed in |
| --- | --- | --- |
| [`token` query parameter no longer read](#xtm-one-1-261231-0) | | 1.261231.0 |
| [Inventory assets that no source sees removed](#xtm-one-1-261231-0) | | 1.261231.0 |
| [A run counts against the quota of the person who starts it](#xtm-one-1-261231-0) | | 1.261231.0 |
| [Threat intelligence of any TLP level in PIR drafts and web searches](#xtm-one-1-261231-0) | | 1.261231.0 |
| [Copies of the Threat Relevance Analyst need `pir_id`](#xtm-one-1-261231-0) | | 1.261231.0 |
| [CTEM repairs of earlier versions removed](#xtm-one-1-261230-0) | | 1.261230.0 |
| [CTEM case updates refuse unknown fields](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Integration types and events need sign-in](#xtm-one-1-261230-0) | | 1.261230.0 |
| [CTEM loggers renamed](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Client metadata document presented to MCP servers](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Inbound webhook calls recorded](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Public scores read from CISA and FIRST](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Check now disabled on a duplicated CTEM fleet](#xtm-one-1-261230-0) | | 1.261230.0 |
| [OpenSandbox images 0.15](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Maven mirror asks Shibboleth after Maven Central](#xtm-one-1-261230-0) | | 1.261230.0 |
| [Indexes built at the start](#xtm-one-1-261230-0) | | 1.261230.0 |
| [MCP client self-registration off by default](#xtm-one-1-261228-0) | | 1.261228.0 |
| [Platform configuration answers less before sign-in](#xtm-one-1-261228-0) | | 1.261228.0 |
| [Shared webhook address for GitHub and LinkedIn only](#xtm-one-1-261228-0) | | 1.261228.0 |
| [`FILIGRAN_EXPERIENCE` no longer read](#xtm-one-1-261228-0) | | 1.261228.0 |
| [The owner of an agent carries its quota and cost](#xtm-one-1-261228-0) | | 1.261228.0 |
| [Accepted risks in their own ledger](#xtm-one-1-261228-0) | | 1.261228.0 |
| [Work items agents filed for themselves parked](#xtm-one-1-261228-0) | | 1.261228.0 |
| [One label on the tickets of CTEM cases](#xtm-one-1-261228-0) | | 1.261228.0 |
| [Indexes built at the start](#xtm-one-1-261228-0) | | 1.261228.0 |
| [Pushed events of the built-in assignments queued](#xtm-one-1-261222-0) | | 1.261222.0 |
| [A person's close applied from any decision of a case](#xtm-one-1-261222-0) | | 1.261222.0 |
| [No more decisions to remove an overlapping detection change](#xtm-one-1-261222-0) | | 1.261222.0 |
| [Tickets written outside the sync left as they are](#xtm-one-1-261222-0) | | 1.261222.0 |
| [Three indexes built at the start](#xtm-one-1-261222-0) | | 1.261222.0 |
| [Email to the administrators when the XTM Hub connection is lost](#xtm-one-1-261221-0) | | 1.261221.0 |
| [`last_check_at` of the XTM Hub registration is the last successful check](#xtm-one-1-261221-0) | | 1.261221.0 |
| [Images run as the user 1001](#xtm-one-1-261220-1) | | 1.261220.1 |
| [Background work in child processes of the worker](#xtm-one-1-261220-1) | | 1.261220.1 |
| [Included agentic allowance of 3,000 a year](#xtm-one-1-261220-1) | | 1.261220.1 |
| [OpenSandbox images 0.13](#xtm-one-1-261220-1) | | 1.261220.1 |
| [Trace reprice answers before it ends](#xtm-one-1-261220-1) | | 1.261220.1 |
| [The worker no longer pauses on its memory](#xtm-one-1-261216-1) | | 1.261216.1 |
| [Organization context categories removed](#xtm-one-1-261216-1) | | 1.261216.1 |
| [OpenSandbox images 0.10](#xtm-one-1-261216-1) | | 1.261216.1 |
| [Object storage on RustFS in the module's Compose file](#xtm-one-1-261215-2) | | 1.261215.2 |
| [The worker pauses its claims near its memory limit](#xtm-one-1-261215-2) | | 1.261215.2 |
| [Asset owner and device user instead of `owner`](#xtm-one-1-261215-1) | | 1.261215.1 |
| [Findings pushes read every open finding](#xtm-one-1-261215-0) | | 1.261215.0 |
| [Former forms of the API refused](#xtm-one-1-261214-0) | | 1.261214.0 |
| [Organization context API split by domain](#xtm-one-1-261214-0) | | 1.261214.0 |
| [A2A in protocol version 1.0 only](#xtm-one-1-261214-0) | | 1.261214.0 |
| [`OPENGRC_API_URL` and `CUSTOM_TOOL_DOCKER` no longer read](#xtm-one-1-261214-0) | | 1.261214.0 |
| [CTEM access through role capabilities](#xtm-one-1-261214-0) | | 1.261214.0 |
| [stdio MCP servers off by default](#xtm-one-1-261210-1) | | 1.261210.1 |
| [Single sign-on and SCIM require the Enterprise Edition](#xtm-one-1-261210-0) | | 1.261210.0 |
| [Unmatched CTEM signals kept](#xtm-one-1-261209-0) | | 1.261209.0 |
| [A shared agent's runs charged to its owner](#xtm-one-1-261207-0) | | 1.261207.0 |
| [Model catalog read from GitHub](#xtm-one-1-261204-0) | | 1.261204.0 |
| [Filigran XTM One instead of Filigran Copilot](#xtm-one-1-261204-0) | | 1.261204.0 |
| [A shared agent lends its owner's integrations in chats too](#xtm-one-1-261203-0) | | 1.261203.0 |
| [OpenSandbox images under their published names](#xtm-one-1-261203-0) | | 1.261203.0 |
| [Evaluations run only the agents their owner sees](#xtm-one-1-261130-0) | | 1.261130.0 |
| [CTEM signals deleted after their retention window](#xtm-one-1-261129-0) | | 1.261129.0 |
| [Platform chat turns without an answer return an error](#xtm-one-1-261129-0) | | 1.261129.0 |
| [Archive writes that would drop archived items refused](#xtm-one-1-261129-0) | | 1.261129.0 |
| [A user's email changed by an administrator only](#xtm-one-1-261126-1) | | 1.261126.1 |
| [OpenSandbox images 0.9](#xtm-one-1-261126-1) | | 1.261126.1 |
| [Finished runs deleted after 90 days](#xtm-one-1-261126-0) | | 1.261126.0 |
| [Filigran AI Gateway offered on every deployment](#xtm-one-1-261126-0) | | 1.261126.0 |
| [Built-in web search on Brave Search](#xtm-one-1-261116-0) | 1.261116.0 | |
| [Shared state limits lowered](#xtm-one-1-261114-0) | | 1.261114.0 |
| [OpenSandbox images 0.6](#xtm-one-1-261114-0) | | 1.261114.0 |
| [Chat over HTTP: HTTP/2 at the reverse proxy](#xtm-one-1-261112-0) | | 1.261112.0 |
| [Chat WebSocket removed from the API](#xtm-one-1-261112-0) | | 1.261112.0 |
| [GitHub Copilot and Cursor removed from AI adoption](#xtm-one-1-261112-0) | | 1.261112.0 |
| [On/off switches of `.env` reach the containers](#xtm-one-1-261110-2) | | 1.261110.2 |
| [Custom tool sandbox of `.env.sample` takes effect](#xtm-one-1-261110-2) | | 1.261110.2 |
| [New OpenSandbox images](#xtm-one-1-261110-2) | | 1.261110.2 |
| [Sign-in through platform registration only](#xtm-one-1-261110-2) | | 1.261110.2 |
| [Slack senders identified by their own member ID](#xtm-one-1-261110-2) | | 1.261110.2 |

### XTM One 1.261231.0

**`token` query parameter no longer read.** No migration. `GET /api/v1/activity/stream` and the relay WebSocket, `/api/v1/relays/connect`, now read the credential from the `Authorization: Bearer` header only:

- The activity stream takes a session token. Without the header, it answers `401` with `Missing token`.
- The relay connection takes the `rly-` credential of the relay. Without the header, it closes with the code `4401`. It still reads its `version` query parameter.

The web app and the relay of XTM One already send the header. Update the scripts and clients that put the token in the address. See [XTM One API](/reference/xtm-one/api/) and [Reach on-premise tools through a relay](/xtm-one/build/relays/).

**Inventory assets that no source sees removed.** The migration `a7459removal1` creates the `organization_asset_removals` table. It turns a stored stale age of 14 days, the former default, into 30, and keeps any other value. A downgrade drops the table, and does not write 14 back. With CTEM, the inventory now removes the assets that no source has seen for 90 days, by default:

- The daily pass of the inventory removes them, before it raises the stale asset signals. The first pass after the upgrade removes every asset already past that age.
- The age applied is the longer of **Removed after (days)**, 90 by default, and one day past the stale age.
- An asset stays when a person, a CSV import or an agent wrote it, when it has no last seen date, or when its source has not looked for it since. It also stays when its source gave a finding or a signal on it since, or when another record of the same device was seen since. A source that lists what exists, such as a cloud, a code platform, a CMDB or an identity provider, keeps the assets it still lists.
- Each pass that removes assets writes one `retention_purge` entry in **Audit logs**, with the count and up to 50 names. The change log of each record gives the origin `retention`.
- A removed asset comes back when a source gives a newer last seen date, with what people had set on it. Once you raise the age or turn the removal off, it comes back at the next sync of a source that still lists it.

To keep the older assets, raise **Stale after (days)** above their age before you upgrade, on the **Owned domains and outside lens** card of the exposure policy. After the upgrade, turn off **Remove the assets no source sees any more** on the **Stale and removed assets** card: click **Configuration** at the top right of :menu[CTEM > Inventory]. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).

**A run counts against the quota of the person who starts it.** The migration `c7490carrierq1` adds the column `carries_quota` to `cost_carriers`, `false` on every row. A run that a person starts now counts against that person's quota, whoever owns the agent. This covers a chat turn, a manual run, the browser extension and an API call, with the work they hand over. A run that nobody starts, such as a schedule, a webhook or an event, still counts against the quota of the agent's owner. A built-in agent, or an agent without owner, still charges the person who acts.

The person an administrator charges an agent or a fleet to now carries its cost only. The field is now **Cost charged to**. To move the quota of the runs nobody starts to that person too, turn on **Also move the quota of runs nobody starts** in its **Charge the cost** dialog. The upgrade leaves it off for every existing charge, and moves no quota already used. `PUT /api/v1/insights/carriers` takes `quota`, `false` when absent. Before you upgrade, check the quotas of the people who use shared agents, in **Settings** > **Usage and quotas** > **Quotas**. See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).

**Threat intelligence of any TLP level in PIR drafts and web searches.** No migration. The built-in agents get their new instructions at the first start:

- The TLP marking of a PIR desk draft no longer decides which approval it waits for. A draft that holds a detection, an indicator pattern or a hunt rule waits under `pir.draft_validation.high`, any other under `pir.draft_validation`. At **Medium**, a draft with content above TLP:GREEN and no such rule is now validated without a person.
- The built-in agents that search the web can put in a query any value read in threat intelligence, whatever its TLP level, such as the domain or the file hash of an adversary. The search provider receives it. Their instructions keep the organization's own data out of the queries: an instruction to the model, not a filter.

To keep a person on these drafts, set the row of `pir.draft_validation` to **Always waits** on the **Approval** tab of the fleet, as [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person) describes. Where your sharing agreements forbid such queries, choose no integration in the **Search engine** row of the **Capabilities** card of these fleets, as [Choose the integrations of each capability](/xtm-one/build/fleets/#choose-the-integrations-of-each-capability) describes.

**Copies of the Threat Relevance Analyst need `pir_id`.** No migration. The output schema of the built-in **Threat Relevance Analyst** now holds `pir_id`, the active priority intelligence requirement (PIR) whose score it read. XTM One counts a PIR match in the relevance of a threat only when `pir_id` names an active PIR. When XTM One cannot read the active PIRs, it keeps the match as the agent gave it. A copy of the agent keeps its own instructions and output schema: add `pir_id` to its output schema, or copy the built-in agent again.

### XTM One 1.261230.0

**CTEM repairs of earlier versions removed.** No migration. XTM One 1.261230.0 no longer carries the one-time repairs of the CTEM data that the versions up to 1.261228.1 brought, except `ctem-signal-routes-upgrade`. A deployment that runs CTEM on a version before 1.261228.1 upgrades through 1.261228.1:

1. Install 1.261228.1, and let `xtm-one-worker` start. Each repair logs a line such as `CTEM upgrade repair <name> ended in the worker in 0.4s`, even after a failure. The last one is `ctem-vulnerability-backfill`.
2. When a repair logs `CTEM upgrade repair <name> failed in the worker:`, restart the worker: the repair runs again.
3. Install 1.261230.0.

An upgrade that skips 1.261228.1 starts, and loses no data, but the CTEM data that these repairs correct stays as it is. A deployment on 1.261228.1, or without CTEM, has nothing to do. See [One-time repairs at the first start](/deploy/upgrade/xtm-one/#one-time-repairs-at-the-first-start).

**CTEM case updates refuse unknown fields.** No migration. `PATCH /api/v1/ctem-cases/{case_id}` and `POST /api/v1/ctem-cases/bulk` now answer `422` to a body with a field they do not know, and the error names the field. Before, they answered `200` and dropped the field. Before you upgrade, check the scripts that update cases. A single update also takes the fixed version of the case: `fixed_version`, from 1 to 100 characters, with `fixed_version_source` and `fixed_version_product`, which go only with `fixed_version`. The bulk update refuses these three fields. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

**Integration types and events need sign-in.** No migration. `GET /api/v1/integrations/types` and `GET /api/v1/integrations/events` now refuse a caller without a session or an API key. A script that reads them sends `Authorization: Bearer <API key>`. See [XTM One API](/reference/xtm-one/api/).

**CTEM loggers renamed.** No migration. The CTEM modules moved into packages, and their loggers with them: a logger that started with `app.services.ctem_` now starts with `app.services.ctem.`, followed by its area. For example, `app.services.ctem_upgrade_repairs` is now `app.services.ctem.repairs.upgrade_repairs`, and `app.services.ctem_scope_gate_store` is now `app.services.ctem.scoping.scope_gate_store`. Update the log queries and the alerts that name these loggers.

**Client metadata document presented to MCP servers.** No migration. XTM One now serves its OAuth client metadata document, without sign-in, at `<BASE_URL>/api/oauth/client-metadata.json`. When a person connects a remote MCP server over OAuth and no client ID is set, XTM One gives the address of this document as its client ID, where the server accepts one. Otherwise, it registers itself with the server, as before:

- The server must read the document over HTTPS, at a public address, without a redirect. A reverse proxy or a firewall that filters the paths lets `/api/oauth/client-metadata.json` through. A proxy that answers with a sign-in page counts as no document.
- `MCP_OUTBOUND_DCR_ENABLED=false`, or **Automatic MCP OAuth client registration** turned off in **Settings** > **Access and security** > **Security options**, stops both. Type the address of the document as the client ID instead, where the server accepts it.

See [Connect XTM One to MCP servers](/xtm-one/build/mcp-servers/).

**Inbound webhook calls recorded.** The migrations `w7136whcalls1` and `w7214reached1` add the `webhook_calls` and `webhook_call_counts` tables. XTM One now records each call to its inbound webhooks: the address it came from, whether XTM One refused or accepted it, and the runs it started. A record keeps no body and no secret. Administrators read the calls on the **Webhook calls** tab of :menu[Administration > Audit logs]:

- The address of the sender is personal data. The calls are kept as long as the audit log: **Audit log retention (days)**, in **Settings** > **Usage and quotas** > **Observability**, 90 days by default.
- Behind a reverse proxy, the address is the sender's only when XTM One trusts the proxy, as [Client addresses in the audit trail](/deploy/configure/xtm-one/#client-addresses-in-the-audit-trail) describes. Otherwise, it is the proxy's.
- `WEBHOOK_CALLS_MAX_ROWS_PER_HOUR`, `10000` by default, from `100` to `100000`, caps the rows of each kind per hour: refused calls, calls accepted unverified, calls that started runs, and the others. Past it, the calls are only counted. xtm-docker sets none.

See [Review who changed what on the platform](/xtm-one/administer/audit-logs/).

**Public scores read from CISA and FIRST.** No migration. When an exposure policy sets a CVSS or EPSS minimum, and neither the evidence of a signal, OpenCTI nor OpenCRQ holds its score, XTM One now asks two public sources:

- The catalog of known exploited vulnerabilities of CISA, at `https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json`. Each process keeps it 6 hours.
- The EPSS API of FIRST, at `https://api.first.org/data/v1/epss`, which receives the CVE IDs, 100 per call.

They give only the EPSS score and the listing as known exploited. The calls follow `HTTPS_PROXY` and `NO_PROXY`. A source that does not answer is not asked again for 10 minutes. The score then stays unknown, and **Hold signals with no score** decides. Open the egress of XTM One to `www.cisa.gov` and `api.first.org` on port 443, or accept that rule. See [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy).

**Check now disabled on a duplicated CTEM fleet.** No migration. The page of an open CTEM case adds **Check now**. The button needs an active automation on the event **CTEM case check asked for**, on an agent of the fleet that runs the case. Each built-in CTEM fleet gets one, **Case check requested**, switched on where its automation **Case opened or reopened** is. A fleet duplicated before the upgrade gets none: on its cases, **Check now** stays disabled, with the tooltip "The fleet that runs this case has no active automation for checks. An administrator can turn it on in Fleets." Duplicate the built-in fleet again, or add such an automation to an agent of your copy. See [Change, copy or delete a fleet](/xtm-one/build/fleets/#change-copy-or-delete-a-fleet).

**OpenSandbox images 0.15.** No migration. By default, XTM One now asks the OpenSandbox server for `docker.io/xtmone/sandbox-python:0.15` and `docker.io/xtmone/sandbox-nodejs:0.15`, instead of `:0.13`. Only the inputs of their build change. Before you upgrade, check that the server can pull these images, or find them in its container engine. Otherwise, sandbox creation fails:

- The published images run on `linux/amd64` only. On an arm64 host, build them under the new names, such as `backend/sandbox/build-image.sh docker.io/xtmone/sandbox-python:0.15`.
- A deployment that sets `OPENSANDBOX_IMAGES` keeps the images it names. To stay on the previous ones, set `OPENSANDBOX_IMAGES=python:docker.io/xtmone/sandbox-python:0.13,nodejs:docker.io/xtmone/sandbox-nodejs:0.13` on the platform and the worker.
- On Kubernetes, a pool's image is set on the pool, not by `OPENSANDBOX_IMAGES`: move it to the new image with the default.

xtm-docker sets no images, so XTM One's defaults apply there too. See [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

**Maven mirror asks Shibboleth after Maven Central.** No migration. This concerns the package mirror of the sandboxes that the module ships, `backend/sandbox/registry-mirror/nginx.conf`. For a Maven artifact that Maven Central answers `404` to, the mirror now asks the Shibboleth repository, which holds `org.opensaml` 5.x and `net.shibboleth`. Let its container reach `build.shibboleth.net` on port 443. Otherwise, it answers `504` after 10 seconds, instead of `404`, to each artifact that Maven Central does not hold. See [Install packages in the sandbox through a mirror](/deploy/configure/xtm-one/#install-packages-in-the-sandbox-through-a-mirror).

**Indexes built at the start.** The migration `s7344caseext1` builds `ix_ctem_signals_case_external` on `ctem_signals`. The migration `h7355heldlvl1` adds the column `signals_due_at` to `organization_asset_records`, with the index `ix_organization_asset_records_signals_due`, and builds `ix_ctem_signals_held_assets` on `ctem_signals`. Each index builds in place, as in [XTM One 1.261222.0](#xtm-one-1-261222-0): the reads go on, the writes wait, and a failed build does not stop the start. The other migrations:

- `h7389policy1` adds a column to `exposure_policy_settings`, and marks each saved policy once, so that XTM One decides again on the signals it holds.
- `z3275runstate1`, `a7330notcheck1`, `m7335receipt01` and `p7413usualtpl1` add columns to `evaluation_runs`, `assignment_runs`, `runners`, `runner_commands` and `users`, the `health_check_runs` table, and an index.

See [Run the migrations before XTM One restarts](/deploy/upgrade/xtm-one/#run-the-migrations-before-xtm-one-restarts).

### XTM One 1.261228.0

**MCP client self-registration off by default.** The migration `w7117dcroff1` turns off **MCP client self-registration** once, where it was on. It removes a stored `true` from the security options, and leaves a stored `false` and the other options as they are. Later upgrades keep what an administrator chose. While the option is off:

- `POST /mcp/oauth/register` answers `403`, and the OAuth metadata of the server no longer lists `registration_endpoint`.
- The MCP clients already registered keep working. Personal API keys, and clients that sign in with a client metadata document, such as claude.ai, Claude Code and VS Code, see no change.
- A client that registers itself, such as another XTM One, can no longer connect for the first time over OAuth.

To let such clients register, turn on **MCP client self-registration** in **Settings** > **Access and security** > **Security options**. `MCP_DCR_ENABLED=true` in the environment wins and locks the field, and the Security Audit warns while the option is on. From 1.261230.0, an administrator can instead register one client with **Register a client**, in **Settings** > **Access and security** > **MCP clients**, while the option stays off. The **Security options** tab also holds MCP hardening options, such as **End MCP client access on a password change**, off by default. See [Limit the MCP clients that sign in to XTM One](/deploy/operate/harden/#limit-the-mcp-clients-that-sign-in-to-xtm-one).

**Platform configuration answers less before sign-in.** No migration. `GET /api/v1/platform/config` keeps its fields, but a caller without a valid session or API key now reads neutral values. A refused credential counts as none:

- `instance_id` and `platform_version` are empty, and the license fields and `xtm_license` are `null`.
- `features.has_ee_platform` is `false`, `active_registration_count` is `0`, and `agentic_source` is `none`.
- `disable_code_interpreter`, `disable_custom_tools` and `disable_custom_variables` are `true`.

The branding, the language, the edition and the feature switches stay. A monitor that reads the version or the license sends `Authorization: Bearer <API key>`. A liveness check reads `/api/health` or `/api/health/ready` instead. See [Check that the platforms are healthy](/deploy/operate/health-probes/).

**Shared webhook address for GitHub and LinkedIn only.** No migration. `/api/hooks/providers/<provider>` now serves only GitHub and LinkedIn, when an OAuth default exists for them. Any other provider gets `404`. Point each webhook to the address that its integration or its assignment shows. Slack events go to `/api/v1/integrations/notifications/slack`, the address that **OAuth Defaults** shows in :menu[Settings > Integrations]. See [Set up the platform in Settings](/xtm-one/administer/settings/#integrations).

**`FILIGRAN_EXPERIENCE` no longer read.** No migration. XTM One ignores `FILIGRAN_EXPERIENCE` in `ENABLED_FEATURES`, and logs a warning at start that starts with `ENABLED_FEATURES contains unknown flag id(s)`. Remove the flag to clear the warning:

- :menu[Administration > Filigran Experience] now shows to every administrator in XTM One mode, and stays hidden in Copilot mode.
- The license is on its **Enterprise Edition** card, and the XTM Hub registration in its **XTM Hub** section, with its **Last successful check**.
- :menu[Administration > Settings > Platform] no longer shows the **XTM Hub** card.

See [Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/).

**The owner of an agent carries its quota and cost.** The migrations `c6669carrier1` and `c6669maindept1` prepare the database. A run of an agent now counts against the quota of its owner, whatever starts it: a chat, an assignment, a delegated task, a channel, a public widget, the browser extension or A2A. This includes company-managed agents. A built-in agent, or an agent without owner, charges the person who acts, unless an administrator charges the agent or its fleet to someone. The cost counts for the **Main department** of the person charged. Before you upgrade, review the owners of the company-managed agents that many people use. From 1.261231.0, a run that a person starts counts against that person's quota, and the person charged carries the cost only: see [XTM One 1.261231.0](#xtm-one-1-261231-0). See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).

**Accepted risks in their own ledger.** The migration `a6744ledger01` creates the `ctem_accepted_risks` table. It copies each readable entry of `prioritization_policy.accepted_risks`, in the exposure policy, with its subject and a valid `expires_on`. It then removes that list from the settings, unless an entry is unreadable: the list then stays. A risk accepted on a case gets its entry from the case history, and what the history cannot prove is listed for review:

- Upgrade every instance together. An instance on the former version reads an empty list, and holds no signal on it.
- A save of the organization profile that still sends `accepted_risks` gets `409`, and saves nothing.
- A downgrade writes the entries still in force back to the settings. A case accepted without an end date gets 90 days.

The accepted risks now open from the **Accepted risks** button of :menu[CTEM > Cases], and leave the **Validation & Risk** tab of the cases configuration. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

**Work items agents filed for themselves parked.** The migration `s6666selfitem1` parks each unfinished work item that an agent filed for itself while it acted for a person who cannot open the item. It leaves out company-managed agents, and the items the agent could already reach:

- Each parked item becomes `blocked`, with the decision "Put this old work item back in the queue, or cancel it?".
- Its options are **Put it back in the queue** and **Cancel it**, which the decision recommends. The claim of the item stays.
- The logs count the parked items, in a line that starts with `s6666selfitem1: parked`. A downgrade restores the items still parked.

See [Review what agents did](/xtm-one/use/work-history/).

**One label on the tickets of CTEM cases.** No migration. The ticket sync of the CTEM cases now marks its tickets with one label, `xtm-ctem`, instead of a label per case. It removes the per-case labels once no other version of XTM One runs. Update the filters, boards and automations that match a label that starts with `xtm-ctem-`. See [Choose where tickets open](/xtm-one/use/ctem-cases-configuration/#choose-where-tickets-open).

**Indexes built at the start.** The migrations `p6628parked1`, `s6685settled1`, `a6703casehold1`, `r6880sigkeys1` and `a6744ledger01` build indexes on `ctem_signals`. The migration `w7006refidx1` builds three on `workset_items`, and `s7088storedby1` adds a column and its index to `file_attachments`. An upgrade from 1.261222.0 also runs `s6539scorei1` of 1.261224.0, on `ctem_signals`. Each index builds in place, as in [XTM One 1.261222.0](#xtm-one-1-261222-0): the reads go on, the writes wait, and a failed build does not stop the start. See [Run the migrations before XTM One restarts](/deploy/upgrade/xtm-one/#run-the-migrations-before-xtm-one-restarts).

### XTM One 1.261222.0

**Pushed events of the built-in assignments queued.** No migration. An event that an integration pushes to a busy built-in assignment now waits its turn, whatever `INTEGRATION_EVENT_QUEUE_ENABLED` says. A built-in assignment is one that XTM One seeds with its built-in agents and that an integration's event triggers, such as "PIR match created" of the PIR desk. Up to 1.261221.1, when a started run held its slots and that variable was off, its default, XTM One recorded the event as a `skipped` run, with the stop reason `overlap_suppressed`:

- The event waits behind the runs of the assignment, past the queue cap if need be, and starts when a slot frees. These assignments still run one event at a time, unless their definition or an administrator sets another limit.
- A later OpenCTI event about the same entity, or the same OpenAEV event about the same resource, adds no run while one still waits: the waiting run takes the latest payload. In OpenCTI, the creation and the updates of an entity count as one event, and its deletion as another. A trigger with a batch window, and an event about no entity or several, keep one run per event.
- The assignments you add, an assignment added to a built-in agent included, keep following `INTEGRATION_EVENT_QUEUE_ENABLED`.

No action is needed. **Runs lost before start**, in Platform Health, no longer lists such events for the built-in assignments. See [Webhook delivery](/reference/xtm-one/configuration/#webhook-delivery) in the configuration reference.

**A person's close applied from any decision of a case.** No migration. An agent now applies a person's answer that closes a CTEM case, as not relevant or as an accepted risk, from any decision of that case. Up to 1.261221.1, it applied it only from the decisions of the CTEM loop's gates and from the evidence requests. On those other decisions, an answer that chooses another option never closes the case. An answer recorded before the upgrade, on a decision still open, can then be applied by the next run of the case. Before you upgrade, close each answered decision still open that a later decision of the same case contradicts: open its work item, then click **Cancel work item**. See [Work items](/xtm-one/use/work-history/).

**No more decisions to remove an overlapping detection change.** No migration. The CTEM loop no longer files a decision to remove a detection change that repeats another one on the same techniques and assets. Such a decision reads "Production change: remove the duplicate detection change", with **Remove the duplicate** and **Keep both**. When an agent records an applied detection change, XTM One lists the other live changes of the case on the same technique and scope as facts, with no recommendation. A decision of this kind filed before the upgrade stays open, with the option it recommended when it was filed. Review each one by hand. See [The CTEM loop](/workflows/ctem-loop/).

**Tickets written outside the sync left as they are.** No migration. The ticket sync of the CTEM cases now writes the title, the fields, the description and the status only of a ticket it created, in Jira, ServiceNow or GitHub Issues:

- At its next sync, XTM One reads each ticket that an earlier version recorded without saying who wrote it. The ticket counts as created by the sync only when its description holds the XTM One reference line and the ticket carries the correlation of the sync. The correlation is a label that starts with `xtm-ctem-` in Jira and GitHub, and the `correlation_id` field in ServiceNow. From 1.261228.0, the label is `xtm-ctem`, one for every case.
- Any other ticket counts as written by a person. XTM One still reads its status, but leaves its text, its fields and its status as they are. The approved remediation steps reach it as one comment. When the case closes or opens again, a comment that starts with `XTM One:` says so, where XTM One changed the status before.
- The description of a ticket the sync created stays too, when someone edited it since XTM One wrote it, or when it holds lines the new text would drop. The steps then arrive as one comment that starts with `XTM One left the description of this ticket as it is:`, followed by the reason.
- A ticket that a person wrote, and that a change of owner moves to another team, gets a comment that points to the new ticket. Its owner closes it: XTM One no longer cancels it.

A ticket written by a person no longer closes with its case: its owner closes it, or a workflow of your ticketing system does. See [Choose where tickets open](/xtm-one/use/ctem-cases-configuration/#choose-where-tickets-open).

**Three indexes built at the start.** The migration `s6320scorei1` builds one index on `ctem_signals`, for the signals held for a missing score. The migration `e6303extidx01` builds two on `exposure_findings`, for the reads of the findings on a case page. Each index builds in place, with the start of `xtm-one` or with `python -m app.migrate`:

- While an index builds, the reads of its table go on, and the writes to it wait. A database with many signals or findings takes longer to migrate.
- Each build first ends the sessions of XTM One's own database user that hold a lock on the table, such as those of a pod of the previous version. It then waits 5 seconds at most for its lock, and runs 5 minutes at most.
- A build that fails does not stop the start. XTM One logs `In-place build of`, the index, the table and the SQL to build it by hand, then builds the index again after the upgrade. A build that ends logs `Index <index> on <table> is ready`.

A new installation creates the indexes with its tables. A downgrade drops them. See [Run the migrations before XTM One restarts](/deploy/upgrade/xtm-one/#run-the-migrations-before-xtm-one-restarts).

### XTM One 1.261221.0

**Email to the administrators when the XTM Hub connection is lost.** The migration `h3604hubmail01` adds to the XTM Hub registration the flag of a new email. When the registration reads **Connectivity lost** and its last successful check is 24 hours old or more, XTM One emails its administrators once, in BCC. The account of `ADMIN_EMAIL` never gets it. XTM One sends it again only after the XTM Hub has confirmed the registration, then gone silent for another 24 hours:

- XTM One sends nothing until `SMTP_HOSTNAME` is set. xtm-docker sets no mail server, so nothing changes there until you set one.
- On an instance that loses its registration on purpose, such as a demo instance reset every day, set `XTM_HUB_CONNECTIVITY_EMAIL_ENABLED=false` on the platform and the worker. It turns off the email only: the hourly check and the status of the **XTM Hub** card go on.
- In Copilot mode, XTM One sends no such email.

See [Mail](/deploy/configure/xtm-one/#mail) for who gets the email and what it says.

**`last_check_at` of the XTM Hub registration is the last successful check.** In `GET /api/v1/xtm-hub/registration`, only a check the XTM Hub confirms now updates `last_check_at`. A check that fails leaves it as it was, and `last_check_result` still holds the latest answer. The **XTM Hub** card of :menu[Administration > Settings > Platform] reads the same date, under **Last successful check** instead of **Last check**. From 1.261228.0, the date is in the **XTM Hub** section of :menu[Administration > Filigran Experience]. A script that read `last_check_at` as the time of the latest check, whatever its answer, must read `last_check_result` for the answer. In Copilot mode, every check still updates `last_check_at`. See [Keep the connection alive](/xtm-one/administer/xtm-hub/#keep-the-connection-alive).

### XTM One 1.261220.1

**Images run as the user 1001.** No migration. The images of the platform and the worker now run as the user `1001`, in the group `0`, with the home `/home/xtmone`. Up to 1.261216.1, they ran as root. A deployment that sets its own user keeps it. Before you upgrade, check what relied on root:

- A volume or a bind mount that `xtm-one` or `xtm-one-worker` writes to must be writable by the user `1001` or the group `0`. A file mounted for them to read, such as a secret file, must be readable by them.
- A worker given `cap_add: [SYS_NICE]`, to raise the priority of its Video Studio renders, loses that capability as a non-root process. Under Compose, set `ulimits: {nice: 40}` instead, or run the worker as root and keep its `cap_add`.
- To keep root, set `user: "0"` on the service under Compose, or `runAsUser: 0` on Kubernetes. A Kubernetes deployment that already sets a non-root `runAsUser` sees no change.

xtm-docker and the module's Compose file mount no volume on the platform and the worker, and set no user: nothing changes there. See [How XTM One reads its settings](/deploy/configure/xtm-one/#how-xtm-one-reads-its-settings).

**Background work in child processes of the worker.** No migration. `BACKGROUND_WORK_PROCESS`, `auto` by default, moves the CTEM passes, the syncs and the recording of the CTEM signals to child processes of the worker. Under `auto`, the worker starts them when `xtm-one-worker` has a CPU limit above 1 CPU: XTM One rounds the limit up, so 1.5 counts as 2. Its memory limit must then be absent, or 1.5 GiB or more. Each child opens its own pools of PostgreSQL connections:

- The worker starts one child for the passes and the syncs. For the signals, it adds one per CPU beyond the first, at least 1 and at most 4, and fewer under a memory limit: the worker and each child count for 512 MiB, so 1.5 GiB leaves room for one. Count each child as one more process against `max_connections`.
- When the count passes `max_connections`, raise it, lower `DB_POOL_SIZE` and `DB_MAX_OVERFLOW` on `xtm-one-worker`, or set `BACKGROUND_WORK_PROCESS=off`. `on` starts the children under any limit.
- At start, the worker logs its plan in a line that starts with `Background work split across`.

xtm-docker and the module's Compose file set no CPU limit on the worker. There, the work stays in the worker's own process, and the connections do not change. Platform Health adds **Worker busy**, which warns when the event loop of a worker runs 1 second or more late. See [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker).

The same release reads `GC_WORKER_THAW_INTERVAL_SECONDS`, `0` by default, in the worker and its child processes, instead of `GC_THAW_INTERVAL_SECONDS`. With `0`, they collect their whole memory only when the container reaches 85% of its memory limit. Each periodic collection used to stop the worker for 5 to 15 seconds. A `GC_THAW_INTERVAL_SECONDS` set on `xtm-one-worker` no longer applies there: to keep its value, set it in `GC_WORKER_THAW_INTERVAL_SECONDS`. The web processes keep `GC_THAW_INTERVAL_SECONDS`, `1800`.

After a sync of the CTEM inventory, XTM One decides again on the signals it held for scope. Each sync now confirms 50 of them at most, to open or join a case, and the others stay held for the next sync. `CTEM_RECHECK_HELD_OPEN_CAP` sets that number, and `0` removes the cap. No action is needed.

**Included agentic allowance of 3,000 a year.** No migration. A deployment with the Enterprise Edition of a connected platform and no Filigran license runs under an included allowance. It is now 3,000 agentic executions a year, shared across the deployment, with no daily or monthly ceiling. Before, it was 30 a day, 100 a month and 300 a year:

- **Settings** > **Usage and quotas** > **Quotas** now measures the usage against 3,000 a year, with no daily or monthly ceiling. To bound the daily use, set a default quota per user there, and overrides per group or per user.
- An installed Filigran license keeps the ceilings of its certificate. A period without a claim, or with a `0` claim, has no ceiling.
- A license issued with daily and monthly claims, such as 30 and 100, keeps them. To move to the new allowance, install a license reissued from the licensing platform. New licenses default to 3,000 a year, with no daily or monthly ceiling.

See [The included allowance](/xtm-one/administer/editions/#the-included-allowance).

**OpenSandbox images 0.13.** No migration. By default, XTM One now asks the OpenSandbox server for `docker.io/xtmone/sandbox-python:0.13` and `docker.io/xtmone/sandbox-nodejs:0.13`, instead of `:0.10`. The Python image moves to newer packages, such as numpy 2.5.5, pandas 3.1.2, matplotlib 3.11.2 and scipy 1.18.1. The Node.js image is built from the same inputs. Before you upgrade, check that the server can pull these images, or find them in its container engine. Otherwise, sandbox creation fails:

- The published images run on `linux/amd64` only. On an arm64 host, build them under the new names, such as `backend/sandbox/build-image.sh docker.io/xtmone/sandbox-python:0.13`.
- A deployment that sets `OPENSANDBOX_IMAGES` keeps the images it names. To stay on the previous ones, set `OPENSANDBOX_IMAGES=python:docker.io/xtmone/sandbox-python:0.10,nodejs:docker.io/xtmone/sandbox-nodejs:0.10` on the platform and the worker.
- On Kubernetes, a pool's image is set on the pool, not by `OPENSANDBOX_IMAGES`: move it to the new image with the default.

xtm-docker sets no images, so XTM One's defaults apply there too. See [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

**Trace reprice answers before it ends.** No migration. `POST /api/v1/settings/model-pricing/reprice` without `dry_run` now starts a background job. It answers at once with `"status": "running"`, counts of `0`, and the job's first status in `job`. A script that read the counts from this answer must now poll `GET /api/v1/settings/model-pricing/reprice`:

- Its `job` carries `state`, `running`, then `done` or `failed`, with the counts so far.
- A second run answers `409` while a job runs.
- A dry run still counts in the request, and answers with its counts.

**Reprice $0 traces**, in **Model Pricing**, follows the job on its own. See [Observability](/xtm-one/administer/observability/).

### XTM One 1.261216.1

**The worker no longer pauses on its memory.** No migration. XTM One no longer reads `WORKER_MEMORY_SOFT_LIMIT_PERCENT` and `WORKER_MEMORY_RESUME_PERCENT`, added in 1.261215.2: the worker claims jobs and runs whatever its memory, and no longer logs `Worker memory at` or `Worker memory back to`. A value left in the environment changes nothing, and does not stop the start. Remove both from the platform and the worker, a `WORKER_MEMORY_SOFT_LIMIT_PERCENT=0` that turned the pause off included:

- A worker under a memory limit, such as on Kubernetes, now keeps claiming up to that limit. Size the limit for its `WORKER_CONCURRENCY`, or lower the concurrency. xtm-docker and the module's Compose file set no memory limit on the worker, so nothing changes there.
- `WORKER_CLAIM_RAMP_SECONDS`, `120`, stays: after a start, the worker still claims the assignment runs one slot first, then more over that time.

Platform Health adds two checks. **Worker memory high** warns when a worker stays at 80% or more of its memory limit for 10 minutes. Its **Evidence** gives the number of **Workers**, the highest **Memory used (%)** and how long it has been **High for**. **Runs lost before start** lists the assignment runs of the last day that no worker started in time, or that worker restarts lost, and that nothing queued again. An administrator can re-run each one once, with **Re-run**. See [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit).

The same release no longer drops in silence a delivery that a webhook or an integration's notification pushes to a busy assignment. When every run in flight of the assignment still waits for a worker, the delivery is queued behind them, whatever `INTEGRATION_EVENT_QUEUE_ENABLED` says. When a started run holds the slots and that queue is off, its default, the delivery is still not run, but XTM One records it as a `skipped` run, with the stop reason `overlap_suppressed` and the event `run.suppressed`. **Runs lost before start** lists it, and it can be re-run from there. No action is needed.

**Organization context categories removed.** The migration `o5929orgcats02` drops the `organization_context_categories` column of the platform settings, the agents and the assignments, with the categories selected there. In 1.261215.2, XTM One already stored these selections without reading them, so the agents' prompts do not change. Update the scripts that send or read them:

- `PUT /api/v1/organization/injection` takes `enabled` only, and ignores `categories`. `GET /api/v1/organization/injection` no longer answers `categories` and `available_categories`.
- The agents and the assignments no longer answer `organization_context_categories`, and ignore it in a request.

A process of 1.261215.2 that still runs after the migration fails its reads of these three tables until it is replaced: upgrade every `xtm-one` and `xtm-one-worker` container or pod together, as [Run the migrations before XTM One restarts](/deploy/upgrade/xtm-one/#run-the-migrations-before-xtm-one-restarts) describes. A downgrade adds the columns back, empty.

The same release gives the line that sizes the inventory to every agent that holds the **Inventory and findings** tools, whatever its organization context setting: before, turning the organization context off removed that line too. The migration `f5951desc01` adds the description that a finding's source gives to the exposure findings: the findings already stored get it at their next delivery or sync. No action is needed for either.

**OpenSandbox images 0.10.** No migration. By default, XTM One now asks the OpenSandbox server for `docker.io/xtmone/sandbox-python:0.10` and `docker.io/xtmone/sandbox-nodejs:0.10`, instead of `:0.9`. Only their base images, `python:3.14-slim` and `node:24-slim`, move to newer builds. Before you upgrade, check that the server can pull these images, or find them in its container engine. Otherwise, sandbox creation fails:

- The published images run on `linux/amd64` only. On an arm64 host, build them under the new names, such as `backend/sandbox/build-image.sh docker.io/xtmone/sandbox-python:0.10`.
- A deployment that sets `OPENSANDBOX_IMAGES` keeps the images it names. To stay on the previous ones, set `OPENSANDBOX_IMAGES=python:docker.io/xtmone/sandbox-python:0.9,nodejs:docker.io/xtmone/sandbox-nodejs:0.9` on the platform and the worker.
- On Kubernetes, a pool's image is set on the pool, not by `OPENSANDBOX_IMAGES`: move it to the new image with the default.

xtm-docker sets no images, so XTM One's defaults apply there too. See [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

### XTM One 1.261215.2

**Object storage on RustFS in the module's Compose file.** No schema migration. This concerns every deployment that runs the Docker Compose file of the module, which runs XTM One on its own host. That includes one whose `S3_ENDPOINT` points to AWS S3 or another provider. xtm-docker already runs its own `rustfs` service, and the Helm chart is unchanged: nothing to do there. In that file, the object storage runs `docker.io/rustfs/rustfs:1.0.7` instead of Silo, `docker.io/pgsty/silo:latest`:

- The service and its container are named `rustfs`, instead of `minio`, and the default `S3_ENDPOINT` is `rustfs:9000`. The network alias `minio` keeps an `S3_ENDPOINT` of `minio:9000` working.
- The `minio-data` volume and the `S3_*` settings stay. RustFS runs in the region of `S3_REGION`, `us-east-1` when it is empty, and refuses a bucket of another region.
- RustFS runs as the user `10001`, and does not start on a `minio-data` volume that Silo or MinIO wrote.
- `platform` and the workers wait for `rustfs` to be healthy, even when `S3_ENDPOINT` points to another provider, whose bucket the release does not touch.

Before you start the new release:

1. Keep a copy of the current `docker-compose.yml` and of your override files: going back needs them.
2. Stop the stack with the current files: `docker compose down`, with your usual `-p` and every `-f` file. It keeps the volumes, and a backup of a running storage is not consistent.
3. Find the volume of the storage, `<project>_minio-data`, with `docker volume ls`. When it holds no bucket, because `S3_ENDPOINT` always pointed elsewhere, remove it with `docker volume rm`. That command fails while a container uses the volume, even a stopped one.
4. When it holds a bucket, back the volume up. Then move the data as the [RustFS migration guide](https://rustfs.com/blog/migrating-from-minio-to-rustfs-a-technical-guide/) describes: it copies the buckets to a new volume with `mc mirror`. The copy keeps the current version of each object only, and you create the users and policies again. Then copy the buckets back into the emptied `minio-data`, or mount the new volume on `/data` of `rustfs` from an override file.
5. Before any command with the new file, rename to `rustfs` each `minio:` entry and each `depends_on` on `minio` of your override files. A partial `minio:` entry, without `image:`, makes Compose refuse the whole project. A complete one runs a second storage that also answers to `minio`, and files can go to the wrong storage. Rename it, and remove its `image:` or point it to your mirror of `rustfs/rustfs:1.0.7`.
6. Start with your usual command, the same `-p` and every `-f` file, and `--remove-orphans`, such as `docker compose up -d --remove-orphans`. It removes the container of the former `minio` service. Otherwise that container keeps running next to `rustfs`, both answer to `minio`, and files can go to the former storage. The option also removes the containers of any other Compose file started under the same project name.

To mount the new volume instead of `minio-data`, declare it in the override file as an external volume, under its exact name: `xtm-one-rustfs-data` in this example. Otherwise Compose adds the project name to it, and mounts a new, empty volume:

```yaml
services:
  rustfs:
    volumes:
      - xtm-one-rustfs-data:/data
volumes:
  xtm-one-rustfs-data:
    external: true
```

Starting RustFS on the former volume after giving it to the user `10001` is outside the support scope of RustFS. Filigran tested it with RustFS 1.0.7 on data that Silo wrote, on a single node, with the same `S3_ACCESS_KEY` and `S3_SECRET_KEY`. Data that MinIO itself wrote, and objects the server encrypted, need the copy.

The move is one way. To go back, stop the stack, empty the volume, and restore the backup into it. Then put back both copies of step 1 and the image tags of the previous release, and run `docker compose up -d --remove-orphans`. Putting back only a `minio` service gives an invalid project. Without the copies, take the files of your release from its git tag, the public tags starting at 1.261117.2.

The development stack, `docker-compose.dev.yml`, keeps its files in a new `rustfs-dev` volume, without those of the former `minio-dev` volume. Its host ports move to `DEV_S3_PORT` and `DEV_S3_CONSOLE_PORT`, and it reads `DEV_SILO_PORT` and `DEV_SILO_CONSOLE_PORT` when these are unset. Before the first `make up` or `make start` of this release, run `make down ARGS=--remove-orphans`. Then remove the former volume with `docker volume rm <project>_minio-dev` once you no longer need its files. When missing attachments get in the way, `make reset` deletes the development database, Redis and bucket.

**The worker pauses its claims near its memory limit.** No migration. The worker of XTM One reads its container's memory limit from the cgroup. Above `WORKER_MEMORY_SOFT_LIMIT_PERCENT` of it, `70` by default, it claims no new job or run, until its memory falls below `WORKER_MEMORY_RESUME_PERCENT`, `60`. What runs keeps running, and queued work waits, never dropped:

- A worker without a memory limit never pauses. xtm-docker and the module's Compose file set none on the worker, so nothing changes there. On Kubernetes, a worker above 70% of its limit now stops claiming: raise its limit, or set `WORKER_MEMORY_SOFT_LIMIT_PERCENT=0` to turn the pause off.
- After a start, the worker claims the assignment runs one slot first, then up to all its slots over `WORKER_CLAIM_RAMP_SECONDS`, `120`. The runs a stopped worker left resume a few at a time. `0` claims them all at once.
- The pause logs a `WARNING` that starts with `Worker memory at`, and the resume an `INFO` that starts with `Worker memory back to`.

Platform Health adds the **Worker restarting** check, which warns on more than 3 worker starts in an hour or a stop without the shutdown step. See [Keep the worker under its memory limit](/deploy/configure/xtm-one/#keep-the-worker-under-its-memory-limit). From 1.261216.1, the worker no longer pauses: see [XTM One 1.261216.1](#xtm-one-1-261216-1).

### XTM One 1.261215.1

**Asset owner and device user instead of `owner`.** The migration `a5583assetown01` splits the former `owner` field of the CTEM assets in two, data only. The text moves to `device_user` on an asset record of an endpoint source, `intune`, `tanium`, `defender`, `crowdstrike` or `sentinelone`, and to `asset_owner` on the others. A merged asset follows the source whose value won the field. The migration also deletes the suggested owners that OpenCRQ or OpenAEV echoed back and nobody mapped to a user or a group. The CTEM owner, a platform user or team, stays the only one that routes a case. Update the scripts and the agent instructions that read `owner`:

- The asset lists under `/api/v1/inventory` answer `asset_owner` and `device_user` instead of `owner`, and filter on both. `POST /api/v1/inventory/assets/lookup` answers `asset_owner` instead of `owner`. The detail of an asset adds `people`: its asset owner and device user, each with `name` and `identity`.
- The `aggregate_inventory` tool of agents refuses `group_by` `owner`: group by `asset_owner` or `device_user`.
- A write that still sends `owner` is accepted, and lands on `asset_owner`, or on `device_user` for an endpoint source. The CSV import reads the `asset_owner` and `device_user` columns, and still reads `owner` as the asset owner.
- The pushes carry the asset owner only, never the device user: `x_opencti_owner` to OpenCTI, `ownerName` to OpenCRQ.

The record keeps its `owner` column, so the previous release still runs on the migrated database. A downgrade writes the text back to `owner`, the asset owner first, but does not bring the deleted suggestions back. See [Read everything known about an asset](/xtm-one/use/ctem-asset/).

### XTM One 1.261215.0

**Findings pushes read every open finding.** No migration. The findings pushes to OpenCTI, OpenCRQ and OpenAEV read every open finding the sync selects, page by page, until their read budget of 600 seconds. Before, they stopped at 20,000 findings for OpenCTI and 50,000 for OpenCRQ and OpenAEV. A read cut by the budget resumes at the next run where it stopped, and withdraws nothing. On a platform with many findings, give the worker memory headroom before you upgrade, and watch the first full run of the signals destinations.

### XTM One 1.261214.0

**Former forms of the API refused.** The migrations rewrite the stored values, but a script, a module or a partner that still sends a former form now gets an error, or is ignored. Update them before you upgrade:

- A platform that registers as `openbas` or `opengrc` is refused with `422`, and a message that names the current identifier, `openaev` or `opencrq`.
- Platform Health answers only under `/api/v1/health`: `/api/v1/concierge` answers `404`.
- The lists that filter by owner read that filter from `vis` only: `mine`, `shared`, `company` or `all`. They ignore `visibility` and `ownership`, and return their default, `all`. The background tasks of a chat ignore their former `scope`, and default to `mine`. The other `scope` parameters stay, such as `own` or `shared` on the conversation list. An unknown `vis` answers `422`.
- `POST /api/v1/chat/conversations/{id}/messages` ignores `images`: the model no longer sees them. Upload the files, then send their IDs in `file_ids`.
- A chat message whose `builtin_tool_ids` names an unknown built-in tool answers `422`, with the valid IDs. `ga_builtin_tool_ids` of `PUT /api/v1/settings/preferences` refuses an ID that is not a group. The migration `u5257bltnids01` rewrites the stored IDs.
- An assignment refuses `use_knowledge_bases`, `write_knowledge_base_enabled` and `target_knowledge_base_id` with `422`: send `read_knowledge_base_ids` and `write_knowledge_base_ids`. Its integration event trigger refuses `event_type`: send `event`.
- `image_model` of the platform settings refuses a retired DALL-E model with `422`, instead of replacing it. The `platform_logo_url` setting is removed: `platform_logo` takes an absolute `http` or `https` URL.
- The organization and inventory tools of agents answer only to their current names, such as `get_organization` for `get_organization_context`. The migration `r5251toolnames01` rewrites the stored tool lists: update the instructions that name a former tool.
- The phone notification kinds `hitl`, `flow_hitl` and `work_item_waiting` are now all `decision`. The migration `s5257mutekind01` moves a phone that muted one of them to `decision`.
- XTM One refuses the Microsoft Teams channel notifications of subscriptions created before 2 July 2026, whose client state could be guessed. Its renewal pass replaces these subscriptions.
- The evaluation responses and exports no longer carry `speed_score` and `overall_score`. The user quota response no longer carries `user_config_notices`.
- A webhook trigger no longer reads the secret from `X-OpenCTI-Token`: a sender that sends it only there is refused with `401`. Send it in `X-Webhook-Token`, as [Start an agent from another tool with a webhook](/xtm-one/use/webhook-triggers/) shows.

**Organization context API split by domain.** No alias. The routes under `/api/v1/organization-context` are removed. Each route keeps the rest of its path under the prefix of its domain, which its first segment decides:

| First segment, after `/api/v1/organization-context` | New prefix |
| --- | --- |
| None, for the profile itself, then `injection`, `enterprise-knowledge`, `pirs` and `intelligence-policy` | `/api/v1/organization` |
| `attack-surface` | `/api/v1/signals` |
| `ticketing` | `/api/v1/cases` |
| Every other segment: the assets, asset groups, software, primary assets, owners, sources, syncs, import, changes and the OpenCRQ sync | `/api/v1/inventory` |

So `POST /api/v1/organization-context/assets/lookup` becomes `POST /api/v1/inventory/assets/lookup`. The exposure policy is under `/api/v1/exposure-policy`, and the ticket behaviors under `/api/v1/cases/ticket-behaviors`. `POST /api/v1/organization-context/setup-prompt` is removed. Update the scripts that call these routes. OpenAEV 3.261210.0 and OpenCRQ 0.261210.0 still look the assets of XTM One up at the former path, and fail: see [Compatibility matrix](/deploy/upgrade/compatibility/).

**A2A in protocol version 1.0 only.** No migration. XTM One now speaks only version 1.0 of the agent-to-agent (A2A) protocol, in both directions:

- A partner that sends `A2A-Version: 0.3` gets `Unsupported A2A protocol version '0.3'. Supported: 1.0`. The methods of version 0.3, such as `message/send` and `tasks/get`, are no longer understood.
- The agent card carries only the names of version 1.0, such as `supportedInterfaces` and `securityRequirements`. It no longer carries `url`, `preferredTransport`, `additionalInterfaces` or `security`.
- XTM One calls its outbound partners in version 1.0 only.
- A credential created for the exposure of one agent, by the former exposure switch, no longer works. A partner signs in only with the credential of an inbound **OAuth A2A** integration bound to the agent.

Before you upgrade, check that each partner speaks A2A 1.0. Give the partners of an exposed agent the credential of an integration, as [Give a partner its credential](/xtm-one/build/integrations/#give-a-partner-its-credential) shows.

**`OPENGRC_API_URL` and `CUSTOM_TOOL_DOCKER` no longer read.** No migration. XTM One ignores these former variables on the platform and the worker:

- `OPENGRC_API_URL`, the former name of `OPENCRQ_API_URL`, was read until now with a warning. A deployment that still sets it calls OpenCRQ on the URL OpenCRQ registers with. Rename it `OPENCRQ_API_URL`: xtm-docker already sets that one. See [Links to the other platforms](/deploy/configure/xtm-one/#links-to-the-other-platforms).
- `CUSTOM_TOOL_DOCKER=true` meant `docker` when `CUSTOM_TOOL_SANDBOX` was unset. Unset, `CUSTOM_TOOL_SANDBOX` is now `auto`: a Docker container when the platform can start one, otherwise a restricted process. To keep Docker only, set `CUSTOM_TOOL_SANDBOX=docker` on both services. xtm-docker sets `CUSTOM_TOOL_SANDBOX` from `XTM_ONE_CUSTOM_TOOL_SANDBOX`, so nothing changes there. See [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

The same release no longer reads `DECISION_LINK_PREVIOUS_SECRETS` and `WORK_ITEM_DECISION_UNSEEN_HOURS`. Remove them if you set them. A decision link, `/decide/<token>`, signed with a former `SECRET_KEY` stops working.

**CTEM access through role capabilities.** The CTEM access of a group becomes a role the group carries. Three capabilities make it up: **View CTEM signals**, **View CTEM cases** and **Decide on CTEM cases**. The migrations keep what each person could do, and widen reading:

- `r5157ctemroles01` creates two built-in roles: CTEM Viewer, with both views, and CTEM Operator, with the three capabilities. A group that could view gets CTEM Viewer, and a group that could decide gets CTEM Operator.
- `u5243defview01` gives the Default role both views, never deciding. It creates the All users group, which carries the Default role and holds every account.

So a person whose groups carry no CTEM role can now read the CTEM signals and cases. Nobody loses a right. A script that set the CTEM access of a group must now give it a role, in **Administration** > **Users and groups** > **Roles**. To limit reading to the groups that had it, take both views off the Default role after the upgrade. See [How access works in XTM One](/xtm-one/concepts/access/).

The same release pushes assets to OpenCRQ only when OpenCRQ can match them with the assets it already holds, and pushes findings only with them. OpenCRQ 0.261210.0 cannot: see [Compatibility matrix](/deploy/upgrade/compatibility/). After the upgrade, XTM One runs each enabled OpenCRQ asset sync that is not paused again once, reading every detail, so a host recorded twice merges into one asset. A paused sync reads every detail at its first run after an administrator saves it again.

### XTM One 1.261210.1

**stdio MCP servers off by default.** No migration. A stdio MCP server is a command, such as an `npx` or `uvx` package, that XTM One starts as a process in its own container. Now XTM One starts none, the saved ones included, unless `DISABLE_STDIO_MCP_SERVERS` is `false` on the platform and the worker:

- Testing a saved stdio server or one of its tools, or refreshing its tools, fails with `Cannot start MCP server: stdio MCP servers are disabled on this platform. Use a Streamable HTTP or SSE server instead.`
- In a chat or a run, XTM One leaves the server out: the agent runs without its tools, and is told the server is disabled on this platform.
- XTM One refuses a new stdio server, and a switch to stdio, from the form, an import, the catalog or the agent builder.
- The agent builder now creates Streamable HTTP servers by default.
- XTM One logs each refused start at the `WARNING` level, with `Refused to start stdio MCP server` and the server's name and id.

Streamable HTTP and SSE servers are not affected. Before you upgrade, check whether your agents use a **Subprocess (stdio)** server, and move it to Streamable HTTP or SSE where you can. Otherwise, set `DISABLE_STDIO_MCP_SERVERS=false` on both services of XTM One. xtm-docker does not set it: put it in `docker-compose.override.yml`, as [Keep stdio MCP servers off in XTM One](/deploy/operate/harden/#keep-stdio-mcp-servers-off-in-xtm-one) shows. No field of **Settings** changes it.

The same release no longer reads `CHAT_TURN_HANDOFF_TOOL_CALLS` and `CHAT_TURN_HANDOFF_MINUTES`, added in 1.261210.0: it withdraws the hand-off of long chat turns to the agent's work-item inbox. Remove them if you set them.

After the upgrade, the worker writes once the CTEM signal sources and routes that match the current profile of the primary organization. The log line `CTEM #4686 signal sources and routes at upgrade` gives their counts. The profile's exclusions still apply, so no source records more than before. No action is needed.

### XTM One 1.261210.0

**Single sign-on and SCIM require the Enterprise Edition.** No migration. OpenID Connect, SAML and the XTM Hub sign-in now work only while XTM One is in Enterprise Edition. It gets it from an XTM One license, or from a connected platform in Enterprise Edition. Without it, XTM One keeps the stored configuration, but:

- The sign-in page offers no provider, and password sign-in is on, even where **Local Authentication** was turned off.
- An account created through single sign-on has no password. An administrator gives it one on the account's page, or the person uses **Forgot password?** on the sign-in page.
- That password stops working once the Enterprise Edition is back: the person signs in through the identity provider again.
- SCIM only reads, deactivates and deletes accounts. Its other calls answer `403`, and you cannot generate a new SCIM token.

The stored configuration applies again as soon as the Enterprise Edition is back, with no restart. Before you upgrade a deployment without the Enterprise Edition that uses single sign-on or SCIM, activate it: see [Activate the Enterprise Edition](/xtm-one/administer/editions/#activate-the-enterprise-edition). Otherwise, check that you can sign in as the account of `ADMIN_EMAIL`, with `ADMIN_PASSWORD`. In xtm-docker, they come from `XTM_ADMIN_EMAIL` and `XTM_ONE_ADMIN_PASSWORD` in `.env`. See [Single sign-on without the Enterprise Edition](/xtm-one/administer/sso/#single-sign-on-without-the-enterprise-edition).

The same release moves more trace payloads to S3. Unset, `TRACE_PAYLOAD_OFFLOAD_THRESHOLD_BYTES` is now 64 KiB when `S3_SECRET_KEY` or `S3_USE_AWS_ROLE` is set, and stays 1 MiB otherwise. A payload larger than this threshold goes to the S3 bucket instead of the database. xtm-docker gives XTM One its S3 keys, so 64 KiB applies there. To keep 1 MiB, set `TRACE_PAYLOAD_OFFLOAD_THRESHOLD_BYTES=1048576` on the platform and the worker. Archiving the expired traces to S3 stays off until an administrator turns on **Archive expired traces**, in **Settings** > **Usage and quotas** > **Observability**.

### XTM One 1.261209.0

**Unmatched CTEM signals kept.** No migration. From 1.261129.0 to 1.261207.4, the hourly retention pass deleted an unmatched CTEM signal 30 days after its last sighting. Now it never deletes one: an unmatched signal stays until the scope gate places it. When your inventory changes, every unmatched signal is decided again, whatever its age. The **Unmatched CTEM signals (days)** field and `CTEM_SIGNAL_UNMATCHED_RETENTION_DAYS` still exist, but change nothing. The pass still deletes the discarded and watchlist signals past their window. No action is needed. See [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/).

The same release runs the CTEM background passes and the scheduled syncs of the organization context in the worker, off the processes that answer people. The web processes take them over only while no worker signals that it is alive. `BACKGROUND_WORK_IN_WORKER=false` keeps them in the web processes. No action is needed: see [Size the platform and the worker](/deploy/configure/xtm-one/#size-the-platform-and-the-worker).

### XTM One 1.261207.0

**A shared agent's runs charged to its owner.** No migration. Before, a run counted against the quota of the person who started it. Now a run of a personal agent shared with others counts against its owner's quota. This holds on every path: chat, assignment, delegated task, channel, extension and Agent-to-Agent. The owner's group limits apply, and the counters of the person who uses the agent do not move. A company-managed agent still charges the person who uses it. From 1.261228.0, its owner carries its quota and cost too: see [XTM One 1.261228.0](#xtm-one-1-261228-0). From 1.261231.0, a run that a person starts counts against that person's quota again: see [XTM One 1.261231.0](#xtm-one-1-261231-0). Before you upgrade, check the quotas of the people whose agents others use, in **Settings** > **Usage and quotas** > **Quotas**. See [Usage and quotas](/xtm-one/administer/settings/#usage-and-quotas).

The same release adds roles, in **Administration** > **Users and groups** > **Roles**. A group carries roles, and a role carries capabilities, such as chatting. The migration `r4093roles01` creates two built-in roles, Administrator and Default. A person whose groups carry no role gets Default, the platform's default role, which keeps what they could do before. No action is needed. A chat request for an account without the chat capability answers `403`, with `"code": "capability_missing"` and `"capability": "chat.use"`.

### XTM One 1.261204.0

**Model catalog read from GitHub.** No migration. XTM One no longer ships LiteLLM's catalog of models, `model_prices_and_context_window.json`, which gives each model's type and context window. The scheduler of `xtm-one` reads it from `raw.githubusercontent.com` once started, then every `MODEL_PRICES_GIT_SYNC_INTERVAL_MINUTES` (`360`). Before you upgrade, let `xtm-one` reach that host, directly or through `HTTPS_PROXY`. Until it reads a catalog, XTM One treats every model as able to chat, and takes the context windows from its own tables by model family. `MODEL_PRICES_GIT_SYNC_TARGET_PATH` is removed: the catalog is stored in the database. The default file is now on LiteLLM's `main` branch. See [Language models](/deploy/configure/xtm-one/#language-models).

**Filigran XTM One instead of Filigran Copilot.** No migration. A platform started with `PLATFORM_MODE=copilot` and no name, in **Settings** or in `PLATFORM_NAME`, is now called Filigran XTM One, with its logos, instead of Filigran Copilot. Unset, `SMTP_FROM_NAME` now signs the emails `Filigran XTM One` instead of `Filigran Copilot`, in every mode. xtm-docker does not set it. To keep the previous name, set `PLATFORM_NAME` or `SMTP_FROM_NAME` on the platform and the worker. See [Mail](/deploy/configure/xtm-one/#mail).

### XTM One 1.261203.0

**A shared agent lends its owner's integrations in chats too.** No backfill. Before, the people a personal agent is shared with used its owner's personal integrations in the agent's runs, but in their chats only once the owner lent them. Now a shared agent lends every personal integration of its owner that it binds, on every path, chats included, unless it is withheld: the people it is shared with act with the owner's account. A company-managed agent lends nothing, and a per-user integration keeps each person on their own account.

At the upgrade, each owner of a shared agent that now lends what it did not gets one notification, from **Sharing**. It names the agents and the integrations now lent, and opens the settings of the first agent. To keep an integration out, turn its switch off in the **Lent to the people this agent is shared with** card of the agent's **Configuration** > **General**. Anyone who can edit the agent can withhold an integration; only its owner can lend it again. Before you upgrade, tell the owners of shared agents to check this card after the upgrade. See [Share agents and resources](/xtm-one/build/sharing/).

**OpenSandbox images under their published names.** No migration. By default, XTM One now asks the OpenSandbox server for `docker.io/xtmone/sandbox-python:0.9` and `docker.io/xtmone/sandbox-nodejs:0.9`, instead of `sandbox-python:0.9` and `sandbox-nodejs:0.9`. The images are the same. The server pulls an image only when its container engine does not have it, so an amd64 host no longer needs to build or retag them. A deployment that sets `OPENSANDBOX_IMAGES` to these published images can remove it, and then follows each release.

The published images run on `linux/amd64` only. On an arm64 host, build them under the new names, such as `backend/sandbox/build-image.sh docker.io/xtmone/sandbox-python:0.9`, or set `OPENSANDBOX_IMAGES` to the names you build on the platform and the worker. Otherwise, the server pulls the amd64 image, and sandbox creation fails. On Kubernetes, a pool's image is set on the pool, not by `OPENSANDBOX_IMAGES`: nothing changes there. XTM Docker sets no images: XTM One's defaults apply there too, so the server pulls the published images on an amd64 host, and an arm64 host needs them built under the new names.

### XTM One 1.261130.0

**Evaluations run only the agents their owner sees.** No migration. Before, an administrator could add any agent of the platform to an evaluation, whoever owned it. Now an evaluation runs only the agents and flows its owner sees: their own, those shared with them or with one of their groups, and the company-managed ones. Administrators get no exception. After the upgrade, an evaluation that links another agent or flow stops:

- A launch, a replay or a resume answers `409`, with a message that names the agents and flows its owner cannot see.
- A run already queued fails with the same message when it starts.
- A scheduled launch creates no run, logs a warning, and starts at the first check after the cause is fixed.
- Creating or copying an evaluation, or adding agents to it, answers `422` for such an agent. The agent pickers of an evaluation list only those its owner sees.

Before you upgrade, review the evaluations that run agents other people own. Ask those owners to share the agents with the evaluation's owner, or remove the agents from the evaluation. The evaluations of Platform Health, which have no owner, keep running, but can no longer be copied.

The same release measures the **Execution Timeout** of an evaluation on idle time: how long a launch may go without finishing an entry. Every finished entry restarts the count, so a long launch that keeps progressing no longer fails at its timeout. The value saved stays the same, and no action is needed. A launch that does go past it fails its runs, which can be resumed where they stopped.

### XTM One 1.261129.0

**CTEM signals deleted after their retention window.** Before, a CTEM signal was deleted only by a purge of the signals, or with its organization. Now an hourly retention pass deletes the signals no source reported again for a while, by their state on the **Signals** page:

| State | Deleted after, without a new sighting | Variable |
| --- | --- | --- |
| **Discarded** | 30 days | `CTEM_SIGNAL_DISCARDED_RETENTION_DAYS` |
| **Watchlist** | 90 days | `CTEM_SIGNAL_WATCHLIST_RETENTION_DAYS` |
| **Unmatched** | 30 days | `CTEM_SIGNAL_UNMATCHED_RETENTION_DAYS` |

The pass never deletes a signal linked to a case, or one a person dismissed, and waits while a purge of every signal runs. It deletes in batches, and records one entry in the audit log for each pass that deleted signals, with the count per state. A later sighting records a deleted signal again, and the policy decides it anew. When your inventory changes, only the unmatched signals seen within their window are decided again. The older ones wait for their next sighting. From 1.261209.0, the pass keeps every unmatched signal, and a change of the inventory decides all of them again: see [1.261209.0](#xtm-one-1-261209-0).

The first passes after the upgrade delete the signals already past their window. To keep signals longer, set the variables on the platform and the worker before you upgrade, `0` keeping them. In xtm-docker, put them in `docker-compose.override.yml`, as `ASSIGNMENT_RUN_RETENTION_DAYS` in [1.261126.0](#xtm-one-1-261126-0). After the upgrade, **Discarded CTEM signals (days)**, **Watchlist CTEM signals (days)** and **Unmatched CTEM signals (days)** set the windows. They sit in the **Coordination retention** card of **Settings** > **Usage and quotas** > **Observability**, and a value saved there wins over the variable. See [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/).

The same release opens at most 10 new CTEM cases a minute in each vertical, **Cyber**, **FIMI** and **Fraud**, and the confirmed signals past this budget open in the next minutes. A signal that joins a case already open does not count, and `CTEM_CASE_OPEN_PER_MINUTE=0` removes the limit. The signals the sources push are now recorded in the background, on up to 4 PostgreSQL connections of their own. Count these connections, set by `CTEM_SIGNAL_INTAKE_DB_POOL_SIZE`, in the `max_connections` of PostgreSQL.

**Platform chat turns without an answer return an error.** No migration. This concerns the scripts and platforms that call `POST /api/v1/platform/chat/messages` with `"stream": false`. Before, a turn that ended without an answer returned `200`, with "I encountered an issue. Please try again." as the agent's answer. An input too large for the model returned `200` too, with the apology the chat shows. Now nothing is stored as the agent's message, and the turn returns an error status:

| The turn | Status | `error_type` | `retryable` |
| --- | --- | --- | --- |
| The conversation, its content or the agent's tools exceed the model's context window | `413` | `context_overflow` or `tool_overflow` | `false` |
| The provider refuses the request as too large | `413` | `request_too_large` | `false` |
| The agent ends the turn without an answer | `500` | `internal_error` | `true` |

The body carries `error_type`, `retryable`, `detail`, `last_status`, `legs` and `conversation_id`, as the other errors of this route. Update a script that reads the answer without checking the status, and send the request again only when `retryable` is `true`. With `"stream": true`, the `status: error` frame of an input too large now carries `retryable: false` too.

**Archive writes that would drop archived items refused.** No migration. From 1.261114.0 to 1.261126.1, a shared state write into an archive entry dropped the archive's oldest items to stay within the limits. Now such a write is refused, and nothing is written, unless the agent's `set_shared_state` call passes `archive_evict: true`. The refusal tells the agent to archive to a new `archive_key`, or to accept the loss. An accepted loss is named in the archive's notes, and counted in `archive_trimmed` and `archive_trimmed_chars`. A retention policy that rolls the oldest items of an entry to its archive still drops the archive's oldest items. Review the instructions of the agents that archive into one key over time.

The same release keeps one company-managed shared state entry per key for each owner agent, outside workspaces. The migration `s2938ssmanaged1` merges the entries that already share a key. The most recently updated one, an active one first, keeps the key and takes the top-level fields the others lack, and their notes. Each other entry stays readable, resolved, under `<key>#dup-` and the first 8 characters of its ID, until the retention of resolved shared state deletes it, after 90 days by default. A rollback with the downgrade does not split the merged entries. No action is needed.

### XTM One 1.261126.1

**A user's email changed by an administrator only.** No migration. People can no longer change their own email from their profile: the other modules find a person's account by this address. `PUT /api/v1/settings/preferences` now answers `422` when it carries a new address, and still accepts the current one. Update a script that changed emails through that route: it must call `PUT /api/v1/users/{user_id}/email` with `{"email": "jane.doe@example.com"}`, as an administrator. In the interface, an administrator changes it in the **Email** card of the user's page: see [A user's page](/xtm-one/concepts/access/#a-user-s-page).

- It applies to single sign-on accounts too, to align them with the identity provider.
- The account of `ADMIN_EMAIL` keeps its email, and no other account can take that address.
- A password reset link stops working once the account's email is no longer the address it was sent to.
- With a mail server configured, the old and the new address both get a notice.

The same release drops the `evaluations.speed_tolerance` column, which no recent release reads: every evaluation keeps its tolerance in `performance_tolerance`. No action is needed.

**OpenSandbox images 0.9.** By default, XTM One now asks the OpenSandbox server for `sandbox-python:0.9` and `sandbox-nodejs:0.9`, instead of `0.6` for both; 1.261119.0 and 1.261119.1 asked for `0.7` and `0.8`. The Python image adds PyYAML, openpyxl, XlsxWriter, pypdf and pypdfium2 to the code interpreter. Before you upgrade, check that the server can pull or find them: they are published as `xtmone/sandbox-python` and `xtmone/sandbox-nodejs`, or built with `backend/sandbox/build-image.sh`. Otherwise, sandbox creation fails. To keep the previous images, set `OPENSANDBOX_IMAGES=python:sandbox-python:0.6,nodejs:sandbox-nodejs:0.6` on the platform and the worker. On Kubernetes, move each pool's image too. XTM Docker up to its generation 0 set its own images, `docker.io/xtmone/sandbox-python:0.4` and `docker.io/xtmone/sandbox-nodejs:0.4`, in `XTM_ONE_OPENSANDBOX_IMAGES`. Its generation 1 sets none, so XTM One's defaults apply: see [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

### XTM One 1.261126.0

**Finished runs deleted after 90 days.** Before, XTM One kept every run of **Operations** > **Executions** until an administrator purged them. Now an hourly retention pass deletes a finished run (completed, failed, skipped or cancelled) 90 days after it ended, and records the count in the audit log. It never deletes a run that is still working or waiting for a person, that holds the claim of an open work item or a shared state lease, that has a background task still pending or running, or whose child run is kept. To keep runs longer, set `ASSIGNMENT_RUN_RETENTION_DAYS` on the platform and the worker before you upgrade, `0` keeping every run. In xtm-docker, put it in `docker-compose.override.yml`:

```yaml
services:
  xtm-one:
    environment:
      - ASSIGNMENT_RUN_RETENTION_DAYS=365
  xtm-one-worker:
    environment:
      - ASSIGNMENT_RUN_RETENTION_DAYS=365
```

After the upgrade, **Runs (days)**, in the **Coordination retention** card of **Settings** > **Usage and quotas** > **Observability**, sets the window, and a value saved there wins over the variable. The same card sets the windows of closed work items and resolved shared state, whose defaults, `WORK_ITEM_RESOLVED_RETENTION_DAYS` and `SHARED_STATE_RESOLVED_RETENTION_DAYS`, go from 30 to 90 days: they are kept longer, with no action needed. See [Review what agents did](/xtm-one/use/work-history/).

**Filigran AI Gateway offered on every deployment.** No migration. An administrator adds a Filigran AI Gateway provider in **Settings** > **AI and models** > **Models**, on every deployment, without a feature flag. A `FILIGRAN_GATEWAY_PROVIDER` value left in `ENABLED_FEATURES` is logged as unknown at start and ignored: remove it. The gateway's throttles also slow assignments down now:

- A run that meets the gateway's throttle or its load shedding backs its assignment off, as a provider's rate limit (HTTP 429) already did.
- A chat call to the gateway is sent at most 6 times, instead of up to 18.
- An error marked `x-should-retry: false`, such as a spent gateway quota, fails at once on every OpenAI-compatible provider instead of after 5 retries.

### XTM One 1.261116.0

**Built-in web search on Brave Search.** Google Custom Search, the built-in web search that `BUILTIN_GOOGLE_SEARCH_API_KEY` turns on, is closed to new customers and stops on 1 January 2027. Before that date, create a key in the Brave Search API dashboard, and set it as `BUILTIN_BRAVE_SEARCH_API_KEY` on the platform and the worker. XTM One sets up one built-in web search: Brave Search when this key is set, otherwise Google. With both keys set, it removes the built-in Google Search integration at the next start. The web and image tools of Brave Search also answer to the names of the Google tools, `search_google_web` and `search_google_images`, so the instructions that name them keep working.

### XTM One 1.261114.0

**Shared state limits lowered.** No migration, but the platform trims the entries already past the new limits. The size of a shared state value counts the characters of its JSON. Agents now get a warning when they read back a value past 32,768 characters (was 65,536). A write that leaves a value past 65,536 characters (was 524,288) is refused, unless it makes the value smaller. A write that makes a top-level list longer than 500 items is refused too, while there was no cap before. A write to an archive entry drops its oldest items instead of being refused, unless the items it archives pass the limit on their own. From 1.261129.0, it is refused unless the agent accepts the loss: see [XTM One 1.261129.0](#xtm-one-1-261129-0). The scheduler compacts the entries already past either limit: it drops the oldest items of their lists, and adds a note to the entry with the count. The items an archive write moved are deleted after 14 days (was 30). To keep the previous limits, set these variables on the platform and the worker before you upgrade, `0` turning the list cap off:

```bash
SHARED_STATE_VALUE_SOFT_LIMIT_CHARS=65536
SHARED_STATE_VALUE_HARD_LIMIT_CHARS=524288
SHARED_STATE_LIST_MAX_ITEMS=0
SHARED_STATE_ARCHIVE_RETENTION_DAYS=30
```

See [Review what agents did](/xtm-one/use/work-history/) for what shared state holds.

**OpenSandbox images 0.6.** By default, XTM One 1.261114.0 asks the OpenSandbox server for `sandbox-python:0.6` and `sandbox-nodejs:0.6`, instead of `sandbox-python:0.5` and `sandbox-nodejs:0.4`; XTM One 1.261119.1 asks for `sandbox-python:0.8` and `sandbox-nodejs:0.8`. xtm-docker up to its generation 0 set `OPENSANDBOX_IMAGES` to the 0.4 images, so there the default did not apply; its generation 1 sets none. `sandbox-python:0.6` adds PyAV, which decodes the frames of a video in the code interpreter. Before you upgrade, check that the server can pull or find them: they are published as `xtmone/sandbox-python` and `xtmone/sandbox-nodejs`, or built with `backend/sandbox/build-image.sh`. Otherwise, sandbox creation fails. To keep the previous images, set `OPENSANDBOX_IMAGES=python:sandbox-python:0.5,nodejs:sandbox-nodejs:0.4` on the platform and the worker: both stay published. On Kubernetes, a pool's image is set on the pool, not by `OPENSANDBOX_IMAGES`: move it to the new image with the default.

### XTM One 1.261112.0

**Chat over HTTP: HTTP/2 at the reverse proxy.** No migration. The web chat, the rails of the deck and video studios, voice mode and the Office add-in no longer use a WebSocket: they stream over HTTP, as server-sent events, under `/api/v1/web/chat`. Every open tab holds its own streams, and a browser opens 6 HTTP/1.1 connections per host at most. Behind a proxy that speaks only HTTP/1.1 to browsers, a few open tabs use them all up and the app stops loading. Before you upgrade, check three settings of the proxy in front of XTM One:

- HTTP/2 between browsers and the proxy. The proxy may still reach XTM One over HTTP/1.1.
- No response buffering for `/api/`, or an answer shows only once it is complete. Nginx honours the `X-Accel-Buffering: no` header XTM One sends on the chat streams; another proxy needs the setting.
- A read timeout above 15 seconds: an idle stream writes a keep-alive every 15 seconds. An agent's answer can take minutes, so keep 300 seconds.

In Nginx 1.25.1 and later, the server block of XTM One in [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/) becomes:

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name xtm-one.example.com;
    # certificates, client_max_body_size and location / as before, with:
    #   proxy_buffering    off;
    #   proxy_read_timeout 300s;
}
```

Before Nginx 1.25.1, write `listen 443 ssl http2;` instead of the `http2 on;` line. The proxy keeps forwarding the WebSocket upgrade: XTM One Desktop, runners and relays still connect over WebSocket, and fall back to slower HTTP polling without it.

**Chat WebSocket removed from the API.** A script that opened `WS /api/v1/chat/conversations/{id}/ws` must move to the HTTP routes:

| Before | Now |
| --- | --- |
| Open the WebSocket with the session token in `?token=` | Send the session token as `Authorization: Bearer`. These routes accept a web session only, and refuse an API key or a platform token with `403` |
| Send a message frame on the socket | `POST /api/v1/web/chat/messages`, with `content` and `conversation_id`. The response streams the same frames as server-sent events |
| Keep the socket open to follow the conversation | `GET /api/v1/web/chat/conversations/{id}/events` |
| Stop, Continue now, steering and approvals as frames | A `POST` each, under `/api/v1/web/chat/messages/`: `cancel`, `skip-wait`, `steer` and `approve` |
| `ping` and `pong` frames | None. An idle stream writes a keep-alive comment every 15 seconds |
| Close code `4003` | HTTP `403`, with `code` `chat_unavailable` or `terms_required` |
| An `error` frame for a send refused before it starts | An HTTP error with `detail` |
| The session ends while the socket is open | A `session_expired` frame, then the end of the stream |

A script that authenticates with an API key keeps `POST /api/v1/chat/conversations/{id}/messages`, which is unchanged. See the [XTM One chat API](/develop/apis/chat/).

**GitHub Copilot and Cursor removed from AI adoption.** **AI Adoption** now follows the agentic AI of XTM One alone: it keeps its **Overview** and **Adoption Gaps** tabs, and its configuration card leaves **Settings** > **Usage and quotas** > **Observability**. The migration `x11380devadopt1` deletes the GitHub Copilot and Cursor keys, the mapping of people to their GitHub logins and Cursor emails, and the metrics collected from both. The routes under `/api/v1/ai-external-keys` are removed. A rollback with the downgrade does not bring the data back: only the database backup taken before the upgrade does. The same release removes focus mode: the focus mode choices of people and groups are no longer used, and `x11380focdrop1` drops them. No action is needed for either.

### XTM One 1.261110.2

**On/off switches of `.env` reach the containers.** This concerns the Docker Compose file of the module, which runs XTM One on its own host. xtm-docker and Kubernetes deployments are unchanged. Before, that file passed a fixed list of variables, so most on/off switches of `.env.sample` did nothing in `.env`. It now passes them all to `platform`, `worker` and `worker-preview`: `DISABLE_CUSTOM_TOOLS`, `MCP_DCR_ENABLED`, `PROMETHEUS_ENABLED`, `ASSIGNMENT_QUEUE_ENABLED` and the others. Only `DEBUG`, `A2A_ALLOW_INSECURE_LOOPBACK` and `TRUST_PROXY_HEADERS` stay out.

A switch your `.env` sets applies at the next `docker compose up -d`. A switch that is also in **Administration** > **Settings** > **Access and security** of XTM One then shows read-only there: the variable wins until you remove it. A blank value counts as unset, and no longer stops the startup. Before you upgrade, list the switches your `.env` sets, and remove those you do not want applied:

```bash
grep -E '^[A-Z_]+=(true|false)' .env
```

**The custom tool sandbox of `.env.sample` takes effect.** The same file now also passes `CUSTOM_TOOL_SANDBOX`, `OPENSANDBOX_DOMAIN`, `OPENSANDBOX_PROTOCOL`, `OPENSANDBOX_API_KEY`, `OPENSANDBOX_USE_SERVER_PROXY` and `OPENSANDBOX_NETWORK_ALLOW`, but not `OPENSANDBOX_IMAGES`. `.env.sample` sets `CUSTOM_TOOL_SANDBOX=opensandbox`, which had no effect in 1.261030.0. Once you turn them on, custom tools fail unless the `opensandbox` service runs, with `Custom tool sandbox is set to 'opensandbox' but the OpenSandbox server is not reachable`, and the code interpreter with a message that starts with `Code interpreter sandbox is set to 'opensandbox'`. Run that service with its profile, or set `CUSTOM_TOOL_SANDBOX=auto`: see the [OpenSandbox](/reference/xtm-one/configuration/#opensandbox) settings. A `docker-compose.override.yml` that passed these variables to `platform`, `worker` and `worker-preview` can drop them, but keeps `OPENSANDBOX_IMAGES` if it sets it.

**New OpenSandbox images.** By default, XTM One now asks the OpenSandbox server for `sandbox-python:0.5` and `sandbox-nodejs:0.4`, instead of `0.3` for both. The server must pull or find them. They are published as `xtmone/sandbox-python` and `xtmone/sandbox-nodejs`, or built with `backend/sandbox/build-image.sh`. Otherwise, sandbox creation fails. To keep the previous images, set `OPENSANDBOX_IMAGES=python:sandbox-python:0.3,nodejs:sandbox-nodejs:0.3` on the platform and the worker: `0.3` stays published. On Kubernetes, a pool's image is set on the pool, not by `OPENSANDBOX_IMAGES`.

**Sign-in through platform registration only.** In 1.261030.0, an application registered at `/mcp/oauth/register` with the `openid` scope got ID tokens, and could sign people in with their XTM One account. It no longer gets them: only the sign-in client of a registered platform, `xtm-platform-<identifier>`, gets OpenID Connect. Register such an application as a platform instead, with `POST /api/v1/platform/register`:

- Authenticate with `PLATFORM_REGISTRATION_TOKEN`. The published default token gets no sign-in client.
- Send its callbacks in `sign_in_redirect_uris`, on the origin of its own `platform_url`. The answer gives its client ID in `sign_in_client_id`.
- Sending `[]` removes the client, and so does unregistering or purging the platform. A platform whose registration is not active signs nobody in.

Such a sign-in shows no consent page, and the audit log records it with `"consent": false`. Its token answer has no `refresh_token`. Its `access_token` is bound to the client, and no Model Context Protocol (MCP) endpoint accepts it: rely on the ID token only. An administrator who impersonates someone is never signed in to a module as them. MCP clients have nothing to change.

**Slack senders identified by their own member ID.** No action is needed. Before, the Slack bot identified a sender by the channel they wrote in, and could answer a member as another account. The migration `s5811slackid01` removes the identities that name a channel (`slack:C…`, `slack:G…`, `slack:D…`) from the users' linked identities. The member IDs an administrator linked (`slack:U…`, `slack:W…`) stay. XTM One links a member again on their next message whose email matches an account. A member whose email matches none is unidentified, or anonymous where the bot allows it. See [How the bot knows who is talking](/xtm-one/administer/channels/#how-the-bot-knows-who-is-talking).

## What's next

- [Upgrade](/deploy/upgrade/), the procedure itself.
- [Compatibility matrix](/deploy/upgrade/compatibility/), the versions that must move together.
- [Versioning and LTS](/deploy/upgrade/lifecycle/), how versions are numbered.
