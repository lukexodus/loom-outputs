## Self-Limiting Change: First-Order Rate Equations

### Advance Organizer

**Where you are.** You can already compute a rate and undo one. This unit handles a new situation: **the rate depends on the very quantity that is changing**.

**What you bring:**

- **Exponentials and logarithms:** $e^{kt}$ has a rate equal to $k$ times itself, and $\ln$ undoes $e^x$.
- **Antiderivatives:** integrating $1/r$ gives $\ln r$.
- **Python:** a `for` loop repeats a line, updating a stored number each time.

**The problem you will solve.** A hot drink cools quickly at first, then more and more slowly. You will learn to sketch that behavior, write its formula, and simulate it with one line of code. Later circuit and magnetism units reuse the same pattern.

> [!question] Entry Prediction  
> Coffee at 90 °C sits in a 20 °C room. After 20 minutes it reads about 46 °C, a drop of about 44 degrees.
>
> What will it read at 40 minutes: **(a)** about 2 °C, **(b)** 20 °C, or **(c)** about 29 °C? Write down your choice and one sentence saying why.

> [!check]- Answer & Why  
> **(c), about 29 °C**, assuming the simple cooling model built below.
>
> - (a) repeats the same 44-degree drop. That would take the coffee far below room temperature, and nothing in a 20 °C room would drive it there.
> - (b) assumes the cooling finishes. But as the coffee nears 20 °C, its cooling slows.
> - (c) works because the second 20 minutes starts with a much smaller temperature difference, so it removes a much smaller amount.

---

### Concrete-to-Abstract Model

#### Step 1: Watch the gap

The **gap** is how far the present value is from where it is heading. For our coffee, the gap is the coffee temperature minus the room temperature.

Suppose we have a lidded mug that obeys this rule: **each minute, it cools at a rate of one twentieth of the present gap.**

| Coffee temperature | Gap to room | Cooling rate right then |
| --- | --- | --- |
| 90 °C | 70 °C | 3.5 °C per minute |
| 55 °C | 35 °C | 1.75 °C per minute |
| 30 °C | 10 °C | 0.5 °C per minute |

Halve the gap and the rate halves. That is what **rate proportional to the remaining gap** means.

```mermaid
flowchart LR
    X["Present value x"] --> G["Gap: x_final minus x"]
    G --> R["Rate: gap divided by tau"]
    R -->|"changes x over a short time"| X
    X -.->|"as x nears x_final"| S["Gap shrinks, so rate shrinks"]
```

The loop limits itself: change shrinks the gap, and a smaller gap slows the change.

#### Step 2: Name the parts

$$
\frac{dx}{dt}=\frac{x_{\text{final}}-x}{\tau}
$$

- $x$ is the present value (here, coffee temperature).
- $x_0$ is the **initial value**, the value at $t=0$ (90 °C).
- $x_{\text{final}}$ is the **final value**, the level that $x$ approaches (20 °C).
- $\tau$ (Greek "tau") is the **time constant** (20 min). A larger $\tau$ means slower change.

This is called a **first-order rate equation**: it gives the first rate of $x$ from the present value of $x$.

**Unit check:** (°C)/(min) on the right matches °C per minute on the left, so $\tau$ must be a time.

**Sign check:** if $x$ is above $x_{\text{final}}$, the rate is negative (falling). If $x$ is below it, the rate is positive (rising). One equation covers both.

**Final value without solving:** change stops when the rate is zero, which happens when $x=x_{\text{final}}$.

#### Step 3: Sketch before solving

1. Mark the starting point $x_0$.
2. Draw a dashed horizontal line at $x_{\text{final}}$.
3. Aim the starting slope so that a straight line would hit the dashed line at $t=\tau$.
4. Bend the curve so it flattens toward the dashed line without crossing it.

Step 3 works because the starting rate is $(x_{\text{final}}-x_0)/\tau$. Held for a time $\tau$, that rate would cover exactly the whole gap. The real curve slows down, so it gets only part of the way.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%" role="img">  
<title>Coffee cooling curve (svg_diagram)</title>  
<line x1="60" y1="270" x2="530" y2="270" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="270" x2="60" y2="25" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="222" x2="520" y2="222" stroke="currentColor" stroke-dasharray="6 5" />  
<line x1="60" y1="54" x2="152" y2="222" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="152" y1="270" x2="152" y2="160" stroke="currentColor" stroke-dasharray="2 4" />  
<polyline points="60,54 71.5,73.8 83,91.2 106,120.1 129,142.6 152,160.2 198,184.5 244,199.3 290,208.2 336,213.6 428,218.9 520,220.9" fill="none" stroke="`#d9822b`" stroke-width="3" />  
<circle cx="152" cy="160.2" r="4" fill="`#d9822b`" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="28" y="58">90</text>  
<text x="28" y="226">20</text>  
<text x="14" y="18">T (°C)</text>  
<text x="56" y="288">0</text>  
<text x="130" y="288">τ = 20</text>  
<text x="236" y="288">40</text>  
<text x="328" y="288">60</text>  
<text x="500" y="288">100 min</text>  
<text x="163" y="157">about 46 °C at t = τ</text>  
<text x="390" y="240">final value 20 °C</text>  
<text x="112" y="80">starting tangent hits 20 at t = τ</text>  
<text x="190" y="312">Cooling curve (svg_diagram)</text>  
</g>  
</svg>

#### Step 4: Solve it by adding up time slices

Let $g$ be the size of the gap, starting at $g_0$. Ask: **how long does the gap take to shrink from $g_0$ to $g$?**

Cut the shrinkage into tiny drops of size $\Delta r$. When the gap is about $r$, it shrinks at rate $r/\tau$. So one drop takes

$$
\Delta t\approx\frac{\Delta r}{r/\tau}=\tau\,\frac{\Delta r}{r}
$$

Adding all the slices and letting them become tiny turns the sum into a definite integral:

$$
t=\tau\int_{g}^{g_0}\frac{dr}{r}=\tau\ln\frac{g_0}{g}
$$

Undo the logarithm with the exponential to get $g=g_0e^{-t/\tau}$. Written in terms of $x$:

$$
\boxed{x(t)=x_{\text{final}}+(x_0-x_{\text{final}})\,e^{-t/\tau}}
$$

Read it as **value = destination + starting offset × fraction still remaining**.

**Check it.** At $t=0$, $e^0=1$, so $x=x_0$. Differentiating gives $-\frac{1}{\tau}(x_0-x_{\text{final}})e^{-t/\tau}$, which equals $(x_{\text{final}}-x)/\tau$, as required.

#### Step 5: Simulate it, one step at a time

Over a short time $\Delta t$, pretend the rate stays fixed, so you follow the tangent line briefly. Then recompute the rate and repeat. This is **Euler time-stepping** (said "oiler"):

$$
x_{\text{new}}=x_{\text{old}}+\frac{x_{\text{final}}-x_{\text{old}}}{\tau}\,\Delta t
$$

```python
import math

x0, x_final, tau = 90.0, 20.0, 20.0   # deg C, deg C, minutes
t_end = 20.0                          # minutes

for dt in [5.0, 1.0, 0.1]:
    x = x0
    for _ in range(round(t_end / dt)):
        x = x + (x_final - x) / tau * dt   # the one-line update rule
    print(f"dt={dt:4}  x={x:.2f}")

exact = x_final + (x0 - x_final) * math.exp(-t_end / tau)
print(f"exact    x={exact:.2f}")
```

| Step size $\Delta t$ | Result at 20 min | Error |
| --- | --- | --- |
| 5 min | 42.15 °C | 3.60 °C too low |
| 1 min | 45.09 °C | 0.66 °C too low |
| 0.1 min | 45.69 °C | 0.06 °C too low |
| exact formula | 45.75 °C | none |

Here each step holds the steeper, earlier cooling rate for too long. Smaller steps refresh the rate more often, so the error shrinks.

**Keep $\Delta t$ much smaller than $\tau$.** Each step multiplies the gap by $(1-\Delta t/\tau)$. At $\Delta t=\tau$, the simulation jumps to the final value in one step. Larger steps overshoot, and beyond $2\tau$ the error grows without limit. Those are failures of the simulation, not behavior of the coffee.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a cold drink warming up

A drink leaves the fridge at 4 °C into a 28 °C room, with $\tau=30$ min. Find its temperature at 45 min, the time it reaches 22 °C, and its update rule.

| Move | Calculation | Why this move |
| --- | --- | --- |
| 1. Identify values | $x_0=4$, $x_{\text{final}}=28$, $\tau=30$ | The surroundings set the destination. |
| 2. Sketch | Rises from 4 toward 28; starting slope $24/30=0.8$ °C/min | This gives the expected shape before any algebra. |
| 3. Write the solution | $x(t)=28-24e^{-t/30}$ | The starting offset is $4-28=-24$. |
| 4. Evaluate at 45 min | $28-24e^{-1.5}\approx 22.6$ °C | $45/30=1.5$ time constants have passed. |
| 5. Find the time for 22 °C | $t=30\ln(24/6)\approx 41.6$ min | The gap must shrink from 24 to 6. |
| 6. Simulate | `x = x + (28 - x) / 30 * dt` | New value = old value + rate × step. |

**Sense check:** 22 °C occurs at 41.6 min, slightly before the 22.6 °C reading at 45 min. The order is right for a rising curve.

#### Faded example: airing out a room

A crowded room empties and a fan runs steadily. The carbon dioxide level starts at 1420 ppm (parts per million). Incoming air has 420 ppm, the air stays well mixed, and $\tau=15$ min.

Given: $x_0=1420$, $x_{\text{final}}=420$, so the starting gap is 1000 ppm.

> [!question] Complete the remaining moves
>
> 1. Write $x(t)$.
> 2. Find the level at 30 min.
> 3. Find when the level reaches 620 ppm.
> 4. Write the update line, then take one step with $\Delta t=1$ min.

> [!check]- Answer & Why
>
> 1. $x(t)=420+1000e^{-t/15}$. The destination is the incoming air's level, and the offset of 1000 fades away.
> 2. 30 min is $2\tau$, so $x=420+1000e^{-2}\approx 555$ ppm.
> 3. The gap must be $620-420=200$. So $t=15\ln(1000/200)=15\ln 5\approx 24.1$ min.
> 4. `x = x + (420 - x) / 15 * dt`. One step gives $1420-1000/15\approx 1353$ ppm. The minus sign arises automatically because $420-x$ is negative.

#### Misconception 1: "It reaches the final value after one (or five) time constants"

| Time elapsed | Gap remaining | Gap closed |
| --- | --- | --- |
| $0$ | 100% | 0% |
| $1\tau$ | 36.8% | 63.2% |
| $2\tau$ | 13.5% | 86.5% |
| $3\tau$ | 5.0% | 95.0% |
| $5\tau$ | 0.7% | 99.3% |

One time constant closes only about 63% of the gap. Even at $5\tau$, some gap remains, because $e^{-5}$ is small but not zero. In the model, no finite time makes it exactly zero.

People often treat $5\tau$ as "settled". That is a practical convention, not arrival. Whether 0.7% matters depends on the precision you need: for the room's 1000 ppm gap, about 7 ppm remains.

#### Misconception 2: "Each time constant removes the same amount"

| Coffee interval | Gap at start | Gap at end | Amount removed |
| --- | --- | --- | --- |
| 0 to 20 min | 70.00 | 25.75 | 44.25 |
| 20 to 40 min | 25.75 | 9.47 | 16.28 |
| 40 to 60 min | 9.47 | 3.49 | 5.99 |

The **fraction** removed stays at about 63%. The **amount** removed shrinks, because it is that same fraction of a smaller gap. Equal amounts in equal times would give a straight line, which needs a constant rate.

#### When the model applies, and when it breaks

It applies when all of these hold:

- **One stored quantity** tells you the present state.
- The rate is **linear** in the gap: doubling the gap exactly doubles the rate.
- $\tau$ and $x_{\text{final}}$ stay **constant**.

It can break in these cases:

- **Uncovered hot coffee:** evaporation adds cooling that is not simply proportional to the gap.
- **Two quantities that lag each other:** coffee inside a thick mug wall with its own different temperature may need two linked equations.
- **A changing destination:** if the room temperature drifts continuously, the boxed formula no longer applies.

If $x_{\text{final}}$ **jumps once and then stays put**, you can still use it. Restart the clock at the jump, and use the value at that moment as the new $x_0$.

---

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> A classmate says: "After one time constant the coffee lost 44 degrees, so after a bit less than two it will be at room temperature." Explain what is wrong, using the link between gap and rate.

> [!check]- Answer & Why  
> The cooling rate is proportional to the present gap. After one time constant the gap is only about 26 degrees, so the rate is only about 37% of its starting value. The next time constant removes about 63% of those 26 degrees, not another 44. Every later interval again leaves about 37% of whatever was there, so the model approaches room temperature without reaching it exactly.

> [!question] 2. Find the time constant from data  
> A temperature probe reading 25 °C is plunged into water held at 75 °C. After 6 s it reads 55 °C. Assume first-order behavior. Find $\tau$, the reading at 12 s, and when the probe is within 0.5 °C of the water temperature.

> [!check]- Answer & Why
>
> - The gap falls from 50 to 20 in 6 s, so $6=\tau\ln(50/20)$ and $\tau=6/\ln 2.5\approx 6.55$ s.
> - Another 6 s multiplies the gap by the same factor, 0.4. The gap becomes 8, so the probe reads **67 °C**. Equal times give equal fractions.
> - For a gap of 0.5: $t=\tau\ln(50/0.5)=\tau\ln 100\approx 30.2$ s.

> [!question] 3. Transfer to a new system  
> A 0.020 kg object is released from rest in a fluid. Model only two forces: weight $mg$ downward and drag (the fluid's resistance) $bv$ upward, with $b=0.10$ N·s/m and $g=9.8$ m/s².
>
> (a) Use Newton's second law to find the rate equation for speed $v$, then identify $v_{\text{final}}$ and $\tau$.  
> (b) Sketch $v(t)$ and find $v$ at 0.20 s.  
> (c) Write the update line.  
> (d) If drag were $cv^2$ instead, could you still use your formula?

> [!check]- Answer & Why  
> **(a)** Taking downward as positive, $m\,dv/dt=mg-bv$. Rearranged:
>
> $$
> \frac{dv}{dt}=\frac{mg/b-v}{m/b}
> $$
>
> So $v_{\text{final}}=mg/b=1.96$ m/s and $\tau=m/b=0.20$ s. At the final speed, drag balances weight, so acceleration is zero.
>
> **(b)** The curve starts at 0 with slope $1.96/0.20=9.8$ m/s², then flattens toward 1.96 m/s. The starting slope is $g$ because drag is zero at zero speed. At $t=\tau$: $v=1.96(1-e^{-1})\approx 1.24$ m/s.
>
> **(c)** `v = v + (1.96 - v) / 0.20 * dt`, with `dt` much smaller than 0.20 s.
>
> **(d)** No. The rate $g-cv^2/m$ is not proportional to the gap in speed, so the single-$\tau$ exponential does not apply. You could still step it numerically by using the new rate in each Euler update.

**Ready to move on** if you can do all three, including the reason behind each step. If question 3 stopped you, practice rewriting a rate as $(\text{destination}-\text{value})/\tau$.

---

### Retention Anchors

**Core primitives**

| Idea | Compact form |
| --- | --- |
| Rate rule | $dx/dt=(x_{\text{final}}-x)/\tau$ |
| Solution | $x=x_{\text{final}}+(x_0-x_{\text{final}})e^{-t/\tau}$ |
| Time to shrink a gap | $t=\tau\ln(g_0/g)$ |
| Euler update | `x = x + (x_final - x) / tau * dt` |

**Causal chain:** gap sets rate → rate changes value → value shrinks gap → change slows.

**Sketch cue:** start at $x_0$, head toward $x_{\text{final}}$, aim the first tangent to arrive at $t=\tau$, then flatten.

**Number cue:** each $\tau$ leaves about 37% of the gap that was there before it.

**Boundary:** one stored quantity, rate linear in the gap, constant $\tau$ and $x_{\text{final}}$. For simulation, also keep $\Delta t\ll\tau$ (much smaller than $\tau$).
