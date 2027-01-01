## Code a State-of-Charge Bookkeeper

### Advance Organizer

**Goal.** Write a short program that walks through a day hour by hour. It charges a store when power is spare, discharges it when power is short, and reports two things:

- **Unmet demand:** energy people wanted but did not get.
- **Spilled energy:** spare energy that was neither used nor stored (curtailed).

**When to use it.** Use it when someone says "we have enough storage to cover the evening" and you want to check that hour by hour.

**What you need already:**

- **Stocks and flows** (ch00.it05): a stock, such as water in a bathtub, changes only by what flows in and out.
- **Net load** (ch05.it02): demand minus solar and wind, which falls at midday and climbs steeply in the evening.
- **MW versus MWh** (ch05.it05): MW says how fast a store can move energy, and MWh says how much it can hold.

You also saw in ch05.it04 that **you cannot tank electricity**. A store converts it into something else, such as chemical energy or raised water, and converts it back later with losses.

### The Scene

A grid has a sunny day followed by a hard evening. These numbers are invented to keep the arithmetic clean.

For four midday hours, solar plus the plants that must keep running produce more than customers use. Without storage, that spare power is curtailed. For four evening hours, demand exceeds what solar and the plants can supply. Without storage, some customers must be disconnected.

| Hour | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Spare (+) or short (−), MW | +40 | +90 | +120 | +110 | −30 | −100 | −50 | −40 |

The store can hold **150 MWh**, can charge or discharge at up to **60 MW**, returns **80%** of what it takes in (its round-trip efficiency), and starts empty.

> [!question] Entry Prediction  
> The midday spare energy adds up to 360 MWh. The evening shortage adds up to 220 MWh. Does any demand go unmet? If so, roughly how much?

> [!check]- Answer & Why  
> **Yes, 70 MWh goes unmet.** Comparing 360 with 220 assumes every spare MWh is still there at night. It is not, for three reasons:
>
> - The 60 MW limit means the store cannot absorb a 120 MW surplus fast enough.
> - The 150 MWh capacity means it eventually fills up.
> - Conversion losses mean that not everything taken in comes back.
>
> In the evening, the same 60 MW limit stops a well-stocked store from covering a 100 MW gap.

### Conceptual Why + Worked Example

#### Three new ideas

**1. State of charge** is the energy in the store right now. It is a stock. We track it in MWh and call it `soc`. You will also see it quoted as a percentage of capacity, so 75 MWh in a 150 MWh store is 50%.

**2. Power and energy limits** are separate walls:

- The **power limit** (MW) caps how much can move in one hour.
- The **energy limit** (MWh) caps how full the store can get, and it can never go below zero.

**3. A charge-discharge rule** says what the store does each hour. Ours is: if there is spare power, charge as much as the limits allow; if there is a shortage, discharge as much as the limits allow.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Water tank with narrow inlet and outlet pipes, a leaking inlet, a water level, and excess water diverted before the inlet.](Attachments/ch05_it06_v1.webp)
*Pipe width is MW, tank size is MWh, and water level is state of charge.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

In the picture, pipe width stands for the power limit, tank size for energy capacity, and water level for state of charge. **Where the analogy breaks:** water stays water, but electricity is converted into another form and then converted back.

#### Why "the smallest of three"

When charging, three things can stop you, and whichever is tightest wins:

1. **What is spare.** You cannot take more than exists.
2. **The power limit.** You cannot take it faster than 60 MW.
3. **The room left.** Room is `capacity - soc`.

The third needs care. We count all the loss on the way in (a simplification), so taking 10 MWh from the grid adds only 8 MWh to the store. To fill 22 MWh of room you can therefore take $22 / 0.8 = 27.5$ MWh from the grid.

When discharging, the three are: what is short, the power limit, and what is stored.

```mermaid
flowchart TD
    A["Read this hour's value"] --> B{"Spare or short?"}
    B -->|Spare| C["Take the smallest of:<br/>spare, power limit,<br/>room divided by efficiency"]
    C --> D["Add taken × efficiency to store"]
    D --> E["Add the rest of the spare to spilled"]
    B -->|Short| F["Give the smallest of:<br/>shortage, power limit,<br/>energy stored"]
    F --> G["Subtract given from store"]
    G --> H["Add the rest of the shortage to unmet"]
    E --> I["Carry state of charge to next hour"]
    H --> I
    I --> A
```

The arrow back to the top is what makes this bookkeeping: each hour inherits what earlier hours left behind.

#### The complete program

One new tool appears here: `min(a, b, c)` hands back the smallest of the values you give it.

```python
surplus = [40, 90, 120, 110, -30, -100, -50, -40]  # MW: + spare, - short

capacity = 150     # MWh the store can hold
power = 60         # MW, fastest charge or discharge
efficiency = 0.8   # round trip, all counted on the way in
soc = 0            # MWh stored now (starts empty)

spilled = 0        # running total, MWh
unmet = 0          # running total, MWh

for s in surplus:              # each value lasts 1 hour, so MW x 1 h = MWh
    taken = 0                  # reset every hour
    given = 0
    if s > 0:
        room = capacity - soc
        taken = min(s, power, room / efficiency)
        soc = soc + taken * efficiency
        spilled = spilled + (s - taken)
    if s < 0:
        short = -s             # turn -30 into a shortage of 30
        given = min(short, power, soc)
        soc = soc - given
        unmet = unmet + (short - given)
    print("value", s, "taken", taken, "given", given, "stored", soc)

print("Spilled:", spilled, "MWh")
print("Unmet demand:", unmet, "MWh")
```

**Why the order matters:**

- `soc = 0` sits **above** the loop. Inside the loop, it would empty the store every hour.
- `taken` and `given` are reset **inside** the loop, so last hour's action does not linger.
- `room` is recalculated each hour because `soc` has changed.
- A value of exactly zero matches neither `if`, so the store sits idle.

#### The same run, traced by hand

| Hour | Value | Taken | Given | Stored after | Spilled | Unmet | What was binding |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | +40 | 40 | 0 | 32 | 0 | 0 | spare available |
| 2 | +90 | 60 | 0 | 80 | 30 | 0 | power limit |
| 3 | +120 | 60 | 0 | 128 | 60 | 0 | power limit |
| 4 | +110 | 27.5 | 0 | 150 | 82.5 | 0 | room left |
| 5 | −30 | 0 | 30 | 120 | 0 | 0 | shortage size |
| 6 | −100 | 0 | 60 | 60 | 0 | 40 | **power limit** |
| 7 | −50 | 0 | 50 | 10 | 0 | 0 | shortage size |
| 8 | −40 | 0 | 10 | 0 | 0 | 30 | stored energy |

The program reports **172.5 MWh spilled** and **70 MWh unmet**.

#### What this refutes

**"Every MWh charged at noon is available at night."** There were 360 MWh spare. The store took 187.5 MWh, kept 150 MWh, and gave back 150 MWh. Of the rest, 172.5 MWh was spilled and 37.5 MWh was lost in conversion.

**"A full store can be emptied at any rate."** In hour 6 the store held 120 MWh and the shortage was 100 MW. It delivered only 60. The energy was there, but the "pipe" was too narrow.

### Faded Example

> [!question] Fill the Four Blanks  
> A new store has capacity 92 MWh, power limit 50 MW and efficiency 0.8. It **starts with 20 MWh** already stored.
>
> 
>
```python
surplus = [70, 80, -90, -60]
capacity = 92
power = 50
efficiency = 0.8
soc = 20
spilled = 0
unmet = 0

for s in surplus:
    if s > 0:
        room = capacity - soc
        taken = min(s, power, ______)        # blank A
        soc = ______                         # blank B
        spilled = spilled + (s - taken)
    if s < 0:
        short = -s
        given = min(______)                  # blank C
        soc = soc - given
        unmet = ______                       # blank D

print(soc, spilled, unmet)
```
>
> Fill the blanks, then work out the three printed numbers.

> [!check]- Answer & Why
>
> - **A:** `room / efficiency`. The limit must be in grid-side MWh, the same side as `s` and `power`.
> - **B:** `soc + taken * efficiency`. Only 80% of what is taken arrives in the store. The old `soc` must be included, or the history is erased.
> - **C:** `short, power, soc`. These are the shortage, the speed limit and the stock on hand.
> - **D:** `unmet + (short - given)`. It is a running total of what was not covered.
>
| Value | Taken | Given | Stored after | Spilled so far | Unmet so far |
| --- | --- | --- | --- | --- | --- |
| +70 | 50 | 0 | 60 | 20 | 0 |
| +80 | 40 | 0 | 92 | 60 | 0 |
| −90 | 0 | 50 | 42 | 60 | 40 |
| −60 | 0 | 42 | 0 | 60 | 58 |
>
> The final values are **stored 0, spilled 60, unmet 58** (Python may show some of them with `.0`). In the second hour the room limit binds: $32 / 0.8 = 40$. In the last hour the stored energy binds.

### Boundary Conditions & Failure Modes

#### 1. The time step is not one hour

The program relies on MW × 1 h giving the same number in MWh. With 15-minute values, a 60 MW store can move only $60 \times 0.25 = 15$ MWh per step. Set `step = 0.25`, then use `s * step` and `power * step` wherever energy is needed.

#### 2. Losses happen in both directions

Real conversion loses energy going in **and** coming out. If each direction is 90% efficient, the round trip is $0.9 \times 0.9 = 81\%$. Then `soc` is no longer the amount you can deliver: 100 MWh stored gives only 90 MWh to the grid. The discharge lines become:

```python
given = min(short, power, soc * 0.9)
soc = soc - given / 0.9
```

Stores also lose energy while waiting (standing losses). This program ignores that, which matters more the longer energy is held.

#### 3. The rule does not look ahead

Suppose 60 MWh is stored, the power limit is 60 MW, and the shortages are 30 MW then 100 MW.

| Strategy | Unmet, hour 1 | Unmet, hour 2 | Total unmet | Worst gap |
| --- | --- | --- | --- | --- |
| Our rule (discharge at once) | 0 | 70 | 70 | 70 MW |
| Hold everything for hour 2 | 30 | 40 | 70 | 40 MW |

The total is the same, but the worst hour is very different. The worst gap sets how much load the operator must disconnect at once. Holding energy requires a forecast, and forecasts can be wrong.

#### 4. An energy ledger is not a stability check

An hourly average can hide a short spike inside the hour. The program also says nothing about frequency, voltage or whether transmission lines can carry the power. "Zero unmet energy" does **not** mean "no blackout."

#### 5. Inputs can flatter the result

Starting with a full store, or using total capacity when an operator keeps some in reserve, makes storage look better. Ask what the starting `soc` was and how much of the capacity is usable.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Write It and Run It  
> Without looking back, write the loop from a blank page. Use capacity 80 MWh, power limit 30 MW, efficiency 0.75, an empty start, and:
>
> `surplus = [50, 50, 50, 20, -20, -45, -45]`
>
> Report spilled energy and unmet demand. Then check that your energy accounts balance.

> [!check]- Answer & Why  
> Your loop should have the same structure as the worked program, with these settings and list. `soc` and the two totals must start above the loop.
>
| Value | Taken | Given | Stored after | Spilled | Unmet |
| --- | --- | --- | --- | --- | --- |
| +50 | 30 | 0 | 22.5 | 20 | 0 |
| +50 | 30 | 0 | 45 | 20 | 0 |
| +50 | 30 | 0 | 67.5 | 20 | 0 |
| +20 | 16.67 | 0 | 80 | 3.33 | 0 |
| −20 | 0 | 20 | 60 | 0 | 0 |
| −45 | 0 | 30 | 30 | 0 | 15 |
| −45 | 0 | 30 | 0 | 0 | 15 |
>
> **Spilled: about 63.33 MWh. Unmet: 30 MWh.**
>
> **Balance check:** 106.67 MWh was taken, and $106.67 \times 0.75 = 80$ MWh arrived in the store. It gave out $20 + 30 + 30 = 80$ MWh and ended empty, so the account closes.
>
> **Why unmet demand happened:** in both −45 hours the 30 MW power limit was too small. In the first of them, 60 MWh was still stored.

> [!question] Transfer: Audit a Post-Mortem Claim  
> A draft blackout post-mortem says: *"The battery was full at 400 MWh. The three-hour evening shortage totalled only 300 MWh. Storage therefore cannot have contributed to the load shedding."*
>
> The record shows a 50 MW power limit and hourly shortages of 80, 120 and 100 MW. Is the conclusion sound? What should be changed to fix the problem?

> [!check]- Answer & Why  
> **The conclusion is wrong.** The store could give only 50 MWh in each hour:
>
| Hour | Shortage | Delivered | Unmet |
| --- | --- | --- | --- |
| 1 | 80 | 50 | 30 |
| 2 | 120 | 50 | 70 |
| 3 | 100 | 50 | 50 |
>
> Only 150 MWh was delivered. **150 MWh went unmet while 250 MWh sat in the store.** The draft compared energy with energy and never checked power.
>
> **Fix:** add power capability, either a higher rating on this store or more sources that can deliver at the same time. Adding only MWh would change nothing. With these shortages, at least 120 MW would be needed from the store to cover every hour.
>
> **Careful wording:** this shows that the storage power limit left a gap. It does not by itself show what triggered the blackout. A full post-mortem must still reconstruct the causal chain.

### Retention Anchors

**Decision triggers**

- "We have X MWh, and we only need less than X." → Ask for the MW limit and the hourly shortages.
- "There is plenty of surplus at noon." → Ask how fast the store can absorb it, how much room it has and what is lost.
- "The model shows no unmet demand." → Ask about starting charge, time step and foresight.

**Invariants** (these must always hold)

- $0 \le \text{soc} \le \text{capacity}$
- Amount moved in one step ≤ power limit × step length
- With all losses counted on the way in:

$$
\text{total taken} \times \text{efficiency} = \text{total given} + (\text{final soc} - \text{starting soc})
$$

**Common error traps**

| Trap | Symptom | Repair |
| --- | --- | --- |
| `soc` reset inside the loop | Store is empty every hour | Set it above the loop |
| Room not divided by efficiency | Store never quite fills from a surplus that should fill it | Use `room / efficiency` |
| Power limit left out | Huge gaps vanish in one hour | Include `power` in both `min` calls |
| MW treated as MWh at any step length | Wrong totals with 15-minute data | Multiply by the step in hours |

**One sentence to keep:** a store is limited by how much it holds, how fast it moves energy and how much it loses, so check all three hour by hour.
