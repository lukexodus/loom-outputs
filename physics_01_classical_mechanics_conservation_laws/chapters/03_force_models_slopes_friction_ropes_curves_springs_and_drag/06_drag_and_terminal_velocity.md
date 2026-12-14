## Drag and Terminal Velocity

### Advance Organizer

**Where this fits.** This chapter builds force models one at a time: slopes, friction, ropes, curves, springs, and now **drag**. Every force so far was either constant (weight $mg$) or set by position (spring $-kx$). Drag is new because it depends on **how fast you are already moving**.

**The problem it solves.** In free fall (ch01.it04) we ignored air and got a constant acceleration $g$. That model predicts a skydiver speeds up forever, and real skydivers don't. We need a force model that explains why.

**Quick refreshers (the three prerequisites):**

- *ch00.it07:* a time-step loop repeats "new = old + rate × Δt" in small slices of time.
- *ch02.it02:* the net force on an object sets its acceleration through $\Sigma F = ma$.
- *ch02.it05:* weight is $mg$, and each force is drawn as an arrow from a named agent.

**Three new ideas (all of them):**

1. **Drag**: the force a fluid (air or water) exerts on something moving through it, always opposite to the motion. Its size grows with speed.
2. **Terminal velocity**: the steady speed at which the forces exactly cancel.
3. **Stepping a changing acceleration**: running the time-step loop when the acceleration is recomputed every step.

---

> [!question] Entry Prediction  
> A skydiver steps out of a helicopter hovering high up, with the air really there. Predict the shape of the velocity–time (v–t) graph, and the acceleration after about 30 s of falling. Commit before reading on.
>
> - (A) A straight line rising forever (constant acceleration $g$).
> - (B) A curve that bends over and flattens to a constant speed.
> - (C) A curve that gets steeper and steeper.
> - (D) Rises, then falls back to zero speed.

> [!check]- Answer & Why  
> **(B).** At the start the skydiver moves slowly, so air pushes back weakly and the motion looks like free fall. As speed grows, the push from the air grows too, until it cancels the weight. From then on the net force is zero, so the acceleration is zero and the speed is constant. (A) is the no-air model. (C) would need the air to *help* the fall. (D) would need the net force to point upward the whole time, but the air's push only grows until it *equals* the weight, never beyond it, unless the speed is somehow pushed past that point.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

Hold your hand flat out of a moving car's window. At 10 km/h you barely feel anything. At 100 km/h the air shoves your hand backward hard. **Same hand, same air, more speed, much more force.**

Why: your hand has to shove air out of the way. A faster hand meets *more* air each second, and shoves each bit of it *harder*. By Newton's third law (the interaction pair from ch02), if your hand pushes air forward, the air pushes your hand backward.

#### Stage 2: Representational

Take a skydiver of mass $m = 80$ kg. Use **down as positive** (one sign convention from start to finish). Only two forces act:

- **Weight** $mg = 80 \times 9.8 = 784$ N, down, agent: Earth.
- **Drag**, up, agent: the air. (There is no normal force, because air is not a surface pushing back at rest. Drag exists only while moving.)

Suppose the drag at various speeds is $0.25\,v^2$ (the model is explained in Stage 3). The net force down is weight minus drag:

| Speed $v$ (m/s) | Drag (N, up) | Weight (N, down) | Net force down (N) | Acceleration (m/s²) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 784 | 784 | +9.8 |
| 28 | 196 | 784 | 588 | +7.35 |
| 56 | 784 | 784 | **0** | **0** |
| 70 | 1225 | 784 | −441 | −5.5 (upward) |

Two things to read off the table. First, the acceleration shrinks as speed grows. Second, the last row shows that a skydiver *faster than 56 m/s* has a net force *upward*, so they slow down toward 56. The speed 56 m/s attracts the motion from both sides.

The loop of cause and effect:

```mermaid
flowchart LR
  A["Speed v grows"] --> B["Drag grows (up)"]
  B --> C["Net force down shrinks: mg minus drag"]
  C --> D["Acceleration shrinks"]
  D --> E["Speed grows more slowly"]
  E --> A
```

This loop is a **balancing loop**. It settles where drag equals weight.

#### Stage 3: Abstract rule

**The drag model** (a model, not a law of nature; its limits come later):

$$
F_d = c\,v^2
$$

Here $c$ is a **drag constant** that bundles together the air's density, the skydiver's frontal area, and body shape. Dimensional check: $c$ has units kg/m, so $c v^2$ has units $\frac{\text{kg}}{\text{m}} \cdot \frac{\text{m}^2}{\text{s}^2} = \text{kg·m/s}^2 = \text{N}$ ✓.

Second law, down positive:

$$
mg - c v^2 = ma \quad\Longrightarrow\quad a = g - \frac{c}{m}v^2
$$

**Terminal velocity** (*terminal* = final, the speed the motion settles at): set $a = 0$:

$$
mg = c\,v_t^2 \quad\Longrightarrow\quad v_t = \sqrt{\frac{mg}{c}}
$$

With $m = 80$, $c = 0.25$: $v_t = \sqrt{784/0.25} = \sqrt{3136} = 56$ m/s ✓ (matches the table).

**Scaling (square-law reasoning):** $v_t \propto \sqrt{m}$, so quadrupling the mass doubles $v_t$. And $v_t \propto 1/\sqrt{c}$, so quadrupling $c$ (a much bigger area) halves $v_t$.

---

### Worked Example: Stepping a Changing Acceleration

**Goal:** find the skydiver's speed at 1 s, 2 s, ..., 5 s, using $\Delta t = 1$ s.

**Why a loop is needed.** The relation $v = v_0 + at$ (ch01.it03) only works if $a$ is *constant*. Here $a$ depends on $v$, and $v$ changes. So we freeze the acceleration for one short step, update the speed, then recompute the acceleration.

**Rules of the loop (each from earlier units):**

1. Compute $a$ from the current $v$ using $\Sigma F = ma$, which gives $a = 9.8 - 0.003125\,v^2$ (since $c/m = 0.25/80 = 0.003125$ per metre).
2. Update: $v_{\text{new}} = v_{\text{old}} + a\,\Delta t$.
3. Advance the clock and repeat.

```python
m, c, g, dt = 80, 0.25, 9.8, 1.0
t, v = 0.0, 0.0
while t < 5:
    a = g - (c/m) * v**2   # ΣF = ma, recomputed each step
    v = v + a * dt         # new = old + rate × Δt
    t = t + dt
    print(t, round(v, 2))
```

**The same trace by hand:**

| $t$ (s) | $v$ (m/s) | $0.003125\,v^2$ | $a = 9.8 - (\text{previous col})$ | $v_{\text{new}} = v + a\cdot 1$ |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 9.80 | 9.80 |
| 1 | 9.80 | 0.30 | 9.50 | 19.30 |
| 2 | 19.30 | 1.16 | 8.64 | 27.94 |
| 3 | 27.94 | 2.44 | 7.36 | 35.30 |
| 4 | 35.30 | 3.89 | 5.91 | 41.21 |

So at $t = 5$ s the speed is about 41 m/s, and the acceleration in each row is smaller than in the one above it.

**Accuracy note.** The loop uses the acceleration from the *start* of each second, which is slightly too large because $a$ falls during the second. So 41.2 m/s is a small overestimate; a finer calculation of this model gives about 39 m/s at 5 s. Smaller $\Delta t$ closes the gap.

---

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 310" role="img" aria-labelledby="vt-title" style="max-width:100%;height:auto;color:inherit">  
 <title id="vt-title">(svg_diagram) Schematic v–t graph: free fall (dashed straight line) versus fall with quadratic drag (curve flattening at terminal speed 56 m/s)</title>  
 <line x1="60" y1="250" x2="490" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="250" x2="60" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <g font-family="sans-serif" font-size="12" fill="currentColor">  
 <text x="56" y="268">0</text>  
 <text x="161" y="268">4</text>  
 <text x="266" y="268">8</text>  
 <text x="368" y="268">12</text>  
 <text x="473" y="268">16</text>  
 <text x="250" y="290">time t (s)</text>  
 <text x="30" y="254" text-anchor="end">0</text>  
 <text x="30" y="194" text-anchor="end">20</text>  
 <text x="30" y="134" text-anchor="end">40</text>  
 <text x="30" y="74" text-anchor="end">60</text>  
 <text x="8" y="22">speed v (m/s, downward)</text>  
 <text x="300" y="75">terminal speed 56 m/s: a = 0</text>  
 <text x="200" y="58">no-air model: v = 9.8t</text>  
 <text x="330" y="125">with drag: slope shrinks toward 0</text>  
 </g>  
 <line x1="60" y1="82" x2="490" y2="82" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
 <line x1="60" y1="250" x2="247" y2="40" stroke="currentColor" stroke-width="1.5" stroke-dasharray="8 5" />  
 <polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,250 86,221 112,194 139,169 165,149 191,132 217,119 270,101 322,92 375,87 427,84 480,83" />  
</svg>

*Reading the graph: the **slope** at each point is the acceleration (Established Concepts: acceleration as slope of v–t). The curve starts with slope 9.8, the same as free fall, then flattens. A flat curve means zero slope, which means zero acceleration, which means zero net force.*

---

### Faded Example 1: Opening the Parachute

The skydiver is at $v = 56$ m/s (terminal for the spread-eagle body). The canopy opens, and for an instant the drag constant becomes $c = 1.0$ kg/m. The first step is done for you.

**Step 1 (done):** Down is positive, so $v = +56$ m/s. Weight is $+784$ N. Drag opposes the *motion*, so it points up and is **negative** in this convention.

> [!question] Step 2: Drag size  
> Compute $F_d = c v^2$ at that instant.

> [!check]- Answer & Why  
> $F_d = 1.0 \times 56^2 = 3136$ N, directed upward. The speed has not had time to change, but $c$ jumped by a factor of 4, so drag jumped from 784 N to 3136 N. Drag depends on the *current speed and the shape*, and the shape changed instantly.

> [!question] Step 3: Net force and acceleration  
> Find $\Sigma F$ (down positive) and $a$, including its sign.

> [!check]- Answer & Why  
> $\Sigma F = 784 - 3136 = -2352$ N. Then $a = -2352/80 = -29.4$ m/s². The **negative** sign means the acceleration points *up* (about 3 g). The weight did not change; the upward force simply became much larger than the downward one.

> [!question] Step 4: Where does the speed settle?  
> If $c$ stayed at 1.0, what would the new terminal speed be, and will the skydiver speed up or slow down toward it?

> [!check]- Answer & Why  
> $v_t = \sqrt{784/1.0} = 28$ m/s. The current 56 m/s is above 28, so the net force is upward and the skydiver *slows down* toward 28 m/s, exactly like the "70 m/s" row of the earlier table.

### Faded Example 2: Almost Unassisted

> [!question] Acceleration part-way down  
> For the original skydiver ($m = 80$, $c = 0.25$), what is the acceleration at the instant $v = 40$ m/s? Is it larger or smaller than at $v = 28$ m/s (7.35 m/s²)?

> [!check]- Answer & Why  
> $a = 9.8 - 0.003125 \times 40^2 = 9.8 - 5.0 = 4.8$ m/s². It is smaller than at 28 m/s, as expected: higher speed means more drag, a smaller net force, and a smaller acceleration. Check against the limit: at $v = 56$ the same formula gives $9.8 - 9.8 = 0$ ✓.

---

### First-Principles Mechanism & Misconceptions

**Causal chain (no step skipped):**

1. The skydiver pushes air out of the way. The faster the motion, the more air is displaced per second and the harder each bit is shoved, so the air's push back (drag) grows with speed.
2. Drag points opposite to the velocity vector. With down positive and $v>0$, it is a negative term in $\Sigma F$.
3. Weight stays at $mg$. So the net force $mg - cv^2$ falls as $v$ rises.
4. $\Sigma F = ma$ turns a shrinking net force into a shrinking acceleration.
5. When drag equals weight, $\Sigma F = 0$, so $a = 0$ and the velocity stops changing (Newton's first law: the *velocity* is constant, and the speed is constant here).

**Boundary conditions (when this model works and when it breaks):**

- **Constant-acceleration relations break.** $v = v_0 + at$ and its relatives need constant $a$. With drag, $a$ changes at every instant, so we step the loop instead.
- **The drag law itself changes.** $F_d = cv^2$ is a good model for a fast skydiver in air. For a small bead creeping through thick syrup, drag is closer to proportional to $v$ (the next section). Different fluid, different speed, different law.
- **Moving upward flips drag's direction.** Drag always opposes velocity, so for a ball on its way *up* (negative in the down-positive convention) drag points *down*. In one dimension: $F_d = -c\,v\,|v|$ with $v$ signed.
- **In the model, the speed approaches $v_t$ but never reaches it exactly**; in a real fall it gets close enough that the difference is not measurable.

#### Misconception 1: "At terminal velocity no forces act on the skydiver."

**Predict.** A learner says: "The skydiver moves at steady speed, so nothing is pushing or pulling." Check the free-body diagram at $v_t = 56$ m/s.

**Refute.** Two forces act on the skydiver: weight 784 N down (Earth) and drag 784 N up (air). They are big, not absent. They are **equal and opposite on the same object**, so they sum to zero. (That also shows these two are *not* a third-law pair: they act on the same body and have different agents, Earth and air. The air's third-law partner is the skydiver pushing air downward.) A scale-reading analogy from ch02.it05: a book on a table has two big forces and zero net force too.

**Repair.** "Constant velocity" means **net force zero**, not **no forces**. Always list forces first, then add them.

> [!question] Misconception check  
> Cut the drag in half at $v = 56$ m/s (the skydiver turns edge-on). What happens to the net force, and in which direction does the speed change?

> [!check]- Answer & Why  
> Drag becomes 392 N up versus 784 N down, so the net force is 392 N *down* and $a = +4.9$ m/s². The speed *increases*. The forces were never absent; they were *balanced*, and halving one of them unbalances them.

#### Misconception 2: "Opening a parachute throws the skydiver upward."

**Predict.** Footage shows a skydiver appearing to jerk upward at opening. Use the Faded Example 1 result: $a = -29.4$ m/s² at the instant of opening.

**Refute.** Acceleration and velocity are different quantities (Established: acceleration as rate of change of velocity). An *upward acceleration* of 29.4 m/s² while moving *downward* at 56 m/s means the downward speed is **shrinking**. Over the next 0.1 s: $\Delta v = a\Delta t = -29.4 \times 0.1 = -2.9$ m/s, so $v \approx 53.1$ m/s, **still downward**. For the velocity to point upward, it would have to cross zero, and drag shuts off before that (as $v$ falls the drag falls too, and the net force goes to zero at the new terminal speed, which is still downward).

**Repair.** The apparent upward jerk is a camera and body effect: the skydiver's speed relative to the camera, and the harness pulling them back, give the visual. Physically, the canopy decelerates the fall. *Always give velocity and acceleration separate arrows.*

> [!question] Misconception check  
> After the canopy opens fully ($c = 20$ kg/m), what are the signs (down positive) of $v$ and $a$ right at the moment of opening (still $v = 56$), and what is the final steady speed?

> [!check]- Answer & Why  
> At opening, $v = +56$ (down) and $a$ is strongly negative (up), because $F_d = 20 \times 3136 \approx 62{,}700$ N far exceeds 784 N. (Real canopies inflate over a second or two, which keeps this deceleration survivable; this is why the $c = 1.0$ stage above is the more realistic first moment.) The final steady speed is $\sqrt{784/20} \approx 6.3$ m/s, still downward, with $a = 0$.

---

### Contrasting Cases

The same idea, "terminal speed is where speed-dependent drag cancels the push", applied to varied cases, plus one non-example.

| Case | Resisting force | Balance condition | Terminal speed | Lesson |
| --- | --- | --- | --- | --- |
| **A.** Skydiver, 80 kg, $c = 0.25$ kg/m | $cv^2$ (fast, air) | $mg = cv_t^2$ | $\sqrt{mg/c} = 56$ m/s | Square law: doubling speed quadruples drag |
| **B.** Same shape, 4× the mass (320 kg, $c$ unchanged) | $cv^2$ | $mg = cv_t^2$ | $\sqrt{4}\times 56 = 112$ m/s | Heavier falls faster in air: $v_t \propto \sqrt{m}$ |
| **C.** Small bead, $m = 0.002$ kg, in syrup, drag $= b\,v$ with $b = 0.5$ kg/s | $bv$ (slow, thick fluid) | $mg = b v_t$ | $mg/b = 0.0392$ m/s | Different drag law, same method; $v_t$ is *proportional* to $m$ here |
| **Non-example.** Block pulled along a rough floor by a constant force $F$ | Kinetic friction $\mu_k N$ (constant) | needs $F = \mu_k N$ | none if $F > \mu_k N$ | Friction does **not** grow with speed, so nothing rebalances the force. The block accelerates at the constant rate $(F-\mu_kN)/m$ |
| **Non-example.** Rock dropped on the airless Moon | none | none | none | No fluid, no drag, no terminal speed: the free-fall model of ch01.it04 is exact |

**What stays the same across A, B, C:** a speed-dependent opposing force plus a steady push, a net force that falls to zero, and the same procedure (list forces, set $\Sigma F = 0$, solve for $v_t$).

**What the non-examples show:** a terminal speed needs a resisting force that **grows with speed**. A constant force or no force never "catches up".

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from "the skydiver speeds up", explain in a chain of at least four causal steps why the acceleration drops to zero. Name each force, its direction, and its agent. Then state what the net force is at terminal velocity.

> [!check]- Answer & Why  
> Chain: speed rises → drag (up, agent: air) rises as $cv^2$ → weight (down, agent: Earth) is constant, so $mg - cv^2$ shrinks → $a = (mg - cv^2)/m$ shrinks → speed rises more slowly. It stops changing when drag $=$ weight. At terminal velocity both forces are still present and the **net force is zero**. The balance is stable: above $v_t$ the net force points up and slows the skydiver, below it the net force points down and speeds them up.

> [!question] 2. Discrimination  
> Which of these has a terminal speed? (a) A bead sinking through syrup. (b) A sled pulled over snow by a constant rope force, with kinetic friction $\mu_k N$. (c) A rock dropped on the Moon. (d) A raindrop falling through air.

> [!check]- Answer & Why  
> (a) Yes, drag grows with speed. (d) Yes, same reason, in air. (b) No, because friction is constant (independent of speed), so a constant rope force larger than friction gives a constant acceleration. (c) No, because without a fluid there is no drag. A terminal speed needs a **resisting force that increases with speed**.

> [!question] 3. Novel transfer  
> The same 80 kg skydiver now dives head-down, so $c = 0.0625$ kg/m. Find (i) the terminal speed and (ii) the acceleration at the instant $v = 56$ m/s. Check your answer's units.

> [!check]- Answer & Why  
> (i) $v_t = \sqrt{784/0.0625} = \sqrt{12{,}544} = 112$ m/s. A fourfold drop in $c$ doubles $v_t$. (ii) $a = 9.8 - \frac{0.0625}{80}\times 56^2 = 9.8 - 2.45 = 7.35$ m/s², still large and downward, because at 56 m/s drag is only 196 N against 784 N weight. Units: $c v^2$ gives kg/m × m²/s² = N ✓.

> [!question] 4. Spiral link (ch00.it07, ch01.it03, ch01.it04)  
> (a) With no air, how fast is a dropped object moving at $t = 5$ s, and how does it compare to the 41.2 m/s from our loop? (b) Which single line of the Python loop encodes the new physics, and why can't $v = v_0 + at$ replace the loop here?

> [!check]- Answer & Why  
> (a) Free fall: $v = gt = 9.8\times 5 = 49$ m/s, which is well above 41.2 m/s (and above the finer ~39 m/s for the drag model). By 5 s the drag has already visibly cut the speed. (b) The line `a = g - (c/m) * v**2`. In free fall that line would simply be `a = g`, constant, so $v = v_0 + at$ is exact. With drag, $a$ depends on $v$, which changes every step, so the constant-$a$ formula no longer applies. The update rule `v = v + a * dt` is unchanged; only the *recomputation of $a$ inside the loop* is new.

---

### Retention Anchors

**Lean primitives**

- Drag = force from a fluid, opposite to velocity, growing with speed; model: $F_d = cv^2$ (units of $c$: kg/m).
- Terminal velocity: $\Sigma F = 0$ with $mg = cv_t^2$, so $v_t = \sqrt{mg/c}$.
- Stepping a changing acceleration: compute $a$ from current $v$, then $v_{\text{new}} = v + a\Delta t$, then repeat.

**Causal edges**

- Higher $v$ → larger drag → smaller net force → smaller $a$ (a balancing loop).
- Above $v_t$: net force up, slows down. Below $v_t$: net force down, speeds up.
- $v_t \propto \sqrt{m}$ and $v_t \propto 1/\sqrt{c}$ for the $cv^2$ law.

**Boundaries**

- Constant-acceleration relations fail when $a$ depends on $v$; use the loop.
- The drag law changes with speed and fluid ($v^2$ for fast motion in air, $\propto v$ for slow motion in thick fluids).
- No speed-dependent resisting force means no terminal speed (constant friction, vacuum).

**Refuted misconceptions**

- ✗ "No forces act at terminal velocity." ✓ Weight and drag both act and cancel: net force zero.
- ✗ "Opening a parachute throws you upward." ✓ Acceleration is upward while velocity stays downward; the speed shrinks.
