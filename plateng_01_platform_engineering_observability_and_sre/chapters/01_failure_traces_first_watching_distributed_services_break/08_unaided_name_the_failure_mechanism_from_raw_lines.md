## Unaided: Name the Failure Mechanism from Raw Lines

### Advance Organizer

**Where you are:** Chapter 1, the last step of "watching distributed services break". You have traced a retry storm, a thundering herd, a memory-pressure out-of-memory (OOM) loop and a missing span. This time nobody tells you which one you are looking at.

**Refresher (ch01.it07):** you merged lines from several services into one time-ordered timeline, labeled events as symptom, trigger or amplifier, and cited a line as evidence for each label.

**Problem solved:** many failures look alike from outside. "Calls are timing out" fits several causes, and each needs a different fix. You will learn to commit to one explanation and then try to break it.

**Three words used throughout:**

- A **log** is the list of lines that programs write while they run.
- **Parsing** means having your own program read those lines and pull out what you need.
- The **platform** is the system that starts your services, checks their health and restarts them. It writes its own lines.

> [!question] Entry Prediction
>
> 
>
```text
14:02:01 checkout: inventory call timed out (attempt 1 of 3)
14:02:02 checkout: inventory call timed out (attempt 2 of 3)
14:02:03 checkout: inventory call timed out (attempt 3 of 3)
```
>
> Is this a retry storm? Choose **yes**, **no** or **cannot tell**, then name one thing you would need to count.

> [!check]- Answer & Why  
> **Cannot tell.** The lines show retries. A retry storm needs more: the retries must add enough load to cause more failures, which cause more retries.
>
> These three lines could come from a single customer request. You would need all attempts compared with first attempts, across many requests, both before and during the trouble. You would also need to know whether `inventory` was struggling before the first retry.

### Concrete-to-Abstract Model

#### Grounded case: one symptom, several stories

Those three timeouts could follow from any of these:

- `inventory` is drowning in repeated calls.
- A cached value expired and many callers hit a slow database at once.
- `inventory` ran out of memory and is restarting.

To choose, you need two new tools.

A **mechanism hypothesis** is a causal claim you can test. It says what started the trouble (trigger), what process turns that into what you see (mechanism and symptom), and what makes it worse (amplifier). If the lines do not show one of these, write "unknown".

A **disconfirming observation** is something that, if you saw it, would show your hypothesis is wrong. It must be:

1. **Ruled out by your hypothesis**, so that seeing it actually hurts the claim.
2. **Observable**, meaning some line or measurement could show it.
3. **Written before you look**, so you cannot adjust it to fit.

"I am wrong if `checkout` never times out" is useless, because you already saw it time out. "I am wrong if `inventory` started failing while every call was still a first attempt" can really defeat a claim that retries started the trouble.

#### The mechanisms you already know

| Mechanism | How it works | Count this | Evidence against it |
| --- | --- | --- | --- |
| Retry storm (Trace 1) | A slow dependency makes callers retry, which adds load | All attempts ÷ first attempts | The ratio stays near 1.0 during the failure |
| Thundering herd (Trace 2) | Expiry or recovery sends many callers at once | Misses or calls per second | No burst at expiry or recovery, or trouble began before it |
| Memory-pressure OOM loop (Trace 3) | Memory reaches its limit, the process is killed, restarts and climbs again | Kills, starts and memory before each kill | Restarts with low memory and no out-of-memory kill |

#### The structure of a diagnosis

```mermaid
flowchart TD
    A["Read the raw lines"] --> B["Write a mechanism hypothesis"]
    B --> C["Name what would prove it wrong"]
    C --> D["Count and look"]
    D --> E{"Did you find it?"}
    E -->|Yes| F["Reject and write a new hypothesis"]
    F --> C
    E -->|No| G{"Could these lines have shown it?"}
    G -->|No| H["Mark untested and name the data needed"]
    G -->|Yes| I["Keep the hypothesis provisionally"]
```

**Invariant:** a diagnosis must rule something out. You keep it only while the thing it rules out has not appeared.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the tempting retry story

Save these lines as `incident_a.log`. `checkout` calls `pricing`, which runs as a single copy.

```text
10:00:00 deploy: pricing version 14 replaced version 13
10:00:05 platform: pricing process started
10:00:10 pricing: memory 90 MB of 512 MB limit
10:00:20 checkout: calling pricing, attempt 1
10:00:20 checkout: pricing replied ok in 40 ms
10:01:00 pricing: memory 210 MB of 512 MB limit
10:02:00 pricing: memory 330 MB of 512 MB limit
10:02:10 checkout: calling pricing, attempt 1
10:02:10 checkout: pricing replied ok in 45 ms
10:03:00 pricing: memory 450 MB of 512 MB limit
10:03:30 checkout: calling pricing, attempt 1
10:03:30 platform: pricing killed, out of memory
10:03:30 checkout: pricing call failed, connection lost
10:03:31 checkout: calling pricing, attempt 2
10:03:31 checkout: pricing call failed, connection refused
10:03:32 checkout: calling pricing, attempt 3
10:03:32 checkout: pricing call failed, connection refused
10:03:40 platform: pricing process started
10:04:00 pricing: memory 90 MB of 512 MB limit
10:04:10 checkout: calling pricing, attempt 1
10:04:10 checkout: pricing replied ok in 40 ms
10:05:00 pricing: memory 210 MB of 512 MB limit
10:06:00 pricing: memory 330 MB of 512 MB limit
10:06:10 checkout: calling pricing, attempt 1
10:06:10 checkout: pricing replied ok in 50 ms
10:07:00 pricing: memory 450 MB of 512 MB limit
10:07:30 platform: pricing killed, out of memory
10:07:40 platform: pricing process started
```

**Step 1: write a first guess and how it could fail.**

- Hypothesis: "Retries from `checkout` overloaded `pricing` until it ran out of memory."
- Wrong if: memory climbs to the limit during a stretch with no retries.

*Why first:* once you have a favorite story, it is easy to notice only the lines that agree with it.

**Step 2: count with code.**

```python
first_attempts = 0
all_attempts = 0
retry_lines = []
kill_lines = []
starts = 0

with open("incident_a.log") as log:
    for number, line in enumerate(log, start=1):   # line plus its number
        if "calling pricing, attempt" in line:
            all_attempts += 1
            attempt = int(line.split("attempt ")[1])  # text after "attempt "
            if attempt == 1:
                first_attempts += 1
            else:
                retry_lines.append(number)
        if "killed, out of memory" in line:
            kill_lines.append(number)
        if "process started" in line:
            starts += 1

print("first attempts:", first_attempts)
print("all attempts:", all_attempts)
print("amplification:", round(all_attempts / first_attempts, 2))
print("retries on lines:", retry_lines)
print("OOM kills on lines:", kill_lines)
print("process starts:", starts)
```

Output:

```text
first attempts: 5
all attempts: 7
amplification: 1.4
retries on lines: [14, 16]
OOM kills on lines: [12, 27]
process starts: 3
```

*Why line numbers:* they let someone else check your evidence. Three starts means one initial start and two restarts.

**Step 3: look for the disconfirming observation.** The first retry (`incident_a.log:14`) comes *after* the first kill (`:12`). After the restart, memory climbs again from 90 to 450 MB (`:19`–`:26`) and ends in a kill (`:27`) with no retries at all. The observation appeared, so the retry hypothesis is **rejected**.

**Step 4: write the replacement.**

| Label | Claim | Evidence | Status |
| --- | --- | --- | --- |
| Symptom | Calls to `pricing` fail | `:13`, `:15`, `:17` | [Confirmed] |
| Mechanism | Memory climbs about 120 MB per minute, the process is killed, restarts and climbs again | `:19`–`:28`, and the same pattern earlier | [Confirmed] |
| Trigger | Version 14 introduced the memory growth | `:1` | [Inference]: it came before the growth, which does not prove it caused it |
| Amplifier | None shown; retries add calls but did not start the climb | `:14`, `:16`, `:23`–`:27` | [Inference] |

**Step 5: state how the replacement could fail.**

- The loop claim is wrong if memory levels off below the limit, or if `pricing` restarts with low memory and no kill. Neither appears here.
- The version 14 claim is wrong if version 13, run under the same conditions, shows the same climb. These lines **cannot** show that, so the claim is untested.

A small detail matters here. The `platform` writes the kill line because an out-of-memory kill on Linux stops the process immediately, giving it no chance to write a last message. If your timeline lacks platform lines, "no OOM message from the service" tells you nothing.

#### Faded practice: complete the diagnosis

Save these lines as `incident_b.log`. `catalog` reads a price list from a cache and falls back to a database.

```text
12:00:00 cache: stored price list, expires in 300 s
12:02:00 catalog: price list served from cache in 5 ms
12:04:59 catalog: price list served from cache in 5 ms
12:05:00 cache: price list expired
12:05:00 catalog: cache miss, querying database
12:05:00 catalog: cache miss, querying database
12:05:00 catalog: cache miss, querying database
12:05:00 catalog: cache miss, querying database
12:05:00 catalog: cache miss, querying database
12:05:03 catalog: database query timed out after 3000 ms
12:05:03 catalog: database query timed out after 3000 ms
12:05:03 catalog: database query timed out after 3000 ms
12:05:03 catalog: database query timed out after 3000 ms
12:05:03 catalog: database query timed out after 3000 ms
12:05:04 catalog: cache miss, querying database
12:05:04 catalog: cache miss, querying database
12:05:04 catalog: cache miss, querying database
12:05:04 catalog: cache miss, querying database
12:05:07 catalog: database query timed out after 3000 ms
12:05:07 catalog: database query timed out after 3000 ms
12:05:07 catalog: database query timed out after 3000 ms
12:05:07 catalog: database query timed out after 3000 ms
```

> [!question] Fill the blanks, then diagnose
>
> 
>
```python
misses_per_second = {}
refills_after_expiry = 0
expired = False

with open("incident_b.log") as log:
    for line in log:
        time = line[:8]          # first 8 characters: HH:MM:SS
        if "price list expired" in line:
            expired = True
        if "cache miss" in line:
            misses_per_second[time] = ________        # blank 1
        if expired and ________ in line:              # blank 2
            refills_after_expiry += 1

print(misses_per_second)
print(refills_after_expiry)
```
>
> Then complete both sentences:
>
> - "The trigger is ___, the mechanism is ___, and it keeps going because ___."
> - "I am wrong if I see ___."

> [!check]- Answer & Why  
> **Blank 1:** `misses_per_second.get(time, 0) + 1`. `.get(time, 0)` returns 0 the first time a second appears.
>
> **Blank 2:** `"stored price list"`.
>
> **Output:**
>
> 
>
```text
{'12:05:00': 5, '12:05:04': 4}
0
```
>
> **Hypothesis:** the trigger is the price list expiring (`incident_b.log:4`). The mechanism is a thundering herd, here a cache stampede: many requests miss together and all query the database (`:5`–`:9`). It keeps going because the queries time out (`:10`–`:14`), nothing refills the cache, and later requests miss too (`:15`–`:18`).
>
> **Disconfirming observations (either one):**
>
> - Database queries were already slow or timing out **before** 12:05:00. Then expiry did not start the trouble.
> - The cache was successfully refilled and the timeouts continued anyway. Then an empty cache is not what sustains them.
>
> The zero refills fit the second part of the claim. The excerpt has no database queries before expiry, so the first observation is **untested**. Check the database's own lines from before 12:05:00.

#### Misconception repair: "One matching symptom confirms it"

It does not. All three incident types can produce failed or timed-out calls, so that symptom cannot separate them.

The same applies to other single clues:

- **"I saw retries, so it is a retry storm."** Incident A had retries with amplification 1.4, and they came after the kill.
- **"It restarted, so it ran out of memory."** A failed liveness check also causes a restart.
- **"I saw no error, so that part worked."** Recall the missing span (Trace 5). A silent failure leaves no line, and an unaccounted gap in a request means work you cannot yet see. Absence is evidence only if something would have recorded the event.
- **"My count is zero, so it did not happen."** Your program may be searching for wording that differs from the log's. Test each search phrase on a line that should match.

### Exit Check (Production & Transfer)

Save these lines as `incident_c.log`. `dispatch` calls `maps`, which runs two copies: `maps-1` and `maps-2`.

```text
18:00:00 dispatch: calling maps, attempt 1
18:00:00 dispatch: maps replied ok in 90 ms
18:00:10 dispatch: calling maps, attempt 1
18:00:10 dispatch: maps replied ok in 95 ms
18:00:18 maps-1: memory 200 MB of 512 MB limit
18:00:18 maps-2: memory 210 MB of 512 MB limit
18:00:20 maps-1: 40 requests waiting for a free worker
18:00:20 maps-2: 45 requests waiting for a free worker
18:00:21 dispatch: calling maps, attempt 1
18:00:22 dispatch: maps call timed out after 1000 ms
18:00:22 dispatch: calling maps, attempt 2
18:00:23 dispatch: maps call timed out after 1000 ms
18:00:23 dispatch: calling maps, attempt 3
18:00:23 dispatch: calling maps, attempt 1
18:00:24 dispatch: maps call timed out after 1000 ms
18:00:24 dispatch: maps call timed out after 1000 ms
18:00:24 dispatch: calling maps, attempt 2
18:00:25 dispatch: maps call timed out after 1000 ms
18:00:25 dispatch: calling maps, attempt 3
18:00:26 dispatch: maps call timed out after 1000 ms
18:00:30 platform: maps-1 liveness check failed 3 times, restarting
18:00:31 maps-2: 110 requests waiting for a free worker
18:00:32 dispatch: calling maps, attempt 1
18:00:33 dispatch: maps call timed out after 1000 ms
18:00:33 dispatch: calling maps, attempt 2
18:00:34 dispatch: maps call timed out after 1000 ms
18:00:34 dispatch: calling maps, attempt 3
18:00:35 dispatch: maps call timed out after 1000 ms
18:00:40 platform: maps-2 liveness check failed 3 times, restarting
```

> [!question] Exit 1: Produce the diagnosis unaided
>
> 1. Write code that reports first attempts, all attempts and amplification **before** and **from** 18:00:20, and counts restarts by cause.
> 2. Name the mechanism. Label the symptom, trigger and amplifiers, citing lines.
> 3. State one observation that would prove your diagnosis wrong.

> [!check]- Answer & Why  
> **Code** (one good version):
>
> 
>
```python
first = {"before": 0, "after": 0}
total = {"before": 0, "after": 0}
restarts = {"liveness": 0, "memory": 0}

with open("incident_c.log") as log:
    for line in log:
        line = line.strip()
        # HH:MM:SS text on the same day sorts in time order
        window = "after" if line[:8] >= "18:00:20" else "before"
        if "calling maps, attempt" in line:
            total[window] += 1
            if line.endswith("attempt 1"):
                first[window] += 1
        if "liveness check failed" in line:
            restarts["liveness"] += 1
        if "out of memory" in line:
            restarts["memory"] += 1

for window in ["before", "after"]:
    print(window, first[window], total[window], total[window] / first[window])
print(restarts)
```
>
> **Output:**
>
> 
>
```text
before 2 2 1.0
after 3 9 3.0
{'liveness': 2, 'memory': 0}
```
>
> **Mechanism:** a retry storm, made worse by liveness restarts.
>
| Label | Claim | Evidence |
| --- | --- | --- |
| Symptom | `dispatch` calls time out | `incident_c.log:10`, `:24` |
| Trigger | **Unknown.** Requests were already queuing before the first timeout | `:7`, `:8` |
| Amplifier | Retries triple the calls from `dispatch` | `:9`–`:19`, `:23`–`:27` |
| Amplifier | Restarting `maps-1` removes capacity, and the queue on `maps-2` grows | `:21`, `:22` |
>
> **Disconfirming observation:** run the same overload with retries turned off. If the queues still grow just as fast and both copies still fail liveness, retries are not an important amplifier. Within an existing log, a ratio that stayed at 1.0 while queues grew would also count against it. Here it is 3.0, the most a three-attempt limit allows.
>
> **What these lines cannot explain:** `dispatch` shows only a few calls, yet 40 or more requests are waiting. [Inference] `maps` has other callers, or the excerpt omits traffic. So you cannot say that `dispatch` retries caused most of the load. Ask for the incoming calls recorded by `maps`, from all callers, before and after 18:00:20.

> [!question] Exit 2: Explain and transfer  
> A teammate says: "Both copies restarted, so this is a memory-pressure loop. Raise the memory limit."
>
> 1. Explain causally why this is unlikely to help.
> 2. What new lines would have made your teammate right?

> [!check]- Answer & Why  
> **1.** The restarts are recorded as liveness failures. Memory was about 200 MB of 512 MB shortly before (`incident_c.log:5`–`:6`), and no out-of-memory kill appears. A higher limit does not add free workers, remove retries or help a health check answer in time.
>
> The likely loop is: queue grows → calls time out → callers retry → queue grows further → liveness checks fail → a copy restarts → less capacity → queue grows further.
>
> [Inference] The liveness checks probably failed because the health endpoint was stuck behind the same busy workers. The lines do not show this. It would be wrong if the health check used separate capacity and failed for another reason.
>
> **2.** You would expect memory readings climbing toward 512 MB, then `platform: ... killed, out of memory`, then a start, then the climb repeating. One memory reading well before a restart cannot rule out a sudden spike, so the platform's recorded restart cause matters.

### Retention Anchors

**Core primitives**

- **Mechanism hypothesis:** trigger, mechanism, symptom and amplifier, with unknowns written as unknown.
- **Disconfirming observation:** what your claim rules out, named before you look.
- **Amplification:** all attempts ÷ first attempts, compared before and during the failure.

**Causal edges**

- Timeouts → retries → more load → more timeouts (retry storm).
- Expiry → simultaneous misses → overloaded database → cache stays empty (stampede).
- Memory climb → kill → restart → climb again (OOM loop).
- Failed liveness check → restart → less capacity (can amplify overload).

**Boundary conditions**

- A matching symptom makes a hypothesis possible, not confirmed.
- "Not found" counts only if the lines could have shown it and your search would have matched it.
- Coming first makes something a candidate trigger, not a proven one.
- A surviving hypothesis is provisional. Say what remains untested.
- Your code matched exact phrases. If someone rewords a log sentence, a count can drop to zero without any error. The next unit starts from that weakness.
