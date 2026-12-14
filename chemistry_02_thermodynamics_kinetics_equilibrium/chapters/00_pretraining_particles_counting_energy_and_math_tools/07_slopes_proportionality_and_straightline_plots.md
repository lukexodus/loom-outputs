## Slopes, Proportionality, and Straight-Line Plots

### Advance Organizer

**Goal.** Read a table or graph, find how fast one quantity changes with another (the *slope*), and decide whether two quantities are *proportional*. When the data fall on a curve, replot them so they form a straight line and read a constant from that line.

**Why now.** Later chapters give you data on how a quantity changes over time or with temperature. Two questions will keep coming up: *how fast* does something happen, and *how far* does it go? Both are answered by reading constants off straight-line graphs. This unit only builds the graph tool. The contrast between "how fast" and "how far" comes later.

**Two prerequisites, one sentence each.**

- *Reading a table or graph:* to read a value from a graph, find $x$ on the horizontal axis, move straight up to the line or curve, then read across to $y$.
- *Rearranging an equation:* do the same operation to both sides until the unknown stands alone, for example $b = y - mx$ from $y = mx + b$.

**New words, pre-trained.**

- $\Delta$ (Greek capital "delta") means "change in," always final minus initial. So $\Delta x = x_2 - x_1$.
- **Slope** is how much $y$ changes for each 1 unit that $x$ increases.
- **Proportional** means two quantities keep a constant ratio.
- **Intercept** is the value of $y$ where the line crosses the $y$-axis, which is where $x = 0$.

**When this procedure applies.** Use it whenever you have paired measurements ($x$ and $y$ values) and want a constant that describes how they are linked.

> [!question] Entry Prediction  
> A gas sample is squeezed at fixed amount and temperature. Its pressure $P$ is measured at three volumes $V$.
>
| V (L) | P (atm) |
| --- | --- |
| 1.0 | 4.0 |
| 2.0 | 2.0 |
| 4.0 | 1.0 |
>
> A student says: "Pressure falls as volume rises, so I'll draw one straight line through all three points and call its steepness *the* slope."
>
> **Predict:** compute the steepness between the first two points, $\dfrac{P_2 - P_1}{V_2 - V_1}$, and between the last two. Are they equal? What does your answer say about the student's plan?

> [!check]- Answer & Why  
> First pair: $\dfrac{2.0 - 4.0}{2.0 - 1.0} = -2.0$ atm/L. Last pair: $\dfrac{1.0 - 2.0}{4.0 - 2.0} = -0.50$ atm/L.
>
> The steepness is four times smaller in the second stretch. A straight line has one steepness everywhere, so one ruler line cannot pass through all three points. The slope belongs to a *pair of points*. On a curve it changes from place to place. The rest of this unit shows how to straighten a curve like this one so a single constant can describe it.

---

### Conceptual Why + Worked Example

#### Part 1: Slope as "change in y per change in x" (concrete first)

Start with something you already know how to compute. Water has a molar mass of 18.0 g/mol, so $n$ moles of water have mass $18.0\,n$ grams.

| n (mol) | mass (g) | mass ÷ n (g/mol) |
| --- | --- | --- |
| 0 | 0 | not defined |
| 1 | 18.0 | 18.0 |
| 2 | 36.0 | 18.0 |
| 3 | 54.0 | 18.0 |

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 250" role="img" aria-labelledby="slope-title" font-family="sans-serif" font-size="12">  
 <title id="slope-title">(svg_diagram) Mass of water versus moles, with a rise-and-run triangle giving a slope of 18.0 g per mol</title>  
 <line x1="60" y1="200" x2="330" y2="200" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="20" x2="60" y2="200" stroke="currentColor" stroke-width="1.5" />  
 <text x="60" y="14" fill="currentColor">mass (g)</text>  
 <text x="190" y="238" fill="currentColor">moles, n (mol)</text>  
 <text x="56" y="204" text-anchor="end" fill="currentColor">0</text>  
 <text x="56" y="150" text-anchor="end" fill="currentColor">18.0</text>  
 <text x="56" y="96" text-anchor="end" fill="currentColor">36.0</text>  
 <text x="56" y="42" text-anchor="end" fill="currentColor">54.0</text>  
 <text x="60" y="216" text-anchor="middle" fill="currentColor">0</text>  
 <text x="140" y="216" text-anchor="middle" fill="currentColor">1</text>  
 <text x="220" y="216" text-anchor="middle" fill="currentColor">2</text>  
 <text x="300" y="216" text-anchor="middle" fill="currentColor">3</text>  
 <line x1="60" y1="200" x2="300" y2="38" stroke="currentColor" stroke-width="2" />  
 <circle cx="60" cy="200" r="4" fill="currentColor" />  
 <circle cx="140" cy="146" r="4" fill="currentColor" />  
 <circle cx="220" cy="92" r="4" fill="currentColor" />  
 <circle cx="300" cy="38" r="4" fill="currentColor" />  
 <polyline points="140,146 300,146 300,38" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <text x="150" y="164" fill="currentColor">run: Δx = 3 − 1 = 2.0 mol</text>  
 <text x="308" y="98" fill="currentColor">rise: Δy = 36.0 g</text>  
 <text x="80" y="28" fill="currentColor">slope = 36.0 g ÷ 2.0 mol = 18.0 g/mol</text>  
</svg>

**Step-by-step rationale.**

1. **Pick two points on the line**, for example $(1,\ 18.0)$ and $(3,\ 54.0)$. Far-apart points make small reading errors matter less.
2. **Rise** is the change in $y$: $\Delta y = 54.0 - 18.0 = 36.0$ g.
3. **Run** is the change in $x$: $\Delta x = 3 - 1 = 2.0$ mol.
4. **Slope** is $m = \dfrac{\Delta y}{\Delta x} = \dfrac{36.0\text{ g}}{2.0\text{ mol}} = 18.0$ g/mol. *Why divide?* Dividing asks "how much $y$ for *one* unit of $x$," and that is the molar mass.
5. **The units of a slope are always (units of $y$) per (units of $x$).** The units tell you what the slope means.

The line obeys $y = mx + b$ with $m = 18.0$ g/mol and $b = 0$. That is **direct proportionality**. Doubling $x$ doubles $y$, the ratio $y/x$ never changes, and the line passes through the origin.

#### Part 2: Misconception check, "rising together means proportional"

> [!warning] Misconception 1: "Any two quantities that rise together are directly proportional."  
> Weigh the water in a beaker whose empty mass is 50.0 g.
>
| n (mol) | total mass (g) | total mass ÷ n |
| --- | --- | --- |
| 0 | 50.0 | not defined |
| 1 | 68.0 | 68.0 |
| 2 | 86.0 | 43.0 |
| 3 | 104.0 | 34.7 |
>
> The total mass rises with $n$, and the points still form a perfect line with slope $\dfrac{104.0 - 68.0}{3 - 1} = 18.0$ g/mol. But the ratio is not constant, and doubling $n$ from 1 to 2 takes the total from 68.0 to 86.0, not 136.0. The equation is $y = 18.0x + 50.0$, with intercept $b = 50.0$ g. **Proportional means a straight line through the origin ($b = 0$).** Rising together is weaker than that, and curves can rise together too.

#### Part 3: Inverse proportionality and replotting

**Inverse proportionality** means that when $x$ doubles, $y$ halves, so the *product* $xy$ stays constant: $y = k/x$. The gas data from the entry prediction are an example.

**Worked example (full trace).** Data: $(V, P) = (1.0, 4.0),\ (2.0, 2.0),\ (4.0, 1.0)$.

1. **Test for a line.** The raw slopes were $-2.0$ and $-0.50$ atm/L. They differ, so $P$ vs $V$ is a curve.
2. **Look for the pattern.** $V$ doubles and $P$ halves, twice in a row. Check the products: $4.0 \times 1.0 = 2.0 \times 2.0 = 1.0 \times 4.0$... more carefully, $PV = 4.0,\ 4.0,\ 4.0$ atm·L. The product is constant, so this is inverse proportion: $P = k/V$ with $k = 4.0$ atm·L.
3. **Rewrite in the form $y = mx + b$.** $P = k \cdot \dfrac{1}{V} + 0$. If the new horizontal quantity is $1/V$, the relation is a straight line with $m = k$ and $b = 0$. *This is the replot idea: choose a different thing to put on an axis so that the relation becomes $y = mx + b$.*
4. **Build the new column.**

| 1/V (L⁻¹) | P (atm) |
| --- | --- |
| 1.00 | 4.0 |
| 0.50 | 2.0 |
| 0.25 | 1.0 |

5. **Check straightness.** The slopes between neighbours are $\dfrac{2.0-4.0}{0.50-1.00} = 4.0$ and $\dfrac{1.0-2.0}{0.25-0.50} = 4.0$. They are equal, so the replot is a line.
6. **Read the constant.** Slope $= 4.0$ atm·L and intercept $= 0$.
7. **Connect to what you know.** Since $PV = nRT$, we have $P = nRT \cdot \tfrac{1}{V}$. With $n$ and $T$ fixed, the slope of $P$ vs $1/V$ equals $nRT$. The graph hands you $nRT = 4.0$ atm·L.
8. **Use it (within the data range).** At $V = 3.0$ L, $P = 4.0 \times \tfrac{1}{3.0} = 1.3$ atm.

#### Part 4: Choosing the replot

Which quantity should go on each axis? Use the pattern in the data. This decision flow shows the order of questions to ask:

```mermaid
flowchart TD
  A["Table of x and y"] --> B["Compute slope between each neighbouring pair"]
  B --> C{"Slopes equal?"}
  C -->|"Yes"| D{"Intercept near 0?"}
  D -->|"Yes"| E["Direct proportion: y = mx"]
  D -->|"No"| F["Straight line, not proportional: y = mx + b"]
  C -->|"No: curve"| G{"What pattern does y follow as x steps up?"}
  G -->|"x doubles, y halves: xy constant"| H["Plot y against 1/x"]
  G -->|"x doubles, y quadruples: y/x squared constant"| I["Plot y against x squared"]
  G -->|"Equal steps in x multiply y by the same factor"| J["Plot ln y against x"]
  H --> K{"Straight now?"}
  I --> K
  J --> K
  K -->|"Yes"| L["Read slope with units and intercept"]
  K -->|"No"| G
```

**Why $\ln y$ vs $x$ straightens a repeated-factor pattern.** Take a quantity that is multiplied by the same factor in every equal time step. (You have traced update rules like this by hand.) The next worked example shows why the log rules turn that pattern into a line.

#### Part 5: A curve has no single slope

> [!warning] Misconception 2: "A curve has the same slope everywhere."  
> **Worked example.** A dissolved substance is used up so that its concentration $c$ is halved every 5 minutes.
>
| t (min) | c (mol/L) | raw slope to next row (mol/L per min) |
| --- | --- | --- |
| 0 | 8.0 | $\dfrac{4.0-8.0}{5} = -0.80$ |
| 5 | 4.0 | $\dfrac{2.0-4.0}{5} = -0.40$ |
| 10 | 2.0 | $\dfrac{1.0-2.0}{5} = -0.20$ |
| 15 | 1.0 |  |
>
> The steepness shrinks as the curve flattens, so it has no single slope. Any number you quote is only "the slope between these two points." The slope has to be *made* constant by a replot.
>
> **Find the replot.** Each 5 min multiplies $c$ by $\tfrac12$, so $c = 8.0 \times \left(\tfrac12\right)^{t/5}$. Take $\ln$ of both sides. Products add and powers multiply, so
>
> $$
> \ln c = \ln 8.0 + \frac{t}{5}\,\ln\tfrac12 = \ln 8.0 - \frac{\ln 2}{5}\,t.
> $$
>
> This has the form $y = b + mx$, with $y = \ln c$, $x = t$, $b = \ln 8.0$ and $m = -\dfrac{\ln 2}{5}$.
>
| t (min) | ln c |
| --- | --- |
| 0 | 2.079 |
| 5 | 1.386 |
| 10 | 0.693 |
| 15 | 0.000 |
>
> Every 5 min, $\ln c$ drops by $0.693$, so the slope is $\dfrac{0.000 - 2.079}{15 - 0} = -0.1386$ min⁻¹ (the same as $-\ln 2/5$). The intercept $2.079 = \ln 8.0$ recovers the starting concentration. A $\ln$ has no units, so the slope has units of 1/min. This is how a graph delivers a constant that describes how fast something changes.

---

### Faded Example

A 4.0 kg cart is timed at several speeds $v$. Kinetic energy is $KE = \tfrac12 m v^2$. Some steps are done for you, and you complete the rest.

| v (m/s) | KE (J) |
| --- | --- |
| 1.0 | 2.0 |
| 2.0 | 8.0 |
| 3.0 | 18.0 |
| 4.0 | 32.0 |

> [!question] Complete the steps  
> **Step 1 (done).** Raw slope from 1.0 to 2.0 m/s: $\dfrac{8.0-2.0}{2.0-1.0} = 6.0$ J per (m/s).  
> **Step 2 (yours).** Compute the raw slopes for 2→3 and 3→4. Is $KE$ vs $v$ a line?  
> **Step 3 (yours).** When $v$ doubled from 1.0 to 2.0, by what factor did $KE$ change? Which quantity should go on the horizontal axis?  
> **Step 4 (yours).** Build the new column, check straightness, and find the slope with units.  
> **Step 5 (yours).** Compare with $KE = \tfrac12 m v^2$ to find what the slope equals, then solve for $m$ and check it against 4.0 kg.

> [!check]- Answer & Why  
> **Step 2:** $\dfrac{18.0-8.0}{1.0} = 10.0$ and $\dfrac{32.0-18.0}{1.0} = 14.0$ (J per m/s). The slopes keep growing, so it is a curve. It also shows that $KE$ and $v$ rise together without being proportional (Misconception 1 again).
>
> **Step 3:** The factor was $8.0/2.0 = 4$, which is $2^2$. $KE$ goes as the *square* of $v$, so plot $KE$ against $v^2$.
>
> **Step 4:** $v^2 = 1.0,\ 4.0,\ 9.0,\ 16.0$ m²/s². Slopes between neighbours: $\dfrac{8.0-2.0}{4.0-1.0} = 2.0$, $\dfrac{18.0-8.0}{9.0-4.0} = 2.0$, $\dfrac{32.0-18.0}{16.0-9.0} = 2.0$. They are equal, so it is a line. Slope $= 2.0$ J/(m²/s²) $= 2.0$ J·s²/m², and the intercept is 0.
>
> **Step 5:** $KE = \tfrac12 m\,(v^2)$ matches $y = mx$ with $x = v^2$, so slope $= \tfrac12 m$. Rearranging, $m = 2 \times 2.0 = 4.0$ kg. ✔ The units also agree, because 1 J = 1 kg·m²/s², so J·s²/m² reduces to kg.
>
> *Why this works:* the replot turned a mechanism ($KE = \tfrac12 m v^2$) into $y = mx$. The slope is the constant ($\tfrac12 m$) and the replot axis is the changing part ($v^2$).

---

### Boundary Conditions & Failure Modes

**1. A good line over a narrow range does not license far extrapolation.** Over a short stretch, nearly any smooth curve looks straight. Take $P = 4.0/V$ and measure only near $V = 4.0$ L:

| V (L) | 3.9 | 4.0 | 4.1 |
| --- | --- | --- | --- |
| P (atm) | 1.026 | 1.000 | 0.976 |

The slope is $\dfrac{0.976-1.026}{4.1-3.9} = -0.25$ atm/L. Extend that straight line and compare it with the truth:

| V (L) | line says (atm) | true (atm) |
| --- | --- | --- |
| 6.0 | 0.50 | 0.67 |
| 8.0 | 0.00 | 0.50 |
| 12.0 | −1.00 | 0.33 |

The line eventually predicts a negative pressure, which is impossible. *Why:* the real slope was changing slowly, and a narrow window hides that. Trust a line only inside the range you measured, or where a mechanism (such as $PV = nRT$ for an ideal gas) tells you the same rule keeps holding.

**2. The replot must actually come out straight.** If your replot is still curved, you chose the wrong one. That is a result, not a failure. Return to the decision flow and try another.

**3. Real measurements scatter.** Draw one line that passes close to *all* the points. Then compute the slope from two points *on your drawn line*, far apart, not from two data points that sit off it.

**4. A line may bend later.** A straight $\ln c$ plot only says the "same fraction each step" rule held over the times measured. If later points leave the line, something else has started to matter.

**5. Always report the units of the slope.** "−0.1386" alone is incomplete. "−0.1386 min⁻¹" says what the constant means.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: classify and read the line  
> Three tables, each with $x$ in the first row and $y$ in the second:
>
|  | x | 1 | 2 | 3 or 4 |
| --- | --- | --- | --- | --- |
| **A** | x | 1 | 2 | 3 |
|  | y | 5 | 10 | 15 |
| **B** | x | 1 | 2 | 4 |
|  | y | 12 | 6 | 3 |
| **C** | x | 1 | 2 | 3 |
|  | y | 7 | 9 | 11 |
>
> For each, decide: direct proportion, inverse proportion, or straight line that is *not* proportional. Give the constant ($m$, $k$, or $m$ and $b$) and say what you would plot.

> [!check]- Answer & Why  
> **A: direct proportion.** The slope is a constant $\dfrac{10-5}{2-1} = 5$, $y/x = 5$ every time, and $b = 0$. Plot $y$ vs $x$, $m = 5$.
>
> **B: inverse proportion.** The slopes are $-6$ then $-1.5$ (a curve), but the product $xy = 12$ is constant. Plot $y$ vs $1/x$ (values 1.00, 0.50, 0.25). The slope is $\dfrac{12-3}{1.00-0.25} = 12$, so $k = 12$.
>
> **C: straight line, not proportional.** The slopes are $2$ and $2$, but $y = 2x + 5$. The intercept $b = 5 \neq 0$, and the ratios $y/x = 7,\ 4.5,\ 3.67$ are not constant. Rising together is not enough for proportionality, and a nonzero intercept is the giveaway.

> [!question] Novel Case: a new setting, a new replot  
> A dissolved dye is broken down. Its concentration $c$ (mol/L) is measured every 6 min:
>
| t (min) | 0 | 6 | 12 | 18 |
| --- | --- | --- | --- | --- |
| c (mol/L) | 0.900 | 0.300 | 0.100 | 0.0333 |
>
> (a) Show that $c$ vs $t$ has no single slope. (b) Pick and justify a replot, build it, and find the slope with units. (c) Use your line to estimate $c$ at $t = 9$ min. (d) A classmate uses the same line to claim $c$ at $t = 300$ min. How do you respond?

> [!check]- Answer & Why  
> **(a)** Raw slopes: $\dfrac{0.300-0.900}{6} = -0.100$, then $-0.0333$, then $-0.0111$ mol/L per min. They keep shrinking, so there is no single slope.
>
> **(b)** Each 6 min multiplies $c$ by $\tfrac13$ ($0.900 \to 0.300 \to 0.100 \to 0.0333$). Equal steps in $x$ give the same factor in $y$, so plot $\ln c$ vs $t$. The values are $-0.105,\ -1.204,\ -2.303,\ -3.401$. They drop by $1.099$ every 6 min, so the slope is $\dfrac{-3.401-(-0.105)}{18-0} = -0.183$ min⁻¹. The intercept, $-0.105$, is $\ln 0.900$.
>
> **(c)** At $t = 9$: $\ln c = -0.105 - 0.183(9) = -1.753$, so $c \approx 0.173$ mol/L. This is between the measured points at 6 and 12 min, which gave 0.300 and 0.100. It also equals $\sqrt{0.300 \times 0.100}$, as expected for a repeated-factor pattern. *Interpolation is safe.*
>
> **(d)** At 300 min the line predicts a vanishingly small concentration (roughly $10^{-24}$ mol/L), about 280 min beyond the last measurement. Nothing in the data shows the same rule holds that far out, and other effects may matter at such tiny amounts [Inference]. Say what the line supports (0–18 min, and gently a little beyond), and say that the 300 min value would need new measurements.

---

### Retention Anchors

**Decision triggers**

| If you see… | Do this |
| --- | --- |
| A table or graph and a question about "how fast" or "how much per…" | Compute $\Delta y / \Delta x$ with units |
| Slopes between neighbouring pairs are equal | It is a line. Check the intercept to see if it is proportional |
| Slopes change | It is a curve, so look for a pattern and replot |
| $xy$ constant ($x$ doubles, $y$ halves) | Plot $y$ vs $1/x$ |
| $y$ quadruples when $x$ doubles | Plot $y$ vs $x^2$ |
| Equal steps in $x$ multiply $y$ by the same factor | Plot $\ln y$ vs $x$ |

**Invariants**

- Slope $= \dfrac{y_2 - y_1}{x_2 - x_1}$, with units "y per x."
- Direct proportion means $y = mx$: a straight line through the origin, with $y/x$ constant.
- Inverse proportion means $xy = k$: a curve that becomes a line, through the origin, when $y$ is plotted against $1/x$.
- Replotting means rewriting the relation as $y = mx + b$ and plotting against *that* $x$. Then slope and intercept carry the constants.

**Error traps**

- Two quantities rising together does *not* mean proportional. Check $b = 0$.
- A curve has a different slope between different pairs of points, so never quote one slope for a curve.
- Take the slope from two far-apart points *on the line*, not from scattered data points.
- A line that fits a narrow range does not prove the rule holds far outside it.
- Always attach units to the slope. They say what the constant means.

**Next:** ch00.it08 counts the number of ways particles can be arranged, building on the table-and-pattern habits from this unit.
