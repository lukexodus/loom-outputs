## Idle capital: the economics of a fab

### Advance Organizer

A **fab** is a factory that builds chips on wafers, the thin round slices that are later cut into dies. This chapter is about large bets of money. This unit answers one question: **what does each wafer cost once the factory's huge bill is shared across the wafers it really makes?**

You will build on three ideas:

- **Yield ramp:** a new process starts with many defective dies and improves with learning, though not always along a smooth curve.
- **Scanner bottleneck:** the scanner, the machine that prints patterns with light, can limit how many wafers the whole factory finishes.
- **Payback:** it says how fast cash returns, but hides the timing of money and everything that happens after the payback date.

> [!question] Entry Prediction  
> A fab can run 500,000 wafers a year. It carries a $2.6 billion bill each year however many wafers it runs, plus $1,000 of materials for each wafer it does run. Orders fall to half of capacity. What happens to the cost of each wafer?
>
> (a) It stays the same. (b) It rises, but less than doubles. (c) It exactly doubles.

> [!check]- Answer & Why  
> **(b).** The cost goes from $6,200 to $11,400, about 1.84 times as much. The share of the yearly bill doubles, from $5,200 to $10,400, because half as many wafers carry it. The $1,000 of materials per wafer does not change, so the total rises by less than double.

### Concrete-to-Abstract Model

#### Start with a hired coach

A club hires a coach (a bus) for a $600 flat fee, and each rider also pays $2 for museum entry.

| Riders | Share of coach fee | Entry | Cost per rider |
| --- | --- | --- | --- |
| 30 | $20 | $2 | $22 |
| 5 | $120 | $2 | $122 |

The coach, the road and the driver are the same in both rows. Only the number of people sharing the fee changed.

<!-- tapestry-visual:start id=ch08.it03.v1 -->
![A full coach and a busy chip factory show small coin stacks per occupant; a nearly empty coach and an idle factory show tall coin stacks, with the same money bag beside all four.](Attachments/ch08_it03_v1.jpg)
*The bill stays the same; fewer riders or wafers means each one carries more of it.*
<!-- tapestry-visual:end id=ch08.it03.v1 -->

In the picture, the **coach fee** stands for the fab's yearly fixed bill, **riders** stand for wafers, **seats** stand for capacity, and **museum entry** stands for materials used by each wafer.

The analogy breaks in three places. A coach is rented, while a fab buys its machines and spreads that purchase over years. A rider either arrives or does not, while a wafer can arrive with many dead dies. A coach fee ends with the trip, while the fab's bill returns year after year.

#### Idea 1: Depreciation

A bakery buys a $10,000 oven and expects to use it for 5 years. Charging the whole $10,000 to the first year's bread would make that bread look very costly and later bread look free of oven cost. Instead, the bakery charges $2,000 to each year.

**Depreciation** is this spreading of a capital purchase over the years it is used. **Capital** means money spent on long-lasting things such as buildings and machines. In the simplest form, called **straight-line**, every year gets an equal share:

$$
\text{yearly depreciation}=\frac{\text{purchase price}-\text{leftover value at the end}}{\text{years of use}}
$$

For a fab with $10 billion of equipment and buildings, 5 years of use and no leftover value, the charge is $2 billion a year. (One shared life for everything is a simplification. All fab numbers in this unit are invented round figures.)

Depreciation is **not** a yearly payment. The cash left when the equipment was bought. The yearly charge is a bookkeeping way of asking each year's wafers to carry part of it.

#### Idea 2: Capacity utilization

**Capacity** is the most wafers the fab can run in a year when its tools run as planned. The slowest step sets it. Suppose 12 scanners can each do 1,000,000 layer printings a year, and each wafer needs 24. If all other steps have room to spare, capacity is

$$
\frac{12\times 1{,}000{,}000}{24}=500{,}000\text{ wafers a year}
$$

**Capacity utilization** is the fraction of that ability actually used:

$$
\text{utilization}=\frac{\text{wafers actually run}}{\text{capacity}}
$$

Running 250,000 wafers in this fab is 50% utilization.

#### Idea 3: Cost per wafer

**Cost per wafer** is each wafer's share of the yearly fixed bill, plus what that wafer uses up itself.

$$
\text{cost per wafer}=\frac{\text{depreciation}+\text{fixed running cost}}{\text{wafers actually run}}+\text{per-wafer cost}
$$

**Fixed running cost** covers things paid whether the line is busy or not, such as core staff, maintenance contracts and keeping the clean room running. Here it is $600 million a year, so the fixed bill is $2.0 + $0.6 = $2.6 billion. The per-wafer cost is $1,000.

| Utilization | Wafers run | Fixed share | Cost per wafer |
| --- | --- | --- | --- |
| 100% | 500,000 | $5,200 | $6,200 |
| 80% | 400,000 | $6,500 | $7,500 |
| 60% | 300,000 | $8,667 | $9,667 |
| 40% | 200,000 | $13,000 | $14,000 |

Each 20-point drop hurts more than the one before: $1,300, then about $2,170, then about $4,330.

```mermaid
flowchart TD
  C["Capital spent"] -->|"spread over years"| D["Depreciation per year"]
  D --> B["Yearly fixed bill"]
  F["Fixed running cost"] --> B
  B -->|"divided by"| W["Wafers actually run"]
  R["Ramp, demand, downtime"] -->|"limit"| W
  W --> T["Cost per wafer"]
  M["Per-wafer materials"] -->|"added"| T
  T -->|"divided by"| G["Good dies per wafer"]
  Y["Yield"] --> G
  G --> Z["Cost per good die"]
```

**The invariant (the rule that stays true):** the fixed bill does not shrink when the line slows. Fewer wafers means more bill on each one. Yield then decides how many sellable dies share each wafer's cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a slow ramp

The plan for a new fab's year was 80% utilization and 80% die yield. What happened was 40% utilization and 50% yield. Each wafer holds 500 gross dies (dies before removing the bad ones). Assume the full yearly charge applies in this year.

| Step | Plan | Actual | Why this step |
| --- | --- | --- | --- |
| 1. Fixed bill | $2.6 billion | $2.6 billion | The bill does not wait for the ramp. |
| 2. Wafers run | 400,000 | 200,000 | Utilization times 500,000. |
| 3. Cost per wafer | $7,500 | $14,000 | Share the bill, then add $1,000. |
| 4. Good dies per wafer | 400 | 250 | Gross dies times yield. |
| 5. Cost per good die | $18.75 | $56.00 | Wafer cost divided by good dies. |

A good die costs about **three times** the plan. Two harms multiply: each wafer costs more, and each wafer yields fewer sellable dies.

The missing 200,000 wafers were supposed to carry $6,500 each, or $1.3 billion of the fixed bill. That is half the year's bill, now pushed onto the wafers that did run. Running faster next year does not give this year back.

#### Faded practice: weak demand

The fab is past its ramp, but customers order only 300,000 wafers, which is 60% utilization. Each wafer sells for $8,000. The fixed bill is still $2.6 billion and the per-wafer cost $1,000.

> [!question] Complete the last three steps
>
> 1. Given: the fixed bill is $2.6 billion.
> 2. Given: utilization is 60%.
> 3. What is the cost per wafer?
> 4. What is the year's profit or loss on the books?
> 5. How many wafers must be sold for the books to break even, and what utilization is that?

> [!check]- Answer & Why  
> **3.** $2.6 billion / 300,000 = $8,667, plus $1,000, gives **$9,667**.
>
> **4.** ($8,000 − $9,667) × 300,000 = **a loss of $500 million**. The price is below the cost per wafer.
>
> **5.** Each sale contributes $8,000 − $1,000 = $7,000 toward the fixed bill. $2.6 billion / $7,000 ≈ **371,429 wafers**, or about **74%** utilization.
>
> **Why keep running at a loss?** If the fixed bill continues even when the line stops, each wafer sold still pays $7,000 of it. Stopping would make the loss larger.
>
> **Cash is a different picture.** Sales bring in $2.4 billion, and cash running costs are $0.6 + $0.3 = $0.9 billion. Yearly net cash flow is **+$1.5 billion**, even though the books show a loss, because the $2 billion of depreciation is not paid out this year. But $10 billion / $1.5 billion is about 6.7 years of payback, longer than the 5-year equipment life assumed here.

#### Repair 1: "A fab's cost per wafer is fixed by its technology"

Keep the technology identical and watch the cost move:

| Same fab, same process | Cost per wafer |
| --- | --- |
| New equipment, 50% utilization | $11,400 |
| New equipment, 100% utilization | $6,200 |
| Equipment fully depreciated, 100% utilization | $2,200 |

The last row drops the $2 billion charge and assumes running costs stay the same (old tools may in fact cost more to maintain). Technology affects the size of the bill. Volume and equipment age also decide what each wafer carries.

#### Repair 2: "Announced capacity equals wafers that will be sold"

An announcement of "500,000 wafers a year" describes what the fab is meant to be **able** to do, often after a full build-out. Wafers sold can be held down by the smallest of several limits:

| What goes wrong | What it limits |
| --- | --- |
| Customers order less | Wafers worth running |
| Yield ramp is slow | Wafers started, and good dies on each |
| A noisy sensor raises false alarms and stops a scanner | Wafers the bottleneck can pass |
| Chiplet packaging (joining several small dies into one product) is full | Wafers that can become finished products |

For example, if packaging can absorb only 350,000 wafers' worth of dies, a fab with 500,000 of capacity and plenty of orders still sits at 70%.

#### Three pitches that can hide this cost

- **"The smaller nanometer label means cheaper chips."** A node name is a product label. If a newer wafer costs 1.5 times as much and holds 1.4 times as many transistors, each transistor costs about 7% **more**. The label alone does not establish higher speed either.
- **"Full automation always beats people in the loop."** Automation adds capital, so it adds depreciation. A line that stands idle, or cannot handle a new product, still carries that charge.
- **"Our digital twin removes ramp risk."** A twin (a live-updated computer model) may help find problems sooner. It cannot repair a missing physical cause in its model, and the yearly bill arrives whether its forecast is right or wrong.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A fab's equipment and material prices are exactly as planned, but its ramp is late. In two or three sentences, explain why its cost per good die is higher than planned.

> [!check]- Answer & Why  
> The yearly fixed bill is unchanged but shared across fewer wafers, so each wafer costs more. If yield is also below plan, that costlier wafer is divided among fewer good dies. A complete answer names both links: **wafers run** raises or lowers cost per wafer, and **yield** turns that into cost per good die.

> [!question] Apply it to a new case  
> A pitch says: "Our fully automated chiplet assembly line cuts cost per package." Both options can make 10 million packages a year, and equipment lasts 5 years with no leftover value.
>
|  | Flexible cell with people | Fully automated line |
| --- | --- | --- |
| Equipment price | $20 million | $100 million |
| Other fixed cost per year | $6 million | $2 million |
| Cost per package | $3 | $1 |
>
> Compare cost per package at 90% and at 30% utilization. Where do the two tie, and what does the pitch silently assume?

> [!check]- Answer & Why  
> **Yearly fixed bills:** flexible is $4 + $6 = $10 million. Automated is $20 + $2 = $22 million.
>
| Utilization | Packages | Flexible | Automated |
| --- | --- | --- | --- |
| 90% | 9 million | $4.11 | $3.44 |
| 30% | 3 million | $6.33 | $8.33 |
>
> **Tie:** with $q$ in millions of packages, $10+3q=22+q$, so $q=6$, which is **60% utilization**.
>
> **Silent assumption:** demand keeps the line above 60%. Automation lowers the cost per package but raises the fixed bill. It also assumes the product stays suited to the line. A new chiplet design that forces long changeovers or new equipment would weaken the case, and the table above does not count that cost.

### Retention Anchors

**Core primitives**

- **Depreciation:** capital spread over years of use. It is a charge on the books, not a new cash payment.
- **Capacity utilization:** wafers actually run divided by capacity.
- **Cost per wafer:** fixed bill divided by wafers run, plus per-wafer cost.

**Causal edges**

- Slow ramp, weak demand or downtime → fewer wafers → more fixed cost on each.
- Lower yield → fewer good dies per wafer → higher cost per good die.
- More automation capital → higher fixed bill → more volume needed to justify it.

**Boundary conditions**

- Straight-line depreciation ignores the discount rate, the cost of having money tied up.
- In a net present value calculation, count the capital when it is spent. Do not subtract depreciation as a second cash cost. (Tax effects are left out here.)
- When depreciation ends, the cost on the books falls even though the technology is unchanged.
- Treating 100% utilization as reachable is a simplification. Queues of unfinished wafers tend to grow sharply as a line approaches full load.
