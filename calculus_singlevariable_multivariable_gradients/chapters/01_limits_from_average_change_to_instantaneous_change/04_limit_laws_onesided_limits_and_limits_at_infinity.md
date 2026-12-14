## Limit laws, one-sided limits, and limits at infinity

### Advance Organizer

**Where you are.** You can compute a limit by algebra (substitute, factor-and-cancel, or use a conjugate), and you can defend a limit in the closeness game: for every tolerance $\varepsilon$ you must produce a closeness $\delta$. This unit makes that game *cheap to reuse* and shows where it *stops working*.

**Problem solved.** Three situations are still awkward:

1. A formula is built from simpler pieces, such as $x^2 + 3x$ over $x + 1$. Must you run a fresh $\varepsilon$-$\delta$ game for every combination?
2. A formula behaves differently on the two sides of a point, like $|x|/x$ at $0$. What does "the limit" mean there?
3. The question is not about a point but about a counter $n$ that grows without end, as when you add up $n$ thin rectangles to estimate an area.

**New vocabulary (pre-trained).** A *sequence* is a list of numbers indexed by $n = 1, 2, 3, \dots$, written $a_n$. A *one-sided limit* lets $x$ approach $a$ from only one side. The symbol $n \to \infty$ means "$n$ keeps getting larger with no end." It does **not** mean "substitute a number called infinity."

> [!question] Entry Prediction  
> Let $S_n = \dfrac{1}{n^3}\left(1^2 + 2^2 + \dots + n^2\right)$. For $n = 10$ the numerator is $385$, so $S_{10} = 0.385$. The numerator grows as $n$ grows, but so does the denominator $n^3$.
>
> **Commit to a prediction before reading on:** as $n = 10, 100, 1000, \dots$, does $S_n$ (a) grow without bound, (b) shrink toward $0$, or (c) settle toward some positive number? If (c), guess the number.

> [!check]- Answer & Why  
> **(c), and the number is $1/3$.** Computed values: $S_{10} = 0.385$, $S_{100} \approx 0.33835$, $S_{1000} \approx 0.33383$. The sum $1^2 + \dots + n^2$ grows like a multiple of $n^3$, so the denominator $n^3$ cancels the growth instead of letting it run away (not a) or crushing it to nothing (not b). The sections below prove the value $1/3$ exactly. $S_n$ is also the total area of $n$ thin rectangles under the curve $y = x^2$ between $x = 0$ and $x = 1$, which is why this limit matters for accumulation later.

### Concrete-to-Abstract Model

#### Step 1 — Concrete: an error budget for a sum

Take $f(x) = 3x$ and $g(x) = x + 1$ as $x \to 2$. Then $\lim f = 6$ and $\lim g = 3$. The claim: $f + g = 4x + 1$ has limit $6 + 3 = 9$.

Suppose the challenger says $\varepsilon = 0.1$. We split that tolerance in half and give each piece **half the budget**:

| Piece | Must satisfy | Reduces to | Closeness needed |
| --- | --- | --- | --- |
| $f$ | $\lvert 3x - 6\rvert < 0.05$ | $3\lvert x-2\rvert < 0.05$ | $\delta_1 = 0.05/3 \approx 0.0167$ |
| $g$ | $\lvert (x+1) - 3\rvert < 0.05$ | $\lvert x-2\rvert < 0.05$ | $\delta_2 = 0.05$ |

Use the smaller closeness, $\delta = \min(\delta_1, \delta_2) = 0.0167$, so *both* pieces are within budget at once. By the triangle inequality, the total error is at most $0.05 + 0.05 = 0.1$. ✓

#### Step 2 — Abstract: the sum law, with its proof

```mermaid
flowchart TD
    A["Challenger gives ε"] --> B["Split budget: ε/2 for f, ε/2 for g"]
    B --> C["f's game gives δ1: |f − L| < ε/2"]
    B --> D["g's game gives δ2: |g − M| < ε/2"]
    C --> E["Take δ = min(δ1, δ2)"]
    D --> E
    E --> F["|(f+g) − (L+M)| ≤ |f−L| + |g−M| < ε/2 + ε/2 = ε"]
```

**Sum law.** If $\lim_{x\to a} f = L$ and $\lim_{x\to a} g = M$ (both exist), then $\lim_{x\to a}(f+g) = L + M$.

*Proof, step by step.*

1. Let $\varepsilon > 0$ be given.
2. Because $f \to L$, the game with tolerance $\varepsilon/2$ has an answer: some $\delta_1$ with $0 < |x-a| < \delta_1 \Rightarrow |f - L| < \varepsilon/2$.
3. Likewise some $\delta_2$ gives $|g - M| < \varepsilon/2$.
4. Let $\delta = \min(\delta_1, \delta_2)$. If $0 < |x-a| < \delta$, both conditions hold together.
5. Then $|(f+g) - (L+M)| = |(f-L) + (g-M)| \le |f-L| + |g-M| < \varepsilon/2 + \varepsilon/2 = \varepsilon$. ∎

**Invariant:** every limit law is a *budget-splitting* argument. You decide how much error each piece may contribute, then take the strictest closeness.

#### Step 3 — Product and quotient laws

**Product law.** If $f \to L$ and $g \to M$, then $fg \to LM$. The error needs one algebra trick:

1. $fg - LM = f(g - M) + M(f - L)$. Expanding the right side gives $fg - fM + Mf - ML$, which is the left side. ✓
2. By the triangle inequality, $|fg - LM| \le |f|\,|g - M| + |M|\,|f - L|$.
3. Budget the second term: make $|f - L| < \dfrac{\varepsilon}{2(|M|+1)}$. The "+1" avoids dividing by zero if $M = 0$. Then $|M||f-L| < \varepsilon/2$.
4. Budget the first term: $f$ is not constant, but once $|f - L| < 1$ we know $|f| < |L| + 1$. Make $|g - M| < \dfrac{\varepsilon}{2(|L|+1)}$. Then $|f||g-M| < \varepsilon/2$.
5. Take $\delta$ as the minimum of the three closenesses. The total error is below $\varepsilon$. ∎

**Quotient law.** If $f \to L$, $g \to M$, and **$M \neq 0$**, then $f/g \to L/M$.

1. Write $f/g = f \cdot (1/g)$, so the product law finishes the job once $1/g \to 1/M$.
2. Since $M \ne 0$, once $|g - M| < |M|/2$ we get $|g| > |M|/2$. So $g$ stays away from $0$.
3. Then $\left|\dfrac1g - \dfrac1M\right| = \dfrac{|M - g|}{|g||M|} < \dfrac{2|g - M|}{M^2}$, which is as small as we like by making $g$ close enough to $M$. ∎

**Why the condition $M \ne 0$ is not optional.** Step 2 fails when $M = 0$, and the quotient can do anything:

| As $x \to 0$ | Numerator → | Denominator → | Quotient behaves like | Limit |
| --- | --- | --- | --- | --- |
| $x/x$ | $0$ | $0$ | $1$ | $1$ |
| $x^2/x$ | $0$ | $0$ | $x$ | $0$ |
| $x/x^2$ | $0$ | $0$ | $1/x$ (values $10, 100, 1000, \dots$ on the right) | none |

All three are "$0/0$" forms with three different outcomes. This is why $0/0$ is a signal to simplify first, never an answer.

#### Step 4 — One-sided limits

**Definition.** $\lim_{x \to a^-} f(x) = L$ plays the closeness game using only $x$ with $a - \delta < x < a$ (the left side). $\lim_{x \to a^+} f(x) = L$ uses only $a < x < a + \delta$ (the right side).

**Theorem.** $\lim_{x\to a} f(x) = L$ exists **if and only if** both one-sided limits exist and both equal $L$.

*Why.* The two-sided condition $0 < |x - a| < \delta$ means $a - \delta < x < a + \delta$ with $x \ne a$, so it contains *both* sides. If the left game needs $\delta_-$ and the right game needs $\delta_+$, take $\delta = \min(\delta_-, \delta_+)$. Conversely, if the two-sided limit exists, restricting to one side only makes the game easier.

**Concrete case: $|x|/x$ at $0$.** For $x > 0$, $|x| = x$, so the ratio is $1$. For $x < 0$, $|x| = -x$, so the ratio is $-1$.

| $x$ | $-0.1$ | $-0.01$ | $-0.001$ | $0.001$ | $0.01$ | $0.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\lvert x\rvert/x$ | $-1$ | $-1$ | $-1$ | $1$ | $1$ | $1$ |

Left-hand limit: $-1$. Right-hand limit: $+1$. They disagree, so the two-sided limit does not exist.

*Direct proof.* Suppose some $L$ were the limit, and play $\varepsilon = 1$. Any $\delta$ includes points of both signs, so we would need $|1 - L| < 1$ and $|-1 - L| < 1$. Then $2 = |1 - (-1)| \le |1 - L| + |L + 1| < 2$, a contradiction. No $L$ survives.

**Spiral link: the speedometer.** For $s(t) = t^2$ meters, the average speed on $[t, t+h]$ is $2t + h$. For negative $h$ this reads the interval *backward* in time, $[t+h, t]$. At $t = 3$:

| $h$ | $-0.1$ | $-0.01$ | $0.01$ | $0.1$ |
| --- | --- | --- | --- | --- |
| Average speed (m/s) | $5.9$ | $5.99$ | $6.01$ | $6.1$ |

The looking-back and looking-ahead averages both settle toward $6$ m/s. That agreement is what makes "the speed at exactly $t = 3$" a single, well-defined number. A speedometer whose backward and forward readings disagreed would have no honest reading.

#### Step 5 — Limits as $n \to \infty$

The closeness game changes only in its "closeness" part. Instead of "$x$ within $\delta$ of $a$," it says: **for every $\varepsilon$ there is a cutoff $N$ such that every $n > N$ has $|a_n - L| < \varepsilon$.** The sum, product, and quotient laws hold with the same proofs, using $N = \max(N_1, N_2)$ in place of $\delta = \min(\delta_1, \delta_2)$.

**Fact 1: $1/n \to 0$.** Given $\varepsilon$, choose $N > 1/\varepsilon$. Then $n > N$ gives $1/n < 1/N < \varepsilon$. For $\varepsilon = 0.001$, $N = 1000$ works.

**Fact 2: $r^n \to 0$ when $|r| < 1$.** Each step multiplies by a number smaller than $1$ in size, so the size shrinks every time. For $r = 0.9$: $0.9^{10} \approx 0.349$, $0.9^{50} \approx 0.0052$, $0.9^{100} \approx 0.000027$.

*Why a cutoff exists.* $|r|^n < \varepsilon \iff n \ln|r| < \ln\varepsilon \iff n > \dfrac{\ln\varepsilon}{\ln|r|}$. The inequality flips because $\ln|r| < 0$. For $r = 0.9$ and $\varepsilon = 0.001$, the cutoff is $\dfrac{-6.908}{-0.1054} \approx 65.6$, so $n \ge 66$ suffices.

**Boundary:** if $|r| \ge 1$, $r^n$ does not shrink. For $r = 1$ it stays at $1$. For $r = -1$ it flips between $\pm 1$, so no limit exists.

#### Step 6 — Bridge to gradients and chains

Later objects (slopes, areas, gradients, Jacobians) are all *limits of vectors or of ratios*. Two consequences of this unit carry forward:

- **Coordinate-wise limits.** A limit of a vector is the vector of its coordinate limits, because each coordinate is a separate game. The dot product is built from sums and products, so the laws give $\lim (u \cdot v) = (\lim u) \cdot (\lim v)$. Check: $u(t) = (t, 2)$ and $v(t) = (3, t)$ at $t \to 1$ give $(1,2)\cdot(3,1) = 5$, and directly $u\cdot v = 5t \to 5$. ✓ For Physics 02, a moving particle approaches a point exactly when each coordinate does.
- **Shrinking-by-a-factor.** An update that multiplies an error by a fixed factor $r$ each step leaves error $r^n e_0$ after $n$ steps. Fact 2 says it vanishes exactly when $|r| < 1$. Training loops in machine learning (gradient descent, named later) rely on this behavior.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1 — Laws on a quotient

**Task:** $\displaystyle\lim_{x\to 2}\frac{x^2 + 3x}{x + 1}$.

1. **Limits of the building blocks.** $\lim x = 2$ and $\lim c = c$ for any constant (each is a one-line $\varepsilon$-$\delta$ game, with $\delta = \varepsilon$ for $x$).
2. **Numerator by the product and sum laws.** $\lim x^2 = 2\cdot 2 = 4$ and $\lim 3x = 3 \cdot 2 = 6$, so the numerator tends to $4 + 6 = 10$.
3. **Denominator by the sum law.** $\lim (x + 1) = 2 + 1 = 3$.
4. **Check the quotient law's condition.** The denominator's limit is $3 \ne 0$, so the quotient law applies.
5. **Result:** $10/3$.

*Why each step is licensed:* every law needs its pieces' limits to exist, and step 4 is the specific condition the quotient law adds.

#### Worked Example 2 — One-sided limits, and the limit ignoring the point

Define

$$
f(x) = \begin{cases} x + 1 & x < 2 \\ 10 & x = 2 \\ x^2 - 1 & x > 2. \end{cases}
$$

1. **Left side** ($x < 2$): $f(x) = x + 1$, so $\lim_{x\to 2^-} f = 2 + 1 = 3$.
2. **Right side** ($x > 2$): $f(x) = x^2 - 1$, so $\lim_{x\to 2^+} f = 4 - 1 = 3$.
3. **Compare.** Both sides give $3$, so by the theorem $\lim_{x \to 2} f(x) = 3$.
4. **The stray value.** $f(2) = 10$ plays no role, because $0 < |x - 2|$ excludes $x = 2$ from the game.

If the right branch were $x^2 - 2$ instead, the right-hand limit would be $2$, the sides would disagree ($3 \ne 2$), and the two-sided limit would not exist.

> [!question]  
> **Faded step (limits at infinity).** Fill in the blanks to find $\displaystyle\lim_{n\to\infty}\frac{1}{n^2}\cdot\frac{n(n+1)}{2}$. This is the area of $n$ right-endpoint rectangles under $y = x$ on $[0,1]$.
>
> 1. Cancel one $n$: the expression equals $\dfrac{n+1}{2n} = \dfrac{1}{2}\left(\_\_\_\right)$.
> 2. Take the limit using the sum law and $1/n \to 0$: $\_\_\_$.
> 3. Sanity check against an area you know.

> [!check]- Answer & Why
>
> 1. $\dfrac{n+1}{2n} = \dfrac12\left(1 + \dfrac1n\right)$. Dividing each term of the numerator by $n$ keeps every piece a thing whose limit we know.
> 2. $\lim \dfrac1n = 0$ and $\lim 1 = 1$, so the sum law gives $1 + 0 = 1$, and the constant multiple gives $\dfrac12 \cdot 1 = \dfrac12$.
> 3. The region under $y = x$ on $[0,1]$ is a right triangle with base $1$ and height $1$, whose area is $\tfrac12 \cdot 1 \cdot 1 = \tfrac12$. ✓ The limit matches the geometry.

#### Worked Example 3 — The target computation

**Task:** $\displaystyle\lim_{n\to\infty} S_n$ for $S_n = \sum_{k=1}^n \left(\frac{k}{n}\right)^2\frac1n$, the area of $n$ rectangles of width $1/n$ and height $(k/n)^2$.

1. **Pull out constants (sigma linearity).** $\dfrac{1}{n^2}\cdot\dfrac1n$ does not depend on $k$, so $S_n = \dfrac{1}{n^3}\sum_{k=1}^n k^2$.
2. **Use the known sum.** $\sum_{k=1}^n k^2 = \dfrac{n(n+1)(2n+1)}{6}$.
3. **Distribute $n^3$ over the three factors.** $S_n = \dfrac{1}{6}\cdot\dfrac{n}{n}\cdot\dfrac{n+1}{n}\cdot\dfrac{2n+1}{n} = \dfrac16\left(1 + \dfrac1n\right)\left(2 + \dfrac1n\right)$.
4. **Apply the laws.** $\lim\left(1 + \tfrac1n\right) = 1$ and $\lim\left(2 + \tfrac1n\right) = 2$ (sum law, $1/n \to 0$). The product law gives $\tfrac16 \cdot 1 \cdot 2 = \tfrac13$.
5. **Numeric check.** At $n = 1000$: $\tfrac16(1.001)(2.001) \approx 0.33383$, close to $\tfrac13$. ✓

#### Misconception Repair

**Misconception 1: "If the left-hand limit exists, the limit exists."** *Refutation:* for $|x|/x$ at $0$, the left-hand limit exists and equals $-1$, yet the two-sided limit does not exist, since the right-hand limit is $+1$. The two-sided game needs **both** sides to agree. A one-sided limit tells you only half of the story.

**Misconception 2: "Infinity is a number you can plug in, so $\infty/\infty = 1$."** *Refutation:* each of the following is an "$\infty/\infty$" shape as $n \to \infty$:

| Ratio | Simplified | Limit |
| --- | --- | --- |
| $n/n$ | $1$ | $1$ |
| $n^2/n$ | $n$ | grows without bound |
| $n/n^2$ | $1/n$ | $0$ |

A symbol that allows three different answers is not a number. The laws require *finite limits that exist*, and $n$ has no finite limit. The safe technique is the one used above: divide every term by the highest power of $n$, so each piece becomes a constant or a power of $1/n$.

> [!question]  
> **Faded step (one side at a time).** Find $\displaystyle\lim_{x\to 2}\frac{x^2 - 4}{|x - 2|}$ or show it does not exist.
>
> 1. For $x > 2$: $|x - 2| = \_\_\_$, so the expression simplifies to $\_\_\_$ with right-hand limit $\_\_\_$.
> 2. For $x < 2$: $|x - 2| = \_\_\_$, so the expression simplifies to $\_\_\_$ with left-hand limit $\_\_\_$.
> 3. Conclusion?

> [!check]- Answer & Why
>
> 1. For $x > 2$, $|x-2| = x - 2$, and $\dfrac{(x-2)(x+2)}{x-2} = x + 2$ (factor-and-cancel is allowed because $x \ne 2$). The right-hand limit is $4$.
> 2. For $x < 2$, $|x-2| = -(x-2) = 2 - x$, so $\dfrac{(x-2)(x+2)}{-(x-2)} = -(x+2)$. The left-hand limit is $-4$.
> 3. $4 \ne -4$, so **the limit does not exist**. The absolute value hides a sign change, and the only way to see it is to split into sides.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In the sum-law proof, (a) why must each piece be given $\varepsilon/2$ instead of the full $\varepsilon$, and (b) why is $\delta$ chosen as the *minimum* of $\delta_1$ and $\delta_2$ rather than the larger one?

> [!check]- Answer & Why  
> (a) The two errors add in the worst case (triangle inequality). If each were allowed $\varepsilon$, the total could reach $2\varepsilon$, which exceeds the budget. Halves guarantee a total strictly below $\varepsilon$.  
> (b) $\delta_1$ only guarantees $f$'s error is small, and $\delta_2$ only guarantees $g$'s. An $x$ inside the larger of the two windows might still be outside the smaller, where one function's guarantee is lost. The minimum is the only window in which both guarantees hold at once.

> [!question]  
> **Novel application.** Right-endpoint rectangles under $y = x$ on $[0, 2]$, with $n$ rectangles of width $2/n$, have total area $A_n = \sum_{k=1}^n \dfrac{2k}{n}\cdot\dfrac{2}{n}$. Find $\lim_{n\to\infty} A_n$ unaided, and check it against a triangle.

> [!check]- Answer & Why
>
> 1. Pull constants out: $A_n = \dfrac{4}{n^2}\sum_{k=1}^n k = \dfrac{4}{n^2}\cdot\dfrac{n(n+1)}{2} = \dfrac{2(n+1)}{n} = 2\left(1 + \dfrac1n\right)$.
> 2. Sum and constant-multiple laws with $1/n \to 0$ give $2(1 + 0) = 2$.
> 3. The region is a right triangle with base $2$ and height $2$, area $\tfrac12 \cdot 2 \cdot 2 = 2$. ✓ The limit is the exact area.

> [!question]  
> **Boundary judgment.** A student argues: "$\lim_{x\to 0}\dfrac{x^2 + x}{x}$ does not exist, because the denominator's limit is $0$ and the quotient law forbids it." Is the conclusion right? Separately, can two functions with *no* limit at $a$ have a sum that *does* have a limit?

> [!check]- Answer & Why  
> The conclusion is wrong. The quotient law's condition fails, which means **the law says nothing**, not that the limit is absent. Simplify first (factor-and-cancel, valid since $x \ne 0$): $\dfrac{x(x+1)}{x} = x + 1 \to 1$. So the limit is $1$.  
> Yes to the second question: $f(x) = |x|/x$ and $g(x) = -|x|/x$ have no limit at $0$, yet $f + g = 0$ everywhere else, so the sum's limit is $0$. The laws say "if both limits exist, then the combination's limit follows," and the converse is not claimed.

### Retention Anchors

**Core primitives**

- Every limit law is an $\varepsilon$-budget split among pieces, with $\delta = \min$ of the pieces' closenesses (or $N = \max$ of cutoffs for $n \to \infty$).
- A two-sided limit exists iff both one-sided limits exist and are equal.
- $1/n \to 0$, and $r^n \to 0$ when $|r| < 1$. Limits at infinity are computed by dividing through by the highest power of $n$.

**Causal edges**

- Error adds under sums, so budgets are halved. This is the triangle inequality at work.
- $\lvert x\rvert/x$ gives $-1$ on the left and $+1$ on the right, so the two-sided game cannot be won.
- $\tfrac16(1 + \tfrac1n)(2 + \tfrac1n) \to \tfrac13$ because each factor settles by the laws, and the settled product equals the exact area under $y = x^2$ on $[0,1]$.

**Boundary conditions**

- The sum, product, and quotient laws require **both limits to exist** (finite). If either fails, the laws say nothing, and the combined limit may still exist.
- The quotient law fails when the denominator's limit is $0$. Simplify first, since the answer can be a number, "none," or anything in between.
- $\infty$ is not a number. $n \to \infty$ describes a process, and "$\infty/\infty$" has no fixed value.
- $r^n \to 0$ fails when $|r| \ge 1$.

**Next Steps**

- The next unit, ch01.it05, asks when the limit at a point *equals the value of the function there* (the stray $f(2) = 10$ from Worked Example 2 is a preview).
- **Related Topics:** closeness game (ch01.it03), algebraic limits (ch01.it02), sigma notation and sum formulas, vector dot products.
