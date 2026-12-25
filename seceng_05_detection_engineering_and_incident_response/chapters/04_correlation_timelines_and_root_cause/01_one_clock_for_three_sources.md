## One Clock for Three Sources

### Advance Organizer

**Goal.** You will write code that converts differently formatted timestamps to UTC, then state which pairs of events can be put in order and which cannot.

**What you already have**

- **Read, Parse, Keep** (ch00.it05): you loop over lines, turn each into named fields and keep what matters.
- **What the Trail Omits and Delays** (ch02.it07): records can be missing or arrive late, so the order in which they reach you is not the order in which things happened.
- **A Log Line Is a Witness Statement** (ch00.it01): a timestamp is part of that statement. It is what the witness says their own watch showed.

**When to use this.** Use it whenever you place records from two or more sources side by side, and before you write any sentence containing "then", "after" or "because of".

> [!question] Entry Prediction  
> A build server, `build-07`, is under investigation. You have three records (trimmed). In what order did these events happen?
>
> 
>
```text
A  host audit log
type=SYSCALL msg=audit(1797559930.412:8801): syscall=59 ppid=4410 pid=4471 uid=998 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1797559930.412:8801): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/ci-role"

B  cloud API audit log
{"eventTime":"2026-12-18T02:11:52Z","eventName":"ListBuckets","sourceIPAddress":"203.0.113.50",
 "userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/ci-role/i-0a1b2c3d4e5f67890"}}

C  egress gateway flow log
{"ts":"2026-12-18T10:12:05.200+08:00","src":"10.20.4.17","dst":"198.51.100.23","dport":443,"bytes_out":48210332}
```

> [!check]- Answer & Why  
> **These records alone cannot tell you.**
>
> Converted to UTC, they read B (02:11:52), C (02:12:05.200), A (02:12:10.412). That suggests the role's credential was used from outside *before* anyone on the server asked for it. You might conclude it had leaked earlier by some other route.
>
> But suppose you then check the clock on `build-07` and find it is 40 seconds fast. A really happened at 02:11:30.412, **before** B. The record with the latest timestamp was the first event.
>
> Converting formats fixes how a time is written. It does not fix the clock that wrote it.

### Conceptual Why + Worked Example

#### Step 1: Write every time the same way

**Timestamp normalization** means rewriting every timestamp into one agreed form. Here that form is a UTC date and time.

| Source | As written | How to read it | What moment it marks |
| --- | --- | --- | --- |
| Host audit log | `1797559930.412` | **Epoch time**: seconds since 1970-01-01 00:00:00 UTC | Start of the system call |
| Cloud API log | `2026-12-18T02:11:52Z` | `Z` means UTC; whole seconds only | Completion of the request |
| Gateway flow log | `2026-12-18T10:12:05.200+08:00` | Local time, 8 hours ahead of UTC, so 02:12:05.200 UTC | First packet (on this gateway) |

The last column matters. The Linux kernel takes the audit time when the system call is entered, using a coarse (low-resolution) clock. A cloud record's `eventTime` is when the request finished, as read on the service host that handled it. [[PATCH] audit: use ktime_get_coarse_real_ts64() for timestamps +2](https://listman.redhat.com/archives/linux-audit/2018-July/014273.html)

So A says when `curl` **started**, not when the credential arrived.

#### Step 2: Measure how wrong each clock is

**Clock skew** is the difference between what a clock reads and the true time at the same instant. This unit stores it as `offset = clock reading − true time`, so a positive number means the clock is fast.

To measure it, use a trusted, synchronized machine as your reference:

1. Note your reference time $r_1$: `03:00:00.0`
2. Ask the host for its time $h$: it replies `03:00:40.5`
3. Note your reference time $r_2$ when the reply arrives: `03:00:01.0`

$$
\text{offset} = h - \frac{r_1 + r_2}{2} = +40.0\text{ s}, \qquad \text{error} = \frac{r_2 - r_1}{2} = 0.5\text{ s}
$$

*Why this works:* the host read its clock at some instant between $r_1$ and $r_2$. Guessing the midpoint can be wrong by at most half the round trip.

Take this reading during collection, before anyone powers off or reboots the host.

On a host that syncs time with the `chrony` service, `chronyc tracking` also helps. Its documented worst-case error is the system time offset (ignoring sign) plus root dispersion plus half the root delay. Do not read its `Skew` line as your clock skew: that line is an error bound on the clock's frequency, meaning its rate. [manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/noble/man1/chronyc.1.html)[manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/jammy/man1/chronyc.1.html)

#### Step 3: Give each event a window, not a point

An **ordering uncertainty window** is the range of true times a record could stand for: the corrected time, plus or minus the remaining error.

| Clock | Offset | Error | Basis |
| --- | --- | --- | --- |
| Host | +40.0 s | ±0.5 s | Measured above |
| Cloud | 0 s | ±1.0 s | Working assumption for this unit: synchronized service hosts and whole-second text. Not a published guarantee. |
| Gateway | 0 s | ±0.1 s | Measured the same way as the host |

Two events from different clocks can be ordered only if their windows do not overlap:

$$
|t_B - t_A| > e_A + e_B
$$

Here $t$ is a corrected time and $e$ is that clock's error.

Two events from **the same single clock** are different. Both carry the same offset, so it cancels when you subtract. You need only a gap larger than the clock's resolution, provided nobody changed the clock in between.

```mermaid
flowchart TD
    R["Raw timestamp"] --> Z{"Epoch value or written zone?"}
    Z -- "no" --> S["Stop and find the source's zone setting"]
    Z -- "yes" --> U["Normalize to UTC"]
    U --> C["Subtract that clock's offset"]
    C --> K{"Both events from one single clock?"}
    K -- "yes" --> T["Margin = clock resolution"]
    K -- "no" --> E["Margin = error A + error B"]
    T --> D{"Is the gap larger than the margin?"}
    E --> D
    D -- "yes" --> O["Order is supported"]
    D -- "no" --> N["Order is unknown"]
```

#### The complete code

A fourth record joins the three. It is D, a second host record showing `tee` creating `/etc/cron.d/ci-sync` (a persistence mechanism) at host time `1797559965.600`.

```python
from datetime import datetime, timezone, timedelta   # a moment, the UTC zone, a duration
from itertools import combinations                   # yields every pair once

def to_utc(text):
    """Turn one timestamp string into a UTC datetime."""
    if text.replace(".", "", 1).isdigit():           # digits and one dot: epoch seconds
        return datetime.fromtimestamp(float(text), tz=timezone.utc)
    if text.endswith("Z"):                           # Z means UTC
        text = text[:-1] + "+00:00"                  # Python before 3.11 cannot read Z
    moment = datetime.fromisoformat(text)
    if moment.tzinfo is None:                        # no zone written in the text
        raise ValueError("no time zone: " + text)    # stop instead of guessing
    return moment.astimezone(timezone.utc)

CLOCKS = {   # all values in seconds
    "host":    {"offset": 40.0, "error": 0.5, "one_clock": True},
    "cloud":   {"offset": 0.0,  "error": 1.0, "one_clock": False},  # many service hosts
    "gateway": {"offset": 0.0,  "error": 0.1, "one_clock": True},
}
RESOLUTION = 0.01   # same-clock readings closer than this stay unordered

def corrected(event):
    clock = CLOCKS[event["source"]]
    return to_utc(event["time"]) - timedelta(seconds=clock["offset"])   # remove the skew

def order(a, b):
    gap = (corrected(b) - corrected(a)).total_seconds()   # positive: b looks later
    if a["source"] == b["source"] and CLOCKS[a["source"]]["one_clock"]:
        margin = RESOLUTION                               # shared offset has cancelled
    else:
        margin = CLOCKS[a["source"]]["error"] + CLOCKS[b["source"]]["error"]
    if gap > margin:
        return a["id"] + " first"
    if gap < -margin:
        return b["id"] + " first"
    return "unknown"                                      # a real answer, not a failure

# How to pull the time text out of each raw line:
#   audit:   line.split("audit(")[1].split(":")[0]
#   cloud:   json.loads(line)["eventTime"]
#   gateway: json.loads(line)["ts"]
events = [
    {"id": "A", "source": "host",    "time": "1797559930.412"},
    {"id": "B", "source": "cloud",   "time": "2026-12-18T02:11:52Z"},
    {"id": "C", "source": "gateway", "time": "2026-12-18T10:12:05.200+08:00"},
    {"id": "D", "source": "host",    "time": "1797559965.600"},
]
for a, b in combinations(events, 2):
    print(a["id"], b["id"], order(a, b))
```

#### What it finds

| Pair | Corrected gap | Margin | Verdict |
| --- | --- | --- | --- |
| A, B | 21.588 s | 1.5 s | A first |
| A, C | 34.788 s | 0.6 s | A first |
| A, D | 35.188 s | 0.01 s (same clock) | A first |
| B, C | 13.2 s | 1.1 s | B first |
| B, D | 13.6 s | 1.5 s | B first |
| C, D | 0.4 s | 0.6 s | **unknown** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Clock correction and ordering uncertainty windows (svg_diagram)</title>  
<text x="10" y="20" fill="currentColor" font-weight="bold">1. Converted to UTC only</text>  
<line x1="90" y1="55" x2="600" y2="55" stroke="currentColor" />  
<circle cx="252" cy="55" r="5" fill="`#9333ea`" /><text x="252" y="43" text-anchor="middle" fill="currentColor">B</text>  
<circle cx="331" cy="55" r="5" fill="`#2563eb`" /><text x="325" y="43" text-anchor="middle" fill="currentColor">C</text>  
<circle cx="363" cy="55" r="5" fill="`#16a34a`" /><text x="368" y="43" text-anchor="middle" fill="currentColor">A</text>  
<circle cx="574" cy="55" r="5" fill="`#d97706`" /><text x="574" y="43" text-anchor="middle" fill="currentColor">D</text>  
<text x="10" y="92" fill="currentColor" font-weight="bold">2. Host records moved 40 s earlier</text>  
<line x1="90" y1="127" x2="600" y2="127" stroke="currentColor" />  
<circle cx="122" cy="127" r="5" fill="`#16a34a`" /><text x="122" y="115" text-anchor="middle" fill="currentColor">A</text>  
<circle cx="252" cy="127" r="5" fill="`#9333ea`" /><text x="252" y="115" text-anchor="middle" fill="currentColor">B</text>  
<circle cx="332" cy="127" r="5" fill="`#2563eb`" /><text x="338" y="115" text-anchor="middle" fill="currentColor">C, D (zoom below)</text>  
<text x="90" y="148" text-anchor="middle" fill="currentColor">02:11:25</text>  
<text x="600" y="148" text-anchor="middle" fill="currentColor">02:12:50</text>  
<text x="10" y="178" fill="currentColor" font-weight="bold">3. Zoom on the windows of C and D</text>  
<rect x="240" y="188" width="40" height="78" fill="currentColor" opacity="0.15" />  
<rect x="240" y="198" width="40" height="14" fill="`#2563eb`" /><line x1="260" y1="194" x2="260" y2="216" stroke="currentColor" stroke-width="2" />  
<text x="228" y="210" text-anchor="end" fill="currentColor">C ±0.1 s</text>  
<rect x="240" y="236" width="200" height="14" fill="`#d97706`" /><line x1="340" y1="232" x2="340" y2="254" stroke="currentColor" stroke-width="2" />  
<text x="228" y="248" text-anchor="end" fill="currentColor">D ±0.5 s</text>  
<text x="300" y="210" fill="currentColor">shaded overlap: order unknown</text>  
<line x1="120" y1="276" x2="520" y2="276" stroke="currentColor" />  
<line x1="120" y1="271" x2="120" y2="281" stroke="currentColor" /><line x1="220" y1="271" x2="220" y2="281" stroke="currentColor" /><line x1="320" y1="271" x2="320" y2="281" stroke="currentColor" /><line x1="420" y1="271" x2="420" y2="281" stroke="currentColor" /><line x1="520" y1="271" x2="520" y2="281" stroke="currentColor" />  
<text x="120" y="298" text-anchor="middle" fill="currentColor">02:12:04.5</text>  
<text x="220" y="298" text-anchor="middle" fill="currentColor">05.0</text>  
<text x="320" y="298" text-anchor="middle" fill="currentColor">05.5</text>  
<text x="420" y="298" text-anchor="middle" fill="currentColor">06.0</text>  
<text x="520" y="298" text-anchor="middle" fill="currentColor">06.5</text>  
</svg>

**What you may write in your notes**

- **Supported:** "`curl`, aimed at the role credential address, started before the `ListBuckets` call completed."
- **Not supported:** "The upload started before the cron file was created." Write "order unknown" instead.
- **Not shown by order alone:** that A *caused* B. The order leaves room for "read here, used outside", but further evidence has to connect them.

### Faded Example

A database host, `db-02`, has three records:

```text
H  type=SYSCALL msg=audit(1797568208.250:5120): syscall=59 comm="pg_dump" exe="/usr/bin/pg_dump"
G  {"ts":"2026-12-18T12:30:19.900+08:00","src":"10.20.6.9","dst":"198.51.100.23","bytes_out":912004113}
K  {"eventTime":"2026-12-18T04:30:11Z","eventName":"CreateAccessKey","sourceIPAddress":"203.0.113.50"}
```

Clock reading for `db-02`: $r_1$ = `05:00:00.0`, host replies `04:59:48.4`, $r_2$ = `05:00:00.8`. Cloud and gateway values are unchanged.

> [!question] Fill the gaps
>
> 
>
```python
CLOCKS["host"] = {"offset": ____, "error": ____, "one_clock": True}   # gap 1

stamp = line.split(______)[1].split(______)[0]                        # gap 2: line is record H

return to_utc(event["time"]) ___ timedelta(seconds=clock["offset"])   # gap 3: which operator?

margin = ______________________________________                       # gap 4: different clocks
```
>
> Gap 5: give the verdicts for K and G, K and H, and G and H.

> [!check]- Answer & Why
>
> 1. `-12.0` and `0.4`. The midpoint is 05:00:00.4, and 04:59:48.4 minus that is −12.0 s. The sign is negative because the clock is **slow**.
> 2. `"audit("` then `":"`. This keeps `1797568208.250` and drops the serial number.
> 3. `-`, the same as before. Subtracting −12 adds 12 seconds. Do not switch the operator for a slow clock, because the sign is already in the offset.
> 4. `CLOCKS[a["source"]]["error"] + CLOCKS[b["source"]]["error"]`. In the worst case the two errors point in opposite directions, so they add.
> 5. Corrected times are K 04:30:11, G 04:30:19.900 and H 04:30:20.250.
>    - **K before G:** 8.9 s exceeds 1.1 s.
>    - **K before H:** 9.25 s exceeds 1.4 s.
>    - **G and H unknown:** 0.35 s does not exceed 0.5 s.
>
> Without correction, the order looks like H, K, G: "dump, then new key, then upload". In fact the key was created before either of the other two.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| No zone in the text, such as `Dec 18 10:12:03` | UTC conversion would be a guess (here the year is missing too) | Get the zone and year from the source's settings or the collection notes, and record the assumption |
| A kernel sensor (eBPF) logs nanoseconds since boot | It is a duration, not a date | Add it to the boot time from the same host, then correct for that host's offset |
| Clock changed during the incident (time sync jump, reboot, or an attacker with root) | One offset no longer fits all records, and the same-clock shortcut fails | Look for time-setting calls (`settimeofday`, `clock_settime`, `adjtimex`) and use separate offsets before and after |
| Offset measured days later | The clock may have drifted; a rate error of 50 parts per million is about 4 s per day | Widen the error |
| Long requests or connections | Sources stamp different moments (start or finish) | Say "started" or "completed" exactly, and allow for duration |
| Records sorted by arrival time | Delivery delay looks like event order | Compare event times only |
| A new source with an unmeasured clock | It adds rows but no reliable order | Measure or bound its clock before using it to order anything |

**Order can come from something other than clocks.** A temporary key cannot be used before the call that issued it. A child process cannot start before its parent creates it. If records are linked in such a way, you know the order even when windows overlap. If your corrected times *contradict* that link, check your offsets.

**"Unknown" does not chain.** X may overlap Y, and Y may overlap Z, while X is clearly before Z. A sorted list therefore shows more certainty than you have. Report verdicts pair by pair.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Host `web-12` measures **3 s fast, ±0.2 s**. Its clock reported its boot time as `2026-12-18T04:00:00Z`, and it was not changed afterwards.
>
> 
>
```text
E1  kernel sensor  {"ktime_ns":7509000000000,"pid":5120,"exe":"/dev/shm/.s/sync"}
E2  DNS resolver   2026-12-18 14:05:07 query: q7xk2m9d4p.t.example.org TXT
E3  cloud API      {"eventTime":"2026-12-18T06:05:12Z","eventName":"CreateUser"}
```
>
> The resolver writes local time, 8 hours ahead of UTC, in whole seconds (error ±1 s, offset 0).
>
> 1. Without copying from above, write one function that converts E1's time and one that converts E2's.
> 2. Give a verdict for all three pairs.
> 3. Write one sentence you could report about E1 and E2.

> [!check]- Answer & Why
>
> 
>
```python
from datetime import datetime, timezone, timedelta

BOOT = datetime(2026, 12, 18, 4, 0, 0, tzinfo=timezone.utc)   # as the host clock saw it

def from_ktime(ktime_ns):
    return BOOT + timedelta(seconds=ktime_ns / 1_000_000_000)  # nanoseconds to seconds

def from_local(text, hours_ahead):
    zone = timezone(timedelta(hours=hours_ahead))              # zone comes from settings
    moment = datetime.strptime(text, "%Y-%m-%d %H:%M:%S")      # no zone yet
    return moment.replace(tzinfo=zone).astimezone(timezone.utc)
```
>
> `replace` *labels* the reading with its zone without moving the clock hands. `astimezone` then *converts* it to UTC.
>
| Event | Converted | Corrected window |
| --- | --- | --- |
| E1 | 06:05:09.000 | 06:05:06.000 ± 0.2 s |
| E2 | 06:05:07 | 06:05:07 ± 1 s |
| E3 | 06:05:12 | 06:05:12 ± 1 s |
>
> - **E1 and E2: unknown.** The gap is 1.0 s and the margin is 1.2 s.
> - **E1 before E3:** 6 s exceeds 1.2 s.
> - **E2 before E3:** 5 s exceeds 2.0 s.
>
> A fair sentence: "The `sync` process activity and the DNS query fall close together, but the clocks cannot show which came first." Without correction you would have claimed the query came 2 s before the process.

> [!question] Transfer: a live detection rule  
> A streaming rule should alert when a role credential is used from outside **within 60 s after** a process on the instance requests it. It tests `0 ≤ cloud time − host time ≤ 60` on converted but uncorrected times.
>
> 1. Does it catch the `build-07` incident?
> 2. The rule cannot measure each host, but fleet monitoring keeps every host within ±45 s. Cloud error is ±1 s. What range should the rule accept, and what does that cost?

> [!check]- Answer & Why  
> **1. No.** The uncorrected gap is 02:11:52 − 02:12:10.412 = −18.4 s. A real attack is silently missed.
>
> **2. Accept −46 s to +106 s.** The observed gap equals the true gap, plus the cloud error, minus the host offset. So the lower limit is 0 − 1 − 45 = −46, and the upper limit is 60 + 1 + 45 = 106.
>
> **Cost:** the wider window also matches more unrelated pairs, which can add false positives and lower precision. A match with a gap near zero or below proves no order by itself, so the alert should say so.
>
> **Better fix:** keep host clocks synchronized and monitored, which lets you narrow the range. The rule must also hold host events long enough for delayed cloud records to arrive.

### Retention Anchors

**Decision triggers**

- Two sources side by side: normalize, correct, then compare.
- About to write "then" or "after": check the gap against the margin.
- Collecting from a live host: record its clock against a reference.

**Invariants**

- `offset = clock reading − true time`, and `true time ≈ reading − offset`.
- Different clocks: order only if `gap > error A + error B`.
- Same unchanged clock: the offset cancels.

**Error traps**

- "The earlier timestamp happened first." It is only the smaller number until you know both clocks.
- "It is all in UTC, so it is comparable." UTC is a way of writing time, not proof of an accurate clock.
- Filling in a missing time zone by guessing.
- Printing more decimal places and treating them as more accuracy.
