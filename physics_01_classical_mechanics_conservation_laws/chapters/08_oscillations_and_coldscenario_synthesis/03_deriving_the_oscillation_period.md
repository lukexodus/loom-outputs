## Deriving the Oscillation Period

### Advance Organizer

**Goal.** Start from a free-body diagram and work out how long one back-and-forth cycle takes, then predict what changing the mass or the spring does to that time.

**Two refreshers**

- **Weight and normal force:** you draw every force on the object and solve $\Sigma F = ma$, so a support force is *calculated* and is not automatically equal to $mg$.
- **Shadow of circular motion:** the shadow of an arrow turning at angular velocity $\omega$ moves as $x = A\cos(\omega t + \varphi)$, and its acceleration is always $a = -\omega^2 x$.

**When this procedure applies.** An object moves back and forth about an **equilibrium position** (where the net force is zero). When it is displaced, the net force points back and grows *in proportion* to the displacement. Such a system is called a **linear oscillator**.

**One word to know.** In $a = -400x$, the number multiplying $x$ (here $-400$, with units) is the **coefficient** of $x$. This unit is about finding that number.

> [!question] Entry Prediction  
> Two carts sit on frictionless tracks, each attached to an identical spring of stiffness $k = 200\ \text{N/m}$. Cart A has mass $0.50\ \text{kg}$ and cart B has mass $2.0\ \text{kg}$. Both are pulled $0.10\ \text{m}$ from rest position and released.
>
> Which cart takes longer per cycle? By what factor: the same, 2 times, or 4 times? Commit to an answer before opening.

> [!check]- Answer & Why  
> **Cart B takes 2 times as long.**
>
> At $0.10\ \text{m}$, both springs pull with the same $20\ \text{N}$. Cart B has 4 times the mass, so it has one quarter of the acceleration ($10$ instead of $40\ \text{m/s}^2$). This is true at every matching position.
>
> Why 2 and not 4? If you play a motion in slow motion, taking twice as long, every velocity is halved *and* takes twice as long to change. So every acceleration is divided by $2 \times 2 = 4$.
>
> **Misconception refuted:** "a heavier mass oscillates faster." The spring force does not grow with mass, but the inertia does.

---

### Conceptual Why + Worked Example

#### Part 1: A concrete cart

Take cart A: $m = 0.50\ \text{kg}$, $k = 200\ \text{N/m}$. Let $x$ be the displacement from equilibrium, positive to the right. Weight and normal force are vertical and cancel, so the only horizontal force is the spring's, $F = -kx$.

| Position $x$ (m) | Spring force $F = -kx$ (N) | Acceleration $a = F/m$ (m/s²) | $a \div x$ (s⁻²) |
| --- | --- | --- | --- |
| $+0.10$ | $-20$ | $-40$ | $-400$ |
| $+0.05$ | $-10$ | $-20$ | $-400$ |
| $-0.10$ | $+20$ | $+40$ | $-400$ |

The last column never changes. For this cart, at every position, $a = -400x$.

#### Why this fixes the period

You now have two statements about acceleration:

| Source | Statement |
| --- | --- |
| Forces (free-body diagram) | $a = -\dfrac{k}{m}\,x$ |
| Shadow of circular motion | $a = -\omega^2 x$ |

The shadow is allowed to *be* the cart's motion, for this reason. A starting position, a starting velocity and the rule $a = -(k/m)x$ fix every later step of the update loop, so only one motion is possible. A shadow can be given any starting position and velocity by choosing $A$ and $\varphi$. If its acceleration rule also matches, it is that one motion.

The rules match at every $x$ only if the coefficients are equal:

$$
\omega^2 = \frac{k}{m} \qquad\Rightarrow\qquad \omega = \sqrt{\frac{k}{m}}
$$

One cycle is one full turn of the arrow, which is $2\pi$ radians. Time equals angle divided by angular velocity:

$$
T = \frac{2\pi}{\omega} = 2\pi\sqrt{\frac{m}{k}}
$$

**For cart A:** $\omega = \sqrt{400} = 20\ \text{rad/s}$ and $T = 2\pi/20 = 0.31\ \text{s}$.

**Unit check:** $\dfrac{\text{N/m}}{\text{kg}} = \dfrac{\text{kg/s}^2}{\text{kg}} = \text{s}^{-2}$. The square root gives $\text{s}^{-1}$, so $T$ comes out in seconds.

#### Part 2: The same method on a hanging spring

A $0.40\ \text{kg}$ block hangs from a spring with $k = 100\ \text{N/m}$. Now gravity acts along the direction of motion. Does it change the period?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 375" width="100%" font-family="sans-serif" font-size="13" fill="currentColor" role="img">  
<title>Hanging spring at natural length, at equilibrium, and displaced (svg_diagram)</title>  
<line x1="35" y1="30" x2="500" y2="30" stroke="currentColor" stroke-width="4" />  
<line x1="35" y1="130" x2="500" y2="130" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<line x1="180" y1="200" x2="510" y2="200" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="80,30 80,40 90,45 70,55 90,65 70,75 90,85 70,95 90,105 70,115 80,120 80,130" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="270,30 270,40 280,49 260,68 280,87 260,106 280,124 260,143 280,162 260,181 270,190 270,200" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="450,30 450,40 460,52 440,77 460,102 440,127 460,152 440,177 460,202 440,227 450,240 450,250" />  
<rect x="55" y="130" width="50" height="34" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="245" y="200" width="50" height="34" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="425" y="250" width="50" height="34" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="120" y1="147" x2="120" y2="189" stroke="currentColor" stroke-width="2" />  
<polygon points="115,181 125,181 120,191" />  
<text x="127" y="188">mg</text>  
<line x1="310" y1="217" x2="310" y2="175" stroke="currentColor" stroke-width="2" />  
<polygon points="305,183 315,183 310,173" />  
<line x1="310" y1="217" x2="310" y2="259" stroke="currentColor" stroke-width="2" />  
<polygon points="305,251 315,251 310,261" />  
<text x="317" y="186">F spring</text>  
<text x="317" y="256">mg</text>  
<line x1="490" y1="267" x2="490" y2="195" stroke="currentColor" stroke-width="2" />  
<polygon points="485,203 495,203 490,193" />  
<line x1="490" y1="267" x2="490" y2="309" stroke="currentColor" stroke-width="2" />  
<polygon points="485,301 495,301 490,311" />  
<text x="497" y="232">F spring</text>  
<text x="497" y="306">mg</text>  
<path d="M214 130 H226 M220 130 V200 M214 200 H226" fill="none" stroke="currentColor" />  
<text x="212" y="169" text-anchor="end">s₀ = mg/k</text>  
<path d="M394 200 H406 M400 200 V250 M394 250 H406" fill="none" stroke="currentColor" />  
<text x="392" y="229" text-anchor="end">x</text>  
<text x="505" y="126">natural length</text>  
<text x="515" y="197">equilibrium</text>  
<text x="80" y="340" text-anchor="middle">A. spring unstretched</text>  
<text x="270" y="340" text-anchor="middle">B. forces balance</text>  
<text x="450" y="340" text-anchor="middle">C. displaced by x</text>  
<text x="310" y="366" text-anchor="middle">Hanging spring (svg_diagram): downward is positive</text>  
</svg>

**Step 1: Find equilibrium** (picture B). *Why:* this is the centre of the oscillation, so displacement should be measured from here. Let $s_0$ be the stretch from natural length at this point.

$$
mg - ks_0 = 0 \;\Rightarrow\; s_0 = \frac{(0.40)(9.8)}{100} = 0.039\ \text{m}
$$

**Step 2: Displace by $+x$ and write the net force** (picture C). *Why:* we need to see how the net force depends on $x$. The total stretch is now $s_0 + x$.

$$
\Sigma F = mg - k(s_0 + x) = \underbrace{(mg - ks_0)}_{=\,0} - kx = -kx
$$

**Step 3: Read off the coefficient.** *Why:* it equals $-\omega^2$.

$$
a = -\frac{k}{m}x = -250x \;\Rightarrow\; \omega = \sqrt{250} = 15.8\ \text{rad/s}
$$

**Step 4: Convert to period.**

$$
T = \frac{2\pi}{15.8} = 0.40\ \text{s}
$$

**Misconception refuted:** "hanging a spring vertically changes its period." Gravity cancelled in Step 2. It moves the centre of the motion down by $s_0$ but leaves the coefficient of $x$ alone. On the Moon, $s_0$ would be smaller and $T$ would still be $0.40\ \text{s}$.

#### The general rule: effective stiffness

Sometimes several forces act, or the force does not come from a single spring. Measure $x$ from equilibrium and simplify the net force. If it takes the form

$$
\Sigma F = -k_{\text{eff}}\,x \qquad (k_{\text{eff}} > 0)
$$

then $k_{\text{eff}}$ is the **effective stiffness**: the stiffness of the one spring that would behave the same way. On a graph of net force against position, it is the steepness of the downward-sloping line, just as $k$ was for a Hooke's law spring. Then

$$
\omega = \sqrt{\frac{k_{\text{eff}}}{m}}, \qquad T = 2\pi\sqrt{\frac{m}{k_{\text{eff}}}}
$$

```mermaid
flowchart TD
    A["Draw the free-body diagram"] --> B["Find equilibrium: net force = 0"]
    B --> C["Displace by +x from there"]
    C --> D["Simplify the net force"]
    D --> E{"Is it a negative constant times x?"}
    E -- "yes" --> F["That constant gives k_eff"]
    F --> G["omega = sqrt of k_eff / m, then T = 2 pi / omega"]
    E -- "no" --> H["This method does not apply"]
```

> [!question] Quick check  
> A $0.75\ \text{kg}$ puck has net force $F = 12 - 48X$ (in newtons), where $X$ is its distance in metres from a mark on the track. Where is its equilibrium, and what is its period?

> [!check]- Answer & Why  
> Equilibrium: $12 - 48X = 0$, so $X = 0.25\ \text{m}$.
>
> Let $x = X - 0.25$. Then $F = 12 - 48(x + 0.25) = -48x$, so $k_{\text{eff}} = 48\ \text{N/m}$.
>
> $\omega = \sqrt{48/0.75} = 8.0\ \text{rad/s}$ and $T = 2\pi/8.0 = 0.79\ \text{s}$.
>
> **Why:** the constant $12\ \text{N}$ only decides *where* the centre is. The part that changes with position decides the period.

---

### Faded Example

A $1.5\ \text{kg}$ cart sits between two walls on a frictionless track. A spring with $k_1 = 100\ \text{N/m}$ joins it to the left wall, and a spring with $k_2 = 50\ \text{N/m}$ joins it to the right wall. At equilibrium both springs are stretched, by $s_1$ and $s_2$. Take right as positive.

**Step 1 (done): Equilibrium.** The left spring pulls left and the right spring pulls right:

$$
\Sigma F = -k_1 s_1 + k_2 s_2 = 0
$$

**Step 2 (done): Displace the cart right by $x$.** The left stretch becomes $s_1 + x$. The right stretch becomes $s_2 - x$.

> [!question] Your turn  
> 3. Write $\Sigma F$ at displacement $x$ and simplify it.  
> 4. State $k_{\text{eff}}$.  
> 5. Find $\omega$ and $T$.  
> 6. Predict $T$ if the cart's mass is doubled.

> [!check]- Answer & Why  
> **3.** $\Sigma F = -k_1(s_1 + x) + k_2(s_2 - x) = (-k_1 s_1 + k_2 s_2) - (k_1 + k_2)x = -(k_1 + k_2)x$.  
> The bracket is zero because of Step 1.
>
> **4.** $k_{\text{eff}} = 150\ \text{N/m}$. The stiffnesses **add**, although the springs are on opposite sides. Moving right makes the left spring pull harder left *and* the right spring pull less to the right. Both changes push the net force leftward.
>
> **5.** $\omega = \sqrt{150/1.5} = 10\ \text{rad/s}$ and $T = 2\pi/10 = 0.63\ \text{s}$.
>
> **6.** $T$ grows by $\sqrt{2}$ to $0.89\ \text{s}$. It does not double, because $T$ depends on the square root of mass.
>
> **Common slip:** subtracting the stiffnesses because the forces point in opposite directions. What matters is which way each force *changes*.

---

### Boundary Conditions & Failure Modes

The method needs a net force that is **linear** in $x$: doubling the displacement must exactly double the restoring force.

#### Failure 1: The stiffness is not constant

Suppose a spring obeys $F = -100x - 10\,000x^3$ (newtons, with $x$ in metres).

| $x$ (m) | Size of force (N) | Force ÷ displacement (N/m) |
| --- | --- | --- |
| $0.01$ | $1.01$ | $101$ |
| $0.10$ | $20$ | $200$ |

There is no single coefficient, so there is no single $\omega$ from this method. Large swings are faster than small ones. For very small swings, $k_{\text{eff}} \approx 100\ \text{N/m}$ is a good approximation.

#### Failure 2: A contact or cord lets go

A block rests on a platform that a motor drives up and down with $\omega = 14\ \text{rad/s}$. Taking up as positive, $\Sigma F = ma$ gives

$$
N - mg = -m\omega^2 x \;\Rightarrow\; N = m(g - \omega^2 x)
$$

The normal force is not $mg$: it is smaller above the centre and larger below it. It reaches zero at $x = g/\omega^2 = 0.050\ \text{m}$. With a larger amplitude, the block leaves the platform and stops following it. A surface can push but cannot pull.

The same applies to an object hanging on an elastic cord. If the amplitude exceeds $s_0$, the cord goes slack and the force is no longer linear. So gravity does not affect the period *while the force stays linear*, but it does affect how large a swing can be before that fails.

#### Other limits

| Situation | What goes wrong |
| --- | --- |
| Friction or air drag | An extra force depends on the direction or speed of motion, and the swings shrink. A fixed $A$ no longer describes them. |
| Force pushes *away* from equilibrium | The coefficient has the wrong sign. The object runs away instead of oscillating. |
| Spring mass comparable to the object's mass | The spring's own inertia matters, so using only the object's $m$ gives too short a period. |

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the keys.

> [!question] Problem 1: Spring on a slope  
> A $0.80\ \text{kg}$ block sits on a frictionless $30^\circ$ slope. It is held by a spring with $k = 180\ \text{N/m}$ fixed at the top of the slope.
>
> (a) How far is the spring stretched at equilibrium?  
> (b) Starting from the free-body diagram, show what the net force is at displacement $x$, and find $T$.  
> (c) The slope is raised to $60^\circ$. What happens to the equilibrium stretch and to $T$?

> [!check]- Answer & Why  
> Take down-slope as positive. The forces along the slope are $mg\sin\theta$ (down) and the spring force (up). The normal force is perpendicular to the motion.
>
> **(a)** $mg\sin 30^\circ = ks_0$, so $s_0 = 3.92/180 = 0.022\ \text{m}$.
>
> **(b)** $\Sigma F = mg\sin\theta - k(s_0 + x) = -kx$. Then $\omega = \sqrt{180/0.80} = 15\ \text{rad/s}$ and $T = 2\pi/15 = 0.42\ \text{s}$.
>
> **(c)** The stretch rises to $0.038\ \text{m}$. $T$ is **unchanged**.
>
> **Why:** the along-slope part of gravity is constant along the path. A constant force shifts the centre and cancels out of the coefficient of $x$.

> [!question] Problem 2: Weighing an astronaut  
> In orbit, an astronaut and a bathroom scale float together. To measure mass, the astronaut is strapped into a chair that oscillates on a spring. The empty $22\ \text{kg}$ chair has a period of $0.90\ \text{s}$. With the astronaut in it, the period is $1.80\ \text{s}$.
>
> (a) Why does the bathroom scale fail?  
> (b) Why does the chair still work?  
> (c) Find the astronaut's mass.

> [!check]- Answer & Why  
> **(a)** A scale reads the normal force. The astronaut and scale are falling together, so they do not press on each other and $N = 0$.
>
> **(b)** The spring force depends on how far the spring is deformed, and inertia depends on mass. Neither needs gravity.
>
> **(c)** The spring is the same, so $T \propto \sqrt{m}$, which means $m \propto T^2$.
>
> $$
> \frac{m_{\text{total}}}{22} = \left(\frac{1.80}{0.90}\right)^2 = 4 \;\Rightarrow\; m_{\text{total}} = 88\ \text{kg}
> $$
>
> The astronaut's mass is $88 - 22 = 66\ \text{kg}$.
>
> **Why it matters:** you never needed $k$. Comparing two cases cancels what they share. NASA used this principle to measure body mass aboard the Skylab space station.

---

### Retention Anchors

**Decision triggers**

- "Period", "frequency" or "how long per cycle" for something moving about a rest point: find the coefficient of $x$.
- Constant forces such as weight along the motion: find the new equilibrium, then measure $x$ from it.

**Invariants**

- $a = -\omega^2 x$, so $\omega^2$ is the size of the coefficient of $x$.
- $\omega^2 = k_{\text{eff}}/m$ and $T = 2\pi/\omega$.
- More mass means a longer period. More stiffness means a shorter one. Both act through a square root: 4 times the mass doubles $T$, and 4 times the stiffness halves it.

**Error traps**

| Trap | Correction |
| --- | --- |
| Measuring $x$ from natural length | Measure from equilibrium, or constants will be left over. |
| "Heavier oscillates faster" | Same spring force, more inertia, so it is slower. |
| "Gravity changes a hanging spring's period" | It only moves the centre, as long as the force stays linear. |
| Writing $T = 2\pi\sqrt{k/m}$ | A stiffer spring must give a *shorter* $T$, so $k$ goes underneath. |
| Treating $\omega$ as cycles per second | $\omega$ is in rad/s. Cycles per second is $f = 1/T = \omega/2\pi$. |
