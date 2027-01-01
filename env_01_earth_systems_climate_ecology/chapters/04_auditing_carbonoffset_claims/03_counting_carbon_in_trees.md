## Counting Carbon in Trees

### Advance Organizer

**Goal:** Given a tree-planting claim, work out how many tonnes of CO₂ removal **exist today** and how many are **only promised**.

**Refreshers**

- **Additionality:** a project's effect is the world with it minus the world without it (the counterfactual baseline).
- **Carbon and CO₂:** 1 tonne (t) of carbon corresponds to $44/12 \approx 3.67$ t of CO₂.
- **Map scale:** convert each side to real distance, then multiply to get area. 1 hectare (ha) is 10,000 m².
- **Average and spread:** the average gives a typical value, and the spread shows how much individual values differ.

**Three new ideas**

1. **Carbon per hectare from sample plots.** A *sample plot* is a small marked patch where every tree is measured.
2. **Growth over time.** The carbon stock in a young forest builds up over years, at a changing rate.
3. **Promised vs. already-measured credits.** A *carbon credit* is a certificate standing for 1 t of CO₂ removed or avoided. A buyer uses it to claim against their own emissions. It may refer to something measured or only forecast.

**Use this procedure when** someone claims that planted trees have removed, or will remove, some amount of CO₂.

> [!question] Entry Prediction  
> A company plants seedlings today. Its advertisement says: "These trees will remove 10,000 t of CO₂ over 40 years, so this year's 10,000 t of emissions are offset."
>
> On planting day, roughly how much of the 10,000 t have the trees removed: all of it, a quarter, or almost none?

> [!check]- Answer & Why  
> **Almost none.** A tree builds its wood from CO₂ it takes out of the air. It cannot hold carbon in wood it has not grown yet.
>
> Illustrative round numbers for one tree:
>
| Tree | Dry mass (weight without water) | Carbon | CO₂ equivalent |
| --- | --- | --- | --- |
| Seedling | 0.1 kg | 0.047 kg | about 0.17 kg |
| Grown tree | 600 kg | 282 kg | about 1,034 kg |
>
> The grown tree holds about 6,000 times as much. The company's emissions are in the air now, while most of the promised removal lies years ahead.

### Conceptual Why + Worked Example

#### Why the steps work

You cannot weigh a whole forest, but you can measure small patches of it and scale up.

1. **Trunk size gives dry mass.** Crews measure each trunk's thickness at chest height. They look up dry mass in a table built from trees that were cut, dried and weighed. The tables here include roots.
2. **Dry mass gives carbon.** About 0.47 of a tree's dry mass is carbon (the default used by the Intergovernmental Panel on Climate Change).
3. **Plots give carbon per hectare.** Dividing by plot area makes patches of any size comparable.
4. **Carbon per hectare gives a project total.** Multiply by the planted area.
5. **Subtracting the baseline gives the project's effect.** Some carbon might have built up without the project.

```mermaid
flowchart TD
    A["Measure trees in sample plots"] --> B["Dry mass x 0.47 = carbon"]
    B --> C["Divide by plot area: t C per ha"]
    C --> D["Subtract baseline change: net t C per ha"]
    E["Map scale gives planted hectares"] --> F["Net t C for the project"]
    D --> F
    F --> G["x 44/12 = t CO2 existing today"]
    G --> H["Promised total minus existing = still only promised"]
```

#### Worked example: Riverside planting (invented data)

**Claim:** "Our planting will remove 30,000 t of CO₂ over 40 years." It is now year 10. The land was bare pasture, with almost no tree carbon at the start.

**Step 1. Find the planted area.** The map scale is 1 cm = 200 m, and the planted block is a 5 cm × 4 cm rectangle.

$$
1000\text{ m} \times 800\text{ m} = 800{,}000\text{ m}^2 = 80\text{ ha}
$$

*Why:* convert each length first. Area grows with the square of length.

**Step 2. Turn plot measurements into carbon per hectare.** Each plot is 20 m × 25 m = 500 m² = 0.05 ha.

| Plot | Tree dry mass (t) | Carbon (t C) = mass × 0.47 | t C per ha = carbon ÷ 0.05 |
| --- | --- | --- | --- |
| 1 | 2.0 | 0.940 | 18.8 |
| 2 | 2.4 | 1.128 | 22.6 |
| 3 | 1.6 | 0.752 | 15.0 |
| 4 | 2.2 | 1.034 | 20.7 |
| 5 | 1.8 | 0.846 | 16.9 |
| **Average** | **2.0** | **0.940** | **18.8** |

*Why:* several plots are used because trees do not grow evenly. The average represents the block, and the spread (15.0 to 22.6) warns that it is an estimate.

**Step 3. Subtract the baseline.** Nearby unplanted pasture, the comparison land, now holds 2.8 t C per ha in trees that sprouted on their own.

$$
18.8 - 2.8 = 16.0\text{ t C per ha}
$$

*Why:* the 2.8 would probably have appeared anyway, so it is not the project's doing.

**Step 4. Scale up.**

$$
16.0\ \tfrac{\text{t C}}{\text{ha}} \times 80\text{ ha} = 1{,}280\text{ t C}
$$

**Step 5. Convert to CO₂.**

$$
1{,}280 \times \tfrac{44}{12} \approx 4{,}693\text{ t CO}_2
$$

*Why:* the claim is in CO₂, so the measurement must be too. Each carbon atom came from one CO₂ molecule, which also carries two oxygen atoms. For scale, 1 ppm of atmospheric CO₂ is about 7.8 billion t, so this is less than a millionth of a ppm.

**Step 6. Split the promise.**

- **Measured so far:** 4,693 t, or about **16%** of 30,000 t.
- **Still only promised:** $30{,}000 - 4{,}693 = 25{,}307$ t, or about 84%.

#### Growth is not a straight line

A quarter of the time has passed, but only 16% of the promise exists. A straight-line guess would have said 7,500 t.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" role="img" aria-label="Net CO2 removed over 40 years: measured to year 10, forecast afterwards, compared with a straight-line guess" font-family="sans-serif" font-size="12">  
 <title>Measured vs. promised carbon (svg_diagram)</title>  
 <text x="260" y="18" text-anchor="middle" font-size="14" fill="currentColor">Measured vs. promised carbon (svg_diagram)</text>  
 <text x="8" y="30" fill="currentColor">net t CO₂</text>  
 <line x1="60" y1="240" x2="470" y2="240" stroke="currentColor" />  
 <line x1="60" y1="240" x2="60" y2="35" stroke="currentColor" />  
 <text x="54" y="244" text-anchor="end" fill="currentColor">0</text>  
 <text x="54" y="177" text-anchor="end" fill="currentColor">10,000</text>  
 <text x="54" y="111" text-anchor="end" fill="currentColor">20,000</text>  
 <text x="54" y="44" text-anchor="end" fill="currentColor">30,000</text>  
 <text x="60" y="257" text-anchor="middle" fill="currentColor">0</text>  
 <text x="160" y="257" text-anchor="middle" fill="currentColor">10</text>  
 <text x="260" y="257" text-anchor="middle" fill="currentColor">20</text>  
 <text x="360" y="257" text-anchor="middle" fill="currentColor">30</text>  
 <text x="460" y="257" text-anchor="middle" fill="currentColor">40</text>  
 <text x="260" y="274" text-anchor="middle" fill="currentColor">years since planting</text>  
 <line x1="60" y1="240" x2="460" y2="40" stroke="`#868e96`" stroke-width="1.5" stroke-dasharray="2 4" />  
 <line x1="60" y1="240" x2="160" y2="208.7" stroke="`#2b8a3e`" stroke-width="3" />  
 <polyline points="160,208.7 260,133.3 360,73.3 460,40" fill="none" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 5" />  
 <circle cx="60" cy="240" r="4" fill="`#2b8a3e`" />  
 <circle cx="160" cy="208.7" r="5" fill="`#2b8a3e`" />  
 <text x="170" y="226" fill="currentColor">year 10 measured: 4,693</text>  
 <text x="330" y="62" text-anchor="end" fill="currentColor">forecast, not yet removed</text>  
 <line x1="70" y1="295" x2="100" y2="295" stroke="`#2b8a3e`" stroke-width="3" />  
 <text x="106" y="299" fill="currentColor">measured</text>  
 <line x1="200" y1="295" x2="230" y2="295" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 5" />  
 <text x="236" y="299" fill="currentColor">forecast</text>  
 <line x1="320" y1="295" x2="350" y2="295" stroke="`#868e96`" stroke-width="1.5" stroke-dasharray="2 4" />  
 <text x="356" y="299" fill="currentColor">straight-line guess</text>  
</svg>

*The solid segment joins two measurements (years 0 and 10). It does not show the path between them.*

| Period (years) | Net gain (t CO₂) | Average rate (t CO₂ per year) | Status |
| --- | --- | --- | --- |
| 0–10 | 4,693 | about 469 | Measured |
| 10–20 | 11,307 | about 1,131 | Forecast |
| 20–30 | 9,000 | 900 | Forecast |
| 30–40 | 5,000 | 500 | Forecast |

In this forecast, growth starts slowly while trees are small, speeds up, then slows as the stand matures. One year's rate therefore cannot simply be multiplied by 40.

The forecast may be reasonable, but it is not a measurement. Some schemes label the two differently. The UK Woodland Carbon Code, for example, separates promised "Pending Issuance Units" from verified "Woodland Carbon Units", where verified means independently checked.

### Faded Example

**Hill Farm (invented data).** The claim is 16,000 t of CO₂ removed by year 30. It is now year 9.

- Map scale is 1 cm = 100 m, and the planted block is 10 cm × 6 cm.
- Four plots, each 20 m × 20 m, hold 1.7, 2.3, 1.8 and 2.2 t of tree dry mass.
- Both project and comparison land started with almost no tree carbon.
- Comparison land now holds 3.5 t C per ha.

> [!question] Complete steps 3 to 6
>
> 1. **Area (done):** 1,000 m × 600 m = 60 ha.
> 2. **Average plot (done):** 2.0 t dry mass on 0.04 ha.
> 3. **Carbon per hectare:** ______
> 4. **Net carbon for the whole project:** ______
> 5. **Net CO₂:** ______
> 6. **Percentage that exists today, and tonnes still promised:** ______

> [!check]- Answer & Why  
> 3. $2.0 \times 0.47 \div 0.04 = 23.5$ t C per ha. Dividing by plot area turns a patch into a per-hectare value.  
> 4. $(23.5 - 3.5) \times 60 = 1{,}200$ t C. Only the difference from the comparison land counts.  
> 5. $1{,}200 \times 44/12 = 4{,}400$ t CO₂. This matches the units of the claim.  
> 6. $4{,}400 / 16{,}000 = 27.5\%$ exists. The other 11,600 t is forecast.

### Boundary Conditions & Failure Modes

The general form handles land that already had trees at the start:

$$
\text{net t CO}_2 = \big[(C_\text{now} - C_\text{start})_\text{project} - (C_\text{now} - C_\text{start})_\text{comparison}\big] \times \text{area} \times \tfrac{44}{12}
$$

Here $C$ is tree carbon in t C per ha.

| Failure | Why it breaks the answer | What to do |
| --- | --- | --- |
| Plots placed only where trees look best | The average no longer represents the block | Spread plots by a rule set in advance, such as at random |
| Plot values differ widely | One total looks more exact than it is | Report a range, or measure more plots |
| Tree table built for very different trees | Dry mass may be consistently too high or low | Use a table suited to the species and region |
| Whole map parcel used, including ponds or roads | Carbon is scaled onto unplanted land | Use planted area only |
| Trees present before the project are counted | The project did not add them | Subtract the starting stock |
| Old measurement presented as current or future | It describes only the date measured | State the measurement year |

**How much can spread matter?** At Riverside, using the lowest and highest project plots in place of the average gives roughly 3,600 to 5,800 t CO₂. This is a rough bracket, not a formal uncertainty range.

**Limits of this method:** it counts carbon in trees only, so soil carbon would need its own measurements. It also measures removal by growth. A claim about keeping an existing forest is an *avoidance* claim, where the baseline carries most of the argument.

Buying a credit does not by itself show that CO₂ has been removed. Ask what was measured, when, and against what baseline.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A company emitted 20,000 t of CO₂ this year. It bought all the credits from a planting that promises 60,000 t of CO₂ removal by year 35, and it says this year's emissions are offset.
>
> It is year 12. The map scale is 1 cm = 250 m, and the planted block is 8 cm × 4 cm. Three plots of 0.1 ha each hold 5.5, 6.5 and 6.0 t of tree dry mass. At the start, both project and comparison land held 6.0 t C per ha in trees. Comparison land now holds 7.2.
>
> How much removal exists today, and does it cover the 20,000 t?

> [!check]- Answer & Why
>
> - **Area:** 2,000 m × 1,000 m = 200 ha.
> - **Project carbon now:** $6.0 \times 0.47 \div 0.1 = 28.2$ t C per ha.
> - **Net effect:** $(28.2 - 6.0) - (7.2 - 6.0) = 21.0$ t C per ha.
> - **Total:** $21.0 \times 200 \times 44/12 = 15{,}400$ t CO₂.
>
> **It does not cover the emissions.** It falls 4,600 t short. About 26% of the 60,000 t promise exists, and 44,600 t is still forecast.
>
> **The trap:** counting all tree carbon now gives 20,680 t, which appears to cover 20,000 t. That figure includes trees already there and growth that would have happened anyway.

> [!question] 2. Transfer: one mangrove and one flight  
> An app says: "Your flight added 500 kg of CO₂. Plant one mangrove and it is neutral immediately."
>
> A 5-year-old mangrove of the kind planted holds 8 kg of dry mass. It is forecast to hold 270 kg at year 30. Assume 0.47 carbon fraction, no tree growth on the unplanted mudflat, and trees only.
>
> How much of the flight does one tree cover at year 5? What if the year-30 forecast comes true? Write an honest version of the claim.

> [!check]- Answer & Why
>
> - **Year 5:** $8 \times 0.47 \times 44/12 \approx 13.8$ kg CO₂, about **3%** of the flight.
> - **Year 30 forecast:** $270 \times 0.47 \times 44/12 \approx 465$ kg CO₂, about **93%**.
>
> The claim fails on timing, since the tree does not hold 500 kg at planting. It also fails on size, since one tree falls short even if the forecast holds.
>
> **Honest version:** "This mangrove is forecast to remove about 465 kg of CO₂ by year 30. By year 5, a tree of this kind has removed about 14 kg."
>
> The method is the same without a map or plots: measure the stock, compare it with the baseline, convert to CO₂ and separate it from the forecast.

### Retention Anchors

**Decision triggers**

| When you see | Ask or do |
| --- | --- |
| "Will remove" | How much is measured today? |
| "Offset today" next to new seedlings | Compare today's stock with the claimed total |
| Carbon (C) in data, CO₂ in the claim | Multiply C by 44/12 |
| A forest total | Check plots, planted area and baseline |
| A yearly rate stretched over decades | Check how growth changes with age |

**Invariants**

- Carbon removed by trees must be present somewhere you can account for. In this unit's method, that is the added tree stock.
- Project effect = project change − baseline change.
- Existing removal + forecast remainder = promised total.

**Common error traps:** treating a sapling as its grown self, skipping the baseline, mixing C with CO₂, squaring the map scale incorrectly, and reading a forecast as a measurement.
