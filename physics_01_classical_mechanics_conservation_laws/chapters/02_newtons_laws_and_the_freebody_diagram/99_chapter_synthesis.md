## Chapter 2 Synthesis: Newton's Laws and the Free-Body Diagram

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Choose one system: draw a loop"] --> B["List agents: what touches it, plus gravity"]
    B --> C["Free-body diagram: outside forces ON the system"]
    W["Gravity: W = mg, downward"] --> C
    I["One interaction between two bodies"] --> P["Third law: equal and opposite forces on two different bodies"]
    P -->|"keep only the force on your system"| C
    C --> S["Net force: add components on each axis"]
    R["Inertial frame"] -.->|"required for"| L
    S --> L["Second law: sum of F = m a"]
    L -->|"net force is zero"| Z["First law: velocity stays constant"]
    L -->|"net force is nonzero"| V["Velocity changes: speed, direction or both"]
    L -->|"acceleration known"| N["Solve for an unknown force such as N"]
    N -->|"third law"| Q["Scale reading = size of N"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode and quick test |
| --- | --- | --- | --- |
| **A:** Third-law pair **B:** Balanced forces | relating the two sides of *one interaction* | adding the forces on *one body* with zero acceleration | Calling weight and normal force a pair. **Test:** swap agent and target. The partner of "Earth pulls book" is "book pulls Earth." |
| **A:** First law **B:** Second law with $a \neq 0$ | velocity is constant, so $\Sigma F = 0$ | speed or direction is changing, so $\Sigma F = ma$ | Adding a forward force just because something moves. **Test:** is the velocity *changing*? |
| **A:** Velocity **B:** Acceleration | describing which way and how fast the object moves | finding the direction of the net force | Pointing the net force along the motion. **Test:** a slowing object has acceleration opposite its velocity. |
| **A:** Mass $m$ (kg) **B:** Weight $W$ (N) | asking how hard it is to change the velocity | asking how hard Earth pulls | Putting kilograms on a force arrow. **Test:** multiply by $g$ to get newtons. |
| **A:** Weight $W = mg$ **B:** Normal force $N$ | you need gravity's pull | you need a surface's push, solved from $\Sigma F = ma$ | Assuming $N = mg$. **Test:** check for vertical acceleration or extra vertical forces. |
| **A:** Force arrow **B:** $m\vec a$ | a named agent pushes or pulls | writing the result of all the forces | Drawing "$ma$" as an extra force. **Test:** "by what, on what?" |

### Interleaved Practice Set

Use $g = 9.8\ \text{m/s}^2$. Sketch a free-body diagram before calculating.

> [!question] Problem 1: The drone  
> A 2.0 kg drone is moving **upward** at 4.0 m/s. The air pushes it upward with a steady 15 N. Ignore any other air forces.  
> (a) Find its acceleration.  
> (b) Find its velocity 1.0 s later.  
> (c) A classmate says, "It's going up, so the upward force must be bigger." What is wrong?

> [!check]- Answer & Why  
> **(a)** The forces on the drone are 15 N up (by the air) and $W = (2.0)(9.8) = 19.6$ N down (by Earth). Taking up as positive:
>
> $$
> a_y = \frac{15 - 19.6}{2.0} = -2.3\ \text{m/s}^2
> $$
>
> The acceleration is 2.3 m/s² **downward**.
>
> **(b)** $v_y = 4.0 + (-2.3)(1.0) = 1.7$ m/s, still **upward**.
>
> **(c)** The net force sets the direction of the *change* in velocity. The drone is rising and slowing, so the net force points down.

> [!question] Problem 2: The skaters  
> Marco (75 kg) and Rina (50 kg) stand at rest on nearly frictionless ice. Marco pushes Rina with a steady 150 N for 0.40 s. Rina does not actively push.  
> (a) Find each skater's acceleration during the push.  
> (b) Find each skater's speed just after it.  
> (c) Describe their motion once they separate.

> [!check]- Answer & Why  
> **(a)** Rina pushes back on Marco with 150 N, whether or not she means to, because one interaction gives two forces. Vertical forces cancel on each skater.
>
> $$
> a_R = \frac{150}{50} = 3.0\ \text{m/s}^2 \qquad a_M = \frac{150}{75} = 2.0\ \text{m/s}^2
> $$
>
> The accelerations point in opposite directions.
>
> **(b)** Rina: $(3.0)(0.40) = 1.2$ m/s. Marco: $(2.0)(0.40) = 0.80$ m/s.
>
> **(c)** Each glides at constant velocity, since the net force on each is now zero. No "leftover push" travels with them.

> [!question] Problem 3: The crate and toolbox  
> A 5.0 kg toolbox rides on top of a 20 kg crate. Ana pushes the crate horizontally with 60 N, and both move at a steady 1.5 m/s across a level floor.  
> (a) How large is the friction from the floor on the crate?  
> (b) How large is the floor's normal force on the crate?  
> (c) What horizontal force acts on the toolbox?  
> (d) What is the third-law partner of the toolbox's weight?

> [!check]- Answer & Why  
> Loop the crate and toolbox together for (a) and (b). The forces between them are then internal and stay off the diagram.
>
> **(a)** The velocity is constant, so $\Sigma F_x = 60 - f = 0$, giving $f = 60$ N, directed backward.
>
> **(b)** $\Sigma F_y = N - (25)(9.8) = 0$, giving $N = 245$ N upward.
>
> **(c)** **None.** Loop only the toolbox. Its velocity is constant, and no other horizontal force could cancel a friction force from the crate. It needs no forward force to keep moving.
>
> **(d)** The toolbox pulls **Earth** upward with 49 N. The crate's upward push on the toolbox is also 49 N, but it is not the partner. It acts on the same body and is a different type of force.

> [!question] Problem 4: The lift  
> A 60 kg student stands on a scale calibrated in newtons. The lift is moving **upward** and **slowing** at 2.0 m/s².  
> (a) What does the scale read?  
> (b) What force does the student exert on the scale?  
> (c) Name a different motion that gives the same reading.

> [!check]- Answer & Why  
> **(a)** Slowing while moving up means $a_y = -2.0$ m/s².
>
> $$
> N = m(g + a_y) = 60(9.8 - 2.0) = 468\ \text{N}
> $$
>
> **(b)** 468 N **downward**, by the third law. The student's weight is still $(60)(9.8) = 588$ N.
>
> **(c)** Moving **downward** and **speeding up** at 2.0 m/s². The acceleration is the same, so the reading is the same. The direction of motion does not set $N$.

### Novel Transfer Challenge

> [!question] The floating magnet  
> A wooden stand with a vertical rod (mass 0.10 kg) sits on a scale calibrated in newtons. A 0.30 kg ring magnet rests on the stand's base. A 0.20 kg ring magnet is threaded on the rod above it and **floats** at rest, repelled by the lower one. The rod is frictionless, and the repulsion grows stronger as the magnets get closer.
>
> (a) A classmate says, "The top magnet touches nothing underneath, so the scale reads only 0.40 kg worth of weight." Find the actual reading.  
> (b) Find the magnetic force on the top magnet, and the force of the base on the bottom magnet.  
> (c) The whole setup is in a lift accelerating upward at 2.0 m/s². After the top magnet settles, what does the scale read, and is the gap larger, smaller or unchanged?

> [!check]- Answer & Why  
> **(a)** Loop the stand and both magnets. The magnetic forces are internal, so only gravity and the scale's push remain:
>
> $$
> N = (0.10 + 0.30 + 0.20)(9.8) = 5.88\ \text{N}
> $$
>
> The classmate is wrong. The top magnet pushes down on the bottom magnet **without touching it**, and that load passes through the base to the scale.
>
> **(b)** Top magnet, at rest: the magnetic force up equals its weight, $(0.20)(9.8) = 1.96$ N.
>
> Bottom magnet: its forces are its weight (2.94 N down), the magnetic push from the top magnet (1.96 N down, the third-law partner) and the base's push $N_b$ (up).
>
> $$
> N_b = 2.94 + 1.96 = 4.90\ \text{N upward}
> $$
>
> **(c)** For the whole system:
>
> $$
> N = (0.60)(9.8 + 2.0) = 7.08\ \text{N}
> $$
>
> For the top magnet alone:
>
> $$
> F_{\text{mag}} = (0.20)(11.8) = 2.36\ \text{N}
> $$
>
> A larger repulsion requires the magnets to be closer, so the gap is **smaller**.
>
> **The synthesis:** choose a large loop to hide forces you don't need, and a small loop to reveal the one you want. Non-contact forces obey the same three laws as contact forces.
