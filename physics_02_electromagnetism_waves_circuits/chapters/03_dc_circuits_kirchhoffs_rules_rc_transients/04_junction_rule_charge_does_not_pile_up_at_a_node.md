## Junction Rule: Charge Does Not Pile Up at a Node

### Advance Organizer

**Goal.** Given a circuit where wires split and join, you will find unknown currents, including their true directions.

**What you already have:**

- **Charge** is counted and conserved: it moves from place to place but is never created or destroyed.
- **Current** $I = dq/dt$ is the charge passing a point each second, measured in amperes (1 A = 1 C/s).

**When this procedure applies.** Use it at any place whose stored charge is not changing. This includes ordinary wire junctions in a **DC** (direct current) circuit that has settled to steady values.

**Reading a schematic.** A *schematic* is a wiring map. It shows what connects to what, not physical shapes or distances.

| Drawing | Meaning |
| --- | --- |
| Plain line | Wire, treated as having negligible resistance |
| Rectangle on a line | Resistor |
| One long and one short parallel stroke | Battery, with the long stroke as the $+$ side |
| Dot where lines meet | The wires are connected |
| Lines crossing with no dot | The wires pass each other without connecting |

> [!question] Entry Prediction  
> A wire carries 0.80 A into a point where it splits into two wires. You know nothing about what those wires lead to. How much current does each one carry?

> [!check]- Answer & Why  
> You cannot tell. If neither current is reversed, you might have 0.40 and 0.40, or 0.70 and 0.10, or many other pairs. What you do know is that the two outgoing currents **add to 0.80 A**.
>
> "It splits in half" adds an assumption that charge conservation never supplies. The split depends on what each path contains and what drives it.

---

### Conceptual Why + Worked Example

#### Start with water

A water-pipe tee is full of water and does not swell. If 0.8 L enters each second, 0.8 L must leave each second. A wire junction does the same bookkeeping with charge.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" width="100%" role="img">  
<title>Water tee beside a three-wire node (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="3">  
<path d="M20 80 H290" />  
<path d="M290 120 H175 V220" />  
<path d="M135 220 V120 H20" />  
<path d="M360 100 H640" />  
<path d="M490 100 V220" />  
</g>  
<g fill="currentColor">  
<circle cx="490" cy="100" r="6" />  
<polygon points="95,100 80,92 80,108" />  
<polygon points="260,100 245,92 245,108" />  
<polygon points="155,190 147,175 163,175" />  
<polygon points="435,100 420,92 420,108" />  
<polygon points="580,100 565,92 565,108" />  
<polygon points="490,180 482,165 498,165" />  
</g>  
<g fill="currentColor" font-size="15" font-family="sans-serif">  
<text x="30" y="68">0.8 L/s in</text>  
<text x="200" y="68">0.5 L/s out</text>  
<text x="185" y="185">0.3 L/s out</text>  
<text x="370" y="85">I₁ = 0.8 A</text>  
<text x="540" y="85">I₂ = 0.5 A</text>  
<text x="500" y="185">I₃ = 0.3 A</text>  
<text x="200" y="255">Water tee beside a wire node (svg_diagram)</text>  
</g>  
</svg>

The analogy has a limit: water can spill from a cut pipe, but charge does not pour out of a cut wire.

#### Three new ideas

1. **Node and branch.** A **node** is everything joined together by plain wire, even if the drawing shows several dots on it. A **branch** is a single path with no side exits that runs from one node to another. A point where three or more wires meet is called a **junction**.
2. **Assumed current direction.** Before solving, draw an arrow on each path and name its current. The arrow is your definition of "positive", not a claim about what really happens. A negative answer means the conventional current runs against the arrow.
3. **Kirchhoff's current law (the junction rule).** At a junction or node with unchanging stored charge:

$$
\sum I_{\text{in}} = \sum I_{\text{out}}
$$

The symbol $\sum$ means "add them all up."

#### Why it is true

Draw an imaginary boundary around a junction. Conservation of charge says the charge inside can change only by crossing that boundary:

$$
\frac{dq_{\text{inside}}}{dt} = \sum I_{\text{in}} - \sum I_{\text{out}}
$$

If $q_{\text{inside}}$ is not changing, the left side is zero, which gives the junction rule.

**Why would it stop changing?** Suppose 0.10 A more arrived than left. Positive charge would build up, pushing back on arriving charge and pushing departing charge onward. That reduces the mismatch.

This happens very fast. As a rough model, treat the junction as an isolated metal ball of radius 1 cm. From $V = kq/r$, it reaches 6 V when $q = Vr/k \approx 7\times10^{-12}$ C. A 0.10 A mismatch delivers that much in about $7\times10^{-11}$ s.

Real junctions can hold a little surface charge. The rule needs that charge to stay **constant**.

#### The procedure

| Step | Action | Why |
| --- | --- | --- |
| 1 | Trace plain wires to identify nodes | Drawing layout can disguise connections |
| 2 | Put an arrow and symbol on every current, then keep them fixed | Signs need a fixed reference |
| 3 | At a junction, put arrows-in on the left and arrows-out on the right | This is the charge balance |
| 4 | Substitute values **with their signs** and solve | A negative value carries direction information |
| 5 | Interpret signs and check the balance at another node | This catches bookkeeping errors |

#### Worked example

A 6.0 V battery with negligible internal resistance feeds three resistors. Find $J$ and $I_0$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 285" width="100%" role="img">  
<title>Battery feeding three resistor branches with labeled current arrows (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="2.5">  
<path d="M80 138 V60 H560 V125" />  
<path d="M80 158 V240 H560 V185" />  
<path d="M240 60 V125 M240 185 V240 M400 60 V125 M400 185 V240" />  
<path d="M60 138 H100" />  
<path d="M69 158 H91" stroke-width="6" />  
<rect x="226" y="125" width="28" height="60" />  
<rect x="386" y="125" width="28" height="60" />  
<rect x="546" y="125" width="28" height="60" />  
</g>  
<g fill="currentColor">  
<circle cx="240" cy="60" r="5" />  
<circle cx="400" cy="60" r="5" />  
<circle cx="240" cy="240" r="5" />  
<circle cx="400" cy="240" r="5" />  
<polygon points="175,60 163,54 163,66" />  
<polygon points="310,60 322,54 322,66" />  
<polygon points="240,108 234,96 246,96" />  
<polygon points="400,108 394,96 406,96" />  
<polygon points="560,108 554,96 566,96" />  
</g>  
<g fill="currentColor" font-size="15" font-family="sans-serif">  
<text x="12" y="153">6.0 V</text>  
<text x="104" y="135">+</text>  
<text x="160" y="45">I₀</text>  
<text x="310" y="45">J</text>  
<text x="234" y="30">P</text>  
<text x="394" y="30">Q</text>  
<text x="252" y="102">I₁</text>  
<text x="412" y="102">I₂</text>  
<text x="572" y="102">I₃</text>  
<text x="262" y="160">R₁ = 30 Ω</text>  
<text x="422" y="160">R₂ = 12 Ω</text>  
<text x="578" y="160">R₃ = 60 Ω</text>  
<text x="160" y="272">Bottom wire is node S. Top wire is one node containing P and Q (svg_diagram)</text>  
</g>  
</svg>

**Step 1: Identify nodes.** The whole top wire is one node. The whole bottom wire is another, S. The top-right corner is only a bend.

**Step 2: Get the resistor currents.** A wire with negligible resistance has $V = IR \approx 0$ along it, so each node is at a single potential. Each resistor therefore has the full 6.0 V across it. Using $I = V/R$:

$$
I_1 = 0.20\ \text{A},\qquad I_2 = 0.50\ \text{A},\qquad I_3 = 0.10\ \text{A}
$$

**Step 3: Balance at Q.** The arrow for $J$ points from Q to P. It was deliberately chosen without knowing the answer. All three arrows at Q, counting the path to $R_3$, point **out**:

$$
0 = J + I_2 + I_3
$$

$$
J = -(0.50 + 0.10) = -0.60\ \text{A}
$$

So 0.60 A actually flows from **P to Q**. The arrow stays as drawn.

**Step 4: Balance at P.** $I_0$ and $J$ point in, and $I_1$ points out:

$$
I_0 + J = I_1
$$

$$
I_0 = I_1 - J = 0.20 - (-0.60) = 0.80\ \text{A}
$$

**Step 5: Check.** At node S, $I_1 + I_2 + I_3 = 0.80$ A arrives and $I_0 = 0.80$ A returns to the battery. ✓

#### Two wrong turns, tested on this circuit

**"Current splits equally at every junction."** An equal three-way share would be about 0.27 A each. The actual currents are 0.20, 0.50 and 0.10 A. Equal currents can occur, for example when identical resistors have the same voltage across them, but the junction rule does not require it.

**"The first branch takes its share, and later branches get the leftovers."** Balance the whole top node, P and Q together:

$$
I_0 = I_1 + I_2 + I_3
$$

$J$ disappears because it stays inside the boundary. The equation has no "first" or "later."

Now change only the far resistor, $R_3$, from 60 Ω to 10 Ω:

| Case | $I_1$ | $I_2$ | $I_3$ | $I_0$ |
| --- | --- | --- | --- | --- |
| $R_3 = 60$ Ω | 0.20 A | 0.50 A | 0.10 A | 0.80 A |
| $R_3 = 10$ Ω | 0.20 A | 0.50 A | 0.60 A | 1.30 A |

The battery supplies more current. $R_3$ is not limited to some leftover from a fixed total.

---

### Faded Example

In this map, circles are nodes and arrows are **assumed** directions. Each labeled link is a branch containing some component (not drawn). All values are steady.

```mermaid
flowchart LR
    S["from supply"] -->|"5.0 A"| A(("A"))
    A -->|"3.2 A"| B(("B"))
    A -->|"I1"| C(("C"))
    B -->|"I2"| C
    B -->|"3.9 A"| D(("D"))
    C -->|"I3"| D
    D -->|"5.0 A"| R["back to supply"]
```

> [!question] Fill in the missing steps  
> **Node A (done for you).** One arrow in, two out: $5.0 = 3.2 + I_1$, so $I_1 = 1.8$ A.
>
> **Node B.** In $=$ Out: ______ $=$ ______, so $I_2 =$ ______. The actual direction is ______.
>
> **Node C.** In $=$ Out: ______ $=$ ______, so $I_3 =$ ______.
>
> **Check at D.** ______

> [!check]- Answer & Why  
> **Node B:** $3.2 = I_2 + 3.9$, so $I_2 = -0.7$ A. The actual current is 0.7 A from **C to B**. More leaves B toward D than arrives from A, so the middle branch must supply the difference.
>
> **Node C:** Keep the original arrows: $I_1 + I_2 = I_3$. Then $1.8 + (-0.7) = 1.1$, so $I_3 = 1.1$ A. Physically, 1.8 A arrives at C, then 0.7 A goes to B and 1.1 A goes to D.
>
> **Check at D:** $3.9 + 1.1 = 5.0$ A. ✓

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Boundary around **one capacitor plate** | The plate's charge changes | Use $dq/dt = \sum I_{\text{in}} - \sum I_{\text{out}}$ |
| Boundary around **both plates** | Nothing: their net charge stays constant in an ordinary capacitor | Apply the junction rule to the outside wires |
| Very rapidly changing signals | Wires and junctions can gain and lose significant charge | Account for that storage |
| Crossing wires with no dot | Treating them as a node invents a connection | Keep the two paths separate |
| One equation with two unknown currents | The rule alone cannot fix the split | Find more information about the branches |

**Conservation alone is not the junction rule.** Charge is conserved on a capacitor plate too. The junction rule adds the condition that the charge inside your boundary stays constant.

**About the $R_3$ experiment.** The other resistor currents stayed fixed because the battery had negligible internal resistance. With appreciable internal resistance, changing $R_3$ would change the battery's terminal voltage, and therefore $I_1$ and $I_2$. The junction rule would still hold.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Two junctions  
> Four paths meet at node N:
>
> - $I_a = 1.5$ A, arrow into N
> - $I_b = 400$ mA, arrow out of N
> - $I_c = 2.0$ A, arrow out of N
> - $I_d$, arrow from N to a different node M
>
> Node M has two other paths: $I_e = 0.30$ A, arrow out of M, and $I_f$, arrow into M.
>
> Find $I_d$ and $I_f$. Which way do **electrons** drift in the path between N and M?

> [!check]- Answer & Why  
> **At N:** $1.5 = 0.400 + 2.0 + I_d$, so $I_d = -0.90$ A. Convert mA to A before adding.
>
> **At M:** $I_d + I_f = I_e$, so $I_f = 0.30 - (-0.90) = 1.20$ A.
>
> Conventional current in the middle path runs from M to N. Electrons are negative, so they drift the opposite way, **from N to M**.

> [!question] Problem 2: Move the resistors  
> In the original worked circuit, swap the positions of $R_1$ and $R_2$. Keep all arrows. Find the current through each of those resistors, then find $J$ and $I_0$. Explain what this says about being "first."

> [!check]- Answer & Why  
> Each resistor still has 6.0 V across it, so the 12 Ω resistor (now at P) carries 0.50 A, and the 30 Ω resistor (now at Q) carries 0.20 A.
>
> At Q: $J = -(0.20 + 0.10) = -0.30$ A.
>
> At P: $I_0 = 0.50 - (-0.30) = 0.80$ A.
>
> The resistor currents move with the resistors, and the battery current is unchanged. Only the current in the wire piece between P and Q changes. Position along an ideal wire gives no branch priority.

> [!question] Problem 3: Transfer to new boundaries  
> **(a)** A sealed electronic part has three wires and a constant net charge. A current of 20 µA flows in on wire 1, and 2.0 mA flows in on wire 2. Find the current on wire 3, with its direction.
>
> **(b)** On one plate of a large capacitor, one wire delivers 3.0 mA and a second wire removes 2.2 mA. By how much does that plate's charge change in 5.0 s? Is the junction rule violated?

> [!check]- Answer & Why  
> **(a)** Draw the boundary around the whole part. With $I_3$ assumed outward: $0.020 + 2.0 = I_3$, so $I_3 = 2.02$ mA **out**. You do not need to know what is inside, only that its net charge is constant.
>
> **(b)** $dq/dt = 3.0 - 2.2 = 0.8$ mA. Over 5.0 s, $\Delta q = (0.8\ \text{mC/s})(5.0\ \text{s}) = +4.0$ mC.
>
> Nothing is violated. The plate is storing charge, so the condition for $\sum I_{\text{in}} = \sum I_{\text{out}}$ is not met. The other plate gains an equal negative charge. If it has one external wire, that wire carries 0.8 mA away, and the boundary around both plates balances: 3.0 mA in and $2.2 + 0.8 = 3.0$ mA out.

---

### Retention Anchors

**Decision trigger.** Wires meet and you need a current: draw a boundary, check that its stored charge is constant, then balance in against out.

**Invariant.** Conservation of charge always holds:

$$
\frac{dq_{\text{inside}}}{dt} = \sum I_{\text{in}} - \sum I_{\text{out}}
$$

The junction rule is the special case $dq_{\text{inside}}/dt = 0$.

| Error trap | Correction |
| --- | --- |
| "Halve it at the split." | Only the sum is guaranteed |
| "The first branch gets first pick." | A node balance includes all its paths at once |
| "I got a negative, so I made a mistake." | It may simply oppose your arrow |
| "I should flip the arrow halfway through." | Keep arrows fixed and interpret at the end |
| "Every dot is a separate node." | Dots joined by plain wire belong to one node |
| "The rule applies around any object." | A charging plate stores charge, so include $dq/dt$ |
