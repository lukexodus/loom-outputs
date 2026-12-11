## Absolute Value as Distance

### Advance Organizer

**Where this sits:** Chapter 4 (Inequalities and Absolute Value), Unit 26 of 88.

**Refresher (Linear Inequalities and Intervals):** A linear inequality is solved with order-preserving moves, and the symbol flips when you multiply or divide by a negative number. Its solution set is an interval, such as $(3,7)$ or $x<3$.

**Problem this unit solves:** You already know $|x|$ is the distance from zero. Now the bars wrap a whole expression, as in $|x-5|<2$. You can't isolate $x$ by undoing operations from the outside in, because the bars hide which direction $x$ sits from $5$. This unit gives you three tools:

1. A picture that predicts the answer.
2. A case split that confirms it.
3. A rewrite into a compound inequality, which is two inequalities joined by "and" or "or".

**Spiral links:**

- Signed numbers on the number line (ch00.it01): the subtraction $x-5$ is a signed movement.
- Implication and equivalence (ch02.it02): each rewrite below is an "if and only if", so no solutions are lost or added.

> [!question] Entry Prediction  
> A relay tower stands at mark $5$ on a straight road. Using only the number line, predict:  
> (a) Which marks $x$ are less than $2$ units from the tower? Write the answer as an inequality on $x$.  
> (b) Which marks are more than $2$ units from the tower?  
> Decide whether each answer is a single chain or two separate pieces.

> [!check]- Answer & Why  
> (a) $3<x<7$. Walking $2$ left of $5$ lands on $3$ and walking $2$ right lands on $7$. Strictly less than $2$ away means strictly between them, with both limits holding at once ("and").  
> (b) $x<3$ or $x>7$. Being far from $5$ can happen on the left or on the right. No number is on both sides at once, so the answer is two separate pieces joined by "or".

### Concrete-to-Abstract Model

#### Grounded case: a bus stop on a road

A bus stop sits at mark $5$. You stand at mark $x$. Subtraction $x-5$ gives the **signed movement** from the stop to you. Its sign is the direction (positive means right, negative means left) and its size is the length. Absolute value drops the direction and keeps the length.

| Your mark $x$ | Movement $x-5$ | Direction | Distance $\lvert x-5\rvert$ |
| --- | --- | --- | --- |
| $8$ | $3$ | right | $3$ |
| $5$ | $0$ | none | $0$ |
| $1$ | $-4$ | left | $4$ |
| $-2$ | $-7$ | left | $7$ |

**Concept 1: $|x-a|$ as distance from $a$.** The expression $|x-a|$ is the distance between $x$ and $a$ on the number line. We call $a$ the **center**. When $a=0$ this is $|x-0|=|x|$, the distance from zero you already know. Walking from $a$ to $x$ is the same length as walking from $x$ to $a$.

**Concept 2: Case analysis.** A **case analysis** splits a problem into complete, non-overlapping situations and solves each one separately. Here the situation is decided by the sign of $x-a$:

$$
|x-a|=\begin{cases} x-a & \text{if } x-a\ge 0 \\ -(x-a)=a-x & \text{if } x-a<0 \end{cases}
$$

**Why:** If $x$ is at or right of $a$, the movement is already non-negative and equals the distance, so the bars change nothing. If $x$ is left of $a$, the movement is negative, and the distance is its opposite, which is positive. Each case also carries its own condition, and an answer from a case counts only if that case's condition holds too.

#### Structural picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" width="100%" role="img" aria-label="Two number lines with center 5 and allowed distance 2 (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Distance from a = 5: inside versus outside 2 units (svg_diagram)</title>  
<text x="40" y="22" fill="currentColor">|x − 5| &lt; 2 : inside, both limits at once (and)</text>  
<text x="320" y="42" text-anchor="middle" fill="currentColor">a = 5</text>  
<text x="264" y="58" text-anchor="middle" font-size="12" fill="currentColor">← 2 →</text>  
<text x="376" y="58" text-anchor="middle" font-size="12" fill="currentColor">← 2 →</text>  
<line x1="40" y1="70" x2="600" y2="70" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="64" x2="40" y2="76" stroke="currentColor" />  
<line x1="96" y1="64" x2="96" y2="76" stroke="currentColor" />  
<line x1="152" y1="64" x2="152" y2="76" stroke="currentColor" />  
<line x1="208" y1="64" x2="208" y2="76" stroke="currentColor" />  
<line x1="264" y1="64" x2="264" y2="76" stroke="currentColor" />  
<line x1="320" y1="64" x2="320" y2="76" stroke="currentColor" />  
<line x1="376" y1="64" x2="376" y2="76" stroke="currentColor" />  
<line x1="432" y1="64" x2="432" y2="76" stroke="currentColor" />  
<line x1="488" y1="64" x2="488" y2="76" stroke="currentColor" />  
<line x1="544" y1="64" x2="544" y2="76" stroke="currentColor" />  
<line x1="600" y1="64" x2="600" y2="76" stroke="currentColor" />  
<text x="40" y="96" text-anchor="middle" fill="currentColor">0</text>  
<text x="96" y="96" text-anchor="middle" fill="currentColor">1</text>  
<text x="152" y="96" text-anchor="middle" fill="currentColor">2</text>  
<text x="208" y="96" text-anchor="middle" fill="currentColor">3</text>  
<text x="264" y="96" text-anchor="middle" fill="currentColor">4</text>  
<text x="320" y="96" text-anchor="middle" fill="currentColor">5</text>  
<text x="376" y="96" text-anchor="middle" fill="currentColor">6</text>  
<text x="432" y="96" text-anchor="middle" fill="currentColor">7</text>  
<text x="488" y="96" text-anchor="middle" fill="currentColor">8</text>  
<text x="544" y="96" text-anchor="middle" fill="currentColor">9</text>  
<text x="600" y="96" text-anchor="middle" fill="currentColor">10</text>  
<line x1="208" y1="70" x2="432" y2="70" stroke="`#4a90d9`" stroke-width="8" />  
<circle cx="320" cy="70" r="3.5" fill="currentColor" />  
<circle cx="208" cy="70" r="6" fill="`#ffffff`" stroke="`#4a90d9`" stroke-width="2.5" />  
<circle cx="432" cy="70" r="6" fill="`#ffffff`" stroke="`#4a90d9`" stroke-width="2.5" />  
<text x="40" y="122" fill="currentColor">|x − 5| &gt; 2 : outside, either side (or)</text>  
<text x="320" y="142" text-anchor="middle" fill="currentColor">a = 5</text>  
<text x="264" y="158" text-anchor="middle" font-size="12" fill="currentColor">← 2 →</text>  
<text x="376" y="158" text-anchor="middle" font-size="12" fill="currentColor">← 2 →</text>  
<line x1="40" y1="170" x2="600" y2="170" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="164" x2="40" y2="176" stroke="currentColor" />  
<line x1="96" y1="164" x2="96" y2="176" stroke="currentColor" />  
<line x1="152" y1="164" x2="152" y2="176" stroke="currentColor" />  
<line x1="208" y1="164" x2="208" y2="176" stroke="currentColor" />  
<line x1="264" y1="164" x2="264" y2="176" stroke="currentColor" />  
<line x1="320" y1="164" x2="320" y2="176" stroke="currentColor" />  
<line x1="376" y1="164" x2="376" y2="176" stroke="currentColor" />  
<line x1="432" y1="164" x2="432" y2="176" stroke="currentColor" />  
<line x1="488" y1="164" x2="488" y2="176" stroke="currentColor" />  
<line x1="544" y1="164" x2="544" y2="176" stroke="currentColor" />  
<line x1="600" y1="164" x2="600" y2="176" stroke="currentColor" />  
<text x="40" y="196" text-anchor="middle" fill="currentColor">0</text>  
<text x="96" y="196" text-anchor="middle" fill="currentColor">1</text>  
<text x="152" y="196" text-anchor="middle" fill="currentColor">2</text>  
<text x="208" y="196" text-anchor="middle" fill="currentColor">3</text>  
<text x="264" y="196" text-anchor="middle" fill="currentColor">4</text>  
<text x="320" y="196" text-anchor="middle" fill="currentColor">5</text>  
<text x="376" y="196" text-anchor="middle" fill="currentColor">6</text>  
<text x="432" y="196" text-anchor="middle" fill="currentColor">7</text>  
<text x="488" y="196" text-anchor="middle" fill="currentColor">8</text>  
<text x="544" y="196" text-anchor="middle" fill="currentColor">9</text>  
<text x="600" y="196" text-anchor="middle" fill="currentColor">10</text>  
<line x1="40" y1="170" x2="208" y2="170" stroke="`#4a90d9`" stroke-width="8" />  
<line x1="432" y1="170" x2="600" y2="170" stroke="`#4a90d9`" stroke-width="8" />  
<polygon points="34,170 44,164 44,176" fill="`#4a90d9`" />  
<polygon points="606,170 596,164 596,176" fill="`#4a90d9`" />  
<circle cx="320" cy="170" r="3.5" fill="currentColor" />  
<circle cx="208" cy="170" r="6" fill="`#ffffff`" stroke="`#4a90d9`" stroke-width="2.5" />  
<circle cx="432" cy="170" r="6" fill="`#ffffff`" stroke="`#4a90d9`" stroke-width="2.5" />  
</svg>

Open circles mark excluded endpoints, which is what a strict inequality ($<$ or $>$) means.

#### The invariant

**Concept 3: Equivalent compound inequalities.** Two statements are equivalent when they have the same solution set. For an allowed distance $r>0$ (the default throughout this unit):

$$
|x-a|<r \iff -r<x-a<r \iff a-r<x<a+r
$$

$$
|x-a|>r \iff x-a<-r \ \text{ or } \ x-a>r \iff x<a-r \ \text{ or } \ x>a+r
$$

**Why each arrow holds:**

- **First arrow:** "Distance from $a$ is less than $r$" means the signed movement $x-a$ cannot exceed $r$ to the right and cannot exceed $r$ to the left, at the same time.
- **Last step:** Adding $a$ to every part is an order-preserving move.
- **The same rule for any expression.** If $u$ is any expression, $|u|<r \iff -r<u<r$. Then $u$ can be $x-a$ or something like $2x-1$.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: solve $|x-5|<2$

**Step 1, predict from the picture.** The center is $5$, the allowed distance is $2$, and "less than" means inside. So the prediction is $3<x<7$.

**Step 2, confirm by cases.**

| Line | Reason |
| --- | --- |
| **Case 1:** assume $x-5\ge 0$, so $x\ge 5$ | Sign of the inside decides which rule applies |
| $|x-5|=x-5$ | Non-negative inside: the bars change nothing |
| $x-5<2$ | Replace $|x-5|$ in the original inequality |
| $x<7$ | Add $5$ to both sides (order preserved) |
| $5\le x<7$ | The answer must also satisfy the case's own condition $x\ge5$ |
| **Case 2:** assume $x-5<0$, so $x<5$ | The only other possibility |
| $|x-5|=-(x-5)=5-x$ | Negative inside: the bars flip the sign |
| $5-x<2$ | Replace $|x-5|$ |
| $-x<-3$ | Subtract $5$ from both sides |
| $x>3$ | Multiply by $-1$, which reverses the order |
| $3<x<5$ | The answer must also satisfy $x<5$ |

**Step 3, combine.** $x$ is in Case 1 or Case 2, so the solution set is "$3<x<5$ or $5\le x<7$". These pieces meet at $5$ with no gap, giving $3<x<7$, or $(3,7)$. This matches the prediction.

**Step 4, verify by substitution.**

- $x=6$: $|1|=1<2$ ✓
- $x=3.5$: $|-1.5|=1.5<2$ ✓
- $x=7$: $|2|=2$, not less than $2$, so it is correctly excluded.
- $x=2$: $|-3|=3$, so it is correctly excluded.

**Shortcut, now justified.** Use the compound rewrite:

| Line | Reason |
| --- | --- |
| $-2<x-5<2$ | $|u|<r \iff -r<u<r$ with $u=x-5$ |
| $3<x<7$ | Add $5$ to every part |

#### Worked Example B: solve $|x-5|>2$

The picture says "outside", so predict $x<3$ or $x>7$. The cases confirm it:

- **Case $x\ge5$:** $x-5>2$ gives $x>7$, which also satisfies $x\ge5$.
- **Case $x<5$:** $5-x>2$ gives $x<3$, which also satisfies $x<5$.
- **Combine:** $x<3$ or $x>7$.

The rewrite is $x-5<-2$ or $x-5>2$, which gives the same answer.

#### Faded Example 1

> [!question] Faded Step: $|x+4|<3$  
> Setup (given): $x+4=x-(-4)$, so the center is $a=-4$ and the allowed distance is $3$.  
> Rewrite (given): $-3<x+4<3$.  
> **Your step:** Finish solving for $x$, state the interval, and verify with one number inside and one at an endpoint.

> [!check]- Answer & Why  
> Subtract $4$ from every part (order-preserving): $-7<x<-1$, so the interval is $(-7,-1)$.  
> **Picture check:** Going $3$ units either side of $-4$ lands on $-7$ and $-1$.  
> **Verification by substitution:** $x=-4$ gives $|0|=0<3$ ✓. $x=-1$ gives $|3|=3$, which is not less than $3$, so it is excluded ✓.  
> **Why it works:** A center of $-4$ is written $x-(-4)=x+4$. Subtracting $4$ from every part is the same as adding the opposite of the center.

#### Faded Example 2

> [!question] Faded Step: $|2x-1|>5$  
> Use $|u|>r \iff u<-r$ or $u>r$ with $u=2x-1$. Write the "or" statement, solve each piece, then test one number from the middle region and one from each outer piece.

> [!check]- Answer & Why  
> $2x-1<-5$ or $2x-1>5$. Adding $1$ gives $2x<-4$ or $2x>6$. Dividing by $2$ gives $x<-2$ or $x>3$.  
> **Checks:** $x=0$ gives $|-1|=1$, not greater than $5$, so the middle is excluded ✓. $x=4$ gives $|7|=7>5$ ✓. $x=-3$ gives $|-7|=7>5$ ✓.  
> **Why "or":** The expression $2x-1$ must be more than $5$ away from zero, which happens on the far left or the far right. No value is on both sides at once.

#### Misconception 1: "$|a+b|=|a|+|b|$ for all $a$ and $b$"

**Counterexample:**

| $a$ | $b$ | $\lvert a+b\rvert$ | $\lvert a\rvert+\lvert b\rvert$ | Equal? |
| --- | --- | --- | --- | --- |
| $3$ | $5$ | $8$ | $8$ | yes |
| $3$ | $-5$ | $2$ | $8$ | **no** |

**Why it fails:** $a+b$ is signed movement. When the signs differ, the movements partly cancel, so $|a+b|$ is smaller. The right side adds two lengths and cancels nothing. In general $|a+b|\le|a|+|b|$, with equality exactly when $a$ and $b$ have the same sign or one is zero.

**Consequence for this unit:** Never split $|x-5|$ into $|x|$ and $|5|$. The bars wrap the whole expression, so treat $x-5$ as one unit.

#### Misconception 2: "$|x|<-3$ has solutions if you split into cases"

Run the cases honestly:

- **Case $x\ge0$:** $|x|=x$, so $x<-3$. This clashes with the case condition $x\ge0$, since no number is both. There are no solutions here.
- **Case $x<0$:** $|x|=-x$, so $-x<-3$, giving $x>3$. This clashes with $x<0$. There are no solutions here either.

The solution set is empty. The tempting mistake is stopping at "$x>3$" and forgetting the case's own condition. Test it: $x=5$ gives $|5|=5$, which is not less than $-3$.

**Distance reasoning:** A distance is never negative, so it can never be less than $-3$. The opposite statement $|x|>-3$ is true for every number $x$, because $0\ge$ distance $>-3$ always holds.

### Exit Check (Production & Transfer)

> [!question] Explain  
> In your own words, using the distance picture, explain why $|x-a|<r$ becomes one chain joined by "and", while $|x-a|>r$ becomes two pieces joined by "or". Then explain why the "or" version can never be squeezed into one chain like $a+r<x<a-r$.

> [!check]- Answer & Why  
> **Inside ($<$):** $x$ must be no more than $r$ units to the right of $a$ and no more than $r$ units to the left, both at once. That is the chain $a-r<x<a+r$.  
> **Outside ($>$):** $x$ must be farther than $r$ on at least one side, so being too far left or too far right is enough. That gives "or".  
> **Why no single chain:** $a+r<x<a-r$ would need $x$ larger than $a+r$ and smaller than $a-r$. But with $r>0$, $a+r$ is already larger than $a-r$, so no number fits. Joining the pieces with "and" would wrongly give an empty set.

> [!question] Apply and Test Boundaries  
> (a) A machine part's length $L$ (in cm) must be within $0.5$ cm of $12$ cm. "Within" includes exactly $0.5$. Write this with absolute value and solve it.  
> (b) Solve $|x-7|<0$ and $|x-7|\le0$. Explain each answer from the distance picture.

> [!check]- Answer & Why  
> (a) The inequality is $|L-12|\le0.5$. It uses $\le$ because exactly $0.5$ away is allowed. The compound form is $-0.5\le L-12\le0.5$, so $11.5\le L\le12.5$, or $[11.5,\,12.5]$ cm. **Reasonableness:** The interval is centered on $12$ and extends $0.5$ each way.  
> (b) $|x-7|<0$ has no solutions, because a distance is never negative. $|x-7|\le0$ has only $x=7$, because distance $0$ means standing exactly at $7$. **Why:** The rule $|u|<r\iff-r<u<r$ is stated for $r>0$. At $r=0$ the interval collapses, and $<$ keeps nothing.

### Retention Anchors

**Core primitives**

- $|x-a|$ is the distance between $x$ and $a$, where $a$ is the center.
- $x-a$ is the signed movement from $a$ to $x$, and the bars keep its length and drop its direction.
- Case analysis splits on the sign of $x-a$. Each case's answer must also satisfy that case's condition.

**Causal edges**

- Distance less than $r$ means both limits at once, so it is a chain: $a-r<x<a+r$.
- Distance greater than $r$ means either side suffices, so it is "or": $x<a-r$ or $x>a+r$.
- Each rewrite is an "if and only if", so the compound form and the original have the same solution set.
- Negative inside the bars means flip the sign. Multiplying or dividing by a negative still reverses the order.

**Boundary conditions**

- The rules above assume $r>0$.
- For $r<0$: $|u|<r$ has no solutions and $|u|>r$ is true for every number.
- For $r=0$: $|u|<0$ has no solutions and $|u|\le0$ gives only $u=0$.
- $|a+b|=|a|+|b|$ holds only when $a$ and $b$ have the same sign or one is zero.
- Strict inequalities exclude endpoints (open circles). Inequalities with $\le$ or $\ge$ include them.
