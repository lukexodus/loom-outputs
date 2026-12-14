## Triangles: Similarity, Pythagoras, Sine and Cosine

### Advance Organizer

**Where you are.** Chapter 0 builds the small toolkit that every mechanics problem later leans on. Units, rates, and graphs are done. This unit adds **triangles**, because slanted things (ramps, strings, ladders, slopes) show up everywhere in mechanics. To handle them we must turn one slanted length into two plain measurements: how far *across* and how far *up*.

**What you already have.** From *Algebra Moves* (ch00.it02): scaling a shape by a factor $k$ multiplies every length by $k$, a square root undoes a square, and two linked equations can be solved by substitution. All three get used below.

**The problem this unit solves.** You are told a ramp is 5.0 m long and tilted at 30°. How high does it climb, and how far along the ground does it reach? You will answer this by drawing a triangle and using one fixed ratio, not by recalling a formula.

**What you will be able to do afterwards:**

1. Explain why a small triangle can predict a big one.
2. Use the Pythagorean theorem to find a missing side.
3. Use sine, cosine, and tangent to go from (length, angle) to (rise, run), and the inverse buttons to go from (rise, run) to angle.
4. Check any answer against the 0° and 90° limits.

**Words to pre-train.** A *degree* (°) is a unit for tilt: 0° is flat and 90° is straight up. A *right angle* is a 90° corner, like a table corner. A *right triangle* has one right angle. A *ratio* is one quantity divided by another, such as $\dfrac{\text{rise}}{\text{length}}$.

---

> [!question] Entry Prediction  
> A tape measure shows that a 2.0 m ramp at some fixed tilt (30°) rises 1.0 m.
>
> (a) A 10.0 m ramp with the *same* 30° tilt rises how high?  
> (b) A 10.0 m ramp tilted at **60°** (twice the angle) rises how high?
>
> Commit to two numbers before opening the answer.
>
> > [!check]- Answer & Why  
> > (a) **5.0 m.** The 10 m ramp is the 2 m ramp scaled up by $k = 5$, and the same tilt means the same shape, so the rise scales by 5 too.
> >
> > (b) **About 8.7 m**, not 10 m. Doubling the angle does *not* double the rise. If it did, a 60° ramp would rise a full 10.0 m, which would make it a vertical wall (a 90° ramp). The rise grows with the angle but more slowly than in proportion. You will see exactly how by the end of this unit.

---

### Concrete-to-Abstract Model

#### 1. A grounded case: three ramps, one tilt

Take three ramps tilted at the same 30°. You measure the smallest one with a tape and then scale up. Each row has the same shape, only bigger.

| Ramp | Length $L$ | Rise | Run (distance along the ground) | Rise ÷ $L$ | Run ÷ $L$ |
| --- | --- | --- | --- | --- | --- |
| Small (measured) | 2.00 m | 1.00 m | 1.73 m | 0.500 | 0.865 |
| Medium ($k=2$) | 4.00 m | 2.00 m | 3.46 m | 0.500 | 0.865 |
| Large ($k=5$) | 10.00 m | 5.00 m | 8.65 m | 0.500 | 0.865 |

Every length in the triangle got multiplied by $k$, so *dividing one length by another cancels the $k$*. The ratio columns never change.

#### 2. The structure: similar triangles

Two triangles are **similar** when they have the same angles, so they are the same shape at different sizes. For similar triangles:

> **Invariant 1.** Corresponding sides are all scaled by the same $k$, so the **ratio of any two sides stays fixed**, depending only on the angles.

That is why a 2 m measurement can predict a 40 m cable. The tilt $\theta$ (the Greek letter *theta*, a standard name for an angle) fixes the shape, and the shape fixes the ratios.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 260" width="100%" role="img" aria-labelledby="t1 d1" font-family="sans-serif" font-size="13">  
 <title id="t1">Ramp triangle with a smaller similar triangle inside it (svg_diagram)</title>  
 <desc id="d1">A right triangle with the angle theta at the lower left. A dashed vertical line cuts out a smaller triangle with the same angle theta. Sides are labelled run, rise, and ramp length.</desc>  
 <polygon points="40,210 300,210 300,80" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="170" y1="210" x2="170" y2="145" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
 <path d="M288,210 L288,198 L300,198" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <path d="M80,210 A40,40 0 0 0 75.8,192.1" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="88" y="204" fill="currentColor">θ</text>  
 <text x="170" y="232" text-anchor="middle" fill="currentColor">run (next to θ)</text>  
 <text x="312" y="150" fill="currentColor">rise (across</text>  
 <text x="312" y="167" fill="currentColor">from θ)</text>  
 <text x="95" y="160" fill="currentColor" transform="rotate(-26.6 95 160)">ramp length (hypotenuse)</text>  
 <text x="176" y="188" fill="currentColor" font-size="12">smaller triangle,</text>  
 <text x="176" y="203" fill="currentColor" font-size="12">same θ</text>  
 <text x="270" y="195" fill="currentColor" font-size="12">90°</text>  
</svg>

*The dashed triangle is a scaled-down copy of the big one: same angle $\theta$, so every side ratio matches.*

#### 3. Naming the sides and the ratios

Stand at the angle $\theta$ and label the sides **from its point of view**:

- **Hypotenuse**: the longest side, opposite the right angle (the ramp length $L$).
- **Opposite**: the side across from $\theta$ (the rise).
- **Adjacent**: the side next to $\theta$ that is not the hypotenuse (the run).

Because ratios depend only on the angle, each one gets a name:

$$
\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}},\qquad \cos\theta=\frac{\text{adjacent}}{\text{hypotenuse}},\qquad \tan\theta=\frac{\text{opposite}}{\text{adjacent}}
$$

*Sine*, *cosine*, and *tangent* are just names for three fixed ratios. Note that $\tan\theta=\dfrac{\text{rise}}{\text{run}}$ is exactly the **slope** you already know. You never need to compute them by hand: a calculator has $\sin$, $\cos$, $\tan$ buttons. Make sure it is in **degree mode**, or every answer will be wrong.

Solving for a side is the "rearrange one linear equation" move you already have: $\text{rise}=L\sin\theta$ and $\text{run}=L\cos\theta$.

#### 4. Sanity limits and special angles

| $\theta$ | $\sin\theta$ | $\cos\theta$ | Ramp picture |
| --- | --- | --- | --- |
| 0° | 0 | 1 | flat: rise 0, run = whole length |
| 30° | 0.500 | 0.866 |  |
| 45° | 0.707 | 0.707 | rise = run |
| 60° | 0.866 | 0.500 |  |
| 90° | 1 | 0 | wall: rise = whole length, run 0 |

Any answer you compute must pass these checks: the rise can never exceed $L$, and it goes to 0 as the ramp flattens.

#### 5. The Pythagorean theorem

For a right triangle with legs $a$ and $b$ (the two sides touching the right angle) and hypotenuse $c$:

$$
a^2+b^2=c^2
$$

**Why it is true (no algebra, just area).** Draw a big square and place four copies of the triangle inside it.

- *Arrangement 1:* the four triangles sit in the corners and leave a tilted square with side $c$ in the middle. The leftover area is $c^2$.
- *Arrangement 2:* shuffle the same four triangles to two corners as pairs. The leftover area is now one square of side $a$ and one of side $b$, so $a^2+b^2$.

The big square and the four triangles are identical in both arrangements, so the leftovers must be equal: $c^2=a^2+b^2$. Check with a 3-4-5 triangle: $9+16=25$ ✓. To find a side, undo the square with a square root: $c=\sqrt{a^2+b^2}$.

**Units check:** length² = length² + length², so the dimensions match.

#### 6. Going backwards: inverse functions

If you know the sides and want the angle, use the **inverse** button: $\tan^{-1}$ (also written *arctan*), $\sin^{-1}$, $\cos^{-1}$. It undoes the ratio the way a square root undoes a square: $\tan\theta=0.5 \;\Rightarrow\; \theta=\tan^{-1}(0.5)\approx 26.6^\circ$.

```mermaid
flowchart LR
  A["Same angles<br/>(similar triangles)"] --> B["Side ratios fixed<br/>(independent of size)"]
  B --> C["Name the ratios:<br/>sin, cos, tan"]
  C --> D["(L, angle) → rise, run"]
  C --> E["(sides) → angle<br/>via inverse"]
  F["Right angle present"] --> G["a² + b² = c²<br/>checks any answer"]
  D --> G
```

**Boundary condition.** The ratio definitions above apply directly **only to right triangles**, since "opposite", "adjacent", and "hypotenuse" all need a right angle to exist. A triangle without one must be cut into right triangles first.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 5.0 m ramp at 30°

**Goal:** find the rise and run of a 5.0 m ramp tilted at 30°.

1. **Draw and label.** Sketch a right triangle with the right angle at the ground below the top of the ramp. Mark $\theta=30^\circ$ at the bottom of the ramp and $L=5.0$ m as the slanted side. *Why:* a labelled picture turns a word problem into a geometry problem and prevents mixing up which side is which.
2. **Label from $\theta$'s point of view.** Rise is opposite $\theta$, run is adjacent, and $L$ is the hypotenuse. *Why:* the ratio names only make sense relative to the chosen angle.
3. **Pick the ratio that links known and wanted.** Known: hypotenuse. Wanted: opposite. The ratio with opposite and hypotenuse is **sine**. So $\sin\theta=\dfrac{\text{rise}}{L}$, and rearranging gives

   $$
   \text{rise}=L\sin\theta=5.0\ \text{m}\times 0.500=2.5\ \text{m}.
   $$
4. **Same for the run.** Adjacent over hypotenuse is **cosine**:

   $$
   \text{run}=L\cos\theta=5.0\ \text{m}\times 0.866=4.3\ \text{m}.
   $$
5. **Check three ways.**
   - *Pythagoras:* $2.5^2+4.33^2=6.25+18.75=25.0=5.0^2$ ✓
   - *Units:* meters × pure number = meters ✓
   - *Limits:* at 0° the formula gives rise $=0$ and run $=5.0$ (flat); at 90° it gives rise $=5.0$ and run $=0$ (wall). Both make physical sense ✓

#### Faded example A: from sides to angle

A ramp climbs 1.5 m while covering 4.0 m along the ground. Find its length and tilt.

> [!question] Faded Step A  
> (1) Which Pythagoras rearrangement gives the ramp length?  
> (2) Which ratio links rise and run, and what is the angle?
>
> > [!check]- Answer & Why  
> > (1) The ramp is the hypotenuse, so $L=\sqrt{1.5^2+4.0^2}=\sqrt{2.25+16}=\sqrt{18.25}\approx 4.3$ m.
> >
> > (2) Rise and run are opposite and adjacent, so use **tangent**: $\tan\theta=\dfrac{1.5}{4.0}=0.375$, and the inverse gives $\theta=\tan^{-1}(0.375)\approx 20.6^\circ$.
> >
> > *Check:* $\sin\theta=\dfrac{1.5}{4.27}=0.351$, and $\sin 20.6^\circ\approx 0.352$ ✓. The angle is between 0° and 90°, so it is plausible for a gentle ramp.

#### Faded example B: Pythagoras with substitution (spiral to ch00.it02)

A 10.0 m ramp has $\dfrac{\text{rise}}{\text{run}}=0.75$. Find rise and run *without* sine or cosine.

> [!question] Faded Step B  
> Use the ratio to write rise in terms of run, substitute into $\text{rise}^2+\text{run}^2=10.0^2$, then solve.
>
> > [!check]- Answer & Why  
> > The ratio gives $\text{rise}=0.75\,\text{run}$. Substituting eliminates one unknown:
> >
> > $$
> > (0.75\,\text{run})^2+\text{run}^2=100\;\Rightarrow\;1.5625\,\text{run}^2=100\;\Rightarrow\;\text{run}^2=64.
> > $$
> >
> > Undo the square: **run $=8.0$ m**, then **rise $=0.75\times 8.0=6.0$ m**. Check: $36+64=100$ ✓. This is the 3-4-5 triangle scaled by 2, which has $\sin\theta=0.6$ and $\theta=\tan^{-1}(0.75)\approx 36.9^\circ$.

#### Misconception repair 1: "Cosine always gives the horizontal distance and sine the vertical"

**Refutation.** Sine and cosine are tied to the **angle you measured from**, not to "across" or "up". Cosine is *adjacent* over hypotenuse and sine is *opposite* over hypotenuse. If you measure the angle from the vertical instead of the horizontal, the sides that are "adjacent" and "opposite" swap, and so do the roles of sine and cosine.

> [!question] Check: ladder against a wall  
> A 6.0 m ladder leans so that it makes **30° with the wall** (angle measured from the vertical). How high up the wall does it reach, and how far is its foot from the wall?
>
> > [!check]- Answer & Why  
> > Relative to the 30° angle at the top, the side *along the wall* is **adjacent** (it touches the angle), so height $=6.0\cos30^\circ\approx 5.2$ m. The distance from the wall is **opposite**, so $6.0\sin30^\circ=3.0$ m. The usual pairing (cosine for horizontal, sine for vertical) would have given the opposite assignment and the wrong answer. Check: $5.2^2+3.0^2=27.0+9.0=36.0=6.0^2$ ✓.

#### Misconception repair 2: "Sine grows in proportion to the angle"

**Refutation.** If $\sin\theta\propto\theta$, then since $\sin30^\circ=0.500$, we would get $\sin60^\circ=1.00$ and a 10 m ramp at 60° would rise the full 10 m, i.e. be a vertical wall. In truth $\sin60^\circ=0.866$, and a 10 m ramp at 60° rises 8.66 m. Sine grows quickly at first and then flattens as it approaches 1 at 90°, because the rise can never exceed the ramp length. Use the calculator, not mental scaling, for angles.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A zip line cable is 40.0 m long and slopes down at 15° below the horizontal.
>
> (a) How far does the lower end drop, and how far apart are the two end posts along the ground?  
> (b) A shorter cable of the same tilt is 20.0 m long. Without recalculating the angles, what is the ratio $\dfrac{\text{drop}}{\text{length}}$ for it, and why?  
> (c) A hiking trail climbs 30 m while covering 200 m on the ground. What is its tilt angle?  
> (d) *Explain in one or two sentences:* why can the same angle button on your calculator serve a 2 m ramp and a 2 km mountain?
>
> > [!check]- Answer & Why  
> > (a) The drop is opposite the 15° angle and the cable is the hypotenuse, so drop $=40.0\sin15^\circ=40.0\times0.259\approx 10.4$ m. The ground distance is adjacent, so $40.0\cos15^\circ=40.0\times0.966\approx 38.6$ m. Check: $10.4^2+38.6^2\approx 108+1490=1600=40.0^2$ ✓. Limits: 15° is close to flat, so a small drop and a large run are plausible ✓.
> >
> > (b) The ratio is **$\sin15^\circ\approx0.259$**, unchanged. Same angles mean similar triangles, and similar triangles keep side ratios fixed. The 20 m cable drops about 5.2 m.
> >
> > (c) Rise and run are opposite and adjacent, so $\tan\theta=\dfrac{30}{200}=0.15$ and $\theta=\tan^{-1}(0.15)\approx 8.5^\circ$. Both numbers are in meters, so the units cancel and the tangent is a pure ratio ✓.
> >
> > (d) Size scales every side by the same factor, which cancels in a ratio. So the ratio depends only on the angle, and one table of ratios covers every size of right triangle.

---

### Retention Anchors

**Core primitives**

- **Similar triangles:** same angles ⇒ same shape ⇒ all side ratios fixed, whatever the size.
- **Pythagoras:** in a right triangle, $a^2+b^2=c^2$, where $c$ is the hypotenuse (the longest side). Solve for a side with a square root.
- **Sine, cosine, tangent:** $\dfrac{\text{opp}}{\text{hyp}}$, $\dfrac{\text{adj}}{\text{hyp}}$, $\dfrac{\text{opp}}{\text{adj}}$. Tangent is the slope. Inverse buttons turn a ratio back into an angle.
- **Recipe:** draw → label sides from the angle's viewpoint → pick the ratio that contains the known and wanted sides → rearrange → check.

**Causal edges**

- Fixed angle ⇒ fixed shape ⇒ fixed ratios ⇒ one small measurement predicts any size.
- Which side is "opposite" or "adjacent" depends on which angle you measure from, so measuring from the vertical swaps the roles of sine and cosine.
- Sine rises with angle but not in proportion; $\sin30^\circ=0.5$ and $\sin60^\circ=0.866$.

**Boundary conditions and checks**

- The side-ratio definitions apply directly **only to right triangles**.
- Calculator must be in **degree mode**.
- Always test your result: rise $\le L$, Pythagoras holds, rise → 0 at 0°, and run → 0 at 90°.

**Next:** *Vectors as Arrows* (ch00.it06) puts arrows on triangles like these, so a slanted arrow can be described by two plain, signed measurements.
