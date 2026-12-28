## Write the Rule, Run the Table

### Advance Organizer

**Goal.** You will turn a plain-words description, such as "people join a line and a clerk serves them", into a rule you can type into a spreadsheet. Then you will follow that rule one row at a time.

**What you already have:**

- **Stocks and flows:** a *stock* is what has piled up, *inflow* adds to it, and *outflow* removes from it.
- **Tables:** each row is one record and each column is one kind of fact.
- **Rates:** a rate says how much happens per unit of time, such as 12 people per hour.

**When to use this.** Use it when something carries over from one period to the next, such as people still waiting, sacks still on the shelf or repairs not yet done.

> [!question] Entry Prediction  
> A juice stall has **4 orders waiting**. In each 10-minute period it can make **at most 5 drinks**. New orders in three periods are **2, then 3, then 9**. New orders can be made in the same period they come in.
>
> A helper says: "4 waiting, plus 14 new, minus 15 drinks. So 3 are left."
>
> How many are really left? Write your number before opening the answer.

> [!check]- Answer & Why  
> **4 orders are left.**
>
| Period | Waiting at start | New | On hand to make | Made | Waiting at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 4 | 2 | 6 | 5 | 1 |
| 2 | 1 | 3 | 4 | **4** | 0 |
| 3 | 0 | 9 | 9 | 5 | 4 |
>
> In period 2 the stall could have made 5 drinks, but only 4 orders existed. The helper subtracted 5 anyway, which counts a drink for an order that was never there. That one imaginary drink explains the gap between 3 and 4.

### Conceptual Why + Worked Example

#### Three ideas

- **State carried between time steps.** A *time step* is one fixed slice of time, shown as one row. The *state* is the number the system still remembers when the step ends. At the juice stall, it is the number of orders waiting.
- **Update rule.** This is the instruction that turns the old state, plus what happened during this step, into the new state.
- **Limit.** This is a boundary that reality puts on a number. You cannot serve people who are not there, so a waiting line never drops below zero.

The rule needs the *previous row* because what can happen now depends on what is here now. The starting number from three rows ago does not tell you whether the line emptied in between.

#### The situation

A pharmacy counter has 2 people waiting. One clerk serves at most 12 people per hour. Each row covers 15 minutes. People joining in six rows are 0, 5, 6, 4, 0 and 0. Someone who joins can be served in the same step.

**Step 1: Make the units match.** A row is 15 minutes, which is 0.25 hour.

$$
12 \text{ people per hour} \times 0.25 \text{ hour} = 3 \text{ people per step}
$$

*Why:* every number in a row must describe the same slice of time.

**Step 2: Name the state.** It is the number of people waiting at the end of a step.

*Why:* this is the only number the next row needs to inherit.

**Step 3: Say the rule in words.**

1. The number present is those waiting at the start plus those who join.
2. The number served is 3 or the number present, **whichever is smaller**.
3. The number waiting at the end is the number present minus the number served.

*Why:* line 2 is the limit. It stops the clerk from serving people who do not exist.

**Step 4: Write it as a formula.** In a spreadsheet, `MIN(a, b)` gives the smaller of two numbers.

$$
\text{Served} = \text{MIN}(3,\ \text{Start} + \text{Joined})
$$

$$
\text{End} = \text{Start} + \text{Joined} - \text{Served}
$$

**Step 5: Put it in cells.** Row 1 holds the headings. Column A is the step, B is Start, C is Joined, D is Served and E is End.

| Cell | What you type | Why |
| --- | --- | --- |
| B2 | `2` | The first starting number must be given |
| D2 | `=MIN(3, B2+C2)` | Serve no more than 3, and no more than are present |
| E2 | `=B2+C2-D2` | What was present, minus what left |
| B3 | `=E2` | **Carry the state forward** |

Copy D2 and E2 down through row 7, and copy B3 down from row 3 to row 7. The spreadsheet shifts the row numbers for you.

**Step 6: Trace row by row.**

| Step | Start | Joined | Present | Served | End |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | 0 | 2 | **2** | 0 |
| 2 | 0 | 5 | 5 | 3 | 2 |
| 3 | 2 | 6 | 8 | 3 | 5 |
| 4 | 5 | 4 | 9 | 3 | 6 |
| 5 | 6 | 0 | 6 | 3 | 3 |
| 6 | 3 | 0 | 3 | 3 | 0 |

```mermaid
flowchart TD
    A["Step 2 starts with 0 waiting"] --> B["Present: 0 + 5 joined = 5"]
    B --> C["Served: smaller of 3 and 5 = 3"]
    C --> D["Step 2 ends with 2 waiting"]
    D -->|"carried forward"| E["Step 3 starts with 2 waiting"]
    E --> F["Present: 2 + 6 joined = 8"]
    F --> G["Served: smaller of 3 and 8 = 3"]
    G --> H["Step 3 ends with 5 waiting"]
```

**Step 7: Check the totals.** There were 2 people at the start, 15 joined and 17 were served, so $2 + 15 - 17 = 0$. This matches the last row.

**A shorter way to write the end number.** `MAX(a, b)` gives the larger of two numbers. In this pharmacy,

$$
\text{End} = \text{MAX}(0,\ \text{Start} + \text{Joined} - 3)
$$

If more than 3 are present, the result is the number left over. Otherwise the subtraction gives zero or less, and `MAX` returns 0. This is the **never-below-zero guard**. Keep a separate Served column when you also need to know how many were actually served.

### Faded Example

A shop starts with **12 sacks of rice**. Each morning's delivery arrives before customers do. Customers who find no rice leave and do not come back for it.

| Day | Delivered | Asked for |
| --- | --- | --- |
| 1 | 0 | 5 |
| 2 | 0 | 9 |
| 3 | 10 | 4 |
| 4 | 0 | 8 |

The limit works the same way as before, but the number requested now changes each day.

> [!question] Fill the missing steps  
> Columns: A Day, B Start, C Delivered, D Asked, E Sold, F End, G Turned away.
>
> 1. B2 is `12`. What goes in **B3**?
> 2. **E2** (sold) is `=MIN(D2, ______)`
> 3. **F2** (end) is `=______`
> 4. **G2** (turned away) is `=______`
> 5. Finish the table:
>
| Day | Start | Delivered | Asked | Sold | End | Turned away |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 12 | 0 | 5 | 5 | 7 | 0 |
| 2 | 7 | 0 | 9 | ? | ? | ? |
| 3 | ? | 10 | 4 | ? | ? | ? |
| 4 | ? | 0 | 8 | ? | ? | ? |

> [!check]- Answer & Why
>
> 1. `=F2`, because today starts with what yesterday left.
> 2. `=MIN(D2, B2+C2)`, because you sell what is asked for or what you have, whichever is smaller.
> 3. `=B2+C2-E2`. Subtract what was **sold**, not what was asked for.
> 4. `=D2-E2`, which is demand (what people asked for) that was not met.
>
| Day | Start | Delivered | Asked | Sold | End | Turned away |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 12 | 0 | 5 | 5 | 7 | 0 |
| 2 | 7 | 0 | 9 | 7 | 0 | 2 |
| 3 | 0 | 10 | 4 | 4 | 6 | 0 |
| 4 | 6 | 0 | 8 | 6 | 0 | 2 |
>
> Check: $12 + 10 - (5 + 7 + 4 + 6) = 0$. The turned-away customers are not subtracted from stock because no rice left the shop for them.

### Boundary Conditions & Failure Modes

#### The order of events matters

Start with nobody waiting, let 5 join, and allow up to 3 to be served.

| Assumption | Rule | End |
| --- | --- | --- |
| People join, then are served | `MAX(0, 0+5-3)` | 2 |
| Service happens first, then people join | `MAX(0, 0-3) + 5` | 5 |

Decide which order matches the real process, and write it down.

#### Long steps can hide trouble

Treat the whole 90-minute pharmacy period as one row. There are $2 + 15 = 17$ people present and room to serve $6 \times 3 = 18$, so the row ends at 0. It never shows that 6 people were waiting after step 4. A single long row also assumes everyone was there in time to be served. Choose steps short enough to show the waiting you care about.

#### A limit is a claim about reality

| What you see | What to ask | What to do |
| --- | --- | --- |
| A line shows −3 people | Did the rule allow serving absent people? | Add `MIN` or `MAX` |
| Recorded sales push stock to −3 sacks | Is a delivery missing or a sale entered twice? | Fix the records; a guard would hide the clue |
| Customers will wait for out-of-stock rice | Where is the unmet request remembered? | Add a second state: orders still owed |
| A shelf holds at most 20 sacks | What happens to extra sacks? | Cap with `MIN(20, ...)` and record the extras |
| A bank account may be overdrawn | Is a negative number real here? | Do not block it at zero |

If a wrong number traces back to someone's typing, keep asking why the sheet let it pass. A better rule or a visible warning helps every later user, while "be more careful" leaves the same opening.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the repair shop  
> At opening, **3 phones** are waiting. A technician can repair at most **one phone every 20 minutes**. Each row is **one hour**. Drop-offs over five hours are **1, 0, 5, 4, 1**. A phone can be repaired in the hour it arrives.
>
> Write the rule, give the spreadsheet formulas, and trace all five rows. Then explain what goes wrong with "3 + all drop-offs − 5 hours of repairs".

> [!check]- Answer & Why  
> **Units:** one phone every 20 minutes is 3 phones per hour.
>
> **Formulas,** with columns Hour, Start, Dropped off, Repaired and End:
>
> - B2: `3`
> - D2: `=MIN(3, B2+C2)`
> - E2: `=B2+C2-D2`
> - B3: `=E2`
>
| Hour | Start | Dropped off | Repaired | End |
| --- | --- | --- | --- | --- |
| 1 | 3 | 1 | 3 | 1 |
| 2 | 1 | 0 | 1 | 0 |
| 3 | 0 | 5 | 3 | 2 |
| 4 | 2 | 4 | 3 | 3 |
| 5 | 3 | 1 | 3 | 1 |
>
> **The shortcut** gives $3 + 11 - 15 = -1$ phone, which is impossible. It assumes 3 repairs in hour 2, when only 1 phone was there. The correct total is $3 + 11 - 13 = 1$.

> [!question] Transfer: the bakery  
> A shaper prepares **6 trays of dough per hour**. The oven bakes at most **4 trays per hour**. No trays are waiting at the start, and a tray can be baked in the hour it is shaped.
>
> The manager says: "Get the shaper up to 9 per hour and we will finish more bread."
>
> 1. Write the rule for trays waiting between shaping and baking.
> 2. Compare 4 hours at 6 trays per hour with 4 hours at 9.
> 3. Would the change help? What would you change instead?

> [!check]- Answer & Why  
> **Rule:** `Baked = MIN(4, Start + Shaped)` and `End = Start + Shaped - Baked`. The next hour's Start is this hour's End.
>
| Hour | Waiting at end (shape 6) | Waiting at end (shape 9) | Baked in that hour, either plan |
| --- | --- | --- | --- |
| 1 | 2 | 5 | 4 |
| 2 | 4 | 10 | 4 |
| 3 | 6 | 15 | 4 |
| 4 | 8 | 20 | 4 |
>
> **The change does not help.** Both plans bake 16 trays. Faster shaping leaves 20 trays waiting instead of 8, because the oven still sets the limit on finished bread.
>
> **Change the oven limit instead.** With shaping at 6 and baking at up to 5, the bakery finishes 20 trays in 4 hours, with 4 waiting. If the oven cannot be improved, shaping 4 per hour still finishes 16 and leaves none waiting.
>
> **The general lesson:** making an earlier step busier does not by itself make more come out at the end. Trace the pile at each handoff.

### Retention Anchors

**Decision trigger.** If you are asked what is left, waiting or on hand after several periods, build an update rule.

**Build it in this order:**

1. Choose the time step and convert all numbers to match it.
2. Name the state.
3. Decide the order of events.
4. Write the limit.
5. Carry each End into the next Start.

**Always true in these tables, where items change the pile only by coming in or going out:**

- End = Start + In − Out
- Next Start = previous End
- Out is never more than Start + In
- Final number = first Start + total In − total **actual** Out

**Error traps:**

| Trap | Correction |
| --- | --- |
| Computing from the first value using the most that *could* be served | Trace each row and use what was *actually* served |
| Subtracting what was requested | Subtract what actually left |
| Mixing per-hour and per-15-minute numbers | Convert before writing the formula |
| Adding a zero guard without thinking | First ask whether negative values mean something or reveal bad records |
