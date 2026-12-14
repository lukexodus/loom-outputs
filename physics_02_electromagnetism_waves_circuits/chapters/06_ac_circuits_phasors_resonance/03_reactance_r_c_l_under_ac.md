## Reactance: R, C & L Under AC

### Advance Organizer

**Where this fits.** Unit 57 turned a sine wave into a rotating arrow (a *phasor*). This unit asks what each of the three basic circuit parts does when a sine voltage is applied: a resistor $R$, a capacitor $C$ and an inductor $L$. For each part we want to predict two things:

1. **How big** the current gets (the *peak* current $I_m$, its largest value in a cycle; the peak voltage is $V_m$).
2. **When** the current peaks relative to the voltage (ahead, behind, or together).

**What it solves.** Every AC circuit in the next units is built from these three behaviors, so you need to be able to rebuild them from scratch.

**Four tools you already have** (one-line refreshers):

| Tool | Refresher |
| --- | --- |
| Derivative rules (ch00.it07) | $\frac{d}{dt}\sin\omega t = \omega\cos\omega t$; the chain rule pulls out a factor $\omega$. |
| RC charging (ch03.it09) | A capacitor obeys $i = C\,dv/dt$, and its voltage cannot jump instantly. |
| Inductance (ch05.it05) | An inductor obeys $v = L\,di/dt$, and its current cannot jump instantly. |
| Phasors (ch06.it02) | A sinusoid is the shadow of a counterclockwise-rotating arrow; a part of the cycle "ahead" is a *lead*, "behind" is a *lag*. |

**Terms used here.**

- **Frequency** $f$: cycles per second, in hertz (Hz).
- **Angular frequency** $\omega = 2\pi f$, in radians per second.
- **Steady state**: the start-up transients (like the $e^{-t/\tau}$ tails from RC and RL charging) have died out. Only the wiggle at the source frequency remains.
- **Reactance** $X$: for a capacitor or inductor, the ratio $V_m / I_m$, measured in ohms. It limits the current like a resistance would but behaves differently, as you'll see.

**Default stated:** the source is always $v(t) = V_m \sin(\omega t)$, and all phases are measured on the current relative to this voltage.

---

> [!question] Entry Prediction  
> A 60 Hz source with a peak of 10 V is connected, **one at a time**, to a resistor ($100\ \Omega$), a capacitor ($26.5\ \mu\text{F}$) and an inductor ($0.265\ \text{H}$). The capacitor and inductor are chosen so each limits the peak current to about $0.1$ A, the same as the resistor.
>
> **(a)** At the instant the source voltage is at its peak ($+10$ V), is the current in each part at $+$max, $0$, or $-$max?  
> **(b)** Now raise the frequency tenfold (same 10 V peak). For each part, does the peak current get bigger, smaller, or stay the same?
>
> Commit to a guess for all six answers before opening the key.

> [!check]- Answer & Why  
> **(a)** Resistor: $+$max. Capacitor: $0$. Inductor: $0$.  
> **(b)** Resistor: same. Capacitor: about $10\times$ bigger. Inductor: about $10\times$ smaller.
>
> The resistor has no memory: current simply tracks voltage. The capacitor's current depends on how *fast* the voltage is changing, and at the voltage peak the sine is momentarily flat. The inductor's current is built up by the voltage over time, so it is also in a turning-point at that instant. Raising the frequency makes the sine change faster, which helps the capacitor (more rate) and hurts the inductor (the coil fights fast changes). If you guessed differently, you have found exactly the gap this unit fills.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): three runnable experiments

Here is a simulated sine source driving each part separately. The script computes the current from each part's own law: Ohm's law, $i = C\,dv/dt$ (by a finite-difference slope), and $v = L\,di/dt$ (by adding up $v\,dt/L$, then removing a constant offset, because in steady state the current has no DC drift).

```python
import math

f = 60.0
w = 2 * math.pi * f
Vm = 10.0
R, C, L = 100.0, 26.5e-6, 0.265
T = 1 / f
N = 4000
dt = T / N

def v(t):
    return Vm * math.sin(w * t)

times = [k * dt for k in range(N)]

i_R = [v(t) / R for t in times]
i_C = [C * (v(t + dt) - v(t - dt)) / (2 * dt) for t in times]

# Inductor: accumulate v/L step by step (trapezoid rule), then remove the constant offset
i_L = [0.0]
for k in range(1, N):
    i_L.append(i_L[-1] + (v(times[k-1]) + v(times[k])) / 2 / L * dt)
mean = sum(i_L) / N
i_L = [x - mean for x in i_L]

print("t/T    v(V)   iR(mA)  iC(mA)  iL(mA)")
for frac in (0, 0.25, 0.5, 0.75):
    k = int(frac * N)
    row = [v(times[k]), i_R[k]*1000, i_C[k]*1000, i_L[k]*1000]
    print(f"{frac:<5}", *[f"{round(x, 1) + 0.0:7.1f}" for x in row])
```

> [!question] Predict the printout  
> Using only your Entry Prediction and the fact that the source is $10\sin\omega t$, which of the four rows ($t/T = 0, 0.25, 0.5, 0.75$) should show the capacitor current at its maximum? Which row shows the inductor current at its *most negative* value?

> [!check]- Answer & Why  
> Capacitor current is maximum at $t/T = 0$; the inductor current is most negative at $t/T = 0$ as well.  
> At $t/T = 0$ the source voltage is crossing zero going upward, the steepest part of the sine, so $dv/dt$ is largest and $i_C = C\,dv/dt$ is largest. The same instant is when the inductor's current has just finished its lowest point, because the inductor's current peaks a quarter cycle after the voltage's peak (the voltage has been positive for the quarter cycle leading to $t/T=0.25$, so current has been rising from its minimum). The printout confirms this:
>
> 
>
```
t/T    v(V)   iR(mA)  iC(mA)  iL(mA)
0         0.0     0.0    99.9  -100.1
0.25     10.0   100.0     0.0     0.0
0.5       0.0     0.0   -99.9   100.1
0.75    -10.0  -100.0     0.0     0.0
```
>
> (Column spacing may differ slightly.)

#### Step 2 (Representational): read the table, then see it as arrows

Read the table by columns:

- **Resistor:** zero, max, zero, min: the same pattern as $v$. In phase.
- **Capacitor:** max, zero, min, zero: it hits max one quarter cycle *before* $v$ does. **Leads.**
- **Inductor:** min, zero, max, zero: it hits max one quarter cycle *after* $v$ does. **Lags.**

The same facts as rotating arrows (the arrows are not drawn to the same scale: volts and amps are different units, so only the *angles* compare):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 235" width="100%" role="img" aria-labelledby="ph-title" font-family="sans-serif" font-size="13">  
<title id="ph-title">(svg_diagram) Current phasor compared with the voltage phasor for a resistor, a capacitor and an inductor</title>  
<g fill="none" stroke="#999" stroke-dasharray="3 4">  
<circle cx="95" cy="110" r="70" />  
<circle cx="280" cy="110" r="70" />  
<circle cx="465" cy="110" r="70" />  
</g>  
<g font-weight="bold" fill="currentColor" text-anchor="middle">  
<text x="95" y="24">Resistor</text>  
<text x="280" y="24">Capacitor</text>  
<text x="465" y="24">Inductor</text>  
</g>  
<line x1="95" y1="110" x2="165" y2="110" stroke="`#2563eb`" stroke-width="3" marker-end="url(#aV)" />  
<line x1="95" y1="110" x2="140" y2="110" stroke="`#d97706`" stroke-width="3" marker-end="url(#aI)" />  
<line x1="280" y1="110" x2="350" y2="110" stroke="`#2563eb`" stroke-width="3" marker-end="url(#aV)" />  
<line x1="280" y1="110" x2="280" y2="42" stroke="`#d97706`" stroke-width="3" marker-end="url(#aI)" />  
<line x1="465" y1="110" x2="535" y2="110" stroke="`#2563eb`" stroke-width="3" marker-end="url(#aV)" />  
<line x1="465" y1="110" x2="465" y2="178" stroke="`#d97706`" stroke-width="3" marker-end="url(#aI)" />  
<path d="M 320 110 A 40 40 0 0 0 280 70" fill="none" stroke="#888" stroke-width="1.5" marker-end="url(#aG)" />  
<path d="M 465 150 A 40 40 0 0 0 505 110" fill="none" stroke="#888" stroke-width="1.5" marker-end="url(#aG)" />  
<g font-weight="bold">  
<text x="170" y="106" fill="`#2563eb`">V</text>  
<text x="136" y="128" fill="`#d97706`">I</text>  
<text x="355" y="106" fill="`#2563eb`">V</text>  
<text x="287" y="50" fill="`#d97706`">I</text>  
<text x="540" y="106" fill="`#2563eb`">V</text>  
<text x="472" y="184" fill="`#d97706`">I</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="95" y="205">I and V together (0°)</text>  
<text x="280" y="205">I leads V by 90°</text>  
<text x="465" y="205">I lags V by 90°</text>  
<text x="280" y="226" font-size="12">All arrows spin counterclockwise together; whichever reaches a direction first is ahead.</text>  
</g>  
</svg>

---

#### Step 3 (Worked Examples): derive each shift by differentiating

All three use $v(t) = 10\sin(\omega t)$ with $\omega = 2\pi\cdot 60 \approx 377$ rad/s.

**Worked Example 1: Resistor, $R = 100\ \Omega$.**

1. Ohm's law holds at every instant: $i = v/R$. *Why:* resistance relates voltage to current directly, with no rate or history involved.
2. Substitute: $i = \dfrac{10}{100}\sin\omega t = 0.1\sin\omega t$ A.
3. Same sine, same argument inside: **phase shift $0^\circ$**, $I_m = V_m/R = 0.1$ A.

**Worked Example 2: Capacitor, $C = 26.5\ \mu\text{F}$.**

1. Start from the capacitor's law: $i = C\,\dfrac{dv}{dt}$. *Why:* current is charge arriving per second, and a capacitor's charge is $Q = Cv$, so $i = dQ/dt = C\,dv/dt$.
2. Differentiate the source: $\dfrac{dv}{dt} = 10\omega\cos\omega t$. *Why:* the chain rule gives a factor $\omega$ because the inside is $\omega t$.
3. Multiply by $C$: $i = (\omega C\cdot 10)\cos\omega t = 0.0999\cos\omega t$ A.
4. Rewrite the cosine as a shifted sine: $\cos\theta = \sin(\theta + 90^\circ)$, so $i = I_m\sin(\omega t + 90^\circ)$. **Current leads by $90^\circ$.**
5. Read off the amplitude: $I_m = \omega C\,V_m$. Define the reactance $X_C = V_m/I_m = \dfrac{1}{\omega C}$. Numerically, $X_C = 1/(377\times 26.5\times10^{-6}) \approx 100\ \Omega$.

**Worked Example 3: Inductor, $L = 0.265$ H.**

1. Start from $v = L\,\dfrac{di}{dt}$, so $\dfrac{di}{dt} = \dfrac{v}{L} = \dfrac{10}{L}\sin\omega t$. *Why:* the current's *slope* must follow the voltage.
2. Ask: which function has a sine for its slope? Try $i = -I_m\cos\omega t$. Its slope is $+I_m\omega\sin\omega t$. *Why:* $\frac{d}{dt}(-\cos\omega t) = +\omega\sin\omega t$.
3. Match: $L I_m\omega = 10$, so $I_m = \dfrac{V_m}{\omega L}$. Define $X_L = \omega L \approx 377\times 0.265 \approx 100\ \Omega$.
4. Rewrite $-\cos\theta = \sin(\theta - 90^\circ)$, so $i = I_m\sin(\omega t - 90^\circ)$. **Current lags by $90^\circ$.**
5. **Boundary:** a constant could be added to $i$ without changing $di/dt$. We take the steady-state answer where the average current is zero, which is what a real coil with a little wire resistance settles to.

**Dimensional check:** $1\ \text{F} = 1\ \text{A·s/V}$, so $\omega C$ has units $\text{A/V} = 1/\Omega$, and $X_C$ comes out in ohms. Likewise $1\ \text{H} = 1\ \text{V·s/A}$, so $\omega L$ is in $\text{V/A} = \Omega$. Both are ohms, but only $R$ turns energy into heat; see the misconceptions below.

---

#### Step 4 (Faded Examples)

**Faded Example A: Inductor** ($L = 50$ mH, source $5\sin\omega t$ V, $f = 1000$ Hz). Step 1 is done for you: the law to use is $v = L\,di/dt$, giving $I_m = V_m/(\omega L)$ with the current lagging.

> [!question] Faded step A1  
> Compute $\omega$.

> [!check]- Answer & Why  
> $\omega = 2\pi f = 2\pi(1000) \approx 6283$ rad/s. The formula uses *angular* frequency, so the $2\pi$ must be included.

> [!question] Faded step A2  
> Compute $X_L$ and then $I_m$.

> [!check]- Answer & Why  
> $X_L = \omega L = 6283\times 0.050 \approx 314\ \Omega$, and $I_m = V_m/X_L = 5/314 \approx 0.0159$ A $\approx 15.9$ mA. Both numbers come from the same relation as the worked inductor: peak voltage divided by reactance.

> [!question] Faded step A3  
> The source period is $1/f = 1$ ms. By how many milliseconds does the current peak come after the voltage peak?

> [!check]- Answer & Why  
> $0.25$ ms. A $90^\circ$ lag is a quarter of a cycle, and a quarter of a 1 ms period is 0.25 ms. (Check: $v$ peaks at 0.25 ms; $i = -I_m\cos\omega t$ peaks when $\omega t = \pi$, i.e. at 0.5 ms.)

**Faded Example B: Capacitor** ($C = 2.0\ \mu\text{F}$, source $5\sin\omega t$ V, $f = 1000$ Hz). Only the problem is given now.

> [!question] Faded Example B (full solve)  
> Find $X_C$, $I_m$, and whether the current leads or lags. Then say what happens to $I_m$ if the frequency drops to $100$ Hz.

> [!check]- Answer & Why  
> $\omega \approx 6283$ rad/s, so $X_C = \dfrac{1}{\omega C} = \dfrac{1}{6283\times 2.0\times10^{-6}} \approx 79.6\ \Omega$. Then $I_m = 5/79.6 \approx 62.8$ mA, and the current **leads** by $90^\circ$ because it follows $C\,dv/dt \propto \cos\omega t$.  
> At 100 Hz, $\omega$ is $10\times$ smaller, so $X_C$ is $10\times$ larger ($\approx 796\ \Omega$) and $I_m \approx 6.28$ mA. Slower voltage changes move less charge per second, so less current flows.

---

### First-Principles Mechanism & Misconceptions

#### Why the phases come out this way

- **Capacitor:** current is "charge delivered per second", and the charge on a capacitor tracks its voltage. So the current follows the *rate of change* of $v$. A sine changes fastest when it crosses zero and is momentarily flat at its peak. Hence $i$ peaks at the voltage's zero-crossing, a quarter cycle early.
- **Inductor:** a coil resists changes in its current by producing its own opposing voltage (Lenz's law, from Unit 54). The applied voltage therefore only sets how fast the current *changes*. The current peaks only after the voltage has pushed positive for a quarter cycle, so it lags.
- **Resistor:** no rate and no history, so no shift.

#### Frequency limits (predict before computing)

Because $X_C = 1/(\omega C)$ and $X_L = \omega L$, using the same parts as before:

| Frequency | $X_R$ | $X_C$ | $X_L$ |
| --- | --- | --- | --- |
| 6 Hz | $100\ \Omega$ | $\approx 1000\ \Omega$ | $\approx 10\ \Omega$ |
| 60 Hz | $100\ \Omega$ | $\approx 100\ \Omega$ | $\approx 100\ \Omega$ |
| 600 Hz | $100\ \Omega$ | $\approx 10\ \Omega$ | $\approx 1000\ \Omega$ |

($R$ is just the resistance; it does not depend on frequency.)

- **$\omega\to 0$** (the DC end): $X_C\to\infty$, so the capacitor acts like a gap; $X_L\to 0$, so the inductor acts like a plain wire. This matches your DC steady-state knowledge.
- **$\omega\to\infty$**: $X_C\to 0$, so the capacitor passes current almost freely; $X_L\to\infty$, so the inductor nearly blocks it.

This reuses the initial-final method from RC charging. A very fast change looks like a sudden jump. A capacitor's voltage cannot jump, so it responds as if it were a wire; an inductor's current cannot jump, so it responds as if it were an open switch.

**Boundary conditions (when this model applies).** Ideal, linear parts; steady state only; one sine frequency at a time. Real parts add small extras: a real capacitor has a little resistance and wire inductance, and a real coil has wire resistance and stray capacitance. Those extras matter at extreme frequencies or when precision is needed.

---

#### Misconception 1: "Reactance heats like resistance"

> [!question] Predict  
> The resistor, capacitor and inductor from the Entry Prediction each have $100\ \Omega$ of "opposition" and each carry a peak current of $0.1$ A at 60 Hz. Which ones heat up? Reason about the sign of $p = v\,i$ over a cycle, using the table above, before opening the key.

> [!check]- Answer & Why (Refute)  
> **Only the resistor does.** Use the table of values:
>
> - Resistor: $v$ and $i$ always have the *same* sign, so $p = vi \ge 0$ always. Energy only flows in. Its average is $\tfrac12 V_m I_m = \tfrac12(10)(0.1) = 0.5$ W, equal to $V_{\text{rms}}^2/R = 50/100$ W.
> - Capacitor: from $t=0$ to $T/4$, $v>0$ and $i>0$, so $p>0$ (energy goes into the electric field). From $T/4$ to $T/2$, $v>0$ but $i<0$, so $p<0$ (the energy returns to the source). It averages to zero over the cycle. Formally, $p = (10\sin\theta)(0.0999\cos\theta) \approx 0.5\sin 2\theta$ W, where the trig identity $\sin\theta\cos\theta = \tfrac12\sin 2\theta$ can be checked at $45^\circ$: $0.707\times0.707 = 0.5 = \tfrac12\sin 90^\circ$. The energy absorbed in the first quarter cycle is $\tfrac12 C V_m^2 = \tfrac12(26.5\times10^{-6})(100) \approx 1.3$ mJ, the same energy returned in the next quarter.
> - Inductor: the same swap in the magnetic field: energy in as $\tfrac12 L I^2$ builds, out as it collapses; zero average.

**Repair:** *Reactance is opposition to current without any average energy loss.* Heat requires $v$ and $i$ in step (in phase). A $90^\circ$ shift makes the energy slosh back and forth, not disappear. Real capacitors and coils do warm a little, but that comes from their small leftover *resistance*, not from their reactance.

#### Misconception 2: "A capacitor blocks AC just like it blocks DC"

> [!question] Predict  
> Your 26.5 μF capacitor is connected to a 10 V *battery*, and in another test to the 60 Hz source. In which test does current keep flowing long after the start, and why? Use $i = C\,dv/dt$.

> [!check]- Answer & Why (Refute)  
> Only the AC test. With a battery, the voltage settles to a constant ($dv/dt = 0$), so $i = C\,dv/dt = 0$: the RC-charging tail $e^{-t/\tau}$ has died. With a sine source the voltage never stops changing, so $dv/dt$ is nonzero for most of every cycle and the wires carry a steady alternating current. Charge does not cross the gap between the plates; it piles on one plate and drains from the other, over and over.

**Repair:** A capacitor blocks *constant* voltage. For changing voltage it passes more current the faster the change: $X_C = 1/(\omega C)$ shrinks as $\omega$ grows, and DC is just the special case $\omega = 0$ where $X_C$ is infinite.

---

### Contrasting Cases

|  | **Resistor** | **Capacitor** | **Inductor** | **Non-example: diode** |
| --- | --- | --- | --- | --- |
| Governing law | $v = iR$ | $i = C\,dv/dt$ | $v = L\,di/dt$ | Non-ohmic: current is strongly one-directional |
| Current vs $v$ | In phase ($0^\circ$) | Leads $90^\circ$ | Lags $90^\circ$ | No single shift |
| Opposition | $R$ (no $f$ dependence) | $X_C = 1/(\omega C)$, falls with $f$ | $X_L = \omega L$, rises with $f$ | No single ratio of peaks |
| Average heating | $\tfrac12 V_m I_m$ (heats) | $0$ | $0$ | Heats, but not described by this model |
| At DC ($\omega = 0$) | Same $R$ | Gap (open) | Wire (short) | Conducts only one way |
| At very high $f$ | Same $R$ | Wire (short) | Gap (open) | — |

**What the contrast shows:**

- Three parts with the *same* $100\ \Omega$ of opposition at 60 Hz differ in two independent ways: *timing* and *heat*. Opposition in ohms alone does not tell you which part you have.
- The diode is a non-example because a sine voltage does not produce a sine current in it. "Phase shift" and "reactance" only apply when current is a sine at the same frequency (linear parts).
- Do **not** add $R$, $X_C$ and $X_L$ as plain numbers yet; because of the different timings, the next unit shows how to combine them correctly.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting only from $i = C\,dv/dt$ and $v = V_m\sin\omega t$, derive the capacitor's peak current and its timing relative to $v$. State where each step comes from.

> [!check]- Answer & Why  
> $dv/dt = V_m\omega\cos\omega t$ (chain rule gives $\omega$). So $i = \omega C V_m\cos\omega t = \omega C V_m\sin(\omega t + 90^\circ)$. The peak is $I_m = \omega C V_m = V_m/X_C$ with $X_C = 1/(\omega C)$, and the $+90^\circ$ means $i$ leads. The cosine is a quarter cycle ahead of the sine because rates of sinusoids lead by a quarter cycle.

> [!question] 2. Discrimination  
> A scope shows three unlabeled parts, all driven by the same 60 Hz source. Part X's current peaks a quarter cycle *after* the voltage peak. Part Y's current peaks exactly with the voltage. Part Z's current peaks a quarter cycle *before* the voltage peak. (a) Identify each. (b) Which one(s) heat up? (c) If the source frequency doubles with the same peak voltage, how does each one's peak current change?

> [!check]- Answer & Why  
> (a) X is the inductor (lags), Y the resistor (in phase), Z the capacitor (leads).  
> (b) Only Y; X and Z shuttle energy back and forth with zero average power.  
> (c) X's peak current halves ($X_L = \omega L$ doubles). Y's is unchanged ($R$ is independent of $f$). Z's doubles ($X_C = 1/\omega C$ halves).

> [!question] 3. Novel transfer (find $C$)  
> A capacitor draws a peak current of $30$ mA from a source with a peak of $6.0$ V at $50$ Hz. (a) What is $C$? (b) What would the peak current be at $500$ Hz?

> [!check]- Answer & Why  
> (a) $X_C = V_m/I_m = 6.0/0.030 = 200\ \Omega$. Since $X_C = 1/(\omega C)$, $C = \dfrac{1}{\omega X_C} = \dfrac{1}{2\pi(50)(200)} \approx 15.9\ \mu\text{F}$.  
> (b) Frequency is $10\times$ larger, so $X_C$ is $10\times$ smaller ($20\ \Omega$) and $I_m = 6.0/20 = 0.30$ A $= 300$ mA.

> [!question] 4. Novel transfer (find $f$)  
> A $0.20$ H coil draws a peak current of $40$ mA from a $20$ V peak sine source. What is the source frequency, and does the current lead or lag?

> [!check]- Answer & Why  
> $X_L = V_m/I_m = 20/0.040 = 500\ \Omega$. Then $\omega = X_L/L = 500/0.20 = 2500$ rad/s, so $f = \omega/2\pi \approx 398$ Hz. The inductor's current **lags** the voltage by $90^\circ$ (about a quarter of the $2.5$ ms period, i.e. $0.63$ ms).

> [!question] 5. Spiral link (RC charging and RL kick)  
> (a) A discharged $10\ \mu\text{F}$ capacitor is connected in series with $1\ \text{k}\Omega$ to a $5$ V battery. In the very first instant, what does the capacitor behave like, and what is the current? How is this the same idea as "a capacitor at very high frequency acts like a wire"? (b) Why does suddenly opening a switch in series with a coil produce a large voltage spike, and how is this the "high-frequency face" of $X_L = \omega L$?

> [!check]- Answer & Why  
> (a) A capacitor's voltage cannot jump, so right after connection its voltage is still $0$ and it acts like a wire: $i = 5/1000 = 5$ mA, set only by the resistor. Under fast AC, the voltage swings are tiny and rapid relative to the charging time, so the capacitor never has time to build up much voltage and again behaves like a wire ($X_C\to 0$).  
> (b) $v = L\,di/dt$: breaking the current in microseconds makes $di/dt$ enormous, so the coil produces a large flyback voltage, the same effect as in RL transients (ch05.it06). A fast change is, in AC language, a high $\omega$, and $X_L = \omega L$ grows exactly because the coil resists fast changes.

---

### Retention Anchors

**Lean primitives**

- Source: $v = V_m\sin\omega t$, $\omega = 2\pi f$; steady state only.
- Resistor: $i = v/R$, phase $0^\circ$, $I_m = V_m/R$.
- Capacitor: $i = C\,dv/dt \Rightarrow I_m = V_m/X_C$, $X_C = \dfrac{1}{\omega C}$, **current leads** $90^\circ$.
- Inductor: $v = L\,di/dt \Rightarrow I_m = V_m/X_L$, $X_L = \omega L$, **current lags** $90^\circ$.
- Memory aid (derive first, mnemonic second): in an inductor, voltage ($E$) leads current ($I$); in a capacitor, current leads voltage: "ELI the ICE man."

**Causal edges**

- Rate of $v$ $\to$ capacitor current $\to$ lead (steepest slope is at the zero-crossing, a quarter cycle early).
- Applied voltage $\to$ rate of change of current $\to$ inductor current builds later $\to$ lag.
- Higher $\omega$ $\to$ larger $dv/dt$ $\to$ more capacitor current; higher $\omega$ $\to$ stronger coil opposition $\to$ less inductor current.
- $\omega\to0$: capacitor open, coil a wire. $\omega\to\infty$: capacitor wire, coil open (continuity of $v_C$ and $i_L$).

**Refuted misconceptions**

- Reactance does **not** heat: with a $90^\circ$ shift, average $p = vi$ is zero; energy sloshes between source and field. Only phase-aligned (resistive) parts dissipate.
- A capacitor does **not** block AC; it blocks *constant* voltage, and passes more current the faster the voltage changes.
