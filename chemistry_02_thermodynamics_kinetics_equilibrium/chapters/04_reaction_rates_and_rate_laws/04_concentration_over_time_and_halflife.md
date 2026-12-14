## Concentration over Time and Half-Life

### Advance Organizer

**Goal.** Given a rate law or a table of concentration versus time, you will:

1. Simulate the decay by hand.
2. Diagnose whether the reaction is zeroth, first, or second order.
3. Predict how much reactant remains, or how long it takes to reach a given amount.

**What you need (one line each).**

| Prerequisite | Refresher |
| --- | --- |
| Rate laws from experiments | In rate $= k[A]^n$, the order $n$ and the constant $k$ are found by measurement. |
| Exponentials and logarithms | $\ln$ undoes $e^x$ (where $e \approx 2.718$), so $\ln(e^x) = x$. |
| Straight-line plots | In $y = mx + b$, $m$ is the slope (change in $y$ per change in $x$) and $b$ is the starting value. |
| Repeated update rule | New value = old value + change, applied again and again. |

**When this applies.** One reactant A turns into products, the rate depends only on $[A]$, the temperature is fixed, and products do not rebuild A at a noticeable rate.

**Convention used here.** $k$ is defined by how fast A itself disappears:

$$
-\frac{\Delta[A]}{\Delta t} = k[A]^n
$$

Here $\Delta$ means "change in," so $\Delta t$ is a short stretch of time called a **time step**. The minus sign makes the rate positive while $[A]$ falls.

> [!question] Entry Prediction  
> A reactant falls from 1.00 M to 0.50 M in 20 minutes. What is its concentration at 40 minutes?

> [!check]- Answer & Why  
> **You cannot tell without the reaction order.**
>
| Order | $[A]$ at 40 min | Pattern |
| --- | --- | --- |
| Zeroth | 0 M | loses the same *amount* (0.50 M) every 20 min |
| First | 0.25 M | loses the same *fraction* (half) every 20 min |
| Second | 0.33 M | slows so much that the next halving takes 40 min |
>
> The naive answer "0 M, because two halves make a whole" treats the rate as if it never changed. In first and second order, the rate drops as A is used up.

### Conceptual Why + Worked Example

#### Part A: Time-stepping (the concrete version)

A rate law gives the rate *right now*. If the time step is short, the rate barely changes during it, so you can treat it as constant for that step:

$$
[A]_{\text{new}} = [A]_{\text{old}} - k[A]_{\text{old}}^{\,n}\,\Delta t
$$

This is **time-stepping a rate law**: compute the rate, remove that much A, then repeat with the new concentration.

**Trace:** first order, $k = 0.10\ \text{s}^{-1}$, starting at 1.000 M, $\Delta t = 2$ s.

| Time (s) | $[A]$ now (M) | Rate $= 0.10[A]$ (M/s) | Loss in 2 s (M) | $[A]$ next (M) |
| --- | --- | --- | --- | --- |
| 0 | 1.000 | 0.100 | 0.200 | 0.800 |
| 2 | 0.800 | 0.080 | 0.160 | 0.640 |
| 4 | 0.640 | 0.064 | 0.128 | 0.512 |
| 6 | 0.512 | 0.051 | 0.102 | 0.410 |
| 8 | 0.410 | 0.041 | 0.082 | 0.328 |

At 10 s the estimate is **0.328 M**. Notice that the loss per step shrinks because there is less A each time.

**Why smaller steps are better.** Each step holds the rate at its starting value, which is slightly too fast for the rest of the step. Shorter steps correct the rate more often.

| $\Delta t$ (s) | Estimate of $[A]$ at 10 s (M) |
| --- | --- |
| 5 | 0.250 |
| 2 | 0.328 |
| 1 | 0.349 |
| 0.1 | 0.366 |
| shrinking toward 0 | 0.368, which is $e^{-1}$ |

The estimates close in on an exact value. For first order that value is $[A] = [A]_0e^{-kt}$, where $[A]_0$ is the starting concentration.

#### Part B: Why each order has its own straight line

Ask what stays the **same** in every small step.

- **Zeroth order** (rate $= k$): $[A]$ drops by $k\Delta t$ each step. So $[A]$ versus $t$ is a straight line.
- **First order** (rate $= k[A]$): $[A]$ is multiplied by $(1 - k\Delta t)$ each step. Logs turn repeated multiplying into repeated adding, so $\ln[A]$ versus $t$ is a straight line.
- **Second order** (rate $= k[A]^2$): $1/[A]$ rises by about $k\Delta t$ each step. The reason is shown below.

For second order, one step gives

$$
\frac{1}{[A]_{\text{new}}} = \frac{1}{[A](1 - k[A]\Delta t)} \approx \frac{1}{[A]}(1 + k[A]\Delta t) = \frac{1}{[A]} + k\Delta t
$$

The middle move uses $1/(1-x) \approx 1 + x$ for small $x$. For example, $1/0.99 = 1.0101$.

The exact formulas below are called **integrated rate laws**: they give $[A]$ at any time without stepping. These are the **linear plots** for the three orders.

| Order | Integrated rate law | Straight-line plot | Slope | Units of $k$ |
| --- | --- | --- | --- | --- |
| 0 | $[A] = [A]_0 - kt$ | $[A]$ vs $t$ | $-k$ | M/s |
| 1 | $\ln[A] = \ln[A]_0 - kt$ | $\ln[A]$ vs $t$ | $-k$ | $\text{s}^{-1}$ |
| 2 | $1/[A] = 1/[A]_0 + kt$ | $1/[A]$ vs $t$ | $+k$ | $\text{M}^{-1}\text{s}^{-1}$ |

(The seconds can be any time unit, as long as you use it consistently. Take $\ln$ of the number of mol/L.)

#### Part C: Half-life

The **half-life**, $t_{1/2}$, is the time for $[A]$ to fall to half of its value *at the start of that interval*. Put $[A] = [A]_0/2$ into each law and solve for $t$:

| Order | $t_{1/2}$ | Next half-life, compared with the last |
| --- | --- | --- |
| 0 | $[A]_0 / (2k)$ | half as long |
| 1 | $\ln 2 / k \approx 0.693/k$ | **the same** |
| 2 | $1/(k[A]_0)$ | twice as long |

Only first order has a half-life that does not depend on how much A you start with.

#### Part D: Complete worked example

**Data.** A decomposes, and you measure:

| $t$ (min) | 0 | 20 | 40 | 60 |
| --- | --- | --- | --- | --- |
| $[A]$ (M) | 1.000 | 0.500 | 0.333 | 0.250 |

Find the order and $k$, then predict $[A]$ at 180 min and the time to reach 0.050 M.

**Step 1: Build all three lists.** *Why:* only one of them should rise or fall in a straight line.

| $t$ (min) | $[A]$ | $\ln[A]$ | $1/[A]$ |
| --- | --- | --- | --- |
| 0 | 1.000 | 0.000 | 1.00 |
| 20 | 0.500 | −0.693 | 2.00 |
| 40 | 0.333 | −1.099 | 3.00 |
| 60 | 0.250 | −1.386 | 4.00 |

**Step 2: Take differences between neighbors.** *Why:* the time gaps are equal, so a straight line must have equal differences.

- $[A]$: −0.500, −0.167, −0.083. Not constant, so not zeroth order.
- $\ln[A]$: −0.693, −0.406, −0.287. Not constant, so not first order.
- $1/[A]$: +1.00, +1.00, +1.00. **Constant, so second order.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" width="100%" role="img" aria-label="Three plots of the same data; only 1/[A] versus time is straight (svg_diagram)">  
 <title>Linear-plot test (svg_diagram)</title>  
 <text x="360" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same data, three plots (svg_diagram)</text>  
 <g stroke="currentColor" stroke-width="1" fill="none">  
 <path d="M40 45 V200 H230" />  
 <path d="M280 45 V200 H470" />  
 <path d="M520 45 V200 H710" />  
 </g>  
 <g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" fill="none" opacity="0.6">  
 <path d="M40 50 L220 162.5" />  
 <path d="M280 50 L460 188.6" />  
 </g>  
 <g stroke="currentColor" stroke-width="2.5" fill="none">  
 <polyline points="40,50 100,125 160,150 220,162.5" />  
 <polyline points="280,50 340,119.3 400,159.9 460,188.6" />  
 <polyline points="520,162.5 580,125 640,87.5 700,50" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="40" cy="50" r="4" /><circle cx="100" cy="125" r="4" /><circle cx="160" cy="150" r="4" /><circle cx="220" cy="162.5" r="4" />  
 <circle cx="280" cy="50" r="4" /><circle cx="340" cy="119.3" r="4" /><circle cx="400" cy="159.9" r="4" /><circle cx="460" cy="188.6" r="4" />  
 <circle cx="520" cy="162.5" r="4" /><circle cx="580" cy="125" r="4" /><circle cx="640" cy="87.5" r="4" /><circle cx="700" cy="50" r="4" />  
 </g>  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="130" y="225">[A] vs t: curved</text>  
 <text x="370" y="225">ln[A] vs t: curved</text>  
 <text x="610" y="225">1/[A] vs t: straight</text>  
 <text x="360" y="255">Horizontal axis: time, 0 to 60 min. Dashed lines show how far the curves bend.</text>  
 </g>  
</svg>

**Step 3: Get $k$ from the slope.** *Why:* for second order, the slope of $1/[A]$ versus $t$ equals $+k$.

$$
k = \frac{4.00 - 1.00}{60 - 0} = 0.050\ \text{M}^{-1}\text{min}^{-1}
$$

**Step 4: Predict the concentration at 180 min.**

$$
\frac{1}{[A]} = 1.00 + (0.050)(180) = 10.0 \quad\Rightarrow\quad [A] = 0.100\ \text{M}
$$

**Step 5: Find the time to reach 0.050 M.** *Why:* it is the same equation, rearranged for $t$.

$$
t = \frac{1/0.050 - 1.00}{0.050} = \frac{20 - 1}{0.050} = 380\ \text{min}
$$

**Step 6: Sanity-check with half-lives.** Going from 1.00 to 0.50 M took 20 min. Going from 0.50 to 0.25 M took 40 min (from $t = 20$ to $t = 60$). The half-life doubled, as second order requires.

### Faded Example

A different compound B gives these data:

| $t$ (s) | 0 | 50 | 100 | 150 |
| --- | --- | --- | --- | --- |
| $[B]$ (M) | 0.800 | 0.566 | 0.400 | 0.283 |

> [!question] Fill in the missing steps  
> **Step 1 (done).** Differences in $[B]$: −0.234, −0.166, −0.117. Not constant, so not zeroth order.
>
> **Step 2.** $\ln[B]$ values: ____, ____, ____, ____. Differences: ____, ____, ____.
>
> **Step 3.** $1/[B]$ differences: ____, ____, ____.
>
> **Step 4.** The order is ____ because ____.
>
> **Step 5.** $k =$ ____ (with units). $t_{1/2} =$ ____.
>
> **Step 6.** Time to reach 0.100 M: ____.
>
> **Step 7.** $[B]$ at 250 s: ____.

> [!check]- Answer & Why  
> **Step 2.** $\ln[B]$: −0.223, −0.569, −0.916, −1.262. Differences: −0.346, −0.347, −0.346.
>
> **Step 3.** $1/[B]$ is 1.25, 1.77, 2.50, 3.53, with differences 0.52, 0.73, 1.03. These keep growing.
>
> **Step 4.** **First order**, because $\ln[B]$ changes by the same amount in equal times (tiny mismatches come from rounding).
>
> **Step 5.** The slope is $(-1.262 + 0.223)/150 = -0.00693\ \text{s}^{-1}$, so $k = 6.93 \times 10^{-3}\ \text{s}^{-1}$. Then $t_{1/2} = 0.693/k = 100$ s. The data agree: 0.800 M became 0.400 M at 100 s.
>
> **Step 6.** $0.800 \to 0.400 \to 0.200 \to 0.100$ is three halvings, so **300 s**. Counting halvings works here only because first-order half-lives are equal.
>
> **Step 7.** 250 s is 2.5 half-lives: $[B] = 0.800 \times (1/2)^{2.5} = 0.141$ M. The formula $0.800\,e^{-(0.00693)(250)}$ gives the same result.

**Misconception refuted: "after two half-lives, a first-order reactant is gone."** Each half-life removes half of *what is left*, not half of the original. The fractions remaining are $1/2$, $1/4$, $1/8$, and after $n$ half-lives $(1/2)^n$.

### Boundary Conditions & Failure Modes

Use this check before trusting a formula.

```mermaid
flowchart TD
    A{"One reactant controls the rate, fixed temperature, negligible reverse reaction?"}
    A -- "No" --> B["Do not use the three integrated laws as they stand"]
    A -- "Yes" --> C{"Which list changes linearly with time?"}
    C -- "[A]" --> D["Zeroth order: slope = -k"]
    C -- "ln [A]" --> E["First order: slope = -k"]
    C -- "1/[A]" --> F["Second order: slope = +k"]
    C -- "None of them" --> G["Another rate law: use time-stepping if the law is known"]
```

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Time step too large | With $k = 0.10\ \text{s}^{-1}$ and $\Delta t = 20$ s, the first step takes 1.00 M to −1.00 M. | Halve $\Delta t$ until the answer stops changing much. |
| Zeroth order run too long | $[A]_0 - kt$ goes negative. | The law ends when A runs out, at $t = [A]_0/k$. |
| Too little of the reaction observed | With only a few percent reacted, all three plots look nearly straight. | Collect data over at least two halvings if possible. |
| A second reactant also affects the rate | Its changing concentration alters the rate. | These forms apply only if it is in such large excess that it stays nearly constant. |
| Equation reads $aA \to$ products | A coefficient-normalized $k$ describes rate $\div\, a$. | Replace $k$ with $ak$ in the formulas above. |
| Products rebuild A noticeably | A may level off above zero. | These laws do not cover that case. |

#### Kinetics is not thermodynamics

| Question | Tool | What it cannot tell you |
| --- | --- | --- |
| Is this direction favorable? | $\Delta G < 0$ (thermodynamics) | how long it takes |
| How fast does it go? | rate law and $k$ (kinetics) | whether $\Delta G$ is negative |

Diamond turning into graphite has $\Delta G^\circ \approx -2.9$ kJ/mol at 298 K, so it is favorable under standard conditions. Yet the change is far too slow to observe at room temperature. When a favorable change is held back by its slow rate, the outcome is said to be under **kinetic control**. When enough time or speed lets the more stable result actually form, the outcome is under **thermodynamic control**.

### Exit Check (Unassisted Problem & Transfer)

Close the notes above before you start.

> [!question] Unassisted Problem  
> Compound C reacts as follows:
>
| $t$ (h) | 0 | 4 | 8 | 12 |
| --- | --- | --- | --- | --- |
| $[C]$ (M) | 0.600 | 0.480 | 0.360 | 0.240 |
>
> 1. Find the order and $k$.
> 2. When will $[C]$ reach 0.150 M?
> 3. How long is the first half-life (from 0.600 M) and the second (from 0.300 M)?
> 4. What is $[C]$ at 30 h?

> [!check]- Answer & Why
>
> 1. $[C]$ drops by 0.120 M every 4 h, so it is **zeroth order** with $k = 0.030$ M/h.
> 2. $t = (0.600 - 0.150)/0.030 =$ **15 h**.
> 3. The first is $0.600/(2 \times 0.030) =$ **10 h**. The second is $0.300/(2 \times 0.030) =$ **5 h**. The loss per hour is fixed, so half as much A takes half as long to halve.
> 4. **0 M.** The formula gives −0.300 M, which is impossible. C ran out at $0.600/0.030 = 20$ h, and the law stops applying there.

> [!question] Transfer: a case the formulas were not built for  
> A pond starts with no pollutant. Every day, inflow adds 0.020 M, and the pollutant already present breaks down by a first-order process with $k = 0.10\ \text{day}^{-1}$.
>
> 1. Using $\Delta t = 1$ day, trace the concentration for three days.
> 2. Why can't you use $\ln[P] = \ln[P]_0 - kt$?
> 3. At what concentration does the pond stop changing?
> 4. A classmate says, "The breakdown has a very negative $\Delta G$, so $k$ must be large." Evaluate this.

> [!check]- Answer & Why
>
> 1. New = old − $0.10 \times$ old + 0.020. Day 1: **0.020 M**. Day 2: **0.038 M**. Day 3: **0.054 M**. A 1-day step is an estimate; shorter steps would refine it.
> 2. That law assumes P is only being removed. Here P is also being added, so the update rule changed. (Also, $\ln 0$ is undefined.) Time-stepping still works because you can add any gain or loss to each step.
> 3. It stops changing when loss equals gain: $0.10[P] = 0.020$, so $[P] =$ **0.20 M**. A constant concentration does not mean that reactions have stopped. Breakdown continues, and inflow replaces what is lost.
> 4. **The claim is wrong.** $\Delta G$ gives the favorable direction, not the speed. $k$ must be found from time data. Diamond is the counterexample to "favorable means fast."

### Retention Anchors

**Decision triggers**

| If you see... | Do this |
| --- | --- |
| A table of $t$ and $[A]$ | Test $[A]$, then $\ln[A]$, then $1/[A]$ for a straight line. |
| A known $k$ and order | Use the integrated law directly. |
| Something added or removed along the way | Time-step it. |
| Successive half-lives | Shrinking by half means zeroth; equal means first; doubling means second. |
| Units of $k$ | M/time means zeroth; 1/time means first; 1/(M·time) means second. |

**Invariants (what stays constant in equal time intervals)**

- Zeroth order: the same **amount** of A is lost.
- First order: the same **fraction** of A is lost.
- Second order: $1/[A]$ gains the same amount.

**Common error traps**

- Assuming every reaction has a constant half-life. Only first order does.
- Treating two half-lives as "all gone." For first order, 25% remains.
- Using differences to test linearity when the time gaps are unequal. Compare slopes, $\Delta y / \Delta t$, instead.
- Forgetting that second order has a slope of $+k$, while zeroth and first have $-k$.
- Reading a negative $\Delta G$ as a promise of speed.
