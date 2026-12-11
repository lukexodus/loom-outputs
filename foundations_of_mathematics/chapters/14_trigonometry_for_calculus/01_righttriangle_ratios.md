## Right-Triangle Ratios

### Advance Organizer

**Where this fits.** This unit opens Chapter 14, where trigonometry becomes a toolkit for calculus. Before angles can describe anything that turns or repeats, we need the simplest case: a *right triangle* (a triangle with one 90° corner) and one of its other corners.

**The problem it solves.** Some lengths cannot be measured directly: the height of a tower, the length of a ramp's rise, the reach of a ladder. If you know one angle and one side, you can predict the other sides with a number that depends only on the angle.

**Two refreshers you will use:**

- *The Pythagorean theorem (ch10.it01):* in a right triangle with legs $a$ and $b$ and longest side $c$, we have $a^2 + b^2 = c^2$, and the converse also holds.
- *Similar triangles (ch05.it02):* triangles with the same angles have corresponding sides in equal ratios.

**Words to pre-train.** An *acute angle* is an angle smaller than 90°. In a right triangle, the two sides that meet at the right angle are the *legs*, and the side across from the right angle is the *hypotenuse* (always the longest side). Pick one acute angle and call it $\theta$ (the Greek letter "theta", just a name for an angle). The leg *across* from $\theta$ is the *opposite* side. The leg *touching* $\theta$ (other than the hypotenuse) is the *adjacent* side.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-labelledby="tri-title" style="max-width:100%;height:auto;color:inherit">  
 <title id="tri-title">Right triangle with the angle theta marked, and the hypotenuse, opposite and adjacent sides labeled (svg_diagram)</title>  
 <polygon points="40,200 280,200 280,50" fill="none" stroke="currentColor" stroke-width="2" />  
 <polyline points="260,200 260,180 280,180" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <path d="M 80 200 A 40 40 0 0 0 73.9 178.8" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="88" y="192" fill="currentColor" font-size="16">θ</text>  
 <text x="130" y="112" fill="currentColor" font-size="14" transform="rotate(-32 130 112)">hypotenuse</text>  
 <text x="290" y="130" fill="currentColor" font-size="14">opposite θ</text>  
 <text x="125" y="222" fill="currentColor" font-size="14">adjacent to θ</text>  
</svg>

The labels *opposite* and *adjacent* depend on which acute angle you stand at. The hypotenuse never changes.

> [!question] Entry Prediction  
> Two ramps have exactly the same tilt. Ramp A rises 3 m over a horizontal run of 4 m. Ramp B is the same shape built twice as large. Before reading on, predict: (1) what are Ramp B's rise and run? (2) Will "rise ÷ run" for Ramp B be larger than, smaller than, or equal to Ramp A's?
>
> > [!check]- Answer & Why  
> > Ramp B rises 6 m over a run of 8 m. Its rise ÷ run is $6/8 = 3/4$, the same as Ramp A's $3/4$. Doubling both numbers multiplies the top and bottom of the fraction by the same factor, and reducing by a common factor returns $3/4$. The lengths changed, but the ratio did not. The rest of this unit explains why that always happens and uses it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three ramps, one tilt

Each ramp is a right triangle. Its hypotenuse is the sloping surface. The hypotenuse follows from the Pythagorean theorem, e.g. $\sqrt{3^2+4^2}=5$.

#### Representational: a table

| Ramp | Rise (opposite) | Run (adjacent) | Slope (hypotenuse) | rise ÷ slope | run ÷ slope | rise ÷ run |
| --- | --- | --- | --- | --- | --- | --- |
| A | 3 | 4 | 5 | 0.6 | 0.8 | 0.75 |
| B (×2) | 6 | 8 | 10 | 0.6 | 0.8 | 0.75 |
| C (×0.5) | 1.5 | 2 | 2.5 | 0.6 | 0.8 | 0.75 |

Every row of the last three columns is identical. The sides vary, but each ratio is locked to the tilt.

#### Abstract: naming the three ratios

Take any right triangle and an acute angle $\theta$. Define:

$$
\sin\theta = \frac{\text{opposite}}{\text{hypotenuse}}, \qquad \cos\theta = \frac{\text{adjacent}}{\text{hypotenuse}}, \qquad \tan\theta = \frac{\text{opposite}}{\text{adjacent}}
$$

These are read **sine**, **cosine** and **tangent** of theta. Each one is a function in the sense you already know: one angle in, exactly one number out. The notation $\sin\theta$ means "the sine function applied to $\theta$". It is not "sin times $\theta$".

A scientific calculator in **degree mode** gives these values. (Assumption for this unit: the angle is measured in degrees, and values are rounded to four places.)

| $\theta$ | $\sin\theta$ | $\cos\theta$ | $\tan\theta$ |
| --- | --- | --- | --- |
| 20° | 0.3420 | 0.9397 | 0.3640 |
| 40° | 0.6428 | 0.7660 | 0.8391 |
| 70° | 0.9397 | 0.3420 | 2.7475 |

### First-Principles Mechanism & Misconceptions

#### Why the triangle's size does not matter

```mermaid
flowchart LR
  A["Right triangle with acute angle θ"] --> B["Angle sum 180°: the other acute angle is 90° − θ"]
  B --> C["Every right triangle with this θ has the same three angles"]
  C --> D["Similar triangles: corresponding sides in equal ratios"]
  D --> E["opposite/hypotenuse, adjacent/hypotenuse, opposite/adjacent are the same for all of them"]
  E --> F["Each ratio depends only on θ: sin θ, cos θ, tan θ"]
```

The angles of a triangle add to 180°. A right angle uses 90°, so the other two acute angles add to 90°. If one is $\theta$, the other must be $90° - \theta$. So any two right triangles containing $\theta$ have all three angles equal, which makes them similar, and similar triangles have equal ratios of corresponding sides.

#### Using the ratios to predict a side

If $\sin\theta = \dfrac{\text{opp}}{\text{hyp}}$, multiplying both sides by the hypotenuse (which is nonzero) gives $\text{opp} = \text{hyp}\cdot\sin\theta$. The other two work the same way: $\text{adj} = \text{hyp}\cdot\cos\theta$ and $\text{opp} = \text{adj}\cdot\tan\theta$.

#### Boundary conditions

- **Right triangles only.** The similarity argument uses a shared right angle.
- **Acute $\theta$ only (for now).** Strictly between 0° and 90°, both legs are positive, so $\tan\theta$ never divides by zero.
- **$\sin\theta$ and $\cos\theta$ lie strictly between 0 and 1.** A leg is shorter than the hypotenuse, since $c^2 = a^2 + b^2 > a^2$. But $\tan\theta$ can be any positive number.

#### Worked Example 1: the ladder

A 5 m ladder leans against a wall and makes a 70° angle with the ground. How high up the wall does it reach, and how far is its foot from the wall?

1. *Draw and label.* The ladder is the hypotenuse (5 m). The height is *opposite* the 70° angle at the ground. The foot-to-wall distance is *adjacent*.
2. *Height is opposite and the ladder is the hypotenuse, so use sine:* $\sin 70° = \dfrac{h}{5}$. This is the ratio that links exactly the known side and the wanted side.
3. *Multiply both sides by 5:* $h = 5\sin 70° = 5(0.9397) \approx 4.70$ m.
4. *Distance is adjacent, so use cosine:* $d = 5\cos 70° = 5(0.3420) \approx 1.71$ m.
5. *Reasonableness check (Pythagorean theorem):* $4.70^2 + 1.71^2 \approx 22.09 + 2.92 = 25.0 = 5^2$. ✓

#### Worked Example 2: the shadow

When the sun makes a 40° angle with the ground, a flagpole's shadow is 12 m long. How tall is the pole?

1. *Label.* The shadow is *adjacent* to the 40° angle (12 m). The pole is *opposite*. No hypotenuse is involved.
2. *Opposite and adjacent are the two sides in play, so use tangent:* $\tan 40° = \dfrac{h}{12}$.
3. *Multiply both sides by 12:* $h = 12\tan 40° = 12(0.8391) \approx 10.07$ m.

#### Faded Example 1

A tree casts a 30 m shadow when the sun's angle is 25° above the ground.

> [!question]  
> Which ratio links the known side to the wanted side, and what is the tree's height? (Use $\tan 25° \approx 0.4663$.)
>
> > [!check]- Answer & Why  
> > The shadow (30 m) is adjacent and the height is opposite, so use tangent: $h = 30\tan 25° \approx 30(0.4663) \approx 13.99$, about 14.0 m. Tangent is the only ratio that involves exactly the opposite and adjacent sides and nothing else.

#### Faded Example 2

A 10 m support wire runs from the top of a pole to the ground and makes a 52° angle with the ground.

> [!question]  
> How far from the pole's base does the wire touch the ground? (Use $\cos 52° \approx 0.6157$ and $\sin 52° \approx 0.7880$.)
>
> > [!check]- Answer & Why  
> > The wire is the hypotenuse (10 m) and the wanted distance is adjacent to 52°, so use cosine: $d = 10\cos 52° \approx 6.16$ m. As a check, the pole height is $10\sin 52° \approx 7.88$ m, and $6.16^2 + 7.88^2 \approx 37.9 + 62.1 = 100 = 10^2$. ✓

#### Misconception 1: "Scaling a triangle changes its ratios"

> [!question]  
> **Predict.** Imagine you enlarge a triangle so every side is 3 times longer. Does $\sin\theta$ grow, shrink, or stay put?
>
> > [!check]- Answer & Why  
> > **Refute.** It stays put. The enlarged opposite is $3\cdot\text{opp}$ and the enlarged hypotenuse is $3\cdot\text{hyp}$, so $\dfrac{3\cdot\text{opp}}{3\cdot\text{hyp}} = \dfrac{\text{opp}}{\text{hyp}}$ (cancel the common factor). The table of ramps A, B and C already showed this.
> >
> > **Repair.** Scaling changes *lengths*. It never changes *angles* or *ratios of lengths*. That is exactly why $\sin\theta$ is a property of the angle, not of any particular triangle.

#### Misconception 2: "$\sin 2\theta = 2\sin\theta$"

> [!question]  
> **Predict.** Using the table, compare $\sin 40°$ with $2\sin 20°$. Then compare $\sin 80°$ (which is $0.9848$) with $2\sin 40°$. Do they match?
>
> > [!check]- Answer & Why  
> > **Refute.** $2\sin 20° = 0.6840$, but $\sin 40° = 0.6428$. They differ. Also $2\sin 40° = 1.2856$, which is greater than 1, yet $\sin 80°$ is only $0.9848$. A sine of an acute angle is a leg divided by the longer hypotenuse, so it can never reach 1. A doubled sine can, so the two expressions cannot be equal.
> >
> > **Repair.** $\sin 2\theta$ means "the sine function applied to the angle $2\theta$": double the *input*, then look up the output. $2\sin\theta$ means "double the output". Function notation does not let you pull a multiplier out of the input. The sine curve rises unevenly, so doubling the angle does not double the ratio.

### Contrasting Cases

|  | Case 1: 3-4-5 at the angle opposite 3 | Case 2: 5-12-13 at the angle opposite 5 | Case 3: 6-8-10 (the 3-4-5 doubled) | Non-example: 4-5-6 |
| --- | --- | --- | --- | --- |
| Right triangle? | $9+16=25$ ✓ | $25+144=169$ ✓ | $36+64=100$ ✓ | $16+25=41\ne 36$ ✗ |
| $\sin\theta$ | $3/5 = 0.6$ | $5/13 \approx 0.385$ | $6/10 = 0.6$ | undefined: no hypotenuse |
| $\cos\theta$ | $4/5 = 0.8$ | $12/13 \approx 0.923$ | $8/10 = 0.8$ | undefined |
| $\tan\theta$ | $3/4 = 0.75$ | $5/12 \approx 0.417$ | $6/8 = 0.75$ | undefined |

**What varies:** the side lengths and the angle (Case 1 versus Case 2). **What is invariant:** Cases 1 and 3 have different sizes but identical ratios, because they share the same angle.

**Swapping viewpoint.** In the 3-4-5 triangle, stand at the *other* acute angle instead. Now 4 is opposite and 3 is adjacent, so $\sin = 4/5$, $\cos = 3/5$ and $\tan = 4/3$. Sine and cosine trade values, because the two acute angles sum to 90° and each one's opposite side is the other's adjacent side. The side names changed, not the triangle.

**The non-example.** The sides 4, 5 and 6 fail the converse of the Pythagorean theorem, so there is no right angle and no hypotenuse. The longest side is not a hypotenuse, and "opposite ÷ hypotenuse" has no meaning here. The definitions rest on the right angle.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words, explain why $\sin 40°$ is the same number whether you measure it in a tiny drawing or a giant one.
>
> > [!check]- Answer & Why  
> > Any right triangle containing a 40° angle has a third angle of $180° - 90° - 40° = 50°$. All such triangles have the same three angles, so they are similar. Similar triangles have equal ratios of corresponding sides, so opposite ÷ hypotenuse is the same in every one. The ratio depends only on the angle.

> [!question] Discrimination  
> For each situation, name the ratio (sine, cosine or tangent) that connects the known and wanted sides, and say whether $\sin 2\theta = 2\sin\theta$ would help:  
> (a) You know the hypotenuse and want the side *opposite* $\theta$.  
> (b) You know the side *adjacent* to $\theta$ and want the side *opposite* it.  
> (c) You know the hypotenuse and want the side *adjacent* to $\theta$.
>
> > [!check]- Answer & Why  
> > (a) Sine, since it pairs opposite with hypotenuse. (b) Tangent, since it pairs opposite with adjacent. (c) Cosine, since it pairs adjacent with hypotenuse. In none of these does $\sin 2\theta = 2\sin\theta$ help, because it is false: doubling the angle does not double the ratio.

> [!question] Novel transfer  
> A straight 8 m ramp is inclined at 20° to the ground. (Use $\sin 20° \approx 0.3420$ and $\cos 20° \approx 0.9397$.) How high does it rise, and how far does it reach horizontally? Check your answers with the Pythagorean theorem.
>
> > [!check]- Answer & Why  
> > The ramp is the hypotenuse (8 m). Rise is opposite 20°: $8\sin 20° \approx 2.74$ m. Horizontal reach is adjacent: $8\cos 20° \approx 7.52$ m. Check: $2.74^2 + 7.52^2 \approx 7.51 + 56.55 = 64.06 \approx 64 = 8^2$ (the small gap comes from rounding). ✓

> [!question] Spiral link: similar triangles (ch05.it02)  
> A right triangle has hypotenuse 10 and a side of 6 opposite $\theta$. A similar triangle has hypotenuse 25. Find its side opposite $\theta$ two ways: with $\sin\theta$, and with the scale factor from similar triangles. Do the answers agree, and why?
>
> > [!check]- Answer & Why  
> > With sine: $\sin\theta = 6/10 = 0.6$, so the opposite side is $25(0.6) = 15$. With scaling: the scale factor is $25/10 = 2.5$, so the opposite side is $6(2.5) = 15$. They agree because $\sin\theta$ *is* the equal-ratio fact from similar triangles, given a name: $\dfrac{6}{10} = \dfrac{x}{25}$ and $x = 25\sin\theta$ are the same equation.

### Retention Anchors

- **Primitives.** In a right triangle with acute angle $\theta$: $\sin\theta = \dfrac{\text{opp}}{\text{hyp}}$, $\cos\theta = \dfrac{\text{adj}}{\text{hyp}}$, $\tan\theta = \dfrac{\text{opp}}{\text{adj}}$.
- **Causal edges.** Right angle + fixed $\theta$ → third angle fixed → triangles similar → side ratios equal → each ratio depends on $\theta$ alone.
- **Using them.** Pick the ratio containing the known side and the wanted side, then multiply to isolate the wanted side.
- **Boundaries.** Right triangles only. $\theta$ acute. $\sin$ and $\cos$ lie strictly between 0 and 1, and $\tan$ can be any positive number.
- **Refuted.** Scaling changes lengths, never ratios. $\sin 2\theta \ne 2\sin\theta$ (e.g. $\sin 40° = 0.6428$ but $2\sin 20° = 0.6840$).
