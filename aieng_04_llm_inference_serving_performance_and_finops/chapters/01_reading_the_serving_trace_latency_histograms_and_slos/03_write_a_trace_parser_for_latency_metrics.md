## Write a Trace Parser for Latency Metrics

### Advance Organizer

**Goal.** Starting from a blank file, you will write a program that computes queue wait, TTFT, TPOT and E2E for every request. It will also report each request with missing events.

**Three words first:**

- A **log** is a file where a program writes down what happened.
- An **event** is one such note, for example "request r1 arrived at time 500.00".
- A **trace** is the set of events that tell each request's story. A **parser** is a program that reads that text and turns it into data you can compute with.

**What you need already:**

| Prerequisite | One-sentence refresher |
| --- | --- |
| JSON Lines | Each line of the file is one JSON record, which you read in a loop and convert to a dictionary with `json.loads`. |
| TTFT | Time to first token is the wait from the request's arrival to its first output token. |
| TPOT | Time per output token is (last token time − first token time) ÷ (output tokens − 1). |
| E2E | End-to-end latency is TTFT + (output tokens − 1) × TPOT. |

**When to use this procedure:** you have timestamped events for individual requests and need to know what each one experienced.

**The path:** first we group events by request. Then we learn which timestamps may be subtracted. Then we handle requests whose story has holes. We need the first two before the third, because you can only spot a missing number once you know how each number is made.

> [!question] Entry Prediction  
> **A.** Three requests were sent. Request A got its first token after 0.5 s and request B after 0.7 s. Request C got nothing, and the client gave up (timed out) after 30 s. A script averages TTFT and skips any request with no first token. What does it report, and is that a fair picture?
>
> **B.** The client's log says it sent a request at `9000.00`. The server's log says it produced the first token at `500.50`. What is the TTFT?

> [!check]- Answer & Why  
> **A.** It reports $(0.5 + 0.7) / 2 = 0.6$ s. That leaves out the user who waited longest. C waited 30 s and saw nothing, so the average wait for a first token across all three is **at least** $(0.5 + 0.7 + 30) / 3 = 10.4$ s. Dropping timed-out requests can change the picture enormously.
>
> **B.** You cannot tell. Subtracting gives $500.50 - 9000.00 = -8499.50$ s, which is impossible. The two numbers come from different clocks that started counting from different zero points.

---

### Conceptual Why + Worked Example

#### Idea 1: Group first, then subtract

A server handles several requests at once, so their events are **interleaved** (mixed together) in the log:

```text
r1 arrived        500.00
r1 prefill_start  500.10
r1 first_token    500.50
r2 arrived        501.00
r2 prefill_start  501.30
r2 first_token    501.90
r1 finished       502.50   (101 output tokens)
r2 finished       503.40   (51 output tokens)
```

Subtracting one line from the line above it would mix two users. So you first collect all of r1's events together, then do the subtraction. This is **per-request metric extraction**.

```mermaid
flowchart LR
    A["arrived"] -->|"queue wait"| P["prefill_start"]
    P -->|"prefill"| F["first_token"]
    F -->|"decode"| D["finished"]
    A -.->|"TTFT"| F
    A -.->|"E2E"| D
```

Each metric needs two particular events. Here is r1 by hand:

| Metric | Subtraction | Result |
| --- | --- | --- |
| Queue wait | 500.10 − 500.00 | 0.10 s |
| TTFT | 500.50 − 500.00 | 0.50 s |
| TPOT | (502.50 − 500.50) ÷ (101 − 1) | 0.020 s |
| E2E | 502.50 − 500.00 | 2.50 s |

We divide by 100 rather than 101 because 101 tokens have 100 gaps between them.

> [!question] Checkpoint 1  
> Compute the same four metrics for r2.

> [!check]- Answer & Why  
> Queue wait $501.30 - 501.00 = 0.30$ s. TTFT $501.90 - 501.00 = 0.90$ s. TPOT $(503.40 - 501.90)/50 = 0.030$ s. E2E $503.40 - 501.00 = 2.40$ s. You used only r2's lines, even though r1 finished in the middle of them.

#### Idea 2: One clock per subtraction

A **timestamp** is a reading taken from a clock. Picture two wristwatches set differently. If you start a race by one and stop it by the other, the difference includes how far apart the watches were set.

The error is not always obviously impossible. Suppose the server clock runs 0.40 s ahead of the client clock. The client sends when its clock reads 10.00. The first token appears 0.55 s later, so the server clock reads 10.95. Subtracting gives 0.95 s. That looks believable and is wrong.

```mermaid
sequenceDiagram
    participant C as Client clock
    participant S as Server clock
    Note over C: client_sent 9000.00
    C->>S: request travels
    Note over S: arrived 500.00
    Note over S: first_token 500.50
    S->>C: first chunk travels
    Note over C: client_first_chunk 9000.62
```

The rule for **single-clock timestamp differences** is to subtract two timestamps only when the same clock produced both.

- Client TTFT: $9000.62 - 9000.00 = 0.62$ s.
- Server TTFT: $500.50 - 500.00 = 0.50$ s.

Each result is now a **duration** (a length of time), and you may compare durations. The difference, $0.62 - 0.50 = 0.12$ s, is time the user waited outside the server's two timestamps, such as network travel.

> [!question] Checkpoint 2  
> Which are valid? (a) `client_first_chunk − client_sent` (b) `first_token − client_sent` (c) client TTFT − server TTFT

> [!check]- Answer & Why  
> (a) and (c) are valid. (a) uses one clock. (c) subtracts two durations, each already measured on a single clock, so each clock's zero point has cancelled out. (b) subtracts timestamps from two different clocks.

#### Idea 3: A hole in the trace is information

Some requests never reach `finished`. Each needs a named status, not silence.

| Status | What the trace shows | Example cause |
| --- | --- | --- |
| completed | All four server events | Normal reply |
| cancelled | A `cancelled` event | Client timeout, or user closed the stream |
| rejected | A `rejected` event | Status 429 (too many requests) or 503 (service unavailable) |
| incomplete | Events missing with no explanation | Still running when the log was copied, or a lost line |

A request can have **some** valid metrics. If a stream is cut off halfway, its TTFT really happened, but it has no full-reply E2E.

> [!question] Checkpoint 3  
> A request has `arrived`, `prefill_start` and `first_token`, then the log ends. What is its status, and which metrics can you compute?

> [!check]- Answer & Why  
> It is **incomplete**. Queue wait and TTFT are computable because both of their events exist. TPOT and E2E are not. Calling it "failed" would be a guess, since it may still have been streaming.

#### Worked Example: the parser, from a blank file

**Step 0: the input.** Save this as `trace.jsonl`. The trace and its event names are made up for teaching; they are not a standard of any serving tool. In it, `finished` is stamped when the last token is produced. The final line is deliberately cut off.

```json
{"request_id": "r1", "clock": "client", "event": "client_sent", "t": 9000.00}
{"request_id": "r1", "clock": "server", "event": "arrived", "t": 500.00}
{"request_id": "r1", "clock": "server", "event": "prefill_start", "t": 500.10}
{"request_id": "r1", "clock": "server", "event": "first_token", "t": 500.50}
{"request_id": "r1", "clock": "client", "event": "client_first_chunk", "t": 9000.62}
{"request_id": "r2", "clock": "server", "event": "arrived", "t": 501.00}
{"request_id": "r2", "clock": "server", "event": "prefill_start", "t": 501.30}
{"request_id": "r2", "clock": "server", "event": "first_token", "t": 501.90}
{"request_id": "r3", "clock": "server", "event": "arrived", "t": 502.00}
{"request_id": "r3", "clock": "server", "event": "prefill_start", "t": 502.20}
{"request_id": "r1", "clock": "server", "event": "finished", "t": 502.50, "output_tokens": 101}
{"request_id": "r3", "clock": "server", "event": "first_token", "t": 502.70}
{"request_id": "r2", "clock": "server", "event": "finished", "t": 503.40, "output_tokens": 51}
{"request_id": "r3", "clock": "server", "event": "cancelled", "t": 504.00}
{"request_id": "r4", "clock": "server", "event": "arrived", "t": 504.50}
{"request_id": "r4", "clock": "server", "event": "rejected", "t": 504.51, "status_code": 429}
{"request_id": "r5", "clock": "server", "event": "arrived", "t": 505.00}
{"request_id": "r5", "clock": "server", "event": "prefill_start", "t": 505.40}
{"request_id": "r6", "clock": "server", "event": "arrived", "t": 506.00}
{"request_id": "r6", "clock": "server", "event": "cancelled", "t": 536.00}
{"request_id": "r5", "clock": "serv
```

**Python pieces you will meet:**

| Code | Meaning |
| --- | --- |
| `None` | Python's "no value". It is different from zero. |
| `try` / `except` | Attempt something; if that error happens, run the `except` part instead of crashing. |
| `continue` | Skip to the next turn of the loop. |
| `enumerate(f, start=1)` | Gives each line together with its line number. |
| `raise` | Stop with an error message. |

**Step 1: read and group.** The result is a dictionary of dictionaries: request id → event name → record.

```python
import json

NEEDED = ["arrived", "prefill_start", "first_token", "finished"]

events = {}      # request_id -> {event name: record}
problems = []    # everything we could not use

with open("trace.jsonl") as f:
    for line_no, line in enumerate(f, start=1):
        try:
            record = json.loads(line)
        except json.JSONDecodeError:    # why: one bad line should not end the run
            problems.append(f"line {line_no}: not valid JSON")
            continue
        rid = record["request_id"]
        name = record["event"]
        if rid not in events:           # first time we see this request
            events[rid] = {}
        if name in events[rid]:         # why: do not silently overwrite
            problems.append(f"line {line_no}: second '{name}' for {rid}")
            continue
        events[rid][name] = record
```

**Step 2: one safe subtraction.** Every metric goes through this function, so the clock rule is enforced in one place.

```python
def gap(ev, start, end):
    if start not in ev or end not in ev:
        return None                     # why: unknown is not zero
    a = ev[start]
    b = ev[end]
    if a["clock"] != b["clock"]:        # why: fail loudly, not with a wrong number
        raise ValueError(f"{start} and {end} are on different clocks")
    return b["t"] - a["t"]
```

**Step 3: name the status.** We check for completeness first, then look for an explanation.

```python
def classify(ev):
    missing = [name for name in NEEDED if name not in ev]  # list of absent events
    if not missing:                     # the list is empty
        status = "completed"
    elif "cancelled" in ev:
        status = "cancelled"
    elif "rejected" in ev:
        status = "rejected"
    else:
        status = "incomplete"
    return status, missing              # hands back two values
```

**Step 4: measure and report every request.** We loop over **all** requests. Nothing filters any of them out.

```python
def measure(ev):
    tpot = None
    decode = gap(ev, "first_token", "finished")
    if decode is not None and ev["finished"]["output_tokens"] > 1:
        tpot = decode / (ev["finished"]["output_tokens"] - 1)
    return {
        "queue": gap(ev, "arrived", "prefill_start"),
        "ttft": gap(ev, "arrived", "first_token"),
        "tpot": tpot,
        "e2e": gap(ev, "arrived", "finished"),
    }

def show(x):
    return "-" if x is None else f"{x:.3f}"   # 3 decimal places

print("id  status      queue    ttft     tpot     e2e      missing")
for rid, ev in events.items():
    status, missing = classify(ev)
    m = measure(ev)
    print(f"{rid:<3} {status:<11} {show(m['queue']):<8} {show(m['ttft']):<8} "
          f"{show(m['tpot']):<8} {show(m['e2e']):<8} {', '.join(missing)}")

print(f"requests seen: {len(events)}")
for problem in problems:
    print("PROBLEM:", problem)
```

**Output** from running this code on this file:

```text
id  status      queue    ttft     tpot     e2e      missing
r1  completed   0.100    0.500    0.020    2.500    
r2  completed   0.300    0.900    0.030    2.400    
r3  cancelled   0.200    0.700    -        -        finished
r4  rejected    -        -        -        -        prefill_start, first_token, finished
r5  incomplete  0.400    -        -        -        first_token, finished
r6  cancelled   -        -        -        -        prefill_start, first_token, finished
requests seen: 6
PROBLEM: line 21: not valid JSON
```

Six requests went in and six rows came out. Only two completed. A report built from r1 and r2 alone would have hidden the other four.

---

### Faded Example

Now summarize TTFT without hiding anyone. One new idea helps. If a request was cancelled **before** its first token, you do not know its TTFT, but you know the user waited at least from `arrived` to `cancelled`. That is a **lower bound**: the smallest the wait could have been.

Add this below your script and fill in ① to ④.

```python
measured, bounds, unknown = [], [], []

for rid, ev in events.items():
    ttft = gap(ev, "arrived", "first_token")
    if ttft is not None:
        measured.append(ttft)
    elif ______①______:
        bounds.append(gap(ev, "arrived", ______②______))
    else:
        unknown.append(______③______)

    client = gap(ev, "client_sent", "client_first_chunk")
    if client is not None and ttft is not None:
        print(rid, "outside server:", show(______④______))

print("measured only:", show(sum(measured) / len(measured)))
everyone = measured + bounds
print("with cancelled, at least:", show(sum(everyone) / len(everyone)))
print("no TTFT and no bound:", unknown)
```

> [!question] Faded Steps  
> Fill the four blanks. Then predict the two averages before you run it.

> [!check]- Answer & Why  
> ① `"cancelled" in ev`. Only here do we know the user was waiting until a definite moment.
>
> ② `"cancelled"`. Both events are on the server clock.
>
> ③ `rid`. List the request by name so someone can follow it up.
>
> ④ `client - ttft`. Both are durations, so subtracting them is valid.
>
> Output after the table:
>
> 
>
```text
r1 outside server: 0.120
measured only: 0.700
with cancelled, at least: 8.025
no TTFT and no bound: ['r4', 'r5']
```
>
> "Measured only" averages r1, r2 and r3: $(0.5+0.9+0.7)/3 = 0.7$ s. Adding r6's 30 s gives $32.1/4 = 8.025$ s, and the words "at least" must stay with that number. r4 and r5 are not invented into it; they are reported separately.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Reply has 1 output token | TPOT would divide by zero | Report TPOT as `None` |
| Several replicas all labeled `"server"` | The clock check passes although the clocks differ | Label the clock by machine, such as `replica-1` |
| Machine's calendar clock is adjusted mid-request | A gap is stretched, shrunk or negative | Log with a **monotonic** clock (one that never goes backward), such as Python's `time.monotonic()`; compare only readings from the same machine |
| A retry reuses the request id | Two attempts collide and show up as duplicate events | Group by request id **and** attempt number |
| You count streamed chunks as tokens | If a chunk holds several tokens, TPOT comes out too high | Log the real output token count |
| Negative gap on one clock | Bad data or a logging bug | Extend `gap` to report it |
| Required field absent, such as `t` | This script stops with a `KeyError` | Check the fields and add the line to `problems` |

One trap concerns checking your work. Testing that E2E = TTFT + (tokens − 1) × TPOT will always pass here, apart from tiny rounding, because TPOT was computed from those same timestamps. It does not prove the timestamps are right.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Close the worked example and open a blank file. Write a parser that reports status, queue wait, TTFT, TPOT, E2E and missing events. Predict the table by hand, then run it on this trace. Finally, give the average TTFT two ways: measured only, and including any lower bound.
>
> 
>
```json
{"request_id": "q1", "clock": "replica-a", "event": "arrived", "t": 100.00}
{"request_id": "q2", "clock": "replica-b", "event": "arrived", "t": 40.00}
{"request_id": "q2", "clock": "replica-b", "event": "prefill_start", "t": 40.05}
{"request_id": "q2", "clock": "replica-b", "event": "first_token", "t": 40.25}
{"request_id": "q2", "clock": "replica-b", "event": "finished", "t": 40.25, "output_tokens": 1}
{"request_id": "q1", "clock": "replica-a", "event": "prefill_start", "t": 100.40}
{"request_id": "q3", "clock": "replica-a", "event": "arrived", "t": 101.00}
{"request_id": "q1", "clock": "replica-a", "event": "first_token", "t": 101.00}
{"request_id": "q4", "clock": "replica-b", "event": "arrived", "t": 41.00}
{"request_id": "q4", "clock": "replica-b", "event": "first_token", "t": 41.80}
{"request_id": "q4", "clock": "replica-b", "event": "finished", "t": 42.80, "output_tokens": 41}
{"request_id": "q1", "clock": "replica-a", "event": "finished", "t": 104.00, "output_tokens": 151}
{"request_id": "q3", "clock": "replica-a", "event": "cancelled", "t": 121.00}
```

> [!check]- Answer & Why
>
| id | status | queue | TTFT | TPOT | E2E | missing |
| --- | --- | --- | --- | --- | --- | --- |
| q1 | completed | 0.400 | 1.000 | 0.020 | 4.000 | none |
| q2 | completed | 0.050 | 0.250 | none | 0.250 | none |
| q3 | cancelled | none | none | none | none | prefill_start, first_token, finished |
| q4 | incomplete | none | 0.800 | 0.025 | 1.800 | prefill_start |
>
> - **q2** has one token, so there is no gap between tokens and no TPOT.
> - **q4** lost one event. That removes only queue wait; the other metrics still have both of their endpoints.
> - **q3** waited at least 20 s.
> - **Measured only:** $(1.00 + 0.25 + 0.80)/3 = 0.683$ s.
> - **With the bound:** at least $(2.05 + 20)/4 = 5.51$ s.
> - q2's smaller timestamps do not mean it arrived before q1. The two replicas use different clocks.

> [!question] Transfer: a gateway in front  
> A **gateway** is a program that receives each request and forwards it to a replica. For one request, the logs show:
>
| clock | event | t |
| --- | --- | --- |
| gateway | arrived | 7000.00 |
| replica-a | arrived | 129.40 |
| replica-a | first_token | 130.00 |
| gateway | first_chunk_sent | 7000.90 |
>
> A colleague's script computes TTFT as `130.00 − 7000.00`. What should you report? What must change in the parser?

> [!check]- Answer & Why  
> Report two TTFTs, each from a single clock:
>
> - **Gateway TTFT:** $7000.90 - 7000.00 = 0.90$ s.
> - **Replica TTFT:** $130.00 - 129.40 = 0.60$ s.
>
> The other $0.30$ s is outside the replica's two timestamps: travel between the machines, gateway work, and any waiting there. These four events cannot say how it splits.
>
> The parser must change because both machines log an event called `arrived`. Our grouping would flag the second as a duplicate. Key each event by the pair (clock, event name) instead. The fix preserves both readings, and `gap` still refuses to mix clocks.

---

### Retention Anchors

**Decision triggers**

- When log lines from many requests are mixed, **group by request id** before subtracting.
- Before any subtraction, ask: **did one clock write both numbers?**
- When a request lacks an event, **give it a status and a row**.

**Invariants** (things that must always hold)

- Every request id in readable lines appears in the report.
- Every unreadable or duplicate line appears in `problems`.
- An unknown value is `None`, never `0`.
- A lower bound keeps its "at least".

**Common error traps**

- "Timed-out requests have no TTFT, so dropping them is harmless." Those users still waited.
- "The result is positive, so the clocks were fine." A clock offset can produce a believable wrong number.
- Dividing decode time by the token count instead of token count − 1.

**Your learning arc:** you started with raw mixed lines, grouped them into one story per request, restricted subtraction to a single clock, and then made the holes visible. This connects back to status codes, timeouts, streaming and replicas: each now shows up as something your parser must handle. Next comes the question of how to view many waiting times at once.
