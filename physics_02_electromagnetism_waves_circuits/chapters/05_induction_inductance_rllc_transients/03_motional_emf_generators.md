## Motional EMF & Generators

### Advance Organizer

**Goal.** By the end of this unit you can:

1. Compute the voltage across a conductor that moves through a magnetic field.
2. Explain *where* that voltage comes from, using the force on moving charges.
3. Confirm the same number using flux change.
4. Predict the voltage a spinning coil produces at every instant.

**When this applies.** A conductor (a bar, a wire, or a coil of wire) moves relative to a *uniform* magnetic field. "Uniform" means the same strength and direction everywhere. No battery is involved.

**One-sentence refreshers**

- **Sinusoids (ch00.it13):** $A\sin(\omega t)$ swings smoothly between $+A$ and $-A$ with angular frequency $\omega$ (radians per second), and its rate of change is $A\omega\cos(\omega t)$, the same wave shifted a quarter cycle.
- **Magnetic force (ch04.it01):** A charge $q$ moving with velocity $\vec v$ in field $\vec B$ feels $\vec F = q\vec v\times\vec B$, perpendicular to both $\vec v$ and $\vec B$, and this force alone does no work.
- **Lenz's law (ch05.it02):** A coil's EMF has magnitude $N\,|d\Phi/dt|$, where $\Phi = BA\cos\theta$ is the flux, and the induced current's direction opposes the flux change.

**New in this unit (3 ideas):** *motional EMF* $B\ell v$, *charge separation by magnetic force*, and the *rotating-loop generator*.

> [!question] Entry Prediction  
> A metal bar 0.50 m long moves to the right at 4.0 m/s through a uniform field of 0.20 T pointing **into the page**. The bar is vertical on the page and touches nothing: no rails, no wires, no circuit.
>
> 1. Does any voltage appear between its two ends? Commit to yes or no.
> 2. If yes, which end is positive (top or bottom), and roughly how big is the voltage?

> [!check]- Answer & Why  
> **Yes. About 0.40 V, with the top end positive.**  
> The tempting answer is "no": there is no loop, so no flux to change, so no EMF. That reasoning only covers *current*. The bar's free electrons are carried along with it, so they are *moving charges in a magnetic field*. The magnetic force $q\vec v\times\vec B$ pushes them along the bar, and charge piles up at the ends until a voltage exists. A closed circuit is needed for current, not for EMF. The sections below derive the 0.40 V.

### Conceptual Why + Worked Example

#### Part 1: Why a moving bar becomes a battery

A metal bar is full of free electrons that can slide along it. When you move the bar, every free charge moves with it at velocity $\vec v$. A charge with velocity $\vec v$ in a field $\vec B$ feels $\vec F = q\vec v\times\vec B$, so the field pushes on every charge in the bar. If this push has a component *along* the bar, charge flows toward one end. That is **charge separation**.

Charge cannot leave the bar, so the pile-up builds an electric field $E$ inside the bar that pushes back. The pile-up stops growing when the two pushes cancel:

$$
qE = qvB \quad\Rightarrow\quad E = vB
$$

A uniform field $E$ along a length $\ell$ gives a potential difference $\Delta V = E\ell$. This voltage is the **motional EMF** (EMF produced by a conductor's motion):

$$
\boxed{\mathcal{E} = B\ell v}
$$

```mermaid
flowchart TD
  A["Pull the bar at speed v"] --> B["Magnetic force q v×B pushes free charges along the bar"]
  B --> C["Charges pile up at the ends: one end +, the other −"]
  C --> D["Electric field grows until qE = qvB"]
  D --> E["EMF = Eℓ = Bℓv"]
  E --> F["Closed by rails and a resistor: current I = Bℓv / R"]
  F --> G["Force on the current, IℓB, points against v"]
  G --> H["You must keep pulling: power F·v = I²R"]
  H -.-> A
```

#### Part 2: Worked Example A, the sliding bar

**Setup.** A bar of length $\ell = 0.50$ m slides right at $v = 4.0$ m/s along two rails. A resistor closes the loop on the left, and the whole loop has $R = 2.0\ \Omega$. The field is $B = 0.20$ T, into the page.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 285" width="100%" style="max-width:520px" role="img" aria-label="Sliding bar on rails (svg_diagram)">  
<title>Sliding bar on rails: charge separation and current direction (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="60" y1="70" x2="440" y2="70" />  
<line x1="60" y1="210" x2="440" y2="210" />  
<path d="M60,70 L60,100 L50,108 L70,124 L50,140 L70,156 L50,172 L60,180 L60,210" />  
</g>  
<line x1="300" y1="62" x2="300" y2="218" stroke="currentColor" stroke-width="7" stroke-linecap="round" />  
<g fill="currentColor" font-size="18" text-anchor="middle">  
<text x="130" y="111">×</text><text x="190" y="111">×</text><text x="250" y="111">×</text>  
<text x="130" y="151">×</text><text x="190" y="151">×</text><text x="250" y="151">×</text>  
<text x="130" y="191">×</text><text x="190" y="191">×</text><text x="250" y="191">×</text>  
<text x="360" y="201">×</text><text x="410" y="201">×</text><text x="420" y="116">×</text>  
</g>  
<g fill="currentColor" font-size="20" text-anchor="middle">  
<text x="300" y="50">+</text><text x="300" y="244">−</text>  
</g>  
<line x1="310" y1="150" x2="390" y2="150" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="350" y="141" text-anchor="middle" font-size="15" font-style="italic" fill="currentColor">v</text>  
<line x1="322" y1="130" x2="322" y2="86" stroke="`#d62828`" stroke-width="2.5" marker-end="url(#ahr)" />  
<text x="330" y="112" font-size="13" fill="`#d62828`">F = qv×B</text>  
<g stroke="`#1d6fd6`" stroke-width="3" fill="none">  
<line x1="210" y1="70" x2="170" y2="70" marker-end="url(#ahb)" />  
<line x1="170" y1="210" x2="210" y2="210" marker-end="url(#ahb)" />  
<line x1="88" y1="112" x2="88" y2="150" marker-end="url(#ahb)" />  
<line x1="284" y1="175" x2="284" y2="112" marker-end="url(#ahb)" />  
</g>  
<text x="110" y="52" font-size="13" fill="`#1d6fd6`">I (counterclockwise)</text>  
<text x="22" y="145" font-size="14" fill="currentColor">R</text>  
<text x="500" y="40" text-anchor="end" font-size="13" fill="currentColor">B: into page (×)</text>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="470" y1="140" x2="470" y2="72" marker-end="url(#ah)" />  
<line x1="470" y1="140" x2="470" y2="208" marker-end="url(#ah)" />  
<line x1="180" y1="250" x2="62" y2="250" marker-end="url(#ah)" />  
<line x1="180" y1="250" x2="298" y2="250" marker-end="url(#ah)" />  
</g>  
<text x="482" y="145" font-size="16" font-style="italic" fill="currentColor">ℓ</text>  
<text x="180" y="272" text-anchor="middle" font-size="13" fill="currentColor">x (grows at rate v)</text>  
</svg>

**Step 1: Check the geometry.** The bar is vertical (along $+y$), the velocity is along $+x$, and $\vec B$ is along $-z$. The three are mutually perpendicular, so $B\ell v$ applies.

**Step 2: Find the push direction.** For a positive charge, $\vec v\times\vec B = \hat x\times(-\hat z)\,vB = +\hat y\,vB$. The push is *up* the bar, so positive charge collects at the top and the top end is positive. This answers the entry prediction.

**Step 3: Balance the forces.** The magnetic push balances at $qE = qvB$, so $E = vB$. Then $\mathcal{E} = E\ell = (0.20)(0.50)(4.0) = 0.40$ V.

**Step 4: Cross-check with flux.** The loop's area is $\ell x$, where $x$ is the distance from the resistor to the bar. The flux is $\Phi = B\ell x$, so

$$
\left|\frac{d\Phi}{dt}\right| = B\ell\frac{dx}{dt} = B\ell v = 0.40\ \text{V}
$$

This is the same number from a different route. For direction, the flux into the page is *growing*, so by Lenz the induced current must create field *out of* the page inside the loop, which means counterclockwise. In the bar, counterclockwise means upward, matching Step 2.

**Step 5: Current.** $I = \mathcal{E}/R = 0.40/2.0 = 0.20$ A.

**Step 6: Force on the bar.** $F = I\ell B = (0.20)(0.50)(0.20) = 0.020$ N. Current $+\hat y$ crossed with $-\hat z$ gives $-\hat x$, so the force points *left*, against the motion (as Lenz requires).

**Step 7: Energy check.** You must pull at constant speed, so your power is $Fv = (0.020)(4.0) = 0.080$ W. The resistor dissipates $I^2R = (0.20)^2(2.0) = 0.080$ W. The numbers match, so your work becomes heat.

> **Wait, magnetic force does no work. So what delivers the energy?** Once current flows, each carrier has two velocity parts: the bar's $v$ (right) and a slow drift $u$ (up). The magnetic force then has two parts:
>
| Force part | Size | Power on one carrier |
| --- | --- | --- |
| Up (from $v$) | $qvB$ | $+qvB\cdot u$ |
| Left (from $u$) | $quB$ | $-quB\cdot v$ |
>
> The two cancel exactly. The field is a *middleman*: it turns your sideways pull into the carriers' forward push without adding or removing energy.

#### Part 3: Worked Example B, the rotating-loop generator

A **generator** is a device that turns mechanical rotation into electrical energy. Spin a coil in a magnetic field and every wire in it is moving, so every wire becomes a sliding bar.

**Setup.** A coil of $N = 50$ turns, each turn a rectangle $0.10\ \text{m}\times 0.20\ \text{m}$, so $A = 0.020\ \text{m}^2$. It spins at 60 revolutions per second (60 Hz, where *hertz* means cycles per second) about an axis perpendicular to a uniform $B = 0.30$ T. **Slip rings** (continuous metal rings touched by spring-loaded contacts) keep the coil's ends connected to the outside circuit while it turns.

**Step 1: Describe the orientation.** Let $\theta$ be the angle between the coil's area vector and $\vec B$. At $t = 0$ the coil faces the field head-on ($\theta = 0$), and $\theta = \omega t$ after that.

**Step 2: Write the flux linkage.** $N\Phi = NBA\cos\omega t$.

**Step 3: Convert the speed.** One revolution is $2\pi$ rad, so $\omega = 2\pi(60) = 377$ rad/s.

**Step 4: Take the rate.** The derivative of cosine is minus sine, with the chain-rule factor $\omega$. Taking the polarity of the first half-turn as positive:

$$
\mathcal{E}(t) = NBA\omega\sin\omega t, \qquad \mathcal{E}_{\text{peak}} = NBA\omega = (50)(0.30)(0.020)(377) \approx 113\ \text{V}
$$

**Step 5: Cross-check with motional EMF.** Only the two 0.20 m sides parallel to the axis matter: the $\vec v\times\vec B$ push on the two short end pieces points sideways to their length. Each long side sits $r = 0.05$ m from the axis, so its speed is $v = \omega r$. Only the part of $\vec v$ perpendicular to $\vec B$ counts, and that part is $v\sin\theta$. One side gives $B\ell v\sin\theta$. Going around the loop, the two sides' pushes point the same way and add:

$$
2B\ell(\omega r)\sin\theta = B\omega(\ell\cdot 2r)\sin\theta = BA\omega\sin\theta \text{ per turn}
$$

This matches Step 4.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 235" width="100%" style="max-width:500px" role="img" aria-label="Flux and EMF versus rotation angle (svg_diagram)">  
<title>Flux is a cosine, EMF is a sine: EMF peaks when flux is crossing zero (svg_diagram)</title>  
<line x1="40" y1="110" x2="440" y2="110" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5">  
<line x1="140" y1="30" x2="140" y2="190" />  
<line x1="240" y1="30" x2="240" y2="190" />  
</g>  
<polyline fill="none" stroke="`#1d6fd6`" stroke-width="2.5" points="40,40 56.7,42.4 73.3,49.4 90,60.5 106.7,75 123.3,91.9 140,110 156.7,128.1 173.3,145 190,159.5 206.7,170.6 223.3,177.6 240,180 256.7,177.6 273.3,170.6 290,159.5 306.7,145 323.3,128.1 340,110 356.7,91.9 373.3,75 390,60.5 406.7,49.4 423.3,42.4 440,40" />  
<polyline fill="none" stroke="`#d62828`" stroke-width="2.5" points="40,110 56.7,91.9 73.3,75 90,60.5 106.7,49.4 123.3,42.4 140,40 156.7,42.4 173.3,49.4 190,60.5 206.7,75 223.3,91.9 240,110 256.7,128.1 273.3,145 290,159.5 306.7,170.6 323.3,177.6 340,180 356.7,177.6 373.3,170.6 390,159.5 406.7,145 423.3,128.1 440,110" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="40" y="204">0°</text><text x="140" y="204">90°</text><text x="240" y="204">180°</text><text x="340" y="204">270°</text><text x="440" y="204">360°</text>  
<text x="240" y="224">rotation angle θ = ωt</text>  
</g>  
<text x="48" y="22" font-size="13" fill="`#1d6fd6`">flux Φ ∝ cos θ</text>  
<text x="190" y="22" font-size="13" fill="`#d62828`">EMF ∝ sin θ</text>  
</svg>

**Step 6: Read the shape.** The EMF is *zero* when the flux is at its maximum size ($\theta = 0°, 180°$), because the flux is momentarily not changing. The EMF is *largest* when the coil is edge-on to the field ($\theta = 90°$), where the flux is zero but changing fastest. The polarity flips every half-turn.

**Step 7: Check by experiment.** This script differentiates the flux numerically and compares it to the formula:

```python
import math

N, B, A = 50, 0.30, 0.020
w = 2 * math.pi * 60
phi = lambda s: N * B * A * math.cos(w * s)   # flux linkage
dt = 1e-6

for deg in (0, 30, 90, 150, 180, 270):
    t = math.radians(deg) / w
    numeric = -(phi(t + dt) - phi(t - dt)) / (2 * dt)
    formula = N * B * A * w * math.sin(w * t)
    print(f"{deg:4d} deg  numeric {numeric:8.2f} V   formula {formula:8.2f} V")
```

Both columns should agree. The 90° row should be about $+113.10$ V, the 30° row about $+56.55$ V, and the 270° row about $-113.10$ V. The 0° and 180° rows should be zero apart from rounding residue.

### Faded Example

> [!question] Faded Example: the bar in reverse  
> A bar of length $\ell = 0.40$ m slides **left** at $v = 3.0$ m/s along rails. The loop lies to the *left* of the bar, so the loop is shrinking. The whole loop has $R = 3.0\ \Omega$. The uniform field is $B = 0.50$ T pointing **out of** the page.
>
> **Step 1 (done):** The bar is along $\hat y$, $\vec v$ is along $-\hat x$, and $\vec B$ is along $+\hat z$. These are mutually perpendicular, so $B\ell v$ applies.
>
> **Step 2:** Compute $\vec v\times\vec B$ with $\vec v = -\hat x\,v$ and $\vec B = +\hat z\,B$. Does a positive charge get pushed up or down the bar? ______
>
> **Step 3:** $\mathcal{E} = B\ell v =$ ______ V
>
> **Step 4:** $I =$ ______ A. Which way does it circulate (clockwise or counterclockwise)? Verify with Lenz. ______
>
> **Step 5:** The magnetic force on the bar has size $I\ell B =$ ______ N and points ______ (relative to the bar's motion).
>
> **Step 6:** Power check: $Fv =$ ______ W versus $I^2R =$ ______ W.

> [!check]- Answer & Why  
> **Step 2:** $(-\hat x)\times\hat z = -(\hat x\times\hat z) = -(-\hat y) = +\hat y$, so the push is **up** the bar. The velocity *and* the field were both reversed relative to Example A, and two flips cancel, so the polarity is unchanged.
>
> **Step 3:** $(0.50)(0.40)(3.0) = 0.60$ V.
>
> **Step 4:** $I = 0.60/3.0 = 0.20$ A. Current goes up the bar, left along the top rail, down through the resistor, and right along the bottom rail, which is **counterclockwise**. Lenz check: the out-of-page flux is *shrinking*, so the induced current must add field out of the page inside the loop, and counterclockwise does that. ✓
>
> **Step 5:** $F = (0.20)(0.40)(0.50) = 0.040$ N. Current $\hat y$ crossed with $\vec B = \hat z$ gives $+\hat x$, so the force points **right**, opposite the bar's leftward motion.
>
> **Step 6:** $Fv = (0.040)(3.0) = 0.12$ W and $I^2R = (0.20)^2(3.0) = 0.12$ W. They match, because the work you do pulling the bar left against the magnetic force is exactly what the resistor turns into heat.

### Boundary Conditions & Failure Modes

$B\ell v$ is a *special case*. The general statement is that the EMF along a straight bar is $\mathcal{E} = (\vec v\times\vec B)\cdot\vec\ell$, where $\vec\ell$ points along the bar. The dot product keeps only the part of the push that lies *along* the bar.

| Condition | If violated | What to do |
| --- | --- | --- |
| $\vec v$, $\vec B$ and the bar mutually perpendicular | Only part of the push lies along the bar, so the EMF is smaller (zero if $\vec v\times\vec B$ is perpendicular to the bar) | Use $(\vec v\times\vec B)\cdot\vec\ell$, or compute the flux |
| Uniform field | The push varies along the bar, so $E = vB$ no longer holds at every point | Add up $vB\,d\ell$ piece by piece, or find $\Phi(t)$ |
| Flux through the circuit actually changes | No EMF, even though the conductor moves | Check $\Phi(t)$ first |
| Closed path for current | EMF exists but no current flows | Add a closed circuit, then use $I = \mathcal{E}/R$ |

> [!question] Misconception check 1  
> A square loop of wire slides at constant velocity entirely inside a region of uniform field, never touching its edge. Each vertical side is a bar moving across the field. Is the net EMF around the loop $B\ell v$, or something else?

> [!check]- Answer & Why  
> **Zero.** Each vertical side is pushed the same way in space (say, upward). Going *around* the loop, one side is traversed upward and the other downward, so the two EMFs oppose and cancel. The flux agrees: the loop's area and the field are both unchanged, so $d\Phi/dt = 0$. A moving loop does *not* automatically have an EMF. You need a change in flux, such as a loop entering or leaving the field, a changing area, or a changing angle.

> [!question] Misconception check 2  
> A student says: "The coil spins at a constant rate, so the voltage it produces must be constant." What is wrong, and what would you have to add to get one-signed output?

> [!check]- Answer & Why  
> A constant *rotation rate* is not a constant *rate of flux change*. The flux is $NBA\cos\omega t$, whose slope is $0$ at $\theta = 0°$, largest at $90°$, and reversed after $180°$. So the output follows $\sin\omega t$, a sinusoid that crosses zero twice per turn and reverses sign. With slip rings you get this alternating output directly. With a **commutator** (the split ring from the DC motor), which swaps the connections every half-turn, you flip the negative half so the output never changes sign. It is still bumpy, going from zero to peak twice per turn, rather than constant.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: hand-cranked generator  
> A coil has $N = 120$ turns, each $0.050\ \text{m}\times 0.080\ \text{m}$. It spins at 30 revolutions per second in a uniform $B = 0.25$ T, with the axis perpendicular to $\vec B$.  
> (a) What is the peak EMF?  
> (b) What is the EMF at the instant the coil faces the field head-on?  
> (c) How long after that instant does the EMF first reach half its peak?  
> (d) If you crank twice as fast, what changes about the output?

> [!check]- Answer & Why  
> **(a)** $A = 4.0\times10^{-3}\ \text{m}^2$ and $\omega = 2\pi(30) = 188.5$ rad/s, so $NBA\omega = (120)(0.25)(4.0\times10^{-3})(188.5) \approx 22.6$ V.  
> **(b)** Zero. Face-on means the flux is at its maximum, so it is momentarily not changing.  
> **(c)** $\sin\omega t = \tfrac12$ gives $\omega t = \pi/6$, so $t = 0.5236/188.5 \approx 2.78$ ms.  
> **(d)** Both the peak and the swing rate change. The peak is proportional to $\omega$, so it doubles to about 45.2 V, and the period halves from 33.3 ms to 16.7 ms. Faster rotation changes flux faster, and each wire cuts across the field faster.

> [!question] Transfer: a jet's wingtips  
> A jet with a 60 m wingspan flies level at 250 m/s due north. Where it is, Earth's magnetic field has a **downward** component of $5.0\times10^{-5}$ T. Treat the wing as a bar.  
> (a) How large is the potential difference between the wingtips?  
> (b) Which wingtip, left or right, is positive?

> [!check]- Answer & Why  
> **(a)** The wing, the velocity and the downward field component are mutually perpendicular, so $\mathcal{E} = B\ell v = (5.0\times10^{-5})(60)(250) = 0.75$ V.  
> **(b)** Use east $= \hat x$, north $= \hat y$, up $= \hat z$. Then $\vec v\times\vec B = \hat y\times(-\hat z) = -\hat x$, which points **west**. Positive charge is pushed west, so the west wingtip is positive. Facing north, west is on your left, so the **left** wingtip is positive. Same physics as the sliding bar: only the geometry changed.

### Retention Anchors

**Decision triggers**

- A conductor moves across a magnetic field with no battery: think *motional EMF*. First check that $\vec v$, $\vec B$ and the bar are mutually perpendicular.
- A coil spins: write $N\Phi = NBA\cos\omega t$, then take its rate to get $NBA\omega\sin\omega t$.
- You need a direction: use $\vec v\times\vec B$ on a positive charge, and confirm with Lenz. The two methods must agree.

**Invariants**

- $B\ell v$ (force picture) and $|d\Phi/dt|$ (flux picture) give the same number.
- Magnetic force does no net work. Mechanical power in equals electrical power out: $Fv = \mathcal{E}I = I^2R$.
- Generator peak: $\mathcal{E}_{\text{peak}} = NBA\omega$. It is largest when the flux is zero and zero when the flux is largest.

**Error traps**

- Using $B\ell v$ without checking perpendicularity.
- Saying any loop moving in a uniform field has an EMF. It needs changing flux.
- Saying steady rotation gives steady voltage. The output is a sinusoid.
- Using revolutions per second where $\omega$ (radians per second) is needed. Multiply by $2\pi$.
- Dropping the factor $N$ for the number of turns.
- Expecting current without a closed circuit. The EMF exists regardless.

**Next Steps.** Here the EMF came from a *moving* conductor. In the next unit (ch05.it04), nothing moves: the loop sits still and only the field changes with time. Then no magnetic force on moving charges can explain the push, so something else must be driving the charges.
