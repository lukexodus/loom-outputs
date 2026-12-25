## Windows Over an Endless Stream

### Advance Organizer

**Goal.** By the end, you can sort events into three kinds of time window by hand, code a sliding count, and predict when a fixed boundary will split a burst.

**What you already have.** A stream consumer reads events one at a time from its read offset and can't wait for the "file" to end. Times from different sources must be converted to one UTC clock, allowing for clock skew, before you compare them.

**When this applies.** Use it for any rule shaped like "N things by the same entity within some time". The sequence rules you built earlier (steps linked by entity and time) also depend on this choice.

**Assumption.** Events in this unit arrive in event-time order. The next unit removes that assumption. All records below are synthetic and trimmed.

**Start with raw records.** Here are three sources from one intrusion on host `web-01`.

```text
# Linux audit: two records, one event (serial 4411). 1797559195 = 01:59:55 UTC
type=SYSCALL msg=audit(1797559195.212:4411): syscall=59 success=yes ppid=2210 pid=2291 auid=4294967295 uid=33 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1797559195.212:4411): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/app-role"

# Cloud API audit log: the instance role used from an off-instance address
{"eventTime":"2026-12-18T02:00:41Z","eventName":"ListUsers","errorCode":"AccessDenied","sourceIPAddress":"198.51.100.23","userIdentity":{"arn":"arn:aws:sts::111122223333:assumed-role/app-role/i-0abc123"}}

# Egress flow metadata (payload is encrypted)
{"ts":"2026-12-18T02:01:40Z","src":"10.0.1.15","dst":"203.0.113.50","dport":443,"bytes_up":48213,"bytes_down":912}
```

| Actor | Action | Target | Time (UTC) |
| --- | --- | --- | --- |
| web server user (uid 33) | ran `curl` | instance metadata service | 01:59:55 |
| role session `i-0abc123` | denied `ListUsers` | cloud account | 02:00:41 |
| host `10.0.1.15` | connected | `203.0.113.50:443` | 02:01:40 |

One denied call means little. Several in quick succession suggest an enumeration burst. A **window** is the rule that decides which events get counted together.

> [!question] Entry Prediction  
> One role session is denied at these seconds after 02:00:00: **41, 52, 57, 63, 68, 74**. That is six denials in 33 seconds.
>
> Your rule is "alert on 5 or more denials in 60 seconds", implemented by grouping on the clock minute. Does it alert?

> [!check]- Answer & Why  
> **No.** Minute 02:00 holds 41, 52, 57 (count 3). Minute 02:01 holds 63, 68, 74 (count 3). Neither reaches 5.
>
> The rule asked about "any 60 seconds", but the code asked about "each clock minute". The boundary at 02:01:00 cut the burst in half. Fixed time buckets do **not** catch every burst.

### Conceptual Why + Worked Example

#### The three window types

| Window | Which events are counted together | Parameters |
| --- | --- | --- |
| **Tumbling** | Fixed blocks laid end to end; each event is in exactly one | size $W$ |
| **Sliding** | The last $W$ seconds, measured back from each new event | size $W$ |
| **Session** | A run of activity that ends after a quiet gap | gap $G$ |

The conventions used here:

- **Tumbling:** $[start, start+W)$. The square bracket means the start is included; the round one means the end is not.
- **Sliding:** at an event at time $t$, count events $e$ with $t-W < e \le t$.
- **Session:** a gap **greater than** $G$ since the previous event starts a new session.

The same six events, plus two later ones at 200 and 215, look like this:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 280" width="100%" role="img" aria-label="Tumbling windows split a burst at 60 seconds; a sliding window and a session window keep it together" font-family="sans-serif" font-size="12">  
<title>Three window types over the same events (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="280" fill="`#ffffff`" />  
<g fill="`#222222`">  
<text x="6" y="44">events</text>  
<text x="6" y="91">tumbling 60 s</text>  
<text x="6" y="146">sliding 60 s</text>  
<text x="6" y="201">session G=30 s</text>  
<circle cx="212.5" cy="40" r="4" /><circle cx="240" cy="40" r="4" /><circle cx="252.5" cy="40" r="4" /><circle cx="267.5" cy="40" r="4" /><circle cx="280" cy="40" r="4" /><circle cx="295" cy="40" r="4" /><circle cx="610" cy="40" r="4" /><circle cx="647.5" cy="40" r="4" />  
<text x="205" y="28">41</text><text x="290" y="28">74</text><text x="600" y="28">200</text><text x="640" y="28">215</text>  
</g>  
<g fill="`#dbe9f6`" stroke="`#2471a3`">  
<rect x="110" y="73" width="150" height="28" /><rect x="260" y="73" width="150" height="28" /><rect x="410" y="73" width="150" height="28" /><rect x="560" y="73" width="150" height="28" />  
</g>  
<g fill="`#222222`" text-anchor="middle">  
<text x="185" y="91">count 3</text><text x="335" y="91">count 3</text><text x="485" y="91">count 0</text><text x="635" y="91">count 2</text>  
</g>  
<rect x="130" y="128" width="150" height="28" fill="`#d5f5e3`" stroke="`#1e8449`" />  
<text x="286" y="146" fill="`#222222`">window (8, 68] holds 5: alert</text>  
<g fill="`#fdebd0`" stroke="`#b9770e`">  
<rect x="212.5" y="183" width="82.5" height="28" /><rect x="610" y="183" width="37.5" height="28" />  
</g>  
<g stroke="`#b9770e`" stroke-dasharray="4 3">  
<line x1="295" y1="197" x2="370" y2="197" /><line x1="647.5" y1="197" x2="722.5" y2="197" />  
</g>  
<g fill="`#222222`" text-anchor="middle"><text x="254" y="201">6</text><text x="629" y="201">2</text></g>  
<line x1="260" y1="18" x2="260" y2="240" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="265" y="15" fill="`#c0392b`">boundary 02:01:00</text>  
<line x1="110" y1="240" x2="725" y2="240" stroke="`#222222`" />  
<g fill="`#222222`" text-anchor="middle">  
<text x="110" y="256">0</text><text x="260" y="256">60</text><text x="410" y="256">120</text><text x="560" y="256">180</text><text x="710" y="256">240</text>  
<text x="410" y="273">seconds after 02:00:00 UTC (dashed tails = 30 s of quiet)</text>  
</g>  
</svg>

*Only the tumbling row is cut by the red boundary.*

#### Step 1: Filter, then group

Keep only `AccessDenied` records, and group them by the role session ARN (the full identifier of the session). **Why:** without a grouping key, unrelated principals' errors add up into one meaningless count.

#### Step 2: Assign by hand

| Event time | 41 | 52 | 57 | 63 | 68 | 74 | 200 | 215 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tumbling block | 0–60 | 0–60 | 0–60 | 60–120 | 60–120 | 60–120 | 180–240 | 180–240 |
| Sliding count at this event | 1 | 2 | 3 | 4 | **5** | 6 | 1 | 2 |
| Session ($G=30$) | A | A | A | A | A | A | B | B |

**Why the sliding count drops at 200:** every earlier event is 60 or more seconds old. **Why session B starts:** the gap $200-74=126$ exceeds 30.

#### Step 3: Code the sliding count

A `deque` is a list you can cheaply remove items from at the front. A `defaultdict` creates an empty entry the first time it sees a new key.

```python
import json, sys
from collections import defaultdict, deque
from datetime import datetime

W = 60          # window length in seconds
THRESHOLD = 5   # alert when this many events are inside the window

recent = defaultdict(deque)      # role session -> timestamps still inside its window

for line in sys.stdin:           # assumes lines are already in event-time order
    ev = json.loads(line)
    if ev.get("errorCode") != "AccessDenied":
        continue
    key = ev["userIdentity"]["arn"]
    t = datetime.fromisoformat(ev["eventTime"].replace("Z", "+00:00")).timestamp()

    q = recent[key]
    q.append(t)                  # 1. add the new event
    while t - q[0] >= W:         # 2. drop timestamps W or more seconds old
        q.popleft()

    if len(q) >= THRESHOLD:      # 3. judge what is left
        print(ev["eventTime"], key.split("/")[-1], len(q))
```

I ran this on the eight events above. It printed two lines:

```text
2026-12-18T02:01:08Z i-0abc123 5
2026-12-18T02:01:14Z i-0abc123 6
```

**Why this order:** appending first means the queue is never empty when `q[0]` is read. Removing only from the front works because events arrive in time order, so the oldest is always first.

#### Step 4: Predict the split

For a burst lasting $d$ seconds, with $d < W$, suppose the burst is equally likely to start anywhere relative to the boundaries. The chance that a tumbling boundary cuts it is $d/W$.

Here that is $33/60 = 55\%$.

A split is not always a miss. A miss needs **both** sides to hold 4 or fewer. For these six events, that means a 2+4, 3+3 or 4+2 split. Those boundary positions cover 16 of the 60 seconds, so the miss chance is $16/60 \approx 27\%$.

An attacker who knows your boundaries can time the burst, and then this is no longer a matter of chance.

#### Step 5: Read "sliding" carefully

Engines use the word differently:

- Apache Flink's "sliding" window takes a second setting, the slide, which controls how often a new window starts. [nightlies.apache.org](https://nightlies.apache.org/flink/flink-docs-release-1.5/dev/stream/operators/windows.html)
- Azure Stream Analytics calls that shape hopping. Its "sliding" window produces output only when an event enters or leaves. [learn.microsoft.com](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-window-functions)[learn.microsoft.com](https://learn.microsoft.com/en-us/training/modules/introduction-to-data-streaming/3b-understand-windows)

A hopping window starts every $S$ seconds (the hop). It is **guaranteed** to hold a whole burst in one window only if $d \le W-S$. With $W=60$ and $S=15$, bursts up to 45 s are safe. Tumbling is the case $S=W$, which guarantees nothing for any burst with a nonzero duration.

#### Step 6: Connect it to the rule file

```yaml
correlation:
  type: event_count
  rules: [cloud_access_denied]
  group-by: [userIdentity.arn]
  timespan: 60s
  condition:
    gte: 5
```

`timespan` gives a length, but the window shape depends on the backend (the tool that turns the rule into a running query):

- The Sigma specification says a backend should warn if it can only match within fixed time boundaries, since that can cause false negatives. [raw.githubusercontent.com](https://raw.githubusercontent.com/SigmaHQ/sigma-specification/main/specification/sigma-correlation-rules-specification.md)
- Security Onion runs this kind of count with four sets of overlapping windows, each offset by a quarter of the timespan. [docs.securityonion.net](https://docs.securityonion.net/en/3/dev/sigma/)
- An Athena backend example instead looks back a fixed range from the current event. [pypi](https://pypi.org/project/pysigma-backend-athena/)

[Inference] The same rule file could therefore alert on a burst in one system and miss it in another. Replay a boundary-straddling burst in your attack tests to find out.

### Faded Example

Linux audit records show a web server process starting discovery commands (`id`, `whoami`, `uname`, `ss`, `cat /etc/passwd`). Their `auid` is unset because a service started them, so group by **host plus parent's stable key** (PID plus start time).

Events occur at these seconds after 02:05:00: **22, 26, 29, 33, 37**. The rule is 4 or more `execve` events within 30 s.

> [!question] Fill the four blanks
>
> 1. Tumbling 30 s: counts in $[0,30)$ and $[30,60)$ are `____` and `____`. Alert? `____`
> 2. Complete the code:
>
> 
>
```python
q = recent[(host, parent_key)]
q.append(t)
while ______________:
    q.popleft()
if ______________:
    alert()
```
>
> 3. The first sliding alert is at second `____`.
> 4. With session $G=10$, there are `____` session(s), with count(s) `____`.

> [!check]- Answer & Why
>
> 1. **3 and 2; no alert.** The boundary at 30 splits five commands so that neither block reaches 4.
> 2. `t - q[0] >= 30` and `len(q) >= 4`. The first line removes events that are too old; the second judges only what remains.
> 3. **33.** The queue holds 22, 26, 29, 33, and the oldest is only 11 s old.
> 4. **One session, count 5.** The gaps are 4, 3, 4, 4, none above 10.
>
> Extra check: a hop of 15 guarantees bursts up to $30-15=15$ s. This one lasts exactly 15 s, and the window $[15,45)$ holds all five.

### Boundary Conditions & Failure Modes

**Slow pacing beats a sliding count.** With 5 events in 60 s, one denial every 15 s never puts more than 4 in the window. In general, spacing of at least $W/(N-1)$ evades, where $N$ is the threshold. Write this into your residual evasion statement.

**Sessions can chain indefinitely.** Events arriving just inside the gap keep one session open, so a harmless retry loop can grow huge. Azure's session window has a maximum duration as well as a timeout. [learn.microsoft.com](https://learn.microsoft.com/azure/stream-analytics/stream-analytics-window-functions)

**Edges differ between engines.** Azure documents windows that include the end time and not the start. Flink 1.5's documentation shows hourly windows aligned to the epoch, running from 1:00:00.000 to 1:59:59.999. Check the version you run. [learn.microsoft.com](https://learn.microsoft.com/stream-analytics-query/windowing-azure-stream-analytics)[ci.apache.org](https://ci.apache.org/projects/flink/flink-docs-release-1.5/dev/stream/operators/windows.html)

| Problem | What goes wrong | Response |
| --- | --- | --- |
| One alert per extra event | The code fired at both 68 and 74 | Group alerts per entity |
| Grouping key too narrow | An attacker spreads calls across sessions | Also test a wider entity, such as the role |
| Grouping key too wide | Normal errors from many workloads add up | Replay benign data and measure precision |
| Out-of-order input | Front-of-queue removal is no longer correct | Next unit |
| Unaligned clocks | Events land in the wrong window | Normalize to UTC first |

**Threshold and window are now two settings.** Sweep them together, as you did for thresholds alone. A longer window or lower count catches slower activity but usually raises alert volume, which matters when real attacks are rare and triage capacity is fixed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Flow records show TLS connections from `10.0.1.15` to `203.0.113.50` at these seconds after 02:00:00:
>
> **100, 110, 115, 125, 131, 300, 420, 540, 660**
>
> The rule is 4 or more connections within 120 s.
>
> 1. What does a tumbling window (starting at 0) report?
> 2. At which event does a sliding window first alert?
> 3. What sessions form with $G=45$?
> 4. For the first five events, what fraction of boundary positions split the burst, and what fraction cause a miss?
> 5. What is the largest hop that guarantees this burst stays whole?
> 6. What do the last events show that none of these counts report?

> [!check]- Answer & Why
>
> 1. **No alert.** The counts for consecutive blocks are 3, 2, 1, 1, 1, 1. The boundary at 120 splits the opening burst.
> 2. **At 125**, with 100, 110, 115, 125 in the window.
> 3. **One session of 5** (100 to 131), then **four sessions of 1**. Every later gap exceeds 45.
> 4. The burst lasts 31 s, so it is split in $31/120 \approx 26\%$. It is missed only for 2+3 or 3+2 splits, which cover $5+10=15$ positions: $15/120 = 12.5\%$.
> 5. $S \le 120-31 = 89$ s.
> 6. Connections at 300, 420, 540, 660 are exactly 120 s apart. That regular, beacon-like timing needs inter-arrival gaps and jitter (median gap 120 s, jitter 0 across the gaps from 131 onward). Regularity alone does not prove malice, since scheduled jobs do this too.

> [!question] Transfer: novel case  
> Over four minutes, two role sessions are each denied 12 times, once every 20 s. One is an attacker calling **a different API each time**. The other is a broken deploy script retrying **`ListSecrets`**.
>
> Your rule is sliding, 60 s, 5 or more. What happens? Would a session window with $G=30$ help, and how would you tell the two apart?

> [!check]- Answer & Why  
> **The sliding rule misses both.** Each window $(t-60, t]$ holds at most 3 events.
>
> **A session window with $G=30$ keeps each run together**, because every gap is 20 s. A running count reaches 5 at the fifth event, 80 s after the first. But it flags both sessions.
>
> **Count distinct API names within the session.** The attacker has many; the retry loop has one. Trying many different actions is closer to the required behavior of enumeration than sheer volume is.
>
> **What still evades:** pauses longer than 30 s break the session apart, and an attacker who probes only one API won't score on distinct names. Add a maximum session duration, then test precision on benign replay.

### Retention Anchors

**Decision triggers**

| If the question is... | Reach for... |
| --- | --- |
| "How many per reporting period?" | Tumbling |
| "Were there ever N within W?" | Sliding |
| "What happened during this run of activity?" | Session |
| "The engine only offers fixed steps" | Hopping, with $W-S$ at least the burst duration you must keep whole |

**Invariants**

- A tumbling boundary cuts a burst with probability $d/W$, given random alignment and $d<W$.
- A hopping window guarantees a whole burst only when $d \le W-S$.
- A sliding count is: add, drop the old, judge.

**Error traps**

- Reading "within 60 seconds" as "within the same clock minute".
- Assuming "sliding" means the same thing in every engine.
- Treating a session as having a fixed length.
- Believing a sliding window is evasion-proof. It removes the boundary weakness, not the slow-pacing one.
