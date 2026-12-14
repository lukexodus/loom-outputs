## Conductors in Electrostatic Equilibrium

### Advance Organizer

**Where this fits.** You now have two tools. Gauss's law links flux to enclosed charge, and potential links $\Delta V$ to the field along a path. Both so far described charges sitting in empty space. Real charge usually sits on metal objects. This unit asks what metal does to the field and potential, and where charge placed on metal ends up.

**One-sentence refreshers:**

- **ch01.it02:** A *conductor* (copper, aluminum) has charges that are free to move through it, while an insulator holds its charge in place.
- **ch01.it08:** Gauss's law says the net flux through any closed imaginary surface equals (enclosed charge)/$\varepsilon_0$.
- **ch02.it02:** $\Delta V = -\int \vec E\cdot d\vec l$, so if $\vec E = 0$ along a path, the potential does not change along it.

**New terms, defined now:**

- **Electrostatic equilibrium:** every charge has stopped moving. Metal reaches this so fast that we treat it as instant.
- **Excess charge:** charge beyond what exactly balances the fixed positive atomic cores. A neutral metal has zero excess charge.
- **Equipotential:** a region or surface where $V$ has the same value at every point.

**Four ideas (all from one sentence).** The one sentence is: *mobile charges keep moving until the net force on each is zero.* The four ideas are zero field inside conducting material, excess charge on surfaces, the conductor as an equipotential, and electrostatic shielding.

---

> [!question] Entry Prediction  
> A hollow metal can is shaped like a spherical shell, with inner radius 0.08 m and outer radius 0.10 m. It is **neutral and ungrounded**. A small ball carrying $+3.0$ nC hangs at the center of the cavity without touching the metal, and the can is closed.
>
> 1. How much charge ends up on the inner wall and on the outer wall of the shell?
> 2. Is there an electric field *outside* the can, at $r = 0.20$ m? Commit to "yes" or "no" before reading on.

> [!check]- Answer & Why
>
> 1. The inner wall gets $-3.0$ nC and the outer wall gets $+3.0$ nC.
> 2. Yes. The field outside is about $6.7\times10^2$ N/C pointing outward, exactly what a lone $+3.0$ nC charge would produce there.
>
> **Why:** The inner wall must cancel the enclosed charge so that the field *within the metal* is zero, and the neutral shell must then push the opposite charge to its outer surface. The outer surface is a charged surface, so it makes a field outside. Section 4 derives this step by step. A common first guess is "no field outside," which is wrong for an ungrounded can.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: extra electrons on a copper ball

Picture a solid copper ball on an insulating stand. You touch extra electrons onto one spot. Trace what happens:

1. Electrons repel each other, so each extra electron feels a force $q\vec E$ from the others.
2. Electrons in metal are free to move, so by Newton's second law they accelerate away from each other.
3. They cannot leave the ball, because the air around it is an insulator. They spread out and settle at the outer boundary.
4. Motion stops only when every mobile charge feels zero net force. Since $\vec F = q\vec E$, that means $\vec E = 0$ at every point in the metal.

The "no field inside" rule is a stopping condition, not an assumption. If $\vec E$ were nonzero at any interior point, a mobile charge there would feel a force and move, which means we would not be at equilibrium yet.

#### Representational: what is true where

| Place (charged ball) | $E$ | $V$ | Excess charge |
| --- | --- | --- | --- |
| Deep inside the metal | 0 | $V_0$ | none |
| Just under the surface | 0 | $V_0$ | none |
| On the surface | jumps from 0 to nonzero | $V_0$ | *all of it* |
| Just outside | nonzero, perpendicular to the surface | slightly below $V_0$, decreasing outward | none |
| Far away | small | $\to 0$ | none |

#### Abstract: the rules and how they connect

```mermaid
flowchart TD
    A["Mobile charge feels force qE"] --> B["If E is not 0 in the metal, charge keeps moving"]
    B --> C["At rest: E = 0 everywhere inside the metal"]
    C --> D["Gauss surface just inside the metal: flux = 0, enclosed charge = 0"]
    D --> E["Excess charge sits on the surface"]
    C --> F["Delta V = minus integral of E dot dl = 0 along any path inside"]
    F --> G["Whole conductor is one potential V0"]
    G --> H["E just outside is perpendicular to the surface"]
    G --> I["Charge-free cavity: no place for field lines to start or end"]
    I --> J["Shielding: E = 0 in an empty cavity"]
```

**Why "perpendicular to the surface"?** Suppose $\vec E$ just outside had a component *along* the surface. Then $V$ would change along the surface, contradicting one constant $V_0$. That component would also push surface charge sideways, so the charge would not be at rest.

---

#### Worked Example 1: a charged conducting sphere, with numbers

**Given:** A solid conducting sphere has radius $R = 0.10$ m and excess charge $Q = +2.0$ nC $= 2.0\times10^{-9}$ C. We use $k = 8.99\times10^9\ \mathrm{N\,m^2/C^2}$ and $V=0$ at infinity.

**Find:** $E$ and $V$ at the center, at $r=0.05$ m, at the surface, and at $r = 0.30$ m.

**Step 1: compute the shared factor.** $kQ = (8.99\times10^9)(2.0\times10^{-9}) = 17.98 \approx 18.0\ \mathrm{N\,m^2/C}$.

**Step 2: inside ($r<R$).** $E=0$ because the metal is in equilibrium. Gauss agrees: a sphere of radius 0.05 m encloses no charge, because all the charge sits on the surface.

**Step 3: outside ($r\ge R$).** By spherical symmetry, charge spreads evenly over the sphere's surface. A Gaussian sphere of radius $r$ encloses all of $Q$, so $E = kQ/r^2$.

- At the surface: $E = 17.98/(0.10)^2 = 1798 \approx 1.80\times10^3$ N/C.
- At $r=0.30$ m: $E = 17.98/(0.30)^2 \approx 2.0\times10^2$ N/C.
- *Unit check:* $\mathrm{N\,m^2/C^2}\cdot \mathrm{C}/\mathrm{m^2} = \mathrm{N/C}$ ✓.

**Step 4: potential.**

- At $r=0.30$ m: $V = kQ/r = 17.98/0.30 \approx 60$ V.
- At the surface: $V = kQ/R = 17.98/0.10 \approx 180$ V.
- Inside: $E=0$ means $V$ does not change, so $V = 180$ V everywhere inside, including the center.

**Step 5: sanity check.** $V$ is continuous across the surface (180 V on both sides), while $E$ jumps from 0 to 1798 N/C. The potential's slope just outside is $-kQ/R^2 = -1798$ V/m, matching $E = -$slope ✓.

Now check it by running code. Read it first, then predict.

```python
k = 8.99e9      # N·m²/C²
Q = 2.0e-9      # C
R = 0.10        # m, sphere radius

def E(r):
    return 0.0 if r < R else k*Q/r**2

def V(r):
    return k*Q/R if r < R else k*Q/r

for r in [0.02, 0.05, 0.10, 0.20, 0.30]:
    print(f"r={r:.2f} m  E={E(r):7.1f} N/C  V={V(r):6.1f} V")
```

> [!question] Predict the printout  
> Before running, predict the $E$ and $V$ values for $r = 0.02$, $0.10$ and $0.20$ m. Which column is constant for small $r$?

> [!check]- Answer & Why
>
> 
>
```
r=0.02 m  E=    0.0 N/C  V= 179.8 V
r=0.05 m  E=    0.0 N/C  V= 179.8 V
r=0.10 m  E= 1798.0 N/C  V= 179.8 V
r=0.20 m  E=  449.5 N/C  V=  89.9 V
r=0.30 m  E=  199.8 N/C  V=  59.9 V
```
>
> $V$ is constant (179.8 V) for every $r \le R$ because $E=0$ there, so nothing changes the potential. Outside, $E$ falls as $1/r^2$ (doubling $r$ from 0.10 to 0.20 divides $E$ by 4) and $V$ falls as $1/r$ (it halves).

---

#### Faded Example A: your turn for steps 2–4

A conducting sphere has $R = 0.20$ m and $Q = +8.0$ nC.

**Step 1 (given):** $kQ = (8.99\times10^9)(8.0\times10^{-9}) \approx 71.9\ \mathrm{N\,m^2/C}$.

> [!question] Complete the example  
> 2. Find $V$ at the surface.  
> 3. Find $V$ at the center.  
> 4. Find $E$ just outside the surface. Then check whether $E = V/R$ at the surface.

> [!check]- Answer & Why  
> 2. $V = kQ/R = 71.9/0.20 \approx 360$ V.  
> 3. $V \approx 360$ V. The whole conductor is one potential, because $E=0$ inside means $-\int E\,dl = 0$ along any path to the center.  
> 4. $E = kQ/R^2 = 71.9/0.04 \approx 1.80\times10^3$ N/C. Also $V/R = 360/0.20 = 1800$ N/C ✓.
>
> The relation $E = V/R$ at the surface is specific to a sphere, because $kQ/R^2 = (kQ/R)/R$.

---

### First-Principles Mechanism & Misconceptions

#### Worked Example 2: the hollow can (the anchor case)

**Setup:** The same can as in the Entry Prediction: neutral shell with inner radius $a=0.08$ m and outer radius $b=0.10$ m, and a $q=+3.0$ nC ball at the center. Here $kq = (8.99\times10^9)(3.0\times10^{-9}) \approx 27.0\ \mathrm{N\,m^2/C}$.

**Step 1: field inside the metal.** The metal wall is in equilibrium, so $E=0$ for $0.08 < r < 0.10$ m.

**Step 2: inner wall charge.** Draw an imaginary Gaussian sphere of radius 0.09 m, *inside the metal*. Its flux is zero because $E=0$ everywhere on it. So the charge it encloses is zero. It encloses the ball ($+3.0$ nC) plus whatever sits on the inner wall:

$$
+3.0\ \text{nC} + q_{\text{inner}} = 0 \;\Rightarrow\; q_{\text{inner}} = -3.0\ \text{nC}.
$$

In causal terms, the ball's field tugs the metal's mobile electrons toward the inner wall until they cancel the field inside the metal. This is charging by induction, as in ch01.it02.

**Step 3: outer wall charge.** The shell started neutral and nothing was added or removed, so by conservation of charge $q_{\text{inner}} + q_{\text{outer}} = 0$. Therefore $q_{\text{outer}} = +3.0$ nC.

**Step 4: fields in each region.**

- Cavity, $r = 0.05$ m: the enclosed charge is $+3.0$ nC, so $E = 27.0/(0.05)^2 \approx 1.08\times10^4$ N/C, outward.
- In the metal: $E = 0$.
- Outside, $r = 0.20$ m: the enclosed total is $+3.0 - 3.0 + 3.0 = +3.0$ nC, so $E = 27.0/(0.20)^2 \approx 6.7\times10^2$ N/C, outward.

The diagram below shows where everything sits.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="-220 -180 440 360" width="440" height="360" role="img" aria-label="Hollow metal shell with a positive charge at its center, negative charge on the inner wall, positive charge on the outer wall">  
<title>Hollow metal shell with charge inside (svg_diagram)</title>  
<path d="M-112,0 a112,112 0 1,0 224,0 a112,112 0 1,0 -224,0 M-84,0 a84,84 0 1,0 168,0 a84,84 0 1,0 -168,0" fill="`#9aa5b1`" fill-opacity="0.5" fill-rule="evenodd" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" fill="none">  
<line x1="14" y1="0" x2="62" y2="0" />  
<line x1="9.9" y1="-9.9" x2="43.8" y2="-43.8" />  
<line x1="0" y1="-14" x2="0" y2="-62" />  
<line x1="-9.9" y1="-9.9" x2="-43.8" y2="-43.8" />  
<line x1="-14" y1="0" x2="-62" y2="0" />  
<line x1="-9.9" y1="9.9" x2="-43.8" y2="43.8" />  
<line x1="0" y1="14" x2="0" y2="62" />  
<line x1="9.9" y1="9.9" x2="43.8" y2="43.8" />  
<line x1="136" y1="0" x2="162" y2="0" />  
<line x1="96.2" y1="-96.2" x2="114.6" y2="-114.6" />  
<line x1="0" y1="-136" x2="0" y2="-162" />  
<line x1="-96.2" y1="-96.2" x2="-114.6" y2="-114.6" />  
<line x1="-136" y1="0" x2="-162" y2="0" />  
<line x1="-96.2" y1="96.2" x2="-114.6" y2="114.6" />  
<line x1="0" y1="136" x2="0" y2="162" />  
<line x1="96.2" y1="96.2" x2="114.6" y2="114.6" />  
</g>  
<circle cx="0" cy="0" r="10" fill="`#d9534f`" />  
<text x="0" y="0" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#fff">+</text>  
<g font-size="16" text-anchor="middle" dominant-baseline="central" fill="currentColor">  
<text x="74" y="0">−</text><text x="52.3" y="-52.3">−</text><text x="0" y="-74">−</text><text x="-52.3" y="-52.3">−</text>  
<text x="-74" y="0">−</text><text x="-52.3" y="52.3">−</text><text x="0" y="74">−</text><text x="52.3" y="52.3">−</text>  
<text x="124" y="0">+</text><text x="87.7" y="-87.7">+</text><text x="0" y="-124">+</text><text x="-87.7" y="-87.7">+</text>  
<text x="-124" y="0">+</text><text x="-87.7" y="87.7">+</text><text x="0" y="124">+</text><text x="87.7" y="87.7">+</text>  
</g>  
<g font-size="12" fill="currentColor">  
<text x="-212" y="-166">Gray band = metal wall, E = 0 inside it</text>  
<text x="-212" y="-150">Inner wall: induced −3.0 nC</text>  
<text x="-212" y="-134">Outer wall: +3.0 nC</text>  
</g>  
</svg>

The key point is that no field line enters the gray band. Lines start on the $+$ ball and end on the inner wall's $-$ charges. Fresh lines start on the outer wall's $+$ charges and spread outward.

> [!question] Faded Example B: ground the can  
> Now connect the shell to the ground with a wire, so charge can flow between the shell and the Earth (Earth is the $V=0$ reference). Predict the final inner-wall charge, outer-wall charge, and $E$ at $r=0.20$ m. *Hint:* before grounding, the shell's potential is $kq/b = 27.0/0.10 \approx 270$ V.

> [!check]- Answer & Why  
> Inner wall: $-3.0$ nC. Outer wall: $0$. $E$ at 0.20 m: $0$.
>
> **Why:** The inner wall *must* stay at $-3.0$ nC, since the Gauss argument inside the metal still applies. The shell was at about $+270$ V, but the ground holds it at 0 V. So electrons flow from the Earth onto the outer surface until the $+3.0$ nC there is neutralized. Now the total charge enclosed by a sphere outside the can is $+3.0 - 3.0 = 0$, so $E=0$ outside, and the shell sits at 0 V, consistent with the ground. [Inference: the same holds for a can of any shape. We accept it without proof here.] This is why a grounded shell hides its contents, and an ungrounded one does not.

---

#### Shielding: the other direction

**Shielding** means the empty space inside a closed metal shell is cut off from charges outside it. Here is why it works.

1. Place a charge outside a metal shell with an *empty* cavity. The shell's mobile charges shift (the near side goes negative, the far side positive), until $E=0$ in the metal.
2. The shell is one conductor, so its outer surface and its cavity wall share one potential $V_0$.
3. Suppose a field existed in the cavity. Field lines need a start and an end. With no charge in the cavity, they could only run from one spot on the cavity wall to another.
4. Moving along such a line, $V$ would change, since $\Delta V = -\int E\,dl \neq 0$. But the wall is a single potential, which is a contradiction.
5. Therefore $E=0$ everywhere in an empty cavity, whatever sits outside.

This is why a car body or a metal mesh cage protects its occupants from static outside fields.

---

#### Misconception 1: "E = 0 inside because a metal contains no charges"

> [!question] Predict  
> Copper holds about $10^{23}$ mobile electrons per cubic centimeter. Suppose you place a block of copper in a field of 1000 N/C. What is $E$ *inside* the block once things settle, and what would it be if the metal truly contained no charges?

> [!check]- Answer & Why  
> Inside the real copper: $E=0$. Inside a charge-free "block" (like air or vacuum): $E = 1000$ N/C, unchanged.
>
> **Refute:** Metal is packed with charge. The zero is a *net* result of the mobile electrons rearranging in response to the field.  
> **Repair:** Electrons shift toward one face of the block until the surface charge they leave behind produces a field of exactly $-1000$ N/C inside. Together with the outside field, the net is zero. The field vanishes *because* charges are plentiful and mobile, not because they are absent.

#### Misconception 2: "An ungrounded metal shell hides an enclosed charge from the outside"

> [!question] Predict  
> You hold a $+3.0$ nC charge inside a closed, ungrounded metal can and bring a small test charge near the outside of the can. Does it feel a force?

> [!check]- Answer & Why  
> Yes. It is pushed away, with a field of about $6.7\times10^2$ N/C at 0.20 m (for the spherical can above).
>
> **Refute:** The can's metal does cancel the field *within its own wall*. But the inner wall's induced $-3.0$ nC forces a $+3.0$ nC charge onto the outer surface, and that charge makes a field outside.  
> **Repair:** Shielding protects the *cavity from the outside*. It does not hide the contents from the outside, unless the shell is grounded (Faded Example B). [Inference: for a spherical shell, the outside field is the same wherever the charge sits inside. This is a standard result we state without proof.]

---

**Boundary conditions (when this breaks).**

- **Static equilibrium only.** If something keeps pushing charge steadily along a metal wire (ch03), the charge is *not* at rest and $E$ inside the metal is *not* zero.
- **Rapidly changing fields** are not covered by this argument. Static shielding is exact only for static situations.
- **Equipotential does not mean zero potential.** The ball in Worked Example 1 sat at 180 V, with $E=0$ inside.
- **The shape caveat:** the excess charge is *not* spread evenly on every shape. A sphere's symmetry makes it uniform. A lopsided blob's charge is uneven (see Exit Check 4).

---

### Contrasting Cases

| Case | Where is the charge? | $E$ in the material | $E$ in the cavity | $E$ outside |
| --- | --- | --- | --- | --- |
| **A.** Solid conducting sphere, $+2.0$ nC, $R=0.10$ m | all on the surface, evenly | 0 | none | $kQ/r^2$: $1.80\times10^3$ N/C at surface |
| **B.** Neutral hollow shell, $+3.0$ nC at center | $-3.0$ nC inner wall, $+3.0$ nC outer wall | 0 | $kq/r^2$ outward ($1.08\times10^4$ N/C at 0.05 m) | $kq/r^2$ ($6.7\times10^2$ N/C at 0.20 m) |
| **C.** Neutral hollow shell, *empty* cavity, $+3.0$ nC charge placed outside | near side $-$, far side $+$, total 0 | 0 | **0 everywhere** | distorted: lines end and start on the outer surface |
| **Non-example D.** Plastic (insulating) sphere, $+2.0$ nC spread through the volume, $R=0.10$ m | stuck throughout the volume | **not 0**: $kQr/R^3 = 900$ N/C at $r=0.05$ m | n/a | same as A |

**What to notice:**

- **A vs. D** look identical from outside, but inside they differ (0 vs. 900 N/C). "$E=0$" depends on charge *mobility*, not on how much charge there is.
- **B vs. C** are both shells, but in B the charge is inside and the outside field exists, while in C the charge is outside and the cavity field is zero. Shielding has a direction.
- In A, B and C, a surface (never the bulk) carries the net charge that matters.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from "mobile charge feels $q\vec E$," write the causal chain that leads to (a) $E=0$ in a conductor at equilibrium and (b) no net charge in its bulk.

> [!check]- Answer & Why  
> (a) If $E\neq0$ at any interior point, mobile charge there feels $q\vec E\neq0$ and accelerates, so the system is not at rest. At rest, therefore, $E=0$ everywhere in the metal.  
> (b) Pick any Gaussian surface lying entirely inside the metal. $E=0$ on it, so the flux is zero, so by Gauss's law the enclosed charge is zero. Any excess charge must therefore sit at the surface (or on a cavity wall).

> [!question] 2. Discrimination  
> Which points have $E=0$ in a static situation? (i) inside a solid copper ball carrying $+5$ nC; (ii) inside a plastic ball carrying $+5$ nC spread through its volume, halfway to the surface; (iii) the middle of an empty cavity inside a thick aluminum shell, with a $+5$ nC charge just outside the shell; (iv) inside a metal wire in which something keeps pushing charge steadily along.

> [!check]- Answer & Why  
> **(i) and (iii).**  
> (i) is the basic conductor rule. (iii) is shielding.  
> (ii) fails because the plastic's charge is stuck in place, so nothing rearranges to cancel the field, and the interior field is nonzero (like case D).  
> (iv) fails because charge is still being pushed, so we are not at equilibrium. The field inside the wire is not zero (ch03).

> [!question] 3. Novel transfer  
> A **neutral** conducting spherical shell has inner radius 0.20 m and outer radius 0.30 m. A $-6.0$ nC point charge sits at its center. Find (a) the charge on the inner and outer surfaces, (b) $E$ at $r=0.10$, $0.25$ and $0.50$ m (magnitude and direction), and (c) $V$ at $r=0.30$ m and $r=0.25$ m, with $V=0$ at infinity. Use $k=8.99\times10^9\ \mathrm{N\,m^2/C^2}$.

> [!check]- Answer & Why  
> (a) A Gaussian sphere in the metal must enclose zero: $-6.0 + q_{\text{inner}} = 0$, so $q_{\text{inner}} = +6.0$ nC. The shell is neutral overall, so $q_{\text{outer}} = -6.0$ nC.  
> (b) $kq = (8.99\times10^9)(6.0\times10^{-9}) = 53.94\ \mathrm{N\,m^2/C}$ (using the magnitude).
>
> - $r=0.10$ m (cavity): $E = 53.94/0.01 \approx 5.4\times10^3$ N/C, pointing *inward*, toward the negative charge.
> - $r=0.25$ m (in the metal): $E=0$.
> - $r=0.50$ m (outside): the enclosed total is $-6.0+6.0-6.0 = -6.0$ nC, so $E = 53.94/0.25 \approx 2.2\times10^2$ N/C, inward.
>
> (c) Outside the shell the total enclosed charge is $-6.0$ nC, so $V(0.30) = -53.94/0.30 \approx -180$ V. The metal is one equipotential, so $V(0.25) \approx -180$ V as well.

> [!question] 4. Spiral link (ch01.it09 symmetry shortcuts, ch01.it02 induced charge)  
> A pear-shaped, lopsided metal blob carries $+Q$ on an insulating stand. Which statements still hold? (i) $E=0$ inside the metal; (ii) the charge is spread uniformly over the surface; (iii) the whole blob is at one potential; (iv) outside, $E = kQ/r^2$ measured from the blob's center.

> [!check]- Answer & Why  
> **(i) and (iii) hold; (ii) and (iv) fail.**  
> (i) and (iii) come straight from "mobile charge settles until the net force is zero," which does not depend on shape. (ii) and (iv) depended on *spherical symmetry*, the same shortcut that made Gauss's law easy in ch01.it09. On a lopsided shape no Gaussian surface gives a constant $E$, so the symmetry shortcut disappears, and the charge gathers unevenly (more where the surface is sharply curved). [Inference: we accept that last detail without derivation.] The redistribution itself is the same mechanism as charging by induction in ch01.it02.

---

### Retention Anchors

**Lean primitives**

- Equilibrium means the net force on every mobile charge is zero, so $E=0$ at every point inside conducting material.
- A conductor is a single equipotential: $V$ is constant throughout the metal and over its surface, but need not be zero.
- Just outside a conductor's surface, $\vec E$ is perpendicular to the surface.

**Causal edges**

- Mobile charge + $q\vec E$ $\Rightarrow$ charge moves until $E=0$ inside.
- $E=0$ inside + Gauss $\Rightarrow$ no net bulk charge $\Rightarrow$ excess charge on surfaces. A cavity holding charge $q$ puts $-q$ on its wall.
- $E=0$ inside + $\Delta V=-\int \vec E\cdot d\vec l$ $\Rightarrow$ equipotential.
- Equipotential + no charge in cavity $\Rightarrow$ no field in cavity (shielding). Outside charges cannot reach in.

**Refuted misconceptions**

- *Wrong:* "$E=0$ because metal has no charges." *Right:* it holds because it has plenty of *mobile* charge, which rearranges to cancel the field.
- *Wrong:* "An ungrounded shell hides what's inside." *Right:* the inner wall's $-q$ forces $+q$ onto the outer surface, so the field outside survives. Only grounding removes it.

**Boundary:** static equilibrium only. Where charge keeps flowing (ch03), $E$ inside the metal is not zero.
