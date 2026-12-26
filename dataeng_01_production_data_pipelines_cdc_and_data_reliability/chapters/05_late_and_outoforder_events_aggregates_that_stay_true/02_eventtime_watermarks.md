## Event-Time Watermarks

### Advance Organizer

A **tumbling window** is a fixed, non-overlapping slice of time, such as 10:00 up to but not including 10:10, written `[10:00, 10:10)`.

- **Previously (ch05.it01):** yesterday's sales were counted today because rows were grouped by *processing time* (when the pipeline handled them) instead of *event time* (when the sale happened).
- **The new incident:** the team now groups by event time, but publishes each window's total as soon as a sale from the next window appears. A till's slower sale arrives afterwards, and the published total is short.
- **The problem:** grouping by event time says *which window* a sale belongs to. It does not say *when to stop waiting* for that window's sales.
- **This unit:** a rule for deciding when a window is finished, and what that decision does and does not promise.

**Scope:** one incoming stream, sales that are only inserted (never updated or deleted), all times on one day in one time zone.

> [!question] Entry Prediction  
> Sales arrive at your pipeline in this order. Each carries its event time, `sold_at`.
>
| Arrival | `sold_at` | Amount |
| --- | --- | --- |
| #1 | 10:02 | 100 |
| #2 | 10:07 | 50 |
| #3 | 10:11 | 70 |
| #4 | 10:09 | 30 |
| #5 | 10:16 | 20 |
| #6 | 10:08 | 40 |
>
> After which arrival would you publish the `[10:00, 10:10)` total? What number appears, and can you be certain it is complete?

> [!check]- Answer & Why  
> No arrival makes you certain.
>
> - Publish after #3 and you show **150**, missing #4 and #6.
> - Publish after #5 and you show **180**, missing #6.
> - Publish after #6 and you show **220**, but nothing in #6 says it was the last one.
>
> The pipeline cannot see sales that have not arrived. Any publishing moment is therefore a **policy you choose**, not a fact you discover.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a rule a clerk could follow

A clerk sorts timestamped receipts into 10-minute trays. Receipts mostly arrive in time order, with some stragglers. The clerk adopts this rule:

> "I note the newest sale time I have seen. I assume anything more than 5 minutes older than that has already reached me. When a tray ends at or before that line, I total it and seal it."

The rule has three parts, and each has a name:

| Clerk's words | Term | Meaning |
| --- | --- | --- |
| "5 minutes" | **Delay bound** $D$ | How far behind the newest event time the pipeline keeps waiting |
| "that line" | **Event-time watermark** $W$ | Newest event time seen, minus $D$ |
| "total it and seal it" | **Window finalization** | Declaring a window's result final, so nothing more is added |

#### Representational: the line on a time axis

This is the state just after arrival #5. $M$ is the newest event time seen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 185" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Watermark sits one delay bound behind the newest event time (svg_diagram)</title>  
<rect x="60" y="80" width="260" height="35" fill="currentColor" fill-opacity="0.22" stroke="currentColor" />  
<rect x="320" y="80" width="260" height="35" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="125" x2="580" y2="125" stroke="currentColor" />  
<line x1="346" y1="45" x2="346" y2="125" stroke="currentColor" stroke-width="3" />  
<line x1="476" y1="45" x2="476" y2="125" stroke="currentColor" stroke-width="1.5" />  
<line x1="346" y1="60" x2="476" y2="60" stroke="currentColor" />  
<text x="346" y="35" text-anchor="middle">W = 10:11</text>  
<text x="476" y="35" text-anchor="middle">M = 10:16</text>  
<text x="411" y="55" text-anchor="middle">D = 5 min</text>  
<text x="60" y="142" text-anchor="middle">10:00</text>  
<text x="320" y="142" text-anchor="middle">10:10</text>  
<text x="580" y="142" text-anchor="middle">10:20</text>  
<text x="190" y="170" text-anchor="middle">FINAL: window end ≤ W</text>  
<text x="450" y="170" text-anchor="middle">OPEN: window end &gt; W</text>  
</svg>

#### Worked example: advance the watermark event by event

Window A is `[10:00, 10:10)`, B is `[10:10, 10:20)`, C is `[10:20, 10:30)`, and $D = 5$ minutes. For each arrival:

1. Check whether its window is already final, using the **current** $W$.
2. If it is not final, add the amount.
3. Update $M$ and $W$.
4. Finalize every open window whose end is at or before $W$.

| # | `sold_at`, amount | Window | $M$ after | $W$ after | Action and reason |
| --- | --- | --- | --- | --- | --- |
| 1 | 10:02, 100 | A | 10:02 | 09:57 | A = 100 |
| 2 | 10:07, 50 | A | 10:07 | 10:02 | A = 150 |
| 3 | 10:11, 70 | B | 10:11 | 10:06 | B = 70. A stays open: 10:10 > 10:06 |
| 4 | 10:09, 30 | A | 10:11 | 10:06 | A = 180. Out of order, but A is open. $M$ does not drop |
| 5 | 10:16, 20 | B | 10:16 | **10:11** | B = 90. **Finalize A = 180**, because 10:10 ≤ 10:11 |
| 6 | 10:08, 40 | A | 10:16 | 10:11 | A is final, so **not added**. Record it as "after final" |
| 7 | 10:10, 60 | B | 10:16 | 10:11 | B = 150. Older than $W$, but B is still open |
| 8 | 10:26, 10 | C | 10:26 | **10:21** | C = 10. **Finalize B = 150**, because 10:20 ≤ 10:21 |

Row 7 matters. Whether a sale is counted depends on whether **its window** is final, not on whether its own time is behind $W$. Also, 10:10 belongs to B because the start of a half-open window is included and the end is not.

> [!question] Faded Example  
> Use 10-minute windows and $D = 3$ minutes. Complete rows 3 to 5.
>
| # | `sold_at`, amount | $M$ after | $W$ after | Action |
| --- | --- | --- | --- | --- |
| 1 | 14:04, 5 | 14:04 | 14:01 | `[14:00, 14:10)` = 5 |
| 2 | 14:12, 8 | 14:12 | 14:09 | `[14:10, 14:20)` = 8 |
| 3 | 14:09, 2 | ? | ? | ? |
| 4 | 14:13, 1 | ? | ? | ? |
| 5 | 14:06, 7 | ? | ? | ? |

> [!check]- Answer & Why
>
| # | $M$ after | $W$ after | Action |
| --- | --- | --- | --- |
| 3 | 14:12 | 14:09 | `[14:00, 14:10)` = 7. Its end, 14:10, is still after $W$ |
| 4 | 14:13 | 14:10 | `[14:10, 14:20)` = 9. **Finalize `[14:00, 14:10)` = 7** |
| 5 | 14:13 | 14:10 | Window already final. The 7 is recorded as after final |
>
> Row 4 closes the window at exact equality. A window that excludes 14:10 needs only the times before 14:10, so $W = 14{:}10$ is enough.

#### Abstract: the invariant rule

For event times $t_1, \dots, t_n$ seen so far, with a fixed delay bound $D$:

$$
W_n = \max(t_1, \dots, t_n) - D
$$

$$
\text{window } [s, e) \text{ is final} \iff W \ge e
$$

Rearranging $M - D \ge e$ gives a shortcut: **a window is finalized by the first arrival whose event time is at least $e + D$**.

### First-Principles Mechanism & Misconceptions

#### Why this construction works

- **Why the maximum?** $M$ records how far event time has progressed in the data you have received. An older arrival cannot undo that progress, so $W$ never moves backwards.
- **Why subtract $D$?** It leaves room for disorder. With $D = 0$, window A closes at arrival #3 and loses both stragglers.
- **Why can data be out of order under log-based CDC?** The database log is ordered by **commit**. A sale made at 10:08 on a slow till can commit after a sale made at 10:16. Read `sold_at` from the row's after image for event time, not the commit timestamp.
- **Why not use the server clock?** Decisions driven by event times repeat exactly when the same events are replayed in the same order, with the same $D$ and starting state. A wall-clock timer depends on how fast the pipeline happened to run.

#### The per-event algorithm

```mermaid
flowchart TD
    N1["Event arrives"] --> N2{"Event ID already seen?"}
    N2 -- yes --> N3["Ignore duplicate"]
    N2 -- no --> N4{"Its window end ≤ W?"}
    N4 -- yes --> N5["Record as after final<br/>Published total unchanged"]
    N4 -- no --> N6["Add amount to open window"]
    N5 --> N7["M = max of M and event time<br/>W = max of W and M minus D"]
    N6 --> N7
    N7 --> N8["Finalize each open window<br/>with end ≤ W"]
```

In Python, with times stored as minutes since midnight:

```python
WINDOW, D = 10, 5

state = {"seen": set(), "open": {}, "final": {}, "after_final": [],
         "max_seen": float("-inf"), "watermark": float("-inf")}

def process(event_id, t, amount, state):
    if event_id in state["seen"]:            # duplicate delivery
        return
    state["seen"].add(event_id)

    start = t - t % WINDOW                   # window assignment
    if start + WINDOW <= state["watermark"]:
        state["after_final"].append((event_id, t, amount))
    else:
        state["open"][start] = state["open"].get(start, 0) + amount

    state["max_seen"] = max(state["max_seen"], t)
    state["watermark"] = max(state["watermark"], state["max_seen"] - D)

    for s in sorted(state["open"]):          # sorted() makes a copy, so pop is safe
        if s + WINDOW <= state["watermark"]:
            state["final"][s] = state["open"].pop(s)
```

The second `max` keeps $W$ from moving backwards even if someone restarts the job with a larger $D$.

**Pipeline invariant** to test after any run:

$$
\text{final totals} + \text{open totals} + \text{after-final amounts} = \text{sum over distinct events}
$$

In the worked example: $330 + 10 + 40 = 380$.

#### Misconception 1: "Nothing older than the watermark can still arrive"

- **Predict:** after $W$ reaches 10:11, can a 10:08 sale show up?
- **Refute:** yes. Arrival #6 did exactly that. No till, network or database read your formula or agreed to obey it.
- **Repair:** $W$ is the pipeline's **decision to stop waiting**, based on an assumption about disorder. It is not a guarantee about the source.

Notice what a row-count check would report here. The source has 8 sales and the raw table has 8 rows, so the check passes. Window A still shows 180 while the sales made in that window total 220. Matching row counts do not show that an aggregate is right.

#### Misconception 2: "The event-time watermark is my CDC recovery position"

- **Predict:** after a crash, can you resume by reading only sales with `sold_at` after 10:11?
- **Refute:** that would skip arrival #7 (10:10), which belongs to an open window. It is also not how you find your place in a log.
- **Repair:** resume from the **log position**, and separately restore the event-time state.

|  | Recovery watermark (ch04.it04) | Event-time watermark |
| --- | --- | --- |
| Measured in | Log position, such as a log sequence number | Business time, such as `sold_at` |
| Question answered | What is safe to acknowledge? | Which windows are safe enough to finalize? |
| Advances when | A contiguous prefix of the log is durably processed | A newer event time pushes $M - D$ forward |
| Basis | Work known to be complete | An assumption about disorder |

#### Incident: the restart that turned 180 into 40

A job saves open sums and its log position, but keeps `max_seen` and `watermark` only in memory. It crashes after arrival #5 and restarts.

1. $W$ is empty again, so arrival #6 (10:08) looks on time.
2. It starts a new open sum of 40 for window A.
3. Arrival #8 finalizes that sum.
4. The results table upserts by window start, so **40 replaces 180**.

**Repair:** commit the source position, `max_seen`, `watermark`, open sums, final results and seen IDs in **one database transaction**, then acknowledge the source. An open window does not block acknowledgement once its sum is durably saved.

#### Boundary conditions

| Situation | What happens | Guard |
| --- | --- | --- |
| Events stop arriving | $W$ stops, and the last window stays open however much wall-clock time passes | Alert on end-to-end lag or freshness |
| A till clock is a year ahead | One event pushes $W$ far forward, and normal sales are then treated as after final | Before updating $M$, set aside event times implausibly ahead of ingestion time |
| The same sale is delivered twice | $M$ is unchanged by the repeat, but adding the amount again would inflate the sum | Deduplicate by deterministic event ID, or use an idempotent sink |

A watermark gives **no duplicate protection**. Taking a maximum is idempotent, while adding to a total is not.

Real stream engines differ in edge details, such as exact boundary offsets or how often $W$ is updated. Check the engine's documentation before relying on a boundary case.

### Contrasting Cases

#### Same arrivals, different delay bounds

These use all eight arrivals from the worked example.

| $D$ | A is finalized at arrival | A's published total |
| --- | --- | --- |
| 0 min | #3 (10:11) | 150 |
| 5 min | #5 (10:16) | 180 |
| 10 min | #8 (10:26) | 220 |

$D$ changes both **when** a window closes and **which arrivals** get in. Here, $D$ is measured in event time: "10 minutes" does not mean a 10-minute timer on the server.

#### Same events, different arrival order ($D = 5$)

| Input | A's total | Why |
| --- | --- | --- |
| Original log order | 180 | 10:08 arrives after A is final |
| Reread from a table, sorted by `sold_at` | 220 | 10:08 arrives before anything can close A |

Both runs are correct applications of the rule. A historical rerun that must **reproduce** the original results has to preserve arrival order, $D$ and starting state. A rerun meant to include every stored sale is a different computation and can legitimately give a different number.

#### Example versus non-examples

| Mechanism | Event-time watermark? | Reason |
| --- | --- | --- |
| "Newest `sold_at` is 10:16, so $W$ is 10:11" | **Yes** | Derived from event times minus $D$ |
| "Publish A when the server clock reads 10:15" | No | A processing-time timer. After an outage, it can fire before the backlog has been read |
| "All changes through log position 9214 are saved" | No | A recovery position. It says nothing about which sales times are still coming |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: how is $W$ computed, when is `[s, e)` final, and why does an older event not move $W$ backwards?

> [!check]- Answer & Why  
> $W = M - D$, where $M$ is the newest event time seen. The window is final once $W \ge e$. An older event does not change the maximum, so it does not change $W$. It may still be counted if its window is open.

> [!question] 2. Discrimination  
> A teammate says: "$W$ is 12:00, and the raw row count matches the source. So the 11:00 to 12:00 total is complete." Name both errors.

> [!check]- Answer & Why
>
> - $W = 12{:}00$ means the pipeline **stopped waiting**. A sale stamped before 12:00 can still arrive.
> - A matching row count shows that the two counts agree at that moment. It does not show that every row was included in the window total, since a row can be stored in the raw table and still arrive after finalization. It also does not check that amounts or times are right.

> [!question] 3. Novel transfer  
> A parking system uses 1-hour windows and $D = 15$ minutes. Payments arrive in this order:
>
| ID | Paid at | Amount |
| --- | --- | --- |
| p1 | 08:40 | 20 |
| p2 | 09:05 | 30 |
| p3 | 08:55 | 10 |
| p2 (redelivered) | 09:05 | 30 |
| p4 | 09:15 | 25 |
| p5 | 08:59 | 40 |
| p6 | 09:00 | 15 |
>
> Which arrival finalizes `[08:00, 09:00)`, and with what total? What are the open total for `[09:00, 10:00)`, the after-final amount and the last value of $W$?

> [!check]- Answer & Why
>
> - **p4** finalizes the first window at **30** (p1 + p3), because $09{:}15 - 15$ minutes $= 09{:}00$, which equals the window end.
> - The open total is **70** (p2 + p4 + p6). The repeated p2 is ignored. p6 at 09:00 belongs to the second window because the start is included.
> - The after-final amount is **40** (p5).
> - The last $W$ is **09:00**, since $M$ remains 09:15.
>
> Invariant check: $30 + 70 + 40 = 140 = 20 + 30 + 10 + 25 + 40 + 15$.

> [!question] 4. Spiral link: recovery  
> A CDC consumer has durably applied every change through log position 500. Position 501 holds a sale at 10:16, and 502 holds a sale at 10:08. After processing both, a developer proposes acknowledging "10:11" to the source. What is wrong, and what should happen?

> [!check]- Answer & Why  
> 10:11 is an event-time watermark, and the source tracks progress by **log position**. First commit the results, open sums, seen IDs, `max_seen`, `watermark` and position 502 atomically. Then acknowledge through 502. The 10:08 sale may be after final for its window, but its log change has still been processed and durably recorded, so it does not hold back the recovery watermark.

### Retention Anchors

**Primitives**

- **Delay bound $D$:** how far behind the newest event time you keep waiting.
- **Event-time watermark:** $W = M - D$, and it never moves backwards.
- **Window finalization:** `[s, e)` is sealed when $W \ge e$.

**Causal edges**

- Newer event time → $M$ rises → $W$ rises → windows close.
- No newer event time → $W$ stays put, whatever the server clock says.
- Larger $D$ → later closing → more stragglers can get in.
- Different arrival order → possibly different final totals.
- Lost watermark state after restart → final windows can be rebuilt from stragglers alone and overwritten.

**Refuted**

- "Nothing older can arrive." It can, and the pipeline must record it.
- "Event-time watermark = recovery position." One is business time, the other is log position.
- "Matching row counts mean correct totals." They do not check window membership.
- "A watermark handles duplicates." It does not.
