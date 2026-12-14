## Thévenin Equivalents & Real Meters

### Advance Organizer

**Goal.** Replace any linear resistor network, seen from two terminals, with one source and one resistor. Then use that simple model to predict what happens when you attach something to those terminals, including a measuring instrument.

**Where you are coming from.** In the last unit you solved multi-loop circuits systematically with the branch-current and node-voltage methods. Both methods answer "what is every current and voltage in this circuit?" This unit asks a narrower question: "what does the rest of the circuit see at these two terminals?" The narrow question is much cheaper to answer.

**Spiral links.**

- ch03.it03: a real battery has an EMF plus an internal resistance $r$, and its terminal voltage is $V = \mathcal{E} - Ir$. You will find that a real battery is already a Thévenin equivalent.
- ch03.it06: the voltage divider. It is the main test case below.

**New terms (three).**

- **Thévenin voltage $V_{th}$**: the voltage across the two terminals when nothing is attached to them (the "open-circuit" voltage).
- **Thévenin resistance $R_{th}$**: the resistance you see looking into the two terminals when every source inside is switched off.
- **Loading effect**: the change in a circuit's behavior caused by connecting something to it, such as a meter.

**Use this procedure when** you care about one pair of terminals (a load, a sensor input, a meter) and do not want to re-solve the whole network each time the load changes.

---

> [!question] Entry Prediction  
> A 12 V ideal source drives two resistors in series: $R_1 = 100\ \text{k}\Omega$ on top, $R_2 = 100\ \text{k}\Omega$ on the bottom (ground side). The divider rule says the voltage across $R_2$ is 6 V. You connect a voltmeter across $R_2$. The meter has an internal resistance of $100\ \text{k}\Omega$. What do you expect it to read?
>
> (a) 6 V (b) about 4 V (c) about 3 V (d) 0 V

> [!check]- Answer & Why  
> **(b) about 4 V.** The meter is a $100\ \text{k}\Omega$ resistor that sits in parallel with $R_2$, because both are connected across the same two points. Two equal resistors in parallel give half the resistance, so the bottom part of the divider drops from $100\ \text{k}\Omega$ to $50\ \text{k}\Omega$. The divider is now $100\ \text{k}\Omega$ over $50\ \text{k}\Omega$, so the bottom share is $50/150 = 1/3$ of 12 V, which is 4 V. The naive step "the divider says 6 V, so the meter reads 6 V" fails because it assumes the meter is invisible. The rest of this unit makes the prediction systematic.

---

### Conceptual Why + Worked Example

#### Why one source and one resistor is enough

Suppose a black box with two terminals contains only resistors and ideal voltage sources. Attach a load to the terminals and measure the load voltage $V$ and current $I$ at a few different loads. The points fall on a straight line. That follows from Kirchhoff's laws: they are linear equations, so the terminal voltage is a straight-line function of the terminal current.

A straight line needs only two numbers. Those two numbers are the Thévenin voltage $V_{th}$ (the load voltage when $I=0$) and the Thévenin resistance $R_{th}$ (set by the slope). The equivalent circuit is a source $V_{th}$ in series with a resistor $R_{th}$. This is the same shape as a real battery with EMF and internal resistance $r$.

#### The procedure

| Step | Action | Why |
| --- | --- | --- |
| 1 | Mark the two terminals. Remove whatever is attached to them. | The equivalent is defined *at those terminals*. |
| 2 | **$V_{th}$**: with nothing attached, find the voltage across the terminals (divider, KVL). | No current leaves the terminals, so this is the line's $I=0$ point. |
| 3 | **$R_{th}$**: switch off every source by replacing each ideal voltage source with a **wire** (a short circuit). Find the resistance between the terminals. | A source switched off must hold **0 V** across itself. A wire is the element that holds 0 V. |
| 4 | Draw $V_{th}$ in series with $R_{th}$, attach the load, and solve the one-loop circuit. | One loop means one divider. |

#### Worked example: the divider and the $100\ \text{k}\Omega$ meter

Terminals: the top and bottom of $R_2$.

```mermaid
graph LR
  subgraph Original["Original circuit with meter"]
    S["12 V source"] --> R1["R1 = 100 kOhm"] --> A(("A"))
    A --> R2["R2 = 100 kOhm"] --> G1["ground"]
    A --> M["Voltmeter, Rm = 100 kOhm"] --> G1
  end
  subgraph Equivalent["Thevenin equivalent with meter"]
    V["Vth = 6 V"] --> Rt["Rth = 50 kOhm"] --> B(("A"))
    B --> M2["Voltmeter, Rm = 100 kOhm"] --> G2["ground"]
  end
```

**Step 1, terminals.** A (top of $R_2$) and ground. Remove the meter.

**Step 2, $V_{th}$.** With nothing attached, the same current flows through both resistors. The divider gives

$$
V_{th} = 12\ \text{V}\cdot\frac{100}{100+100} = 6\ \text{V}.
$$

**Step 3, $R_{th}$.** Replace the 12 V source with a wire. Looking in from the terminals, $R_1$ now runs from A to ground through that wire, so it sits in parallel with $R_2$:

$$
R_{th} = \frac{R_1R_2}{R_1+R_2} = \frac{100\cdot100}{200} = 50\ \text{k}\Omega.
$$

**Step 4, attach the load (the meter, $R_m = 100\ \text{k}\Omega$).** The loop is $V_{th}$, then $R_{th}$, then $R_m$, so the meter sits on the bottom of a divider:

$$
V_{meter} = V_{th}\frac{R_m}{R_{th}+R_m} = 6\cdot\frac{100}{50+100} = 4\ \text{V}.
$$

**Check against the original circuit.** $R_2 \parallel R_m = 50\ \text{k}\Omega$. Total series resistance is $100+50 = 150\ \text{k}\Omega$. Then $12\cdot 50/150 = 4$ V. Both routes agree, as they must. The Thévenin route is the faster one when the load changes: only step 4 repeats.

---

### Ideal vs. Real Meters

An **ideal voltmeter** has infinite resistance. It draws zero current, so it is an open circuit, and it reads the true voltage between its two probes. You attach it **in parallel** across the element you want to measure.

An **ideal ammeter** has zero resistance. It drops zero volts, so it is a short circuit (a wire) with a number display. You attach it **in series**, by breaking the wire and putting the meter in the gap, so that the current you want flows through it.

Real meters only approximate these. A real voltmeter has a finite input resistance $R_m$ (typically $1$ to $10\ \text{M}\Omega$ for a handheld multimeter). A real ammeter has a small but nonzero resistance $R_A$.

**The loading effect, in one formula.** Seen from its terminals, the circuit is $V_{th}$ and $R_{th}$. A voltmeter reads

$$
V_{read} = V_{th}\,\frac{R_m}{R_{th}+R_m}.
$$

The reading is the true $V_{th}$ only when $R_m \gg R_{th}$. A short script shows how fast the error shrinks for the divider above:

```python
Vth, Rth = 6.0, 50e3
for Rm in (100e3, 1e6, 10e6, 100e6):
    print(f"Rm = {Rm:>11,.0f} ohm -> reads {Vth*Rm/(Rth+Rm):.3f} V")
```

| $R_m$ | Reading |
| --- | --- |
| $100\ \text{k}\Omega$ | 4.000 V |
| $1\ \text{M}\Omega$ | 5.714 V |
| $10\ \text{M}\Omega$ | 5.970 V |
| $100\ \text{M}\Omega$ | 5.997 V |

The rule of thumb that falls out: for the reading to be within 1% of the truth, you need $R_m \ge 99\,R_{th}$.

#### Misconception 1: "Voltage sources become open circuits when finding $R_{th}$"

Refuted by a test. In the example, an open circuit in place of the 12 V source would disconnect $R_1$, leaving only $R_2$ and giving $R_{th} = 100\ \text{k}\Omega$. The meter would then be predicted to read $6\cdot 100/(100+100) = 3$ V. The direct calculation gave 4 V. The open-circuit version fails the check. The reason: switching an ideal voltage source off means its voltage becomes 0, and the only two-terminal element that always has 0 V across it is a wire.

#### Misconception 2: "A real meter reads the circuit without affecting it"

Every real meter draws some current, so it always changes the circuit a little. The entry prediction above is the extreme case: a meter equal to $R_2$ turns a 6 V node into a 4 V node. Good measurement means choosing a meter whose resistance is much larger than $R_{th}$.

---

### Faded Example

A 9 V ideal source feeds $R_1 = 6\ \text{k}\Omega$ in series, then $R_2 = 12\ \text{k}\Omega$ to ground. The terminals are the top and bottom of $R_2$. A load $R_L = 8\ \text{k}\Omega$ will be attached there.

**Step 1 (given).** Terminals: top and bottom of $R_2$. Remove the load.

**Step 2 (given).** $V_{th} = 9\cdot\dfrac{12}{6+12} = 6\ \text{V}$.

**Step 3 (yours).** Find $R_{th}$.

**Step 4 (yours).** Find the voltage across $R_L$ using the equivalent circuit.

**Step 5 (yours).** Verify by solving the original circuit directly with $R_L$ attached.

> [!question] Fill in steps 3 to 5  
> Write your $R_{th}$, your load voltage, and your direct-check value before opening the key.

> [!check]- Answer & Why  
> **Step 3.** Replace the 9 V source with a wire. $R_1$ and $R_2$ are then in parallel as seen from the terminals: $R_{th} = \dfrac{6\cdot12}{6+12} = 4\ \text{k}\Omega$.
>
> **Step 4.** The loop is $V_{th}$, $R_{th}$, $R_L$ in series: $V_L = 6\cdot\dfrac{8}{4+8} = 4\ \text{V}$.
>
> **Step 5.** $R_2\parallel R_L = \dfrac{12\cdot8}{20} = 4.8\ \text{k}\Omega$. The total series resistance is $6+4.8 = 10.8\ \text{k}\Omega$. So $V_L = 9\cdot\dfrac{4.8}{10.8} = 4\ \text{V}$. ✓
>
> The agreement is the point: the equivalent gives the same voltage and current at the terminals as the original circuit. If you used an open circuit for the source in step 3, you got $R_{th} = 12\ \text{k}\Omega$ and a load voltage of $6\cdot 8/20 = 2.4$ V, which fails the check.

---

### Boundary Conditions & Failure Modes

**1. The network being replaced must be linear.** The resistors must obey $V = IR$ (ohmic), and the sources must be ideal voltage sources. The load you attach can be anything, including a non-ohmic device, because you solve it together with the straight-line equivalent. A non-ohmic part *inside* the box breaks the straight line, and then no single $V_{th}$ and $R_{th}$ exist.

**2. The equivalence holds only at those two terminals.** Move the terminals and $V_{th}$ and $R_{th}$ both change. Also, the equivalent matches terminal voltage and current but **not internal power**. In the divider with nothing attached, the original circuit still draws $12\ \text{V}/200\ \text{k}\Omega = 60\ \mu\text{A}$ and dissipates 0.72 mW. The Thévenin version draws zero current, so it dissipates nothing. Never use the equivalent to compute what is happening inside the box.

**3. Do not connect an ammeter across a source.** An ideal ammeter is a wire. Placed in parallel across a voltage source, it creates a short circuit, and the only thing limiting the current is the source's tiny internal resistance. Ammeters go in **series**, voltmeters in **parallel**.

**4. A series ammeter also loads.** Inserting $R_A$ adds resistance to that branch and lowers the current it measures. Voltmeters must have large $R_m$. Ammeters must have small $R_A$, compared with the resistance already in the branch.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 15 V ideal source is connected in series with $R_1 = 20\ \text{k}\Omega$, then $R_2 = 40\ \text{k}\Omega$ to ground. Treat the two ends of $R_2$ as the terminals.
>
> (a) Find $V_{th}$ and $R_{th}$.  
> (b) A voltmeter with $R_m = 40\ \text{k}\Omega$ is connected across $R_2$. What does it read, and what is the percentage error relative to $V_{th}$?  
> (c) What is the smallest meter resistance that reads within 1% of $V_{th}$?

> [!check]- Answer & Why  
> **(a)** $V_{th} = 15\cdot\dfrac{40}{60} = 10\ \text{V}$. With the source replaced by a wire, $R_{th} = 20\parallel40 = \dfrac{800}{60} \approx 13.3\ \text{k}\Omega$.
>
> **(b)** $V_{read} = 10\cdot\dfrac{40}{13.3+40} = 10\cdot\dfrac{40}{53.3} = 7.5\ \text{V}$. The error is $(7.5-10)/10 = -25\%$. The meter reads low because it shunts $R_2$, which lowers the bottom share of the divider.
>
> **(c)** We need $\dfrac{R_m}{R_{th}+R_m}\ge 0.99$, so $R_m \ge 99\,R_{th} = 99\cdot13.3\ \text{k}\Omega \approx 1.32\ \text{M}\Omega$. A typical $10\ \text{M}\Omega$ multimeter satisfies this easily.

> [!question] Transfer: a series ammeter  
> A 5 V ideal source drives a single $100\ \Omega$ resistor, so the true current is 50 mA. You break the wire and insert an ammeter with $R_A = 50\ \Omega$ in series. What does it read? What condition on $R_A$ would make the reading trustworthy to within 1%?

> [!check]- Answer & Why  
> Series resistance is now $100+50 = 150\ \Omega$, so the current is $5/150 \approx 33.3$ mA. That is a $-33\%$ error, which is the same kind of loading error as the voltmeter's, with the opposite requirement. For the reading to be within 1% of 50 mA you need $100/(100+R_A)\ge0.99$, so $R_A \le 1.01\ \Omega$. In general, an ammeter must have $R_A \ll$ the other resistance in its branch, while a voltmeter must have $R_m \gg R_{th}$.

---

### Retention Anchors

**Decision triggers**

- "I care about one pair of terminals and the load may change" → use Thévenin.
- "A meter is attached to a high-resistance circuit" → compare $R_m$ with $R_{th}$ before trusting the reading.
- "A real battery's terminal voltage sags under load" → that is its own Thévenin equivalent: $V_{th}=\mathcal{E}$, $R_{th}=r$.

**Invariants**

- $V_{th}$ is the open-circuit voltage. $R_{th}$ is found with every ideal voltage source replaced by a **wire**.
- Equivalent circuit: $V_{th}$ in series with $R_{th}$, valid only at the chosen terminals.
- Voltmeter in **parallel**, ideally $R_m\to\infty$. Ammeter in **series**, ideally $R_A\to0$.
- Voltmeter reading: $V_{read}=V_{th}\,R_m/(R_{th}+R_m)$.

**Common error traps**

- Turning a voltage source into an open circuit (it must be a wire).
- Assuming the meter is invisible when $R_m$ is comparable to $R_{th}$.
- Using the Thévenin model to compute power or current *inside* the original network.
- Placing an ammeter across a source (a short circuit).
- Forgetting to remove the load before finding $V_{th}$ and $R_{th}$.

**Looking ahead.** The next unit, ch03.it09, adds a circuit element whose response depends on what has already happened in the circuit, so the Thévenin viewpoint will become a tool you reuse rather than a one-off trick.
