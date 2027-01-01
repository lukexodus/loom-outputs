## The Slow Ocean: Lag and Warming in the Pipeline

### Advance Organizer

**Where you are.** You can already calculate where a warming planet ends up. This unit asks how long it takes to get there.

**Two refreshers:**

- **Equilibrium warming** = forcing ÷ restoring strength. It is the warming at which the extra heat lost matches the forcing.
- **A simulation** steps a stock through time: new stock = old stock + (inflow − outflow) × time step.

**The problem.** "Forcing ÷ restoring strength" contains no time. A projection, a policy claim or a cooling proposal can quote the right destination and still be badly wrong about what a thermometer will read in a given year.

> [!question] Entry Prediction  
> A forcing of $3\ \text{W/m}^2$ switches on all at once and then stays **exactly constant**. The restoring strength is $1\ \text{W/m}^2$ per °C, so the equilibrium warming is 3 °C. The heat goes into the top 80 m of an ocean.
>
> What has the warming reached after 10 years?
>
> - **A.** 3 °C, because it got there almost at once.
> - **B.** 3 °C, after climbing in a straight line and arriving at year 10.
> - **C.** About 2 °C, and still climbing.
>
> Commit to one, with a reason, before opening the answer.

> [!check]- Answer & Why  
> **C.** The ocean needs a great deal of heat to warm, so it cannot jump (ruling out A). As it warms it also sends more heat to space, so less is left over to warm it further. Each year's rise is smaller than the last (ruling out B). You will calculate 1.95 °C below.

---

### Concrete-to-Abstract Model

#### Concrete: a pot on a stove

Turn a burner up under a large pot of water. Moving the knob takes one second. The water keeps warming for many minutes afterwards, with the knob untouched. A fuller pot takes longer.

The knob is the **forcing**, and the water is the **ocean**. The analogy breaks in one place: Earth has no new burner underneath. Forcing from added CO₂ works by reducing the heat that escapes, so the surplus builds up.

#### How much heat does warming take?

**Heat capacity** is the energy needed to warm something by 1 °C. More material means a larger heat capacity.

Picture one square metre of the planet's surface, with all the air above it and the top 80 m of ocean below it.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A tall air column above a patch of sea and a short water column below it, with the water's heat store drawn much larger than the air's.](Attachments/ch02_it05_v1.webp)
*Same footprint: the top ocean layer is far shorter than the air column but holds far more heat per degree.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

| Under or over 1 m² | Heat needed to warm it 1 °C |
| --- | --- |
| Whole air column | about 10 million J |
| 1 m³ of seawater (1 m deep) | about 4 million J |
| Top 80 m of ocean | about $80 \times 4 = 320$ million J |

The top ocean layer holds about **30 times** as much heat per degree as all the air above it. Across the real planet, the ocean has taken up roughly 90% of the extra heat gathered in recent decades.

#### A handier unit

One watt per square metre flowing for one year delivers about 32 million J to each square metre (amount = rate × time). Call that 1 **watt-year per m²**.

So the 80 m layer has a heat capacity $C$ of about

$$
C = \frac{320 \text{ million J}}{32 \text{ million J}} = 10\ \text{watt-years per m}^2 \text{ per °C}
$$

This gives a simple rule: **a leftover inflow of $10\ \text{W/m}^2$ for one year would warm the layer by 10 °C, and $1\ \text{W/m}^2$ warms it by 0.1 °C.**

#### Representational: the ledger

Here $\Delta T$ means warming above the starting temperature, and $\lambda$ (the Greek letter "lambda") is the restoring strength.

The loop is balancing. Heat fills the store, the store warms, and a warmer surface glows harder. That larger glow drains more of the inflow.

#### Abstract: the invariant

The leftover inflow is the **energy imbalance**, $N$:

$$
N = F - \lambda\,\Delta T
$$

Each time step of length $\Delta t$ turns that leftover into warming:

$$
\Delta T_{\text{new}} = \Delta T + \frac{N \times \Delta t}{C}
$$

This splits "warming" into two different numbers:

| Term | Meaning | Imbalance |
| --- | --- | --- |
| **Transient warming** | Warming reached at a particular moment, while still on the way | Not zero |
| **Equilibrium warming** | Warming once inflow and outflow match: $F \div \lambda$ | Zero |

The delay between a change in forcing and the temperature catching up is **thermal lag**. The gap still to be covered is the **warming in the pipeline**:

$$
\text{pipeline} = \frac{F}{\lambda} - \Delta T = \frac{F - \lambda\,\Delta T}{\lambda} = \frac{N}{\lambda}
$$

So if forcing stays constant, a planet that is still gaining heat still has warming to come.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: step the ocean by hand

**Setup:** $F = 3$, $\lambda = 1$, $C = 10$, $\Delta t = 1$ year. These are illustrative round values.

| Year | Warming at start (°C) | Outflow $\lambda\Delta T$ | Imbalance $N$ | Warming added | Warming at end (°C) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.00 | 0.00 | 3.00 | 0.30 | 0.30 |
| 2 | 0.30 | 0.30 | 2.70 | 0.27 | 0.57 |
| 3 | 0.57 | 0.57 | 2.43 | 0.24 | 0.81 |

**Why each move happens:**

1. **Outflow first.** It depends on how warm the ocean is *now*. In year 1 there is no extra warmth, so no extra outflow.
2. **Subtract to get the imbalance.** Only the leftover heat stays in the store.
3. **Divide by heat capacity.** This converts stored heat into degrees.
4. **Carry the result forward.** The warmer ocean loses more next year, so the next rise is smaller.

#### The same steps as code

```python
F = 3.0      # forcing, W/m² (switched on at the start, then never changed)
lam = 1.0    # restoring strength, W/m² per °C
C = 10.0     # heat capacity, watt-years per m² per °C
T = 0.0      # warming so far, °C
dt = 1       # length of one step, years

for year in range(1, 101):      # years 1 to 100
    N = F - lam * T             # leftover inflow
    T = T + N * dt / C          # leftover heat becomes warming
    if year in [1, 2, 3, 10, 20, 30, 50, 100]:
        print(year, round(T, 2), round(F - lam * T, 2))
```

Notice that `F` never changes inside the loop, but `T` does.

| Year | Transient warming (°C) | Imbalance left (W/m²) | Pipeline $N/\lambda$ (°C) |
| --- | --- | --- | --- |
| 1 | 0.30 | 2.70 | 2.70 |
| 10 | 1.95 | 1.05 | 1.05 |
| 20 | 2.64 | 0.36 | 0.36 |
| 30 | 2.87 | 0.13 | 0.13 |
| 50 | 2.98 | 0.02 | 0.02 |
| 100 | 3.00 | 0.00 | 0.00 |

**Target vs. actual warming (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Target warming jumps to 3 degrees at year 0 while actual warming climbs gradually toward it (svg_diagram)" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13" fill="currentColor">   
<title>Step in forcing and lagged warming (svg_diagram)</title>   
<line x1="73" y1="280" x2="600" y2="280" stroke="currentColor" />   
<line x1="73" y1="40" x2="73" y2="280" stroke="currentColor" />   
<text x="62" y="284" text-anchor="end">0</text>   
<text x="62" y="214" text-anchor="end">1</text>   
<text x="62" y="144" text-anchor="end">2</text>   
<text x="62" y="74" text-anchor="end">3</text>   
<text x="120" y="298" text-anchor="middle">0</text>   
<text x="214" y="298" text-anchor="middle">10</text>   
<text x="308" y="298" text-anchor="middle">20</text>   
<text x="402" y="298" text-anchor="middle">30</text>   
<text x="496" y="298" text-anchor="middle">40</text>   
<text x="590" y="298" text-anchor="middle">50</text>   
<text x="355" y="322" text-anchor="middle">years after forcing switches on</text>   
<text x="20" y="28">warming (°C)</text>   
<polyline points="73,280 120,280 120,70 590,70" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />   
<polyline points="73,280 120,280 129,259 139,240 148,223 167,194 186,170 214,143 261,113 308,96 402,79 496,73 590,71" fill="none" stroke="`#2b7bba`" stroke-width="3.5" />   
<line x1="214" y1="143" x2="214" y2="70" stroke="`#d9534f`" stroke-width="2.5" />   
<text x="207" y="96" text-anchor="end" fill="`#d9534f`">pipeline</text>   
<text x="207" y="113" text-anchor="end" fill="`#d9534f`">1.05 °C</text>   
<text x="380" y="58">target F ÷ λ (jumps at once)</text>   
<text x="380" y="112" fill="`#2b7bba`">actual warming (lags)</text>   
</svg>

The dashed line finishes changing at year 0. The solid line is still climbing decades later.

The pace is set by $C \div \lambda$, here $10 \div 1 = 10$ years. After about that long, roughly two-thirds of the journey is done. A larger $C$ stretches the curve out sideways.

> [!question] Faded step 1: finish year 2  
> New values: $F = 2.5$, $\lambda = 1.25$, $C = 10$.
>
| Year | Start | Outflow | $N$ | Added | End |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.00 | 0.00 | 2.50 | 0.25 | 0.25 |
| 2 | 0.25 | ? | ? | ? | ? |
>
> Then give the equilibrium warming and the pipeline after year 2.

> [!check]- Answer & Why
>
> - Outflow: $1.25 \times 0.25 = 0.31$.
> - Imbalance: $2.50 - 0.31 = 2.19$.
> - Added: $2.19 \div 10 = 0.22$.
> - End: $0.25 + 0.22 = 0.47$ °C.
>
> Equilibrium warming is $2.5 \div 1.25 = 2.0$ °C, so the pipeline is $2.0 - 0.47 = 1.53$ °C.
>
> Cross-check: the imbalance *after* year 2 is $2.5 - 1.25 \times 0.47 = 1.91$, and $1.91 \div 1.25 = 1.53$. Divide by $\lambda$, because the pipeline is in degrees and the imbalance is in W/m².

> [!question] Faded step 2: deepen the ocean  
> In the code, keep `F = 3.0` and `lam = 1.0` but set `C = 20.0` (a 160 m layer). Predict the warming after years 1 and 2, and the final warming.

> [!check]- Answer & Why
>
> - Year 1: $3 \div 20 = 0.15$ °C.
> - Year 2: $0.15 + (3 - 0.15) \div 20 = 0.29$ °C.
> - Final: still $3 \div 1 = 3$ °C.
>
> Heat capacity changes **how fast**, not **how far**. $C$ does not appear in $F \div \lambda$.

#### Misconception repair: "Temperature responds instantly and fully to forcing"

It seems natural, because a lamp brightens the moment you turn its switch. But temperature here depends on **stored heat**, and a store can only fill at the rate heat flows in.

Check the energy bill. Warming the 80 m layer by 3 °C takes $3 \times 320 = 960$ million J per m². The forcing supplies 3 J each second to each m². Even if *none* of it escaped, filling the store would take 320 million seconds, or about 10 years. Since outflow grows along the way, the real approach takes longer still. An instant jump would break conservation of energy.

| Tempting claim | Ledger correction |
| --- | --- |
| "Forcing stopped rising, so warming stopped." | Warming stops when the **imbalance** is zero, not when forcing stops changing. |
| "Pipeline warming is hidden heat waiting to escape the ocean." | It is heat **not yet gained**. It arrives only while inflow still exceeds outflow. |
| "Warming so far shows the full effect of the forcing." | Warming so far is transient. With a positive imbalance, the equilibrium value is higher. |

#### Where this model stops

- **Forcing is assumed to be held constant.** Do not read this as "warming must continue if humans stop releasing CO₂." That depends on what then happens to the forcing, which this model does not calculate.
- **The real ocean has more than one speed.** The top layer responds over years to decades, while deep water takes centuries. The real finish is much slower than this single layer shows.
- **The restoring strength is uncertain** and may not stay fixed over long periods. That is one reason sensitivity is quoted as a range.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In no more than four sentences, explain why temperature keeps rising after forcing has stopped changing, and why the rise gets slower.

> [!check]- Answer & Why  
> A model answer: *When forcing steps up and holds, inflow exceeds outflow, so heat keeps collecting in the ocean. The ocean's large heat capacity means this takes a long time to raise its temperature. As it warms, it loses more heat to space, so the imbalance shrinks. Each step therefore adds less, until the imbalance reaches zero.*
>
> A complete answer links all three: **leftover inflow**, **heat capacity** and **rising outflow**. "The ocean is slow" names the lag without explaining it.

> [!question] 2. Audit a projection  
> A consultant's report concerns a hypothetical future period in which forcing is held constant:
>
> - Warming so far is 1.5 °C.
> - Ocean measurements show the planet still gaining heat at $0.6\ \text{W/m}^2$.
> - The restoring strength is between 1.0 and $1.5\ \text{W/m}^2$ per °C.
>
> The report concludes: "Forcing is flat, so 1.5 °C is final. A slower ocean would also lower the final figure." Evaluate both claims with numbers where you can.

> [!check]- Answer & Why  
> **Claim 1 is false.** A gain of $0.6\ \text{W/m}^2$ means the imbalance is not zero. The pipeline is $0.6 \div 1.5 = 0.4$ °C to $0.6 \div 1.0 = 0.6$ °C, so equilibrium warming is about **1.9 to 2.1 °C**.
>
> **Claim 2 is false.** A slower ocean (larger $C$) delays the arrival. It does not change $F \div \lambda$.
>
> **State the conditions:** these figures assume constant forcing and a restoring strength that stays within the quoted range.

> [!question] 3. Transfer: a sunshade proposal  
> A proposal would block enough sunlight to cancel a forcing completely. At that moment warming is 2.0 °C, with $\lambda = 1$ and $C = 10$. A brochure promises, "Temperatures return to normal the first year." Calculate the warming after one year and judge the promise.

> [!check]- Answer & Why  
> With the forcing cancelled, the net $F = 0$, so $N = 0 - 1 \times 2.0 = -2.0\ \text{W/m}^2$. After one year the warming is $2.0 + (-2.0 \div 10) = $ **1.8 °C**.
>
> The promise is false. Lag works in both directions: a store that fills slowly also drains slowly. The negative imbalance means the ocean is losing heat, but it has years of stored surplus to shed.

---

### Retention Anchors

**Core primitives**

- **Heat capacity:** energy needed to warm something by 1 °C.
- **Thermal lag:** temperature trails a change in forcing because heat takes time to build up or drain.
- **Transient warming:** warming reached so far, while the imbalance is not zero.
- **Equilibrium warming:** $F \div \lambda$, reached when the imbalance is zero.

**Causal edges**

- Forcing steps up → imbalance → ocean gains heat → temperature rises → more heat lost → imbalance shrinks.
- Larger heat capacity → slower change, same destination.
- With constant forcing, pipeline warming = imbalance ÷ restoring strength.

**Boundary conditions**

- The pipeline formula assumes constant forcing and constant restoring strength.
- A single ocean layer shows the shape of the lag, not the full centuries-long finish.

**Next:** this unit's warming curve is perfectly smooth, but real thermometer readings are jagged. The next unit explains how both can be true.
