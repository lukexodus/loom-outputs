## Stepping a stock through time in code

*All code is Python. All numbers are made up for practice.*

### Advance Organizer

**Goal.** Write a loop that carries an amount forward one time step at a time, and explain every line as if it were a bank account.

**What you already have**

- **Stocks and flows (ch00.it05):** a *stock* is an amount held at a moment, like a bank balance, and a *flow* is an amount moving in or out over a period, like deposits and withdrawals.
- **First script (ch00.it08):** a *variable* is a name for a quantity, and a script can compute with it and print the result.

**When this procedure applies.** Use it when you know the starting amount and what goes in and comes out during each period. Examples are water in a field's soil, sacks in a rice store, or bags of fertiliser in a shed.

**Three new terms**

| Term | Plain meaning | Bank picture |
| --- | --- | --- |
| **List of inputs per time step** | Values written in order, one for each day (or week, or month) | The column of daily deposits |
| **Update rule** | The instruction that turns the old stock into the new stock | New balance = old balance + deposits − withdrawals |
| **Loop** | An instruction to run the same lines again and again | Working down the statement one row at a time |

> [!question] Entry Prediction  
> A field's soil holds 50 mm of water.
>
> - Day 1: no rain, and 6 mm leaves the soil (used by plants or evaporated).
> - Day 2: 12 mm of rain, and 4 mm leaves.
>
> A friend calculates each day as `50 + rain - use`. What does your friend report for the end of day 2? What is the correct amount?

> [!check]- Answer & Why  
> Your friend reports $50 + 12 - 4 = 58$ mm. The correct amount is **52 mm**.
>
> Day 1 ends at $50 + 0 - 6 = 44$ mm. Day 2 starts from that 44, so it ends at $44 + 12 - 4 = 52$ mm.
>
> Your friend went back to the original 50, which erased the 6 mm lost on day 1. A bank does not forget yesterday's withdrawal.

### Conceptual Why + Worked Example

#### Why each step must start from the last one

Mass balance says that change = in − out. So for any single day:

$$
\text{new stock} = \text{old stock} + \text{in} - \text{out}
$$

"Old stock" means the amount at the end of the *previous* day. Today's closing balance becomes tomorrow's opening balance. A loop repeats this one rule, and the variable holding the stock remembers the result between repeats.

#### The problem

A field starts with 50 mm of water. Find the amount at the end of each of five days. Assume no water runs off the surface or drains below the roots.

| Day | Rain (mm) | Water leaving (mm) |
| --- | --- | --- |
| 1 | 0 | 6 |
| 2 | 12 | 4 |
| 3 | 0 | 6 |
| 4 | 25 | 3 |
| 5 | 0 | 6 |

#### The shape of the solution

```mermaid
flowchart TD
    A["Opening balance: water_mm is 50"] --> B{"Another day left in the lists?"}
    B -- Yes --> C["Take that day's rain and use"]
    C --> D["Update: old water + rain - use"]
    D --> E["Print the closing balance"]
    E -- "Closing balance carries into the next day" --> B
    B -- No --> F["Stop: water_mm holds the final balance"]
```

The opening balance is set **once**, above the repeating part. Only the update and the printing repeat.

#### The code

```python
water_mm = 50                              # 1
rain_mm = [0, 12, 0, 25, 0]                # 2
use_mm = [6, 4, 6, 3, 6]                   # 3
day = 0                                    # 4

for rain, use in zip(rain_mm, use_mm):     # 5
    day = day + 1                          # 6
    water_mm = water_mm + rain - use       # 7
    print(day, water_mm)                   # 8

print("End:", water_mm)                    # 9
```

#### Line by line

| Line | What it does | Bank picture and reason |
| --- | --- | --- |
| 1 | Stores the starting stock | Opening balance. It is outside the loop, so it happens once. |
| 2 | Makes a list of rain amounts, in day order | Deposits column. Square brackets mark a list. |
| 3 | Makes a list of water leaving, in the same order | Withdrawals column. Position 2 in both lists means day 2. |
| 4 | Starts a day counter at zero | No rows processed yet. |
| 5 | Starts the loop. `zip` pairs the two lists, giving one `rain` and one `use` each time | Read the next row of the statement. |
| 6 | Adds 1 to the counter | Move the row number on. |
| 7 | **Update rule:** computes the new stock and replaces the old one | Old balance + deposit − withdrawal. |
| 8 | Shows the day and its closing stock | Print this row's balance. |
| 9 | Runs once, after the loop finishes | Final balance. |

Each run through lines 6–8 is called a **pass**. The indented lines (shifted to the right) belong to the loop. Line 9 is not indented, so it waits until all passes are done.

#### Reading line 7

In algebra, $x = x + 12 - 4$ has no solution, because it reduces to $0 = 8$. In code, `=` means something else: **work out the right side first, then store the answer under the name on the left.** So the `water_mm` on the right is the old value, and the one on the left is the new value.

#### Trace of the five passes

| Pass | Old `water_mm` | + rain | − use | New `water_mm` |
| --- | --- | --- | --- | --- |
| 1 | 50 | 0 | 6 | 44 |
| 2 | 44 | 12 | 4 | 52 |
| 3 | 52 | 0 | 6 | 46 |
| 4 | 46 | 25 | 3 | 68 |
| 5 | 68 | 0 | 6 | 62 |

Follow the last column: each value reappears as the next row's "old" value.

**Check the whole period.** Total rain is 37 mm and total water leaving is 25 mm, so $50 + 37 - 25 = 62$ mm. This matches the last pass.

**Check the units.** Each pass covers one day, so every number added or subtracted is that day's millimetres. The result is also in millimetres.

> [!question] Quick check  
> If line 7 were `water_mm = 50 + rain - use`, what would day 5 show?

> [!check]- Answer & Why  
> It would show $50 + 0 - 6 = 44$ mm instead of 62 mm. That line never reads the old `water_mm`, so nothing carries over. The loop still runs five times, but each pass is a separate one-day calculation.

### Faded Example

A town's rice store starts with 200 sacks. A bridge on the only delivery road (a chokepoint) is closed in weeks 3 and 4.

| Week | Sacks in | Sacks out |
| --- | --- | --- |
| 1 | 80 | 60 |
| 2 | 80 | 70 |
| 3 | 0 | 70 |
| 4 | 0 | 60 |
| 5 | 80 | 50 |

> [!question] Fill blanks A, B and C, then predict the five printed lines
>
> 
>
```python
stock_sacks = ______                               # A
in_sacks = [80, 80, 0, 0, 80]
out_sacks = [60, 70, 70, 60, 50]
week = 0

for came_in, went_out in zip(______, ______):      # B
    week = week + 1
    stock_sacks = ______                           # C
    print(week, stock_sacks)
```

> [!check]- Answer & Why  
> **A:** `200`. This is the opening balance, set once before the loop.
>
> **B:** `in_sacks, out_sacks`. The order must match the names `came_in, went_out`. If you swap the lists, deliveries are treated as sacks sent out.
>
> **C:** `stock_sacks + came_in - went_out`. It starts from the current stock, not from 200.
>
> Printed lines:
>
> 
>
```
1 220
2 230
3 160
4 100
5 130
```
>
> The fall in weeks 3 and 4 builds up: 70 sacks, then another 60. When deliveries return, the store rises from 100, not from 200. Check: $200 + 240 - 310 = 130$.

### Boundary Conditions & Failure Modes

The loop does exactly what you write, including mistakes. It may give a wrong number with no error message.

| Failure | What you see | Cause and fix |
| --- | --- | --- |
| Update uses the starting value | Results do not build on each other | Use the current stock on the right side. |
| Starting value is set **inside** the loop | Same symptom: every pass is reset | Move the opening balance above the `for` line. |
| Lists have different lengths | Some days silently go missing | `zip` stops at the shorter list. From Python 3.10, `zip(a, b, strict=True)` raises an error instead. |
| Time steps do not match | Plausible but wrong totals | Daily rain cannot be paired with weekly water use. Convert to one time step first. |
| A flow is left out | Code and real field disagree | Runoff and drainage are outflows. If they happen, they belong in the update rule. |
| Stock goes below zero | A negative amount of water or rice | The basic rule does not enforce physical limits. The recorded outflow could not all have happened, so check the inputs. |
| Stock exceeds capacity | More in the tank or soil than it can hold | The overflow is a missing outflow. |

A correct loop also does not make its inputs correct. If the lists hold forecasts, the printed stocks are forecasts too.

### Exit Check (Unassisted Problem & Transfer)

Write the code yourself before opening either answer.

> [!question] Unassisted problem: the fertiliser shed  
> A shed starts with 40 bags of fertiliser.
>
| Month | Bags delivered | Bags used |
| --- | --- | --- |
| 1 | 0 | 15 |
| 2 | 30 | 10 |
| 3 | 0 | 20 |
| 4 | 0 | 18 |
>
> 1. Write a script that prints the stock at the end of each month.
> 2. In which month does the stock first end below 10 bags?

> [!check]- Answer & Why
>
> 
>
```python
stock_bags = 40
delivered = [0, 30, 0, 0]
used = [15, 10, 20, 18]
month = 0

for came_in, went_out in zip(delivered, used):
    month = month + 1
    stock_bags = stock_bags + came_in - went_out
    print(month, stock_bags)
```
>
> The stocks are **25, 45, 25, 7**, so **month 4** is the first below 10.
>
> The delivery in month 2 keeps supporting the stock in months 3 and 4, because the leftover carries forward. Check: $40 + 30 - 63 = 7$. Your names may differ; the structure is what matters.

> [!question] Transfer: a leaky grain store  
> A store starts with 20 tonnes of grain. Each month, **10% of the grain present at the start of that month** spoils. People also eat 3 tonnes each month. A delivery of 10 tonnes arrives in month 1, with none in months 2 or 3.
>
> Write the loop and find the stock after month 3. Explain where the spoilage line must go, and why.
>
> Hint: `round(x, 2)` shows `x` to two decimal places.

> [!check]- Answer & Why
>
> 
>
```python
stock_t = 20
delivered_t = [10, 0, 0]
eaten_t = [3, 3, 3]
month = 0

for came_in, eaten in zip(delivered_t, eaten_t):
    month = month + 1
    spoiled = 0.10 * stock_t
    stock_t = stock_t + came_in - eaten - spoiled
    print(month, round(stock_t, 2))
```
>
| Month | Start | Delivered | Eaten | Spoiled | End |
| --- | --- | --- | --- | --- | --- |
| 1 | 20 | 10 | 3 | 2.00 | 25.00 |
| 2 | 25 | 0 | 3 | 2.50 | 19.50 |
| 3 | 19.5 | 0 | 3 | 1.95 | **14.55** |
>
> The spoilage line goes **inside** the loop, **before** the update. It must be recalculated each month from the current stock, and it must use the stock from before that month's delivery, as the problem states.
>
> This outflow depends on the stock itself, which is a feedback loop: more grain means more spoils. If you calculated spoilage once from the starting 20 tonnes, you would remove 2 tonnes every month and get 15 tonnes. That is the same "back to the start" error in a less obvious place.

### Retention Anchors

**Decision triggers**

- "Starts with ..., and each day (week, month) ..." means use a stock loop.
- "A percentage of what is there" means recalculate that flow inside the loop from the current stock.

**Invariants**

- New stock = current stock + in − out.
- This pass's closing balance is the next pass's opening balance.
- Final stock = starting stock + all inflows − all outflows.

**Where things go**

| Before the loop | Inside the loop | After the loop |
| --- | --- | --- |
| Opening stock, input lists, counter | Counter step, stock-dependent flows, update, per-step print | Final result |

**Error traps**

- The loop does **not** restart from the original value on each pass. It continues from whatever the variable currently holds.
- A script that runs without errors can still have the wrong update rule. Trace the first two passes by hand: the second pass is where a reset shows up.
