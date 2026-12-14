## Triangles, Radians & Round-Object Geometry

### Advance Organizer

**Goal.** By the end you can (1) split a slanted length into a horizontal leg and a vertical leg using $\sin$, $\cos$ and $\tan$, (2) measure an angle in radians and convert between radians and degrees, and (3) compute the surface area and volume of spheres and cylinders and say how they grow with radius.

**Refresher (ch00.it01).** Every quantity carries a unit, a length to the power 2 is an area ($\text{m}^2$) and a length to the power 3 is a volume ($\text{m}^3$), and you can rearrange a single equation to isolate one unknown. We use all three below.

**When this applies.** Whenever a problem gives a slanted length with an angle, a turned wheel or dial, or a ball or wire. Later in this course these appear as:

- field lines spreading over a sphere,
- current flowing along a cylindrical wire,
- the angle that describes an AC signal.

Mastering the geometry now means those topics will only add physics.

**Three words to pre-train.**

- A **right triangle** has one 90° corner.
- The **hypotenuse** is its longest side, the one facing the 90° corner.
- An **arc** is a piece of a circle's edge.

> [!question] Entry Prediction  
> A 5.0 m ladder leans against a wall. It makes a **30° angle with the wall** (not with the ground). A classmate computes the distance from the wall to the ladder's foot as $5.0\cos 30° = 4.33$ m. Before reading on, decide: is 4.33 m believable for a ladder that is only 30° away from standing straight up?

> [!check]- Answer & Why  
> It is not believable. A ladder 30° from the wall is nearly upright, so its foot sits close to the wall. The correct distance is $5.0\sin 30° = 2.5$ m. The classmate used cosine out of habit ("cosine is the horizontal one"), but cosine goes with the leg that *touches the angle*. When the angle is measured from the wall, the leg touching it is the vertical one, so cosine gives the *height* ($4.33$ m) and sine gives the horizontal distance ($2.5$ m). The habit is a rule about where the angle sits, and it is only sometimes a rule about "horizontal".

### Conceptual Why + Worked Example

#### Part A: Side ratios in a right triangle

Label the sides **relative to the angle $\theta$ you care about**:

- **Opposite**: the leg across from $\theta$, not touching it.
- **Adjacent**: the leg touching $\theta$ that is not the hypotenuse.
- **Hypotenuse**: the side facing the 90° corner.

$$
\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}},\qquad \cos\theta=\frac{\text{adjacent}}{\text{hypotenuse}},\qquad \tan\theta=\frac{\text{opposite}}{\text{adjacent}}
$$

**Why the ratios are reliable.** Enlarge or shrink a triangle and every side scales by the same factor, so the ratios between sides do not change. That is the linear scaling from ch00.it01. A ratio therefore depends only on the angle, so one table (or calculator button) serves every triangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 340" width="420" role="img" aria-label="Ladder against a wall as a right triangle (svg_diagram)">  
<title>Ladder against a wall as a right triangle (svg_diagram)</title>  
<line x1="20" y1="300" x2="400" y2="300" stroke="currentColor" stroke-width="2" />  
<line x1="190" y1="300" x2="190" y2="30" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="300" x2="190" y2="40" stroke="currentColor" stroke-width="4" />  
<polyline points="175,300 175,285 190,285" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M 80 300 A 40 40 0 0 0 60 265.4" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="88" y="288" font-size="13" fill="currentColor">θ = 60°</text>  
<text x="105" y="160" font-size="13" fill="currentColor" text-anchor="end">hypotenuse: L = 5.0 m</text>  
<text x="200" y="165" font-size="13" fill="currentColor">opposite θ (height):</text>  
<text x="200" y="183" font-size="13" fill="currentColor">L sin θ ≈ 4.33 m</text>  
<text x="20" y="325" font-size="13" fill="currentColor">adjacent to θ (base): L cos θ = 2.5 m</text>  
</svg>

**Worked Example 1a: ladder, angle measured from the ground.** A 5.0 m ladder makes $\theta = 60°$ with the ground. Find the height it reaches and the distance of its foot from the wall.

1. **Sketch and mark the right angle.** It is where the wall meets the ground (see the diagram). *Rationale: ratios only work in right triangles.*
2. **Label sides relative to $\theta$.** The height is across from $\theta$, so it is *opposite*. The base touches $\theta$, so it is *adjacent*. The ladder is the hypotenuse.
3. **Height:** opposite and hypotenuse means sine, so $\text{height}=L\sin\theta = 5.0\times 0.866 = 4.33$ m. *Rationale: we rearranged $\sin\theta=\text{opp}/L$ to isolate the unknown.*
4. **Base:** adjacent and hypotenuse means cosine, so $\text{base}=5.0\times 0.500=2.50$ m.
5. **Check.** Each leg is shorter than the hypotenuse ($4.33<5.0$, $2.50<5.0$). Also $4.33^2+2.50^2\approx 18.75+6.25=25.0=5.0^2$. This is the Pythagorean relation $a^2+b^2=c^2$ for a right triangle, and it is a free error-detector.

Run it yourself. Note the conversion line, which matters later:

```python
import math
L = 5.0
theta = math.radians(60)   # math.sin and math.cos expect RADIANS
height = L * math.sin(theta)
base = L * math.cos(theta)
print(height, base, height**2 + base**2)   # about 4.330  2.500  25.0
```

**Worked Example 1b: tangent with the unknown in the denominator.** The sun is $40°$ above the horizon and a pole is 5.0 m tall. How long is its shadow?

1. The pole is *opposite* the $40°$ angle at the shadow's tip, and the shadow is *adjacent*.
2. Opposite and adjacent means tangent, so $\tan 40° = \dfrac{5.0}{\text{shadow}}$.
3. Rearrange: $\text{shadow}=\dfrac{5.0}{\tan 40°}=\dfrac{5.0}{0.839}=5.96$ m.
4. **Check.** Below $45°$ the shadow is longer than the pole ($5.96>5.0$), which matches the sketch.

```mermaid
flowchart TD
  A["Slanted length plus an angle"] --> B{"Is there a 90 degree corner?"}
  B -- "No" --> C["Drop a perpendicular to create one"]
  B -- "Yes" --> D["Mark theta, then label opposite, adjacent, hypotenuse"]
  C --> D
  D --> E{"Which two sides are involved?"}
  E -- "opposite and hypotenuse" --> F["sin"]
  E -- "adjacent and hypotenuse" --> G["cos"]
  E -- "opposite and adjacent" --> H["tan"]
  F --> I["Rearrange, compute, then check: leg shorter than hypotenuse"]
  G --> I
  H --> I
```

**Misconception refuted: "cosine always gives the horizontal leg."** In Example 1a the angle sat at the ground, so cosine gave the horizontal base. Redescribe the *same* ladder from the wall: the angle is now $30°$, and the base is the leg *opposite* it, so the base is $5.0\sin30°=2.5$ m. The ladder did not change, so the base cannot change. Only the angle's location changed, and with it the side naming. Always choose sine or cosine from **opposite/adjacent**, not from "horizontal/vertical".

#### Part B: The radian

An angle needs a size measure that does not depend on how big the circle is. Put the angle's corner at the centre of a circle of radius $r$. It cuts out an arc of length $s$ on the edge. If the circle is doubled, both $s$ and $r$ double, so their ratio is fixed. Define:

$$
\theta\ (\text{radians})=\frac{s}{r}\qquad\Longleftrightarrow\qquad s=r\theta
$$

One **radian** is the angle whose arc equals one radius. Because $\theta$ is length divided by length, the units cancel. This is a dimensional-consistency check in action: "rad" is a label, not a physical dimension. A full turn has arc $s=2\pi r$ (the circumference), so a full turn is $2\pi$ rad $=360°$, and:

$$
\text{degrees}=\text{radians}\times\frac{180}{\pi},\qquad 1\ \text{rad}\approx 57.3°
$$

**Worked Example 2.** A wheel of radius $0.30$ m turns until a point on its rim has travelled $0.15$ m along the edge. How big is the turn?

1. Use $\theta=s/r=0.15\ \text{m}/0.30\ \text{m}=0.50$ rad. The metres cancel.
2. Convert: $0.50\times 57.3°=28.6°$.
3. **Check.** A full turn should give $s=2\pi r=1.885$ m, so $\theta=1.885/0.30=6.28=2\pi$ ✓. We travelled only 0.15 m out of 1.885 m, about 8% of a turn, and $28.6/360\approx 0.08$ ✓.

#### Part C: Spheres and cylinders

For a **sphere** of radius $r$, and a **cylinder** of radius $r$ and length $L$ (a can or a wire):

| Shape | Surface area | Volume |
| --- | --- | --- |
| Sphere | $4\pi r^2$ | $\tfrac{4}{3}\pi r^3$ |
| Cylinder, curved side only | $2\pi r L$ | $\pi r^2 L$ |
| Cylinder, each flat end | $\pi r^2$ | (included above) |

The sphere formulas are taken as given here, because deriving them needs later calculus tools. You can still sanity-check every entry by units: area formulas contain $r^2$ or $rL$ (length², m²) and volume formulas contain $r^3$ or $r^2L$ (length³, m³). Two further facts are worth understanding:

- **The curved side of a cylinder** unrolls into a rectangle. One side is the circumference, $r\times 2\pi\ \text{rad}=2\pi r$, and the other is $L$, so the area is $2\pi rL$. This is the radian definition at work.
- **The volume** is the circular end area times the length: $\pi r^2\times L$.

**Worked Example 3.**

*Sphere, $r=2.0$ cm.*

- Area: $4\pi(2.0)^2=50.3\ \text{cm}^2$.
- Volume: $\tfrac43\pi(2.0)^3=33.5\ \text{cm}^3$.
- Double the radius to $4.0$ cm: area $=4\pi(16)=201\ \text{cm}^2$ (4 times larger) and volume $=\tfrac43\pi(64)=268\ \text{cm}^3$ (8 times larger).
- Doubling $r$ gives $2^2=4$ for area and $2^3=8$ for volume.

*Wire, $r=1.0$ mm $=1.0\times10^{-3}$ m, $L=2.0$ m.*

- Side area: $2\pi(1.0\times10^{-3})(2.0)=1.26\times10^{-2}\ \text{m}^2$.
- Volume: $\pi(1.0\times10^{-3})^2(2.0)=6.28\times10^{-6}\ \text{m}^3$.
- Converting the prefix *first* avoids mixing millimetres and metres.

**Why this earns a place in electromagnetism.** If a fixed amount of "something" spreads evenly over a sphere's surface, the amount per unit area is that amount divided by $4\pi r^2$. It therefore falls as $1/r^2$: the inverse-square scaling from ch00.it01, now with a geometric reason.

### Faded Example

> [!question] Faded Example 1: angle measured from the wall  
> A 3.0 m plank rests with its top on a window ledge, making $25°$ with the vertical wall. Find how far the plank's foot is from the wall.
>
> 1. Sketch: the right angle is at the wall's base. The $25°$ angle is at the ledge (top). *(done)*
> 2. Label: the foot-to-wall distance is across from the $25°$ angle, so it is the **opposite** leg. The plank is the hypotenuse. *(done)*
> 3. Choose the ratio: opposite and hypotenuse means ______.
> 4. Compute: distance $=$ ______.
> 5. Check: ______.

> [!check]- Answer & Why  
> 3. Sine. 4. $3.0\sin25°=3.0\times0.4226=1.27$ m. 5. The leg is shorter than the 3.0 m hypotenuse. For a stronger check, the height is $3.0\cos25°=2.72$ m and $1.27^2+2.72^2\approx1.61+7.39=9.0=3.0^2$ ✓. The step that earns the marks is step 2: the angle sits at the *top*, so the foot-to-wall leg is *opposite* it. Using cosine here would repeat the entry-prediction error.

> [!question] Faded Example 2: radians  
> A wheel of radius $0.40$ m rolls so that a rim point travels $1.0$ m along its edge.
>
> 1. $\theta=s/r=1.0/0.40=$ ______ rad.
> 2. In degrees: ______.
> 3. Fraction of a full turn (divide by $2\pi$): ______.
> 4. Check: ______.

> [!check]- Answer & Why
>
> 1. $2.5$ rad. 2. $2.5\times57.3°\approx143°$. 3. $2.5/6.283=0.398$ turn. 4. Cross-check with lengths: the circumference is $2\pi(0.40)=2.51$ m and $1.0/2.51=0.398$ ✓. The two routes agree because the angle in radians is just "arc divided by radius", and a full turn is "circumference divided by radius".

> [!question] Faded Example 3: sphere scaling  
> A spherical bead has $r=5.0$ mm.
>
> 1. Area $=4\pi r^2=$ ______ $\text{mm}^2$.
> 2. Volume $=\tfrac43\pi r^3=$ ______ $\text{mm}^3$.
> 3. The bead is ground down to $r=2.5$ mm. Without recomputing, predict the new area and volume as fractions of the old.
> 4. Check by recomputing one of them.

> [!check]- Answer & Why
>
> 1. $4\pi(25)=314\ \text{mm}^2$. 2. $\tfrac43\pi(125)=524\ \text{mm}^3$. 3. Halving $r$ gives $(1/2)^2=1/4$ for area and $(1/2)^3=1/8$ for volume. 4. New area $=4\pi(6.25)=78.5=314/4$ ✓. The powers 2 and 3 in the formulas are what set the scaling, so you can predict the change without redoing the arithmetic.

### Boundary Conditions & Failure Modes

**1. Side ratios need a right triangle.** If the shape has no 90° corner, first draw a perpendicular to create one, or the ratios will not hold.

**2. Degrees and radians cannot be swapped freely.** Formulas such as $s=r\theta$ and $\sin\theta\approx\theta$ assume radians. Computers and calculators follow one mode, so check it. For the number 10:

- $\sin(10\ \text{rad})=-0.544$
- $\sin(10°)=0.174$

Those are very different answers. If you plugged "10" (meant as degrees) into $\sin\theta\approx\theta$, you would get 10, which is absurd because a sine is never above 1. If $\theta$ is in degrees, convert to radians first by multiplying by $\pi/180$.

**3. The small-angle shortcut $\sin\theta\approx\theta$.** Picture a circle of radius 1. The arc for angle $\theta$ has length exactly $\theta$, and the opposite leg is $\sin\theta$. For a small angle the arc is nearly straight, so the two nearly coincide. Run this to see where it fails:

```python
import math
for theta in [0.05, 0.1, 0.2, 0.5, 1.0]:
    err = (theta - math.sin(theta)) / math.sin(theta) * 100
    print(theta, round(math.sin(theta), 5), round(err, 2), "%")
```

| $\theta$ (rad) | $\sin\theta$ | error of $\theta$ as a stand-in |
| --- | --- | --- |
| 0.05 | 0.04998 | 0.04% |
| 0.1 | 0.09983 | 0.17% |
| 0.2 | 0.19867 | 0.67% |
| 0.5 | 0.47943 | 4.3% |
| 1.0 | 0.84147 | 18.8% |

Below about $0.2$ rad ($\approx11.5°$) the error stays under about 1%. Past that, it grows quickly.

**4. Formula misuse.**

- Radius versus diameter: $r=d/2$. Using the diameter in $4\pi r^2$ gives 4 times the area.
- $2\pi rL$ is the curved side only. Add $2\times\pi r^2$ if the flat ends are included.
- Mixed prefixes, such as millimetres and metres in the same formula.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check: unassisted (no hints)  
> **(a)** A 4.0 m cable runs from the top of a pole to the ground and makes $35°$ with the ground. Find the pole's height and the distance from the pole's base to the cable's anchor point. Verify your answers.  
> **(b)** A wheel of radius $0.25$ m turns through $3.0$ rad. Find the rim arc length and the turn in degrees.  
> **(c)** A solid cylindrical rod has $r=2.0$ cm and $L=50$ cm. Find the curved side area and volume in SI units. Then, keeping $L$ fixed, the radius is tripled. By what factor do the side area and the volume change?

> [!check]- Answer & Why  
> **(a)** Height is opposite $35°$: $4.0\sin35°=4.0\times0.5736=2.29$ m. Ground distance is adjacent: $4.0\cos35°=4.0\times0.8192=3.28$ m. Check: $2.29^2+3.28^2\approx5.26+10.74=16.0=4.0^2$ ✓.  
> **(b)** Arc: $s=r\theta=0.25\times3.0=0.75$ m. Degrees: $3.0\times57.3=172°$ (just under a half turn, which is $\pi\approx3.14$ rad, consistent with an arc just under half the circumference $\pi r\times2$... that is, $0.75<0.785$ m ✓).  
> **(c)** Convert first: $r=0.020$ m, $L=0.50$ m. Side area $=2\pi(0.020)(0.50)=0.0628\ \text{m}^2$. Volume $=\pi(0.020)^2(0.50)=6.28\times10^{-4}\ \text{m}^3$. With $r$ tripled and $L$ fixed, the side area has $r^1$, so it grows by a factor of 3. The volume has $r^2$, so it grows by a factor of $3^2=9$. Unlike the sphere, the power of $r$ here is 1 for the side area and 2 for the volume, because $L$ supplies the other length. Count the lengths in each formula instead of assuming "area ×4, volume ×8".

> [!question] Transfer: novel cases  
> **(T1)** A 2.0 m rod leans with its top on a wall, making $20°$ with the **wall**. Find the height of its top and the distance of its foot from the wall.  
> **(T2)** A fixed amount of glitter is spread evenly over the outside of a balloon. The balloon is inflated from $r=10$ cm to $r=30$ cm and the glitter does not move or get added to. By what factor does the glitter per $\text{cm}^2$ change?

> [!check]- Answer & Why  
> **(T1)** The angle is at the top, between rod and wall. The height of the top is *adjacent* to it, so height $=2.0\cos20°=2.0\times0.9397=1.88$ m. The foot's distance is *opposite*, so distance $=2.0\sin20°=2.0\times0.3420=0.68$ m. Check: $1.88^2+0.68^2\approx3.53+0.47=4.0=2.0^2$ ✓. Here sine gave the horizontal leg and cosine the vertical one, the reverse of Example 1a, because the angle moved.  
> **(T2)** The surface area scales with $r^2$, so tripling the radius gives $3^2=9$ times the area. The same glitter now covers 9 times the area, so the amount per $\text{cm}^2$ drops to $1/9$ of what it was. This is the inverse-square pattern: fixed total over a growing sphere gives a $1/r^2$ drop.

### Retention Anchors

| Trigger you notice | Do this |
| --- | --- |
| Slanted length plus an angle | Draw the right triangle, then mark where the angle sits before choosing $\sin$ or $\cos$ |
| Two sides involved are opposite and adjacent | Use $\tan$ |
| A turn, spin or arc | Use $\theta=s/r$ and keep angles in radians inside formulas |
| A ball, a wire or any round object | Count the lengths in the formula: area has two, volume has three |

**Invariants (always true).**

- A leg is always shorter than its hypotenuse.
- A full turn is $2\pi$ rad $=360°$.
- Doubling $r$ gives 4 times the sphere area and 8 times the sphere volume.

**Error traps.**

- "Cosine means horizontal": no, cosine means *adjacent to the angle*.
- Degrees typed into a radians formula, or calculator mode set wrongly.
- $\sin\theta\approx\theta$ used above about 0.2 rad.
- Diameter used where the radius belongs.
- Prefix not converted (mm versus m) before computing.

**Looking ahead.** Next, in ch00.it03, you will treat slanted lengths as arrows with a size and a direction that you can add. The triangle splitting from this unit becomes the main tool there.
