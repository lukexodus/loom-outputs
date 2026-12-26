## Late Anyway: Drop, Divert or Correct

### Advance Organizer

A shop's dashboard says Monday's sales were **₱1,000**. Finance adds up Monday's orders in the shop database and gets **₱5,000**. No job crashed and no error was logged. One large order was placed on a tablet with no signal, and it reached the pipeline after Monday's total had already been published.

This chapter has built up to that moment:

| You already have | What it decides |
| --- | --- |
| **Event-time watermark** (ch05.it02) | The pipeline's running estimate that events older than time $W$ have now arrived |
| **Delay bound chosen from observed lateness** (ch05.it04) | How far $W$ trails the newest event time seen, trading completeness against speed |
| **This unit** | What happens to the events that miss anyway |

A delay bound is an estimate, so some events will beat it. We call such an event a **straggler**: it arrives after the result it belongs to has already been published.

This unit covers new orders only. Orders that are changed or cancelled after being counted come next.

> [!question] Entry Prediction  
> A pipeline totals revenue per day. It published Monday as ₱1,000. Then a ₱4,000 order with a Monday event time arrives.
>
> Three teams run three pipelines. Team 1 ignores the order. Team 2 saves it in a separate "late orders" table. Team 3 keeps Monday open for one extra day.
>
> What does each team's dashboard now show for Monday? Write down three numbers.

> [!check]- Answer & Why  
> **Team 1: ₱1,000. Team 2: ₱1,000. Team 3: ₱5,000.**
>
> Teams 1 and 2 show the same number. The difference is that Team 2 still *has* the order, so it can say the total is short by ₱4,000. Team 1 cannot. Team 3 changes the published number because it kept Monday's running total available.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

All times are shop-local. The pipeline uses:

- **Tumbling windows** of one day, `[00:00, next 00:00)`.
- **Delay bound** $D$ = 1 hour, so $W$ = newest event time seen − 1 hour.
- **Allowed lateness** $A$ = 1 day. This is new: it is how much further the watermark may move *past a window's end* while that window still accepts stragglers.

To accept a straggler, the pipeline must keep the window's **state**, meaning its stored running total, after publishing it.

#### Worked example: Monday, step by step

"W on arrival" is the watermark just *before* the pipeline processes that event.

| # | Order | Event time | ₱ | W on arrival | W after | Monday shows |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A | Mon 09:00 | 500 | none yet | Mon 08:00 | nothing yet |
| 2 | B | Mon 15:00 | 300 | Mon 08:00 | Mon 14:00 | nothing yet |
| 3 | C | Mon 23:40 | 200 | Mon 14:00 | Mon 22:40 | nothing yet |
| 4 | D | Tue 01:30 | 100 | Mon 22:40 | Tue 00:30 | **1,000** (version 1, provisional) |
| 5 | E | Mon 18:00 | 4,000 | Tue 00:30 | Tue 00:30 | **5,000** (version 2, restated) |
| 6 | F | Wed 02:00 | 150 | Tue 00:30 | Wed 01:00 | **5,000** (version 3, closed) |
| 7 | G | Mon 20:00 | 250 | Wed 01:00 | Wed 01:00 | **5,000** (unchanged) |

Why each step happens:

- **Rows 1–3:** Monday's end has not been reached by $W$, so orders are simply added: 500, 800, 1,000.
- **Row 4:** D belongs to Tuesday, but it pushes $W$ past Tue 00:00. That finalizes Monday. The number is **provisional**: published, but still allowed to change.
- **Row 5:** E is a straggler. $W$ (Tue 00:30) has not reached Wed 00:00, so E is within the allowance. The pipeline adds it and publishes a **restated result**, a new value that replaces the earlier one for the same window.
- **Row 6:** $W$ passes Wed 00:00. Monday is **closed** and its state can be discarded. The same watermark also finalizes Tuesday at ₱100.
- **Row 7:** G is too late. It goes to a **late-event side output**: a separate, durable table or stream that receives events the main result could not accept.

The books still balance. Received Monday orders are 500 + 300 + 200 + 4,000 + 250 = **5,250**. That equals **5,000** counted plus **250** set aside.

#### The representational picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" role="img" aria-label="Three zones along the watermark for Monday's window: count, count and restate, divert or drop">  
<title>(svg_diagram) What happens to a Monday event, by watermark position on arrival</title>  
<rect x="0" y="0" width="720" height="250" fill="`#ffffff`" />  
<text x="360" y="24" text-anchor="middle" font-family="sans-serif" font-size="15" font-weight="bold" fill="`#111827`">Fate of a Monday order, by watermark W when it arrives</text>  
<rect x="30" y="80" width="230" height="60" fill="`#d1fae5`" stroke="`#047857`" />  
<rect x="260" y="80" width="220" height="60" fill="`#fef3c7`" stroke="`#b45309`" />  
<rect x="480" y="80" width="210" height="60" fill="`#fee2e2`" stroke="`#b91c1c`" />  
<text x="145" y="115" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#064e3b`">Count</text>  
<text x="370" y="115" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#78350f`">Count and restate</text>  
<text x="585" y="115" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#7f1d1d`">Divert or drop</text>  
<text x="145" y="65" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#374151`">not yet published</text>  
<text x="370" y="65" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#374151`">provisional</text>  
<text x="585" y="65" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#374151`">closed</text>  
<line x1="30" y1="160" x2="690" y2="160" stroke="`#111827`" stroke-width="2" />  
<polygon points="690,154 704,160 690,166" fill="`#111827`" />  
<line x1="260" y1="75" x2="260" y2="170" stroke="`#111827`" stroke-width="2" />  
<line x1="480" y1="75" x2="480" y2="170" stroke="`#111827`" stroke-width="2" />  
<text x="260" y="188" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111827`">W = Tue 00:00 (end)</text>  
<text x="480" y="188" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111827`">W = Wed 00:00 (end + A)</text>  
<circle cx="266" cy="160" r="6" fill="`#b45309`" />  
<text x="290" y="212" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111827`">E arrives (Tue 00:30)</text>  
<line x1="268" y1="166" x2="285" y2="200" stroke="`#6b7280`" />  
<circle cx="490" cy="160" r="6" fill="`#b91c1c`" />  
<text x="530" y="212" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111827`">G arrives (Wed 01:00)</text>  
<line x1="492" y1="166" x2="520" y2="200" stroke="`#6b7280`" />  
<text x="360" y="238" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#374151`">The axis is the watermark, not the order's own event time.</text>  
</svg>

#### The abstract rule

For a window ending at `end`:

$$
\text{action}=\begin{cases}\text{count} & W < \text{end}\\ \text{count and restate} & \text{end} \le W < \text{end}+A\\ \text{divert or drop} & W \ge \text{end}+A\end{cases}
$$

This gives three **policies**, or standing rules for stragglers:

| Policy | Setting | Published number after a straggler | Is the event kept? |
| --- | --- | --- | --- |
| **Drop** | $A = 0$, discard | unchanged | No. At best it is counted in a metric |
| **Divert** | $A = 0$, side output | unchanged | Yes, outside the total |
| **Correct** | $A > 0$ | restated, while within $A$ | Yes, inside the total |

"Correct" still needs a drop or divert rule for whatever arrives after `end + A`.

#### Faded example: your turn

Same shop, different settings: $D$ = 2 hours, $A$ = 6 hours, with a side output. The window is Tuesday, so `end` = Wed 00:00. Steps 1–3 are done for you.

| # | Event time | ₱ | W on arrival | Result |
| --- | --- | --- | --- | --- |
| 1 | Tue 10:00 | 700 | none yet | counted |
| 2 | Tue 22:00 | 300 | Tue 08:00 | counted |
| 3 | Wed 03:00 | 50 | Tue 20:00 | $W$ becomes Wed 01:00, so Tuesday publishes 1,000 |
| 4 | Tue 12:00 | 600 | ? | ? |
| 5 | Wed 09:00 | 80 | ? | ? |
| 6 | Tue 23:00 | 900 | ? | ? |

> [!question] Complete steps 4–6  
> Give the watermark on arrival, the action, and Tuesday's published number after each. Then say what the true Tuesday total is.

> [!check]- Answer & Why
>
| # | W on arrival | Action | Tuesday shows |
| --- | --- | --- | --- |
| 4 | Wed 01:00 | before `end + A` (Wed 06:00), so restate | **1,600** |
| 5 | Wed 01:00 | Wednesday event; $W$ becomes Wed 07:00 and closes Tuesday | **1,600** |
| 6 | Wed 07:00 | past Wed 06:00, so side output | **1,600** |
>
> The true total is **2,500**: 1,600 counted plus 900 set aside. Step 5 matters even though it is not a Tuesday order, because newer events are what move the watermark.

### First-Principles Mechanism & Misconceptions

#### Why two separate knobs?

$D$ and $A$ both help late events, but they charge you differently.

|  | Raise delay bound $D$ | Raise allowed lateness $A$ |
| --- | --- | --- |
| First number appears | later | at the same time |
| Published number can change | no more than before | yes, for longer |
| State held | longer | longer |
| Consumers must handle restatements | not because of $D$ | yes |

Use $D$ to make the *first* answer good enough. Use $A$ to catch the long tail without making everyone wait. The lateness percentiles you measured in ch05.it04 inform both.

#### The processing order

```mermaid
flowchart TD
    A["Event arrives"] --> B{"Event ID already processed?"}
    B -- yes --> X["Ignore the duplicate"]
    B -- no --> C{"Watermark before window end?"}
    C -- yes --> D["Add to window total"]
    C -- no --> E{"Watermark before end plus A?"}
    E -- yes --> F["Add to total and publish restatement"]
    E -- no --> G["Side output, or drop and count"]
```

The routing test itself is small:

```python
from datetime import timedelta

ALLOWED = timedelta(days=1)

def route(window_end, watermark):
    if watermark is None or watermark < window_end:
        return "count"
    if watermark < window_end + ALLOWED:
        return "restate"
    return "side_output"
```

After routing, advance the newest event time seen, then finalize or close any windows that $W$ has now passed.

#### Publishing a restatement safely

Delivery is at-least-once, so a restatement may be written twice. Send the **new total**, never "add 4,000". Writing "total = 5,000" twice leaves 5,000. Adding 4,000 twice gives 9,000.

```sql
INSERT INTO daily_revenue (day, total, version, status)
VALUES (%(day)s, %(total)s, %(version)s, %(status)s)
ON CONFLICT (day) DO UPDATE
SET total = EXCLUDED.total,
    version = EXCLUDED.version,
    status = EXCLUDED.status
WHERE daily_revenue.version < EXCLUDED.version;
```

The version guard stops an older, replayed message from overwriting a newer total. No delivery channel gives you an exactly-once *effect* by itself: the sink and the window total both have to tolerate repeats.

#### Boundary conditions

- **Duplicates come first.** Check the deduplication ledger before adding any event, or a redelivered E inflates Monday to 9,000. Keep IDs at least until the window closes, and longer if redelivery can happen after that. Otherwise a repeat of a counted order lands in the side output and looks like a missing sale.
- **Commit together.** Window totals, ledger entries, newest event time, side-output rows, outgoing results and the input position belong in one atomic commit. Advancing the position first can lose a straggler in a crash.
- **$A$ is measured in watermark time, not wall-clock time.** If no newer events arrive, $W$ stops moving and the window stays open.
- **Behind the watermark is not automatically too late.** An old event is counted normally if its window has not been published yet.
- **Idle partitions create stragglers.** A partition left out of the minimum watermark may wake up holding old events.
- **Replays can differ.** Reading partitions in a different interleaving can change whether a borderline event made the cut. Do not promise that a re-run reproduces the same version history.

Engines differ at exact boundaries and defaults. Apache Flink's event-time windows, for example, default to zero allowed lateness and drop late elements unless you configure otherwise. Test the boundary in whatever engine you use.

#### Misconception 1: "Dropping rare late events is harmless"

> [!question] Predict  
> A shop takes 2,000 orders a day, averaging ₱500. Only 1% are late and dropped. All of them come from one branch with poor signal, which takes 100 orders a day. How wrong is that branch's revenue?

> [!check]- Answer & Why  
> **Refute:** 1% of 2,000 is 20 orders, or ₱10,000. The company total is 1% short, but the branch earns 100 × ₱500 = ₱50,000 a day, so it is **20%** short. Over 365 days that is ₱3,650,000.
>
> The error does not average out. Dropping a sale can only push a total *down*. An ML model using branch revenue would learn that this branch is weaker than it is.
>
> A downstream row-count check will not notice: `daily_revenue` has one row for Monday whether the total is right or wrong.
>
> **Repair:** Measure late events by count, amount and source. Check that received = counted + diverted + dropped. Prefer divert over silent drop.

#### Misconception 2: "A published daily number must never change"

> [!question] Predict  
> Is it safer to leave Monday at ₱1,000 after learning about the ₱4,000 order?

> [!check]- Answer & Why  
> **Refute:** A frozen ₱1,000 is stable and wrong. Its only advantage is that it agrees with what was said before.
>
> **Repair:** Change the promise from "this never changes" to "provisional until closed", and publish `version` and `status` so consumers can tell.
>
> **Limit:** Some consumers act once, for example by paying money. A restatement cannot undo that payment, so give them a frozen value and handle the difference as a visible adjustment. If you must show what someone saw at the time, also append each version to a history table, because the upsert overwrites the old value.

### Contrasting Cases

One ₱600 order arrives after its window was published. The right response depends on who reads the number.

|  | Finance daily sales | Rider bonus paid at 06:00 | Live orders-per-minute gauge |
| --- | --- | --- | --- |
| Value before | ₱10,000 | ₱10,000 | 40 orders |
| Can the consumer absorb a change? | Yes, if labelled | No, money has been sent | Old minutes are rarely reread |
| Policy | Correct, then divert | Freeze and divert | Drop, but count |
| Value after | **₱10,600** | **₱10,000**, with ₱600 pending adjustment | **40**, late counter +1 |

One pipeline can serve several policies, because the policy belongs to the **metric and its consumer**.

#### Non-examples

| Looks like late-data handling | What it really is |
| --- | --- |
| "We raised $D$ to 3 days, so we have allowed lateness." | A slower first publication. Nothing is published and then corrected because of this change |
| `logger.warning("late order")` with no order data | A drop with a note. A side output keeps the event ID, full payload, event time, window and watermark on arrival |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why does increasing allowed lateness leave the first publication time unchanged, while increasing the delay bound postpones it?

> [!check]- Answer & Why  
> The first publication happens when $W \ge$ `end`. The delay bound sets how far $W$ trails the newest event, so a larger $D$ makes $W$ reach `end` later. Allowed lateness does not affect $W$. It only sets how long *after* that point the window still accepts events.

> [!question] 2. Discrimination  
> Monday ends at Tue 00:00 and $A$ = 12 hours, with a side output. Route each Monday event:
>
> - (a) event time Mon 01:00, arrives when $W$ = Mon 23:00
> - (b) arrives when $W$ = Tue 00:00
> - (c) arrives when $W$ = Tue 11:59
> - (d) arrives when $W$ = Tue 12:00

> [!check]- Answer & Why
>
> - (a) **Count.** It is 22 hours behind the watermark, but Monday is not published yet.
> - (b) **Count and restate.** At $W$ = `end`, Monday has been published.
> - (c) **Count and restate.** It is still below `end + A`.
> - (d) **Side output.** The allowance is half-open, `[end, end + A)`.

> [!question] 3. Novel transfer  
> Bus fare readers upload only when a bus reaches the depot. A route's Monday total was published as ₱12,000. A public dashboard may be corrected. The driver's bonus was already paid from ₱12,000.
>
> A ₱450 fare arrives within the allowance, and is delivered twice. Later a ₱300 fare arrives beyond it. Design the handling and give the final numbers.

> [!check]- Answer & Why
>
> - **Dashboard:** correct within $A$. It goes from 12,000 to **12,450**. The second copy is rejected by event ID. The ₱300 goes to the side output, so the dashboard stays at 12,450.
> - **Bonus:** its basis stays frozen at ₱12,000. Record a ₱750 adjustment for review: ₱450 found through the restatement and ₱300 through the side output.
> - **Balance:** 12,000 + 450 + 300 = 12,750, which equals 12,450 counted plus 300 diverted.

> [!question] 4. Spiral link  
> Think back to one shop database feeding many consumers. A dashboard reads Monday's total live. A stock-planning model reads it once, Tuesday at 06:00, after it was published. A straggler arrives at 10:00, within the allowance.
>
> What does each consumer see? What should you store for later model training? What does the straggler tell you about the watermark?

> [!check]- Answer & Why  
> The dashboard sees the restated total. The model has already used the provisional one. Store every version with its publication time, so training can use the value that was actually available at 06:00. Training on corrected values while predicting from provisional ones gives the model different data in the two settings.
>
> The straggler shows that the watermark is an estimate, not a guarantee that everything older has arrived.

### Retention Anchors

**Primitives**

- **Allowed lateness ($A$):** watermark distance past a window's end during which stragglers are still counted.
- **Late-event side output:** a durable home for events the result did not accept.
- **Provisional result:** published and still open to change.
- **Restated result:** a newer value replacing an earlier one for the same window.

**Causal edges**

- $W$ passes `end` → first publication.
- Straggler before `end + A` → total changes → restatement.
- Straggler at or after `end + A` → divert or drop.
- Larger $D$ → later first answer. Larger $A$ → longer period of change.
- Repeated delivery → needs event deduplication and assignment of totals.

**Refuted**

- "Rare drops are harmless." They can be concentrated and always bias revenue downward.
- "Published numbers must never change." They may, if the promise says so and the consumer can absorb it.
- "A row count would catch it." A wrong total still occupies exactly one row.
