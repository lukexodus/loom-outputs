## Parallel AC Branches: Add Current Arrows

### Advance Organizer

**Goal.** Three branches (one resistor, one capacitor, one inductor) hang across the same AC source. By the end you will find the current the source must supply, and explain why it can be *smaller* than the current in one of the branches.

**Prerequisites, one line each.**

- *Junction rule (ch03.it04):* charge cannot pile up at a node, so the current flowing into a node equals the current flowing out at every instant.
- *Series RLC (ch06.it04):* a phasor is a rotating arrow whose horizontal shadow is the sinusoid. In a series circuit we used the shared *current* as the 0° reference arrow, and the voltages across R, L and C became arrows to add.

**Three new ideas** (all introduced below):

1. **Common-voltage reference phasor:** in parallel, the shared quantity is *voltage*, so the voltage arrow defines 0°.
2. **Phasor form of the junction rule:** the branch current arrows add as vectors to give the source current arrow.
3. **Cancellation of opposed L and C currents:** the capacitor arrow and inductor arrow point in opposite directions, so they subtract.

**When it applies.** Ideal R, L and C branches in parallel, one steady sinusoidal source at one frequency. "Ideal" means no winding or wire resistance. A *branch* is one path between the two shared nodes. An *amplitude* is the peak value of a sinusoid; use amplitudes or rms for *all* arrows, never a mix.

> [!question] Entry Prediction  
> A 12 V (amplitude) source feeds three branches. The resistor branch carries a current of amplitude 3 A, the capacitor branch 4 A, and the inductor branch 6 A. An ammeter in the source wire reads the source current amplitude. Is it 13 A, 3 A, or something else? Commit to a guess before opening the answer.

> [!check]- Answer & Why  
> It is about **3.6 A**, far below 13 A and even below the 6 A in the inductor branch. The three currents peak at *different moments*, so their peaks never stack. Adding the amplitudes (3 + 4 + 6 = 13) would only be correct if all three peaked at the same instant. The rest of this unit shows how to add them correctly.

### Conceptual Why + Worked Example

#### Concrete first: the numbers at four instants

Let the source voltage be $v = 12\cos\theta$, where $\theta = \omega t$. The resistor current is in phase with $v$. The capacitor current leads by a quarter cycle. The inductor current lags by a quarter cycle:

$$
i_R = 3\cos\theta,\qquad i_C = 4\cos(\theta + 90^\circ) = -4\sin\theta,\qquad i_L = 6\cos(\theta - 90^\circ) = 6\sin\theta
$$

The junction rule holds instant by instant, so $i_s = i_R + i_C + i_L$.

| $\theta$ | $i_R$ (A) | $i_C$ (A) | $i_L$ (A) | $i_s$ (A) |
| --- | --- | --- | --- | --- |
| 0° | 3 | 0 | 0 | 3 |
| 90° | 0 | −4 | 6 | 2 |
| 180° | −3 | 0 | 0 | −3 |
| 270° | 0 | 4 | −6 | −2 |

Look at the row for 0°. The resistor current is at its peak, but the other two are zero. Every branch peaks at a different row, and the sum never reaches 13.

#### Representational: arrows

Each current is the horizontal shadow of a rotating arrow. The shadow of a vector sum equals the sum of the shadows, so the junction rule holds for the arrows themselves:

$$
\vec I_s = \vec I_R + \vec I_C + \vec I_L
$$

That is the **phasor form of the junction rule**. The **common-voltage reference phasor** sets the directions: $V$ points at 0°, $I_R$ points along it, $I_C$ points 90° ahead (up), and $I_L$ points 90° behind (down).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 300" role="img" aria-label="Current phasor diagram for parallel R, L, C branches (svg_diagram)" width="100%" style="max-width:460px">  
<title>Parallel branch currents as arrows (svg_diagram)</title>  
<line x1="50" y1="150" x2="305" y2="150" stroke="currentColor" stroke-opacity="0.3" stroke-width="1" />  
<text x="300" y="143" font-size="12" text-anchor="end" fill="currentColor">V, 0°</text>  
<line x1="120" y1="150" x2="180" y2="150" stroke="`#378ADD`" stroke-width="3" marker-end="url(#ahR)" />  
<text x="186" y="165" font-size="12" fill="`#378ADD`">I_R = 3 A</text>  
<line x1="120" y1="150" x2="120" y2="70" stroke="`#1D9E75`" stroke-width="3" marker-end="url(#ahC)" />  
<text x="130" y="75" font-size="12" fill="`#1D9E75`">I_C = 4 A (leads V by 90°)</text>  
<line x1="120" y1="150" x2="120" y2="270" stroke="`#D85A30`" stroke-width="3" marker-end="url(#ahL)" />  
<text x="130" y="270" font-size="12" fill="`#D85A30`">I_L = 6 A (lags V by 90°)</text>  
<line x1="180" y1="150" x2="180" y2="190" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="4 3" />  
<line x1="120" y1="190" x2="180" y2="190" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="4 3" />  
<text x="112" y="172" font-size="11" text-anchor="end" fill="currentColor">net reactive 2 A</text>  
<line x1="120" y1="150" x2="180" y2="190" stroke="`#7F77DD`" stroke-width="3" marker-end="url(#ahS)" />  
<text x="190" y="208" font-size="12" fill="`#7F77DD`">I_s = 3.6 A, lags V by 33.7°</text>  
</svg>

The tall green arrow and the long red arrow point in opposite directions, so they partly cancel. Only a 2 A downward remainder is left to combine with the 3 A resistor arrow.

#### The procedure, with a reason for every step

1. **Draw the voltage reference at 0°.** All branches share the same two nodes, so they share one voltage.
2. **Find each branch magnitude** with $I = V/R$, $V/X_C$ or $V/X_L$: $12/4 = 3$ A, $12/3 = 4$ A, $12/2 = 6$ A. These are the reactance values behind the numbers above, with $R = 4\ \Omega$, $X_C = 3\ \Omega$, $X_L = 2\ \Omega$.
3. **Place the arrows:** $I_R$ at 0°, $I_C$ at +90° (leads), $I_L$ at −90° (lags), because that is how each element's current sits relative to its voltage.
4. **Cancel the opposed pair:** the reactive remainder is $I_C - I_L = 4 - 6 = -2$ A, which points downward.
5. **Combine the perpendicular parts:** $I_s = \sqrt{3^2 + (-2)^2} = \sqrt{13} \approx 3.61$ A. Its angle is $\arctan(-2/3) \approx -33.7^\circ$, so the source current lags the voltage.
6. **Check against a trace.** At $\theta = 0^\circ$ the table says $i_s = 3$, and $3.61\cos(-33.7^\circ) = 3.0$ ✓. At $90^\circ$ the table says 2, and $3.61\cos(56.3^\circ) = 2.0$ ✓.

The same check by brute force in Python. It scans one cycle and keeps the largest $|i_s|$:

```python
import math
peak = 0
for deg in range(360):
    th = math.radians(deg)
    i_r = 3 * math.cos(th)
    i_c = 4 * math.cos(th + math.pi / 2)
    i_l = 6 * math.cos(th - math.pi / 2)
    peak = max(peak, abs(i_r + i_c + i_l))
print(round(peak, 1))   # prints 3.6
```

#### Two tempting shortcuts, refuted

**Misconception 1: "Source current is the sum of the branch current amplitudes."** That gives 13 A. It is only valid when all arrows point the same way, as when every branch is a resistor (the ch03.it04 case, where DC currents add as plain numbers). Here the arrows point in three different directions, so the peaks never coincide.

**Misconception 2: "Parallel impedances add directly."** Adding $4 + 3 + 2 = 9\ \Omega$ is the *series* rule. Adding magnitudes of *impedances* in parallel by the DC reciprocal rule gives $1/(1/4 + 1/3 + 1/2) = 0.92\ \Omega$, which is the same mistake as the 13 A sum, since $12\text{ V}/13\text{ A} = 0.92\ \Omega$. The true magnitude of the whole combination comes from the arrow sum: $Z = V/I_s = 12/3.61 \approx 3.3\ \Omega$.

|  | Series (ch06.it04) | Parallel (this unit) |
| --- | --- | --- |
| What is shared | current | voltage |
| Reference arrow at 0° | current | voltage |
| Arrows you add | voltages | currents |
| Total impedance magnitude | $V_s/I$ | $V/I_s$ |

### Faded Example

A 24 V (amplitude) source drives $R = 8\ \Omega$, $X_C = 3\ \Omega$, $X_L = 6\ \Omega$ in parallel. Steps A and B are done for you.

> [!question] Fill in steps C–E  
> **A. Branch currents (done).** $I_R = 24/8 = 3$ A at 0°, $I_C = 24/3 = 8$ A at +90°, $I_L = 24/6 = 4$ A at −90°.  
> **B. Directions (done).** Voltage is the 0° reference; $I_C$ points up, $I_L$ points down.  
> **C.** Compute the net reactive current (size and direction) from $I_C$ and $I_L$.  
> **D.** Compute $I_s$ from $I_R$ and the net reactive current.  
> **E.** Give the angle of $I_s$ (lead or lag?), and compute $|Z| = V/I_s$. Is $I_s$ larger or smaller than the biggest branch current?

> [!check]- Answer & Why  
> **C.** $I_C - I_L = 8 - 4 = 4$ A, pointing **up**, because the larger (capacitor) arrow wins the cancellation.  
> **D.** $I_s = \sqrt{3^2 + 4^2} = 5$ A.  
> **E.** $\varphi = \arctan(4/3) \approx +53.1^\circ$, positive because the net arrow points up, so the source current **leads** the voltage. $|Z| = 24/5 = 4.8\ \Omega$. The source supplies 5 A, which is less than the 8 A in the capacitor branch (and far below the amplitude sum of 15 A). The inductor branch absorbs 4 A of the capacitor branch's 8 A, so the source only has to cover the 4 A difference plus the resistor current.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Inductor with winding resistance (real coil) | Its current is no longer exactly −90°, so the cancellation is incomplete | Treat that branch as series R–L, using its own impedance and phase from ch06.it04, and place its arrow at that angle |
| Source or wire resistance | Voltage at the shared nodes is less than the source's EMF | Use the *node* voltage as the reference |
| Sources or branches at different frequencies | Arrows rotate at different rates, so they cannot be added as fixed vectors | Analyze each frequency separately |
| Non-sinusoidal branch (e.g. a diode) | The current has no single arrow | The method does not apply |
| Mixing rms and amplitude | Arrow lengths are inconsistent | Pick one measure for every arrow |

The method is exact for ideal, linear branches in steady sinusoidal operation. It says nothing about what happens right after the source is switched on.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 60 V (amplitude) source feeds $R = 12\ \Omega$, $X_C = 4\ \Omega$, $X_L = 20\ \Omega$ in parallel. Find (a) each branch current, (b) the source current amplitude and whether it leads or lags the voltage, (c) $|Z|$ of the combination, and (d) whether the amplitude sum of the branches would give the right answer, and why.

> [!check]- Answer & Why  
> **(a)** $I_R = 5$ A, $I_C = 15$ A, $I_L = 3$ A.  
> **(b)** Net reactive current $= 15 - 3 = 12$ A, upward. $I_s = \sqrt{5^2 + 12^2} = 13$ A. The angle is $\arctan(12/5) \approx +67.4^\circ$, so the source current **leads**.  
> **(c)** $|Z| = 60/13 \approx 4.6\ \Omega$.  
> **(d)** No. The amplitude sum is 23 A, because it treats three arrows pointing in different directions as if they pointed the same way.

> [!question] Novel case  
> Keep the same source, $R$ and capacitor, but swap the inductor for one with $X_L = 4\ \Omega$. What are $I_L$, the net reactive current and $I_s$? What does the source supply compared with what each reactive branch carries?

> [!check]- Answer & Why  
> $I_L = 60/4 = 15$ A, equal to $I_C$. The two reactive arrows are equal and opposite, so they cancel exactly and the net reactive current is **0**. Then $I_s = I_R = 5$ A, in phase with the voltage. The source supplies only the 5 A the resistor needs, even though 15 A flows in each reactive branch. That current circulates between the capacitor and inductor, passing through neither the source nor the resistor. The next unit takes up this special case.

### Retention Anchors

**Decision triggers**

- Branches share two nodes → they share *voltage* → draw voltage at 0° and add *currents* as arrows.
- Find each branch current as $V$ divided by that branch's $R$, $X_C$ or $X_L$.
- Capacitor arrow up (leads), inductor arrow down (lags), resistor arrow at 0°.

**Invariants**

- The junction rule holds at every instant; the arrow form is just its sinusoid version.
- $I_s = \sqrt{I_R^2 + (I_C - I_L)^2}$, which never exceeds $I_R + I_C + I_L$.
- $|Z| = V/I_s$ gives the combined impedance magnitude.

**Error traps**

- Adding branch amplitudes as plain numbers.
- Using the series rule ($Z_1 + Z_2 + Z_3$) for parallel branches.
- Forgetting to subtract $I_L$ from $I_C$ (or subtracting in the wrong order, which flips lead and lag).
- Mixing rms and amplitude values across branches.
