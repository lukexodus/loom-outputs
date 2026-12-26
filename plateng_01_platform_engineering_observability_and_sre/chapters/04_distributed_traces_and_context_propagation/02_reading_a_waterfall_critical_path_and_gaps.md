## Reading a Waterfall: Critical Path and Gaps

### Advance Organizer

**Goal.** Given one trace of a slow request, you will work out where the time went and predict how much faster the request gets if one operation is sped up.

**What you already have:**

- A **span** is a timed record of one operation. It has a start, an end and a parent, and the spans of one request form a tree.
- A **percentile** such as p99 is a position in a sorted list of latencies. It describes many requests, while a trace describes one.

**When to use this procedure.** A request is too slow, you have its trace, and someone is about to decide what to optimize.

A **waterfall** is the span tree drawn on a shared time axis. Each span is a horizontal bar running from its start to its end, and child spans are indented under their parent.

### The failure that motivates it

Checkout should answer within 600 ms, but this request took 900 ms. The team sees that `stock check` is the longest call checkout makes, and plans a week of work to make its database query faster.

```
span                     ms   0         200       400       600       800
POST /checkout        0–900   █████████████████████████████████████████████
  load profile        20–80    ███
  load cart          90–190        █████
  price quote       200–600             ████████████████████
  stock check       200–650             ███████████████████████
    db query        230–630               ████████████████████
  charge payment    700–860                                      ████████
```

> [!question] Entry Prediction  
> The team cuts `db query` from 400 ms to 200 ms, and nothing else changes. How long will this checkout take: 700 ms, or something else? Commit to a number and a reason.

> [!check]- Answer & Why  
> **850 ms.** The request gets only 50 ms faster.
>
> Checkout waits for both `price quote` and `stock check` before it continues. With the faster query, `stock check` ends at 450 ms, but `price quote` still ends at 600 ms. After the first 50 ms of improvement, checkout is waiting on pricing instead.
>
> The answer 700 ms subtracts the saving straight from the total. That works only if nothing else is running alongside the span you sped up.

### Conceptual Why + Worked Example

#### Step 1: Separate sequential calls from parallel calls

**Sequential calls** run one after another: the next starts after the previous one finishes, so their durations add up. `load profile` and `load cart` are sequential.

**Parallel calls** overlap in time. If the parent needs all their results, it waits for the slowest one, so their durations do **not** add up. `price quote` and `stock check` are parallel.

*Why this comes first:* every later calculation depends on whether time overlaps.

#### Step 2: Split each span into child time and self time

**Child time** is the part of a span's duration during which at least one direct child is running. **Self time** is the rest.

$$
\text{self time} = \text{duration} - \text{time covered by children}
$$

```
parent    [==============================]
child 1      [==========]
child 2             [============]
covered      [===================]          overlap counted once
self      ###                     ########
```

For `POST /checkout`:

| Covered stretch | Which children | Length |
| --- | --- | --- |
| 20–80 | load profile | 60 ms |
| 90–190 | load cart | 100 ms |
| 200–650 | price quote and stock check, merged | 450 ms |
| 700–860 | charge payment | 160 ms |
| **Child time** |  | **770 ms** |

So checkout's self time is $900 - 770 = 130$ ms.

*Why merge overlaps:* adding the five child durations gives 1,170 ms, which would make self time $-270$ ms. A negative result means you counted the same moment twice.

For `stock check`, the self time is $450 - 400 = 50$ ms. For a span with no children, such as `db query`, all of its duration is self time.

#### Step 3: Read the gaps

A **gap** is a stretch of a parent's self time where no child bar is running. In checkout, the largest gaps are 650–700 ms (50 ms) and 860–900 ms (40 ms).

In *Trace 5: The Missing Span*, you met time that no record explained. A waterfall shows that time as parent self time, but it cannot tell you what happened inside it:

| Possible cause of a gap | What to check next |
| --- | --- |
| The service is running its own code | Time the suspect section of code |
| The work is waiting its turn in a queue | Queue depth and saturation metrics |
| A call was made that has no span | The code, for an uninstrumented dependency |

#### Step 4: Trace the critical path backward

The **critical path** is the chain of work that determined when the request finished. Find it by starting at the end of the root span and moving backward:

1. Find the child that finished last before your current point in time.
2. Any time between that child's end and your current point belongs to the parent's self time, and it is on the path.
3. Step into that child and apply the same procedure to its own children.
4. Jump to that child's start and repeat from step 1. When no earlier child remains, the rest of the parent's time is self time on the path.

*Why backward:* a request ends when the last thing it was waiting for ends. Going backward, you always follow what it was actually waiting for.

Applied here, the walk goes from 900 to `charge payment`, then to `stock check` (which finished after `price quote`) and its `db query`, then to `load cart` and `load profile`.

```mermaid
gantt
    title One slow checkout (highlighted bars are on the critical path)
    dateFormat x
    axisFormat %L
    section checkout
    POST checkout      :crit, 0, 900
    load profile       :crit, 20, 80
    load cart          :crit, 90, 190
    charge payment     :crit, 700, 860
    section pricing
    price quote        :200, 600
    section inventory
    stock check        :crit, 200, 650
    db query           :crit, 230, 630
```

The pieces of the path add up to the whole request, which is your arithmetic check:

| Segment on the path | Time |
| --- | --- |
| `load profile` | 60 |
| `load cart` | 100 |
| `stock check` self time | 50 |
| `db query` | 400 |
| `charge payment` | 160 |
| checkout self time (all its gaps) | 130 |
| **Total** | **900 ms** |

#### Step 5: Predict a speedup by replaying the request

Change one duration. Then recompute the end time using two rules: a sequential step moves earlier when the step before it ends earlier, and a parallel group ends when its slowest member ends. Keep all gaps and other durations the same.

| Change | New total | Saved | Why |
| --- | --- | --- | --- |
| `db query` 400 → 200 | 850 | 50 | `price quote` becomes the slowest branch |
| `price quote` 400 → 200 | 900 | 0 | It is not on the critical path |
| `charge payment` 160 → 60 | 800 | 100 | Sequential and on the path |
| Both `db query` and `price quote` cut by 200 | 700 | 200 | Both branches shrink together |

This is why **speeding up the longest span does not always speed up the request**. Cutting 100 ms from the short `charge payment` saves twice as much as cutting 200 ms from the long `db query`.

Savings also do not simply add. Separately, the two parallel changes save 50 ms and 0 ms, but together they save 200 ms.

For a span on the path inside a parallel group, there is a shortcut:

$$
\text{saving} = \min(\text{time cut},\ \text{lead over the next-slowest branch})
$$

Here the lead is $650 - 600 = 50$ ms. With parallel groups nested inside each other, replay the whole request instead.

### Faded Example

A product page takes 500 ms.

```
span                     ms   0         100       200       300       400       500
GET /product          0–500   ██████████████████████████████████████████████████
  get product        10–110    ██████████
  get reviews       120–420               ██████████████████████████████
  get suggestions   120–370               █████████████████████████
  get price         120–200               ████████
  render page       430–490                                              ██████
```

**Step 1 (done for you).** The three calls starting at 120 ms are parallel. The other two are sequential.

> [!question] Faded Steps 2 to 4  
> 2. Child time is $100 + ___ + 60 = ___$ ms, so the root's self time is ___ ms.  
> 3. The critical path, in order, is: `get product` → ___ → ___, plus the root's gaps.  
> 4. If `get reviews` drops from 300 ms to 100 ms, the page takes ___ ms. If `get suggestions` drops from 250 ms to 50 ms, it takes ___ ms.

> [!check]- Answer & Why  
> **Step 2:** $100 + 300 + 60 = 460$ ms, so self time is 40 ms. The parallel group covers 120–420 once. Adding all five children would give 790 ms, more than the whole request.
>
> **Step 3:** `get product` → `get reviews` → `render page`. `get reviews` finishes last in its group, so it is what the page was waiting for.
>
> **Step 4:** **450 ms** for faster reviews. Reviews now end at 220 ms, but suggestions still end at 370 ms, so the saving is capped at 50 ms. **500 ms** for faster suggestions, because the page was never waiting on them.

### Boundary Conditions & Failure Modes

The procedure gives a wrong or misleading answer when its assumptions fail.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The parent does not wait for a child | The child looks slow but cannot delay the response | Leave it off the critical path |
| The parent continues after the **first** reply | The fastest branch matters, not the slowest | Check how the code waits |
| A span is missing | Its time looks like the parent's own work | Treat large gaps as unexplained |
| Clocks on two machines disagree | A child may appear to start before its parent | Do not trust small cross-machine gaps |
| A change also affects load or queues | Other durations do not stay fixed | Treat the replay as an estimate and measure after the change |
| You want to predict p99 | One trace describes only one request | Replay many slow traces and compare the latency distribution |

Self time is also **not CPU time**. It is elapsed clock time, and a service can spend it waiting with its CPU nearly idle. A low CPU graph therefore does not rule out a slow gap.

Finally, two calls appearing one after the other does not prove they must. Before running them in parallel, check that the second does not need the first one's result.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check 1: Unassisted problem  
> `shard A` and `shard B` are children of `search index`.
>
> 
>
```
span                     ms   0         200       400       600
GET /search           0–800   ████████████████████████████████████████
  parse query          5–25   █
  search index       30–530     █████████████████████████
    shard A          40–340     ███████████████
    shard B          40–520     ████████████████████████
  fetch ads          30–630     ██████████████████████████████
  rank results      640–760                                   ██████
```
>
> 1. What is the self time of the root, and of `search index`?
> 2. What is the critical path?
> 3. How much is saved if `shard B` alone takes half as long?
> 4. How much is saved if `fetch ads` alone drops to 200 ms?
> 5. How much is saved if you make both changes?

> [!check]- Answer & Why
>
> 1. **Root: 60 ms.** Its children cover $20 + 600 + 120 = 740$ ms. **`search index`: 20 ms**, because its parallel shards cover 40–520, or 480 of its 500 ms.
> 2. `parse query` → `fetch ads` → `rank results`, plus the root's gaps. Neither shard is on it.
> 3. **0 ms.** `search index` ends earlier, but checkout of the results still waits for `fetch ads` until 630 ms.
> 4. **100 ms**, not 400. Ads now end at 230 ms, so `search index`, ending at 530 ms, becomes the slowest branch.
> 5. **280 ms**, for a total of 520 ms. `shard B` now ends at 280 ms, so `shard A` (ending at 340 ms) limits `search index`, which ends at 350 ms. That is now the slowest branch, 280 ms earlier than the original 630 ms.

> [!question] Exit Check 2: Transfer to a new case  
> An order request takes 1,300 ms. It does not wait for the email to be sent.
>
| Span (all children of `POST /order`, 0–1300) | Start–end (ms) | Note |
| --- | --- | --- |
| `reserve stock`, attempt 1 | 10–1010 | timed out |
| `reserve stock`, attempt 2 | 1060–1160 | succeeded |
| `save order` | 1170–1270 |  |
| `send email` | 1300–2000 | not waited for |
>
> 1. What does making `send email` five times faster save?
> 2. What does cutting a successful stock reservation from 100 ms to 50 ms save this request?
> 3. What could the 50 ms gap before attempt 2 be?
> 4. What would a 300 ms timeout save, and what is the risk?

> [!check]- Answer & Why
>
> 1. **0 ms.** The response is finished before the email work matters. It may still be worth fixing if emails arrive late, but that is a different problem.
> 2. **50 ms.** Attempt 2 is sequential and on the critical path. Attempt 1 ended because of the timeout, so faster successful calls do not shorten it.
> 3. [Inference] A deliberate pause before retrying is a likely explanation. The trace alone cannot prove it, so check the retry settings in the code.
> 4. **700 ms**, giving a 600 ms request, if attempt 1 was never going to succeed and attempt 2 behaves the same. The risk is that slow but healthy calls get abandoned and retried. That adds load to a struggling service and can feed a retry storm.

### Retention Anchors

**Decision triggers**

- Someone says "optimize the longest span": first ask whether it is on the critical path.
- Bars overlap: merge them for self time, and expect the slowest branch to set the finish.
- A large gap appears: treat it as unexplained time until you have evidence.

**Invariants**

- Self time equals duration minus the time covered by children, and is never negative.
- The segments of the critical path add up to the request's duration.
- With other durations fixed, speeding up one span saves at most the amount cut from it.

**Common error traps**

- Adding the durations of parallel calls.
- Subtracting a span's speedup straight from the total.
- Reading self time as CPU time.
- Expecting one trace's saving to equal the change in p99.
