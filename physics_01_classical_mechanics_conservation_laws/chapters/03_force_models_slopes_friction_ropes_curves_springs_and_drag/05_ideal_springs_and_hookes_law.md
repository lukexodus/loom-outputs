## Ideal Springs and Hooke's Law

### Advance Organizer

**Where you are.** In this chapter you have met forces that depend on *situation*: the normal force adjusts to whatever keeps a block from sinking into a table, static friction adjusts up to a limit, and tension adjusts to whatever keeps a rope taut. Each of those forces has a size that you *solve for* from $\Sigma F = ma$. A spring is different. Its force depends on one measurable thing: **how far it has been stretched or squashed.** That gives you a force you can *predict from a measurement* instead of solving for it.

**Refresher on two earlier ideas.**

- *Rate of change as slope (ch00.it03):* the slope of a graph is "rise ÷ run", which tells you how much the vertical quantity changes for each one-unit step of the horizontal quantity.
- *Weight and scale readings (ch02.it05):* a mass hanging motionless is pulled down by its weight $mg$, so whatever holds it up must pull up with exactly $mg$. A scale (or spring) reads the force it is *actually exerting*.

**The problem this unit solves.** Given a few measurements from a hanging spring, can you predict the force it will exert for a stretch you have never tried, including its *direction*, and when should you distrust the prediction?

**Three new ideas (budget of three):**

1. **Displacement from natural length**, written $x$.
2. **Restoring force** $F = -kx$.
3. **Stiffness** $k$, read as the slope of a force-versus-stretch graph.

> [!question] Entry Prediction  
> You hang a 0.20 kg mass from a spring and it stretches 0.04 m while hanging still. Now you hang a **0.40 kg** mass (twice as heavy) from the same spring. Predict the new stretch: 0.04 m, 0.08 m, or 0.16 m? Commit to a guess and a one-sentence reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **0.08 m.** At rest, the spring's upward pull must equal the weight (that is the "scale reading" idea from ch02.it05). Doubling the mass doubles the weight, so the spring must pull twice as hard. If the spring pulls twice as hard when stretched twice as far, the stretch doubles. That "twice the force, twice the stretch" pattern is exactly what the rest of this unit puts into one equation. If your guess was 0.16 m, you were probably thinking "square law"; the data below will show why that is not what a spring does.

---

### Concrete-to-Abstract Model

#### Step 1: A concrete experiment

Hang a light spring from a hook. Measure its length with nothing attached: **0.300 m**. Then add masses one at a time, wait for everything to stop moving, and measure the length again.

At rest, the net force on the mass is zero ($a = 0$), so

$$
F_{\text{spring on mass}} = mg
$$

using $g \approx 9.8\ \text{m/s}^2$. That is how you turn "hang a mass" into "measure the spring's force."

| Hanging mass $m$ (kg) | Spring force $F = mg$ (N) | Spring length (m) | Stretch from natural length (m) |
| --- | --- | --- | --- |
| 0.000 | 0.00 | 0.300 | 0.000 |
| 0.100 | 0.98 | 0.349 | 0.049 |
| 0.200 | 1.96 | 0.398 | 0.098 |
| 0.300 | 2.94 | 0.447 | 0.147 |
| 0.400 | 3.92 | 0.496 | 0.196 |

Look at the last two columns. Every extra 0.100 kg adds about 0.049 m of stretch. Force and stretch rise together in a steady, equal-step way.

#### Step 2: Define $x$ carefully (this is the first new idea)

Notice that the table has *two* length-like columns. They are not the same thing.

- **Spring length** $L$: the spring's total end-to-end size. It is 0.300 m even when the spring is doing nothing.
- **Displacement from natural length** $x$: how far the free end has moved from where it sits when the spring is relaxed.

$$
x = L - L_0
$$

where $L_0$ is the **natural length**, meaning the length when nothing pulls or pushes on the spring. Here $L_0 = 0.300$ m.

Because $x$ is a *signed displacement* (as in your kinematics work), it carries a direction:

- Stretched beyond natural length: $x > 0$ (in the "stretching" direction).
- Squashed shorter than natural length: $x < 0$.
- At natural length: $x = 0$, **and the force is zero.**

#### Step 3: The force-stretch graph

Plot force (vertical) against stretch $x$ (horizontal). The points from the table fall on a straight line through the origin.

```mermaid
flowchart LR
    A["Measure natural length L0 (no load)"] --> B["Add mass m, wait until at rest"]
    B --> C["At rest: spring force = mg (net force zero)"]
    C --> D["Measure new length L, compute x = L - L0"]
    D --> E["Plot point (x, F)"]
    E --> F["Points on a line through the origin"]
    F --> G["Slope of the line = k (stiffness)"]
```

#### Step 4: Stiffness as a slope (second and third new ideas)

You learned that slope is "rise ÷ run." Here the rise is the force and the run is the stretch:

$$
k = \frac{\Delta F}{\Delta x}
$$

Using the first and last data points:

$$
k = \frac{3.92\ \text{N} - 0\ \text{N}}{0.196\ \text{m} - 0\ \text{m}} = 20\ \text{N/m}
$$

**Units check** (dimensional consistency): force is in N, stretch is in m, so $k$ is in **N/m**. Read it as "newtons of force per metre of stretch." A stiffer spring has a *steeper* line, so a larger $k$.

#### Step 5: Direction, and the signed equation

The spring pulls the mass **back toward natural length**. If you stretch it downward, the spring pulls the mass *upward*. If you squash it, it pushes *outward*. Either way, the force points opposite to the displacement $x$. That is why the equation has a minus sign:

$$
\boxed{F = -kx}
$$

This is **Hooke's law**, and a force like this is called a **restoring force** because it tries to restore the natural length.

- $F$ and $x$ are components along the spring's axis, with one positive direction chosen (as in your reference-frame work).
- The **minus sign carries the direction**; $k$ itself is always positive.
- Magnitude only: $|F| = k|x|$.

> **The invariant to remember:** The force is zero at $x = 0$, and it grows in proportion to $x$, always pointing back toward $x = 0$.

#### Boundary conditions (when the model applies)

Hooke's law is a *model*, not a law of nature that every spring obeys everywhere.

1. **Elastic range only.** Stretch a spring too far and it permanently deforms or the line on your graph bends away from straight. Past that point $F = -kx$ no longer predicts the force.
2. **Negligible spring mass.** We treat the spring as massless so its own weight does not stretch it or add to the load. For a heavy spring this fails.
3. **Linear model.** It describes springs where the graph is a straight line. A rubber band, for instance, is not like that.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example (every step explained)

**Problem.** Using the spring above ($L_0 = 0.300$ m, $k = 20$ N/m), a mass is attached and the spring hangs at rest with total length **0.450 m**. Find the mass.

**Step 1: Find $x$.** The spring's *length* is not $x$. Subtract natural length:

$$
x = L - L_0 = 0.450 - 0.300 = 0.150\ \text{m}
$$

*Why:* Hooke's law uses displacement from natural length, so using 0.450 directly would give a force for a spring stretched 0.450 m, which is wrong by a lot.

**Step 2: Find the spring force magnitude.**

$$
|F| = k|x| = (20\ \text{N/m})(0.150\ \text{m}) = 3.0\ \text{N}
$$

*Why:* The N/m and m cancel the metres, leaving newtons, which confirms the units are consistent.

**Step 3: Direction.** The spring is stretched downward, so it pulls the mass **upward** (toward natural length).

**Step 4: Apply $\Sigma F = ma$ with $a = 0$.** Choose up as positive. Forces on the mass: spring force up ($+3.0$ N) and weight down ($-mg$):

$$
+3.0 - mg = 0 \quad\Rightarrow\quad m = \frac{3.0}{9.8} \approx 0.31\ \text{kg}
$$

*Why:* "Hangs at rest" means net force is zero. The spring is one of the two forces from your force inventory, alongside weight.

**Sanity check:** From the table, 0.300 kg gave a stretch of 0.147 m, and here the stretch is 0.150 m, so a mass just over 0.300 kg fits. ✔

#### Faded example (you finish it)

**Problem.** The same spring is now *compressed*: it is pushed so its length is **0.250 m**. (a) What is $x$, including its sign? (b) What are the size and direction of the force the spring exerts on whatever is squashing it? Take the stretching direction as positive.

> [!question] Your turn  
> Find $x$ first, then use $F = -kx$. Decide the direction of the force *before* you check the number.
>
> > [!check]- Answer & Why  
> > (a) $x = L - L_0 = 0.250 - 0.300 = -0.050$ m. The negative sign says "shorter than natural length," a displacement in the compressing direction.
> >
> > (b) $F = -kx = -(20)(-0.050) = +1.0$ N. The result is **positive**, meaning it points in the *stretching* direction, so the spring pushes outward against whatever is squashing it. Size: **1.0 N**.
> >
> > *Why this works:* the two minus signs (one in the law, one in $x$) multiply to a plus. That matches the physical picture: a squashed spring pushes back toward its natural length, so its force points opposite to the displacement. If you got $+1.0$ N but described it as "pulling inward," recheck: a positive force here means outward.

#### Misconception repair

**Misconception 1: "$x$ is the spring's total length."**

*Refutation.* At natural length the length is 0.300 m, yet the force is **zero**. If $x$ were the total length, then $F = -kx$ would give $-(20)(0.300) = -6$ N for a spring that is doing nothing. That is absurd, so $x$ must be the *change from natural length*, which is 0 in that situation. Always subtract $L_0$ first.

**Misconception 2: "A spring pulls equally hard at any stretch."**

*Refutation.* Look at the table: 0.049 m of stretch gave 0.98 N, while 0.196 m gave 3.92 N. The force is *four times as large* for four times the stretch. The sloped line on the force-stretch graph is the evidence: a spring that pulled equally hard at every stretch would give a flat horizontal line, not a rising one.

> [!question] Quick test of Misconception 1  
> A spring has natural length 0.50 m and $k = 40$ N/m. It is stretched until its total length is 0.60 m. A student writes $F = 40 \times 0.60 = 24$ N. What is the correct force magnitude, and what exactly did the student do wrong?
>
> > [!check]- Answer & Why  
> > Correct: $x = 0.60 - 0.50 = 0.10$ m, so $|F| = 40 \times 0.10 = 4.0$ N. The student used the total length (0.60 m) as if it were the stretch, which overstates the force sixfold. The fix is always the same first step: subtract the natural length.

---

### Exit Check (Production & Transfer)

> [!question] Question 1: Explain, in your own words  
> In two or three sentences, explain (a) why a hanging mass that is at rest tells you the spring's force, and (b) why the equation has a minus sign. Do not use the words "formula" or "memorize."
>
> > [!check]- Answer & Why  
> > (a) At rest the mass is not accelerating, so by $\Sigma F = ma$ the net force is zero: the spring's pull up exactly cancels the weight $mg$ pulling down. So measuring the weight tells you the spring force. (b) The spring always pushes or pulls *back toward its natural length*, so its force points opposite to the displacement $x$. The minus sign records that opposition.
> >
> > *Why this matters:* the first part is what lets you build the force-stretch graph from simple hanging masses. The second part is what lets you get the *direction* right, which a magnitude-only formula cannot do.

> [!question] Question 2: Read $k$ from new data (novel application)  
> A different spring has natural length 0.200 m. Hanging a 0.50 kg mass at rest makes its length 0.320 m. (a) Find $k$. (b) Predict the length when a **0.75 kg** mass hangs at rest on it. (c) State one condition under which your answer to (b) could be wrong.
>
> > [!check]- Answer & Why  
> > (a) Force: $F = mg = 0.50 \times 9.8 = 4.9$ N. Stretch: $x = 0.320 - 0.200 = 0.120$ m. So $k = F/x = 4.9/0.120 \approx 41$ N/m.
> >
> > (b) Force: $0.75 \times 9.8 = 7.35$ N. Stretch: $x = 7.35/41 \approx 0.18$ m. Length: $0.200 + 0.18 \approx$ **0.38 m**. (Shortcut check: 0.75 kg is 1.5 times 0.50 kg, so the stretch is 1.5 times 0.120 m $= 0.18$ m. ✔)
> >
> > (c) The prediction fails if the extra load pushes the spring beyond its elastic range, where the graph stops being a straight line, or if the spring's own mass is not actually negligible.
> >
> > *Why:* you reused the same two moves as the worked example: convert the hanging mass into a force, then subtract $L_0$ to get $x$.

> [!question] Question 3: Compression and direction (transfer)  
> A spring ($k = 100$ N/m, natural length 0.40 m) lies horizontally on a table, and a block pushes it so its length is 0.34 m. Take the **rightward direction as positive**, with the spring's free end on the right side of the spring. (a) What is $x$? (b) What are the size and direction of the force the spring exerts on the block?
>
> > [!check]- Answer & Why  
> > (a) $x = 0.34 - 0.40 = -0.06$ m. The free end has moved 0.06 m in the *negative* (leftward) direction from its natural position.
> >
> > (b) $F = -kx = -(100)(-0.06) = +6$ N. Positive means rightward, so the spring pushes the block **right**, back toward natural length, with magnitude **6 N**.
> >
> > *Why:* the block squashed the spring leftward, and the spring pushes back the opposite way. Direction comes out of the signs, with no need to guess.

---

### Retention Anchors

**Core primitives**

- **Natural length** $L_0$: the length with no load. **Displacement** $x = L - L_0$ (signed).
- **Hooke's law:** $F = -kx$. The magnitude is $k|x|$; the minus sign says "opposite to displacement."
- **Stiffness** $k$: the slope of the force-stretch graph, in N/m. Steeper line means stiffer spring.

**Causal edges (what leads to what)**

- Mass hangs at rest → net force zero → spring force equals $mg$.
- Larger $x$ → proportionally larger restoring force.
- Force always points toward $x = 0$ → so it opposes the displacement.

**Boundary conditions**

- Valid only while the spring stays in its **elastic range** (graph is straight).
- Assumes a **spring of negligible mass**.
- A spring at natural length has **zero force** even though its length is not zero.

**Spiral links**

- *ch00.it03:* $k$ is a slope, so reading $k$ uses the same "rise over run" skill.
- *ch02.it05:* a hanging mass at rest reads the spring force just like a scale reads weight.

**One-line summary:** Subtract the natural length to get $x$, multiply by $k$, and point the force back toward natural length.
