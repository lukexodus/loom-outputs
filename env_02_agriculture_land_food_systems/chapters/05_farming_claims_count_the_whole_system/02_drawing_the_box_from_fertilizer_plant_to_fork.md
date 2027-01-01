## Drawing the box: from fertilizer plant to fork

### Advance Organizer

**Goal.** You will total a food's emissions step by step in a short script, then show how the winner of a comparison can change when you change what gets counted.

**What you already have**

- **Stepping through code:** a loop can visit a list one item at a time and keep a running total.
- **Fertilizer's energy bill:** synthetic ammonia uses fossil gas as both raw material and heat, so emissions start before any seed is planted.
- **Four exits:** field nitrogen can leach, drift off as ammonia, run off, or leave as gas, including nitrous oxide.
- **Green claims:** check the metric (what is measured), the denominator (per what) and the comparison baseline (instead of what).

**When to use this.** Use it whenever someone says a food, farm practice or subsidy is "lower emission". In 2021–22, soaring gas prices led several European ammonia plants to cut output and helped push fertilizer prices up sharply. A loaf of bread depends on that gas long before it reaches a truck or a bag.

> [!question] Entry Prediction  
> A baker says: "Loaf B has a short delivery route and a thin bag. Its packaging and transport emissions are two-thirds lower than Loaf A's." Suppose that is true.
>
> 1. Which part of a loaf's journey do you think releases the most?
> 2. Is Loaf B's *total* therefore about two-thirds lower?

> [!check]- Answer & Why
>
> 1. In the example below, the oven is the largest single step, and fertilizer plus field together are larger still. Packaging plus transport is only about 17% of Loaf A.
> 2. No. Cutting two-thirds of a 17% slice lowers the whole by only about 12%, if nothing else changes. In Loaf B, other things do change.
>
> It is tempting to think packaging and transport dominate because bags and trucks are what we see. Gas burned at a fertilizer plant and nitrous oxide leaving a field are invisible to the shopper.

### Conceptual Why + Worked Example

#### Three ideas you need

**Life-cycle stages** are the steps a product passes through: making the inputs, farming, processing, packaging, transport, selling, home use and disposal.

A **system boundary** is the line around what you count. Picture drawing a box around some of the stages. Anything outside the box counts as zero in your answer, even though it still happens.

**Emissions** are gases released into the air. A **greenhouse gas** is one that traps heat. Different gases trap different amounts, so we convert them to one unit, **CO2-equivalent** (CO2e): the amount of carbon dioxide (CO2) that would cause the same warming over a chosen period.

It works like converting currencies. Over 100 years, 1 kg of nitrous oxide (N2O) is counted as about 273 kg of CO2. For 0.0005 kg of N2O:

$$
0.0005\ \text{kg N}_2\text{O} \times 273\ \frac{\text{kg CO}_2\text{e}}{\text{kg N}_2\text{O}} = 0.1365\ \text{kg CO}_2\text{e}
$$

The N2O units cancel. A tiny mass of gas becomes a large entry.

```mermaid
flowchart LR
  subgraph FULL["Box 3: plant to fork"]
    direction LR
    subgraph FARM["Box 2: up to where grain leaves the farm"]
      P["Fertilizer plant<br/>CO2 from gas"] --> F["Farm field<br/>N2O and fuel CO2"]
    end
    F --> M["Mill"]
    M --> O["Bakery oven"]
    subgraph PT["Box 1: bag and truck"]
      K["Packaging"] --> T["Transport, all trips"]
    end
    O --> K
    T --> S["Shop"]
    S --> H["Home"]
  end
  H --> E["Bread eaten"]
  H --> W["Bread thrown away"]
```

#### The data

These are **invented teaching numbers**, per 1 kg of bread bought.

| Stage | Loaf A: CO2 (kg) | Loaf B: CO2 (kg) | N2O, both (kg) | Why A and B differ |
| --- | --- | --- | --- | --- |
| Fertilizer plant | 0.12 | 0.12 | 0 | same |
| Farm field | 0.05 | 0.05 | 0.0005 | same |
| Mill | 0.05 | 0.05 | 0 | same |
| Bakery oven | 0.22 | 0.34 | 0 | B uses a small, half-empty oven |
| Packaging | 0.07 | 0.03 | 0 | B has a thinner bag |
| Transport | 0.08 | 0.02 | 0 | B travels less |
| Shop | 0.04 | 0.04 | 0 | same |
| Home | 0.10 | 0.10 | 0 | same |

#### The method, and why each step is there

1. **List every stage**, so nothing is left out by accident.
2. **Convert each stage to CO2e**, so different gases can be added.
3. **Mark each stage 1 (inside the box) or 0 (outside).** Multiplying by 0 removes a stage without deleting its data.
4. **Total each box** for both options.
5. **Change the box or denominator** and see whether the winner changes.

#### The script

```python
stages = ["fertilizer plant", "farm field", "mill", "bakery oven",
          "packaging", "transport", "shop", "home"]   # order of the numbers
co2_a = [0.12, 0.05, 0.05, 0.22, 0.07, 0.08, 0.04, 0.10]
co2_b = [0.12, 0.05, 0.05, 0.34, 0.03, 0.02, 0.04, 0.10]
n2o   = [0, 0.0005, 0, 0, 0, 0, 0, 0]
n2o_factor = 273                       # turns kg N2O into kg CO2e

box_names = ["bag and truck", "to farm gate", "plant to fork"]
boxes = [[0, 0, 0, 0, 1, 1, 0, 0],     # 1 = counted, 0 = left out
         [1, 1, 0, 0, 0, 0, 0, 0],
         [1, 1, 1, 1, 1, 1, 1, 1]]

for b in range(3):                     # visit each box
    total_a = 0                        # restart the totals for a new box
    total_b = 0
    for i in range(8):                 # visit each stage
        stage_a = co2_a[i] + n2o[i] * n2o_factor
        stage_b = co2_b[i] + n2o[i] * n2o_factor
        total_a = total_a + stage_a * boxes[b][i]
        total_b = total_b + stage_b * boxes[b][i]
    print(box_names[b], round(total_a, 2), round(total_b, 2))   # 2 decimals

# totals still hold the last box; divide by the share actually eaten
print("per kg eaten", round(total_a / 0.8, 2), round(total_b / 0.7, 2))
```

"Farm gate" means the point where the crop leaves the farm.

#### Reading the output

| What is counted | A | B | Verdict |
| --- | --- | --- | --- |
| Bag and truck | 0.15 | 0.05 | B is far lower |
| Up to the farm gate | 0.31 | 0.31 | Tie |
| Plant to fork, per kg bought | 0.87 | 0.89 | Nearly equal, A slightly lower |
| Plant to fork, per kg eaten | 1.08 | 1.27 | A is lower |

The last row assumes 20% of Loaf A is thrown away and 30% of Loaf B, because B's thin bag lets it go stale sooner. If only 0.8 of each kilogram is eaten, the whole kilogram's emissions must be shared over 0.8 kg. Food bought is not the same as food eaten.

So packaging can *lower* a total by preventing waste. The claim about bag and truck was true, but it does not show that Loaf B is better.

**How sturdy is the last verdict?** B would tie with A if about 82% of it were eaten ($0.8865 \div x = 1.083$, so $x \approx 0.82$). The verdict therefore depends on the waste figure, which you should ask to see.

#### Where the big entries usually are

Bread has a large oven entry. Across foods more widely, especially high-emission ones such as beef, most emissions usually come from farming and land-use change. Transport is often under a tenth. There are exceptions, so total the stages before deciding which one matters.

### Faded Example

A seller says: "Our wheat uses less fertilizer, so its climate footprint is lower." Buyers need 600 tonnes a year either way. The numbers are again invented.

|  | Higher rate (H) | Lower rate (L) |
| --- | --- | --- |
| Yield (t/ha) | 8 | 6 |
| Fertilizer plant + field (t CO2e per ha per year) | 3.0 | 2.0 |

Any extra land comes from ploughing up grassland. This releases 100 t CO2e per hectare once, which we spread over 20 years.

**Step 1, done for you.** Box: one hectare of field. L emits 2.0 against 3.0, which is 33% lower. L wins.

> [!question] Your turn: Steps 2 to 6  
> 2. Find emissions **per tonne** for H and L. Who wins?  
> 3. Find the area each needs for 600 t, and each total **without** land clearing.  
> 4. Add land clearing. Who wins now?  
> 5. Fill the two blanks in the script.  
> 6. At what yearly clearing figure per hectare would H and L tie?
>
> 
>
```python
yield_t = [8, 6]                  # H, then L
field_per_ha = [3.0, 2.0]
demand_t = 600
clearing = 100 / 20               # t CO2e per ha per year
land_in_box = 1                   # 1 = count clearing, 0 = leave it out
base_area = demand_t / yield_t[0] # land used under H

for p in range(2):
    area = ________
    extra_area = area - base_area
    total = ________
    print(area, total)
```

> [!check]- Answer & Why  
> **Step 2.** H: $3.0 \div 8 = 0.375$. L: $2.0 \div 6 = 0.333$ t CO2e per tonne. L still wins, by about 11%. The gap shrank because L also harvests less from each hectare.
>
> **Step 3.** H needs $600 \div 8 = 75$ ha and emits $75 \times 3.0 = 225$ t. L needs $600 \div 6 = 100$ ha and emits $100 \times 2.0 = 200$ t. L wins.
>
> **Step 4.** L needs 25 extra hectares: $25 \times 5 = 125$ t. Its total is $325$ t against H's $225$ t, so **H wins**. L's total is about 44% higher.
>
> **Step 5.**
>
> 
>
```python
    area = demand_t / yield_t[p]
    total = area * field_per_ha[p] + extra_area * clearing * land_in_box
```
>
> **Step 6.** $200 + 25x = 225$, so $x = 1$ t CO2e per ha per year. Above 1, H is lower; below 1, L is lower.
>
> **Why it flips.** Demand stayed fixed, so the missing harvest had to be grown somewhere. A one-field box hides that. This does not show that more fertilizer is always better: the answer depends on the yields, where the extra crop comes from and the emissions of each.

### Boundary Conditions & Failure Modes

| Where the method can mislead | What goes wrong | What to do |
| --- | --- | --- |
| Options get different boxes | One looks cleaner only because less of it was counted | Use the same stages, gases and denominator for both |
| The box is chosen after seeing results | The preferred option is made to win | Choose the box to fit the decision, then show other boxes too |
| A transport trip is entered twice | Double counting inflates the total | Record what each figure already includes |
| A gap is tiny | Measurement error could reverse it | Call it too close to separate |
| The time period for CO2e changes | Methane, another greenhouse gas, counts about 27 over 100 years but about 80 over 20 | State the period |
| Nitrogen leaves the field by other exits | Some escaped ammonia and leached nitrogen later becomes N2O elsewhere | Say whether that downstream N2O is counted |
| CO2e is treated as the whole environmental verdict | Water use, water pollution and lost habitat are missed | Report those with their own measures |

**A note on transport figures.** One widely cited global analysis (Poore and Nemecek, 2018) puts transport at roughly 6% of food emissions. A 2022 study (Li and colleagues) put it near 19%, partly by also counting trips that carry inputs such as fertilizer and machinery. Check what a "transport share" includes before comparing two of them.

**About "local".** A shorter route changes the transport entry. It does not, by itself, tell you the total. The next unit tests when distance matters.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: the rice claim  
> A supplier says: "We halved packaging and transport, so we halved our rice's footprint." These are invented figures per 1 kg of rice bought.
>
| Stage | CO2 (kg) | Methane (kg) | N2O (kg) |
| --- | --- | --- | --- |
| Fertilizer plant | 0.20 | 0 | 0 |
| Flooded field | 0.10 | 0.08 | 0.0005 |
| Mill | 0.10 | 0 | 0 |
| Packaging | 0.10 | 0 | 0 |
| Transport | 0.12 | 0 | 0 |
| Cooking | 0.60 | 0 | 0 |
>
> Methane is released by microbes in flooded rice fields. Use 27 for methane and 273 for N2O. A quarter of the rice is thrown away.
>
> Write a script that totals before and after for two boxes: packaging plus transport, and all stages. Then give the per-kg-eaten totals and judge the claim.

> [!check]- Answer & Why
>
> 
>
```python
co2 = [0.20, 0.10, 0.10, 0.10, 0.12, 0.60]
ch4 = [0, 0.08, 0, 0, 0, 0]                 # methane
n2o = [0, 0.0005, 0, 0, 0, 0]
change = [1, 1, 1, 0.5, 0.5, 1]             # halve two stages
boxes = [[0, 0, 0, 1, 1, 0],
         [1, 1, 1, 1, 1, 1]]

for b in range(2):
    before = 0
    after = 0
    for i in range(6):
        stage = co2[i] + ch4[i] * 27 + n2o[i] * 273
        before = before + stage * boxes[b][i]
        after = after + stage * change[i] * boxes[b][i]
    print(round(before, 2), round(after, 2))

print(round(before / 0.75, 2), round(after / 0.75, 2))
```
>
| Box | Before | After |
| --- | --- | --- |
| Packaging + transport | 0.22 | 0.11 |
| All stages, per kg bought | 3.52 | 3.41 |
| All stages, per kg eaten | 4.69 | 4.54 |
>
> The claim is true only inside the narrow box. The full total falls by about 3%, assuming waste stays the same. The field supplies about 2.40 of the 3.52, mostly from methane. A change to packaging and transport leaves that entry untouched.

> [!question] 2. Transfer: a crop-fuel subsidy  
> A government plans to pay for fuel made from a food crop. Officials say it emits 60% less than petrol. The amount of petrol replaced causes 100 kg CO2e, counted from oil well to exhaust. For the crop fuel:
>
> - Refinery and delivery: 40 kg
> - Fertilizer plant and farm field: 35 kg
> - Land cleared elsewhere to replace the food diverted to fuel: 50 kg per year, already spread over time
>
> Exhaust CO2 is entered as zero, on the grounds that the growing crop took that carbon from the air.
>
> What box gives "60% less"? Redraw it twice. What land figure would produce a tie, and what would you ask before deciding?

> [!check]- Answer & Why
>
| Box | Crop fuel (kg) | Against petrol's 100 |
| --- | --- | --- |
| Refinery and delivery only | 40 | 60% lower |
| Add fertilizer plant and field | 75 | 25% lower |
| Add replacement land | 125 | 25% higher |
>
> The 60% figure leaves out farming and displaced production, while petrol is counted from its source. The boxes do not match.
>
> A tie needs $75 + x = 100$, so $x = 25$ kg.
>
> Ask where the replacement food would really be grown, what land it would take, how the 50 kg was estimated and over how many years. If the land figure could plausibly fall on either side of 25, the sign of the saving is not settled. The subsidy also adds a buyer for the crop, so its effect on food prices needs checking separately: a CO2e total does not measure that.

### Retention Anchors

**Decision triggers**

- "Lower emissions" → ask: *which stages, which gases, per what, compared with what?*
- "Per hectare" → check yield and the total for the same amount of food.
- A claim about one stage → find that stage's share of the whole.
- "Less packaging" or "less input" → ask what else changes, such as waste, yield or land.

**Invariants**

- Each option in a comparison gets the same kind of box.
- CO2e for a gas = mass of gas × its factor for a stated time period.
- If nothing else changes, improving one stage cannot save more than that stage emits.
- Leaving a stage out of the box does not stop its emissions.

**Common error traps**

- Assuming the most visible stages, bags and trucks, are the largest.
- Reporting a percentage from a small box as though it applied to the whole food.
- Adding kilograms of different gases without converting them.
- Forgetting to restart the running total before the next box.
- Treating food bought as food eaten.
