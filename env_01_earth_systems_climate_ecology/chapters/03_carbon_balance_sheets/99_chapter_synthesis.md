## Chapter 3 Synthesis: Carbon Balance Sheets

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Rock and fossil stores"] -->|"fossil burning, cement"| A["Carbon added to air"]
    L["Plants and soils"] -->|"land clearing"| A
    A -->|"net uptake"| L
    A -->|"net uptake"| O["Ocean"]

    A --> U["Convert ppm, GtCO2, GtC into one unit"]
    U --> B["Budget: sources = air + ocean + land + gap"]

    A --> X["Excess: fast early drop, then long tail"]
    X -->|"very slow: seafloor carbonate, rock weathering"| R

    E["Annual CO2 emissions"] -->|"add up over time"| C["Cumulative CO2"]
    C -->|"roughly proportional"| T["Global warming"]
    C -->|"warming left divided by k"| RB["Remaining budget"]

    Z["Net-zero CO2"] -->|"tally stops rising"| C
    Z -->|"sinks continue, so concentration falls"| F["Forcing F falls"]
    Z -->|"ocean catches up"| N["Heat uptake N falls"]
    F --> T
    N --> T

    M["Methane and other gases"] -->|"add their own forcing"| T
    M -->|"compare using a stated horizon"| G["CO2e"]
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when… | Use B when… | Failure if you swap them |
| --- | --- | --- | --- |
| **Gross flux** vs **net change** | Asking how fast carbon is exchanged | Asking whether a store is growing | "Human emissions are small beside natural flows, so they don't matter" |
| **Fast cycle** vs **geological stores** | Tracking moves among air, ocean, plants and soils | Tracking fossil carbon leaving rock | Treating a new forest as fossil carbon put back underground |
| **GtC** vs **GtCO₂** | Counting carbon atoms across stores | Reporting the mass of the gas | Being wrong by a factor of about 3.67 |
| **Residence time** vs **adjustment time** | Asking how long a molecule stays | Asking how long the extra amount lasts | "Added CO₂ is gone in a few years" |
| **Annual emissions** vs **cumulative emissions** | Asking how fast the tally is growing | Asking how much CO₂-driven warming has built up | "Flat emissions mean flat temperature" |
| **Measured term** vs **residual** | The quantity was estimated independently | It was obtained by subtraction | Calling a forced balance proof that the data agree |
| **Net-zero CO₂** vs **constant concentration** | Human CO₂ sources and removals balance | The amount in the air is held fixed | Expecting the same later warming from both |
| **GWP20** vs **GWP100** | Near-term forcing is the concern | A century-scale total is the concern | A ranking that flips without anyone saying why |

### Interleaved Practice Set

All scenario figures below are illustrative, not measurements for a particular year.

> [!question] 1. The year-end ledger  
> In one year, fossil and cement emissions are 37 GtCO₂ and land clearing releases 1.1 GtC. The air gains 2.5 ppm, the ocean takes up 2.9 GtC and the land sink takes up 2.6 GtC.
>
> Close the budget, find the airborne fraction, and respond to the claim: "The sinks got rid of 5.5 GtC."

> [!check]- Answer & Why  
> **One unit first (GtC):**
>
> - Fossil and cement: 37 × 12/44 ≈ 10.1
> - Total sources: 10.1 + 1.1 = **11.2**
> - Air: 2.5 × 2.124 ≈ 5.3
> - Total destinations: 5.3 + 2.9 + 2.6 = **10.8**
>
> **Gap:** 11.2 − 10.8 = **0.4 GtC**. This is a mismatch in data or understanding. Name it instead of quietly adding it to a sink.
>
> **Airborne fraction:** 5.3 / 11.2 ≈ **0.47** for this year only. It is not a law.
>
> **The claim:** the carbon was not got rid of. It moved into the ocean and land, which remain part of the fast cycle.

> [!question] 2. The four-year argument  
> A friend says: "The air holds about 900 GtC and about 210 GtC leaves it each year. So CO₂ lasts about four years, and if we stopped emitting, the extra would be gone by then."
>
> Which part is right, and which part fails?

> [!check]- Answer & Why  
> **Right:** 900 / 210 ≈ 4 years is a fair estimate of **residence time**, how long a typical molecule stays in the air before swapping out.
>
> **Wrong:** this says nothing about how fast the **excess** shrinks. The 210 GtC is a gross outflow, and large flows also come back in. Molecules trade places while the pile stays taller.
>
> After emissions stop, the excess would fall quickly at first as ocean and land take up more than they release, then more slowly. Part of it would persist for thousands of years.

> [!question] 3. Two roads from 40  
> Assume $k$ = 0.45 °C per 1000 GtCO₂, 0.3 °C of warming left before a chosen limit, and current emissions of 40 GtCO₂ per year. Ignore changes in other gases.
>
> (a) What is the remaining budget?  
> (b) How long does it last at a constant rate?  
> (c) Does a straight-line fall from 40 to zero over 30 years stay within it?

> [!check]- Answer & Why  
> **(a)** 0.3 / 0.45 × 1000 ≈ **670 GtCO₂**, or about 180 GtC.
>
> **(b)** 670 / 40 ≈ **17 years**.
>
> **(c)** The total is the area of a triangle: ½ × 40 × 30 = **600 GtCO₂**. That is within budget, adding about 0.27 °C.
>
> **Why:** the same starting rate gives different outcomes because the cumulative total depends on the whole path. Reaching zero in year 30 is compatible with a budget that would last only 17 years at today's rate.
>
> **Caveat:** this straight-line estimate is not a guarantee. A real budget must state its odds, start date and assumptions about other gases.

> [!question] 4. Which cut is bigger?  
> A city can fund one of two one-time cuts: **1 Mt of methane** or **50 Mt of CO₂**. Use GWP20 ≈ 80 and GWP100 ≈ 30. Which is larger?

> [!check]- Answer & Why
>
| Horizon | Methane cut in CO₂e | Compared with 50 Mt CO₂ |
| --- | --- | --- |
| 20 years | 80 Mt | Methane cut is larger |
| 100 years | 30 Mt | CO₂ cut is larger |
>
> **Why:** methane forces strongly but mostly clears within a few decades, while part of a CO₂ pulse lingers far longer. The answer depends on which horizon serves the goal, so the city should state it. Neither CO₂e figure tells you the temperature in a particular year.

### Novel Transfer Challenge

> [!question] The island's permanent promise  
> The fictional Republic of Verano announces: "From 2030 we are net zero forever. Our influence on warming ends, and our share of the atmosphere returns to how it was."
>
> Its plan:
>
> - Fossil emissions stay at **6 MtCO₂ per year** indefinitely.
> - A new forest planted by 2030 absorbs **6 MtCO₂ per year** for 30 years, then matures and its net uptake falls to about zero.
> - Landfills keep emitting **0.1 Mt of methane per year**.
>
> Audit the promise. What holds, what fails, and what would you change?

> [!check]- Answer & Why  
> **What holds (conditionally):** from 2030 to 2060, CO₂ sources and deliberate uptake balance, if the measurements are sound and the uptake is not counted twice.
>
> **What fails:**
>
> 1. **"Forever":** after 2060 the uptake stops but the fossil source continues. From 2060 to 2080 alone, net emissions add 6 × 20 = **120 MtCO₂**.
> 2. **Storage:** the forest holds 180 MtCO₂, about 49 MtC, in the fast cycle. Fire, disease or clearing can return it to the air. The fossil carbon has not gone back to rock.
> 3. **Methane:** it is outside a CO₂-only balance. It equals about 3 MtCO₂e per year using GWP100, or 8 using GWP20. A long-steady methane source adds little *further* warming, but it keeps sustaining the warming it already causes.
> 4. **"Returns to how it was":** net zero does not erase earlier emissions. A long tail remains, and seas, ice and ecosystems respond on their own timescales.
>
> **What to change:**
>
> - Cut fossil emissions toward zero.
> - Match any remaining fossil CO₂ with durable removal.
> - Cut landfill methane.
> - Report each gas separately and state the CO₂e horizon.
> - Monitor the forest and account for any losses.
>
> **A supportable statement:** "We plan to balance our CO₂ emissions with forest uptake from 2030 to 2060, provided the forest survives. This excludes methane and does not yet provide a lasting net-zero path."
