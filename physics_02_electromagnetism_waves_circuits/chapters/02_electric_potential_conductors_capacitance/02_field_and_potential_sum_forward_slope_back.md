## Field and Potential: Sum Forward, Slope Back

### Advance Organizer

**Goal.** Move in both directions between two descriptions of the same electric situation:

- the **field** $\vec E$: a force-per-charge arrow at every point;
- the **potential** $V$: an energy-per-charge number at every point.

| Direction | Rule | What you do |
| --- | --- | --- |
| Sum forward (E to V) | $\Delta V = -\int \vec E\cdot d\vec l$ | add up tiny pieces along a path |
| Slope back (V to E) | $E_x = -\dfrac{dV}{dx}$ | read the slope of a V graph |

**Prerequisites, one line each.**

- *Antiderivatives (ch00.it10):* an antiderivative undoes a derivative, so integrating a rate gives the net change (for example $\int 6x\,dx = 3x^2$).
- *Voltage (ch02.it01):* $\Delta V = \Delta U/q$, the change in electric potential energy per unit of charge, in volts (1 V = 1 J/C).

**Four new ideas.**

1. $\Delta V = -\int \vec E\cdot d\vec l$.
2. $E$ is the negative slope of $V$.
3. **Equipotential surface** ("equi" = equal): all points that share one value of $V$.
4. **Path independence:** $\Delta V$ between two points does not depend on the route taken.

**When to use this.** Use it when a problem gives a field (formula, graph, or picture) and asks for a voltage difference. Use it also when a problem gives voltage (formula, graph, or contour map) and asks for field direction, field strength, or energy gained.

**Scope default.** In this unit the field values are given or read from graphs. They are not derived from charge layouts. Finding $V$ from charges comes in the next unit.

> [!question] Entry Prediction  
> A region has a uniform field of 200 N/C pointing in the $+x$ direction. Picture the middle of the gap between two large flat charged plates, but take the 200 N/C as given. A positive test charge (a tiny probe charge) sits at $x = 0$ and is released.
>
> Predict three things.  
> (a) Which way does it move?  
> (b) Does it move toward higher or lower $V$?  
> (c) About how big is $\Delta V$ between $x=0$ and $x=0.5$ m, and where would the naive rule "$\Delta V = E\cdot d$" go wrong?

> [!check]- Answer & Why  
> (a) It moves toward $+x$, because $\vec F = q\vec E$ and $q>0$, so the force points along the field.
>
> (b) It moves toward lower $V$. The field does positive work on it, which spends stored energy, so $\Delta U<0$ and therefore $\Delta V = \Delta U/q<0$.
>
> (c) The size is $200\times0.5 = 100$ V, but the change is $\Delta V=-100$ V. The naive rule gives the magnitude and loses the sign. The minus sign in this unit's formula carries that information.
>
> Unit check: $\text{N/C}\times\text{m} = \text{N·m/C} = \text{J/C} = \text{V}$, so $1\ \text{N/C} = 1\ \text{V/m}$.

### Conceptual Why + Worked Example

#### Concrete: a hill and a pair of plates

On a hiker's contour map, each line joins points of equal height. A ball released on a slope rolls straight downhill, crossing the contour lines at right angles. Where the lines are packed tightly the slope is steep and the push is strong. Carrying a ball from A to B changes its gravitational energy by $mg\,\Delta h$ whatever route you walk, because only the height difference counts.

The electric version maps across directly: $V$ plays the role of height, and $E$ plays the role of the downhill push.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" role="img" aria-label="(svg_diagram) Left: uniform field between two plates, with dashed vertical equipotential lines at 0, minus 50 and minus 100 volts. Right: hill contour map with a steepest-downhill arrow crossing the contours at right angles." style="width:100%;max-width:640px;height:auto;font-family:sans-serif;font-size:13px" fill="none" stroke="currentColor">  
<title>(svg_diagram) Equipotential lines beside hill contour lines</title>  
<line x1="30" y1="40" x2="30" y2="190" stroke-width="6" />  
<line x1="280" y1="40" x2="280" y2="190" stroke-width="6" />  
<line x1="45" y1="70" x2="265" y2="70" marker-end="url(#ah)" />  
<line x1="45" y1="100" x2="265" y2="100" marker-end="url(#ah)" />  
<line x1="45" y1="130" x2="265" y2="130" marker-end="url(#ah)" />  
<line x1="45" y1="160" x2="265" y2="160" marker-end="url(#ah)" />  
<line x1="155" y1="40" x2="155" y2="190" stroke-dasharray="5 4" />  
<line x1="320" y1="10" x2="320" y2="235" stroke-opacity="0.3" />  
<circle cx="480" cy="125" r="25" />  
<circle cx="480" cy="125" r="55" />  
<circle cx="480" cy="125" r="85" />  
<line x1="498" y1="143" x2="555" y2="200" stroke-width="2.5" marker-end="url(#ah)" />  
<g fill="currentColor" stroke="none" text-anchor="middle">  
<text x="160" y="18">Uniform field, E = 200 V/m (toward +x)</text>  
<text x="30" y="34">+</text>  
<text x="280" y="34">−</text>  
<text x="30" y="210">0 V</text>  
<text x="155" y="210">−50 V</text>  
<text x="280" y="210">−100 V</text>  
<text x="30" y="228">x = 0</text>  
<text x="155" y="228">0.25 m</text>  
<text x="280" y="228">0.5 m</text>  
<text x="480" y="18">Hill contour map (height)</text>  
<text x="480" y="97">30 m</text>  
<text x="480" y="67">20 m</text>  
<text x="480" y="37">10 m</text>  
<text x="480" y="228">Ball rolls downhill, perpendicular to contours</text>  
</g>  
</svg>

*Left: the dashed line is a set of points at one voltage. It runs perpendicular to the field arrows. Right: the downhill arrow crosses each contour at a right angle.*

#### Representational: from definition to formula

Start from two things you already know: work is a path sum of $\vec F\cdot\Delta\vec l$ (ch00.it12), and $\Delta V = \Delta U/q$.

1. Move a test charge $q$ along one tiny step $\Delta\vec l$. The field's force is $q\vec E$, so the field does work $q\vec E\cdot\Delta\vec l$. The dot product keeps only the part of the step that lines up with the force.
2. The electric force from fixed charges is conservative, so the potential energy change is minus the work the force does: $\Delta U = -q\vec E\cdot\Delta\vec l$. *Why the minus:* when the charge moves along the push, the field spends stored energy, so $U$ falls.
3. Divide by $q$: $\Delta V = -\vec E\cdot\Delta\vec l$. The $q$ cancels. Voltage belongs to the space, not to the probe.
4. Add up many steps. Shrinking the steps turns the Riemann sum into an integral:

$$
\Delta V = V_B - V_A = -\int_A^B \vec E\cdot d\vec l
$$

#### Worked Example 1: straight path

Uniform field $\vec E = 200\ \text{V/m}\ \hat x$. Find $V_B - V_A$ for A at $x=0$ and B at $x=0.5$ m, both on the $x$-axis.

- **Step 1: choose the path.** A straight line along $x$, so $d\vec l = dx\,\hat x$.
- **Step 2: dot product.** $\vec E\cdot d\vec l = 200\,dx$, because the field and the step are fully aligned.
- **Step 3: integrate.** $\int_0^{0.5}200\,dx = 200(0.5-0)=100$ V.
- **Step 4: apply the minus sign.** $\Delta V = -100$ V.
- **Step 5: units check.** (V/m)(m) = V. ✓

If we choose $V=0$ at $x=0$, then $V(x) = -200\,x$ volts. The choice of zero is ours, and only differences are physical.

#### Worked Example 2: path independence

Now go from A $(0,0)$ to B $(0.5,0)$ by a detour: up 0.3 m, right 0.5 m, then down 0.3 m.

| Leg | $d\vec l$ | $\vec E\cdot d\vec l$ | Contribution to $\int\vec E\cdot d\vec l$ |
| --- | --- | --- | --- |
| Up 0.3 m | along $+y$ | $200\hat x\cdot dy\,\hat y = 0$ | 0 |
| Right 0.5 m | along $+x$ | $200\,dx$ | $+100$ |
| Down 0.3 m | along $-y$ | 0 | 0 |

The total is $+100$, so $\Delta V = -100$ V, the same as the straight path. Run it yourself:

```python
E = (200.0, 0.0)  # V/m, uniform field pointing in +x

def delta_V(points):
    total = 0.0
    for (x1, y1), (x2, y2) in zip(points, points[1:]):
        total += -(E[0] * (x2 - x1) + E[1] * (y2 - y1))
    return total

direct = [(0, 0), (0.5, 0)]
detour = [(0, 0), (0, 0.3), (0.5, 0.3), (0.5, 0)]
print(delta_V(direct), delta_V(detour))
```

Expected output: `-100.0 -100.0`.

**Why this must be true.** Suppose two routes from A to B gave different $\Delta V$. Then you could go out along one route and return along the other. The loop would return the charge to its start with net energy gained, which breaks conservation of energy. Path independence is what lets $V$ be a single number at each point, like a height on a map.

**Equipotentials.** Take B′ $=(0.5, 0.3)$ and go straight from A. Then $\int\vec E\cdot d\vec l = 200\times0.5 = 100$, so $\Delta V=-100$ V again. B and B′ differ only in $y$, so they share one voltage. The line $x=0.5$ m is an equipotential. Moving along it gives $\Delta V=0$, so $\vec E\cdot d\vec l=0$. A zero dot product means the vectors are perpendicular, so **$\vec E$ is perpendicular to every equipotential and points toward falling $V$**. Around a single point charge the field is radial. Any tiny step along a sphere centred on the charge is perpendicular to it, so those spheres are equipotentials. How $V$ changes from one sphere to the next is next unit's job.

#### Slope back: from V to E

Take a tiny step along $x$: $\Delta V \approx -E_x\,\Delta x$. Rearranging gives $E_x \approx -\Delta V/\Delta x$. Shrinking $\Delta x$ is the stopwatch limit from ch00.it04, with position in place of time:

$$
E_x = -\frac{dV}{dx}
$$

A steep $V$ graph means a strong field. The minus sign says $E$ points toward falling $V$.

#### Worked Example 3: converting graphs both ways

A $V(x)$ graph is drawn below, with its matching $E_x(x)$ graph beside it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-label="(svg_diagram) Left: V versus x, piecewise linear, from 0 V at x=0 down to minus 40 V at x=2, flat to x=4, then up to plus 20 V at x=6. Right: matching E_x versus x as three steps: plus 20, 0, minus 30 volts per metre." style="width:100%;max-width:640px;height:auto;font-family:sans-serif;font-size:13px" fill="none" stroke="currentColor">  
<title>(svg_diagram) V graph and its slope-derived E graph</title>  
<line x1="40" y1="100" x2="288" y2="100" />  
<line x1="40" y1="30" x2="40" y2="228" />  
<polyline points="40,100 120,220 200,220 280,40" stroke-width="3" />  
<circle cx="253" cy="100" r="4" fill="currentColor" />  
<circle cx="40" cy="100" r="4" fill="currentColor" />  
<line x1="120" y1="96" x2="120" y2="104" />  
<line x1="200" y1="96" x2="200" y2="104" />  
<line x1="280" y1="96" x2="280" y2="104" />  
<line x1="350" y1="100" x2="598" y2="100" />  
<line x1="350" y1="30" x2="350" y2="195" />  
<line x1="350" y1="50" x2="430" y2="50" stroke-width="3" />  
<line x1="430" y1="100" x2="510" y2="100" stroke-width="3" />  
<line x1="510" y1="175" x2="590" y2="175" stroke-width="3" />  
<line x1="430" y1="50" x2="430" y2="100" stroke-dasharray="2 3" stroke-opacity="0.5" />  
<line x1="510" y1="100" x2="510" y2="175" stroke-dasharray="2 3" stroke-opacity="0.5" />  
<line x1="430" y1="96" x2="430" y2="104" />  
<line x1="510" y1="96" x2="510" y2="104" />  
<line x1="590" y1="96" x2="590" y2="104" />  
<g fill="currentColor" stroke="none">  
<g text-anchor="middle">  
<text x="160" y="20">V(x) in volts</text>  
<text x="470" y="20">E_x(x) in V/m</text>  
<text x="120" y="118">2</text>  
<text x="200" y="118">4</text>  
<text x="280" y="118">6</text>  
<text x="430" y="118">2</text>  
<text x="510" y="118">4</text>  
<text x="590" y="118">6</text>  
<text x="160" y="210">slope 0</text>  
<text x="390" y="40">E = +20</text>  
<text x="470" y="90">E = 0</text>  
<text x="550" y="168">E = −30</text>  
<text x="320" y="252">x in metres, same scale in both plots</text>  
</g>  
<g text-anchor="end">  
<text x="34" y="44">+20</text>  
<text x="34" y="104">0</text>  
<text x="34" y="224">−40</text>  
<text x="344" y="54">+20</text>  
<text x="344" y="104">0</text>  
<text x="344" y="179">−30</text>  
<text x="246" y="86">V = 0 again</text>  
<text x="222" y="150">slope +30</text>  
</g>  
<text x="96" y="172">slope −20</text>  
</g>  
</svg>

Read the slopes, flip the sign, and you have the field:

| Segment | $V$ goes from → to | Slope $dV/dx$ | $E_x = -\text{slope}$ | Meaning |
| --- | --- | --- | --- | --- |
| 0–2 m | 0 → −40 V | −20 V/m | +20 V/m | points $+x$ (downhill) |
| 2–4 m | −40 → −40 V | 0 | 0 | flat, so no field |
| 4–6 m | −40 → +20 V | +30 V/m | −30 V/m | points $-x$ (downhill) |

**Check by summing forward.** Take $\Delta V=-(\text{signed area under }E_x)$.

- Segment 1: $-(20\times2) = -40$ V.
- Segment 2: 0.
- Segment 3: $-(-30\times2)=+60$ V.
- Total: $-40+0+60 = +20$ V, which matches $V(6)=+20$ V. ✓

The $V$ graph has kinks but no jumps. A jump would need an infinite field. The $E$ graph may have jumps.

> [!question] Misconception Check: "V = 0 means E = 0"  
> Use the graph above. At $x=0$ the graph reads $V=0$. At $x\approx5.3$ m it reads $V=0$ again. Is $E$ zero at either place? Where on the graph is $E$ zero, and what is $V$ there?

> [!check]- Answer & Why  
> $E$ is not zero at either zero of $V$. It is $+20$ V/m at $x=0$ and $-30$ V/m at $x=4+40/30\approx5.33$ m. $E$ is zero on the flat stretch from 2 to 4 m, where $V=-40$ V, not zero.
>
> The field depends on the slope of $V$, not its height. A hiker standing at "0 m elevation" on a cliff face still feels a strong downhill push. A hiker on a flat plateau at 500 m feels none. Where $V=0$ sits is a choice of reference, so it cannot tell you anything about $E$.

### Faded Example

> [!question] Sum forward from an E graph (fill in the missing steps)  
> A field along the $x$-axis is $E_x=+10$ V/m for $0\le x<3$ m, $E_x=0$ for $3\le x<5$ m, and $E_x=-25$ V/m for $5\le x\le7$ m. Take $V(0)=0$.
>
> **Step 1 (done for you).** Segment 1: $\Delta V = -(10)(3) = -30$ V, so $V(3)=-30$ V.
>
> **Step 2.** What is $V(5)$?  
> **Step 3.** What is $\Delta V$ from 5 to 7 m, and what is $V(7)$?  
> **Step 4.** At what $x$ does $V$ return to 0, and what is $E_x$ there?  
> **Step 5.** A positive test charge is released at $x=6$ m. Which way does it move, and does it move toward higher or lower $V$?

> [!check]- Answer & Why  
> **Step 2.** $E=0$ over 3–5 m, so $\Delta V = -(0)(2)=0$ and $V(5)=-30$ V. No field means no change in $V$.
>
> **Step 3.** $\Delta V=-(-25)(2)=+50$ V, so $V(7)=-30+50=+20$ V. The negative field produces a rise in $V$ as $x$ increases.
>
> **Step 4.** $V$ must climb 30 V at 25 V/m, which takes $30/25=1.2$ m, so $x=6.2$ m. There $E_x=-25$ V/m, which is not zero. This is the same lesson as the misconception check.
>
> **Step 5.** $E_x<0$, so the force on a positive charge points toward $-x$. At $x=6$, $V=-30+25=-5$ V. Moving toward $x=5$ takes it to $-30$ V, which is lower. A positive charge moves toward lower $V$. ✓

### Boundary Conditions & Failure Modes

**1. $E_x=-dV/dx$ gives only the $x$-component.** The slope along one axis sees only the part of the field along that axis. Suppose a contour map shows $V$ dropping 20 V per metre moving in $x$, and 15 V per metre moving in $y$. Then $E_x=+20$ V/m and $E_y=+15$ V/m, and

$$
E=\sqrt{20^2+15^2}=25\ \text{V/m}
$$

Using the $x$-slope alone would give 20 V/m, an underestimate. The full field points along the steepest downhill direction, perpendicular to the equipotentials.

**2. Path independence holds for charges at rest.** The argument needed a conservative force. If the magnetic flux through a loop is changing, Maxwell-Faraday causality says going around the loop can add or remove energy. Then $\Delta V$ stops being a single-valued difference. That case comes later in the course, and for now every field comes from static charges.

**3. Only differences are physical.** The zero of $V$ is a choice. Never read "$V=0$" as "empty of field".

**4. The sign of $q$ matters for energy.** Use $\Delta U=q\,\Delta V$ with the charge's own sign.

> [!question] Misconception Check: "every charge is pushed toward lower potential"  
> In the uniform field $\vec E=200\ \text{V/m}\ \hat x$ with $V(x)=-200\,x$ volts, an electron ($q=-1.6\times10^{-19}$ C) is released at $x=0$. Which way does it move? Does $V$ rise or fall along its path? How much kinetic energy does it have after reaching $x=-0.1$ m, in eV?

> [!check]- Answer & Why  
> The force is $qE=(-1.6\times10^{-19})(200)=-3.2\times10^{-17}$ N, which points toward $-x$. The electron moves toward $-x$, where $V$ is higher: $V(-0.1)=+20$ V, so $\Delta V=+20$ V.
>
> The potential energy change is $\Delta U=q\Delta V=(-1.6\times10^{-19})(+20)=-3.2\times10^{-18}$ J. That is a drop, so the kinetic energy rises by $3.2\times10^{-18}$ J, or **20 eV**.
>
> The correct statement is that every charge is pushed toward lower potential energy $U$. Positive charges go toward lower $V$, and negative charges go toward higher $V$. This is where the hill analogy breaks: mass is always positive, so balls only roll downhill. Charge has two signs, so a negative charge "rolls up" the $V$ hill.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> The potential along the $x$-axis is $V(x)=12-3x^2$ (volts, with $x$ in metres).  
> (a) Find $E_x(x)$, and evaluate it at $x=2$ m, where $V=0$.  
> (b) Compute $V(3)-V(1)$ by integrating $-\int E_x\,dx$, then check it by subtracting the two values of $V$.  
> (c) A proton is released at rest at $x=2$ m. Which way does it move, and how much kinetic energy (in eV) does it have on reaching $x=3$ m?

> [!check]- Answer & Why  
> **(a)** $\dfrac{dV}{dx}=-6x$, so $E_x=+6x$ V/m. At $x=2$: $V=12-12=0$ but $E_x=+12$ V/m. A zero potential does not mean a zero field. The field points toward $+x$.
>
> **(b)** $\Delta V=-\int_1^3 6x\,dx=-\big[3x^2\big]_1^3=-(27-3)=-24$ V. Directly: $V(3)=12-27=-15$ V and $V(1)=12-3=9$ V, so $-15-9=-24$ V. ✓ The sum-forward and slope-back results agree, as they must.
>
> **(c)** $E_x>0$, so the force on a positive charge points toward $+x$, and the proton moves toward $+x$. From $x=2$ ($V=0$) to $x=3$ ($V=-15$ V), $\Delta V=-15$ V, so $\Delta U=e(-15)$, which is a loss of 15 eV. The kinetic energy gained is **15 eV**. A positive charge moves toward lower $V$, which is lower $U$.

> [!question] Novel case: reading a map of equipotentials  
> In a flat region all equipotential lines are vertical, parallel to the $y$-axis. They are labelled 40 V at $x=0$, 30 V at $x=2$ cm, 20 V at $x=4$ cm, 10 V at $x=9$ cm, and 0 V at $x=14$ cm.  
> (a) What are the magnitude and direction of $E$ for $0<x<4$ cm and for $4<x<14$ cm?  
> (b) What is $E_y$?  
> (c) Find $\Delta V$ from $P=(0,0)$ to $Q=(4\ \text{cm},\,10\ \text{cm})$. Which way does a free electron released at $Q$ move?

> [!check]- Answer & Why  
> **(a)** For 0–4 cm, $V$ falls 10 V per 2 cm, so $E=10/0.02=500$ V/m. For 4–14 cm, $V$ falls 10 V per 5 cm, so $E=10/0.05=200$ V/m. In both regions $E$ points toward $+x$, toward falling $V$ and perpendicular to the lines. Tighter lines mean a stronger field.
>
> **(b)** $E_y=0$. Moving up or down along a line never changes $V$, so $E$ has no component along $y$.
>
> **(c)** Only the $x$-displacement matters. $V(Q)-V(P)=20-40=-20$ V. Check: $-\int E\,dx=-(500)(0.04)=-20$ V. ✓ The 10 cm rise in $y$ contributes nothing. The electron has $q<0$, so the force $qE$ points toward $-x$, and it moves toward higher $V$ and lower $U$.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| $E(x)$ as a graph or formula, and you want $V$ | Sum forward: $\Delta V=-$(signed area under $E$) |
| $V(x)$ as a graph, formula, or contour map, and you want $E$ | Slope back: $E_x=-$(slope of $V$); tight contours mean strong $E$ |
| Two points at the same $V$ | $\int\vec E\cdot d\vec l=0$ between them, and $\vec E$ is perpendicular to the equipotential |
| Energy gained by a charge | $\Delta U=q\,\Delta V$ with the sign of $q$; check against $KE$ gained $=-\Delta U$ |

**Invariants**

- For static charges, $\Delta V$ between two points does not depend on the path.
- $\vec E$ is always perpendicular to equipotentials and points toward falling $V$.
- Only $\Delta V$ is physical. The zero of $V$ is chosen.
- The test charge cancels out of $V$.

**Common error traps**

- Dropping the minus sign in $\Delta V=-\int\vec E\cdot d\vec l$ or in $E_x=-dV/dx$.
- Reading $V=0$ as $E=0$, or a flat $V$ at nonzero height as a problem.
- Assuming every charge moves toward lower $V$ (negative charges move toward higher $V$).
- Treating one axis's slope as the whole field strength.
- Letting $V$ jump on a graph (kinks are fine, jumps are not).

**Next unit.** ch02.it03, *Potential from Many Charges & Assembly Energy*, builds $V$ from charge layouts instead of being handed the field.
