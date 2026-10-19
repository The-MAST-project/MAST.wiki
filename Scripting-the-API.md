<!--
triggers:
  MAST_common:
    - docs/scripting-the-api.md
    - canonical.py
-->
# Scripting the API

A unit and the spectrograph are plain HTTP services answering JSON, so a script needs no MAST repository or package, only `requests`. This page gets a first call working. The full contract, with a copyable client, the SSH-tunnel helpers and two worked examples, is **[Scripting the API](https://github.com/The-MAST-project/MAST_common/blob/master/docs/scripting-the-api.md)** in MAST_common. Where this page and that guide disagree, the guide wins, and a service's own `/docs` page wins over both.

## The two services

| Service | Base URL | Drives |
|---|---|---|
| Unit | `http://mastNN:8000/mast/api/v1/unit` | one telescope: mount, focuser, stage, covers, imager, guider |
| Spectrograph | `http://mast-ns-spec:8001/mast/api/v1/spec` | DeepSpec, HighSpec, filter wheels, stages, shutter, chiller |

From outside the Neot Smadar segment, open an SSH tunnel first and talk to `127.0.0.1` (see [Access and remote work](Access-and-remote-work)). A unit does not answer ping. `GET .../unit/status` is the reachability test.

## 1. Look before you write

Open `http://mast01:8000/docs`, find the operation, press **Try it out**, and execute it. The page shows the exact URL and the JSON that came back. That settles the parameter names, the HTTP verb and the response shape in one step. `/openapi.json` is the same surface in machine-readable form.

Build on operations in the **Orchestration**, **Component interface** and **operator** groups. Never call anything in **Demonstration (parked)**.

## 2. Three rules that make a call work

1. **Arguments go in the query string** (`params=`), not a JSON body. A body is silently ignored. The one exception is the unit's `execute_assignment`.
2. **`GET` reads, `PUT` acts.** Anything that moves hardware or changes state is a `PUT`.
3. **Read `errors`, not the HTTP status.** Every answer is an envelope, `{"api_version": "1.0", "value": ..., "errors": ...}`, with exactly one of `value` / `errors` populated. HTTP 200 with a non-empty `errors` is how a call normally fails.

## 3. Know when it has finished

A `PUT` that moves hardware usually returns when the command is **accepted**, not when it is done. Each operation's `x-completion` (in `/openapi.json`) says how to tell:

- **`immediate`:** done when the response arrives.
- **`blocking`:** the response waits for the hardware, so allow a long timeout.
- **`activity:<Flag>`:** poll `status` until `<Flag>` leaves `activities_verbal`. Unit-level flags sit at the top of the status value; a component's sit under its key (`value["mount"]["activities_verbal"]`).
- **Absent:** not classified. Don't assume `immediate`. Poll the matching activity and bound the wait.

Every wait gets a timeout.

## A first script

```python
import time
import requests

BASE = "http://mast01:8000/mast/api/v1/unit"   # tunneled: http://127.0.0.1:18000/...

def call(verb, path, **params):
    r = requests.request(verb, f"{BASE}/{path}", params=params, timeout=30)
    r.raise_for_status()
    body = r.json()
    if body.get("errors"):
        raise RuntimeError(body["errors"])
    return body["value"]

def wait_for(flag, component, timeout_seconds):
    deadline = time.monotonic() + timeout_seconds
    while time.monotonic() < deadline:
        status = call("GET", "status")
        if flag not in (status[component] or {}).get("activities_verbal", []):
            return
        time.sleep(1)
    raise TimeoutError(f"{component} still {flag} after {timeout_seconds}s")

call("PUT", "mount/goto_ra_dec_j2000", ra_j2000_hours="14:39:36", dec_j2000_degs="-60:50:02")
wait_for("Slewing", "mount", timeout_seconds=180)
```

The guide's client does the same with clearer error messages, plus the tunnel. Copy that one for real work.

## Before commanding hardware

- **This moves a real telescope.** The units sit under a rolling roof that can't be operated remotely, and nothing in the software stops a script on your behalf. Whether it is safe to move is the operator's judgment.
- **Know your stop button:** `PUT .../unit/abort`, or a component's own `abort`.
- **Tell whoever is on site.** A unit that answers HTTP isn't necessarily free.

Handing the work to a coding agent? Give it the full guide, which ends with the checklist an agent should follow.
