## Energy in Oscillation

### Advance Organizer

**Where you are.** Earlier in this chapter you described a block on a spring by its motion, $x = A\cos(\omega t+\varphi)$ with $\omega=\sqrt{k/m}$. This unit looks at the same motion through the **energy ledger**, a running account of where the system's energy is stored. The ledger answers "how fast is the block going *here*?" without needing the time at all.

**Two quick refreshers.**

- *ch04.it04:* An energy bar chart lists each stored form of energy at a snapshot. If nothing outside does work and nothing turns into heat, the bars add to the same total at every snapshot: $K_i+U_i=K_f+U_f$.
- *ch08.it03:* Matching $a=-(k/m)x$ with $a=-\omega^2x$ gave $\omega=\sqrt{k/m}$ and $T=2\pi/\omega$.

**Problems this unit solves.**

1. Find the speed at any position of a spring oscillation.
2. Audit a time-stepped simulation (the "new = old + rate × Δt" loop from ch00.it07) by checking whether its energy stays constant.

> [!question] Entry Prediction  
> A block on a frictionless horizontal spring is released from rest at $x=+A$. At the centre ($x=0$) it reaches its top speed, with kinetic energy $K_{max}$. When the block is only **halfway** to the centre ($x=A/2$), is its kinetic energy  
> (a) less than half of $K_{max}$, (b) exactly half, or (c) more than half?  
> Commit to one and a reason before opening the answer.

> [!check]- Answer & Why  
> **(c) more than half. The kinetic energy is $\tfrac34K_{max}$.** Spring energy $\tfrac12kx^2$ depends on the *square* of the stretch. At half the stretch, only $\tfrac14$ of the starting spring energy is still stored, so $\tfrac34$ has already become kinetic. The speed is then $\sqrt{3/4}\approx0.87$ of the top speed. Halfway in *position* is not halfway in *energy*. The model below shows exactly why.

### Concrete-to-Abstract Model

**Step 1: a concrete case.** A block of mass $m=0.50$ kg sits on a frictionless horizontal table, attached to a spring of stiffness $k=200$ N/m. You pull it to $x=+0.10$ m and release it from rest.

Choose the system as block plus spring. The table's normal force and Earth's pull are perpendicular to the motion, so they do zero work (work is the force component *parallel* to the displacement, times the displacement). There is no friction, so nothing becomes heat. The ledger has only two entries: kinetic energy $K=\tfrac12mv^2$ and spring energy $U=\tfrac12kx^2$.

A **turning point** is where the block momentarily stops and reverses direction. At the release point, $v=0$, so $K=0$ and all the energy is in the spring:

$$
E=\tfrac12kA^2=\tfrac12(200)(0.10)^2=1.00\ \text{J}
$$

Because nothing enters or leaves, $K+U$ must equal $1.00$ J at every snapshot (one block ≈ 0.1 J, rounded):

| Snapshot | $x$ (m) | $U=\tfrac12kx^2$ | $K=E-U$ | Bars (U / K) |
| --- | --- | --- | --- | --- |
| Release (turning point) | +0.10 | 1.00 J | 0 | `UUUUUUUUUU` / |
| Partway in | +0.06 | 0.36 J | 0.64 J | `UUUU` / `KKKKKK` |
| Centre | 0 | 0 | 1.00 J | / `KKKKKKKKKK` |
| Partway out | −0.06 | 0.36 J | 0.64 J | `UUUU` / `KKKKKK` |
| Far turning point | −0.10 | 1.00 J | 0 | `UUUUUUUUUU` / |

**Step 2: the structure.** In the picture below, the curve is $U(x)$. The flat dashed line is the constant total $E$. At any position, the gap between the curve and the line is $K$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 262" role="img" font-family="sans-serif" font-size="12">  
<title>Energy versus position for a spring-block system (svg_diagram)</title>  
<line x1="28" y1="30" x2="28" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="28" y1="210" x2="370" y2="210" stroke="currentColor" stroke-width="1" />  
<text x="28" y="14" fill="currentColor">energy (J)</text>  
<text x="24" y="34" text-anchor="end" fill="currentColor">1.0</text>  
<text x="24" y="214" text-anchor="end" fill="currentColor">0</text>  
<line x1="40" y1="30" x2="360" y2="30" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="360" y="22" text-anchor="end" fill="currentColor">E = ½kA² = 1.0 J (constant)</text>  
<path d="M40,30 Q200,390 360,30" fill="none" stroke="`#d9822b`" stroke-width="2.5" />  
<text x="62" y="120" fill="`#d9822b`">U = ½kx²</text>  
<line x1="296" y1="30" x2="296" y2="145" stroke="`#2a7de1`" stroke-width="4" />  
<line x1="296" y1="145" x2="296" y2="210" stroke="`#d9822b`" stroke-width="4" />  
<circle cx="296" cy="145" r="4" fill="currentColor" />  
<text x="288" y="90" text-anchor="end" fill="`#2a7de1`">K = 0.64 J</text>  
<text x="304" y="195" fill="`#d9822b`">U = 0.36 J</text>  
<text x="200" y="150" text-anchor="middle" fill="currentColor">centre: K = E, U = 0</text>  
<text x="40" y="228" text-anchor="middle" fill="currentColor">−A</text>  
<text x="200" y="228" text-anchor="middle" fill="currentColor">0</text>  
<text x="296" y="228" text-anchor="middle" fill="currentColor">+0.06</text>  
<text x="360" y="228" text-anchor="middle" fill="currentColor">+A</text>  
<text x="200" y="250" text-anchor="middle" fill="currentColor">position x (m)</text>  
</svg>

**Step 3: the invariant and the speed formula.** Since $K+U=\tfrac12kA^2$ always:

$$
\tfrac12mv^2+\tfrac12kx^2=\tfrac12kA^2\quad\Longrightarrow\quad v^2=\frac{k}{m}\,(A^2-x^2)
$$

Dimension check: $(\text{N/m})/\text{kg}\times\text{m}^2=\text{m}^2/\text{s}^2$, so $v$ has units of m/s. ✓

For the block at $x=0.06$ m: $v^2=\frac{200}{0.50}(0.0100-0.0036)=400(0.0064)=2.56$, so $v=1.6$ m/s. Check: $K=\tfrac12(0.50)(2.56)=0.64$ J ✓. The ledger gives only the **speed**. The direction comes from where the block is heading (inward after release, then reversing at each turning point).

**Cross-check with the cosine model.** With $\varphi=0$, $x=A\cos\omega t$ and $v=-A\omega\sin\omega t$. Using $m\omega^2=k$:

$$
K=\tfrac12kA^2\sin^2\omega t,\qquad U=\tfrac12kA^2\cos^2\omega t
$$

Since $\cos^2+\sin^2=1$ (Pythagorean theorem on the rotating arrow), $K+U=\tfrac12kA^2$ ✓. Each form peaks exactly when the other is zero. The block crosses the centre twice per period, so $K$ peaks twice per period.

### Worked → Faded Practice + Misconception Repair

**Worked Example: energy audit of a time-stepped spring.** Use the update rule from ch00.it07 with **old values** for both updates. Let $m=1$ kg, $k=1$ N/m, $\Delta t=0.5$ s, start at $x=1$ m, $v=0$. Each step does:

$$
a=-x_{old},\qquad x_{new}=x_{old}+v_{old}\Delta t,\qquad v_{new}=v_{old}+a\,\Delta t
$$

*Step A: set the ledger target.* $E_0=\tfrac12(1)(0)^2+\tfrac12(1)(1)^2=0.5$ J. A frictionless spring must stay at $0.5$ J forever.

*Step B: run the loop and record the energy each time.*

| $n$ | $x$ (m) | $v$ (m/s) | $E=\tfrac12v^2+\tfrac12x^2$ (J) | $E_n/E_{n-1}$ |
| --- | --- | --- | --- | --- |
| 0 | 1.000 | 0.000 | 0.500 |  |
| 1 | 1.000 | −0.500 | 0.625 | 1.25 |
| 2 | 0.750 | −1.000 | 0.781 | 1.25 |
| 3 | 0.250 | −1.375 | 0.977 | 1.25 |
| 4 | −0.4375 | −1.500 | 1.221 | 1.25 |

*Step C: read the audit.* The energy climbs by exactly the same factor each step, which means a rule is at work, not random rounding. Since no outside agent adds energy, the simulation is **wrong**, and the error is systematic.

*Step D: find the cause.* Use $(a+b)^2=a^2+2ab+b^2$. For $m=k=1$ the energy is $\tfrac12(x^2+v^2)$, and the new values are $x'=x+v\Delta t$, $v'=v-x\Delta t$:

$$
x'^2+v'^2=\big(x^2+2xv\Delta t+v^2\Delta t^2\big)+\big(v^2-2xv\Delta t+x^2\Delta t^2\big)=(x^2+v^2)(1+\Delta t^2)
$$

The cross terms $\pm2xv\Delta t$ cancel, but the leftover $\Delta t^2$ terms do not. With $\Delta t=0.5$, the factor is $1.25$ ✓. For a general spring the factor is $1+(k/m)\Delta t^2$.

*Step E: the geometry.* Treat $(x,v)$ as an arrow whose length squared is $2E$. The step moves the arrow's tip by $(v\Delta t,\,-x\Delta t)$. This is perpendicular to the arrow itself (dot product $xv\Delta t-vx\Delta t=0$). Stepping along a tangent always lands *outside* the circle, and the Pythagorean theorem gives the new length as $r\sqrt{1+\Delta t^2}$.

*Boundary.* A smaller $\Delta t$ slows the growth but never removes it. Covering 2 s takes 4 steps at $\Delta t=0.5$ (energy ×$1.25^4\approx2.44$) or 10 steps at $\Delta t=0.2$ (×$1.04^{10}\approx1.48$). A common repair is to update $v$ first and then use the *new* $v$ for the position. The energy then wobbles slightly instead of climbing without limit.

> [!question] Faded Step 1: audit one more run  
> Same spring ($m=k=1$), same start ($x=1$, $v=0$), but $\Delta t=0.2$ s. (i) Do one old-value step and compute $E_1$. (ii) Without computing a second step, predict $E_2$.

> [!check]- Answer & Why  
> (i) $a=-1$, so $x_1=1+0=1$ and $v_1=0+(-1)(0.2)=-0.2$. Then $E_1=\tfrac12(0.04)+\tfrac12(1)=0.52$ J. (ii) The factor per step is $1+\Delta t^2=1.04$, so $E_2=0.52\times1.04=0.5408$ J. Direct check: $x_2=1+(-0.2)(0.2)=0.96$, $v_2=-0.2-0.2=-0.4$, giving $E_2=0.08+0.4608=0.5408$ ✓. The prediction works because the cause (a step perpendicular to the radius) is the same every step.

> [!question] Faded Step 2: speed from the ledger  
> A block ($m=2.0$ kg) on a spring ($k=50$ N/m) is released from rest at $x=0.20$ m.  
> *Given:* $E=\tfrac12kA^2=\tfrac12(50)(0.20)^2=1.0$ J, and at $x=0.12$ m, $U=\tfrac12(50)(0.12)^2=0.36$ J.  
> *Your turn:* find $K$ and the speed at $x=0.12$ m.

> [!check]- Answer & Why  
> $K=E-U=1.0-0.36=0.64$ J. Then $\tfrac12(2.0)v^2=0.64$, so $v^2=0.64$ and $v=0.8$ m/s. Cross-check: $\omega=\sqrt{50/2}=5$ rad/s, and $v=\omega\sqrt{A^2-x^2}=5\sqrt{0.0400-0.0144}=5(0.16)=0.8$ m/s ✓. Subtracting the known spring energy from the fixed total is the whole method.

**Misconception 1: "Doubling the amplitude doubles the stored energy."** The energy is the area of the triangle under the force-stretch line $F=kx$, with base $A$ and height $kA$:

$$
E=\tfrac12\cdot A\cdot kA=\tfrac12kA^2
$$

Doubling $A$ doubles the base *and* the height, so the area grows by $2\times2=4$. With the block above, $A=0.10$ m stores $1.0$ J and $A=0.20$ m stores $4.0$ J. The extra $0.10$ m of stretch costs $3.0$ J, three times the first $0.10$ m, because the spring pushes back harder the further it is stretched. The top speed only doubles ($v_{max}=A\omega$), but kinetic energy goes as $v^2$, so it quadruples.

**Misconception 2: "At the centre the spring force is zero, so nothing is happening energetically."** Zero force means *zero spring energy* ($U=0$), not zero energy. At $x=0$ the entire $E$ is kinetic and the block moves fastest.

### Exit Check (Production & Transfer)

> [!question] Question 1 (production)  
> A block ($m=0.20$ kg) on a spring ($k=80$ N/m) is released from rest at $x=+0.15$ m on a frictionless table. Find (a) the total energy, (b) the speed at $x=+0.09$ m, (c) the top speed.

> [!check]- Answer & Why  
> (a) $E=\tfrac12(80)(0.15)^2=0.90$ J. (b) $U=\tfrac12(80)(0.09)^2=0.324$ J, so $K=0.576$ J, and $v^2=2(0.576)/0.20=5.76$, giving $v=2.4$ m/s. (c) At the centre $K=E$, so $v^2=2(0.90)/0.20=9$ and $v_{max}=3.0$ m/s. Check: $\omega=20$ rad/s gives $\omega\sqrt{0.0225-0.0081}=20(0.12)=2.4$ ✓ and $\omega A=3.0$ ✓. The total is fixed by the release point, and every other speed follows by subtraction.

> [!question] Question 2 (causal explanation, simulation)  
> A simulated spring has $m=1$ kg, $k=4$ N/m, starts at $x=0.5$ m, $v=0$, and uses old-value updates with $\Delta t=0.1$ s. (a) Compute $x_1$, $v_1$ and $E_1$ after one step, and compare with $E_0$. (b) In one or two sentences, explain why a real frictionless spring could never behave this way.

> [!check]- Answer & Why  
> (a) $E_0=\tfrac12(4)(0.5)^2=0.50$ J. Then $a=-4(0.5)=-2$ m/s², so $x_1=0.5+0=0.5$ m and $v_1=0+(-2)(0.1)=-0.2$ m/s. $E_1=\tfrac12(1)(0.04)+\tfrac12(4)(0.25)=0.52$ J, which is $E_0\times1.04$, matching $1+(k/m)\Delta t^2=1+4(0.01)$. (b) The system has no outside work and no friction, so $K+U$ must stay at $0.50$ J. The simulation gains energy because each step moves the state along a tangent that lies outside the constant-energy circle, so the energy audit exposes a flaw in the method, not in the physics.

> [!question] Question 3 (transfer: the damping boundary)  
> The original block ($m=0.50$ kg, $k=200$ N/m) is released from $x=+0.10$ m, but now the table has kinetic friction. It slides to the far side and stops momentarily at $x=-0.09$ m. (a) How much energy has left the spring-block ledger? (b) What constant friction force does this imply? (c) Why will the amplitude keep shrinking on later swings?

> [!check]- Answer & Why  
> (a) Start: $\tfrac12(200)(0.10)^2=1.00$ J. At the far turning point $v=0$, so only spring energy remains: $\tfrac12(200)(0.09)^2=0.81$ J. The missing $0.19$ J became thermal energy. (b) The sliding distance was $0.10+0.09=0.19$ m, and thermal energy $=f_k\times$ distance, so $f_k=0.19/0.19=1.0$ N. (c) Each pass converts more mechanical energy into heat, so $E$ falls, and since $E=\tfrac12kA^2$ the amplitude $A$ must fall too. The $K+U$ total is no longer constant, so the bar chart needs a third bar for thermal energy.

### Retention Anchors

**Core primitives**

- Energy ledger for a frictionless spring-block: $K=\tfrac12mv^2$, $U=\tfrac12kx^2$, and $K+U=E$.
- Total energy $E=\tfrac12kA^2$, set at a turning point where $v=0$.
- Speed at any position: $v=\sqrt{\tfrac{k}{m}(A^2-x^2)}=\omega\sqrt{A^2-x^2}$. The ledger gives speed only; direction comes from the motion.

**Causal edges**

- No outside work and no heat → $K+U$ is constant → $K$ and $U$ trade off, with each peaking when the other is zero.
- $U\propto x^2$ and $E\propto A^2$ → doubling $A$ quadruples the energy (the $F$–$x$ triangle scales in both base and height).
- Old-value updating steps along a tangent → each step lands outside the constant-energy circle → simulated energy grows by $1+(k/m)\Delta t^2$ per step.

**Boundary conditions**

- **Damping:** friction or drag moves energy to thermal; $E$ and amplitude decay, and the ledger needs a thermal bar.
- **Spring range:** $U=\tfrac12kx^2$ holds only while $F=-kx$ holds.
- **Vertical spring:** measure $x$ from the new equilibrium, and the same formulas apply with the effective stiffness.
- **Simulations:** a smaller $\Delta t$ reduces the energy drift but does not remove it. Use the energy check as an audit tool.

Next unit (ch08.it05): you will test where this spring-based model stops applying when the restoring effect comes from a different setup.
