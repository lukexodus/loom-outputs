## The daily water ledger

### Advance Organizer

In 2010, severe heat and drought cut Russia's wheat harvest by roughly a third. Russia then banned grain exports, and world wheat prices rose sharply. The weather reduced the food **grown**, and the ban also restricted the food **reaching buyers**. To test the "drought" part of a story like this, you need to know whether the crop actually ran short of water, and on which days. A season's rainfall total cannot tell you that.

**Goal.** Derive a daily water account for a field, then write a loop that flags the days when the crop gets less water than it would use.

**Quick refreshers**

- **Stepping a stock through time:** new stock = old stock + inflows − outflows, repeated once per time step in a loop.
- **Same rain, one crop wilts first:** soils differ in how much plant-available water they can hold.
- **Growth costs water:** crop water use is transpiration through leaves plus evaporation from bare soil.

**When this procedure applies.** Use it for a patch of reasonably uniform soil where extra water can run off the surface or drain downward, and where you know (or can assume) daily rain, irrigation and crop demand.

> [!question] Entry Prediction  
> A field's soil can hold at most **30 mm** of plant-available water where the roots are. It starts with **15 mm**. The crop would use **6 mm a day** for 10 days. One storm drops **70 mm** on day 4, and the soil surface can take in at most 40 mm in a day. There is no irrigation.
>
> Supply is $15 + 70 = 85$ mm and demand is $10 \times 6 = 60$ mm. Does the crop get its full 6 mm every day? How much water is left at the end?

> [!check]- Answer & Why  
> **No.** The crop runs short on days 3 and 10, and the store ends at **0 mm**, not 25 mm.
>
> The subtraction $85 - 60$ assumes that all rain is kept and is there whenever needed. The storm came too late for day 3. It was also too big: 30 mm ran off the surface and 4 mm sank below the roots.

### Conceptual Why + Worked Example

#### Draw the box first

Earlier you treated a field like a bank account, with a stock and flows. Now draw the account's boundary precisely. The **root zone** is the layer of soil that the crop's roots reach. Water in that layer is within the crop's reach; water that has left it is not.

The **root-zone water balance** is the mass balance for that layer. It has two new outflows:

- **Runoff:** water that flows off the surface without soaking in.
- **Deep drainage:** water that soaks through and sinks below the roots because the soil cannot hold it.

```mermaid
flowchart TD
    R["Rain"] --> F{"Soil surface:<br/>can it soak in today?"}
    I["Irrigation"] --> F
    F -- "excess" --> Q["Runoff<br/>flows off the field"]
    F -- "soaks in" --> S["Root-zone store<br/>between 0 and capacity"]
    S -- "roots and surface" --> U["Crop water use"]
    S -- "above capacity" --> D["Deep drainage<br/>sinks below the roots"]
```

Apply **change = in − out** to the box. All quantities are water depths in millimetres (mm).

$$
\Delta S = \text{rain} + \text{irrigation} - \text{crop water use} - \text{runoff} - \text{drainage}
$$

Here $\Delta S$ means "change in stored water". Runoff never enters the soil, but we subtract it because the account starts with everything that lands on the field.

This corrects a tempting idea: **all rain that lands on a field is not used by the crop.** Some may run off, some may drain away, and some may still be in the soil at the end of the period.

#### Turn the equation into a daily rule

We count $S$ as plant-available water, so $S = 0$ is the wilting point. The largest value, $C$ (capacity), is the amount held at field capacity. For example, a sandy soil holding 100 mm of plant-available water per metre of depth, with roots 0.3 m deep, gives $C = 100 \times 0.3 = 30$ mm.

Each day, do these steps in order.

| Step | Rule | Why |
| --- | --- | --- |
| 1. Runoff | water in − intake limit, but not below 0 | The surface can only accept so much. |
| 2. Available | old store + water in − runoff | This is what the crop can draw on today. |
| 3. Use | the smaller of demand and available | A crop cannot use water that is not there. |
| 4. Drainage | available − use − capacity, but not below 0 | Only the excess over capacity leaves downward. |
| 5. New store | available − use − drainage | This is carried to tomorrow. |
| 6. Flag | DRY if use < demand | The crop received less than it would have used. |

"Water in" means rain plus irrigation. The **intake limit** is the most water the surface can absorb in a day. It is a simplifying assumption that you must state. The order of steps 3 and 4 is also a modelling choice: today's use is taken before the excess drains.

#### Worked example: the 10-day field

Capacity is 30 mm, starting store 15 mm, demand 6 mm a day and intake limit 40 mm a day.

**Day 4, the storm day, in full.** The store begins at 0.

1. Runoff: $70 - 40 = 30$ mm, because the surface accepts only 40.
2. Available: $0 + 70 - 30 = 40$ mm.
3. Use: the smaller of 6 and 40 is 6 mm.
4. Drainage: $40 - 6 - 30 = 4$ mm, because the soil cannot hold it.
5. New store: $40 - 6 - 4 = 30$ mm. The bucket is full.
6. Flag: demand was met, so the day is not dry.

| Day | Rain | Runoff | Available | Use | Drainage | End store | Flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 15 | 6 | 0 | 9 |  |
| 2 | 0 | 0 | 9 | 6 | 0 | 3 |  |
| 3 | 0 | 0 | 3 | 3 | 0 | 0 | **DRY** |
| 4 | 70 | 30 | 40 | 6 | 4 | 30 |  |
| 5 | 0 | 0 | 30 | 6 | 0 | 24 |  |
| 6 | 0 | 0 | 24 | 6 | 0 | 18 |  |
| 7 | 0 | 0 | 18 | 6 | 0 | 12 |  |
| 8 | 0 | 0 | 12 | 6 | 0 | 6 |  |
| 9 | 0 | 0 | 6 | 6 | 0 | 0 |  |
| 10 | 0 | 0 | 0 | 0 | 0 | 0 | **DRY** |

Day 9 ends empty but is not flagged, because the crop still got its full 6 mm. The flag tracks a **shortfall**, not an empty store.

**Check the ledger.** Total use is 51 mm.

$$
\Delta S = 70 + 0 - 51 - 30 - 4 = -15 \text{ mm}
$$

The store went from 15 to 0, so the account balances. Of the 70 mm of rain, 34 mm was lost to runoff and drainage. On one hectare, 1 mm of depth is 10 m³, so that loss is 340 m³.

#### The same rule as a script

`max(0, x)` picks the larger of 0 and `x`, which blocks negative flows. `min(a, b)` picks the smaller value.

```python
capacity = 30      # mm the root zone can hold
intake_limit = 40  # mm the surface can absorb per day (assumed)
demand = 6         # mm the crop would use per day
storage = 15       # mm stored at the start

rain       = [0, 0, 0, 70, 0, 0, 0, 0, 0, 0]
irrigation = [0, 0, 0,  0, 0, 0, 0, 0, 0, 0]

for day in range(len(rain)):   # one pass per day in the list
    water_in = rain[day] + irrigation[day]
    runoff = max(0, water_in - intake_limit)
    available = storage + water_in - runoff
    use = min(demand, available)
    drainage = max(0, available - use - capacity)
    storage = available - use - drainage   # carried to the next day
    flag = "DRY" if use < demand else ""
    print(day + 1, runoff, use, drainage, storage, flag)
```

Python counts list positions from 0, so the script prints `day + 1`. The output matches the table.

#### Why a dry day can matter beyond one field

If dry days lower yield, meeting the same food demand takes more land (demand ÷ yield). Poor harvests over a large region can also contribute to a price spike. The ledger establishes only the shortfall in water. It does not measure lost yield or explain a price.

### Faded Example

> [!question] Fill in days 2 to 4  
> Capacity is **50 mm**, starting store **8 mm**, demand **5 mm** a day and intake limit **40 mm** a day.
>
| Day | Rain | Irrigation | Runoff | Available | Use | Drainage | End store | Flag |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | 8 | 5 | 0 | 3 | none |
| 2 | 0 | 0 | ? | ? | ? | ? | ? | ? |
| 3 | 0 | 25 | ? | ? | ? | ? | ? | ? |
| 4 | 65 | 0 | ? | ? | ? | ? | ? | ? |
>
> Then check that the change in store equals water in − use − runoff − drainage.

> [!check]- Answer & Why
>
| Day | Runoff | Available | Use | Drainage | End store | Flag |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 0 | 3 | 3 | 0 | 0 | **DRY** |
| 3 | 0 | 25 | 5 | 0 | 20 | none |
| 4 | 25 | 60 | 5 | 5 | 50 | none |
>
> - **Day 2:** use is capped at the 3 mm available, leaving a 2 mm shortfall.
> - **Day 3:** irrigation enters the account just as rain does, and 25 mm is under the intake limit.
> - **Day 4:** $65 - 40 = 25$ mm runs off. Available water is $20 + 40 = 60$ mm. After 5 mm of use, 55 mm remains, so 5 mm drains.
>
> **Ledger:** water in is 90 mm, use 18 mm, runoff 25 mm and drainage 5 mm. $90 - 18 - 25 - 5 = 42$, which matches the rise from 8 to 50 mm.

### Boundary Conditions & Failure Modes

The ledger's arithmetic can balance perfectly while its assumptions are wrong.

| Situation | What goes wrong | Repair |
| --- | --- | --- |
| A short, violent downpour | A daily total hides how fast rain fell, so runoff may be underestimated. | Use shorter time steps or a measured runoff value. |
| Slopes, crusted or already soaked soil | One fixed intake limit does not fit. | Change the limit with field conditions. |
| Slow-draining clay | Extra water can linger for days, and roots may sit in waterlogged soil. | Let only part of the excess drain each day, and track the rest. |
| Wet soil just below the roots | Water can creep upward into the root zone. | Add an inflow term for it. |
| Flooded rice paddy | Water stands on the surface by design. | Add a second store for the standing water. |
| Growing roots | Capacity is larger later in the season. | Make capacity a daily list. |
| Changing weather and leaf cover | Demand is not constant. | Make demand a daily list. |
| Mixed soils in one field | One bucket hides the patches that dry first. | Keep one ledger per soil patch. |

Also, plants can be affected **before** the store reaches zero. Our DRY flag marks only an outright shortfall in supply. The next unit examines when a low store starts to cost yield.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build the ledger yourself  
> Capacity is **40 mm**, starting store **3 mm**, demand **4 mm** a day and intake limit **30 mm** a day. Rain over five days is 0, 50, 0, 36 and 0 mm. There is no irrigation.
>
> 1. Write the storage-change equation from memory.
> 2. Write a loop that flags and counts dry days.
> 3. For each day, give the end store.
> 4. For a 2-hectare field, how many cubic metres were lost to runoff and drainage combined?

> [!check]- Answer & Why  
> **1.** $\Delta S = \text{rain} + \text{irrigation} - \text{use} - \text{runoff} - \text{drainage}$
>
> **2.**
>
> 
>
```python
storage = 3
dry_days = 0
for rain in [0, 50, 0, 36, 0]:
    runoff = max(0, rain - 30)
    available = storage + rain - runoff
    use = min(4, available)
    drainage = max(0, available - use - 40)
    storage = available - use - drainage
    if use < 4:
        dry_days = dry_days + 1
        print("DRY", storage)
    else:
        print("ok", storage)
print("Dry days:", dry_days)
```
>
> The count starts **outside** the loop so that it is not reset every day. The store also starts outside, so that it carries forward.
>
> **3.** End stores are **0, 26, 22, 40 and 36 mm**. Only day 1 is dry.
>
> **4.** Runoff is $20 + 6 = 26$ mm and drainage is 8 mm, for 34 mm in total. The volume is $34 \times 10 \times 2 = 680$ m³.
>
> **Ledger check:** $86 - 19 - 26 - 8 = 33$, which matches the rise from 3 to 36 mm.

> [!question] Transfer: test a policy claim  
> A farm office proposes ending irrigation support: "The season brings 600 mm of rain and the crop needs only 450 mm. Growing on rain alone is enough, and using less input automatically means a smaller environmental footprint."
>
> Suppose comparable trials give 5 tonnes per hectare with irrigation and 3 tonnes per hectare on rain alone. The region must produce 3,000 tonnes. Evaluate both parts of the claim.

> [!check]- Answer & Why  
> **"600 mm is enough" is not established.** A season total says nothing about when rain fell, how much ran off or drained, or how much the root zone could carry into a dry spell. Ask for daily rain, soil capacity, intake assumptions and daily demand, then run the ledger.
>
> **"Less input means a smaller footprint" does not follow automatically.**
>
> - With irrigation: $3000 \div 5 = 600$ hectares.
> - Rain alone: $3000 \div 3 = 1000$ hectares.
>
> Rain-only production needs **400 more hectares** for the same food. If that land comes from forest or wetland, habitat and stored carbon are given up.
>
> This does not prove that irrigation is better overall. It uses water and other resources that have their own impacts. Compare the total footprint of each option for the same 3,000 tonnes, and check that the trials differed only in irrigation.

### Retention Anchors

**Decision triggers**

- "Total rainfall exceeds crop need": ask for the daily pattern and run the ledger.
- "This soil got the same rain": ask how much its root zone can hold.
- "Drought caused the price spike": check the water shortfall, the harvest and whether food could reach buyers, then consider competing explanations.

**Invariants**

- Change in store = rain + irrigation − use − runoff − drainage.
- The store stays between 0 and capacity.
- Use never exceeds demand or available water.
- Every millimetre that arrives is used, stored, run off or drained.

**Common error traps**

- Counting all rain as crop water.
- Subtracting full demand from a nearly empty store and getting a negative value.
- Resetting the store inside the loop.
- Treating an empty store as a DRY day even when demand was met.
- Reading a DRY flag as a measured yield loss or a food shortage.
