## Worked → Faded: Rebuilding a Fault Timeline

### Advance Organizer

**Goal.** Turn several services' separate logs into one ordered story, then say what users saw, what started it and what made it worse, pointing to a specific line for each claim.

A **log** is a file where a program writes a line when something happens. A **timestamp** is the clock time at the start of that line.

**When to use this procedure:** a failure crosses more than one service, each service keeps its own log, and every line carries a time.

**What you bring from earlier traces:**

| Trace | One-line refresher |
| --- | --- |
| Retry storm | Retries add load when the server can least absorb it, and can feed themselves. |
| Thundering herd | Many callers acting at the same moment can swamp one backend. |
| Memory-pressure OOM loop | A process over its memory limit is killed, restarted and may be killed again. |
| Bad canary | One new-version instance can misbehave while overall numbers hide which one. |
| Missing span | Time that no timed record explains is a gap, and silence does not mean nothing happened. |

> [!question] Entry Prediction  
> Orders are failing. You open the checkout service's log first and find `14:00:04 checkout: payments call timed out after 2000 ms`. No service reports a failure earlier than this.
>
> Is this line the cause? What might the line that *started* the problem look like? Decide before opening the answer.

> [!check]- Answer & Why  
> You cannot tell that it is the cause. A timeout line says only that checkout **stopped waiting**. It records what checkout experienced, not why payments was slow.
>
> The line that started the problem may sit in another file and may not mention failure at all, such as "report started" or "new version released". The belief **"the first error is the root cause"** fails because programs report failure where it is *felt*, which is often far from where it *began*.

### Conceptual Why + Worked Example

#### Three ideas you need

A **merged cross-service timeline** is all lines from all services placed in one list, ordered by time. Separate files hide order: you cannot easily see that something in one service happened just before something in another.

**Symptom, trigger and amplifier labels** name the role each event plays:

| Label | Plain meaning | Question it answers |
| --- | --- | --- |
| **Symptom** | The harm someone experiences | What went wrong for users or callers? |
| **Trigger** | The event that moved the system from working to failing | What changed first? |
| **Amplifier** | Behavior that makes the damage larger or keeps it going | Why did it get so bad, or not recover? |

An **evidence line citation** is a short tag pointing to one exact line. `P2` means line 2 of the payments log. A citation lets another person check your claim.

Mark each link as **shown** (a line states it) or **inferred** (you connected lines yourself, for example by timing).

#### The situation

Requests travel `gateway → checkout → payments → payments database`.

**Setup facts** (known from how the system is configured):

- Checkout receives 40 orders per second, and each needs one payments call.
- Payments works on 20 calls at once, each normally taking 0.2 s, so it can finish 100 calls per second.
- Checkout waits 2000 ms per call and makes up to 3 attempts.

`gateway.log`

```text
14:00:08 gateway: returned "order failed" to a user
14:00:09 gateway: returned "order failed" to a user
```

`checkout.log`

```text
14:00:04 checkout: payments call timed out after 2000 ms (attempt 1 of 3), retrying
14:00:06 checkout: payments call timed out after 2000 ms (attempt 2 of 3), retrying
14:00:08 checkout: payments call timed out after 2000 ms (attempt 3 of 3), giving up
```

`payments.log`

```text
14:00:00 payments: nightly sales report started on the payments database
14:00:01 payments: charge took 810 ms (normally 200 ms), 610 ms of it waiting on the database
14:00:05 payments: health endpoint answered OK
14:00:07 payments: 120 calls arrived in the last second (normally 40)
```

#### Step 1: Tag, merge, sort

**Why tag first?** Sorting moves lines around. If each line gets its tag while you still know its file and line number, the citation survives the move.

Save this as `merge.py` beside the three files and run `python3 merge.py`.

```python
FILES = {"G": "gateway.log", "C": "checkout.log", "P": "payments.log"}

def time_of(entry):
    return entry[0]                      # the sort compares this value

timeline = []
for letter, filename in FILES.items():   # each letter with its file name
    number = 0
    with open(filename) as file:         # open the file, close it afterwards
        for line in file:
            number = number + 1          # count every line, even blank ones
            if line.strip() == "":       # strip() removes surrounding spaces
                continue                 # skip to the next line
            time = line.split()[0]       # first word on the line: the timestamp
            cite = letter + str(number)  # for example "P" + "2" gives "P2"
            timeline.append([time, cite, line.strip()])

timeline.sort(key=time_of)               # order all entries by timestamp

for time, cite, line in timeline:
    print(cite, line)
```

Sorting times as text works here because every time has the same zero-padded `HH:MM:SS` shape and falls on the same day.

The output, with the service text shortened:

| Cite | Time | What the line says |
| --- | --- | --- |
| P1 | 14:00:00 | report started |
| P2 | 14:00:01 | charge slow, mostly database wait |
| C1 | 14:00:04 | timeout, attempt 1, retrying |
| P3 | 14:00:05 | health endpoint OK |
| C2 | 14:00:06 | timeout, attempt 2, retrying |
| P4 | 14:00:07 | 120 calls in one second |
| G1 | 14:00:08 | "order failed" |
| C3 | 14:00:08 | timeout, attempt 3, giving up |
| G2 | 14:00:09 | "order failed" |

Notice that G1 prints *before* C3. Both say `14:00:08`, and Python's sort keeps tied entries in the order they were added (gateway was read first). That order comes from the script, not from the system.

#### Step 2: Start at the harm and walk backward

At each line, ask: **"What earlier line helps explain this one?"**

1. **G1, G2:** users are told the order failed. This is where the harm is.
2. **C1 to C3:** checkout is timing out on payments, which explains how an order can fail. Matching G1 to C3 is *inferred*, since neither line says they concern the same order.
3. **P2:** payments is slow, and most of the time is database wait.
4. **P1:** a report started on that database one second earlier.

The walk does not stop at C1, the first failure report. It continues to P1, a line that sounds completely routine.

#### Step 3: Check that the numbers support the story

A slow call takes 0.81 s, so 20 at a time finishes only about 25 calls per second. Orders arrive at 40 per second, so a queue grows by about 15 calls each second. After about 2 seconds, roughly 30 calls are waiting. A newcomer then waits 1.2 s plus 0.8 s of work, which reaches the 2000 ms timeout around `14:00:04`. That matches C1.

Retries then raise arrivals to as much as 3 × 40 = 120 per second, which matches P4.

#### Step 4: Label, with citations

| Label | Claim | Evidence | Strength |
| --- | --- | --- | --- |
| Trigger | The report slowed the database, which slowed charges | P1, P2 | Slow database wait is **shown** (P2). The report causing it is **inferred** from timing. |
| Amplifier | Checkout retries tripled the load on an already slow service | C1, C2, P4 | Retries and 120 calls are **shown**. |
| Symptom | Users' orders failed | G1, G2 | **Shown**. |

```mermaid
flowchart TD
    T["TRIGGER: report starts (P1)"] -.->|inferred from timing| S["Charges wait on database (P2)"]
    S --> Q["Calls arrive faster than they finish (setup numbers)"]
    Q --> O["checkout times out (C1, C2, C3)"]
    O --> R["AMPLIFIER: retries raise arrivals to 120 per second (C1, C2, P4)"]
    R --> Q
    O -.->|inferred| U["SYMPTOM: order failed (G1, G2)"]
```

**Why separate the labels?** Each points to a different action. Stopping the report addresses the trigger. Limiting retries addresses the amplifier. The symptom tells you whether users have recovered.

Stopping the report may **not** be enough. Capacity returns to 100 per second, but if every call is still timing out, arrivals stay at 120 per second and the queue keeps growing. This is the self-feeding loop from the retry storm.

P3 also matters: a healthy answer from the health endpoint did not mean users were being served.

### Faded Example: A Canary and a Retry

**Setup facts:**

- Ten `cart` instances share one `pricing` service, which can finish 100 calls per second.
- Together the instances receive 50 cart views per second, split evenly.
- A typical cart holds 20 items.
- Cart waits 1000 ms per pricing call and retries once.

The tags are `D` for the deploy log, `C` for cart and `R` for pricing. Here the lines are stored in lists, so the program runs without separate files.

#### Your task 1: finish the script

> [!question] Fill the four gaps
>
> 
>
```python
logs = {
    "D": [
        "09:30:00 deploy: new cart version released to cart-canary (1 of 10 instances)",
    ],
    "C": [
        "09:29:55 cart-3: sent 1 pricing call for one cart view",
        "09:30:01 cart-canary: sent 20 pricing calls for one cart view",
        "09:30:05 cart-3: pricing call timed out after 1000 ms, retrying",
        "09:30:06 cart-3: retry timed out, returned 'cart unavailable' to a user",
        "09:30:07 cart-canary: pricing call timed out after 1000 ms, retrying",
    ],
    "R": [
        "09:29:50 pricing: 50 calls arrived in the last second",
        "09:30:02 pricing: 145 calls arrived in the last second",
        "09:30:09 pricing: 290 calls arrived in the last second",
    ],
}

def time_of(entry):
    ____                      # gap 1

timeline = []
for letter, lines in logs.items():
    number = 0
    for line in lines:
        number = number + 1
        time = ____           # gap 2
        cite = ____           # gap 3
        timeline.append([time, cite, line])

____                          # gap 4

for time, cite, line in timeline:
    print(cite, line)
```

> [!check]- Answer & Why
>
> 1. `return entry[0]`: each entry is `[time, cite, line]`, so position 0 is the time. Returning position 1 would sort by tag and rebuild the separate files.
> 2. `line.split()[0]`: the timestamp is the first word.
> 3. `letter + str(number)`: the tag is made before sorting, while the source and line number are still known. `str` turns the number into text so it can be joined to the letter.
> 4. `timeline.sort(key=time_of)`: this orders entries from all sources together. It goes *after* both loops, once every line has been collected.
>
> The printed order is **R1, C1, D1, C2, R2, C3, C4, C5, R3**.

#### Your task 2: label the causes

> [!question] Complete the two empty rows
>
| Label | Claim | Evidence |
| --- | --- | --- |
| Symptom | A user could not load their cart | C4 |
| Trigger | ? | ? |
| Amplifier | ? | ? |
>
> For each row, also say which links are shown and which are inferred.

> [!check]- Answer & Why
>
| Label | Claim | Evidence |
| --- | --- | --- |
| Trigger | The canary release made one instance send 20 pricing calls per view, pushing pricing past capacity | D1, C2, R2 (compare C1, R1) |
| Amplifier | Retries doubled arrivals on the overloaded service | C3, C5, R3 |
>
> **Why the numbers fit:** nine old instances send 45 calls per second. The canary handles 5 views × 20 items = 100 calls. The total is 145, matching R2 and exceeding 100. One retry of every call gives 290, matching R3.
>
> **Shown:** the release (D1), the 20 calls (C2), the rise in arrivals (R2, R3) and the retries (C3, C5). **Inferred:** that the new version is why the canary sends 20 calls. The contrast between C1 and C2 and the timing support this strongly.
>
> The 20-calls-per-view behavior also multiplies load. It belongs under *trigger* here because it arrives with the change and leaves when the change is removed. Retries are a separate behavior that can keep the overload going.

#### Your task 3: test a tempting shortcut

> [!question] A teammate argues  
> "The first timeout is from cart-3, which runs the old version (C3). So the canary is not involved. And after a rollback everything will recover." Evaluate both claims.

> [!check]- Answer & Why  
> **First claim: wrong.** All instances share pricing. The canary overloads it, and *any* caller can then time out. Since old instances send most of the cart views, one of them can easily report first. Where a failure is reported does not tell you who caused it. R2's total also hides which instance sent the calls, and C2 reveals it.
>
> **Second claim: not guaranteed.** After rollback there are 50 new calls per second. If every one still times out and is retried once, arrivals are 100 per second, equal to capacity. That leaves no spare capacity to drain the waiting calls. Roll back **and** limit retries, then check that the symptom has stopped.

### Boundary Conditions & Failure Modes

| When it breaks | What goes wrong | What to do |
| --- | --- | --- |
| **Clocks disagree** (one machine's clock runs ahead or behind another's) | If the payments clock ran 6 s fast, P1 would read `14:00:06` and appear *after* the first timeout. | Look for pairs with a known order, such as a call being sent before it is received. An impossible order reveals the clock difference. |
| Events closer together than the timestamps can separate | Tied or near-tied lines print in an order that may be false. | Treat their order as unknown. |
| Dates, time zones or formats differ | Text sorting fails, for example across midnight. | Convert every time to one full date-and-time format in one time zone before sorting. |
| A process is killed or fails silently | The most important line is never written. | Read the platform's log of kills and restarts, and note the gap. |
| No starting event appears | It is tempting to promote the first failure to "trigger". | Write "trigger not found in these logs". It may be gradual or recorded elsewhere. |
| Cause and effect form a loop | Each event seems to cause the other. | Label what started the loop as trigger and what sustains it as amplifier. |

A timeline shows **order**. Order can rule a cause out if the clocks agree (a later event cannot cause an earlier one), but being earlier does not prove that something was a cause.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Write your merged order, three labels, citations and shown/inferred marks before opening either answer.

#### Problem 1: Unassisted

> [!question] The product page fails at 18:00  
> Files: `A` = app, `W` = web server, `B` = database, `K` = cache.
>
> 
>
```text
A1 18:00:03 app: product page timed out after 3000 ms, reloading automatically
A2 18:00:06 app: reload timed out, showed "something went wrong" to the user
W1 18:00:01 web: product list not in cache, asked database (400 requests did this in the last second)
B1 18:00:02 database: 400 copies of the product list query running (normally 1)
B2 18:00:05 database: 750 copies of the product list query running
K1 18:00:00 cache: product list entry expired
```
>
> Build the timeline, label it, and propose one action against the trigger and one against the amplifier.

> [!check]- Answer & Why  
> **Order:** K1, W1, B1, A1, B2, A2.
>
| Label | Claim | Evidence |
| --- | --- | --- |
| Trigger | The cached product list expired | K1 (shown); that it caused the misses in W1 is inferred, though strongly supported |
| Amplifier | Every miss ran the same query, and automatic reloads added more | W1, B1 for the duplicate queries; A1, B2 for reloads (the link to B2 is inferred) |
| Symptom | The user saw a failed page | A2 |
>
> **Actions:** against the trigger, refresh the entry before it expires. Against the amplifier, let one request rebuild the entry while the others wait for its result, and delay or limit automatic reloads.
>
> **Why:** A1 is the first failure report, but the app is only where the delay was felt. K1 reports no failure, yet it is where the chain begins. This is a thundering herd.

#### Problem 2: Transfer to a new shape

> [!question] Exports stop being accepted  
> An API puts export jobs on a queue that holds at most 100. One worker takes them in turn. If the worker dies, the queue hands its unfinished job to the restarted worker.
>
> Files: `A` = API, `W` = worker, `M` = platform.
>
> 
>
```text
A1 11:00:00 api: queued export job 1 (2000000 rows)
A2 11:05:00 api: queue full (100 of 100), refused a new export request
W1 11:00:01 worker: started export job 1
W2 11:00:31 worker: started export job 1
M1 11:00:20 platform: killed worker, memory limit exceeded
M2 11:00:30 platform: restarting worker
M3 11:00:50 platform: killed worker, memory limit exceeded
```
>
> Label it with citations. Then explain whether "just restart the worker" would fix it.

> [!check]- Answer & Why  
> **Order:** A1, W1, M1, M2, W2, M3, A2.
>
| Label | Claim | Evidence |
| --- | --- | --- |
| Trigger | A very large job entered the queue | A1, W1, M1. That its size exhausted memory is **inferred**. |
| Amplifier | Each restart takes the same job and is killed again, so jobs behind it wait | M2, W2, M3, plus the queue rule in the setup |
| Symptom | New export requests are refused | A2 |
>
> **Restarting will not fix it.** Restarts are already happening and are part of the loop. Set job 1 aside so other jobs can run, limit how many times one job is attempted, and then make large exports fit within memory (for example, by processing rows in batches).
>
> **What transfers:** there are no client retries here, yet repeating the same work still amplifies the failure. The worker's own log never reports a failure, because the platform killed it. The first line that does report one (M1) is also not where the chain begins.

### Retention Anchors

**Decision triggers**

- A failure crosses services: merge the logs before explaining it.
- You find a timeout: ask what made the other side slow.
- A change appears just before the harm: treat it as a candidate trigger, then look for a line that links them.
- The trigger is removed but harm continues: look for a loop.

**Invariants**

- Tag each line **before** sorting.
- Every label has at least one cited line.
- Every link is marked shown or inferred.
- Symptom, trigger and amplifier call for separate actions.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The first error is the root cause." | The first failure report shows where pain was noticed. Walk further back. |
| "It happened first, so it caused it." | Timing supports a link but does not prove it. |
| "The script printed it first, so it happened first." | Ties and clock differences can produce false order. |
| "No error line, so that service was fine." | A killed or silent process may write nothing. |
