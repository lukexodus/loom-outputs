## Force as Interaction and the Law of Inertia

### Advance Organizer

**Where this fits.** Chapters 0 and 1 gave you the language of motion. Vectors are arrows with components, and velocity and acceleration are rates of change. That language only *describes* motion. This chapter asks **why** an object moves the way it does. This unit gives the first and simplest answer: what happens when nothing changes an object's motion.

**The problem it solves.** Everyday experience suggests that motion needs continuing effort: stop pushing a shopping cart and it stops. Taken at face value, that belief makes every later mechanics problem harder. This unit replaces it with a model you can check by counting arrows.

**Refreshers (one sentence each).**

- *Vectors as arrows (ch00.it06):* a vector has a length and a direction, and several vectors add tip to tail.
- *Velocity and acceleration (ch01.it02):* velocity is how fast position changes, and acceleration is how fast velocity changes, so "constant velocity" means acceleration is zero.

**Three ideas introduced here:** a *force* is a push or pull from a named agent, the *net force* is the vector sum of all forces on an object, and *Newton's first law* says what a zero net force does, and in which reference frames that holds.

> **Sourcing note.** Newton's first law (Law I in his *Principia*, 1687) and Galileo's earlier smooth-plane reasoning are standard textbook history. Every physical claim below is standard classical mechanics, so no `[Inference]` or `[Unverified]` labels are needed. Where a model is only an approximation, that is stated explicitly.

---

> [!question] Entry Prediction  
> A hockey puck sits on very smooth ice. A player taps it once, and it leaves the stick moving at $4\ \text{m/s}$. **After it has left the stick**, nobody touches it, and (to a good approximation) air resistance and ice friction are negligible. Which describes its motion best?  
> (A) It slows steadily because the "push from the stick" gets used up.  
> (B) It keeps moving at $4\ \text{m/s}$ in a straight line.  
> (C) It speeds up for a moment, then settles to $4\ \text{m/s}$.
>
> Commit to an answer and a one-sentence reason before reading on.
>
> > [!check]- Answer & Why  
> > **(B).** Once the stick loses contact, no agent pushes or pulls the puck sideways. With nothing acting along the ice, nothing changes its velocity. Option (A) is the *impetus* idea: it treats the push as a supply stored in the puck. Nothing is stored. Option (C) invents an agent that is not present. You will see below why (B) holds and how to check any similar claim.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a puck on ice)

Picture the puck gliding after the tap. **Ask who or what is touching or pulling on it.**

- **Earth** pulls it downward.
- **The ice** pushes it upward.
- Along the direction of travel, **nothing** is pushing or pulling. The stick has left, and we ignore air and friction.

Each item is a **force**: a push or pull exerted *on* the object *by* a specific other object, called the **agent**. "The puck's motion" is not an agent. A force always has a named agent, a direction and a strength.

We need a measuring scale for strength. For now, use a temporary unit, **fu** (force unit). The standard SI name for the unit arrives in a later unit, so do not worry about its definition yet.

#### Stage 2: Representational (force arrows)

Draw the puck as a dot (the point-particle model from chapter 1) and draw **one arrow per agent**, with arrow length proportional to strength.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 230" role="img" aria-labelledby="t1">  
 <title id="t1">Side view of a gliding puck: vertical force arrows cancel, no horizontal agent (svg_diagram)</title>  
 <line x1="20" y1="150" x2="540" y2="150" stroke="currentColor" stroke-width="2" />  
 <text x="440" y="175" font-size="13" fill="currentColor">ice (agent)</text>  
 <circle cx="200" cy="138" r="10" fill="currentColor" />  
 <text x="170" y="195" font-size="13" fill="currentColor">puck (point)</text>  
 <line x1="200" y1="125" x2="200" y2="55" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
 <text x="212" y="70" font-size="13" fill="currentColor">push by ice: 10 fu up</text>  
 <line x1="200" y1="150" x2="200" y2="220" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" transform="translate(0,0)" />  
 <text x="212" y="215" font-size="13" fill="currentColor">pull by Earth: 10 fu down</text>  
 <line x1="260" y1="138" x2="380" y2="138" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ah)" />  
 <text x="270" y="125" font-size="13" fill="currentColor">velocity 4 m/s (not a force)</text>  
</svg>

Two things to notice:

1. The dashed arrow is **velocity**, not a force. Forces and velocities are different kinds of vectors. Never draw velocity as a force arrow.
2. There is **no horizontal force arrow**, and that absence is the physical content of the diagram.

The **net force** is the vector sum of all force arrows on the object. Taking up as positive, the vertical sum is $+10 + (-10) = 0$ fu, and the horizontal sum is $0$ fu. So the **net force is zero**.

#### Stage 3: Abstract (the rule)

> **Newton's first law (law of inertia).** If the net force on an object is zero, its velocity does not change: it stays at rest or keeps moving in a straight line at constant speed.
>
> Equivalent statement (the contrapositive, which is useful for reading motion): **if an object's velocity is changing, some agent is exerting a nonzero net force on it.**

*How much* the velocity changes for a given net force is the subject of the next unit (ch02.it02). Here you only need the yes/no link: zero net force goes with constant velocity, and constant velocity tells you the net force is zero.

---

### Worked Example 1: Steady car on a straight, level road

A car cruises at a constant $25\ \text{m/s}$ eastward. Two horizontal agents act on it: the **road** pushes it forward through the tyres (the drive force), and the **air and tyres** resist its motion (a backward force). The drive force is $800$ fu. **Find the resistance force.**

1. **Set the reference frame.** The origin is the road, east is $+x$, and the clock runs forward.  
   *Why:* signs only mean something once a positive direction is fixed.
2. **List the agents, then write signed components.** Drive is $+800$ fu. Resistance is unknown, so call it $R$ (it points west, so it is negative).  
   *Why:* naming agents first prevents inventing forces such as "the car's motion."
3. **Read the motion.** Velocity is constant, so acceleration is zero (ch01.it02).  
   *Why:* this is the first law read backward: constant velocity means the net force is zero.
4. **Set the net force to zero.**

   $$
   800 + R = 0 \;\Rightarrow\; R = -800\ \text{fu}
   $$

   *Why:* one linear equation, rearranged for one unknown.
5. **Interpret.** The resistance is $800$ fu pointing west, equal in size and opposite to the drive.  
   *Why:* arrows that sum to zero must cancel, so the car cruises. It does not need an *unbalanced* forward force to keep moving.

**Sense-check.** If the driver pressed the accelerator harder, drive would exceed resistance, the net force would be nonzero, and the speed would change. That is what the contrapositive predicts.

---

### Worked Example 2: Two pushes and a third that cancels them (2D)

A puck glides across the ice in a straight line. Two sticks (agents) push on it at the same moment: stick A with $3$ fu east and stick B with $4$ fu north. A third push C is added so the puck **keeps gliding in a straight line at constant speed**. Find C.

1. **Write the known components** as $(x, y)$ with east and north positive: $A=(3,0)$ and $B=(0,4)$.
2. **Apply the first law.** Constant velocity means the net force is zero: $A + B + C = (0,0)$.
3. **Solve component by component.**

   $$
   C_x = -3,\qquad C_y = -4
   $$

   *Why:* a vector sum is zero only if each component sum is zero.
4. **Find its size** with the Pythagorean theorem: $|C| = \sqrt{3^2+4^2} = 5$ fu.
5. **Find its direction.** The angle is $\tan^{-1}(4/3)\approx 53.1^\circ$ **south of west**, because both components are negative.

The three arrows placed tip to tail should close into a loop, which is the geometric meaning of a zero sum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 240" role="img" aria-labelledby="t2">  
 <title id="t2">Tip-to-tail closed triangle: A (3 east), B (4 north), C (5 at 53.1 degrees south of west) sum to zero (svg_diagram)</title>  
 <line x1="60" y1="200" x2="180" y2="200" stroke="currentColor" stroke-width="3" marker-end="url(#ah2)" />  
 <text x="105" y="222" font-size="13" fill="currentColor">A = 3 fu east</text>  
 <line x1="180" y1="200" x2="180" y2="40" stroke="currentColor" stroke-width="3" marker-end="url(#ah2)" />  
 <text x="190" y="125" font-size="13" fill="currentColor">B = 4 fu north</text>  
 <line x1="180" y1="40" x2="60" y2="200" stroke="currentColor" stroke-width="3" marker-end="url(#ah2)" />  
 <text x="52" y="110" font-size="13" fill="currentColor">C = 5 fu</text>  
</svg>

The tip of C lands exactly on the tail of A. A closed loop means a zero net force.

---

### Faded Examples (you complete more each time)

> [!question] Faded 1: Crate at steady speed  
> A crate slides east at a constant $2\ \text{m/s}$ across a floor. A worker pushes it east with $120$ fu. The only other **horizontal** agent is the floor, which resists. Taking east as positive: (a) write the net-force equation, and (b) find the floor's force on the crate, including its sign.
>
> > [!check]- Answer & Why  
> > (a) $120 + F_{\text{floor}} = 0$ (constant velocity, so the net force is zero). (b) $F_{\text{floor}} = -120$ fu, meaning $120$ fu pointing west. *Why:* the worker's push does not "make the crate move." It exactly balances the floor's resistance, so the velocity does not change.

> [!question] Faded 2: Find the missing push  
> Two agents push a puck that glides at constant velocity: $P=(6,2)$ fu and $Q=(-2,-5)$ fu. A third agent $S$ also pushes. Find the components and size of $S$.  
> *Hint: set each component of the sum to zero.*
>
> > [!check]- Answer & Why  
> > $x$: $6-2+S_x=0 \Rightarrow S_x=-4$. $y$: $2-5+S_y=0 \Rightarrow S_y=+3$. So $S=(-4,3)$ fu and $|S|=\sqrt{16+9}=5$ fu. *Why:* the first law says constant velocity implies a zero sum, and a vector sum is zero only if both component sums are zero.

> [!question] Faded 3: Read the forces from the motion  
> A box on a flat table sits at rest. List the vertical agents and their directions, and state the relation between their strengths **using only the first law**. Do not use any formula for "weight."
>
> > [!check]- Answer & Why  
> > Agents: Earth pulls down, and the table pushes up. The box is at rest, so its velocity (zero) is not changing, which means the net force is zero. Taking up as positive, $F_{\text{table}} + F_{\text{Earth}} = 0$, so the two strengths are equal. *Why:* the first law lets you deduce a force relation from the observed motion. No formula for the size of either force is needed or used.

---

### First-Principles Mechanism & Misconceptions

**Why zero net force means constant velocity.** A change in velocity is an acceleration (ch01.it02). A change needs a cause, and the only causes we recognise in mechanics are forces from agents. Take the agents away or let them cancel, and no cause for a change remains. This is a statement about nature, not a definition, and it was established by experiment and reasoning, notably Galileo's smooth-plane arguments and Newton's formulation.

#### Misconception 1: "Motion needs a force stored in the object" (impetus)

**Predict.** A puck is hit on rough ice, on smoother ice and on nearly frictionless ice. Does it travel farther, shorter or the same distance in each case?

**Refute.** Sliding distance **increases** as the surface gets smoother. Follow the trend to the limit: on ice with no resistance at all, the puck never slows, and the trend predicts it keeps its velocity indefinitely. If the "stored push" idea were right, the surface would not matter, but it matters a great deal. What stops a real puck is a **resisting agent** (friction and air), not the exhaustion of something inside it.

**Repair.** Replace "the puck has a push in it" with "the puck keeps its velocity unless an agent changes it." The tap from the stick was a force that **changed** the velocity during contact. Once contact ends, the force is gone but the velocity remains.

#### Misconception 2: "Constant velocity needs a net forward force"

**Predict.** A car cruises at steady speed. Is the forward drive force larger than, equal to, or smaller than the backward resistance?

**Refute.** Worked Example 1 gives $+800 + R = 0$, so the two are **equal and opposite**. If the drive force were *larger*, the sum would be nonzero and the speed would keep changing. That would contradict "steady speed."

**Repair.** Forces relate to **changes** in velocity, not to velocity itself. Steady motion does not mean "no forces." It means the forces **cancel**.

#### Boundary condition: inertial frames

The first law holds only in certain reference frames. An **inertial frame** is a frame in which an object with zero net force keeps a constant velocity. Any frame moving at constant velocity relative to an inertial frame is also inertial.

**Where it breaks.** Stand inside a bus that is braking hard and watch a ball on the smooth floor. Relative to the *bus*, the ball starts rolling forward, so its velocity changes, yet no agent pushes it. In the bus frame, the first law fails. The reason is that the **bus frame itself is accelerating**, so it is not inertial. Relative to the *road*, the ball keeps moving at its original velocity while the bus slows beneath it.

Earth's surface is an inertial frame only **approximately** (it rotates and orbits). For everyday-scale motions the error is tiny, and we treat the ground as inertial throughout this course.

```mermaid
flowchart TD
    A[Choose an object and an inertial frame] --> B[List every agent acting on it, one arrow each]
    B --> C[Add the arrows as vectors: net force]
    C --> D{Net force zero?}
    D -- Yes --> E[Velocity constant: at rest or straight line at steady speed]
    D -- No --> F[Velocity must be changing: how much is ch02.it02]
    F --> G[Check: is the frame accelerating? If so, relabel the frame]
```

---

### Contrasting Cases

| Case | Agents acting | Net force | Velocity behaviour | First-law reading |
| --- | --- | --- | --- | --- |
| **Gliding puck** (flat ice, negligible friction) | Earth (down), ice (up) | Zero | Constant, straight line | Fits |
| **Car cruising** at steady speed | Road (forward), air and tyres (backward), plus vertical pair | Zero | Constant | Fits: drive equals resistance |
| **Box at rest on a table** | Earth (down), table (up) | Zero | Zero (unchanging) | Fits: rest is constant velocity of zero |
| **Puck leaving a moving stick** (during contact) | Stick pushing, ice and Earth vertical pair | **Nonzero** | Velocity changing | Contrapositive: change implies a nonzero net force |
| **Ball in a braking bus (bus frame)** | None visible horizontally | Zero | Ball seems to speed up | **Non-example:** the frame is accelerating, so the law is not applicable there |

**What to extract.** The top three rows look different (moving versus resting, with and without applied forces), but all have zero net force. The fourth row shows the opposite case. The last row looks like a first-law violation, but it only shows that the bus frame is not inertial.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State Newton's first law, and explain in two or three sentences why a puck that has left the stick keeps moving without anything "pushing it forward."
>
> > [!check]- Answer & Why  
> > If the net force on an object is zero, its velocity does not change. After the stick leaves, no agent pushes or pulls the puck horizontally. The vertical pull of Earth and push of the ice cancel. With no net force there is no cause for the velocity to change, so it persists. The forward "push" was only needed to *change* the velocity during contact.

> [!question] 2. Discrimination  
> A cyclist is moving at a constant $6\ \text{m/s}$ on a flat straight road. A friend says, "There must be a net forward force, otherwise the bicycle would not be moving." Is this correct? Give your reasoning using force arrows.
>
> > [!check]- Answer & Why  
> > It is incorrect. Constant velocity means zero acceleration, so the net force is zero. The forward drive from the road (via the tyres) is balanced by backward resistance (air and tyres) of equal strength. Forces relate to velocity *changes*, not to velocity itself. If the net force were forward, the cyclist would be speeding up.

> [!question] 3. Novel transfer  
> A puck glides at constant velocity while three agents push it horizontally: $F_1 = (5,-1)$ fu, $F_2 = (-2,4)$ fu and $F_3$. (a) Find $F_3$. (b) Find its magnitude. (c) Why would your answer be meaningless if you measured the puck's motion from a frame sitting on an accelerating train?
>
> > [!check]- Answer & Why  
> > (a) $x$: $5-2+F_{3x}=0 \Rightarrow F_{3x}=-3$. $y$: $-1+4+F_{3y}=0 \Rightarrow F_{3y}=-3$. So $F_3=(-3,-3)$ fu. (b) $|F_3|=\sqrt{9+9}=3\sqrt{2}\approx 4.24$ fu. (c) The first law holds only in inertial frames. In the accelerating-train frame, the puck would appear to change velocity even though the net force is zero, so "velocity is constant" no longer corresponds to "net force is zero" there.

> [!question] 4. Spiral link (ch01.it05, projectiles; ch00.it06, vectors)  
> In the projectile unit you treated horizontal and vertical motion independently, with a **constant horizontal velocity** and a vertical acceleration of $g$. Use the first law to explain why the horizontal velocity of an ideal projectile (negligible air resistance) is constant. Then explain why the vertical velocity is not. Name the agent(s) involved.
>
> > [!check]- Answer & Why  
> > Horizontally, after launch the only agent acting on an ideal projectile is Earth, and its pull is vertical. The horizontal force components sum to zero, so by the first law the horizontal velocity stays constant, which explains why independent horizontal motion looked like "uniform motion" in ch01.it05. Vertically, Earth's pull is unbalanced (nothing pushes up on the flying object), so the net force is nonzero and the vertical velocity must change. That matches the downward acceleration you used. *How much* it changes, and why it equals $g$, comes from the next unit. The component-splitting you used in ch00.it06 is what lets you apply the first law separately in each direction.

---

### Retention Anchors

**Primitives**

- **Force:** a push or pull *on* an object *by* a named agent. It is a vector (strength and direction).
- **Net force:** the vector sum of every force arrow on the object, added component by component or tip to tail.
- **Newton's first law:** zero net force means constant velocity (rest is constant velocity of zero).
- **Inertial frame:** a frame in which the first law holds. Frames accelerating relative to one do not qualify.

**Causal edges**

- Agents present → force arrows → vector sum → net force.
- Net force zero → velocity unchanged. Velocity changing → net force nonzero (the contrapositive).
- Frame accelerating → apparent velocity changes with no agent → the first law fails in that frame.

**Refuted misconceptions**

- ❌ Motion needs a force stored in the object (impetus) → ✅ smoother ice means longer travel, and what stops real pucks is a resisting agent.
- ❌ Steady velocity needs a net forward force → ✅ at steady cruise, drive and resistance cancel and the sum is zero.

**Next:** ch02.it02, where *how much* the velocity changes for a given nonzero net force is worked out.
