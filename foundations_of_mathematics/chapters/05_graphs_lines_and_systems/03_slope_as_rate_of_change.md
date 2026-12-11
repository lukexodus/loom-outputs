## Slope as Rate of Change

### Advance Organizer

**Where you are.** Chapter 5 is about pictures of relationships. In ch05.it01 you learned that a graph is the set of all solution points $(x, y)$ drawn on the coordinate plane. In ch05.it02 you learned that similar triangles (same angles, different size) have equal ratios of corresponding sides. This unit combines those two ideas.

**What problem this solves.** Many relationships come down to one question: *if the input changes by this much, how much does the output change?* For a straight-line graph, a single number answers that question at every place on the line. That number is the **slope**. The next unit (ch05.it04, Equations of Lines) uses slope to write equations for lines. Much later, calculus extends the idea of "change per unit" to curved graphs.

**Words used in this unit (pre-training):**

| Term | Plain meaning |
| --- | --- |
| **Input** | The number you choose or control, usually $x$, measured horizontally. |
| **Output** | The number that results, usually $y$, measured vertically. |
| **Run** | The change in input between two points (horizontal step). |
| **Rise** | The change in output between the same two points (vertical step). It is negative if the output goes down. |
| $\Delta$ ("delta") | Shorthand for "change in." $\Delta x$ means "change in $x$" and is computed as end value minus start value. |
| **Rate** | One quantity's change divided by another quantity's change, read as "___ per ___." |

**The three new ideas (budget: 3 of 4):**

1. **Output change per unit of input.** Slope tells you how much the output changes when the input increases by exactly 1.
2. **Constant slope from similar triangles.** Any two points on a straight line give the same slope, and similar triangles explain why.
3. **Units of a rate.** A slope's units are *output units per input unit*.

> [!question] Entry Prediction  
> A tank is filled at a steady flow. At minute 2 it holds 50 liters. At minute 5 it holds 110 liters.  
> (a) How many liters are added per minute?  
> (b) Ana computes the rate using minutes 2 and 5. Ben uses minute 5 (110 L) and minute 8 (170 L). Will they get the same number?  
> (c) How much water is in the tank at minute 9?  
> Write down your answers before opening the check.

> [!check]- Answer & Why  
> **(a) 20 L per minute.** From minute 2 to minute 5, the time changes by $5 - 2 = 3$ minutes and the water changes by $110 - 50 = 60$ liters. So $60 \div 3 = 20$ liters per minute.  
> **(b) Yes, they agree.** Ben's calculation is $(170 - 110) \div (8 - 5) = 60 \div 3 = 20$. A steady flow adds the same amount every minute, so any two moments give the same rate. This unit shows the geometric reason in the graph.  
> **(c) 190 L.** From minute 5 to minute 9 is 4 minutes, and $4 \times 20 = 80$ more liters, so $110 + 80 = 190$.  
> **A common trap:** computing $110 \div 5 = 22$. That divides a *total* by a *time*, which only works if the tank started empty. It didn't. Going back 2 minutes from minute 2 removes 40 L, so it held 10 L at minute 0. A rate is about **changes**, not totals.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (watching the tank)

Picture standing beside the tank with a stopwatch. Every time one minute passes, the water level climbs by the same 20 liters. You don't need to know how much water was there at the start to say this. You only need to watch how much it *changes* while the clock *changes*.

That is the whole idea of a rate: two quantities change together, and you ask how much one changes for each single unit of the other.

#### Stage 2: Representational (table, then graph)

Put the readings in a table and add columns for the changes between consecutive rows:

| Time (min) | Water (L) | Change in time | Change in water | Water change ÷ time change |
| --- | --- | --- | --- | --- |
| 2 | 50 | — | — | — |
| 5 | 110 | 3 | 60 | 20 |
| 8 | 170 | 3 | 60 | 20 |
| 9 | 190 | 1 | 20 | 20 |

The last column never changes, even when the time steps have different sizes (3 minutes, then 1 minute). On a graph, each pair of points creates a **slope triangle**: go horizontally by the run, then vertically by the rise. The diagram below shows this for a general straight line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 330" font-family="sans-serif" font-size="13">  
<title>Two slope triangles on one straight line (svg_diagram)</title>  
<line x1="40" y1="300" x2="450" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="300" x2="40" y2="20" stroke="currentColor" stroke-width="1.5" />  
<text x="440" y="318" fill="currentColor">x (input)</text>  
<text x="46" y="24" fill="currentColor">y (output)</text>  
<line x1="40" y1="240" x2="440" y2="40" stroke="currentColor" stroke-width="2.5" />  
<path d="M80 220 L160 220 L160 180" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 3" />  
<path d="M152 220 L152 212 L160 212" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M98 220 A18 18 0 0 0 96.1 211.95" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="102" y="216" fill="currentColor">θ</text>  
<text x="96" y="238" fill="currentColor">run = 2</text>  
<text x="166" y="204" fill="currentColor">rise = 1</text>  
<circle cx="80" cy="220" r="4" fill="currentColor" />  
<circle cx="160" cy="180" r="4" fill="currentColor" />  
<text x="52" y="210" fill="currentColor">P(1, 2)</text>  
<text x="128" y="170" fill="currentColor">Q(3, 3)</text>  
<path d="M240 140 L400 140 L400 60" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 3" />  
<path d="M392 140 L392 132 L400 132" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M258 140 A18 18 0 0 0 256.1 131.95" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="262" y="136" fill="currentColor">θ</text>  
<text x="296" y="158" fill="currentColor">run = 4</text>  
<text x="406" y="104" fill="currentColor">rise = 2</text>  
<circle cx="240" cy="140" r="4" fill="currentColor" />  
<circle cx="400" cy="60" r="4" fill="currentColor" />  
<text x="206" y="128" fill="currentColor">R(5, 4)</text>  
<text x="360" y="52" fill="currentColor">S(9, 6)</text>  
</svg>

The small triangle has $\text{rise} \div \text{run} = 1 \div 2 = 0.5$. The large triangle has $2 \div 4 = 0.5$. The two triangles have different sizes, the same shape, and the same ratio.

#### Stage 3: Abstract (the invariant rule)

For any two points $(x_1, y_1)$ and $(x_2, y_2)$ on a line, the **slope**, traditionally written $m$, is

$$
m = \frac{\Delta y}{\Delta x} = \frac{\text{rise}}{\text{run}} = \frac{y_2 - y_1}{x_2 - x_1}, \qquad x_2 \neq x_1.
$$

**How to read it:** $m$ is the *output change per one unit of input change*. Multiplying both sides by the nonzero $\Delta x$ (the same operation on both sides) gives the **prediction form**:

$$
\Delta y = m \cdot \Delta x.
$$

In words: to predict the output change, multiply the slope by the input change.

**Units:** the units of $m$ are (output units) ÷ (input units), read as "output units **per** input unit." The tank's slope is $\dfrac{60 \text{ L}}{3 \text{ min}} = 20 \text{ L per min}$.

#### Worked Example 1 (complete): the tank, with a reason on every line

| Step | Work | Reason |
| --- | --- | --- |
| 1 | Start $(2, 50)$, end $(5, 110)$ | Name the two points, with input = minutes and output = liters |
| 2 | $\Delta y = 110 - 50 = 60$ L | Output change is end minus start |
| 3 | $\Delta x = 5 - 2 = 3$ min | Input change is end minus start, in the **same order** as step 2 |
| 4 | $m = \dfrac{60 \text{ L}}{3 \text{ min}} = 20$ L/min | Slope is output change divided by input change; units divide too |
| 5 | Reversed order: $\dfrac{50 - 110}{2 - 5} = \dfrac{-60}{-3} = 20$ | Using "end" and "start" the other way flips **both** signs, and a negative divided by a negative is positive, so nothing changes |
| 6 | Wrong mix: $\dfrac{110 - 50}{2 - 5} = \dfrac{60}{-3} = -20$ | Mixing orders flips only one sign. **Always subtract in the same order on top and bottom.** |

#### Worked Example 2 (complete): a falling output

A candle is 18 cm tall after 1 hour of burning and 12 cm tall after 4 hours. How tall is it at 6.5 hours?

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $\Delta y = 12 - 18 = -6$ cm | The output went down, so the change is negative |
| 2 | $\Delta x = 4 - 1 = 3$ h | Same order as step 1 |
| 3 | $m = \dfrac{-6}{3} = -2$ cm per h | A negative slope means the output drops as the input increases |
| 4 | From $x = 4$ to $x = 6.5$: $\Delta x = 2.5$ h | Input change for the prediction |
| 5 | $\Delta y = (-2)(2.5) = -5$ cm | Prediction form $\Delta y = m \cdot \Delta x$ |
| 6 | Height $= 12 + (-5) = 7$ cm | New output = old output + change |
| 7 | Reasonableness: 2 cm per hour for 2.5 hours is 5 cm lost; 7 cm is still positive | A height can't be negative, so the answer is plausible |

#### Faded Example 1 (some steps removed)

> [!question] Faded Example 1  
> Find the slope of the line through $(-2, 7)$ and $(4, -5)$.  
> Step 1 (given): $\Delta y = -5 - 7 = \;?$  
> Step 2: $\Delta x = \;?$ (use the same order)  
> Step 3: $m = \;?$ Then say what it means: when $x$ increases by 1, $y$ ___.

> [!check]- Answer & Why  
> Step 1: $-5 - 7 = -12$. Step 2: $4 - (-2) = 4 + 2 = 6$, because subtracting $-2$ is adding its opposite. Step 3: $m = \dfrac{-12}{6} = -2$.  
> **Meaning:** each time $x$ increases by 1, $y$ **decreases by 2**. Check: going 6 units right should change $y$ by $(-2)(6) = -12$, and $7 + (-12) = -5$. ✓

#### Faded Example 2 (you do all the steps)

> [!question] Faded Example 2  
> An elevator is 52 m above ground at $t = 4$ s and 31 m above ground at $t = 10$ s, moving at a steady speed. Find the slope **with units**, explain what it means, and predict the height at $t = 12$ s.

> [!check]- Answer & Why  
> $\Delta h = 31 - 52 = -21$ m and $\Delta t = 10 - 4 = 6$ s, so $m = \dfrac{-21 \text{ m}}{6 \text{ s}} = -3.5$ m per s. The elevator **descends 3.5 meters every second**.  
> Prediction: from $t = 10$ to $t = 12$, $\Delta t = 2$ s, so $\Delta h = (-3.5)(2) = -7$ m, and the height is $31 - 7 = 24$ m.  
> The units come out as meters **per** second because output units (m) go on top and input units (s) go on the bottom.

---

### First-Principles Mechanism & Misconceptions

#### Why every pair of points on a line gives the same slope

Take **any** two slope triangles on the same straight line, such as $PQ$ and $RS$ in the diagram above. Here is the argument, with a reason for each step:

1. **Each slope triangle has a right angle.** The run is horizontal and the rise is vertical, and grid directions meet at $90^\circ$.
2. **Each has the same tilt angle $\theta$ where the line meets the run.** This is what it means for a line to be *straight*: its direction never changes, so it leans the same amount at every location.
3. **The third angles match.** By the triangle angle sum, the third angle is $180^\circ - 90^\circ - \theta$ in both triangles.
4. **So the triangles are similar.** All three angles match, so they have the same shape (ch05.it02).
5. **So their side ratios are equal.** Similar triangles have equal ratios of corresponding sides, which gives $\dfrac{\text{rise}_1}{\text{run}_1} = \dfrac{\text{rise}_2}{\text{run}_2}$.
6. **Therefore a line has one slope.** It doesn't matter which two points you pick.

**Special case with no extra assumption:** if both triangles start at the same point (one nested inside the other), they literally share the angle at that point. Step 2 is then automatic.

```mermaid
flowchart LR
  A["Line is straight: direction never changes"] --> B["Same tilt angle θ at every run"]
  C["Run horizontal, rise vertical"] --> D["Right angle in every slope triangle"]
  B --> E["Third angle = 180° − 90° − θ"]
  D --> E
  E --> F["All slope triangles similar"]
  F --> G["rise ÷ run equal for every triangle"]
  G --> H["One slope m for the whole line"]
  H --> I["Predict: Δy = m · Δx"]
```

#### Boundary conditions: when the rule bends or breaks

| Situation | What happens | Why |
| --- | --- | --- |
| Subtraction order mixed | Wrong sign | Only one of $\Delta y$, $\Delta x$ gets flipped (see Worked Example 1, step 6) |
| Horizontal line | $m = 0$ | $\Delta y = 0$ for every run; the output never changes |
| Vertical line | **No slope (undefined)** | $\Delta x = 0$, and division by zero is undefined; there is no "per unit of input" because the input never changes |
| Line falling left to right | $m < 0$ | Rise is negative while run is positive |
| Curved graph | No single slope | The direction keeps changing, so step 2 fails: triangles at different places aren't similar, and the ratio depends on which points you pick |

#### Misconception 1: "Slope is the height of the line"

> [!question] Predict  
> Line A passes through $(0, 100)$ and $(10, 100)$. Line B passes through $(0, 2)$ and $(1, 5)$. Line A sits far higher on the graph. Which line has the greater slope?

> [!check]- Answer & Why  
> **Line B.** Line A: $m = \dfrac{100 - 100}{10 - 0} = 0$. It is high but perfectly flat. Line B: $m = \dfrac{5 - 2}{1 - 0} = 3$.  
> **Refute:** height is the output value at **one** point. Slope compares outputs at **two** points. One number from one point can't tell you about change. A shelf can be mounted high on a wall and still be perfectly level.  
> **Repair:** ask "how much does $y$ *change* when $x$ moves by 1?", never "how high is the line?" This is the same trap as computing $110 \div 5$ in the Entry Prediction: dividing a total, not a change.

#### Misconception 2: "Slope is run over rise"

> [!question] Predict  
> A line passes through $(1, 4)$ and $(3, 10)$. Kai says the slope is $\dfrac{\text{run}}{\text{rise}} = \dfrac{2}{6} = \dfrac{1}{3}$. Use the meaning "output change per 1 unit of input" to test Kai's answer.

> [!check]- Answer & Why  
> **Kai is wrong; the slope is $\dfrac{6}{2} = 3$.**  
> **Refute by testing the meaning:** step from $x = 1$ to $x = 2$ (one unit of input). The point at $x = 2$ is halfway between the two given points, so $y$ is halfway between 4 and 10, which is 7. The output went up by **3**, not $\tfrac{1}{3}$.  
> **Refute with units:** for the tank, rise over run is 20 **liters per minute**. Run over rise would be $\tfrac{1}{20}$ **minutes per liter**, which answers a different question ("how long to add 1 liter?").  
> **Repair:** the word *per* tells you what goes on the bottom. "Output per input" puts output (rise) on top and input (run) on the bottom.

---

### Contrasting Cases

| Case | Two points | Rise | Run | Slope | Meaning in words |
| --- | --- | --- | --- | --- | --- |
| Rising line | $(0, 1)$, $(4, 9)$ | $8$ | $4$ | $2$ | $y$ gains 2 per unit of $x$ |
| Falling line | $(-1, 6)$, $(2, 0)$ | $-6$ | $3$ | $-2$ | $y$ loses 2 per unit of $x$ |
| Flat line | $(-3, 5)$, $(7, 5)$ | $0$ | $10$ | $0$ | $y$ doesn't change at all |
| **Non-example:** vertical line | $(4, 1)$, $(4, 8)$ | $7$ | $0$ | undefined | Input never changes, so "per unit of input" makes no sense |
| **Non-example:** curve with $y = x \cdot x$ | $(0,0)$, $(1,1)$ vs. $(1,1)$, $(3,9)$ | $1$ vs. $8$ | $1$ vs. $2$ | $1$ vs. $4$ | Different point pairs give different ratios, so the graph has **no single slope** |

**What to notice:** the first three rows have one slope no matter which two points you pick, because they are straight. The two non-examples fail for different reasons. The vertical line has no input change to divide by. The curve keeps changing direction, so its slope triangles aren't similar.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> Without using a formula, explain in 4–6 short steps why the triangles $PQ$ and $RS$ in the diagram must give the same slope. Name the geometry fact each step uses.

> [!check]- Answer & Why  
> (1) Each triangle has a right angle, because the run is horizontal and the rise is vertical. (2) A straight line keeps the same direction, so both triangles have the same tilt angle $\theta$. (3) By the triangle angle sum, both third angles equal $180^\circ - 90^\circ - \theta$. (4) Matching angles mean the triangles are similar. (5) Similar triangles have equal ratios of corresponding sides, so $\text{rise} \div \text{run}$ is equal. (6) So there is one slope for the whole line.  
> **Why this matters:** the argument fails exactly when step 2 fails (curves), which is why only straight lines have a single slope.

> [!question] 2. Discrimination  
> For the line through $(2, 1)$ and $(6, 9)$, three students answer:  
> Lia: "The slope is 9, because the line reaches height 9."  
> Mo: "The slope is $\tfrac{4}{8} = \tfrac{1}{2}$."  
> Nia: "The slope is 2."  
> Who is correct? Name the misconception behind each wrong answer.

> [!check]- Answer & Why  
> **Nia is correct:** $\dfrac{9 - 1}{6 - 2} = \dfrac{8}{4} = 2$.  
> **Lia** treats slope as **height**. She reported one output value instead of a change.  
> **Mo** computed **run over rise**. That gives input change per unit of output, which is the reciprocal of the slope.

> [!question] 3. Novel Transfer  
> Water freezes at $0^\circ$C, which is $32^\circ$F, and boils at $100^\circ$C, which is $212^\circ$F. The conversion graph (input °C, output °F) is a straight line.  
> (a) Find the slope with units.  
> (b) The line also passes through $(-40, -40)$. Use this point together with $(0, 32)$ to recompute the slope. Does your answer agree with (a), and why must it?  
> (c) The temperature rises by $15^\circ$C. By how many °F does it rise?

> [!check]- Answer & Why  
> (a) $m = \dfrac{212 - 32}{100 - 0} = \dfrac{180}{100} = 1.8$ °F per °C.  
> (b) $\dfrac{32 - (-40)}{0 - (-40)} = \dfrac{72}{40} = 1.8$. ✓ It must agree because all slope triangles on a straight line are similar, even ones that use negative coordinates.  
> (c) $\Delta y = 1.8 \times 15 = 27$ °F. Notice you only needed the **change** in °C, not the starting temperature. That is exactly what slope gives you.

> [!question] 4. Units of a Rate  
> A car's fuel gauge reads 38 L after 120 km and 24.5 L after 300 km of steady driving.  
> (a) Find the slope with units, and say what its sign means.  
> (b) Someone flips the fraction and gets about 13.3. What question does that number answer, and in what units?  
> (c) Predict the fuel used over the next 50 km.

> [!check]- Answer & Why  
> (a) $m = \dfrac{24.5 - 38}{300 - 120} = \dfrac{-13.5}{180} = -0.075$ L per km. Negative means fuel **decreases** as distance increases.  
> (b) $180 \div 13.5 \approx 13.3$ **km per liter**. It answers "how far does one liter take the car?" That is a legitimate rate, but it is not the slope of *this* graph, whose output is liters.  
> (c) $\Delta y = (-0.075)(50) = -3.75$, so the car uses 3.75 L.

> [!question] 5. Spiral Link (Percent and Proportion, ch00.it08)  
> (a) A road sign warns of a **7% grade**: the road rises 7 m for every 100 m of horizontal distance. Write this as a slope in decimal form, and find the rise over 1.5 km of horizontal distance.  
> (b) A common accessibility guideline limits wheelchair ramps to a slope of **1:12** (1 unit of rise per 12 units of run). A ramp rises 0.5 m over 5 m of run. Is it within the limit? If not, how much run does it need?

> [!check]- Answer & Why  
> (a) Percent as a multiplier: $7\% = 0.07$, so $m = 0.07$ (meters of rise per meter of run). Then 1.5 km = 1500 m and $\Delta y = 0.07 \times 1500 = 105$ m. As a proportion: $\dfrac{7}{100} = \dfrac{\text{rise}}{1500}$ gives the same 105 m.  
> (b) $\dfrac{0.5}{5} = 0.1$, while $\dfrac{1}{12} \approx 0.083$. Since $0.1 > 0.083$, the ramp is **too steep**. For a rise of 0.5 m at slope $\tfrac{1}{12}$, it needs $\text{run} = 0.5 \times 12 = 6$ m.  
> **Link:** a percent grade *is* a slope (rise per run), and slope problems are proportion problems with equal ratios.

---

### Retention Anchors

**Lean primitives**

- $m = \dfrac{\Delta y}{\Delta x} = \dfrac{y_2 - y_1}{x_2 - x_1}$ with $x_2 \neq x_1$, subtracting in the **same order** on top and bottom.
- Slope means **output change per 1 unit of input**. Prediction form: $\Delta y = m \cdot \Delta x$.
- Units: **output units per input unit** (L/min, cm/h, °F per °C).
- Signs: $m > 0$ rises, $m < 0$ falls, $m = 0$ is flat, and a vertical line has no slope because you can't divide by zero.

**Causal edges**

- Straight line → same tilt everywhere → slope triangles similar (right angle + tilt + angle sum) → equal rise/run → **one slope**.
- Curved graph → tilt changes → triangles not similar → ratio depends on the points chosen → **no single slope**.
- Slope ↔ percent grade ↔ proportion: a 7% grade means $m = 0.07$ and $\dfrac{\text{rise}}{\text{run}} = \dfrac{7}{100}$.

**Refuted misconceptions**

- ✗ "Slope is the height." Height is one output value; slope compares **changes** between two points. A line can be high and flat.
- ✗ "Slope is run over rise." "Per input" puts input on the bottom, so it is rise over run. Flipping it answers a different question (input per unit of output).
- ✗ "Divide the total output by the total input." That only works if the output was 0 when the input was 0. Rates use **changes**.
