## Series, Parallel & Dividers Derived

### Advance Organizer

**Goal.** Replace a group of resistors with one resistor, find the total current, then work back to every individual voltage and current.

**Two tools you already have:**

- **Junction rule (KCL):** the current flowing into a node equals the current flowing out.
- **Loop rule (KVL):** the voltage rises and drops around any closed loop sum to zero.

**Terms used here:**

- A **node** is a connected stretch of wire. All of it is at one potential.
- **Connectivity** means which nodes each element's two ends touch. It does not depend on how the picture is drawn.
- **Terminals** are the two points where the rest of the circuit connects to a group.
- The **equivalent resistance** $R_{eq}$ is the single resistor that draws the same current as the group when the same voltage is applied to its terminals.

**When the procedure applies:** resistors with constant resistance (ohmic), arranged so that pairs or groups are in series or parallel. Unless stated otherwise, wires have zero resistance and sources have no internal resistance. Schematics show a resistor as a box, and the longer battery line is the $+$ side.

> [!question] Entry Prediction  
> A 12 V source drives one 6 Ω resistor. You connect a second 6 Ω resistor across the same two points. Does the current from the source **rise, fall, or stay the same**? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It doubles, from 2 A to 4 A.** The first resistor still has 12 V across it, so it still carries 2 A. The new one also has 12 V across it and carries another 2 A. By KCL the source supplies both.
>
> More resistors gave *less* total resistance: $12\text{ V}/4\text{ A} = 3\ \Omega$. A parallel branch is an extra path, not an extra obstacle in the old path.

### Conceptual Why + Worked Example

#### Series: one path (the voltage divider)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 225" width="360" role="img"><title>Two-resistor voltage divider (svg_diagram)</title><g stroke="currentColor" stroke-width="2" fill="none"><path d="M60 100V40H220V55M220 100V130M220 175V190H60V112M44 100H76M52 112H68M220 115H285" /><rect x="208" y="55" width="24" height="45" /><rect x="208" y="130" width="24" height="45" /><circle cx="289" cy="115" r="4" /></g><g fill="currentColor" font-size="13"><polygon points="135,34 149,40 135,46" /><circle cx="220" cy="115" r="4" /><text x="138" y="27">I</text><text x="8" y="110">12 V</text><text x="78" y="98">+</text><text x="242" y="82">R₁ = 2 kΩ</text><text x="242" y="157">R₂ = 4 kΩ</text><text x="216" y="28">A</text><text x="200" y="119">M</text><text x="216" y="208">G (ground, 0 V)</text><text x="296" y="119">output</text><text x="8" y="220">Voltage divider (svg_diagram)</text></g></svg>

Nothing draws current from the output point yet. Node M therefore touches only $R_1$ and $R_2$, and KCL says whatever leaves $R_1$ must enter $R_2$. **They carry the same current $I$.**

KVL around the loop:

$$
12 - I(2\text{ k}\Omega) - I(4\text{ k}\Omega) = 0 \quad\Rightarrow\quad I = \frac{12\text{ V}}{6\text{ k}\Omega} = 2\text{ mA}
$$

(Volts divided by kilo-ohms gives milliamps.) The drops are $V_1 = 4$ V and $V_2 = 8$ V. One 6 kΩ resistor would draw the same 2 mA.

Now with letters: $V = IR_1 + IR_2 = I(R_1+R_2)$, so

$$
\boxed{R_{eq,\text{series}} = R_1 + R_2 + \dots}
$$

Dividing one drop by the total gives the **voltage divider**:

$$
\boxed{V_2 = V_{in}\,\frac{R_2}{R_1+R_2}}
$$

In words, each series resistor takes a share of the voltage equal to its share of the resistance. Here $R_2$ is $4/6$ of the total, so it takes $4/6$ of 12 V.

#### Parallel: same two nodes

Put 12 V directly across both a 6 kΩ and a 3 kΩ resistor. Each has both ends on the same two nodes, so **each has the same 12 V** (KVL). Their currents are 2 mA and 4 mA, and KCL says the source supplies 6 mA. One resistor drawing 6 mA at 12 V is 2 kΩ.

With letters: $I = \dfrac{V}{R_1} + \dfrac{V}{R_2}$, and $I = \dfrac{V}{R_{eq}}$. Cancel $V$:

$$
\boxed{\frac{1}{R_{eq,\text{parallel}}} = \frac{1}{R_1} + \frac{1}{R_2} + \dots} \qquad\text{for exactly two: } R_{eq} = \frac{R_1R_2}{R_1+R_2}
$$

Each new branch adds a positive term to $1/R_{eq}$, so **$R_{eq}$ must go down**. It is always smaller than the smallest branch.

For the **current divider**, start from the shared voltage $V = I\,R_{eq}$ and divide by $R_1$:

$$
\boxed{I_1 = I\,\frac{R_2}{R_1+R_2}}
$$

The numerator holds the **other** resistor, because the larger resistance gets the smaller current. Check: $I_{6\text{k}} = 6 \times \frac{3}{9} = 2$ mA. This two-resistor shortcut does not extend term for term to three branches. There, use $I_k = V/R_k$.

#### Link back to capacitors

The connection facts are the same as before. The formulas swap because $V = IR$ has $R$ on top, while $V = Q/C$ has $C$ underneath.

| Connection | What is shared | Resistors | Capacitors |
| --- | --- | --- | --- |
| Series | $I$ (for capacitors, $Q$) | $R$ adds | $1/C$ adds |
| Parallel | $V$ | $1/R$ adds | $C$ adds |

The series rule for capacitors assumes the middle section started with no net charge.

#### Connectivity beats drawing layout

Label every node with a letter, then list the two letters each resistor touches.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="640" role="img"><title>Layout versus connectivity (svg_diagram)</title><g stroke="currentColor" stroke-width="2" fill="none"><path d="M44 40H80V60M80 130V160H180V130M180 60V40H216" /><rect x="68" y="60" width="24" height="70" /><rect x="168" y="60" width="24" height="70" /><circle cx="40" cy="40" r="4" /><circle cx="220" cy="40" r="4" /><path d="M480 44V100M450 100H510M400 100H370V160H590V100H560M480 160V172" /><rect x="400" y="88" width="50" height="24" /><rect x="510" y="88" width="50" height="24" /><circle cx="480" cy="40" r="4" /><circle cx="480" cy="176" r="4" /></g><g fill="currentColor" font-size="13"><circle cx="480" cy="100" r="4" /><circle cx="480" cy="160" r="4" /><text x="36" y="28">P</text><text x="216" y="28">Q</text><text x="98" y="100">R₁</text><text x="146" y="100">R₂</text><text x="126" y="178">X</text><text x="490" y="44">X</text><text x="490" y="182">Y</text><text x="416" y="80">R₁</text><text x="526" y="80">R₂</text><text x="60" y="210">Picture 1 (svg_diagram)</text><text x="410" y="210">Picture 2 (svg_diagram)</text></g></svg>

> [!question] Check: series or parallel?  
> Classify each picture. The open circles are the terminals.

> [!check]- Answer & Why  
> **Picture 1 is series.** $R_1$ touches P and X, and $R_2$ touches X and Q. Node X connects only those two resistors, so they share a current, even though they sit side by side.
>
> **Picture 2 is parallel.** $R_1$ touches Y and X, and $R_2$ touches X and Y. The bottom wire makes both outer ends one node. They share a voltage, even though they are drawn in a straight line.

#### Short and open: test the extremes

- A **short circuit** is a zero-resistance path ($R = 0$): zero voltage across it, whatever current the rest of the circuit allows.
- An **open circuit** is a break ($R \to \infty$): zero current through it, though there can be voltage across it.

Run this experiment on the divider, changing only $R_2$:

```python
V_in, R1 = 12.0, 2000.0
for R2 in [0, 20, 2000, 4000, 200_000, 200_000_000]:
    I = V_in / (R1 + R2)
    print(R2, round(I * R2, 3), "V", round(I * 1000, 3), "mA")
```

| $R_2$ (Ω) | $V_2$ (V) | $I$ (mA) | Meaning |
| --- | --- | --- | --- |
| 0 | 0 | 6 | short |
| 20 | 0.119 | 5.941 | nearly short |
| 2000 | 6 | 3 | equal split |
| 4000 | 8 | 2 | original |
| 200000 | 11.881 | 0.059 | nearly open |
| 200000000 | 12.000 | 0.000 | effectively open |

For parallel pairs, a short wins ($R \parallel 0 = 0$) and an open drops out ($R \parallel \infty = R$). The symbol $\parallel$ means "in parallel with."

#### The procedure

```mermaid
flowchart TD
    A[Label every node] --> B{Pair on same two nodes,<br/>or alone together at a node?}
    B -- Same two nodes --> C[Parallel: add reciprocals]
    B -- Alone together at a node --> D[Series: add resistances]
    C --> E[Redraw]
    D --> E
    E --> F{One resistor left?}
    F -- No --> B
    F -- Yes --> G[Source current = V / Req]
    G --> H[Undo the redraws in reverse<br/>Series: pass down current<br/>Parallel: pass down voltage]
    B -- Neither --> I[Cannot reduce this way]
```

#### Complete worked example

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 260" width="420" role="img"><title>Worked example network (svg_diagram)</title><g stroke="currentColor" stroke-width="2" fill="none"><path d="M50 115V40H100M160 40H330V55M330 100V150M330 195V210H50V127M230 40V100M230 160V210M34 115H66M42 127H58" /><rect x="100" y="28" width="60" height="24" /><rect x="218" y="100" width="24" height="60" /><rect x="318" y="55" width="24" height="45" /><rect x="318" y="150" width="24" height="45" /></g><g fill="currentColor" font-size="13"><circle cx="230" cy="40" r="4" /><circle cx="230" cy="210" r="4" /><circle cx="330" cy="125" r="4" /><text x="2" y="138">24 V</text><text x="100" y="20">R₁ = 2 kΩ</text><text x="148" y="134">R₂ = 6 kΩ</text><text x="348" y="82">R₃ = 1 kΩ</text><text x="348" y="177">R₄ = 2 kΩ</text><text x="226" y="28">P</text><text x="340" y="130">Q</text><text x="226" y="230">G</text><text x="8" y="252">Worked network (svg_diagram)</text></g></svg>

**Collapse, from the inside out**

1. $R_3$ and $R_4$ are **series**, because node Q touches only them. $R_{34} = 1 + 2 = 3$ kΩ.
2. $R_2$ and $R_{34}$ are **parallel**, because both now join P to G. $R_{234} = \dfrac{6 \times 3}{6+3} = 2$ kΩ.
3. $R_1$ and $R_{234}$ are **series**, because all of $R_1$'s current must enter the group. $R_{eq} = 4$ kΩ.

Note that $R_1$ and $R_2$ are *not* series on their own: node P also feeds $R_3$.

**Expand, from the outside in**

4. Source current: $I = 24/4 = 6$ mA. All of it passes through $R_1$.
5. Series step, so pass down the current: $V_1 = 6 \times 2 = 12$ V and $V_{PG} = 6 \times 2 = 12$ V.
6. Parallel step, so pass down the voltage: $I_2 = 12/6 = 2$ mA and $I_{34} = 12/3 = 4$ mA.
7. Series step, pass down the current: $V_3 = 4 \times 1 = 4$ V and $V_4 = 4 \times 2 = 8$ V.

**Check:** at P, $6 = 2 + 4$ mA ✓. Around the outer loop, $24 = 12 + 4 + 8$ V ✓.

### Faded Example

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 270" width="380" role="img"><title>Faded example network (svg_diagram)</title><g stroke="currentColor" stroke-width="2" fill="none"><path d="M50 125V30H240M50 137V230H240M34 125H66M42 137H58M200 55V30H280V55M200 105V130H280V105M200 155V130M280 155V130M200 205V230H280V205" /><rect x="188" y="55" width="24" height="50" /><rect x="268" y="55" width="24" height="50" /><rect x="188" y="155" width="24" height="50" /><rect x="268" y="155" width="24" height="50" /></g><g fill="currentColor" font-size="13"><circle cx="240" cy="30" r="4" /><circle cx="240" cy="130" r="4" /><circle cx="240" cy="230" r="4" /><text x="2" y="150">18 V</text><text x="125" y="85">R₁ = 4 Ω</text><text x="300" y="85">R₂ = 12 Ω</text><text x="118" y="185">R₃ = 10 Ω</text><text x="300" y="185">R₄ = 15 Ω</text><text x="236" y="20">A</text><text x="236" y="122">M</text><text x="236" y="250">G</text><text x="8" y="264">Faded network (svg_diagram)</text></g></svg>

> [!question] Fill the blanks  
> **Given:** $R_1$ and $R_2$ both join A to M, so they are parallel. $R_3$ and $R_4$ both join M to G, so they are parallel.
>
> 1. $R_{12} =$ ____ and $R_{34} =$ ____
> 2. $R_{12}$ and $R_{34}$ are in ____ because ____, so $R_{eq} =$ ____
> 3. Source current $I =$ ____
> 4. $V_{AM} =$ ____ and $V_{MG} =$ ____
> 5. $I_1, I_2, I_3, I_4 =$ ____

> [!check]- Answer & Why
>
> 1. $R_{12} = \frac{4 \times 12}{16} = 3\ \Omega$ and $R_{34} = \frac{10 \times 15}{25} = 6\ \Omega$. Each is below its smaller branch, as it must be.
> 2. **Series**, because the whole current through the upper group must go through the lower group. $R_{eq} = 9\ \Omega$.
> 3. $I = 18/9 = 2$ A.
> 4. $V_{AM} = 2 \times 3 = 6$ V and $V_{MG} = 2 \times 6 = 12$ V. This is a voltage divider made of two groups.
> 5. $I_1 = 6/4 = 1.5$ A, $I_2 = 6/12 = 0.5$ A, $I_3 = 12/10 = 1.2$ A, $I_4 = 12/15 = 0.8$ A. Each pair totals 2 A, as KCL requires.

### Boundary Conditions & Failure Modes

#### A third connection breaks "series"

In the first divider, attach a 4 kΩ resistor from output M to ground. M now touches three resistors, so $R_1$ and $R_2$ no longer share a current. First combine $R_2 \parallel 4\text{ k} = 2$ kΩ. Then the output is $12 \times \frac{2}{2+2} = 6$ V, **not 8 V**. A divider formula is only as good as its same-current assumption.

#### The bridge: nothing to reduce

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 265" width="320" role="img"><title>Five-resistor bridge (svg_diagram)</title><g stroke="currentColor" stroke-width="2" fill="none"><path d="M50 119V30H200M50 131V220H200M34 119H66M42 131H58M200 30L172.9 62.2M147.1 92.8L120 125M200 30L227.1 62.2M252.9 92.8L280 125M120 125L147.1 157.2M172.9 187.8L200 220M280 125L252.9 157.2M227.1 187.8L200 220M120 125H180M220 125H280" /><rect x="-20" y="-8" width="40" height="16" transform="translate(160 77.5) rotate(130)" /><rect x="-20" y="-8" width="40" height="16" transform="translate(240 77.5) rotate(50)" /><rect x="-20" y="-8" width="40" height="16" transform="translate(160 172.5) rotate(50)" /><rect x="-20" y="-8" width="40" height="16" transform="translate(240 172.5) rotate(130)" /><rect x="180" y="117" width="40" height="16" /></g><g fill="currentColor" font-size="13"><circle cx="200" cy="30" r="4" /><circle cx="200" cy="220" r="4" /><circle cx="120" cy="125" r="4" /><circle cx="280" cy="125" r="4" /><text x="196" y="20">A</text><text x="196" y="240">B</text><text x="100" y="130">C</text><text x="292" y="130">D</text><text x="128" y="70">R₁</text><text x="256" y="70">R₂</text><text x="128" y="188">R₃</text><text x="256" y="188">R₄</text><text x="192" y="110">R₅</text><text x="8" y="260">Bridge (svg_diagram)</text></g></svg>

No two resistors share both nodes, and every node has three connections. **No pair is series or parallel.** You need KCL and KVL equations solved together, which the next unit organizes.

**Special case:** if $R_1/R_3 = R_2/R_4$, the two side dividers put C and D at the same potential. Then $R_5$ has no voltage and no current, so you may remove it and reduce what remains.

#### Other limits

- **Non-ohmic parts** (for example, a diode) have no single constant $R$, so these combination rules do not apply to them directly.
- **Real sources** have internal resistance $r$. Adding a parallel branch draws more current, which increases the drop across $r$ and lowers the voltage available to every branch.
- **Shorting a source:** the ideal model predicts unlimited current. A real source is limited to $\mathcal{E}/r$, which can still be large enough to cause dangerous heating.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the keys.

> [!question] Unassisted problem  
> A 36 V source has its $+$ terminal on node A and its $-$ terminal on node D (0 V).
>
> - $R_1 = 5\ \Omega$ joins A and B.
> - $R_2 = 20\ \Omega$ joins B and D.
> - $R_3 = 1\ \Omega$ joins C and B.
> - $R_4 = 4\ \Omega$ joins D and C.
>
> (a) Find the source current, the current in $R_2$, and the voltage at C.  
> (b) A second 20 Ω resistor is added from B to D. Predict whether the source current and the voltage across $R_1$ rise or fall, then calculate both.

> [!check]- Answer & Why  
> **(a)** Node C touches only $R_3$ and $R_4$, so they are series: 5 Ω. That branch and $R_2$ both join B to D: $20 \parallel 5 = 4\ \Omega$. Adding $R_1$ gives $R_{eq} = 9\ \Omega$.  
> $I = 36/9 = 4$ A and $V_{BD} = 4 \times 4 = 16$ V. So $I_2 = 16/20 = 0.8$ A, leaving 3.2 A in the other branch. Then $V_C = 3.2 \times 4 = 12.8$ V.
>
> **(b)** Both **rise**. An extra path lowers the group's resistance: $20 \parallel 20 \parallel 5 = \frac{10}{3}\ \Omega$. So $R_{eq} = \frac{25}{3}\ \Omega$, $I = 4.32$ A, and $V_1 = 4.32 \times 5 = 21.6$ V. The group is left with 14.4 V, so the old branches each carry *less* current even though the source supplies more.

> [!question] Transfer: how a button makes a digital signal  
> A 10 kΩ resistor joins a $+5$ V supply to an output point. A switch joins the output point to ground (0 V). Nothing else draws current from the output.
>
> Treat an open switch as an open circuit and a closed switch as a short. For both positions, find the output voltage and supply current. Then explain what goes wrong if the 10 kΩ resistor is replaced by a plain wire.

> [!check]- Answer & Why  
> **Open:** there is no complete path, so $I = 0$. The resistor's drop is $IR = 0$, so the output is **5 V**. This is the divider with $R_2 \to \infty$.
>
> **Closed:** the output is wired to ground, so it is **0 V**. All 5 V is across the resistor, and $I = 5\text{ V}/10\text{ k}\Omega = 0.5$ mA. This is the divider with $R_2 = 0$.
>
> **Plain wire instead:** closing the switch shorts the supply. The current is limited only by small internal and wire resistances. The output would also be forced by both the supply and ground, so the ideal model contradicts itself. The resistor lets the switch control the output while keeping the current small.

### Retention Anchors

**Decision triggers**

- A node with only two elements on it means **series**.
- Two elements spanning the same two nodes means **parallel**.
- Neither, anywhere in the network, means series-parallel reduction cannot finish the job.

**Invariants**

- Series shares current, and voltage divides in proportion to $R$.
- Parallel shares voltage, and current divides in proportion to $1/R$.
- Series $R_{eq}$ exceeds the largest resistor. Parallel $R_{eq}$ is below the smallest (for positive, nonzero resistances).

**Error traps**

- "Side by side, so parallel." Check node letters instead.
- "More resistors, so more resistance." Not for a new parallel branch.
- Using the voltage divider when the middle node feeds a third branch.
- Putting a resistor's own value on top in the current divider. Use the *other* one.

**Ten-second test:** set one resistance to $0$, then to $\infty$. If your formula does not behave like a wire and then like a break, it is wrong.
