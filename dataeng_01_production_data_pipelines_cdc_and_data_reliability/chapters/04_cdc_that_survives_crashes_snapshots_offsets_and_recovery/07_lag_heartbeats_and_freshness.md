## Lag, Heartbeats and Freshness

### Advance Organizer

**Where this sits.** You can now snapshot a source database, stream its changes, and recover from a crash without losing data. All of that protects a pipeline that restarts. It says nothing about whether the pipeline is moving **right now**.

**Two refreshers:**

- **Recovery watermarks:** acknowledge a source position only when every change up to that position is durably stored downstream.
- **Two clocks:** *event time* is when something happened, and *processing time* is when your pipeline handled it.

**The incident.** A shop's orders flow from its database, through change data capture (CDC) and a log, into a sales database that feeds a dashboard. At 01:59 the consumer makes a network call that never returns. Nothing crashes and no exception is raised. At 09:00 a manager orders new stock using a dashboard that stopped changing seven hours earlier.

This unit gives you three tools: **end-to-end lag**, the **heartbeat event** and the **freshness objective**.

> [!question] Entry Prediction  
> At 02:30 the newest order in the sink is from 01:59. The logs show no errors and the consumer process is running. Is the pipeline healthy, broken, or impossible to judge? Name the one extra thing you would want to know.

> [!check]- Answer & Why  
> **Impossible to judge.** Either no customer ordered after 01:59, or customers did order and the changes are stuck. Both produce the same sink, the same silent log and the same running process.
>
> You need a change that you **know** happened at the source after 01:59. If it reached the sink, the path works. If it didn't, something is wrong.

### Concrete-to-Abstract Model

#### Follow one order

| Step | What happens to order 5001 | Clock reading |
| --- | --- | --- |
| 1 | Source transaction commits | 10:00:00 |
| 2 | CDC reader receives the change | 10:00:01 |
| 3 | Change is appended to the log | 10:00:02 |
| 4 | Consumer commits it to the sink, so users can see it | 10:00:07 |

**End-to-end lag** is the time from the change happening at the source to it becoming visible in the sink:

$$
L = t_{\text{applied}} - t_{\text{source}}
$$

Here $L = 7$ seconds. "End-to-end" matters because each stage can look fast while the total is slow.

For $t_{\text{source}}$, use the commit timestamp carried in the log's transaction metadata. Avoid an `updated_at` column, because the application or database may assign it well before the commit.

The two readings usually come from two different computers. If their clocks disagree (**clock skew**), your lag is wrong by that amount. Keep both machines time-synchronised, and treat a negative lag as evidence of skew.

#### Two different questions

| Question | Formula | When you can compute it |
| --- | --- | --- |
| How long did **this change** take? | $L = t_{\text{applied}} - t_{\text{source}}$ | Only after the change arrives |
| How old is the sink's knowledge **now**? | $S = \text{now} - \text{newest applied } t_{\text{source}}$ | At any moment |

The second number is called **staleness**. It is end-to-end lag as a waiting user experiences it. A stuck pipeline delivers nothing, so it produces no new values of $L$. But $S$ keeps growing, which is why you alert on $S$.

This unit assumes a log with **one partition** and a consumer that applies changes in order. Under that assumption, "newest applied source timestamp" means everything committed before it has been applied too.

#### Why staleness alone is not enough

Return to 02:30:

|  | World A: shop is quiet | World B: consumer is frozen |
| --- | --- | --- |
| Last order at source | 01:59 | 02:25 |
| Newest change in sink | 01:59 | 01:59 |
| Staleness | 31 min | 31 min |

The number is identical. To separate the two worlds, make sure the source is **never** quiet.

A **heartbeat event** is a tiny change that you write to the source on a fixed schedule, so that it travels the same path as real data.

```mermaid
flowchart LR
    A["App writes orders"] --> S["Source database<br/>commit sets source_ts"]
    H["Heartbeat job<br/>every H seconds"] --> S
    S --> W["Write-ahead log<br/>and replication slot"]
    W --> R["CDC reader"]
    R --> T["Topic<br/>one partition"]
    T --> C["Consumer"]
    C --> K["Sink: data and progress row<br/>in one transaction"]
    K --> M["Monitor<br/>now minus last_source_ts"]
    S -. "current beat number" .-> M
```

On the source:

```sql
CREATE TABLE heartbeat (
    id      int    PRIMARY KEY,
    beat_no bigint NOT NULL
);
INSERT INTO heartbeat (id, beat_no) VALUES (1, 0);

-- Add it to the captured table set
ALTER PUBLICATION cdc_pub ADD TABLE heartbeat;

-- A small script runs and commits this every 60 seconds
UPDATE heartbeat SET beat_no = beat_no + 1 WHERE id = 1;
```

The primary key provides the replica identity that captured updates need. A heartbeat can be delivered twice like any other event, so apply it with the same position guard.

The heartbeat **must start at the source**. An "I am alive" message printed by the consumer proves only that some part of that process can still print.

#### The invariant

Let $H$ be the heartbeat interval and $L$ the normal lag. Just before the next beat lands, the newest applied beat is $H + L$ old. So in a healthy pipeline:

$$
S \le H + L_{\text{normal}}
$$

With $H = 60$ and $L = 5$, staleness rises and falls but should stay at or below about 65 seconds, even when no customer orders anything.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Staleness over time: healthy sawtooth compared with a frozen consumer (svg_diagram)">  
<title>Staleness over time (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<line x1="60" y1="240" x2="610" y2="240" stroke="`#333333`" stroke-width="1.5" />  
<line x1="60" y1="240" x2="60" y2="20" stroke="`#333333`" stroke-width="1.5" />  
<line x1="60" y1="82.5" x2="600" y2="82.5" stroke="`#b26a00`" stroke-width="1.5" stroke-dasharray="7 4" />  
<line x1="60" y1="183.1" x2="600" y2="183.1" stroke="`#777777`" stroke-width="1" stroke-dasharray="3 3" />  
<polyline points="67.5,235.6 157.5,183.1 157.5,235.6 247.5,183.1 247.5,235.6 337.5,183.1 337.5,235.6 427.5,183.1 427.5,235.6 517.5,183.1 517.5,235.6 600,187.5" fill="none" stroke="`#1565c0`" stroke-width="2.5" />  
<line x1="247.5" y1="235.6" x2="600" y2="30" stroke="`#c62828`" stroke-width="2.5" />  
<circle cx="510" cy="82.5" r="5" fill="`#c62828`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="70" y="76">alarm threshold: 180 s</text>  
<text x="70" y="177">healthy ceiling: 65 s</text>  
<text x="300" y="60" fill="`#c62828`">frozen consumer: keeps climbing</text>  
<text x="345" y="200" fill="`#1565c0`">healthy: sawtooth</text>  
<text x="518" y="98">alarm</text>  
<text x="52" y="244" text-anchor="end">0</text>  
<text x="52" y="187" text-anchor="end">65</text>  
<text x="52" y="87" text-anchor="end">180</text>  
<text x="52" y="34" text-anchor="end">240</text>  
<text x="60" y="258" text-anchor="middle">0</text>  
<text x="150" y="258" text-anchor="middle">60</text>  
<text x="240" y="258" text-anchor="middle">120</text>  
<text x="330" y="258" text-anchor="middle">180</text>  
<text x="420" y="258" text-anchor="middle">240</text>  
<text x="510" y="258" text-anchor="middle">300</text>  
<text x="600" y="258" text-anchor="middle">360</text>  
<text x="330" y="282" text-anchor="middle">clock time in seconds</text>  
<text x="18" y="130" text-anchor="middle" transform="rotate(-90 18 130)">staleness in seconds</text>  
</g>  
</svg>

*The consumer freezes just after the beat written at second 120. Its staleness then grows by one second every second.*

#### Heartbeats also help your replication slot

Suppose the captured tables are quiet but other tables in the same database are busy. A consumer that follows **persist, then acknowledge** receives no captured change, so it has nothing new to acknowledge. The slot's confirmed position stays put and the database retains more and more log. A captured heartbeat gives the reader something to persist and acknowledge, so the slot can advance.

#### The freshness objective

A **freshness objective** is a written, checkable promise about staleness. For example:

> For the sales dashboard, staleness is at most **180 seconds** in at least **99 of every 100** checks, taken once a minute, over the most recent 30 days.

It states **what** is measured, the **limit**, how **often**, how **reliably** and for **whom**. The limit comes from the consumer's decisions. A weekly stock review can tolerate hours, while a fraud model scoring live payments may tolerate only seconds.

The arithmetic: 30 days of one-minute checks is $30 \times 1440 = 43{,}200$ checks. One percent is 432 checks, or about 7.2 hours of allowed breach.

This means one seven-hour outage could still meet the monthly objective. So you also need an **alert** that tells a person as soon as staleness crosses the limit. The objective judges a period, and the alert catches the incident in progress.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build and read the monitor

**Step 1: Record progress in the same transaction as the data.**

```sql
CREATE TABLE pipeline_progress (
    pipeline        text        PRIMARY KEY,
    last_source_ts  timestamptz NOT NULL,
    last_applied_at timestamptz NOT NULL
);
```

```python
def apply_transaction(conn, txn):
    try:
        cur = conn.cursor()
        for change in txn["changes"]:
            position_guarded_apply(cur, change)   # your earlier function
        cur.execute("""
            INSERT INTO pipeline_progress
                (pipeline, last_source_ts, last_applied_at)
            VALUES (%s, %s, now())
            ON CONFLICT (pipeline) DO UPDATE SET
                last_source_ts = GREATEST(
                    pipeline_progress.last_source_ts,
                    EXCLUDED.last_source_ts),
                last_applied_at = EXCLUDED.last_applied_at
        """, ("orders", txn["source_ts"]))
        conn.commit()
    except Exception:
        conn.rollback()
        raise
```

Why it is built this way:

- **One transaction:** progress can never claim data that was rolled back.
- **A separate progress row:** taking `MAX` over the orders table would go backwards if the newest row were deleted.
- **`GREATEST`:** replaying old changes after a crash cannot move progress backwards.

If you also record per-change lag, record it only the first time a change is applied. A replayed duplicate that the guard skips did not make users wait.

**Step 2: Diagnose with two readings.**

```python
def diagnose(now, current, earlier, threshold_s):
    # Each reading: {"beat_no": from source, "last_source_ts": from sink}
    # "earlier" was taken at least two heartbeat intervals ago
    staleness = (now - current["last_source_ts"]).total_seconds()
    if staleness <= threshold_s:
        return "healthy", staleness
    if current["beat_no"] == earlier["beat_no"]:
        return "source_or_heartbeat_fault", staleness
    if current["last_source_ts"] > earlier["last_source_ts"]:
        return "behind_but_moving", staleness
    return "stuck", staleness
```

The order of the tests matters. First ask whether there is a problem. Then ask whether the source is still producing beats. Only then judge whether the sink is moving.

If the monitor cannot read either database, or the progress row is missing, raise an alert. No measurement is not a good measurement.

**Step 3: Trace a failure.** $H = 60$ s, normal lag 5 s, threshold 180 s. The consumer freezes at 02:01:02, before applying the 02:01:00 beat.

| Check time | Source beat | Sink `last_source_ts` | Staleness | Result |
| --- | --- | --- | --- | --- |
| 02:00:30 | 120 | 02:00:00 | 30 s | healthy |
| 02:01:30 | 121 | 02:00:00 | 90 s | healthy by threshold |
| 02:02:30 | 122 | 02:00:00 | 150 s | healthy by threshold |
| 02:03:30 | 123 | 02:00:00 | 210 s | **stuck** |

At 02:03:30 the source beat has advanced since 02:01:30 (121 to 123), but the sink has not moved. Detection took 148 seconds. A lower threshold detects faster but leaves less room for harmless slowdowns.

#### Faded practice

> [!question] Complete the diagnosis  
> The threshold is 180 s.
>
| Check time | Source beat | Sink `last_source_ts` |
| --- | --- | --- |
| 14:08:00 | 610 | 13:50:00 |
| 14:10:00 | 612 | 13:56:00 |
>
> 1. What is the staleness at each check?
> 2. What does `diagnose` return at 14:10?
> 3. If the same rate continues, about how long until staleness is back to 180 s?

> [!check]- Answer & Why
>
> 1. At 14:08 it is 18 min (1080 s). At 14:10 it is 14 min (840 s).
> 2. `behind_but_moving`. Staleness exceeds the threshold, the source is beating, and the sink's timestamp advanced.
> 3. Staleness fell by 240 s during 120 s of real time, a net gain of 2 s per second. The remaining excess is $840 - 180 = 660$ s, so it takes about $660 / 2 = 330$ s, or 5.5 minutes.
>
> The response differs from a stuck pipeline. Here you check that the improvement continues and find out what caused the backlog. Restarting a consumer that is catching up may only delay it.

#### Misconception repair 1: "No errors and no new events means healthy"

**This is false.** A `try/except` block reacts only when an exception is raised. A call that waits forever raises nothing, so the error log stays empty. Silence fits both a quiet source and a frozen pipeline. Health needs **positive evidence**: a recent source-written heartbeat arriving at the sink.

A row-count comparison is no substitute. If the stuck changes are updates, such as orders moving from `pending` to `paid`, both sides have the same number of rows while the sink's statuses are wrong.

#### Misconception repair 2: "Backlog in messages is the same as staleness in time"

**Backlog** is how many messages are waiting: the newest log offset compared with the consumer's committed offset. It is a count. Staleness is a duration.

| Situation | Consumer backlog | Staleness |
| --- | --- | --- |
| Large burst, consumer handles 2,000 messages per second | 10,000 | About 5 s for the burst to clear |
| Consumer retrying one failing change for 40 minutes | 3 | About 40 min |
| CDC reader stopped, so nothing reaches the log | 0 | Grows without limit |

To estimate clearing time, you also need rates. With backlog $B$, processing rate $r$ and arrival rate $a$:

$$
t_{\text{clear}} \approx \frac{B}{r - a} \quad \text{when } r > a
$$

If $r \le a$, the backlog does not clear. Monitor backlog because it helps you locate trouble, but state your promise to consumers in **time**.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate suggests that the consumer should write its own heartbeat straight into the sink every 60 seconds, because it is less work. Which failures would this hide, and why?

> [!check]- Answer & Why  
> It skips the source, the replication slot, the CDC reader and the log. If the reader stops, the consumer's self-written beat keeps the sink looking fresh while real changes pile up at the source.
>
> It may even continue while the consumer's apply loop is frozen, if a separate part of the program writes it. A heartbeat proves only the stages it actually passes through.

> [!question] Apply it to a new system  
> A clinic's appointment database feeds a search index used by an AI assistant. Heartbeats run every 30 s, normal lag is 8 s, and the monitor runs every 15 s. Staff need to be alerted before data is more than 120 s old.
>
> Right now the source beat is advancing, consumer backlog is 0 and staleness is 10 minutes.
>
> 1. Choose an alert threshold and justify it.
> 2. Where could the fault be, and what would you inspect next?
> 3. What risk is building at the source?
> 4. Write a freshness objective.

> [!check]- Answer & Why
>
> 1. **About 90 s.** It must exceed the healthy ceiling of $30 + 8 = 38$ s. The monitor can take another 15 s to notice a breach, so 90 s means detection by about 105 s of staleness, inside the 120 s need.
> 2. A backlog of 0 says the consumer has committed everything in the log. Either new changes are not reaching the log (reader or append failure), or the consumer commits offsets **without** successfully applying changes. Inspect the source timestamp of the newest log message. If it is about 10 minutes old, look upstream. If it is recent, look at the consumer's apply and commit order.
> 3. If the reader has stopped acknowledging, the slot holds its position and the source retains a growing amount of log, which can eventually fill the disk. If the fault is only in the consumer and the reader still persists and acknowledges, the slot can advance. The danger is then that unapplied messages expire from the log.
> 4. One valid answer: "Search-index staleness is at most 120 s in at least 999 of every 1,000 checks, taken every 15 s, over the most recent 30 days." That permits 172 failed checks out of 172,800, about 43 minutes. Keep the immediate alert as well.

### Retention Anchors

**Core primitives**

- **End-to-end lag:** applied time minus source commit time, for one change.
- **Staleness:** now minus the newest applied source timestamp.
- **Heartbeat event:** a scheduled source write that travels the whole pipeline.
- **Freshness objective:** a staleness limit, check frequency, success fraction, period and consumer.

**Causal edges**

- Stuck pipeline → no arrivals → no new lag values, but staleness keeps rising.
- Source-written heartbeat → the source is never quiet → silence at the sink becomes evidence.
- Captured heartbeat → something to persist and acknowledge → the replication slot can advance.
- Progress committed with data → the monitor cannot report uncommitted work as done.

**Boundary conditions**

- A healthy staleness ceiling is about $H + L_{\text{normal}}$, so set the threshold above it.
- Clock skew distorts both lag and staleness.
- One heartbeat tests only its own path. With several partitions, each one needs to be checked.
- Fresh does not mean correct. Use reconciliation to check that the sink converges to the source.
- The monitor can fail too, so missing check results must raise an alert.

**Next:** an incident in which yesterday's sales are counted as today's.
