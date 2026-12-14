## Circles, Helices & Crossed Fields

### Advance Organizer

**Goal.** Given a charged particle's charge $q$, mass $m$ and speed $v$, plus uniform fields, predict three things. How big is its circular orbit? How long does one lap take? Which speed passes straight through a region of crossed electric and magnetic fields?

**Three one-line refreshers.**

- **Circular motion (ch00.it05):** A force that stays perpendicular to the velocity bends the path without changing the speed. Moving on a circle of radius $r$ requires an inward net force of exactly $mv^2/r$.
- **Voltage (ch02.it01):** A charge $q$ that moves through a potential difference $\Delta V$ gains kinetic energy $q\,\Delta V$. The electric field is what speeds particles up.
- **Magnetic force (ch04.it01):** The force on a moving charge is $\vec F = q\,\vec v\times\vec B$. It is perpendicular to both $\vec v$ and $\vec B$, so it does no work.

**Terms used here.** A *uniform* field has the same size and direction everywhere in the region. *Perpendicular* means at $90^\circ$. A *vacuum* means no air to collide with.

**When this procedure applies.** Use it when the field is uniform, the speed is far below the speed of light, and radiation is ignored. Section 4 covers what happens when these fail.

**The procedure in four lines.**

1. Get the speed $v$, either given or from $q\,\Delta V=\tfrac12mv^2$.
2. Pick the force balance: magnetic force = centripetal force (orbit), or electric force = magnetic force (selector).
3. Solve for the one unknown.
4. Check units and scaling: does doubling $v$ do what the formula says?

**Constants used (stated defaults).** $e=1.602\times10^{-19}\ \text{C}$, $u=1.6605\times10^{-27}\ \text{kg}$ (atomic mass unit), $m_p=1.673\times10^{-27}\ \text{kg}$.

> [!question] Entry Prediction  
> Two identical protons enter the same uniform magnetic field $\vec B$ (pointing out of the page) in a vacuum. Both move perpendicular to $\vec B$. Proton 1 has speed $v$. Proton 2 has speed $2v$.  
> (a) Which circle is larger, and by what factor?  
> (b) Which proton finishes a full lap first?  
> (c) Does the magnetic force change either proton's speed?

> [!check]- Answer & Why  
> (a) Proton 2's circle is **twice** as large. (b) They finish a lap **at the same time**. (c) **No**, the speed stays constant for both.
>
> Why: the magnetic force is perpendicular to the motion, so it does no work and cannot change the speed. It only steers. The steering force $qvB$ grows with $v$, but a faster particle is also harder to bend, because it needs $mv^2/r$. Balancing the two gives $r\propto v$. A circle twice as wide has a circumference twice as long. Twice the distance at twice the speed takes the same time.
>
> This refutes both misconceptions. "Faster means a longer lap" fails because the circle grows exactly in step with the speed. "The field speeds the particle up" fails because the force does no work.

### Conceptual Why + Worked Example

#### Why the orbit is a circle, with radius $r=mv/(qB)$

The force $q\vec v\times\vec B$ is always sideways to the motion, so the speed never changes. The force also has constant size $qvB$, because $v$ and $B$ are constant and $\vec v\perp\vec B$. A constant-size force that is always perpendicular to the velocity is exactly what **uniform circular motion** needs. The magnetic force plays the role of the centripetal force:

$$
qvB=\frac{mv^2}{r}\quad\Longrightarrow\quad r=\frac{mv}{qB}
$$

This is the **cyclotron radius**. Read it as a trade-off. A heavier or faster particle is harder to turn, so $r$ grows. A larger charge or stronger field pulls harder, so $r$ shrinks.

#### Why the lap time does not depend on speed

One lap is one circumference divided by the speed:

$$
T=\frac{2\pi r}{v}=\frac{2\pi}{v}\cdot\frac{mv}{qB}=\frac{2\pi m}{qB}
$$

This is the **cyclotron period**. The $v$ cancels. Speed does not appear in $T$ at all, only mass, charge and field strength. Early particle accelerators called cyclotrons relied on this. A particle can keep gaining speed, and its lap time stays fixed.

#### Why $v=E/B$ passes undeflected

Now add an electric field $\vec E$ in the same region. The force is $\vec F=q(\vec E+\vec v\times\vec B)$. Arrange the fields so the two forces point in opposite directions. The particle then goes straight when they are equal:

$$
qE=qvB\quad\Longrightarrow\quad v=\frac{E}{B}
$$

This device is a **velocity selector**. Here $q$ and $m$ cancel, so it filters by speed only. Flip the sign of $q$ and both forces flip, so they still cancel.

(svg_diagram)  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 240" role="img" aria-label="Velocity selector: positive charge moving right, electric force up, magnetic force down, field B out of the page">

<title>Velocity selector crossed fields (svg_diagram)</title>  
<rect x="60" y="30" width="320" height="6" fill="currentColor" />  
<rect x="60" y="204" width="320" height="6" fill="currentColor" />  
<text x="64" y="24" font-size="12" fill="currentColor">− plate</text>  
<text x="64" y="226" font-size="12" fill="currentColor">+ plate</text>  
<line x1="90" y1="196" x2="90" y2="48" stroke="currentColor" stroke-dasharray="5 4" marker-end="url(#ah)" />  
<line x1="350" y1="196" x2="350" y2="48" stroke="currentColor" stroke-dasharray="5 4" marker-end="url(#ah)" />  
<text x="98" y="60" font-size="12" fill="currentColor">E (up)</text>  
<g stroke="currentColor" fill="none"><circle cx="160" cy="70" r="6" /><circle cx="280" cy="70" r="6" /><circle cx="160" cy="170" r="6" /><circle cx="280" cy="170" r="6" /></g>  
<g fill="currentColor"><circle cx="160" cy="70" r="1.8" /><circle cx="280" cy="70" r="1.8" /><circle cx="160" cy="170" r="1.8" /><circle cx="280" cy="170" r="1.8" /></g>  
<text x="292" y="74" font-size="12" fill="currentColor">B (out of page)</text>  
<circle cx="210" cy="120" r="7" fill="currentColor" />  
<text x="204" y="123" font-size="10" fill="Canvas" font-weight="bold">+</text>  
<line x1="220" y1="120" x2="300" y2="120" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="304" y="124" font-size="12" fill="currentColor">v</text>  
<line x1="210" y1="110" x2="210" y2="76" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="168" y="96" font-size="12" fill="currentColor">F_E = qE</text>  
<line x1="210" y1="130" x2="210" y2="164" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="168" y="150" font-size="12" fill="currentColor">F_B = qvB</text>  
</svg>

Check the direction with the right-hand rule. Take $\vec v=+\hat x$ and $\vec B=+\hat z$ (out of the page). Then $\hat x\times\hat z=-\hat y$, so the magnetic force on a positive charge points down. The electric force must point up, so $\vec E=+\hat y$. That puts the positive plate at the bottom, as drawn.

#### Adding motion along the field: the helix

Split $\vec v$ into a part $v_\perp$ perpendicular to $\vec B$ and a part $v_\parallel$ along $\vec B$. The cross product of parallel vectors is zero, so $v_\parallel$ feels **no** force and stays constant. Only $v_\perp$ is steered. The particle circles with $r=mv_\perp/(qB)$ while drifting along $\vec B$ at $v_\parallel$. The path is a **helix** (a corkscrew). The advance per lap, called the **pitch**, is $v_\parallel T$.

#### Worked example: a mass spectrometer

A **mass spectrometer** sorts ions by mass. Two singly charged ions ($q=+e$) have masses $12\,u$ and $14\,u$. Both start from rest and are accelerated through $\Delta V=2000\ \text{V}$. Each then enters a region with $B=0.50\ \text{T}$ perpendicular to its velocity and completes a half circle to a detector. By default, no selector is used here. Find where each lands and the lap time of the lighter ion.

**Step 1: speed from the electric stage.** The electric field does all the speeding up: $q\Delta V=\tfrac12mv^2$, so $v=\sqrt{2q\Delta V/m}$. For $m=12u=1.9926\times10^{-26}\ \text{kg}$:

$$
v=\sqrt{\frac{2(1.602\times10^{-19})(2000)}{1.9926\times10^{-26}}}=1.79\times10^{5}\ \text{m/s}
$$

*Why:* $v\ll c$, so the plain kinetic-energy formula is valid.

**Step 2: orbit radius.** $r=\dfrac{mv}{qB}=\dfrac{(1.9926\times10^{-26})(1.793\times10^{5})}{(1.602\times10^{-19})(0.50)}=0.0446\ \text{m}=4.46\ \text{cm}$.

*Why:* the magnetic force is the only inward force, so Step 1's speed feeds straight into the cyclotron radius.

**Step 3: unit check.** Tesla is $\text{kg}/(\text{C·s})$. So $\dfrac{\text{kg}\cdot\text{m/s}}{\text{C}\cdot\text{kg}/(\text{C·s})}=\text{m}$. ✔

**Step 4: the 14 u ion by scaling.** Substituting Step 1 into $r=mv/(qB)$ gives $r=\dfrac1B\sqrt{\dfrac{2m\Delta V}{q}}$. With $q$, $\Delta V$ and $B$ fixed, $r\propto\sqrt m$:

$$
r_{14}=4.46\ \text{cm}\times\sqrt{14/12}=4.82\ \text{cm}
$$

*Why:* heavier ions are slower to start and harder to bend, and both effects push $r$ outward.

**Step 5: landing separation.** A half circle lands at distance $2r$ from the entry slit. The 12 u ion lands at $8.92$ cm, the 14 u ion at $9.64$ cm, and they are separated by $\approx0.71$ cm. The instrument turns a mass difference into a distance.

**Step 6: period of the lighter ion.** $T=\dfrac{2\pi m}{qB}=\dfrac{2\pi(1.9926\times10^{-26})}{(1.602\times10^{-19})(0.50)}=1.56\times10^{-6}\ \text{s}$. The 14 u ion has $T\propto m$, so $T=1.82\ \mu\text{s}$.

**Runnable check.** The script computes $T$ as circumference divided by speed, independently of the formula, at three speeds.

```python
import math
e, u = 1.602e-19, 1.6605e-27

def orbit(m, q, v, B):
    r = m * v / (q * B)
    T = 2 * math.pi * r / v      # circumference / speed
    return r, T

m = 12 * u
for v in (1.0e5, 2.0e5, 4.0e5):
    r, T = orbit(m, e, v, 0.50)
    print(f"v={v:.1e} m/s  r={r*100:.2f} cm  T={T*1e6:.3f} us")
```

Output:

```
v=1.0e+05 m/s  r=2.49 cm  T=1.563 us
v=2.0e+05 m/s  r=4.98 cm  T=1.563 us
v=4.0e+05 m/s  r=9.95 cm  T=1.563 us
```

The radius doubles each time the speed doubles. The period does not move.

### Faded Example

Protons ($q=+e$, $m_p=1.673\times10^{-27}$ kg) travel along $+x$ through a velocity selector. The plates are $d=2.0$ cm apart with $800$ V across them. $\vec B=0.20$ T points out of the page ($+z$), perpendicular to $\vec E$.

**Step 1 (given).** The field between the plates is $E=\Delta V/d=800/0.020=4.0\times10^{4}\ \text{V/m}$, directed $+y$.

> [!question]  
> **Step 2.** Find the speed $v_0$ that passes undeflected.  
> **Step 3.** A proton enters at $3.0\times10^{5}$ m/s. Compute $F_E$ and $F_B$. Which way does it deflect?  
> **Step 4.** The protons that pass then enter a region with only $B=0.20$ T. Find their orbit radius.

> [!check]- Answer & Why  
> **Step 2:** $v_0=E/B=4.0\times10^{4}/0.20=2.0\times10^{5}$ m/s. Setting $qE=qvB$ cancels $q$.
>
> **Step 3:** $F_E=qE=(1.602\times10^{-19})(4.0\times10^{4})=6.4\times10^{-15}$ N, upward. $F_B=qvB=(1.602\times10^{-19})(3.0\times10^{5})(0.20)=9.6\times10^{-15}$ N, downward (from $\hat x\times\hat z=-\hat y$). The magnetic force wins, so the net force is $3.2\times10^{-15}$ N downward and the proton bends toward the lower plate. A proton slower than $v_0$ is deflected the other way, because $F_E$ wins.
>
> **Step 4:** $r=\dfrac{mv_0}{qB}=\dfrac{(1.673\times10^{-27})(2.0\times10^{5})}{(1.602\times10^{-19})(0.20)}=1.04\times10^{-2}$ m $=1.04$ cm. Use $v_0$, not $3.0\times10^{5}$ m/s, because only protons at $v_0$ get through.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Non-uniform $\vec B$ | $r$ changes along the path, so the orbit is no longer a circle | Treat $B$ as constant only over small stretches |
| Speed near $c$ | $T=2\pi m/(qB)$ fails. The particle behaves as if heavier, so laps lengthen | Stay at speeds $\ll c$; relativistic treatment is outside this unit |
| Radiation (accelerating charges emit energy) | Speed drops, so the orbit slowly spirals inward | Ignored here; matters for very fast, light particles such as electrons |
| Air present | Collisions scatter ions | Assume vacuum |
| $\vec E$, $\vec B$, $\vec v$ not mutually perpendicular | $qE$ and $qvB$ no longer point in opposite directions, so they cannot cancel | Check the geometry before using $v=E/B$ |
| Fields arranged so forces *add* | Nothing passes undeflected | Re-check the direction with $\vec v\times\vec B$ |
| Real selector slits have finite width | A narrow band of speeds near $E/B$ gets through, not exactly one | Treat $E/B$ as the centre of the band |
| Velocity has a component along $\vec B$ | Path is a helix, not a circle | Use only $v_\perp$ in $r$ and $T$ |

Two classic slips deserve names. Using $v$ in place of $v_\perp$ gives the wrong radius for a helix. Using the *total* speed in $r=mv/(qB)$ for a particle that moves at an angle to $\vec B$ has the same cause.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** An alpha particle ($q=2e=3.204\times10^{-19}$ C, $m=6.645\times10^{-27}$ kg) moves at $2.4\times10^{6}$ m/s perpendicular to a uniform $B=0.80$ T.  
> (a) Find its orbit radius and its period.  
> (b) If its speed is halved, what happens to $r$ and $T$?  
> (c) Does the field change its kinetic energy over one lap?

> [!check]- Answer & Why  
> (a) $r=\dfrac{mv}{qB}=\dfrac{(6.645\times10^{-27})(2.4\times10^{6})}{(3.204\times10^{-19})(0.80)}=0.0622$ m $=6.22$ cm. $T=\dfrac{2\pi m}{qB}=\dfrac{2\pi(6.645\times10^{-27})}{(3.204\times10^{-19})(0.80)}=1.63\times10^{-7}$ s $=163$ ns. As a check, $2\pi r/v=2\pi(0.0622)/(2.4\times10^{6})=1.63\times10^{-7}$ s. ✔
>
> (b) $r$ halves (to $3.11$ cm) because $r\propto v$. $T$ is unchanged because $v$ cancels out of $T$.
>
> (c) No. The magnetic force is always perpendicular to the motion, so it does zero work, and the kinetic energy stays constant.

> [!question]  
> **Transfer (helix).** A proton moves at $1.0\times10^{6}$ m/s at $30^\circ$ to a uniform field $B=0.10$ T. Find (a) the radius of the circular part of its path and (b) the pitch of the helix.

> [!check]- Answer & Why  
> Split the velocity: $v_\perp=v\sin30^\circ=5.0\times10^{5}$ m/s and $v_\parallel=v\cos30^\circ=8.66\times10^{5}$ m/s. Only $v_\perp$ is steered.
>
> (a) $r=\dfrac{mv_\perp}{qB}=\dfrac{(1.673\times10^{-27})(5.0\times10^{5})}{(1.602\times10^{-19})(0.10)}=0.0522$ m $=5.22$ cm.
>
> (b) $T=\dfrac{2\pi m}{qB}=6.56\times10^{-7}$ s. This does not depend on the angle. Pitch $=v_\parallel T=(8.66\times10^{5})(6.56\times10^{-7})=0.568$ m. In one lap the proton circles once and advances about $57$ cm along $\vec B$.
>
> The most common error is putting the full $v$ into $r$, which would give $10.4$ cm instead of $5.22$ cm.

### Retention Anchors

**Decision triggers**

| If you see... | Do this |
| --- | --- |
| Charge moving perpendicular to $\vec B$ only | Magnetic force = centripetal force, so $r=mv/(qB)$ and $T=2\pi m/(qB)$ |
| "Accelerated through $\Delta V$" | $v=\sqrt{2q\Delta V/m}$ first, then the orbit |
| Crossed $\vec E$ and $\vec B$, "undeflected" or "passes straight" | $qE=qvB$, so $v=E/B$ |
| Velocity at an angle to $\vec B$ | Split into $v_\perp$ and $v_\parallel$; helix with pitch $v_\parallel T$ |

**Invariants**

- Magnetic force does no work, so speed and kinetic energy stay constant in a pure $\vec B$ region.
- $T=2\pi m/(qB)$ contains no $v$. Orbit size scales with speed, and lap time does not.
- Only electric fields change a charged particle's speed. Magnetic fields change its direction.
- For ions with the same $q$, $\Delta V$ and $B$, $r\propto\sqrt m$.

**Error traps**

- Believing "faster means longer lap time". The circle grows in step with the speed.
- Believing "$\vec B$ accelerates the particle". It only turns the particle.
- Using the total speed instead of $v_\perp$ for an angled entry.
- Forgetting to check that the electric and magnetic forces actually point in opposite directions.
- Using the right-hand rule for a positive charge on a negative one. The force reverses for $q<0$.

Next unit (ch04.it03) applies the same right-hand-rule force to current loops and their torques.
