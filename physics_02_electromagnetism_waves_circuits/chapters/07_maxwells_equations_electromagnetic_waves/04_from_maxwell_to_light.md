## From Maxwell to Light

### Advance Organizer

**Where this sits.** This is Chapter 7 of 9, unit 4. You already have all four of Maxwell's laws. This unit uses two of them together to ask whether fields can travel on their own.

**Two refreshers.**

- *Maxwell's four laws as one system (ch07.it02):* two flux laws (Gauss's law for $\vec E$, and zero net magnetic flux through any closed surface) and two circulation laws. Faraday says a changing $\Phi_B$ makes $\vec E$ circulate. Ampère–Maxwell says current *and* a changing $\Phi_E$ make $\vec B$ circulate.
- *Traveling waves (ch07.it03):* a shape $f(x - vt)$ slides along $x$ at speed $v$ without changing, so its rate of change in time is $-v$ times its slope in $x$.

**Spiral links.** Loop 1 below is the induced electric field of ch05.it04, where $\oint \vec E\cdot d\vec l \neq 0$ and the loop rule fails. Loop 2 is the displacement current of ch07.it01, which let a changing $\Phi_E$ act like a current.

**The problem.** Every field you have met so far had a source: charges, wires, or magnets. Can $\vec E$ and $\vec B$ exist in **vacuum** (empty space: no matter, no charge, no current) with nothing nearby making them? If so, how fast does the pattern move, and how are $E$ and $B$ related?

In vacuum the two circulation laws lose their current term:

$$
\oint \vec E\cdot d\vec l = -\frac{d\Phi_B}{dt}\qquad\qquad \oint \vec B\cdot d\vec l = \mu_0\varepsilon_0\,\frac{d\Phi_E}{dt}
$$

*Circulation* means adding up the field's component along the path as you walk once around a loop. The constants are $\mu_0 = 4\pi\times10^{-7}\ \text{T·m/A}$ (how strongly current makes $B$) and $\varepsilon_0 = 8.854\times10^{-12}\ \text{C}^2/(\text{N·m}^2)$ (the constant from Coulomb's law).

**Four ideas introduced here:** (1) using thin loops to apply both circulation laws, (2) the speed $c = 1/\sqrt{\mu_0\varepsilon_0}$, (3) $\vec E$, $\vec B$ and the travel direction are mutually perpendicular, and (4) $E = cB$ at every point and instant, in phase.

> [!question] Entry Prediction  
> A flat sheet of electric field pointing along $+y$ slides in the $+x$ direction through empty space. Behind its leading edge $E \neq 0$; ahead of it $E = 0$. The Ampère–Maxwell law says a changing $\Phi_E$ makes $\vec B$ circulate. Commit to two predictions:
>
> 1. Along which axis ($x$, $y$ or $z$) does the $\vec B$ that appears point?
> 2. Is $B$ largest when $E$ is largest, or a quarter cycle later (like capacitor voltage and inductor current in an LC circuit)?

> [!check]- Answer & Why  
> **(1) Along $z$.** $\vec B$ circulates around the direction of the changing $\vec E$, just as it circulates around a current, so it lies in the $x$–$z$ plane. A flat front cannot switch on a $B_x$ (shown in section 3), which leaves $z$.  
> **(2) Largest at the same time.** The unit proves $E = cB$ at every point and instant. The quarter-cycle intuition comes from LC circuits, where two *separate parts* trade energy. Here both fields are parts of one moving pattern.

### Concrete-to-Abstract Model

#### 1. Concrete: a flat front sliding through two loops

Picture all of space empty. A flat front, a plane perpendicular to $x$, moves in the $+x$ direction at an unknown speed $v$.

- **Ahead of the front:** $\vec E = \vec B = 0$.
- **Behind the front:** $\vec E = E_0\,\hat y$ and $\vec B = B_0\,\hat z$. Here $B_0$ is a *signed number* we do not know yet, and the loops will tell us its size and sign.

Because the front is flat, the fields depend only on $x$ and $t$. Every straight side ("leg") of a loop therefore sees one single value. We use a sharp-edged step as the simplest front.

**Figure (svg_diagram): the two loops and the sliding front**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 780 335" width="100%" role="img" aria-label="Two thin rectangular loops with a flat front of E and B sliding through them (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Two thin loops and a sliding front of E and B (svg_diagram)</title>  
 <rect width="780" height="335" fill="`#ffffff`" />

<text x="20" y="24" font-weight="bold" fill="#222">Loop 1 in the x–y plane (Faraday)</text>  
<rect x="30" y="55" width="195" height="190" fill="`#ffe8cc`" />  
<line x1="225" y1="48" x2="225" y2="252" stroke="#555" stroke-width="2" stroke-dasharray="6 4" />  
<text x="225" y="42" text-anchor="middle" fill="#222">front, moving → at v</text>  
<line x1="100" y1="195" x2="100" y2="105" stroke="`#d9480f`" stroke-width="3" marker-end="url(#ahE)" />  
<line x1="170" y1="195" x2="170" y2="105" stroke="`#d9480f`" stroke-width="3" marker-end="url(#ahE)" />  
<text x="108" y="150" fill="`#d9480f`">E₀</text>  
<circle cx="135" cy="130" r="8" fill="none" stroke="`#1864ab`" stroke-width="2" /><circle cx="135" cy="130" r="2.5" fill="`#1864ab`" />  
<circle cx="135" cy="172" r="8" fill="none" stroke="`#1864ab`" stroke-width="2" /><circle cx="135" cy="172" r="2.5" fill="`#1864ab`" />  
<text x="147" y="154" fill="`#1864ab`">B₀</text>  
<path d="M60,70 L60,150 L60,230" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<path d="M60,230 L190,230 L320,230" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<path d="M320,230 L320,150 L320,70" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<path d="M320,70 L190,70 L60,70" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<text x="42" y="154" text-anchor="end" fill="#222">h</text>  
<text x="20" y="272" fill="#222">Left leg sees E₀, right leg sees 0.</text>  
<text x="20" y="290" fill="#222">B (⊙) points out of the page (+z).</text>  
<text x="20" y="308" fill="#222">Walk counter-clockwise: area vector = +z.</text>

<text x="410" y="24" font-weight="bold" fill="#222">Loop 2 in the x–z plane (Ampère–Maxwell)</text>  
<rect x="430" y="55" width="195" height="190" fill="`#d0ebff`" />  
<line x1="625" y1="48" x2="625" y2="252" stroke="#555" stroke-width="2" stroke-dasharray="6 4" />  
<text x="625" y="42" text-anchor="middle" fill="#222">front, moving → at v</text>  
<line x1="500" y1="195" x2="500" y2="105" stroke="`#1864ab`" stroke-width="3" marker-end="url(#ahB)" />  
<line x1="570" y1="195" x2="570" y2="105" stroke="`#1864ab`" stroke-width="3" marker-end="url(#ahB)" />  
<text x="508" y="150" fill="`#1864ab`">B₀</text>  
<g stroke="`#d9480f`" stroke-width="2" fill="none">  
<circle cx="535" cy="130" r="8" /><line x1="529.5" y1="124.5" x2="540.5" y2="135.5" /><line x1="540.5" y1="124.5" x2="529.5" y2="135.5" />  
<circle cx="535" cy="172" r="8" /><line x1="529.5" y1="166.5" x2="540.5" y2="177.5" /><line x1="540.5" y1="166.5" x2="529.5" y2="177.5" />  
</g>  
<text x="547" y="154" fill="`#d9480f`">E₀</text>  
<path d="M460,230 L460,150 L460,70" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<path d="M460,70 L590,70 L720,70" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<path d="M720,70 L720,150 L720,230" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<path d="M720,230 L590,230 L460,230" fill="none" stroke="#222" stroke-width="2" marker-mid="url(#ahK)" />  
<text x="442" y="154" text-anchor="end" fill="#222">w</text>  
<text x="410" y="272" fill="#222">Left leg sees B₀, right leg sees 0.</text>  
<text x="410" y="290" fill="#222">E (⊗) points into the page (+y).</text>  
<text x="410" y="308" fill="#222">Walk clockwise (up the left, down the right): area vector = +y.</text>  
</svg>

*Left: look down the $z$ axis. Right: look along the $y$ axis. In both panels the shaded region is "behind the front," where the fields exist.*

#### 2. Representational: read each law off its loop

**Loop 1 (Faraday).** Take a rectangle in the $x$–$y$ plane, height $h$, whose left leg is behind the front and right leg is ahead of it. Walk it counter-clockwise, so its area vector points along $+z$ and picks up $B_z$.

| Piece | Value |
| --- | --- |
| Left leg (walking down, $-y$) | $-E_0h$ |
| Right leg (walking up) | $0$ |
| Top and bottom legs (along $x$) | $0$, since $\vec E$ has no $x$-part |
| **Circulation $\oint\vec E\cdot d\vec l$** | $-E_0h$ |
| Flux $\Phi_B$ | $B_0\,h\,(x_f - x_L)$, where $x_f$ is the front's position |
| Rate $d\Phi_B/dt$ | $B_0\,h\,v$, because the covered area grows by $h\cdot v$ each second |

Faraday: $-E_0h = -B_0hv$, so

$$
E_0 = vB_0 \tag{1}
$$

**Loop 2 (Ampère–Maxwell).** Take a rectangle in the $x$–$z$ plane, height $w$. Walk up the left leg, right along the top, and down the right leg. By the right-hand rule its area vector points along $+y$, the direction of $\vec E$.

| Piece | Value |
| --- | --- |
| Left leg (walking up, $+z$) | $+B_0w$ |
| Right leg | $0$ |
| Top and bottom legs (along $x$) | $0$, since $\vec B$ has no $x$-part |
| **Circulation $\oint\vec B\cdot d\vec l$** | $+B_0w$ |
| Rate $d\Phi_E/dt$ | $E_0\,w\,v$ |

Ampère–Maxwell: $B_0w = \mu_0\varepsilon_0\,E_0wv$, so

$$
B_0 = \mu_0\varepsilon_0\,v\,E_0 \tag{2}
$$

**Combine.** Both must hold at once. Put (1) into (2): $B_0 = \mu_0\varepsilon_0 v\,(vB_0)$. If $B_0 \neq 0$ (otherwise there is no wave), divide it out:

$$
v^2 = \frac{1}{\mu_0\varepsilon_0}\quad\Rightarrow\quad v = \frac{1}{\sqrt{\mu_0\varepsilon_0}} \equiv c,\qquad E_0 = cB_0
$$

Since $v>0$, equation (1) gives $B_0$ the same sign as $E_0$.

```mermaid
flowchart TD
  F["Flat front moves at speed v<br/>E0 and B0 behind it"] --> L1["Loop 1: B-flux grows at rate B0·h·v"]
  F --> L2["Loop 2: E-flux grows at rate E0·w·v"]
  L1 -- "Faraday" --> R1["E0 = v·B0"]
  L2 -- "Ampère–Maxwell" --> R2["B0 = μ0·ε0·v·E0"]
  R1 --> M["Both must hold at the same time"]
  R2 --> M
  M --> V["v² = 1/(μ0·ε0), so E0 = c·B0"]
```

**Run it** (a short script for the number):

```python
import math
mu0  = 4e-7 * math.pi   # T·m/A
eps0 = 8.854e-12        # C²/(N·m²)
c = 1 / math.sqrt(mu0 * eps0)
print(c)                # ≈ 2.998e8  (m/s)
```

Maxwell computed this number in the 1860s and noticed it matched the *measured speed of light*.

#### 3. Abstract: the invariants

**Any shape, not just a step.** Make each loop thin (width $\Delta x$ smaller than any wiggle in the shape). Then only the *difference between its two legs* matters. Loop 1 gives circulation $h\,\Delta x\,\partial E_y/\partial x$, where $\partial$ means "rate in one variable, the other held fixed." The flux rate is $h\,\Delta x\,\partial B_z/\partial t$. Loop 2, walked as above, gives $-w\,\Delta x\,\partial B_z/\partial x$. Cancelling the loop sizes:

$$
\frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t},\qquad \frac{\partial B_z}{\partial x} = -\mu_0\varepsilon_0\frac{\partial E_y}{\partial t}
$$

For a shape $f(x-vt)$, the rate in $t$ is $-v$ times the slope in $x$. Both equations then collapse to the same pair of results as before, for pulses and sinusoids alike.

**Why the fields sit sideways to the travel direction.**

- Draw a thin pillbox (a Gaussian surface) with its two faces perpendicular to $x$. No charge is inside, so the net flux is zero. That forces $E_x$ to be equal on both faces, so $E_x$ cannot switch on as a front passes. The no-net-magnetic-flux law does the same for $B_x$.
- A $B_y$ would need a circulating $\vec E$ in the $x$–$z$ plane (Faraday). But $\vec E$ along $y$ has no component along that loop's legs, so its circulation is zero and $B_y$ cannot appear.

| Invariant | Statement |
| --- | --- |
| Speed | $c = 1/\sqrt{\mu_0\varepsilon_0}\approx 3.00\times10^8$ m/s for every shape and frequency |
| Directions | $\vec E\perp\vec B\perp$ travel. Swing the fingers of your right hand from $\vec E$ to $\vec B$; the thumb points along travel |
| Size and timing | $E = cB$ at every point and instant, in phase. For a sinusoid, $E_y = E_0\sin(kx-\omega t)$ and $B_z = (E_0/c)\sin(kx-\omega t)$ with $\omega/k = c$ |

**Unit check.** Faraday says $E/\text{length}\sim B/\text{time}$, so $E/B$ must have units of length/time. Indeed $\text{V/m}$ divided by $\text{T}=\text{V·s/m}^2$ gives $\text{m/s}$. ✓

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Task.** A flat front travels in $+x$ through vacuum. Behind it, $\vec E = 300\ \text{V/m}$ along $+y$. Find the front's speed, the magnitude of $\vec B$, and the direction of $\vec B$.

1. **Speed.** $\mu_0\varepsilon_0 = (1.257\times10^{-6})(8.854\times10^{-12}) \approx 1.113\times10^{-17}\ \text{s}^2/\text{m}^2$. Then $v = 1/\sqrt{1.113\times10^{-17}} \approx 3.00\times10^{8}\ \text{m/s}$. *Why:* equations (1) and (2) can both hold only at this one speed.
2. **Magnitude.** $B = E/c = 300/(3.00\times10^{8}) = 1.00\times10^{-6}\ \text{T}$, or $1.00\ \mu\text{T}$. *Why:* $E_0 = cB_0$ came straight from Faraday's loop.
3. **Direction.** Fingers from $\vec E$ ($+y$) toward $\vec B$ must leave the thumb on $+x$. Since $\hat y\times\hat z = \hat x$, $\vec B$ is along $+z$. *Why:* this matches the loop result that $B_0$ has the same sign as $E_0$.
4. **Reasonableness.** $E$ is a "big" number in V/m and $B$ a tiny one in tesla only because $c$ is huge. Their energy densities are equal: $B^2/(2\mu_0) = E^2/(2\mu_0c^2) = \tfrac12\varepsilon_0E^2$, using $1/c^2=\mu_0\varepsilon_0$. ✓

> [!question] Faded step: fill in the blanks  
> A front travels in $+x$ with $\vec E = 150\ \text{V/m}$ pointing along $+z$.
>
> - Step 1 (given): $c = 3.00\times10^8$ m/s.
> - Step 2: $B = E/c = $ ______
> - Step 3: $\hat z\times\hat B = \hat x$, so $\hat B = $ ______

> [!check]- Answer & Why  
> **Step 2:** $B = 150/(3.00\times10^8) = 5.0\times10^{-7}$ T, because the ratio $E/B = c$ holds at every instant.  
> **Step 3:** $\hat B = -\hat y$. Since $\hat z\times\hat y = -\hat x$, flipping $\hat y$ to $-\hat y$ gives $+\hat x$. The thumb rule always requires $\vec E\times\vec B$ to point along the travel direction.

#### Misconception 1: "E and B are a quarter cycle apart and take turns"

**Where it comes from.** In an LC circuit the capacitor voltage and inductor current really are a quarter cycle apart, and energy sloshes between two separate parts. Also, a sinusoid's *rate* leads it by a quarter cycle, and Faraday's law is about a rate.

**Why it fails here.** The quarter-cycle lead is between a quantity and *its own rate*. Faraday's law compares the slope of $E$ in $x$ with the rate of $B$ in $t$. For a traveling shape, a slope in $x$ and a rate in $t$ are proportional (the factor is $v$), so they have the *same shape*. Therefore $E$ and $B$ themselves have the same shape too. And as computed above, the energy in each field is equal at every point at every instant, so nothing is "handed off."

> [!question] Test the claim  
> Suppose $E_y = E_0\sin(kx-\omega t)$ and $B_z = B_0\cos(kx-\omega t)$, a quarter cycle apart. Plug both into $\partial E_y/\partial x = -\partial B_z/\partial t$. Does it work? Then repeat with $B_z = B_0\sin(kx-\omega t)$ and find $E_0/B_0$.

> [!check]- Answer & Why  
> Let $\phi = kx-\omega t$. Quarter-cycle version: the left side is $kE_0\cos\phi$ and the right side is $-\partial_t(B_0\cos\phi) = -\omega B_0\sin\phi$. The first is zero exactly where the second is largest, so the law fails everywhere except isolated points.  
> In-phase version: the left side is $kE_0\cos\phi$ and the right side is $-\partial_t(B_0\sin\phi) = \omega B_0\cos\phi$. They match when $kE_0 = \omega B_0$, so $E_0/B_0 = \omega/k = c$. Only the in-phase pairing satisfies Faraday's law.

#### Misconception 2: "Electromagnetic waves need a material medium"

Sound is a pattern in a material (air pressure). Here the "pattern" is in $\vec E$ and $\vec B$ themselves, and each field is the *cause* of the other. A changing $\Phi_B$ makes $\vec E$ circulate (loop 1), and a changing $\Phi_E$ makes $\vec B$ circulate (loop 2). Look back at the derivation: no charge, no current and no material appeared anywhere, only $\mu_0$ and $\varepsilon_0$, the constants of empty space.

**Boundary conditions.** This model covers plane (flat-front) traveling waves in vacuum, far from sources. It does not say what *produces* such a front, nor what happens inside matter, nor how fields behave near a source where extra terms matter.

### Exit Check (Production & Transfer)

> [!question] Production: reproduce both loop steps  
> A flat front moves at unknown speed $v$ in $+x$ through vacuum, with $\vec E = E_0\hat y$ and $\vec B = B_0\hat z$ behind it and zero ahead of it. Without looking back, (a) state the loop and sign convention for Faraday's law and write the resulting equation, (b) do the same for Ampère–Maxwell, and (c) combine them to get $v$ and the relation between $E_0$ and $B_0$.

> [!check]- Answer & Why  
> **(a)** Use an $x$–$y$ rectangle of height $h$, counter-clockwise (area vector $+z$). Only the left leg is behind the front, so $\oint\vec E\cdot d\vec l = -E_0h$. The flux rate is $B_0hv$. Faraday gives $-E_0h = -B_0hv$, so $E_0 = vB_0$.  
> **(b)** Use an $x$–$z$ rectangle of height $w$, walked up the left leg (area vector $+y$). Then $\oint\vec B\cdot d\vec l = B_0w$ and $d\Phi_E/dt = E_0wv$. Ampère–Maxwell gives $B_0 = \mu_0\varepsilon_0vE_0$.  
> **(c)** Substituting (a) into (b) gives $1 = \mu_0\varepsilon_0v^2$, so $v = 1/\sqrt{\mu_0\varepsilon_0} = c$ and $E_0 = cB_0$. The loops share the same $v$ because both flux rates come from the same moving front. That forces one speed.

> [!question] Transfer: a front running the other way  
> A flat front travels in the $-x$ direction through vacuum. Behind it, $\vec B$ has magnitude $4.0\times10^{-8}$ T and points along $+z$. Find the magnitude and direction of $\vec E$.

> [!check]- Answer & Why  
> $E = cB = (3.00\times10^8)(4.0\times10^{-8}) = 12\ \text{V/m}$. For the direction, $\vec E\times\vec B$ must point along $-x$. Since $\hat y\times\hat z = +\hat x$, we need $-\hat y$: $\vec E$ points along $-y$. (Redoing loop 1 for a leftward front gives $E_y = -vB_z$, so the sign flips with the travel direction.)

> [!question] Transfer: a changed constant  
> In a hypothetical universe $\varepsilon_0$ is four times larger and $\mu_0$ is unchanged. What is the new speed of a front, and what is $E/B$ for it?

> [!check]- Answer & Why  
> $v = 1/\sqrt{\mu_0(4\varepsilon_0)} = \tfrac12\cdot\dfrac{1}{\sqrt{\mu_0\varepsilon_0}} = c/2$. The relation $E = vB$ came from Faraday's loop and still holds, so $E/B = c/2$. Both results follow because $v$ is fixed *only* by the two constants in the two laws.

### Retention Anchors

**Core primitives**

- Two circulation laws in vacuum: $\oint\vec E\cdot d\vec l = -d\Phi_B/dt$ and $\oint\vec B\cdot d\vec l = \mu_0\varepsilon_0\,d\Phi_E/dt$.
- Thin-loop reading: only the field *difference between the legs* contributes, giving $\partial E_y/\partial x = -\partial B_z/\partial t$ and $\partial B_z/\partial x = -\mu_0\varepsilon_0\,\partial E_y/\partial t$.
- Results: $c = 1/\sqrt{\mu_0\varepsilon_0}\approx 3.00\times10^8$ m/s, $E = cB$, and $\vec E\times\vec B$ points along travel.

**Causal edges**

- A moving front changes $\Phi_B$ through loop 1, which requires $E_0 = vB_0$.
- The same moving front changes $\Phi_E$ through loop 2, which requires $B_0 = \mu_0\varepsilon_0vE_0$.
- Both must hold, which pins down one speed $v = c$.
- Because $E$ and $B$ carry the same *shape* and equal energy density at every point, they peak and vanish together. They do not alternate.

**Boundary conditions**

- Valid for flat-front waves in vacuum, far from sources.
- Not covered here: what makes such a front, and behavior inside matter. The next unit (ch07.it05) takes up what produces such fronts.
