## Faraday's Law: Change Makes EMF

### Advance Organizer

**Where this fits.** So far you have met two separate ideas:

- **Magnetic flux** $\Phi$ (Chapter 4): the amount of magnetic field passing through a loop's area, field times aligned area.
- **EMF** (Chapter 3): the energy a source gives to each unit of charge, measured in volts. A battery is the example you know.

Until now, an EMF always came from a battery, a chemical source. This unit shows that **a changing magnetic flux through a loop of wire is also an EMF source**, with no battery and no contact with anything.

**Problem it solves.** It explains how a wire loop can drive current with nothing but a magnet and motion. That one fact underlies generators, transformers, wireless chargers, and guitar pickups.

**Quick refreshers (one line each):**

- *Derivative:* the slope of a graph, meaning how fast a quantity changes per unit time.
- *EMF:* energy per unit charge that a source supplies, in volts.
- *Flux:* for a flat loop in a uniform field, $\Phi = B\,A\cos\theta$, where $\theta$ is the angle between the field and the loop's area vector (the arrow perpendicular to the loop). Its unit is the weber: $1\ \text{Wb} = 1\ \text{T·m}^2$.

> [!question] Entry Prediction  
> A coil of wire is connected to a very sensitive current meter. There is no battery. You do three things in order:  
> (a) push a bar magnet quickly into the coil,  
> (b) hold it motionless inside the coil,  
> (c) pull it out.
>
> For each step, predict what the needle does. Commit before reading on.

> [!check]- Answer & Why  
> (a) The needle deflects while the magnet is moving in. (b) The needle sits at zero, even though the magnet is still there and its field passes through the coil. (c) The needle deflects again, in the opposite direction from (a). The flux through the coil is changing during (a) and (c) and constant during (b). The EMF tracks the *changing*, not the presence of flux. Which way the needle swings is the job of the next unit.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: the magnet and the coil

Your coil has $N = 100$ turns and is wired to a meter. Each turn catches the magnet's field. Push the magnet in, and the flux through each turn grows from $0$ to $2.0\times10^{-4}$ Wb. Hold it still, and the flux stays at $2.0\times10^{-4}$ Wb. Pull it out, and the flux falls back to $0$.

Here are the three stages as a timeline:

| Stage | Time interval | Flux per turn $\Phi$ | What the meter shows |
| --- | --- | --- | --- |
| Push in | 0 → 0.50 s | $0 \to 2.0\times10^{-4}$ Wb | deflection |
| Hold still | 0.50 → 1.50 s | stays $2.0\times10^{-4}$ Wb | zero |
| Pull out | 1.50 → 1.75 s | $2.0\times10^{-4} \to 0$ Wb | bigger deflection, opposite way |

Notice the pull-out stage is faster (0.25 s instead of 0.50 s) and the needle kicks harder. The *speed* of the flux change matters, not only its total size.

#### 2. Representational: turn a flux graph into an EMF graph

The top graph shows $\Phi$ versus time for one turn. The bottom graph shows the EMF for the whole 100-turn coil, which we compute below as slope times $N$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" role="img" font-family="sans-serif" font-size="11">  
<title>Flux-time graph above EMF-time graph for the coil (svg_diagram)</title>  
<text x="60" y="14" font-weight="bold" fill="currentColor">Flux per turn Φ (units: 10⁻⁴ Wb)</text>  
<line x1="60" y1="120" x2="480" y2="120" stroke="currentColor" />  
<line x1="60" y1="20" x2="60" y2="120" stroke="currentColor" />  
<polyline points="60,120 174,30 403,30 460,120" fill="none" stroke="`#2a7ab8`" stroke-width="2.5" />  
<text x="30" y="34" fill="currentColor">2.0</text>  
<text x="40" y="124" fill="currentColor">0</text>  
<text x="100" y="62" fill="currentColor">rising: slope &gt; 0</text>  
<text x="230" y="22" fill="currentColor">flat: slope = 0</text>  
<text x="412" y="80" fill="currentColor">falling</text>  
<text x="486" y="124" fill="currentColor">t (s)</text>  
<text x="60" y="156" font-weight="bold" fill="currentColor">EMF of the 100-turn coil (mV)</text>  
<line x1="60" y1="215" x2="480" y2="215" stroke="currentColor" />  
<line x1="60" y1="165" x2="60" y2="285" stroke="currentColor" />  
<line x1="60" y1="185" x2="174" y2="185" stroke="`#c0392b`" stroke-width="2.5" />  
<line x1="174" y1="215" x2="403" y2="215" stroke="`#c0392b`" stroke-width="2.5" />  
<line x1="403" y1="275" x2="460" y2="275" stroke="`#c0392b`" stroke-width="2.5" />  
<line x1="174" y1="30" x2="174" y2="215" stroke="currentColor" stroke-dasharray="3,3" opacity="0.5" />  
<line x1="403" y1="30" x2="403" y2="275" stroke="currentColor" stroke-dasharray="3,3" opacity="0.5" />  
<text x="20" y="189" fill="currentColor">+40</text>  
<text x="38" y="219" fill="currentColor">0</text>  
<text x="20" y="279" fill="currentColor">−80</text>  
<text x="60" y="298" fill="currentColor">0</text>  
<text x="165" y="298" fill="currentColor">0.5</text>  
<text x="395" y="298" fill="currentColor">1.5</text>  
<text x="452" y="298" fill="currentColor">1.75</text>  
<text x="486" y="298" fill="currentColor">t (s)</text>  
</svg>

Each stretch of the EMF graph is the slope of the flux graph in that stretch, multiplied by $N$. A steep slope gives a tall step, a flat stretch gives zero, and a negative slope gives a step below zero.

#### 3. Abstract: the invariant rule

Define **flux linkage** as $N\Phi$. It is the total flux counted once per turn. The EMF's size is the rate at which flux linkage changes:

$$
|\mathcal{E}| = N\left|\frac{d\Phi}{dt}\right|
$$

Here $N$ is the number of turns. Why multiply by $N$? Each turn sees the same $\Phi$, so each turn contributes the same EMF, and turns wired in series add their EMFs, just like $N$ batteries stacked end to end (series sources add).

The units check out: $1\ \text{Wb/s} = 1\ \text{T·m}^2/\text{s} = 1\ \text{V}$.

**What can change the flux?** Since $\Phi = B\,A\cos\theta$, flux changes if any of three things changes:

- the field strength $B$,
- the loop's area $A$,
- the angle $\theta$ between the field and the loop's area vector.

If only $B$ changes (a loop at fixed area and orientation), then $d\Phi/dt = A\cos\theta\,(dB/dt)$. The other two cases work the same way.

**Direction.** This unit gives only the *size* of the EMF. Which way the current flows is the next unit's question (Lenz's law). When the EMF graph goes below zero, read that as "the slope is negative, so the effect reverses," and nothing more.

---

### Worked Example: from graph to current

Using the coil above ($N=100$), find the EMF and meter current during the push-in stage if the meter's total circuit resistance is $R = 20\ \Omega$.

**Step 1: find the flux change.** $\Delta\Phi = 2.0\times10^{-4} - 0 = 2.0\times10^{-4}$ Wb per turn. *Why:* the law needs flux change, so start with the change.

**Step 2: find the rate.** $\dfrac{\Delta\Phi}{\Delta t} = \dfrac{2.0\times10^{-4}}{0.50} = 4.0\times10^{-4}$ Wb/s. *Why:* the flux rises in a straight line (constant slope), so average rate equals instantaneous rate.

**Step 3: multiply by $N$.** $|\mathcal{E}| = 100 \times 4.0\times10^{-4} = 0.040$ V $= 40$ mV. *Why:* 100 turns in series, each contributing equally.

**Step 4: get the current.** $I = \mathcal{E}/R = 0.040/20 = 2.0\times10^{-3}$ A $= 2.0$ mA. *Why:* once there is an EMF in a closed loop, Ohm's law applies as it did with a battery.

**Step 5: sanity-check the other stages.** Hold-still: slope $=0$, so $\mathcal{E}=0$. Pull-out: slope magnitude is $2.0\times10^{-4}/0.25 = 8.0\times10^{-4}$ Wb/s, so $|\mathcal{E}| = 80$ mV, twice the push-in value because the change took half the time. This matches the graph.

> [!question] Faded Example 1: squeeze a loop  
> A flexible loop of $N = 50$ turns sits in a steady, uniform field $B = 0.40$ T perpendicular to the loop ($\theta = 0$). You squeeze it so its area shrinks steadily from $0.020\ \text{m}^2$ to $0.005\ \text{m}^2$ in $0.10$ s. Find $|\mathcal{E}|$.  
> *Do these steps:* (1) initial and final $\Phi$; (2) $\Delta\Phi/\Delta t$; (3) multiply by $N$.

> [!check]- Answer & Why  
> (1) $\Phi_i = 0.40\times0.020 = 8.0\times10^{-3}$ Wb; $\Phi_f = 0.40\times0.005 = 2.0\times10^{-3}$ Wb. (2) $|\Delta\Phi|/\Delta t = 6.0\times10^{-3}/0.10 = 0.060$ Wb/s. (3) $|\mathcal{E}| = 50\times0.060 = 3.0$ V. The field never changed, yet there is an EMF, because the *area* changed. Flux is a product, and a change in any factor is a change in flux.

> [!question] Faded Example 2: tilt a coil  
> A coil with $N = 20$ turns and area $0.010\ \text{m}^2$ is face-on to a steady $0.50$ T field ($\theta = 0$). You tilt it so it ends edge-on ($\theta = 90^\circ$) in $0.050$ s. Find the *average* EMF magnitude over this interval.

> [!check]- Answer & Why  
> Initial $\Phi = 0.50\times0.010\times\cos0^\circ = 5.0\times10^{-3}$ Wb. Final $\Phi = 0.50\times0.010\times\cos90^\circ = 0$. Average rate $= 5.0\times10^{-3}/0.050 = 0.10$ Wb/s. $|\mathcal{E}|_{\text{avg}} = 20\times0.10 = 2.0$ V. This is an *average*: $\cos\theta$ is not a straight line in time, so the instantaneous EMF varies during the tilt (the slope of a curve changes from moment to moment).

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** Changing $B$, $A$, or $\theta$ changes $\Phi$. The *rate* of change $d\Phi/dt$ sets the EMF. The EMF, divided by the circuit's resistance, sets the current.

```mermaid
graph LR
  B["B changes"] --> PHI["Flux Φ = B·A·cosθ changes"]
  A["A changes"] --> PHI
  TH["θ changes"] --> PHI
  PHI --> RATE["Rate dΦ/dt (slope of Φ-t graph)"]
  RATE --> EMF["|EMF| = N × |dΦ/dt|"]
  EMF --> I["Current I = EMF / R (if circuit is closed)"]
  STEADY["Φ steady: slope = 0"] -.-> NOEMF["EMF = 0, no current"]
```

**Why "rate" and not "size"?** EMF is energy given per unit charge. Experiments (Faraday's) show that the energy delivered is tied to how fast the flux through the loop changes. [Inference] A steady flux, however large, supplies nothing to push charges along the wire. The field-level reason for *what exactly* pushes the charges comes later in the course. Here, treat Faraday's law as the experimentally tested rule it is.

**Boundary conditions (when the model applies and when it needs care):**

- $\Phi = BA\cos\theta$ assumes a uniform field over a flat loop. Otherwise add up flux patch by patch.
- The formula gives instantaneous EMF from the slope at that moment. Dividing $\Delta\Phi$ by $\Delta t$ gives only the *average* over the interval.
- If the circuit is open (no complete path), the EMF still exists but no current flows.
- *Sliding-contact circuits need care.* When part of a circuit slides, the loop's enclosed area changes, so you must decide exactly which closed path the current takes before computing flux. A wrong loop gives a wrong $\Phi$. This unit sticks to coils whose loop is clearly defined.

#### Misconception 1: "A strong steady field through a coil induces current"

> [!question] Predict  
> A powerful magnet sits motionless in a 100-turn coil, producing $B=1.0$ T through an area of $1.0\times10^{-3}\ \text{m}^2$. Meanwhile, a weak magnet's flux through the same coil changes by $1.0\times10^{-5}$ Wb in $0.010$ s. Which coil setup gives the larger EMF?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** Strong magnet: $\Phi = 1.0\times1.0\times10^{-3} = 1.0\times10^{-3}$ Wb, constant, so $d\Phi/dt = 0$ and $\mathcal{E}=0$. Weak magnet: rate $= 1.0\times10^{-5}/0.010 = 1.0\times10^{-3}$ Wb/s, so $|\mathcal{E}| = 100\times1.0\times10^{-3} = 0.10$ V. The weak but changing flux wins. **Repair:** the rule is "EMF follows the *rate* of flux change," so replace "big flux" with "fast-changing flux."

#### Misconception 2: "Induction happens only when a magnet moves"

> [!question] Predict  
> A fixed coil ($N=50$, area $2.0\times10^{-3}\ \text{m}^2$, field perpendicular) sits next to an *electromagnet* that nobody touches. You ramp the electromagnet's current so the field through the coil rises steadily from $0$ to $0.20$ T in $0.020$ s. Is there an EMF?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** $\Delta\Phi = 0.20\times2.0\times10^{-3} = 4.0\times10^{-4}$ Wb; rate $=4.0\times10^{-4}/0.020 = 0.020$ Wb/s; $|\mathcal{E}| = 50\times0.020 = 1.0$ V. Nothing moved, and there is a full volt. **Repair:** motion is only one way to change flux. Changing $B$ with nothing moving, changing $A$, or changing $\theta$ all count. Ask "is $\Phi$ changing?", not "is something moving?"

---

### Contrasting Cases

| Situation | $\Phi(t)$ | $d\Phi/dt$ | EMF |
| --- | --- | --- | --- |
| **A.** Magnet pushed into coil | rises | positive, constant | nonzero (40 mV in our example) |
| **B.** Magnet pulled out faster | falls, steeper | negative, large | larger magnitude (80 mV) |
| **C.** Coil tilted face-on → edge-on | falls as $\cos\theta$ | varies | nonzero, varies during the tilt |
| **D.** Flexible loop squeezed in steady $B$ | falls as $A$ shrinks | negative | nonzero (3.0 V in Faded 1) |
| **Non-example:** coil sitting in a huge steady field | constant, even if large | zero | **zero** |

**What the cases share:** in every EMF case, the $\Phi$ graph has nonzero slope. **What differs:** which factor ($B$, $A$, or $\theta$) is responsible. The non-example looks impressive (big flux) but its slope is flat.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State Faraday's law's magnitude form for an $N$-turn coil. Explain in two sentences why $N$ appears and why *rate*, not flux size, appears.

> [!check]- Answer & Why  
> $|\mathcal{E}| = N|d\Phi/dt|$. $N$ appears because each of the $N$ series turns contributes the same EMF, and series EMFs add. The rate appears because a steady flux, however large, produces zero EMF; only a changing flux does, and faster change gives a bigger EMF.

> [!question] 2. Discrimination  
> Which of these produce an EMF in a closed loop? (i) A loop sits in a uniform, steady 2 T field. (ii) The same loop is rotated slowly about a diameter in that field. (iii) The field strength is ramped from 0 to 2 T. (iv) The loop is made smaller in that steady field.

> [!check]- Answer & Why  
> (ii), (iii), and (iv). In (ii) $\theta$ changes, in (iii) $B$ changes, and in (iv) $A$ changes, so $\Phi$ changes in each. In (i) nothing changes, so $\Phi$ is constant and the EMF is zero, regardless of the 2 T strength.

> [!question] 3. Novel transfer  
> A 200-turn coil of area $0.015\ \text{m}^2$ has its plane perpendicular to a uniform field. The field decreases uniformly from $0.80$ T to $0.20$ T in $0.30$ s. The coil's circuit has resistance $12\ \Omega$. Find the EMF magnitude and the current.

> [!check]- Answer & Why  
> $|\Delta B| = 0.60$ T. $|\Delta\Phi| = 0.60\times0.015 = 9.0\times10^{-3}$ Wb. Rate $= 9.0\times10^{-3}/0.30 = 0.030$ Wb/s. $|\mathcal{E}| = 200\times0.030 = 6.0$ V. $I = 6.0/12 = 0.50$ A. The field is steady in direction and uniform in space, only $B$ changes, so use $A\cos\theta\,\Delta B/\Delta t$ with $\cos\theta=1$.

> [!question] 4. Spiral link (rates of change, ch00.it04)  
> Here is a short Python script. Predict what it prints, then explain how it connects to "average rate of change" and slope:
>
> 
>
```python
import numpy as np
N = 100
t = np.array([0, 0.5, 1.5, 1.75])
phi = np.array([0, 2.0e-4, 2.0e-4, 0])
emf = N * np.diff(phi) / np.diff(t)
print(emf)
```

> [!check]- Answer & Why  
> It prints about `[ 0.04 0. -0.08]` (volts). `np.diff(phi)/np.diff(t)` computes $\Delta\Phi/\Delta t$ over each interval, which is the average rate of change, i.e., the slope of each straight stretch of the graph. Multiplying by $N$ gives the EMF per stretch. This is the same slope-from-a-stopwatch idea from the derivative unit, now applied to flux. For smooth, curving $\Phi(t)$, shrinking the intervals gives the instantaneous slope $d\Phi/dt$.

---

### Retention Anchors

- **Primitives:** flux $\Phi = BA\cos\theta$ (unit: Wb = T·m²); flux linkage $N\Phi$; $1\ \text{Wb/s} = 1\ \text{V}$.
- **Core rule:** $|\mathcal{E}| = N\,|d\Phi/dt|$, which is the slope of the flux graph times $N$.
- **Causal edges:** change in $B$, $A$, or $\theta$ → change in $\Phi$ → nonzero $d\Phi/dt$ → EMF → current $I=\mathcal{E}/R$ in a closed circuit.
- **Refuted misconception 1:** a strong *steady* field gives zero EMF. Weak but *changing* beats strong but steady.
- **Refuted misconception 2:** a moving magnet is not required. Changing $B$, $A$, or $\theta$ with nothing "moving" still induces an EMF.
- **Boundaries:** formula gives magnitude only (direction comes next unit); $\Delta\Phi/\Delta t$ is an average, $d\Phi/dt$ is instantaneous; define the loop carefully when parts of the circuit slide.
