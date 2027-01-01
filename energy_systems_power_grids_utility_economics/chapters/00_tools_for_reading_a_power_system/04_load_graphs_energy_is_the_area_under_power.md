## Load Graphs: Energy Is the Area Under Power

### Advance Organizer

A town's power equipment can deliver more than the town's *average* use, with plenty to spare over a day, and the town can still black out every evening. A load graph shows why.

**Goal.** Given one day of power readings, find three numbers: **peak** power, **total energy** and **average** power.

**Refresher (ch00.it02).** Power is how fast energy is used at a moment (MW), energy is the amount used over a period (MWh), and energy = power × time.

**Words used here:**

- **Load** or **demand:** the power that customers are drawing at a given time.
- **Capability:** the most power a piece of equipment can deliver at one time, in MW.
- **Grid:** the network of power plants and wires that serves customers.
- **Utility:** the company that runs the supply to customers.

**When to use this.** Use it whenever a claim rests on how demand changes through time: a blackout post-mortem, a storage claim, a generation proposal, or a utility's **rate case** (its formal request to a regulator to set prices).

> [!question] Entry Prediction  
> A town's equipment can deliver at most 60 MW. The town's average demand is 50 MW. Over 24 hours the equipment could produce $60 \times 24 = 1{,}440$ MWh, and the town uses only 1,200 MWh.
>
> Do the lights stay on all day? Choose **yes**, **no** or **cannot tell**, and say why.

> [!check]- Answer & Why  
> **Cannot tell.** The average and the daily total say nothing about the highest demand. If demand stays near 50 MW all day, 60 MW is enough. If it climbs to 90 MW in the evening, the equipment is 30 MW short at that time, however much it could have produced at 3 a.m.
>
> The worked example below is a town where exactly this happens.

---

### Conceptual Why + Worked Example

#### Start with one evening at home

Suppose your home's average power in each hour looks like this:

| Hour | What is on | Power | Width | Energy |
| --- | --- | --- | --- | --- |
| 5–6 pm | fridge, lights | 0.5 kW | 1 h | 0.5 kWh |
| 6–7 pm | cooking, air conditioner | 3 kW | 1 h | 3 kWh |
| 7–8 pm | air conditioner, TV | 2 kW | 1 h | 2 kWh |
| 8–9 pm | fridge, lights | 0.5 kW | 1 h | 0.5 kWh |

A **power-versus-time graph** puts clock time along the bottom and power up the side. Each hour above becomes a rectangle:

- Its **height** is the power (kW).
- Its **width** is the time (h).
- Its **area** is height × width, which gives energy (kWh).

So the energy for the evening is the area of all the rectangles added together: $0.5 + 3 + 2 + 0.5 = 6$ kWh. This method is **energy as summed hourly rectangles**.

#### Height alone is not energy

A tempting reading is "the taller bar used more energy." Compare these two:

| Appliance use | Height | Width | Area (energy) |
| --- | --- | --- | --- |
| Strong heater, 10 minutes | 6 kW | 1/6 h | 1 kWh |
| Small heater, 5 hours | 1 kW | 5 h | 5 kWh |

The first is six times taller but uses one fifth of the energy. **Height tells you how hard the supply is working at that time. Area tells you how much energy was delivered.**

#### The three numbers

```mermaid
flowchart TD
    R["Power readings, each with a time width"] --> A["Each rectangle: MW x h = MWh"]
    A --> E["Add the areas: total energy in MWh"]
    E --> V["Divide by total hours: average in MW"]
    R --> P["Find the tallest rectangle: peak in MW"]
    P --> C["Check equipment capability in MW"]
    E --> S["Check energy supply in MWh"]
```

Notice that the peak comes straight from the readings. You cannot get it from the average.

#### Worked example: one day in a town

These are invented teaching numbers. When several hours in a row have the same power, they merge into one wider rectangle.

| Time | Power (height) | Hours (width) | Energy (area) |
| --- | --- | --- | --- |
| 00:00–06:00 | 30 MW | 6 | 180 MWh |
| 06:00–09:00 | 55 MW | 3 | 165 MWh |
| 09:00–17:00 | 45 MW | 8 | 360 MWh |
| 17:00–21:00 | 90 MW | 4 | 360 MWh |
| 21:00–24:00 | 45 MW | 3 | 135 MWh |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 400" role="img" aria-label="Town demand over one day with a 90 megawatt evening peak above a 60 megawatt equipment limit" font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="360" y="20" text-anchor="middle" font-size="15">One day of town demand (svg_diagram)</text>  
<g fill="`#4c8bf5`" fill-opacity="0.25" stroke="`#4c8bf5`" stroke-width="2">  
<rect x="70" y="250" width="150" height="90" />  
<rect x="220" y="175" width="75" height="165" />  
<rect x="295" y="205" width="200" height="135" />  
<rect x="495" y="70" width="100" height="270" />  
<rect x="595" y="205" width="75" height="135" />  
</g>  
<rect x="495" y="70" width="100" height="90" fill="`#e8590c`" fill-opacity="0.5" />  
<line x1="70" y1="160" x2="670" y2="160" stroke="`#e8590c`" stroke-width="2" />  
<line x1="70" y1="190" x2="670" y2="190" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<line x1="70" y1="340" x2="670" y2="340" stroke="currentColor" />  
<line x1="70" y1="40" x2="70" y2="340" stroke="currentColor" />  
<text x="76" y="154">Equipment limit 60 MW</text>  
<text x="76" y="185">Average 50 MW</text>  
<text x="545" y="62" text-anchor="middle">Peak 90 MW</text>  
<g text-anchor="middle">  
<text x="145" y="300">180 MWh</text>  
<text x="257" y="265">165 MWh</text>  
<text x="395" y="275">360 MWh</text>  
<text x="545" y="120" font-size="12">120 MWh short</text>  
<text x="545" y="255">360 MWh</text>  
<text x="632" y="275">135 MWh</text>  
<text x="70" y="358">0</text>  
<text x="220" y="358">6</text>  
<text x="295" y="358">9</text>  
<text x="495" y="358">17</text>  
<text x="595" y="358">21</text>  
<text x="670" y="358">24</text>  
<text x="370" y="385">Hour of day</text>  
</g>  
<g text-anchor="end">  
<text x="62" y="344">0</text>  
<text x="62" y="254">30</text>  
<text x="62" y="164">60</text>  
<text x="62" y="74">90</text>  
</g>  
<text x="20" y="35">MW</text>  
</svg>

**Step 1: Check the widths.** $6 + 3 + 8 + 4 + 3 = 24$ h.  
*Why:* a missing or double-counted period would spoil both the total and the average.

**Step 2: Find each area.** These are in the last column of the table.  
*Why:* MW × h = MWh, so each rectangle becomes an amount of energy. Amounts can be added.

**Step 3: Add the areas.**

$$
180 + 165 + 360 + 360 + 135 = 1{,}200 \text{ MWh}
$$

**Step 4: Find the average.**

$$
\text{average power} = \frac{\text{total energy}}{\text{total time}} = \frac{1{,}200 \text{ MWh}}{24 \text{ h}} = 50 \text{ MW}
$$

*Why:* the average is the height of one flat rectangle, 24 h wide, with the same area as the real day. It is a weighted average of the heights, with hours as the weights.

A plain average of the five heights gives $(30+55+45+90+45)/5 = 53$ MW. That is wrong, because it treats the 3-hour blocks as if they mattered as much as the 8-hour block.

**Step 5: Read the peak.** The tallest rectangle is **90 MW**, from 17:00 to 21:00.

**Step 6: Compare like with like.** Compare MW with MW and MWh with MWh.

| Test | Need | Available | Result |
| --- | --- | --- | --- |
| Energy over the day | 1,200 MWh | 1,440 MWh | enough in total |
| Power in the evening | 90 MW | 60 MW | **30 MW short** |

#### Why the average is not enough

**Peak versus average demand** answers two different questions. The average tells you how much energy the day takes. The peak tells you how much the equipment must be able to deliver at once.

Here, equipment sized to the 50 MW average, or even to 60 MW, fails for four hours. Some customers would have to be cut off. The energy missing is the area above the limit:

$$
(90 - 60) \text{ MW} \times 4 \text{ h} = 120 \text{ MWh}
$$

Real planners also keep a margin above the expected peak, so treat the peak as the **minimum** to plan for.

---

### Faded Example

The same town adds many rooftop solar panels. The grid's power plants now only have to supply what the panels do not. That remainder is called **net demand**.

| Time | Net demand | Hours | Energy |
| --- | --- | --- | --- |
| 00:00–06:00 | 40 MW | 6 | $40 \times 6 = 240$ MWh |
| 06:00–09:00 | 60 MW | 3 | $60 \times 3 = 180$ MWh |
| 09:00–16:00 | 20 MW | 7 | ____ |
| 16:00–21:00 | 98 MW | 5 | ____ |
| 21:00–24:00 | 50 MW | 3 | ____ |

> [!question] Fill the gaps
>
> 1. Find the three missing areas.
> 2. Find the total energy, the average and the peak.
> 3. With a 60 MW limit, how large is the shortfall in MW, and how much energy is missing?
> 4. The average is the same as in the worked example. Is the day equally easy to supply?

> [!check]- Answer & Why
>
> 1. $20 \times 7 = 140$, $98 \times 5 = 490$ and $50 \times 3 = 150$ MWh.
> 2. Total: $240 + 180 + 140 + 490 + 150 = 1{,}200$ MWh. Average: $1{,}200 / 24 = 50$ MW. Peak: 98 MW.
> 3. Shortfall: $98 - 60 = 38$ MW for 5 h, so $38 \times 5 = 190$ MWh.
> 4. **No.** The total and the average match the worked example, but the peak is higher and lasts longer. Supply must also jump from 20 MW to 98 MW at 16:00, a rise of 78 MW. Equal areas can have very different shapes.
>
> The low middle and high evening give this graph its nickname, the **duck curve**. If solar output at midday is more than can be used, stored or sent elsewhere, some of it has to be turned down. That is called **curtailment**.

---

### Boundary Conditions & Failure Modes

| Where it can fail | What goes wrong | What to do |
| --- | --- | --- |
| Blocks are not 1 h wide | Adding heights gives a meaningless number | Multiply every height by its own width |
| Half-hour readings | Each reading counted as a full hour doubles the total | Use a width of 0.5 h |
| Hourly averages | A short spike inside the hour is hidden | Ask for finer readings before fixing the peak |
| Single snapshots | One instant may not represent the whole period | Treat the area as an estimate |
| One mild day | The yearly peak may be much higher | Check the most demanding days of the year |
| Readings taken during a blackout | The graph shows power **delivered**, not power **wanted** | Estimate the demand that was cut off |

**The blackout trap.** If our 60 MW town cuts customers off every evening, its recorded graph goes flat at 60 MW. Someone could read that and say, "Peak demand is 60 MW, exactly what we have." The flat top is the limit of the supply. The demand behind it was 90 MW.

#### Electricity is not a pile of fuel

A fuel tank filled in the morning can be used at night. Unused capability on a power line or in a power plant does not pile up like that. The grid must match supply to demand at every moment.

Saving energy for later needs separate **storage** equipment, such as a battery, or water pumped uphill and released later. Storage has two limits to check:

- **Power (MW):** how fast it can deliver.
- **Energy (MWh):** how much it can deliver before it is empty.

In the worked example, storage must deliver at least 30 MW and 120 MWh. Suppose only 85% of the energy put in comes back out. Charging then takes $120 / 0.85 \approx 141$ MWh. Below the 60 MW line there are 360 MWh of unused capability during the other hours, so charging is possible in this example.

The same warning applies to any price or cost quoted per MWh, including the common measure called LCOE (levelized cost of electricity). A figure per unit of energy does not, by itself, show whether the power is available at 7 p.m.

---

### Exit Check (Unassisted Problem & Transfer)

Work both parts before opening either answer.

> [!question] Part A: The rate-case filing  
> A utility's filing (invented for this exercise) shows a typical high-demand day:
>
| Time | Demand |
| --- | --- |
| 00:00–08:00 | 200 MW |
| 08:00–12:00 | 350 MW |
| 12:00–18:00 | 300 MW |
| 18:00–22:00 | 500 MW |
| 22:00–24:00 | 200 MW |
>
> An objector writes: "Existing equipment delivers 350 MW, which is above average demand. No new supply is needed."
>
> Find the total energy, average and peak. Then judge the objector's claim.

> [!check]- Answer & Why
>
| Time | Height × width | Energy |
| --- | --- | --- |
| 00:00–08:00 | 200 × 8 | 1,600 MWh |
| 08:00–12:00 | 350 × 4 | 1,400 MWh |
| 12:00–18:00 | 300 × 6 | 1,800 MWh |
| 18:00–22:00 | 500 × 4 | 2,000 MWh |
| 22:00–24:00 | 200 × 2 | 400 MWh |
>
> - Total: **7,200 MWh**
> - Average: $7{,}200 / 24 =$ **300 MW**
> - Peak: **500 MW**
>
> The objector's arithmetic is right (350 is above 300), but the conclusion is wrong. From 18:00 to 22:00 the shortfall is $500 - 350 = 150$ MW, or $150 \times 4 = 600$ MWh. There is also no spare power from 08:00 to 12:00, when demand equals the limit.

> [!question] Part B: Transfer to a generation proposal  
> A developer offers the same town a solar project: "We produce 7,200 MWh a day, exactly what you use. You will need no other supply."
>
> To keep it simple, assume the project delivers a flat 600 MW from 06:00 to 18:00 and nothing otherwise.
>
> 1. Is the claim correct without storage?
> 2. Suppose storage takes all the extra solar energy and returns 85% of it. Is that enough?

> [!check]- Answer & Why  
> **1. No.** The daily totals match, but the timing does not. At the 500 MW evening peak, the project delivers 0 MW. The energy needed outside solar hours is:
>
> $$
> (200 \times 6) + (500 \times 4) + (200 \times 2) = 3{,}600 \text{ MWh}
> $$
>
> **2. No.** The extra solar energy between 06:00 and 18:00 is:
>
| Time | Extra power × width | Extra energy |
| --- | --- | --- |
| 06:00–08:00 | $(600-200) \times 2$ | 800 MWh |
| 08:00–12:00 | $(600-350) \times 4$ | 1,000 MWh |
| 12:00–18:00 | $(600-300) \times 6$ | 1,800 MWh |
>
> That totals 3,600 MWh. Only $3{,}600 \times 0.85 = 3{,}060$ MWh comes back, leaving the town **540 MWh short** each day. The storage would also have to deliver at least 500 MW at the evening peak.
>
> A matching daily total is therefore not proof of supply. Check power at each time, then check energy, including what storage loses.

---

### Retention Anchors

**Decision triggers**

- "Our average is below our capability" → ask for the **peak**.
- "We produce as much as you use" → ask **when**.
- "This battery is 100 MW" → ask for its **MWh**. If only MWh is given, ask for its **MW**.
- "Demand never exceeds supply" → ask whether anyone was **cut off**.

**Invariants**

- Area = energy (MWh). Height = power (MW).
- Total energy = average power × total time.
- Lowest demand ≤ average demand ≤ peak demand.

**Common error traps**

- Reading the tallest bar as the most energy without checking widths.
- Adding MW readings and calling the result MWh when the widths are not 1 h.
- Averaging block heights without weighting them by hours.
- Sizing equipment from the average.
- Treating an unused night-time capability as if it were already stored.
