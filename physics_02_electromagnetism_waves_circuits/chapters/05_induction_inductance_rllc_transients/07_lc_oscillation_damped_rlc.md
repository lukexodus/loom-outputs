## LC Oscillation & Damped RLC

### Advance Organizer

**Where this fits.** Chapter 5 gave you two energy stores, each tied to a time constant:

- A capacitor stores energy in its electric field (`U = ½CV²`).
- An inductor stores energy in its magnetic field (`U = ½LI²`).

In RC and RL circuits, a single store slides toward a final value, and the gap shrinks like $e^{-t/\tau}$. It never overshoots.

**The problem this unit solves.** What happens when both stores sit in the same loop? Neither can simply "finish". Each can hand its energy to the other.

**Quick refreshers (one sentence each):**

- *Oscillation (ch00.it13):* a quantity that obeys $x'' = -\omega^2 x$ repeats as a sinusoid with angular frequency $\omega$.
- *Discharge and energy accounting (ch03.it10):* energy leaving a capacitor must show up somewhere (heat, field, motion), and the books must balance.
- *Inductance (ch05.it05):* a coil resists changes in its current ($v = L\,di/dt$), so its current cannot jump, and it stores $\tfrac12 LI^2$ in its field.

**New vocabulary, built as we go:**

- **Natural frequency:** the rate at which a circuit "rings" when you disturb it and then leave it alone.
- **Damping:** anything that drains the swinging energy away.

---

> [!question] Entry Prediction  
> A 1 µF capacitor is charged to 10 V and then connected across a 1 mH coil. The wires and coil have **zero** resistance. Predict what the capacitor voltage does after the connection is made.  
> (a) It falls smoothly to 0 V and stays there, like an RC discharge.  
> (b) It falls to 0 V, overshoots to −10 V, and keeps swinging back and forth forever.  
> (c) It falls to 0 V, overshoots to a smaller negative value, and slowly dies out.
>
> > [!check]- Answer & Why  
> > **(b).** With no resistor, nothing converts energy to heat, so all 50 µJ stays in the loop and cycles between the capacitor's electric field and the coil's magnetic field. Choice (a) is the RC picture, which only works because the resistor drains the energy. Choice (c) needs a drain, and there isn't one here.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, a charged capacitor released into a coil

Take the circuit from the prediction, with $C = 1\ \mu\text{F}$, $L = 1\ \text{mH}$ and $V_0 = 10\ \text{V}$. The plates carry $Q_0 = CV_0 = 10\ \mu\text{C}$.

Close the switch and follow the energy:

1. **Start.** The capacitor is full and the current is zero, so all the energy is in the electric field: $\tfrac12 CV_0^2 = 50\ \mu\text{J}$.
2. **Discharge.** The capacitor's voltage pushes charge through the coil. The coil resists the change, so the current builds up gradually. It does not jump.
3. **Capacitor empty.** The voltage is now 0, so nothing pushes any more. But the current is not zero. A coil's current cannot vanish instantly, so it keeps flowing and carries charge onto the opposite plate.
4. **Recharge.** The capacitor recharges with reversed polarity until the current finally dies, at $-10$ V. Then the whole process runs backward.

#### Step 2: Representational, quarter-cycle snapshots

```mermaid
flowchart LR
  A["Capacitor full, current = 0
energy in E-field"] -->|"coil lets current build"| B["Capacitor empty, current MAXIMUM
energy in B-field"]
  B -->|"current keeps flowing, recharges C reversed"| C["Capacitor full but reversed, current = 0
energy in E-field"]
  C -->|"discharges backward through coil"| D["Capacitor empty, current MAXIMUM, reversed
energy in B-field"]
  D -->|"current recharges C to original polarity"| A
```

The same cycle with the actual numbers from Step 1:

| Moment | Capacitor charge | Capacitor voltage | Coil current | Energy in C | Energy in L |
| --- | --- | --- | --- | --- | --- |
| Start | +10 µC | +10 V | 0 | 50 µJ | 0 |
| ¼ cycle (≈ 50 µs) | 0 | 0 | max (≈ 0.316 A) | 0 | 50 µJ |
| ½ cycle (≈ 99 µs) | −10 µC | −10 V | 0 | 50 µJ | 0 |
| ¾ cycle (≈ 149 µs) | 0 | 0 | max, reversed | 0 | 50 µJ |
| Full cycle (≈ 199 µs) | +10 µC | +10 V | 0 | 50 µJ | 0 |

*Check the peak current two ways.* All 50 µJ in the coil means $\tfrac12 LI^2 = 50\ \mu\text{J}$, so $I = \sqrt{2(50\times10^{-6})/10^{-3}} \approx 0.316$ A. The second route is $I_{max} = Q_0\,\omega_0 = (10\ \mu\text{C})(31{,}623\ \text{s}^{-1}) \approx 0.316$ A. Both agree, and the $\omega_0$ here is derived below.

---

#### Step 3: Abstract, the invariant rule

Let $q$ be the charge on the plate that starts positive. Let $i$ be the current leaving that plate through the coil, so $i = -dq/dt$ (the plate loses charge as current leaves).

**Loop rule.** The capacitor voltage $q/C$ drives the coil, so $L\,\dfrac{di}{dt} = \dfrac{q}{C}$.

Substitute $i = -q'$ and you get

$$
q'' = -\frac{1}{LC}\,q.
$$

This has the same form as $x'' = -\omega^2 x$. So the charge oscillates as $q = Q_0\cos(\omega_0 t)$ with

$$
\boxed{\omega_0 = \frac{1}{\sqrt{LC}}}\qquad f_0 = \frac{\omega_0}{2\pi},\qquad T = 2\pi\sqrt{LC}.
$$

This is the **natural frequency**. Plugging in: $\omega_0 = 1/\sqrt{(10^{-3})(10^{-6})} = 31{,}623\ \text{s}^{-1}$ and $T = 198.7\ \mu\text{s}$.

*Dimensional check:* henry × farad = (V·s/A)(A·s/V) = s². ✓

The current is $i = -q' = Q_0\omega_0 \sin(\omega_0 t)$. It is the rate of the charge, so it sits a quarter cycle away from the charge (zero when $q$ is extreme, extreme when $q$ is zero).

**The mass-spring map.** If you know one, you know the other:

| Spring system | LC circuit |
| --- | --- |
| position $x$ | charge $q$ |
| velocity $v$ | current $i$ |
| mass $m$ (resists change in velocity) | inductance $L$ (resists change in current) |
| spring stiffness $k$ | $1/C$ (a small capacitor is a stiff spring) |
| spring energy $\tfrac12 kx^2$ | $q^2/2C$ |
| kinetic energy $\tfrac12 mv^2$ | $\tfrac12 Li^2$ |
| $\omega_0 = \sqrt{k/m}$ | $\omega_0 = \sqrt{(1/C)/L}$ |

---

### First-Principles Mechanism & Misconceptions

#### Why the energy trades back and forth

Define the total energy $U = \dfrac{q^2}{2C} + \tfrac12 L i^2$. Differentiate with the loop rule $L\,di/dt = q/C$ and $q' = -i$:

$$
\frac{dU}{dt} = \frac{q}{C}\,q' + L\,i\,\frac{di}{dt} = -\frac{q}{C}\,i + i\,\frac{q}{C} = 0.
$$

The capacitor's loss is exactly the coil's gain, term for term. The mechanism is a hand-off. The capacitor's voltage accelerates the current, and the coil's refusal to stop the current recharges the capacitor.

**Boundary conditions for the ideal model:**

- It assumes zero resistance and one lumped current (the loop is small enough that the same current flows everywhere at the same instant).
- It assumes no energy escapes as radiation. Real circuits do radiate a little.

#### Misconception 1: "When the capacitor is fully discharged, the current must be zero."

> [!question] Predict → Refute → Repair  
> **Predict:** At the instant $q = 0$ (and $V = 0$), what is the current in the ideal loop? Decide before you open the answer.
>
> > [!check]- Answer & Why  
> > **It is at its maximum** (0.316 A in our circuit). **Refute:** zero voltage means no *push*, not no *flow*. Current is the rate of charge flow, and the coil's current cannot change instantly (continuity of inductor current), so a current that was building cannot suddenly vanish when the capacitor empties. **Repair:** replace "empty capacitor ⇒ no current" with "empty capacitor ⇒ all energy is in the coil ⇒ current is largest." In the spring picture, this is the ball racing through the middle of its swing.

---

#### Damping by resistance

Add a resistor $R$ in the loop. The loop rule becomes $\dfrac{q}{C} = L\,\dfrac{di}{dt} + R\,i$, which gives

$$
L\,q'' + R\,q' + \frac{q}{C} = 0.
$$

Redo the energy bookkeeping with the extra $-Ri$ term and you find

$$
\frac{dU}{dt} = -R\,i^2 .
$$

Energy now drains out as heat all the time, and the more current there is, the faster it drains. In the spring picture, $R$ is the friction.

For **light** damping the swing continues but shrinks:

$$
q(t) \approx Q_0\, e^{-Rt/2L}\cos(\omega_d t),\qquad \omega_d = \sqrt{\frac{1}{LC} - \Big(\frac{R}{2L}\Big)^2}.
$$

- The amplitude shrinks with time constant $2L/R$ (the energy, which goes as amplitude squared, shrinks with time constant $L/R$).
- The ringing frequency $\omega_d$ is slightly *lower* than $\omega_0$.

I am giving these as the standard result of this equation rather than deriving them step by step. You can test them: set $R = 0$ and you recover $\omega_0$ and a constant amplitude.

The square root under $\omega_d$ is the key. If $R$ grows until $\left(\frac{R}{2L}\right)^2 \ge \frac{1}{LC}$, then **there is no real oscillation frequency left**:

$$
R \ge 2\sqrt{L/C}\quad\Rightarrow\quad\text{no oscillation.}
$$

The charge just creeps to zero without ever crossing it, like a spring in thick honey.

#### Misconception 2: "Resistance only shrinks the amplitude; the circuit always keeps oscillating."

> [!question] Predict → Refute → Repair  
> **Predict:** Keep $L = 1$ mH and $C = 1\ \mu$F. Does the circuit oscillate with $R = 100\ \Omega$? Compute $2\sqrt{L/C}$ first.
>
> > [!check]- Answer & Why  
> > $2\sqrt{L/C} = 2\sqrt{10^{-3}/10^{-6}} = 2\sqrt{1000} \approx 63.2\ \Omega$. Since $100\ \Omega > 63.2\ \Omega$, there is **no oscillation**. **Refute:** damping does two things, not one. It shrinks the amplitude *and*, if large enough, removes the swing altogether (the $\omega_d$ square root has no real value left). **Repair:** replace "resistance only shrinks the swing" with "resistance below $2\sqrt{L/C}$ gives a fading oscillation, and above it gives none."

---

### Worked Example (complete)

**Problem.** An ideal LC loop has $L = 1$ mH and $C = 1\ \mu$F, with $C$ charged to 10 V. Find $\omega_0$, $T$ and the peak current.

1. *Energy first (anchors everything):* $U = \tfrac12 CV_0^2 = \tfrac12 (10^{-6})(100) = 50\ \mu$J.
2. *Natural frequency:* $\omega_0 = 1/\sqrt{LC} = 1/\sqrt{10^{-9}} = 31{,}623$ s⁻¹. *Why:* the loop equation has the form $q'' = -\omega^2 q$, so the coefficient $1/LC$ is $\omega^2$.
3. *Period:* $T = 2\pi/\omega_0 = 198.7\ \mu$s.
4. *Peak current:* all energy is in the coil at the moment $q = 0$, so $I = \sqrt{2U/L} = \sqrt{2(50\times10^{-6})/10^{-3}} = 0.316$ A. *Why:* the capacitor is empty then, so $U_B = U_{total}$.
5. *Cross-check:* $Q_0\omega_0 = (10\times10^{-6})(31{,}623) = 0.316$ A. ✓

### Faded Example 1 (you finish it)

> [!question] Faded Example  
> Same $L = 1$ mH and the same 10 V, but now $C = 4\ \mu$F. Fill in: (a) the energy stored at the start, (b) $\omega_0$, (c) the peak current, (d) the period relative to the first circuit.
>
> > [!check]- Answer & Why  
> > (a) $U = \tfrac12(4\times10^{-6})(100) = 200\ \mu$J. (b) $\omega_0 = 1/\sqrt{(10^{-3})(4\times10^{-6})} = 1/\sqrt{4\times10^{-9}} \approx 15{,}811$ s⁻¹, which is **half** the original because $\sqrt{4} = 2$. (c) $I = \sqrt{2(200\times10^{-6})/10^{-3}} = \sqrt{0.4} \approx 0.632$ A, matching $Q_0\omega_0 = (40\ \mu\text{C})(15{,}811) = 0.632$ A. (d) $T = 2\pi/\omega_0 \approx 397\ \mu$s, **twice** as long. A bigger capacitor is a softer spring, so it swings more slowly and stores more energy.

### Faded Example 2 (damping)

> [!question] Faded Example  
> The original circuit ($L = 1$ mH, $C = 1\ \mu$F, 50 µJ start) now includes $R = 2\ \Omega$. (a) Is it underdamped (does it oscillate)? (b) What is the amplitude time constant $2L/R$? (c) How much energy is left after 1 ms?
>
> > [!check]- Answer & Why  
> > (a) $2\sqrt{L/C} = 63.2\ \Omega \gg 2\ \Omega$, so it oscillates, and $\omega_d \approx 31{,}607$ s⁻¹, barely below $\omega_0$. (b) $2L/R = 2(10^{-3})/2 = 1$ ms, so about five full swings fit in one amplitude time constant. (c) Energy decays with time constant $L/R = 0.5$ ms, so after 1 ms it is $50,e^{-2} \approx 6.8\ \mu$J. *Why the factor 2:* energy goes as amplitude squared, so it decays twice as fast as the amplitude.

---

### Run It Yourself (experiment)

This script steps the loop equations forward in tiny time steps (Euler time-stepping, ordering the updates so the energy stays accurate) and compares three resistances.

```python
import math

L, C = 1e-3, 1e-6
Q0 = 10e-6            # 10 V on 1 µF
dt = 1e-8

def run(R, t_end=1e-3):
    q, i = Q0, 0.0     # i = current through the coil
    went_negative = False
    for _ in range(int(t_end / dt)):
        i += dt * (q / C - R * i) / L   # coil: L di/dt = v_C - R*i
        q -= dt * i                     # capacitor loses charge as current leaves
        if q < 0:
            went_negative = True
    energy = q**2 / (2 * C) + 0.5 * L * i**2
    return went_negative, energy * 1e6

for R in (0.0, 2.0, 100.0):
    crossed, E = run(R)
    print(f"R={R:5.1f} ohm  charge went negative: {crossed}  energy left: {E:5.1f} uJ")
```

**What to expect:**

- $R = 0$: `True`, with about 50 µJ left (nothing drains it).
- $R = 2$: `True`, with roughly 6.8 µJ left (it matches Faded Example 2 to within a few percent).
- $R = 100$: `False`, with essentially 0 µJ left (the charge crept to zero without crossing it).

---

### Contrasting Cases

All three cases use $L = 1$ mH and $C = 1\ \mu$F, so $\omega_0 = 31{,}623$ s⁻¹ and the threshold is 63.2 Ω.

|  | **Case A: Ideal LC** | **Case B: Light damping** | **Non-example: Heavy damping** |
| --- | --- | --- | --- |
| Resistance | $R = 0$ | $R = 2\ \Omega$ | $R = 100\ \Omega$ |
| Charge behavior | cosine of constant height | cosine inside a shrinking envelope | monotonic creep to 0, no sign change |
| Frequency | $\omega_0$ exactly | $\omega_d \approx 31{,}607$ s⁻¹ (barely changed) | no oscillation frequency exists |
| Energy | stays at 50 µJ | falls like $e^{-t/(L/R)}$, $L/R = 0.5$ ms | drains away without hand-offs |
| Spring analogy | frictionless spring | spring in thin oil | spring in thick honey |
| Time constants | none (no loss) | $2L/R = 1$ ms (amplitude) | $\left(R/2L\right)^2 > 1/LC$ ⇒ no oscillation |

**What they share:** the loop rule, and a starting energy of 50 µJ. **What separates them:** whether the resistor's drain is slow or fast compared to the hand-off. In the non-example, the energy never gets a chance to swing into the coil, because heat takes it first.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In an ideal LC loop, explain in your own words why the current is at its maximum at the instant the capacitor's voltage is zero, and where the energy is at that instant.
>
> > [!check]- Answer & Why  
> > Zero capacitor voltage means no push on the charges, but the current keeps flowing because the coil resists changes in current (continuity of inductor current), so the current that was building up cannot stop immediately. All the energy is in the coil's magnetic field ($\tfrac12 LI^2 = U_{total}$), which requires the current to be at its largest. The flowing current then carries charge onto the opposite plate, which is what recharges the capacitor with reversed polarity.

> [!question] 2. Discrimination  
> Two circuits both use $L = 1$ mH and $C = 1\ \mu$F. One has $R = 10\ \Omega$ and the other $R = 100\ \Omega$. Which oscillates, and which one just creeps to zero? Show the one comparison that decides it.
>
> > [!check]- Answer & Why  
> > Compare each $R$ to $2\sqrt{L/C} = 63.2\ \Omega$. The 10 Ω circuit is below the threshold, so it oscillates (with $\omega_d = \sqrt{10^9 - 25\times10^6} \approx 31{,}225$ s⁻¹, slightly below $\omega_0$ and decaying with $2L/R = 0.2$ ms). The 100 Ω circuit is above it, so it does not oscillate. The deciding comparison is whether $(R/2L)^2$ is smaller or larger than $1/LC$.

> [!question] 3. Novel transfer (digital hardware)  
> A wire trace on a circuit board has about $L = 50$ nH and drives a gate input of about $C = 5$ pF. A sudden step in voltage makes this loop "ring". Estimate (a) the ringing frequency and (b) the series resistance above which the ringing is removed.
>
> > [!check]- Answer & Why  
> > (a) $\omega_0 = 1/\sqrt{(50\times10^{-9})(5\times10^{-12})} = 1/\sqrt{2.5\times10^{-19}} = 2\times10^{9}$ s⁻¹, so $f_0 = \omega_0/2\pi \approx 318$ MHz. (b) $2\sqrt{L/C} = 2\sqrt{10^4} = 200\ \Omega$. A series resistor of about 200 Ω or more removes the oscillation. This explains why designers add small series "damping" resistors to fast digital lines. [Inference] Treating a trace as one lumped $L$ and one lumped $C$ is a rough model that works best when the trace is short compared with the signal's wavelength, so treat these numbers as estimates.

> [!question] 4. Spiral link (ch00.it13 and ch02.it06)  
> (a) In the spring-mass map, what does doubling $L$ correspond to, and what does it do to $\omega_0$? (b) At the quarter-cycle moment in the Worked Example, the capacitor has no charge but the system still holds 50 µJ. In which field is it stored, and with which formula?
>
> > [!check]- Answer & Why  
> > (a) Doubling $L$ is like doubling the mass: the system is harder to speed up, so $\omega_0$ drops by a factor of $\sqrt{2}$ (from $\omega_0 = \sqrt{k/m}$, or equivalently $1/\sqrt{LC}$). (b) It sits in the coil's **magnetic** field, as $\tfrac12 LI^2$ (the magnetic-energy formula from ch05.it05). The capacitor's electric-field energy $\tfrac12 CV^2$ (ch02.it06) is zero at that moment because $V = 0$.

---

### Retention Anchors

**Lean primitives**

- Natural frequency of an LC loop: $\omega_0 = 1/\sqrt{LC}$, period $T = 2\pi\sqrt{LC}$.
- Total energy $U = q^2/2C + \tfrac12 Li^2$ is conserved without resistance.
- With resistance: $dU/dt = -Ri^2$.
- Light damping: amplitude $\propto e^{-Rt/2L}$, energy $\propto e^{-Rt/L}$.
- No-oscillation threshold: $R \ge 2\sqrt{L/C}$.

**Causal edges**

- Capacitor voltage pushes current → coil resists the change → current builds gradually.
- Empty capacitor, but coil current cannot stop → charge flows onward → capacitor recharges with reversed polarity.
- Resistor converts swinging energy to heat → amplitude shrinks → heavy enough, and the swing never happens.

**Refuted misconceptions**

- ✗ "Empty capacitor ⇒ zero current." ✓ Current is at its maximum when the capacitor is empty.
- ✗ "Resistance only shrinks the oscillation." ✓ Above $2\sqrt{L/C}$ resistance eliminates oscillation entirely.

**Boundary:** the ideal LC loop never decays only because it is an ideal model, with real wires, coils and radiation always draining some energy.
