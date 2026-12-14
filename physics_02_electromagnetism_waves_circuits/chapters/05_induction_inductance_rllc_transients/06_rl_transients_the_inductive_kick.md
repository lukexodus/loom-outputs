## RL Transients & the Inductive Kick

### Advance Organizer

**Goal.** Given a coil (an *inductor*) in a circuit where a switch changes state, predict the coil's current at every moment afterward. Also predict the voltage "kick" the switching event creates, and choose a path that keeps the kick safe.

**Prerequisites, one line each:**

- **ch00.it11:** a quantity that closes the gap to a target at a rate proportional to the remaining gap follows $x(t)=x_f+(x_0-x_f)e^{-t/\tau}$.
- **ch03.it10:** a capacitor's voltage cannot jump, and the energy it releases ends up as heat in resistors.
- **ch05.it05:** a coil obeys $v = L\,di/dt$ and stores energy $\tfrac12 LI^2$.

**New terms.** A *transient* is the short stretch of time while a circuit moves from one steady state to another. *Steady state* means nothing is changing anymore, so $di/dt=0$. A real coil is a long copper wire, so it carries a *winding resistance* $R_c = \rho L_{\text{wire}}/A$ (the ch03.it02 formula) in series with its inductance $L$.

**When this applies.** One inductor, a switch event at $t=0$, and constant $L$ and $R$. The after-event circuit must reduce to one loop resistance around the inductor.

**Circuit under study** (an electromagnet coil, $L=0.30$ H, $R_c=6\ \Omega$, on a 12 V supply):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 275" width="100%" style="max-width:440px" role="img" aria-label="(svg_diagram) Coil with a parallel path and a low-side switch" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Coil with a parallel path and a low-side switch</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<line x1="30" y1="35" x2="320" y2="35" />  
<line x1="110" y1="35" x2="110" y2="65" />  
<rect x="85" y="65" width="50" height="40" />  
<line x1="110" y1="105" x2="110" y2="115" />  
<rect x="85" y="115" width="50" height="40" />  
<line x1="110" y1="155" x2="110" y2="195" />  
<line x1="290" y1="35" x2="290" y2="80" />  
<rect x="255" y="80" width="70" height="60" />  
<line x1="290" y1="140" x2="290" y2="195" />  
<line x1="110" y1="195" x2="290" y2="195" />  
<line x1="200" y1="195" x2="200" y2="215" />  
<line x1="200" y1="215" x2="222" y2="236" />  
<line x1="200" y1="242" x2="200" y2="252" />  
<line x1="185" y1="252" x2="215" y2="252" />  
<line x1="192" y1="258" x2="208" y2="258" />  
</g>  
<circle cx="200" cy="195" r="3" fill="currentColor" />  
<g fill="currentColor">  
<text x="30" y="26">+12 V rail</text>  
<text x="110" y="90" text-anchor="middle">L</text>  
<text x="110" y="140" text-anchor="middle">R_c</text>  
<text x="290" y="106" text-anchor="middle">R_d</text>  
<text x="290" y="124" text-anchor="middle">or diode</text>  
<text x="212" y="186">node A</text>  
<text x="232" y="232">switch</text>  
<text x="225" y="270">0 V</text>  
</g>  
</svg>

The switch sits on the low side. Node A is the point whose voltage the switch must withstand. The coil branch is $L$ in series with $R_c$, and a protective path ($R_d$ or a diode) is wired across the coil.

> [!question] Entry Prediction  
> The coil has been on for a long time. The switch is closed, the coil carries steady current, and $R_d = 100\ \Omega$ sits across it. Now the switch opens at $t=0$. Predict two things:
>
> 1. The coil's current a microsecond after opening. Is it about 0, or about its old value?
> 2. The voltage across the 100 Ω resistor a microsecond later. Is it smaller or larger than the 12 V supply?

> [!check]- Answer & Why  
> The current is still about 2 A, and the 100 Ω resistor sees about **200 V**, far above the 12 V supply. The common guess is "switch open means current stops, so the voltages stay small." It fails because the coil holds energy $\tfrac12 LI^2$. Removing that energy in zero time would need infinite power. So the coil's current persists, and the circuit must push it through whatever path exists. A big resistance in that path produces a big voltage, $v = iR$.

### Conceptual Why + Worked Example

**Concrete first.** Unplug a heavy appliance and you sometimes see a blue spark at the prongs. That is a coil refusing to stop its current. The coil's current is its stored magnetic energy in motion, and it cannot vanish instantly.

**Why the current is continuous.** From $v = L\,di/dt$, suppose the current dropped from 2 A to 0 in a tiny time $\Delta t$. Then $v = L\cdot(2/\Delta t)$ grows without bound as $\Delta t \to 0$. No real source supplies that, so the current changes smoothly. This is the **continuity of inductor current**, the twin of ch03.it10's continuity of capacitor voltage:

|  | Capacitor | Inductor |
| --- | --- | --- |
| Cannot jump | voltage | **current** |
| May jump | current | voltage |
| Just after a switch event, if it held nothing before | acts like a wire | acts like an open gap |
| After a very long time | acts like a gap | acts like a wire |
| Time constant | $RC$ | $L/R$ |

**Why $\tau = L/R$.** Close the switch and apply the loop rule: $12 - iR_c - L\,\tfrac{di}{dt}=0$. Rearranging gives $\tfrac{di}{dt}=\tfrac{R_c}{L}(I_\infty - i)$ with $I_\infty = 12/R_c$. This is "rate proportional to the remaining gap," so the time constant is $\tau = L/R_c$. Dimensional check: henry = V·s/A and ohm = V/A, so H/Ω = s. ✓

**Worked example, with a reason at each step.**

*Part A: energizing (switch closes at $t=0$).*

1. At $t=0^+$ the current is 0 (continuity), so no voltage drops across $R_c$ and the full 12 V falls across $L$. Therefore $di/dt = 12/0.30 = 40$ A/s.
2. At long times the current stops changing, so $v_L=0$ and $I_\infty = 12/6 = 2$ A.
3. $\tau = L/R_c = 0.30/6 = 0.050$ s.
4. $i(t)=2\left(1-e^{-t/0.05}\right)$. At $t=\tau$ this gives 1.26 A, and by $5\tau = 250$ ms it gives 1.99 A, which counts as "fully on."

*Part B: opening (reset the clock; the switch opens at $t=0$).*

1. **Initial.** Continuity gives $i(0^+) = 2$ A. The source is cut off, so this current has only one route: down through the coil, then up through $R_d$.
2. **Voltage kick.** $R_d$ carries 2 A, so $v_{R_d} = 2\times100 = 200$ V. The coil's terminal voltage has reversed polarity, because its bottom end is now higher than its top. Node A sits at $12 + 200 = 212$ V, and that is what the switch contacts must withstand.
3. **Final.** No source remains, so $i(\infty)=0$.
4. **Time constant.** The loop resistance is $R_c+R_d = 106\ \Omega$, so $\tau = 0.30/106 = 2.83$ ms.
5. **Result.** $i(t)=2e^{-t/2.83\text{ ms}}$.

| $t$ | 0 | $\tau$ | $2\tau$ | $3\tau$ |
| --- | --- | --- | --- | --- |
| time (ms) | 0 | 2.83 | 5.66 | 8.49 |
| $i$ (A) | 2 | 0.736 | 0.271 | 0.0996 |
| $v_{R_d}$ (V) | 200 | 73.6 | 27.1 | 9.96 |

6. **Energy check** (the ch03.it10 habit). Stored energy is $\tfrac12(0.30)(2)^2 = 0.60$ J. Heat splits in proportion to resistance, so $R_d$ gets $\tfrac{100}{106}\times0.60 = 0.566$ J and $R_c$ gets 0.034 J. ✓

**Refuting the second misconception.** Compare the two time constants. Energizing gave $\tau = 50$ ms with $R=6\ \Omega$. Opening gave $\tau = 2.83$ ms with $R=106\ \Omega$. **More resistance made the circuit faster, not slower.** The reason is that $di/dt = v/L$, and for a given current a bigger resistor produces a bigger voltage across the coil, which drains it faster. (An RC circuit behaves oppositely because there the resistor limits the current *into* the capacitor.)

**Check by simulation** (Euler time-stepping, from the established toolkit):

```python
L, Rc, Rd = 0.30, 6.0, 100.0     # henry, ohm, ohm
tau = L / (Rc + Rd)              # time constant after opening
i, t, dt = 2.0, 0.0, 1e-5        # continuity: current starts at 2 A
while t < 3 * tau:
    i += -(Rc + Rd) * i / L * dt # L di/dt = -(Rc+Rd) i
    t += dt
print(round(tau * 1000, 2), "ms;", round(i, 3), "A;", Rd * 2.0, "V")
```

Expected output: `2.83 ms; 0.099 A; 200.0 V`. The exact value $2e^{-3}=0.0996$ A agrees.

### Faded Example

Same coil ($L=0.30$ H, $R_c=6\ \Omega$, $I_0=2$ A steady). Replace $R_d$ with a **diode**. A diode is a one-way valve for current: it conducts in its arrow direction and blocks the other way. It is wired so that it blocks while the coil is energized and conducts once the coil's voltage reverses. Treat it as an ideal 0 V short while conducting.

**Step 1 (given).** $i(0^+) = 2$ A, because inductor current is continuous.

> [!question] Fill in steps 2–5  
> 2. What is the coil's terminal voltage while the diode conducts, and what voltage does node A (the switch) see?  
> 3. What is the loop resistance, and what is $\tau$?  
> 4. How long until the current falls to 0.5 A?  
> 5. How much of the 0.60 J ends up as heat in $R_c$?

> [!check]- Answer & Why  
> 2. The coil's terminal voltage is **≈ 0 V** (a real silicon diode drops about 0.7 V). Node A sits at only **≈ 12 V**, so the dangerous spike is gone. The 2 A flows through a near-zero-resistance path, and $v = iR_{\text{path}} \approx 0$.  
> 3. The loop is just $R_c$, so $R = 6\ \Omega$ and $\tau = 0.30/6 = 50$ ms.  
> 4. Solve $2e^{-t/\tau}=0.5$. Then $t = \tau\ln 4 = 50\times1.386 \approx 69$ ms.  
> 5. **All 0.60 J** goes to $R_c$, since nothing else dissipates energy.
>
> The lesson is that this safe low-resistance path is also the slow one: 50 ms versus 2.83 ms. Protection costs release speed, which is the misconception from the other direction.

### Boundary Conditions & Failure Modes

| Situation | Model says | What really happens |
| --- | --- | --- |
| **No path at all** (ideal switch) | $R_d\to\infty$, so the spike is unbounded and $\tau\to0$ | The contact gap's voltage rises until air breaks down (hundreds to thousands of volts for small gaps) and an *arc* carries the current, eroding the contacts. A transistor as the switch is destroyed once its voltage rating is exceeded. |
| **Diode forward drop ≈ 0.7 V** | ideal diode: 0 V | $L\,di/dt = -(iR_c+0.7)$, so the current reaches zero in about 145 ms, not asymptotically. |
| **Diode wired backwards** | no effect | It conducts while the coil is *energized*, shorting the supply through the diode. |
| **Iron-core coil near saturation** | constant $L$ | $L$ drops at high current, so the exponential is only approximate. |
| **Very fast times (microseconds)** | resistors and $L$ only | The coil's tiny stray capacitance matters. This unit does not model it. |

The procedure fails whenever the after-event circuit is not a single loop of resistance around $L$. In that case, reduce it first with Thévenin or series/parallel methods.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A lifting electromagnet has $L = 4.0$ H and $R_c = 20\ \Omega$, and is on a 100 V supply (low-side switch) until steady. At $t=0$ the switch opens. A 50 Ω resistor is permanently wired across the coil.  
> (a) What is the coil current just after opening?  
> (b) What voltage appears across the 50 Ω resistor, and what voltage across the switch contacts?  
> (c) What is the decay time constant, and how does it compare with the energizing time constant?  
> (d) How many joules are stored, and how many end up in the 50 Ω resistor?

> [!check]- Answer & Why  
> (a) Before opening, the steady current is $100/20 = 5$ A. By continuity, $i(0^+) = 5$ A.  
> (b) $v_{R_d} = 5\times50 = 250$ V, and the switch sees $100+250 = 350$ V. The coil's current is forced through the resistor, and the voltage sums on top of the supply because of the low-side placement.  
> (c) $\tau = 4.0/(20+50) = 57$ ms. The energizing constant was $4.0/20 = 200$ ms. The decay is **faster** because the loop resistance is larger.  
> (d) $U = \tfrac12(4.0)(25) = 50$ J. The 50 Ω resistor gets $\tfrac{50}{70}\times50 = 35.7$ J, and the rest, 14.3 J, goes to $R_c$.

> [!question] Transfer: relay driver  
> A transistor switches a relay coil ($L=0.20$ H, $R_c=100\ \Omega$) from a 5 V supply, with a diode across the coil, as in the diagram. An engineer adds a 400 Ω resistor in series with the (ideal) diode to make the relay release faster. Predict (a) $\tau$ with and without the extra resistor, and (b) the peak voltage the transistor must withstand in each case.

> [!check]- Answer & Why  
> The coil current is $I_0 = 5/100 = 50$ mA.  
> **Without the resistor:** $\tau = 0.20/100 = 2$ ms. The transistor sees about 5 V (≈ 5.7 V with a real diode), because the path's resistance is near zero.  
> **With the resistor:** $\tau = 0.20/(100+400) = 0.4$ ms, five times faster. The 50 mA flows through 400 Ω, giving 20 V across it, so the transistor sees $5+20 = 25$ V.  
> This is the trade-off in one example. The resistor speeds release (the second misconception again) but raises the voltage the switch must tolerate. Choose $R_s$ so that $V_{\text{supply}} + I_0R_s$ stays below the transistor's voltage rating.

### Retention Anchors

**Decision triggers.**

- A switch changes state with a coil in the loop → use **initial / final / τ**.
- The inductor's current at $0^+$ equals its current at $0^-$. Everything else may jump.
- Need the time constant → $\tau = L/R_{\text{loop around the coil}}$.

**Invariants.**

- Stored energy $\tfrac12 LI^2$ ends up as heat in the loop's resistors, split in proportion to their resistances.
- Kick voltage ≈ $I_0 \times R_{\text{path}}$. A switch on the low side sees the supply voltage plus the kick.

**Error traps.**

- "Open switch means zero current" → wrong. The coil's current continues through whatever path exists.
- "More resistance means slower" → wrong for RL. Bigger $R$ gives faster change and a bigger kick.
- A diode oriented the wrong way shorts the supply.
- An ideal switch with no path is an invalid model. A real one arcs.

**Next Steps**

- ch05.it07 adds a capacitor to the coil circuit. Re-check the continuity table above first, since both a capacitor's voltage and a coil's current will matter at once.
