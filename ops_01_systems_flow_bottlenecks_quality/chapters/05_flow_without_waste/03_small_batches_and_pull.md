## Small Batches and Pull

### Advance Organizer

In the last unit you named wastes such as waiting, excess inventory and overproduction, and in *Shorten the Loop* you saw that a shorter feedback delay helps a system correct itself sooner.

This unit gives you two controls that act on both:

- **How many items travel or get made together**
- **What permits a step to start more work**

Use them when you see piles between steps, a long wait for the first finished item, or a mistake discovered long after it was made.

> [!question] Entry Prediction  
> Three stations make event booklets: **Print → Fold → Pack**. Each takes 1 minute per booklet, and you need 10 booklets.
>
> - **Plan A:** each station finishes all 10 before passing the pile on.
> - **Plan B:** each station passes every booklet on as soon as it is done.
>
> Nobody works faster in either plan. For each, when is the **first** booklet packed, and when are **all 10** packed?

> [!check]- Answer & Why  
> **Plan A:** first at minute 21, all at minute 30. **Plan B:** first at minute 3, all at minute 12.
>
> In Plan A, booklet 1 is printed by minute 1 but then waits for nine others at Print, and again at Fold. In Plan B the three stations work at the same time on different booklets. This assumes passing one booklet along takes no time and switching batches costs nothing.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the same booklets, two ways

Now add a mistake: Print has the **wrong event date**, and it is only noticed when a booklet reaches Pack.

| Minute | Plan A (pile of 10) | Plan B (one at a time) |
| --- | --- | --- |
| 3 | 3 printed, none packed | Booklet 1 packed, **mistake seen**, 3 printed |
| 10 | Pile of 10 moves to Fold | 8 booklets packed (if nobody had stopped) |
| 21 | Booklet 1 packed, **mistake seen**, 10 printed | Done long ago |

Plan A has 10 wrong booklets when anyone finds out. Plan B has 3.

The number of items processed together before moving on is the **batch size**. Plan A uses a batch of 10, and Plan B uses a batch of 1.

The picture below adds one more feature to the one-at-a-time line: a **marked empty slot** between stations, which holds at most one booklet. Compare the piles and buried mistake on the batch side with the slots on the other.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Two rows of the same three workstations. The top row has tall booklet piles with a faulty booklet buried inside. The bottom row has one-booklet slots, one empty, and a worker at packing spotting the faulty booklet.](Attachments/ch05_it03_v1.jpg)
*Same stations, different rules: piles hide the mistake; small marked slots bring it into view.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

#### Representational: the empty slot is a message

In **push**, a station makes work because a schedule says so or because it is free, whether or not the next step can take it.

In **pull**, a station makes work only when it receives a **pull signal**: a visible message that downstream has used something and there is room for more. The signal can be an empty slot, an empty bin or a card. It is often called **kanban** (Japanese for a sign or signboard).

```mermaid
flowchart LR
    P["Print"] -->|booklet| S1["Slot 1: holds 1"]
    S1 -->|booklet| F["Fold"]
    F -->|booklet| S2["Slot 2: holds 1"]
    S2 -->|booklet| K["Pack"]
    S2 -. "empty: Fold may start" .-> F
    S1 -. "empty: Print may start" .-> P
```

Booklets move right, while permission to work moves left.

The signals create a **WIP limit**: a fixed maximum number of work items allowed in a stretch of the process at once. Here the maximum is 5 (three at stations and two in slots). When the limit is reached, nothing new starts until something leaves.

#### Abstract: three rules

Let $B$ be batch size, $t$ minutes per item, and $n$ the number of stations.

**1. First finished item.** With equal stations, no setup time and instant handoffs:

$$
\text{first item out} = (n-1)\,B\,t + t
$$

For Plan A this is $2 \times 10 \times 1 + 1 = 21$. For Plan B it is $3$.

**2. Changeover.** A **changeover** is time when a station produces nothing because it is being reset, for example to print a different design. If it takes $C$ minutes before each batch:

$$
\text{time per batch} = C + B\,t
$$

A bigger batch spreads $C$ over more items.

**3. Flow time under a limit.** From Little's Law, using long-run averages in a steady process:

$$
\text{flow time} = \frac{\text{WIP}}{\text{throughput}}
$$

If throughput holds steady, less WIP means proportionally less flow time.

#### Worked Example 1: setting a WIP limit

Change the booklet line so Print takes 1 minute, **Fold takes 2**, and Pack takes 1. Each booklet carries one card from Print to Pack, so the number of cards is the WIP limit. Times are exactly steady here.

**Step 1. Find the bottleneck.** Fold manages 30 per hour and the others 60. The line cannot exceed 30 per hour.

**Step 2. Find the smallest limit that keeps Fold busy.** A booklet needs 4 minutes of work in total. At 0.5 booklets per minute, $\text{WIP} = 0.5 \times 4 = 2$.

**Step 3. Compare limits.**

| WIP limit | Output per hour | Flow time |
| --- | --- | --- |
| 1 | **15** (Fold starves) | 4 min |
| 2 | 30 | 4 min |
| 4 | 30 | 8 min |
| 10 | 30 | 20 min |
| None, Print runs flat out | 30 | Keeps growing |

With no limit, Print makes 60 per hour while Fold takes 30. After 8 hours, 240 booklets are waiting, and the next one printed waits about 8 more hours for Fold.

**Step 4. Choose.** Real times vary, so a limit of 4 is a sensible start: it leaves a small constraint buffer before Fold. Then watch whether Fold ever runs out of work, and adjust.

#### Worked Example 2: choosing a batch size with changeovers

A press runs 1 minute per item and needs 10 minutes to change between designs A and B. Demand is 240 items per 480-minute day, split equally.

**Step 1. Run time** is $240 \times 1 = 240$ minutes, whatever the batch size.

**Step 2. Add changeovers** for each candidate batch.

| Batch | Changeovers per day | Total minutes needed | Load on 480 | One round of A then B |
| --- | --- | --- | --- | --- |
| 5 | 48 | 720 | 150% | cannot keep up |
| 10 | 24 | 480 | 100% | 40 min |
| 20 | 12 | 360 | 75% | 60 min |
| 60 | 4 | 280 | 58% | 140 min |

**Step 3. Balance.** A batch of 5 overloads the press. A batch of 10 leaves no spare capacity to recover from any hiccup. A batch of 60 makes each design wait much longer for its turn. A batch of 20 is a reasonable choice if 75% load gives enough spare capacity. That target is a judgment that depends on how much the work varies.

**Step 4. Look for the higher-leverage fix.** Cut changeover from 10 to 2 minutes. At the same 75% load, the batch can fall from 20 to **4**, because $240 + \frac{240}{4} \times 2 = 360$.

#### Faded Example: your turn

A sticker cutter takes 2 minutes per sheet and 8 minutes per changeover. Demand is 120 sheets per 480-minute day. You want load at or below 75%.

> [!question] Complete the steps
>
> 1. Run time is $120 \times 2 = 240$ minutes.
> 2. How many minutes are left for changeovers at 75% load?
> 3. How many changeovers fit?
> 4. What is the smallest batch size?

> [!check]- Answer & Why  
> 2. 75% of 480 is 360, so $360 - 240 = 120$ minutes.  
> 3. $120 / 8 = 15$ changeovers.  
> 4. $120 / 15 = 8$ sheets.
>
> Run time is fixed by demand, so batch size only controls how much changeover time you pay. Any batch below 8 pushes load above your target.

> [!question] Now set a limit  
> A separate line has steady times: Cut 2 min, Laminate 3 min, Trim 1 min. What is the smallest WIP limit that keeps full output? What is the flow time if the limit is 6?

> [!check]- Answer & Why  
> Laminate sets throughput at $1/3$ item per minute. Total work is 6 minutes, so the smallest limit is $\frac{1}{3} \times 6 = 2$.
>
> At a limit of 6, flow time is $6 \div \frac{1}{3} = 18$ minutes. The four extra items add waiting but no output. With varying times you would keep some margin above 2.

### First-Principles Mechanism & Misconceptions

#### Why it works

- **Small batches cut waiting.** An item in a batch waits for its batch-mates to be processed before it can move.
- **Pull caps accumulation.** A start requires a signal, and signals come from items leaving. Inflow cannot keep running ahead of outflow.
- **Output can survive the cap.** The bottleneck sets the maximum throughput. Extra WIP beyond what keeps it fed mostly sits.
- **Feedback arrives sooner.** Shorter waits mean the next step examines your work while the cause is still fresh.

#### Where it stops working

- **Too tight a limit starves the bottleneck**, and time lost there is lost to the whole system.
- **Changeovers put a floor under batch size**, especially at the bottleneck. A station with plenty of spare capacity can usually afford smaller batches.
- **The batch you make and the batch you move can differ.** A press may print 20 between changeovers but pass each sheet forward immediately.
- **Pull adds no capacity.** If demand exceeds capacity, a limit moves part of the queue outside the process. Time *inside* falls, but a customer's total wait from asking to receiving may not.

> [!question] Predict: is the biggest batch the most efficient?  
> In Worked Example 2, a batch of 60 spends only 40 minutes a day on changeovers, compared with 120 for a batch of 20. Does it deliver more items per day?

> [!check]- Answer & Why  
> **No.** Both meet the demand of 240. The batch of 60 saves 80 minutes of press time that becomes idle time (or overproduction, if you fill it). Meanwhile a round grows from 60 to 140 minutes.
>
> **Repair:** a bigger batch buys changeover time. That purchase is worth it when the station needs the time, and costs delay either way.

> [!question] Predict: does a cap always cost output?  
> The Fold line has a pile of 240 and you introduce a limit of 4. What happens to output per hour once the old pile has been worked off?

> [!check]- Answer & Why  
> **It stays at 30 per hour**, as long as Fold is never left without work. The pile was stored waiting, and Fold could only take one booklet every 2 minutes from it.
>
> **Repair:** a cap costs output only when it is low enough, or the variation large enough, to starve the bottleneck. While draining the old pile, Print should start nothing new until the count is under the limit.

#### Three more tempting beliefs

| Belief | What the lines show | Better rule |
| --- | --- | --- |
| Keeping every station busy maximizes output | Print running flat out only grew the pile | Pace release to the bottleneck |
| A bigger buffer always reduces risk | A limit of 10 added delay over a limit of 4, with no gain on the steady line | Size the buffer to the variation, since extra stock hides problems |
| The wrong date was human error, case closed | The batch rule let 10 copies pile up before anyone could see it | Also ask what let the mistake happen, repeat and stay hidden |

For the wrong date, a practical fix is to send the **first** booklet through all three stations and check it before printing the rest.

### Contrasting Cases

| Situation | What permits more work? | Verdict |
| --- | --- | --- |
| A shelf gap triggers restocking of that product | Empty shelf space | **Pull**, capped by the shelf |
| A software team allows at most 3 items awaiting review, and a new one enters only when one leaves | A free review slot | **Pull** with a WIP limit |
| A plant prints 500 labels every Monday from last month's plan | The calendar | **Push** |
| A wall of task cards where anyone can add and begin more | Nothing | **Non-example**: cards alone are not a pull system |

Batch size and pull are separate controls:

|  | Large batch | Small batch |
| --- | --- | --- |
| **Push** | Late first item, large piles | Earlier first item, but piles still grow before a slow station |
| **Pull** | WIP capped, but items wait for a whole bin | WIP capped and items move quickly |

Large batches also reach suppliers as occasional big orders, which is the order batching you met with the bullwhip effect.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a WIP limit shorten flow time without lowering output? When does that stop being true?

> [!check]- Answer & Why  
> Output is set by the bottleneck, and flow time equals WIP divided by throughput. Removing excess WIP while throughput holds therefore shortens flow time.
>
> It fails when the limit is so low that the bottleneck runs out of work. Throughput then falls.

> [!question] 2. Discrimination  
> Which of these is pull?
>
> - (a) A warehouse ships 50 boxes to each shop every week, based on a forecast.
> - (b) A bakery bakes a tray only when a marked tray space on the counter is empty.
> - (c) A dashboard turns red above 20 open requests, but new ones are still started.

> [!check]- Answer & Why  
> **Only (b).** Use by customers creates the permission to make more, and the tray spaces cap the stock. (a) is driven by a forecast. (c) reports the WIP level but does not limit anything.

> [!question] 3. Batch prediction  
> Four stations each take 2 minutes per item, with no changeover and instant handoffs. When does the first item finish with a batch of 25? With a batch of 5?

> [!check]- Answer & Why  
> Batch 25: $3 \times 25 \times 2 + 2 = 152$ minutes. Batch 5: $3 \times 5 \times 2 + 2 = 32$ minutes.
>
> At each of the first three stations, the first item waits for its whole batch. A smaller batch shortens all three waits.

> [!question] 4. Novel diagnosis  
> A phone repair shop has intake (5 min), one technician repairing (20 min) and testing (5 min). Every customer's phone is accepted on arrival, and 30 are now inside. Missing passcodes are often discovered hours later at the repair bench.
>
> Find the constraint and the current flow time. Propose a fix, predict flow time with a limit of 6, and say what the limit will *not* improve.

> [!check]- Answer & Why
>
> - **Constraint:** repair, at 3 phones per hour.
> - **Current flow time:** $30 / 3 = 10$ hours, if the shop is in a steady state.
> - **Fix:** accept a new phone only when one leaves, up to 6 inside. Make the passcode a required check at intake, so the technician's time is not lost to it.
> - **Predicted flow time:** $6 / 3 = 2$ hours, if the technician stays supplied.
> - **Not improved by the limit alone:** capacity, and possibly the total wait from a customer's first request, since others now wait on a booking list. To shorten that wait, get more from the repair step or reduce demand on it.
>
> Blaming the intake worker would miss that the process accepts incomplete jobs and then delays the discovery.

> [!question] 5. Spiral link: counting item-minutes  
> Three stations take 1 minute each. Compare 4 items released together as one batch with 4 items released one at a time as Print becomes free. Find total item-minutes and average WIP from the start until the last item leaves.

> [!check]- Answer & Why  
> **Batch of 4:** items finish at minutes 9, 10, 11 and 12, giving 42 item-minutes. Average WIP is $42 / 12 = 3.5$. Check: throughput $4/12$ times average flow time $10.5$ equals 3.5.
>
> **One at a time:** each spends 3 minutes inside, giving 12 item-minutes. The last leaves at minute 6, so average WIP is $12 / 6 = 2$. Check: $4/6 \times 3 = 2$.
>
> Counting by items and counting by time agree. The batch adds item-minutes of waiting without adding any work.

> [!question] 6. Spiral link: the busy trap  
> In Worked Example 2, a batch of 10 gives exactly enough capacity. Why not choose it for its shorter rounds?

> [!check]- Answer & Why  
> It loads the press to 100%. With no spare capacity, any breakdown, slow changeover or demand surge creates a backlog that the press has no time to recover. Delays then grow far beyond the 40-minute round in the table.

### Retention Anchors

**Core ideas**

- **Batch size:** how many items are made or moved together.
- **Changeover:** non-producing time spent resetting a station.
- **Pull signal (kanban):** downstream use gives permission to make more.
- **WIP limit:** a fixed maximum on work inside a stretch of process.

**Causal links** (other things equal)

- Larger batch → more waiting for batch-mates → later first item and slower feedback
- Smaller batch → more changeovers → more load on the station
- Shorter changeover → smaller batches become affordable
- Lower excess WIP → shorter flow time, while the bottleneck stays fed
- Limit too low → starved bottleneck → less output

**Refuted**

- "Big batches are always more efficient."
- "Capping WIP must cut output."
- "Busy stations everywhere mean maximum output."
- "More buffer is always safer."
- "Human error ends the investigation."
