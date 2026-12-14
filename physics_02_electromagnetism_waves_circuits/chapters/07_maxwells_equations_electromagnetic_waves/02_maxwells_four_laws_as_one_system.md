## Maxwell's Four Laws as One System

### Advance Organizer

You have met these laws one at a time. This unit puts them together, so that for an unfamiliar problem you can tell **which law says something about which field**.

Three refreshers, plus the latest addition:

- **Gauss's law (ch01.it08):** the net electric flux out of a closed surface is fixed by the charge inside it.
- **No magnetic monopoles (ch04.it06):** the net magnetic flux out of any closed surface is zero.
- **Induced electric fields (ch05.it04):** a changing magnetic flux makes the loop sum of $E$ nonzero.
- **Displacement current (ch07.it01):** a changing electric flux counts alongside real current in the loop sum of $B$.

Four words to keep straight:

| Term | Plain meaning |
| --- | --- |
| **Closed surface** | A skin with no opening, like an inflated balloon. It separates inside from outside. |
| **Closed loop** | A path that returns to its start, like a rubber band. It may sit in empty space, with no wire. |
| **Flux** $\oint \vec E\cdot d\vec A$ | Add up how much field pokes out through every patch of a closed surface. |
| **Circulation** $\oint \vec E\cdot d\vec l$ | Add up how much field runs along every step of a closed loop. |

The small circle on $\oint$ means "over the whole closed surface or loop." The same two sums apply to $\vec B$.

> [!question] Entry Prediction  
> A parallel-plate capacitor is charging with a steady current.
>
> 1. How many of the four laws can say something true about this capacitor?
> 2. A solenoid's current is rising. Which appears first at a point inside it: the changing $B$, or the curling $E$ that goes with it?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **All four.** Each law holds for every suitable surface or loop, in every setup. Some simply report "zero" here, and that is still information.
> 2. **Neither is first.** Faraday's law compares the loop sum of $E$ at one instant with the rate of flux change at that *same* instant. It contains no delay.
>
> If you said "one or two laws" or "$B$ first," you have found the two ideas this unit repairs.

---

### Intuition to Formalism

#### Concrete: two tests you can run on any field

Imagine a field as arrows filling a room. You have two probes:

- **The balloon test (flux).** Place a closed surface anywhere. Do more arrows poke out than in?
- **The rubber-band test (circulation).** Place a closed loop anywhere. Walking once around it, do the arrows help you more than they hinder you?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img">  
<title>Flux through a closed surface versus circulation around a closed loop (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<circle cx="160" cy="135" r="65" stroke-dasharray="6 5" />  
<path marker-end="url(#arr-mx)" d="M160,117 L160,47" />  
<path marker-end="url(#arr-mx)" d="M160,153 L160,223" />  
<path marker-end="url(#arr-mx)" d="M142,135 L72,135" />  
<path marker-end="url(#arr-mx)" d="M178,135 L248,135" />  
<circle cx="480" cy="135" r="65" />  
<path marker-end="url(#arr-mx)" d="M505,58 L453,58" />  
<path marker-end="url(#arr-mx)" d="M403,110 L403,162" />  
<path marker-end="url(#arr-mx)" d="M455,212 L507,212" />  
<path marker-end="url(#arr-mx)" d="M557,160 L557,108" />  
<circle cx="480" cy="135" r="12" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<circle cx="480" cy="135" r="4" />  
<text x="160" y="140" font-size="18">+q</text>  
<text x="160" y="22">FLUX: closed surface</text>  
<text x="160" y="255">E pokes out through the skin</text>  
<text x="480" y="22">CIRCULATION: closed loop</text>  
<text x="480" y="255">B runs around a current toward you</text>  
</g>  
</svg>

The left picture is drawn flat, but the dashed circle stands for a sphere. The dot in the right picture marks a current coming out of the page.

#### Representational: two fields × two tests

Two fields and two tests give exactly four questions. Each law answers one.

|  | **Flux** (closed surface) | **Circulation** (closed loop) |
| --- | --- | --- |
| **Electric field** | Gauss: set by enclosed **charge** | Faraday: set by rate of **magnetic** flux |
| **Magnetic field** | No monopoles: always **zero** | Ampère-Maxwell: set by enclosed **current** and rate of **electric** flux |

To pick a law, ask two questions: **Which field do I want? Am I using a surface or a loop?**

#### Abstract: the four laws

$$
\text{(1)}\quad \oint \vec E\cdot d\vec A=\frac{Q_{enc}}{\varepsilon_0}
$$

$$
\text{(2)}\quad \oint \vec B\cdot d\vec A=0
$$

$$
\text{(3)}\quad \oint \vec E\cdot d\vec l=-\frac{d\Phi_B}{dt}
$$

$$
\text{(4)}\quad \oint \vec B\cdot d\vec l=\mu_0 I_{enc}+\mu_0\varepsilon_0\frac{d\Phi_E}{dt}
$$

- $Q_{enc}$ is the charge inside the closed surface.
- $I_{enc}$ and $\Phi$ on the right of (3) and (4) refer to an open surface whose rim is your loop. Think of a soap film stretched across a wire ring.
- The right-hand rule links the two directions: curl your fingers along the loop, and your thumb gives the positive direction through the film.
- $\varepsilon_0\approx 8.85\times10^{-12}$ F/m and $\mu_0\approx 4\pi\times10^{-7}$ T·m/A are measured constants.
- These forms assume surfaces and loops that **stay fixed in place**.

The four laws give the fields. The Lorentz force, $\vec F=q(\vec E+\vec v\times\vec B)$, then tells you what those fields do to a charge.

---

### First-Principles Mechanism & Misconceptions

#### Why flux and circulation?

A field pattern can **spread out from** a place, or **swirl around** a line. Flux detects spreading. Circulation detects swirling. To describe a field you need both reports, for every surface and loop, plus knowledge of any field arriving from outside your setup.

So one law alone rarely determines a field. It constrains **one sum**. You can solve for the field itself only when symmetry makes it constant along your surface or loop.

#### Where do the fields come from?

The underlying **sources** are charges and currents. The changing-flux terms in (3) and (4) are not a new kind of stuff. They describe fields that themselves trace back to charges and currents, somewhere, doing something.

```mermaid
graph TD
  Q["Charge"] -->|"enters"| GE["Gauss: E flux"]
  I["Current"] -->|"enters"| AM["Ampere-Maxwell: B loop"]
  RB["Rate of B flux"] ---|"same instant"| FA["Faraday: E loop"]
  RE["Rate of E flux"] ---|"same instant"| AM
  NM["No magnetic charge"] -->|"forces zero"| GB["B flux law"]
  GE --> CC["Charge conservation"]
  AM --> CC
```

Arrows show what goes into a law or follows from it. Plain lines show two quantities tied together at one instant.

#### Charge conservation is built in

Junction rule (ch03.it04) said charge does not pile up at a node. More generally, charge may pile up, but only if it is carried there. Laws (1) and (4) already guarantee this.

1. Take the soap film of law (4) and close it up like a drawstring bag. **Why:** as the rim shrinks to a point, the bag becomes a closed surface.
2. The loop now has zero length, so its circulation is zero. **Why:** there is no path left to add along.
3. Law (4) becomes $0=\mu_0\left(I_{out}+\varepsilon_0\dfrac{d\Phi_{E,out}}{dt}\right)$.
4. Law (1) says $\varepsilon_0\Phi_{E,out}=Q_{enc}$. Take the rate of both sides: $\varepsilon_0\dfrac{d\Phi_{E,out}}{dt}=\dfrac{dQ_{enc}}{dt}$.
5. Substitute step 4 into step 3:

$$
\frac{dQ_{enc}}{dt}=-I_{out}
$$

The charge inside changes only by current crossing the surface. **Without the displacement current term**, step 3 would force $I_{out}=0$ always, and no capacitor plate could ever charge.

#### Misconception 1: "The fields create each other, leapfrog style"

The claim: a changing $B$ makes $E$ a moment later, which makes $B$ a moment after that, and so on.

**Predict.** A solenoid's current rises at a perfectly steady rate. Under the leapfrog story, what should the induced $E$ be doing?

**Refute.** Inside, $B=\mu_0 nI$ rises steadily, so $dB/dt$ is constant. Faraday then gives an induced $E$ that is **constant in time**. A constant $E$ has zero rate of change, so it supplies no displacement current. The chain has no next hop, yet $B$ keeps rising, because **the current in the winding** keeps rising.

**Repair.** Read laws (3) and (4) as **consistency conditions that hold at each instant**. "A changing $B$ induces $E$" is useful shorthand for calculating. It does not mean one happens before the other.

**Boundary.** Same-instant does **not** mean a source acts everywhere instantly. A change in a current or charge reaches distant places after a travel delay, at a very large but finite speed (roughly 30 cm per nanosecond). Using $B(t)=\mu_0 nI(t)$ is a good model when the current changes little during that travel time. For a benchtop solenoid driven by a slowly varying current, this is easily satisfied.

#### Misconception 2: "Each law belongs to its own textbook setup"

The claim: Gauss is for spheres, Faraday is for wire loops, Ampère is for wires.

**Predict.** Does Faraday's law say anything about a motionless point charge with no wire anywhere?

**Refute.** Yes. No magnetic flux is changing, so $\oint\vec E\cdot d\vec l=0$ around **every** loop. That is why potential difference is path independent there, and why Kirchhoff's voltage law works in ordinary circuits.

**Repair.** The **laws** apply to every suitable surface or loop. Only the **shortcut for solving** (pulling $E$ or $B$ out of the integral) needs a special shape.

---

### Worked Example A: a point charge at rest

A charge $q=+2.0$ nC sits still. Use a sphere and a circle of radius $r=0.10$ m centered on it.

| Law | Reading | Why |
| --- | --- | --- |
| (1) | $E(4\pi r^2)=q/\varepsilon_0\approx 226$ V·m, so $E\approx1.8\times10^3$ V/m | Spherical symmetry makes $E$ constant on the sphere. |
| (2) | $B$ flux $=0$ | True for every closed surface. |
| (3) | $\oint\vec E\cdot d\vec l=0$ | No magnetic flux is changing. |
| (4) | $\oint\vec B\cdot d\vec l=0$ | No current, and the electric flux is steady. |

With no currents, no changes, and nothing arriving from outside, the consistent result is $B=0$.

### Worked Example B: a solenoid with rising current

A long solenoid has $n=1000$ turns/m and radius $a=0.040$ m. At this instant $I=2.0$ A and $dI/dt=200$ A/s. Examine radius $r=0.020$ m.

**Step 1, use (4) with the rectangular Amperian loop.** The $E$ here is steady, so the rate of its flux is zero.

$$
B=\mu_0 nI\approx 2.5\times10^{-3}\text{ T}
$$

**Step 2, take the rate.** Only $I$ depends on time.

$$
\frac{dB}{dt}=\mu_0 n\frac{dI}{dt}\approx 0.251\text{ T/s}
$$

**Step 3, use (3) on a circle around the axis.** By symmetry $E$ has the same size all around it.

$$
E(2\pi r)=\pi r^2\frac{dB}{dt}\quad\Rightarrow\quad E=\frac r2\frac{dB}{dt}\approx 2.5\times10^{-3}\text{ V/m}
$$

The minus sign in (3) gives the direction: the induced $E$ circles so as to oppose the increase.

**Step 4, check the surface laws.** Treating the winding as neutral, (1) gives zero net $E$ flux through any closed surface inside, even though $E\neq0$. Law (2) gives zero net $B$ flux.

### Faded Example C: the charging capacitor

Circular plates have radius $R=0.050$ m. The charging current is a steady $I=0.50$ A. At this instant the positive plate holds $Q=20$ nC. Ignore edge effects.

> [!question] Step 1 (modeled), then you do Steps 2 to 4  
> **Step 1, law (1).** Wrap a closed surface around the positive plate only. $\Phi_E=Q/\varepsilon_0\approx 2.3\times10^3$ V·m.
>
> **Step 2, law (2).** What is the net $B$ flux through that surface?
>
> **Step 3, law (3).** Take a circular loop of radius $r=0.025$ m in the gap, centered on the axis. $B$ circles the axis, lying in the plane of this loop. What is $\oint\vec E\cdot d\vec l$?
>
> **Step 4, law (4).** Find $B$ on that loop. Start from $B(2\pi r)=\mu_0\varepsilon_0\,d\Phi_E/dt$, where the flux is only through the disc of radius $r$.

> [!check]- Answer & Why  
> **Step 2:** Zero. Law (2) holds for every closed surface, whatever is inside.
>
> **Step 3:** Zero. $B$ lies flat in the disc and does not pierce it, so there is no magnetic flux through the loop to change.
>
> **Step 4:** Over the full plate area the displacement current equals $I$. The smaller disc gets the fraction $r^2/R^2$:
>
> $$
> B(2\pi r)=\mu_0 I\frac{r^2}{R^2}\quad\Rightarrow\quad B=\frac{\mu_0 I r}{2\pi R^2}=1.0\times10^{-6}\text{ T}
> $$
>
> There is no conduction current in the gap, so the changing electric flux accounts for the whole circulation. With $I$ steady, this $B$ is steady too.

---

### Contrasting Cases

**Case pair: same solenoid, two loops.** Use the values from Example B.

| Loop | Encloses changing $B$ flux? | $\oint\vec E\cdot d\vec l$ | $E$ on the loop |
| --- | --- | --- | --- |
| Circle of radius 0.080 m, centered on the axis | Yes | $\pi a^2\,dB/dt$, nonzero | Nonzero, **even though $B\approx0$ there** |
| Small circle entirely outside the winding, not surrounding it | No | Zero | Still nonzero |

The lesson: **zero circulation around one loop does not mean zero field.** Also, Faraday's law depends on the flux *through* the loop, not on $B$ at the wire.

**Case pair: same circulation, different right-hand term.** A circle around the charging wire has $\oint\vec B\cdot d\vec l=\mu_0 I$ from conduction current. The same-sized circle around the whole gap (radius at least $R$) also gives $\mu_0 I$, from displacement current.

**Non-examples: patterns the laws forbid.**

| Proposed field | Verdict | Which test fails |
| --- | --- | --- |
| $\vec B$ pointing radially outward from a point in all directions | Impossible | Balloon test: nonzero $B$ flux violates (2). |
| $\vec E$ forming closed circles while every magnetic flux is constant | Impossible | Rubber-band test: nonzero circulation violates (3). |
| $\vec E$ forming closed circles while $B$ flux through them changes | Allowed | This is induction. |

---

### Exit Check (Unassisted Production)

Close the sections above and answer from memory.

> [!question] 1. Mechanism recall  
> Explain in your own words why laws (1) and (4) together forbid charge from appearing inside a closed surface with no current crossing it.

> [!check]- Answer & Why  
> Shrink the loop in (4) until its surface closes. The circulation vanishes, so conduction current out plus displacement current out must total zero. Law (1) turns the displacement current into $dQ_{enc}/dt$. Therefore $dQ_{enc}/dt=-I_{out}$. With $I_{out}=0$, the enclosed charge cannot change.

> [!question] 2. Discrimination  
> Which single law do you start with for each?
>
> - (a) The field near a long charged rod at rest.
> - (b) The voltage driven around a ring by a magnet moving toward it (ring held still).
> - (c) The $B$ inside a charging capacitor.
> - (d) Whether field lines of $B$ can all start on one small object.

> [!check]- Answer & Why
>
> - (a) **Law (1):** you want $E$, and enclosed charge with cylindrical symmetry makes a surface useful.
> - (b) **Law (3):** you want the loop sum of $E$, driven by changing magnetic flux.
> - (c) **Law (4):** you want $B$ on a loop. The source term in the gap is changing electric flux.
> - (d) **Law (2):** no. That would give a nonzero net $B$ flux.

> [!question] 3. Novel transfer  
> A small metal junction has one wire bringing in 3.0 A and two wires carrying away 1.2 A and 0.5 A. A closed surface surrounds the junction. Find:
>
> - (a) $dQ_{enc}/dt$
> - (b) the rate of change of the net outward electric flux
> - (c) whether the junction rule in its usual form applies.

> [!check]- Answer & Why
>
> - (a) $I_{out}=1.2+0.5-3.0=-1.3$ A, so $dQ_{enc}/dt=+1.3$ C/s.
> - (b) $\dfrac{d\Phi_E}{dt}=\dfrac{1}{\varepsilon_0}\dfrac{dQ_{enc}}{dt}\approx1.5\times10^{11}$ V·m/s.
> - (c) Not for conduction current alone, because charge is piling up. It *does* balance once you include the outward displacement current $+1.3$ A: $-1.3+1.3=0$. Such a pile-up could not last long in a real small junction, since the voltage would climb very quickly.

> [!question] 4. Spiral link (ch01.it08, ch03.it04, ch05.it04)  
> A large closed surface encloses an entire charging capacitor, both plates, cutting through the two lead wires.
>
> - (a) What is the net electric flux?
> - (b) Does the junction rule hold for this surface?
> - (c) A loop around a changing-flux region has two identical voltmeters across the same two points, on opposite sides. Why can they disagree?

> [!check]- Answer & Why
>
> - (a) Zero, ignoring the small field in the wires. The enclosed charges are $+Q$ and $-Q$. The field between the plates is not zero; its net outward flux is.
> - (b) Yes. Enclosed net charge stays zero, so current in equals current out.
> - (c) By law (3), the loop sum of $E$ is not zero when magnetic flux changes through it. The two meter paths enclose that flux differently, so "the voltage between two points" depends on the path. Kirchhoff's voltage law in its simple form fails there.

---

### Retention Anchors

**Primitives**

- Flux: closed surface, what pokes out.
- Circulation: closed loop, what runs along.
- $E$ flux ← charge. $B$ flux ← nothing (always zero).
- $E$ circulation ← rate of $B$ flux. $B$ circulation ← current and rate of $E$ flux.

**Causal edges**

- Charges and currents → fields (after a travel delay).
- Laws (1) + (4) → charge conservation.
- Steady $B$ flux → law (3) gives zero → Kirchhoff's voltage law.
- No charge pile-up → junction rule.
- Symmetry → permission to solve for the field, not permission for the law to be true.

**Refuted**

- ✗ "Changing fields take turns creating each other." ✓ The laws tie quantities together at one instant.
- ✗ "Each law has its own setup." ✓ All four hold everywhere.
- ✗ "Zero flux or circulation means zero field." ✓ It means the sum cancels.

**Next:** ch07.it03 asks how a change in a field gets from one place to another, and what it means for a shape to move.
