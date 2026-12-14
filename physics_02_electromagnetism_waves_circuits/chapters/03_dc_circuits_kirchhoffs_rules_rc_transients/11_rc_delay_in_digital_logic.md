## RC Delay in Digital Logic

### Advance Organizer

**Where you are:** Chapter 3, after RC charging and discharging. This unit applies them to computer hardware.

**The problem:** A computer chip cannot run arbitrarily fast. One reason is that every time a signal changes, some capacitor has to be charged or drained through some resistance, and that takes time.

**What you bring:**

- **Exponentials and logarithms:** $\ln$ undoes $e^x$, so $e^{-x}=\tfrac12$ gives $x=\ln 2\approx 0.693$.
- **Parallel capacitors:** they share one voltage, and their capacitances add.
- **Discharge and energy:** a draining capacitor follows $v=V_0e^{-t/\tau}$ with $\tau=RC$, and a charged one stores $\tfrac12CV^2$.

**Words you need:**

| Term | Plain meaning |
| --- | --- |
| Logic gate | A tiny circuit whose output voltage stands for 0 or 1, depending on its inputs |
| HIGH / LOW | Voltage near the supply value $V_{DD}$ (here 1.0 V), or near 0 V |
| Transistor | An electrically controlled switch; when on, it acts *roughly* like a resistor |
| Fan-out, $N$ | The number of gate inputs that one gate output is wired to |
| fF, ps | femtofarad $=10^{-15}$ F; picosecond $=10^{-12}$ s |

---

> [!question] Entry Prediction  
> One gate output is wired to other gates' inputs. Each input acts like a 2 fF capacitor to ground. The wire and the driving gate's own output add a fixed 3 fF. A receiving gate reacts when the voltage reaches **half** of $V_{DD}$.
>
> 1. If you go from 1 connected input to 3, does the delay (A) stay the same, (B) triple, or (C) grow, but less than triple?
> 2. Is the time to reach half of $V_{DD}$ (A) equal to $RC$, (B) shorter than $RC$, or (C) longer than $RC$?
>
> Write down both choices and one reason for each.

> [!check]- Answer & Why  
> **1: C.** The total capacitance goes from $3+2=5$ fF to $3+6=9$ fF, a factor of 1.8. Only the input part tripled. The fixed 3 fF did not.
>
> **2: B.** After one time constant a charging capacitor has reached about 63% of its final value. It passes 50% earlier.
>
> If you chose "stays the same", you were treating the signal as instantaneous. The rest of this unit shows why it cannot be.

---

### Concrete-to-Abstract Model

#### The grounded case: one gate driving three inputs

When the driving gate's output is told to go HIGH, one of its transistors connects the output to $V_{DD}$. We model that transistor as a resistor $R=10\ \text{k}\Omega$. This is a Thévenin source: an ideal voltage with a series resistance.

When the output is told to go LOW, a second transistor connects the output to ground instead, and the capacitors drain.

The numbers here are illustrative values chosen for easy arithmetic, not data for a particular chip.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 290" width="100%" role="img">  
<title>One gate output driving three inputs, equivalent circuit (svg_diagram)</title>  
<text x="10" y="20" font-size="14" fill="currentColor">Rising output: one driver, three inputs (svg_diagram)</text>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="50" cy="160" r="20" />  
<path d="M50,140 V80 H100 M100,80 L134,64 M140,80 H170 l7,-10 l13,20 l13,-20 l13,20 l13,-20 l13,20 l8,-10 H570" />  
<path d="M50,180 V250 H570" />  
<path d="M300,80 V150 M282,150 H318 M282,162 H318 M300,162 V250" />  
<path d="M390,80 V150 M372,150 H408 M372,162 H408 M390,162 V250" />  
<path d="M480,80 V150 M462,150 H498 M462,162 H498 M480,162 V250" />  
<path d="M570,80 V150 M552,150 H588 M552,162 H588 M570,162 V250" />  
<path d="M200,250 V262 M186,262 H214 M192,268 H208 M197,274 H203" />  
</g>  
<g font-size="13" fill="currentColor">  
<text x="58" y="125">V_DD = 1.0 V</text>  
<text x="80" y="50">closes at t = 0</text>  
<text x="180" y="105">R = 10 kΩ</text>  
<text x="270" y="55">output node, voltage v(t)</text>  
<text x="323" y="160">3 fF</text>  
<text x="413" y="160">2 fF</text>  
<text x="503" y="160">2 fF</text>  
<text x="593" y="160">2 fF</text>  
<text x="306" y="215">own + wire</text>  
<text x="396" y="215">input 1</text>  
<text x="486" y="215">input 2</text>  
<text x="576" y="215">input 3</text>  
</g>  
</svg>

**Read the structure:** all four capacitors connect the *same two points*, the output node and ground. They are therefore in parallel:

$$
C_L = C_0 + N\,C_{\text{in}} = 3 + 3(2) = 9\ \text{fF}
$$

This total is the **capacitive load from fan-out**: everything the driver must charge. Here $C_0$ is the fixed part and $C_{\text{in}}$ is the part added by each input.

#### Run the experiment

This script steps the circuit forward in tiny time slices (Euler time-stepping). It stops when the voltage reaches half of $V_{DD}$, then prints the fan-out, the time in ps, and that time divided by $RC$.

```python
R, C0, Cin, VDD = 10e3, 3e-15, 2e-15, 1.0
dt = 0.01e-12                      # 0.01 ps

for N in (1, 2, 3, 6):
    C = C0 + N * Cin
    v, t = 0.0, 0.0
    while v < 0.5 * VDD:
        i = (VDD - v) / R          # current through the resistor
        v += i * dt / C            # that current charges the load
        t += dt
    print(N, round(t * 1e12, 1), round(t / (R * C), 3))
```

Expected output:

```text
1 34.7 0.693
2 48.5 0.693
3 62.4 0.693
6 104.0 0.693
```

Two patterns appear. Each added input costs about the same extra time, and the time is always $0.693\,RC$.

#### See the crossing

A receiving gate has to decide whether its input counts as LOW or HIGH. The voltage at which its decision changes is its **logic threshold**, $V_{th}$. A **threshold crossing** is the moment $v(t)$ passes that value. We take $V_{th}=V_{DD}/2$ as the default approximation.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 310" width="100%" role="img">  
<title>Rising voltage and threshold crossing for a 90 ps time constant (svg_diagram)</title>  
<text x="70" y="20" font-size="14" fill="currentColor">Output voltage for N = 3, τ = 90 ps (svg_diagram)</text>  
<g fill="none" stroke="currentColor">  
<path stroke-width="1.5" d="M60,35 V250 H620" />  
<polyline stroke-width="3" points="60,250 90,219.3 120,193.3 150,171.3 184.8,150 210,136.9 240,123.6 300,102.7 360,87.8 420,77.1 510,66.4 600,60" />  
<path stroke-width="1" stroke-dasharray="6 4" d="M60,50 H620 M60,150 H184.8 V250 M60,123.6 H240 V250" />  
</g>  
<g font-size="12" fill="currentColor">  
<text x="12" y="54">1.0 V</text>  
<text x="12" y="120">0.63 V</text>  
<text x="12" y="158">0.50 V</text>  
<text x="40" y="254">0</text>  
<text x="112" y="268">τ ln 2 ≈ 62 ps</text>  
<text x="232" y="286">τ = 90 ps</text>  
<text x="192" y="166">threshold crossing</text>  
<text x="580" y="268">time</text>  
</g>  
</svg>

#### The invariant

For a rising output, the start value is 0, the final value is $V_{DD}$, and $\tau=RC_L$:

$$
v(t)=V_{DD}\left(1-e^{-t/\tau}\right)
$$

Set $v=V_{DD}/2$:

$$
\tfrac12 = 1-e^{-t/\tau}\;\Rightarrow\; e^{-t/\tau}=\tfrac12\;\Rightarrow\; \boxed{t_{1/2}=\tau\ln 2\approx 0.693\,RC_L}
$$

This is the **half-swing delay**: the time to cover half of the full voltage change. $V_{DD}$ cancels out *within this simple model*.

The **propagation delay** of a gate is the time from its input crossing the halfway level to its output crossing the halfway level. If we assume the driver's input flips sharply at $t=0$, this delay is $t_{1/2}$.

Substituting the load shows how fan-out matters:

$$
t_{1/2}(N)=\underbrace{R\,C_0\ln 2}_{\text{fixed cost}}+N\underbrace{R\,C_{\text{in}}\ln 2}_{\text{cost per input}}
$$

The graph of delay against $N$ is a straight line that does **not** pass through zero.

#### Where the model holds and where it breaks

| Assumption | When it fails |
| --- | --- |
| Transistor is a constant $R$ | Its effective resistance changes as voltages change, including with $V_{DD}$; rising and falling delays can differ |
| Inputs are constant capacitors | Real input capacitance varies somewhat with voltage |
| Input to the driver flips sharply | A slowly changing input adds delay |
| The wire is one node with one voltage | A long, fast wire needs **wave treatment**: the signal takes time to travel along it and can reflect from the end |
| Wire resistance is negligible | A long, thin on-chip wire has resistance and capacitance spread along its length, so one $R$ and one $C$ are not enough |

Use $\tau\ln2$ as an estimate that shows *trends*, not as a precise chip timing prediction.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Given:** $R=10\ \text{k}\Omega$, $C_0=3$ fF, $C_{\text{in}}=2$ fF, $N=3$, output rising from 0 to 1.0 V. Find the delay, then the cost of one more input.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Find the load | $C_L=3+3(2)=9$ fF | All capacitors share the output node and ground, so they add |
| 2. Time constant | $\tau=(10^4)(9\times10^{-15})=90$ ps | The single resistor must carry the charge for the whole load |
| 3. Initial and final values | $v_i=0$, $v_f=1.0$ V | A capacitor's voltage cannot jump; long after, current stops and $v=V_{DD}$ |
| 4. Write the curve | $v=1.0\,(1-e^{-t/90\,\text{ps}})$ V | Initial-final-$\tau$ method |
| 5. Apply the threshold | $0.5=1-e^{-t/90}$, with $t$ in ps | The receiver reacts at the crossing, not when charging is complete |
| 6. Solve | $t=90\ln2=62.4$ ps | Take $\ln$ of both sides to free $t$ |
| 7. One more input | $\Delta t=(10^4)(2\times10^{-15})\ln2=13.9$ ps | Only the load changed, by 2 fF |

**Check:** $\Omega\cdot\text{F}=\text{s}$. The delay is less than $\tau$, as it should be for a 50% threshold. With four inputs, $62.4+13.9=76.3$ ps (76.2 ps if you round only at the end).

#### Faded example

> [!question] Complete the falling transition  
> A stronger driver has $R=5\ \text{k}\Omega$. It has $C_0=4$ fF and drives $N=6$ inputs of 2 fF each. The output **falls** from 1.0 V to 0 V, and the threshold is 0.5 V.
>
> Given: $C_L=4+6(2)=16$ fF.
>
> You finish: (a) $\tau$; (b) the equation for $v(t)$; (c) the delay; (d) the extra delay per input.

> [!check]- Answer & Why  
> **(a)** $\tau=(5\times10^3)(16\times10^{-15})=80$ ps.
>
> **(b)** $v=1.0\,e^{-t/80\,\text{ps}}$ V. It starts at 1.0 V because the load was HIGH, and ends at 0 because the driver now connects the node to ground.
>
> **(c)** $0.5=e^{-t/80}$, so $t=80\ln2=55.5$ ps. Falling halfway takes the same number of time constants as rising halfway.
>
> **(d)** $(5\times10^3)(2\times10^{-15})\ln2=6.9$ ps. Halving $R$ halves the cost of each input.
>
> In a real chip, making a driver stronger also tends to enlarge its own capacitances. That slows whatever gate drives *it*, so the improvement is not free.

#### Misconception 1: "Digital signals switch instantaneously"

An instant jump would mean moving charge $Q=C_LV$ onto the node in zero time, which requires unlimited current. The resistor forbids that. The largest current here occurs at the start:

$$
i_{\max}=\frac{1.0\ \text{V}}{10\ \text{k}\Omega}=100\ \mu\text{A}
$$

The current then *shrinks* as the capacitors fill, because the voltage left across the resistor shrinks.

**The repair:** "digital" describes how we *read* the voltage (as 0 or 1). The voltage itself still changes continuously.

#### Misconception 2: "Propagation delay always equals one time constant"

One time constant is the time to cover $1-e^{-1}\approx63\%$ of the change. The delay depends on where the threshold is. For a rising signal from 0:

$$
t=\tau\ln\!\left(\frac{V_{DD}}{V_{DD}-V_{th}}\right)
$$

| $V_{th}/V_{DD}$ | 0.30 | 0.50 | 0.632 | 0.70 | 0.90 |
| --- | --- | --- | --- | --- | --- |
| $t/\tau$ | 0.36 | 0.69 | 1.00 | 1.20 | 2.30 |

> [!question] Move the threshold  
> For the worked example ($\tau=90$ ps), a receiver does not react until the rising input reaches 0.70 V. What is the crossing time? Is it shorter or longer than $\tau$, and why?

> [!check]- Answer & Why  
> $t=90\ln(1.0/0.3)=108$ ps. It is **longer** than $\tau$, because 70% lies above the 63% reached at one time constant. The circuit charges exactly as before. Only the moment at which the receiver reacts has changed.

---

### Exit Check (Production & Transfer)

Answer all four without looking back. Write your reasoning before opening each key.

> [!question] 1. Explain the cause  
> A classmate says: "The extra gate comes *after* the driver, so it cannot slow the driver down." Explain in three or four sentences why it does.

> [!check]- Answer & Why  
> The added input is a capacitor connected to the driver's own output node, in parallel with the others, so the total capacitance rises. To raise the node to the threshold voltage, more charge must now be supplied. All of it still passes through the same resistance, which limits the current at each voltage. So $\tau=RC_L$ grows and the crossing happens later.
>
> A complete answer links **added capacitance → more charge needed → same limited current → later crossing**.

> [!question] 2. Work backward from measurements  
> A different gate has a half-swing delay of 40 ps when driving 2 inputs and 64 ps when driving 5. Each input is 1.5 fF. Using the linear model, find the driver's $R$ and its fixed capacitance $C_0$.

> [!check]- Answer & Why  
> **Slope:** $(64-40)/(5-2)=8$ ps per input. The slope isolates the effect of $C_{\text{in}}$, because the fixed part cancels in the subtraction.
>
> $$
> R=\frac{8\ \text{ps}}{(1.5\ \text{fF})\ln2}\approx 7.7\ \text{k}\Omega
> $$
>
> **Intercept:** $40-2(8)=24$ ps is the delay with no inputs.
>
> $$
> C_0=\frac{24\ \text{ps}}{R\ln2}=4.5\ \text{fF}
> $$
>
> As a check, $C_0$ is three times $C_{\text{in}}$, and the intercept is three times the slope.

> [!question] 3. Redesign a slow connection  
> A gate with $R=10\ \text{k}\Omega$ and $C_0=3$ fF must reach many 2 fF inputs. A **buffer** is a gate that passes its input value on. Model each buffer as having the same $R$, $C_0$ and 2 fF input, and add the delays of successive stages.
>
> Compare **direct drive** with driving **two buffers, each feeding half the inputs**, for (a) 16 inputs and (b) 4 inputs. (c) Explain why the better choice changes.

> [!check]- Answer & Why  
> Each fF on a 10 kΩ driver costs $10\ln2\approx6.93$ ps.
>
> **(a) 16 inputs**
>
> - Direct: $C_L=3+32=35$ fF, giving 243 ps.
> - Buffered: the first stage drives 7 fF (48.5 ps). Each buffer drives $3+16=19$ fF (131.7 ps). The total is 180 ps, so **buffering is faster**.
>
> **(b) 4 inputs**
>
> - Direct: 11 fF, giving 76 ps.
> - Buffered: two stages of 7 fF each, giving 97 ps, so **direct is faster**.
>
> **(c)** Buffers split the load, but each added stage has its own delay. Splitting pays off only when the time saved on the load exceeds the cost of the extra stage. The two buffer paths run side by side, so you count only one of them.
>
> A real non-inverting buffer is usually two stages internally. The one-stage model used here is a simplification.

> [!question] 4. Judge the model  
> A gate drives one input through a 30 cm wire on a circuit board. Signals travel along it at about 15 cm per nanosecond. Someone adds up the capacitance, applies $\tau\ln2$, and gets 35 ps. Should you trust this?

> [!check]- Answer & Why  
> **No.** The signal needs $30/15=2$ ns $=2000$ ps just to travel to the far end, so it cannot arrive in 35 ps. The calculation assumed that the whole wire has one voltage at each instant. That fails when the travel time is comparable to or longer than the switching time. This wire needs wave treatment, including possible reflections.

---

### Retention Anchors

**Core primitives**

- Load: $C_L=C_0+NC_{\text{in}}$
- Time constant: $\tau=RC_L$
- Half-swing delay: $t_{1/2}=\tau\ln2\approx0.69\,\tau$
- Threshold crossing: set $v(t)=V_{th}$ and solve for $t$

**Causal edges**

```mermaid
flowchart LR
A["More connected inputs N"] --> B["More capacitance in parallel"]
B --> C["More charge to move"]
C --> E["Larger time constant RC"]
D["Driver resistance R limits current"] --> E
E --> F["Later threshold crossing"]
G["Threshold level"] --> F
F --> H["Longer gate delay"]
```

**Boundary conditions**

- $\tau\ln2$ requires a 50% threshold, a single resistor-capacitor pair and a sharp driving input.
- Delay rises *linearly* with fan-out but is not *proportional* to it, because of $C_0$.
- Transistors are only roughly linear resistors and capacitors.
- Long wires can break the model: fast ones need wave treatment, and resistive ones need $R$ and $C$ spread along their length.

**One sentence to keep:** A logic signal is a capacitor voltage on its way to a threshold, and every extra input gives the driver more to charge.
