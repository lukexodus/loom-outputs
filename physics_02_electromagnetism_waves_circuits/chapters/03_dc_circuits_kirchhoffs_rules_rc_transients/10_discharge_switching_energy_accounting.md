## Discharge, Switching & Energy Accounting

### Advance Organizer

**Goal.** Solve any circuit with one capacitor and one switch event. You will compute the capacitor's voltage at every moment after the switch flips, then account for where the energy went.

**What you already have (one line each):**

- *Energy in the field (ch02.it06):* a capacitor holding voltage $v$ stores $U=\tfrac12Cv^2$, accumulated by pushing charge against a growing voltage.
- *Thévenin equivalents (ch03.it08):* from a capacitor's two terminals, any network of batteries and resistors looks like one voltage $V_{th}$ in series with one resistance $R_{th}$.
- *RC charging (ch03.it09):* the capacitor's rate of change is proportional to its remaining gap from the final value, so it approaches that value as $e^{-t/\tau}$ with $\tau=RC$.

**New in this unit (three ideas):**

1. **Continuity of capacitor voltage:** it cannot jump when a switch flips.
2. **The initial-final-τ method:** a three-number recipe for any one-capacitor transient.
3. **Energy dissipated while charging:** the battery supplies twice as much energy as the capacitor keeps.

**Use this procedure when** a circuit has exactly one capacitor (or several that combine into one), resistors, ideal sources, and a switch that changes the circuit at a known instant.

**Assumptions I'm using throughout:** ideal switch (instant, no resistance), ideal batteries, ideal capacitors (no leakage), and resistors that keep a constant value.

> [!question] Entry Prediction  
> A camera flash has a $100\ \mu\text{F}$ capacitor that a 9 V battery has charged for a long time through a $10\ \text{k}\Omega$ resistor, so it holds 9 V. A switch then disconnects the battery and connects the capacitor across the flash lamp, modeled as a $10\ \Omega$ resistor.
>
> **Predict, for the instant just after the switch flips:** (a) the capacitor's voltage, (b) the current through the lamp. Then say which of the two *could* change abruptly and which could not.

> [!check]- Answer & Why  
> **(a)** 9 V, unchanged. **(b)** $9\text{ V}/10\ \Omega=0.9\ \text{A}$, which is a huge jump from the 0 A that flowed through the lamp before it was connected.
>
> The tempting wrong answer is "the voltage drops to 0 the moment the lamp connects, because the lamp is a short path." But the capacitor's voltage is set by the charge sitting on its plates, and charge can only leave through the resistor at a finite rate. The *current* can jump, because it is whatever the rest of the circuit demands (here $v/R$). The *voltage* is the capacitor's memory and moves only gradually. The sections below make this precise.

### Conceptual Why + Worked Example

#### Why the voltage cannot jump (three views of one fact)

| View | Argument |
| --- | --- |
| **Charge** | $v=Q/C$. A jump in $v$ needs a finite amount of charge to move onto or off the plates in zero time, which means infinite current. |
| **Current law** | $i=C\,\dfrac{dv}{dt}$. A jump has an infinite slope, so $i$ would be infinite. A finite battery and finite resistor can only supply $i=(\text{EMF}-v)/R$, which is finite. So $dv/dt$ is finite and $v$ is continuous. |
| **Energy** | $U=\tfrac12Cv^2$. A jump in $v$ is a jump in energy. Energy changing in zero time means infinite power $P=dU/dt$. |

**Notation.** Write $0^-$ for "the instant just before the switch flips" and $0^+$ for "the instant just after." Continuity says

$$
v_C(0^+)=v_C(0^-).
$$

**What *can* jump:** currents, and voltages across resistors ($v_R=iR$). They are recomputed from KVL and KCL with the capacitor voltage held fixed. The capacitor's voltage is the state, and everything else is bookkeeping around it.

**Where this comes from:** this is the same self-limiting pattern as ch00.it11. The rate of change is proportional to the remaining gap, so the approach is exponential and starts smoothly rather than with a jump.

#### The picture: slow in, fast out

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 230" role="img" aria-labelledby="svgt1" style="max-width:100%;height:auto">  
<title id="svgt1">(svg_diagram) Capacitor voltage versus time: slow charge with τ = 1 s, continuous at the switch moment, then a near-vertical discharge with τ = 1 ms</title>  
<line x1="40" y1="160" x2="410" y2="160" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="160" x2="40" y2="20" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="34" x2="410" y2="34" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="40,160 70,110.4 100,80.4 130,62.1 160,51.1 190,44.4 220,40.3 250,37.8 280,36.3 310,35.4 340,34.9" />  
<line x1="340" y1="34.9" x2="340" y2="160" stroke="currentColor" stroke-width="2.5" />  
<circle cx="340" cy="34.9" r="4" fill="currentColor" />  
<text x="30" y="38" font-size="11" text-anchor="end" fill="currentColor">9 V</text>  
<text x="30" y="164" font-size="11" text-anchor="end" fill="currentColor">0</text>  
<text x="40" y="176" font-size="11" text-anchor="middle" fill="currentColor">0</text>  
<text x="100" y="176" font-size="11" text-anchor="middle" fill="currentColor">1</text>  
<text x="160" y="176" font-size="11" text-anchor="middle" fill="currentColor">2</text>  
<text x="220" y="176" font-size="11" text-anchor="middle" fill="currentColor">3</text>  
<text x="280" y="176" font-size="11" text-anchor="middle" fill="currentColor">4</text>  
<text x="340" y="176" font-size="11" text-anchor="middle" fill="currentColor">5</text>  
<text x="225" y="192" font-size="11" text-anchor="middle" fill="currentColor">t (seconds)</text>  
<text x="60" y="14" font-size="11" fill="currentColor">v_C (volts)</text>  
<text x="120" y="108" font-size="11" fill="currentColor">switch at A: charging, τ = 1 s</text>  
<text x="346" y="100" font-size="11" fill="currentColor">switch at B:</text>  
<text x="346" y="114" font-size="11" fill="currentColor">τ = 1 ms</text>  
<text x="346" y="128" font-size="11" fill="currentColor">(0.06 px wide)</text>  
<text x="338" y="24" font-size="11" text-anchor="end" fill="currentColor">v(0⁻) = v(0⁺) = 9 V: no jump</text>  
<text x="225" y="214" font-size="11" text-anchor="middle" fill="currentColor">Same capacitor, same energy: only the resistor in the path changes the speed.</text>  
</svg>

The curve arrives at 9 V and the drop starts from exactly that height. The drop is only steep, not a break in the curve.

#### The method (representational → abstract)

For any single capacitor, the voltage after a switch event follows

$$
v(t)=v_f+(v_i-v_f)\,e^{-t/\tau},\qquad t\ge 0\ \text{measured from the switch flip}.
$$

It needs only three numbers.

```mermaid
flowchart TD
  A["Switch flips at t = 0"] --> B["BEFORE: capacitor acts as an open circuit<br/>(steady state, no current). Find v(0-)"]
  B --> C["Continuity: v_i = v(0+) = v(0-)"]
  C --> D["AFTER, long time: capacitor again open.<br/>Find v_f"]
  D --> E["AFTER: zero the sources (batteries become wires).<br/>R_th seen by the capacitor, tau = R_th * C"]
  E --> F["v(t) = v_f + (v_i - v_f) * e^(-t/tau)"]
  F --> G["Currents and resistor voltages:<br/>KVL / KCL with v(t) known"]
```

**Why "open circuit" in steady state:** once nothing changes, $dv/dt=0$, so $i=C\,dv/dt=0$. A capacitor carrying zero current is equivalent to a break in the wire.

#### Worked example: the camera flash, full trace

**Setup.** $C=100\ \mu\text{F}$, battery $V_s=9$ V, charging resistor $R_c=10\ \text{k}\Omega$ (switch position A), lamp $R_L=10\ \Omega$ (position B). The switch sat at A for a long time, then flips to B at $t=0$.

**Step 1: before ($0^-$).** At A, the capacitor charges toward 9 V with $\tau_c=R_cC=(10{,}000)(100\times10^{-6})=1\ \text{s}$. After a long time (many seconds) the current is essentially zero, so no voltage is dropped across $R_c$, and $v(0^-)=9$ V.

**Step 2: continuity.** $v_i=v(0^+)=9$ V. *Why:* the lamp offers a finite resistance, so charge drains at a finite rate.

**Step 3: final value.** At B there is no source, so the capacitor ends with nothing to push current: $v_f=0$.

**Step 4: time constant.** The capacitor sees only the lamp. $R_{th}=10\ \Omega$, so

$$
\tau_d=R_LC=(10)(100\times10^{-6})=1\times10^{-3}\ \text{s}=1\ \text{ms}.
$$

**Step 5: assemble.**

$$
v(t)=0+(9-0)\,e^{-t/(1\,\text{ms})}=9\,e^{-t/(1\,\text{ms})}\ \text{V}.
$$

**Step 6: everything else.** Current is $i(t)=v/R_L=0.9\,e^{-t/(1\,\text{ms})}$ A, so $i(0^+)=0.9$ A. At $t=3$ ms, $v=9e^{-3}=9(0.0498)=0.45$ V.

**Check by units:** $\Omega\cdot\text{F}=\text{s}$ ✓. **Check by limits:** at $t=0$ the formula gives 9 V ✓, and at large $t$ it gives 0 ✓.

#### Energy accounting: the discharge

Stored energy: $U=\tfrac12CV^2=\tfrac12(10^{-4})(81)=4.05\ \text{mJ}$.

The lamp dissipates power $P=v^2/R_L$, so the total is

$$
E_L=\int_0^\infty \frac{81}{10}\,e^{-2t/\tau_d}\,dt=8.1\cdot\frac{\tau_d}{2}=8.1(0.5\times10^{-3})=4.05\ \text{mJ}.
$$

All of it, and notice this works for any $R_L$ (since $\tau_d=R_LC$, the $R_L$ cancels: $E_L=\tfrac12CV^2$). The resistor only sets **how fast**: peak power is $V^2/R_L=8.1$ W for about a millisecond.

### Energy Dissipated While Charging

Now the charging half. Misconception to test: *"All the energy the battery supplies ends up in the capacitor."*

**Charging from 0 to $V_s$ through $R$** (series loop, switch closes at $t=0$): $i(t)=\dfrac{V_s}{R}e^{-t/\tau}$, $\tau=RC$.

| Account | Calculation | Flash numbers |
| --- | --- | --- |
| Battery supplies | $\displaystyle\int V_s\,i\,dt=V_s\cdot\frac{V_s}{R}\cdot\tau=CV_s^2$ | $(10^{-4})(81)=8.10$ mJ |
| Capacitor keeps | $\tfrac12CV_s^2$ | 4.05 mJ |
| Resistor dissipates | $\displaystyle\int i^2R\,dt=\frac{V_s^2}{R}\cdot\frac{\tau}{2}=\tfrac12CV_s^2$ | 4.05 mJ |

**Exactly half is lost as heat, whatever $R$ is.** Why $R$ cancels: a bigger $R$ means a smaller current ($\propto 1/R$) but a longer charge time ($\propto R$), and heat is $i^2R\,t\sim (V/R)^2\cdot R\cdot RC=V^2C$.

A cleaner way to see it: the battery moves charge $Q=CV_s$ through a full $V_s$ of EMF, giving $QV_s=CV_s^2$. The capacitor's average voltage during filling is only $V_s/2$, so it keeps $\tfrac12CV_s^2$.

#### Try it: confirm the 50 % loss numerically

```python
R, C, Vs = 10_000, 100e-6, 9.0
dt, v = 1e-3, 0.0
E_batt = E_R = 0.0
for _ in range(10_000):            # 10 s = 10 time constants
    i = (Vs - v) / R
    E_batt += Vs * i * dt
    E_R    += i * i * R * dt
    v      += i * dt / C
print(f"v={v:.3f} V  battery={E_batt*1e3:.2f} mJ  "
      f"resistor={E_R*1e3:.2f} mJ  capacitor={0.5*C*v*v*1e3:.2f} mJ")
```

Expected output: `v=9.000 V battery=8.10 mJ resistor=4.05 mJ capacitor=4.05 mJ`. Try $R=1{,}000{,}000$ with 100 times as many steps: the split stays the same.

**The flash anchor, fully assembled:** charging dissipates as much as it stores, slowly, at milliwatts. Discharging dumps all of the stored energy in about a millisecond, at watts.

### Faded Example

A $2\ \mu\text{F}$ capacitor sits in parallel with $R_2=6\ \text{k}\Omega$. Feeding that node is $R_1=3\ \text{k}\Omega$ from a switch. For a long time the switch has connected $R_1$ to a **12 V** battery. At $t=0$ it flips to a **3 V** battery. Find $v_C(t)$ and the capacitor current at $0^+$.

> [!question] Faded Example: fill in steps 3–6  
> **Step 1 (given): before.** Capacitor open, so $R_1$ and $R_2$ form a voltage divider: $v(0^-)=12\cdot\dfrac{6}{3+6}=8$ V.
>
> **Step 2 (given): continuity.** $v_i=v(0^+)=8$ V.
>
> **Step 3:** Find $v_f$ (long-time value with the 3 V battery).
>
> **Step 4:** Find $R_{th}$ seen by the capacitor (batteries become wires), then $\tau=R_{th}C$.
>
> **Step 5:** Write $v(t)$ and evaluate it at $t=4$ ms.
>
> **Step 6:** Find the capacitor current at $0^+$ using KCL at the node, then check it with $i_C=C\,dv/dt$.

> [!check]- Answer & Why  
> **Step 3.** With the capacitor open, divider again: $v_f=3\cdot\dfrac{6}{9}=2$ V.
>
> **Step 4.** With the battery replaced by a wire, $R_1$ and $R_2$ are both tied from the node to ground: $R_{th}=\dfrac{(3)(6)}{3+6}=2\ \text{k}\Omega$. So $\tau=(2000)(2\times10^{-6})=4$ ms.
>
> **Step 5.** $v(t)=2+(8-2)e^{-t/4\,\text{ms}}=2+6e^{-t/4\,\text{ms}}$ V. At $t=4$ ms: $2+6(0.368)=4.21$ V.
>
> **Step 6.** Just after the flip, $v=8$ V is fixed, so the current from the 3 V source side into the node is $(3-8)/3000=-1.667$ mA (it flows *backward*, into the weaker battery). Current leaving through $R_2$ is $8/6000=1.333$ mA. KCL: the current into the capacitor is $i_C=-1.667-1.333=-3.0$ mA (the capacitor is *discharging*). Check: $C\,dv/dt=(2\times10^{-6})\left(\dfrac{-6}{0.004}\right)=-3.0$ mA ✓.
>
> **Why this matters:** neither battery was zero, and the current in $R_1$ *reversed* at the instant of the flip. The capacitor voltage is the only thing that stayed put, and the three numbers $(v_i,v_f,\tau)$ were enough.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| **Zero resistance in the path** (ideal wire from a charged capacitor to an uncharged one) | Continuity fails in the idealization: $\tau\to0$ means the voltage would have to jump, with infinite current. | Real circuits always have some resistance (wires, internal resistance, plate resistance), so the jump becomes a very fast but continuous change. Energy shows up as heat, a spark, or radiated energy. |
| **Non-ohmic part in the path** (a flash tube, a diode, a heating filament) | $R$ is not constant, so $e^{-t/\tau}$ no longer describes the decay. | Use the method only as an estimate, or step through time with a numerical loop (Euler). |
| **Two capacitors that do not combine** | There is more than one state variable, so there is more than one time constant. | Combine capacitors by series/parallel rules first, if possible. Otherwise this unit's single-τ method does not apply. |
| **Energy from the Thévenin shortcut** | The formula $\tfrac12C(\Delta v)^2$ gives heat in the *Thévenin* resistor, not the real heat in the original network. | Use $\tfrac12C(\Delta v)^2$ only for a simple series source–$R$–$C$ loop. For the capacitor's own energy change, $\tfrac12C(v_f^2-v_i^2)$ always works. |
| **"Long time" taken literally** | Real charging stops at about $5\tau$ for most purposes, never exactly at $V_s$. | Treat $5\tau$ as "essentially done" ($e^{-5}=0.7\%$ remaining). |

**One more consequence of the energy rule.** If you step the source in $N$ equal increments instead of all at once, each step loses $\tfrac12C(V_s/N)^2$, so the total loss is $\tfrac12CV_s^2/N$. The 50 % loss is not universal: it describes a sudden single step from rest.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A flash circuit has $C=50\ \mu\text{F}$, a 12 V battery, a charging resistor $R_c=20\ \text{k}\Omega$, and a lamp $R_d=5\ \Omega$. The switch has been at the battery position for a long time and then flips to the lamp at $t=0$.
>
> (a) What are $\tau_c$ (charging) and $\tau_d$ (discharging), and what is the peak lamp current?  
> (b) How much energy did the battery supply during charging, and where did it go?  
> (c) At $t=\tau_d$, what is the capacitor voltage, and what fraction of the stored energy is *left*?

> [!check]- Answer & Why  
> **(a)** $\tau_c=(20{,}000)(50\times10^{-6})=1$ s. $\tau_d=(5)(50\times10^{-6})=250\ \mu\text{s}$. At $0^+$, $v=12$ V (continuity), so $I_{peak}=12/5=2.4$ A.
>
> **(b)** Battery supplies $CV_s^2=(50\times10^{-6})(144)=7.2$ mJ. The capacitor stores $\tfrac12CV_s^2=3.6$ mJ, and the other 3.6 mJ is heat in $R_c$. Half is lost, independent of $R_c$.
>
> **(c)** $v(\tau_d)=12e^{-1}=4.41$ V. Energy left: $\tfrac12(50\times10^{-6})(4.41)^2=0.487$ mJ, which is $13.5\%=e^{-2}$ of 3.6 mJ.
>
> **Why (c) matters:** energy goes as $v^2$, so it decays with time constant $\tau/2$, twice as fast as voltage. In one $\tau$ the voltage is still 37 % of its start, but 86 % of the energy is already gone.

> [!question] Transfer Case: a charged capacitor meets an uncharged one  
> A $100\ \mu\text{F}$ capacitor charged to 10 V is connected through a $100\ \Omega$ resistor to an uncharged $100\ \mu\text{F}$ capacitor. (Hint: what single capacitance does the resistor see?)
>
> (a) What are the final voltage on each capacitor, and the time constant?  
> (b) Write $v_1(t)$ for the first capacitor.  
> (c) How much energy is lost as heat, and what would change if $R=1\ \Omega$? If $R\to0$?

> [!check]- Answer & Why  
> **(a)** Charge is conserved: $Q=C_1(10)=1$ mC is shared across $200\ \mu\text{F}$ in parallel at the end, so each ends at **5 V**. As seen by $R$, the two capacitors are in series: $C_{eq}=50\ \mu\text{F}$, so $\tau=RC_{eq}=(100)(50\times10^{-6})=5$ ms.
>
> **(b)** $v_1$ starts at 10 V (continuity), ends at 5 V, so $v_1(t)=5+5e^{-t/5\,\text{ms}}$ V.
>
> **(c)** Initial energy $\tfrac12(10^{-4})(100)=5$ mJ. Final energy $2\cdot\tfrac12(10^{-4})(25)=2.5$ mJ. So **2.5 mJ is lost as heat**, which equals $\tfrac12C_{eq}(\Delta v)^2=\tfrac12(50\times10^{-6})(100)$. With $R=1\ \Omega$ the same 2.5 mJ is lost, just in $\tau=50\ \mu\text{s}$. With $R\to0$, the model would need $v_1$ to jump from 10 V to 5 V instantly with infinite current: that is the boundary where continuity fails. In a real circuit, stray resistance and inductance of the wires make the change fast but finite, and the 2.5 mJ shows up as heat, sparks, and radiation.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A switch changes the circuit | Find $v(0^-)$ from the *old* circuit, then carry it unchanged into the new circuit. |
| "Long time" before or after | Treat the capacitor as an open circuit and solve for node voltages. |
| Need $\tau$ | Zero the sources, find $R_{th}$ seen by the capacitor, then $\tau=R_{th}C$. |
| Need any current or resistor voltage | Use KVL/KCL with $v_C(t)$ known; do not use the formula for $v_C$. |

**Invariants**

- $v_C$ is continuous at the switch; currents and resistor voltages may jump.
- $v(t)=v_f+(v_i-v_f)e^{-t/\tau}$ always, with $t$ measured from the flip.
- Charging from rest through any $R$: battery supplies $CV_s^2$, capacitor keeps half.
- Discharging through any $R$ dissipates $\tfrac12CV^2$; $R$ only sets the time.

**Common error traps**

1. Setting $v(0^+)=0$ after "connecting a discharge resistor." The voltage stays until the charge drains.
2. Using $\tau=RC$ with the *original* resistor after the switch changes. Recompute $R_{th}$ for the *new* circuit.
3. Saying "the battery's energy ends up in the capacitor." In a series charge, half becomes heat, regardless of $R$.
4. Using $\tfrac12C(\Delta v)^2$ on a circuit that has been reduced by Thévenin: it counts only the Thévenin resistor's heat.

**Next unit** applies the same recipe to timing in digital circuits.
