## Three Ledgers: Energy, Momentum, Angular Momentum

### Advance Organizer

**Goal.** Given a scene where several things happen in sequence, decide *before any algebra* which of three running tallies you are allowed to treat as unchanged in each stage. The three tallies are energy, straight-line momentum, and spin momentum. You must also say for which system and about which axis, and then use only those.

**Three quick refreshers.**

- *ch05.it06:* Momentum conservation handles a sudden collision, energy conservation handles the smooth motion afterward, and the answer of one stage feeds the next.
- *ch07.it01:* A spinning rigid body stores kinetic energy $\tfrac12 I\omega^2$, where $I=\sum m r^2$ about the stated axis.
- *ch07.it03:* If the net external torque about an axis is zero, the angular momentum $L=I\omega$ about that axis stays fixed.

**New words, pre-trained.**

- A **ledger** is a running tally, like a bank balance, that changes only through its own deposit-and-withdrawal channels.
- The **system** is the set of objects you decide to count. Anything outside it is *external*.
- A law is **admissible** for a stage if the stage meets that law's conditions, so you are *allowed* to use it.

**Two ideas introduced here (and only these).**

1. The **admissibility test**: three yes/no questions about *work*, *external force*, and *external torque*.
2. **Stage-by-stage law selection with rotation**: each stage gets its own verdict, and the winning ledger can change from one stage to the next.

**When this applies.** Use it whenever a scene mixes a sudden event (catch, hit, jump-on, stick) with a smooth motion (swing, slide, spin). It widens the choice you made in ch04.it07 ("forces or energy?") from two tools to three.

---

> [!question] Entry Prediction  
> A lump of clay (0.50 kg) flies horizontally at 5.0 m/s and sticks to the bottom end of a uniform rod (2.0 kg, 1.2 m long). The rod hangs at rest from a frictionless hinge at its top. Treat "clay + rod" as the system.
>
> A classmate says: *"Nothing from outside pushes sideways on this self-contained clay-and-rod system, so energy, momentum and angular momentum are all the same just before and just after the hit."*
>
> Which of the three, if any, is actually the same before and after? Commit to a guess, and say what the classmate might be forgetting.

> [!check]- Answer & Why  
> Only **angular momentum about the hinge** is unchanged.
>
> - **Energy fails.** The clay squashes and sticks, which turns motion energy into heat and deformation. Here $K$ falls from 6.25 J to about 2.68 J.
> - **Momentum fails.** The classmate forgot the hinge. It is *outside* the system and it pushes on the rod during the hit. Momentum goes from 2.5 kg·m/s before to about 3.21 kg·m/s after, so the hinge supplied the difference.
> - **Angular momentum survives** because the hinge's push has *zero lever arm about the hinge*, so it exerts no torque about that axis.
>
> "Self-contained-looking" is a feeling, not a test. The rest of this unit replaces the feeling with three explicit questions.

---

### Conceptual Why + Worked Example

#### Why there are three separate ledgers

Each ledger changes through exactly one channel:

| Ledger | What it tallies | Only channel that changes it | Admissibility question |
| --- | --- | --- | --- |
| Mechanical energy $K+U$ | motion energy + stored position energy | **work** by external forces, or conversion to heat | Does an external force do work on the system? Does sliding, squashing or sticking turn $K$ into heat? |
| Linear momentum $\vec p$ (checked axis by axis) | $m\vec v$ | **external force × time** (impulse) | Is the net external force along this axis zero, or is its impulse negligible? |
| Angular momentum $L$ (about a *chosen* axis) | $I\omega$ for a rigid body, or momentum × perpendicular distance for a particle | **external torque × time** | Is the net external torque about this axis zero, or negligible? |

The channels are independent. One force can be shut on one channel and wide open on another. The hinge in our scene is exactly that case:

- **Work channel:** shut, because the hinge's contact point does not move, so $W=0$.
- **Impulse channel:** open, because it pushes sideways for a few milliseconds with a large force.
- **Torque channel about the hinge:** shut, because lever arm = 0.

The diagram shows the geometry that matters. Angular momentum of the clay is momentum times *perpendicular distance*, which is the signed-area (2D cross product) idea from ch07.it03. A force applied *at the axis* encloses zero area, so it gives zero torque.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" role="img" aria-labelledby="svgt1" font-family="sans-serif" font-size="12">  
<title id="svgt1">(svg_diagram) Clay hitting a hinged rod: lever arms about the hinge for the clay's momentum, the hinge force and the rod's weight</title>  
<line x1="150" y1="24" x2="270" y2="24" stroke="currentColor" stroke-width="3" />  
<rect x="204" y="30" width="12" height="180" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
<circle cx="210" cy="30" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="210" r="9" fill="currentColor" fill-opacity="0.5" stroke="currentColor" />  
<line x1="75" y1="210" x2="190" y2="210" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="78" y="198">clay, v = 5.0 m/s</text>  
<line x1="120" y1="30" x2="120" y2="210" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="114" y1="30" x2="210" y2="30" stroke="currentColor" stroke-dasharray="2 3" stroke-opacity="0.6" />  
<text x="112" y="125" text-anchor="end">lever arm ℓ = 1.2 m</text>  
<text x="112" y="141" text-anchor="end">(clay's L = m·v·ℓ)</text>  
<line x1="216" y1="30" x2="290" y2="30" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="296" y="34">hinge force: arm 0, torque 0</text>  
<line x1="210" y1="110" x2="210" y2="165" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="228" y="150">weight Mg: line passes</text>  
<text x="228" y="166">through hinge, torque 0</text>  
</svg>

#### Worked example, step by step

**Scene.** Same as the prediction: clay $m=0.50$ kg at $v=5.0$ m/s hits the end of the hanging rod ($M=2.0$ kg, $\ell=1.2$ m) and sticks. Idealisations: clay is a point, the hinge is frictionless, the hit lasts a few milliseconds. The rod's inertia about the hinge is $I_{\text{rod}}=\tfrac13 M\ell^2=0.96\ \text{kg·m}^2$ (given; it comes from adding $mr^2$ over thin slices of the rod). **Find the largest angle the rod swings to.** Use $g=9.8$ m/s².

**Step 1: Cut the scene into stages by the clock.** The few-millisecond hit and the slow swing-up obey different physics, so they get separate verdicts.

```mermaid
flowchart LR
  A["Before: clay flying, rod at rest"] -->|"Stage 1: the hit (milliseconds), use L about hinge"| B["Just after: clay and rod rotate together with speed w"]
  B -->|"Stage 2: swing-up (slow), use K plus U"| C["Highest point: rotation momentarily stops"]
```

**Step 2: Run the admissibility test on Stage 1** (system = clay + rod; axis = through the hinge).

| Ledger | Test | Verdict |
| --- | --- | --- |
| $K+U$ | Sticking squashes the clay and makes heat. | ✗ not admissible |
| $p$ | The hinge is external and pushes for milliseconds with a large force. | ✗ not admissible |
| $L$ about hinge | The hinge force has arm 0. At the instant of the hit, the weights act along vertical lines through the hinge (arm 0). | ✓ admissible |

*Why choose the hinge as the axis?* The unknown hinge force can never be found from this data, and about the hinge it simply drops out.

**Step 3: Solve Stage 1.** Before the hit only the clay has $L$, and after the hit everything spins together.

$$
m v \ell = (I_{\text{rod}}+m\ell^2)\,\omega
$$

- Left side: $0.50\times5.0\times1.2=3.0\ \text{kg·m}^2/\text{s}$.
- Total inertia: $I=0.96+0.50\times1.2^2=0.96+0.72=1.68\ \text{kg·m}^2$.
- $\omega = 3.0/1.68 \approx 1.79$ rad/s. Units check: $\text{kg·m}^2/\text{s}\div\text{kg·m}^2=1/\text{s}$, and radians are unitless ratios.

**Step 4: Confirm the failed ledgers really fail.**

- Energy: $K_{\text{before}}=\tfrac12(0.50)(5.0)^2=6.25$ J. $K_{\text{after}}=\tfrac12(1.68)(1.786)^2\approx2.68$ J. About 57% went to heat and deformation.
- Momentum: after the hit the rod's centre moves at $\omega\ell/2$ and the clay at $\omega\ell$, so $p=\omega\,(M\ell/2+m\ell)=1.786\times1.8\approx3.21$ kg·m/s, versus 2.5 before. The hinge delivered about 0.71 kg·m/s *forward*. The hinge force is whatever the momentum bookkeeping demands, so it is not "just holding up the rod's weight" (the same family of error as "normal force = mg").
- No impetus hand-off: the clay does *not* pour its 5.0 m/s into the rod. It ends moving at $\omega\ell\approx2.14$ m/s. What was handed over is a share of $L$, not speed.

**Step 5: Run the test on Stage 2** (system = clay + rod + Earth, so gravity's energy is stored in $U$).

| Ledger | Test | Verdict |
| --- | --- | --- |
| $K+U$ | The hinge force does no work (its point does not move) and nothing slides or squashes. | ✓ admissible |
| $p$ | The hinge pushes for the whole swing, a long time. | ✗ |
| $L$ about hinge | As the rod tilts, the weights' lines of action no longer pass through the hinge, so gravity exerts a torque. | ✗ |

The verdicts have swapped. The ledger that won in Stage 1 fails in Stage 2, and the reverse.

**Step 6: Solve Stage 2.** All of the $K$ just after the hit turns into $U$. The rod's centre rises by $\tfrac{\ell}{2}(1-\cos\theta)$ and the clay by $\ell(1-\cos\theta)$.

$$
2.68 = \left(Mg\tfrac{\ell}{2}+mg\ell\right)(1-\cos\theta) = (11.76+5.88)(1-\cos\theta)=17.64\,(1-\cos\theta)
$$

So $1-\cos\theta\approx0.152$, giving $\cos\theta\approx0.848$ and $\theta\approx32^\circ$.

**Cost of the classmate's mistake.** Using energy through the hit would give $K=6.25$ J and $\theta\approx50^\circ$, about 18° too high. The error is silent because the algebra looks fine.

---

### Faded Example

**Scene.** A horizontal turntable (a disk) of mass $M=4.0$ kg and radius $R=0.50$ m spins freely on a frictionless vertical axle at $\omega_0=6.0$ rad/s. Its inertia about the axle is $I_{\text{disk}}=\tfrac12MR^2=0.50\ \text{kg·m}^2$ (given). A lump of putty ($m=1.0$ kg) is dropped from rest straight down onto the rim and sticks. Find the final spin rate and the energy lost.

**Stage list (done for you).** There is one stage: the putty lands and sticks. System = disk + putty; axis = the axle.

**Test for $L$ about the axle (done for you).** The axle's force passes through the axis (arm 0). Gravity and the contact force at landing are parallel to the axis, so they have no turning effect about it. The falling putty has no sideways motion around the axle, so it adds zero to $L$. ✓ admissible. Hence $I_{\text{disk}}\,\omega_0=(I_{\text{disk}}+mR^2)\,\omega_f$.

> [!question]  
> Fill in the missing steps:  
> (a) Give the verdicts for **$p$** and **$K$** in this stage, each with a one-line reason.  
> (b) Compute $\omega_f$.  
> (c) Compute the kinetic energy before and after, and the fraction lost.

> [!check]- Answer & Why  
> (a) **$p$ ✗:** the axle is external and pushes on the disk, and the disk's centre does not move at all, so the axle's force must be cancelling things. Momentum "before" (putty falling) and "after" (nothing moving sideways) differ vertically too, because the support absorbs the putty's downward momentum. **$K$ ✗:** the putty lands and slips against the spinning rim until it sticks, so friction turns motion energy into heat.
>
> (b) $I_f=0.50+1.0\times0.50^2=0.75\ \text{kg·m}^2$. Then $L=I_{\text{disk}}\omega_0=0.50\times6.0=3.0\ \text{kg·m}^2/\text{s}$, so $\omega_f=3.0/0.75=4.0$ rad/s.
>
> (c) $K_i=\tfrac12(0.50)(6.0)^2=9.0$ J and $K_f=\tfrac12(0.75)(4.0)^2=6.0$ J. A third (3.0 J) is lost.
>
> *Why this works:* more mass far from the axle raises $I$, and since $L$ is fixed, $\omega$ must drop. The energy must drop too ($K=L^2/2I$ with fixed $L$), so a "sticking" event always costs energy, and a spin law alone tells you by how much.

---

### Boundary Conditions & Failure Modes

A law that is admissible for one system or axis can fail for another. Check these before trusting a verdict.

| Situation | What breaks | Fix |
| --- | --- | --- |
| **Wrong axis.** Take $L$ about the rod's *centre* in the worked example. | The hinge force now has a lever arm, so it exerts a torque. $L$ is not conserved about that axis. | Choose the axis through the unknown force's point of application. |
| **Wrong system.** Remove the hinge (the same rod floating on ice). | The external horizontal force vanishes, so $p$ *becomes* admissible, and $L$ is conserved about any fixed axis. $K$ is still not conserved. | Re-run the three questions whenever the boundary or supports change. |
| **Not-short event.** A slow, squishy hit, or a hit with the rod far from vertical. | Gravity's torque × time is no longer negligible compared with $L$. | Only treat "short" events as torque-free if the other torques really are small. |
| **Real hinge friction.** | Stage 2 loses mechanical energy to heat. | Include thermal energy ($f_k\times$ sliding distance) or drop the energy shortcut. |
| **"Total energy is always conserved."** | True *if heat is counted*, but the heat amount is unknown, so the tally is useless for solving. | Use the $K+U$ ledger only when no dissipation occurs, and state that you are doing so. |

**A boundary that comes from the problem statement.** Sometimes admissibility is *declared* by the scene's wording. A "perfectly elastic" bounce makes the $K$ ledger admissible for the collision, whereas "sticks" makes it inadmissible. Read the verbs.

**What the test cannot do.** Passing the test means a ledger *may* be used, not that it will be enough to solve the problem. Count unknowns against admissible equations.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem 1 (unassisted).** A block ($m=0.50$ kg, treat as a point) is released from rest at the top of a smooth curved ramp, 0.80 m above its bottom. At the bottom it slides horizontally into the **midpoint** of a uniform rod ($M=2.0$ kg, $\ell=1.2$ m, $I_{\text{rod}}=0.96\ \text{kg·m}^2$ about its top hinge) hanging at rest from a frictionless hinge, and sticks there. Use $g=9.8$ m/s².
>
> (a) For each of the **three** stages (ramp, hit, swing-up), name the admissible ledger(s), the system and the axis, and give a one-line reason for each rejected ledger.  
> (b) Find the largest swing angle of the rod.

> [!check]- Answer & Why  
> **Stage 1, ramp.** $K+U$ ✓: gravity is conservative, the normal force is perpendicular to the motion so it does no work, and nothing rubs. ($p$ fails because the ramp pushes sideways.) $mgh=\tfrac12mv^2$ gives $v=\sqrt{2(9.8)(0.80)}\approx3.96$ m/s.
>
> **Stage 2, the hit.** $L$ about the hinge ✓ (hinge force has arm 0; the weights act through the hinge at that instant). $K$ ✗ (sticking makes heat). $p$ ✗ (the hinge pushes).
>
> - The block's perpendicular distance is the *midpoint* distance, $d=0.60$ m, not $\ell$.
> - $L=mvd=0.50\times3.96\times0.60\approx1.19$ kg·m²/s.
> - $I=0.96+0.50\times0.60^2=1.14$ kg·m².
> - $\omega=1.19/1.14\approx1.04$ rad/s, so $K_{\text{after}}=\tfrac12(1.14)(1.04)^2\approx0.62$ J, compared with 3.92 J going in (84% lost).
>
> **Stage 3, swing-up.** $K+U$ ✓ (the hinge does no work). $L$ ✗ (gravity torque appears once the rod tilts), $p$ ✗.
>
> $$
> 0.62=\left(Mg\tfrac{\ell}{2}+mg\,d\right)(1-\cos\theta)=(11.76+2.94)(1-\cos\theta)=14.7(1-\cos\theta)
> $$
>
> So $\cos\theta\approx0.958$ and $\theta\approx16.7^\circ$.
>
> *Common traps:* using $\ell$ instead of $d$ in $L$ or in the height gain of the block, or carrying the ramp's 3.92 J through the hit.

> [!question]  
> **Problem 2 (transfer).** Same hanging rod as in the worked example, but now a *hard steel ball* ($m=0.50$ kg, $v=5.0$ m/s) hits its bottom end and **bounces back elastically** instead of sticking.
>
> (a) Which of the three ledgers are admissible for the collision, and which fact in the wording decides each one?  
> (b) Write the equations and find the ball's velocity just after (signed, with forward as positive) and the rod's $\omega$.

> [!check]- Answer & Why  
> (a) **$L$ about the hinge ✓** (same reasoning as before). **$K$ ✓** because the problem says *elastic*: nothing is turned to heat. **$p$ ✗** because the hinge still pushes. Two admissible ledgers match the two unknowns (ball's velocity $u$ after, and $\omega$).
>
> (b)
>
> - $L$: $m v\ell=m u\ell+I_{\text{rod}}\omega$, so $3.0=0.60\,u+0.96\,\omega$, i.e. $\omega=0.625\,(5-u)$.
> - $K$: $\tfrac12 m(v^2-u^2)=\tfrac12 I_{\text{rod}}\omega^2$, i.e. $0.25\,(25-u^2)=0.48\,\omega^2$.
> - Substituting $\omega$ and cancelling the common factor $(5-u)$ gives $0.5\,(5+u)=0.375\,(5-u)$, so $u\approx-0.71$ m/s.
> - Then $\omega=0.625\times5.71\approx3.57$ rad/s. Check: the rod's end moves at $\omega\ell\approx4.29$ m/s and the ball at $-0.71$ m/s, so they separate at $4.29-(-0.71)=5.0$ m/s, the same as the approach speed (relative-velocity reversal).
>
> *Why it matters:* the ball does **not** rebound at 5.0 m/s, because the rod can absorb momentum and angular momentum through the hinge. The same rod gives a different set of admissible ledgers when the contact is sticky versus elastic.

---

### Retention Anchors

**Decision triggers (ask before any algebra)**

- Write the stage list first, one stage per change in what is happening (sudden vs slow).
- For each stage, ask the three questions: *external work? external force (impulse)? external torque about my axis?*
- For the axis, pick the point where an unknown external force acts. Its torque drops out.
- Match admissible equations to unknowns, and if there are too few, re-read the wording (elastic? sticks?).

**Invariants to keep in mind**

- $K$, $p$ and $L$ are separate ledgers with separate channels: work, impulse, angular impulse.
- A force with zero work can still have a large impulse (the hinge).
- A force with a large impulse can still have zero torque about a well-chosen axis (the hinge about the hinge).
- Sticking, squashing and sliding always cost mechanical energy, but not necessarily $p$ or $L$.

**Error traps**

- ✗ "Self-contained-looking, so everything is conserved." Replace this with the three questions.
- ✗ Carrying $K$ through a sticky collision. Check the verb.
- ✗ Using $p$ when a hinge, pivot or axle is external.
- ✗ Measuring the lever arm to the object's centre instead of the *perpendicular* distance to its line of motion.
- ✗ Treating the hinge force as "just $Mg$" (the same family as "normal force = $mg$"). It is set by the bookkeeping demand.
- ✗ Thinking the clay "hands over its speed" (impetus). What transfers is a share of $L$.
