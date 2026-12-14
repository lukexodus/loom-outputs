## Static and Kinetic Friction

### Advance Organizer

**Where you are.** Chapter 3 builds force models for common situations. In *Inclines and Tilted Axes* you aligned the axes with a surface and split weight into $mg\sin\theta$ along the slope and $mg\cos\theta$ into it. The only force the surface supplied was the normal force $N$, which pushes perpendicular to the surface.

**The problem this unit solves.** A real surface also pushes *along* itself. That push is **friction**: a contact force, parallel to the surface, exerted by the surface on the object. Its size is not one fixed number. A box you barely push and a box you shove hard feel different friction. We need a rule that tells us:

1. how big friction is when nothing slides,
2. how big it is when something slides,
3. how to find out which case you are in.

**Two terms, defined now.**

- **Relative sliding:** the two touching surfaces slip past each other at the contact.
- **$\mu$ ("mu", the coefficient of friction):** a pure number, the ratio of a friction force to the normal force. Newtons divided by newtons leaves no unit, which passes the dimensional check. There are two versions, $\mu_s$ (static, for sticking) and $\mu_k$ (kinetic, for sliding).

> [!question] Entry Prediction  
> A 20 kg box rests on a level floor. Between box and floor, $\mu_s = 0.50$. You push horizontally with 40 N and the box does not move. How large is the friction force on the box: **0 N, 40 N, or 98 N**? (Here 98 N is $\mu_s N$, with $N = mg = 196$ N.) Commit to one and a reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **40 N**, pointing opposite to your push. The box is not accelerating, so $\Sigma F_x = 0$ (Newton's second law with $a=0$). The only horizontal forces are your 40 N push and friction, so friction must cancel the push exactly. 98 N is the *most* the floor could supply, not what it *does* supply. Pushing with 0 N would give 0 N of friction, and pushing with 70 N would give 70 N.

### Concrete-to-Abstract Model

**Concrete case.** Take the same 20 kg box ($\mu_s = 0.50$, $\mu_k = 0.40$, $g = 9.8$ m/s²) and ramp the horizontal push $P$ up slowly from zero. Vertically, $N - mg = 0$, so $N = 196$ N.

| Push $P$ (N) | Box moves? | Friction $f$ (N) | How we know |
| --- | --- | --- | --- |
| 0 | no | 0 | nothing to oppose |
| 40 | no | 40 | $a=0$ forces $f = P$ |
| 80 | no | 80 | $a=0$ forces $f = P$ |
| 98 | about to slip | 98 | the most the floor can supply |
| 120 | yes | 78.4 | sliding: $\mu_k N = 0.40 \times 196$ |

**Structural picture.** Plot the same data: push on the horizontal axis, friction on the vertical axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="520" height="320" role="img" font-family="sans-serif" font-size="12">  
 <title>(svg_diagram) Friction force versus applied push for a box starting at rest</title>  
 <desc>Friction rises along a straight line equal to the push until it reaches mu_s N = 98 N, then drops to a constant mu_k N = 78.4 N once sliding begins.</desc>  
 <line x1="60" y1="250" x2="480" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="250" x2="60" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <text x="270" y="285" text-anchor="middle" fill="currentColor">applied push P (N)</text>  
 <text x="18" y="135" text-anchor="middle" fill="currentColor" transform="rotate(-90 18 135)">friction f (N)</text>  
 <line x1="60" y1="250" x2="305" y2="73.6" stroke="currentColor" stroke-width="2.5" />  
 <line x1="305" y1="73.6" x2="305" y2="108.9" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <line x1="305" y1="108.9" x2="460" y2="108.9" stroke="currentColor" stroke-width="2.5" />  
 <line x1="60" y1="73.6" x2="305" y2="73.6" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
 <circle cx="305" cy="73.6" r="4" fill="currentColor" />  
 <text x="70" y="66" fill="currentColor">max static = μs·N = 98 N</text>  
 <text x="318" y="102" fill="currentColor">sliding: μk·N = 78.4 N (constant)</text>  
 <text x="120" y="190" fill="currentColor" transform="rotate(-35 120 190)">sticking: f = P</text>  
 <text x="305" y="268" text-anchor="middle" fill="currentColor">98</text>  
</svg>

The graph assumes you start at rest and ramp the push upward. The sloped part is **static friction adjusting** to cancel whatever you apply. The flat part is **kinetic friction** with a fixed size.

**Invariant (the model in two lines).**

- **Static friction (no relative sliding):** $|f_s| \le \mu_s N$. The value is whatever $\Sigma F = ma$ demands, up to that cap.
- **Kinetic friction (relative sliding):** $f_k = \mu_k N$, directed opposite to the relative sliding. Usually $\mu_k < \mu_s$, which is why the graph drops.

$N$ is always **solved** from the perpendicular equation $\Sigma F_\perp = ma_\perp$ (as in *Weight, Normal Force, and Scale Readings*). It is never assumed to equal $mg$.

### Worked -> Faded Practice + Misconception Repair

**The procedure: assume stick, then test.**

```mermaid
flowchart TD
  A["Draw free-body diagram; solve N from the perpendicular equation"] --> B["ASSUME sticking: a = 0 along the surface"]
  B --> C["Solve the friction required, f_needed, from the parallel equation"]
  C --> D{"f_needed <= mu_s * N ?"}
  D -- "yes" --> E["Assumption holds: f = f_needed, a = 0"]
  D -- "no" --> F["Assumption contradicted: it slides"]
  F --> G["Replace f by mu_k * N, opposing the sliding"]
  G --> H["Solve a from the parallel equation: sum F = m a"]
```

**Worked example.** The 20 kg box from above ($\mu_s=0.50$, $\mu_k=0.40$). Find friction and acceleration for $P = 80$ N, then $P = 120$ N.

1. **Solve $N$.** Vertically $a_y = 0$, so $N = mg = 196$ N. Friction's rule needs $N$, so this comes first.
2. **Compute the cap.** $f_{max} = \mu_s N = 0.50 \times 196 = 98$ N.
3. **$P = 80$ N, assume sticking.** With $a_x = 0$, $P - f = 0$, so $f_{needed} = 80$ N, pointing opposite the push.
4. **Test it.** $80 \le 98$, so the assumption is consistent. The box stays put with $f = 80$ N and $a = 0$.
5. **$P = 120$ N, assume sticking.** The same step gives $f_{needed} = 120$ N.
6. **Test it.** $120 \le 98$ is false. The floor cannot supply 120 N, so the assumption is contradicted and the box slides.
7. **Switch to kinetic.** $f_k = 0.40 \times 196 = 78.4$ N, opposing the sliding.
8. **Solve for $a$.** $120 - 78.4 = 41.6 = 20a$, so $a = 2.08$ m/s² in the push direction.

*Why test at all?* Step 5's "120 N" is just what stickiness would need. The test checks whether the surfaces can actually provide it.

**Faded example.** A 5.0 kg block on a 35° incline, with $\mu_s = 0.60$ and $\mu_k = 0.45$. Axes: $x$ down the slope, $y$ perpendicular to it. Already done for you:

- $N = mg\cos\theta = 49\cos 35^\circ \approx 40.1$ N
- Weight component along the slope: $mg\sin\theta = 49\sin 35^\circ \approx 28.1$ N, pointing down the slope

> [!question] Faded Step  
> Finish it: (a) compute $f_{max}$; (b) assuming sticking, find $f_{needed}$ and its direction; (c) decide stick or slide; (d) if it slides, find $a$.
>
> > [!check]- Answer & Why  
> > (a) $f_{max} = 0.60 \times 40.1 \approx 24.1$ N.  
> > (b) Sticking means $a_x = 0$: $28.1 - f = 0$, so $f_{needed} \approx 28.1$ N, pointing **up** the slope.  
> > (c) $28.1 > 24.1$, so the assumption fails and the block **slides**.  
> > (d) $f_k = 0.45 \times 40.1 \approx 18.1$ N up the slope. Then $28.1 - 18.1 = 5.0\,a$ gives $a \approx 2.0$ m/s² down the slope.
> >
> > **Limit check:** sticking requires $mg\sin\theta \le \mu_s\, mg\cos\theta$. The mass cancels, leaving $\tan\theta \le \mu_s$. For $\mu_s = 0.60$ the critical angle is $\arctan 0.60 \approx 31^\circ$. So 35° must slide and 30° would stick, which agrees. Whether a block slips on a given surface does not depend on its mass.

**Misconception 1: "Static friction always equals $\mu_s N$."** The table refutes it. At $P=0$ the friction is 0, and at $P=80$ it is 80, not 98. $\mu_s N$ is a *ceiling* that the floor may supply, not a value it always supplies.

**Misconception 2: "Friction always opposes motion."**

> [!question] Misconception Probe  
> You walk forward on a level sidewalk without slipping. Your planted foot is momentarily at rest relative to the ground. In which direction does the sidewalk's friction push on your shoe: forward, backward, or zero? And what is the third-law partner of that force?
>
> > [!check]- Answer & Why  
> > **Forward.** Your foot pushes backward on the ground, trying to slip backward relative to it. Static friction resists that *attempted* sliding, so the ground pushes your shoe forward, and that forward push is the net horizontal force that accelerates you. The partner (equal, opposite, same type) is the friction force of your shoe on the ground, pointing backward. The correct rule is that friction opposes *relative sliding, or attempted sliding, between the two touching surfaces*. It does not oppose motion in general.

**Boundary conditions.** This model is an **empirical approximation**, a fitted rule rather than a derived law. It works well for dry, hard surfaces: wood, metal, rubber on pavement. It fails for fluids (no sticking threshold exists), for very soft or adhesive surfaces (tape, clean rubber on glass), and when $\mu$ changes with speed or surface condition.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> In your own words, explain why friction on a box at rest changes when you change your push, while friction on a box already sliding does not. Name what determines each.
>
> > [!check]- Answer & Why  
> > At rest, the box has $a = 0$, so the net force along the floor must be zero. Friction is whatever value cancels the other forces, so it changes when the push changes, up to the cap $\mu_s N$. Once sliding, nothing forces friction to cancel anything. Surfaces dragging over each other supply $\mu_k N$, which depends only on the normal force. The two cases are governed by different things: static friction by $\Sigma F = 0$ (limited by $\mu_s N$), kinetic friction by $\mu_k N$ directly.

> [!question] Exit Check 2: Novel Application  
> An 8.0 kg box sits on the flat bed of a truck ($\mu_s = 0.30$, $\mu_k = 0.25$). Relative to the ground, the truck accelerates forward at 2.0 m/s². (a) Does the box slide on the bed? What is the friction force's size and direction? (b) What is the largest truck acceleration for which the box does not slide?
>
> > [!check]- Answer & Why  
> > Use the ground frame (inertial). $N = mg = 78.4$ N, so $f_{max} = 0.30 \times 78.4 = 23.5$ N.  
> > (a) **Assume sticking:** the box must accelerate at 2.0 m/s² with the truck. Friction is the only horizontal force, so $f_{needed} = ma = 8.0 \times 2.0 = 16$ N, directed **forward**. $16 \le 23.5$, so the box does not slide.  
> > (b) Setting $f_{needed} = f_{max}$ gives $ma = \mu_s mg$, so $a_{max} = \mu_s g = 0.30 \times 9.8 \approx 2.9$ m/s². The mass cancels.  
> > The friction points in the direction the box is *moving*, so it is what accelerates the box, not what opposes it.

> [!question] Exit Check 3: Transfer (Normal Force Is Not Always $mg$)  
> A 10 kg crate rests on a level floor ($\mu_s = 0.50$, $\mu_k = 0.40$). You push it with a 60 N force aimed 30° **below** the horizontal. Does the crate move? Give the friction force.
>
> > [!check]- Answer & Why  
> > Vertically: $N = mg + P\sin 30^\circ = 98 + 30 = 128$ N, because your push has a downward component. Then $f_{max} = 0.50 \times 128 = 64$ N.  
> > Horizontally, assume sticking: $f_{needed} = P\cos 30^\circ \approx 52.0$ N. Since $52.0 \le 64$, the crate **does not move**, and friction is about 52.0 N, opposite the horizontal push.  
> > Had you used $N = mg = 98$ N, the cap would be 49 N and you would wrongly predict sliding. Always solve $N$ from the perpendicular equation.

### Retention Anchors

**Core primitives**

- Friction is a contact force *parallel* to the surface. $N$ is the *perpendicular* one.
- Static: $|f_s| \le \mu_s N$, and its value is set by $\Sigma F = ma$. Kinetic: $f_k = \mu_k N$ against the relative sliding.
- $\mu$ is a unitless ratio. Usually $\mu_k < \mu_s$.

**Causal edges**

- Perpendicular equation $\to$ $N$ $\to$ the friction cap and $f_k$.
- Assume $a=0$ $\to$ $f_{needed}$ $\to$ compare with $\mu_s N$ $\to$ stick or slide.
- Slide $\to$ replace $f$ by $\mu_k N$ $\to$ parallel $\Sigma F = ma$ gives $a$.
- Incline: $\tan\theta$ against $\mu_s$ decides sticking, and mass cancels.

**Boundary conditions**

- Empirical approximation, not a fundamental law.
- Fails for fluids and for very soft or adhesive surfaces.
- Friction opposes *relative (or attempted) sliding* of the surfaces, not motion in general. It can drive an object forward (walker, box on a truck bed).

**Next:** ch03.it03, *Tension and Connected Bodies*.
