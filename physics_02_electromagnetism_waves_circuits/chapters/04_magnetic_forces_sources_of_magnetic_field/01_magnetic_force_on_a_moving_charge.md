## Magnetic Force on a Moving Charge

### Advance Organizer

**Where this fits.** Chapters 1 to 3 gave you one force on a charge: the electric force $q\vec E$. It acts on any charge, moving or not, and it points along the field. This chapter adds a second force with a different character. It acts only on charges that are *moving*, and it pushes them *sideways*.

**The problem it solves.** Hold a bar magnet next to an old picture-tube TV and the image warps. The electrons in the beam are being bent by something that is not an electric field. This unit gives you a rule for predicting which way a charge bends and when it does not bend at all.

**What you will add (three ideas):**

| New idea | One-line meaning |
| --- | --- |
| Magnetic field $\vec B$ | A second vector at every point in space, defined by the sideways force it exerts on moving test charges |
| Lorentz force $q(\vec E + \vec v\times\vec B)$ | The total electromagnetic force on a point charge, electric part plus magnetic part |
| Magnetic force does no work | The magnetic part changes a charge's direction but never its speed |

**Scope.** This unit treats $\vec B$ as *given*, the way early in Chapter 1 you were handed an $\vec E$. What *creates* $\vec B$ is the subject of later units. Following the curved path itself is the next unit's job.

> **Refresher: the dot product (ch00.it06).** $\vec a\cdot\vec b$ measures how much of one vector lies along the other. It is zero when they are perpendicular.
>
> **Refresher: the cross product (ch00.it06).** $\vec a\times\vec b$ is a vector perpendicular to both $\vec a$ and $\vec b$. Its direction comes from the right-hand rule, and its size is $ab\sin\theta$.
>
> **Refresher: the electric field (ch01.it04).** $\vec E$ is the force per unit test charge at a point, so a charge $q$ there feels $\vec F = q\vec E$.

---

> [!question] Entry Prediction  
> An electron beam travels left to right across your view (call right $+x$, up $+y$, toward you $+z$). A magnet outside the vacuum tube makes a steady field that points straight out of the page, toward you, everywhere the beam passes. Commit to answers before reading on.
>
> 1. Does the beam bend up, bend down, speed up, slow down, or go straight?
> 2. Replace the electrons with protons moving the same way. What changes?
> 3. Now aim the beam straight toward you, along the field direction. What happens?

> [!check]- Answer & Why
>
> 1. The beam bends **up** ($+y$), and its speed is unchanged.
> 2. Protons bend **down**, the opposite way, by the same amount if speed and field are the same.
> 3. **Nothing happens.** The beam goes straight.
>
> The reasons are the rule $\vec F = q\,\vec v\times\vec B$ and its consequences, which you will build next. The sideways deflection, the sign flip, and the zero force along $\vec B$ all come out of one cross product.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an electron beam and a bar magnet

An old cathode-ray tube (CRT) fires electrons from a gun on the left to a screen on the right. With a bar magnet held beside it, experimenters see the following. These are observed facts of nature, not yet explained.

- The beam deflects **sideways**, at right angles both to its own direction and to the magnet's field.
- Reversing the magnet end for end reverses the deflection.
- A stronger magnet gives a bigger deflection.
- A beam moving along the field lines is not deflected.
- Positive charges deflect opposite to negative ones.

(The magnet's field outside it loops from its north pole around to its south pole. A magnet held near an old color CRT warps the picture and can leave lasting color stains.)

**Worked Example 1: a full trace.** An electron moves at $v = 2.0\times10^{6}$ m/s in the $+x$ direction through a uniform field $B = 0.010$ T pointing $+z$ (out of the page). Find the force.

Defaults: lab-fixed right-handed axes ($\hat x\times\hat y = \hat z$), $e = 1.6\times10^{-19}$ C, $m_e = 9.11\times10^{-31}$ kg.

1. **Identify the pieces.** $q = -1.6\times10^{-19}$ C, $\vec v = v\,\hat x$, $\vec B = B\,\hat z$. *Why:* the rule needs all three vectors, and the sign of $q$ matters.
2. **Direction of $\vec v\times\vec B$.** Point your right-hand fingers along $+x$ and curl them toward $+z$. Your thumb points down the page, $-\hat y$. *Why:* $\hat x\times\hat z = -\hat y$.
3. **Apply the charge sign.** $q$ is negative, so $\vec F$ points *opposite* to $\vec v\times\vec B$, which is **up** ($+\hat y$). *Why:* $\vec F = q(\vec v\times\vec B)$ flips for negative $q$.
4. **Magnitude.** $\vec v\perp\vec B$, so $\sin\theta = 1$:

$$
|\vec F| = |q|\,v\,B = (1.6\times10^{-19})(2.0\times10^{6})(0.010) = 3.2\times10^{-15}\ \text{N}
$$

5. **Acceleration.** $a = F/m_e = 3.2\times10^{-15}/9.11\times10^{-31} \approx 3.5\times10^{15}$ m/s², directed up.
6. **Sanity check.** The electron's weight is about $8.9\times10^{-30}$ N, so the magnetic force is about $4\times10^{14}$ times larger. Gravity is irrelevant for beams like this, which is why we ignore it.

#### Representational: directions at a glance

(svg_diagram) Same velocity, same field, opposite charges, opposite deflection.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" font-family="sans-serif" font-size="14">  
<title>(svg_diagram) Force on an electron and on a proton moving right through a field pointing out of the page</title>  
<text x="160" y="20" text-anchor="middle">Electron (q &lt; 0): F points UP</text>  
<text x="480" y="20" text-anchor="middle">Proton (q &gt; 0): F points DOWN</text>  
<line x1="320" y1="30" x2="320" y2="280" stroke="currentColor" stroke-opacity="0.3" />  
<g transform="translate(30 50)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(30 150)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(30 250)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(290 50)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(290 150)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(290 250)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(350 50)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(350 150)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(350 250)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(610 50)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(610 150)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><g transform="translate(610 250)"><g><circle r="9" fill="none" stroke="currentColor" stroke-opacity="0.5" /><circle r="2.5" fill="currentColor" fill-opacity="0.5" /></g>  
</g><circle cx="110" cy="150" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="110" y="155" text-anchor="middle">−</text>  
<line x1="122" y1="150" x2="235" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="240" y="145">v</text>  
<line x1="110" y1="138" x2="110" y2="65" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="122" y="85">F</text>  
<circle cx="430" cy="150" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="430" y="155" text-anchor="middle">+</text>  
<line x1="442" y1="150" x2="555" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="560" y="145">v</text>  
<line x1="430" y1="162" x2="430" y2="235" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="442" y="225">F</text>  
<text x="320" y="284" text-anchor="middle" font-size="12">⊙ = B pointing out of the page, toward you (uniform everywhere)</text>  
</svg>

The direction recipe uses the cyclic order $x\to y\to z\to x$. A product in the cyclic order is $+$, and one against it is $-$.

| $\vec v$ along | $\vec B$ along | $\vec v\times\vec B$ along |
| --- | --- | --- |
| $+x$ | $+y$ | $+z$ |
| $+y$ | $+z$ | $+x$ |
| $+z$ | $+x$ | $+y$ |
| $+x$ | $+z$ | $-y$ |
| $+y$ | $+x$ | $-z$ |
| $+z$ | $+y$ | $-x$ |
| any axis | same axis | $0$ |

| Charge sign | Force direction |
| --- | --- |
| $q>0$ | along $\vec v\times\vec B$ |
| $q<0$ | opposite to $\vec v\times\vec B$ |

#### Abstract: the rule

**Magnetic field $\vec B$.** $\vec B$ is the vector at each point that sets the sideways force on a moving charge. Its SI unit is the **tesla (T)**, which equals $\text{N}\cdot\text{s}/(\text{C}\cdot\text{m})$. This follows because $qvB$ must come out in newtons, a dimensional check you can do yourself.

Typical sizes: Earth's field at the surface is about $5\times10^{-5}$ T, a refrigerator magnet about $5\times10^{-3}$ T, and a hospital MRI scanner about 1.5 to 3 T.

**Magnetic force on a point charge:**

$$
\vec F_B = q\,\vec v\times\vec B,\qquad |\vec F_B| = |q|\,v\,B\sin\theta
$$

Here $\theta\in[0^\circ,180^\circ]$ is the angle between $\vec v$ and $\vec B$.

**Lorentz force** (electric and magnetic parts together):

$$
\vec F = q\left(\vec E + \vec v\times\vec B\right)
$$

**How you would *measure* $\vec B$ at a point, in one lab:**

1. Place a test charge *at rest*. Any force is $q\vec E$, because the magnetic part needs motion. This measures $\vec E$.
2. Launch the test charge with velocity $\vec v$. Subtract $q\vec E$. What remains is the magnetic force.
3. Try several launch directions. The direction in which the leftover force vanishes is the $\vec B$ axis. Launch perpendicular to it to read $B = F/(|q|v)$.

---

### First-Principles Mechanism & Misconceptions

#### The causal structure

```mermaid
flowchart TD
  Q["Charge q with velocity v (measured in the lab frame)"] --> F["Net force F = q(E + v × B)"]
  EF["E at the charge's location"] --> F
  BF["B at the charge's location"] --> F
  F --> FE["Electric part qE: along E, at any angle to v"]
  F --> FB["Magnetic part q v × B: perpendicular to v AND to B"]
  FE --> W1["F·v can be nonzero: speed can change"]
  FB --> W2["F·v = 0: no work, speed unchanged, direction bends"]
```

#### Why the magnetic force does no work

Work done by a force during a tiny step $d\vec l = \vec v\,dt$ is $\vec F\cdot d\vec l = \vec F\cdot\vec v\,dt$. For the magnetic force, $\vec F_B\cdot\vec v = q(\vec v\times\vec B)\cdot\vec v$. A cross product is perpendicular to each of its factors, and the dot product of perpendicular vectors is zero.

Component check with $\vec B = B\hat z$ and $\vec v = (v_x, v_y, 0)$:

$$
\vec F_B = qB\,(v_y,\,-v_x,\,0)\ \Rightarrow\ \vec F_B\cdot\vec v = qB\,(v_yv_x - v_xv_y) = 0.
$$

By the work-energy theorem, no work means no change in kinetic energy, so speed stays the same. The force still *accelerates* the charge, because acceleration is any change of velocity, direction included. Since $\vec a\perp\vec v$, the direction turns while the speed holds. Following that turning path is the job of the next unit.

#### Worked Example 2: both forces on one charge

A proton ($q = +1.6\times10^{-19}$ C) has $\vec v = 3.0\times10^{5}\,\hat y$ m/s, in $\vec B = 0.20\,\hat z$ T and $\vec E = 5.0\times10^{4}\,\hat y$ V/m.

1. **Magnetic part.** $\hat y\times\hat z = +\hat x$, and $q>0$, so $\vec F_B = qvB\,\hat x = (1.6\times10^{-19})(3.0\times10^{5})(0.20)\,\hat x = 9.6\times10^{-15}\,\hat x$ N.
2. **Electric part.** $\vec F_E = qE\,\hat y = 8.0\times10^{-15}\,\hat y$ N. *Why:* $\vec E$ acts along its own direction, with no reference to $\vec v$.
3. **Add as vectors.** $\vec F = (9.6\hat x + 8.0\hat y)\times10^{-15}$ N, so $|\vec F| = \sqrt{9.6^2+8.0^2}\times10^{-15}\approx 1.25\times10^{-14}$ N.
4. **Power delivered.** $\vec F_B\cdot\vec v = 0$. $\vec F_E\cdot\vec v = (8.0\times10^{-15})(3.0\times10^{5}) = 2.4\times10^{-9}$ W. *Why:* only the electric part changes the proton's kinetic energy.

> [!question]  
> Before running the script below, predict the five printed values: `F_mag`, `F_el`, `F`, and the two powers.

> [!check]- Answer & Why  
> `F_mag` is about $(9.6\times10^{-15},\,0,\,0)$ N. `F_el` is about $(0,\,8.0\times10^{-15},\,0)$ N. `F` is their sum. The magnetic power is $0$ and the electric power is about $2.4\times10^{-9}$ W. These match Steps 1 to 4. Floating-point output may show tiny rounding noise, such as $9.600000000000001\times10^{-15}$.

```python
import numpy as np

q = 1.6e-19                         # proton charge, C
v = np.array([0.0, 3.0e5, 0.0])     # m/s
B = np.array([0.0, 0.0, 0.20])      # T
E = np.array([0.0, 5.0e4, 0.0])     # V/m

F_mag = q * np.cross(v, B)
F_el  = q * E
F     = F_mag + F_el

print("F_mag =", F_mag)
print("F_el  =", F_el)
print("F     =", F)
print("power from B:", np.dot(F_mag, v))
print("power from E:", np.dot(F_el, v))
```

#### Refuting two misconceptions (Predict → Refute → Repair)

**Misconception 1: "The magnetic force pushes charges along $\vec B$, toward a pole."**

> [!question]  
> A proton moves straight along the field lines of a uniform $\vec B$ pointing $+z$, so $\vec v = v\hat z$. Predict its magnetic force.

> [!check]- Answer & Why  
> **Zero.** $\hat z\times\hat z = 0$, or equivalently $\sin\theta = 0$. The force never has a component along $\vec B$ for any charge at any velocity, because $\vec F_B\cdot\vec B = q(\vec v\times\vec B)\cdot\vec B = 0$.

*Refute.* The force is built from a cross product with $\vec B$, so it is always perpendicular to $\vec B$. It cannot push a charge along the field or toward a pole.

*Repair.* Think of $\vec B$ as an *axis* that twists sideways motion, not as a push direction. The intuition probably comes from compass needles and iron filings lining up along field lines. That is a different effect, on magnets, and not the force on a lone moving charge. Contrast this with $\vec E$, where the force *is* along the field.

**Misconception 2: "A stationary charge feels a force from a steady magnetic field."**

> [!question]  
> A proton sits at rest in a steady $\vec B$ of 1 T, a huge field. Predict the magnetic force on it.

> [!check]- Answer & Why  
> **Zero.** With $\vec v = 0$, $\vec F_B = q\,\vec 0\times\vec B = 0$. The magnetic force scales with speed, so a charge at rest has nothing for $\vec B$ to act on. (If $\vec B$ were *changing* in time, an additional electric field would appear. That is a later chapter and is outside this unit's steady-field setting.)

*Repair.* The magnetic force is "motion-sensitive": it needs $v\neq0$ *and* a component of $\vec v$ perpendicular to $\vec B$.

#### Boundary conditions: where the model applies and where it needs care

| Condition | What to do |
| --- | --- |
| **Frame** | $\vec E$, $\vec B$, and $\vec v$ must all be measured in the *same* frame. The E/B split depends on the observer. A charge at rest in the lab feels no magnetic force there. An observer riding along with a moving charge sees it at rest and explains the same deflection with an electric field instead. So pick one frame, normally the lab, and use it throughout. |
| **Location** | $\vec B$ means the field *at the charge's position*. If $\vec B$ varies from place to place, the force varies as the charge moves. |
| **Speed** | We use $\vec F = m\vec a$, which holds for $v\ll c$. The Lorentz force law itself remains correct at high speed, but acceleration relates to force differently there. |
| **Steady fields** | This unit assumes $\vec B$ is constant in time. |
| **Work** | "No work" holds for the magnetic force on a point charge. Net energy change still comes from any electric part. |

---

### Contrasting Cases

Setup for rows 1 to 5: $\vec B = 0.010\,\hat z$ T. In rows 1, 2, and 4 the speed is $2.0\times10^{6}$ m/s. In row 3 it is the same speed at 30° from $+\hat z$, with a $+\hat x$ component. Row 5 has $v=0$.

| # | Situation | $\theta$ | Direction of $\vec F_B$ | $\lvert\vec F_B\rvert$ (N) | Verdict |
| --- | --- | --- | --- | --- | --- |
| 1 | Electron, $\vec v\parallel+\hat x$ | 90° | $+\hat y$ | $3.2\times10^{-15}$ | Full-strength deflection |
| 2 | Proton, same $\vec v$ | 90° | $-\hat y$ | $3.2\times10^{-15}$ | Same size, opposite sign of $q$, opposite direction |
| 3 | Proton at 30° to $\vec B$ | 30° | $-\hat y$ | $1.6\times10^{-15}$ | Only the component of $\vec v$ perpendicular to $\vec B$ counts ($v\sin30^\circ$) |
| 4 | *Non-example:* proton moving along $+\hat z$ | 0° | none | $0$ | Parallel motion, no force |
| 5 | *Non-example:* proton at rest | n/a | none | $0$ | No motion, no force |

Rows 1 and 2 isolate the sign of $q$. Rows 1 and 3 isolate the angle. Rows 4 and 5 show the two ways the force vanishes even though $\vec B$ is present.

**Electric versus magnetic force on a charge:**

| Feature | Electric: $q\vec E$ | Magnetic: $q\vec v\times\vec B$ |
| --- | --- | --- |
| Needs the charge to move? | No | Yes |
| Direction | Along $\vec E$ (flipped if $q<0$) | Perpendicular to both $\vec v$ and $\vec B$ |
| Zero when | $\vec E=0$ or $q=0$ | $\vec B=0$, $q=0$, $v=0$, or $\vec v\parallel\vec B$ |
| Work on the charge | Can be nonzero | Always zero |
| Effect on motion | Changes speed and direction | Changes direction only |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) Give the three-step procedure for finding the direction of the magnetic force on a charge of *either* sign. (b) List every condition under which the magnetic force is zero. (c) Explain in one sentence why the speed of a charge in a steady magnetic field alone cannot change.

> [!check]- Answer & Why  
> (a) First find the direction of $\vec v\times\vec B$ with the right-hand rule or the cyclic table. Then check the sign of $q$: keep that direction for $q>0$ and reverse it for $q<0$. Finally multiply the magnitude by $|q|\,v\,B\sin\theta$.
>
> (b) The force is zero if $q=0$, $v=0$, $B=0$, or $\vec v\parallel\pm\vec B$ ($\sin\theta=0$).
>
> (c) $\vec F_B\perp\vec v$, so $\vec F_B\cdot\vec v=0$. No work is done, and by the work-energy theorem kinetic energy and speed are unchanged.

> [!question] 2. Discrimination  
> A steady $\vec B$ fills the lab. Which of these feel a **nonzero** magnetic force? (A) An electron moving along $\vec B$. (B) A proton moving perpendicular to $\vec B$. (C) A neutron moving perpendicular to $\vec B$. (D) A proton at rest. (E) A proton moving at 45° to $\vec B$.

> [!check]- Answer & Why  
> **B and E.** (A) $\sin\theta=0$. (C) $q=0$. (D) $v=0$. In B, $\sin90^\circ=1$ gives the maximum. In E, $\sin45^\circ\approx0.71$ gives about 71% of the maximum for the same speed.

> [!question] 3. Novel transfer  
> An alpha particle ($q=+2e=+3.2\times10^{-19}$ C) moves with $\vec v = 2.0\times10^{5}\,\hat x$ m/s through $\vec B = 0.50\,(-\hat y)$ T and $\vec E = 1.0\times10^{4}\,\hat x$ V/m. Find (a) the net force vector and (b) the rate at which its kinetic energy changes.

> [!check]- Answer & Why  
> (a) The magnetic part comes from $\hat x\times(-\hat y)=-\hat z$ and $q>0$. So $\vec F_B = -qvB\,\hat z = -(3.2\times10^{-19})(2.0\times10^{5})(0.50)\,\hat z = -3.2\times10^{-14}\,\hat z$ N. The electric part is $\vec F_E = qE\,\hat x = +3.2\times10^{-15}\,\hat x$ N. The net force is $(3.2\times10^{-15}\,\hat x - 3.2\times10^{-14}\,\hat z)$ N, with magnitude $\approx3.2\times10^{-14}$ N.
>
> (b) $dK/dt = \vec F\cdot\vec v$. The magnetic part gives $0$. The electric part gives $(3.2\times10^{-15})(2.0\times10^{5}) = 6.4\times10^{-10}$ W. All of the energy change comes from the electric part.

> [!question] 4. Spiral link (ch00.it06 and ch01.it04)  
> (a) Using a property of the cross product, show that $\vec F_B$ can never have a component along $\vec B$. (b) In ch01.it04 you measured $\vec E$ with a single stationary test charge. Why can a single test-charge run never find $\vec B$ at a point?

> [!check]- Answer & Why  
> (a) $\vec F_B\cdot\vec B = q(\vec v\times\vec B)\cdot\vec B = 0$, because a cross product is perpendicular to each of its factors.
>
> (b) A charge at rest feels no magnetic force, so a stationary run reveals only $q\vec E$. A moving run might land with $\vec v\parallel\vec B$ and show no force even though $\vec B\neq0$. You need at least two launches in different directions: one where the leftover force (after subtracting $q\vec E$) vanishes, which gives the $\vec B$ axis, and one perpendicular to it, which gives the magnitude.

---

### Retention Anchors

**Primitives**

- $\vec F_B = q\,\vec v\times\vec B$, with $|\vec F_B| = |q|\,v\,B\sin\theta$. Unit of $B$: tesla (T).
- Lorentz force: $\vec F = q(\vec E+\vec v\times\vec B)$, all quantities in one lab frame.
- Direction recipe: find $\vec v\times\vec B$ (right-hand rule or cyclic table), then flip it for $q<0$.

**Causal edges**

- Cross product → $\vec F_B\perp\vec v$ and $\vec F_B\perp\vec B$.
- $\vec F_B\perp\vec v$ → $\vec F_B\cdot\vec v=0$ → no work → speed unchanged and direction bends.
- Only the electric part $q\vec E$ can change kinetic energy.
- Force is zero for $q=0$, $v=0$, $B=0$, or $\vec v\parallel\vec B$.

**Refuted misconceptions**

- ✗ "The magnetic force pushes charges along $\vec B$ toward a pole." The force is perpendicular to $\vec B$ and has no component along it.
- ✗ "A stationary charge feels a force from a steady $\vec B$." With $v=0$ the force is zero.

**Boundaries**

- Choose one frame and measure $\vec E$, $\vec B$, and $\vec v$ in it.
- Use $\vec B$ at the charge's location.
- Use Newtonian $\vec F=m\vec a$ only for $v\ll c$.
- This unit assumes a steady $\vec B$.

**Next:** ch04.it02 follows what a constant-speed, sideways force does to a charge's path, including the E-and-B combined cases.
