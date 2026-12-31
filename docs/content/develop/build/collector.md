---
title: Build an OpenAEV collector
description: Write an OpenAEV collector in Python that answers the detection, prevention and logging expectations of your simulations from your security tool, run it, and read its verdicts.
doc_type: how-to
products:
  - openaev
personas: [developer, platform-engineer]
owner: docs-develop
last_reviewed: 2026-11-09
migrated_from:
  - openaev:/development/collectors/
---

This page builds a collector for a security tool OpenAEV has no collector for: the alert store of the Grand Meridian Hotels security operations center (SOC), **Meridian SOC**, which gathers the alerts of the endpoints with their process tree. At each run, the collector reads the detection and prevention expectations nobody answered for it, looks for the alerts of each one, and marks it **Detected** or **Prevented**, with the alerts as evidence. It calls the REST API of the platform only, in about 140 lines of Python, and about 50 more to answer the Logging expectations with the raw events of the store. Read [Collectors](/develop/integration-model/collectors/) first for the protocol it follows.

::diagram{id=develop-build-collector}

## Before you start

- An OpenAEV 3.261230.0 platform, here at `https://openaev.example.com`, and the identifier of the tenant the collector serves: the address of the interface shows it after the host, and a platform with one tenant has the default tenant, `2cffad3a-0001-4078-b0e2-ef74274022c3`.
- A user for the collector, with a role that grants **Manage tenant settings**, **Manage security platforms** and **Manage assessment**, and its API token from its profile.
- Injects that run through an implant, with the OpenAEV agent or an executor of your EDR, and that carry **Detection** or **Prevention** expectations: the collector matches the name of the implant's process.
- The API of your tool. Here, `https://alerts.example.com/api/alerts?parent_process=<name>` returns the alerts whose process tree holds that name, each with `id`, `title`, `action` (`blocked` or `detected`), `created_at` and `url`.
- Python 3.10 or later.

## Lay out the project

```text
meridian-soc-collector/
├── src/
│   ├── main.py
│   └── requirements.txt
└── Dockerfile
```

`src/requirements.txt`:

```text
requests~=2.33
```

## Register with a security platform

The verdicts carry the collector's name, and its security platform gives them their logo and link. The collector creates its own once, keyed on the collector's identifier, then registers with it at every run: each registration is also its heartbeat, and the interface shows it as stopped after two minutes without one.

`src/main.py`, first part:

```python
import json
import os
import time
from datetime import datetime, timezone

import requests

OPENAEV_URL = os.environ["OPENAEV_URL"].rstrip("/")
OPENAEV_TOKEN = os.environ["OPENAEV_TOKEN"]
OPENAEV_TENANT_ID = os.environ["OPENAEV_TENANT_ID"]
COLLECTOR_ID = os.environ["COLLECTOR_ID"]
COLLECTOR_NAME = os.environ.get("COLLECTOR_NAME", "Meridian SOC")
ALERTS_API_URL = os.environ["ALERTS_API_URL"].rstrip("/")
ALERTS_API_TOKEN = os.environ["ALERTS_API_TOKEN"]

API = f"{OPENAEV_URL}/api/tenants/{OPENAEV_TENANT_ID}"
HEADERS = {"Authorization": f"Bearer {OPENAEV_TOKEN}"}
PERIOD_SECONDS = 60
LOOKBACK_MINUTES = 360  # 6 hours: the default expiration is 1 hour, older injects may hold 6


def upsert_security_platform() -> str:
    response = requests.post(
        f"{API}/security_platforms/upsert",
        headers=HEADERS,
        json={
            "asset_name": "Meridian SOC",
            "asset_description": "The alert store of the Grand Meridian Hotels SOC.",
            "asset_external_reference": COLLECTOR_ID,
            "security_platform_type": "SIEM",
        },
        timeout=30,
    )
    response.raise_for_status()
    return response.json()["asset_id"]


def register(security_platform_id: str) -> None:
    registration = {
        "collector_id": COLLECTOR_ID,
        "collector_name": COLLECTOR_NAME,
        "collector_type": "grand_meridian_soc",
        "collector_period": PERIOD_SECONDS,
        "collector_security_platform": security_platform_id,
    }
    response = requests.post(
        f"{API}/collectors",
        headers=HEADERS,
        files={"input": (None, json.dumps(registration), "application/json")},
        timeout=30,
    )
    response.raise_for_status()
```

## Match the expectations with the alerts

Each pending expectation carries signatures. `parent_process_name` is the name of the implant's process for this inject and this agent, `oaev-implant-<inject>-agent-<agent>`: an alert whose process tree holds it belongs to this inject on this endpoint. A detection expectation is met by any such alert; a prevention expectation by an alert whose action was blocked, and missed when the alerts show the action ran unblocked. An expectation without alerts stays pending until it expires. The platform then closes it as **Not Detected** or **Not Prevented**, or as untested when the traces of the inject show that the payload never ran on the endpoint, or started too late for a security tool to report on it: see [Expectations](/openaev/use/expectations/). A `false` verdict on a payload that never ran does not count either: the collector cannot know whether the payload ran, so the platform replaces its verdict with an untested line. A `true` verdict always counts.

Each alert goes to the platform as a trace, with its name, its link and its date. `inject_expectation_trace_metadata` adds text details: `event_id`, which tells apart alerts of the same name, and `host`. The list of alerts of a result shows them under the alert's name; without `host`, it shows the host name of the alert's link. A collector that sends only part of the alerts it found adds `"truncated": "true"`, a string, to the metadata of one of them: the count of the result then reads `50+` instead of `50`.

`src/main.py`, second part:

```python
def pending_expectations() -> list[dict]:
    response = requests.get(
        f"{API}/injects/expectations/assets/{COLLECTOR_ID}",
        headers=HEADERS,
        params={"expiration_time": LOOKBACK_MINUTES},
        timeout=60,
    )
    response.raise_for_status()
    return response.json()


def implant_process(expectation: dict) -> str | None:
    for signature in expectation["inject_expectation_signatures"]:
        if signature["type"] == "parent_process_name":
            return signature["value"]
    return None


def alerts_for(process_name: str) -> list[dict]:
    response = requests.get(
        f"{ALERTS_API_URL}/alerts",
        headers={"Authorization": f"Bearer {ALERTS_API_TOKEN}"},
        params={"parent_process": process_name},
        timeout=30,
    )
    response.raise_for_status()
    return response.json()["alerts"]


def run_once() -> None:
    verdicts, traces = {}, []
    for expectation in pending_expectations():
        process_name = implant_process(expectation)
        alerts = alerts_for(process_name) if process_name else []
        if not alerts:
            continue
        expectation_id = expectation["inject_expectation_id"]
        if expectation["inject_expectation_type"] == "PREVENTION":
            evidence = [alert for alert in alerts if alert["action"] == "blocked"]
            success = bool(evidence)
            evidence = evidence or alerts
        else:
            evidence, success = alerts, True
        verdicts[expectation_id] = {
            "collector_id": COLLECTOR_ID,
            "is_success": success,
            "metadata": {"alert_id": evidence[0]["id"]},
        }
        traces += [
            {
                "inject_expectation_trace_expectation": expectation_id,
                "inject_expectation_trace_source_id": COLLECTOR_ID,
                "inject_expectation_trace_alert_name": alert["title"],
                "inject_expectation_trace_alert_link": alert["url"],
                "inject_expectation_trace_date": alert["created_at"],
                "inject_expectation_trace_metadata": {"event_id": str(alert["id"])},
            }
            for alert in evidence
        ]

    if verdicts:
        requests.put(
            f"{API}/injects/expectations/bulk", headers=HEADERS, json={"inputs": verdicts}, timeout=60
        ).raise_for_status()
    if traces:
        requests.post(
            f"{API}/inject-expectations-traces/bulk",
            headers=HEADERS,
            json={"expectation_traces": traces},
            timeout=60,
        ).raise_for_status()
    requests.put(
        f"{API}/collectors/{COLLECTOR_ID}",
        headers=HEADERS,
        json={"collector_last_execution": datetime.now(timezone.utc).isoformat()},
        timeout=30,
    ).raise_for_status()
    print(f"{len(verdicts)} verdict(s), {len(traces)} alert(s)")


if __name__ == "__main__":
    security_platform_id = upsert_security_platform()
    while True:
        try:
            register(security_platform_id)
            run_once()
        except requests.RequestException as error:
            print(f"Run failed, next try in {PERIOD_SECONDS} s: {error}")
        time.sleep(PERIOD_SECONDS)
```

## Run it

:::steps
1. Generate the collector's identifier once, and keep it: `python3 -c 'import uuid; print(uuid.uuid4())'`.
2. Set the variables and start the collector, as in the example below. It prints the number of verdicts at each run.
3. In OpenAEV, open :menu[Integrations], **Active** tab. The collector shows under its name, **Running**, with the time the platform last heard from it.

   ::screenshot{id=openaev-integrations-collectors-deployed alt="The Active tab of Integrations filtered on collectors lists each collector with its status and the time the platform last heard from it, next to the built-in expectation managers."}

4. Open :menu[Security platforms]: **Meridian SOC** is there, of type SIEM.
:::

:::example[Score the front-desk simulation with Meridian SOC]
The SOC of Grand Meridian Hotels wants its alert store to answer the expectations of the Velvet Harbor simulation on the front-desk workstations. A developer runs the collector next to the alert store:

```bash
cd meridian-soc-collector/src
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export OPENAEV_URL=https://openaev.example.com
export OPENAEV_TOKEN="$MERIDIAN_SOC_OPENAEV_TOKEN"
export OPENAEV_TENANT_ID=2cffad3a-0001-4078-b0e2-ef74274022c3
export COLLECTOR_ID=3c7e1a52-8d4f-4b19-a6e0-5f2b9c8d7e61
export COLLECTOR_NAME="Meridian SOC"
export ALERTS_API_URL=https://alerts.example.com/api
export ALERTS_API_TOKEN="$MERIDIAN_SOC_ALERTS_TOKEN"
python3 main.py
```

The PowerShell loader of the simulation (T1059.001) runs on `fd-paris-01` and `fd-paris-02`. The alert store holds an alert **Suspicious PowerShell from a booking attachment** on `fd-paris-01`, action `blocked`, and the same alert on `fd-paris-02`, action `detected`. At its next run, the collector writes four verdicts: `fd-paris-01` reads **Detected** and **Prevented**, `fd-paris-02` **Detected** and **Not Prevented**, each with the alert and its link to the alert store, under the security platform **Meridian SOC**.
:::

## Check that it works

- On the inject's result, the **Detection** and **Prevention** results of each endpoint name **Meridian SOC**. Their list of alerts shows the identifier of each alert and the host of the alert store, and each alert opens in the alert store from its link.
- A run that prints `0 verdict(s)` while injects ran: check that the injects ran through an implant, and that the alert store finds alerts by the process name the expectation carries.
- An HTTP 403 means the user's role lacks the capability the call needs. With `TENANT_ACCESS_DENIED` in the body, it means the user is not a member of the tenant in the path.
- An HTTP 429 means the user sent more requests a second to one endpoint than the rate limit allows, 300 by default (`openaev.ratelimit.authenticated-rps`). Wait the number of seconds of the `Retry-After` header before the next call.
- An HTTP 404 `Inject expectation not found` on the traces means one of the expectations of the batch is unknown, or belongs to another tenant than the one in the path: the platform wrote none of the batch's alerts.

## Answer the Logging expectations

A Logging expectation asks whether the attack left raw events in the tool, whatever its alerts say. The Meridian SOC collector can answer it from the event store of the SOC: here, `https://alerts.example.com/api/events?process=<name>&limit=50` returns up to 50 `events` whose process tree holds that name, each with `id`, `name`, `created_at` and `url`, and `has_more` when it found more.

OpenAEV creates a Logging expectation on an endpoint only when a collector of the tenant declares that it answers Logging, with a security platform of a type the expectation expects when it names some: without one, the inject has no Logging result at all, rather than a **Not Logged** that nothing measured. The collector declares it in its registration, which replaces the list at each run. Add the list to `register()`:

```python
        "collector_supported_expectation_types": ["DETECTION", "PREVENTION", "LOGGING"],
```

Then the collector reads its Logging expectations from their own route. On endpoints with an agent, it gets only those of the injects that ran after it declared Logging: each was prepared for the collectors able to answer it then. `inject_expectation_trace_match_type` tells how an event matched: `marker` when it carries the marker of the execution, such as the implant's process name, `source_ip` or `target_ip` when only an address of the endpoint, or of the target, within the window of the attack. The list of log events shows it as **Marker**, **Source IP** or **Target IP**.

`src/main.py`, third part, before `run_once()`:

```python
def logging_expectations() -> list[dict]:
    response = requests.get(
        f"{API}/injects/expectations/logging/{COLLECTOR_ID}", headers=HEADERS, timeout=60
    )
    response.raise_for_status()
    return response.json()


def events_for(process_name: str) -> dict:
    response = requests.get(
        f"{ALERTS_API_URL}/events",
        headers={"Authorization": f"Bearer {ALERTS_API_TOKEN}"},
        params={"process": process_name, "limit": 50},
        timeout=30,
    )
    response.raise_for_status()
    return response.json()


def logging_verdicts() -> tuple[dict, list[dict]]:
    verdicts, traces = {}, []
    for expectation in logging_expectations():
        process_name = implant_process(expectation)
        found = events_for(process_name) if process_name else {"events": []}
        if not found["events"]:
            continue
        expectation_id = expectation["inject_expectation_id"]
        verdicts[expectation_id] = {
            "collector_id": COLLECTOR_ID,
            "is_success": True,
            "metadata": {"event_id": str(found["events"][0]["id"])},
        }
        truncated = {"truncated": "true"} if found.get("has_more") else {}
        traces += [
            {
                "inject_expectation_trace_expectation": expectation_id,
                "inject_expectation_trace_source_id": COLLECTOR_ID,
                "inject_expectation_trace_alert_name": event["name"],
                "inject_expectation_trace_alert_link": event["url"],
                "inject_expectation_trace_date": event["created_at"],
                "inject_expectation_trace_match_type": "marker",
                "inject_expectation_trace_metadata": {"event_id": str(event["id"]), **truncated},
            }
            for event in found["events"]
        ]
    return verdicts, traces
```

In `run_once()`, add them to the verdicts and traces of the alerts, after the loop and before the two calls that send them:

```python
    logging_results, logging_traces = logging_verdicts()
    verdicts.update(logging_results)
    traces += logging_traces
```

An expectation without events stays pending until it expires, then reads **Not Logged**. In the example of [Run it](#run-it), the event store holds 120 events of the loader's process on `fd-paris-02`: its **Logging** result reads **Logged**, under **Meridian SOC**, with `50+` log events.

## Package it

`Dockerfile`:

```dockerfile
FROM python:3.12-slim
WORKDIR /opt/meridian-soc-collector
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ .
CMD ["python", "main.py"]
```

Pass the same variables to the container. The collector only opens outbound connections, to OpenAEV and to the alert store, so it can run next to the alert store, on another network than the platform. [Run an integration without XTM Composer](/deploy/integrations/manual/) covers running it next to the platform.

## Go further

- Answer the expectations of other injectors: their process name is `<injector type><inject>-agent-<agent>`.
- Match without a process tree: a SIEM can match the addresses of the endpoint (`source_ipv4_address`) and the time window (`start_date`, `end_date`) instead.
- Use `pyoaev`, Filigran's Python library, which wraps the registration and the run loop for the collectors of [OpenAEV-Platform/collectors](https://github.com/OpenAEV-Platform/collectors).

## What's next

- [Collectors](/develop/integration-model/collectors/), every field of the protocol.
- [Build an OpenAEV injector](/develop/build/injector/), to add the inject a collector then scores.
- [Expectations](/openaev/use/expectations/), how the verdicts show to the validation engineer.
