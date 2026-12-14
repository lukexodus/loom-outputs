## RC Charging: A Circuit with Memory

### Advance Organizer

**Where you are.** So far your circuits settled on one set of voltages and currents, with nothing changing over time. Here you add a capacitor, and the circuit's behavior starts to depend on **what has already happened**. The stored charge is its memory.

**What you bring:**

- **Self-limiting change:** when a quantity's rate is proportional to its remaining gap from a target, it approaches the target quickly at first and then ever more slowly.
- **Capacitance:** a capacitor holds $+q$ and $-q$ on two separated plates, with $q = Cv$, where $v$ is the voltage between them.
- **Loop rule:** the voltage rises and drops around any closed circuit loop add to zero.

**The problem you will solve.** You close a switch. What are the capacitor voltage and the current at every later moment?

**Words for this unit:**

| Term | Plain meaning |
| --- | --- |
| Transient | The temporary period while values are still changing |
| Step input | The applied voltage jumps once, from 0 to $V$, then stays there |
| Ideal parts | A resistor that is only resistance, and a capacitor that is only capacitance |
| Leakage | Unwanted charge seeping through the material between the plates (assumed zero here) |
| $V$ and $v$ | $V$ is the fixed source voltage; lowercase $v$ is the changing capacitor voltage |

> [!question] Entry Prediction  
> A 5 V source, a 10 kΩ resistor, and an uncharged 100 µF capacitor are connected in one loop. A switch closes. Commit to an answer for each:
>
> 1. The current (A) stays steady until the capacitor is full, (B) starts at zero and builds up, or (C) starts at its largest value and fades.
> 2. Compared with the first second, does $v$ gain more, the same, or less during the next second?
> 3. Do electrons travel across the gap between the plates?

> [!check]- Answer & Why
>
> 1. **C.** At the start the capacitor has no voltage, so the resistor gets the full 5 V and carries the most current it ever will.
> 2. **Less.** As $v$ rises, less voltage is left across the resistor, so charge arrives more slowly.
> 3. **No.** The gap is an insulator. Charge builds up on the plates because it cannot cross.

---

### Concrete-to-Abstract Model

#### 1. The physical circuit

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 230" width="500" role="img">  
<title>Series RC charging circuit (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M60 100 V40 H110 M145 40 H200 l7 -10 l13 20 l13 -20 l13 20 l13 -20 l13 20 l8 -10 H370 V100 M370 120 V180 H60 V116" />  
<path d="M110 40 L141 22" />  
<path d="M42 100 H78 M50 116 H70 M345 100 H395 M345 120 H395" />  
<path d="M305 40 H325" />  
</g>  
<g fill="currentColor" font-size="13">  
<polygon points="335,40 323,34 323,46" />  
<circle cx="110" cy="40" r="3" /><circle cx="145" cy="40" r="3" />  
<text x="30" y="96">+</text><text x="32" y="128">−</text>  
<text x="84" y="112">V = 5 V</text>  
<text x="80" y="16">switch closes at t = 0</text>  
<text x="212" y="20">R = 10 kΩ</text>  
<text x="318" y="24">i</text>  
<text x="402" y="115">C = 100 µF</text>  
<text x="402" y="95">+q</text><text x="402" y="137">−q</text>  
<text x="70" y="212">Series RC loop (svg_diagram): v is measured from the + plate to the − plate</text>  
</g>  
</svg>

Follow the electrons once the switch closes. The source pulls electrons **off the top plate**, leaving it positive. It pushes an equal number **onto the bottom plate**, making it negative. Charge moves through every wire, yet none jumps the gap.

#### 2. New idea: capacitor current

Start with numbers. Suppose the voltage on this 100 µF capacitor rises by 1 V in 0.2 s. The added charge is $\Delta q = C\,\Delta v = 100\ \mu\text{C}$. Delivering that in 0.2 s takes an average current of $100\ \mu\text{C} / 0.2\ \text{s} = 0.5\ \text{mA}$.

Now shrink the time interval. Since $q = Cv$ with $C$ constant, and current is $i = dq/dt$:

$$
i = C\,\frac{dv}{dt}
$$

Here $i$ is the current in the wire, counted positive when it flows into the $+$ plate. **Current sets how fast the capacitor voltage changes, not how large that voltage is.**

#### 3. New idea: the charging equation

Walk the loop in the current's direction. You rise $V$ through the source, drop $iR$ across the resistor, and drop $v$ across the capacitor:

$$
V - iR - v = 0 \quad\Longrightarrow\quad i = \frac{V - v}{R}
$$

The same current flows through the resistor and into the capacitor, so set the two expressions for $i$ equal:

$$
C\frac{dv}{dt} = \frac{V-v}{R} \quad\Longrightarrow\quad \boxed{\frac{dv}{dt} = \frac{V - v}{RC}}
$$

This is a **rate equation**: it tells you how fast $v$ is changing from its present value. It is your self-limiting pattern again, with target $V$ and remaining gap $V - v$.

```mermaid
flowchart LR
    A["Charge builds on plates"] --> B["v = q/C rises"]
    B --> C["Resistor voltage V − v shrinks"]
    C --> D["i = (V − v)/R shrinks"]
    D --> E["Charge builds more slowly"]
    E --> A
```

#### 4. Run it step by step

Before solving anything, let a script apply the two circuit rules in small time steps (Euler time-stepping).

```python
V, R, C = 5.0, 10_000.0, 100e-6   # volts, ohms, farads
dt, v = 0.2, 0.0                  # step in seconds; starts uncharged

for n in range(6):
    i = (V - v) / R               # loop rule: current right now
    print(f"t={n*dt:.1f} s  v={v:.3f} V  i={i*1000:.3f} mA")
    v += (i / C) * dt             # i = C dv/dt, so change in v = (i/C) dt
```

```text
t=0.0 s  v=0.000 V  i=0.500 mA
t=0.2 s  v=1.000 V  i=0.400 mA
t=0.4 s  v=1.800 V  i=0.320 mA
t=0.6 s  v=2.440 V  i=0.256 mA
t=0.8 s  v=2.952 V  i=0.205 mA
t=1.0 s  v=3.362 V  i=0.164 mA
```

Read down the columns. The voltage gains are 1.00, 0.80, 0.64 V and keep shrinking. Each gain is 80% of the one before.

#### 5. New idea: initial and final behavior

You can find both ends of the graphs without solving the rate equation.

| Moment | What is true | Capacitor acts like | Result |
| --- | --- | --- | --- |
| First instant, **starting uncharged** | No charge has arrived, so $v = 0$ | A short circuit (plain wire) | $i = V/R = 0.5$ mA |
| Long afterward | $v$ has stopped changing, so $i = C\,dv/dt = 0$ | An open circuit (a break) | $v = V = 5$ V |

The "plain wire" shortcut applies only because the capacitor starts uncharged.

Now sketch: $v$ climbs from 0 toward 5 V, while $i$ falls from 0.5 mA toward 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="640" role="img">  
<title>Capacitor voltage and current during charging (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M50 30 V210 H300 M370 30 V210 H620" />  
<path d="M50 40 H290" stroke-dasharray="3 4" />  
<path d="M50 210 L98 40 M370 40 L418 210" stroke-dasharray="7 4" />  
<path d="M98 210 V102.5 M418 210 V147.5" stroke-dasharray="2 4" />  
<polyline stroke-width="3" points="50,210 74,143 98,102.5 122,78 146,63 194,48.5 242,43 290,41" />  
<polyline stroke-width="3" points="370,40 394,107 418,147.5 442,172 466,187 514,201.5 562,207 610,209" />  
</g>  
<g fill="currentColor" font-size="13">  
<text x="55" y="22">v (V)</text><text x="375" y="22">i (mA)</text>  
<text x="32" y="45">5</text><text x="345" y="45">0.5</text>  
<text x="94" y="228">τ</text><text x="414" y="228">τ</text>  
<text x="272" y="228">5τ</text><text x="592" y="228">5τ</text>  
<text x="104" y="118">63% of V</text><text x="424" y="143">37% of V/R</text>  
<text x="70" y="256">Charging curves (svg_diagram): dashed slanted lines show the starting rates</text>  
</g>  
</svg>

#### 6. Solve it, and meet the time constant

Call the gap $u = V - v$. Since $V$ is fixed, $du/dt = -dv/dt$, so

$$
\frac{du}{dt} = -\frac{u}{RC}
$$

The function whose rate is a constant times itself is an exponential. The gap starts at $u = V$, so $u = Ve^{-t/RC}$. Therefore:

$$
v(t) = V\left(1 - e^{-t/\tau}\right), \qquad i(t) = \frac{V}{R}\,e^{-t/\tau}, \qquad \boxed{\tau = RC}
$$

**The time constant $\tau = RC$** sets the pace. Its unit really is time:

$$
\Omega \cdot \text{F} = \frac{\text{V}}{\text{A}}\cdot\frac{\text{C}}{\text{V}} = \frac{\text{C}}{\text{A}} = \text{s}
$$

A larger $R$ means less current for the same gap. A larger $C$ means more charge is needed for each volt. Either one slows the charging.

| Elapsed time | $\tau$ | $2\tau$ | $3\tau$ | $5\tau$ |
| --- | --- | --- | --- | --- |
| $v/V$ | 63.2% | 86.5% | 95.0% | 99.3% |
| Gap remaining | 36.8% | 13.5% | 5.0% | 0.7% |

For our circuit, $\tau = (10^4)(10^{-4}) = 1$ s, so the exact $v(1\ \text{s})$ is 3.161 V. The script gave 3.362 V because it held each step's starting current, the largest in that step, for the whole 0.2 s. With `dt = 0.01` it gives 3.170 V, and with `dt = 0.001` it gives 3.162 V (run enough steps to reach 1 s).

#### When this model applies

The formulas in section 6 assume **all** of these:

- One resistance in series with one capacitor, as drawn.
- A step input: $V$ switches on once and stays fixed.
- The capacitor starts uncharged.
- Ideal parts with no leakage.

With a leaky capacitor, some current continues to seep through, and $v$ levels off below $V$. A real source's internal resistance adds to $R$. If the source voltage keeps changing, the loop rule and $i = C\,dv/dt$ still work, but this exponential solution does not.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** $V = 12$ V, $R = 2.0$ kΩ, $C = 5.0$ µF, uncharged. Find $v$, $i$, and $dv/dt$ at $t = 15$ ms.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pace | $\tau = (2000)(5.0\times10^{-6}) = 10$ ms | Time only matters relative to $\tau$ |
| 2. Ends | $i(0) = 12/2000 = 6.0$ mA; final $v = 12$ V | Gives bounds for checking answers |
| 3. Fraction of gap left | $e^{-15/10} = e^{-1.5} = 0.223$ | The gap decays exponentially |
| 4. Voltage | $v = 12(1 - 0.223) = 9.32$ V | Target minus remaining gap |
| 5. Current | $i = (6.0\ \text{mA})(0.223) = 1.34$ mA | Current shrinks with the gap |
| 6. Rate | $dv/dt = i/C = 268$ V/s | Current controls the rate of change |
| 7. Check | $iR + v = 2.68 + 9.32 = 12.00$ V | The loop rule holds at every instant |

#### Your turn (faded)

> [!question] Complete the missing steps  
> **Given:** $V = 9.0$ V, $R = 100$ kΩ, $C = 20$ µF, uncharged. Analyze $t = 4.0$ s.
>
> 1. $\tau = RC = 2.0$ s *(done for you)*
> 2. $i(0) =$ ____
> 3. Remaining gap $V - v = V e^{-t/\tau} =$ ____
> 4. $v =$ ____
> 5. $i =$ ____
> 6. $dv/dt =$ ____

> [!check]- Answer & Why  
> 2. $i(0) = 9.0/10^5 = 90$ µA, because the uncharged capacitor leaves all 9 V across the resistor.  
> 3. $9.0\,e^{-2} = 1.22$ V. Two time constants have passed.  
> 4. $v = 9.0 - 1.22 = 7.78$ V.  
> 5. $i = 1.22\ \text{V} / 100\ \text{kΩ} = 12.2$ µA. The gap is exactly the resistor's voltage.  
> 6. $dv/dt = i/C = 0.609$ V/s. You can confirm it with $(V-v)/\tau = 1.22/2.0$.

#### Misconception repair 1: "Electrons cross the gap to complete the current"

**Test the idea.** If every electron entering one side of the capacitor crossed to the other, neither plate would gain or lose charge. Then $q$ would stay zero, $v = q/C$ would stay zero, and the capacitor would never charge.

**What happens instead.** In the first circuit, the final charge is $q = CV = 500$ µC. About $3.1\times10^{15}$ electrons have left one plate, and the same number have arrived on the other. Ammeters on both sides read the same current while the electric field in the gap grows. Real leakage is a small defect that works *against* charge storage.

#### Misconception repair 2: "It fills at a constant rate until full"

**Test the idea** using the 5 V circuit:

| Interval | Exact voltage gained |
| --- | --- |
| 0 to 1 s | 3.16 V |
| 1 to 2 s | 1.16 V |
| 2 to 3 s | 0.43 V |

The rate falls because the voltage driving current through the resistor, $V - v$, falls. In the ideal model, $v$ gets ever closer to $V$ without exactly reaching it at any finite time.

"Full" is also not a fixed capacity here. The final charge $CV$ depends on the source voltage. A steady filling rate would require a source that holds the **current** constant, which a fixed voltage behind a resistor does not do.

---

### Exit Check (Production & Transfer)

Work these on paper before opening any answer.

> [!question] 1. Explain the cause  
> Without quoting the exponential formula, explain why charging current fades. Then explain how current can flow in the wires although the gap is an insulator.

> [!check]- Answer & Why  
> Arriving charge raises $v = q/C$. The loop rule leaves $V - v$ across the resistor, so that voltage falls, and $i = (V-v)/R$ falls with it. A smaller current then raises $v$ more slowly.
>
> Wire current flows because electrons leave one plate while others arrive on the other. The plates accumulate opposite charges, and no electron needs to cross the gap.
>
> A complete answer links **charge → voltage → resistor voltage → current**.

> [!question] 2. Change the design  
> You double $R$ and keep $V$ and $C$ the same. What happens to the initial current, the time constant, and the final charge? Why?

> [!check]- Answer & Why
>
> - **Initial current halves**, because the same $V$ now drives twice the resistance.
> - **Time constant doubles**, because $\tau = RC$.
> - **Final charge is unchanged.** At the end $i = 0$, so the resistor drops $iR = 0$ whatever its resistance. Then $v = V$ and $q = CV$.
>
> Here $R$ affects how fast the capacitor gets there, not where it ends.

> [!question] 3. Transfer to a new circuit  
> A 12 V source is in series with $R_1 = 3.0$ kΩ. After $R_1$, the circuit splits into two parallel branches that both return to the source: one holds $R_2 = 6.0$ kΩ, and the other holds an uncharged 10 µF capacitor. The switch closes.
>
> Find:
>
> - (a) the source current and capacitor voltage at the first instant
> - (b) the source current, capacitor voltage, and charge long afterward
> - (c) the capacitor current and $dv/dt$ at the moment $v = 4.0$ V
>
> The formulas from section 6 do not apply directly. Reason from the circuit rules.

> [!check]- Answer & Why  
> **(a)** The uncharged capacitor has $v = 0$ and acts like a wire. $R_2$ is in parallel with it, so $R_2$ also has 0 V and carries no current. The source current is $12/3000 = 4.0$ mA, all of it into the capacitor.
>
> **(b)** The capacitor current is zero, so it acts like a break. The remaining path is $R_1$ and $R_2$ in series: $i = 12/9000 = 1.33$ mA. The capacitor shares $R_2$'s voltage, so $v = 12 \times 6/9 = 8.0$ V and $q = CV_{\text{final}} = 80$ µC. Current still flows from the source, but none of it goes into the capacitor.
>
> **(c)** The current through $R_1$ is $(12-4)/3000 = 2.67$ mA. The current through $R_2$ is $4/6000 = 0.67$ mA. By Kirchhoff's current law, the capacitor gets the difference, $2.0$ mA. So $dv/dt = i_C/C = 200$ V/s.

---

### Retention Anchors

**Core primitives**

| Idea | Relation |
| --- | --- |
| Capacitor current | $i = C\,dv/dt$ |
| Charging equation | $dv/dt = (V - v)/RC$ |
| Time constant | $\tau = RC$ |
| Solution for this circuit | $v = V(1-e^{-t/\tau})$ and $i = (V/R)e^{-t/\tau}$ |

**Causal chain:** charge accumulates → $v$ rises → resistor voltage falls → current falls → charging slows.

**Ends of the transient:** an uncharged capacitor initially acts like a wire. Once its voltage stops changing, an ideal capacitor acts like a break.

**Boundaries:** the exponential formulas require a single series RC loop, a fixed step input, an uncharged start, and ideal parts with no leakage. For other circuits, go back to Kirchhoff's rules and $i = C\,dv/dt$.

**Next:** the following unit examines what happens when stored charge is released, and keeps track of where the energy goes.
