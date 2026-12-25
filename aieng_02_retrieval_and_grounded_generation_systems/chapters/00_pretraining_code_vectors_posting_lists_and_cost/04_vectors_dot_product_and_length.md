## Vectors, Dot Product, and Length

### Advance Organizer

**Where you are:** Chapter 0, Unit 4. In ch00.it03 you read $\sum$ as a loop that adds, and used a ratio to compare two quantities by dividing.

**The problem:** a document, a request, or a place on a map can be described by *several* numbers at once. You need a repeatable way to ask two questions:

- How big is one list of numbers?
- How do two lists line up with each other?

Later units compare a request with a document by comparing two such lists.

**Three reminders before you start:**

- **Squaring** means multiplying a number by itself: $3^2 = 3 \times 3 = 9$.
- A **square root** undoes squaring: $\sqrt{25} = 5$ because $5 \times 5 = 25$.
- **Signs:** a negative times a positive is negative, and a negative times a negative is positive.

> [!question] Entry Prediction  
> Here is a scoring rule for two pairs of numbers: **first × first + second × second**.
>
> Take $a = (1, 0)$, $b = (10, 10)$, and $c = (2, 0)$. Picture each as an arrow from one starting dot: go right by the first number, then up by the second.
>
> 1. Which scores higher against $a$: $b$ or $c$?
> 2. Which arrow points more nearly the same way as $a$?
>
> Commit to both answers before opening the block.

> [!check]- Answer & Why
>
> 1. $b$ scores higher: $1 \times 10 + 0 \times 10 = 10$, while $c$ gets $1 \times 2 + 0 \times 0 = 2$.
> 2. $c$ points more alike. It points exactly the same way as $a$ (straight right). $b$ points diagonally, halfway between right and up.
>
> So the higher score did **not** go to the better-aligned arrow. The rest of the unit explains why.

### Concrete-to-Abstract Model

#### Concrete: scoring a memo

A records clerk rates each item on two topics, always in the order **(leave, budget)**.

- A request is rated $q = (2, 1)$.
- A memo is rated $d = (3, 4)$.

To score the match, multiply the ratings for the *same* topic, then add:

| Topic | Request | Memo | Product |
| --- | --- | --- | --- |
| leave | 2 | 3 | 6 |
| budget | 1 | 4 | 4 |
| **Total** |  |  | **10** |

Why multiply? A topic adds to the score only when both items have some of it. If either rating is 0, that topic adds 0.

Each rating list is a **vector**: an *ordered* list of numbers. Order matters, because $(3, 4)$ means 3 on leave and 4 on budget, while $(4, 3)$ means the reverse. Each position is called a **dimension**, so these vectors have 2 dimensions.

#### Representational: vectors as arrows

A 2-dimensional vector can be drawn as an arrow: first number to the right, second number up. Negative numbers go left or down.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 320" width="420" height="320" role="img" aria-label="Arrows for memo d = (3, 4) and request q = (2, 1), with a right triangle showing that d has length 5">  
<title>Vectors as arrows (svg_diagram)</title>  
<rect width="420" height="320" fill="`#ffffff`" />  
<text x="12" y="22" font-size="14" fill="`#111111`">Vectors as arrows (svg_diagram)</text>  
<line x1="60" y1="280" x2="340" y2="280" stroke="`#777777`" />  
<line x1="60" y1="280" x2="60" y2="45" stroke="`#777777`" />  
<text x="345" y="284" font-size="13" fill="`#111111`">leave</text>  
<text x="38" y="40" font-size="13" fill="`#111111`">budget</text>  
<line x1="60" y1="280" x2="210" y2="280" stroke="`#111111`" stroke-width="2" stroke-dasharray="5,4" />  
<line x1="210" y1="280" x2="210" y2="80" stroke="`#111111`" stroke-width="2" stroke-dasharray="5,4" />  
<rect x="198" y="268" width="12" height="12" fill="none" stroke="`#111111`" />  
<text x="112" y="300" font-size="13" fill="`#111111`">3 right</text>  
<text x="218" y="185" font-size="13" fill="`#111111`">4 up</text>  
<line x1="60" y1="280" x2="210" y2="80" stroke="`#1f5fbf`" stroke-width="3" marker-end="url(#u4-blue)" />  
<line x1="60" y1="280" x2="160" y2="230" stroke="`#b35400`" stroke-width="3" marker-end="url(#u4-orange)" />  
<text x="218" y="78" font-size="13" fill="`#1f5fbf`">d = (3, 4)</text>  
<text x="80" y="165" font-size="13" fill="`#1f5fbf`">length 5</text>  
<text x="140" y="264" font-size="13" fill="`#b35400`">q = (2, 1)</text>  
</svg>

#### Length comes from Pythagoras

The arrow for $(3, 4)$ is the long side of a right triangle (a triangle with one square corner). Pythagoras says that the long side squared equals the sum of the other two sides squared:

$$
\text{length}^2 = 3^2 + 4^2 = 25, \qquad \text{length} = \sqrt{25} = 5
$$

Squares are never negative, so $(-3, -4)$ also has length 5. It is the same size, pointing the opposite way.

**Three dimensions:** for $(2, 3, 6)$, use Pythagoras twice.

1. The flat diagonal across the first two numbers is $\sqrt{2^2 + 3^2} = \sqrt{13}$.
2. That diagonal and the height 6 form another right triangle: $\sqrt{13 + 6^2} = \sqrt{49} = 7$.

The pattern is to square every number, add, and take the square root. We use the same rule for any number of dimensions, even when we cannot draw it. Another word for length is **norm**, written $\lVert a \rVert$.

#### Abstract: the two rules

Write $a = (a_1, a_2, \ldots, a_d)$, where $a_i$ is the number in position $i$ and $d$ is the number of dimensions.

The **dot product** is the multiply-matching-positions-and-add score:

$$
a \cdot b = \sum_{i=1}^{d} a_i b_i
$$

The **length** is:

$$
\lVert a \rVert = \sqrt{\sum_{i=1}^{d} a_i^2} = \sqrt{a \cdot a}
$$

```mermaid
flowchart TD
    A["Vector a"] --> P["Pair matching positions of a and b"]
    B["Vector b"] --> P
    P --> M["Multiply within each pair"]
    M --> S["Add the products"]
    S --> D["Dot product: one number"]
    A --> Q["Dot a with itself"]
    Q --> R["Take the square root"]
    R --> L["Length of a: one number"]
```

**Invariant:** a dot product takes two vectors with the *same* number of dimensions and returns *one* number.

#### The sign rule: reading the angle

The **angle** between two arrows is the opening between them when both start at the same dot. It is 0° when they point the same way, 90° (a square corner) when they are perpendicular, and 180° when they point opposite ways.

Fix $a = (2, 1)$. Turning it a quarter turn gives $(-1, 2)$, and:

$$
a \cdot (-1, 2) = (2)(-1) + (1)(2) = 0
$$

The arrows whose dot product with $a$ is zero lie on one straight line through the start, at 90° to $a$. The score changes smoothly as the other arrow's tip moves, so it can switch between positive and negative only by crossing that line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 330" width="400" height="330" role="img" aria-label="A line at 90 degrees to vector a splits the plane into a positive side containing a and a negative side">  
<title>Sign of the dot product (svg_diagram)</title>  
<rect width="400" height="330" fill="`#ffffff`" />  
<polygon points="130,30 400,30 400,310 270,310" fill="`#e3f3e3`" />  
<polygon points="0,30 130,30 270,310 0,310" fill="`#fbe6e6`" />  
<text x="12" y="20" font-size="14" fill="`#111111`">Sign of the dot product (svg_diagram)</text>  
<line x1="130" y1="30" x2="270" y2="310" stroke="`#111111`" stroke-dasharray="6,4" />  
<line x1="200" y1="170" x2="300" y2="120" stroke="`#1f5fbf`" stroke-width="4" marker-end="url(#u4-a)" />  
<line x1="200" y1="170" x2="250" y2="70" stroke="`#111111`" stroke-width="2" marker-end="url(#u4-b)" />  
<line x1="200" y1="170" x2="150" y2="70" stroke="`#111111`" stroke-width="2" marker-end="url(#u4-b)" />  
<line x1="200" y1="170" x2="100" y2="170" stroke="`#111111`" stroke-width="2" marker-end="url(#u4-b)" />  
<text x="306" y="118" font-size="13" fill="`#1f5fbf`">a = (2, 1)</text>  
<text x="256" y="66" font-size="13" fill="`#111111`">(1, 2): +4</text>  
<text x="142" y="66" font-size="13" text-anchor="end" fill="`#111111`">(-1, 2): 0</text>  
<text x="55" y="192" font-size="13" fill="`#111111`">(-2, 0): -4</text>  
<text x="300" y="280" font-size="13" fill="`#111111`">positive side</text>  
<text x="30" y="280" font-size="13" fill="`#111111`">negative side</text>  
<text x="276" y="304" font-size="13" fill="`#111111`">zero line</text>  
</svg>

| Angle between $a$ and $b$ | Sign of $a \cdot b$ |
| --- | --- |
| Less than 90° | Positive |
| Exactly 90° | Zero |
| More than 90° | Negative |

This rule also holds in higher dimensions. One special case: the **zero vector**, such as $(0, 0)$, has length 0 and no direction. Its dot product is 0 with everything, and no angle is defined.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: by hand

Take $a = (3, -4)$ and $b = (5, 2)$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Check dimensions | Both have 2 | Every position needs a partner |
| 2. Multiply pairs | $3 \times 5 = 15$ and $(-4) \times 2 = -8$ | Matching positions only |
| 3. Add | $15 + (-8) = 7$ | This is the dot product |
| 4. Read the sign | $7 > 0$, so the angle is under 90° | Positive side of the zero line |
| 5. Length of $a$ | $\sqrt{9 + 16} = 5$ | Square, add, root |
| 6. Length of $b$ | $\sqrt{25 + 4} = \sqrt{29} \approx 5.39$ | Same rule |

#### Worked example: in code, for any number of dimensions

```python
def dot(a, b):
    if len(a) != len(b):
        raise ValueError("vectors need the same number of positions")
    total = 0
    for i in range(len(a)):
        total += a[i] * b[i]
    return total

def length(a):
    return dot(a, a) ** 0.5

a = [3, -4]
b = [5, 2]
print(dot(a, b))    # 7
print(length(a))    # 5.0
print(length(b))    # about 5.385
```

- `len(a)` is the number of dimensions.
- `range(len(a))` visits each position. Python counts from 0, while the formula counts from 1.
- `total` is the running accumulator, which is what $\sum$ describes.
- `raise ValueError(...)` stops the script with an error message. Without the check, a longer `b` would have its extra numbers silently ignored.
- `** 0.5` takes the square root.

#### Faded step 1: by hand in 4 dimensions

> [!question] Fill the blanks  
> Let $a = (1, 2, 0, -2)$ and $b = (4, -1, 7, 1)$.
>
> 1. Products: $4$, ___, ___, ___
> 2. Dot product: ___
> 3. Angle between them: ___
> 4. $\lVert a \rVert = \sqrt{1 + 4 + \_\_ + \_\_} =$ ___

> [!check]- Answer & Why
>
> 1. The products are $4, -2, 0, -2$.
> 2. The dot product is $4 - 2 + 0 - 2 = 0$.
> 3. The angle is 90°. Both vectors are nonzero, and a zero dot product means perpendicular.
> 4. $\sqrt{1 + 4 + 0 + 4} = \sqrt{9} = 3$.
>
> The 7 in $b$ had no effect on the dot product because its partner in $a$ is 0. Also, $(-2)^2 = +4$, so negative entries still add to length.

#### Faded step 2: the code

> [!question] Complete `length` without calling `dot`
>
> 
>
```python
def length(a):
    total = 0
    for i in range(len(a)):
        total += ______
    return ______
```

> [!check]- Answer & Why  
> The blanks are `a[i] * a[i]` and `total ** 0.5`.
>
> Each number is multiplied by itself because Pythagoras adds squares. The root comes **after** the loop. Returning `total` alone would give 25 for $(3, 4)$, which is the length squared.

#### Misconception repair: "A larger dot product always means the vectors point more alike"

**The failure case.** A script ranks items by dot product. The request is only about leave: $q = (1, 0)$.

| Item | Vector (leave, budget) | Dot with $q$ | Length | Angle from $q$ |
| --- | --- | --- | --- | --- |
| Short note | $(2, 0)$ | 2 | 2 | 0° |
| Long report | $(6, 8)$ | 6 | 10 | about 53° |
| Report, ratings doubled | $(12, 16)$ | 12 | 20 | about 53° |

The script puts the report, which is mostly about budget, above the note that is entirely about leave.

**Why it happens.** Look at the last two rows. Doubling every number in the report doubles every product, so the dot product doubles. The arrow gets longer but points exactly the same way.

**Repair.** A dot product mixes two things: **how the directions relate** and **how long the arrows are**.

- The **sign** tells you which side of 90° you are on.
- The **size** alone does not tell you which of two vectors is closer in direction.

The next unit takes up how to separate direction from length.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate says: "Item X scored 40 and item Y scored 12 against the same request, so X points closer to the request's direction."
>
> Explain why this does not follow. Then give your own counterexample using $q = (0, 1)$.

> [!check]- Answer & Why  
> The dot product grows with length as well as with agreement in direction. A long vector at a wide angle can outscore a short vector at a narrow angle.
>
> One counterexample: $X = (30, 40)$ scores 40 and points about 37° away from $q$. $Y = (0, 12)$ scores 12 and points exactly along $q$. Your numbers may differ. A valid example needs the higher scorer to have the wider angle.

> [!question] Apply it somewhere new  
> A film app rates taste and films in the order **(action, romance, documentary)**. A negative taste number means dislike. A viewer is $v = (2, -1, 0)$.
>
> - $F = (1, 3, 5)$
> - $G = (3, 0, 4)$
> - $K = (1, -0.5, 0)$
>
> 1. Compute each dot product with $v$.
> 2. Which films are less than, or more than, 90° from $v$?
> 3. Compute the lengths of $G$ and $K$.
> 4. $K$ is exactly half of $v$. Does the top-scoring film point most like the viewer's taste?

> [!check]- Answer & Why
>
> 1. $v \cdot F = 2 - 3 + 0 = -1$. $v \cdot G = 6 + 0 + 0 = 6$. $v \cdot K = 2 + 0.5 + 0 = 2.5$.
> 2. $F$ is more than 90° away (negative). $G$ and $K$ are less than 90° away (positive).
> 3. $\lVert G \rVert = \sqrt{9 + 0 + 16} = 5$. $\lVert K \rVert = \sqrt{1 + 0.25 + 0} = \sqrt{1.25} \approx 1.12$.
> 4. No. $G$ scores highest, but $K$ points in exactly the same direction as $v$ (0°), and $G$ does not. $G$ is much longer, which raises its score.

### Retention Anchors

**Core primitives**

- **Vector:** an ordered list of numbers, where each position keeps its meaning.
- **Dot product:** multiply matching positions, then add. The result is one number.
- **Length (norm):** square each number, add, then take the square root.

**Causal edges**

- Pythagoras → length is $\sqrt{a \cdot a}$.
- Angle under, at, or over 90° → dot product positive, zero, or negative.
- One vector made $k$ times longer (with $k$ positive) → dot product multiplied by $k$, with no change in direction.

**Boundary conditions**

- Both vectors need the same number of dimensions, with positions in the same order.
- The zero vector has no direction, so its zero dot product says nothing about 90°.
- A bigger dot product does not by itself mean a smaller angle.
