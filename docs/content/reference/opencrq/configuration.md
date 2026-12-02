---
title: OpenCRQ configuration
description: Every OpenCRQ configuration key of this version, with its environment variable, type,
  default and whether its block needs it, generated from the source code.
sidebar_label: Configuration
doc_type: reference
products:
  - opencrq
personas: [platform-engineer, developer]
generated: true
generator: reference:opencrq:configuration
---

::diagram{id=reference-opencrq-configuration}

OpenCRQ checks its whole configuration when it starts, against its configuration schema: a key with a wrong type, or a blank `XTM_ONE__*` key, stops the platform with a message that names it. A blank `POSTGRES__*` value passes this check, `POSTGRES__PORT` as `0`, and OpenCRQ connects with it as it is. A blank `FILE_STORAGE__*` value passes it too, and the bucket check at start then decides; a blank `FILE_STORAGE__ENDPOINT` makes OpenCRQ call Amazon S3 in `FILE_STORAGE__REGION`. XTM One is required: `XTM_ONE__URL`, `XTM_ONE__TOKEN` and `XTM_ONE__PLATFORM_URL` must be set, and the platform registers with XTM One, which also grants its edition.

OpenCRQ no longer reads `XTM__OPENCTI_URL` and `XTM__OPENAEV_URL`: a deployment that still sets them boots, and OpenCRQ ignores them. Its product switcher and its links to OpenCTI and OpenAEV open the public URL each of them gives itself, which OpenCRQ reads with the token of its connector to that module, else the URL of that connector. See [Connect the modules to each other](/deploy/configure/connect-modules/).

OpenCRQ reads an environment value made only of digits, or `true` or `false`, as a number or a boolean: a password or a token must hold other characters, or the platform refuses it at boot.

The `telemetry` block is stricter than the others: a `TELEMETRY__*` variable it does not know, such as a name of an earlier build, stops the platform too. Its table lists the variables of its two groups: usage telemetry (`TELEMETRY__USAGE__*`) and observability (`TELEMETRY__OBSERVABILITY__*`), the statistics of the database tables included.

A per-process override of the [process_manager](#process-manager) block applies to one process, and resets its block there. In the `postgres`, `http_server` or `jobs` block the override sets, a key with a default that the override leaves out takes its schema default, not the global value. Setting `PROCESS_MANAGER__SPLIT__WORKER__POSTGRES__HOST` alone gives the worker a `pool_max` of 20, whatever `POSTGRES__POOL_MAX` says. Setting `PROCESS_MANAGER__SPLIT__WORKER__JOBS__ENABLED=true` alone gives it a `max_concurrent` of 4, whatever `JOBS__MAX_CONCURRENT` says. A `PROCESS_MANAGER__SPLIT__HTTP__HTTP_SERVER__*` key resets `max_response_items` to 20,000 the same way. Set on the override every key of the block that you changed globally.
