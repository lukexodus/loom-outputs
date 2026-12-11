## Transforming Graphs

### Advance Organizer

In Chapter 5 you learned that a graph is the set of all ordered pairs $(x, y)$ that make an equation true. In this chapter you learned that a function gives exactly one output for each input. Together these suggest a shortcut. Many functions are close relatives of one another, and if you know the picture of one, you can draw the pictures of its relatives without plotting a single new point.

**The problem this unit solves:** how to sketch $2|x - 3| + 1$ or $-\sqrt{2(x+1)} + 3$ quickly and correctly, and how to explain why the graph moves the way it does. The surprising part is that a change inside the brackets moves the graph the opposite way from what the sign suggests.

**Quick refreshers (one sentence each):**

- *What counts as a function:* each input $x$ has exactly one output, written $f(x)$, so each vertical line meets the graph at most once.
- *Absolute value as distance:* $|x - a|$ is the distance between $x$ and $a$ on the number line, so it is never negative.
- *Roots:* $\sqrt{x}$ is the nonnegative number whose square is $x$, and it exists only for $x \ge 0$.

**Three ideas introduced here:** *parent graphs*, *shifts*, and *reflections and stretches*.

*Scope note:* We use four parent graphs. We assume throughout that the numbers $a$ and $b$ in the general formula are not $0$, because a zero value collapses the graph to a flat line. The graph of $\frac{1}{x}$ is left for later, since it has features we have not met yet.

---

> [!question] Entry Prediction  
> Let $f(x) = |x|$. Its graph is a V-shape with the sharp corner at $(0, 0)$. Now look at $g(x) = |x - 2|$.  
> Before reading further, commit to a guess: does the corner of $g$ sit **left** or **right** of the origin, and where exactly? Use whatever reasoning you like, including the distance meaning of $|x - 2|$.

> [!check]- Answer & Why  
> The corner sits at $(2, 0)$, which is **right** of the origin.  
> The corner of a V is where the output is $0$. Since $|x - 2|$ is the *distance from $x$ to $2$*, it equals $0$ exactly when $x = 2$. If you guessed "left" because of the minus sign, that is the most common trap, and the rest of this unit explains why it fails.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

A bakery, Store A, sells $S(t)$ pandesal on day $t$ of the month. Store B opens **2 days later** and copies Store A's pattern exactly, so Store B's sales on day $t$ are $g(t) = S(t - 2)$.

- Store B on day 5 sells $S(5 - 2) = S(3)$, which is what Store A sold on day 3.
- Store A's busy day 3 shows up at Store B on day **5**, which is later, so to the right on a timeline.

Subtracting $2$ *delayed* the pattern. A pattern that arrives 2 days later is the same pattern moved **right**.

#### Step 2: Representational table

Here is the parent $f(x) = |x|$ next to two relatives, computed point by point.

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $f(x) = \lvert x \rvert$ | 2 | 1 | 0 | 1 | 2 | 3 | 4 |
| $\lvert x - 2 \rvert$ | 4 | 3 | 2 | 1 | **0** | 1 | 2 |
| $\lvert x \rvert + 3$ | 5 | 4 | **3** | 4 | 5 | 6 | 7 |

- In the middle row the output $0$ appears at $x = 2$ instead of $x = 0$. The pattern moved **right 2**.
- In the bottom row every output is $3$ larger. The pattern moved **up 3**.

(svg_diagram) The picture below shows the same shift.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 200" width="420" role="img"><title>(svg_diagram) Graph of f(x) = |x| in blue and g(x) = |x − 2| in red; the red V is the blue V moved 2 units right.</title><line x1="0" y1="160" x2="280" y2="160" stroke="currentColor" /><line x1="90" y1="10" x2="90" y2="190" stroke="currentColor" /><polyline points="0,70 90,160 180,70" stroke="`#1f77b4`" fill="none" stroke-width="3" /><polyline points="60,70 150,160 240,70" stroke="`#d62728`" fill="none" stroke-width="3" /><line x1="90" y1="182" x2="146" y2="182" stroke="currentColor" marker-end="url(#ah)" /><text x="62" y="174" font-size="10" fill="currentColor">(0, 0)</text><text x="154" y="174" font-size="10" fill="currentColor">(2, 0)</text><text x="98" y="196" font-size="10" fill="currentColor">moved 2 right</text><text x="190" y="30" font-size="11" fill="`#1f77b4`">f(x) = |x|</text><text x="190" y="46" font-size="11" fill="`#d62728`">g(x) = |x − 2|</text></svg>

*Text description for readers whose viewer hides the picture:* two V-shapes of the same size. The blue one has its corner at $(0, 0)$ and the red one has its corner at $(2, 0)$.

#### Step 3: Abstract rules

Let $f$ be any function. Each move below changes either the **output** $y$ or the **input** $x$ of every point on the graph.

| Formula | Name | Effect on every point $(x_0, y_0)$ of the parent graph |
| --- | --- | --- |
| $f(x) + k$ | vertical shift | $y_0 \to y_0 + k$ (up if $k > 0$, down if $k < 0$) |
| $f(x - h)$ | horizontal shift | $x_0 \to x_0 + h$ (right if $h > 0$, left if $h < 0$) |
| $-f(x)$ | reflection across the $x$-axis | $y_0 \to -y_0$ |
| $f(-x)$ | reflection across the $y$-axis | $x_0 \to -x_0$ |
| $a \cdot f(x)$ | vertical stretch (or squeeze) | $y_0 \to a\,y_0$ |
| $f(b\,x)$ | horizontal squeeze (or stretch) | $x_0 \to x_0 / b$ |

A **reflection** flips the graph like a mirror image. A **stretch** pulls the graph away from an axis, and a **squeeze** pushes it toward the axis. The combined formula is

$$
g(x) = a\,f\big(b(x - h)\big) + k \quad\Longrightarrow\quad (x_0,\, y_0) \;\longmapsto\; \left(\frac{x_0}{b} + h,\;\; a\,y_0 + k\right).
$$

To confirm the formula, ask which $x$ makes the number handed to $f$ equal $x_0$. Solving $b(x - h) = x_0$ by undoing from the outside in gives $x = \frac{x_0}{b} + h$. At that $x$, the output is $a\,y_0 + k$.

---

### First-Principles Mechanism & Misconceptions

#### Parent graphs

A **parent graph** is the simplest member of a family. Every relative is a moved copy of the parent. We follow a few **anchor points** on the parent, and because transformations move points predictably, the anchors carry the whole picture.

| Parent | Formula | Shape | Natural domain | Range | Anchor points |
| --- | --- | --- | --- | --- | --- |
| Line | $f(x) = x$ | straight, rising | all real numbers | all real numbers | $(0,0),\ (1,1)$ |
| Square | $f(x) = x^2$ | U-shape opening up | all real numbers | $y \ge 0$ | $(0,0),\ (1,1),\ (-1,1)$ |
| Absolute value | $f(x) = \lvert x \rvert$ | V-shape | all real numbers | $y \ge 0$ | $(0,0),\ (1,1),\ (-1,1)$ |
| Square root | $f(x) = \sqrt{x}$ | half-U lying on its side | $x \ge 0$ | $y \ge 0$ | $(0,0),\ (1,1),\ (4,2)$ |

#### Why horizontal changes act in reverse

Vertical changes happen **after** $f$ has produced its output, so you see them as written: $+3$ means up $3$. Horizontal changes happen **before** $f$ sees the number, so the picture must undo them.

Take $g(x) = f(x - 2)$. The function $f$ gives the output $f(3)$ only when it is handed $3$. For $g$ to hand $f$ the number $3$, we need $x - 2 = 3$, so $x = 5$. The output that used to appear at $x = 3$ now appears at $x = 5$. Every output arrives **2 later**, so the graph moves **right**.

Think of it as a delay in a bus route: if the bus now leaves 2 minutes later, every stop on the route happens 2 minutes later.

#### Misconception 1: "$f(x - 2)$ shifts the graph left"

**Predict.** Many learners reason that "minus means go left."

**Refute.** Test it with $f(x) = \sqrt{x}$, which exists only for $x \ge 0$. Then $g(x) = \sqrt{x - 2}$ exists only when $x - 2 \ge 0$, that is, $x \ge 2$. The graph of $g$ *starts* at $x = 2$, so it lies to the right of where $f$ started. Moving left would have made it start at a negative $x$, which contradicts the domain.

**Repair.** Use the **key-input test.** Find the parent's key input, such as $0$ for the corner or starting point. Then solve "the number handed to $f$ equals the key input." For $f(x - 2)$ you solve $x - 2 = 0$, so $x = 2$. The key point lands at $x = 2$, which is right.

#### Misconception 2: "The order of transformations never matters"

**Predict.** If you shift and stretch, the order seems irrelevant.

**Refute.** Start with $|x|$ and compare two recipes.

| Recipe | Steps on $y$ | Result | $y$-value at $x = 0$ |
| --- | --- | --- | --- |
| Stretch by 2, then up 3 | $y \to 2y \to 2y + 3$ | $2\lvert x \rvert + 3$ | $3$ |
| Up 3, then stretch by 2 | $y \to y + 3 \to 2(y + 3)$ | $2\lvert x \rvert + 6$ | $6$ |

The graphs differ, so order matters.

**Repair.** Order matters only when two moves act on the **same coordinate** and one of them is a stretch or reflection while the other is a shift. Moves on different coordinates, such as a horizontal shift and a vertical stretch, do not interfere. The safe working order for a point is: **stretch and reflect first, then shift.** This is exactly the order in $\left(\frac{x_0}{b} + h,\ a\,y_0 + k\right)$.

> [!question] Self-Check: Predict First  
> Using the point rule, where does the anchor point $(1, 1)$ of $|x|$ land on the graph of $g(x) = 3|x| - 2$? Decide before opening the answer.

> [!check]- Answer & Why  
> $(1, 1) \mapsto (1, 1)$ for the $x$-coordinate (no horizontal change here), and $y_0 = 1 \mapsto 3(1) - 2 = 1$. It lands at $(1, 1)$.  
> This is a fixed point of this particular move: stretching by $3$ and then dropping by $2$ happens to bring $y = 1$ back to $1$. Check by substitution: $g(1) = 3|1| - 2 = 1$. ✓

---

### Worked Examples

#### Worked Example 1: $g(x) = 2\lvert x - 3 \rvert + 1$ from the parent $\lvert x \rvert$

1. **Read the parameters.** Compare with $a\,f(b(x-h)) + k$. Here $a = 2$, $b = 1$, $h = 3$, $k = 1$.  
   *Why:* the form $x - 3$ matches $x - h$ directly, so $h = 3$ with no sign flip needed.
2. **Choose anchor points** on $|x|$: $(0,0)$, $(1,1)$, $(-1,1)$.
3. **Apply the rule** $\left(\frac{x_0}{1} + 3,\ 2y_0 + 1\right)$.
   - $(0, 0) \mapsto (3, 1)$
   - $(1, 1) \mapsto (4, 3)$
   - $(-1, 1) \mapsto (2, 3)$  
     *Why:* the $x$-coordinate moves right $3$ (shift), and the $y$-coordinate is doubled then raised $1$ (stretch first, then shift).
4. **Verify by substitution.** $g(4) = 2|4 - 3| + 1 = 3$ ✓, $g(2) = 2|{-1}| + 1 = 3$ ✓, $g(3) = 1$ ✓.
5. **Describe.** A V with its corner at $(3, 1)$, narrower than the parent because the stretch by $2$ makes it rise faster.

#### Worked Example 2: $g(x) = -\sqrt{2(x + 1)} + 3$ from the parent $\sqrt{x}$

1. **Read the parameters.** $a = -1$, $b = 2$, and $x + 1 = x - (-1)$, so $h = -1$, and $k = 3$.  
   *Why:* rewriting $x + 1$ as $x - (-1)$ makes the true shift visible.
2. **Choose anchors** on $\sqrt{x}$: $(0,0)$, $(1,1)$, $(4,2)$.
3. **Apply the rule** $\left(\frac{x_0}{2} - 1,\ -y_0 + 3\right)$.
   - $(0, 0) \mapsto (-1, 3)$
   - $(1, 1) \mapsto (-0.5, 2)$
   - $(4, 2) \mapsto (1, 1)$  
     *Why:* $x_0$ is divided by $b = 2$ (horizontal squeeze), then $1$ is subtracted (shift left). $y_0$ is negated (flip over the $x$-axis), then $3$ is added (shift up).
4. **Verify.** $g(1) = -\sqrt{2 \cdot 2} + 3 = -2 + 3 = 1$ ✓, $g(-0.5) = -\sqrt{1} + 3 = 2$ ✓, $g(-1) = -0 + 3 = 3$ ✓.
5. **Check the natural domain.** We need $2(x + 1) \ge 0$, so $x \ge -1$. The graph starts at $x = -1$, which matches the anchor $(-1, 3)$ ✓.

---

### Faded Examples

> [!question] Faded Example A  
> Parent: $\lvert x \rvert$. Graph: $g(x) = \lvert x + 2 \rvert - 1$.
>
> 1. Rewrite $x + 2$ as $x - h$, so $h = $ ____.
> 2. Then $k = $ ____.
> 3. The corner $(0, 0)$ moves to ____.

> [!check]- Answer & Why
>
> 1. $x + 2 = x - (-2)$, so $h = -2$.
> 2. $k = -1$.
> 3. The corner moves to $(-2, -1)$: left $2$ and down $1$.  
>    Why: the key-input test sets $x + 2 = 0$, giving $x = -2$. The output there is $|0| - 1 = -1$. The shift is *left* even though it was written with a plus, which is the reverse effect in action.

> [!question] Faded Example B  
> Parent: $\sqrt{x}$. Graph: $g(x) = 2\sqrt{x + 3} - 5$.  
> Find (i) the images of the anchors $(0,0)$, $(1,1)$, $(4,2)$, and (ii) the natural domain of $g$. Check one image by substitution.

> [!check]- Answer & Why  
> Here $a = 2$, $b = 1$, $h = -3$, $k = -5$. The rule is $(x_0 - 3,\ 2y_0 - 5)$.  
> (i) $(0,0) \mapsto (-3, -5)$, $(1,1) \mapsto (-2, -3)$, $(4,2) \mapsto (1, -1)$.  
> (ii) We need $x + 3 \ge 0$, so $x \ge -3$.  
> Check: $g(1) = 2\sqrt{4} - 5 = -1$ ✓.  
> Why: the domain starts exactly where the shifted start point lands, $x = -3$, because shifting the graph shifts its starting input the same way.

---

### Contrasting Cases

| Formula | Which coordinate it changes | What happens to the parent $(0,0)$ | Description |
| --- | --- | --- | --- |
| $\lvert x - 2 \rvert$ | $x$ (input side) | $(2, 0)$ | Same V moved **right 2** |
| $\lvert x \rvert + 2$ | $y$ (output side) | $(0, 2)$ | Same V moved **up 2** |
| $\lvert 2x - 6 \rvert$ | $x$ (input side) | $(3, 0)$ | Rewrite as $\lvert 2(x - 3) \rvert$: squeezed to half width, **right 3** (not 6) |
| $-\sqrt{x}$ | $y$ | $(0, 0)$, branch flips | Reflected across the $x$-axis: runs down and to the right |
| $\sqrt{-x}$ | $x$ | $(0, 0)$, branch flips | Reflected across the $y$-axis: runs up and to the left |
| **Non-example:** $\lvert x \rvert + x$ | neither: adds a variable amount | not a moved copy | Equals $0$ for $x < 0$ and $2x$ for $x \ge 0$: a different shape |

**What to notice:**

- The third row shows why you must **factor $b$ out** before reading $h$. The corner appears where $2x - 6 = 0$, which is $x = 3$.
- The fourth and fifth rows look almost identical on paper but reflect across different axes. Only the *position* of the minus sign differs: on the output or on the input.
- The non-example fails because a shift needs a **constant** added. Adding $x$ changes the amount added at every point, which bends the graph instead of moving it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> In two or three sentences, explain without using the word "because the sign is backwards" why the graph of $f(x - 5)$ is the graph of $f(x)$ moved **right** by $5$. Use one specific point as evidence.

> [!check]- Answer & Why  
> For $f(x - 5)$ to output the number $f(a)$, the value $x - 5$ must equal $a$, so $x = a + 5$. The output that used to sit at $x = a$ now sits at $x = a + 5$, which is $5$ further right. For example, $f(0)$ now appears at $x = 5$.  
> The shift is a *delay*, caused by the subtraction happening before $f$ sees the input.

> [!question] 2. Discrimination  
> Sort $\lvert x \rvert - 4$, $\lvert x - 4 \rvert$, $4\lvert x \rvert$, and $\lvert 4x \rvert$ into "changes the graph **vertically**" and "changes the graph **horizontally**." Then state what each does in plain words.

> [!check]- Answer & Why  
> **Vertical:** $\lvert x \rvert - 4$ moves the graph down $4$. $4\lvert x \rvert$ stretches it vertically by $4$, making it steeper.  
> **Horizontal:** $\lvert x - 4 \rvert$ moves it right $4$. $\lvert 4x \rvert$ squeezes it horizontally to one quarter of the width.  
> Why: operations applied to the output *after* the absolute value are vertical changes, and operations applied to the number *before* the absolute value are horizontal changes. Note that $\lvert 4x \rvert$ and $4\lvert x \rvert$ happen to give the same graph here, because $\lvert 4x \rvert = 4\lvert x \rvert$. That is a property of absolute value, not a general rule. For $\sqrt{4x}$ and $4\sqrt{x}$ the two differ: $\sqrt{4x} = 2\sqrt{x}$.

> [!question] 3. Order Check  
> Starting from $\sqrt{x}$, you (a) shift right $4$ and stretch vertically by $3$, in either order, versus (b) shift up $4$ and stretch vertically by $3$, in either order. For which pair does the order change the final graph? Write the formulas.

> [!check]- Answer & Why  
> **(a)** Order does not matter. Both orders give $3\sqrt{x - 4}$, because the shift acts on the input and the stretch acts on the output, so they never interfere.  
> **(b)** Order matters. Stretch then shift gives $3\sqrt{x} + 4$. Shift then stretch gives $3(\sqrt{x} + 4) = 3\sqrt{x} + 12$.  
> Why: when both moves change the same coordinate and one is a stretch, the stretch multiplies the shift too if the shift came first.

> [!question] 4. Novel Transfer  
> Write a formula for the graph of $\lvert x \rvert$ after you **flip it upside down**, move it **4 units left**, and then move it **5 units up**. Where is its corner?

> [!check]- Answer & Why  
> Flip: $-\lvert x \rvert$. Left $4$: replace $x$ by $x + 4$. Up $5$: add $5$. The formula is $g(x) = -\lvert x + 4 \rvert + 5$.  
> The corner $(0, 0)$ goes to $(-4, 5)$. Check: $g(-4) = -0 + 5 = 5$ ✓, and $g(0) = -4 + 5 = 1$, so the graph falls away from the corner, which is correct for an upside-down V.

> [!question] 5. Spiral Link: Absolute Value as Distance  
> Using the meaning of $\lvert x - a \rvert$ as "distance from $x$ to $a$", explain why the graph of $\lvert x + 3 \rvert$ has its corner at $x = -3$ and why that is a shift **left**.

> [!check]- Answer & Why  
> Rewrite $x + 3$ as $x - (-3)$, so $\lvert x + 3 \rvert$ is the distance from $x$ to $-3$. A distance is $0$ only at the point itself, so the output $0$ occurs at $x = -3$. The parent's corner was at $0$, and $-3$ is $3$ to its left.  
> This is the distance meaning and the key-input test agreeing: both say the corner follows the number being measured *from*.

> [!question] 6. Spiral Link: The Coordinate Plane and Graphs  
> The point $(2, 8)$ lies on the graph of $f$. State the new coordinates of that point on the graph of $g(x) = \tfrac{1}{2}\,f(x + 1) - 3$. Then check that $(1, 1)$ lies on the graph of $g$ by substitution.

> [!check]- Answer & Why  
> Here $a = \tfrac{1}{2}$, $b = 1$, $h = -1$, $k = -3$. The point $(2, 8)$ maps to $\left(2 - 1,\ \tfrac{1}{2}(8) - 3\right) = (1, 1)$.  
> Check: $g(1) = \tfrac{1}{2}f(1 + 1) - 3 = \tfrac{1}{2}f(2) - 3 = \tfrac{1}{2}(8) - 3 = 1$ ✓.  
> Why: the graph is the set of all $(x, y)$ pairs satisfying $y = g(x)$, so a point is on the graph exactly when substituting its coordinates works. To get $f(2)$ we needed $x + 1 = 2$, so $x = 1$.

---

### Retention Anchors

**Lean primitives**

- A **parent graph** is the simplest member of a family; the others are moved copies of it.
- Four parents here: $x$, $x^2$, $\lvert x \rvert$, $\sqrt{x}$, each with a few anchor points.
- Output-side changes ($a$, $k$) act **as written**. Input-side changes ($b$, $h$) act **in reverse**.
- Point rule: $(x_0, y_0) \mapsto \left(\dfrac{x_0}{b} + h,\ a\,y_0 + k\right)$.

**Causal edges**

- Why horizontal moves reverse: to hand $f$ the same number as before, $x$ must compensate, so the output arrives $h$ later and the graph moves right for $f(x - h)$.
- Why $\lvert x - a \rvert$ has its corner at $a$: it is the distance from $x$ to $a$, which is $0$ only at $a$.
- Why order matters: a stretch multiplies everything already added, so on the same coordinate, scale first, then shift.
- Why $h$ needs factoring: in $f(bx - c)$ the key input is $x = c/b$, not $c$.

**Refuted misconceptions**

- ✗ "$f(x - 2)$ shifts left." ✓ It shifts **right** 2. The key-input test settles it.
- ✗ "Order never matters." ✓ It matters when a stretch or reflection and a shift act on the same coordinate; $2\lvert x \rvert + 3 \ne 2(\lvert x \rvert + 3)$.
