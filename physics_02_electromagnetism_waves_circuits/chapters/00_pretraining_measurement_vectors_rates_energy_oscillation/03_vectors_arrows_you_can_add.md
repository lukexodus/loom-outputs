## Vectors: Arrows You Can Add

### Advance Organizer

**Goal.** By the end, you can combine several arrows into one and report its size and direction.

**Prerequisite refresher.** From *Triangles, Radians & Round-Object Geometry*: a right triangle with shorter sides (legs) $a$, $b$ and longest side (hypotenuse) $c$ obeys $c^2=a^2+b^2$, and for an angle $\theta$ in it, $\cos\theta$ = adjacent/hypotenuse, $\sin\theta$ = opposite/hypotenuse, and $\tan\theta$ = opposite/adjacent.

**Two kinds of quantity:**

| Kind | What you need to state it | Example |
| --- | --- | --- |
| **Scalar** | A number with a unit | A mass of 2 kg |
| **Vector** | A size *and* a direction | A walk of 3 m **east** |

A vector is drawn as an arrow. The arrow's length shows the size, and the way it points shows the direction.

**When this procedure applies:** whenever quantities with directions combine like successive walks. Later in this course, the influences that electric charges have on a point in space combine this way.

> [!question] Entry Prediction  
> A treasure map says: walk **3 m east**, then **4 m north**.
>
> 1. How far is the treasure from your start, in a straight line?
> 2. If the second instruction were **4 m west** instead, how far would it be?
>
> Commit to two numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **5 m**, not 7 m. You walk 7 m of path, but the two legs are at right angles, so the straight line from start to finish is a hypotenuse: $\sqrt{3^2+4^2}=5$ m.
> 2. **1 m** (west of the start). The second walk undoes all 3 m of the first and goes 1 m further.
>
> The same two sizes, 3 and 4, give different totals because **direction is part of the quantity**.

---

### Conceptual Why + Worked Example

#### Step A: See the walk

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="360" role="img">  
<title>Treasure walk drawn tip-to-tail (svg_diagram)</title>  
<text x="10" y="20" font-size="13" fill="currentColor">Treasure walk, tip-to-tail (svg_diagram)</text>  
<line x1="60" y1="220" x2="180" y2="220" stroke="`#3b82f6`" stroke-width="3" />  
<polygon points="180,220 169,215 169,225" fill="`#3b82f6`" />  
<line x1="180" y1="220" x2="180" y2="60" stroke="`#f59e0b`" stroke-width="3" />  
<polygon points="180,60 175,72 185,72" fill="`#f59e0b`" />  
<line x1="60" y1="220" x2="180" y2="60" stroke="`#10b981`" stroke-width="3" />  
<polygon points="180,60 176.8,72.6 168.8,66.6" fill="`#10b981`" />  
<path d="M95 220 A35 35 0 0 0 81 192" fill="none" stroke="currentColor" />  
<text x="98" y="207" font-size="12" fill="currentColor">53.1°</text>  
<text x="85" y="240" font-size="13" fill="currentColor">A: 3 m east</text>  
<text x="190" y="145" font-size="13" fill="currentColor">B: 4 m north</text>  
<text x="42" y="130" font-size="13" fill="currentColor">R: 5 m</text>  
<text x="22" y="235" font-size="12" fill="currentColor">start</text>  
<text x="188" y="60" font-size="12" fill="currentColor">treasure</text>  
</svg>

**Tip-to-tail** means you start arrow B where arrow A ends. The arrow from the very start to the very end is the **sum**, also called the **resultant**: $\vec R=\vec A+\vec B$. The little arrow over a letter means "this is a vector."

#### Step B: Break arrows into components

Walking north does not change how far east you are. So you can keep two separate running totals, one for east and one for north.

A vector's **components** are those two signed amounts. We call east the $+x$ direction and north the $+y$ direction, so west and south are negative.

| Leg | $x$ (east +) | $y$ (north +) |
| --- | --- | --- |
| $\vec A$ | $+3$ m | $0$ m |
| $\vec B$ | $0$ m | $+4$ m |
| $\vec R$ | $+3$ m | $+4$ m |

This gives the rule for **vector addition**: add the $x$ parts together, and separately add the $y$ parts together.

$$
R_x=A_x+B_x,\qquad R_y=A_y+B_y
$$

#### Step C: Recover size and direction

The **magnitude** is the arrow's length, written $|\vec R|$. The components are the legs of a right triangle and the arrow is its hypotenuse:

$$
|\vec R|=\sqrt{R_x^2+R_y^2}=\sqrt{3^2+4^2}=5\text{ m}
$$

The **direction** is an angle $\theta$, measured counterclockwise (turning from east toward north) starting at $+x$. Since $\tan\theta=R_y/R_x=4/3$, we need the angle whose tangent is $4/3$. The calculator button $\tan^{-1}$, also called **arctan**, answers exactly that question: $\theta=53.1^\circ$.

To go the other way, from size and angle to components, use the same triangle:

$$
A_x=|\vec A|\cos\theta,\qquad A_y=|\vec A|\sin\theta
$$

#### Step D: Keep only the direction

A **unit vector** is an arrow of length exactly 1, used to say "which way" and nothing else. You make one by dividing a vector by its own magnitude. It wears a hat:

$$
\hat R=\frac{\vec R}{|\vec R|}=\left(\frac{3\text{ m}}{5\text{ m}},\ \frac{4\text{ m}}{5\text{ m}}\right)=(0.6,\ 0.8)
$$

The metres cancel, so a unit vector has no unit. To walk 20 m in that same direction, multiply: $20\text{ m}\times(0.6,\,0.8)=(12,\,16)$ m.

The two basic unit vectors are $\hat x=(1,0)$ and $\hat y=(0,1)$. With them, $\vec R=(3\text{ m})\,\hat x+(4\text{ m})\,\hat y$.

**Link to radians:** a unit vector's tip lies on a circle of radius 1, at the point $(\cos\theta,\sin\theta)$. On that circle, the arc length from $+x$ to the tip equals $\theta$ in radians, here $0.927$.

#### Negative components, positive length

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 300" width="360" role="img">  
<title>Opposite arrows with equal magnitudes (svg_diagram)</title>  
<text x="10" y="18" font-size="13" fill="currentColor">Signs give direction (svg_diagram)</text>  
<line x1="60" y1="160" x2="310" y2="160" stroke="currentColor" stroke-opacity="0.4" />  
<line x1="180" y1="40" x2="180" y2="280" stroke="currentColor" stroke-opacity="0.4" />  
<text x="300" y="150" font-size="12" fill="currentColor">+x</text>  
<text x="186" y="44" font-size="12" fill="currentColor">+y</text>  
<path d="M180 160 H105 V60" fill="none" stroke="`#3b82f6`" stroke-dasharray="5 4" />  
<line x1="180" y1="160" x2="105" y2="60" stroke="`#3b82f6`" stroke-width="3" />  
<polygon points="105,60 116.2,66.6 108.2,72.6" fill="`#3b82f6`" />  
<path d="M180 160 H255 V260" fill="none" stroke="`#f59e0b`" stroke-dasharray="5 4" />  
<line x1="180" y1="160" x2="255" y2="260" stroke="`#f59e0b`" stroke-width="3" />  
<polygon points="255,260 243.8,253.4 251.8,247.4" fill="`#f59e0b`" />  
<text x="30" y="50" font-size="12" fill="currentColor">(−3, +4): length 5</text>  
<text x="220" y="285" font-size="12" fill="currentColor">(+3, −4): length 5</text>  
</svg>

**Misconception to drop:** "a negative component means a negative magnitude." The minus sign in $-3$ says *west*. Squaring removes the sign, $(-3)^2=9$, so both arrows have length $+5$. A length is never negative.

#### Complete worked example

**Problem.** Walk $\vec A$: 10.0 m at $30^\circ$. Then walk $\vec B$: 16.0 m at $150^\circ$. Find the resultant's magnitude, direction and unit vector.

**1. Resolve each arrow into components.** *Why: angled arrows can't be added as plain numbers, but their $x$ parts can, and so can their $y$ parts.*

| Arrow | $x = \text{size}\times\cos\theta$ | $y = \text{size}\times\sin\theta$ |
| --- | --- | --- |
| $\vec A$ | $10.0\cos30^\circ=+8.66$ m | $10.0\sin30^\circ=+5.00$ m |
| $\vec B$ | $16.0\cos150^\circ=-13.86$ m | $16.0\sin150^\circ=+8.00$ m |

**2. Add the columns.** *Why: east-west and north-south totals are independent.*

$$
R_x=8.66-13.86=-5.20\text{ m},\qquad R_y=5.00+8.00=13.00\text{ m}
$$

**3. Find the magnitude.** *Why: $R_x$ and $R_y$ are at right angles.*

$$
|\vec R|=\sqrt{(-5.20)^2+(13.00)^2}=14.0\text{ m}
$$

**4. Find the direction, then check the quadrant.** A **quadrant** is one of the four quarters cut out by the $x$ and $y$ axes. Here $R_x<0$ and $R_y>0$, so the arrow points up and to the left.

The calculator gives $\tan^{-1}(13.00/{-5.196})=-68.2^\circ$, which points down and to the right. That is exactly backwards. *Why: the division loses track of which component carried the minus sign.* Add $180^\circ$:

$$
\theta=-68.2^\circ+180^\circ=111.8^\circ
$$

**5. Make the unit vector.** *Why: it isolates direction.*

$$
\hat R=\left(\frac{-5.20}{14.0},\ \frac{13.00}{14.0}\right)=(-0.371,\ 0.929)
$$

**6. Sanity check.** The two walks total 26 m of path, but the resultant is only 14 m because their east-west parts partly cancel.

#### Run it

```python
import math

def components(size, angle_deg):
    a = math.radians(angle_deg)      # Python's cos and sin expect radians
    return size * math.cos(a), size * math.sin(a)

Ax, Ay = components(10.0, 30)
Bx, By = components(16.0, 150)
Rx, Ry = Ax + Bx, Ay + By

size = math.hypot(Rx, Ry)            # square root of Rx**2 + Ry**2
# atan2 receives both signs, so it picks the correct quadrant.
# "% 360" rewrites any angle into the range 0 to 360.
angle = math.degrees(math.atan2(Ry, Rx)) % 360

print(f"R = ({Rx:.3f}, {Ry:.3f}) m")
print(f"|R| = {size:.3f} m at {angle:.1f} deg")
print(f"unit = ({Rx/size:.3f}, {Ry/size:.3f})")
```

Expected output:

```text
R = (-5.196, 13.000) m
|R| = 14.000 m at 111.8 deg
unit = (-0.371, 0.929)
```

> [!question] Predict, then run  
> Change B's angle from `150` to `30`, so both arrows point the same way. What magnitude will print?

> [!check]- Answer & Why  
> **26.000 m.** Parallel arrows pointing the same way extend each other with nothing cancelling, so here (and only in this arrangement) the magnitudes add directly: $10+16$.

---

### Faded Example

**Problem.** $\vec A=(3.00,\,-6.00)$ m. $\vec B$ is 10.0 m at $216.87^\circ$. Find $\vec R=\vec A+\vec B$. Fill in every blank.

| Step | Work | Why |
| --- | --- | --- |
| 1. Resolve $\vec B$ | $B_x=10.0\cos216.87^\circ=$ ____ ; $B_y=$ ____ | Addition needs components |
| 2. Add | $R_x=$ ____ ; $R_y=$ ____ | ____ |
| 3. Magnitude | $\lvert\vec R\rvert=$ ____ | ____ |
| 4. Direction | calculator: ____ ; corrected $\theta=$ ____ | ____ |
| 5. Unit vector | $\hat R=$ ____ | ____ |

> [!question] Your turn  
> Complete all five rows on paper, including the reasons.

> [!check]- Answer & Why
>
> 1. $B_x=-8.00$ m and $B_y=-6.00$ m. Both are negative because $216.87^\circ$ points down and to the left.
> 2. $R_x=3.00+(-8.00)=-5.00$ m and $R_y=-6.00+(-6.00)=-12.00$ m. Each direction keeps its own total.
> 3. $|\vec R|=\sqrt{25+144}=13.0$ m. The components are perpendicular (at right angles), so the hypotenuse rule applies.
> 4. The calculator gives $\tan^{-1}(2.40)=67.4^\circ$, which points up and to the right. Both components are negative, so add $180^\circ$: $\theta=247.4^\circ$. The two minus signs cancelled in the division and hid the quadrant.
> 5. $\hat R=(-5.00/13.0,\ -12.00/13.0)=(-0.385,\ -0.923)$. Dividing by the length leaves direction only. The negative entries are correct.

---

### Boundary Conditions & Failure Modes

#### When do magnitudes add?

**Misconception to drop:** "the magnitude of a sum equals the sum of the magnitudes." Take arrows of length 3 and 4:

| Arrangement | Magnitude of the sum |
| --- | --- |
| Same direction | $7$ (magnitudes add) |
| At right angles | $5$ |
| Opposite directions | $1$ (magnitudes subtract) |

For any other angle, use components. The answer always lies between 1 and 7.

#### Choosing the direction correctly

| Situation | What to do with $\tan^{-1}(R_y/R_x)$ |
| --- | --- |
| $R_x>0$ | Use it (add $360^\circ$ if you want a positive angle) |
| $R_x<0$ | Add $180^\circ$ |
| $R_x=0$, $R_y\neq0$ | Skip it: $\theta$ is $90^\circ$ (up) or $270^\circ$ (down) |
| $R_x=R_y=0$ | No direction exists |

#### Other ways it breaks

- **Zero vector:** it has no unit vector, because that would require dividing by zero.
- **Mismatched quantities:** metres cannot be added to seconds, and feet must be converted to metres first. This is your dimensional consistency check.
- **Different angle convention:** compass bearings are measured clockwise from north. Convert to counterclockwise from east before using the formulas above.
- **Non-perpendicular axes:** $\sqrt{R_x^2+R_y^2}$ requires the $x$ and $y$ directions to be at right angles.
- **Curved surfaces:** these flat-plane rules work for a walk across a field, but not for journeys spanning a large part of the globe.
- **Three dimensions:** add a third component $z$; then $|\vec R|=\sqrt{R_x^2+R_y^2+R_z^2}$.

> [!question] Spot the error  
> A student writes: "$\vec v=(-6,\,-8)$ m, so $|\vec v|=-10$ m." What is wrong?

> [!check]- Answer & Why  
> $|\vec v|=\sqrt{(-6)^2+(-8)^2}=+10$ m. The minus signs describe direction (west and south). They disappear on squaring, and a length cannot be negative.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Unassisted problem  
> From camp, you walk 14.0 m due south, then 10.0 m in a direction $36.87^\circ$ north of west, then 23.0 m due east.
>
> 1. Find your position as components.
> 2. Find its magnitude, direction and unit vector.
> 3. What single walk takes you straight back to camp?

> [!check]- Answer & Why  
> **1.** "North of west" means $\theta=180^\circ-36.87^\circ=143.13^\circ$.
>
| Leg | $x$ (m) | $y$ (m) |
| --- | --- | --- |
| South | $0$ | $-14.0$ |
| Angled | $-8.00$ | $+6.00$ |
| East | $+23.0$ | $0$ |
| **Total** | $+15.0$ | $-8.00$ |
>
> **2.** $|\vec R|=\sqrt{15^2+(-8)^2}=17.0$ m. Since $R_x>0$, the calculator angle $-28.1^\circ$ is already correct (equivalently $331.9^\circ$). $\hat R=(0.882,\,-0.471)$.
>
> **3.** Reverse the arrow: $-\vec R=(-15.0,\,+8.00)$ m, which is 17.0 m at $151.9^\circ$. Flipping both signs turns the arrow by $180^\circ$ without changing its length, so the round trip sums to zero.
>
> Note that you walked 47 m on the way out but ended only 17 m from camp.

> [!question] Transfer: a new situation  
> Nobody is walking now. Two sources each produce an arrow-like influence of strength 5.0 units at the same point P, and the influences add as vectors.
>
> 1. One points at $53.13^\circ$ and the other at $126.87^\circ$. Find the total.
> 2. The two arrows stay mirror images of each other across the $y$ axis. What angle *between* them makes the total strength 5.0 units?
> 3. What angle between them makes the total zero?

> [!check]- Answer & Why  
> **1.** The components are $(3,4)$ and $(-3,4)$, so the total is $(0,8)$: **8.0 units at $90^\circ$**. The mirror symmetry cancels the $x$ parts and doubles the $y$ part.
>
> **2.** Let each arrow make an angle $\phi$ with the $+y$ axis. The sideways parts cancel, and each upward part is $5.0\cos\phi$. So $2(5.0)\cos\phi=5.0$, giving $\cos\phi=0.5$ and $\phi=60^\circ$. The angle between the arrows is **$120^\circ$**.
>
> **3.** **$180^\circ$.** Equal arrows pointing in opposite directions cancel completely. Two nonzero influences can therefore leave nothing at a point.

**Gate:** you are ready to move on if you got the components, magnitudes and quadrants right without help. If not, redo the Faded Example from a blank page, then retry.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Size and angle | Resolve: size $\times\cos\theta$, size $\times\sin\theta$ |
| "Total" or "net" of arrows | Add $x$ parts and $y$ parts separately |
| "How big?" | Square, add, square root |
| "Which way?" | arctan, then check the signs for the quadrant |
| "In the direction of" | Divide by the magnitude to get a unit vector |
| Mirror-image arrows | Look for components that cancel |

**Invariants (always true)**

- Magnitude is zero or positive.
- A nonzero vector's unit vector has length 1.
- The order of addition does not change the sum.
- Rotating your axes changes the components but not the arrow's length.

**Error traps**

- Adding magnitudes of arrows that point different ways.
- Reading a negative component as a negative length.
- Trusting arctan without checking the quadrant.
- Feeding degrees into Python's `math.cos` or `math.sin`.

**One-line memory:** *3 east and 4 north puts you 5 away, not 7.*
