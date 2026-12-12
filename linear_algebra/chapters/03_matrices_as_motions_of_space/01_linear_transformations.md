## Linear Transformations

### Advance Organizer

You already know two big ideas that this unit welds together. From Chapter 0 (Functions and Composition), a **function** is an input-output rule: feed in an input, get exactly one output. From Chapter 2 (Linear Combinations and Span, and the Unaided Reachability Workshop), you know how to build vectors as combinations like $a\vec{u} + b\vec{v}$ and decide which vectors are reachable.

This unit asks: **what if the input and the output are both vectors?** A rule that takes a vector and returns a vector moves every arrow in the plane, so it moves the whole plane. Chapter 3 is about these "motions of space."

The problem this solves is that most motions are hopeless to predict, since knowing where a few arrows land tells you nothing about the rest. A special family, the **linear** ones, is perfectly predictable: once you know where the two basis vectors $\vec{e}_1 = (1,0)$ and $\vec{e}_2 = (0,1)$ land, you know where *every* vector lands. You get that from the linear-combination thinking you already have.

```mermaid
flowchart LR
  F["Function (ch00): input → output"] --> T["Transformation: vector in → vector out"]
  LC["Linear combination (ch02): a·u + b·v"] --> L["Linearity: T respects + and scalar ×"]
  T --> L
  L --> P["Prediction: know T(e1), T(e2) ⇒ know T of everything"]
  P --> N["Next unit: compact notation for this prediction"]
```

**Default taken:** everything here lives in the 2D plane, where pictures are easy to draw. The definitions work word-for-word in $n$ dimensions.

> [!question] Entry Prediction  
> A rule moves every point of the plane. You are told only two facts: the arrow $(1,0)$ lands at $(2,1)$, and the arrow $(0,1)$ lands at $(-1,3)$. Commit to a guess **before reading on**: (a) Can you say where $(3,2)$ lands, or is it impossible without more information? (b) If you think you can, what is your guess?

> [!check]- Answer & Why  
> (a) **For a general rule, it is impossible.** A rule could do anything at all to $(3,2)$. **For a linear rule, it is possible.** Since $(3,2) = 3(1,0) + 2(0,1)$, a linear rule must send it to $3(2,1) + 2(-1,3) = (6,3) + (-2,6) = (4,9)$.  
> (b) $(4,9)$, *if* the rule is linear. If you guessed "impossible," you were right about general rules. If you guessed $(4,9)$, you used linearity before we named it. This unit explains exactly when that move is allowed.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: a rubber sheet with graph paper on it

Imagine graph paper printed on a stretchy rubber sheet, with a pin pushed through the origin. You grab the sheet and pull, tilt, or squash it, then let a photograph record where each grid crossing ended up. That before-and-after picture *is* a motion of space, and each crossing point (a vector, read as an arrow from the origin) has moved to a new spot.

Some pulls keep the grid tidy: the lines stay straight, stay parallel, and stay evenly spaced, and the pinned origin stays put. Other pulls warp the paper: lines bend, spacing bunches up, or the whole sheet slides off the pin.

#### Stage 2 — Representational: the before-and-after grid

The three panels below show the same grid under three different motions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 245" role="img" aria-label="(svg_diagram) Before-and-after grids: original grid, a linear motion keeping origin fixed and lines parallel and evenly spaced, and a slide that moves the origin">  
<title>(svg_diagram) Original grid vs. linear motion vs. sliding the plane</title>  
<g stroke="#999" stroke-width="1" fill="none">  
<line x1="40" y1="50" x2="40" y2="170" /><line x1="70" y1="50" x2="70" y2="170" /><line x1="100" y1="50" x2="100" y2="170" /><line x1="130" y1="50" x2="130" y2="170" /><line x1="160" y1="50" x2="160" y2="170" />  
<line x1="40" y1="50" x2="160" y2="50" /><line x1="40" y1="80" x2="160" y2="80" /><line x1="40" y1="110" x2="160" y2="110" /><line x1="40" y1="140" x2="160" y2="140" /><line x1="40" y1="170" x2="160" y2="170" />  
<line x1="230" y1="200" x2="290" y2="80" /><line x1="260" y1="185" x2="320" y2="65" /><line x1="290" y1="170" x2="350" y2="50" /><line x1="320" y1="155" x2="380" y2="35" /><line x1="350" y1="140" x2="410" y2="20" />  
<line x1="230" y1="200" x2="350" y2="140" /><line x1="245" y1="170" x2="365" y2="110" /><line x1="260" y1="140" x2="380" y2="80" /><line x1="275" y1="110" x2="395" y2="50" /><line x1="290" y1="80" x2="410" y2="20" />  
<line x1="530" y1="20" x2="530" y2="140" /><line x1="560" y1="20" x2="560" y2="140" /><line x1="590" y1="20" x2="590" y2="140" /><line x1="620" y1="20" x2="620" y2="140" /><line x1="650" y1="20" x2="650" y2="140" />  
<line x1="530" y1="20" x2="650" y2="20" /><line x1="530" y1="50" x2="650" y2="50" /><line x1="530" y1="80" x2="650" y2="80" /><line x1="530" y1="110" x2="650" y2="110" /><line x1="530" y1="140" x2="650" y2="140" />  
</g>  
<g stroke-width="2.5">  
<line x1="100" y1="110" x2="130" y2="110" stroke="`#d1495b`" /><line x1="100" y1="110" x2="100" y2="80" stroke="`#2e86ab`" />  
<line x1="320" y1="110" x2="350" y2="95" stroke="`#d1495b`" /><line x1="320" y1="110" x2="335" y2="80" stroke="`#2e86ab`" />  
</g>  
<circle cx="100" cy="110" r="4" fill="#222" /><circle cx="320" cy="110" r="4" fill="#222" />  
<circle cx="560" cy="110" r="5" fill="none" stroke="#222" stroke-width="2" /><circle cx="590" cy="80" r="4" fill="#222" />  
<line x1="563" y1="107" x2="587" y2="83" stroke="#222" stroke-dasharray="3,3" />  
<g font-family="sans-serif" font-size="12" fill="#444" text-anchor="middle">  
<text x="100" y="200">Before: e₁ (red), e₂ (blue)</text>  
<text x="320" y="225">Linear: origin pinned, lines straight,</text>  
<text x="320" y="240">parallel, evenly spaced</text>  
<text x="590" y="175">Slide: origin moved</text>  
<text x="590" y="190">(hollow = old origin)</text>  
<text x="590" y="205">NOT linear</text>  
</g>  
</svg>

The middle panel was made by a rule that sends $(1,0)$ to $(1, 0.5)$ and $(0,1)$ to $(0.5, 1)$. Here is a table of a few inputs and outputs for that same rule, $T(x,y) = (x + 0.5y,\; 0.5x + y)$:

| Input $\vec{v}$ | Written as combination | Output $T(\vec{v})$ | Same combination of landing spots? |
| --- | --- | --- | --- |
| $(1,0)$ | $1\vec{e}_1$ | $(1, 0.5)$ | — (this is a landing spot) |
| $(0,1)$ | $1\vec{e}_2$ | $(0.5, 1)$ | — (this is a landing spot) |
| $(1,1)$ | $\vec{e}_1 + \vec{e}_2$ | $(1.5, 1.5)$ | $(1,0.5)+(0.5,1) = (1.5,1.5)$ ✓ |
| $(2,0)$ | $2\vec{e}_1$ | $(2, 1)$ | $2(1,0.5) = (2,1)$ ✓ |
| $(0,0)$ | $0\vec{e}_1 + 0\vec{e}_2$ | $(0,0)$ | ✓ origin stays put |

Every row says the same thing: **the output of a combination equals the same combination of the outputs.**

#### Stage 3 — Abstract: the invariant rule

**Transformation of vectors.** A *transformation* $T$ is a function whose inputs and outputs are vectors. We write $T(\vec{v})$ for where $\vec{v}$ lands, and call $T(\vec{v})$ the **image** of $\vec{v}$ (the image is simply the output).

**Linearity (definition).** $T$ is **linear** when, for *all* vectors $\vec{u}, \vec{v}$ and every number $c$:

$$
T(\vec{u} + \vec{v}) = T(\vec{u}) + T(\vec{v}) \qquad \text{(sum rule)}
$$

$$
T(c\,\vec{u}) = c\,T(\vec{u}) \qquad \text{(scalar rule)}
$$

In words, it makes no difference whether you add or scale before the motion or after it.

**Fixed origin and evenly spaced grid (consequence, not definition).** In the plane, a linear transformation always keeps the origin fixed and turns the grid into lines that are straight, parallel, and evenly spaced. The grid may also be crushed flat onto a line or a point. Recall *definition versus consequence*: the two rules are the definition, and the grid picture is what they force.

**The prediction formula (consequence).** Any $\vec{v} = (a,b)$ equals $a\vec{e}_1 + b\vec{e}_2$. Applying the sum rule and then the scalar rule gives:

$$
T(a\vec{e}_1 + b\vec{e}_2) = a\,T(\vec{e}_1) + b\,T(\vec{e}_2)
$$

### First-Principles Mechanism & Misconceptions

#### Why the origin must stay fixed

Take any vector $\vec{u}$ and use the scalar rule with $c = 0$:

$$
T(\vec{0}) = T(0\cdot\vec{u}) = 0\cdot T(\vec{u}) = \vec{0}.
$$

So **every linear transformation sends the origin to the origin**. There is no choice about it. This gives a cheap first test: if $T(\vec 0) \ne \vec 0$, stop, because the rule is not linear. The converse does not hold, though. Fixing the origin is necessary but not sufficient (a counterexample appears in Contrasting Cases).

#### Why grid lines stay straight, parallel, and evenly spaced

A vertical grid line is the set of points $k\vec{e}_1 + t\vec{e}_2$ as $t$ runs through all numbers, for a fixed whole number $k$. Under a linear $T$, those points land at

$$
k\,T(\vec{e}_1) + t\,T(\vec{e}_2).
$$

That expression is a starting point $k\,T(\vec{e}_1)$ plus all multiples of one fixed direction $T(\vec{e}_2)$, which is a straight line. Every vertical line ($k = \dots,-1,0,1,2,\dots$) gets the *same* direction $T(\vec{e}_2)$, so the image lines are **parallel**. Their starting points step by exactly $T(\vec{e}_1)$ each time, so they are **evenly spaced**. The same argument works for horizontal lines.

**Boundary condition (collapse):** if $T(\vec{e}_1)$ and $T(\vec{e}_2)$ are linearly *dependent* (they point along one line, or one of them is $\vec 0$), the "parallel lines" all pile onto that line. The plane squashes flat, and the rule is still linear. This is the span idea from Chapter 2: the image of the whole plane is $\text{span}\{T(\vec{e}_1), T(\vec{e}_2)\}$, which can be a plane, a line, or just the point $\vec 0$.

#### Worked Example 1 — checking linearity with symbols

**Claim:** $T(x,y) = (x + 2y,\; 3y)$ is linear.

1. **Sum rule.** Let $\vec u = (u_1,u_2)$ and $\vec v = (v_1,v_2)$. Then $\vec u + \vec v = (u_1+v_1,\, u_2+v_2)$, so  
   $T(\vec u + \vec v) = \big((u_1+v_1) + 2(u_2+v_2),\; 3(u_2+v_2)\big)$.  
   *Why:* substitute the sum's components into the rule.
2. Distribute and regroup: $= \big((u_1+2u_2) + (v_1+2v_2),\; 3u_2 + 3v_2\big) = T(\vec u) + T(\vec v)$. ✓  
   *Why:* the distributive property and like terms split each output component into a $\vec u$-part plus a $\vec v$-part.
3. **Scalar rule.** $T(c\vec u) = (cu_1 + 2cu_2,\; 3cu_2) = c\,(u_1+2u_2,\; 3u_2) = c\,T(\vec u)$. ✓  
   *Why:* factor $c$ out of each component.

Both rules hold for *all* inputs, so $T$ is linear. Note the pattern: each output component is "number × $x$ + number × $y$" with no constant term, no powers, and no products like $xy$.

#### Worked Example 2 — predicting from landing spots

Given only $T(\vec e_1) = (2,1)$ and $T(\vec e_2) = (-1,3)$ for a linear $T$, find $T(-1, 4)$.

1. Write the input as a combination: $(-1,4) = -1\,\vec e_1 + 4\,\vec e_2$. *Why:* components are the coefficients on the standard unit vectors.
2. Apply the prediction formula: $T(-1,4) = -1\,(2,1) + 4\,(-1,3)$. *Why:* linearity lets the same coefficients pass through to the images.
3. Compute: $(-2,-1) + (-4,12) = (-6, 11)$.
4. **Self-check by sketch:** the coefficient 4 on $T(\vec e_2) = (-1,3)$ dominates, so the answer should point mostly up-and-left. $(-6,11)$ does. ✓

#### Faded Example — your turn, scaffold partly removed

> [!question] Faded Step  
> A linear $T$ has $T(\vec e_1) = (1,4)$ and $T(\vec e_2) = (2,-1)$. Find $T(-2, 5)$.  
> Step 1 (given): $(-2,5) = -2\,\vec e_1 + 5\,\vec e_2$.  
> Step 2: write $T(-2,5)$ as a combination of the landing spots.  
> Step 3: compute the result, then sanity-check its direction.

> [!check]- Answer & Why  
> Step 2: $T(-2,5) = -2\,(1,4) + 5\,(2,-1)$, because linearity carries the coefficients $-2$ and $5$ straight through to the images.  
> Step 3: $(-2,-8) + (10,-5) = (8,-13)$. Sanity check: the larger coefficient 5 multiplies $(2,-1)$, which points right-and-down, and the answer $(8,-13)$ points right-and-down. ✓ If you got $(-2+2,\, -8+... )$-style mixtures, you probably paired a coefficient with the wrong landing spot. Coefficient $a$ always goes with $T(\vec e_1)$, and $b$ with $T(\vec e_2)$.

#### Misconception Refutation: "Sliding the whole plane sideways is linear"

> [!question] Predict  
> Consider the slide $S(x,y) = (x+3,\; y)$, which moves every point 3 units right. The grid stays straight, parallel, and evenly spaced, and nothing gets tilted or stretched. Is $S$ linear? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Even though the slide looks tidy, it fails linearity in two ways.  
> **Refute (origin test):** $S(0,0) = (3,0) \neq (0,0)$. Every linear rule must fix the origin, as shown above.  
> **Refute (sum rule, concrete counterexample):** let $\vec u = \vec v = (1,0)$. Then $S(\vec u + \vec v) = S(2,0) = (5,0)$, but $S(\vec u) + S(\vec v) = (4,0) + (4,0) = (8,0)$. The results don't match, because the "+3" gets added once on the left but twice on the right.  
> **Repair:** "Grid stays tidy" is only half the picture test. The full test is: **origin stays pinned AND** grid lines stay straight, parallel, and evenly spaced. A slide passes the second part and fails the first. *Why the idea is tempting:* in everyday speech, "linear" suggests "straight lines," and a slide does keep lines straight. In linear algebra, "linear" means *respects addition and scaling*, and a constant shift breaks addition.

### Contrasting Cases

| Rule $T(x,y)$ | $T(\vec 0)$ | Sum rule? | Grid after motion | Verdict |
| --- | --- | --- | --- | --- |
| $(3x - y,\; x)$ | $(0,0)$ | ✓ each component is "number·$x$ + number·$y$" | straight, parallel, evenly spaced | **Linear** |
| $(2x + 4y,\; x + 2y)$ | $(0,0)$ | ✓ | everything lands on one line (the second output is always half the first) | **Linear** (collapses the plane to a line) |
| $(x + 3,\; y)$ | $(3,0)$ | ✗ (shown above) | tidy grid, but origin moved | **Not linear** (slide) |
| $(x^2,\; y)$ | $(0,0)$ | ✗: $T(2,0) = (4,0)$ but $2\,T(1,0) = (2,0)$ | vertical lines at $x=1,2,3$ land at $1,4,9$, so spacing bunches unevenly | **Not linear** despite the fixed origin |
| $(xy,\; y)$ | $(0,0)$ | ✗: $T(2\cdot(1,1)) = (4,2)$ but $2\,T(1,1) = (2,2)$ | horizontal lines fan out at different tilts | **Not linear** |

The two middle-row non-examples matter most. The slide shows that a tidy grid is not enough when the origin moves, and $(x^2, y)$ shows that a fixed origin is not enough when the spacing warps. Linearity needs both.

```mermaid
flowchart TD
  A["Rule or before/after grid"] --> B{"Does 0 land on 0?"}
  B -- "No" --> N["Not linear (e.g. a slide)"]
  B -- "Yes" --> C{"Sum rule AND scalar rule hold for ALL inputs? (picture: lines straight, parallel, evenly spaced)"}
  C -- "No" --> N2["Not linear (e.g. x², xy)"]
  C -- "Yes" --> L["Linear ⇒ T(a·e1 + b·e2) = a·T(e1) + b·T(e2)"]
```

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> Without looking back, prove in one line that every linear transformation sends $\vec 0$ to $\vec 0$. Which of the two linearity rules did you use?

> [!check]- Answer & Why  
> $T(\vec 0) = T(0\cdot\vec u) = 0\cdot T(\vec u) = \vec 0$. This uses the **scalar rule** with $c = 0$. Alternatively, the sum rule gives $T(\vec 0) = T(\vec 0 + \vec 0) = T(\vec 0) + T(\vec 0)$, and subtracting $T(\vec 0)$ from both sides leaves $\vec 0 = T(\vec 0)$. Either route shows the fixed origin is forced by the definition rather than assumed separately.

> [!question] 2. Discrimination  
> Classify each as linear or not, giving a one-line reason: (a) $T(x,y) = (0,0)$; (b) $T(x,y) = (y,\; |x|)$; (c) $T(x,y) = (5y,\; -x + y)$; (d) $T(x,y) = (x,\; y - 2)$.

> [!check]- Answer & Why  
> (a) **Linear.** Both rules hold trivially ($\vec 0 + \vec 0 = \vec 0$ and $c\vec 0 = \vec 0$), and the whole plane collapses to the origin, which is the boundary case of a crushed grid.  
> (b) **Not linear.** The scalar rule fails with $c = -1$: $T(-1,0) = (0,1)$, but $-T(1,0) = (0,-1)$. Absolute value ignores sign, so it can't pass a negative scalar through.  
> (c) **Linear.** Each output component is "number·$x$ + number·$y$" with no constant, so the sum and scalar rules split the components cleanly (same algebra as Worked Example 1).  
> (d) **Not linear.** $T(0,0) = (0,-2)$, so it is a slide (downward this time) and fails the origin test.

> [!question] 3. Novel Transfer  
> A linear $T$ is described with a *different* pair of arrows: $T(1,1) = (3,1)$ and $T(1,-1) = (1,5)$. Find $T(1,0)$, then find $T(4,2)$.

> [!check]- Answer & Why  
> First write $(1,0)$ as a combination of $(1,1)$ and $(1,-1)$: $(1,0) = \tfrac12(1,1) + \tfrac12(1,-1)$. Check: $(\tfrac12+\tfrac12,\; \tfrac12-\tfrac12) = (1,0)$ ✓.  
> Linearity then gives $T(1,0) = \tfrac12(3,1) + \tfrac12(1,5) = (2,3)$.  
> For $(4,2)$, solve $a(1,1) + b(1,-1) = (4,2)$: $a + b = 4$ and $a - b = 2$, so by elimination $a = 3$, $b = 1$. Then $T(4,2) = 3(3,1) + 1(1,5) = (10,8)$.  
> *Why this works:* the prediction formula does not need $\vec e_1, \vec e_2$ specifically. It works for **any basis**, because any input can be written as a combination of basis vectors (coordinates relative to a basis), and linearity carries those coefficients through.

> [!question] 4. Spiral Link (Functions & Span)  
> (a) In Chapter 0 language, what are the inputs and outputs of a plane transformation $T$? (b) A linear $T$ sends $\vec e_1$ to $(2,-4)$ and $\vec e_2$ to $(-1,2)$. Use Chapter 2's span ideas to describe the set of *all* outputs of $T$, and say what happens to the grid.

> [!check]- Answer & Why  
> (a) $T$ is a function whose inputs are 2-component vectors and whose outputs are 2-component vectors. Each input arrow gets exactly one output arrow, just like any function.  
> (b) Every output has the form $a(2,-4) + b(-1,2)$, so the set of outputs is $\text{span}\{(2,-4),(-1,2)\}$. Since $(2,-4) = -2\,(-1,2)$, the two vectors are **dependent** (one is redundant), so the span is a **line** through the origin in direction $(-1,2)$. The grid collapses: all the image grid lines pile onto that single line. $T$ is still linear, and this is the "crushed grid" boundary case.

### Retention Anchors

**Lean primitives**

- **Transformation:** a function from vectors to vectors, which moves the whole plane at once.
- **Linearity (definition):** $T(\vec u + \vec v) = T(\vec u) + T(\vec v)$ and $T(c\vec u) = c\,T(\vec u)$ for all inputs.
- **Fixed origin and evenly spaced grid (consequence):** origin pinned, and grid lines straight, parallel, and evenly spaced, or collapsed onto a line or point.

**Causal edges**

- Scalar rule with $c = 0$ ⟶ $T(\vec 0) = \vec 0$.
- Sum rule + scalar rule ⟶ $T(a\vec e_1 + b\vec e_2) = a\,T(\vec e_1) + b\,T(\vec e_2)$ ⟶ two landing spots determine everything.
- Grid line = start + multiples of one direction ⟶ image is start + multiples of one *image* direction ⟶ straight, parallel, evenly spaced.
- Landing spots dependent ⟶ image of the plane is a line or a point (span from Chapter 2).

**Refuted misconceptions**

- ✗ "Sliding the plane is linear." ✓ A slide moves the origin, and the constant gets double-counted in the sum rule.
- ✗ "Origin fixed ⇒ linear." ✓ $(x^2, y)$ fixes the origin but warps the spacing.
- ✗ "Linear means lines stay straight." ✓ Linear means the rule respects addition and scaling, and straight lines are one consequence of that.

**Next unit (ch03.it02, Matrix-Vector Multiplication):** you now know that $T(\vec e_1)$ and $T(\vec e_2)$ pin down a linear transformation completely. The next unit gives that pair of landing spots a compact notation and turns the prediction formula into a fast computation.
