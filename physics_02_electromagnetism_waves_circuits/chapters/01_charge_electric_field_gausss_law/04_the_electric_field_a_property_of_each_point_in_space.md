## The Electric Field: A Property of Each Point in Space

### Advance Organizer

**Where this fits.** Chapter 1 is about electric charge at rest. The last unit (ch01.it03) gave one rule: two point charges push or pull on each other with a force of size $F = k|q_1 q_2|/r^2$ along the line joining them, repelling if the signs match and attracting if they differ.

**The problem this unit solves.** That rule works one *pair* at a time, so you redo the whole calculation whenever the second charge changes. We split the job in two:

1. **The source's part:** what does a charged object do to the space around it?
2. **The response:** what happens to any charge placed there?

The answer to part 1 is the **electric field**. It is a force-per-coulomb reading, with a direction, attached to every point in space. This "set the stage, then respond" habit carries through circuits, induction, and light waves later in the course.

**Three ideas:** the field as force per unit test charge, the field of a point charge, and $F = qE$.

**Scope.** One source charge, held still. A *source charge* is the charge creating the field. A *test charge* (probe) is a small charge we use only to feel the force at a spot.

---

### Entry Prediction

> [!question] Entry Prediction: commit to an answer before reading on  
> A small sphere holds $+2.0\ \text{nC}$ (a nanocoulomb is $10^{-9}\ \text{C}$), fixed in place. A technician holds a tiny $+1.0\ \text{nC}$ probe $0.10\ \text{m}$ from it and measures $1.8\ \mu\text{N}$ (a micronewton is $10^{-6}$ N) pushing the probe away from the sphere. She swaps in a $+2.0\ \text{nC}$ probe at the same spot.  
> (a) What force does she measure now?  
> (b) Compute "force divided by probe charge" for both probes. Will the two results match?  
> (c) With the probe removed entirely, is there anything at that spot?

> [!check]- Answer & Why  
> (a) $3.6\ \mu\text{N}$ away from the sphere. Coulomb's law gives a force proportional to the probe's charge, so doubling $q$ doubles $F$.  
> (b) Yes, they match. Both give $1.8\times10^{3}$ N per coulomb, because $F$ and $q$ double together and the ratio cancels.  
> (c) Yes. The ratio $F/q$ describes the *source and the location*, not the probe. That is the idea this unit builds, and part (c) is the one most people get wrong.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1, Concrete: the technician's readings

Her procedure is to place a probe, measure the force on it, and divide by the probe's charge. Here are four readings, all at $r = 0.10$ m from the $+2.0$ nC sphere:

| Probe charge $q$ | Force on probe | Force ÷ $q$ |
| --- | --- | --- |
| $+0.5$ nC | $0.90\ \mu$N, away | $1.8\times10^{3}$ N/C, away |
| $+1.0$ nC | $1.80\ \mu$N, away | $1.8\times10^{3}$ N/C, away |
| $+2.0$ nC | $3.60\ \mu$N, away | $1.8\times10^{3}$ N/C, away |
| $-1.0$ nC | $1.80\ \mu$N, **toward** | $1.8\times10^{3}$ N/C, **away** |

Dividing a *toward* vector by a *negative* number flips it to *away*. The last row therefore reports the same arrow as the first three.

The unit is **newton per coulomb (N/C)**, meaning force per unit of charge. Compare weight: a 1 kg mass feels about 9.8 N anywhere near Earth's surface, so the place itself is characterized by "9.8 newtons per kilogram" no matter which object you hang there.

#### Step 2, Representational: readings around the sphere

Now we repeat the same procedure at several distances with the $+1.0$ nC probe:

| Distance $r$ | Force on $+1.0$ nC probe | Force per coulomb |
| --- | --- | --- |
| 0.05 m | $7.19\ \mu$N | $7.2\times10^{3}$ N/C |
| 0.10 m | $1.80\ \mu$N | $1.8\times10^{3}$ N/C |
| 0.20 m | $0.45\ \mu$N | $4.5\times10^{2}$ N/C |
| 0.40 m | $0.11\ \mu$N | $1.1\times10^{2}$ N/C |

Each doubling of distance cuts the reading to one quarter. This is the inverse-square scaling you already know.

Below, every arrow is a reading at one *sample point*. Its length is proportional to the force per coulomb there, and no probe is drawn, because none is needed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 320" role="img" aria-label="Sample force-per-coulomb arrows around a +2.0 nC sphere (svg_diagram)">  
<title>Force-per-coulomb arrows at four sample points around one +2.0 nC sphere, no probe present (svg_diagram)</title>  
<circle cx="230" cy="160" r="12" fill="`#c0392b`" />  
<text x="230" y="165" text-anchor="middle" font-size="14" fill="`#ffffff`">+</text>  
<circle cx="270" cy="160" r="2.5" fill="currentColor" />  
<line x1="270" y1="160" x2="334" y2="160" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="272" y="148" font-size="11" fill="currentColor">r = 0.10 m: 1.8×10³ N/C</text>  
<circle cx="230" cy="200" r="2.5" fill="currentColor" />  
<line x1="230" y1="200" x2="230" y2="264" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="240" y="236" font-size="11" fill="currentColor">r = 0.10 m: 1.8×10³ N/C</text>  
<circle cx="230" cy="80" r="2.5" fill="currentColor" />  
<line x1="230" y1="80" x2="230" y2="64" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="240" y="76" font-size="11" fill="currentColor">r = 0.20 m: 4.5×10² N/C</text>  
<circle cx="70" cy="160" r="2.5" fill="currentColor" />  
<line x1="70" y1="160" x2="62" y2="160" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="10" y="182" font-size="11" fill="currentColor">r = 0.40 m: 1.1×10² N/C</text>  
<text x="230" y="308" text-anchor="middle" font-size="12" fill="currentColor">Arrow length is proportional to N/C. These readings exist with no probe present.</text>  
</svg>

#### Step 3, Abstract: the invariant rules

**Definition.** The electric field at a point is the force per unit test charge there, for a test charge small enough not to disturb the sources:

$$
\vec E = \frac{\vec F}{q}
$$

**Field of a point charge.** Start from Coulomb's law, $\vec F = \dfrac{kQq}{r^2}\hat r$. Here $\hat r$ is the unit vector pointing *from the source to the spot*. Divide by $q$ and the probe's charge cancels:

$$
\vec E = \frac{kQ}{r^2}\,\hat r \qquad (k \approx 8.99\times10^{9}\ \text{N·m}^2/\text{C}^2)
$$

Positive $Q$ gives an arrow pointing away from the source. Negative $Q$ flips it to point toward the source.

**Force from the field.** Read the definition backwards:

$$
\vec F = q\,\vec E
$$

The force on *any* charge placed at that spot is its charge times the field there. Dimensional check: (N/C) × C = N ✓.

The causal chain looks like this:

```mermaid
flowchart LR
  S["Source charge Q (held fixed)"] -->|"sets, at every point P"| EF["Field E at P: size kQ/r², direction from sign of Q"]
  EF -->|"F = qE once a charge sits at P"| FF["Force on the charge"]
  PR["Charge q placed at P"] -->|"only scales the force"| FF
  FF -->|"a = F/m"| AC["Acceleration of the charge"]
```

---

### Worked Example (every step explained)

**Problem.** The source is $Q = +2.0$ nC. At $r = 0.20$ m, find $E$, then the force on a $-3.0$ nC charge placed there.

**Step 1: Field size.** The point-charge formula uses the source's charge and the distance, and the probe doesn't appear.

$$
E = \frac{kQ}{r^2} = \frac{(8.99\times10^{9})(2.0\times10^{-9})}{(0.20)^2} = \frac{17.98}{0.040} \approx 4.5\times10^{2}\ \text{N/C}
$$

**Step 2: Field direction.** $Q$ is positive, so $\vec E$ points away from the source along $\hat r$.

**Step 3: Force.** Use $F = qE$ with the sign kept:

$$
F = (-3.0\times10^{-9}\ \text{C})(4.5\times10^{2}\ \text{N/C}\ \text{away}) \approx 1.35\times10^{-6}\ \text{N}\ \text{**toward**}
$$

The negative charge reverses the arrow, so it is pulled toward the positive source.

**Step 4: Cross-check with Coulomb's law (ch01.it03).**

$$
\frac{kQ|q|}{r^2} = \frac{(8.99\times10^{9})(2.0\times10^{-9})(3.0\times10^{-9})}{0.040} \approx 1.35\times10^{-6}\ \text{N}
$$

The two routes agree, as they must, since $qE$ *is* Coulomb's law with the division by $q$ undone.

---

### Faded Examples

> [!question] Faded Example 1 (partial scaffold)  
> A source holds $Q = -4.0$ nC. At $r = 0.30$ m from it:  
> (i) find the *magnitude* of $E$;  
> (ii) state whether $\vec E$ points toward or away from the source;  
> (iii) use $F = qE$ for a $+5.0$ nC charge placed there.

> [!check]- Answer & Why  
> (i) $E = \dfrac{(8.99\times10^{9})(4.0\times10^{-9})}{(0.30)^2} = \dfrac{35.96}{0.090} \approx 4.0\times10^{2}$ N/C.  
> (ii) **Toward** the source. The field arrow is defined by what a *positive* probe would feel, and a negative source attracts a positive probe.  
> (iii) $F = (5.0\times10^{-9})(4.0\times10^{2}) \approx 2.0\times10^{-6}$ N, toward the source. Cross-check: $kQq/r^2 = (8.99\times10^{9})(4.0\times10^{-9})(5.0\times10^{-9})/0.090 \approx 2.0\times10^{-6}$ N ✓.

> [!question] Faded Example 2 (minimal scaffold)  
> At spot P, a $+2.0$ nC probe feels $6.0\times10^{-6}$ N pointing east. You are *not told* where the source is or how many charges there are.  
> (a) What is $\vec E$ at P?  
> (b) What force would a $-5.0$ nC charge feel at P?

> [!check]- Answer & Why  
> (a) $\vec E = \vec F/q = 6.0\times10^{-6}/2.0\times10^{-9} = 3.0\times10^{3}$ N/C, east.  
> (b) $\vec F = q\vec E = (-5.0\times10^{-9})(3.0\times10^{3}\ \text{N/C east}) = 1.5\times10^{-5}$ N, **west**.  
> Once $\vec E$ at a point is known, you can predict the force on any charge there without knowing the source. That is why the field is useful. It holds only if the new charge is small enough not to disturb the sources, which is the boundary discussed below.

---

#### Runnable experiment

The script repeats the technician's procedure. Before running it, commit to a prediction.

```python
k = 8.99e9      # N·m²/C²
Q = 2.0e-9      # source charge, C

print("Fixed spot r = 0.10 m, different probes")
for q in (0.5e-9, 1.0e-9, 2.0e-9, -1.0e-9):
    F = k * Q * q / 0.10**2          # + means pushing away from source
    print(f"q = {q*1e9:+.1f} nC  F = {F:+.3e} N  F/q = {F/q:.1f} N/C")

print("Probe +1.0 nC, different distances")
for r in (0.05, 0.10, 0.20, 0.40):
    F = k * Q * 1.0e-9 / r**2
    print(f"r = {r:.2f} m  F = {F:+.3e} N  F/q = {F/1.0e-9:.1f} N/C")
```

> [!question] Predict the output  
> In the first loop, which column changes from line to line, and which stays constant? In the second loop, what does the last column do as $r$ doubles?

> [!check]- Answer & Why
>
> 
>
```
Fixed spot r = 0.10 m, different probes
q = +0.5 nC  F = +8.990e-07 N  F/q = 1798.0 N/C
q = +1.0 nC  F = +1.798e-06 N  F/q = 1798.0 N/C
q = +2.0 nC  F = +3.596e-06 N  F/q = 1798.0 N/C
q = -1.0 nC  F = -1.798e-06 N  F/q = 1798.0 N/C
Probe +1.0 nC, different distances
r = 0.05 m  F = +7.192e-06 N  F/q = 7192.0 N/C
r = 0.10 m  F = +1.798e-06 N  F/q = 1798.0 N/C
r = 0.20 m  F = +4.495e-07 N  F/q = 449.5 N/C
r = 0.40 m  F = +1.124e-07 N  F/q = 112.4 N/C
```
>
> $F$ changes (and flips sign for the negative probe), but $F/q$ is constant at a fixed spot, so it belongs to the spot. In the second loop, $F/q$ drops by a factor of 4 each time $r$ doubles. The reading depends only on the source and the location.

---

### First-Principles Mechanism & Misconceptions

#### Why the probe cancels

Coulomb's force is proportional to the *product* $Qq$. One factor belongs to the source and one to the probe. Dividing by $q$ strips off the probe's factor, leaving only what the source and the geometry contribute. The probe's charge says how strongly *it* couples to the field, much as an object's mass says how strongly it couples to gravity.

Acceleration then follows from Newton's second law (ch00.it05): $\vec a = \vec F/m = q\vec E/m$. A proton at $r = 0.10$ m from our $+2.0$ nC source feels $F = (1.602\times10^{-19})(1798) \approx 2.9\times10^{-16}$ N. That gives $a \approx 1.7\times10^{11}\ \text{m/s}^2$, enormous next to $9.8\ \text{m/s}^2$ for gravity.

#### Boundary conditions

- **Small probe.** The probe must be too small to rearrange the sources. If the source's charge sits on a metal sphere, its mobile charge can shift, and a large probe pushes or pulls it around. You would then be measuring a *changed* source. The ideal reading is the limit as $q$ shrinks toward zero.
- **Point-like source.** $E = kQ/r^2$ is for a point charge. Our sphere is small compared with the distances measured, so we treat it as a point. (Why this is allowed for spheres is justified later in the chapter; take it on trust here.)
- **Not at the source.** At $r = 0$ the formula blows up and means nothing.
- **Static sources.** The source charges stay fixed in this unit.

#### Misconception 1: "The field exists only while a test charge is present"

> [!question] Predict  
> Someone says: "Without a probe there's no force, so there's no field. The field appears when you bring the charge." Based on the script and Table A, what is wrong with this, and what does the probe actually do?

> [!check]- Answer & Why  
> **Refute.** The formula $E = kQ/r^2$ contains no $q$, and every probe gave the same $F/q$ at the same spot. If the field were created by the probe, different probes would give different readings. The *force* needs a probe to act on, but the force-per-coulomb is set by the source alone.  
> **Repair.** The source sets up a field value at every point *before* any probe arrives, and the probe merely *reveals* it. A thermometer works the same way: the room's temperature exists without it, and the thermometer reports it, provided it is small enough not to change the room. That "provided" is the small-probe boundary above.

#### Misconception 2: "A released charge's velocity always points along the field"

> [!question] Predict  
> A proton moves right at $1.0\times10^{5}$ m/s. At this instant the $+2.0$ nC source is directly *above* it at 0.10 m. Which way does the proton's velocity point a moment later: straight down (along the field), still right, or something in between? What if it were released from *rest* instead?

> [!check]- Answer & Why  
> **Refute.** The field $\vec E$ at the proton points away from the source, which is *downward*. But $q\vec E$ is a *force*, and a force causes *acceleration*, a change in velocity, not the velocity itself. With $a \approx 1.7\times10^{11}\ \text{m/s}^2$ downward, one nanosecond adds only $\Delta v = a\,\Delta t \approx 1.7\times10^{2}$ m/s downward. The new velocity is "mostly right, tilted down by about $0.1^\circ$." The path curves, exactly like a ball thrown sideways under gravity.  
> **Repair.** The field (times $q$) tells you which way the velocity is being *pushed*. The velocity direction depends on the charge's history. Only a charge released from rest starts moving along the force, because it has no earlier velocity. And a *negative* charge is pushed opposite to $\vec E$.

---

### Contrasting Cases

| Case | Source | Spot | Probe | $\vec E$ at spot | Force on probe |
| --- | --- | --- | --- | --- | --- |
| A | $+2.0$ nC | 0.10 m | $+1.0$ nC | $1.8\times10^{3}$ N/C, away | $1.8\ \mu$N, away |
| B | $-2.0$ nC | 0.10 m | $+1.0$ nC | $1.8\times10^{3}$ N/C, **toward** | $1.8\ \mu$N, toward |
| C | $+2.0$ nC | 0.10 m | $-1.0$ nC | $1.8\times10^{3}$ N/C, away (**unchanged by the probe**) | $1.8\ \mu$N, **toward** |
| D | $+2.0$ nC | 0.20 m | $+1.0$ nC | $4.5\times10^{2}$ N/C, away | $0.45\ \mu$N, away |

What varies and what stays fixed:

- **A to B:** flipping the source's sign flips $\vec E$.
- **A to C:** flipping the probe's sign flips only the *force*. The field arrow stays put.
- **A to D:** doubling the distance quarters both $E$ and $F$.

**Non-examples (these are not the field):**

- *"The force is $1.8\ \mu$N."* That is the force on one particular probe. It changes if you swap probes, so it can't be a property of the spot.
- *A $1\ \mu$C probe pressed against a metal sphere carrying mobile charge.* The probe drags the sphere's charge around, so $F/q$ no longer reports the original source. It breaks the small-probe boundary.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain why dividing the force on a probe by its charge gives a number that doesn't depend on the probe. Then state the condition the probe must satisfy for the result to be "the field of the source as it was."

> [!check]- Answer & Why  
> Coulomb's force is proportional to $Qq$, so $F/q = kQ/r^2$. The probe's charge cancels and only the source and the distance remain. The probe must be small enough not to rearrange the source charges (especially mobile charge on conductors). If it does, you measure a changed source.

> [!question] 2. Discrimination  
> A $+3$ nC and a $+6$ nC probe are placed, one after the other, at the same spot. Which statements are true?  
> (i) They measure the same $\vec E$.  
> (ii) They feel the same force.  
> (iii) At 0.1 m from a $+Q$ source and at 0.1 m from a $-Q$ source, $\vec E$ is the same vector.  
> (iv) With no probe there, $\vec E$ at that spot is zero.

> [!check]- Answer & Why  
> (i) True: $F/q$ is the same. (ii) False: the force on the $+6$ nC probe is double. (iii) False: the magnitudes match but the directions are opposite, away versus toward. (iv) False: the field is set by the source and exists without a probe (Misconception 1).

> [!question] 3. Novel transfer  
> A source holds $-6.0$ nC. An electron ($q = -1.602\times10^{-19}$ C, mass $9.109\times10^{-31}$ kg) sits at $r = 0.15$ m. Find $E$ (size and direction), the force on the electron (size and direction), and the electron's acceleration.

> [!check]- Answer & Why  
> $E = \dfrac{(8.99\times10^{9})(6.0\times10^{-9})}{(0.15)^2} = \dfrac{53.94}{0.0225} \approx 2.4\times10^{3}$ N/C, **toward** the source (negative source).  
> $F = |q|E \approx (1.602\times10^{-19})(2.4\times10^{3}) \approx 3.8\times10^{-16}$ N. The electron's charge is negative, so the force is opposite to $\vec E$, meaning **away** from the source. Like charges repel, which matches Coulomb's law.  
> $a = F/m \approx 3.8\times10^{-16}/9.109\times10^{-31} \approx 4.2\times10^{14}\ \text{m/s}^2$, directed away from the source. The electron's weight is only about $9\times10^{-30}$ N, so gravity can be ignored.

> [!question] 4. Spiral link: circular motion (ch00.it05) and Coulomb's law (ch01.it03)  
> An electron circles the $+2.0$ nC source at $r = 0.10$ m. This is a classical exercise in $F = qE$, not a model of an atom. Find its speed, then confirm the inward force with Coulomb's law alone.

> [!check]- Answer & Why  
> At $r = 0.10$ m, $E = 1798$ N/C, directed outward. The electron is negative, so its force is *inward*, which is the right direction for circular motion. The inward force supplies the centripetal acceleration:
>
> $$
> eE = \frac{m v^2}{r} \;\Rightarrow\; v = \sqrt{\frac{eEr}{m}} = \sqrt{\frac{(1.602\times10^{-19})(1798)(0.10)}{9.109\times10^{-31}}} \approx 5.6\times10^{6}\ \text{m/s}
> $$
>
> Coulomb check: $\dfrac{kQe}{r^2} = \dfrac{(8.99\times10^{9})(2.0\times10^{-9})(1.602\times10^{-19})}{0.010} \approx 2.9\times10^{-16}$ N, equal to $eE$ ✓. Note the velocity is *tangent* to the circle while the force is *radial*, which is another counterexample to Misconception 2.

---

### Retention Anchors

**Primitives**

- Field at a point: $\vec E = \vec F/q$ for a small test charge. Unit: N/C.
- Point-charge field: $\vec E = \dfrac{kQ}{r^2}\hat r$, away from the source for $+Q$ and toward it for $-Q$.
- Force on any charge at that point: $\vec F = q\vec E$. Acceleration: $\vec a = q\vec E/m$.

**Causal edges**

- Source charge and location *set* the field → the field *plus* a charge's $q$ gives the force → force gives acceleration.
- $q$ cancels in $F/q$ because Coulomb's force is proportional to the product $Qq$.
- Doubling the distance quarters $E$.

**Refuted misconceptions**

- ✗ "The field exists only when a test charge is present." ✓ The source sets the field value at every point, and the probe only reveals it.
- ✗ "A released charge's velocity always points along the field." ✓ The field sets the *push* (acceleration). Velocity depends on history, and negative charges are pushed opposite to $\vec E$.

**Boundary:** the probe must be too small to rearrange the sources, and the formula is for a point-like source, away from $r = 0$.

**Next unit (ch01.it05):** what happens to the field once there is more than one source.
