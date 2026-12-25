## Build and Replay a Streaming Detector

### Advance Organizer

**Goal:** write a two-step sequence detector from a blank file, then predict its alerts and delay when records arrive shuffled, duplicated and late.

**When this applies:** an attack shows up as two or more linked records, those records may come from different sensors, and you want the alert while data is still arriving.

**Prerequisite refreshers**

- **Parse, validate, enrich (ch07.it02):** turn a raw line into named fields, reject broken lines, and add context.
- **Late and out-of-order events (ch07.it04):** a watermark is the line in event time behind which a record counts as late.
- **Bounded state (ch07.it05):** the detector remembers past steps only as long as they can still matter.
- **Crashes and duplicates (ch07.it06):** at-least-once delivery can hand you a record twice, so alerts need idempotent keys.
- **Sequence rules (ch05.it05):** link step A to step B by a shared entity, in order, within a time window.

**Two new ideas**

- **End-to-end replay:** feed recorded raw lines through the *whole* detector, in an arrival order you control, and compare the output with what you expected. A rule test checks the matching logic. A replay also checks parsing, lateness, duplicates and state expiry.
- **Detection latency:** the time the alert is emitted minus the event time of the step that completes the attack sequence.

> [!question] Entry Prediction  
> Step A is "a web server starts a shell". Step B is "that shell, or its child, uploads a lot of data". This detector passes a test on a file sorted by time.
>
> 
>
```python
shells = set()
for e in events:                      # one at a time, in ARRIVAL order
    if is_a(e):
        shells.add((e["host"], e["proc"]))
    elif is_b(e) and (e["host"], e["parent"]) in shells:
        alert(e)
```
>
> How many alerts do you get if (1) A arrives, then B; (2) B arrives, then A; (3) A arrives, then B twice?

> [!check]- Answer & Why  
> **1, 0 and 2.**
>
> In case 2, B checks for a shell that has not arrived yet, and nothing ever looks at B again. In case 3, nothing remembers that B was already handled.
>
> Passing on a sorted file only shows that the logic works when arrival order equals event order. A live stream does not promise that. The code also never checks the time window and never deletes state.

### Conceptual Why + Worked Example

#### Start with the raw records

These records are invented for the lesson. `ts` is the event time in seconds after 10:00:00 UTC. `exec` records come from an eBPF process sensor, and `conn` records come from egress flow metadata that has been linked to processes. `proc` is the stable process key (PID@start time).

```json
{"id":"x9","type":"exec","host":"web-1","ts":90,"proc":"900@90","parent":"310@5","parent_exe":"/usr/sbin/cron","exe":"/bin/sh"}
{"id":"x1","type":"exec","host":"web-1","ts":100,"proc":"4410@100","parent":"812@7","parent_exe":"/usr/sbin/nginx","exe":"/usr/bin/dash"}
{"id":"x2","type":"exec","host":"web-1","ts":101,"proc":"4412@101","parent":"4410@100","parent_exe":"/usr/bin/dash","exe":"/usr/bin/curl"}
{"id":"f1","type":"conn","host":"web-1","ts":130,"proc":"4412@101","parent":"4410@100","sni":"files.example.net","bytes_out":48000000,"bytes_in":12000}
{"id":"f9","type":"conn","host":"web-1","ts":140,"proc":"901@91","parent":"900@90","sni":"backup.example.com","bytes_out":500000000,"bytes_in":90000}
{"id":"x5","type":"exec","host":"web-2","ts":400,"proc":"77@400","parent":"1@0","parent_exe":"/usr/lib/systemd/systemd","exe":"/usr/sbin/logrotate"}
```

The attack is `x1` → `x2` → `f1`. The cron backup (`x9`, `f9`) is a benign look-alike: it has a shell and a huge upload, but no web server parent.

#### State the rule

| Part | Choice | Why |
| --- | --- | --- |
| Step A | `nginx` starts a shell | A web server rarely needs an interactive-style shell (confirm this against your baseline) |
| Step B | At least 1,000,000 bytes out, and out ≥ 10 × in | A mostly one-way upload |
| Link | Same host, and the connection's `proc` or `parent` is the shell | A process link is stronger than "same host" |
| Order and window | $0 \le t_B - t_A \le 600$ s | Uses event time, never arrival order |

The rule never names `files.example.net`. A blocklist entry for that name stops matching as soon as the attacker rotates it, while this behavior stays visible. The thresholds are illustrative; real ones come from a threshold sweep on baseline data.

Extra records such as `x2` and `x5` add nothing to the match. What matters is that `proc`, `parent` and `parent_exe` are present and correct.

#### Build it in five moves

```mermaid
flowchart TD
    R["Raw line"] --> P{"1. Parses and has required fields?"}
    P -- "no" --> D["Dead-letter queue"]
    P -- "yes" --> L{"2. Older than watermark?"}
    L -- "yes" --> LP["Late path"]
    L -- "no" --> S{"3. ID already seen?"}
    S -- "yes" --> X["Ignore duplicate"]
    S -- "no" --> M["4. Store this step and look for its partner"]
    M -- "pair satisfies rule" --> A["Alert store, one entry per alert key"]
    M --> W["5. Advance watermark and expire state"]
```

The key design choice is in move 4: **store whichever step arrives first, and let the second one complete the match.** Event times then decide whether the order was right.

```python
import json

WINDOW = 600      # max seconds from step A to step B
LATENESS = 120    # how far behind the newest event time we still accept
WEB = {"/usr/sbin/nginx"}
SHELLS = {"/bin/sh", "/bin/bash", "/usr/bin/dash", "/usr/bin/bash"}
NEED = {"exec": {"id", "ts", "arrived", "host", "proc", "parent", "parent_exe", "exe"},
        "conn": {"id", "ts", "arrived", "host", "proc", "parent", "bytes_out", "bytes_in"}}

def is_a(e):
    return e["type"] == "exec" and e["parent_exe"] in WEB and e["exe"] in SHELLS

def is_b(e):
    return (e["type"] == "conn" and e["bytes_out"] >= 1_000_000
            and e["bytes_out"] >= 10 * e["bytes_in"])

def run(lines):
    newest = 0      # largest event time processed so far
    seen = {}       # event id -> event time (duplicate filter)
    shells = {}     # (host, process key) -> step A record
    uploads = []    # step B records, kept in case their A arrives later
    alerts = {}     # alert key -> alert (stands in for the alert store)
    late, dead = [], []
    for line in lines:
        # 1. parse and validate
        try:
            e = json.loads(line)
            if not NEED[e["type"]] <= e.keys():      # any required field missing?
                raise KeyError("missing field")
        except (ValueError, KeyError, TypeError):
            dead.append(line)
            continue
        # 2. too late?
        if e["ts"] < newest - LATENESS:
            late.append(e["id"])
            continue
        # 3. duplicate?
        if e["id"] in seen:
            continue
        seen[e["id"]] = e["ts"]
        # 4. remember this step and look for its partner
        pairs = []
        if is_a(e):
            shells[(e["host"], e["proc"])] = e
            pairs = [(e, b) for b in uploads]
        elif is_b(e):
            uploads.append(e)
            for k in [(e["host"], e["proc"]), (e["host"], e["parent"])]:
                if k in shells:
                    pairs.append((shells[k], e))
        for a, b in pairs:
            if (a["host"] == b["host"] and a["proc"] in (b["proc"], b["parent"])
                    and 0 <= b["ts"] - a["ts"] <= WINDOW):
                key = f'webshell-upload|{a["host"]}|{a["proc"]}'
                # setdefault writes only if the key is new
                alerts.setdefault(key, {"a": a["id"], "b": b["id"],
                                        "latency": e["arrived"] - b["ts"]})
        # 5. advance the watermark, then drop state that can no longer match
        newest = max(newest, e["ts"])
        mark = newest - LATENESS
        seen = {i: t for i, t in seen.items() if t >= mark}
        shells = {k: a for k, a in shells.items() if a["ts"] + WINDOW >= mark}
        uploads = [b for b in uploads if b["ts"] >= mark]
    return alerts, late, dead
```

#### Why the expiry lines are safe

Every record accepted from now on has $ts \ge mark$. Delete an item only when no such record could still use it.

| Stored item | What could still arrive for it | Delete when |
| --- | --- | --- |
| Step A at $t_A$ | A step B with $t_B \le t_A + W$ | $t_A + W < mark$ |
| Step B at $t_B$ | A step A with $t_A \le t_B$ | $t_B < mark$ |
| Seen ID at time $t$ | A copy with the same time $t$ | $t < mark$ (the copy would go to the late path) |

Here $W$ is the window. A step A lives for about $W$ plus the allowed lateness, while a step B lives only about the allowed lateness. This code rebuilds its collections on every record to stay readable; a high-volume detector would index state by expiry time.

#### Replay it end to end

The replay stamps each record with `arrived`, the simulated time the detector receives it.

```python
BY_ID = {}   # fill from the six raw lines above: BY_ID[record["id"]] = record

def replay(schedule):                       # [(arrival time, record id), ...]
    lines = [json.dumps({**BY_ID[i], "arrived": t}) for t, i in sorted(schedule)]
    return run(lines)
```

**Output**

| Run | Arrival schedule `time:id` | Alerts | Latency | Why |
| --- | --- | --- | --- | --- |
| Sorted | 92:x9, 102:x1, 103:x2, 132:f1, 142:f9, 402:x5 | 1 | 2 s | `f1` completes the pair on arrival |
| Shuffled and duplicated | 135:f1, 137:x2, 140:f1, 150:f9, 155:x9, 160:x1, 161:x1 | 1 | 30 s | `f1` waits in state for `x1`; copies are ignored |
| Very late A | 132:f1, 142:f9, 402:x5, 600:x1 | 0 | none | `x5` moves the watermark to 280, so `x1` (100) is late |
| Same, `LATENESS = 600` | same as above | 1 | 470 s | `x1` is accepted |

#### Predict the latency

With this emit-on-match design, and ignoring compute time:

$$
\text{latency} = \max(r_A, r_B) - t_B
$$

Here $r$ is arrival time and $t$ is event time. In the shuffled run, $\max(160, 135) - 130 = 30$ s.

Allowed lateness does **not** appear in the formula. It decides whether a record is accepted and how long state is kept. It does not make this detector wait before alerting.

This unit starts the clock at the completing step, because the rule cannot be true before that step happens. If you start at the first attacker action instead, say so, since the number will be larger.

#### Test the promise, not one ordering

If no record goes to the late path, the set of alert keys matches the sorted run. Latency may differ. A shuffle test checks this:

```python
import random

sorted_run = [(92,"x9"), (102,"x1"), (103,"x2"), (132,"f1"), (142,"f9"), (402,"x5")]
expected = set(replay(sorted_run)[0])

for seed in range(20_000):
    r = random.Random(seed)
    schedule = [(BY_ID[i]["ts"] + r.randint(0, 700), i)
                for i in BY_ID for _ in range(2)]      # every record twice
    alerts, late, dead = replay(schedule)
    if not late:
        assert set(alerts) == expected
    else:
        assert set(alerts) <= expected                 # may miss, never invents
```

All assertions pass for the code above; 5,093 of the 20,000 schedules had no late records. The rest show why you must also inspect the late path.

### Faded Example

A cloud rule over audit records, simplified to common field names:

- **Step A:** `AssumeRole` from a source IP that is new for that principal. It returns `issued_key`.
- **Step B:** a privilege-escalating change made with that same key (the field `key`).
- **Settings:** `WINDOW = 3600`, `LATENESS = 900`.

```json
{"id":"c1","ts":1000,"action":"AssumeRole","principal":"user/ci-deploy","source_ip":"203.0.113.50","issued_key":"ASIA-K1"}
{"id":"c2","ts":1210,"action":"AttachRolePolicy","key":"ASIA-K1","source_ip":"203.0.113.50"}
{"id":"c3","ts":2200,"action":"ListBuckets","key":"ASIA-Z9","source_ip":"198.51.100.7"}
```

> [!question] Fill blanks 1 to 5, then predict two runs  
> `KNOWN` maps each principal to its baseline source IPs, and `ESCALATE` lists the risky actions. State starts empty, as in the worked example.
>
> 
>
```python
if e["ts"] < newest - LATENESS:
    late.append(e["id"]); continue
if e["id"] in seen: continue
seen[e["id"]] = e["ts"]
pairs = []
if e["action"] == "AssumeRole" and e["source_ip"] not in KNOWN.get(e["principal"], set()):
    assumed[e["issued_key"]] = e
    pairs = ________                       # (1)
elif e["action"] in ESCALATE:
    changes.append(e)
    if ________:                           # (2)
        pairs = [(assumed[e["key"]], e)]
for a, b in pairs:
    if 0 <= b["ts"] - a["ts"] <= WINDOW:
        alerts.setdefault(________, e["arrived"] - b["ts"])     # (3)
newest = max(newest, e["ts"]); mark = newest - LATENESS
seen = {i: t for i, t in seen.items() if t >= mark}
assumed = {k: a for k, a in assumed.items() if ________}        # (4)
changes = [b for b in changes if ________]                      # (5)
```
>
> - **Run X:** 1500:c2, 1620:c1, 1700:c2
> - **Run Y:** 1500:c2, 2260:c3, 2300:c1

> [!check]- Answer & Why
>
> 1. `[(e, b) for b in changes if b["key"] == e["issued_key"]]`. A late-arriving A must search the waiting changes.
> 2. `e["key"] in assumed`. The issued-key link is exact, so no guess by IP or role name is needed.
> 3. `f'role-escalate|{a["issued_key"]}'`. The same data gives the same key on every replay.
> 4. `a["ts"] + WINDOW >= mark`. A future change could still fall inside its window.
> 5. `b["ts"] >= mark`. An older A could still be accepted.
>
> **Run X:** one alert, latency $1620 - 1210 = 410$ s. The second `c2` is a duplicate. Nearly all of the delay comes from waiting for `c1` to be delivered, so faster matching code would not help.
>
> **Run Y:** no alert. `c3` moves the watermark to $2200 - 900 = 1300$, so `c1` (1000) is late. `c2` has also been expired. The late path holds `c1`, and someone or some batch job must search it against stored history.

### Boundary Conditions & Failure Modes

#### When correct matching code still misses

| Condition | What happens | Response |
| --- | --- | --- |
| One source delivers slowly, as cloud audit logs can | Faster sources push the watermark past it | Set lateness from measured delays, or keep a watermark per source and use the smallest |
| A record carries a far-future time | The watermark jumps, and normal records become late | Reject times that exceed arrival time by more than a set tolerance |
| Sensor clocks differ by up to $s$ seconds | $t_B - t_A$ can be slightly negative | Allow $-s \le t_B - t_A$, and expire B only when $t_B + s < mark$ |
| Flow byte totals are written when the connection closes | A long upload reports B late, possibly outside the window | Measure this delay; consider interim flow records if the sensor offers them |
| A required field is renamed | Records go to the dead-letter queue and alerts fall to zero | Watch that queue, and replay real recorded lines from your own sensors |
| Restart with a saved offset but lost state | Stored A steps vanish | Checkpoint state with the offset, or re-read at least window plus lateness of input |

When you re-read input after a restart, the alert store must still remember old keys. It then absorbs the repeated alerts.

#### When the attacker changes procedure

| Mutation | Result |
| --- | --- |
| New destination name or IP, or a renamed `curl` | Still detected |
| The shell replaces itself with the uploader (`execve`, same process key) | Still detected through `proc` |
| Shell starts another shell, which starts the uploader | **Missed:** the link reaches only one generation |
| Upload split into connections under 1,000,000 bytes | **Missed** |
| Upload waits more than 600 s | **Missed** |
| Web server runs an interpreter that uploads by itself, with no shell | **Missed** |

These misses belong in the rule's residual evasion statement. An ancestry walk would address the second shell; byte totals per shell would address splitting.

#### What a replay does not prove

A replay shows that the pipeline behaves as designed on those records. It does not measure precision. If the rule raises zero false alerts on 300 independent, representative benign host-days, the rule of three puts an approximate 95% upper bound on the false positive rate at $3/300 = 1\%$ per host-day. On 2,000 hosts, that bound still allows about 20 false alerts a day.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: write it from a blank file  
> **Rule:** A is a process running from `/dev/shm/` that writes an `authorized_keys` file. B is a successful SSH login to the same host and account from a new source, within 86,400 s after A. Use `LATENESS = 300`.
>
| ID | Record | Host, account | `ts` |
| --- | --- | --- | --- |
| k1 | A: key file write | db-1, deploy | 1000 |
| l1 | B: new-source login | db-1, deploy | 4000 |
| k2 | A: key file write | db-2, deploy | 2000 |
| l2 | B: new-source login | db-2, deploy | 2600 |
>
> **Arrivals:** 2005:k2, 2602:l2, 4003:l1, 4010:k1, 4012:l2
>
> Write the detector. Predict the alerts, latencies and late-path contents. Then repeat the prediction for `LATENESS = 3600`.

> [!check]- Answer & Why
>
> 
>
```python
import json

def run(lines, LATENESS=300, WINDOW=86400):
    newest, seen, writes, logins, alerts, late = 0, {}, {}, [], {}, []
    for line in lines:
        e = json.loads(line)        # add validation and dead-letter as before
        if e["ts"] < newest - LATENESS:
            late.append(e["id"]); continue
        if e["id"] in seen: continue
        seen[e["id"]] = e["ts"]
        k = (e["host"], e["account"]); pairs = []
        if (e["type"] == "write" and e["exe"].startswith("/dev/shm/")
                and e["path"].endswith("/authorized_keys")):
            writes.setdefault(k, []).append(e)          # a LIST per key
            pairs = [(e, b) for b in logins if (b["host"], b["account"]) == k]
        elif e["type"] == "login" and e["new_source"]:  # set by enrichment
            logins.append(e)
            pairs = [(a, e) for a in writes.get(k, [])]
        for a, b in pairs:
            if 0 <= b["ts"] - a["ts"] <= WINDOW:
                key = f'key-plant-login|{a["host"]}|{a["account"]}|{a["id"]}'
                alerts.setdefault(key, e["arrived"] - b["ts"])
        newest = max(newest, e["ts"]); mark = newest - LATENESS
        seen = {i: t for i, t in seen.items() if t >= mark}
        writes = {k: [a for a in v if a["ts"] + WINDOW >= mark] for k, v in writes.items()}
        writes = {k: v for k, v in writes.items() if v}
        logins = [b for b in logins if b["ts"] >= mark]
    return alerts, late
```
>
> **Lateness 300:** one alert, for db-2, with latency 2 s. The late path holds `k1` and the second `l2`. db-1 is missed: `l1` moved the watermark to 3700, and `k1` is at 1000.
>
> **Lateness 3600:** two alerts, db-2 at 2 s and db-1 at $4010 - 4000 = 10$ s. The second `l2` is ignored as a duplicate, and nothing is late.
>
> **The lesson:** a 24-hour *window* did not save a record that broke a 5-minute *lateness* limit. The window describes attacker timing; lateness describes delivery delay. More lateness costs more stored IDs and login records.
>
> **The trap:** if you keep only one write per host and account, a later write overwrites an earlier one and can erase a valid match.

> [!question] 2. Transfer: a rule about something missing  
> "Alert on a privileged change that has **no** approval record timed at or before it." `LATENESS = 900`, and the change has `ts = 5000`.
>
> After the change, these records arrive: an unrelated event (`ts` 5400) at 5403, then another (`ts` 5950) at 5953.
>
> When can the alert be emitted, and what is its latency? What happens if an approval timed 4900 arrives at 5700? At 6000?

> [!check]- Answer & Why  
> The detector cannot alert when the change arrives, because a valid approval may still be on its way. It must wait until the watermark passes 5000. That happens with the record timed 5950, which puts the mark at 5050. **Latency is $5953 - 5000 = 953$ s.**
>
> - **Approval arrives at 5700:** the mark is 4500, so it is accepted. No alert.
> - **Approval arrives at 6000:** it is now late, and the alert has already fired. The late path must check it and mark that alert as a false positive.
>
> Unlike emit-on-match, **an absence rule pays the allowed lateness as latency**. It also needs newer records to move the watermark. If none arrive, this design keeps waiting.

### Retention Anchors

**Decision triggers**

- Two linked records can arrive in either order: store both sides.
- A rule says "no X happened": wait for the watermark, and budget that delay.
- Someone says "it passed on the file": ask for shuffled, duplicated, late and benign replays.

**Invariants**

- Arrival order never decides attack order; event time does.
- With no late records, shuffling and duplication leave the alert keys unchanged.
- Delete state only when no acceptable future record could use it.
- For emit-on-match, latency runs from the completing step to the arrival of the last record needed.

**Common error traps**

- Treating the window and the allowed lateness as one setting.
- Dropping late records without counting or searching them.
- Building the alert key from arrival time or a random number.
- Reading "no alerts" as "no attack" without checking the late path and dead-letter queue.

**Blank-file checklist:** parse, late, duplicate, match, expire.

**Next Steps**

Continue to ch07.it08, **Watching the Watcher**. Your detector can now be replayed and checked. The next question is how you would know that the live one has stopped receiving data or is no longer keeping up.
