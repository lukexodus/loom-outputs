## Third Law: Pairs Act on Different Bodies

### Advance Organizer

You already know two things:

- **A force is a push or pull by a named agent.** The *agent* does the pushing or pulling, and the *target* receives it.
- **Refresher on the Second Law:** the net force on one body sets that body's acceleration, $\Sigma\vec F = m\vec a$.

This raises a question. When the agent pushes the target, what happens to the agent?

The Third Law answers it. It lets you trace every force to a two-body interaction and stops you adding forces that belong to different bodies. The next unit uses both skills to draw free-body diagrams.

> [!question] Entry Prediction  
> A 10 000 kg truck moving at 25 m/s hits a 0.0001 kg insect hovering over the road.
>
> 1. During contact, which force is larger: the truck's on the insect, the insect's on the truck, or neither?
> 2. Which one's velocity changes more?
>
> Write down both answers, with one reason each, before opening the box.

> [!check]- Answer & Why
>
> 1. **Neither.** The two forces have the same size at every instant of contact.
> 2. **The insect's velocity changes enormously more**, because the same size of force acts on a far smaller mass.
>
> If you chose "the truck's force is larger", you probably used the visible damage as a measure of force. Damage depends on what the force does to that particular body. The experiment below separates the force from its effect.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: A concrete collision

A **force sensor** is a device that reports how hard something is pushing on its tip. Mount one on each of two carts, tips facing each other.

Cart A (2.0 kg) rolls rightward into cart B (0.5 kg), which is at rest. The track is level and smooth, so we ignore drag. Up and down forces on each cart balance, so only the horizontal push between the sensors changes its velocity.

These are idealised readings during the contact (1 ms = 0.001 s):

| Time (ms) | Size of push on A, leftward (N) | Size of push on B, rightward (N) |
| --- | --- | --- |
| 0 | 0 | 0 |
| 5 | 6 | 6 |
| 10 | 10 | 10 |
| 15 | 6 | 6 |
| 20 | 0 | 0 |

The two pushes start together, peak together and stop together. If B rolls into a resting A instead, or both carts are moving, the two readings still match each other at every instant. The shared value may be different, but it is shared.

**Try it:** hook two spring scales (such as luggage scales) together and pull. Both show the same reading, within the accuracy of the scales, even if only one person is actively pulling.

#### Stage 2: The picture at the peak

Take rightward as positive. At 10 ms:

$$
a_A = \frac{-10\ \text{N}}{2.0\ \text{kg}} = -5\ \text{m/s}^2 \qquad a_B = \frac{+10\ \text{N}}{0.5\ \text{kg}} = +20\ \text{m/s}^2
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<title>(svg_diagram) Colliding carts: equal and opposite forces, unequal accelerations</title>  
<rect x="170" y="55" width="150" height="75" fill="none" stroke="currentColor" />  
<rect x="320" y="55" width="80" height="75" fill="none" stroke="currentColor" />  
<text x="245" y="115">A: 2.0 kg</text>  
<text x="360" y="115">B: 0.5 kg</text>  
<line x1="318" y1="80" x2="218" y2="80" stroke="currentColor" stroke-width="3" marker-end="url(#tl-head)" />  
<line x1="322" y1="80" x2="422" y2="80" stroke="currentColor" stroke-width="3" marker-end="url(#tl-head)" />  
<text x="210" y="40">force by B on A: 10 N</text>  
<text x="440" y="40">force by A on B: 10 N</text>  
<line x1="245" y1="155" x2="205" y2="155" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#tl-head)" />  
<line x1="360" y1="155" x2="520" y2="155" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#tl-head)" />  
<text x="220" y="185">acceleration of A: 5 m/s²</text>  
<text x="450" y="185">acceleration of B: 20 m/s²</text>  
</svg>

*(svg_diagram) Solid arrows are forces and have equal length. Dashed arrows are accelerations, and B's is four times as long.*

#### Stage 3: The abstract rule

An **interaction** is one event of pushing or pulling *between two bodies*. Each interaction supplies two forces, called an **interaction pair** (or third-law pair):

$$
\vec F_{A\text{ on }B} = -\,\vec F_{B\text{ on }A}
$$

The minus sign means "same size, opposite direction". A pair always has these features:

| Feature | Meaning |
| --- | --- |
| Equal size | The same number of newtons at each instant |
| Opposite direction | The arrows point opposite ways |
| Same type | Both contact pushes, both gravity pulls, or both magnetic forces |
| Same instant | Neither force comes first |
| Different bodies | One acts on B, the other acts on A |

**The swap test:** to find a force's partner, write it as "[type] force by X on Y". Then swap X and Y and keep the type. The partner is "[type] force by Y on X".

#### Worked Example: the truck and the insect

Suppose the contact lasts 0.002 s and the force is a steady 1.25 N (illustrative values). The truck moves rightward, which we call positive.

**Step 1. Name the force, agent and target.** It is a contact push by the truck on the insect, +1.25 N.  
*Why:* you cannot swap names you have not written down.

**Step 2. Swap.** The partner is the contact push by the insect on the truck, −1.25 N.  
*Why:* one contact produces both forces.

**Step 3. Apply the Second Law to each body separately.**

$$
a_\text{insect} = \frac{+1.25}{0.0001} = +12\,500\ \text{m/s}^2 \qquad a_\text{truck} = \frac{-1.25}{10\,000} = -0.000125\ \text{m/s}^2
$$

*Why:* each body responds only to forces on itself, using its own mass. For the truck, this is the *extra* acceleration caused by the insect, on top of whatever its other forces are doing.

**Step 4. Find each velocity change**, using $\Delta v = a\,\Delta t$.

- Insect: $12\,500 \times 0.002 = +25\ \text{m/s}$. It now moves with the truck.
- Truck: $-0.000125 \times 0.002 = -0.00000025\ \text{m/s}$. This is far too small to notice.

**Conclusion:** the forces are equal. The truck has $10^8$ times the mass, so its acceleration is $10^8$ times smaller.

#### Faded Example: two skaters

Two skaters stand at rest on smooth ice. A (60 kg) is on the left and B (40 kg) is on the right. A pushes B rightward with 120 N for 0.50 s. B does not move their arms. Take rightward as positive.

Given: the contact force by A on B is +120 N.

> [!question] Fill the gaps
>
> 1. The partner force is by ____ on ____, with value ____ N.
> 2. $a_A =$ ____ and $a_B =$ ____.
> 3. After 0.50 s, $v_A =$ ____ and $v_B =$ ____.

> [!check]- Answer & Why
>
> 1. By **B on A**, **−120 N**. B needs no muscle action for this: A's hands press on B, and in that same contact B presses back on A's hands.
> 2. $a_A = -120/60 = -2.0\ \text{m/s}^2$ and $a_B = +120/40 = +3.0\ \text{m/s}^2$. Each uses its own force and its own mass.
> 3. $v_A = -1.0\ \text{m/s}$ and $v_B = +1.5\ \text{m/s}$. Both move, in opposite directions. The person who "did the pushing" rolls backward.

### First-Principles Mechanism & Misconceptions

#### Why forces come in pairs

"A pushes B" and "B pushes A" describe **one contact seen from its two sides**. When your hand presses a wall, the surfaces squash each other slightly. Your fingertip flattens because the wall is pushing on it. You cannot press hard on the wall while the wall presses only weakly on you.

This picture helps, but the exact equality is a law of nature established by experiment. It does not follow from the First or Second Law.

#### Misconception 1: "The heavier or faster body pushes harder"

> [!question] Predict  
> Make cart A much heavier and much faster, then repeat the collision. Will A's sensor and B's sensor now read differently from each other?

> [!check]- Answer & Why  
> **Refute:** no. The two colliding sensors still read equal to each other. Changing mass or speed can change *how large the shared force is*, but cannot give one side a bigger share.
>
> **Repair:** separate two questions. "How big is the force?" has one answer for both bodies. "How much does each velocity change?" depends on each body's mass and on all the forces acting on it.

#### Misconception 2: "Earth's pull and the table's push on a book are a pair"

A book rests on a table. Earth pulls it down (this pull is what we call its *weight*). The table pushes it up (a surface's push at right angles to itself is called the **normal force**).

> [!question] Predict  
> Both forces measure 5 N. Now the table and book ride in a lift that is speeding up while moving upward. Must the two forces on the book still be equal?

> [!check]- Answer & Why  
> **Refute:** no. The book accelerates upward, so the net force on it points upward. The table's push must now exceed Earth's pull. A sensor might read 6 N while Earth's pull stays 5 N. A true pair can never become unequal.
>
> **Repair:** both forces act on the **same** body (the book) and have **different** types (contact and gravity). The table's push is not automatically equal to the weight.

Here are all four forces. "Constant velocity" includes being at rest.

| Force | Lift at constant velocity | Lift accelerating upward |
| --- | --- | --- |
| Gravity by Earth on book (down) | 5 N | 5 N |
| Gravity by book on Earth (up) | 5 N | 5 N |
| Contact by table on book (up) | 5 N | 6 N |
| Contact by book on table (down) | 5 N | 6 N |

Rows 1 and 2 form one pair. Rows 3 and 4 form another. Rows 1 and 3 matched only while the book had zero acceleration.

#### Pair versus balanced forces

```mermaid
flowchart LR
    E["Earth"] <-->|"one gravity interaction = pair 1"| B["Book"]
    B <-->|"one contact interaction = pair 2"| T["Table"]
```

A **pair** is the two ends of *one* link. **Balanced forces** are forces on *one* body that add to zero, and they may arrive along *different* links, as the two forces on the resting book do.

#### Boundaries: when the rule helps and where it stops

- **On one body's force sketch, a pair never cancels**, because only one member of the pair belongs there.
- **If you add the forces on both bodies together**, the pair between them does cancel. For the carts, $-10 + 10 = 0$. Each cart still feels its own 10 N and still accelerates.
- **No agent means no partner and no force.** The backward "force" you seem to feel in a car that is speeding up has no agent. It appears because you are judging from an accelerating (non-inertial) frame.
- **Limit of the simple law:** for electric charges moving very fast or changing motion quickly, influences take time to travel, and the instant equal-and-opposite form can fail. The everyday mechanics in this course is well inside the safe range.

### Contrasting Cases

|  | Case 1: contact | Case 2: at a distance | Non-example |
| --- | --- | --- | --- |
| Situation | Your hand pushes a wall | An apple is falling | A book rests on a table |
| First force | Contact by hand on wall | Gravity by Earth on apple | Gravity by Earth on book |
| Second force | Contact by wall on hand | Gravity by apple on Earth | Contact by table on book |
| Agent and target swapped? | Yes | Yes | **No** |
| Same type? | Yes | Yes | **No** |
| Verdict | Pair | Pair, even with no touching | Balanced forces, not a pair |

Case 2 shows that Earth is pulled by the apple just as hard as the apple is pulled by Earth. Earth's mass is so large that its acceleration is undetectably small.

**Why "same type" matters:** put the book directly on the ground, so that Earth is also the supporting surface. "Gravity by Earth on book" and "contact by book on Earth" have swapped names, but they are not partners. They even point the same way, both downward. The partner of the first is "**gravity** by book on Earth", which points up.

### Exit Check (Unassisted Production)

Answer each in writing before opening its key.

> [!question] 1. Mechanism recall  
> State the Third Law, including why its two forces cannot cancel on one body's force sketch.

> [!check]- Answer & Why  
> If A exerts a force on B, then B simultaneously exerts a force of equal size, opposite direction and same type on A. The forces cannot cancel on one body's sketch because they act on **different** bodies. A sketch of B includes only the force on B.

> [!question] 2. Discrimination  
> A hand presses down with 3 N on a book resting on a table. Earth pulls the book down with 5 N, and the table pushes it up with 8 N.  
> (a) Name the partner of each of these three forces.  
> (b) Are the 8 N and 5 N forces a pair?

> [!check]- Answer & Why  
> (a) Swap agent and target, and keep the type:
>
> - Hand on book (contact, 3 N down) pairs with **book on hand** (contact, 3 N up).
> - Earth on book (gravity, 5 N down) pairs with **book on Earth** (gravity, 5 N up).
> - Table on book (contact, 8 N up) pairs with **book on table** (contact, 8 N down).
>
> (b) **No.** Both act on the book. The three forces on the book are balanced: $+8 - 5 - 3 = 0$.

> [!question] 3. Novel transfer: in space  
> An 80 kg astronaut and a 400 kg satellite are at rest relative to each other. The astronaut pushes the satellite rightward with a steady 100 N for 0.50 s. Ignore all other forces. Find both velocities afterward.

> [!check]- Answer & Why  
> Take rightward as positive. The satellite receives +100 N, so the astronaut receives −100 N.
>
> - Satellite: $a = +100/400 = +0.25\ \text{m/s}^2$, so $v = +0.125\ \text{m/s}$.
> - Astronaut: $a = -100/80 = -1.25\ \text{m/s}^2$, so $v = -0.625\ \text{m/s}$.
>
> The astronaut has one fifth of the mass and gains five times the speed. The contact time is the same for both because it is one contact.

> [!question] 4. Novel transfer: the horse's complaint  
> A horse says: "If I pull the cart with 300 N, it pulls me back with 300 N. These cancel, so we can never speed up."  
> The 200 kg cart also has a total backward force of 200 N from the road and air. Find the cart's acceleration and identify the horse's error.

> [!check]- Answer & Why  
> Only forces **on the cart** count for the cart: $+300 - 200 = +100$ N, so $a = +0.5\ \text{m/s}^2$ forward.
>
> The error is adding a force on the cart to a force on the horse to decide how one of them moves. The horse can speed up too if the ground pushes its hooves forward by more than the cart pulls it back.

> [!question] 5. Spiral link: force as interaction, and inertia  
> A puck slides at constant velocity on perfectly smooth ice after leaving the stick. A student draws a forward "force of the hit" on it. Use the agent and partner ideas to judge this, then explain why the puck keeps moving.

> [!check]- Answer & Why  
> There is no such force now. The stick is no longer touching the puck, so no agent is pushing it forward and there is no partner force to name. The stick and puck exerted a pair of forces only **during** contact.
>
> The puck keeps moving because of inertia (First Law): with zero net force, its velocity stays constant. A hit changes velocity but does not leave a stored force inside the puck.

### Retention Anchors

**Lean primitives**

- One interaction gives two forces: $\vec F_{A\text{ on }B} = -\vec F_{B\text{ on }A}$.
- **Partner:** swap agent and target, keep the type.
- **Pair:** two bodies, one interaction.
- **Balanced forces:** one body, zero net force.

**Causal edges**

- One interaction → equal and opposite forces on two bodies.
- Force on a body, plus all other forces on it → its net force.
- Net force and mass → that body's acceleration.
- Equal forces and unequal masses (with no other unbalanced forces) → unequal accelerations.

**Refuted misconceptions**

- ~~The heavier or faster body pushes harder.~~ Both sides of an interaction feel the same size of force.
- ~~Weight and normal force are a pair.~~ They act on one body, differ in type and can be unequal.
- ~~Equal and opposite means nothing can move.~~ The paired forces act on different bodies.
