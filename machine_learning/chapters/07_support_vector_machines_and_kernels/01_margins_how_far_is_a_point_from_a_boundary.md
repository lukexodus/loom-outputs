## Margins: How Far Is a Point from a Boundary?

### Advance Organizer

In logistic regression you learned to draw a straight decision boundary. When classes can be split by a line, however, many different lines split them. This unit answers: **which separating line leaves the most room on both sides?**

| Unit | Question it answers | What picks the boundary |
| --- | --- | --- |
| ch05: logistic regression | How likely is class 1? | Likelihood of the labels |
| **This unit** | Which separating line has the widest empty strip? | Distance to the closest points |
| Next unit | What if a clean split is impossible or unwise? | Built on this one |

**Refreshers**

- **Vectors (ch00.it05):** $w\cdot x$ multiplies matching entries and adds them, $\lVert w\rVert=\sqrt{w\cdot w}$ is length, and projection measures how much of one vector points along another.
- **Claims and proofs (ch00.it13):** one counterexample sinks a "for all" claim, but examples alone cannot prove it.
- **Sigmoid (ch05.it01):** logistic regression turns a score $z=w\cdot x+b$ into a probability with $\sigma(z)=1/(1+e^{-z})$, where $z$ is the log-odds.

**New words used below**

| Word | Plain meaning |
| --- | --- |
| Label $y\in\{-1,+1\}$ | The two classes renamed. If $t\in\{0,1\}$ is the old label, $y=2t-1$. |
| Score $f(x)=w\cdot x+b$ | A number whose sign says which side of the boundary $x$ is on. Here $w$ excludes the intercept $b$. |
| Hyperplane | The set where $f(x)=0$: a line in 2-D, a plane in 3-D. |
| Separable | Some hyperplane puts every point strictly on its correct side. |
| Unit vector | A vector of length 1, used to name a direction. |
| Constraint | A condition a solution must satisfy. A solution meeting all of them is **feasible**. |

### Entry Prediction

A test bench measures two readings $(x_1,x_2)$ on each part and labels it pass ($+1$) or fail ($-1$).

| Point | $(x_1,x_2)$ | $y$ |
| --- | --- | --- |
| P1 | $(3,3)$ | $+1$ |
| P2 | $(5,2)$ | $+1$ |
| P3 | $(4,5)$ | $+1$ |
| N1 | $(1,1)$ | $-1$ |
| N2 | $(2,0)$ | $-1$ |
| N3 | $(0,0.5)$ | $-1$ |

> [!question] Commit before reading on
>
> 1. You multiply both $w$ and $b$ by 10. Does the boundary move? Does the score of a point change?
> 2. You draw the line that leaves the widest empty strip between the classes. Which of the six points could you delete without moving it?

> [!check]- Answer & Why
>
> 1. The boundary stays put, because $10(w\cdot x+b)=0$ has the same solutions as $w\cdot x+b=0$. Every score becomes 10 times larger. A raw score therefore cannot be a distance.
> 2. P2, P3 and N3 can all go. N2 can also go on its own, although it touches the edge of the strip. N1 cannot. You will verify each of these below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One line, one point (worked)

Take the boundary $3x_1+4x_2-12=0$, so $w=(3,4)$ and $b=-12$. How far is the point $(6,2)$ from it?

1. **Score it:** $f=3(6)+4(2)-12=14$. It is positive, so the point is on the side $w$ points toward.
2. **Find the length of $w$:** $\lVert w\rVert=\sqrt{9+16}=5$.
3. **Divide:** $14/5=2.8$.
4. **Check by walking:** move 2.8 units from $(6,2)$ against the unit direction $(0.6,0.8)$. You land at $(4.32,-0.24)$, and $3(4.32)+4(-0.24)-12=0$. You are exactly on the line.

#### Step 2: Why dividing by the length works

**$w$ is perpendicular to the boundary.** Take any two points $u,v$ on it:

$$
w\cdot(u-v)=(w\cdot u+b)-(w\cdot v+b)=0-0=0
$$

A zero dot product means $w$ is at right angles to every direction lying along the boundary.

So the shortest route from $x$ to the boundary runs along $w$. Let $x_0$ be where that route lands and $r$ the distance travelled, with a sign:

$$
x = x_0 + r\,\frac{w}{\lVert w\rVert}
$$

Apply $f$ to both sides, using $f(x_0)=0$ and $w\cdot w=\lVert w\rVert^2$:

$$
f(x)=\underbrace{w\cdot x_0+b}_{0}+r\,\frac{w\cdot w}{\lVert w\rVert}=r\,\lVert w\rVert
$$

$$
\boxed{\;r=\frac{w\cdot x+b}{\lVert w\rVert}\;}
$$

This $r$ is the **signed distance to a hyperplane**: positive on one side, negative on the other.

#### Step 3: Two kinds of margin

Multiply the signed distance or score by the label $y$. The result is positive exactly when the point is on its correct side.

- **Functional margin:** $y\,f(x)$
- **Geometric margin:** $y\,f(x)/\lVert w\rVert$

For the point $(6,2)$ with $y=+1$, rescaling $(w,b)$ gives:

| $(w,\;b)$ | Functional margin | $\lVert w\rVert$ | Geometric margin |
| --- | --- | --- | --- |
| $(3,4),\;-12$ | 14 | 5 | 2.8 |
| $(30,40),\;-120$ | 140 | 50 | 2.8 |
| $(1.5,2),\;-6$ | 7 | 2.5 | 2.8 |

The functional margin depends on how you wrote the line. The geometric margin depends only on where the line is.

> [!question] Faded step  
> For the same first line, take the point $(0,0)$ with label $y=-1$. Give both margins.

> [!check]- Answer & Why  
> $f=-12$, so the functional margin is $(-1)(-12)=12$ and the geometric margin is $12/5=2.4$. Both are positive because the point is correctly classified. The label cancels the negative sign of the side.

#### Step 4: Many points, one street

Picture the boundary as the centre line of an empty **street** that widens equally on both sides until it touches a point. Compare two separating lines on the bench data.

| Line | Closest distance to a point | Street width |
| --- | --- | --- |
| $x_1=2.5$ | 0.5 (P1 and N2) | 1 |
| $x_1+x_2=4$ | $\sqrt2\approx1.41$ (P1, N1, N2) | $2\sqrt2\approx2.83$ |

Both lines classify all six points correctly. The second leaves far more room for a new reading to wobble without crossing the boundary. Choosing the widest street is the **maximum-margin objective**.

#### Step 5: Solve the bench data by hand (worked)

**(a) Fix the scale.** Since rescaling is free, choose it so the closest points have functional margin exactly 1.

**(b) Guess which points touch.** From a sketch: P1, N1 and N2. Write one equation for each:

$$
3w_1+3w_2+b=1,\qquad w_1+w_2+b=-1,\qquad 2w_1+b=-1
$$

**(c) Solve.** Subtracting the third from the second gives $w_2=w_1$. The first two then read $6w_1+b=1$ and $2w_1+b=-1$. So $w=(0.5,0.5)$ and $b=-2$.

**(d) Check every point**, since a guess can be wrong.

| Point | P1 | P2 | P3 | N1 | N2 | N3 |
| --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | 1 | 1.5 | 2.5 | $-1$ | $-1$ | $-1.75$ |
| $y\,f(x)$ | **1** | 1.5 | 2.5 | **1** | **1** | 1.75 |

All are at least 1, so this line is feasible.

**(e) Prove nothing is wider.** Any feasible $(w,b)$ must have $f(\text{P1})\ge1$ and $f(\text{N1})\le-1$. Subtracting removes $b$:

$$
w\cdot(\text{P1}-\text{N1})\ge 2
$$

A projection is never longer than the vector projected, so $w\cdot v\le\lVert w\rVert\,\lVert v\rVert$. With $v=(2,2)$ this gives $\lVert w\rVert\ge 2/\sqrt8\approx0.707$. Our $w$ has length $\sqrt{0.5}\approx0.707$. It meets the floor, so no feasible line has a wider street.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 440" width="460" role="img" font-family="sans-serif" font-size="13">  
<title>Maximum-margin boundary and support vectors (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="440" fill="`#ffffff`" />  
<polygon points="50,40 410,400 170,400 50,280" fill="`#fff1c2`" />  
<line x1="50" y1="400" x2="430" y2="400" stroke="`#333333`" />  
<line x1="50" y1="400" x2="50" y2="25" stroke="`#333333`" />  
<g fill="`#333333`" text-anchor="middle"><text x="50" y="418">0</text><text x="110" y="418">1</text><text x="170" y="418">2</text><text x="230" y="418">3</text><text x="290" y="418">4</text><text x="350" y="418">5</text><text x="410" y="418">6</text><text x="36" y="344">1</text><text x="36" y="284">2</text><text x="36" y="224">3</text><text x="36" y="164">4</text><text x="36" y="104">5</text><text x="36" y="44">6</text><text x="434" y="434">x1</text><text x="28" y="22">x2</text></g>  
<line x1="50" y1="40" x2="410" y2="400" stroke="`#555555`" stroke-dasharray="6 4" />  
<line x1="50" y1="160" x2="290" y2="400" stroke="`#111111`" stroke-width="2.5" />  
<line x1="50" y1="280" x2="170" y2="400" stroke="`#555555`" stroke-dasharray="6 4" />  
<g fill="`#111111`"><text x="62" y="40">f = +1</text><text x="56" y="152">f = 0</text><text x="56" y="272">f = −1</text></g>  
<line x1="110" y1="340" x2="230" y2="220" stroke="`#b00020`" stroke-width="1.5" stroke-dasharray="3 3" />  
<text x="184" y="262" fill="`#b00020`">width ≈ 2.83</text>  
<line x1="110" y1="220" x2="148" y2="182" stroke="`#7a1fa2`" stroke-width="2" marker-end="url(#warrow)" />  
<text x="152" y="180" fill="`#7a1fa2`">w</text>  
<g fill="`#1565c0`"><circle cx="230" cy="220" r="6" /><circle cx="350" cy="280" r="6" /><circle cx="290" cy="100" r="6" /></g>  
<g fill="`#c75000`"><rect x="104" y="334" width="12" height="12" /><rect x="164" y="394" width="12" height="12" /><rect x="44" y="364" width="12" height="12" /></g>  
<g fill="none" stroke="`#111111`" stroke-width="2"><circle cx="230" cy="220" r="13" /><circle cx="110" cy="340" r="13" /><circle cx="170" cy="400" r="13" /></g>  
<g fill="`#111111`"><text x="246" y="216">P1</text><text x="362" y="284">P2</text><text x="302" y="104">P3</text><text x="78" y="335">N1</text><text x="187" y="393">N2</text><text x="60" y="366">N3</text></g>  
<text x="250" y="40" fill="`#111111`">circle: +1, square: −1</text>  
<text x="250" y="58" fill="`#111111`">ringed: support vector</text>  
</svg>

The ringed points sit exactly on the street edges. These are the **support vectors**: training points with $y_i f(x_i)=1$ at the maximum-margin solution.

#### Step 6: The general rule

Assume the data are separable and both classes are present.

```mermaid
flowchart TD
    A["Signed distance = f(x) / length of w"] --> B["Rescaling w and b changes the score but not the distance"]
    B --> C["Use that freedom: smallest y times f equals 1"]
    C --> D["Half-width = 1 / length of w"]
    D --> E["Full width = 2 / length of w"]
    E --> F["Widest street = shortest w with every y times f at least 1"]
    F --> G["Points with y times f equal to 1 are support vectors"]
```

The two edges are $f=+1$ and $f=-1$, at signed distances $\pm1/\lVert w\rVert$ from the centre. Their separation is $2/\lVert w\rVert$. (Some texts call the half-width $1/\lVert w\rVert$ "the margin", so check which is meant.)

Making $2/\lVert w\rVert$ large means making $\lVert w\rVert$ small. Squaring and halving keeps the same winner and gives the clean gradient $w$. This is the **hard-margin problem**:

$$
\min_{w,\,b}\ \tfrac12\lVert w\rVert^2\quad\text{subject to}\quad y_i\,(w\cdot x_i+b)\ge 1\ \text{ for every } i=1,\dots,n
$$

"Hard" means no point may enter the street or cross to the wrong side.

**Why do both edges touch a point?** Suppose every negative satisfied $f\le-1$ but every positive had $f\ge m>1$. Lower $b$ by $(m-1)/2$. Now all points have $y f\ge (m+1)/2>1$. Dividing $w$ and $b$ by $(m+1)/2$ stays feasible with a shorter $w$, so the original was not optimal. The same argument works with the classes swapped.

#### Step 7: Faded example

Data: positives $(4,5)$ and $(6,4)$; negatives $(1,1)$ and $(0,0)$. Suppose only $(4,5)$ and $(1,1)$ touch the street.

**Given step:** the floor in Step 5(e) is reached only when $w$ points exactly along the difference of the two points. So $w=k\,(3,4)$ for some $k>0$.

> [!question] Complete the solution
>
> 1. Use $f(4,5)=+1$ and $f(1,1)=-1$ to find $k$ and $b$.
> 2. Check the other two points.
> 3. Give the street width and the support vectors.

> [!check]- Answer & Why
>
> 1. $f(4,5)=32k+b=1$ and $f(1,1)=7k+b=-1$. Subtracting gives $25k=2$, so $k=0.08$, $w=(0.24,0.32)$ and $b=-1.56$.
> 2. $f(6,4)=1.16$, so $y f=1.16\ge1$. $f(0,0)=-1.56$, so $y f=1.56\ge1$. Both are feasible, which confirms the guess.
> 3. $\lVert w\rVert=0.4$, so the width is $2/0.4=5$. That equals the distance between $(4,5)$ and $(1,1)$, as the 3-4-5 triangle shows. The support vectors are those two points. $(6,4)$ is close to the edge but not on it.

### First-Principles Mechanism & Misconceptions

#### Why only the touching points hold the boundary

**Claim:** deleting points with $y f>1$ leaves the solution unchanged.

**Proof.** Let $(w^*,b^*)$ solve the full problem. Suppose that after deleting such points, some $(w',b')$ were feasible with a shorter $w'$. Blend them, taking a small fraction $t>0$ of the new one:

$$
(w_t,b_t)=(1-t)(w^*,b^*)+t\,(w',b')
$$

- **Kept points:** both ingredients give $y f\ge1$, so their weighted average does too.
- **Deleted points:** they started strictly above 1, so a small enough $t$ cannot pull them below 1.
- **Length:** the norm is convex, so $\lVert w_t\rVert\le(1-t)\lVert w^*\rVert+t\lVert w'\rVert<\lVert w^*\rVert$.

The blend would be a better solution to the *full* problem, which contradicts the choice of $w^*$. ∎

#### Misconception 1: "Every training point shapes the boundary equally"

**Predict:** you move P3 from $(4,5)$ to $(40,50)$. How far does the boundary move?

**Refute:** not at all. $f(40,50)=43\ge1$, so the old line is still feasible. Adding a constraint cannot create a shorter $w$ than before.

**Repair:** points strictly outside the street are spectators. They can move freely as long as they stay outside on their own side.

| Deleted | New $(w,\ b)$ | Width | What happened |
| --- | --- | --- | --- |
| P2, P3, N3 | $(0.5,0.5),\ -2$ | 2.83 | Spectators: no change |
| N2 (a support vector) | $(0.5,0.5),\ -2$ | 2.83 | P1 and N1 alone still force this line |
| N1 (a support vector) | $(\tfrac27,\tfrac47),\ -\tfrac{11}{7}$ | 3.13 | Line tilts, street widens, P2 now touches |

The reverse of the claim is therefore false. A support vector **may** matter, but removing one does not always move the line.

Contrast this with logistic regression. Each point adds $(p_i-t_i)\,x_i$ to the gradient, and $p_i$ is never exactly 0 or 1. So every point with a nonzero feature vector keeps some pull, however small.

#### Misconception 2: "The SVM score is a probability"

A **support vector machine (SVM)** is the classifier built from this maximum-margin boundary.

**Predict:** P3 scores $f=2.5$. Is that a confidence you can report?

**Refute:** probabilities lie between 0 and 1, while $f$ can be any real number (P3 gives 2.5, N3 gives $-1.75$). Passing it through $\sigma$ gives about 0.92, but that number has no support. Nothing in the objective uses likelihood, and the "1" on the street edge is a scale we chose.

**Repair:** report $\operatorname{sign}(f)$ as the class and $f/\lVert w\rVert$ as a signed distance. If you need probabilities, fit a sigmoid from score to label on data not used to fit $w,b$. Then check calibration on separate held-out data.

#### Run it: find the widest street with no black box

In 2-D you can try every direction. For each unit vector $u$, project the points onto it. The empty gap is the lowest positive projection minus the highest negative one. Keep the largest gap.

```python
import numpy as np

X = np.array([[3, 3], [5, 2], [4, 5], [1, 1], [2, 0], [0, 0.5]], dtype=float)
y = np.array([1, 1, 1, -1, -1, -1])

def widest_street(X, y, steps=360_000):
    """Return (w, b) of the hard-margin line for 2-D data, or None if inseparable."""
    theta = np.linspace(0, 2 * np.pi, steps, endpoint=False)
    U = np.column_stack([np.cos(theta), np.sin(theta)])  # (steps, 2) unit directions
    P = U @ X.T                                          # (steps, n) projections
    lo = P[:, y == 1].min(axis=1)                        # nearest positive
    hi = P[:, y == -1].max(axis=1)                       # nearest negative
    k = np.argmax(lo - hi)
    gap = lo[k] - hi[k]
    if gap <= 0:
        return None
    return 2 * U[k] / gap, -(lo[k] + hi[k]) / gap

w, b = widest_street(X, y)
margins = y * (X @ w + b)                                # functional margins
assert np.allclose(w, [0.5, 0.5], atol=1e-3) and np.isclose(b, -2, atol=1e-3)
assert np.flatnonzero(np.isclose(margins, 1, atol=1e-3)).tolist() == [0, 3, 4]
```

This brute-force search is for understanding. It does not scale to many features.

#### Boundary conditions: when the hard margin breaks

**Overlapping classes: no solution.** Take positives $(0,0),(1,1)$ and negatives $(1,0),(0,1)$. Feasibility would require:

- Adding the two positive constraints: $w_1+w_2+2b\ge 2$.
- Adding the two negative constraints: $w_1+w_2+2b\le -2$.

No numbers satisfy both, so no $(w,b)$ is feasible. There is no "least bad" answer inside this formulation. A single mislabeled point can cause the same failure.

**Sensitivity.** Even when a solution exists, one unusual point near the other class can shrink and tilt the street, because it becomes a support vector.

**Units matter.** With positive $(1,1)$ and negative $(0,0)$, the boundary is $x_1+x_2=1$. Record $x_2$ in units 10 times smaller, so its numbers grow tenfold. Refit, then convert back: the boundary is now $x_1+100x_2=50.5$. Distance depends on units, so standardize using **training-fold statistics only**.

**A wide training margin is not a test score.** The street is built from training data. Estimate performance on held-out data.

### Contrasting Cases

| Case | Data | Result | Lesson |
| --- | --- | --- | --- |
| Bench data | Six points above | Width 2.83, equal to the P1 to N1 distance | Here one opposite pair sets the width |
| Triangle | $+1$: $(2,2)$; $-1$: $(0,0),(4,0)$ | Line $x_2=1$, width **2**, all three are support vectors | Closest opposite *points* are 2.83 apart, so that distance is only an upper limit |
| **Non-example:** feasible, not maximal | Bench data with $w=(2,0),\ b=-5$ | All $y f\ge1$, width 1 | Meeting the constraints is not enough: $\lVert w\rVert$ must also be smallest |
| **Non-example:** overlap | The four points above | No feasible line | Hard margin is undefined |

Why is the triangle's width 2? The midpoint $(2,0)$ averages two negative points, so its score must also be $\le-1$. It is 2 units from $(2,2)$, which limits the width to 2. The line $x_2=1$ achieves it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, derive the width $2/\lVert w\rVert$ starting from the signed distance. State which choice makes the numerator so simple.

> [!check]- Answer & Why  
> The signed distance is $f(x)/\lVert w\rVert$. Rescaling $(w,b)$ leaves the line unchanged, so choose the scale where the closest points have $y f=1$. Both edges then satisfy $f=\pm1$ and lie $1/\lVert w\rVert$ from the centre, giving width $2/\lVert w\rVert$. The numerator comes from a scaling convention, not from any property of the data.

> [!question] 2. Discrimination  
> Let $w=(0,2)$ and $b=-6$. The points are $A=(1,3.5),\,y=+1$; $B=(7,2.5),\,y=-1$; $C=(2,5),\,y=+1$; $D=(3,2.5),\,y=+1$. Which have $y f=1$? Is this $(w,b)$ feasible for all four? What changes without $D$?

> [!check]- Answer & Why  
> The scores are $1,\,-1,\,4,\,-1$, so $y f$ is $1,\,1,\,4,\,-1$. $A$ and $B$ have $y f=1$. $D$ also has $\lvert f\rvert=1$ but sits on the **wrong** side, so $(w,b)$ is not feasible. Without $D$ it is feasible with width 1. Calling $A$ and $B$ support vectors would still require this to be the *maximum*-margin line, which these numbers alone do not show. In fact $\lVert A-B\rVert\approx6.1$, so a tilted line could well be wider.

> [!question] 3. Novel transfer  
> One feature only. Negatives are at $1,2,4$ and positives at $9,11$.  
> (a) Find $w$, $b$, the width and the support vectors.  
> (b) What changes if you add a positive at 30? A positive at 7? A positive at 3?

> [!check]- Answer & Why  
> (a) The empty gap runs from 4 to 9, so the width is 5. From $4w+b=-1$ and $9w+b=1$ you get $w=0.4$, $b=-2.6$, with the boundary at 6.5. The support vectors are 4 and 9.  
> (b) At **30**, nothing changes, because it is far outside the street. At **7**, the gap becomes 4 to 7: $w=2/3$, $b=-11/3$, boundary 5.5, width 3. At **3**, a positive lies between negatives at 2 and 4, so no single threshold works and there is no solution.

> [!question] 4. Spiral link  
> (a) Using projection, find the signed distance from $(5,5)$ to $3x_1+4x_2-12=0$, starting from the point $(4,0)$ on the line.  
> (b) A logistic regression and an SVM both output a score of 2.0 for an email. What may you conclude from each?  
> (c) Disprove: "Deleting any support vector moves the boundary."

> [!check]- Answer & Why  
> (a) Project $(5,5)-(4,0)=(1,5)$ onto the unit normal $(0.6,0.8)$: $0.6+4.0=4.6$. This matches $f/\lVert w\rVert=23/5$. Signed distance is a projection onto the direction of $w$.  
> (b) For logistic regression, 2.0 is the modeled log-odds, so $p=\sigma(2)\approx0.88$, to be trusted only as far as calibration supports. For the SVM it gives the side and, after dividing by $\lVert w\rVert$, a distance. It gives no probability.  
> (c) N2 in the bench data is a counterexample. It has $y f=1$, yet deleting it leaves $w=(0.5,0.5)$ and $b=-2$ unchanged.

### Retention Anchors

**Primitives**

- Signed distance: $(w\cdot x+b)/\lVert w\rVert$.
- Functional margin $y f$ changes with scale; geometric margin $y f/\lVert w\rVert$ does not.
- Hard margin: minimize $\tfrac12\lVert w\rVert^2$ with every $y_i f(x_i)\ge1$.
- Support vectors: training points with $y_i f(x_i)=1$ at that solution.

**Causal edges**

- Free rescaling → set the closest $y f$ to 1 → width $2/\lVert w\rVert$.
- Shorter $w$ → wider street.
- Point strictly outside the street → no influence on the solution.
- Overlapping classes → contradictory constraints → no solution.
- Changed feature units → changed distances → possibly a different boundary.

**Refuted**

- "All points shape the boundary equally." Only tight constraints can hold it.
- "Every support vector is indispensable." N2 is not.
- "The score is a probability." It is a scaled signed distance.
