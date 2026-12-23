## Lines, Vectors and the Dot Product

### Advance Organizer

**Where you are:** Chapter 0, unit 9 of the course's pre-training. You will meet two tools: a **line**, which describes a steady relationship between two quantities, and a **vector**, which is a list of numbers treated as one object. Later work on regression (fitting lines to data) uses both.

**Refreshers you will use:**

- **Simulation loop:** repeat a random trial many times, count the successes, then divide by the number of trials.
- **Arithmetic:** a negative times a negative is positive, and $\sqrt{25}=5$ because $5^2=25$.
- **Rearranging:** from $7 = b + 3$, subtract 3 from both sides to get $b = 4$.

Code here is Python 3.

> [!question] Entry Prediction  
> Write down both answers before reading on.
>
> 1. A bike rental costs 3 euros to unlock, plus 2 euros per hour. What do 4 hours cost, and how much does each extra hour add?
> 2. Take the lists $(3, 4)$ and $(4, -3)$. Multiply the first entries together, multiply the second entries together, then add. Is the result a list or a single number? Draw each list as an arrow (right, then up) from one starting point. What angle do you expect between them?

> [!check]- Answer & Why
>
> 1. $3 + 2\times4 = 11$ euros. Each extra hour adds 2 euros, however long you have already ridden. That constant increase is what makes the graph a straight line.
> 2. $3\times4 + 4\times(-3) = 12 - 12 = 0$, a **single number**. The arrows meet at a right angle. The sections below show why.

---

### Concrete-to-Abstract Model 1: Slope and intercept

**Concrete.** Tabulate the bike rental:

| hours $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| cost $y$ (euros) | 3 | 5 | 7 | 9 | 11 |

**Picture.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 295" width="100%" style="max-width:420px" role="img">  
<title>Line y = 3 + 2x (svg_diagram)</title>  
<text x="80" y="16" font-size="13" fill="currentColor">Line y = 3 + 2x (svg_diagram)</text>  
<line x1="50" y1="260" x2="355" y2="260" stroke="currentColor" />  
<line x1="50" y1="260" x2="50" y2="25" stroke="currentColor" />  
<line x1="50" y1="200" x2="330" y2="40" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="120,160 190,160 190,120" fill="none" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="5 3" />  
<circle cx="50" cy="200" r="5" fill="`#2563eb`" />  
<circle cx="120" cy="160" r="4" fill="`#2563eb`" />  
<circle cx="190" cy="120" r="4" fill="`#2563eb`" />  
<text x="58" y="217" font-size="12" fill="currentColor">intercept = 3</text>  
<text x="132" y="176" font-size="12" fill="currentColor">run = 1</text>  
<text x="196" y="144" font-size="12" fill="currentColor">rise = 2</text>  
<text x="46" y="276" font-size="11" fill="currentColor">0</text>  
<text x="117" y="276" font-size="11" fill="currentColor">1</text>  
<text x="187" y="276" font-size="11" fill="currentColor">2</text>  
<text x="257" y="276" font-size="11" fill="currentColor">3</text>  
<text x="327" y="276" font-size="11" fill="currentColor">4</text>  
<text x="300" y="290" font-size="11" fill="currentColor">x (hours)</text>  
<text x="8" y="30" font-size="11" fill="currentColor">y (€)</text>  
<text x="34" y="204" font-size="11" fill="currentColor">3</text>  
<text x="34" y="164" font-size="11" fill="currentColor">5</text>  
<text x="34" y="124" font-size="11" fill="currentColor">7</text>  
</svg>

**Abstract.** A (non-vertical) line is the rule

$$
y = \text{intercept} + \text{slope}\times x
$$

- The **intercept** is the value of $y$ when $x = 0$. Here it is 3 euros.
- The **slope** is the change in $y$ divided by the change in $x$ ("rise over run"). Here it is 2 euros per hour.

**Invariant** (the thing that never changes): pick *any* two points on the line and rise ÷ run gives the same slope. From hour 1 to hour 4, $(11-5)/(4-1) = 6/3 = 2$.

In code, a line is a function with inputs and a return value:

```python
def line(x, slope, intercept):
    return intercept + slope * x

for x in [0, 1, 2, 3]:
    print(x, line(x, 2, 3))
```

It prints the pairs `0 3`, `1 5`, `2 7`, `3 9`. To plot by hand, mark two of these points and rule a straight line through them. A third point checks your work.

### Worked → Faded Practice: Lines

**Worked example.** A line passes through $(2, 4)$ and $(6, 2)$. Find its rule.

| Step | Work | Why |
| --- | --- | --- |
| 1. Slope | $(2-4)/(6-2) = -2/4 = -0.5$ | Subtract in the **same order** on top and bottom |
| 2. Substitute a point | $4 = b + (-0.5)(2)$ | Every point on the line obeys the rule ($b$ is the intercept) |
| 3. Rearrange | $4 = b - 1$, so $b = 5$ | Solve for the one unknown |
| 4. Check the other point | $5 - 0.5\times6 = 2$ ✓ | Catches sign mistakes |

The rule is $y = 5 - 0.5x$. A negative slope means $y$ falls as $x$ rises.

> [!question] Faded step  
> A tank holds 6 litres and drains 1.5 litres per minute. Let $t$ be minutes and $y$ be litres left.
>
> 1. Intercept = ___ and slope = ___
> 2. Plot points at $t = 0, 2, 4$.
> 3. What does the rule give at $t = 6$, and do you believe it?

> [!check]- Answer & Why
>
> 1. Intercept 6 (the amount at $t=0$), slope $-1.5$ litres per minute (negative because water leaves).
> 2. $(0, 6)$, $(2, 3)$, $(4, 0)$.
> 3. The arithmetic gives $-3$ litres, which is impossible. The line describes the tank only for $0 \le t \le 4$. A rule that fits one range can fail outside it.

### Misconception repair: "The slope is the angle in degrees"

It is not. Slope is a **rate with units**.

Measure the same rental in minutes. The price per minute is $2/60$, so the slope becomes about $0.033$ euros per minute. After 60 minutes you still pay $3 + 2 = 5$ euros. The rentals are identical, but the slope number changed because the unit of $x$ changed.

The *drawn* angle also changes if you stretch either axis. Even when both axes use the same scale, slope 1 looks like $45^\circ$ while slope 2 looks like about $63^\circ$, not $90^\circ$.

---

### Concrete-to-Abstract Model 2: Vectors

**Concrete.** You buy 2 coffees, 3 loaves and 1 jar of jam. Write the quantities as $(2, 3, 1)$, in the order (coffee, bread, jam).

A **vector** is an ordered list of numbers. "Ordered" means each position has a fixed meaning, so $(2,3,1)$ and $(3,2,1)$ are different shopping orders.

With two entries, you can draw a vector as an arrow from the point $(0,0)$: the first entry says how far right (negative means left), and the second how far up (negative means down).

### Concrete-to-Abstract Model 3: Dot product and length

**Concrete.** Prices in euros are $(4, 1, 5)$, in the same order. The bill is

$$
2\times4 + 3\times1 + 1\times5 = 16
$$

**Structure.**

```mermaid
flowchart LR
    q["quantities (2, 3, 1)"] --> m["multiply matching positions"]
    p["prices (4, 1, 5)"] --> m
    m --> l["in-between list (8, 3, 5)"]
    l --> s["add every entry"]
    s --> r["dot product = 16<br/>one number"]
```

**Abstract.** For two vectors $u$ and $v$ that each have $n$ entries, the **dot product** is

$$
u\cdot v = \sum_{i=1}^{n} u_i v_i
$$

Here $u_i$ means "entry number $i$ of $u$". The summation sign is the familiar accumulator loop:

```python
def dot(u, v):
    if len(u) != len(v):
        raise ValueError("vectors must have equal length")
    total = 0
    for i in range(len(u)):
        total = total + u[i] * v[i]
    return total
```

The `raise` line stops the program with an error message. **The two vectors must have the same number of entries**, because every quantity needs exactly one matching price.

#### Length of an arrow

For $(3, 4)$, walk 3 right and 4 up. The arrow is the long side of a right triangle. The **Pythagorean theorem** says the long side squared equals the sum of the other two sides squared: $3^2 + 4^2 = 25$, so the length is $5$.

Notice that $3^2+4^2$ is the vector dotted with itself. So we define the **length**, written $\lVert v\rVert$, as

$$
\lVert v\rVert = \sqrt{v\cdot v}
$$

```python
def length(v):
    return dot(v, v) ** 0.5   # power 0.5 means square root

print(dot([3, 4], [4, -3]))            # 0
print(length([3, 4]), length([4, -3])) # 5.0 5.0
```

⚠️ **Two meanings of "length".** Python's `len([3, 4])` is `2`, the *number of entries*. The arrow's geometric length is `5.0`.

### Why a zero dot product means a right angle

Two arrows are **perpendicular** when they meet at a right angle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 235" width="100%" style="max-width:360px" role="img">  
<title>Perpendicular arrows (svg_diagram)</title>  
<text x="8" y="14" font-size="12" fill="currentColor">Perpendicular arrows (svg_diagram)</text>  
<line x1="60" y1="130" x2="135" y2="30" stroke="`#2563eb`" stroke-width="3" />  
<line x1="60" y1="130" x2="160" y2="205" stroke="`#16a34a`" stroke-width="3" />  
<line x1="160" y1="205" x2="135" y2="30" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="68.4,118.8 79.6,127.2 71.2,138.4" fill="none" stroke="currentColor" />  
<circle cx="135" cy="30" r="4" fill="`#2563eb`" />  
<circle cx="160" cy="205" r="4" fill="`#16a34a`" />  
<circle cx="60" cy="130" r="3" fill="currentColor" />  
<text x="142" y="32" font-size="12" fill="currentColor">u = (3, 4), length 5</text>  
<text x="150" y="224" font-size="12" fill="currentColor">v = (4, −3), length 5</text>  
<text x="157" y="115" font-size="12" fill="currentColor">u − v, length √50</text>  
<text x="24" y="134" font-size="12" fill="currentColor">(0,0)</text>  
</svg>

The dashed third side connects the two arrow tips. Its numbers come from subtracting entry by entry:

$$
u - v = (3-4,\; 4-(-3)) = (-1, 7)
$$

Its length squared is $(-1)^2 + 7^2 = 50$, which equals $25 + 25$. The three sides satisfy Pythagoras. The theorem also works in reverse: **if** the sides satisfy it, the angle is a right angle.

**In general**, for two entries, expand each square using $(a-b)^2 = a^2 - 2ab + b^2$ and regroup:

$$
\lVert u-v\rVert^2 = \lVert u\rVert^2 + \lVert v\rVert^2 - 2\,(u\cdot v)
$$

The only thing separating this from Pythagoras is the last term. It vanishes exactly when $u\cdot v = 0$.

| Dot product (both arrows non-zero) | Angle between arrows |
| --- | --- |
| positive | smaller than a right angle |
| zero | exactly a right angle |
| negative | larger than a right angle |

### Worked → Faded Practice: Dot products

**Worked example.** Are $(2, 1)$ and $(-3, 6)$ perpendicular, and how long is each?

1. Check the sizes: both have 2 entries, so the dot product is defined.
2. Dot: $2\times(-3) + 1\times6 = -6 + 6 = 0$.
3. Interpret: neither vector is all zeros, so they are perpendicular.
4. Lengths: $\sqrt{4+1}=\sqrt5 \approx 2.24$ and $\sqrt{9+36}=\sqrt{45}\approx 6.71$. Lengths need not match for a right angle.

> [!question] Faded step  
> Let $a = (2, -1, 4)$ and $b = (3, 2, -1)$.
>
> 1. Matching products: (___, ___, ___)
> 2. $a\cdot b$ = ___
> 3. $\lVert a\rVert$ = ___ and $\lVert b\rVert$ = ___
> 4. Perpendicular?

> [!check]- Answer & Why
>
> 1. $(6, -2, -4)$
> 2. $6 - 2 - 4 = 0$. You must add; the list in step 1 is only a halfway point.
> 3. $\sqrt{4+1+16}=\sqrt{21}$ and $\sqrt{9+4+1}=\sqrt{14}$.
> 4. Yes. Three-entry vectors are arrows in 3D space. With four or more entries you cannot draw them, and "perpendicular" is *defined* as dot product zero.

### Misconception repair: "The dot product of two vectors is a vector"

For $(1,2,3)$ and $(4,5,6)$, the list $(4, 10, 18)$ is **not** the dot product. The dot product is $4+10+18 = 32$. Two lists go in and **one number** comes out. This is why "equals zero" can be tested with a single comparison.

### Boundary conditions: where the rules break

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Vertical line, such as $x = 2$ | Run is 0, so slope would divide by zero | Write it as $x = 2$ |
| Vectors with different numbers of entries | No matching partner for some entries | Treat it as an error |
| All-zero vector | Its dot product with anything is 0, but it has no direction | Do not claim an angle |
| Decimals in code | Tiny rounding errors: `dot([0.1, 0.3], [3, -1])` gives about `5.6e-17` (0.000…056), not 0 | Treat very small values as zero, e.g. `abs(d) < 1e-9` for numbers near size 1 |

> [!question] Code audit  
> Someone replaces the loop with `return sum(a * b for a, b in zip(u, v))` and deletes the length check. (`zip` walks two lists in step.) What does `dot([2, 3, 1], [4, 1])` return?

> [!check]- Answer & Why  
> It returns `11`, from $2\times4 + 3\times1$. `zip` stops at the end of the shorter list, so the third quantity is silently ignored. A wrong number with no error is worse than a crash, so keep the check.

---

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Produce a line  
> Find the slope and intercept of the line through $(1, 7)$ and $(5, -1)$. Name two points you would use to plot it.

> [!check]- Answer & Why  
> Slope $= (-1-7)/(5-1) = -8/4 = -2$. Substitute $(1,7)$: $7 = b - 2$, so $b = 9$. The rule is $y = 9 - 2x$. You could plot $(0, 9)$ and $(5,-1)$. Check: $9 - 10 = -1$ ✓.

> [!question] 2. Explain the cause  
> A classmate says: "For $(2,0)$ and $(0,5)$, the dot product is $(0,0)$, so they are perpendicular." Fix the error, then explain *why* the correct result implies a right angle.

> [!check]- Answer & Why  
> The dot product is the single number $2\times0 + 0\times5 = 0$, not $(0,0)$. When it is zero, the term $-2(u\cdot v)$ disappears, leaving $\lVert u-v\rVert^2 = \lVert u\rVert^2+\lVert v\rVert^2$. Here that is $29 = 4 + 25$. The triangle satisfies Pythagoras, so its angle at $(0,0)$ is a right angle.

> [!question] 3. Transfer to data  
> For the data $3, 5, 10$:
>
> 1. Write the vector $d$ of deviations from the mean.
> 2. Compute $d\cdot(1,1,1)$.
> 3. Will this result happen for other data? Why?
> 4. Express the variance (average squared deviation) using a dot product.

> [!check]- Answer & Why
>
> 1. The mean is 6, so $d = (-3, -1, 4)$.
> 2. $-3 - 1 + 4 = 0$.
> 3. Always. Dotting with all ones adds up the deviations. That sum is (sum of data) − $n\times$ mean, which is zero because the mean is (sum of data)/$n$. So whenever $d$ is not all zeros, it is perpendicular to the all-ones vector.
> 4. Variance $= (d\cdot d)/n = 26/3 \approx 8.67$. The standard deviation is therefore $\lVert d\rVert/\sqrt n \approx 2.94$, a length in disguise.

> [!question] 4. Write a simulation loop unaided  
> Draw vectors $v$ whose two entries are each a random whole number from $-2$ to $2$, all equally likely and independent.
>
> 1. By reasoning, find the exact probability that $v\cdot(2,-1) = 0$.
> 2. Write a seeded loop that estimates it. (`random.randint(-2, 2)` can return both end values.)

> [!check]- Answer & Why
>
> 1. We need $2x - y = 0$, so $y = 2x$. The possibilities are $(-1,-2)$, $(0,0)$ and $(1,2)$, giving $3/25 = 0.12$.
> 2. This uses the `dot` function above:
>
> 
>
```python
import random

random.seed(11)
trials = 100000
hits = 0
for trial in range(trials):
    v = [random.randint(-2, 2), random.randint(-2, 2)]
    if dot([2, -1], v) == 0:
        hits = hits + 1
print(hits / trials)
```
>
> The printed relative frequency should be close to 0.12, not exactly equal, because the draws are random. One of the three "hits" is $(0,0)$, which has no direction. The probability of a *genuine* right angle is $2/25 = 0.08$. Exact `== 0` is safe here because all entries are whole numbers.

---

### Retention Anchors

**Core primitives**

- Line: $y = \text{intercept} + \text{slope}\times x$
- Vector: an ordered list in which each position has a meaning
- Dot product: multiply matching entries, then add, giving **one number**
- Length: $\lVert v\rVert = \sqrt{v\cdot v}$

**Causal edges**

- Constant change in $y$ per unit of $x$ → straight line
- Changed units → changed slope number, same relationship
- $u\cdot v = 0$ → Pythagoras holds for $u$, $v$, $u-v$ → right angle

**Boundary conditions**

- Vertical lines have no slope.
- Dot products need equal numbers of entries.
- The zero vector has no direction.
- Rounded decimals need a tolerance.
- A line that fits one range may fail outside it.
