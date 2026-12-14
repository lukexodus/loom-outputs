## Multi-Loop Circuits, Systematically

### Advance Organizer

**Goal.** Given an unfamiliar circuit with several loops, choose just enough equations, solve them, and check the answer using energy.

**Prerequisite refreshers**

- **Simultaneous equations (ch00.it14):** $n$ unknowns need $n$ **independent** equations, meaning none can be built by adding, subtracting or scaling the others.
- **Loop rule (ch03.it05):** the voltage rises and drops around any closed loop add to zero.
- **Series and parallel (ch03.it06):** series elements share one current, and parallel elements share the same two end nodes.
- **Junction rule (ch03.it04):** the total current into a node equals the total current out, because charge does not pile up there.

**When to use this procedure.** Use it when series and parallel reduction stalls. In the anchor circuit below, two batteries feed a shared resistor $R_3$. A battery sits in each outer branch, so $R_1$, $R_2$ and $R_3$ cannot simply be merged. $R_1$ and $R_2$ can include each battery's internal resistance.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 285" width="100%" role="img" aria-label="Anchor circuit: two batteries feeding a shared resistor (svg_diagram)">  
<title>Anchor circuit: two batteries feeding a shared resistor (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M80 60H440 M80 250H440 M80 60V90 M80 140V180 M80 194V250 M260 60V120 M260 190V250 M440 60V90 M440 140V180 M440 194V250" />  
<rect x="70" y="90" width="20" height="50" />  
<rect x="250" y="120" width="20" height="70" />  
<rect x="430" y="90" width="20" height="50" />  
<path d="M64 180H96 M424 180H456" />  
<path d="M71 194H89 M431 194H449" stroke-width="5" />  
<path d="M45 155V108 M235 130V180 M475 155V108" />  
</g>  
<g fill="currentColor" font-size="14">  
<path d="M45 98L39 111H51Z M235 190L229 177H241Z M475 98L469 111H481Z" />  
<circle cx="260" cy="60" r="4" /><circle cx="260" cy="250" r="4" />  
<text x="255" y="48">A</text><text x="238" y="272">B (0 V)</text>  
<text x="98" y="120">R₁ = 2 Ω</text><text x="102" y="192">E₁ = 12 V</text>  
<text x="276" y="160">R₃ = 8 Ω</text>  
<text x="422" y="120" text-anchor="end">R₂ = 2 Ω</text><text x="418" y="192" text-anchor="end">E₂ = 6 V</text>  
<text x="50" y="178">+</text><text x="462" y="178">+</text>  
<text x="22" y="135">I₁</text><text x="214" y="160">I₃</text><text x="484" y="135">I₂</text>  
</g>  
</svg>

A **junction** is a node where three or more branches meet (here A and B). A **branch** is a path from one junction to the next, carrying a single current.

> [!question] Entry Prediction  
> There are three unknowns: $I_1, I_2, I_3$. You can see three loops: the left window, the right window and the outer rim. A learner writes one loop equation for each.
>
> Three equations, three unknowns: will this determine the currents?

> [!check]- Answer & Why  
> **No.** The three equations are:
>
> - Left: $12 - 2I_1 - 8I_3 = 0$
> - Right: $6 - 2I_2 - 8I_3 = 0$
> - Outer: $12 - 2I_1 + 2I_2 - 6 = 0$
>
> The outer equation is exactly **left minus right**, so it adds no information.
>
> For example, $I_1=6$, $I_2=3$, $I_3=0$ A satisfies all three. It is impossible, because 9 A would flow into node A and nothing would leave. The missing information is **conservation of charge**.
>
> **Misconception refuted:** "every visible loop adds an independent equation."

---

### Conceptual Why + Worked Example

#### How many equations of each kind?

Let $B$ be the number of branches and $N$ the number of junctions, in one connected circuit.

| Equation type | Physical reason | Independent count |
| --- | --- | --- |
| Junction | Charge is conserved | $N-1$ |
| Loop | Each point has one voltage, so a round trip has zero net change | $B-N+1$ |
| **Total** | Matches the $B$ unknown currents | $B$ |

**Why one junction equation is wasted:** every branch current leaves one junction and enters another. Adding all $N$ junction equations therefore gives $0=0$, so any one of them follows from the rest.

**Which loops to pick:** in a circuit drawn flat with no crossing wires, take the "windows" (loops with no branch inside them). More generally, make each new loop include at least one branch that earlier loops did not use.

For the anchor, $B=3$ and $N=2$, so you need **1 junction equation and 2 loop equations**.

#### Method 1: Branch-current method

The **branch-current method** treats each branch current as an unknown.

**Step 1. Draw one arrow per branch.** Use $I_1$ and $I_2$ upward and $I_3$ downward.  
*Why:* the arrows define what "positive" means. They are not predictions.

**Step 2. Write $N-1=1$ junction equation**, at A:

$$
I_1 + I_2 = I_3
$$

**Step 3. Write two window equations.** Start at B, go up an outer branch and come down through $R_3$.

$$
\text{Left: } +12 - 2I_1 - 8I_3 = 0
$$

$$
\text{Right: } +6 - 2I_2 - 8I_3 = 0
$$

*Why the signs:* crossing a source from $-$ to $+$ is a rise. Crossing a resistor along its current arrow is a drop.

**Step 4. Substitute $I_3 = I_1+I_2$.**

$$
10I_1 + 8I_2 = 12
$$

$$
8I_1 + 10I_2 = 6
$$

**Step 5. Eliminate $I_2$.** Multiply the first equation by 5 and the second by 4, then subtract:

$$
18I_1 = 36
$$

$$
I_1 = 2\text{ A}, \quad I_2 = -1\text{ A}, \quad I_3 = 1\text{ A}
$$

**Step 6. Read the signs.** $I_2=-1$ A means 1 A actually flows **down** the right branch, into the $+$ terminal of $E_2$. The stronger battery is driving charge backward through the weaker one.

**Misconception refuted:** "a negative current means the solution failed." The magnitude is right, and the minus sign reports that the real direction is opposite to your arrow. Keep the sign through all later algebra.

#### Method 2: Node-voltage method

The **node-voltage method** treats junction voltages as the unknowns. Each junction has a single voltage, so the loop rule is satisfied automatically. Only junction equations remain.

**Step 1. Ground B** ($V_B=0$) and call the voltage at A simply $V$.

**Step 2. Express each current using $V$.** Walking up the left branch from B to A gives $V = 0 + 12 - 2I_1$. Therefore:

$$
I_1 = \frac{12-V}{2}, \qquad I_2 = \frac{6-V}{2}, \qquad I_3 = \frac{V}{8}
$$

**Step 3. Apply the junction rule at A.**

$$
\frac{12-V}{2} + \frac{6-V}{2} = \frac{V}{8}
$$

**Step 4. Multiply by 8 and solve.**

$$
48 - 4V + 24 - 4V = V \;\Rightarrow\; V = 8\text{ V}
$$

This gives $I_1=2$, $I_2=-1$ and $I_3=1$ A, the same answer from **one unknown** instead of three.

#### Choosing a method

```mermaid
flowchart TD
    A["Multi-loop circuit"] --> B["Mark junctions and branches"]
    B --> C{"Which gives fewer unknowns?"}
    C -->|"Junction voltages: N-1 or fewer"| D["Choose ground, express currents, apply junction rule"]
    C -->|"Branch currents: B"| E["Draw arrows, write N-1 junction and B-N+1 loop equations"]
    D --> F["Solve"]
    E --> F
    F --> G{"Junction check and power balance pass?"}
    G -->|"No"| B
    G -->|"Yes"| H["Translate signs into real directions"]
```

#### Audit: Power-balance check

The **power-balance check** tests energy conservation:

$$
\sum P_{\text{delivered by sources}} = \sum P_{\text{absorbed by resistors}}
$$

For a source, $P_{\text{delivered}} = \mathcal{E}I$, where $I$ is counted positive **out of its $+$ terminal**. A negative result means the source is absorbing power. For a resistor, $P_{\text{absorbed}}=I^2R$, which is never negative.

| Element | Calculation | Delivered | Absorbed |
| --- | --- | --- | --- |
| $E_1$ | $12 \times 2$ | 24 W |  |
| $E_2$ | $6 \times (-1) = -6$ |  | 6 W |
| $R_1$ | $2^2 \times 2$ |  | 8 W |
| $R_2$ | $(-1)^2 \times 2$ |  | 2 W |
| $R_3$ | $1^2 \times 8$ |  | 8 W |
| **Total** |  | **24 W** | **24 W** |

**Why it is useful:** you read the source directions from the diagram again, instead of reusing your equations. Suppose you had mistakenly written $-6$ in the right loop. You would get $I_1=\tfrac{14}{3}$, $I_2=-\tfrac{13}{3}$, $I_3=\tfrac13$ A. These satisfy your wrong equations, but the audit gives 30 W delivered against 82 W absorbed.

> [!question] Is a power balance proof?  
> Test the impossible set $I_1=6$, $I_2=3$, $I_3=0$ A from the Entry Prediction. Does it pass the power check?

> [!check]- Answer & Why  
> **It passes.** Delivered power is $12(6)+6(3)=90$ W. Absorbed power is $36(2)+9(2)+0=90$ W.
>
> It still violates the junction rule, since $6+3\neq0$. Power balance is **necessary but not sufficient**: a failure proves something is wrong, while a pass does not prove everything is right. Always check the junctions too.

#### Runnable experiment

```python
E1, R1 = 12.0, 2.0
E2, R2 = 6.0, 2.0      # change E2 and rerun
R3 = 8.0

V = (E1/R1 + E2/R2) / (1/R1 + 1/R2 + 1/R3)   # node equation solved for V
I1, I2, I3 = (E1 - V)/R1, (E2 - V)/R2, V/R3

delivered = E1*I1 + E2*I2                    # a negative term = absorbing
absorbed  = I1**2*R1 + I2**2*R2 + I3**2*R3
print(V, I1, I2, I3)
print(I1 + I2 - I3, delivered - absorbed)    # both should be about 0
```

> [!question] Predict before running  
> At what value of $E_2$ does $I_2$ become zero? What happens above that value?

> [!check]- Answer & Why  
> $I_2=0$ requires $V=E_2$. With no current in the right branch, $E_1$, $R_1$ and $R_3$ form a single series loop, so $V = 12\times\frac{8}{10}=9.6$ V.
>
> Therefore $E_2=9.6$ V gives zero current. Above it, $I_2>0$ and the second battery delivers power. Below it, the battery absorbs power. The dividing line is the node voltage, not $E_1$.

---

### Faded Example

The right-hand battery is now **reversed**, with its $+$ terminal at the bottom.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 285" width="100%" role="img" aria-label="Faded example circuit with reversed right battery (svg_diagram)">  
<title>Faded example circuit with reversed right battery (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M80 60H440 M80 250H440 M80 60V90 M80 140V180 M80 194V250 M260 60V120 M260 190V250 M440 60V90 M440 140V180 M440 194V250" />  
<rect x="70" y="90" width="20" height="50" />  
<rect x="250" y="120" width="20" height="70" />  
<rect x="430" y="90" width="20" height="50" />  
<path d="M64 180H96 M424 194H456" />  
<path d="M71 194H89 M431 180H449" stroke-width="5" />  
<path d="M45 155V108 M235 130V180 M475 155V108" />  
</g>  
<g fill="currentColor" font-size="14">  
<path d="M45 98L39 111H51Z M235 190L229 177H241Z M475 98L469 111H481Z" />  
<circle cx="260" cy="60" r="4" /><circle cx="260" cy="250" r="4" />  
<text x="255" y="48">A</text><text x="238" y="272">B (0 V)</text>  
<text x="98" y="120">R₁ = 3 Ω</text><text x="102" y="192">E₁ = 18 V</text>  
<text x="276" y="160">R₃ = 6 Ω</text>  
<text x="422" y="120" text-anchor="end">R₂ = 2 Ω</text><text x="418" y="192" text-anchor="end">E₂ = 6 V</text>  
<text x="50" y="178">+</text><text x="462" y="208">+</text>  
<text x="22" y="135">I₁</text><text x="214" y="160">I₃</text><text x="484" y="135">I₂</text>  
</g>  
</svg>

> [!question] Fill steps ① to ④  
> **Given:** $V_B=0$, $V_A=V$, $I_1=\dfrac{18-V}{3}$, $I_3=\dfrac{V}{6}$.
>
> ① $I_2 =$ ______ (walk from B up to A)
>
> ② Junction equation at A: ______
>
> ③ $V=$ ______, $I_1=$ ______, $I_2=$ ______, $I_3=$ ______
>
> ④ Which sources deliver power? Show the balance.

> [!check]- Answer & Why  
> **①** Walking upward crosses the source from $+$ to $-$, which is a drop: $V=-6-2I_2$. So $I_2=\dfrac{-6-V}{2}$.
>
> **②** Current in equals current out: $\dfrac{18-V}{3}+\dfrac{-6-V}{2}=\dfrac{V}{6}$.
>
> **③** Multiply by 6: $36-2V-18-3V=V$. So $V=3$ V, $I_1=5$ A, $I_2=-4.5$ A, $I_3=0.5$ A. Junction check: $5-4.5=0.5$.
>
> **④** **Both deliver.** $E_2$ pushes charge downward, and 4.5 A really does flow downward, so it delivers $6\times4.5=27$ W. $E_1$ delivers $18\times5=90$ W, for a total of 117 W.
>
> The resistors absorb $25(3)+20.25(2)+0.25(6)=75+40.5+1.5=117$ W.
>
> **Why this matters:** a negative current is measured against *your arrow*. Whether a source delivers depends on the current compared with *the source's own push*.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Non-ohmic element (LED, diode, heating lamp filament) | $V=IR$ with constant $R$ fails, so the equations are no longer linear | Keep the junction and loop rules, but use the element's measured $I$–$V$ curve |
| Ideal source alone between a junction and ground | $(\mathcal{E}-V)/R$ would divide by zero | The source fixes that voltage: $V=\pm\mathcal{E}$ |
| Ideal source alone between two unknown junctions | Its current cannot be found from Ohm's law | Keep its current as an unknown and add $V_a-V_c=\mathcal{E}$, with $a$ at the $+$ terminal |
| Unequal ideal sources directly in parallel | The equations contradict each other (for example, $V=12$ and $V=6$) | Include internal resistance, because the idealised model is impossible |
| Equal ideal sources directly in parallel | $V$ is fixed, but the split of current between sources is undetermined | Include internal resistance |
| Source values changing with time, or energy-storing elements | A single set of constant currents may not describe the circuit | This unit covers steady circuits only |

**Boundary of the model:** straightforward linear solving assumes fixed ideal sources and ohmic resistors. A real battery is modelled as an ideal source in series with an internal resistance.

---

### Exit Check (Unassisted Problem & Transfer)

#### Problem 1: Unassisted

> [!question] Solve and audit  
> Use the anchor layout and battery polarities with $\mathcal{E}_1=20$ V, $R_1=4\ \Omega$, $\mathcal{E}_2=8$ V, $R_2=2\ \Omega$, $R_3=4\ \Omega$.
>
> 1. Find all three currents.
> 2. State each battery's role.
> 3. Verify the power balance.
> 4. Find the value of $\mathcal{E}_2$ that makes $I_2=0$.

> [!check]- Answer & Why  
> **Node equation:** $\dfrac{20-V}{4}+\dfrac{8-V}{2}=\dfrac{V}{4}$. This gives $36=4V$, so $V=9$ V.
>
> **Currents:** $I_1=2.75$ A, $I_2=-0.5$ A, $I_3=2.25$ A.
>
> **Roles:** $E_1$ delivers 55 W. $E_2$ absorbs 4 W, because current enters its $+$ terminal.
>
> **Audit:** resistors absorb $30.25+0.5+20.25=51$ W. Adding the 4 W taken by $E_2$ gives 55 W.
>
> **Zero current:** set $V=\mathcal{E}_2$. Then $\dfrac{20-V}{4}=\dfrac{V}{4}$, so $\mathcal{E}_2=10$ V. No current in that branch means no voltage drop across $R_2$.

#### Problem 2: Transfer

This **bridge circuit** has a resistor linking the middles of two paths. Treat the source as ideal.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 300" width="100%" role="img" aria-label="Bridge circuit transfer problem (svg_diagram)">  
<title>Bridge circuit transfer problem (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M60 40H400 M60 260H400 M60 40V143 M60 157V260 M220 40V70 M220 120V180 M220 230V260 M400 40V70 M400 120V180 M400 230V260 M220 150H285 M335 150H400" />  
<rect x="210" y="70" width="20" height="50" /><rect x="210" y="180" width="20" height="50" />  
<rect x="390" y="70" width="20" height="50" /><rect x="390" y="180" width="20" height="50" />  
<rect x="285" y="140" width="50" height="20" />  
<path d="M44 143H76" />  
<path d="M51 157H69" stroke-width="5" />  
</g>  
<g fill="currentColor" font-size="14">  
<circle cx="220" cy="40" r="4" /><circle cx="220" cy="260" r="4" /><circle cx="220" cy="150" r="4" /><circle cx="400" cy="150" r="4" />  
<text x="215" y="28">T</text><text x="215" y="282">G (0 V)</text><text x="198" y="155">A</text><text x="412" y="155">C</text>  
<text x="34" y="138">+</text><text x="82" y="155">12 V</text>  
<text x="238" y="100">2 Ω</text><text x="238" y="210">4 Ω</text>  
<text x="418" y="100">4 Ω</text><text x="418" y="210">2 Ω</text>  
<text x="298" y="132">4 Ω</text>  
</g>  
</svg>

> [!question] Choose a method, solve and audit
>
> 1. How many equations would the branch-current method need?
> 2. Find the current through the middle resistor, including its direction.
> 3. Find the source current and verify the power balance.

> [!check]- Answer & Why  
> **Count:** $B=6$ and $N=4$, so the branch-current method needs 3 junction and 3 loop equations, **6 in total**. The node-voltage method needs only **2**, because the source fixes $V_T=12$ V.
>
> **Junction equations**, with $a=V_A$ and $c=V_C$:
>
> $$
> \text{At A: } \frac{12-a}{2}=\frac{a}{4}+\frac{a-c}{4} \;\Rightarrow\; 4a-c=24
> $$
>
>
>
> $$
> \text{At C: } \frac{12-c}{4}+\frac{a-c}{4}=\frac{c}{2} \;\Rightarrow\; 4c-a=12
> $$
>
> **Solution:** $a=7.2$ V and $c=4.8$ V. The middle current is $(7.2-4.8)/4=0.6$ A, **from A to C**.
>
> **Source current:** $I_{TA}+I_{TC}=2.4+1.8=4.2$ A, so it delivers $12\times4.2=50.4$ W.
>
> **Resistors:** $11.52+12.96+12.96+11.52+1.44=50.4$ W.
>
> **Why series and parallel rules fail:** the middle resistor carries current between unequal voltages, so neither pair of side resistors shares one current or the same two end nodes.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Sources in several branches, or a bridge | Stop reducing and write equations |
| Few junctions, many branches | Use node voltages |
| A question about only a few branch currents | Compare unknown counts before choosing |
| An ideal source to ground | Write that node voltage down as known |

**Invariants**

- Charge: current into a junction equals current out.
- Energy per charge: voltage changes around a loop sum to zero.
- Count: $(N-1)+(B-N+1)=B$.
- Power: total delivered equals total absorbed.

**Error traps**

- **"More loops give more information."** A loop built from earlier loops repeats them.
- **"Negative means wrong."** Negative means opposite to the arrow.
- **"Every battery delivers power."** A battery absorbs power when current enters its $+$ terminal.
- **"Power balances, so I am correct."** Check the junctions as well.
- **Changing an arrow midway.** Fix all arrows before writing equations, and reinterpret them only at the end.
