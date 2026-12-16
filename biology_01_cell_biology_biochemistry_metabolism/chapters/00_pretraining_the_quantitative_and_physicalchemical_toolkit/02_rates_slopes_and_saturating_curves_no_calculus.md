## Rates, Slopes, and Saturating Curves (No Calculus)

### Advance Organizer

**Where this sits.** Cell biology often asks how fast something happens, and what happens to that speed if you change something. This unit gives you the tools to answer from tables and graphs.

**What you bring.** You can use ratios and percentages and rearrange a single equation. From the previous unit, you can read concentration units such as mM and µM, and log-scale axes.

**Words needed here.**

| Term | Plain meaning |
| --- | --- |
| Cell | The smallest living unit |
| Membrane | The thin, oily outer boundary of a cell |
| Glucose | A sugar that many cells take in and use |
| Protein | A large folded molecule made by the cell |
| Transporter | A protein in the membrane that works like a doorway, passing particular molecules through |
| [glucose] | Square brackets mean "concentration of" |

**The problem solved.** If more glucose outside a cell means faster uptake, does *twice* as much always mean *twice* as fast?

> [!question] Entry Prediction  
> A dish of cells has a fixed number of glucose transporters. Each transporter needs a short time to pass one molecule through.
>
> At 8 mM glucose outside, the cells take up 32 nmol of glucose per minute. You raise the glucose to 16 mM. Will uptake be **(a)** about 64, **(b)** only a little above 32, or **(c)** zero, because the system is "full"?
>
> Choose one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **(b)**. In the model built below, uptake becomes about 35.6 nmol per minute.
>
> At 8 mM the transporters are already busy most of the time. Extra glucose can only shorten the small amount of time they spend waiting. It cannot shorten the time needed to pass a molecule through. "Full" means working near top speed, so (c) is wrong.

---

### Concrete-to-Abstract Model

#### 1. A rate is a change divided by the time it took

In a test tube, some substance is being made. We call it the **product**. These numbers are illustrative.

| Time (s) | 0 | 10 | 20 | 30 | 40 | 50 | 60 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [product] (µM) | 0 | 8 | 16 | 22 | 26 | 28 | 28 |

$$
\text{rate} = \frac{\text{change in concentration}}{\text{change in time}} = \frac{\text{rise}}{\text{run}}
$$

On a graph with time across the bottom, **rise** is how far the line goes up, and **run** is how far it goes right. Their ratio is the **slope**.

**Worked Example A**

| Interval | Rise ÷ run | Rate (µM/s) | What it tells you |
| --- | --- | --- | --- |
| 0 to 10 s | (8 − 0) ÷ 10 | 0.8 | Fastest observed |
| 20 to 30 s | (22 − 16) ÷ 10 | 0.6 | Still making product, more slowly |
| 40 to 50 s | (28 − 26) ÷ 10 | 0.2 | Much slower |
| 50 to 60 s | (28 − 28) ÷ 10 | 0.0 | No net change measured |

- **Why subtract?** A rate concerns what *changed*, not how much is present. At 50 s there is the most product so far, yet the rate is low.
- **Why divide by time?** A rise of 8 µM in 10 s is much faster than a rise of 8 µM in an hour.
- **What kind of rate is this?** It is the *average* over the interval. Shorter intervals show changes in speed in finer detail.

If a concentration falls, the change is negative. We can then report a positive "rate of disappearance."

#### 2. Why uptake speed can level off

Now change the question. Instead of following one tube over time, set up **many dishes**, each with a different [glucose] outside, and measure the starting uptake rate in each.

Think of one transporter as a machine with two states:

```mermaid
flowchart LR
    E["EMPTY<br/>waiting for glucose"] -->|"glucose arrives<br/>more glucose means a shorter wait"| L["LOADED<br/>passing glucose inward"]
    L -->|"releases glucose inside<br/>takes a fixed time"| E
```

Use a simplified toy transporter with these rules:

- The average wait is $2/x$ seconds, where $x$ is [glucose] in mM.
- Passing one molecule through always takes 1 second.

| $x$ (mM) | Wait (s) | Pass (s) | Total per molecule (s) | Molecules per second |
| --- | --- | --- | --- | --- |
| 1 | 2 | 1 | 3 | 0.33 |
| 2 | 1 | 1 | 2 | 0.50 |
| 4 | 0.5 | 1 | 1.5 | 0.67 |
| 8 | 0.25 | 1 | 1.25 | 0.80 |

The wait can shrink toward zero, but the 1-second pass remains. So one transporter can never exceed 1 molecule per second.

In algebra:

$$
\text{rate} = \frac{1}{1 + 2/x} = \frac{x}{2 + x}
$$

The second form comes from multiplying the top and bottom by $x$.

#### 3. The general shape

Add up all the transporters in a dish. Suppose their combined top speed is 40 nmol per minute:

$$
y = \frac{40x}{2+x}
$$

The general form is:

$$
y = \frac{y_{max}\,x}{K + x}
$$

| Symbol | Meaning | Units |
| --- | --- | --- |
| $x$ | Input, here [glucose] outside | mM |
| $y$ | Response, here uptake rate | nmol/min |
| $y_{max}$ | The **plateau**: the ceiling the curve approaches | same as $y$ |
| $K$ | The input that gives half of $y_{max}$, called the **half-maximal point** | same as $x$ |

To see why $K$ gives half, set $x = K$:

$$
y = \frac{y_{max}K}{K+K} = \frac{y_{max}}{2}
$$

This curve shape is called a **hyperbola**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 370" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Hyperbolic, proportional and sigmoidal responses</title>  
<rect x="0" y="0" width="600" height="370" fill="`#ffffff`" />  
<text x="300" y="18" text-anchor="middle" fill="`#111111`" font-size="13">(svg_diagram) Uptake rate against outside glucose</text>  
<path d="M60 40 V300 H560" fill="none" stroke="`#111111`" stroke-width="1.5" />  
<path d="M60 40 H560" stroke="`#777777`" stroke-dasharray="6 4" />  
<text x="555" y="34" text-anchor="end" fill="`#555555`">ceiling: ymax = 40</text>  
<path d="M60 170 H110 V300" fill="none" stroke="`#777777`" stroke-dasharray="3 3" />  
<text x="54" y="44" text-anchor="end" fill="`#111111`">40</text>  
<text x="54" y="174" text-anchor="end" fill="`#111111`">20</text>  
<text x="54" y="304" text-anchor="end" fill="`#111111`">0</text>  
<path d="M60 300 L110 40" fill="none" stroke="`#c2410c`" stroke-width="2" stroke-dasharray="7 4" />  
<polyline points="60,300 72.5,284.7 85,248 97.5,206.4 110,170 135,120 160,92 210,66 260,55.3 310,50 360,47 460,44 560,42.6" fill="none" stroke="`#7e22ce`" stroke-width="2" stroke-dasharray="2 3" />  
<polyline points="60,300 65,276.4 72.5,248 85,213.3 97.5,188.6 110,170 135,144 160,126.7 210,105 260,92 310,83.3 360,77.1 460,68.9 560,63.6" fill="none" stroke="`#1d4ed8`" stroke-width="3" />  
<circle cx="65" cy="276.4" r="4" fill="`#1d4ed8`" />  
<circle cx="110" cy="170" r="4" fill="`#1d4ed8`" />  
<circle cx="560" cy="63.6" r="4" fill="`#1d4ed8`" />  
<text x="65" y="316" text-anchor="middle" fill="`#111111`">0.1K</text>  
<text x="112" y="316" text-anchor="middle" fill="`#111111`">K = 2</text>  
<text x="310" y="316" text-anchor="middle" fill="`#111111`">10</text>  
<text x="552" y="316" text-anchor="middle" fill="`#111111`">10K = 20</text>  
<text x="310" y="334" text-anchor="middle" fill="`#111111`">[glucose] outside (mM)</text>  
<text x="200" y="230" fill="`#1d4ed8`">solid: hyperbola</text>  
<text x="200" y="248" fill="`#c2410c`">dashed: proportional (y = 20x)</text>  
<text x="200" y="266" fill="`#7e22ce`">dotted: one sigmoidal curve, same half-point</text>  
</svg>

**The invariant (what stays true for every hyperbola of this form):**

| Input | Fraction of ceiling | Percent |
| --- | --- | --- |
| $x = 0.1K$ | 0.1 / 1.1 | about 9% |
| $x = K$ | 1 / 2 | 50% |
| $x = 10K$ | 10 / 11 | about 91% |

---

### Worked -> Faded Practice + Misconception Repair

#### Three kinds of response curve

| $x$ | 1 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- |
| Set A | 3 | 6 | 12 | 24 |
| Set B | 13 | 16 | 22 | 34 |
| Set C | 13.3 | 20 | 26.7 | 32 |

**Worked Example B: classify each set**

1. **Check the slopes** (change in $y$ divided by change in $x$). Divide, because the gaps in $x$ are unequal.
   - A: 3, 3, 3
   - B: 3, 3, 3
   - C: 6.7, 3.35, 1.33
2. **Check the ratio $y/x$** where the slope is constant.
   - A: always 3, so it is **proportional**: $y = 3x$. Doubling $x$ doubles $y$.
   - B: the ratio changes (13, 8, 5.5, 4.25). It is **linear but not proportional**: $y = 3x + 10$. It does not start at zero, like an instrument that reads 10 with no sample in it.
3. **Interpret the shrinking slopes.** C is **consistent with saturation**: each extra unit of input buys less.

**Boundary.** Shrinking slopes alone do not prove there is a ceiling. A logarithm also flattens, yet keeps rising by 1 for every tenfold increase in input. A limited set of points cannot settle this without more data or a mechanism, such as a fixed number of transporters.

#### Evaluating the hyperbola

**Worked Example C:** $y_{max} = 40$ nmol/min and $K = 2$ mM.

| Step | $x = 0.2$ mM | $x = 2$ mM | $x = 20$ mM |
| --- | --- | --- | --- |
| Multiply: $40x$ | 8 | 80 | 800 |
| Add: $2 + x$ | 2.2 | 4 | 22 |
| Divide: $y$ (nmol/min) | 3.6 | 20 | 36.4 |
| Percent of ceiling | 9% | 50% | 91% |

Keep $x$ and $K$ in the same unit. If $x$ is given in µM and $K$ in mM, convert before adding.

> [!question] Faded Step 1: rates from a falling concentration
>
| Time (min) | 0 | 5 | 10 | 15 |
| --- | --- | --- | --- | --- |
| [glucose] outside (mM) | 12.0 | 9.0 | 6.5 | 5.0 |
>
> The first interval is done: (9.0 − 12.0) ÷ 5 = −0.6 mM/min, a disappearance rate of 0.6 mM/min.
>
> Find the other two rates. Is uptake speeding up or slowing down?

> [!check]- Answer & Why
>
> - 5 to 10 min: (6.5 − 9.0) ÷ 5 = −0.5, so 0.5 mM/min.
> - 10 to 15 min: (5.0 − 6.5) ÷ 5 = −0.3, so 0.3 mM/min.
>
> Uptake is **slowing**. The concentration is still falling, but by less in each equal stretch of time. One likely reason in our model is that less glucose outside means transporters wait longer.

> [!question] Faded Step 2: a different transporter  
> $y_{max} = 90$ nmol/min and $K = 5$ mM.
>
> At $x = 5$ mM: $y = (90 \times 5)/(5+5) = 45$ nmol/min.
>
> Now find $y$ at 0.5 mM and at 50 mM. Then find what factor $y$ grows by when $x$ doubles from 50 to 100 mM.

> [!check]- Answer & Why
>
> - At 0.5 mM: $45 / 5.5 = 8.2$ nmol/min (9%, because $x = 0.1K$).
> - At 50 mM: $4500 / 55 = 81.8$ nmol/min (91%, because $x = 10K$).
> - At 100 mM: $9000 / 105 = 85.7$. The factor is $85.7 / 81.8 = 1.05$.
>
> Doubling the input gained only about 5%, because the transporters were already close to their ceiling.

#### Misconception 1: "A plateau means the process has stopped"

A flat line means that **the quantity on the vertical axis is no longer changing** as you move right. Read both axes before deciding what that means.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 230" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Two plateaus with different meanings</title>  
<rect x="0" y="0" width="600" height="230" fill="`#ffffff`" />  
<text x="160" y="20" text-anchor="middle" fill="`#111111`">(svg_diagram) Amount against TIME</text>  
<path d="M40 35 V180 H290" fill="none" stroke="`#111111`" />  
<polyline points="40,180 80,142.7 120,105.3 160,77.3 200,58.7 240,49.3 280,49.3" fill="none" stroke="`#1d4ed8`" stroke-width="3" />  
<text x="260" y="40" text-anchor="middle" fill="`#111111`">flat: rate = 0</text>  
<text x="165" y="200" text-anchor="middle" fill="`#111111`">time (s)</text>  
<text x="45" y="40" fill="`#111111`">[product]</text>  
<text x="460" y="20" text-anchor="middle" fill="`#111111`">RATE against input</text>  
<path d="M340 35 V180 H590" fill="none" stroke="`#111111`" />  
<polyline points="340,180 346,152 352,133.3 364,110 388,86.7 436,68 484,60 532,55.5 580,52.7" fill="none" stroke="`#1d4ed8`" stroke-width="3" />  
<text x="520" y="44" text-anchor="middle" fill="`#111111`">flat: rate is HIGH</text>  
<text x="465" y="200" text-anchor="middle" fill="`#111111`">[glucose] outside (mM)</text>  
<text x="345" y="40" fill="`#111111`">uptake rate</text>  
</svg>

- **Left:** the height is an amount. A flat line has zero slope, so there is no net change in product.
- **Right:** the height is already a rate. A flat line near 40 means transporters are moving glucose at close to their fastest pace. More input just fails to make them much faster.

#### Misconception 2: "Double the input, double the output"

Test it on the curve with $K = 2$ mM:

| Change in $x$ (mM) | Change in $y$ (nmol/min) | Factor |
| --- | --- | --- |
| 0.2 → 0.4 | 3.6 → 6.7 | 1.83 |
| 2 → 4 | 20 → 26.7 | 1.33 |
| 20 → 40 | 36.4 → 38.1 | 1.05 |

Doubling *nearly* doubles the output only when $x$ is much smaller than $K$. There $K + x$ is close to $K$, so $y \approx (y_{max}/K)\,x$, which is a proportional rule. The symbol $\approx$ means "approximately equals."

**Where this model applies and where it breaks**

- **Sigmoidal curves** are S-shaped on an ordinary (linear) axis. They also saturate, but rise more steeply through their middle. The 9%, 50%, 91% rule does not apply to them in general.
- **A log-scale input axis** makes a hyperbola *look* S-shaped. Check the axis before naming the shape. Going from 10% to 90% of the ceiling takes an 81-fold increase in input (from $K/9$ to $9K$), nearly two powers of ten.
- **The toy transporter** treats glucose as moving only inward and uses average times. Real transporters can be more complicated.

---

### Exit Check (Production & Transfer)

Answer all four without looking back.

> [!question] 1. Produce the rates  
> In a separate experiment, gut cells remove a vitamin from the surrounding liquid.
>
| Time (min) | 0 | 4 | 8 | 12 |
| --- | --- | --- | --- | --- |
| [vitamin] (mM) | 3.00 | 2.20 | 1.52 | 1.00 |
>
> Calculate the three rates of disappearance, with units.

> [!check]- Answer & Why
>
> - 0.80 ÷ 4 = 0.20 mM/min
> - 0.68 ÷ 4 = 0.17 mM/min
> - 0.52 ÷ 4 = 0.13 mM/min
>
> Each is a change in concentration divided by the time it took. The rate falls while removal continues.

> [!question] 2. Explain the cause  
> Explain to a classmate why uptake through a fixed number of transporters levels off as outside concentration rises. Use the words *empty*, *loaded*, *wait*, and *fixed time*. Say whether uptake has stopped at the plateau.

> [!check]- Answer & Why  
> A strong answer links these steps:
>
> 1. An **empty** transporter must **wait** for a molecule to arrive.
> 2. A higher outside concentration shortens that wait.
> 3. A **loaded** transporter needs a **fixed time** to pass the molecule through, and concentration does not shorten it in this model.
> 4. As the wait approaches zero, the fixed time sets the top speed of each transporter.
> 5. The number of transporters is limited, so the total has a ceiling.
>
> Uptake has not stopped. It is running close to its fastest rate.

> [!question] 3. Predict a perturbation  
> The vitamin transporters follow our model with $y_{max} = 60$ µmol/h and $K = 3$ mM.
>
> (a) Find uptake at 0.3, 3, and 30 mM.
>
> (b) A treatment completely disables half of the transporters and leaves the rest unchanged. Predict the new $y_{max}$, the new $K$, and uptake at 30 mM.
>
> (c) Could adding much more vitamin restore the old rate of 54.5 µmol/h?

> [!check]- Answer & Why  
> **(a)** About 5.5, 30, and 54.5 µmol/h (9%, 50%, 91% of 60).
>
> **(b)** $y_{max} = 30$ µmol/h, because half as many transporters give half the top speed. $K$ stays 3 mM, because each working transporter has the same waiting and passing behaviour as before. At 30 mM, uptake is $(30 \times 30)/33 = 27.3$ µmol/h.
>
> **(c)** No. The new ceiling is 30. More vitamin shortens waiting, but it does not bring disabled transporters back.

> [!question] 4. Challenge a claim  
> A response reads 0, 1, 2, 3 at inputs 1, 10, 100, 1000. A student says, "Each extra unit of input does less and less, so this is a hyperbola with a ceiling." Is that justified?

> [!check]- Answer & Why  
> No. The response rises by 1 for every **tenfold** increase in input. That matches $y = \log_{10}x$ for these points. The gain per unit of input shrinks, but a logarithm has no ceiling.
>
> A hyperbola would give smaller and smaller gains for each further tenfold step once the input was well above $K$. These data show equal gains.

---

### Retention Anchors

**Core primitives**

- **Rate:** change divided by time (rise over run on a time graph).
- **Proportional:** $y = mx$, where $m$ is a constant. Doubling $x$ doubles $y$.
- **Linear:** equal steps in $x$ give equal steps in $y$. It need not pass through zero.
- **Saturating:** gains shrink as the response approaches a ceiling.
- **Hyperbola:** $y = y_{max}x/(K+x)$.
- **Landmarks:** $0.1K$, $K$, $10K$ give about 9%, 50%, 91%.

**Causal edges (toy transporter)**

- More outside glucose → shorter wait → faster uptake.
- Very short wait → passing time dominates → rate levels off.
- Fewer working transporters → lower $y_{max}$, same $K$.

**Boundary conditions**

- A plateau must be read with its axes.
- Near-proportional behaviour holds only when $x$ is much smaller than $K$.
- Not every flattening curve has a ceiling, and not every saturating curve is a hyperbola.

**Links.** Your log-scale skills show why 10% to 90% spans nearly two powers of ten. The next unit asks what makes some reactions faster than others.
