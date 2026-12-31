---
title: Tune feeds and streams
description: The platform settings that control OpenCTI feeds and streams, such as the polling interval, the URI deny list, request timeouts and per-feed limits.
sidebar_position: 8
doc_type: reference
products:
  - opencti
personas: [platform-engineer, admin, cti-lead]
owner: docs-opencti
no_screenshot: "These options are configuration keys of the platform, set outside the interface."
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/import/advanced-feed-configuration/
---

This page lists the platform settings that change how the built-in feeds, TAXII push collections and OpenCTI streams run: which URLs they may call, how often they poll, how long they wait and how much they accept. They are configuration keys of the platform, not settings of a feed, so an administrator sets them for every feed at once. Each key has an environment variable, its name in upper case with `__` between levels: set it in Docker, or set the key in `config/production.json`. The [configuration reference](/reference/opencti/configuration/#engines-schedules-and-managers) lists every key of your version.

::diagram{id=opencti-feed-options-ingestion}

## URI deny list

::::only{opencti=">=7.260811"}
The deny list stops feeds from calling hosts you do not want the platform to reach, such as internal services. It applies to OpenCTI streams and to TAXII, RSS, CSV and JSON feeds. Creating a feed, changing its URL or testing it with a denied URL fails with `This URI is not allowed for ingestion.` The same list also restricts the URL of webhook notifiers.

| Key | Environment variable | Default |
| --- | --- | --- |
| `app:uri_deny_list` | `APP__URI_DENY_LIST` | `[]` |
| `ingestion_manager:uri_deny_list` | `INGESTION_MANAGER__URI_DENY_LIST` | none |

The platform combines both lists. Each holds host patterns, as a JSON array in the environment variable:

```bash
APP__URI_DENY_LIST='["internal-service.local","*.corp.internal","localhost:4200"]'
```

| Pattern | Denies |
| --- | --- |
| `mydomain.com` | Any URL on that host, whatever its port |
| `*.mydomain.com` | Every subdomain of `mydomain.com`, and `mydomain.com` itself |
| `localhost:4200` | That host on that port only |

Matching ignores case. A JSON feed also checks each redirect the source answers with, the URL after it puts its variables in, and each next link it follows, so neither a redirect nor a variable can lead it to a denied host.

:::only{opencti=">=7.261207"}
The TAXII, RSS and CSV feeds check each redirect too, at each run, and so does the test of a CSV feed. A redirect to a denied host fails the fetch with `This URI is not allowed for ingestion.`, and the feed's **Logs** show the failure.
:::
::::

::::only{opencti="<7.260811"}
This version has no URI deny list: restrict the hosts the platform can reach with your network rules.
::::

## Ingestion manager

The ingestion manager polls the TAXII, RSS, CSV and JSON feeds.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `ingestion_manager:enabled` | `INGESTION_MANAGER__ENABLED` | `true` | Turns the polling of every feed on or off |
| `ingestion_manager:interval` | `INGESTION_MANAGER__INTERVAL` | `30000` | Time between two checks of the running feeds, in milliseconds. A feed's **Schedule period** can only make it run less often |
| `ingestion_manager:lock_key` | `INGESTION_MANAGER__LOCK_KEY` | `ingestion_manager_lock` | Redis lock that lets only one platform node poll at a time |

::::only{opencti=">=7.260811"}
| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `ingestion_manager:feed:request_timeout` | `INGESTION_MANAGER__FEED__REQUEST_TIMEOUT` | `300000` | Time a feed waits for the source to answer, in milliseconds |
::::

::::only{opencti=">=7.261119"}
## Redirects

The TAXII, RSS, CSV and JSON feeds, the OpenCTI streams and the notifiers follow the redirects a source answers with, up to a limit.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `app:http:max_redirects` | `APP__HTTP__MAX_REDIRECTS` | `21`, or `5` when `app:http:secure_by_default` is `true` | Number of redirects a request follows. With `0`, a request that gets a redirect fails on it, with the redirect's status code (`Request failed with status code 302`); with a higher value, a request that needs more fails with `Maximum number of redirects exceeded` |

A value that is not a whole number of zero or more falls back to the default, with a warning in the log at start. Lower the limit when you want a feed to fail rather than wander through a chain of redirects; raise it when a source sits behind several redirecting gateways. See [Secure HTTP defaults](/deploy/operate/harden/#secure-http-defaults).
::::

::::only{opencti=">=7.261127"}
## Internal destinations

The URI deny list matches the host a user enters. This check reads the address the host resolves to: the TAXII, RSS, CSV and JSON feeds, the OpenCTI streams and the webhook notifiers check it at each connection, redirects included. An address that is not a public unicast address is internal: loopback, private, link-local, carrier-grade NAT, multicast and the other reserved ranges, in IPv4 and IPv6.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `outbound_requests:block_internal_destinations` | `OUTBOUND_REQUESTS__BLOCK_INTERNAL_DESTINATIONS` | `false` | `true` refuses the connections to an internal address that the allow list does not hold. `false` lets them through and logs a warning, once per destination |
| `outbound_requests:allow_list` | `OUTBOUND_REQUESTS__ALLOW_LIST` | `[]` | Internal destinations let through: CIDR ranges, IP addresses, host names, and domains written `*.example.com`, which also covers `example.com` itself |

The environment variable takes a comma-separated list. An entry that is none of these stops the platform at start. xtm-docker sets neither key, so internal destinations stay allowed, and the platform logs at start that they will be blocked by default in an upcoming version.

A blocked feed fails its run, and its **Logs** show an error that names the feed type and the host:

```text
CSV feed: the destination feeds.corp.example.com is an internal network address. To allow it, add it to outbound_requests:allow_list (OUTBOUND_REQUESTS__ALLOW_LIST).
```

Before you turn the block on, look in the platform log for the warnings `Outbound request to an internal destination`: each names a host your users reach today, to add to the allow list. Destinations that the platform configuration sets itself, such as XTM Hub and XTM One, are not checked. See [Block the destinations on your internal network](/deploy/plan/network/#block-the-destinations-on-your-internal-network).
::::

::::only{opencti=">=7.261210"}
## Response size limit

The TAXII, RSS, CSV and JSON feeds read each answer of their source in memory, up to a limit that no key changes: the largest string the platform's Node.js runtime can hold, 536,870,888 bytes, about 512 MB. The limit counts the bytes after decompression, so a compressed answer counts at its full size. When the source announces a larger uncompressed answer in its `Content-Length` header, the request fails before the download; otherwise the download stops as soon as it goes over the limit.

A fetch that goes over the limit fails, and the feed's **Logs** show the failure with the error code `ERR_CONTENT_LENGTH_EXCEEDED`. The platform keeps polling the feed at its schedule. Ask the source for smaller answers: a file of recent entries only, or, for a TAXII feed, a page size set with `ingestion_manager:taxii_feed:limit_per_request`, as described in [TAXII feeds](#taxii-feeds).

The tests of the CSV and JSON feeds keep the downloaded data in memory until they map it, so each platform node runs two of them at a time, and one per user. Another test is refused with `Too many feed tests are running, try again in a moment`, or, when the same user already runs one, `A feed test of yours is already running, wait for it to end`. The test of a CSV feed stops its download once it has 10 lines, not counting the lines that start with the mapper's **Char to escape line**, or the empty lines when the mapper has none. When the file has a header line, it is one of the 10, so the test maps 9 lines of data at most.
::::

## TAXII feeds

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `ingestion_manager:taxii_feed:limit_per_request` | `INGESTION_MANAGER__TAXII_FEED__LIMIT_PER_REQUEST` | `0` | Maximum number of objects asked for in one poll. `0` sends no limit, so the server decides |

Set a limit when a server times out or sends answers too large to process. The feed then pages through the collection, one poll at a time.

## TAXII push

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `app:max_payload_body_size` | `APP__MAX_PAYLOAD_BODY_SIZE` | `50mb` | Largest request body the platform accepts, on its API and on the TAXII push collections. A larger push is refused |

Raise it when partners push large bundles in one request, and check that your reverse proxy accepts the same size.

:::only{opencti=">=7.261119"}
Unset, the limit falls to `10mb` when `app:http:secure_by_default` is `true`: see [Secure HTTP defaults](/deploy/operate/harden/#secure-http-defaults). The TAXII API root, `/taxii2/root/`, advertises the limit in bytes as `max_content_length`, so that a TAXII client knows how large a push the platform accepts.
:::

## RSS feeds

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `ingestion_manager:rss_feed:min_interval_minutes` | `INGESTION_MANAGER__RSS_FEED__MIN_INTERVAL_MINUTES` | `5` | Minimum time between two fetches of the same RSS feed, in minutes, also after a failure |
| `ingestion_manager:rss_feed:user_agent` | `INGESTION_MANAGER__RSS_FEED__USER_AGENT` | A Firefox user agent | `User-Agent` header sent to RSS sources |

The default user agent is a browser one, because some sites reject other clients. Change it if a site still refuses the platform's requests.

## CSV feeds

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `ingestion_manager:csv_feed:min_interval_minutes` | `INGESTION_MANAGER__CSV_FEED__MIN_INTERVAL_MINUTES` | `5` | Minimum time between two fetches of the same CSV feed, in minutes, also after a failure |
| `app:csv_ingestion:max_bundle_size` | `APP__CSV_INGESTION__MAX_BUNDLE_SIZE` | `1000` | Number of objects in each bundle a CSV import sends to the workers. The objects of one line always travel in the same bundle, so a bundle can hold a few more |

::::only{opencti=">=7.261229"}
## JSON feeds

A JSON feed maps each answer of its source with a JSON mapper. One key decides whether that mapper may compute values with formulas: variables, and complex attributes (`complex_path`) whose value a JavaScript expression computes.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `json_mapper:enable_formulas` | `JSON_MAPPER__ENABLE_FORMULAS` | `false` | `true` accepts the mappers that hold variables or complex attributes. With `false`, a JSON feed whose mapper holds one fails at each run, before it calls its source |

xtm-docker does not set the key, so formulas stay refused. A refused run shows `Feed execution failed` in the feed's **Logs**, with the reason, and the platform keeps polling the feed at its schedule. Importing a JSON feed whose mapper holds formulas fails too, and so does importing one that reuses, by name, a stored mapper that holds them. Set the key to `true` only to keep such mappers running while you rebuild them with JSON paths: see [Allow formulas in JSON mappers](/opencti/configure/mappers/json/#allow-formulas-in-json-mappers).
::::

## OpenCTI streams

The sync manager follows the remote streams of OpenCTI streams.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `sync_manager:enabled` | `SYNC_MANAGER__ENABLED` | `true` | Turns every OpenCTI stream on or off |
| `sync_manager:interval` | `SYNC_MANAGER__INTERVAL` | `10000` | How often a platform node tries to take the sync manager lock, in milliseconds. The node that holds it checks every 2 seconds, a delay fixed in the code, for streams to start or stop |
| `sync_manager:lock_key` | `SYNC_MANAGER__LOCK_KEY` | `sync_manager_lock` | Redis lock that lets only one platform node run the streams |

::::only{opencti=">=7.260811"}
| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `sync_manager:file_fetch_timeout` | `SYNC_MANAGER__FILE_FETCH_TIMEOUT` | `300000` | Time to download a file attached to a streamed object, in milliseconds |
::::

::::only{opencti=">=7.261204"}
### Large files by reference

By default, the sync manager downloads each file attached to a streamed object and puts its content inside the bundle it sends to the workers through RabbitMQ. With file reference mode on, it copies each file larger than a threshold to the platform's file storage instead, and the bundle carries only a reference to that copy. When the worker writes the object, the platform attaches the stored file to it, then deletes the copy. Only the files of created and updated objects go by reference: smaller files and the files of external references still travel inside the bundle.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `sync_manager:file_reference_mode_enabled` | `SYNC_MANAGER__FILE_REFERENCE_MODE_ENABLED` | `false` | `true` sends the large files of every OpenCTI stream by reference |
| `sync_manager:file_reference_mode_size_threshold_kb` | `SYNC_MANAGER__FILE_REFERENCE_MODE_SIZE_THRESHOLD_KB` | `5000` | Size above which a file goes by reference, in KB |
| `sync_manager:file_reference_mode_max_size_mb` | `SYNC_MANAGER__FILE_REFERENCE_MODE_MAX_SIZE_MB` | `5120` | Largest file sent by reference, in MB. A larger file is skipped, with a warning in the platform log |

Turn it on when the remote platform holds large files, such as malware samples or long PDF reports, that weigh on RabbitMQ and on the memory of the workers. xtm-docker sets none of these keys, so file reference mode stays off. No user can read or download the copies, whatever their capabilities.

The sync inflight cleanup manager deletes the copies that no worker used, for example when a bundle failed. It runs while file reference mode is on:

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `sync_inflight_cleanup_manager:enabled` | `SYNC_INFLIGHT_CLEANUP_MANAGER__ENABLED` | The value of `sync_manager:file_reference_mode_enabled` | Turns the cleanup on or off |
| `sync_inflight_cleanup_manager:interval` | `SYNC_INFLIGHT_CLEANUP_MANAGER__INTERVAL` | `3600000` | Time between two cleanups, in milliseconds |
| `sync_inflight_cleanup_manager:ttl` | `SYNC_INFLIGHT_CLEANUP_MANAGER__TTL` | `604800000` | Age at which the cleanup deletes a copy, in milliseconds: one week |
| `sync_inflight_cleanup_manager:lock_key` | `SYNC_INFLIGHT_CLEANUP_MANAGER__LOCK_KEY` | `sync_inflight_cleanup_manager_lock` | Redis lock that lets only one platform node clean up at a time |

The cleanup deletes a copy at that age even when its bundle still waits in the queue, so keep the TTL longer than your workers can fall behind. When you turn file reference mode off, set `sync_inflight_cleanup_manager:enabled` to `true` for one more TTL, so that the copies left behind get deleted. See [Receive large files from a stream](/opencti/use/ingest/streams/#receive-large-files-from-a-stream).
::::

## What's next

- [How intelligence gets into OpenCTI](/opencti/use/ingest/), for how feeds use these settings.
- [OpenCTI configuration](/reference/opencti/configuration/), for every configuration key.
