## Magnetic Flux, No Monopoles & Magnets

### Advance Organizer

**Where this fits.** In Chapter 1 you used electric flux and Gauss's law to learn that a closed surface "counts" the charge inside it. In Chapter 4 you learned that currents create magnetic fields $\vec B$ and that a current loop acts like a small magnet. This unit asks the matching question for magnetism: *what does a closed surface count for $\vec B$?* The answer explains why magnets always come with two ends, and what is going on inside a refrigerator magnet.

**Problem it solves.** You need a number that says "how much magnetic field passes through a surface." That number is **magnetic flux**, and it is the quantity the next unit builds on.

**Quick refreshers (one line each):**

- *Electric flux (ch01.it07):* add up $\vec E\cdot\Delta\vec A$ over small patches of a surface, where the area vector $\Delta\vec A$ points perpendicular to the patch.
- *Gauss's law (ch01.it08):* the net electric flux out of a closed surface equals the enclosed charge divided by $\varepsilon_0$.
- *Loops and torque (ch04.it03):* a current loop has a magnetic dipole moment $\mu = IA$ and feels a torque in a field, like a tiny bar magnet.
- *Ampère and solenoids (ch04.it05):* $\vec B$ circulates around currents, so a solenoid's field runs through its core and returns outside.

**New terms this unit (budget: 3 ideas):** magnetic flux, zero net flux through closed surfaces, ferromagnets as aligned atomic dipoles.

> [!question] Entry Prediction  
> You hold a straight bar magnet, N at one end and S at the other, and saw it in half across the middle. Before reading on, commit to a prediction: what are the two cut faces like, and what if you kept cutting?
>
> > [!check]- Answer & Why  
> > Each half is a complete magnet with its own N and S end. The fresh cut face on the old-S half is a new N pole, and the fresh face on the old-N half is a new S pole. Cutting again gives the same result, all the way down to single atoms. The rest of this unit explains why: the field has no "free ends" to separate, and the material is made of tiny aligned magnets.

### Intuition to Formalism (Concreteness Fading)

**Stage 1: Concrete.** Sprinkle iron filings around a bar magnet. They crowd at the two ends and trace curved arcs from one end around to the other. Saw the bar in half and the filings now cluster at *four* ends: the two original ends and the two fresh cut faces. A compass shows the right-hand face of the left piece is an N pole, and the left face of the right piece is an S pole. That is why the two halves snap back together when you push them close.

**Stage 2: Representational.** The diagram shows the field of one bar magnet and an imaginary closed surface (dashed) drawn around the N end only.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="Bar magnet field lines are closed loops; a dashed closed surface around the N end has field lines entering where it cuts the magnet and leaving elsewhere">  
<title>(svg_diagram) Bar magnet: field lines form closed loops, so a closed surface around the N end has as much B entering as leaving</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5" color="currentColor">  
<rect x="200" y="140" width="240" height="40" />  
<line x1="320" y1="140" x2="320" y2="180" />  
<line x1="215" y1="150" x2="425" y2="150" marker-end="url(#arr)" />  
<line x1="215" y1="170" x2="425" y2="170" marker-end="url(#arr)" />  
<path d="M440 150 C520 150 540 60 320 60 C100 60 120 150 200 150" marker-end="url(#arr)" />  
<path d="M440 170 C520 170 540 260 320 260 C100 260 120 170 200 170" marker-end="url(#arr)" />  
<ellipse cx="400" cy="160" rx="85" ry="50" stroke-dasharray="6 4" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="16">  
<text x="255" y="166">S</text><text x="375" y="166">N</text>  
<text x="20" y="300" font-size="13">Dashed surface: B enters where the surface cuts the magnet (left side), leaves through the rest. Net flux = 0.</text>  
</g>  
</svg>

Notice three things. The lines outside run from N back to S. The lines inside the magnet run from S to N, so they *continue* through the metal. Every line is a closed loop with no beginning or end.

> [!question] Check the picture  
> Using the diagram, where do field lines cross the dashed surface *into* the enclosed region, and where *out of* it? Which should be larger, "in" or "out"?
>
> > [!check]- Answer & Why  
> > Lines enter on the left, where the surface slices through the magnet, and leave through the rest of the surface. Since each line is a closed loop, any line that enters must leave again. So "in" and "out" must match exactly.

**Stage 3: Abstract.** Chop any surface into small patches. For each patch, take $\vec B\cdot\Delta\vec A$, the amount of $\vec B$ pointing along the area vector, which is perpendicular to the patch. Add them all up. This is the **magnetic flux** through the surface:

$$
\Phi_B=\int \vec B\cdot d\vec A
$$

For a *flat* surface in a *uniform* field, this reduces to $\Phi_B = BA\cos\theta$, where $\theta$ is the angle between $\vec B$ and the area vector. The unit is the **weber**: $1\ \text{Wb}=1\ \text{T·m}^2$. For a *closed* surface, we use the same outward-pointing convention as in Gauss's law, so lines leaving count as positive and lines entering as negative. The invariant rule is

$$
\oint \vec B\cdot d\vec A = 0 \quad\text{for every closed surface}
$$

#### Worked Example 1: flux through a flat loop

**Problem.** A rectangular loop is 5.0 cm × 4.0 cm in a uniform field $B=0.20$ T. Find the flux when the area vector makes angle $\theta=0^\circ$, $60^\circ$, and $90^\circ$ with $\vec B$.

1. **Convert to SI first.** $A = 0.050\ \text{m}\times0.040\ \text{m}=2.0\times10^{-3}\ \text{m}^2$. *Why:* tesla is defined with metres, so centimetres would give a wrong-sized weber.
2. **$\theta=0^\circ$:** $\Phi=0.20\times2.0\times10^{-3}\times1=4.0\times10^{-4}$ Wb. *Why:* the field hits the surface head-on, so all of it pierces through.
3. **$\theta=60^\circ$:** $\cos60^\circ=0.5$, so $\Phi=2.0\times10^{-4}$ Wb. *Why:* only the component of $\vec B$ along the area vector pierces the surface. The rest slides sideways along it.
4. **$\theta=90^\circ$:** $\cos90^\circ=0$, so $\Phi=0$. *Why:* the field skims along the surface and nothing pierces it.
5. **Dimension check:** $\text{T}\cdot\text{m}^2=\text{Wb}$. ✔

#### Worked Example 2: a closed box in a uniform field

**Problem.** A closed box measures 0.10 m (along $x$) × 0.20 m (along $y$) × 0.30 m (along $z$) in a uniform $\vec B=0.50\ \text{T}\ \hat x$. Find the net flux out of the box.

1. **Faces perpendicular to $x$** each have area $0.20\times0.30=0.060\ \text{m}^2$.
2. **The $+x$ face.** The outward area vector is $+\hat x$, parallel to $\vec B$. Flux $=+0.50\times0.060=+0.030$ Wb (field leaving).
3. **The $-x$ face.** The outward area vector is $-\hat x$, antiparallel to $\vec B$. Flux $=-0.030$ Wb (field entering).
4. **The $\pm y$ and $\pm z$ faces.** Their area vectors are perpendicular to $\vec B$, so $\cos90^\circ=0$ and the flux is zero.
5. **Total:** $+0.030-0.030+0=0$. *Why:* what goes in one face comes out the opposite face.

A uniform field cancels this way trivially. The real content of the law is that the sum is *still* zero for the awkward, curving field of a magnet, even though no pair of faces cancels so neatly.

> [!question] Runnable check  
> Predict the printed "total" for this script, then run it in your head or in Python.
>
> 
>
```python
import numpy as np
B = np.array([0.20, 0.10, 0.30])   # tesla, uniform
a = 0.05                           # cube side, metres
faces = {"+x":[1,0,0], "-x":[-1,0,0], "+y":[0,1,0],
         "-y":[0,-1,0], "+z":[0,0,1], "-z":[0,0,-1]}
total = 0
for name, n in faces.items():
    flux = np.dot(B, n) * a**2     # B . (outward area vector)
    total += flux
    print(name, f"{flux:.2e} Wb")
print("total", total)
```
>
> > [!check]- Answer & Why  
> > Each face prints $\pm5.00\times10^{-4}$, $\pm2.50\times10^{-4}$, or $\pm7.50\times10^{-4}$ Wb, with the $+$ face positive and its partner negative. The total is `0.0`. Opposite faces have opposite outward area vectors, so their contributions cancel in pairs.

#### Faded Example 1: flux through a circular loop

A circular loop of radius 0.10 m sits in a uniform $B=0.40$ T, with the area vector at $30^\circ$ to $\vec B$.

**Step 1 (given).** $A=\pi r^2=\pi(0.10)^2=3.14\times10^{-2}\ \text{m}^2$.

> [!question] Step 2  
> Compute $\Phi_B=BA\cos\theta$ and give the unit.
>
> > [!check]- Answer & Why  
> > $\Phi_B=0.40\times3.14\times10^{-2}\times\cos30^\circ=0.40\times3.14\times10^{-2}\times0.866\approx1.09\times10^{-2}$ Wb. The cosine keeps only the part of $\vec B$ that pierces the loop. Without it you would overcount, which is the same error as ignoring the tilt.

#### Faded Example 2: a closed surface around the N end

A closed surface encloses only the N end of a bar magnet, as in the diagram. Field lines leave through its curved part with outward flux $+1.2\times10^{-4}$ Wb.

> [!question] Step 1  
> What is the flux through the flat disk where the surface slices through the magnet, and what is its sign?
>
> > [!check]- Answer & Why  
> > It is $-1.2\times10^{-4}$ Wb. The total must be zero, so the cut face must carry the opposite amount. The sign is negative because lines enter there, against the outward area vector. Those lines are the ones running through the magnet from S to N.

### First-Principles Mechanism & Misconceptions

**Why the net flux is zero.** Electric field lines can start on $+$ charges and stop on $-$ charges, so a surface around one charge has more lines leaving than entering. That gives Gauss's law $\oint\vec E\cdot d\vec A=q_{\text{enc}}/\varepsilon_0$. Magnetic field lines are different: wire currents make $\vec B$ circle *around* the wire, and a solenoid's lines loop through the core and back around the outside. Every line closes on itself. A closed surface therefore has each line enter and leave in equal measure. The mathematical statement is that **magnetism has no "magnetic charge" to enclose.**

**A **monopole** would be an isolated N or S pole**, a magnetic charge. If one existed, the right-hand side of the law would no longer be zero. Some theories predict monopoles. No experiment has ever found one.

**Where the two ends come from: ferromagnets as aligned atomic dipoles.** A **ferromagnet** (iron, nickel, cobalt) is a material that can be strongly magnetized. Every atom in it behaves like a tiny bar magnet, called an **atomic dipole**. This comes from electrons having a built-in magnetic property called *spin*. In iron, a quantum effect (we will not derive it) makes neighboring dipoles prefer to line up. Unmagnetized iron still has aligned patches, called *domains*, but they point in random directions and cancel out. Magnetizing the iron lines the patches up, so every tiny dipole contributes to a large field.

Inside the bar, billions of dipoles are lined up head to tail, each one's N end meeting the next one's S end, so those inner ends cancel. Only the two end *faces* are left uncancelled, and these are what we call the N and S poles. A "pole" is where the aligned dipoles stop, not a particle.

```mermaid
flowchart TD
  A["Bar: billions of aligned atomic dipoles"] --> B["Saw the bar in half"]
  B --> C["Each half still has aligned dipoles throughout"]
  C --> D["Each half has a new S face and a new N face"]
  D --> E["Two complete magnets, not one lone N and one lone S"]
```

**Boundary conditions.**

- *Tiny current loops are only a classical stand-in.* Picturing each atom as a miniature current loop gives the right dipole behavior (torque, field shape). Real electron spin is a quantum property, not a ball of charge circling.
- *Alignment can be destroyed.* Strong heating or hammering scrambles the dipoles, and the bar loses its magnetism.
- *The law is a fact about observation.* All measurements so far agree with $\oint\vec B\cdot d\vec A=0$. A discovered monopole would change the right-hand side to something nonzero.

#### Misconception 1: "Cutting a magnet isolates a north pole"

> [!question] Predict  
> You cut a bar magnet and one student says: "Now I have one piece that is all N and one that is all S." What evidence in this unit contradicts that?
>
> > [!check]- Answer & Why  
> > **Refute:** Filings and a compass show *both* ends of each piece attract and repel like poles, so each piece has an N and an S. **Repair:** The bar is aligned atomic dipoles. Cutting it separates groups of dipoles, but each group is still a row of N-to-S dipoles. The new faces appear where the row now ends. Isolating one pole would give a surface with net outward $\vec B$ flux, which the law forbids.

#### Misconception 2: "Field lines stop at the poles"

> [!question] Predict  
> Someone says the field lines start on the N pole and end on the S pole, as in the filings picture. Using a closed surface around the N end, explain why this is impossible.
>
> > [!check]- Answer & Why  
> > **Refute:** If lines started at N, a surface around that end would have lines only leaving, so $\oint\vec B\cdot d\vec A>0$, contradicting the law. **Repair:** The lines continue through the metal from S to N, and then re-emerge to loop back around outside. The filings pile at the ends only because the field is strongest where it leaves or enters the surface of the metal. The lines are not ending there.

### Contrasting Cases

| Case | Surface | Net outward flux | Why |
| --- | --- | --- | --- |
| A. $+q$ point charge | Sphere around it | $\oint\vec E\cdot d\vec A=q/\varepsilon_0\neq0$ | Lines start on the charge |
| B. Electric dipole ($+q,-q$) | Sphere around *only* $+q$ | Nonzero | Encloses a source |
| C. Bar magnet | Surface around *only* the N end | $\oint\vec B\cdot d\vec A=0$ | Lines enter through the cut and leave elsewhere |
| D. Long straight wire | Short can around a wire segment | $0$ | $\vec B$ circles the wire, parallel to the caps and tangent to the side |
| **Non-example** | **Open flat loop** in a field | $BA\cos\theta$, often $\neq0$ | Not a closed surface, so the law does not apply |

**Pair B and C.** A surface around only the $+q$ end of an electric dipole has nonzero net $\vec E$ flux. A surface around only the N end of a magnet has zero net $\vec B$ flux. The electric dipole has real separated charges. The magnet has no separated magnetic charges.

The rule is also **not** "flux is always zero." Case "Non-example" shows that flux through an *open* surface can be anything. Only *closed* surfaces give zero.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a bar magnet cut in half gives two magnets, using the idea of atomic dipoles and the closed-surface law.
>
> > [!check]- Answer & Why  
> > A bar magnet is made of many aligned atomic dipoles. A cut separates groups of dipoles, and each group is still a row of N-to-S dipoles, so each has its own two end faces. Equivalently, a surface around only one end would need net flux, but $\oint\vec B\cdot d\vec A=0$ says the lines must continue through the metal and re-enter.

> [!question] 2. Discrimination  
> Which of these has zero net flux? (a) $\vec E$ through a sphere around $+3\ \text{nC}$. (b) $\vec B$ through that same sphere. (c) $\vec B$ through a flat open loop tilted $40^\circ$ to a uniform field. (d) $\vec B$ through a closed box around the N end of a magnet.
>
> > [!check]- Answer & Why  
> > Only (b) and (d). (a) is $q/\varepsilon_0\ne0$. (c) is $BA\cos40^\circ\ne0$ because the surface is open. (b) and (d) are closed surfaces for $\vec B$, so the law applies.

> [!question] 3. Novel transfer  
> A closed "tin can" surface surrounds a short piece of a long straight current-carrying wire, with the wire along the can's axis. $\vec B$ circles the wire. Find the net flux through the can by direct reasoning, then check it against the law.
>
> > [!check]- Answer & Why  
> > At the flat caps, $\vec B$ is parallel to the cap's plane, so $\vec B\cdot d\vec A=0$. On the curved side, $\vec B$ is tangent to the surface, so again $\vec B\cdot d\vec A=0$. The total is zero, which agrees with the law. The wire's field never leaves or enters the can along the area vector because it circulates around the wire.

> [!question] 4. Spiral link to Gauss's law (ch01.it07/08)  
> A surface encloses only the $+q$ of an electric dipole. Why is the net $\vec E$ flux nonzero while a surface around only the N end of a magnet gives zero net $\vec B$ flux?
>
> > [!check]- Answer & Why  
> > Gauss's law says $\oint\vec E\cdot d\vec A=q_{\text{enc}}/\varepsilon_0$, and the surface encloses a real separated charge. There is no free magnetic charge to enclose, so the right-hand side for $\vec B$ is always zero. The aligned atomic dipoles inside the magnet make N and S *faces* but not isolated magnetic charges.

### Retention Anchors

**Primitives**

- Magnetic flux: $\Phi_B=\int\vec B\cdot d\vec A$, with $\Phi_B=BA\cos\theta$ for a flat surface in a uniform field. Unit: $1\ \text{Wb}=1\ \text{T·m}^2$.
- Closed surfaces use outward area vectors: lines leaving are positive, lines entering are negative.
- $\oint\vec B\cdot d\vec A=0$ for every closed surface.

**Causal edges**

- Field lines of $\vec B$ close on themselves, so they never start or stop, so whatever enters a closed surface also leaves.
- A ferromagnet is aligned atomic dipoles, so cutting it separates groups of dipoles, so each piece has new N and S faces.
- No free magnetic charge exists, so there is nothing for a closed surface to enclose, so net flux is zero (unlike $\vec E$ around a charge).

**Refuted misconceptions**

- Cutting does *not* isolate a pole. It makes two complete magnets.
- Field lines do *not* stop at the poles. They continue through the magnet from S to N.

**Boundary**

- No monopole has been observed. Tiny current loops are a classical stand-in for quantum spin. Zero net flux applies to closed surfaces only.
