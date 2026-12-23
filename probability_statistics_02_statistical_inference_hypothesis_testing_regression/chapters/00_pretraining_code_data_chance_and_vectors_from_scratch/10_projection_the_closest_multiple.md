## Projection: the Closest Multiple

### Advance Organizer

**Where this fits.** In *Lines, Vectors and the Dot Product* you saw that a vector is an ordered list of numbers, and you computed lengths and dot products. This unit uses them to answer one question:

> Using only stretched or shrunk copies of one arrow, how close can you get to a target point?

The same move answers "which single number best stands in for this list?", as you will see in the exit check. You will find the answer by trying values first, and only then use a formula.

**Two tools to refresh before starting** (each works entry by entry):

| Operation | Meaning | Example |
| --- | --- | --- |
| Number times vector (a **multiple**) | Multiply every entry | $3\times[2,1]=[6,3]$ |
| Vector minus vector | Subtract matching entries | $[3,4]-[2,1]=[1,3]$ |

The **zero vector** is the list of all zeros, such as $[0,0]$. In a drawing, a list $[3,4]$ is the point 3 units right and 4 units up from the start $[0,0]$, or the arrow from the start to that point.

---

> [!question] Entry Prediction  
> A straight road leaves the start $[0,0]$ in the direction $a=[2,1]$. A hut stands at $b=[3,4]$. You want the **shortest** straight pipe from the hut to the road.
>
> Every point on the road is $t\times a$ for some number $t$. Which $t$ gives the shortest pipe?
>
> - A) $t=1$
> - B) $t=1.5$, the road point directly below the hut
> - C) $t=2$
> - D) Some other value
>
> Write down your letter and one reason.

> [!check]- Answer & Why  
> **C.** The pipe to $t=2$ has length $\sqrt5\approx 2.24$. The pipe straight down ($t=1.5$) has length $2.5$. "Down" is a direction taken from the page, and it takes no account of which way the road runs. The trial below shows this.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (try values of $t$)

For each $t$:

1. Find the road point $t\,a$.
2. Find what is left over, $b - t\,a$. This is the arrow from the road point to the hut.
3. Measure its squared length, which is the dot product of the leftover with itself.

Squared length is enough for comparing, because the shorter pipe also has the smaller square.

| $t$ | Road point $t\,a$ | Leftover $b-t\,a$ | Squared length |
| --- | --- | --- | --- |
| 0 | $[0,0]$ | $[3,4]$ | 25 |
| 1 | $[2,1]$ | $[1,3]$ | 10 |
| 1.5 | $[3,1.5]$ | $[0,2.5]$ | 6.25 |
| **2** | $[4,2]$ | $[-1,2]$ | **5** |
| 2.5 | $[5,2.5]$ | $[-2,1.5]$ | 6.25 |
| 3 | $[6,3]$ | $[-3,1]$ | 10 |

The squared length falls, bottoms out at $t=2$, then rises.

#### Step 2: Run it yourself

This script repeats the trial with finer steps near 2. It also prints the dot product of the leftover with the road direction. Before reading the output, guess what that last number does near the best $t$.

```python
a = [2, 1]   # direction of the road
b = [3, 4]   # position of the hut

def dot(u, v):
    total = 0
    for i in range(len(u)):
        total = total + u[i] * v[i]
    return total

for t in [0, 1, 1.5, 1.9, 2, 2.1, 2.5, 3]:
    r = [b[0] - t * a[0], b[1] - t * a[1]]   # hut minus point on road
    print(t, round(dot(r, r), 2), round(dot(r, a), 2))
```

Printed output (columns: $t$, squared length, leftover · $a$):

```plaintext
0 25 10
1 10 5
1.5 6.25 2.5
1.9 5.05 0.5
2 5 0
2.1 5.05 -0.5
2.5 6.25 -2.5
3 10 -5
```

**The pattern:** at the shortest pipe, the dot product is exactly **0**. Before that point it is positive, and after it, negative.

#### Step 3: Representational (the picture)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 300" width="100%" style="max-width:420px" role="img">  
<title>Closest point on a road to a hut (svg_diagram)</title>  
<line x1="40" y1="270" x2="390" y2="95" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="270" x2="140" y2="220" stroke="`#2b7bd6`" stroke-width="5" />  
<polygon points="140,220 126,221 131,231" fill="`#2b7bd6`" />  
<line x1="190" y1="70" x2="240" y2="170" stroke="`#1f9d55`" stroke-width="3" />  
<line x1="190" y1="70" x2="190" y2="195" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="250.7,164.6 245.3,153.9 234.6,159.3" fill="none" stroke="currentColor" stroke-width="1.5" />  
<circle cx="40" cy="270" r="4" fill="currentColor" />  
<circle cx="190" cy="70" r="5" fill="currentColor" />  
<circle cx="240" cy="170" r="5" fill="`#1f9d55`" />  
<circle cx="190" cy="195" r="4" fill="`#d9480f`" />  
<g font-size="13" fill="currentColor">  
<text x="30" y="290">start</text>  
<text x="92" y="262">a = [2,1]</text>  
<text x="198" y="64">hut b = [3,4]</text>  
<text x="224" y="115">shortest leftover r</text>  
<text x="250" y="190">closest point 2a = [4,2]</text>  
<text x="182" y="135" text-anchor="end">straight down</text>  
<text x="182" y="151" text-anchor="end">(longer)</text>  
<text x="360" y="88">road</text>  
</g>  
</svg>

*Figure (svg_diagram): the shortest leftover meets the road at a right angle. The straight-down segment does not.*

#### Step 4: Abstract (name it, then compute it)

Three new ideas, all visible in the picture:

- **Projection of $b$ onto $a$:** the multiple of $a$ closest to $b$. Here it is the point $[4,2]$. The number $t=2$ is its **multiplier**.
- **Residual vector:** what is left over, $r = b - (\text{projection})$. Here $r=[-1,2]$.
- **Orthogonality at the closest point:** **orthogonal** means perpendicular (at a right angle), and we test it with $r\cdot a = 0$.

Now turn that test into a formula. We want the $t$ that satisfies

$$
(b - t\,a)\cdot a = 0
$$

A dot product can be split across a subtraction, because it is just multiplying entries and adding:

$$
b\cdot a \;-\; t\,(a\cdot a) = 0
$$

Rearrange for $t$:

$$
\boxed{t=\frac{b\cdot a}{a\cdot a}}\qquad \text{projection}=t\,a\qquad r=b-t\,a
$$

**Worked check:** $b\cdot a = 3(2)+4(1)=10$ and $a\cdot a = 4+1=5$, so $t=10/5=2$. This matches the trial.

#### Faded Example

> [!question] Faded Example: you finish it  
> Let $a=[1,3]$ and $b=[5,5]$.
>
> 1. *(Done for you)* $b\cdot a = 5(1)+5(3)=20$ and $a\cdot a = 1+9=10$.
> 2. Find $t$ and the projection.
> 3. Find $r$, check that it is orthogonal to $a$, and give its squared length.

> [!check]- Answer & Why  
> 2. $t=20/10=2$, so the projection is $2\times[1,3]=[2,6]$.  
> 3. $r=[5,5]-[2,6]=[3,-1]$. Then $r\cdot a = 3(1)+(-1)(3)=0$. Squared length is $9+1=10$.
>
> **Why check $r\cdot a$:** it catches arithmetic slips. A nonzero result means the point you found is not the closest one.

---

### First-Principles Mechanism & Misconceptions

#### Why does "dot product zero" mean "right angle"?

Take two nonzero arrows $u$ and $v$ from the same point. The third side of the triangle they form is $u-v$. Multiplying out entry by entry gives:

$$
\text{length}(u-v)^2=\text{length}(u)^2+\text{length}(v)^2-2\,(u\cdot v)
$$

The Pythagorean rule (the two shorter sides' squares add to the longest side's square) holds **exactly** when the angle between $u$ and $v$ is a right angle. That happens exactly when the extra term $-2(u\cdot v)$ is zero.

#### Why is the perpendicular leftover the shortest?

Suppose $r$ is the leftover with $r\cdot a=0$. Now slide along the road by an extra amount $h$. The new leftover is $r-h\,a$, and its squared length is

$$
r\cdot r \;-\; 2h\,(r\cdot a) \;+\; h^2\,(a\cdot a)\;=\;r\cdot r + h^2\,(a\cdot a)
$$

The middle term vanishes because $r\cdot a=0$. What remains added on, $h^2(a\cdot a)$, is positive for any $h\neq0$ when $a$ is not zero. So **every** move away makes the pipe longer, in either direction.

In the hut example this reads $5+5h^2$. At $t=1.5$ we have $h=-0.5$, giving $5+1.25=6.25$, as in the table.

#### Misconception 1: "The multiplier must lie between 0 and 1"

> [!question] Predict  
> Let $a=[2,2]$ and $b=[-1,-5]$. Will $t$ be between 0 and 1, above 1, or below 0? Commit, then compute $t$ and $r$.

> [!check]- Answer & Why  
> **Refute:** $b\cdot a=-12$ and $a\cdot a=8$, so $t=-1.5$. The projection is $[-3,-3]$, and $r=[2,-2]$ with $r\cdot a=0$.
>
> **Repair:** $a$ sets a *direction line*, not a segment with two ends. $t>1$ means going past the tip of $a$ (the hut had $t=2$). $t<0$ means going backwards from the start.

The idea is not baseless. If the road really **stopped** at the start and at the tip of $a$, you would be restricted to $0\le t\le1$, and the closest allowed point could be an end. That is a different problem, and its leftover need not be perpendicular.

#### Misconception 2: "Move straight down to find the closest point"

**Predict → Refute → Repair** (you predicted at the start):

- **Refute:** straight down gives $r=[0,2.5]$ and $r\cdot a = 2.5\neq0$. It can be improved.
- **Repair:** drop the perpendicular **to the road**, not to the bottom of the page. The two agree for every target only when the road is horizontal.

#### Boundary conditions

```mermaid
flowchart TD
    A[Target b and direction a] --> B{Is a the zero vector?}
    B -- Yes --> C[Multiplier formula undefined: 0 divided by 0]
    B -- No --> D[t = b dot a, divided by a dot a]
    D --> E[Projection = t times a]
    E --> F[Residual r = b minus projection]
    F --> G{Is r dot a equal to 0?}
    G -- Yes --> H[Closest multiple confirmed]
    G -- No --> I[Recheck the arithmetic]
```

| Situation | What happens |
| --- | --- |
| $a$ is the zero vector | Every $t$ gives the same point $[0,0]$. No single multiplier is picked out, and the formula divides by zero. |
| The road does not pass through $[0,0]$ | Its points are not multiples of one vector. Subtract a point on the road from both the road and the target first, then add it back to the answer. |
| The drawing uses different scales on its two axes | A true right angle can look slanted. Trust $r\cdot a$, not your eye. |
| "Closest" is measured some other way, such as blocks walked on a street grid | The perpendicular rule need not apply. It is a fact about straight-line length. |

---

### Contrasting Cases

| Case | $a$ | $b$ | $t$ | Projection | Residual $r$ | What to notice |
| --- | --- | --- | --- | --- | --- | --- |
| Hut | $[2,1]$ | $[3,4]$ | 2 | $[4,2]$ | $[-1,2]$ | Past the tip of $a$ |
| Same road, longer $a$ | $[4,2]$ | $[3,4]$ | 1 | $[4,2]$ | $[-1,2]$ | $t$ changes, the closest point does not |
| Target at a right angle | $[2,1]$ | $[1,-2]$ | 0 | $[0,0]$ | $[1,-2]$ | The road gets you no closer than the start |
| Target on the road | $[2,1]$ | $[-6,-3]$ | $-3$ | $[-6,-3]$ | $[0,0]$ | Nothing left over |
| Roles swapped | $[3,4]$ | $[2,1]$ | 0.4 | $[1.2,1.6]$ | $[0.8,-0.6]$ | Order matters |
| **Non-example:** straight down | $[2,1]$ | $[3,4]$ | 1.5 | not a projection | $[0,2.5]$ | $r\cdot a\neq0$ |
| **Non-example:** no direction | $[0,0]$ | $[3,4]$ | undefined | no multiplier | $[3,4]$ for every $t$ | Cannot divide by $a\cdot a=0$ |

The bottom number of the formula is always the dot product of **the vector you are taking multiples of** with itself.

---

### Exit Check (Unassisted Production)

Close the notes above. Answer on paper before opening any block.

> [!question] 1. Mechanism recall  
> Without quoting the formula, explain why a leftover that is **not** perpendicular to $a$ cannot be the shortest. Then say what can go wrong if $a=[0,0]$.

> [!check]- Answer & Why  
> If the leftover leans partly along $a$ ($r\cdot a>0$), a small step forward along the road uses up some of that lean and shortens the leftover. If it leans backwards ($r\cdot a<0$), a small step back does the same. Only when there is no lean either way is there nothing left to gain.
>
> With $a=[0,0]$ there is nowhere to step. Every $t$ gives the same point, so no particular multiplier can be found.

> [!question] 2. Discrimination  
> Let $a=[1,2]$ and $b=[4,3]$. Three people offer a residual:
>
> - P: $[0,-5]$ (moved vertically)
> - Q: $[2.5,0]$ (moved horizontally)
> - R: $[2,-1]$
>
> Which one is the residual of the projection, and what is $t$?

> [!check]- Answer & Why  
> Test each with $r\cdot a$: P gives $-10$, Q gives $2.5$, R gives $0$. **R** is correct, with $t=10/5=2$ and projection $[2,4]$.
>
> Squared lengths are P $=25$, Q $=6.25$, R $=5$. Vertical and horizontal moves follow the page's axes, not the direction of $a$.

> [!question] 3. Novel transfer  
> A list of three measurements is $y=[2,3,7]$. You must replace all three with **one** common number $t$, so that $[t,t,t]$ is as close to $y$ as possible.
>
> Find $t$ and $r$. Which familiar quantity is $t$? What does $r\cdot[1,1,1]=0$ say in words? How is the squared length of $r$ related to the variance?

> [!check]- Answer & Why  
> Here $a=[1,1,1]$, so $t=\dfrac{2+3+7}{3}=4$, which is the **sample mean**.
>
> $r=[-2,-1,3]$, the **deviations from the mean**. $r\cdot a=0$ says the deviations add to zero.
>
> The squared length is $4+1+9=14$. Divided by the count, 3, it is the **variance**, $14/3$.
>
> **Why this matters:** the mean is not only "add and divide". It is the single number whose list sits closest to your data, when closeness is straight-line length. The same formula works for lists of any size, even ones you cannot draw.

> [!question] 4. Spiral link: lines and slope  
> A road is the line $y=3x$. Write it as multiples of one vector, then find the point on it closest to $[10,0]$.
>
> Then: could you do the same directly for $y=3x+2$?

> [!check]- Answer & Why  
> Slope 3 means 1 step right goes with 3 steps up, so $a=[1,3]$. Then $t=10/10=1$, the closest point is $[1,3]$, and $r=[9,-3]$ with $r\cdot a=9-9=0$.
>
> **Not directly** for $y=3x+2$. The intercept means the line misses $[0,0]$, but $0\times a$ is always $[0,0]$. Shift the line and the target down by 2, project, then shift the answer back up.

---

### Retention Anchors

**Primitives**

- **Projection onto $a$:** the closest multiple $t\,a$.
- **Residual:** $r=b-t\,a$, the target minus the projection.
- **Orthogonality at the closest point:** $r\cdot a=0$.

**Causal edges**

- Leftover still leans along $a$ → sliding along $a$ shortens it → not yet closest.
- No lean ($r\cdot a=0$) → any slide adds $h^2(a\cdot a)$ → closest.
- $(b-t\,a)\cdot a=0$ → $t=\dfrac{b\cdot a}{a\cdot a}$, provided $a$ is not zero.

**Refuted**

- "$t$ is between 0 and 1." It can be any number, including negative.
- "Closest means straight down." Closest means perpendicular to the direction $a$.
