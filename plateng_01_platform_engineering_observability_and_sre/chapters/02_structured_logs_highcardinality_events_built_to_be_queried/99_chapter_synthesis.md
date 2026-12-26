## Chapter 2 Synthesis: Structured Logs: High-Cardinality Events Built to Be Queried

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Unit of work: one request or job"] --> B["Wrapper emits one canonical event at the end"]
    A --> C["Request ID: accept or create, forward, carry, reset"]
    B --> D["Stable fields: same name, type, unit, meaning"]
    C --> D
    N["Allow-list and short fixed codes"] --> D
    D --> E["Identifiers and grouping fields on successes and failures"]
    B --> H["Log output: P = lambda x n x s"]
    L["Level threshold and sampling rule"] --> H
    L --> M["Sample weight"]
    H --> I{"Is P greater than capacity C?"}
    I -- "yes" --> J["Backlog: late, lost or blocking logs"]
    J -- "blocked writers cause timeouts and retries" --> H
    I -- "no" --> K["Events arrive whole and on time"]
    E --> F["Filter, group, compare shares"]
    K --> F
    M --> F
    J -. "missing evidence" .-> F
    F --> G["A place to investigate, not yet a cause"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** field / **B:** sentence | You will filter, group or compute on the value | You want an optional note for a human reader | Rewording silently breaks the search |
| **A:** `event` name / **B:** variable field | The meaning is fixed, such as `charge_request` | The value changes, such as `user_id` | Every occurrence looks like a different kind of event |
| **A:** `request_id` / **B:** `user_id` | Reconstructing one request across hops | Finding or grouping one user's many requests | A request ID alone forms no useful groups |
| **A:** cardinality / **B:** volume | Counting distinct values of a field | Counting events or bytes produced | Useful identifiers get removed while repeated lines remain |
| **A:** level threshold / **B:** sampling | Deciding by seriousness whether to write | Keeping a fraction of eligible events | Assuming an `info` threshold also thins repetitive `info` events |
| **A:** sampling / **B:** buffer discard | You choose what to drop and record a weight | Overload drops lines without your choosing | Weights cannot correct unplanned loss |
| **A:** raw count / **B:** weighted total | Counting events actually stored | Estimating events that happened | Failure shares look far too high |
| **A:** canonical event / **B:** progress lines | Summarizing a finished unit of work | Answering a specific question before the work ends | Output multiplies, or hung work stays invisible |
| **A:** `except` / **B:** `finally` | Recording what went wrong | Emitting and cleaning up on every normal exit path | Failures emit nothing, or swallowed errors look successful |
| **A:** `unknown` / **B:** `success` | No evidence of the result yet | The result has been confirmed | "Sent" is reported as "done" |
| **A:** allow-list / **B:** field contents check | Controlling which field names are written | Controlling what an allowed field may hold | A secret passes through a free-text `reason` |

### Interleaved Practice Set

> [!question] Problem 1: The deploy that looks terrible  
> Every error is stored. Successes are sampled at 1 in 20. After build B ships, you see these **stored** event counts.
>
| `build_id` | `payment_method` | Errors | Successes |
| --- | --- | --- | --- |
| A | card | 24 | 396 |
| A | wallet | 6 | 99 |
| B | card | 2 | 40 |
| B | wallet | 58 | 7 |
>
> 1. Compute the raw and weighted failure shares for each build.
> 2. Find the failing group.
> 3. State what you can and cannot claim.

> [!check]- Answer & Why  
> Each stored success has weight 20 and each error has weight 1. In query terms, sum `sample_weight` instead of counting rows.
>
| Build | Raw share | Weighted share |
| --- | --- | --- |
| A | 30 / 525 = 5.7% | 30 / 9,930 = 0.30% |
| B | 60 / 107 = 56.1% | 60 / 1,000 = 6.0% |
>
> Grouping by build **and** payment method:
>
| Group | Weighted share |
| --- | --- |
| A, card | 24 / 7,944 = 0.30% |
| A, wallet | 6 / 1,986 = 0.30% |
| B, card | 2 / 802 = 0.25% |
| B, wallet | 58 / 198 = 29.3% |
>
> - **Claim:** failures concentrate in wallet requests on build B.
> - **Do not claim yet:** that the wallet code in build B is the cause. Next, group those errors by `error_type` and follow one `request_id` across services.
> - **Precision limit:** the B wallet success total rests on only 7 stored events, so 29.3% is a rough estimate.
> - **Why raw counts mislead:** unequal keep chances inflate failure shares, and here they also distort the comparison between builds.

> [!question] Problem 2: Review, then rewrite without help  
> List the defects, then write your own corrected version before opening the answer.
>
> 
>
```python
current_id = None

def handle(request):
    global current_id
    current_id = str(uuid.uuid4())
    start = time.time()
    try:
        httpx.post(PAYMENT_URL, json=request.body)
        log.info(f"charged {request.body} for {request.user_id} "
                 f"in {time.time() - start}s")
        return Response(200)
    except Exception:
        return Response(200)
```

> [!check]- Answer & Why  
> **Defects**
>
> - The global ID can be overwritten by a concurrent request.
> - An incoming ID is ignored, and no ID is forwarded or logged.
> - Values are buried in a sentence.
> - The whole body is logged, which may expose sensitive data.
> - The payment response status is never checked.
> - No timeout is chosen deliberately, and the downstream call is not timed separately.
> - A failure returns 200 and emits nothing.
> - There is no `build_id`.
>
> **One correct version**
>
> 
>
```python
import contextvars
import json
import time
import uuid

import httpx

request_id_var = contextvars.ContextVar("request_id", default=None)

def handle(request):
    rid = request.headers.get("X-Request-ID") or str(uuid.uuid4())
    token = request_id_var.set(rid)
    event = {
        "event": "charge_request",
        "request_id": rid,
        "build_id": BUILD_ID,
        "user_id": request.user_id,
        "outcome": "unknown",
    }
    start = time.monotonic()
    try:
        call_start = time.monotonic()
        try:
            resp = httpx.post(
                PAYMENT_URL,
                json=request.body,
                headers={"X-Request-ID": rid},
                timeout=2.0,
            )
        finally:
            elapsed = time.monotonic() - call_start
            event["payment_duration_ms"] = round(elapsed * 1000)
        event["payment_status_code"] = resp.status_code
        resp.raise_for_status()
        event["outcome"] = "success"
        return Response(200)
    except httpx.HTTPError as exc:
        event["outcome"] = "error"
        event["error_type"] = type(exc).__name__
        return Response(502)
    except Exception as exc:
        event["outcome"] = "error"
        event["error_type"] = type(exc).__name__
        raise
    finally:
        event["duration_ms"] = round((time.monotonic() - start) * 1000)
        print(json.dumps(event), flush=True)
        request_id_var.reset(token)
```
>
> `Response`, `request`, `BUILD_ID` and `PAYMENT_URL` stand for your framework and configuration. A timeout does not prove the charge failed downstream: here `outcome` describes this request, and `error_type` preserves the difference.

> [!question] Problem 3: The missing evidence  
> A service handles 400 requests/s and writes 12 lines of 500 B per request. The collector accepts 3 MB/s and the buffer holds 90 MB. It discards new lines when full. Use 1 MB = 1,000,000 B.
>
> A slow dependency causes retries: arrivals rise to 1,000 requests/s and lines rise to 15 per request.
>
> 1. Compute normal output per second and per day.
> 2. Compute incident output, time to fill, wait behind a full backlog and loss share.
> 3. Would one 1,500 B canonical event per request fit?
> 4. A search for one `request_id` returns nothing. What does that show?

> [!check]- Answer & Why
>
> 1. $400 \times 12 \times 500 = 2.4$ MB/s, or about 207 GB per day. This fits under 3 MB/s.
> 2. Incident figures, starting from an empty buffer:
>    - Output: $1{,}000 \times 15 \times 500 = 7.5$ MB/s
>    - Time to fill: $90 / (7.5 - 3) = 20$ s
>    - Wait behind a full backlog: $90 / 3 = 30$ s
>    - Loss once full: $(7.5 - 3)/7.5 = 60\%$
> 3. Yes. $1{,}000 \times 1 \times 1{,}500 = 1.5$ MB/s, half of capacity.
> 4. It does **not** show the request never happened. The event may be delayed, discarded, sampled out, below the threshold, not yet emitted because the call is hung, lost when a process was killed, or recorded without the ID.
>
> A "keep every error" rule does not protect errors from a full buffer that discards lines regardless of level.

> [!question] Problem 4: The successful empty report  
> A web service queues report jobs for a thread pool. A customer says their report was empty, yet every event says `success`. You also find:
>
> - Two customers' jobs share one `request_id`.
> - Web events use `customer_id`, but worker events use `customer`.
> - Some events have `row_count: "0"` and others have `row_count: 0`.
>
> The worker contains:
>
> 
>
```python
current_request_id = None

def run_job(job):
    global current_request_id
    current_request_id = job.get("request_id") or current_request_id
    process(job)
```
>
> Explain each symptom and give the fix.

> [!check]- Answer & Why
>
> - **Shared ID:** the global is visible to all the threads, and a job without an ID inherits an earlier one. Put the ID in the job payload, set it per job and reset it.
> - **Missing worker results:** name drift means a filter on `customer_id` skips worker events. Use `customer_id` everywhere. Query both names for older data.
> - **Unreliable row filter:** type drift mixes text and numbers. Always write `row_count` as a number.
> - **False reassurance:** `success` may mean only that no exception occurred. Record `row_count` and define what evidence makes an empty result valid.
>
> 
>
```python
# Producer
job["request_id"] = request_id_var.get()

# Worker
def run_job(job):
    rid = job.get("request_id") or str(uuid.uuid4())
    token = request_id_var.set(rid)
    try:
        process(job)
    finally:
        request_id_var.reset(token)
```
>
> This fragment fixes ID handling only. The job still needs a canonical-event wrapper.

### Novel Transfer Challenge

> [!question] The parcel locker that "unlocked"  
> Customers tap **Open** in an app. A server queues a command to a locker on a cellular link. The server logs `unlock: ok` once the command is queued, but customers report closed doors.
>
> At peak, one locker handles 0.5 attempts/s and writes 20 lines of 300 B per attempt. Its link can upload logs at 2,000 B/s, and its 600 kB buffer discards new lines when full. Some debug lines include the customer's PIN.
>
> A trial with complete data shows:
>
| Firmware | `battery_low` | Failed / attempts |
| --- | --- | --- |
| 3.2 | true | 1 / 200 |
| 3.2 | false | 3 / 600 |
| 3.3 | true | 86 / 150 |
| 3.3 | false | 4 / 450 |
>
> 1. What is wrong with `ok`?
> 2. What happens to the locker's logs at peak?
> 3. Design the events, including the case where the locker never replies.
> 4. Do you need sampling?
> 5. What do the trial results support?

> [!check]- Answer & Why  
> **1. Meaning of `ok`**  
> It proves only that the command was queued. The outcome stays `unknown` until there is evidence, such as the door sensor reporting open.
>
> **2. Log pressure**
>
> - Output: $0.5 \times 20 \times 300 = 3{,}000$ B/s
> - Buffer fills in $600{,}000 / 1{,}000 = 600$ s
> - Wait behind a full backlog: $600{,}000 / 2{,}000 = 300$ s
> - Loss once full: one third of lines
>
> **3. Event design**
>
> - The app request gets or creates a `request_id`. The queued command carries it and the locker returns it.
> - The locker emits one canonical event per attempt.
> - The server emits its own event when the locker confirms, reports failure or misses a deadline. A missed deadline gives `outcome: "no_response"`, which does not prove the door stayed closed.
> - The pending command and its deadline must be stored durably, so that a server restart does not erase the attempt.
> - Fields: `event`, `request_id`, `locker_id`, `compartment_id`, `firmware_version`, `server_build_id`, `battery_low` (last known value on the server), `outcome`, `reason`, `duration_ms`.
> - Use an allow-list that excludes the PIN, keep `reason` to fixed codes and remove the PIN from the debug lines.
>
> **4. Sampling**  
> Not at this rate if one canonical event of about 800 B replaces the 20 lines: $0.5 \times 800 = 400$ B/s, well under capacity. This assumes the other debug output is turned off.
>
> **5. Trial results**
>
| Group | Failure share |
| --- | --- |
| 3.2, low battery | 0.5% |
| 3.2, normal battery | 0.5% |
| 3.3, low battery | 57.3% |
| 3.3, normal battery | 0.9% |
>
> The problem concentrates in firmware 3.3 **with** low battery. This justifies pausing the rollout and testing that combination. It does not yet establish the mechanism.
