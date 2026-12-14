## Oscillation as the Shadow of Circular Motion

### Advance Organizer

**Where this fits.** Chapter 8 is about motion that goes back and forth. In ch08.it01 you met the restoring pattern: push an object away from equilibrium and a force pulls it back, so it swings through the middle, overshoots, and returns. This unit gives you a way to *draw* and *read* that motion, with no new force law and no calculus.

**Problem it solves.** In a cold scenario you may be told "a mass oscillates with amplitude $A$" and asked for its position, velocity, and acceleration at some instant. The method here lets you rebuild all three from geometry you already own.

**Three refreshers (one sentence each):**

- **ch01.it06:** An object moving at constant speed $v$ on a circle of radius $r$ still accelerates, toward the centre, with magnitude $v^2/r$.
- **ch06.it01:** An angle in radians is arc ÷ radius, and angular velocity $\omega=\Delta\theta/\Delta t$ is radians turned per second, so the rim moves at $v=r\omega$.
- **ch08.it01:** *Equilibrium* is the rest position, *amplitude* $A$ is the largest distance from it, and the restoring force points back toward it.

**New in this unit:** (1) cosine and sine of *any* angle as the shadows of a rotating arrow; (2) the formula $x=A\cos(\omega t+\varphi)$; (3) the phase relations between $x$, $v$, and $a$.

**Defaults used here (stated, not asked):** the arrow turns counterclockwise, angles are measured counterclockwise from the $+x$ axis, and the oscillator is a mass on a frictionless horizontal line. This unit takes $\omega$ as *given*. What sets $\omega$ for a real system is the next unit's job.

---

> [!question] Entry Prediction  
> A peg is fixed to the rim of a turntable (radius $A$) that spins counterclockwise at a *constant* rate. A lamp far above shines straight down, so the peg's shadow falls on a ruler laid along the turntable's $x$-axis through the centre. Commit to answers before reading on:
>
> 1. Does the shadow slide along the ruler at constant speed?
> 2. Where along the ruler is the shadow fastest? Where does it momentarily stop?

> [!check]- Answer & Why
>
> 1. **No.** The peg's speed is constant, but the shadow records only the *sideways part* of the peg's motion, and that part keeps changing.
> 2. **Fastest at the centre of the ruler:** the peg is passing the top or bottom of its circle, moving parallel to the ruler, so all of its motion is sideways. **Stopped at the two ends:** the peg is at the far left or right, moving straight along the lamp's rays, so none of its motion is sideways. The shadow slows, stops, and reverses. That is the look of back-and-forth motion, and you will make it exact below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the lamp and the turntable

Watch the shadow over one full turn of the peg:

- Peg at far right → shadow at the right end, $+A$.
- Peg at the top → shadow at the centre, moving left.
- Peg at far left → shadow at the left end, $-A$.
- Peg at the bottom → shadow at the centre, moving right.
- Peg back at far right → one full cycle of the shadow.

One full turn of the peg equals one full back-and-forth of the shadow. The shadow is a mass oscillating on a line, and the peg is the "hidden" circular motion behind it.

#### Representational: arrow, angle, shadow

Replace the peg with an *arrow* of length $A$ from the centre $O$ to the peg. Its angle $\theta$ is measured counterclockwise from $+x$. The lamp's rays are vertical, so the shadow sits straight below the arrow tip, on the $x$-axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 205" width="100%" style="max-width:420px" fill="currentColor" font-size="11" role="img" aria-label="Reference arrow of length A at angle theta from the positive x axis; a dashed drop line lands on the x axis at x equals A cos theta">  
<title>Reference arrow and its shadow on the x axis (svg_diagram)</title>  
<circle cx="150" cy="110" r="80" fill="none" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="110" x2="330" y2="110" stroke="currentColor" stroke-opacity="0.6" />  
<line x1="150" y1="110" x2="201.4" y2="48.7" stroke="currentColor" stroke-width="2" marker-end="url(#ah1)" />  
<line x1="201.4" y1="48.7" x2="201.4" y2="110" stroke="currentColor" stroke-dasharray="4 3" />  
<circle cx="201.4" cy="110" r="4" />  
<path d="M175,110 A25,25 0 0 0 166.1,90.9" fill="none" stroke="currentColor" />  
<text x="181" y="102">θ</text>  
<text x="166" y="72" text-anchor="end">A</text>  
<text x="143" y="126" text-anchor="end">O</text>  
<text x="201.4" y="128" text-anchor="middle">shadow: x = A cos θ</text>  
<text x="326" y="104" text-anchor="end">+x</text>  
<text x="350" y="16" text-anchor="end">light shines straight down</text>  
</svg>

The shadow's position is the arrow's **signed horizontal component**, the same "signed components" idea you used for vectors. In vector language, $x=\vec{A}\cdot\hat{x}$, the projection of the arrow onto the $x$ direction. This *defines* $\cos\theta$ for **any** angle: it is the horizontal shadow of a length-1 arrow, and $\sin\theta$ is its vertical shadow.

---

For angles past $90^\circ$, build a right triangle against the nearest $x$-axis direction (similar triangles keep the ratios) and take the sign from where the arrow points.

| $\theta$ | arrow points | $\cos\theta$ (shadow on $x$) | $\sin\theta$ (shadow on $y$) |
| --- | --- | --- | --- |
| $0^\circ$ | right | $+1$ | $0$ |
| $30^\circ$ | up-right | $+0.866$ | $+0.5$ |
| $60^\circ$ | up-right | $+0.5$ | $+0.866$ |
| $90^\circ$ | up | $0$ | $+1$ |
| $120^\circ$ | up-left | $-0.5$ | $+0.866$ |
| $150^\circ$ | up-left | $-0.866$ | $+0.5$ |
| $180^\circ$ | left | $-1$ | $0$ |

For $120^\circ$, the triangle sits $60^\circ$ from the *left* axis, so the size is $\cos 60^\circ=0.5$ and the sign is negative.

#### Abstract: the rule

The arrow turns at constant $\omega$ (rad/s). Using *new = old + rate × Δt*, the angle at time $t$ is the starting angle plus $\omega t$:

$$
\theta=\omega t+\varphi\qquad\Longrightarrow\qquad x=A\cos(\omega t+\varphi)
$$

- **Phase** is the arrow's angle $\theta$ at a given instant.
- **Phase constant** $\varphi$ is the arrow's angle at $t=0$. It records *how the motion was started*.

**Dimension check:** $\omega t$ is (rad/s)(s) = rad, which is a pure angle, so the cosine gets a legitimate input. $A$ carries the metres.

---

#### Worked Example 1: position at an instant

**Problem.** $A=0.10\ \text{m}$, $\omega=2.0\ \text{rad/s}$, $\varphi=0$. Find $x$ at $t=1.0\ \text{s}$.

1. **Arrow angle.** $\theta=\omega t+\varphi=(2.0)(1.0)+0=2.0\ \text{rad}$. *Why:* the arrow turns at a steady rate from its start angle.
2. **Picture it in degrees.** One radian is $180^\circ/\pi\approx57.3^\circ$ (arc ÷ radius), so $\theta\approx114.6^\circ$. *Why:* past $90^\circ$ the arrow points up-left, so the shadow is left of centre and $x<0$.
3. **Size via reference triangle.** Angle from the left axis: $180^\circ-114.6^\circ=65.4^\circ$. Horizontal leg: $0.10\cos65.4^\circ=0.10(0.416)=0.0416\ \text{m}$.
4. **Attach the sign.** $x=-0.0416\ \text{m}\approx-4.2\ \text{cm}$.

**Check:** $|x|\le A$ ✓, and a calculator in radian mode gives $\cos(2.0)=-0.416$ ✓.

> [!question] Faded Example 1  
> Same oscillator ($A=0.10$ m, $\omega=2.0$ rad/s, $\varphi=0$). Step 1 is done for you: at $t=3.0$ s, $\theta=6.0$ rad. Finish it: (2) convert $\theta$ to degrees and say which way the arrow points, (3) find the reference angle and size, (4) give $x$ with its sign.

> [!check]- Answer & Why  
> (2) $6.0\times57.3^\circ\approx343.8^\circ$, which is just $16.2^\circ$ *short* of a full turn, so the arrow points right and slightly down. (3) The reference angle from the $+x$ axis is $360^\circ-343.8^\circ=16.2^\circ$, and $0.10\cos16.2^\circ=0.0960$ m. (4) The arrow points right, so $x=+0.096\ \text{m}$. The shadow is close to the right end, which makes sense: the arrow is nearly back at its starting direction.

---

### First-Principles Mechanism & Misconceptions

#### The velocity shadow

The mass's velocity is the *shadow of the tip's velocity*. The tip moves around the circle at speed $r\omega=A\omega$ (from ch06.it01), tangent to the circle, which means **perpendicular to the position arrow**. So the velocity arrow has length $A\omega$ and sits at angle $\theta+90^\circ$.

Turning an arrow by $90^\circ$ counterclockwise swaps its legs: the old vertical leg becomes the new horizontal leg, and the arrow now points left (for a first-quadrant start), so a minus sign appears. The horizontal shadow is therefore

$$
v=-A\omega\sin(\omega t+\varphi)
$$

#### The acceleration shadow

From ch01.it06, the tip accelerates toward the centre with magnitude $v^2/r=(A\omega)^2/A=A\omega^2$. "Toward the centre" is *opposite* to the position arrow, so this arrow sits at $\theta+180^\circ$, and its horizontal shadow is

$$
a=-A\omega^2\cos(\omega t+\varphi)
$$

But $A\cos(\omega t+\varphi)$ is exactly $x$. Therefore:

$$
\boxed{a=-\omega^2x}
$$

The acceleration is always opposite to the displacement and proportional to it. That is the restoring pattern from ch08.it01, now read straight off a circle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 235" width="100%" style="max-width:420px" fill="currentColor" font-size="11" role="img" aria-label="Position, velocity and acceleration arrows at the tip of the rotating arrow, with their horizontal shadows drawn below the circle">  
<title>Three locked arrows and their shadows (svg_diagram)</title>  
<circle cx="150" cy="110" r="80" fill="none" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="110" x2="330" y2="110" stroke="currentColor" stroke-opacity="0.5" />  
<line x1="150" y1="110" x2="201.4" y2="48.7" stroke="currentColor" stroke-opacity="0.6" stroke-width="2" marker-end="url(#ah2)" />  
<line x1="201.4" y1="48.7" x2="166.9" y2="19.8" stroke="currentColor" stroke-width="2" marker-end="url(#ah2)" />  
<line x1="201.4" y1="48.7" x2="178.3" y2="76.3" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
<line x1="201.4" y1="48.7" x2="201.4" y2="224" stroke="currentColor" stroke-opacity="0.4" stroke-dasharray="2 3" />  
<circle cx="201.4" cy="110" r="4" />  
<line x1="201.4" y1="207" x2="166.9" y2="207" stroke="currentColor" stroke-width="2" marker-end="url(#ah2)" />  
<line x1="201.4" y1="224" x2="178.3" y2="224" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
<text x="162" y="17" text-anchor="end">v (tangent)</text>  
<text x="188" y="90">a (to centre)</text>  
<text x="158" y="94" text-anchor="end">A</text>  
<text x="208" y="126">x &gt; 0</text>  
<text x="212" y="210">shadow of v: points left</text>  
<text x="212" y="227">shadow of a: points left</text>  
</svg>

---

#### Phase relations and a full readout

The three arrows (position at $\theta$, velocity at $\theta+90^\circ$, acceleration at $\theta+180^\circ$) are **locked together** and rotate as one. Locked arrows keep fixed time offsets between their shadows. With $\varphi=0$ and counterclockwise turning:

| arrow angle $\theta=\omega t$ | $x$ | $v$ | $a$ |
| --- | --- | --- | --- |
| $0^\circ$ | $+A$ | $0$ | $-A\omega^2$ |
| $90^\circ$ | $0$ | $-A\omega$ | $0$ |
| $180^\circ$ | $-A$ | $0$ | $+A\omega^2$ |
| $270^\circ$ | $0$ | $+A\omega$ | $0$ |
| $360^\circ$ | $+A$ | $0$ | $-A\omega^2$ |

Read the table as phase relations:

- **$a$ is in antiphase with $x$** (half a turn apart): when $x$ is at its maximum, $a$ is at its most negative.
- **$v$ runs a quarter turn ahead of $x$:** $v$ is at its extreme when $x$ is passing through zero, and $v$ is zero when $x$ is at an extreme.

#### Worked Example 2: full readout

**Problem.** Same oscillator as Example 1 ($A=0.10$ m, $\omega=2.0$ rad/s, $\varphi=0$), at $t=1.0$ s. Find $v$ and $a$.

1. **Tip speed and tip acceleration.** $A\omega=0.20\ \text{m/s}$; $A\omega^2=0.10(4.0)=0.40\ \text{m/s}^2$. *Dimension check:* m·(rad/s) → m/s, m·(rad/s)² → m/s², since the radian is a ratio.
2. **Velocity arrow angle.** $114.6^\circ+90^\circ=204.6^\circ$, pointing left and slightly down.
3. **Velocity shadow.** Reference angle from the left axis: $24.6^\circ$. $v=-0.20\cos24.6^\circ=-0.182\ \text{m/s}$.
4. **Acceleration shadow via the rule.** $a=-\omega^2x=-(4.0)(-0.0416)=+0.166\ \text{m/s}^2$.
5. **Cross-check with geometry.** The acceleration arrow is at $294.6^\circ$, which is $65.4^\circ$ short of a full turn: $0.40\cos65.4^\circ=+0.166$ ✓.

**Sense check:** $x<0$ and $v<0$, so the mass is left of centre and still moving left, away from the centre. $a>0$ points back toward the centre, so the mass is slowing down. ✓

> [!question] Faded Example 2  
> $A=0.20$ m, $\omega=3.0$ rad/s, $\varphi=0$. At the instant the arrow is at $\theta=60^\circ$, find $x$, $v$, $a$. Start with the tip's speed and acceleration, then use shadows or $a=-\omega^2x$.

> [!check]- Answer & Why  
> Tip speed $A\omega=0.60$ m/s; tip acceleration $A\omega^2=1.8$ m/s². $x=0.20\cos60^\circ=+0.10$ m. $v=-0.60\sin60^\circ=-0.52$ m/s (moving left, toward the centre). $a=-\omega^2x=-(9.0)(0.10)=-0.90$ m/s², which also equals $-1.8\cos60^\circ$ ✓. The arrow is in the first quadrant, so $x>0$ with the shadow moving toward the centre, and $a$ pulls left too: the mass is *speeding up* as it heads toward the middle.

---

#### Misconception 1: "Zero velocity means zero force"

> [!question] Predict  
> At the instant the mass is momentarily at rest at its far right end ($v=0$), what is the net force on it: zero, small, or the largest it ever gets? Use the table above to decide.

> [!check]- Refute & Repair  
> **Refute.** The table shows $v=0$ exactly when $|a|=A\omega^2$ is **largest**. By $\Sigma F=ma$, the net force is largest there too; the spring is stretched the most, so it pulls the hardest. Meanwhile at the centre, $v$ is largest but $a=0$, so the net force is zero. **Repair.** Force tells you how velocity is *changing*, not what velocity *is* (the impetus fallacy treats force as something carried by the motion). At a turning point the velocity is zero *because* the large force has used up the outward motion and is about to reverse it.

#### Misconception 2: "The mass is really moving in a circle"

> [!question] Predict  
> A mass slides on a straight frictionless track attached to a spring. Is there a circle anywhere in the physical setup? What does the tip of the rotating arrow do that the mass cannot?

> [!check]- Refute & Repair  
> **Refute.** There is no circle. The mass moves on a *line*, with no sideways or vertical motion at all. The arrow's tip moves at constant speed $A\omega$; the mass's speed ranges from $0$ at the ends up to $A\omega$ at the centre. **Repair.** The circle is a *drawing tool*: the mass and the arrow's shadow obey the same equation, $x=A\cos(\omega t+\varphi)$. That is all they share.

---

#### Boundary conditions

A single sinusoid describes motion **only if**:

1. The restoring force is proportional to displacement and always points back to equilibrium.
2. Nothing drains or feeds energy (speed-dependent drag would shrink $A$ over time, so the fixed-$A$ formula would fail).
3. One steady oscillation is present, not a mixture of several.

---

### Contrasting Cases

| Case | Situation | $\varphi$ | $x(0)$ | $v(0)$ | $a(0)$ | Single sinusoid? |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Mass pulled to $+A$ and released from rest | $0^\circ$ | $+A$ | $0$ | $-A\omega^2$ | ✓ |
| 2 | Same mass at rest at equilibrium, struck so it moves right | $-90^\circ$ | $0$ | $+A\omega$ | $0$ | ✓ |
| 3 | Turntable peg starting at the top, shadow heading left | $+90^\circ$ | $0$ | $-A\omega$ | $0$ | ✓ |
| 4 (non-example) | Puck bouncing at constant speed between two walls | none | varies | $\pm$ constant | $0$ between walls, huge at walls | ✗ |

**What to notice.**

- Cases 1–3 differ **only in how they were started**, which means only in $\varphi$. The rest of the formula is the same.
- In Case 2: $x=A\cos(\omega t-90^\circ)=A\sin\omega t$, which starts at zero and rises ✓.
- Case 4 fails every test: its speed is constant, its acceleration is zero (not $-\omega^2x$), and it jolts at the walls. A back-and-forth path alone does not make motion sinusoidal; the *restoring pattern* does.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without notes, explain in three steps why the acceleration of the oscillating mass satisfies $a=-\omega^2x$, starting from an arrow of length $A$ turning at rate $\omega$.

> [!check]- Answer & Why  
> (1) The tip moves at speed $A\omega$ on a circle of radius $A$, so its acceleration points to the centre with magnitude $v^2/r=A\omega^2$. (2) "To the centre" is opposite to the position arrow, so its horizontal shadow is $-A\omega^2\cos\theta$. (3) Since $x=A\cos\theta$, this equals $-\omega^2x$. The minus sign comes from the acceleration arrow pointing opposite to the position arrow.

> [!question] 2. Discrimination  
> Which of these snapshots **cannot** occur in ideal simple harmonic motion?  
> (a) $x=+0.05$ m and $a=+3$ m/s²  
> (b) $x=0$, $v=-0.4$ m/s, $a=0$  
> (c) $x=+A$, $v=0$, $a=-A\omega^2$  
> Then: at which snapshot is the net force largest?

> [!check]- Answer & Why  
> **(a) cannot occur.** $a$ must have the *opposite* sign to $x$ ($a=-\omega^2x$). (b) is the centre crossing at full speed with zero force ✓. (c) is a turning point ✓. The net force is largest at (c), the turning point, because $|a|=\omega^2|x|$ is greatest at maximum displacement.

> [!question] 3. Novel transfer  
> A mass oscillates with $A=0.050$ m, $\omega=8.0$ rad/s, $\varphi=+90^\circ$. (i) Find its maximum speed and maximum acceleration. (ii) Which way is it moving at $t=0$? (iii) After the arrow has turned a further $30^\circ$ ($\theta=120^\circ$), find $x$, $v$, $a$ and the time elapsed.

> [!check]- Answer & Why  
> (i) $v_{\max}=A\omega=0.40$ m/s; $a_{\max}=A\omega^2=3.2$ m/s². (ii) At $\theta=90^\circ$: $x=0$, $v=-0.40$ m/s, so it moves toward $-x$ through the centre. (iii) $x=0.050\cos120^\circ=-0.025$ m; $v=-0.40\sin120^\circ=-0.35$ m/s; $a=-\omega^2x=-(64)(-0.025)=+1.6$ m/s² (check: $3.2\cos60^\circ=1.6$ ✓). The turn of $30^\circ=0.524$ rad takes $0.524/8.0=0.065$ s. The signs say: left of centre, moving left, with the acceleration pointing right, so the mass is slowing as it nears the left end.

> [!question] 4. Spiral link (ch00.it05, ch01.it06, ch06.it01)  
> For $A=0.050$ m and $\omega=8.0$ rad/s: (a) how long does the arrow take to turn $90^\circ$? (b) What is the tip's speed? (c) What is the tip's centripetal acceleration $v^2/r$, and does it equal $A\omega^2$? (d) Draw the reference triangle for a $150^\circ$ arrow and give $\cos150^\circ$ and $\sin150^\circ$.

> [!check]- Answer & Why  
> (a) $90^\circ=\pi/2=1.571$ rad, so $t=1.571/8.0=0.196$ s (radians ÷ rate). (b) $v=r\omega=0.050\times8.0=0.40$ m/s. (c) $v^2/r=0.16/0.050=3.2$ m/s², which equals $A\omega^2=0.050(64)=3.2$ ✓, because $(A\omega)^2/A$ simplifies to $A\omega^2$. (d) The triangle sits $30^\circ$ from the left axis: $\cos150^\circ=-0.866$ (left), $\sin150^\circ=+0.5$ (up).

> [!question] 5. Graph reading  
> An $x$–$t$ graph starts at $+A$ at $t=0$ and first crosses zero at a quarter of a cycle. At what instants (as fractions of a cycle) is $v$ most negative, and $a$ most positive?

> [!check]- Answer & Why  
> $v$ is most negative at the **quarter-cycle mark**, where $x$ crosses zero heading downward (arrow at $90^\circ$, $v=-A\omega$). $a$ is most positive at the **half-cycle mark**, where $x=-A$ (arrow at $180^\circ$, $a=-\omega^2(-A)=+A\omega^2$). This matches "$v$ runs a quarter turn ahead of $x$; $a$ is opposite to $x$".

---

### Retention Anchors

**Primitives**

- $\cos\theta$ and $\sin\theta$ for any angle are the horizontal and vertical shadows of a unit arrow.
- $x=A\cos(\omega t+\varphi)$: $\omega$ is the turning rate, $\varphi$ is the starting angle, $A$ is the arrow length.
- Three locked arrows: position at $\theta$, velocity ($A\omega$) at $\theta+90^\circ$, acceleration ($A\omega^2$) at $\theta+180^\circ$. Their shadows are $x$, $v$, $a$.

**Causal edges**

- Tip moves on a circle → tip accelerates inward → its shadow acceleration is opposite to the shadow position → $a=-\omega^2x$.
- $v$ is largest where $x=0$ and zero where $|x|$ is largest; $|a|$ is largest where $|x|$ is largest.

**Refuted misconceptions**

- "Zero velocity means zero force" is false: the restoring force is largest at the turning points.
- "The mass moves in a circle" is false: it moves on a line, and the circle is a construction.

**Boundary:** a single sinusoid describes only ideal restoring-force motion with no drag. **Next:** ch08.it03, where you ask what sets $\omega$ and how long one cycle takes.
