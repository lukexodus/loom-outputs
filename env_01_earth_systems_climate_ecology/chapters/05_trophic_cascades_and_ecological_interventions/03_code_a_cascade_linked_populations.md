## Code a Cascade: Linked Populations

### Advance Organizer

**Goal.** Write update rules for a predator, a grazer (a plant eater) and a plant. Then remove the predator, predict what happens down the chain, and test your prediction.

**You already have the two pieces:**

- **Cascade (ch05.it01):** removing otters let urchins increase and kelp decline, and the change could run in reverse.
- **Simulation (ch00.it09):** a `for` loop steps a stock through time using new = old + (inflows − outflows) × time step.

**Use this procedure when** a claim says "if we add or remove this animal, that will happen," and the populations feed on one another.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Coupled stocks** | The size of one stock's flow depends on how much is in another stock. |
| **Delayed response** | An effect shows up late because it has to pass through another stock first. |
| **Overshoot and oscillation** | A stock shoots past the level it will end at (overshoot), then swings back and forth around it (oscillation). |

> [!question] Entry Prediction  
> A reef holds steady with 80 tonnes (t) of kelp, 2 t of urchins and some otters. All the otters vanish.
>
> 1. How much does the kelp change in the **very first** small time step?
> 2. Afterwards, do kelp and urchins slide smoothly to new fixed levels?
>
> Write down both guesses before going on.

> [!check]- Answer & Why
>
> 1. **Not at all.** Otters do not touch kelp. Urchin numbers must rise first, and only then does the eating of kelp increase.
> 2. **Not with this reef's numbers.** Kelp drops to about half of its final level, climbs above it, and swings several times. You will build the rules that show why.

### Conceptual Why + Worked Example

#### Step 1: List the stocks and draw the flows

All three stocks are in tonnes of living material: kelp $P$ (plant), urchins $G$ (grazer) and otters $H$ (hunter). The numbers are **made up to keep the arithmetic clean**. They are not measurements of a real reef.

```mermaid
flowchart LR
    IN["New growth"] -->|grow| P[("Kelp P")]
    P -->|graze| S1{{"Urchins keep 10%"}}
    S1 --> G[("Urchins G")]
    S1 --> X1["90% breathed out or waste"]
    G -->|natural loss| X2["Deaths"]
    G -->|hunt| S2{{"Otters keep 5%"}}
    S2 --> H[("Otters H")]
    S2 --> X3["95% breathed out or waste"]
    H -->|natural loss| X4["Deaths"]
    G -.->|sets size of graze| P
    H -.->|sets size of hunt| G
```

The dashed arrows are the **coupling**. Kelp loses more when there are more urchins, and urchins lose more when there are more otters.

#### Step 2: Write each flow as a rule

A **parameter** is a fixed number you choose for the model.

| Flow (t per year) | Rule | Why this shape |
| --- | --- | --- |
| Kelp growth | $1.0 \times P \times (1 - P/100)$ | More kelp makes more kelp, but growth slows as the reef fills up. The most it can hold is 100 t. |
| Graze | $0.1 \times P \times G$ | Doubling either food or eaters doubles the eating. |
| Urchin gain | $0.1 \times$ graze | Transfer efficiency of 10%. |
| Urchin natural loss | $0.2 \times G$ | A fixed fraction is lost each year. |
| Hunt | $3.0 \times G \times H$ | Same shape as grazing. |
| Otter gain | $0.05 \times$ hunt | Transfer efficiency of 5%. |
| Otter natural loss | $0.3 \times H$ | A fixed fraction is lost each year. |

#### Step 3: Turn the rules into code

```python
P, G, H = 80.0, 2.0, 0.2      # kelp, urchins, otters (tonnes)
dt = 0.1                      # one step = 0.1 year

for step in range(401):       # steps 0 to 400, so 40 years
    if step % 10 == 0:        # remainder is 0: a whole year has passed
        print(step // 10, round(P, 1), round(G, 2), round(H, 2))

    # 1) work out ALL flows from the old values
    grow  = 1.0 * P * (1 - P / 100)
    graze = 0.1 * P * G
    hunt  = 3.0 * G * H

    dP = grow - graze
    dG = 0.1 * graze - 0.2 * G - hunt
    dH = 0.05 * hunt - 0.3 * H

    # 2) only then update the stocks: amount = rate x time
    P = P + dP * dt
    G = G + dG * dt
    H = H + dH * dt
```

`step // 10` divides and drops the remainder, giving the year number. `round(P, 1)` keeps one decimal place.

Notice that `graze` appears twice: it leaves the kelp, and a tenth of it enters the urchins. That single shared flow is what links the two stocks.

#### Step 4: Run the baseline first

With otters present, check one step by hand:

- Kelp: growth $16$ − graze $16 = 0$
- Urchins: gain $1.6$ − loss $0.4$ − hunt $1.2 = 0$
- Otters: gain $0.06$ − loss $0.06 = 0$

Nothing moves. This is your **counterfactual baseline**, the world without the change. It also tests the code: any drift here would be an error, and you could not blame it on removing the otters.

#### Step 5: Predict, link by link

Before running, state the chain: **otters gone → urchins rise → kelp falls**.

You can also find where things *could* come to rest, by setting inflow equal to outflow:

- Urchins hold steady when $0.1 \times 0.1 \times P \times G = 0.2 \times G$, so $P = 20$.
- Kelp holds steady when $P \times (1 - P/100) = 0.1 \times P \times G$. At $P = 20$, this gives $G = 8$.

So the new **balance point** is 20 t of kelp and 8 t of urchins. These levels tell you nothing yet about the *path* taken to reach them.

#### Step 6: Remove the predator and step through

Change the starting value to `H = 0.0`. The first three steps by hand:

| Step | Kelp at start | Urchins at start | Growth | Graze | New kelp | New urchins |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 80 | 2 | 16.00 | 16.00 | **80.00** | 2.12 |
| 2 | 80.00 | 2.12 | 16.00 | 16.96 | 79.90 | 2.25 |
| 3 | 79.90 | 2.25 | 16.06 | 17.96 | 79.71 | 2.38 |

Step 1 is the **delayed response**. Urchins change at once, while kelp waits one step and then starts slowly. You met a lag like this in ch02.it05, where the slow ocean kept warming behind the forcing.

#### Step 7: Read the whole run

| Year | Kelp (t) | Urchins (t) | What is happening |
| --- | --- | --- | --- |
| 0 | 80.0 | 2.00 | Otters removed |
| 3 | 48.6 | 8.43 | Urchins already above 8, still rising |
| 5 | 22.9 | 11.37 | Urchins near their peak |
| 9 | 10.3 | 8.95 | Kelp at its lowest |
| 14 | 19.6 | 6.44 | Urchins at their lowest |
| 18 | 26.3 | 7.62 | Kelp high again, above 20 |
| 40 | 19.5 | 8.13 | Swings now small |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 400" width="100%" role="img" aria-label="After otter removal, kelp falls below its new balance of 20 tonnes and urchins rise above their new balance of 8 tonnes, then both swing with shrinking size" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>After otter removal: kelp and urchins overshoot (svg_diagram)</title>  
<text x="60" y="16" font-weight="bold">After otter removal: kelp and urchins overshoot (svg_diagram)</text>  
<text x="60" y="34">Kelp (t)</text>  
<path d="M60 40 V180 H620" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="52" y="184" text-anchor="end">0</text>  
<text x="52" y="156" text-anchor="end">20</text>  
<text x="52" y="72" text-anchor="end">80</text>  
<line x1="60" y1="68" x2="620" y2="68" stroke="currentColor" stroke-opacity="0.55" stroke-dasharray="2 4" />  
<text x="620" y="64" text-anchor="end">old level</text>  
<line x1="60" y1="152" x2="620" y2="152" stroke="currentColor" stroke-opacity="0.55" stroke-dasharray="7 4" />  
<text x="620" y="148" text-anchor="end">new balance</text>  
<polyline points="60,68 67,69.3 74,73.7 81,80.7 88,90 95,100.6 102,111.9 109,122.9 116,132.7 123,141.1 130,147.9 137,153.2 144,157.3 151,160.2 158,162.4 165,163.9 172,164.8 179,165.4 186,165.6 193,165.4 200,165 207,164.3 214,163.3 221,162.1 228,160.6 235,158.8 242,156.9 249,154.8 256,152.6 263,150.4 270,148.4 277,146.5 284,145 291,143.8 298,143.2 305,142.9 312,143.1 319,143.8 326,144.7 333,145.8 340,147.1 347,148.4 354,149.7 361,151 368,152.1 375,153.1 382,153.9 389,154.6 396,155 403,155.4 410,155.6 417,155.6 424,155.5 431,155.3 438,155 445,154.7 452,154.2 459,153.7 466,153.2 473,152.6 480,152.1 487,151.6 494,151.2 501,150.8 508,150.5 515,150.3 522,150.2 529,150.1 536,150.2 543,150.3 550,150.4 557,150.7 564,150.9 571,151.2 578,151.4 585,151.7 592,151.9 599,152.2 606,152.4 613,152.5 620,152.7" fill="none" stroke="`#2e9e5b`" stroke-width="2.5" />  
<text x="60" y="214">Urchins (t)</text>  
<path d="M60 220 V360 H620" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="52" y="364" text-anchor="end">0</text>  
<text x="52" y="341" text-anchor="end">2</text>  
<text x="52" y="271" text-anchor="end">8</text>  
<line x1="60" y1="336.7" x2="620" y2="336.7" stroke="currentColor" stroke-opacity="0.55" stroke-dasharray="2 4" />  
<text x="620" y="332.7" text-anchor="end">old level</text>  
<line x1="60" y1="266.7" x2="620" y2="266.7" stroke="currentColor" stroke-opacity="0.55" stroke-dasharray="7 4" />  
<text x="620" y="262.7" text-anchor="end">new balance</text>  
<polyline points="60,336.7 67,328.8 74,318.6 81,306.2 88,291.9 95,276.6 102,261.6 109,248.5 116,238.1 123,231.1 130,227.4 137,226.5 144,227.9 151,230.9 158,235.1 165,239.9 172,245.1 179,250.4 186,255.6 193,260.5 200,265.2 207,269.4 214,273.2 221,276.5 228,279.3 235,281.5 242,283.2 249,284.3 256,284.9 263,284.8 270,284.1 277,282.9 284,281.2 291,279.1 298,276.6 305,273.9 312,271.1 319,268.3 326,265.7 333,263.4 340,261.4 347,259.9 354,258.8 361,258.1 368,257.9 375,258.1 382,258.6 389,259.4 396,260.4 403,261.5 410,262.7 417,264 424,265.2 431,266.4 438,267.4 445,268.4 452,269.2 459,269.8 466,270.3 473,270.6 480,270.8 487,270.8 494,270.6 501,270.3 508,269.9 515,269.4 522,268.8 529,268.2 536,267.6 543,267 550,266.4 557,265.9 564,265.5 571,265.2 578,264.9 585,264.8 592,264.7 599,264.7 606,264.8 613,265 620,265.2" fill="none" stroke="`#8e5bd0`" stroke-width="2.5" />  
<circle cx="135.6" cy="226.4" r="4" />  
<text x="141.6" y="220.4">urchin peak, year 5</text>  
<circle cx="186" cy="165.6" r="4" />  
<text x="192" y="181.6">kelp low, year 9</text>  
<text x="60" y="376" text-anchor="middle">0</text>  
<text x="200" y="376" text-anchor="middle">10</text>  
<text x="340" y="376" text-anchor="middle">20</text>  
<text x="480" y="376" text-anchor="middle">30</text>  
<text x="620" y="376" text-anchor="middle">40</text>  
<text x="340" y="394" text-anchor="middle">Years since removal</text>  
</svg>

#### Why it overshoots

Look at the moment kelp first falls to 20 t, a little after year 5:

- Urchins stop growing there, because 20 t of kelp only just replaces their losses.
- But there are now about 11 t of urchins, not 8.
- Those extra urchins eat about 23 t of kelp per year, while the kelp grows only 16 t per year.

So kelp **keeps falling** past 20. The urchins then starve down past 8, which lets kelp recover past 20. Each stock is reacting to a level of the other that was built up earlier.

This is why "populations glide smoothly to one level" is an unsafe assumption.

#### Step 8: Shrink the time step and rerun

Set `dt = 0.01` and use ten times as many steps (and print every 100). The kelp low moves only from 10.3 to 10.7 t, and the swings remain. So the swings come from the **rules**, not from the size of the steps.

### Faded Example

A lake has algae $P$, water fleas $G$ (tiny grazers) and small fish $H$ that eat the fleas. All are in tonnes, and the numbers are again illustrative.

| Flow (t per year) | Rule |
| --- | --- |
| Algae growth | $2 \times P \times (1 - P/50)$ |
| Graze | $0.5 \times P \times G$ |
| Flea gain / natural loss | $0.1 \times$ graze / $1.0 \times G$ |
| Hunt | $5 \times G \times H$ |
| Fish gain / natural loss | $0.1 \times$ hunt / $0.4 \times H$ |

The lake starts at $P = 40$, $G = 0.8$, $H = 0.2$. A disease then removes all the fish.

> [!question] Fill the gaps
>
> 
>
```python
P, G, H = 40.0, 0.8, ____       # A: fish removed
dt = 0.1
grow  = 2 * P * (1 - P / 50)    # these lines go inside the loop
graze = ____                    # B
hunt  = 5 * G * H
dP = grow - graze
dG = ____                       # C
P = P + dP * dt
G = ____                        # D
```
>
> **E.** Compute $P$ and $G$ after step 1 and after step 2.  
> **F.** At what algae level will the fleas stop rising? Find the flea level at the new balance point too.

> [!check]- Answer & Why  
> **A.** `0.0`. Removal is a change to the stock. The rules stay the same.
>
> **B.** `0.5 * P * G`. Eating depends on both food and eaters.
>
> **C.** `0.1 * graze - 1.0 * G - hunt`. With no fish, `hunt` is 0. Keeping the term lets you put fish back later.
>
> **D.** `G + dG * dt`. A rate must be multiplied by time to become an amount.
>
> **E.**
>
> - Step 1: graze $= 16 =$ growth, so $P = 40$. Flea gain $1.6$ − loss $0.8 = 0.8$, so $G = 0.8 + 0.08 = 0.88$.
> - Step 2: graze $= 0.5 \times 40 \times 0.88 = 17.6$, so $P = 40 - 0.16 = 39.84$. Flea gain $1.76$ − loss $0.88 = 0.88$, so $G = 0.968$.
>
> **F.** Fleas hold steady when $0.05 \times P \times G = 1.0 \times G$, so $P = 20$. Algae then hold steady when $2 \times (1 - 20/50) = 0.5 \times G$, so $G = 2.4$.
>
> A full run overshoots: fleas peak near 3.1 t in year 2, and algae bottom near 16 t in year 3.5.

### Boundary Conditions & Failure Modes

#### Errors in the method

**Time step too large.** The loop assumes flows stay about constant during one step. Here is the same reef with different step sizes:

| `dt` (years) | What you see | Trust it? |
| --- | --- | --- |
| 0.01 | Kelp low 10.7 t | Yes |
| 0.1 | Kelp low 10.3 t | Yes, close to the above |
| 1 | Kelp low 5.6 t | No, swings exaggerated |
| 2 | Kelp nearly wiped out, swings keep growing | No |
| 3 | **Negative** kelp | Impossible |

**Updating one stock too early.** If you change `P` and then use the new `P` to compute the urchin flow, the two sides of one eating event no longer match. With a small `dt` the slip is tiny, so it is easy to miss. Compute all flows first.

#### Swings are not guaranteed either

Make the grazer slower: it keeps 2% of its food (not 10%) and loses 0.1 of itself per year (not 0.2). Remove the otters and kelp **glides** from 80 to 50 t with no overshoot. Same code, different numbers, different shape. You have to run it to know.

#### Where the model stops matching nature

- **Starving grazers.** In this model, urchins die off steadily when food is short. Real sea urchins can survive a long time on very little, so a bare reef can stay bare.
- **Zero stays zero.** A removed population never returns by itself in this code. Real animals may swim in from elsewhere.
- **Fractions of animals.** The model can recover from a tiny sliver of a population. A real one that small may die out.
- **Missing links.** Other foods, other hunters, seasons and storms are all left out.
- **Noisy data.** Real counts jump around. One rise and fall does not show a cycle, just as one hot year does not show a climate trend.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the meadow  
> Grass, rabbits and foxes start at 150 t, 5 t and 0.5 t. Use `dt = 0.1` years.
>
| Flow (t per year) | Rule |
| --- | --- |
| Grass growth | $1.0 \times P \times (1 - P/200)$ |
| Graze | $0.05 \times P \times G$ |
| Rabbit gain / natural loss | $0.1 \times$ graze / $0.5 \times G$ |
| Hunt | $0.5 \times G \times H$ |
| Fox gain / natural loss | $0.1 \times$ hunt / $0.25 \times H$ |
>
> 1. Show that the meadow holds steady with foxes present.
> 2. Remove the foxes and compute two steps.
> 3. At what grass level will rabbits peak? Where is the new balance point?
> 4. Can your answers to 1–3 tell you whether the path swings?

> [!check]- Answer & Why
>
> 1. Grass: $37.5 - 37.5 = 0$. Rabbits: $3.75 - 2.5 - 1.25 = 0$. Foxes: $0.125 - 0.125 = 0$.
> 2. Step 1: grass $150$, rabbits $5.125$. Step 2: graze $= 38.44$, so grass $= 149.91$ and rabbits $= 5.253$. Grass lags one step behind.
> 3. Rabbits peak when grass falls through $0.5 / (0.1 \times 0.05) = 100$ t. The balance point is 100 t of grass and 10 t of rabbits.
> 4. **No.** Balance points give the resting levels, not the route. Running it shows a small overshoot: rabbits reach about 11 t in year 6 and grass dips to about 95 t in year 8.

> [!question] Transfer: judge the restoration claim  
> A consultant writes about the kelp reef: *"Return 0.2 t of otters at year 10. The reef will retrace its decline in reverse and be restored to 80 t of kelp within 5 years. One kelp survey at year 15 will confirm success."*
>
> You add `if step == 100: H = 0.2` before the flows and run the model for longer:
>
| Time | Result |
| --- | --- |
| Year 10 | Kelp 10.7 t, urchins 8.1 t |
| Year 14.6 | Urchins bottom at 0.3 t |
| Year 15 | Kelp 84 t, urchins 0.3 t |
| Year 17 | Kelp peaks at 94 t |
| Year 24 | Kelp falls to 58 t |
| Year 30 | Kelp climbs to 88 t |
| About year 40 onward | Kelp stays within 5% of 80 t |
>
> Is the claim **supported**, **overstated** or **unverifiable**? What evidence would you ask for?

> [!check]- Answer & Why  
> **Overstated.** The model does support a long-run return to the old levels. It does not support the path or the timing.
>
> - **Not a reverse replay.** Urchins crash far below their old 2 t, and kelp shoots above 80 t.
> - **Not restored in 5 years.** Kelp is only *passing through* the old range. Settling takes about 30 years after the otters return, and urchins take longer.
> - **The survey would mislead.** A year-15 kelp count of 84 t looks like success. The urchin count shows the reef is still far from balance.
>
> **Ask for:** repeated counts of all three populations over decades, the same reef modelled without reintroduction, a check of whether these urchins die off or persist when starved, and results across a range of parameter values. Even the long-run return is only a result of this model, not a promise about a real reef.

### Retention Anchors

**Decision triggers**

- "Remove X and Y will rise" → draw every stock and flow down the chain.
- "It will settle smoothly" or "it will return to how it was" → ask for the time path, not just the end level.
- One survey reports success → ask what the other stocks are doing.

**Invariants**

- A stock rises only while inflow exceeds outflow, and it turns where the two are equal.
- One eating flow leaves the food and partly enters the eater.
- Compute all flows, then update all stocks.
- Run the baseline, then the change, then a smaller `dt`.

**Error traps**

- Treating the new balance point as the whole story
- Expecting every link to respond at once
- Mistaking step-size artefacts (swings or negative stocks made by the computer) for ecology
- Assuming that putting the predator back rewinds history
