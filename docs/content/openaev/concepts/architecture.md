---
title: "How OpenAEV works: platform, agents, collectors and injectors"
description: What OpenAEV is made of, what its platform, agents, executors, injectors and collectors each do, and the path an inject takes from a simulation to a score.
doc_type: explanation
products:
  - openaev
personas: [validation-engineer, platform-engineer, admin]
owner: docs-platform
last_reviewed: 2026-10-31
migrated_from:
  - openaev:/deployment/platform/overview/
  - openaev:/deployment/managers/
---

OpenAEV is made of a platform, where you build scenarios and run simulations, and of integrations that act on your environment and measure its response. Agents and executors run actions on endpoints, injectors deliver injects to people and systems, and collectors read what your security tools saw. This page explains what each part does and the path an inject takes. With it, you know what to deploy and where to look when a result is missing. How OpenAEV fits in the XTM stack, next to XTM One and OpenCTI, is in [The XTM stack](/deploy/plan/architecture/).

## What OpenAEV is made of

::diagram{id=openaev-architecture-components}

| Part | What it is | Keeps data |
| --- | --- | --- |
| Platform | A Java application: the web interface, the API under `/api`, the scheduler and the built-in integrations | No |
| OpenAEV agents | Programs installed on your endpoints that run the actions of injects | No |
| Executors | The integrations that run work on endpoints: the OpenAEV agent, or a third-party agent driven through its vendor's API | No |
| Injectors | The integrations that deliver injects: built into the platform, or standalone Python processes | No |
| Collectors | Standalone Python processes that read data from your security tools and other sources | No |
| PostgreSQL | The main database, including user sessions, in the database `openaev` by default | Yes |
| Elasticsearch or OpenSearch | Search indices that the platform builds from PostgreSQL, under the prefix `openaev` by default | Yes, rebuilt from PostgreSQL |
| RabbitMQ | The queues of the injectors, and the platform's own queues of execution traces and workflows | Messages in transit |
| S3 storage (MinIO, or RustFS in xtm-docker) | Files uploaded to the platform, in the bucket `openaev` by default | Yes |

OpenAEV does not use Redis. Sessions are stored in PostgreSQL, so they survive a restart of the platform.

## The platform

The platform is the center of OpenAEV. You configure scenarios, simulations, atomic tests and integrations there, and it schedules each inject at its time. Agents, injectors and collectors connect to its API with a URL and a token, `OPENAEV_URL` and `OPENAEV_TOKEN` for the Python integrations.

The platform writes to PostgreSQL first. It then copies the data to Elasticsearch in the background, for search. A change can take a short while to appear in search results, and the indices can be rebuilt from PostgreSQL.

## Agents and executors

To act on an endpoint, OpenAEV needs an executor on it: a program that starts the actions of an inject as separate processes.

- **The OpenAEV agent** is the default executor, for Windows, Linux and macOS, on x64 and ARM64 processors. It enrolls the endpoint as an asset in the platform, fetches the jobs to run and starts an implant for each one. The implant runs the actions; the agent itself does nothing on the endpoint, so it stays neutral toward antivirus software. See [OpenAEV agents](/openaev/use/agents/).
- **A third-party agent** already on your endpoints can play the same role: CrowdStrike Falcon, SentinelOne, Tanium, Palo Alto Cortex XDR or Microsoft Defender for Endpoint with the Enterprise Edition, and Caldera in both editions. Without the license, the injects that target the agents of those five fail with a `LICENSE RESTRICTION` trace. The platform asks the vendor's API to start the implant. Each is deployed from :menu[Integrations], in the **Available** tab, as a connector instance that holds its settings. On a new platform, keys such as `executor.crowdstrike.enable` can seed that instance at the first start only. For CrowdStrike, SentinelOne, Tanium, Palo Alto Cortex XDR and Microsoft Defender for Endpoint, the platform sends its requests in batches, one action at a time per endpoint. When the vendor's API cannot be reached or refuses the request, or the payload cannot be sent in time, the agent of the inject shows an error trace that says why. The executor tries until one minute before the time limit of the inject, or until half of it when that limit is under two minutes. The limit is the inject's own **Execution threshold (minutes)**, else the default of its injector contract, else the platform's **Inject execution threshold**. With Microsoft Defender for Endpoint, an action that the endpoint has still not started when the executor stops trying also ends the agent in error, `Microsoft Defender for Endpoint did not start the action before the inject execution threshold, OpenAEV asked to cancel it`, and OpenAEV asks Defender to cancel the action; it never cancels the cleanup of an endpoint. When the API answers with a server error or does not answer in time, OpenAEV cannot know whether the payload left: the implant's report, or the inject's timeout, decides.

Microsoft Defender for Endpoint runs one Live Response session at a time on a device. Before each send, OpenAEV cancels the sessions left open on the device for more than 30 minutes by default, `EXECUTOR_MDE_STALE_PENDING_THRESHOLD_MINUTES` in the instance. It cancels a Pending session whoever started it, and an InProgress one only when OpenAEV started it. OpenAEV knows its own sessions by their comment, `OpenAEV payload execution`. When the instance sets `EXECUTOR_MDE_REQUESTOR` to the display name of the Azure App Registration, the requestor must match too, so an analyst's session that carries the same comment is never cut.

An endpoint of the executors that send in batches can stay busy: another session is open on it, or the vendor's API limits the calls. After 2 minutes, the agent of the inject gets a trace that does not end it, `Waiting: the device is busy, the payload is sent once it is free`, followed by the reason, such as `(Microsoft Defender for Endpoint: another session is open on the device)`. The error trace of an action not sent before the threshold gives the same reason. An inject queued behind an earlier action that still runs on the same endpoint gets the waiting trace too, without a reason, after 2 minutes in the queue. Past its own time limit while that action runs, it ends in error with `The payload could not be sent before the inject execution threshold (the device is saturated, 3 waiting for it)`, the number of actions waiting for the endpoint.

Each implant works in its own folder, under `runtimes/` in the agent's folder, one per inject execution. Antivirus exclusions apply to `runtimes/` only, so the actions themselves can still be detected and blocked: that is what the simulation measures. An OpenAEV agent receives at most 5 jobs at each poll by default, the oldest first: **Jobs per agent poll** in the platform parameters, or `executor.openaev.agent.max-simultaneous-jobs`.

An inject that carries documents or credentials gets an authorization code of its own when it starts. The platform passes it to the implants, in the command the executor runs, and to the external injector of the inject. With that code, they download the documents of the inject and read its credentials, and only while the inject runs. The platform keeps a hash of the code only, and deletes it when the execution of the inject ends.

Installing executors on endpoints is in [How integrations run](/deploy/integrations/how-they-run/).

## Injectors

Injectors deliver injects: they push the actions of a simulation to people and systems. Two kinds exist:

- **Built-in injectors** run inside the platform: email, phishing, media pressure, challenges, manual actions and the OpenAEV implant are always there; the OVHcloud SMS and OpenCTI injectors are deployed from :menu[Integrations]. Caldera is an executor, not an injector.
- **External injectors** are standalone Python processes, such as the HTTP query injector. Each one registers with the platform, which gives it the connection details of RabbitMQ. The injector then takes its injects from its own queue. It must be able to reach RabbitMQ under the host name the platform knows it by. An external injector that restarts registers again with its new start time: the injects its previous process had taken and not finished then fail at once, with the trace `The injector <name> restarted at <time> while executing this inject: the execution was lost. Relaunch the inject.` An injector that sends no start time leaves those injects to their timeout.

Some injectors run actions on endpoints. When they register, they tell the executors how to start them on Windows, Linux and macOS, and the executors do the rest. See [Injectors](/openaev/use/injectors/).

## Collectors

Collectors are standalone Python processes that pull data from other systems, for two purposes:

- **Measure the response to injects.** Collectors for security tools look for the alerts and logs an inject caused. They fill the detection, prevention and logging expectations; an inject gets a logging expectation only when a collector of the tenant answers logging. An endpoint detection and response (EDR) collector matches on the host name and on the name of the parent process, the implant, which contains the inject's ID. A security information and event management (SIEM) collector relies on the EDR: it confirms what the EDR collector has already matched.
- **Feed the platform.** Other collectors import assets, identities, and threat intelligence such as attack patterns and kill chains, used to build scenarios.

See [Collectors](/openaev/use/collectors/).

## The path of an inject

::diagram{id=openaev-architecture-inject-path}

Take a simulation that runs an attack technique on a group of endpoints:

1. At the time set in the simulation, the platform starts the inject and creates its expectations: for example, that the attack is prevented, detected and logged.
2. For an action on endpoints, the platform hands a job to the executor. An OpenAEV agent fetches the job from the platform. For a third-party agent, the platform calls the vendor's API.
3. On each endpoint, the agent starts an implant, which runs the actions. For an inject to people or systems, an injector delivers it instead: an email, an HTTP request, a message.
4. Your security tools see the actions, or not, and raise alerts.
5. Collectors read the alerts and logs of those tools and match them to the inject.
6. Each match fills an expectation. An expectation that nothing has filled when it expires stays unmet: the attack counts as not prevented, not detected or not logged. When the payload never ran on an endpoint, or started too late to be seen, the prevention and detection of that endpoint are closed as untested instead: they get no score, and the asset or asset group above them counts only the tested endpoints. The payload never ran when the endpoint's only traces are errors that end its run, such as an action not sent before the threshold, when a scan run without an agent stopped on a failed prerequisite, or when PowerShell refused every command for its syntax. A waiting trace is not a run. A collector's negative answer, such as **Not Detected**, then becomes an untested line. The payload started too late when it started after the expiration, or less than 20 minutes before it (half the expiration time, when that is under 40 minutes): the line reads `Untested: ran too late`. A logging expectation is not covered: unfilled, it counts as not logged. Untested is not final: an answer that arrives later scores them.

Each expectation of an inject expires after its own delay, its **Expiration time**, which you can change in the inject. The platform configuration sets the default delay, in seconds. By default, detection, prevention, logging and vulnerability expectations expire after 1 hour (`openaev.expectation.technical.expiration-time`, `3600` in the configuration OpenAEV ships; with the key unset, the platform falls back to 6 hours). A detection, prevention or logging expectation never expires before the collectors expected to answer it have polled twice: OpenAEV raises its delay to twice the longest polling period among them. Each of these types can take its own delay, with `openaev.expectation.detection.expiration-time`, `openaev.expectation.prevention.expiration-time`, `openaev.expectation.logging.expiration-time` or `openaev.expectation.vulnerability.expiration-time`. Expectations of people expire after 24 hours (`openaev.expectation.human.expiration-time`).

## Background work

Background components of the platform, its managers, keep some features working without anyone asking. The telemetry manager counts how the platform is used every hour and sends that [usage telemetry](/openaev/administer/telemetry/) to Filigran every 6 hours. The platform runs other background work, set by configuration keys:

| Work | What it does | When it runs |
| --- | --- | --- |
| Indexing | Copies the data of PostgreSQL to the Elasticsearch indices, one job for each kind of object | Every 15 seconds |
| Expectation expiration | Closes the expectations whose expiration time has passed with nothing to fill them, for each tenant where the **Expectations Expiration Manager** runs, one tenant after the other. A tenant that fails does not stop the others | Every 60 seconds (`collector.expectations-expiration-manager.interval`, in seconds) |
| Agent inactivity monitor | Checks which agents have stopped reporting | Every 5 minutes (`openaev.cron.config.agent.inactivity.monitor.interval`, in minutes) |
| Implant cleanup | Asks the endpoints of the Tanium, CrowdStrike, Palo Alto Cortex XDR and SentinelOne executors to remove the folders of implants and payloads older than 24 hours | Every 8 hours (`clean-implant-interval` of each executor, in hours); for SentinelOne, daily at 3:00 (`executor.sentinelone.clean-implant-cron`) |
| Health probes | Checks the connection to PostgreSQL, RabbitMQ, S3 storage and Elasticsearch; the health endpoint fails when one of the first three is down | Every 10 seconds (`openaev.healthcheck.connectivity-probe-interval`) |

Every key is in the [OpenAEV configuration reference](/reference/openaev/configuration/).

:::xtm-one[Registration with XTM One]
OpenAEV registers with XTM One when both `openaev.xtm.one.url` and `openaev.xtm.one.token` are set. How to connect OpenAEV to XTM One and to OpenCTI is in [Connect the modules](/deploy/configure/connect-modules/).
:::

## What's next

- [The XTM stack](/deploy/plan/architecture/): OpenAEV next to XTM One, OpenCTI and XTM Composer, and the services they share.
- [Sizing](/deploy/plan/sizing/): the machines the platform and its services need.
- [How integrations run](/deploy/integrations/how-they-run/): deploy executors, injectors and collectors.
- [Scenarios and simulations](/openaev/concepts/scenarios-simulations/) and [Injects and expectations](/openaev/concepts/injects-expectations/): what you build on this architecture.
