## Chapter 5 Synthesis: Linear Momentum, Collisions and Centre of Mass

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Force acting over time: impulse J = F x t"] --> B["Impulse-momentum: J = change in p"]
    B --> C["Longer contact time means smaller average force"]
    B --> D["Choose a system: internal vs external forces"]
    E["Third law: equal and opposite forces on different bodies"] --> F["Internal impulses cancel in the sum"]
    D --> F
    F --> G["No external impulse on an axis: total p conserved on that axis"]
    G --> H["1D events: collisions and explosions"]
    G --> I["2D events: one conservation equation per axis"]
    H --> J{"What extra fact is given?"}
    J -->|"Sticks together"| K["One common final velocity. KE is lost"]
    J -->|"Elastic"| L["Add relative-velocity reversal. KE kept"]
    J -->|"Bursts from rest"| M["Momenta cancel. KE is gained"]
    I --> N["Signed components, then speed and angle"]
    F --> O["Centre of mass: M a_cm = external force only"]
    O --> P["Internal bursts do not move the centre of mass"]
    K --> Q["Handoff velocity V"]
    Q --> R["Energy stage: swing, slide, rise or compress"]
    G -. "fails when a wall, ramp or string pushes" .-> S["Momentum not conserved across that stage"]
    S --> R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Typical failure mode |
| --- | --- | --- | --- |
| **A:** Impulse–momentum ($J=\Delta p$) vs **B:** Conservation of total momentum | A: you track *one* body and a net force acts on it (wall, bat, airbag). | B: you track a *system* of bodies and only internal forces act during the event. | Applying conservation to a single ball that a wall is pushing on. |
| **A:** Momentum vs **B:** Kinetic energy | A: you need a signed vector that adds up over a system, or you are working with impulse. | B: you need the energy "budget", or a stage with only gravity or springs doing work. | Treating them as the same thing (equal $p=4$ can mean $K=8$ J or $2$ J). |
| **A:** Perfectly inelastic collision vs **B:** Elastic collision | A: "stick," "embed" or "move off together", giving one final velocity. | B: "bounce with no energy loss", so you add $u_1-u_2=v_2-v_1$. | Conserving KE in a collision that sticks. |
| **A:** Collision vs **B:** Explosion | A: objects start moving and meet (KE falls or stays the same). | B: objects start together, often at rest, and burst apart (KE rises). | Forgetting that the total momentum of a burst from rest is $0$, so the pieces' momenta cancel. |
| **A:** 1D (one equation) vs **B:** 2D (one equation per axis) | A: all motion is along one line. | B: directions differ. Split into $x$ and $y$ and check each axis separately. | Adding magnitudes (head-on equal cars sum to zero, not double). |
| **A:** Momentum stage vs **B:** Energy stage (chained problems) | A: the "sticks / embeds / catches" moment. | B: the "swings / slides / rises / compresses" moment with only gravity or springs doing work. | Using the bullet's $\tfrac12 mv^2$ for the swing, or conserving momentum through the swing. |
| **A:** Motion of each part vs **B:** Motion of the centre of mass | A: you need where a particular piece goes. | B: you need the "average" motion of the whole system (only external forces matter). | Expecting an internal burst to change the centre's path. |

### Interleaved Practice Set

> [!question] Problem 1: The Bouncing Ball  
> A 0.5 kg ball hits a wall moving at 6 m/s (toward the wall is positive) and bounces back at 4 m/s. Contact lasts 0.02 s.  
> (a) Find the impulse on the ball and the average force.  
> (b) Would the ball receive more or less impulse if it had stuck to the wall instead of bouncing?  
> (c) Is the ball's momentum conserved? Is its kinetic energy?
>
> > [!check]- Answer & Why  
> > (a) $\Delta p = (0.5)(-4) - (0.5)(6) = -2 - 3 = -5$ N·s. So $J=-5$ N·s, and $F_{avg} = J/\Delta t = -5/0.02 = -250$ N. The force is 250 N directed *away* from the wall. It is an *average*, not the peak.  
> > (b) Less. If the ball sticks, $\Delta p = 0 - 3 = -3$ N·s. Reversing direction needs a bigger $|\Delta p|$ than just stopping.  
> > (c) The ball's momentum is not conserved, because the wall is an outside force and the ball alone is not a suitable system. Kinetic energy also drops, from $\tfrac12(0.5)(36)=9$ J to $\tfrac12(0.5)(16)=4$ J, so the bounce is inelastic.

> [!question] Problem 2: Carts, Then a Ramp  
> A 2 kg cart moving at 3 m/s hits a 1 kg cart at rest on a frictionless track. They stick together and then roll up a frictionless ramp.  
> (a) Find their speed just after the collision.  
> (b) How much kinetic energy is lost?  
> (c) How high up the ramp do they go? (Use $g=9.8$ m/s².)  
> (d) What is the centre-of-mass velocity *before* the collision?
>
> > [!check]- Answer & Why  
> > (a) The collision is a momentum stage: $2(3)+1(0) = 3V$, so $V = 2$ m/s.  
> > (b) Before: $\tfrac12(2)(9)=9$ J. After: $\tfrac12(3)(4)=6$ J. So 3 J is lost. This matches the surviving fraction $\frac{m}{m+M}=\frac{2}{3}$ of 9 J.  
> > (c) The climb is an energy stage, using the handoff velocity $V=2$ m/s and the *combined* mass: $h = V^2/2g = 4/19.6 \approx 0.20$ m. The mass cancels, but the $V$ must come from the collision, not from the 3 m/s.  
> > (d) $v_{cm} = P/M = 6/3 = 2$ m/s. The centre of mass already moves at the speed the stuck carts will have, because the collision (internal forces only) cannot change it.

> [!question] Problem 3: Cars at an Intersection  
> A 1000 kg car heading east at 10 m/s collides with a 500 kg car heading north at 20 m/s on a flat road. The cars lock together. Ignore friction during the crash.  
> (a) Find the speed and direction of the wreck just after the crash.  
> (b) A student gets $\frac{10{,}000 + 10{,}000}{1500} \approx 13.3$ m/s. What is wrong?  
> (c) Is kinetic energy conserved?
>
> > [!check]- Answer & Why  
> > (a) Conserve momentum on each axis. East: $1000(10) = 1500\,v_x$, so $v_x = 6.67$ m/s. North: $500(20) = 1500\,v_y$, so $v_y = 6.67$ m/s. Speed $=\sqrt{6.67^2+6.67^2} \approx 9.4$ m/s, at $\tan^{-1}(6.67/6.67)=45^\circ$ north of east.  
> > (b) The student added the two momentum *magnitudes* as if both were along one line. Momenta in different directions combine by components, and the resulting speed is smaller.  
> > (c) No. Before: $\tfrac12(1000)(100)+\tfrac12(500)(400)=150{,}000$ J. After: $\tfrac12(1500)(88.9)\approx 66{,}700$ J. The cars locked together, so this is a perfectly inelastic collision.

> [!question] Problem 4: The Firework  
> A 4 kg firework is at the top of its flight, moving horizontally east at 5 m/s. It bursts into a 1 kg piece and a 3 kg piece. The 1 kg piece flies west at 5 m/s.  
> (a) Find the velocity of the 3 kg piece.  
> (b) Where is the centre of mass of the two pieces while both are still in the air?  
> (c) What changed in the kinetic energy, and where did that energy come from?  
> (d) When does the centre-of-mass prediction stop working?
>
> > [!check]- Answer & Why  
> > (a) Explosion with an outside force (gravity) that is negligible over a very brief burst, so horizontally $4(5) = 1(-5) + 3v$. That gives $v = 25/3 \approx 8.3$ m/s east.  
> > (b) It stays on the original parabola, because the only external force is gravity, so $\vec a_{cm}=\vec g$. Check: $(1(-5)+3(8.33))/4 = 5$ m/s east, unchanged by the burst.  
> > (c) KE rises from $\tfrac12(4)(25)=50$ J to $\tfrac12(1)(25)+\tfrac12(3)(69.4)\approx 116.7$ J. A burst *adds* kinetic energy, which comes from the firework's stored chemical energy, not from momentum.  
> > (d) It stops working once a piece touches the ground (an outside force), or if air drag becomes important.

### Novel Transfer Challenge

> [!question] The Spring Carts and the Ramp  
> On a frictionless horizontal track, a 1 kg cart **A** and a 3 kg cart **B** sit at rest, pressed against a compressed spring that stores 24 J. The spring is released. **A** shoots left, **B** shoots right.  
> (a) Find the speeds of A and B just after release.  
> (b) A slides up a frictionless ramp on the left. How high does it rise? (Use $g=9.8$ m/s².) Then it slides back down and heads right.  
> (c) Was the total momentum of A + B conserved during the ramp stage? Explain.  
> (d) A, now moving right at its original speed, catches B (still moving right) and sticks to it. Find their final speed and the kinetic energy lost in this last collision.
>
> > [!check]- Answer & Why  
> > (a) This is an explosion from rest, so the momenta cancel: $1\,v_A = 3\,v_B$, so $v_A = 3v_B$. Energy gives $\tfrac12(1)v_A^2 + \tfrac12(3)v_B^2 = 24$. Substituting, $4.5v_B^2 + 1.5v_B^2 = 6v_B^2 = 24$, so $v_B = 2$ m/s and $v_A = 6$ m/s.  
> > (b) The ramp is an energy stage (frictionless, only gravity does work): $h = v_A^2/2g = 36/19.6 \approx 1.84$ m.  
> > (c) No. The ramp is an outside object pushing on A. Total momentum started at $0$, but afterwards A has $+6$ and B has $+6$ (kg·m/s, rightward), so the total is $+12$. The ramp's external impulse supplied the change. Momentum is only conserved where no outside force acts, and that was true for the spring burst and will be true for the final collision, but not during the ramp.  
> > (d) The final collision is a momentum stage: $1(6) + 3(2) = 4V$, so $V = 3$ m/s. Kinetic energy before: $\tfrac12(1)(36)+\tfrac12(3)(4) = 24$ J (the same 24 J the spring stored, since the ramp conserves energy). After: $\tfrac12(4)(9)=18$ J. So $6$ J is lost to the sticking collision.
> >
> > The chapter's moves appear in order: explosion (momentum plus energy), energy-only stage, an outside force breaking momentum conservation, then a perfectly inelastic collision.

**Next Steps:** Re-do Problem 4 using only centre-of-mass reasoning, then move on to the rotational-motion chapter, where "where the force acts" starts to matter.
