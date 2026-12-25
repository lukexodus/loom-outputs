## Beaconing: Finding Rhythm in Time Gaps

### Advance Organizer

**Goal.** Take connection timestamps, work out by hand how regular they are, run the same method in code, and predict what happens when an attacker adds randomness.

**Terms for this unit**

- **Command-and-control (C2) server:** a machine the attacker runs to give instructions to a program planted on your host.
- **Beacon:** that planted program's repeated "any orders for me?" connection to the C2 server.

**Prerequisite refreshers**

- **Flow records (ch03.it02):** one summary line per connection (who, to whom, which port, how many bytes, when), with no content.
- **Group, count, rank (ch00.it06):** bucket records by a grouping key, compute a number per bucket, then sort. Here the number is a regularity score instead of a count.

**When this applies.** You have many separate connections from a source to a destination, their contents are encrypted, and you want to know whether something like a timer is opening them.

> [!question] Entry Prediction  
> Two sources each made six connections. These are the waiting times in seconds between them.
>
> - **A:** 60, 60, 300, 60, 60
> - **B:** 20, 170, 45, 200, 105
>
> Compute the average of each. Which looks timer-driven, and does the average show it?

> [!check]- Answer & Why  
> Both average $540 / 5 = 108$ seconds. A is plainly timer-like: four of its five waits are identical. The average hides this because the single value of 300 drags it upward, and it says nothing about how tightly the values cluster. You need one number for the *typical wait* and another for the *typical miss* from it, and neither should be swayed much by one odd value.

### Conceptual Why + Worked Example

#### Start with the raw records

An intrusion dump from host `10.20.4.17` contains these kernel-sensor (eBPF) records:

```json
{"ts":"2026-12-24T08:59:51Z","host_ip":"10.20.4.17","event":"execve","pid":4398,"ppid":911,"uid":33,"exe":"/usr/bin/dash"}
{"ts":"2026-12-24T08:59:58Z","host_ip":"10.20.4.17","event":"execve","pid":4412,"ppid":4398,"uid":33,"exe":"/var/tmp/.u/agent"}
```

Process 911 is the web server. It started a shell, and the shell started a program from a temporary directory. That is anomalous lineage.

The flow log for the same host contains these records, shown **in the order they arrived**:

```json
{"start":"2026-12-24T09:00:05Z","src_ip":"10.20.4.17","src_port":50112,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:01:07Z","src_ip":"10.20.4.17","src_port":50118,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:03:04Z","src_ip":"10.20.4.17","src_port":50131,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:02:04Z","src_ip":"10.20.4.17","src_port":50125,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:04:08Z","src_ip":"10.20.4.17","src_port":50140,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:09:08Z","src_ip":"10.20.4.17","src_port":50177,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:10:07Z","src_ip":"10.20.4.17","src_port":50183,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
{"start":"2026-12-24T09:11:05Z","src_ip":"10.20.4.17","src_port":50190,"dst_ip":"203.0.113.45","dst_port":443,"sni":"cdn-sync.example.net"}
```

The first connection begins 7 seconds after the odd program started, on the same host. That time-bounded match is a **lead, not proof**: nothing here says which process opened the connection.

#### Step 1: Group, then sort by event time

Group by (source IP, destination IP, destination port). Without grouping, unrelated browsing would chop the rhythm into meaningless pieces.

Then sort each group by `start`. Flow records are often written when a connection *ends*, so arrival order can differ from start order. Subtracting in arrival order here would give a wait of $-60$ seconds.

#### Step 2: Take inter-arrival gaps

An **inter-arrival gap** is the time from one event to the next in a sorted group. Eight timestamps give seven gaps.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 110" role="img" aria-label="Timeline of eight connections and seven gaps (svg_diagram)" width="100%">  
<title>Eight connection start times and the gaps between them (svg_diagram)</title>  
<line x1="30" y1="55" x2="690" y2="55" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="3">  
<line x1="30" y1="40" x2="30" y2="70" /><line x1="92" y1="40" x2="92" y2="70" /><line x1="149" y1="40" x2="149" y2="70" /><line x1="209" y1="40" x2="209" y2="70" /><line x1="273" y1="40" x2="273" y2="70" /><line x1="573" y1="40" x2="573" y2="70" /><line x1="632" y1="40" x2="632" y2="70" /><line x1="690" y1="40" x2="690" y2="70" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="61" y="32">62 s</text><text x="120" y="32">57 s</text><text x="179" y="32">60 s</text><text x="241" y="32">64 s</text><text x="423" y="32">300 s (long pause)</text><text x="602" y="32">59 s</text><text x="661" y="32">58 s</text>  
<text x="40" y="92">09:00:05</text><text x="680" y="92">09:11:05</text>  
</g>  
</svg>

#### Step 3: Find the median gap

The **median** is the middle value of a sorted list. With an even number of values, take the average of the two middle ones. The **median gap** is the median of the inter-arrival gaps.

Sorted gaps: 57, 58, 59, **60**, 62, 64, 300. The median gap is **60 s**.

*Why the median:* the 300 could be 3,000 and the answer would still be 60.

#### Step 4: Measure jitter as median absolute deviation

**Jitter** means variation in timing. We measure it as the **median absolute deviation (MAD)**:

1. Find how far each gap is from the median gap, ignoring the sign.
2. Take the median of those distances.

| Gap | 62 | 57 | 60 | 64 | 300 | 59 | 58 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Distance from 60 | 2 | 3 | 0 | 4 | 240 | 1 | 2 |

Sorted distances: 0, 1, 2, **2**, 3, 4, 240. So MAD = **2 s**.

#### Step 5: Scale it into a regularity score

A 2-second miss is tiny on a 60-second timer but large on a 3-second one, so divide:

$$
\text{jitter ratio} = \frac{\text{MAD}}{\text{median gap}} = \frac{2}{60} \approx 3.3\%
$$

**Lower means more regular.** For comparison, using averages throughout (average gap about 94 s, average distance from it about 59 s) gives about 62%. One pause would have hidden the beacon.

#### The same procedure as code

```python
import json
from datetime import datetime
from statistics import median

# 1. Group: collect start times per (source, destination, port)
times = {}
with open("flows.jsonl") as f:
    for line in f:
        r = json.loads(line)
        key = (r["src_ip"], r["dst_ip"], r["dst_port"])
        t = datetime.fromisoformat(r["start"].replace("Z", "+00:00")).timestamp()
        times.setdefault(key, []).append(t)

results = []
for key, ts in times.items():
    ts.sort()                                   # 2. event-time order
    gaps = [later - earlier for earlier, later in zip(ts, ts[1:])]  # 3. gaps
    if len(gaps) < 6:                           # too few to judge
        continue
    med = median(gaps)                          # 4. typical wait
    if med == 0:                                # mostly simultaneous bursts
        continue
    mad = median([abs(g - med) for g in gaps])  # 5. typical miss
    results.append((mad / med, med, mad, len(gaps), key))

for ratio, med, mad, n, key in sorted(results): # 6. rank: most regular first
    print(key, f"n={n} median={med:.0f}s mad={mad:.0f}s ratio={ratio:.1%}")
```

Suppose the file also holds this host's browsing connections to `198.51.100.7:443`, starting at 09:00:10, 09:00:13, 09:00:14, 09:02:34, 09:02:42, 09:11:02 and 09:11:04. The output is:

```plaintext
('10.20.4.17', '203.0.113.45', 443) n=7 median=60s mad=2s ratio=3.3%
('10.20.4.17', '198.51.100.7', 443) n=6 median=6s mad=4s ratio=72.7%
```

(The browsing median is 5.5 s, which the display rounds to 6.)

#### Beacons need not be perfectly periodic

An attacker can tell the program to randomise each wait. Let $T$ be the base wait and $j$ the **jitter setting**, the largest fraction by which a wait may change. The setting is the attacker's choice; MAD is what you measure.

Assume waits are spread evenly (every value in the range equally likely) between $T(1-j)$ and $T(1+j)$. The median is $T$. Distances from $T$ are spread evenly from 0 to $jT$, so their middle value is $jT/2$:

$$
\text{jitter ratio} \approx \frac{j}{2}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 130" role="img" aria-label="Spread of gaps for a 60 second timer with 50 percent jitter (svg_diagram)" width="100%">  
<title>T = 60 s and j = 50%: the median is 60 s and the MAD is 15 s (svg_diagram)</title>  
<rect x="60" y="45" width="600" height="30" fill="currentColor" opacity="0.15" />  
<rect x="210" y="45" width="300" height="30" fill="currentColor" opacity="0.3" />  
<line x1="360" y1="35" x2="360" y2="85" stroke="currentColor" stroke-width="3" />  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="360" y="25">median 60 s</text><text x="285" y="65">MAD 15 s</text><text x="435" y="65">MAD 15 s</text>  
<text x="60" y="100">30 s</text><text x="210" y="100">45 s</text><text x="510" y="100">75 s</text><text x="660" y="100">90 s</text>  
<text x="360" y="120">darker band holds the middle half of all gaps</text>  
</g>  
</svg>

Some tools only ever *shorten* the wait, choosing between $T(1-j)$ and $T$. Then the median is $T(1-j/2)$, the MAD is $jT/4$, and:

$$
\text{jitter ratio} \approx \frac{j}{4-2j}
$$

| Jitter setting $j$ | Varies both ways | Only shortens |
| --- | --- | --- |
| 0% | 0% | 0% |
| 20% | 10% | about 5.6% |
| 50% | 25% | about 16.7% |
| 100% | 50% | 50% |

These are large-sample expectations for evenly spread, independent waits. Short samples will scatter around them, and network delay adds a little.

#### Regular does not mean malicious

The same method applied to other logs will flag clock synchronisation (NTP), software update checks, monitoring agents, and scheduled jobs. A cloud audit log may show an automated build system calling `AssumeRole` every 900 seconds. The score answers "does this look scheduled?" It does not answer "who scheduled it, and should they have?"

```mermaid
flowchart TD
    A[Flow records] --> B[Group by source, destination, port]
    B --> C[Sort by start time and take gaps]
    C --> D{Enough gaps?}
    D -- No --> E[Not scored: this is not a clean result]
    D -- Yes --> F[Median gap, MAD, ratio]
    F --> G{Ratio at or below threshold?}
    G -- No --> H[No rhythm alert: other rules still apply]
    G -- Yes --> I{Documented schedule that fits this source?}
    I -- Yes --> J[Suppress, with owner and expiry]
    I -- No --> K[Investigate: lineage, credentials, persistence]
```

### Faded Example

Host `10.20.7.9` connected to `192.0.2.80:443` at these times, listed in arrival order:

`10:00:00, 10:10:05, 10:04:50, 10:15:05, 10:19:50, 10:35:10, 10:40:20`

> [!question] Fill the missing steps
>
> 1. Sorted times: 10:00:00, 10:04:50, 10:10:05, 10:15:05, 10:19:50, 10:35:10, 10:40:20
> 2. Gaps in seconds: 290, 315, 300, ____, ____, ____
> 3. Median gap: ____
> 4. Distances from the median: ____
> 5. MAD: ____ and jitter ratio: ____
> 6. Complete the code: `gaps = [______ for earlier, later in zip(ts, ts[1:])]` and `mad = median([______ for g in gaps])`
> 7. Can you now call this C2? Why or why not?

> [!check]- Answer & Why  
> 2. **285, 920, 310.** Each gap is a timestamp minus the one before it.  
> 3. Sorted gaps are 285, 290, 300, 310, 315, 920. There are six, so average the middle pair: $(300+310)/2 = 305$ s.  
> 4. In gap order: 15, 10, 5, 20, 615, 5.  
> 5. Sorted distances are 5, 5, 10, 15, 20, 615, so MAD $= (10+15)/2 = 12.5$ s. The ratio is $12.5/305 \approx 4.1\%$. The 920-second pause barely matters.  
> 6. `later - earlier` and `abs(g - med)`. Without `abs`, early and late misses would have opposite signs, and the result would no longer measure spread.  
> 7. **No.** You have shown a rhythm of about five minutes. An update checker would look the same. You still need to learn what runs on that host, what the destination is, and whether a known schedule explains it.

### Boundary Conditions & Failure Modes

#### When the score misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Very few gaps | A handful of values can look regular by chance | Require a minimum count; report "not scored" |
| Very long waits | A 6-hour beacon gives only about 4 connections a day | Run a second, longer window |
| Large jitter | The ratio climbs into the range of ordinary traffic | Use other evidence, such as process lineage |
| Several connections per check-in | Near-zero gaps swamp the median | Merge connections a few seconds apart |
| One long-lived connection | There are no new connections, so no gaps | This method cannot see it |
| Long connection split into several records | The flow exporter may cut it at fixed intervals, creating a false rhythm | Check whether the source port stays the same |
| Changing destination IPs | Each group becomes too small | Also group by server name (SNI), which the client chooses and can change |
| Lost records | Some gaps become double or longer | Tolerated while these are a minority; note the coverage gap |

**MAD only describes the middle half.** For gaps 60, 60, 60, 60, 5, 900, 2000, the MAD is 0 even though three of seven values are far off. Show the analyst the gap count and the number of outlying gaps beside the score.

#### From script to streaming rule

A **streaming** pipeline scores records as they arrive. For each group it keeps the start times inside a **sliding window** (for example, the last 24 hours), inserts late records in their correct time position, and recomputes. The rule can live in a reviewed text file. This is an illustrative format, not a particular product's:

```yaml
name: regular-outbound-checkin
window: 24h
group_by: [src_ip, dst_ip, dst_port]
merge_connections_within: 2s
min_gaps: 20
alert_when: mad / median <= 0.20
suppress: known_schedules.csv   # source, destination, period, owner, expiry
attach: [gap_count, median_gap, mad, outlier_count, first_seen, last_seen]
```

A threshold of 0.20 covers two-way jitter settings up to 40%, or shorten-only settings up to about 57%, on average. Samples near the limit can fall on either side. The script uses a minimum of 6 gaps so the small examples run; this rule asks for 20 to reduce chance matches.

#### False positive bounds

Use made-up daily figures: 20,000 scored groups, of which 4 are beacons. The rule catches 3 of the 4 (75% recall) and has a 1% false positive rate.

- False alerts: $19{,}996 \times 0.01 \approx 200$
- Precision: $3 / (3 + 200) \approx 1.5\%$

Now suppose a reviewed **allowlist** (a list of known schedules to suppress) removes 90% of false alerts and no true ones. Precision becomes $3/(3+20) \approx 13\%$. The improvement came from knowing what is normally scheduled. Collecting more logs would not by itself have supplied that knowledge. Every allowlist entry is also a blind spot, so keep it narrow and let it expire.

**Why not just block the IP?** Blocking `203.0.113.45` can stop today's traffic, but the attacker can move to a new address. The program's file hash can also change with a rebuild. The rhythm rule depends on neither value, although a new destination must build up enough gaps again.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Score and predict  
> One source and destination pair shows these start times in arrival order:
>
> `14:03:45, 14:00:00, 14:01:35, 14:06:55, 14:05:05, 14:16:00, 14:13:55, 14:17:30`
>
> 1. Compute the gaps, median gap, MAD and jitter ratio.
> 2. Would the YAML rule above alert?
> 3. Assuming evenly spread two-way jitter, estimate the setting. What ratio would you expect if the attacker raised it to 80%?

> [!check]- Answer & Why
>
> 1. Sorted times are 14:00:00, 14:01:35, 14:03:45, 14:05:05, 14:06:55, 14:13:55, 14:16:00, 14:17:30. Gaps are 95, 130, 80, 110, 420, 125, 90. The median is **110 s**. Sorted distances are 0, 15, 15, 20, 20, 30, 310, so MAD is **20 s** and the ratio is $20/110 \approx$ **18.2%**.
> 2. **No.** The ratio passes, but there are only 7 gaps and the rule needs 20. This means "not enough evidence", not "benign".
> 3. $j \approx 2 \times 18.2\% \approx$ **36%**, a rough figure from a small sample that depends on the assumed spread. At 80% the expected ratio is **40%**, so this rule would usually miss it.

> [!question] Problem 2: Transfer to cloud audit logs  
> A cloud trail shows two repeating series.
>
> - **X:** role session `nightly-sync` calls `AssumeRole` from the documented build server. Gaps: 900, 900, 900, 901, 899, 900.
> - **Y:** temporary credentials issued to a virtual machine's instance role call `GetCallerIdentity` from an internet address outside your cloud. Gaps: 540, 660, 600, 480, 720, 610.
>
> Score both. Which do you escalate? A colleague says, "Terminate the virtual machine now." What do you do?

> [!check]- Answer & Why  
> **X:** median 900, MAD 0, ratio **0%**. **Y:** median 605; sorted distances are 5, 5, 55, 65, 115, 125; MAD 60; ratio about **9.9%**.
>
> **Escalate Y, although X is more regular.** X fits a documented source and schedule. Y is an instance credential used off the instance, which is serious evidence of theft whatever its rhythm.
>
> **Do not terminate first.** Termination can destroy memory and disk evidence, and it does not cancel credentials already copied elsewhere. A defensible sequence is:
>
> 1. Preserve the audit and flow records, and capture the machine's memory and disk if this can be done quickly.
> 2. Restrict the machine's network access so the attacker cannot fetch fresh credentials through it. Keep only the access responders need.
> 3. Deny the role's sessions issued before now. This also interrupts the legitimate workload until it gets new credentials, so warn its owner.
> 4. Trace how the credentials were taken, check for persistence, fix the cause, and rebuild from a trusted image.
>
> If the credential is actively changing or taking data, do step 3 immediately rather than waiting for the captures.

### Retention Anchors

**Decision triggers**

- Repeated encrypted connections from a source to a destination: group, sort, take gaps, score.
- A low jitter ratio: ask who scheduled this and whether that is expected.
- Too few gaps: report "not scored".

**Invariants**

- $n$ timestamps give $n - 1$ gaps.
- Sort by event time before subtracting.
- Median gap is the typical wait; MAD is the typical miss; their ratio is the score.
- For evenly spread two-way jitter, ratio $\approx j/2$.

**Error traps**

- "Beacons are perfectly periodic." They can be randomised and can miss check-ins.
- "Regular means malicious." Much legitimate software runs on timers.
- "A high ratio means safe." Large jitter or a long-lived connection can evade this method.
- "A matching time proves which process connected." It gives you a lead to test.
