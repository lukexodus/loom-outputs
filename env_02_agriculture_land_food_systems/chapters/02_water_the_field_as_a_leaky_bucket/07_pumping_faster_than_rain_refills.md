## Pumping faster than rain refills

### Advance Organizer

This chapter treats a field as a leaky bucket. The last unit, *Flood or drip*, followed each litre after it reached the field: some is used by the crop, some evaporates, and some seeps back down. This unit asks where pumped water **comes from**, and what happens when a farmer takes it faster than nature puts it back.

It uses the bank-account idea from *The field as a bank account*: a **stock** is an amount held, a **flow** adds to it or drains it, and **change = in − out**.

> [!question] Entry Prediction  
> A farmer pumps from a well where the water sits 20 m below the ground. She pumps the same amount every year, the rains are normal, and each rainy season the water in her well visibly rises.
>
> Predict: in 10 years, will the water be higher, about the same, or lower? Will her pumping bill change? Write down your answer and your reason.

> [!check]- Answer & Why  
> **It depends on the yearly balance, not on whether the water rises after rain.** If she takes out more than goes back in over a whole year, the water ends each year lower than the year before. It can rise every rainy season and still fall over the decade. Her bill then rises too, because each litre has to be lifted farther.

### Intuition to Formalism (Concreteness Fading)

#### The concrete picture

Dig deep enough in many places and you reach ground where every gap between the grains is full of water. A layer of sand, gravel or cracked rock that holds water and lets it flow into a well is an **aquifer**. The top of the water-filled part is the **water table**. "The water table fell" means you now have to go deeper to reach water.

Two flows change it:

- **Recharge** is water that reaches the aquifer from above. It includes the part of rain that drains below the roots, and the **return flow** from irrigation that seeps back down.
- **Pumping** is water lifted out through wells.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Cross-section of a falling water table (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Cross-section of a falling water table (svg_diagram)</title>  
<rect x="20" y="110" width="600" height="150" fill="`#3b82f6`" fill-opacity="0.12" />  
<rect x="20" y="260" width="600" height="40" fill="`#3b82f6`" fill-opacity="0.38" />  
<line x1="20" y1="60" x2="620" y2="60" stroke="currentColor" stroke-width="3" />  
<text x="24" y="52" fill="currentColor">Ground surface</text>  
<line x1="20" y1="110" x2="620" y2="110" stroke="`#3b82f6`" stroke-width="2" stroke-dasharray="8 5" />  
<line x1="20" y1="160" x2="620" y2="160" stroke="`#3b82f6`" stroke-width="2" stroke-dasharray="8 5" />  
<line x1="20" y1="260" x2="620" y2="260" stroke="`#3b82f6`" stroke-width="3" />  
<text x="430" y="104" fill="currentColor">Year 0: water at 20 m</text>  
<text x="430" y="154" fill="currentColor">Year 10: water at 40 m</text>  
<text x="430" y="254" fill="currentColor">Year 30: water at 80 m</text>  
<line x1="20" y1="300" x2="620" y2="300" stroke="currentColor" stroke-width="5" />  
<text x="24" y="320" fill="currentColor">Solid rock: aquifer ends (96 m)</text>  
<rect x="312" y="40" width="14" height="255" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="319" y1="36" x2="319" y2="12" stroke="currentColor" stroke-width="3" />  
<path d="M312 20 L319 8 L326 20 Z" fill="currentColor" />  
<text x="336" y="24" fill="currentColor">Pumping: water out</text>  
<line x1="100" y1="68" x2="100" y2="100" stroke="currentColor" stroke-width="3" />  
<path d="M93 95 L100 108 L107 95 Z" fill="currentColor" />  
<text x="114" y="88" fill="currentColor">Recharge: water in</text>  
<line x1="270" y1="64" x2="270" y2="256" stroke="currentColor" stroke-width="1.5" />  
<path d="M265 74 L270 62 L275 74 Z" fill="currentColor" />  
<path d="M265 246 L270 258 L275 246 Z" fill="currentColor" />  
<text x="130" y="215" fill="currentColor">Lift at year 30</text>  
</svg>

#### Putting numbers on it

The numbers below are invented to make the arithmetic clear. Each year, per hectare, as water depth:

| Flow | Amount |
| --- | --- |
| Pumped out | 500 mm |
| Irrigation water seeping back | 100 mm |
| Rain reaching the aquifer | 100 mm |
| **Net loss** (500 − 100 − 100) | **300 mm = 0.3 m** |

An aquifer is not an open tank. It is mostly solid grains. Suppose 1 m of this water-filled sand releases only 0.15 m of water when drained. Call that **drainable share** $s = 0.15$. Removing a little water therefore empties a lot of sand:

$$
\text{fall in water table} = \frac{0.3 \text{ m of water}}{0.15} = 2 \text{ m per year}
$$

#### What the farmer pays

Lifting water takes energy. Twice the water takes twice the energy, and so does twice the height. With a typical-sized loss inside the pump, assume each cubic metre (m³) raised by 1 m uses about 0.005 kilowatt-hours (kWh, the unit on an electricity bill). Electricity costs $0.10 per kWh.

**Worked example, one step at a time:**

1. **Find the volume, because energy depends on how much you lift.** 0.5 m × 10,000 m² = 5,000 m³ per hectare.
2. **Find the cost of each metre of depth.** 5,000 × 0.005 × $0.10 = $2.50 per metre, per hectare, per year.
3. **Multiply by depth.** At 20 m the bill is $50. At 40 m it is $100.
4. **Find the margin** (revenue − cost). She harvests 5 tonnes at $200 each, which is $1,000. Costs other than pumping are $800.

| Year | Depth to water | Pumping cost | Margin per hectare |
| --- | --- | --- | --- |
| 0 | 20 m | $50 | $150 |
| 10 | 40 m | $100 | $100 |
| 20 | 60 m | $150 | $50 |
| 30 | 80 m | $200 | $0 |

Her harvest has not changed and neither has the price. Her margin disappears only because the water is farther down.

#### The general rule

$$
\text{fall per year (m)} = \frac{\text{pumping} - \text{recharge (both in m of water)}}{s}
$$

$$
\text{pumping cost} = \text{volume (m}^3) \times \text{lift (m)} \times 0.005 \times \text{price per kWh}
$$

- Pumping **greater than** recharge: the water table falls and cost per litre rises.
- Pumping **equal to** recharge: the water table holds where it is. It does not climb back.
- Pumping **less than** recharge: the water table rises.

Here "recharge" includes both rain and return flow.

> [!question] Faded Example: finish the steps  
> Water starts at 30 m. Each year a farm pumps 600 mm, 150 mm seeps back, and rain adds 150 mm. The drainable share is 0.10. Electricity price and energy per m³ per metre are as above. Revenue is $900 and non-pumping costs are $600 per hectare.
>
> 1. Net loss = 600 − ____ − ____ = ____ mm
> 2. Fall per year = ____
> 3. Depth after 10 years = ____
> 4. Pumping cost at year 0 and year 10 = ____
> 5. Depth at which margin reaches zero, and the year = ____

> [!check]- Answer & Why
>
> 1. 600 − 150 − 150 = **300 mm**. Both returns count, because both put water back.
> 2. 0.3 ÷ 0.10 = **3 m per year**. The net loss matches the first farm, but this ground holds less water per metre, so the table falls faster.
> 3. 30 + 10 × 3 = **60 m**.
> 4. Volume is 6,000 m³, so each metre costs $3. The bill is **$90** at year 0 and **$180** at year 10. You use the full 600 mm here because every pumped litre must be lifted, including what later seeps back.
> 5. Margin = $300 − $3 × depth, which is zero at **100 m**. That takes (100 − 30) ÷ 3 ≈ **23 years**, if the aquifer is that deep.

### First-Principles Mechanism & Misconceptions

#### Why recharge is so much slower than pumping

Rain does not pour straight into the aquifer. Some runs off and some evaporates. Crops take up more. The soil must fill past **field capacity** (what it can hold against gravity) before water drains deeper. Only what passes the roots can become recharge, so a wet region receiving 800 mm of rain might recharge far less than that.

That water then creeps down through small pores. This is a **delay** that can last months, years or much longer. A pump has no such limit: it can remove in weeks what took many seasons to arrive.

#### Misconception: "Groundwater refills every rainy season"

**Predict.** The farmer sees her well water rise after the rains. Has the aquifer refilled?

**Refute.** Track the same well through three years:

|  | Start | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| End of dry season |  | 23 m | 25 m | 27 m |
| After the rains | 20 m | 22 m | 24 m | 26 m |

Every rainy season the water rises by 1 m. Every year it still ends 2 m deeper. Even if rain recharge **doubled** to 200 mm, the net loss would be 200 mm and the table would still fall about 1.3 m.

**Repair.** A seasonal rise shows that *some* water came back. To judge refilling, compare the **same month across years**. The earlier year is your baseline.

How slow can recovery be? Suppose she stops irrigating at 80 m. Return flow stops too, and rain still adds 100 mm. The table rises 0.1 ÷ 0.15 ≈ 0.67 m a year. Climbing 60 m back takes about **90 years**, after 30 years of drawing it down.

#### The loop that pushes back, sometimes too late

```mermaid
flowchart LR
    P["Pumping"] -->|"exceeds recharge"| D["Water table deeper"]
    R["Recharge"] -->|"slows or reverses the fall"| D
    D -->|"longer lift"| C["Higher pumping cost"]
    C -->|"if the farmer pays it"| M["Lower margin"]
    M -->|"eventually: irrigate less"| P
    S["Free or cheap electricity"] -.->|"hides the cost"| C
```

Rising cost can make farmers pump less. Nothing makes that happen at the depth that would be best for later years. A high crop price delays it, and free electricity removes the signal from the farmer's bill. The energy is still used and someone else pays for it.

#### Where the simple model stops

- **Water moves sideways.** A neighbour's pumping can lower your water table, and water you leave in place may flow to someone else's well.
- **Lift is more than water-table depth.** The level dips further around a working well.
- **Wells fail before the rock bottom.** A falling table can leave a well dry, forcing an expensive deeper one.
- **Some damage lasts.** Drained ground can settle and permanently lose storage space. Near coasts, salty water can be drawn in. Rivers fed by the aquifer can shrink.

### Contrasting Cases

Yearly flows, with drainable share 0.15:

| Case | Pumped | Seeps back | Rain recharge | Water table |
| --- | --- | --- | --- | --- |
| **A: overdrawn** | 500 mm | 100 mm | 100 mm | Falls 2 m a year |
| **B: balanced** | 300 mm | 50 mm | 250 mm | Dips in dry season, recovers fully |
| **C: almost no rain recharge** | 500 mm | 100 mm | about 0 | Falls about 2.7 m a year |
| **Non-example: one drought** | high this year | some | low this year | Drops now, recovers in wetter years |

**B** shows that "it refills each year" can be true, but only when the numbers balance. The **non-example** looks like overdrawing if you see only one year, yet over many years in and out match.

Real places vary in the same way:

- **United States High Plains (Ogallala) aquifer:** water tables have fallen by tens of metres in parts of Texas and Kansas, while much of Nebraska has changed far less.
- **Punjab, India:** free or heavily subsidised electricity for farm pumps has accompanied falling water tables across much of the state.
- **Saudi Arabia:** heavily supported wheat grown on very old groundwater turned the country into a wheat exporter. It began winding the programme down in 2008, largely to save water.

#### The food trade-off does not vanish

To stop case A's fall, pumping minus return flow must drop to 100 mm. If a fifth of pumped water seeps back, then $0.8 \times \text{pumping} = 100$, so pumping must fall from 500 to **125 mm**.

That protects this aquifer, but harvests here would probably drop. If people demand the same amount of food, it must come from somewhere: higher yields, more land or another aquifer. **Using less water here does not automatically shrink the total footprint.** You have to check where the replacement food is grown and what it costs in land, habitat and water.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in a causal chain why pumping more than recharge raises a farmer's cost, even if she pumps the same volume every year.

> [!check]- Answer & Why  
> Outflow exceeds inflow, so the stored water shrinks. The water table falls. Each cubic metre must be lifted farther, which takes more energy. The same volume therefore costs more, and with unchanged price and harvest the margin shrinks. A complete answer links **depth** to **energy**. "Water gets scarce, so it costs more" misses that link, since no one need be selling her the water.

> [!question] 2. Discrimination  
> Farm A in the table switches to drip irrigation. It now pumps 400 mm, nothing seeps back, and the crop uses as much water as before. Rain recharge is still 100 mm. A salesperson says, "You pump 20% less, so your water table will fall more slowly." Is that right?

> [!check]- Answer & Why  
> **No.** Before: 500 − 100 − 100 = 300 mm net loss. After: 400 − 0 − 100 = 300 mm. The table still falls 2 m a year. Drip cut water **withdrawn**, including water that was returning anyway, but not water **consumed**. The pumping bill does fall, from $2.50 to $2.00 per metre of lift. If she uses the "saved" 100 mm to irrigate more land, the table will fall faster.

> [!question] 3. Novel transfer  
> After a food price spike, a government makes electricity for farm pumps free "to secure the nation's food". The crop price in our worked example rises from $200 to $250 per tonne. The aquifer ends at 96 m. Evaluate the policy.

> [!check]- Answer & Why
>
> - **Short run:** revenue rises to $1,250 and the pumping bill vanishes. Farmers have reason to keep irrigating and perhaps expand, so output may rise.
> - **Water:** if pumping exceeds recharge, the table keeps falling, faster with any expansion. The farmer's bill no longer warns her.
> - **Cost:** the government now pays, and the payment grows with depth.
> - **Even without free power:** margin would be $450 − $2.50 × depth, reaching zero only at 180 m. The aquifer ends at 96 m, so the water gives out before cost stops the pumping. At 2 m a year, that is at most 38 years from a 20 m start.
> - **Check the diagnosis:** a price spike does not by itself prove too little food was grown. Food may be failing to reach buyers, for example through blocked trade routes. More pumping would not fix that.

> [!question] 4. Second transfer  
> A label says tomatoes are "local, so better for the planet". They are grown 10 km away with water pumped from 90 m down, faster than recharge. What does "local" tell you, and what does it leave out?

> [!check]- Answer & Why  
> It tells you the food travels a short distance. It says nothing about the water balance or the energy used to lift water from 90 m. Local food can still drain a local aquifer, and it does **not** always mean lower emissions. A fair comparison counts growing, pumping and transport **per tonne** for both the local and the distant tomatoes. Without those numbers, neither one is proven better.

> [!question] 5. Spiral link: the bank account  
> Map an aquifer onto a bank account. Name the balance, deposits and withdrawals. Then name one way the comparison breaks.

> [!check]- Answer & Why  
> The **balance** is stored water (a stock). **Deposits** are recharge and **withdrawals** are pumping (flows). Change = in − out, as before. It breaks because your own bank balance does not seep into your neighbour's account, and spending money does not get costlier per dollar as the balance falls. Aquifer water can flow sideways, and each remaining litre costs more to lift.

### Retention Anchors

**Primitives**

- **Aquifer:** water-holding ground that can feed a well.
- **Water table:** the top of its water-filled part.
- **Recharge:** water going back in, slowly. **Pumping:** water taken out, potentially fast.

**Causal edges**

- Pumping > recharge → water table falls → longer lift → higher cost → lower margin.
- Smaller drainable share → larger fall for the same net loss.
- Cheap power or high crop prices → the cost brake acts later or not at all.
- Pumping = recharge → the fall stops, but lost water is not restored.

**Refuted**

- "It refills every rainy season." A seasonal rise can hide a year-on-year fall.
- "Pumping less always slows the fall." What matters is pumping minus what returns.
- "Less water here means a smaller total footprint." Check where the replacement food comes from.
- "Local means lower impact." Distance leaves out water and pumping energy.
