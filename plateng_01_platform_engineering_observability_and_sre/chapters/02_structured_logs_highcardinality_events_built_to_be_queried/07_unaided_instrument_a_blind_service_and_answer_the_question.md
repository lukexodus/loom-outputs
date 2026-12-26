## Unaided: Instrument a Blind Service and Answer the Question

### Advance Organizer

**Goal.** Starting from a blank file, make a silent service record what it does, then use those records to say **which customers** are failing and **which build** is failing them.

Four terms first:

| Term | Plain meaning |
| --- | --- |
| **Blind service** | A running program that leaves no useful record of what happened to each request |
| **Instrument** | Add code that writes that record |
| **Query** | A precise question asked of the records, written as code: filter, group, count |
| **Build ID** | The name of the exact version of code that handled a request, such as `build-42` |

**Prerequisite refresher.** In the previous unit you wrote one *canonical event* per request: a single wide key-value record holding its context, duration and outcome.

**When this procedure applies.** Use it when someone asks "who is affected, and by what?" and the service cannot answer. The worked and faded examples come first. The unaided problem is at the end.

> [!question] Entry Prediction  
> A team adds one log line to a blind delivery-quote service:
>
> 
>
```python
def handle(request, build_id):
    price = PRICE_PER_KG[build_id][request["country"]] * request["kg"]
    print(json.dumps({"customer_id": request["customer_id"],
                      "build_id": build_id, "outcome": "ok"}))
    return price
```
>
> 40 requests arrive. A canary instance running `build-42` serves 8 of them, and 4 of those 8 crash on the first line of `handle`. The caller turns each crash into an error response.
>
> Lines appear in the terminal. What success ratio do those lines report, and which build do they say is failing?

> [!check]- Answer & Why  
> There are **36 lines, all `ok`**, so the lines report $36/36 = 100\%$ success and no failing build. The true success ratio is $36/40 = 90\%$.
>
> The print statement sits *after* the line that can crash. A failing request leaves the function before reaching it, so the log only records requests where nothing went wrong.
>
> This is why **"lines are appearing, so instrumentation is done" is false**. Output shows that the print statement runs. It does not show that your question can be answered.

---

### Conceptual Why + Worked Example

#### The procedure

Two ideas fix the failure you just saw.

- **Question-to-field design:** write down the questions *before* the code, then derive the fields each question needs. A field you never recorded cannot be filtered or grouped later.
- **Query-based verification:** instrumentation is done only when your queries, run on traffic where you *already know the answer*, return that answer.

To know the answer in advance you use a **planted fault**: a failure you put into a test run on purpose.

```mermaid
flowchart TD
    Q["1. Write the questions"] --> F["2. Derive the fields each question needs"]
    F --> E["3. Emit one event per request, on every exit path"]
    E --> T["4. Send known traffic containing a planted fault"]
    T --> C{"5. Events complete and query answers match the plant?"}
    C -- "No: events or values missing" --> E
    C -- "No: question cannot be expressed" --> F
    C -- "Yes" --> D["Ready to ask about faults you did not plant"]
```

#### Steps 1 and 2: questions, then fields

Support reports: "Some customers cannot get a delivery quote since the canary went out."

| Question | Filter | Group by | Read | Fields it forces |
| --- | --- | --- | --- | --- |
| Which build is failing? | none | build | failed and total | `build_id`, `outcome` |
| Which customers are failing? | none | customer | failed and total | `customer_id` |
| What do they share? | none | build and country | failed and total | `country` |
| What broke? | failed only | error type | count | `error_type` |
| Show me one bad request | one request | none | whole event | `request_id`, `duration_ms` |

`customer_id` and `request_id` are high-cardinality fields (many distinct values). As you saw in the high-cardinality unit, they are what let you find the needle.

#### Step 3: one event on every exit path

Put the next three code blocks, in order, into one file named `quote_service.py`.

```python
import json
import time

PRICE_PER_KG = {
    "build-41": {"SG": 5, "PH": 4, "JP": 7},
    "build-42": {"SG": 5, "JP": 7},          # planted fault: the PH row is missing
}
CUSTOMERS = {"acme": "SG", "bolt": "PH", "cora": "JP", "dune": "PH"}
events = []

def handle(request, build_id):
    event = {                                 # A: context known on arrival
        "event": "request_completed",
        "request_id": request["request_id"],
        "customer_id": request["customer_id"],
        "build_id": build_id,
        "country": request["country"],
        "outcome": "failed",                  # B: assume failure until proven otherwise
        "error_type": "none",
    }
    start = time.perf_counter()               # a precise stopwatch reading
    try:
        price = PRICE_PER_KG[build_id][request["country"]] * request["kg"]
        event["outcome"] = "ok"               # C: reached only if the work succeeded
        return price
    except Exception as exc:
        event["error_type"] = type(exc).__name__   # D: record what broke
        raise                                 # pass the failure on to the caller
    finally:                                  # E: runs after success AND after failure
        event["duration_ms"] = round((time.perf_counter() - start) * 1000, 3)
        events.append(event)
        print(json.dumps(event))              # one JSON object per line
```

| Mark | Why it is there |
| --- | --- |
| A | Context is attached before anything can crash, so failed events still name the customer and build |
| B | If something unexpected skips line C, the event cannot claim success by accident |
| D | The event records the failure, and `raise` leaves the service's behavior unchanged |
| E | Python runs `finally` whether the block returns or raises, which closes the gap from the Entry Prediction |

In a real service, each instance reads its own build ID once at startup, from a value set by the deployment. Here it is a parameter so one file can imitate two instances.

#### Step 4: send traffic you can predict

```python
def send_traffic():
    names = list(CUSTOMERS)
    sent = 0
    for i in range(40):
        name = names[i % 4]                   # % gives the remainder: customers take turns
        build_id = "build-42" if i % 5 == 0 else "build-41"   # every 5th goes to canary
        request = {"request_id": f"r-{i}", "customer_id": name,
                   "country": CUSTOMERS[name], "kg": 2}
        sent += 1
        try:
            handle(request, build_id)
        except Exception:
            pass                              # the event was already written
    return sent
```

No randomness is involved, so you can predict the result: `bolt` and `dune` are in PH, each reaches `build-42` twice, and so exactly 4 requests should fail.

#### Step 5: check the events, then query them

`assert` stops the program if the statement after it is false. In `*fields`, the `*` lets you pass any number of field names.

```python
def failed_and_total(rows, *fields):
    table = {}
    for row in rows:
        key = tuple(row[f] for f in fields)   # a tuple is a fixed list usable as a map key
        if key not in table:
            table[key] = [0, 0]               # [failed, total]
        table[key][1] += 1
        if row["outcome"] == "failed":
            table[key][0] += 1
    return table

sent = send_traffic()

# Are the events trustworthy?
assert len(events) == sent                    # none missing, none doubled
for e in events:
    for f in ["request_id", "customer_id", "build_id", "country",
              "outcome", "error_type", "duration_ms"]:
        assert f in e
assert sum(e["outcome"] == "failed" for e in events) == 4    # matches the plant

# Answer the questions
print(failed_and_total(events, "build_id"))
print(failed_and_total(events, "customer_id"))
print(failed_and_total(events, "build_id", "country"))
```

The first query prints `{('build-42',): [4, 8], ('build-41',): [0, 32]}`.

#### Reading the answer

| Group | Failed / total |
| --- | --- |
| `build-41` | 0 / 32 |
| `build-42` | **4 / 8** |
| `bolt` | **2 / 10** |
| `dune` | **2 / 10** |
| `acme`, `cora` | 0 / 10 each |
| `build-41` + PH | 0 / 16 |
| `build-42` + PH | **4 / 4** |
| `build-42` + SG or JP | 0 / 4 |

**Finding:** `build-42` fails PH requests, which affects `bolt` and `dune`. PH works on `build-41`, and SG and JP work on `build-42`, so neither the country nor the build explains it alone. The *combination* does.

This is the bad canary from Trace 4 again. The overall figure, $36/40$, hides a subset failing every time. Because each event carries `build_id` and `country`, you can now open that total and find the subset.

---

### Faded Example

A thumbnail service makes small preview images. Support says: "Some customers' uploads fail since `build-8` went to canary." This service **returns** an error code instead of raising an exception.

> [!question] Fill blanks A to D
>
> 
>
```python
import json
import time

CUSTOMERS = [("ivy", "jpg"), ("jon", "heic"), ("kai", "png")]
events = []

def make_thumbnail(build_id, image_format):
    """Returns a status code. 200 = worked. It does not raise on failure."""
    if build_id == "build-8" and image_format == "heic":
        return 415
    return 200

def handle(request_id, customer_id, image_format, build_id):
    event = {"request_id": request_id, "status": 0, "outcome": "failed",
             # BLANK A: remaining context fields
             }
    start = time.perf_counter()
    try:
        status = make_thumbnail(build_id, image_format)
        # BLANK B: record the status and decide the outcome
        return status
    finally:
        event["duration_ms"] = round((time.perf_counter() - start) * 1000, 3)
        events.append(event)
        print(json.dumps(event))

for i in range(30):
    customer_id, image_format = CUSTOMERS[i % 3]
    build_id = "build-8" if i % 5 == 0 else "build-7"
    handle(f"t-{i}", customer_id, image_format, build_id)

# BLANK C: checks to run before trusting any query
# BLANK D: queries (reuse failed_and_total). Predict their results before running.
```

> [!check]- Answer & Why  
> **A.** `"customer_id": customer_id, "build_id": build_id, "format": image_format`  
> *Why:* the questions group by customer and build, and "what do the failures share?" needs the format.
>
> **B.**
>
> 
>
```python
event["status"] = status
if status == 200:
    event["outcome"] = "ok"
```
>
> *Why:* a returned 415 reaches this line normally. Writing `outcome = "ok"` without checking the status would label all 30 requests successful.
>
> **C.**
>
> 
>
```python
assert len(events) == 30
assert all("customer_id" in e and "build_id" in e and "format" in e for e in events)
assert sum(e["outcome"] == "failed" for e in events) == 2
```
>
> *Why:* these check completeness, field presence and agreement with the planted fault. `jon` uploads `heic` and reaches `build-8` at requests 10 and 25.
>
> **D.**
>
> 
>
```python
print(failed_and_total(events, "build_id"))
print(failed_and_total(events, "customer_id"))
print(failed_and_total(events, "build_id", "format"))
```
>
> Expected: `build-8` 2 of 6 and `build-7` 0 of 24. `jon` 2 of 10, others 0. `build-8` + `heic` 2 of 2, while `build-7` + `heic` is 0 of 8.

---

### Boundary Conditions & Failure Modes

| When | What goes wrong | What to do |
| --- | --- | --- |
| The process is killed for exceeding its memory limit | `finally` never runs, so the in-progress requests leave no event | Compare with the caller's records and look for restarts |
| A request hangs with no timeout | It never finishes, so it never emits | Give dependency calls a timeout |
| A request is rejected before reaching your handler | Your service has no event for it | Record the rejection where it happens |
| A group is tiny (2 of 2) | A lead, not proof | State a mechanism and look for a disconfirming observation |
| The planted fault is found | This shows you can find *that kind* of fault, not every kind | Add fields when a new question cannot be asked |

#### Sampling changes the arithmetic

At high volume you may keep every failure and only some successes. Suppose you keep all 4 failures and 1 in 4 of the 36 successes, which is 9 events.

- Counting kept events gives $9/13 \approx 69\%$ success, which is wrong.
- Store a `sample_weight`, meaning how many requests each kept event stands for: 4 for a kept success and 1 for a failure.
- Summing weights gives $9 \times 4 = 36$ successes out of $36 + 4 = 40$, or 90%.

With random sampling, the weighted totals are estimates rather than exact counts.

#### More output is not more answers

Printing every variable adds volume, cost and pipeline backlog. It still misses the failing requests if the print sits on the success path. Add a field because a question needs it. Leave sensitive values such as passwords, tokens and card numbers out of events; hardening is covered in SecEng 04.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Start from an empty file.

> [!question] Unaided problem: the blind pricing service  
> Save this as `pricing_core.py`. **Paste it without studying it.** Your job is to locate the failure from events, not by reading code.
>
> 
>
```python
def total_price(build_id, plan, seats):
    rate = {"solo": 9, "team": 7, "org": 5}[plan]
    if build_id == "r9":
        discount = 100 // (seats // 10)
        return rate * seats - discount
    return rate * seats
```
>
> **Report from support:** "Some customers get errors at checkout since `r9` went to canary."
>
> **Traffic to generate:** 60 requests, numbered `i` from 0 to 59, with request ID `q-i`. Customers take turns in this order (`i % 6`):
>
| Position | Customer | Plan | Seats |
| --- | --- | --- | --- |
| 0 | ash | team | 25 |
| 1 | bee | solo | 1 |
| 2 | cid | org | 200 |
| 3 | dov | team | 6 |
| 4 | eli | team | 40 |
| 5 | fay | org | 8 |
>
> A request goes to `r9` when `i % 5 == 0`, and to `r8` otherwise.
>
> **Deliver, in a new file:**
>
> 1. Your questions and the fields each one needs, written as comments.
> 2. One event per request, including failures.
> 3. Checks that the events are complete.
> 4. Queries that isolate the failing customers and build.
> 5. A finding of at most three sentences that cites request IDs and names an observation that would disprove it.

> [!check]- Answer & Why  
> **Reference solution** (your names may differ):
>
> 
>
```python
# Which build fails?        -> build_id, outcome
# Which customers fail?     -> customer_id
# What do they share?       -> plan, seats
# What broke, and where?    -> error_type, request_id, duration_ms
import json
import time
from pricing_core import total_price

CUSTOMERS = [("ash", "team", 25), ("bee", "solo", 1), ("cid", "org", 200),
             ("dov", "team", 6), ("eli", "team", 40), ("fay", "org", 8)]
events = []

def handle(request_id, customer_id, plan, seats, build_id):
    event = {"event": "request_completed", "request_id": request_id,
             "customer_id": customer_id, "build_id": build_id,
             "plan": plan, "seats": seats,
             "outcome": "failed", "error_type": "none"}
    start = time.perf_counter()
    try:
        price = total_price(build_id, plan, seats)
        event["outcome"] = "ok"
        return price
    except Exception as exc:
        event["error_type"] = type(exc).__name__
        raise
    finally:
        event["duration_ms"] = round((time.perf_counter() - start) * 1000, 3)
        events.append(event)
        print(json.dumps(event))

for i in range(60):
    customer_id, plan, seats = CUSTOMERS[i % 6]
    build_id = "r9" if i % 5 == 0 else "r8"
    try:
        handle(f"q-{i}", customer_id, plan, seats, build_id)
    except Exception:
        pass

def failed_and_total(rows, *fields):
    table = {}
    for row in rows:
        key = tuple(row[f] for f in fields)
        if key not in table:
            table[key] = [0, 0]
        table[key][1] += 1
        if row["outcome"] == "failed":
            table[key][0] += 1
    return table

assert len(events) == 60
assert len({e["request_id"] for e in events}) == 60   # no duplicates
for e in events:
    for f in ["customer_id", "build_id", "plan", "seats",
              "outcome", "error_type", "duration_ms"]:
        assert f in e

canary = [e for e in events if e["build_id"] == "r9"]
print(failed_and_total(events, "build_id"))
print(failed_and_total(events, "customer_id"))
print(failed_and_total(canary, "customer_id", "plan", "seats"))
print(failed_and_total(events, "error_type"))
```
>
> **Results**
>
| Group | Failed / total |
| --- | --- |
| `r8` | 0 / 48 |
| `r9` | 6 / 12 |
| `bee`, `dov`, `fay` on `r9` (1, 6, 8 seats) | 2 / 2 each |
| `ash`, `cid`, `eli` on `r9` (25, 200, 40 seats) | 0 / 2 each |
| `ZeroDivisionError` | 6 / 6 |
>
> **Finding:** `r9` fails `bee`, `dov` and `fay` with `ZeroDivisionError` (for example `q-25`, `q-15`, `q-5`), while `r8` served all their 24 other requests. On `r9`, failures have 8 seats or fewer and successes have 25 or more. An `r9` success at 8 seats or fewer, or a failure at 25 or more, would disprove the seat explanation.
>
> **Why this reasoning holds**
>
> - `plan` is a distraction: `team` and `org` appear among both failures and successes.
> - The events place the boundary *somewhere between 8 and 25 seats*. They cannot give the exact number, because no traffic fell in between. Reading the code now shows the failure is below 10.
> - If you did not record `seats`, you could name the customers but not what they share. Return to step 2, add the field and rerun.

> [!question] Transfer: the report that "succeeds"  
> A **worker** takes jobs from a queue and builds each customer's nightly report. Since a deployment, some customers receive **empty** reports. The worker emits one event per job with `job_id`, `customer_id`, `build_id`, `duration_ms` and `outcome`. Every event says `ok`, and nothing raises.
>
> What is missing, what would you query, and how would you verify it? Note that some customers really do have no data some nights.

> [!check]- Answer & Why  
> **What is missing.** This is a silent failure. `outcome` only records that the code did not crash. Add fields that describe the *result*, such as `rows_read` (input found) and `rows_written` (rows in the report). A suspect job is one where `rows_read > 0` and `rows_written == 0`.
>
> **Query.** Filter to suspect jobs and group by `build_id` and `customer_id`, then compare with the total jobs in each group. If empty reports come from rows being lost *before* the count, `rows_read` will also be 0. In that case compare it with the number of rows in the source data.
>
> **Verify.** Plant two kinds of empty report: a customer with no data, and a customer whose data gets dropped by a planted fault. The query must flag the second and leave the first alone. A query that flags both has not answered the question.
>
> **Completeness.** Compare jobs placed on the queue with job events emitted. A job still waiting, or one whose worker was killed, has no completion event.
>
> **Why it transfers.** The unit of work changed from a request to a job, but the loop did not: question, fields, one event per unit, known traffic, verified query.

---

### Retention Anchors

**Decision triggers**

- "Who is affected?" → you need a customer field on every event.
- "Is it the deploy?" → you need a build ID on every event, on old and new instances alike.
- "Logging is added" → ask which query now returns a correct answer.
- "Everything says `ok` but users complain" → record what the result contained.

**Invariants**

- One unit of work produces one event, whether it succeeds or fails. A killed or hung process is the exception you must check for separately.
- Every queried field is present, with the same name and type.
- Done means the query returned the known answer.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Lines appear, so it works" | Count events against requests sent, then run the queries |
| Logging only after success | Emit from `finally` |
| Defaulting `outcome` to `ok` | Default to `failed` and prove success |
| Stopping at "the new build is bad" | Group by build *and* request properties |
| Counting sampled events directly | Sum the sample weights |
