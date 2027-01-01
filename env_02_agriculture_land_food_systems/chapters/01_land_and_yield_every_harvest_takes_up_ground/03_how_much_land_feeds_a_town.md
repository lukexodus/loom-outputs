## How much land feeds a town?

### Advance Organizer

In 2008 the world price of rice more than doubled within months. A town that buys its staple food from outside may then ask: **could our own fields feed us?** Answering it takes one division.

**Goal.** Estimate the food a population needs, turn it into hectares of farmland, and show how that figure moves when yield or population changes.

**What you already have**

| Idea | Refresher |
| --- | --- |
| Harvest measures | A harvest can be counted in tonnes (t), food energy or protein. |
| Stepping a stock through time | A loop applies an update rule once per time step. |
| More field or more per field | Extra harvest can come from more hectares or from more tonnes on each hectare. |
| Rearranging | If $P = Y \times A$, dividing both sides by $Y$ gives $A = P \div Y$. |

**When the procedure applies:** you know, or can assume, how many people there are, how much each needs, and what a hectare yields.

> [!question] Entry Prediction  
> A town needs 10,000 t of grain a year. Its fields yield 4 t per hectare per year. The yield then halves to 2 t.
>
> How much more land does the town need to grow the same grain: a little more, 50% more, or something else? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **100% more: twice the land.** At 4 t/ha the town needs $10{,}000 \div 4 = 2{,}500$ ha. At 2 t/ha it needs $10{,}000 \div 2 = 5{,}000$ ha.
>
> Each hectare now supplies half as much, so it takes two hectares to do the work of one. "A little more land" treats the loss as a small top-up, but the shortfall applies to **every** hectare.

---

### Conceptual Why + Worked Example

#### Step A: Demand comes from people

**Food demand** here means the tonnes of food a population needs in a year. (In market talk, "demand" can also mean how much buyers will purchase at a given price. That is not the meaning here.)

$$
D = \text{population} \times \text{need per person}
$$

The units check the setup:

$$
\text{people} \times \frac{\text{t}}{\text{person} \times \text{year}} = \frac{\text{t}}{\text{year}}
$$

#### Step B: Land comes from demand and yield

You know that production = yield × area. To feed the town, production must equal demand:

$$
D = Y \times A \quad\Longrightarrow\quad A = \frac{D}{Y}
$$

$A$ is the **land requirement**: the hectares needed to grow the amount demanded. $Y$ is the yield in tonnes per hectare per year.

```mermaid
flowchart LR
    P["Population (people)"] -->|"more people, more demand"| D["Food demand (t per year)"]
    N["Need per person (t per year)"] --> D
    D -->|"more demand, more land"| A["Land needed (ha) = demand ÷ yield"]
    Y["Yield (t per ha per year)"] -->|"more yield, LESS land"| A
```

Population sits on the top of the division and yield sits on the bottom. That is why they behave differently.

#### Worked example by hand

A town has 50,000 people. Assume each needs 0.2 t of harvested grain a year (an illustrative figure).

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Demand | $50{,}000 \times 0.2 = 10{,}000$ t/year | Size the need before thinking about fields. |
| 2. Land | $10{,}000 \div 4 = 2{,}500$ ha | Count how many 4-tonne shares fit into the need. |
| 3. Unit check | $\text{t/year} \div \text{t/(ha} \times \text{year)} = \text{ha}$ | Tonnes and years cancel, leaving area. |
| 4. Change yield | $10{,}000 \div 2 = 5{,}000$ ha | Hold demand fixed so only yield moves. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 160" width="100%" role="img">  
<title>(svg_diagram) Same harvest: half the yield needs twice the area</title>  
<text x="210" y="18" text-anchor="middle" font-size="13" fill="currentColor">(svg_diagram) Same 10,000 t per year, areas to scale</text>  
<rect x="30" y="35" width="100" height="85" fill="`#6b9e4b`" fill-opacity="0.5" stroke="currentColor" />  
<rect x="180" y="35" width="200" height="85" fill="`#c99a3a`" fill-opacity="0.5" stroke="currentColor" />  
<line x1="280" y1="35" x2="280" y2="120" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="80" y="142" text-anchor="middle" font-size="12" fill="currentColor">4 t/ha: 2,500 ha</text>  
<text x="280" y="142" text-anchor="middle" font-size="12" fill="currentColor">2 t/ha: 5,000 ha</text>  
</svg>

#### Sensitivity to yield

**Sensitivity** means how strongly a result moves when one input moves. Keep demand at 10,000 t and vary only yield, using 4 t/ha as the baseline:

| Yield (t/ha) | Land (ha) | Change in land |
| --- | --- | --- |
| 6 | 1,667 | −33% |
| 5 | 2,000 | −20% |
| 4 | 2,500 | baseline |
| 3 | 3,333 | +33% |
| 2 | 5,000 | +100% |
| 1 | 10,000 | +300% |

Each further tonne of yield lost costs more hectares than the one before: 833, then 1,667, then 5,000. Gains save less and less: going from 4 to 5 saves 500 ha, while going from 5 to 6 saves 333 ha.

For any change in demand and yield together:

$$
\frac{A_{\text{new}}}{A_{\text{old}}} = \frac{D_{\text{new}}}{D_{\text{old}}} \times \frac{Y_{\text{old}}}{Y_{\text{new}}}
$$

Population 20% higher with the same need per person raises land by 20%. Yield 20% lower raises land by **25%**, because $1 \div 0.8 = 1.25$.

#### Worked example in code

Now let population grow 2% a year while yield varies. Population is the stock carried from one year to the next. Demand and land are recalculated from it each time.

```python
people = 50000
need_per_person = 0.2               # tonnes per person per year
growth = 0.02                       # 2% more people each year
yields = [4.0, 4.0, 3.0, 4.0, 2.0]  # t per ha, one entry per year

year = 1
for crop_yield in yields:
    demand = people * need_per_person      # need first
    land = demand / crop_yield             # then hectares
    print(year, round(people), round(demand), round(land))
    people = people * (1 + growth)         # update the stock for next year
    year = year + 1
```

Output (year, people, tonnes, hectares):

```
1 50000 10000 2500
2 51000 10200 2550
3 52020 10404 3468
4 53060 10612 2653
5 54122 10824 5412
```

**Read the causes.** Year 2 adds 50 ha through population growth alone. Year 3 jumps by 918 ha, mostly because yield fell. Year 4 drops back when yield recovers, but stays above year 2 because there are more people.

---

### Faded Example

A town of 80,000 people needs 0.15 t of grain per person per year. The usual yield is 3 t/ha. In a poor year, yield is one quarter lower.

> [!question] Fill the six blanks, then predict the printed line
>
> 
>
```python
people = 80000
need_per_person = 0.15
usual_yield = 3.0

demand = ______
usual_land = ______
poor_yield = usual_yield * ______
poor_land = ______
change = (poor_land - usual_land) / ______ * 100

print(round(usual_land), round(poor_land), round(change))
```
>
> Then answer: if population also rises by 10% in the poor year, is the total increase in land 25% + 10% = 35%?

> [!check]- Answer & Why
>
| Blank | Code | Why |
| --- | --- | --- |
| 1 | `people * need_per_person` | Demand is 12,000 t. |
| 2 | `demand / usual_yield` | Land is 4,000 ha. |
| 3 | `0.75` | "A quarter lower" leaves three quarters. |
| 4 | `demand / poor_yield` | 12,000 ÷ 2.25 = 5,333 ha. |
| 5 | `usual_land` | Percentage change is measured against the baseline. |
>
> The sixth blank is the `0.75` calculation's result, `poor_yield`, which you do not type: there are only **five** typed blanks. Count them in the listing before trusting a stated number.
>
> Printed line: `4000 5333 33`.
>
> **Total with 10% more people: about 47%, not 35%.** $1.10 \div 0.75 = 1.467$, or 5,867 ha. A 25% yield loss raises land by 33%, and the two effects multiply.

---

### Boundary Conditions & Failure Modes

$A = D \div Y$ is a first estimate. Check these before acting on it.

| Where it breaks | What goes wrong | Repair |
| --- | --- | --- |
| Two harvests a year | Using one harvest's yield overstates the field area. | Add the harvests: 4 + 4 = 8 t per ha per year. |
| Not all grain reaches people | Spoilage, processing and seed saved for planting reduce what is eaten. | If only 0.8 reaches people, grow $D \div 0.8$. |
| New fields are poorer | The average yield overstates what added hectares give. | Use a separate, lower yield for the new area. |
| Yield near zero | Required land grows without limit; at zero the division is undefined. | Treat it as crop failure and find another supply. |
| Tonnes are not a whole diet | Enough grain can still leave too little protein. | Check food energy and protein separately. |
| Needed is not available | The formula does not know how much farmland exists. | Compare $A$ with the actual hectares. |

#### Enough land does not mean fed people

The 2008 rice price spike did not come mainly from a failed world harvest. Export restrictions and rushed buying drove much of it. A town can produce or find enough tonnes on paper while people still cannot get or afford them. Land arithmetic answers **"can it be grown?"**, not **"will it reach buyers at a price they can pay?"**

#### "It uses less, so it takes less"

Suppose a method uses less fertiliser per hectare but yields 25% less. For the same demand it needs **33% more hectares**. Saving an input on each hectare does not show that less is used or occupied overall. This calculation settles only the land question.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A town has 30,000 people, each needing 0.18 t of grain a year. It has 1,500 ha of farmland, currently yielding 4.5 t/ha. A proposed lower-fertiliser method would yield 3.6 t/ha in this setting.
>
> 1. How much land is needed now, and with the new method?
> 2. What is the percentage change in land needed?
> 3. If population then grows 15%, does each method still fit?

> [!check]- Answer & Why
>
> 1. Demand is $30{,}000 \times 0.18 = 5{,}400$ t. Now: $5{,}400 \div 4.5 = 1{,}200$ ha. New method: $5{,}400 \div 3.6 = 1{,}500$ ha.
> 2. **+25%**, although yield fell by only 20%. The lost output must be replaced by hectares that are also lower-yielding.
> 3. Demand becomes 6,210 t. At 4.5 t/ha the town needs 1,380 ha, which **fits**. At 3.6 t/ha it needs 1,725 ha, **225 ha short**.
>
> The new method fits today with no spare land. Any growth or poor year creates a gap, even though the method may have other merits this calculation does not measure.

> [!question] Transfer: test a subsidy claim  
> A government says: "Our seed subsidy will raise yields by 15%, so we can feed 20% more people on the same farmland."
>
> Assume need per person is unchanged and the farmland is fully used. Is the claim consistent? What yield rise would it require?

> [!check]- Answer & Why  
> **No.** Land needed becomes $1.20 \div 1.15 = 1.043$ times the old area, about **4.3% more** than exists.
>
> Holding area fixed, yield must rise in the same proportion as demand: **at least 20%**.
>
> Even a 20% claim needs support. Check that the rise is measured against a clear baseline, that other changes (such as better weather) do not explain it, and that the extra grain reaches people.

---

### Retention Anchors

**Decision triggers**

- "Can we feed these people?" → find demand, then divide by yield, then compare with available land.
- "Yield falls by some percentage" → divide by the remaining fraction.
- "Same land, more people" → the required yield rises in proportion to demand.

**Invariants**

- $D = \text{population} \times \text{need per person}$
- $A = D \div Y$
- At fixed yield, land moves in proportion to demand.
- At fixed demand, halving yield doubles land.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Yield down 20%, land up 20%." | Land is up 25%. |
| Adding the percentage effects of population and yield | Multiply the ratios. |
| Dividing yield by demand | Check that the units leave hectares. |
| Mixing per-harvest yield with per-year demand | Put both on a yearly basis. |
| "Enough hectares, so no one goes hungry." | Also check distribution and price. |
