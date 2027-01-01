## Chapter 0 Synthesis: Ledger Toolkit: Quantities, Balances, and a First Simulation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Set the ledger: stock, boundary, units, time period"]
    N["Prefixes, ratios and percent: compare sizes fairly"] --> A
    A --> F["List every inflow and outflow"]
    C["Atoms are conserved: material that leaves goes somewhere"] --> F
    M["Map scale gives area"] -->|"area x amount per area"| F
    E["Power in and power out, in W or W per square metre"] -->|"stored energy is a stock"| F
    F -->|"rate x time"| D["Change = inflows - outflows"]
    D --> S["New stock"]
    S --> L["Simulation: update the stock step by step"]
    L -->|"next step's flows"| F
    L --> T["Time series: height and slope"]
    T --> V["Summaries: average, spread, tally"]
    T --> J["Judge the claim"]
    V --> J
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you swap them |
| --- | --- | --- | --- |
| **Stock** vs **flow** | You ask how much is there at one moment | You ask how much crosses the boundary over time | "This forest holds a lot, so it removes a lot" |
| **Steady stock** vs **no flows** | Inflows equal outflows | Nothing enters or leaves | You think a balanced system is inactive |
| **Falling inflow** vs **falling stock** | Less is coming in than before | Outflows exceed inflows | You expect a cut in inflow to drain the stock |
| **Energy (J)** vs **power (W)** | You want a total amount | You want an amount per second | You forget to multiply by time |
| **W** vs **W/m²** | You mean the whole surface | You mean each square metre | You forget to multiply by area |
| **Length factor** vs **area factor** | You compare distances ($k$) | You compare surfaces ($k^2$) | A map area comes out far too big or small |
| **Ratio** vs **percent change** | You ask how many times as large | You ask how much it changed from its start | "3 times as much" becomes "300% more" (it is 200% more) |
| **Height** vs **slope** | You ask how large the value is | You ask how fast it is changing | A record high is read as the fastest rise |
| **Average** vs **tally** | You want the typical level | You want how often a limit was crossed | A harmful extreme hides inside a mild average |
| **Mass of carbon** vs **mass of CO₂** | You count only carbon atoms | You count whole CO₂ molecules | The answer is wrong by a factor of 44/12 |
| **Repeating flow** vs **one-off event** | It happens in every time step | It happens once, such as a fire | A single fire is counted every year |

### Interleaved Practice Set

All numbers below are invented for practice. Decide which tools you need before you calculate.

> [!question] 1. The forest on the brochure  
> A map shows a rectangular forest 4 cm by 3 cm. Its scale bar says 1 cm = 500 m. Field measurements show the forest's carbon stock rising by 2 t of carbon per hectare each year. The brochure says the forest removes 8,800 t of CO₂ each year. Does the claim check out?

> [!check]- Answer & Why
>
> 1. **Real lengths:** 4 × 500 m = 2,000 m, and 3 × 500 m = 1,500 m.
> 2. **Area:** 2,000 × 1,500 = 3,000,000 m² = 300 ha.
> 3. **Carbon gained:** 300 ha × 2 t per ha per year = 600 t of carbon per year.
> 4. **As CO₂:** 600 × 44/12 = **2,200 t of CO₂ per year**.
>
> The claim is 8,800 ÷ 2,200 = **4 times** too large on these figures. Doubling both map sides would produce exactly that factor, so check the scale first. The factor alone does not prove that this was the mistake.
>
> Because the 2 t figure is a measured rise in *stock*, losses are already subtracted. Do not subtract them again.

> [!question] 2. The falling inflow  
> Predict the four printed lines before reading the answer. Each step is one year, and all amounts are in model units.
>
> 
>
```python
stock = 100
inflow = 10
outflow = 5
for year in range(1, 5):
    stock = stock + (inflow - outflow)
    print(year, stock, inflow)
    inflow = inflow - 2
```
>
> A headline says: "Inflow down 60%, so the stock is now below where it began." Is it right?

> [!check]- Answer & Why
>
| Year | Inflow used | Change | Stock at end |
| --- | --- | --- | --- |
| 1 | 10 | +5 | 105 |
| 2 | 8 | +3 | 108 |
| 3 | 6 | +1 | 109 |
| 4 | 4 | −1 | 108 |
>
> The inflow did fall 60%, since (4 − 10) ÷ 10 × 100% = −60%. But the stock is **8% above** its start of 100.
>
> The stock kept rising while inflow exceeded outflow, even as the inflow shrank. It fell only in year 4, when the inflow (4) dropped below the outflow (5).

> [!question] 3. Five hours on a test surface  
> A 10 m² surface has these net power readings (in minus out), each steady for one hour: +4, −3, +5, +2, +2 W/m².
>
> A friend says, "The second hour was negative, so the surface is not gaining energy." Find the average, the number of gaining hours and the total energy gained.

> [!check]- Answer & Why
>
> - **Average:** (4 − 3 + 5 + 2 + 2) ÷ 5 = **+2 W/m²**.
> - **Tally:** the surface gained energy in **4 of 5** hours.
> - **Total energy:** 2 W/m² × 10 m² × 18,000 s = **360,000 J**, or 360 kJ.
>
> The second hour really was a loss, but it is one slice of the record. The stored energy rose over the full five hours. The minus sign has to stay in the sum.

> [!question] 4. After the fire  
> A fire releases 3 million t of a forest's carbon as CO₂. Regrowth then adds a steady 0.2 million t of carbon to the forest each year. A country in this exercise emits 220 million t of CO₂ per year.
>
> How large is the fire's CO₂ compared with one year of those emissions? How long would regrowth take to recover the carbon?

> [!check]- Answer & Why
>
> - **Fire CO₂:** 3 million × 44/12 = **11 million t of CO₂** (0.011 Gt).
> - **Comparison:** 11 ÷ 220 × 100% = **5%** of one year's emissions.
> - **Recovery:** 3 million t ÷ 0.2 million t per year = **15 years**.
>
> The fire is a one-off transfer, so count it once. Regrowth is a flow, so it builds up over years. The carbon atoms did not vanish: they moved from the forest to the air. The 15 years depends on the assumption of steady regrowth and no further losses.

### Novel Transfer Challenge

> [!question] The shrinking glacier  
> A glacier appears on a map as a rectangle 8 cm by 2.5 cm, with a scale bar showing 2 cm = 1 km. It starts with 100 million t of ice. Its yearly net balances (snow gained minus meltwater lost) over five years, in tonnes per square metre, are:
>
> −0.8, −0.6, +0.2, −0.7, −0.6
>
> Assume the area stays fixed, the ice is already at its melting point, and melting 1 kg of ice takes 334,000 J.
>
> 1. How much ice did the glacier gain or lose over the five years, in tonnes and as a percent?
> 2. A local report says, "Year 3 shows the glacier is recovering." Respond.
> 3. What average power per square metre went into melting the ice that was not replaced?
> 4. A resident says, "The river has had plenty of water, so the glacier is fine." What is wrong with this?

> [!check]- Answer & Why  
> **Set the area first.** 1 cm = 500 m, so the rectangle is 4,000 m × 1,250 m = 5,000,000 m².
>
> **1. Change in stock**
>
> - The five balances add to −2.5 t/m².
> - −2.5 t/m² × 5,000,000 m² = **−12.5 million t**.
> - −12.5 ÷ 100 × 100% = **−12.5%**, leaving 87.5 million t.
>
> **2. Year 3**  
> The glacier did gain ice that year: 0.2 × 5,000,000 = 1 million t. But it gained in only 1 of 5 years, and the average is −0.5 t/m² per year. One good year does not establish a recovery.
>
> **3. Power**
>
> - The average net loss is 0.5 t, or 500 kg, per m² each year.
> - 500 kg × 334,000 J/kg = 167,000,000 J per m² each year.
> - A 365-day year has 31,536,000 s.
> - 167,000,000 ÷ 31,536,000 ≈ **5.3 W/m²**.
>
> This is only the power tied to the *net* loss. Melting the ice that snowfall later replaced takes energy too.
>
> **4. The river**  
> Part of that river water came out of the glacier's stored ice. A shrinking stock can keep the river well supplied for a while, but that extra supply depends on using up the store. The water molecules are not destroyed: they leave the glacier's boundary and go elsewhere.
>
> **Caution on forecasting:** at 2.5 million t per year, 87.5 million t would last 35 more years. That is a steady-rate calculation, not a prediction, because the glacier's area, snowfall and melt can all change.
