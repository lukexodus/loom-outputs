## Pendulums and the Small-Angle Boundary

### Advance Organizer

**Where this fits.** In the last unit you found that a mass on a spring has the restoring force $F = -kx$. That leads to $a = -\omega^2 x$ and a period $T = 2\pi/\omega$ that does not depend on amplitude. Here you test whether the same machinery explains a **pendulum**: a small heavy object (the *bob*) hanging from a light string and swinging back and forth.

**The problem it solves.** A pendulum has no spring, and gravity pulls straight down, not along the swing. You need to find which part of gravity pushes the bob back toward the middle, and whether that push behaves like $-kx$.

**What you will meet (three new ideas):**

1. The tangential restoring force $mg\sin\theta$.
2. The approximation $\sin\theta \approx \theta$ for small angles measured in radians.
3. The period $T \approx 2\pi\sqrt{L/g}$.

**Prerequisite refreshers (one line each).**

- *Circular-motion dynamics:* an object moving on a circle has a net inward force equal to $mv^2/r$ along the radius, and any force component along the path changes its speed.
- *Angular kinematics:* an angle in radians is arc length divided by radius, so an arc of length $s$ on a circle of radius $L$ spans $\theta = s/L$.
- *Oscillation period:* if $a = -(\text{constant})\times x$, then the constant equals $\omega^2$ and $T = 2\pi/\omega$.

**Model boundary (used throughout).** The bob is a *point* (all its mass at one spot). The string is *light* (negligible mass) and *taut* (never slack). Air resistance is ignored.

---

> [!question] Entry Prediction  
> Commit to answers before reading on.  
> **(a)** Two pendulums have the same string length. One bob is 1 kg and the other is 3 kg. Both are released from the same small angle at the same instant. Which reaches the bottom first, or is it a tie?  
> **(b)** A pendulum released from a small angle swings with some period. If you instead release it from 90° (string horizontal), will the period be shorter, the same, or longer?
>
> > [!check]- Answer & Why  
> > **(a)** A tie. **(b)** Longer, by about 18%.  
> > Many people guess the heavy bob wins because it has "more pull." The heavy bob also has more inertia, and the two effects cancel exactly. You will see the cancellation on paper below. For (b), the spring result (period independent of amplitude) tempts you to say "the same." The pendulum only behaves like a spring for small swings, and 90° is not small.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Hold a 1.00 m string with a small steel ball on the end. Pull the ball aside, so the string makes an angle $\theta$ with the vertical, and let go. The ball speeds up as it swings toward the bottom, passes through it, slows on the far side, and repeats.

Two forces act on the ball. Both are pushes or pulls from a named agent:

- **Weight** $mg$, pulled by Earth, straight down.
- **Tension** $T_s$, pulled by the string, along the string toward the pivot. (We write $T_s$ for tension so it is not confused with the period $T$.)

Why does the ball move *along the arc* and not straight down? The string cannot stretch, so the ball must stay on a circle of radius $L$. The string takes care of the part of gravity that points along it. Only the part of gravity *along the path* can change the ball's speed.

#### Stage 2: Representational diagram

The diagram shows the bob at 30° with weight split into two perpendicular parts. One part lies along the string, and the other lies along the path (the *tangent*, the direction the bob is moving at that instant).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 260" role="img" aria-labelledby="pend-title" style="max-width:420px;width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title id="pend-title">(svg_diagram) Free-body diagram of a pendulum bob at 30 degrees: tension along the string, weight split into a radial part mg cos theta and a tangential restoring part mg sin theta</title>  
 <g stroke="currentColor" fill="none" stroke-width="1.5" color="currentColor">  
 <line x1="120" y1="20" x2="180" y2="20" stroke-width="3" />  
 <line x1="150" y1="20" x2="225" y2="150" />  
 <line x1="150" y1="20" x2="150" y2="175" stroke-dasharray="4 4" />  
 <path d="M150,60 A40,40 0 0 1 170,55" />  
 <circle cx="225" cy="150" r="9" fill="currentColor" fill-opacity="0.25" />  
 <line x1="225" y1="150" x2="190" y2="89" marker-end="url(#arr)" />  
 <line x1="225" y1="150" x2="225" y2="230" marker-end="url(#arr)" />  
 <line x1="225" y1="150" x2="260" y2="210" stroke-dasharray="5 3" marker-end="url(#arr)" />  
 <line x1="225" y1="150" x2="190" y2="170" stroke-dasharray="5 3" marker-end="url(#arr)" />  
 </g>  
 <g fill="currentColor">  
 <text x="178" y="56">θ</text>  
 <text x="158" y="110">L</text>  
 <text x="150" y="85" dx="-60" dy="10">tension T_s</text>  
 <text x="232" y="228">weight mg</text>  
 <text x="266" y="214">mg cos θ</text>  
 <text x="100" y="188">mg sin θ</text>  
 <text x="100" y="202" font-size="11">(toward bottom)</text>  
 </g>  
</svg>

Because the weight arrow makes angle $\theta$ with the string line, you can read off the components with the same triangle used for a slope (spiral link to similar triangles, sine and cosine):

- **Along the string (outward):** $mg\cos\theta$.
- **Along the path, toward the bottom:** $mg\sin\theta$.

**Limit checks.** At $\theta = 0°$ (hanging at rest), $mg\sin 0° = 0$, so there is no sideways push at the bottom. At $\theta = 90°$ (string horizontal), $mg\sin 90° = mg$, so the whole weight acts along the path. Both match intuition.

#### Stage 3: Abstract rule

Choose the positive direction along the arc as the direction of increasing $\theta$ (to the right). The tangential component of weight always points back toward the bottom, opposite to the displacement. Writing $\Sigma F = ma$ along the tangent:

$$
m\,a_t = -mg\sin\theta
$$

The minus sign marks it as a **restoring force**. The string tension does not appear because it points along the string, perpendicular to the path.

---

### First-Principles Mechanism & Misconceptions

#### Worked Example 1: From the free-body diagram to the period

**Goal:** find the period of a pendulum of length $L$ and mass $m$ released from a small angle.

**Step 1: Write the tangential equation.** $m a_t = -mg\sin\theta$. *Why:* only the tangential component changes the bob's speed along its path.

**Step 2: Cancel the mass.** $a_t = -g\sin\theta$. *Why:* $m$ multiplies both sides. Gravity's pull and the bob's inertia are both proportional to $m$.

**Step 3: Express $\theta$ as arc length.** The bob's displacement along the arc from the bottom is $s = L\theta$, so $\theta = s/L$. *Why:* the radian is arc divided by radius, so we can measure the position in metres as before.

**Step 4: Replace $\sin\theta$ by $\theta$ (the small-angle step).** For small $\theta$ in radians, $\sin\theta \approx \theta$. Then

$$
a_t = -g\,\frac{s}{L} = -\frac{g}{L}\,s
$$

**Step 5: Match the oscillation pattern.** This has the form $a = -\omega^2 x$ with $x \to s$, so $\omega^2 = g/L$ and

$$
\boxed{T \approx 2\pi\sqrt{\frac{L}{g}}}
$$

**Step 6: Check dimensions.** $L/g$ has units m ÷ (m/s²) = s². The square root gives seconds, and $2\pi$ has no units. ✓

**Reading it as a spring.** Multiplying the Step 4 result by $m$ gives $F_t = -\dfrac{mg}{L}\,s$. So the pendulum behaves like a spring with *effective stiffness* $k_{\text{eff}} = mg/L$. Then $\omega = \sqrt{k_{\text{eff}}/m} = \sqrt{g/L}$, and the $m$ cancels again. The heavier bob has a stiffer "spring" and more inertia, in exactly equal proportion.

---

#### Why $\sin\theta \approx \theta$ works (and where it stops)

On a circle, the arc length for angle $\theta$ is $\theta$ (in radians, radius 1), while the straight vertical rise of the endpoint is $\sin\theta$. For a tiny angle, the arc and its straight-line shadow are almost the same length.

| Angle | $\theta$ (rad) | $\sin\theta$ | $\theta$ is too big by |
| --- | --- | --- | --- |
| 5° | 0.0873 | 0.0872 | about 0.13% |
| 30° | 0.5236 | 0.5000 | about 4.7% |
| 90° | 1.5708 | 1.0000 | about 57% |

When $\theta > \sin\theta$, the true restoring force $mg\sin\theta$ is *weaker* than the spring-like force $mg\theta$ would suggest. A weaker push means slower turnaround, so the true period is *longer* than $2\pi\sqrt{L/g}$.

These are established results from the exact pendulum solution, which this unit does not derive. The period is longer than the formula by roughly:

| Release angle | Period longer by |
| --- | --- |
| 5° | about 0.05% |
| 30° | about 1.7% |
| 90° | about 18% |

---

#### Worked Example 2: A number

A pendulum has $L = 0.50$ m and is released from 4°. Use $g = 9.8$ m/s².

1. $L/g = 0.50/9.8 = 0.0510$ s². *Why:* the formula needs this ratio first.
2. $\sqrt{0.0510} = 0.226$ s. *Why:* undo the square.
3. $T = 2\pi \times 0.226 \approx 1.42$ s. *Why:* the factor $2\pi$ converts $1/\omega$ into a full cycle.

4° is well inside the small-angle region, so the answer is trustworthy to better than 0.1%.

---

#### Faded Example 1 (you finish it)

A pendulum swings with $T = 3.0$ s at a small angle. Find $L$.

> [!question] Fill in the blanks  
> Rearrange $T = 2\pi\sqrt{L/g}$ for $L$. Then compute.  
> **Step A:** Divide by $2\pi$: $T/2\pi = \sqrt{L/g}$.  
> **Step B:** Square both sides: $L/g = (T/2\pi)^2$, so $L = g\,(T/2\pi)^2$.  
> **Step C:** Evaluate.
>
> > [!check]- Answer & Why  
> > $T/2\pi = 3.0/6.283 = 0.477$ s. Squared: $0.228$ s². Then $L = 9.8 \times 0.228 \approx 2.2$ m.  
> > Squaring undoes the square root, and the period is large because the string is long. This also fits the scaling rule: $T \propto \sqrt{L}$, so quadrupling $L$ would double $T$.

#### Faded Example 2 (more of it is yours)

> [!question] Same pendulum, on the Moon  
> A 1.00 m pendulum swings through a small angle where $g = 1.6$ m/s². Find $T$ and compare it with Earth's (about 2.01 s). Explain in one sentence why the answer goes the way it does.
>
> > [!check]- Answer & Why  
> > $T = 2\pi\sqrt{1.00/1.6} = 2\pi \times 0.791 \approx 4.97$ s, about 2.5 times the Earth value ($\sqrt{9.8/1.6} \approx 2.5$).  
> > Weaker gravity gives a weaker tangential restoring force ($mg\sin\theta$ is smaller), so the bob accelerates more slowly. The mass is the same on the Moon, so only $g$ changes the period.

---

#### Misconception 1: "A heavier bob swings faster"

> [!question] Predict  
> You hang a 3 kg and a 1 kg bob from identical strings, both released from the same small angle. Using only the equation $m\,a_t = -mg\sin\theta$, say what happens to the accelerations.
>
> > [!check]- Refute & Repair  
> > **Refute:** $m$ appears on both sides and cancels, so $a_t = -g\sin\theta$ for *every* bob. Both reach the bottom together.  
> > **Repair:** the heavier bob has a bigger restoring force *and* proportionally more inertia. (This is the same cancellation that makes light and heavy objects fall together.)  
> > **Honest nuance:** in a real room, a very light, bulky bob (a feather) is slowed more by air drag, which is not in our model. That is a boundary of the model, not an effect of mass in the pendulum equation.

#### Misconception 2: "The period formula holds at any amplitude"

> [!question] Predict  
> A pendulum is released from horizontal (90°). Does $T = 2\pi\sqrt{L/g}$ still work?
>
> > [!check]- Refute & Repair  
> > **Refute:** at 90°, $\sin\theta = 1$ but $\theta = 1.57$. The spring-like force overestimates the restoring force by 57%, and the true period is about 18% longer than the formula.  
> > **Repair:** treat the formula as a *small-swing* result. For the pendulum, amplitude independence is only approximate. A real spring ($F = -kx$ exactly) is amplitude-independent exactly, but a pendulum's $mg\sin\theta$ is only roughly linear in $\theta$.

---

#### Why tension doesn't set the period (radial equation)

Along the string, the bob moves on a circle, so the net inward force provides the centripetal acceleration:

$$
T_s - mg\cos\theta = \frac{mv^2}{L}
$$

Tension adjusts itself to whatever the circle demands, and it does no work along the path because it is perpendicular to it. The period comes from the tangential equation only.

---

### Contrasting Cases

| Case | Restoring force | Does $m$ matter? | Period formula | Valid? |
| --- | --- | --- | --- | --- |
| **A.** Spring-mass | $-kx$ (exact) | Yes: $T = 2\pi\sqrt{m/k}$ | exact at any amplitude | ✓ |
| **B.** Pendulum, 5° | $-mg\sin\theta \approx -(mg/L)s$ | No (cancels) | $2\pi\sqrt{L/g}$ | ✓ (error ≈ 0.05%) |
| **C.** Pendulum, 30° | same, approximation weaker | No | $2\pi\sqrt{L/g}$ | Usable (about 1.7% low) |
| **D.** Pendulum, 90° | $-mg\sin\theta$, far from linear | No | formula undershoots | ✗ about 18% low |
| **Non-example 1.** Bob on a string released *above* horizontal | the string can go slack; it cannot push | n/a | none of the above | ✗ |
| **Non-example 2.** A swinging metre stick (mass spread along its length) | torque, not a point-mass force | n/a | different formula | ✗ |

**What varies and what stays fixed.** In cases A and B the same pattern $a = -\omega^2 x$ appears, but the source of the stiffness differs. A spring supplies $k$ directly, so $m$ stays in the formula. In the pendulum, gravity supplies a stiffness $mg/L$ that is itself proportional to $m$, so $m$ drops out. D and the non-examples show where the point-bob, taut-string, small-swing model fails.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from a labelled free-body diagram of a bob at angle $\theta$, explain in words and symbols why the period does not depend on the bob's mass, and name the step that limits the result to small swings.
>
> > [!check]- Answer & Why  
> > Forces: weight $mg$ (down) and tension (along the string). Weight's tangential component is $mg\sin\theta$ toward the bottom, so $m a_t = -mg\sin\theta$ and the mass cancels, giving $a_t = -g\sin\theta$. The limiting step is $\sin\theta \approx \theta$ (θ in radians), which turns it into $a_t = -(g/L)s$ and gives $\omega^2 = g/L$.  
> > Tension is perpendicular to the path and is not part of the tangential equation, so it plays no role in $T$.

> [!question] 2. Discrimination  
> Which of these can reasonably use $T \approx 2\pi\sqrt{L/g}$? (i) A 0.5 kg bob on a light string swinging through 3°. (ii) The same pendulum released from 80°. (iii) A 2 m rod of uniform mass swinging about one end. Explain each.
>
> > [!check]- Answer & Why  
> > Only (i). (ii) fails because 80° is far outside the region where $\sin\theta \approx \theta$, so the period is noticeably longer than predicted. (iii) fails the point-bob assumption: the mass is spread along the rod, and rotation about the pivot depends on how that mass is distributed.

> [!question] 3. Novel transfer  
> A student has a 2.0 m pendulum and pulls the bob sideways by 1.0 m horizontally (so $\sin\theta = 1.0/2.0$) before release. She measures a period of 2.89 s. The formula gives $2\pi\sqrt{2.0/9.8} = 2.84$ s. Does her measurement contradict the formula?
>
> > [!check]- Answer & Why  
> > No. $\sin\theta = 0.5$ means $\theta = 30°$, where the true period is about 1.7% longer than the formula: $2.84 \times 1.017 \approx 2.89$ s. The "disagreement" is the expected amplitude effect, so the measurement supports the model once you apply its boundary.

> [!question] 4. Spiral link (circular-motion dynamics)  
> A 2.0 kg bob on a 1.0 m string passes the lowest point at 2.0 m/s. Find the tension there, and say whether it equals $mg$.
>
> > [!check]- Answer & Why  
> > At the bottom, $\theta = 0$, so the radial equation is $T_s - mg = mv^2/L$. Then $T_s = 2.0(9.8) + 2.0(2.0)^2/1.0 = 19.6 + 8.0 = 27.6$ N.  
> > It does *not* equal $mg$ (19.6 N). The net force must point up, toward the centre of the circle, to bend the path. This is the same reasoning as the "normal force is not always $mg$" cases.

---

### Retention Anchors

**Lean primitives**

- Tangential force on the bob: $-mg\sin\theta$ (toward the bottom).
- Small angle (in radians): $\sin\theta \approx \theta$, with $s = L\theta$.
- Result: $a_t \approx -(g/L)s$, $\omega^2 = g/L$, $T \approx 2\pi\sqrt{L/g}$.

**Causal edges**

- String is perpendicular to the path → tension does not change speed, so it is absent from the tangential equation.
- Gravity and inertia are both proportional to $m$ → $m$ cancels → period independent of mass.
- Small swing → arc ≈ straight offset → force nearly proportional to displacement → spring-like oscillation.
- Larger swing → $mg\sin\theta$ weaker than $mg\theta$ → longer period (about 1.7% at 30°, 18% at 90°).

**Refuted misconceptions**

- "Heavier bob swings faster": false; $m$ cancels.
- "$T = 2\pi\sqrt{L/g}$ at any amplitude": false; a swing released at 90° takes about 18% longer.

**Boundary:** point bob, light taut string or rod, negligible air resistance, small swings.
