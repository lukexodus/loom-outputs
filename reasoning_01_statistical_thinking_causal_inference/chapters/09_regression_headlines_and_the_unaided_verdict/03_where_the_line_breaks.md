## Where the Line Breaks

### Advance Organizer

In *The Line Through the Cloud* you saw that a fitted line is a smoothed average of Y at each X, and that its slope is rise over run.

A headline usually keeps only the slope: "each extra unit of X goes with this much more Y." This unit shows three ways that one number can mislead:

- The claim reaches past the data.
- The real pattern bends.
- One unusual point drives the line.

You can check all three by hand. The next unit turns from the shape of the line to what went into it.

> [!question] Entry Prediction  
> A gardener randomly assigns plots to get 0, 2 or 4 scoops of fertilizer. Average tomato yields are 10, 18 and 26 kg per plot.
>
> A headline says: "Each scoop adds 4 kg, so 10 scoops will give 50 kg."
>
> Pick one before opening the answer: **(A)** about 50 kg, **(B)** less than 50 kg, **(C)** this study does not tell us.

> [!check]- Answer & Why  
> **C.** The arithmetic $10 + 4 \times 10 = 50$ is correct, but no plot got more than 4 scoops. Nothing in the study shows what happens at 10.
>
> You may suspect B, since too much fertilizer can damage plants. That is a sensible worry from outside knowledge, but this study neither confirms nor measures it.

### Intuition to Formalism (Concreteness Fading)

#### 1. Reaching past the data

Suppose a second trial later tests larger doses under the same conditions.

| Scoops | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Line's forecast, $10 + 4 \times$ scoops (kg) | 10 | 18 | 26 | 34 | 42 | 50 |
| Measured average (kg) | 10 | 18 | 26 | 30 | 28 | 20 |
| Forecast minus measured | 0 | 0 | 0 | 4 | 14 | 30 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="A straight line fitted on 0 to 4 scoops is extended to 10 scoops, while later measurements rise, peak and fall">  
<title>Line stretched past the data (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="345" fill="`#ffffff`" />  
<rect x="60" y="40" width="168" height="250" fill="`#e3f2e1`" />  
<line x1="60" y1="290" x2="490" y2="290" stroke="`#333333`" />  
<line x1="60" y1="290" x2="60" y2="30" stroke="`#333333`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="290" y="18" text-anchor="middle" font-size="14">Stretched line vs. second trial (svg_diagram)</text>  
<text x="10" y="22">kg per plot</text>  
<text x="270" y="334" text-anchor="middle">Fertilizer (scoops per plot)</text>  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="144" y="308" text-anchor="middle">2</text>  
<text x="228" y="308" text-anchor="middle">4</text>  
<text x="312" y="308" text-anchor="middle">6</text>  
<text x="396" y="308" text-anchor="middle">8</text>  
<text x="480" y="308" text-anchor="middle">10</text>  
<text x="52" y="244" text-anchor="end">10</text>  
<text x="52" y="194" text-anchor="end">20</text>  
<text x="52" y="144" text-anchor="end">30</text>  
<text x="52" y="94" text-anchor="end">40</text>  
<text x="52" y="44" text-anchor="end">50</text>  
<text x="144" y="60" text-anchor="middle">first trial: 0 to 4</text>  
<text x="468" y="40" text-anchor="end">line says 50</text>  
<text x="488" y="214" text-anchor="end">measured: 20</text>  
</g>  
<line x1="60" y1="240" x2="228" y2="160" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="228" y1="160" x2="480" y2="40" stroke="`#1f5fbf`" stroke-width="3" stroke-dasharray="7,6" />  
<polyline points="228,160 312,140 396,150 480,190" fill="none" stroke="`#d95f02`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="60" cy="240" r="5" /><circle cx="144" cy="200" r="5" /><circle cx="228" cy="160" r="5" /></g>  
<g fill="`#d95f02`"><circle cx="312" cy="140" r="5" /><circle cx="396" cy="150" r="5" /><circle cx="480" cy="190" r="5" /></g>  
</svg>

**Extrapolating beyond the data** means using a line to say something about X values smaller or larger than any it was built from. Here the data cover 0 to 4 scoops, and the 10-scoop claim is far outside.

The causal diagram shows why random assignment does not rescue the claim:

```mermaid
flowchart LR
    R["Random draw"] -->|"sets the dose"| F["Fertilizer dose, 0 to 4 scoops"]
    F -->|"changing dose shifts yield"| Y["Tomato yield"]
    O["Soil, sun, other traits"] --> Y
```

The random draw cuts other arrows into the dose, so the effect within 0 to 4 scoops is causal. But the arrow from dose to yield has **no shape**. It does not say the effect stays 4 kg per scoop at every dose.

#### 2. A bend forced straight

Now students are randomly assigned to rooms at five temperatures and solve puzzles.

| Room temperature (°C) | 14 | 18 | 22 | 26 | 30 |
| --- | --- | --- | --- | --- | --- |
| Average score | 40 | 70 | 80 | 70 | 40 |
| Best straight line | 60 | 60 | 60 | 60 | 60 |
| Score minus line | −20 | +10 | +20 | +10 | −20 |

The straight line is flat because each rise on the cool side is matched by a fall on the warm side. A headline could announce "temperature makes no difference," yet moving from 14 °C to 22 °C doubles the average score.

A **curved relationship forced straight** is a bending pattern summarized by one slope. The same results can give three different headlines:

| Rooms studied | Slope (points per degree) | Tempting headline |
| --- | --- | --- |
| 14 to 22 °C only | +5 | "Warmer is better" |
| 22 to 30 °C only | −5 | "Warmer is worse" |
| All five | 0 | "Temperature does not matter" |

The clue is in the last row of the first table. The gaps run below, above, above, above, below. Scattered luck tends to mix the signs without such an orderly arc.

**Hand check:** group X into bands, average Y in each band, and see whether each step up in X changes Y by about the same amount.

#### 3. One point that pulls

A chain reports: "Each extra $1,000 of ads goes with $2,000 more in weekly sales."

| Store | A | B | C | D | Flagship |
| --- | --- | --- | --- | --- | --- |
| Ad spend ($ thousands) | 1 | 1 | 3 | 3 | 12 |
| Weekly sales ($ thousands) | 4 | 6 | 4 | 6 | 26 |

The line a computer fits to all five is $\text{sales} = 1.2 + 2 \times \text{ads}$. Now cover the flagship with your thumb. The other stores average 5 at an ad spend of 1, and 5 at an ad spend of 3. Their slope is **zero**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Four clustered stores show a flat line; adding one far flagship store produces a steep line">  
<title>One far store tilts the line (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="345" fill="`#ffffff`" />  
<line x1="60" y1="290" x2="490" y2="290" stroke="`#333333`" />  
<line x1="60" y1="290" x2="60" y2="35" stroke="`#333333`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="280" y="20" text-anchor="middle" font-size="14">One far store tilts the line (svg_diagram)</text>  
<text x="10" y="28">Sales</text>  
<text x="270" y="334" text-anchor="middle">Ad spend (thousands)</text>  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="120" y="308" text-anchor="middle">2</text>  
<text x="180" y="308" text-anchor="middle">4</text>  
<text x="240" y="308" text-anchor="middle">6</text>  
<text x="300" y="308" text-anchor="middle">8</text>  
<text x="360" y="308" text-anchor="middle">10</text>  
<text x="420" y="308" text-anchor="middle">12</text>  
<text x="480" y="308" text-anchor="middle">14</text>  
<text x="52" y="204" text-anchor="end">10</text>  
<text x="52" y="114" text-anchor="end">20</text>  
<text x="408" y="52" text-anchor="end">flagship (12, 26)</text>  
<text x="245" y="148" text-anchor="end">all 5 stores: slope 2</text>  
<text x="290" y="266">4 small stores: slope 0</text>  
</g>  
<line x1="75" y1="245" x2="435" y2="245" stroke="`#d95f02`" stroke-width="3" stroke-dasharray="7,6" />  
<line x1="60" y1="279.2" x2="435" y2="54.2" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#222222`"><circle cx="90" cy="254" r="5" /><circle cx="90" cy="236" r="5" /><circle cx="150" cy="254" r="5" /><circle cx="150" cy="236" r="5" /><circle cx="420" cy="56" r="5" /></g>  
</svg>

An **outlier** is a point far from the rest. Its **pull** is how much it changes the line. A point far out along X works like a hand on the end of a seesaw: a small group near the middle cannot resist the tilt.

Position matters. If that store had sales of 26 but an ad spend of 2, in the middle of the others, the slope would stay zero. The whole line would just shift up from 5 to 9.2.

#### The abstract rule

A slope is a summary of particular points. Trust its reading only as far as those points support it:

- **Range:** is the claimed X inside the values observed, with data near it?
- **Shape:** do equal steps in X bring roughly equal changes in average Y?
- **Pull:** does the slope survive covering any single unusual point?

The ad example also shows why "inside the range" needs "with data near it." No store spent between 3 and 12, so a forecast at 7 rests on nothing measured there.

### First-Principles Mechanism & Misconceptions

**Why the arithmetic never warns you.** The equation accepts any X and returns a number. The real process that turns X into Y can level off, reverse or hit a physical limit where you have no points. The line carries no record of where its data stopped.

#### Worked example

> A survey of adults taking 2,000 to 8,000 steps a day finds average sick days per year of 14 at 2,000 steps, 8 at 5,000 and 2 at 8,000. Headline: "Walk 30,000 steps and you will never be sick."

| Step | Work | Why this step |
| --- | --- | --- |
| Find the observed range | 2,000 to 8,000 steps | This is all the line was built from |
| Find the slope | $(2-14)/(8-2) = -2$ days per 1,000 steps | It states the pattern inside the range |
| Check the shape | 14, 8, 2: equal drops | A straight summary fits these averages |
| Locate the claim | 30,000 is 22,000 past the last data | This is extrapolation |
| Push the arithmetic | $2 - 2 \times 22 = -42$ days | A negative count shows the line has broken |

**Conclusion:** the headline is unsupported. An impossible answer is a helpful alarm, but its absence proves nothing: the 50 kg tomato forecast looked possible.

This survey also only observed people, so even the in-range slope is an association. Healthier people may simply walk more.

#### Faded example

> [!question] Your turn  
> Volunteers are randomly assigned 0 to 4 cups of coffee. Average typing speeds in words per minute are:
>
| Cups | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Speed | 40 | 50 | 58 | 58 | 50 |
>
> A headline draws a line from the first average to the last: "Each cup adds 2.5 words per minute, so 8 cups will add 20."
>
> Given: the observed range is 0 to 4 cups. You supply: (1) the change at each one-cup step, (2) what the shape tells you, (3) what the study says about 8 cups.

> [!check]- Answer & Why
>
> 1. The changes are +10, +8, 0 and −8.
> 2. The pattern bends: gains shrink, stop, then reverse. The figure of 2.5 blends large gains with a loss and describes none of the steps well.
> 3. Nothing was measured past 4 cups. The headline extrapolates, and it does so in the direction opposite to where the last measured step was heading.

#### Misconception: "The relationship keeps going"

> [!question] Predict  
> Children measured from ages 4 to 10 average 102 cm at age 4 and 138 cm at age 10, growing steadily. What does this line give for age 30? Would measuring a million children fix it?

> [!check]- Answer & Why  
> **Refute:** the slope is $(138-102)/6 = 6$ cm per year, so the line gives $102 + 6 \times 26 = 258$ cm. Growth stops in early adulthood, and the line cannot know that from ages 4 to 10.
>
> A million children would pin down the average growth from 4 to 10 very precisely. The forecast would still be about 258 cm. Larger samples shrink random noise, not the error of applying a pattern where it does not hold.
>
> **Repair:** "about 6 cm a year **between ages 4 and 10**." A claim outside that range needs data from outside it.

#### Two tempting shortcuts

- **"p < 0.05, so the line is right."** A small p-value says a slope this large would rarely appear under the "nothing is going on" story. It does not test whether the pattern is straight, whether one point drives it, or whether it continues.
- **"The line fits well, so X causes Y."** A straight, in-range slope with no dominant point can still come from confounding.

#### Boundary conditions

| Study design | What it can support | Where to stop |
| --- | --- | --- |
| Randomized trial | The effect across the doses and people tested | With only two doses, a straight line always joins them, so a bend between them is invisible |
| Cutoff comparison | The effect for people near the cutoff | It does not carry to people far away, and straight lines forced onto a curve can fake a jump at the cutoff |
| Adjusted regression | A slope comparing within slices | Adjusting for confounders does not add data outside the range, straighten a bend or remove an outlier's pull |

An outlier is **not** automatically an error to delete. Check that it was recorded correctly, ask why it differs, and report the slope with and without it. A real but unusual case can carry useful information.

### Contrasting Cases

| Case | What you see | Diagnosis |
| --- | --- | --- |
| Olympic 100 m times. A 2004 article in *Nature* extended the trend lines and projected women overtaking men around 2156 | Lines stretched about 150 years; extended far enough, they reach zero seconds | **Extrapolation** |
| A medicine's benefit rises quickly at low doses, then levels off; a report quotes one gain per milligram | The average gain overstates the benefit of adding more at high doses | **Bend forced straight** |
| Across 20 towns, more gyms go with higher income; without one very rich city the slope vanishes | One place supplies the trend | **Outlier pull** |
| **Non-example:** students randomly get 0, 10, 20 or 30 minutes of tutoring and average 60, 63, 66, 69; no single student drives the pattern. Claim: 25 minutes beats 5 by about 6 points | Inside the range, even steps, $20 \times 0.3 = 6$ | **None of the three problems** |

The non-example relies on a mild assumption: the pattern does not jump around between tested doses. It would **not** support a claim about 3 hours of tutoring.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can collecting far more data fail to fix an extrapolation or a bend forced straight?

> [!check]- Answer & Why  
> More data of the same kind reduces random noise. It adds nothing about X values never observed, so the extrapolation stays unsupported. With a bend, more data estimates the straight-line summary more precisely, but a straight line is still the wrong shape.

> [!question] 2. Discrimination  
> Name the problem in each, or say that none of the three appears.
>
> - **A.** Tables of 1 to 6 diners tip steadily more per added person, so a table of 200 is forecast from the same line.
> - **B.** Across 30 districts, more parks go with higher rent. Cover the downtown district and the line turns flat.
> - **C.** Plant growth climbs fast from 2 to 6 hours of light, then levels off by 12. A report says each hour adds the same amount.
> - **D.** Delivery time rises evenly from 1 to 8 km across many orders. It is used to estimate the average time at 5 km.

> [!check]- Answer & Why
>
> - **A: extrapolation.** 200 diners is far past 6, and a banquet may follow different tipping rules.
> - **B: outlier pull.** The slope depends on one district.
> - **C: bend forced straight.** Later hours add less than early ones.
> - **D: none of the three.** The estimate is inside the range, the steps are even and many orders support it. It is a prediction about delivery time, which is a modest use of a line.

> [!question] 3. Novel transfer  
> An A/B test randomly assigns 10,000 users each to 1, 3 or 5 app reminders a day. The shares still using the app after a month are 20%, 32% and 20%. A report says: "The fitted slope is zero, so reminder frequency does not matter." Judge the claim.

> [!check]- Answer & Why  
> The claim is wrong. The pattern rises by 12 percentage points from 1 to 3 reminders, then falls by 12 from 3 to 5. The two cancel in one straight slope. Because users were randomly assigned, these differences support a causal effect of frequency, apart from luck, which is small here with 10,000 per group. Among the doses tested, 3 did best. The test does not show that exactly 3 is the best possible number, since 2 and 4 were not tried.

> [!question] 4. Spiral link  
> Adults aged 20 to 40 are randomly assigned 0 to 30 minutes of daily jogging. In a scatterplot, each extra 10 minutes goes with a resting heart rate 2 beats lower. Headline: "Retirees who jog 2 hours a day will lower theirs by 24 beats."
>
> (a) Who or what is each dot, and what are X and Y? (b) Which questions about carrying a trial to new settings does the headline skip?

> [!check]- Answer & Why  
> (a) Each dot is one adult. X is assigned jogging minutes and Y is resting heart rate.
>
> (b) **Who:** retirees were not in a trial of adults aged 20 to 40. **What dose:** 120 minutes is four times the largest dose tested. The figure $12 \times 2 = 24$ assumes the effect stays the same for new people at untested doses. Random assignment supports neither assumption.

### Retention Anchors

**Primitives**

- **Extrapolation:** a claim about X values outside the data.
- **Bend forced straight:** one slope standing in for a changing pattern.
- **Outlier pull:** one unusual point changing the line, especially when it is far out along X.

**Causal edges**

- An arrow from X to Y says changing X shifts Y. It does not say by the same amount everywhere.
- Random assignment supports the effect for what was tested. It does not reveal untested doses.

**Refuted misconceptions**

- "The relationship keeps going." Outside the data, that is an assumption.
- "A bigger sample will fix it." It reduces noise, not a wrong shape or a missing range.
- "Zero slope means no effect." A rise and a fall can cancel.
- "p < 0.05 means the line is right." It does not check range, shape or pull.

**One line to carry:** *Where are the dots, what shape do they make, and is one of them doing all the work?*
