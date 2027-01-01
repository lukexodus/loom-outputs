## Closing the Budget: Where the Emissions Went

### Advance Organizer

**Goal.** Take a set of carbon figures, check that every tonne emitted is accounted for, step the amount of carbon in the air forward in code, and say plainly what you cannot account for.

**You already have the parts:**

- **The ledger rule:** change in stock = inflows − outflows. The carbon statement ("what went in, what stayed") is this rule applied to the air.
- **Units refresher:** GtC means billion tonnes of carbon, GtCO₂ counts the whole CO₂ molecule (divide by 44/12 to get GtC), and 1 ppm of CO₂ in the air is about 2.124 GtC.
- **Simulation refresher:** a `for` loop can update a stock once per time step.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Source / sink** | A source is a flow that adds CO₂ to the air. A sink is a flow that takes CO₂ out of the air into another store. |
| **Airborne fraction** | The share of emissions that shows up as extra carbon in the air. |
| **Budget closure and residual** | A budget *closes* if the sources equal everything you can locate. The **unexplained residual** is the leftover gap. |

$$
\text{airborne fraction}=\frac{\text{increase in air}}{\text{fossil}+\text{land clearing}}
$$

$$
\text{residual}=(\text{fossil}+\text{land clearing})-(\text{air increase}+\text{ocean}+\text{land})
$$

**When to use this:** whenever a projection, offset claim or land-use study says where carbon goes.

> [!question] Entry Prediction  
> In 2024 the air gained about 8.0 GtC. In 2025, emissions from fossil fuels were slightly *higher*, by about 0.1 GtC.
>
> A classmate says: "Natural sinks always absorb the same share, so the air must have gained slightly more than 8.0 GtC in 2025." Commit to a number before opening.

> [!check]- Answer & Why  
> The air gained only 4.4 GtC in 2025, which is 3.6 GtC less than in record-setting 2024.  
> [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)  
> The sinks did not take a fixed share. The land sink went from 2.2 GtC in 2024 to 3.6 GtC in 2025. The land had been weakened by El Niño, a periodic warming of the tropical Pacific that shifts weather worldwide, and then recovered.  
> [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)  
> The land explains only part of the 3.6 GtC swing. The rest sits in other lines of the budget, which is why you check every line.

### Conceptual Why + Worked Example

**Why this works.** Carbon atoms are conserved. A carbon atom released into the air either stays there or moves to another store. So if you draw the accounting boundary around the air, the sources must equal the air increase plus what left. Any gap means your *figures* are imperfect. It does not mean carbon vanished.

**The data.** These come from the Global Carbon Budget 2026, a yearly scientific accounting (the version used here is a preprint, meaning peer review is not finished). Values are averages for 2016–2025, in GtC per year.

```mermaid
flowchart LR
    F["SOURCE<br/>Fossil fuels and cement<br/>10.0"] --> A["STOCK: carbon in the air<br/>gains 5.4 per year"]
    L["SOURCE<br/>Land clearing, net<br/>1.3"] --> A
    A --> O["SINK<br/>Ocean<br/>3.0"]
    A --> S["SINK<br/>Land vegetation and soils<br/>2.5"]
```

The figures are 10.0 ± 0.5 for fossil sources, 1.3 ± 0.7 for land use, 5.4 ± 0.02 for the air, 3.0 ± 0.6 for the ocean and 2.5 ± 0.8 for the land. Each ± is the authors' uncertainty: roughly a 2-in-3 chance the true value lies within it. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)

"Net" means one direction minus the reverse. The land-clearing line already subtracts the carbon that regrowing vegetation takes back up.

#### Worked solution

**Step 1. Draw the boundary around the air.**  
*Why:* it decides each sign. Anything crossing inward is a source, and anything crossing outward is a sink.

**Step 2. Put every term in one unit.**  
*Why:* you cannot add ppm to GtC. Here all five are already in GtC per year.

**Step 3. Add the sources.**

$$
10.0+1.3=11.3
$$

*Why:* this is everything that needs a destination.

**Step 4. Add the located destinations.**

$$
5.4+3.0+2.5=10.9
$$

*Why:* the air, ocean and land are each estimated *separately*, so comparing them with Step 3 is a real test.

**Step 5. Subtract, and name the gap.**

$$
11.3-10.9=+0.4\ \text{GtC per year unexplained}
$$

*Why:* a positive residual means more was emitted than you can locate (using these rounded figures). Do not quietly add it to a sink.

**Step 6. Compute the shares.**

| Destination | Calculation | Share of emissions |
| --- | --- | --- |
| Air (**airborne fraction**) | 5.4 ÷ 11.3 | 47.8% |
| Ocean | 3.0 ÷ 11.3 | 26.5% |
| Land | 2.5 ÷ 11.3 | 22.1% |
| Residual | 0.4 ÷ 11.3 | 3.5% |

The total is 99.9% because of rounding.

**Step 7. Judge the residual.**  
The gap of 0.4 is smaller than the uncertainty on several individual lines. It therefore cannot tell you *which* line is off. A small gap can also hide two larger errors that cancel.

#### Step the stock forward

This is a **what-if**, not a forecast: hold every flow at its 2016–2025 value and see what the air does.

```python
GtC_per_ppm = 2.124
air = 425.6 * GtC_per_ppm      # stock in GtC, starting from the 2025 average

fossil, land_use = 10.0, 1.3   # sources, GtC per year
ocean, land = 3.0, 2.5         # sinks, GtC per year
residual = 0.4                 # unexplained, kept visible on its own line

for year in range(2026, 2031):
    change = fossil + land_use - ocean - land - residual
    air = air + change         # ledger rule, one year at a time
    print(year, round(air / GtC_per_ppm, 1))
```

| Year | 2026 | 2027 | 2028 | 2029 | 2030 |
| --- | --- | --- | --- | --- | --- |
| ppm | 428.1 | 430.7 | 433.2 | 435.8 | 438.3 |

*Why keep `residual` in the code:* it reproduces the measured 5.4 GtC rise while showing that 0.4 of the bookkeeping is unexplained. Carrying it forward unchanged is itself an assumption.

### Faded Example

Now do the single year 2025. The first line is done for you.

| Term | 2025 value |
| --- | --- |
| Fossil | 10.5 GtC |
| Land clearing, net | 1.2 GtC |
| Air increase | 2.06 ppm |
| Ocean sink | 3.2 GtC |
| Land sink | 3.6 GtC |

> [!question] Fill the blanks
>
> 1. Total sources = 10.5 + 1.2 = **11.7 GtC**
> 2. Air increase in GtC = ______
> 3. Residual = ______
> 4. Airborne fraction = ______
> 5. In the loop, complete the update for a stock called `air`: `air = ______`

> [!check]- Answer & Why  
> 2. $2.06\times2.124\approx4.4$ GtC. Convert first, because the other terms are in GtC.  
> 3. $11.7-(4.4+3.2+3.6)=0.5$ GtC. The sources exceed the located destinations.  
> 4. $4.4\div11.7\approx38\%$. The denominator is *all* emissions, both fossil and land.  
> 5. `air = air + fossil + land_use - ocean - land - residual`. The new stock is the old stock plus inflows minus outflows, with the gap shown separately.
>
> The airborne fraction was about 38% in 2025 against 48% for the decade. The same procedure gave a different share, so the share is a *result* you calculate, not a constant of nature.

### Boundary Conditions & Failure Modes

**Failure 1: assuming the sinks keep a fixed share.** Sinks respond to conditions, including how much extra CO₂ is already in the air, temperature and rainfall. They do not read this year's emissions and take a set percentage. Climate change and climate variability together lowered the ocean sink by 8% and the land sink by 19% on average over 2016–2025, compared with what they would otherwise have been. Holding sinks fixed in GtC, as the loop above does, is also only an assumption. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)

**Failure 2: reading one year as the trend.** Just as one hot week is weather and not climate, one year's airborne fraction includes internal variability. Use multi-year averages for the underlying pattern.

**Failure 3: closure by construction.** If one term was calculated as "whatever is left over", the residual is zero automatically. That tests nothing.

**Failure 4: counting a flow twice.** Regrowth after human land use is already inside the net land-clearing line. The land sink deliberately leaves it out. A claim that subtracts that regrowth again has double-counted. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)

**Failure 5: changing the denominator.** Dividing the air increase by fossil emissions alone gives $5.4\div10.0=54\%$ instead of 48%. Always ask, "a fraction of *what*?"

**Failure 6: treating a sink as permanent storage.** A sink describes which way carbon moved during the period. It does not promise the carbon will stay there. A forest can take up carbon and later burn, so an offset claim cannot rest on uptake alone. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (figures invented for practice)  
> Over one decade:
>
> - Fossil emissions averaged 33 GtCO₂ per year.
> - Net land clearing averaged 1.2 GtC per year.
> - The concentration rose from 390 to 412 ppm.
> - The ocean sink averaged 2.5 GtC per year and the land sink 2.7 GtC per year.
>
> **(a)** Find the residual and the airborne fraction.  
> **(b)** Total emissions now jump to 12 GtC per year. Starting at 412 ppm, find the concentration after 3 years two ways: (i) sinks plus residual stay the same in GtC; (ii) the airborne fraction stays the same.  
> **(c)** Which one is correct?

> [!check]- Answer & Why  
> **(a)** Fossil: $33\div(44/12)=9.0$ GtC per year. Sources: $9.0+1.2=10.2$.  
> Air: $(412-390)\times2.124\div10\approx4.67$ GtC per year.  
> Residual: $10.2-(4.67+2.5+2.7)\approx0.33$ GtC per year.  
> Airborne fraction: $4.67\div10.2\approx46\%$.
>
> **(b) (i)** Carbon not staying in the air is $10.2-4.67=5.53$. The annual gain is $12-5.53=6.47$. Over 3 years that is $19.4$ GtC, or $9.1$ ppm, giving **about 421.1 ppm**.  
> **(ii)** The annual gain is $(4.67\div10.2)\times12\approx5.49$. Over 3 years that is $16.5$ GtC, or $7.8$ ppm, giving **about 419.8 ppm**.
>
> **(c)** Neither is established by the data given. Both are assumptions about how sinks behave. An honest answer reports which one was used and how much it matters (here about 1.3 ppm in 3 years).

> [!question] Transfer: audit this claim  
> The same 2026 report gives early estimates, in GtC: emissions 11.8, air increase 4.6, ocean sink 3.1, land sink 4.1.  
> [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)  
> A blog writes: "The budget closes perfectly, with zero residual. This proves the 4.1 land sink figure is right. And since regrowing forests take up carbon too, we can subtract their uptake from the 11.8 as well."
>
> Find the two errors. What one question would you ask about the land figure?

> [!check]- Answer & Why  
> **The arithmetic is fine:** $11.8-(4.6+3.1+4.1)=0$.
>
> **Error 1: the closure proves nothing.** The question to ask is, "Was the land sink estimated independently?" For 2026 it was not. The authors calculated it as the leftover from the other terms, so the imbalance is zero by construction. Any error in emissions, air or ocean has been pushed into the 4.1.  
> [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf)  
> **Error 2: double counting.** The land-clearing part of the 11.8 is already net of regrowth. Subtracting regrowth again credits the same uptake twice.

### Retention Anchors

**The routine:** boundary → one unit → add sources → add destinations → **name the gap** → compute the share → state your sink assumption.

**Invariant:** carbon is conserved. A residual is a gap in knowledge or data, not missing matter.

| When you see… | Ask… |
| --- | --- |
| "The budget balances exactly" | Was any term found by subtraction? |
| "Nature absorbs about half" | Half of what, over which years, and why would it stay half? |
| A mix of ppm, GtCO₂ and GtC | Have I converted before adding? |
| A forest subtracted from emissions | Is it already inside a net figure, and can the carbon come back out? |
| A forward projection | Are the sinks held as fixed amounts, fixed shares or something else? |

**Common trap:** treating the airborne fraction as a law. It is a measured ratio for a particular period.

*Data source: Friedlingstein et al., [Global Carbon Budget 2026](https://essd.copernicus.org/preprints/essd-2026-895/essd-2026-895.pdf), Earth System Science Data preprint, November 2026.*
