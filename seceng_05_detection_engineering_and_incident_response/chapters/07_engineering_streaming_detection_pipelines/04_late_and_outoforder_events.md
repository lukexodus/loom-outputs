## Late and Out-of-Order Events

### Advance Organizer

**Goal.** By the end you can simulate when a window closes, say what happens to a delayed cloud record, and choose a lateness allowance from measured delays.

**What you need from earlier:**

- **Windows Over an Endless Stream:** a window is a slice of time over which a rule is judged. This unit mostly uses *tumbling* windows (back to back, no overlap). `[10:00, 10:05)` includes 10:00:00 and excludes 10:05:00.
- **What the Trail Omits and Delays:** some records arrive long after their event, and some never arrive.

Each record carries two times:

- **Event time** is when the thing happened, according to the source.
- **Arrival time** (ingestion time) is when your collector, the service that receives the logs, got the record.

Their difference is the record's **delay**.

**When this procedure applies:** any streaming rule that combines records by event time, especially across sources that deliver at different speeds.

> [!question] Entry Prediction  
> A rule alerts when both of these fall in the same window `[10:00, 10:05)`:
>
> - **A:** a program under a web server reads the machine's cloud role credentials (event 10:01:00, arrives 10:01:02).
> - **B:** that role is used from an outside address (event 10:02:30, arrives 10:08:00).
>
> The pipeline judges the window when the collector's clock reads 10:05:00. Does it alert? What single change would you try first?

> [!check]- Answer & Why  
> **No alert.** At 10:05:00 the pipeline holds A only. B happened inside the window but is still three minutes from arriving.
>
> The natural first fix is "wait longer". That works, but every result then appears later, including the urgent ones. This unit gives you a way to answer early *and* still accept stragglers.

---

### Conceptual Why + Worked Example

#### The raw records

Start with three sources describing one intrusion. All values are invented for teaching.

**Host audit log (record A).** The number `1797242460` counts seconds since 1970 and converts to 2026-12-14 10:01:00 UTC. This host still accepts metadata requests without a session token.

```text
type=SYSCALL msg=audit(1797242460.000:4411): syscall=59 ppid=2210 pid=2231 uid=33 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1797242460.000:4411): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app"
```

Process 2210 is a child of the web server.

**Egress flow record.** Its content is encrypted, so you see only who talked to whom and how much.

```json
{"start":"2026-12-14T10:01:40Z","src":"10.0.4.17","dst":"203.0.113.50","dport":443,"bytes_up":2140}
```

**Cloud audit log (record B).** The instance's role is used from that outside address to assume a second role.

```json
{"eventTime":"2026-12-14T10:02:30Z","eventName":"AssumeRole",
 "sourceIPAddress":"203.0.113.50",
 "userIdentity":{"arn":"arn:aws:sts::111122223333:assumed-role/web-app/i-0abc123def"},
 "requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/deploy"}}
```

The rule joins A and B on the instance ID `i-0abc123def`, using a lookup index that maps host `10.0.4.17` to that instance. It tests a behavior (credentials read, then used elsewhere), so changing the attacker's IP address does not defeat it.

#### Arrival order is not event order

A common assumption is that records arrive in the order things happened. Here is what the collector actually sees.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 225" role="img" aria-label="Lines join each record's event time to its arrival time. The cloud record B crosses three other lines because it arrives much later.">  
<title>Event time versus arrival time (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="175" y="20" text-anchor="middle">window 10:00 to 10:05</text>  
<text x="500" y="20" text-anchor="middle">EVENT TIME (svg_diagram)</text>  
<rect x="60" y="52" width="290" height="16" fill="`#1c7ed6`" fill-opacity="0.25" />  
<line x1="60" y1="60" x2="640" y2="60" stroke="currentColor" />  
<line x1="60" y1="175" x2="640" y2="175" stroke="currentColor" />  
<text x="60" y="44" text-anchor="middle">10:00</text>  
<text x="350" y="44" text-anchor="middle">10:05</text>  
<text x="640" y="44" text-anchor="middle">10:10</text>  
<g stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5">  
<line x1="118" y1="60" x2="120" y2="175" />  
<line x1="234" y1="60" x2="235" y2="175" />  
<line x1="360" y1="60" x2="361" y2="175" />  
<line x1="505" y1="60" x2="506" y2="175" />  
</g>  
<line x1="205" y1="60" x2="524" y2="175" stroke="`#d9480f`" stroke-width="3" />  
<text x="104" y="90" text-anchor="middle">A</text>  
<text x="385" y="108" fill="`#d9480f`">B: 5.5 min delay</text>  
<line x1="390" y1="148" x2="390" y2="175" stroke="currentColor" stroke-dasharray="4 3" stroke-width="2" />  
<text x="352" y="160" text-anchor="end">first judged</text>  
<text x="60" y="193" text-anchor="middle">10:00</text>  
<text x="350" y="193" text-anchor="middle">10:05</text>  
<text x="640" y="193" text-anchor="middle">10:10</text>  
<text x="340" y="215" text-anchor="middle">ARRIVAL TIME</text>  
</g>  
</svg>

Crossing lines mean **out of order**: B happened before several records that arrived ahead of it.

Window membership is decided by **event time**. If you grouped by arrival time instead, A and B would land in different windows and the attack sequence would vanish.

#### Three new ideas

**1. Watermark.** The pipeline needs to decide when it has probably seen enough. It tracks $M$, the largest event time seen so far, and subtracts a chosen delay $D$:

$$
W = M - D
$$

$W$ is the **watermark**. It is the pipeline's working claim that records older than $W$ should mostly be in. It is an estimate, not a guarantee. It moves only forward. When $W$ reaches a window's end, the window gets its **first judgment**.

**2. Allowed lateness.** This is an extra period $L$, also measured on the watermark, during which a judged window still accepts records and is judged again.

**3. Late-event path.** A record that misses even that period goes to a separate, visible output instead of disappearing.

```mermaid
flowchart TD
    R["Record arrives"] --> F["Find its window using event time"]
    F --> Q1{"Has watermark reached window end?"}
    Q1 -- "No" --> ON["On time: add to window"]
    Q1 -- "Yes" --> Q2{"Has watermark reached end plus L?"}
    Q2 -- "No" --> LA["Late but allowed: add and judge again"]
    Q2 -- "Yes" --> LP["Too late: send to late-event path"]
```

#### Worked trace

Settings: $D = 30$ seconds, $L = 3$ minutes. So the window `[10:00, 10:05)` is first judged when $W \ge$ 10:05:00 and is final when $W \ge$ 10:08:00.

| Arrives | Event time | Record | $M$ | $W$ | What happens and why |
| --- | --- | --- | --- | --- | --- |
| 10:01:02 | 10:01:00 | **A** (host) | 10:01:00 | 10:00:30 | On time. |
| 10:01:41 | 10:01:40 | flow | 10:01:40 | 10:01:10 | On time. |
| 10:05:11 | 10:05:10 | host, routine | 10:05:10 | 10:04:40 | Belongs to the next window. Ours stays open because $W$ is still short of 10:05. |
| 10:05:41 | 10:05:40 | flow, routine | 10:05:40 | 10:05:10 | $W$ passed the end. **First judgment:** A without B, so no alert. |
| 10:07:41 | 10:07:40 | host, routine | 10:07:40 | 10:07:10 | Next window. |
| 10:08:00 | 10:02:30 | **B** (cloud) | 10:07:40 | 10:07:10 | Old record, so $M$ does not move. $W$ is short of 10:08: **accepted**. Judge again: A then B, **alert**. |
| 10:09:31 | 10:09:30 | host, routine | 10:09:30 | 10:09:00 | $W$ passed 10:08. Our window is now final. |

**Why each step matters:**

1. Assign the window from event time, so the true order of the attack survives.
2. Update $M$ with a maximum, so an old straggler cannot drag the watermark backward.
3. Compare $W$, not the collector's clock, with the window boundaries.
4. Treat the first judgment as **provisional**. "No alert" at 10:05:41 did not mean "no attack".

With $L = 0$, B would have gone to the late path and the alert would never have fired. Collecting cloud logs adds nothing to this rule if the pipeline discards them on arrival.

#### Choosing the allowance from observed delays

B made it with $L = 3$ minutes, but partly by luck: it happened early enough in its window. You want a setting that does not depend on where a record falls.

**The one-line guarantee:** if a record's delay is at most $D + L$, it will not be sent to the late path. This assumes no source clock runs ahead of the collector.

The reason: let $e$ be its event time and $\delta$ its delay, so it arrives at $e+\delta$. No event seen so far can be later than that, so $M \le e+\delta$. Therefore $W \le e + \delta - D \le e + L$, which is still before window end $+\,L$.

The guarantee runs one way. A record with a longer delay *may* still get in, as B did.

**Do not copy a vendor's average.** AWS says CloudTrail, its cloud audit log, typically delivers within about 5 minutes on average, with no guarantee. An average says little about the slowest records. One team measuring its own accounts found a shorter average, but rare records could take hours. Measure your own. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/tutorial-trail-logs.html)[tracebit](https://tracebit.com/blog/how-fast-is-cloudtrail-today-investigating-cloudtrail-delays-using-athena)

Suppose you measure 1,000 cloud records (invented figures):

| Delay at most | Records | Share |
| --- | --- | --- |
| 2 min | 400 | 40% |
| 5 min | 900 | 90% |
| 7 min | 990 | 99% |
| 15 min | 999 | 99.9% |

The delay that 99% of records are at or under is called the **99th percentile**, here 7 minutes.

1. **Set $D$ from the fast sources.** Host records here arrive within 10 seconds, so $D = 30$ s gives margin and an early first judgment.
2. **Pick a coverage target** for the slow source, say 99%.
3. **Solve for $L$:** $D + L = 420$ s, so $L = 390$ s.
4. **Price the remainder.** At 200,000 cloud records a day, 1% is up to 2,000 records on the late path. At 99.9% it is up to 200, but results become final about 15 minutes after the window ends instead of 7.

The first judgment still happens about 30 seconds after the window ends in both cases. That is why there are two settings: $D$ controls how soon you get an answer, and $D+L$ controls how long the answer can still improve.

#### Writing it into the rule

This is a readable sketch, not any product's syntax.

```yaml
rule: web_child_reads_role_creds_then_role_used_elsewhere
entity: instance_id
window: {type: tumbling, size: 5m, time_field: event_time}
sequence:
  - A: host execve, web-server descendant, argument has "security-credentials/"
  - B: cloud call by this instance's role from an address not its own
watermark_delay: 30s
allowed_lateness: 390s
late_path: {keep: [raw_pointer, event_time, arrival_time, missed_window]}
```

**Residual evasion:** a script that fetches credentials without putting the address on its command line escapes step A. An attacker who uses the credentials from the instance itself escapes step B. Good timing settings do not repair a weak selection.

---

### Faded Example

Window `[14:00, 14:10)`, $D = 1$ min, $L = 4$ min. Fill in the blanks.

| Arrives | Event time | Record | $M$ | $W$ | Outcome |
| --- | --- | --- | --- | --- | --- |
| 14:03:05 | 14:03:00 | web server starts a shell | 14:03:00 | 14:02:00 | On time |
| 14:09:10 | 14:09:05 | host, routine | 14:09:05 | 14:08:05 | On time |
| 14:11:30 | 14:11:20 | flow | 14:11:20 | ___ | ___ |
| 14:12:00 | 14:06:00 | AssumeRole #1 | ___ | ___ | ___ |
| 14:16:00 | 14:15:40 | host, routine | ___ | ___ | ___ |
| 14:17:00 | 14:08:00 | AssumeRole #2 | ___ | ___ | ___ |

> [!question] Faded Steps
>
> 1. Complete the table.
> 2. You measured 500 cloud delays: 450 are at most 4 min, 495 at most 8 min, all 500 at most 20 min. Choose $L$ for 99% coverage.

> [!check]- Answer & Why  
> **1.** The window end is 14:10:00 and end $+L$ is 14:14:00.
>
| Arrives | $M$ | $W$ | Outcome and why |
| --- | --- | --- | --- |
| 14:11:30 | 14:11:20 | 14:10:20 | $W$ passed the end, so **first judgment**. |
| 14:12:00 | 14:11:20 | 14:10:20 | Short of 14:14, so **accepted and judged again**. |
| 14:16:00 | 14:15:40 | 14:14:40 | $W$ passed 14:14, so the window is **final**. |
| 14:17:00 | 14:15:40 | 14:14:40 | **Late-event path**. |
>
> AssumeRole #1 was delayed 6 minutes, more than $D+L = 5$, yet got in. That is consistent with the one-way guarantee. AssumeRole #2 was delayed 9 minutes and missed.
>
> **2.** 495 of 500 is 99%, so the target delay is 8 minutes. $L = 8 - 1 =$ **7 minutes**. With that setting, AssumeRole #2 (9 minutes) is not guaranteed a place, but the end $+L$ becomes 14:17:00 and $W$ is only 14:14:40 when it arrives, so it would be accepted.

---

### Boundary Conditions & Failure Modes

**What to do with the late path.** Keep the record, both times, and the window it missed. Then search stored logs for that entity and window to see whether the rule would have matched. Count late records per source each day, because a rising count means your measured delays are out of date. This path differs from the dead-letter queue, which holds records that *fail validation*. Late records are valid. Some tools discard late records unless you explicitly route them elsewhere (Apache Flink does by default), so check yours.

**A clock that runs ahead.** One record stamped an hour in the future raises $M$, and $W$ jumps with it. Open windows close, and honest records start landing on the late path. An attacker who controls a host's clock could cause this. Check in validation that event time is not ahead of arrival time by more than your known clock skew, and set such records aside before they touch $M$.

**Skew is not delay.** As in *One Clock for Three Sources*, convert to UTC first. A source clock running 2 minutes slow makes its records look 2 minutes more delayed than they are.

**Separate watermarks per source.** Some pipelines keep one per source and use the smallest. This stops fast host logs from closing windows ahead of slow cloud logs. The cost is that the slowest source delays every first judgment, and a source that goes quiet can stall them all.

**A quiet stream.** In the simple design here, $W$ moves only when records arrive. With no newer records, a window can stay unjudged.

**Other window shapes.** In sliding windows, one record belongs to several windows, and each can be open, judged, or final. In session windows, a late record can fill the gap between two sessions that should have been one.

**Extra alerts.** A second judgment can repeat an alert already sent. Group by entity and window, and label the later one as a revision, or your daily alert volume grows with no new incidents.

**What no allowance can fix:** records that were lost under load, never enabled for collection, or never produced.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Window `[22:00, 22:05)`, $D = 20$ s. The rule needs A (credential read on the host) followed by B (outside use of the role).
>
> Cloud delays for 200 records: 150 at most 1 min, 180 at most 3 min, 198 at most 6 min, 200 at most 11 min.
>
| Arrives | Event time | Record |
| --- | --- | --- |
| 22:00:32 | 22:00:30 | A |
| 22:04:50 | 22:04:48 | host |
| 22:05:15 | 22:05:12 | host |
| 22:05:25 | 22:05:22 | host |
| 22:06:40 | 22:03:00 | B1 (cloud) |
| 22:09:05 | 22:09:02 | host |
| 22:09:40 | 22:04:00 | B2 (cloud) |
>
> (a) Choose $L$ for 99% coverage. (b) Using it, say when the window is first judged, what happens to B1 and B2, and what event time must be seen for the window to become final.

> [!check]- Answer & Why  
> **(a)** 198 of 200 is 99%, so the target delay is 6 min (360 s). $L = 360 - 20 =$ **340 s**, or 5 min 40 s. End $+L$ is 22:10:40.
>
> **(b)**
>
> - At 22:05:15, $W$ is 22:04:52. The window is **still open**, even though a record stamped after 22:05 has arrived.
> - At 22:05:25, $W$ is 22:05:02: **first judgment**. Only A is relevant, so no alert.
> - B1: $W$ is 22:05:02, short of 22:10:40. Accepted, and the rule **alerts**.
> - B2: $W$ is 22:08:42, still short. Accepted and added to the same grouped alert.
> - **Final** once $W \ge$ 22:10:40, which needs an event time of **22:11:00** or later.

> [!question] Transfer: A Rule About Something Missing  
> A rule alerts when a root command runs on a production host and **no** matching deployment-tool record exists in the same 10-minute window. The tool logs at the same moment as the command but exports in batches, with delays up to 15 minutes. $D = 30$ s. There are 40 legitimate deployments a day, and in 30 of them the tool's record has not arrived at first judgment.
>
> (a) What goes wrong? (b) Fix the timing. (c) An analyst sees a first judgment with no matching tool record and says, "Confirmed unauthorized." How do you respond?

> [!check]- Answer & Why  
> **(a)** Alerting at first judgment produces up to **30 false alerts a day**. For "something happened", late records can only add evidence. For "something is missing", a late record can **overturn** the alert.
>
> **(b)** Judge the absence only when the window is final. To cover 15-minute delays, $D + L \ge 15$ min, so $L \ge$ 14 min 30 s. The price is that results come about 15 minutes after the window ends. If some cases cannot wait, send a clearly labelled provisional notice and revise it.
>
> **(c)** Not confirmed yet. The record may still be on its way. Wait for the window to be final, check the late-event path, and query the deployment tool directly. Even then, a missing record supports the claim but does not prove it, because records can be lost.

---

### Retention Anchors

**Decision triggers**

- Rule combines sources with different speeds → measure each source's delay.
- "How soon do I get an answer?" → adjust $D$.
- "How late can the answer still change?" → adjust $D + L$.
- Rule depends on something being **absent** → judge only when final.

**Invariants**

- Window membership comes from event time.
- $W = M - D$, and it never moves backward.
- First judgment at $W \ge$ end. Final at $W \ge$ end $+ L$.
- Delay at most $D + L$ keeps a record off the late path, if no clock runs ahead.

**Error traps**

- Assuming arrival order is event order.
- Comparing the window end with the collector's clock or the newest event time instead of $W$.
- Reading a provisional "no match" as "nothing happened".
- Setting $L$ from an average delay or from one lucky incident.
- Letting late records vanish uncounted.

**Next:** every window held open for stragglers has to be remembered somewhere, and patient attackers spread their steps over long periods. That tension is the subject of *Bounded State and Slow Attackers*.
