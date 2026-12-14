## Inductance & Magnetic Energy

### Advance Organizer

**Where you are:** Chapter 5 asks what happens when magnetic flux changes. So far, a changing flux through a loop produces an EMF, and that EMF comes from a non-conservative induced electric field. This unit turns that fact into a *circuit element* you can write in a loop equation, plus a way to count the energy it holds.

**Three quick refreshers:**

- **Energy in the field (ch02.it06):** a capacitor's energy sits in its electric field, with density $\tfrac12\varepsilon_0E^2$.
- **Ampère's law and solenoids (ch04.it05):** inside a long solenoid of $N$ turns and length $\ell$ carrying current $i$, the field is $B=\mu_0Ni/\ell$, and it is close to zero outside.
- **Induced fields (ch05.it04):** a changing flux makes $\oint\vec E\cdot d\vec l=-d\Phi_B/dt$, so the plain loop rule needs an extra term.

**The problem this unit solves:** a coil in a circuit is just wire, yet it behaves very differently from a resistor. We need one rule linking its voltage to its current, one number that summarizes the coil, and a way to account for the energy that goes into it.

**New vocabulary (pre-trained):**

- **Inductor:** a coil used on purpose as a circuit element.
- **Self-inductance $L$:** how much flux linkage the coil makes per amp of its *own* current. "Self" means the coil's own current causes the flux it is linked to.
- **Henry (H):** the unit of $L$, defined as $1\ \text{H}=1\ \text{V·s/A}$.

---

### Entry Prediction

> [!question] Entry Prediction  
> A 500-turn air-core coil (wire resistance negligible) is connected to a source. The current is ramped up steadily from 0 to 2 A over 10 ms, then held *perfectly constant* at 2 A. A voltmeter is across the coil the whole time.  
> Predict the voltmeter reading (a) during the ramp and (b) during the hold. Commit to a reason, using only what you know about flux and Faraday's law.

> [!check]- Answer & Why  
> **(a)** The voltmeter reads a nonzero, constant voltage during the ramp (about 0.2 V for the coil analyzed below). Current is changing steadily, so $B=\mu_0Ni/\ell$ changes steadily, the flux through every turn changes steadily, and Faraday's law gives a steady EMF.  
> **(b)** During the hold the voltmeter reads **zero**. The current is constant, so $B$ and the flux are constant, so $d\Phi_B/dt=0$ and nothing is induced. A constant current through a resistance-free coil costs no voltage at all.  
> The coil's voltage tracks how fast the current *changes*, not the current itself. The rest of the unit makes this exact.

---

### Concrete-to-Abstract Model

#### Concrete: one real coil

Take a solenoid with $N=500$ turns, length $\ell=0.10$ m and radius $r=1.0$ cm, so $A=\pi r^2=3.14\times10^{-4}\ \text{m}^2$. Follow the chain of causes with current $i$ in the coil:

1. **Ampère's law** gives the field inside: $B=\mu_0\dfrac{N}{\ell}\,i$.
2. **Flux through one turn:** $\Phi=BA=\mu_0\dfrac{NA}{\ell}\,i$.
3. **Flux linkage** (all $N$ turns, each threaded by the same $\Phi$): $N\Phi=\mu_0\dfrac{N^2A}{\ell}\,i$.
4. **Faraday's law** gives the voltage across the coil: $v=\dfrac{d(N\Phi)}{dt}=\left(\mu_0\dfrac{N^2A}{\ell}\right)\dfrac{di}{dt}$.

Everything in the parentheses depends only on geometry, so give it a name.

#### Representational: the causal loop

```mermaid
flowchart LR
  A["Circuit changes the current i"] -->|"Ampère: B = μ0 N i / ℓ"| B["Field B inside coil changes"]
  B -->|"Φ = B·A, linkage = NΦ"| C["Flux linkage changes"]
  C -->|"Faraday: v = d(NΦ)/dt"| D["Voltage v appears across the coil"]
  D -->|"Lenz: acts against the change"| A
```

The loop closes on itself: the coil's voltage always acts *against* the change that caused it (Lenz). That is why the coil behaves like inertia.

#### Abstract: the invariants

**Self-inductance** is flux linkage per amp:

$$
L=\frac{N\Phi}{i}\qquad\Longrightarrow\qquad L_{\text{solenoid}}=\frac{\mu_0N^2A}{\ell}
$$

**Circuit rule** (voltage $v$ is the drop across the coil in the direction of the current):

$$
v=L\,\frac{di}{dt}
$$

**Dimensional check:** $\mu_0N^2A/\ell$ has units T·m/A × m²/m = T·m²/A = Wb/A = V·s/A = H. ✓

**Electrical inertia:** the structure matches Newton's second law.

| Mechanics | Circuit |
| --- | --- |
| velocity $v$ | current $i$ |
| mass $m$ | inductance $L$ |
| force $F=m\,dv/dt$ | voltage $v=L\,di/dt$ |
| kinetic energy $\tfrac12mv^2$ | stored energy (derived next) |

The analogy is about *structure*, not substance: no mass is moving. It tells you that changing the current takes a push proportional to $L$, and that holding it steady takes none.

---

#### Energy: what the push pays for

The coil's power draw is $p=vi=L\,i\,\dfrac{di}{dt}$. Building the current from 0 to $I$ costs

$$
U=\int_0^{I}L\,i\,di=\tfrac12LI^2 .
$$

This mirrors the capacitor, where accumulating $V\,dq$ gave $\tfrac12CV^2$. Here the accumulating product is current times a bit of flux linkage. No heat is produced in an ideal coil, so the energy is stored and is recoverable if the current is later reduced.

#### Where is the energy? In the field

Substitute $I=B\ell/(\mu_0N)$ and $L=\mu_0N^2A/\ell$ into $\tfrac12LI^2$:

$$
U=\tfrac12\cdot\frac{\mu_0N^2A}{\ell}\cdot\frac{B^2\ell^2}{\mu_0^2N^2}=\frac{B^2}{2\mu_0}\,(A\ell)
$$

$A\ell$ is the volume enclosed by the coil, so the **magnetic energy density** is

$$
u_B=\frac{B^2}{2\mu_0}\qquad\text{(compare: }u_E=\tfrac12\varepsilon_0E^2\text{)}
$$

Both are "field squared times a constant." That is the spiral link to ch02.it06. The solenoid is only the cleanest example: wherever a magnetic field exists, it carries this energy per unit volume.

#### Mutual inductance: another coil's flux

If the flux from coil 1 also threads coil 2, then changing $i_1$ induces a voltage in coil 2:

$$
v_2=M\,\frac{di_1}{dt},\qquad M=\frac{N_2\Phi_{21}}{i_1}
$$

$\Phi_{21}$ is the flux per turn in coil 2 caused by coil 1. It is the same recipe as $L$, with the flux measured in a *different* coil. Two facts are used here: the same $M$ describes coil 2's current acting on coil 1 (it is symmetric), and $M$ is in henries. For coil 2 wound tightly over a solenoid so that every field line also passes through it:

$$
M=\frac{\mu_0N_1N_2A}{\ell}=L_1\frac{N_2}{N_1}
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example (full annotation)

**Problem.** For the 500-turn coil above ($\ell=0.10$ m, $A=3.14\times10^{-4}$ m²), find (i) $L$, (ii) the voltage while the current ramps 0 → 2.0 A in 10 ms, (iii) the energy stored at 2.0 A, and (iv) check (iii) with the energy density.

**Step 1: inductance.** The coil is a long solenoid, so use $L=\mu_0N^2A/\ell$:

$$
L=\frac{(1.257\times10^{-6})(500)^2(3.14\times10^{-4})}{0.10}=9.87\times10^{-4}\ \text{H}\approx0.99\ \text{mH}
$$

*Why this formula:* the flux per amp depends only on how many turns link it and how much area and length shape the field.

**Step 2: voltage during the ramp.** A steady ramp means a constant rate of change:

$$
\frac{di}{dt}=\frac{2.0\ \text{A}}{0.010\ \text{s}}=200\ \text{A/s},\qquad v=L\frac{di}{dt}=(9.87\times10^{-4})(200)\approx0.20\ \text{V}
$$

*Why positive:* current is rising and $v$ is measured as a drop along the current, so the coil takes energy from the circuit. This is Lenz's opposition to the increase.

**Step 3: stored energy at 2.0 A.**

$$
U=\tfrac12LI^2=\tfrac12(9.87\times10^{-4})(2.0)^2=1.97\times10^{-3}\ \text{J}\approx1.97\ \text{mJ}
$$

**Step 4: cross-check through the field.**

$$
B=\frac{\mu_0NI}{\ell}=\frac{(1.257\times10^{-6})(500)(2.0)}{0.10}=1.26\times10^{-2}\ \text{T}
$$

$$
u_B=\frac{B^2}{2\mu_0}=\frac{(1.26\times10^{-2})^2}{2(1.257\times10^{-6})}\approx62.8\ \text{J/m}^3,\qquad U=u_B\,A\ell=(62.8)(3.14\times10^{-5})\approx1.97\ \text{mJ}\ ✓
$$

Two independent routes (circuit energy $\tfrac12LI^2$ and field energy $u_B\times$ volume) agree, which is a power-balance-style sanity check.

**Same numbers, as a script** (expected output: `L = 0.987 mH`, then `1.974 mJ` on both lines):

```python
import math
mu0 = 4e-7 * math.pi
N, ell, r, I = 500, 0.10, 0.010, 2.0
A = math.pi * r**2
L = mu0 * N**2 * A / ell
B = mu0 * N * I / ell
u = B**2 / (2 * mu0)
print(f"L = {L*1e3:.3f} mH")
print(f"1/2 L I^2     = {0.5*L*I**2*1e3:.3f} mJ")
print(f"u * volume    = {u*A*ell*1e3:.3f} mJ")
```

#### Faded example (you finish it)

A second coil of $N_2=200$ turns is wound tightly over the first, so it shares all of its flux. The first coil is ramped exactly as before (200 A/s).

**Step 1 (given):** both coils see the same flux per turn $\Phi$ at the same $i_1$. So $L_1=N_1\Phi/i_1$ and $M=N_2\Phi/i_1$, which gives $M=L_1\,N_2/N_1$.

> [!question] Faded Step  
> **Step 2:** Compute $M$ using $L_1=9.87\times10^{-4}$ H.  
> **Step 3:** Compute the voltage induced in coil 2 while coil 1's current ramps at 200 A/s.

> [!check]- Answer & Why  
> **Step 2:** $M=L_1\dfrac{N_2}{N_1}=(9.87\times10^{-4})\dfrac{200}{500}=3.95\times10^{-4}$ H $\approx0.39$ mH.  
> **Step 3:** $v_2=M\dfrac{di_1}{dt}=(3.95\times10^{-4})(200)\approx0.079$ V.  
> The flux per turn is identical in both coils, so the voltage per turn is identical. Coil 2 simply has fewer turns (200 vs 500) to add up, so it sees $200/500$ of coil 1's 0.20 V: $0.40\times0.197\approx0.079$ V. ✓

---

#### Misconception repair

**Misconception 1: "An inductor opposes current itself, even when steady."**

The rule is $v=L\,di/dt$. The current $i$ does not appear on the right side. Only its *rate of change* does.

| Current behavior | $di/dt$ | $v$ across ideal coil | Coil acts like |
| --- | --- | --- | --- |
| Rising | $>0$ | positive (drop) | a load, taking energy into the field |
| **Steady** | **$0$** | **$0$** | **a plain wire (short circuit)** |
| Falling | $<0$ | negative (a rise) | a source, giving energy back |

A real coil's wire has ordinary resistance $R$, which does oppose steady current, but that is resistance, not inductance. The ideal $L$ pushes back only against *change*.

**Misconception 2: "An air-core coil's inductance grows with current."**

$L=N\Phi/i$ is a *ratio*. Doubling $i$ doubles $B$ (Ampère), doubles $\Phi$, and doubles the linkage, so the ratio is unchanged. The formula $\mu_0N^2A/\ell$ contains no $i$.

> [!question] Quick Test  
> The same air-core solenoid carries 1 A, then 4 A. (a) What is $L_{4\,\text{A}}/L_{1\,\text{A}}$? (b) What is $U_{4\,\text{A}}/U_{1\,\text{A}}$?

> [!check]- Answer & Why  
> (a) **1.** $L$ depends only on geometry ($N$, $A$, $\ell$) and the air-core permeability $\mu_0$.  
> (b) **16.** $U=\tfrac12LI^2$ with $L$ fixed, so $U\propto I^2$, and $4^2=16$. Energy density $B^2/2\mu_0$ agrees: $B$ is 4× larger, so $u$ is 16× larger.

**Boundary condition: when constant $L$ fails.** A ferromagnetic core (aligned atomic dipoles) multiplies the field, so $L$ becomes much larger. But once nearly all dipoles are aligned (*saturation*), more current adds little more $B$, so the flux per amp *falls* and $L$ drops at high current. Constant $L$ assumes no core saturation. An air core never saturates in practice, which is why this unit's derivation holds without that caveat.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> In your own words, using the chain current → field → flux linkage → voltage, explain (a) why doubling the number of turns (same $\ell$ and $A$) makes $L$ **four** times larger rather than two, and (b) why the coil's voltage is zero when its current is steady.

> [!check]- Answer & Why  
> (a) Doubling $N$ does two things. At the same current the field is twice as strong ($B=\mu_0Ni/\ell$), so each turn is threaded by twice the flux. There are also twice as many turns to link that flux. The factors multiply: $2\times2=4$, as in $L\propto N^2$.  
> (b) Voltage is Faraday's $d(N\Phi)/dt$. A steady current gives a steady $B$ and steady flux linkage, so the rate of change is zero and no EMF is induced.

> [!question] Exit 2: Novel application  
> An air-core coil with $L=50$ mH carries a steady 3.0 A. The circuit then lowers the current uniformly to 1.0 A over 20 ms.  
> (a) What is the magnitude of the voltage across the coil during the decrease, and is the coil acting like a load or a source?  
> (b) How much magnetic energy is released as the current falls?

> [!check]- Answer & Why  
> (a) $di/dt=(1.0-3.0)/0.020=-100$ A/s, so $v=L\,di/dt=(0.050)(-100)=-5.0$ V. The magnitude is **5.0 V**. The negative sign means a rise in the direction of the current, so the coil acts like a **source**. By Lenz, the induced voltage opposes the *decrease*, pushing to keep the current going.  
> (b) $\Delta U=\tfrac12L(I_1^2-I_2^2)=\tfrac12(0.050)(9.0-1.0)=\mathbf{0.20\ J}$. The field's energy shrinks as $B$ shrinks, and that energy goes back into the circuit.

> [!question] Exit 3: Transfer across fields  
> Air breaks down in an electric field around $3\times10^{6}$ V/m. A strong magnet-lab field is about 0.50 T. Compare the energy per cubic meter in each, using $\varepsilon_0=8.85\times10^{-12}$ F/m and $\mu_0=1.257\times10^{-6}$ T·m/A. What does the comparison suggest about storing energy in electric versus magnetic fields at practical strengths?

> [!check]- Answer & Why  
> Electric: $u_E=\tfrac12\varepsilon_0E^2=\tfrac12(8.85\times10^{-12})(3\times10^{6})^2\approx40\ \text{J/m}^3$.  
> Magnetic: $u_B=\dfrac{B^2}{2\mu_0}=\dfrac{(0.50)^2}{2(1.257\times10^{-6})}\approx9.9\times10^{4}\ \text{J/m}^3$.  
> The magnetic case stores about 2500 times more energy per volume. Because $\mu_0$ is tiny and $\varepsilon_0$ is tiny, the practical limits on $B$ and $E$ (field-source strength versus air breakdown) put magnetic fields far ahead for dense energy storage in a given volume.

---

### Retention Anchors

**Core primitives**

- $L=N\Phi/i$ (flux linkage per amp); for a solenoid, $L=\mu_0N^2A/\ell$, set by geometry only.
- $v=L\,di/dt$ (voltage drop along the current).
- $U=\tfrac12LI^2$, and $u_B=B^2/(2\mu_0)$, so $U=u_B\times$ volume.
- $M=N_2\Phi_{21}/i_1$ and $v_2=M\,di_1/dt$: the same idea with the flux measured in a different coil.

**Causal edges**

- changing current → changing $B$ → changing flux linkage → voltage that opposes the change (Lenz).
- Steady current → $di/dt=0$ → $v=0$ (an ideal coil acts like a wire).
- Building the current costs energy ($\int Li\,di$); that energy lives in the field and is recoverable.

**Boundary conditions**

- Constant $L$ assumes no core saturation; with a ferromagnetic core, $L$ falls at high current.
- The solenoid formula assumes a long coil, with the field confined inside and nearly uniform.
- Mutual-inductance formulas above assume *all* flux from coil 1 also threads coil 2 (tight winding). With loose coupling, $M$ is smaller.

**Misconceptions refuted**

- An inductor opposes *changes* in current, not current itself.
- An air-core coil's $L$ does not depend on current.

**Next:** ch05.it06 uses $v=L\,di/dt$ inside a loop equation to see how an RL circuit's current actually evolves.
