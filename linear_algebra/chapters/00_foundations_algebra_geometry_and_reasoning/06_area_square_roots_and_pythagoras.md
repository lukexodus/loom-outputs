## Area, Square Roots, and Pythagoras

### Advance Organizer

**Where you are:** Chapter 0, Unit 6 of 53. Linear algebra often needs to answer "How long is this?" and "How far apart are these?" This unit builds the tool for both.

**The problem:** On a grid, distance straight across or straight up is easy to count. A slanted distance is not.

**What you need first:**

- **Powers and distribution:** $a^2$ means $a \times a$, and distribution gives $(a+b)^2 = a^2 + 2ab + b^2$.
- **Points and axes:** an ordered pair such as $(4, 6)$ means 4 along the horizontal axis and 6 along the vertical axis.

**The path:** area → square root → Pythagorean theorem → distance. Each step uses the one before it.

> [!question] Entry Prediction  
> You walk 3 blocks east, then 4 blocks north. A straight path across a field joins your start to your finish. Is that path **7 blocks, more than 7, or less than 7**? Choose, and give a reason.

> [!check]- Answer & Why  
> It is **less than 7**. The walk of $3 + 4 = 7$ blocks takes a detour through a corner, while the straight path goes directly. Its exact length is 5 blocks, and the area picture below shows why.

### Concrete-to-Abstract Model

#### Step 1: Area is counting squares

**Area** is the number of unit squares (squares 1 long and 1 wide) needed to cover a flat shape, with no gaps or overlaps.

A floor 4 wide and 3 tall holds 3 rows of 4 tiles:

| Row | Tiles | Running total |
| --- | --- | --- |
| 1 | ■ ■ ■ ■ | 4 |
| 2 | ■ ■ ■ ■ | 8 |
| 3 | ■ ■ ■ ■ | 12 |

So **area of a rectangle = width × height**. A square is a rectangle with equal sides, so a square with side $s$ has area $s^2$. This is why the power of 2 is read "squared."

#### Step 2: A triangle is half of a rectangle

A **right triangle** is a triangle with one square corner, like the corner of a sheet of paper.

Cut the 4 by 3 rectangle from one corner to the opposite corner. You get two identical right triangles, so each has area $12 \div 2 = 6$.

For other triangles, pick one side as the **base**. The **height** is the straight distance from the opposite corner to the base, meeting it at a square corner. When that height line lands on the base, it splits the triangle into two right triangles. Each is half of its own small rectangle, so together:

$$
\text{area of a triangle} = \frac{\text{base} \times \text{height}}{2}
$$

The same formula also holds when the top corner leans out past the end of the base.

> [!question] Checkpoint 1  
> Find the area of a triangle with base 10 and height 4. Why is there a division by 2?

> [!check]- Answer & Why  
> $\frac{10 \times 4}{2} = 20$. The product $10 \times 4$ counts a whole rectangle, and the triangle fills half of it.

#### Step 3: Square root takes you from area back to side

A square has side 5, so its area is $25$. Now reverse the question: a square has area 25, so how long is its side? The answer is 5.

The **square root** of a number $A$, written $\sqrt{A}$, is the number that is zero or positive and gives $A$ when squared. So $\sqrt{25} = 5$.

- $(-5)^2$ is also 25, but $\sqrt{25}$ means only $5$. A side length cannot be negative.
- Not every square root is a whole number. Since $4^2 = 16$ and $5^2 = 25$, $\sqrt{20}$ is between 4 and 5. Writing $\sqrt{20}$ is an exact answer.

> [!question] Checkpoint 2  
> What is $\sqrt{49}$? Between which two neighboring whole numbers is $\sqrt{30}$?

> [!check]- Answer & Why  
> $\sqrt{49} = 7$ because $7^2 = 49$. $\sqrt{30}$ is between 5 and 6 because $5^2 = 25$ is below 30 and $6^2 = 36$ is above it.

#### Step 4: The area picture

In a right triangle, the two sides that form the square corner are the **legs**. The side across from that corner is the **hypotenuse**, which is the longest side.

Take four copies of a right triangle with legs 3 and 4. Place them inside a $7 \times 7$ square in two different ways.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" width="100%" role="img" font-family="sans-serif" font-size="15">  
<title>Two arrangements of four triangles in equal squares (svg_diagram)</title>  
<text x="146" y="16" text-anchor="middle" fill="currentColor">Arrangement 1</text>  
<text x="454" y="16" text-anchor="middle" fill="currentColor">Arrangement 2</text>  
<g stroke="currentColor" stroke-width="1.5">  
<polygon points="128,40 272,148 164,292 20,184" fill="`#e8a33d`" fill-opacity="0.45" />  
<g fill="`#4a90d9`" fill-opacity="0.35">  
<polygon points="20,40 128,40 20,184" />  
<polygon points="128,40 272,40 272,148" />  
<polygon points="272,148 272,292 164,292" />  
<polygon points="164,292 20,292 20,184" />  
<polygon points="436,40 580,40 580,148" />  
<polygon points="436,40 436,148 580,148" />  
<polygon points="328,148 436,148 436,292" />  
<polygon points="328,148 328,292 436,292" />  
</g>  
<g fill="`#e8a33d`" fill-opacity="0.45">  
<rect x="328" y="40" width="108" height="108" />  
<rect x="436" y="148" width="144" height="144" />  
</g>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="74" y="34">3</text>  
<text x="200" y="34">4</text>  
<text x="10" y="117">4</text>  
<text x="10" y="243">3</text>  
<text x="146" y="171">c² = 25</text>  
<text x="382" y="34">3</text>  
<text x="508" y="34">4</text>  
<text x="382" y="99">a² = 9</text>  
<text x="508" y="225">b² = 16</text>  
<text x="146" y="316">7 by 7</text>  
<text x="454" y="316">7 by 7</text>  
</g>  
</svg>

Here $a = 3$ and $b = 4$ are the legs, and $c$ is the hypotenuse.

**Why the middle shape in Arrangement 1 is a square:**

1. All four of its sides are hypotenuses, so they have equal length.
2. A right triangle has two sharp corners. Two copies fit together into a rectangle, which shows that one of each sharp corner together fills one square corner.
3. A straight edge has room for two square corners. At each point on the big square's edge, the two sharp corners use up one, leaving exactly one square corner for the middle shape.

**Why the orange areas match:**

|  | Arrangement 1 | Arrangement 2 |
| --- | --- | --- |
| Big square | 49 | 49 |
| Four triangles, 6 each | 24 | 24 |
| Orange area left over | $49 - 24 = 25$ | $49 - 24 = 25$ |
| What the orange is | one square, $c^2$ | two squares, $9 + 16$ |

So $c^2 = 9 + 16 = 25$, and $c = \sqrt{25} = 5$.

#### From numbers to the rule

Now let $a$ and $b$ stand for the legs of any right triangle. The big square has side $a + b$. Arrangement 1 says its area is the middle square plus four triangles:

$$
(a+b)^2 = c^2 + 4 \cdot \frac{ab}{2} = c^2 + 2ab
$$

Distribution, from your earlier unit, expands the left side:

$$
a^2 + 2ab + b^2 = c^2 + 2ab
$$

Subtract $2ab$ from both sides to keep the equation balanced:

$$
\boxed{a^2 + b^2 = c^2}
$$

This is the **Pythagorean theorem** (a *theorem* is a statement shown true by reasoning). In a right triangle, the squares on the two legs have the same total area as the square on the hypotenuse.

#### Step 5: Distance between two points

How far is it from $(1, 2)$ to $(4, 6)$? Draw a horizontal leg and a vertical leg. The slanted segment becomes a hypotenuse.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 320" width="320" style="max-width:100%;height:auto" role="img" font-family="sans-serif" font-size="14">  
<title>Distance as the hypotenuse of a right triangle on a grid (svg_diagram)</title>  
<path d="M80 20V300 M120 20V300 M160 20V300 M200 20V300 M240 20V300 M280 20V300 M40 260H280 M40 220H280 M40 180H280 M40 140H280 M40 100H280 M40 60H280 M40 20H280" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<path d="M40 20V300H280" stroke="currentColor" stroke-width="1.5" fill="none" />  
<path d="M80 220H200V60" stroke="`#4a90d9`" stroke-width="3" fill="none" />  
<path d="M80 220L200 60" stroke="`#e8a33d`" stroke-width="3" fill="none" />  
<path d="M188 220V208H200" stroke="currentColor" fill="none" />  
<g fill="currentColor">  
<circle cx="80" cy="220" r="4" />  
<circle cx="200" cy="60" r="4" />  
<text x="76" y="239" text-anchor="end">(1, 2)</text>  
<text x="208" y="55">(4, 6)</text>  
<text x="208" y="237">(4, 2)</text>  
<text x="140" y="238" text-anchor="middle">3</text>  
<text x="210" y="145">4</text>  
<text x="125" y="132">5</text>  
<text x="284" y="304">x</text>  
<text x="30" y="18">y</text>  
</g>  
</svg>

The horizontal leg is $4 - 1 = 3$. The vertical leg is $6 - 2 = 4$. The distance is $\sqrt{3^2 + 4^2} = 5$.

For points $(p, q)$ and $(r, s)$, with the same unit length on both axes:

$$
\text{distance} = \sqrt{(r-p)^2 + (s-q)^2}
$$

A difference may come out negative. A leg's length is its absolute value, and squaring gives the same result either way: $(-3)^2 = 3^2 = 9$.

```mermaid
flowchart LR
    A["Two points"] --> B["Subtract matching coordinates:<br/>two leg lengths"]
    B --> C["Square each leg:<br/>two areas"]
    C --> D["Add:<br/>area on the hypotenuse"]
    D --> E["Square root:<br/>area back to length"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: distance with negative coordinates

Find the distance from $(-2, 3)$ to $(4, -5)$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Horizontal difference | $4 - (-2) = 6$ | Gives the horizontal leg |
| 2. Vertical difference | $-5 - 3 = -8$ | Gives the vertical leg, of length 8 |
| 3. Square each | $6^2 = 36$, $(-8)^2 = 64$ | The theorem adds areas, not lengths |
| 4. Add | $36 + 64 = 100$ | This is the area of the square on the hypotenuse |
| 5. Square root | $\sqrt{100} = 10$ | Turns the area back into a side length |

**Sense check:** 10 is longer than either leg (6 and 8) and shorter than the detour $6 + 8 = 14$.

#### Worked example 2: finding a missing leg

A right triangle has hypotenuse 13 and one leg 5. Find the other leg, $b$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the theorem | $5^2 + b^2 = 13^2$ | 13 goes alone because it is the hypotenuse |
| 2. Evaluate powers | $25 + b^2 = 169$ | Order of operations |
| 3. Subtract 25 from both sides | $b^2 = 144$ | Isolates $b^2$ |
| 4. Square root | $b = 12$ | A length is not negative |

#### Faded example: your turn

> [!question] Complete the steps  
> Find the distance from $(2, -1)$ to $(-3, 11)$.
>
> 1. Horizontal difference: $-3 - 2 = -5$
> 2. Vertical difference: ______
> 3. Squares: ______ and ______
> 4. Sum: ______
> 5. Distance: ______

> [!check]- Answer & Why  
> 2. $11 - (-1) = 12$. Subtracting a negative adds.  
> 3. $(-5)^2 = 25$ and $12^2 = 144$. Squaring removes the sign.  
> 4. $25 + 144 = 169$. This is the area on the hypotenuse.  
> 5. $\sqrt{169} = 13$. This converts the area to a length.

#### Misconception repair: "$\sqrt{a^2 + b^2} = a + b$"

This is **false** whenever $a$ and $b$ are both positive. Test it with 3 and 4:

| Expression | Order of work | Result |
| --- | --- | --- |
| $\sqrt{3^2 + 4^2}$ | square, **add**, then root | $\sqrt{25} = 5$ |
| $\sqrt{3^2} + \sqrt{4^2}$ | square, root, then add | $3 + 4 = 7$ |

The square root sign groups everything under it, so you add *before* taking the root.

**The area reason:** a square with side $a + b$ has area $a^2 + b^2 + 2ab$. The $2ab$ is two $a \times b$ rectangles that the false rule adds in without saying so. In the picture, that is the area of the four triangles.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Without calculating a specific example, use the area picture to explain why the hypotenuse $c$ is shorter than $a + b$.

> [!check]- Answer & Why  
> A square of side $a + b$ holds the square of side $c$ **plus** four triangles. The triangles take up positive area, so $c^2$ is less than $(a+b)^2$. For positive lengths, a smaller square has a shorter side, so $c < a + b$.

> [!question] B. Apply it to a new case  
> A robot is at $(1, 1)$. Charger A is at $(7, 9)$ and charger B is at $(-11, 1)$.
>
> 1. Which charger is closer in a straight line?
> 2. Which is closer if the robot can move only horizontally and vertically?
> 3. Explain why the answers agree or differ.

> [!check]- Answer & Why
>
> 1. **A.** Its distance is $\sqrt{6^2 + 8^2} = 10$. B's distance is $\sqrt{(-12)^2 + 0^2} = 12$.
> 2. **B.** The route to A is $6 + 8 = 14$, while the route to B is $12 + 0 = 12$.
> 3. The route to A has two nonzero legs, so moving along them is longer than cutting straight across. B is directly to the side, so its straight path is already horizontal and nothing is saved.

**Ready to move on** means you can answer A in your own words and get all three parts of B. If A is difficult, revisit Step 4. If the arithmetic in B is difficult, revisit Worked example 1.

### Retention Anchors

**Core primitives**

| Idea | Rule | Meaning |
| --- | --- | --- |
| Rectangle area | width × height | count of unit squares |
| Triangle area | base × height ÷ 2 | half of a rectangle |
| Square root | $\sqrt{A}$ | side of a square with area $A$ |
| Pythagorean theorem | $a^2 + b^2 = c^2$ | leg squares fill the hypotenuse square |
| Distance | $\sqrt{(r-p)^2 + (s-q)^2}$ | the theorem applied to grid legs |

**Causal chain:** equal big squares → remove equal triangles → equal leftover areas → $a^2 + b^2 = c^2$ → distance between points.

**Boundary conditions**

- $a^2 + b^2 = c^2$ is used here for **right** triangles, with $c$ as the hypotenuse.
- $\sqrt{A}$ is zero or positive. For a signed number $a$, $\sqrt{a^2} = |a|$.
- The distance formula assumes both axes use the same unit length.
- If one leg is zero, the distance is simply the length of the other leg.
