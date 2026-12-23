## Vectors, Dot Products and Distance

### Advance Organizer

**Where you are.** This is Chapter 0, Unit 5. Machine learning works on tables of numbers. This unit gives you the tools to treat one row of a table as a geometric object that you can measure and compare.

**Refreshers.**

- On x–y axes, the point $(3,4)$ is 3 steps right and 4 steps up.
- From ch00.it03, $\sum_{j=1}^{n} x_j$ means "add $x_1 + x_2 + \dots + x_n$".

**Problems solved here.**

| Question | Tool |
| --- | --- |
| How do I write one record as a single object? | vector |
| How do I combine two records into one number? | dot product |
| How big is a record, and how far apart are two? | norm, distance |
| How much of one arrow lies along another? | projection |

> [!question] Entry Prediction  
> Write down both guesses before reading on.
>
> 1. A rule says: take $(3,4)$ and $(4,-3)$, multiply matching entries, then add. Is the result a pair of numbers or one number? What is it?
> 2. You find the person most similar to you using height and body mass. You then switch height from metres to centimetres. The people have not changed. Can the "most similar person" change?

> [!check]- Answer & Why
>
> 1. **One number:** $3\times4 + 4\times(-3) = 0$. The final "add" step collapses the two products into a single total. A zero here also says something geometric: the two arrows meet at a right angle.
> 2. **Yes, it can.** The formula for distance only sees numbers. Changing the unit makes height differences 100 times larger as numbers, so height suddenly counts for much more. You will verify this below.

---

### Concrete-to-Abstract Model

#### 1. One data row is a vector

A delivery company records places by how far they are from its depot.

| place | east (km) | north (km) |
| --- | --- | --- |
| Library | 3 | 4 |
| Market | 4 | −3 |
| Clinic | −3 | −4 |

Each column is a **feature**, meaning one measured property. Each row is one record.

A **vector** is an ordered list of numbers. The Library row is the vector $\mathbf{a} = (3, 4)$. You can picture it as a point, or as an arrow from $(0,0)$ to that point. Order matters: $(3,4)$ and $(4,3)$ are different places.

Vectors of the same length support three operations, all done entry by entry:

| operation | example | meaning on the map |
| --- | --- | --- |
| add | $(3,4)+(1,2) = (4,6)$ | walk one arrow, then the other |
| subtract | $(3,4)-(4,-3) = (-1,7)$ | the arrow from Market to Library |
| scale by a number | $2\times(3,4) = (6,8)$ | same direction, twice as long |

A negative scale factor flips the arrow to point the opposite way.

#### 2. Dot product: two vectors in, one number out

Start with a shopping basket. You buy $(3, 2)$ items: 3 mangoes and 2 melons. The prices are $(4, 5)$ dollars each.

$$
\text{bill} = 3\times4 + 2\times5 = 22
$$

You get one bill, not a list. This operation is the **dot product**. For vectors with $n$ entries:

$$
\mathbf{a}\cdot\mathbf{b} = \sum_{j=1}^{n} a_j b_j
$$

Here $a_j$ means entry number $j$ of $\mathbf{a}$. Swapping the order gives the same total: $\mathbf{a}\cdot\mathbf{b} = \mathbf{b}\cdot\mathbf{a}$.

#### 3. Norm and distance

**Pythagoras' theorem** says that in a triangle with a right angle, the longest side squared equals the sum of the other two sides squared.

The Library arrow goes 3 east and 4 north, which are two sides of such a triangle. Its length is $\sqrt{3^2+4^2} = 5$ km.

This length is called the **norm**, written $\lVert\mathbf{a}\rVert$. Notice that $3^2+4^2$ is the dot product of the vector with itself:

$$
\lVert\mathbf{a}\rVert = \sqrt{\mathbf{a}\cdot\mathbf{a}} = \sqrt{\sum_{j=1}^{n} a_j^2}
$$

The **Euclidean distance** (ordinary straight-line distance) between two rows is the length of the arrow that joins them:

$$
\text{dist}(\mathbf{a},\mathbf{b}) = \lVert\mathbf{a}-\mathbf{b}\rVert
$$

For Library and Market, $\mathbf{a}-\mathbf{b} = (-1,7)$, so the distance is $\sqrt{1+49} = \sqrt{50} \approx 7.07$ km. The same formulas are used with more than two features.

#### 4. What the sign of a dot product tells you

Expand the squared distance, using your ch00.it03 skills (expand the square, then split the sum):

$$
\lVert\mathbf{a}-\mathbf{b}\rVert^2 = \sum_j (a_j-b_j)^2 = \sum_j a_j^2 - 2\sum_j a_j b_j + \sum_j b_j^2
$$

$$
\boxed{\lVert\mathbf{a}-\mathbf{b}\rVert^2 = \lVert\mathbf{a}\rVert^2 + \lVert\mathbf{b}\rVert^2 - 2\,(\mathbf{a}\cdot\mathbf{b})}
$$

The arrows $\mathbf{a}$, $\mathbf{b}$ and the gap between their tips form a triangle. Keep the two arrow lengths fixed and open the angle between them, like opening a pair of scissors. The gap gets longer.

| angle between arrows | gap compared with the right-angle case | so $\mathbf{a}\cdot\mathbf{b}$ is |
| --- | --- | --- |
| less than 90° | shorter | positive |
| exactly 90° (**perpendicular**) | equal, by Pythagoras | zero |
| more than 90° | longer | negative |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 195" width="100%" role="img">  
<title>Sign of the dot product for three angles (svg_diagram)</title>  
<line x1="80" y1="130" x2="170" y2="100" stroke="`#2f7ed8`" stroke-width="3" marker-end="url(#u5s-a)" />  
<line x1="80" y1="130" x2="110" y2="70" stroke="`#e8710a`" stroke-width="3" marker-end="url(#u5s-b)" />  
<line x1="300" y1="130" x2="390" y2="100" stroke="`#2f7ed8`" stroke-width="3" marker-end="url(#u5s-a)" />  
<line x1="300" y1="130" x2="270" y2="40" stroke="`#e8710a`" stroke-width="3" marker-end="url(#u5s-b)" />  
<polyline points="313.3,125.6 308.9,112.3 295.6,116.7" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="520" y1="130" x2="610" y2="100" stroke="`#2f7ed8`" stroke-width="3" marker-end="url(#u5s-a)" />  
<line x1="520" y1="130" x2="460" y2="100" stroke="`#e8710a`" stroke-width="3" marker-end="url(#u5s-b)" />  
<g fill="currentColor" font-size="14" font-family="sans-serif">  
<text x="175" y="100">a</text><text x="115" y="68">b</text>  
<text x="395" y="100">a</text><text x="256" y="36">b</text>  
<text x="615" y="100">a</text><text x="446" y="96">b</text>  
<text x="50" y="162">b = (1, 2): a·b = 5</text><text x="78" y="182">positive</text>  
<text x="255" y="162">b = (−1, 3): a·b = 0</text><text x="290" y="182">zero</text>  
<text x="475" y="162">b = (−2, 1): a·b = −5</text><text x="500" y="182">negative</text>  
</g>  
</svg>

In all three panels $\mathbf{a} = (3,1)$.

#### 5. Projection onto a direction

A straight road leaves the depot in the direction $\mathbf{b}$. A customer sits at $\mathbf{a}$, off the road. **Which point on the road is closest to the customer?**

Every point on the road is $t\,\mathbf{b}$ for some number $t$. Put $t\mathbf{b}$ into the boxed identity:

$$
\lVert\mathbf{a}-t\mathbf{b}\rVert^2 = \lVert\mathbf{a}\rVert^2 - 2tC + t^2B, \qquad C = \mathbf{a}\cdot\mathbf{b},\;\; B = \mathbf{b}\cdot\mathbf{b}
$$

The number $t$ comes outside each sum, by linearity of sums. Now regroup into a square:

$$
\lVert\mathbf{a}-t\mathbf{b}\rVert^2 = B\left(t-\frac{C}{B}\right)^2 + \lVert\mathbf{a}\rVert^2 - \frac{C^2}{B}
$$

Only the first term depends on $t$. It can never be negative, so the distance is smallest when that term is zero, at $t = C/B$. That closest point is the **projection** of $\mathbf{a}$ onto $\mathbf{b}$:

$$
\text{proj}_{\mathbf{b}}(\mathbf{a}) = \frac{\mathbf{a}\cdot\mathbf{b}}{\mathbf{b}\cdot\mathbf{b}}\,\mathbf{b}
$$

The fraction is **one number**. Multiplying it by $\mathbf{b}$ gives a **vector**.

**Invariant (always true).** The leftover part $\mathbf{r} = \mathbf{a} - \text{proj}_{\mathbf{b}}(\mathbf{a})$, called the **residual**, is perpendicular to $\mathbf{b}$:

$$
\mathbf{r}\cdot\mathbf{b} = \mathbf{a}\cdot\mathbf{b} - \frac{\mathbf{a}\cdot\mathbf{b}}{\mathbf{b}\cdot\mathbf{b}}\,(\mathbf{b}\cdot\mathbf{b}) = 0
$$

#### The whole unit as one flow

```mermaid
flowchart TD
  A["a : vector"] --> D["a · b : one number"]
  B["b : vector"] --> D
  A --> S["a − b : vector"]
  B --> S
  S --> N["distance = √((a−b)·(a−b)) : one number"]
  B --> BB["b · b : one number"]
  D --> T["t = (a·b) / (b·b) : one number"]
  BB --> T
  T --> P["projection = t b : vector"]
  B --> P
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A customer is at $\mathbf{a} = (5,10)$. A road heads in direction $\mathbf{b} = (4,3)$. All values are in km.

| step | computation | why this step |
| --- | --- | --- |
| 1. dot product | $5\times4 + 10\times3 = 50$ | Positive, so the customer is broadly "ahead" along the road. |
| 2. norms | $\lVert\mathbf{a}\rVert = \sqrt{125} \approx 11.18$, $\lVert\mathbf{b}\rVert = \sqrt{25} = 5$ | Straight-line lengths from the depot. |
| 3. distance | $\mathbf{a}-\mathbf{b} = (1,7)$, length $\sqrt{50} \approx 7.07$ | Subtract first, then measure the gap. |
| 4. scale factor | $t = 50/25 = 2$ | Dividing by $\mathbf{b}\cdot\mathbf{b}$ removes the effect of how long we drew $\mathbf{b}$. |
| 5. projection | $2\times(4,3) = (8,6)$ | The closest point on the road. |
| 6. residual | $(5,10)-(8,6) = (-3,4)$, length 5 | The shortest side trip from the road to the customer. |
| 7. check | $(-3)(4) + (4)(3) = 0$ | The side trip leaves the road at a right angle. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 325" width="100%" style="max-width:480px" role="img">  
<title>Projection of a = (5,10) onto b = (4,3) with its perpendicular residual (svg_diagram)</title>  
<line x1="60" y1="290" x2="370" y2="290" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<line x1="60" y1="290" x2="60" y2="20" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<line x1="60" y1="290" x2="310" y2="102.5" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="60" y1="290" x2="260" y2="140" stroke="`#2e9e5b`" stroke-width="7" opacity="0.6" marker-end="url(#u5p-p)" />  
<line x1="60" y1="290" x2="160" y2="215" stroke="`#e8710a`" stroke-width="3" marker-end="url(#u5p-b)" />  
<line x1="60" y1="290" x2="185" y2="40" stroke="`#2f7ed8`" stroke-width="3" marker-end="url(#u5p-a)" />  
<line x1="260" y1="140" x2="185" y2="40" stroke="`#d64545`" stroke-width="3" stroke-dasharray="7 5" />  
<polyline points="248.8,148.4 240.4,137.2 251.6,128.8" fill="none" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="192" y="38">a = (5, 10)</text>  
<text x="165" y="232">b = (4, 3)</text>  
<text x="268" y="152">projection (8, 6)</text>  
<text x="228" y="78">residual (−3, 4)</text>  
<text x="290" y="310">east (km)</text>  
<text x="10" y="14">north (km)</text>  
</g>  
</svg>

The same calculation as code, with no libraries:

```python
def dot(a, b):
    """a, b: lists of numbers of equal length. Returns ONE number."""
    assert len(a) == len(b)
    total = 0
    for j in range(len(a)):
        total = total + a[j] * b[j]
    return total

def subtract(a, b):
    assert len(a) == len(b)
    result = []
    for j in range(len(a)):
        result.append(a[j] - b[j])
    return result

def norm(a):
    return dot(a, a) ** 0.5          # ** 0.5 means square root

def distance(a, b):
    return norm(subtract(a, b))

def project(a, b):
    """Closest point to a on the line through b. b must not be all zeros."""
    assert dot(b, b) != 0
    t = dot(a, b) / dot(b, b)
    result = []
    for j in range(len(b)):
        result.append(t * b[j])
    return result

a = [5, 10]
b = [4, 3]
assert dot(a, b) == 50
assert norm(b) == 5.0
assert project(a, b) == [8.0, 6.0]
assert dot(subtract(a, project(a, b)), b) == 0
```

#### Faded example

> [!question] Finish the calculation  
> Let $\mathbf{a} = (-10, 5)$ and $\mathbf{b} = (3,4)$.
>
> - Given: $\mathbf{a}\cdot\mathbf{b} = -30 + 20 = -10$.
> - Given: $\mathbf{b}\cdot\mathbf{b} = 25$.
> - **You:** predict from the sign which way the projection points. Then find $t$, the projection, the residual, the residual's length, the perpendicular check, and $\text{dist}(\mathbf{a},\mathbf{b})$.

> [!check]- Answer & Why
>
> - **Direction:** the dot product is negative, so the angle is more than 90°. The projection points *backwards*, opposite to $\mathbf{b}$.
> - $t = -10/25 = -0.4$
> - Projection $= (-1.2, -1.6)$
> - Residual $= (-10,5) - (-1.2,-1.6) = (-8.8, 6.6)$. Subtracting a negative adds.
> - Residual length $= \sqrt{77.44 + 43.56} = \sqrt{121} = 11$
> - Check: $(-8.8)(3) + (6.6)(4) = -26.4 + 26.4 = 0$
> - Distance: $\mathbf{a}-\mathbf{b} = (-13, 1)$, so $\sqrt{170} \approx 13.04$
>
> A second check: the projection has length 2, and $2^2 + 11^2 = 125 = \lVert\mathbf{a}\rVert^2$.

#### Misconception repair 1: "A dot product returns a vector"

For $\mathbf{a}=(5,10)$ and $\mathbf{b}=(4,3)$:

| what was computed | result | is it the dot product? |
| --- | --- | --- |
| multiply matching entries only | $(20, 30)$ | **No.** This is an unfinished middle step. |
| multiply, then add | $50$ | **Yes.** |

The mistake is tempting because the input is two lists and the first step produces another list. But the sum is part of the definition. Without it you have no single sign to read, and `norm` has no single number to take the square root of. In code, `total` starts as the number `0`, not as an empty list.

#### Misconception repair 2: "Distance is unaffected by units"

You are person Q. Who is closer to you, R or S?

| person | height (m) | height (cm) | mass (kg) |
| --- | --- | --- | --- |
| Q | 1.70 | 170 | 70 |
| R | 1.95 | 195 | 71 |
| S | 1.71 | 171 | 75 |

| units used | distance Q to R | distance Q to S | nearest |
| --- | --- | --- | --- |
| m and kg | $\sqrt{0.25^2+1^2} \approx 1.03$ | $\sqrt{0.01^2+5^2} \approx 5.00$ | **R** |
| cm and kg | $\sqrt{25^2+1^2} \approx 25.02$ | $\sqrt{1^2+5^2} \approx 5.10$ | **S** |

**Cause:** switching to cm multiplies every height gap by 100, and its square by 10,000. The mass gaps stay the same. Height now dominates the sum.

**Boundary conditions.**

- **Comparable units:** Euclidean distance is meaningful when features share a unit *and* a gap of 1 matters about equally in each. East km and north km qualify. Metres and kilograms do not. Choosing how to rescale such features is a modelling decision for a later unit.
- **Same factor everywhere:** changing *both* map columns from km to m multiplies every distance by 1000, so the nearest place stays nearest.
- **Angles depend on units too:** $(1,1)\cdot(1,-1) = 0$, but multiply the first feature by 10 and $(10,1)\cdot(10,-1) = 99$.
- **All-zero vector:** $(0,0)$ has no direction. Its dot product with anything is 0, but that does not mean "right angle", and you cannot project onto it.

---

### Exit Check (Production & Transfer)

Close the sections above. Use paper first, then check. You pass when all four are right without looking back.

> [!question] 1. Explain the cause  
> Why does a negative dot product mean the angle between two non-zero arrows is more than 90°? Use the triangle they form.

> [!check]- Answer & Why  
> The squared gap between the tips equals $\lVert\mathbf{a}\rVert^2 + \lVert\mathbf{b}\rVert^2 - 2(\mathbf{a}\cdot\mathbf{b})$. If $\mathbf{a}\cdot\mathbf{b}$ is negative, subtracting it *adds* length. The gap is then longer than the Pythagoras (right-angle) gap. With the two arrow lengths fixed, a longer gap requires a wider opening, so the angle is more than 90°.

> [!question] 2. Read a sketch  
> Without coordinates, give the sign of $\mathbf{u}\cdot\mathbf{p}$, $\mathbf{u}\cdot\mathbf{q}$ and $\mathbf{u}\cdot\mathbf{r}$.
>
> <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 210" width="100%" style="max-width:340px" role="img"><title>Arrow u with arrows p, q and r for sign reading (svg_diagram)</title><g stroke="`#2f7ed8`" stroke-width="3"><line x1="150" y1="110" x2="230" y2="80" marker-end="url(#u5x)" /><line x1="150" y1="110" x2="170" y2="30" marker-end="url(#u5x)" /><line x1="150" y1="110" x2="80" y2="100" marker-end="url(#u5x)" /><line x1="150" y1="110" x2="180" y2="190" marker-end="url(#u5x)" /></g><polyline points="163.1,105.1 168,118.2 154.9,123.1" fill="none" stroke="currentColor" stroke-width="1.5" /><g fill="currentColor" font-size="15" font-family="sans-serif"><text x="237" y="82">u</text><text x="175" y="30">p</text><text x="64" y="102">q</text><text x="187" y="196">r</text></g></svg>

> [!check]- Answer & Why
>
> - $\mathbf{u}\cdot\mathbf{p}$ is **positive**: the angle is less than 90°.
> - $\mathbf{u}\cdot\mathbf{q}$ is **negative**: $\mathbf{q}$ points mostly against $\mathbf{u}$.
> - $\mathbf{u}\cdot\mathbf{r}$ is **zero**: the square marker shows a right angle.
>
> "Up" or "down" on the page does not decide the sign. Only the angle *between the two arrows* does.

> [!question] 3. New situation: wind on a runway  
> Wind moves with velocity $\mathbf{w} = (1,-7)$, in km/h (east, north). A plane travels along a runway in direction $\mathbf{h} = (3,4)$. Split the wind into a part along the runway and a part across it. Is it helping or opposing the plane? How strong is each part?

> [!check]- Answer & Why
>
> - $\mathbf{w}\cdot\mathbf{h} = 3 - 28 = -25$, and $\mathbf{h}\cdot\mathbf{h} = 25$, so $t = -1$.
> - **Along:** $(-3,-4)$, with strength 5 km/h. It points opposite to travel, so it is a headwind.
> - **Across:** $\mathbf{w} - (-3,-4) = (4,-3)$, with strength 5 km/h.
> - **Check:** $(4)(3) + (-3)(4) = 0$, and $5^2+5^2 = 50 = 1^2 + 7^2$.
>
> Projection works here because "along" means the closest multiple of $\mathbf{h}$, and whatever remains has no component in that direction.

> [!question] 4. Produce and judge  
> (a) Using your `distance` function, write `nearest(query, rows)`, which returns the index of the closest row. Add one assert. Assume `rows` is not empty.
>
> (b) A fitness app matches members on (resting heart rate in beats per minute, sleep). You are $(60, 7\text{ h})$. Member B is $(62, 4\text{ h})$ and member C is $(68, 7\text{ h})$. Who is nearest with sleep in hours? In minutes? Which answer is correct?

> [!check]- Answer & Why  
> (a)
>
> 
>
```python
def nearest(query, rows):
    best_index = 0
    best_distance = distance(query, rows[0])
    for i in range(1, len(rows)):
        d = distance(query, rows[i])
        if d < best_distance:
            best_index = i
            best_distance = d
    return best_index

assert nearest([3, -3], [[3, 4], [4, -3], [-3, -4]]) == 1
```
>
> The loop remembers the smallest distance seen so far *and* where it occurred. On a tie, this version keeps the earlier row.
>
> (b)
>
> - **Hours:** to B is $\sqrt{4+9} \approx 3.61$, to C is $8$. **B** is nearest.
> - **Minutes:** to B is $\sqrt{4 + 180^2} \approx 180.01$, to C is $8$. **C** is nearest.
>
> **Neither is automatically correct.** The arithmetic is right both times, but beats per minute and time asleep are not comparable units. The data alone does not say how many beats are "worth" one hour of sleep. You would have to decide and justify that before trusting any match.

---

### Retention Anchors

**Core primitives**

| name | formula | output |
| --- | --- | --- |
| vector | one data row, $(a_1,\dots,a_n)$ | vector |
| dot product | $\sum_j a_j b_j$ | one number |
| norm | $\sqrt{\mathbf{a}\cdot\mathbf{a}}$ | one number |
| distance | $\lVert\mathbf{a}-\mathbf{b}\rVert$ | one number |
| projection | $\dfrac{\mathbf{a}\cdot\mathbf{b}}{\mathbf{b}\cdot\mathbf{b}}\,\mathbf{b}$ | vector |

**Causal edges**

- Expanding $\lVert\mathbf{a}-\mathbf{b}\rVert^2$ produces the term $-2(\mathbf{a}\cdot\mathbf{b})$, and that is why the sign reveals the angle.
- Making a square as small as possible (zero) gives the projection.
- The projection is the closest point, and its residual is perpendicular to the direction.

**Boundary conditions**

- Compare distances only when feature units are comparable.
- Projection onto an all-zero vector is undefined.
- A dot product is not a distance: it can grow just because the arrows are long.

**Spiral link:** ch00.it03 did the heavy lifting here. A dot product is a sigma sum, and the key identity is an expanded square split by linearity.

**Next:** ch00.it06 uses NumPy to carry out calculations like these across many rows at once.
