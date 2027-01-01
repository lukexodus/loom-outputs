## Methane and Friends: Comparing Unlike Pulses

### Advance Organizer

**Where you are:** You are building carbon balance sheets. This unit deals with a problem in those sheets: how to put different gases on one line.

**What you bring:**

- **Forcing** is the extra energy flow (in W/m²) that a change traps in the climate system.
- **Adjustment time** describes how quickly an *excess* of a gas in the air fades. Methane's excess fades with a time of about 12 years, while part of a CO₂ excess lingers for a very long time.

**Problem solved:** A report says two emissions are "equivalent." You will be able to work out what was made equal, over how many years, and what that hides.

---

> [!question] Entry Prediction  
> A landfill releases **100 tonnes of methane (CH₄)** once. A factory releases **2,700 tonnes of CO₂** once. A report lists both as "2,700 tonnes CO₂-equivalent" and calls their climate effects identical.
>
> Commit to an answer: Which release pushes harder on the climate during the first 20 years? Which pushes harder during years 21 to 100?

> [!check]- Answer & Why  
> **First 20 years:** the methane, by about **3 times**.  
> **Years 21 to 100:** the CO₂, by about **4 times**.
>
> The methane hits hard and then mostly disappears. The CO₂ pushes more gently for much longer. The two match only when you add up all the forcing over exactly 100 years.

---

### Concrete-to-Abstract Model

#### Step 1: Choose a measuring stick

A **pulse** is a one-off release. Define one unit of forcing:

> **1 U** = the forcing from one freshly released tonne of CO₂.

(1 U is tiny, about $1.7\times10^{-12}$ W/m² averaged over Earth.)

A fresh tonne of methane pushes with about **120 U**. This figure includes methane's knock-on effects, because its chemistry also adds other heat-absorbing gases. So tonne for tonne, fresh methane is far stronger. But its excess is steadily destroyed by chemical reactions in the air.

#### Step 2: Keep a yearly forcing ledger

These are rounded teaching values for **one tonne** of each gas, chosen to reproduce the estimates of the Intergovernmental Panel on Climate Change (IPCC). Each entry is the *average* forcing during that period.

| Period | Length | CH₄ forcing | CO₂ forcing |
| --- | --- | --- | --- |
| Years 1–10 | 10 years | 81 U | 0.79 U |
| Years 11–20 | 10 years | 35 U | 0.63 U |
| Years 21–100 | 80 years | 3.25 U | 0.48 U |

Now use amount = rate × time, and add. The totals are in **U·years**: forcing piled up over time.

| Total forcing | CH₄ | CO₂ |
| --- | --- | --- |
| Over 20 years | $810+350=1{,}160$ | $7.9+6.3=14.2$ |
| Over 100 years | $1{,}160+260=1{,}420$ | $14.2+38.4=52.6$ |

About **82%** of methane's 100-year total arrives in the first 20 years. For CO₂ it is only about **27%**.

#### Step 3: See the two pulses

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Methane forcing starts high and falls fast; CO2 forcing starts lower and persists. The curves cross near year 24." style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Yearly forcing: 100 t methane vs 2,700 t CO2</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M70 30 V300 H615" />  
<path d="M178 40 V300" stroke-dasharray="3 5" opacity="0.6" />  
<path d="M610 40 V300" stroke-dasharray="3 5" opacity="0.6" />  
</g>  
<polyline fill="none" stroke="`#e8710a`" stroke-width="3" points="70,40 97,130 124,189 151,227 178,252 205,269 232,280 286,291 340,296 394,298 502,300 610,300" />  
<polyline fill="none" stroke="`#2f7ed8`" stroke-width="3" stroke-dasharray="9 5" points="70,242 97,255 124,260 151,263 178,265 232,268 286,270 340,272 394,273 502,275 610,276" />  
<circle cx="200" cy="266" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor" font-size="13">  
<text x="70" y="20">Yearly forcing (U) (svg_diagram)</text>  
<text x="62" y="45" text-anchor="end">12,000</text>  
<text x="62" y="175" text-anchor="end">6,000</text>  
<text x="62" y="305" text-anchor="end">0</text>  
<text x="70" y="320" text-anchor="middle">0</text>  
<text x="178" y="320" text-anchor="middle">20</text>  
<text x="340" y="320" text-anchor="middle">50</text>  
<text x="610" y="320" text-anchor="middle">100</text>  
<text x="340" y="345" text-anchor="middle">Years after the release</text>  
<text x="120" y="110">100 t methane (solid)</text>  
<text x="380" y="255">2,700 t CO₂ (dashed)</text>  
<text x="210" y="235">curves cross near year 24</text>  
</g>  
</svg>

The **area under each curve** is its total forcing. Up to year 100, the two areas are equal (about 142,000 U·years each), yet their shapes are very different.

#### Step 4: Name the two behaviors

- A **short-lived gas** has an excess that mostly clears within the period you care about. Methane is one.
- A **long-lived gas** has an excess that largely persists through that period. CO₂ behaves this way over a century.

The difference is clearest when the release repeats **every year**:

| Release of 1 t every year | What happens to the excess in the air |
| --- | --- |
| Methane | Levels off near $1\times12=12$ t, where yearly clearing equals yearly input |
| CO₂ | Keeps piling up: the equivalent of about 53 t is present after 100 years, and still rising |

A steady methane source therefore holds up a roughly steady extra forcing. That is not harmless: the forcing lasts as long as the source does. If the source stops, most of the excess clears within about two decades.

#### Step 5: The invariant (the rule that always holds)

```mermaid
flowchart LR
  T["Tonnes released"] --> S["Extra gas in the air"]
  C["How fast the excess clears"] --> S
  S --> F["Forcing in each year"]
  P["Forcing strength per tonne"] --> F
  F --> A["Add up years 1 to H"]
  H["Chosen time horizon H"] --> A
  A --> R["Divide by the CO2 total for the same H"]
  R --> G["GWP for horizon H"]
```

**Global warming potential (GWP)** is a gas's added-up forcing divided by CO₂'s, for equal tonnes over the same number of years $H$:

$$
\text{GWP}(H)=\frac{\text{total forcing of 1 t of gas over } H \text{ years}}{\text{total forcing of 1 t of CO}_2 \text{ over } H \text{ years}}
$$

The adding up is an ordinary loop:

```
total = 0
for year in 1 to H:
    total = total + forcing[year]
```

From the ledger:

$$
\text{GWP}(20)=\frac{1160}{14.2}\approx 82 \qquad \text{GWP}(100)=\frac{1420}{52.6}\approx 27
$$

Multiplying tonnes of a gas by its GWP gives **CO₂-equivalent (CO₂e)**: the tonnes of CO₂ with the same *total forcing over that horizon*.

#### Step 6: The horizon is a choice

**Time-horizon choice** means picking $H$. A 20-year horizon gives more weight to near-term forcing. A 100-year horizon gives relatively more weight to long-lasting gases. Physics supplies the number for each horizon, but choosing which period matters most is a judgment.

IPCC Sixth Assessment Report (2021) central estimates:

| Gas | GWP(20) | GWP(100) |
| --- | --- | --- |
| Methane from fossil sources | 82.5 | 29.8 |
| Methane from non-fossil sources (cattle, wetlands, landfills) | about 80 | 27 |
| Nitrous oxide (lasts about a century) | 273 | 273 |

Fossil methane scores a little higher because, once destroyed, it leaves behind CO₂ made from geological carbon, which is new to the fast cycle. All these values carry substantial uncertainty; for methane it is roughly a third either way.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a flawed impact assessment

> *"Our pipeline leaks 400 t of fossil methane a year, which is 11,920 t CO₂e. The compressor station emits 15,000 t of CO₂ a year. Leaks are therefore the smaller climate concern."*

**1. Recover the hidden multiplier.** $11{,}920 \div 400 = 29.8$.  
*Why:* the report states tonnes and CO₂e, so division exposes the conversion it used.

**2. Identify the horizon.** 29.8 is the fossil methane value for **100 years**.  
*Why:* the report never says so, but the number does. As a guide, methane multipliers in the 20s or 30s signal 100 years, and values around 70 to 85 signal 20 years.

**3. Recalculate at the other horizon.** $400\times82.5=33{,}000$ t CO₂e.  
*Why:* this tests whether the conclusion depends on the choice.

**4. Compare.**

| Horizon | Leaks | Compressor CO₂ | Larger item |
| --- | --- | --- | --- |
| 100 years | 11,920 | 15,000 | Compressor |
| 20 years | 33,000 | 15,000 | **Leaks, 2.2 times** |

**5. State a repaired claim.** "Over 100 years the leaks total less than the compressor CO₂; over 20 years they total more than twice as much."  
*Why:* the ranking reverses, so the horizon must be stated.

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> *"Our landfill released 50 t of methane, equal to 4,000 t CO₂. That is double our bus fleet's 2,000 t of CO₂."*
>
> **Step 1 (done):** The multiplier is $4{,}000 \div 50 = 80$.  
> **Step 2:** Which horizon was used?  
> **Step 3:** Recalculate at the other horizon.  
> **Step 4:** Rewrite the claim honestly.

> [!check]- Answer & Why  
> **Step 2:** 20 years, because 80 matches non-fossil methane's GWP(20).  
> **Step 3:** $50\times27=1{,}350$ t CO₂e over 100 years.  
> **Step 4:** "The landfill's total forcing is twice the bus fleet's over 20 years, but about two thirds of it over 100 years."
>
> **Why:** neither calculation is wrong arithmetic. The error is presenting one horizon's ranking as if it held for all time.

#### Misconception repair

**Tempting idea:** "A tonne of CO₂e behaves the same whichever gas it came from."

**Why it tempts:** Tonnes normally are interchangeable, and CO₂e looks like an ordinary unit of mass.

**What is true:** CO₂e matches **one added-up total at one horizon**. It does not match:

- **Timing.** In the landfill and factory case, methane does about 3 times more in years 1–20 and about 4 times less in years 21–100.
- **Temperature at the end.** Temperature lags forcing and gradually responds as forcing fades. At year 100, a methane pulse leaves only about **one sixth to one quarter** as much warming as its GWP(100) "equivalent" CO₂ pulse.
- **Other horizons.** Change $H$ and the equality breaks.

So before accepting any CO₂e figure, ask: **Which gases? Which horizon? Which set of values?**

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why methane's GWP falls from about 82 to 27 when the horizon grows, even though methane's own total forcing *increases* from 1,160 to 1,420.

> [!check]- Answer & Why  
> Methane's excess is mostly gone after a few decades, so its total barely grows after year 20 (only about 1.2 times larger). CO₂'s excess persists, so the total in the denominator keeps growing (about 3.7 times larger). The ratio falls because the **bottom grows much faster than the top**.

> [!question] 2. Transfer to a new gas  
> A refrigerant gas leaks from a cooling system. For **1 tonne**, its total forcing is **58,800 U·years** over 20 years and **80,300 U·years** over 100 years.
>
> A company says: *"Our 1 t leak is 1,530 t CO₂e, so it affects the climate exactly like releasing 1,530 t of CO₂."*
>
> (a) Find both GWPs. (b) Is this gas short-lived or long-lived on a century scale? (c) Which horizon did the company use? (d) Repair the claim.

> [!check]- Answer & Why  
> **(a)** GWP(20) $=58{,}800\div14.2\approx4{,}140$. GWP(100) $=80{,}300\div52.6\approx1{,}530$.
>
> **(b)** Short-lived. Its GWP drops sharply at the longer horizon, and its total grows only about 1.4 times while CO₂'s grows about 3.7 times. Its excess is therefore fading much faster than CO₂'s. (These figures match the common refrigerant HFC-134a.)
>
> **(c)** 100 years.
>
> **(d)** "Over 100 years, this leak's total forcing matches that of 1,530 t of CO₂. Over 20 years it matches about 4,140 t. The timing of the warming differs from a CO₂ release."
>
> **Why:** a gas can be short-lived and still have a very large GWP, because strength per tonne and how long the excess lasts are separate properties.

---

### Retention Anchors

**Core primitives**

- **Short- vs. long-lived:** does the excess largely clear within the period you care about?
- **GWP(H):** added-up forcing of a gas divided by CO₂'s, for equal tonnes over H years.
- **Time horizon:** a choice that must be stated.

**Causal edges**

- Strong per tonne and fast clearing → forcing concentrated early.
- Longer horizon → short-lived gas gets a smaller GWP.
- Steady methane source → excess levels off; steady CO₂ source → excess keeps building.

**Boundary conditions**

- CO₂e equates total forcing over one horizon, **not** yearly forcing or temperature.
- GWP values are estimates for small releases into roughly today's air, and they differ slightly between IPCC reports.

**One-line habit:** Divide CO₂e by tonnes of gas, find the hidden horizon, and check whether the other horizon changes the conclusion.
