## Summation notation and closed-form sums

### Advance Organizer

**Where this sits.** This is Chapter 0, the pre-training chapter. Calculus is built on adding up many small pieces: areas of thin rectangles, errors over many data points, contributions from many particles. Before any of that, you need a compact way to write a long sum and a fast way to evaluate it.

**What you already have.** Two refreshers are enough:

- Order of operations: do the powers first, then multiply, then add.
- Expanding binomial powers: $(k+1)^3 = k^3 + 3k^2 + 3k + 1$, which you will use in the telescoping derivation below.

**The problem this unit solves.** Adding $1+2+\dots+1000$ one term at a time is slow and error-prone. By the end you will write sums in $\Sigma$ notation, split and simplify them, and derive two formulas that turn long sums into one-line arithmetic:

$$
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}, \qquad \sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}.
$$

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. Without adding term by term, how could you find $1+2+3+\dots+100$ quickly?
> 2. For $n = 3$, is $1^2 + 2^2 + 3^2$ equal to $(1+2+3)^2$?

> [!check]- Answer & Why
>
> 1. A strong guess is to pair the ends: $1+100$, $2+99$, $3+98$, and so on. Each pair makes $101$, and there are $50$ pairs, so the total is $5050$. The full derivation is below.
> 2. No. $1+4+9 = 14$, but $(1+2+3)^2 = 6^2 = 36$. Squaring a sum is not the same as summing squares, because squaring a sum creates cross terms (recall $(a+b)^2 = a^2 + 2ab + b^2$). This is Misconception 1, repaired below.

---

### Concrete-to-Abstract Model

#### Concrete: a sum is a loop

Here is a short program. Trace it by hand.

```python
total = 0
for k in [1, 2, 3, 4]:      # k takes each value in turn
    total = total + (2*k + 1)
```

| $k$ | term $2k+1$ | `total` after this step |
| --- | --- | --- |
| 1 | 3 | 3 |
| 2 | 5 | 8 |
| 3 | 7 | 15 |
| 4 | 9 | 24 |

Sigma notation is a compact way to write this loop:

$$
\sum_{k=1}^{4} (2k+1) = 3 + 5 + 7 + 9 = 24.
$$

#### Representational: reading the symbol

- $\Sigma$ is the capital Greek letter sigma. It means "add up".
- $k$ is the **index**, a placeholder that exists only inside the sum. Renaming it to $j$ changes nothing.
- The bottom value $k=1$ is where the index starts. The top value $4$ is where it stops. **Both ends are included.**
- The expression to the right ($2k+1$) is the rule applied to each index value.

**Counting terms.** A sum from $k=m$ to $k=n$ has $n-m+1$ terms. For $k = 3, 4, 5, 6, 7$ there are $7-3+1 = 5$ terms. Subtracting alone gives $4$ and misses one. Think of a fence: 4 gaps between 5 posts.

#### Linearity: pull out constants, split sums

Look at the $n=3$ case of $\sum (2k+1)$:

$$
(2\cdot1+1)+(2\cdot2+1)+(2\cdot3+1) = 2(1+2+3) + (1+1+1).
$$

This is only regrouping addition and applying the distributive law. In general:

$$
\sum_{k=m}^{n} \big(a f(k) + b g(k)\big) = a\sum_{k=m}^{n} f(k) + b\sum_{k=m}^{n} g(k), \qquad \sum_{k=1}^{n} c = cn.
$$

Check on the example above: $2\sum_{k=1}^{4} k + \sum_{k=1}^{4} 1 = 2(10) + 4 = 24$ ✓.

---

#### Derivation 1: the sum of the first $n$ integers (pairing)

Let $S = 1+2+\dots+n$. Write it again in reverse and add the two lists column by column.

(svg_diagram) Each of the 4 rows has 1+4, 2+3, 3+2, or 4+1 cells, so every row has $n+1 = 5$ cells.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 260" role="img" aria-label="Two staircases of 1,2,3,4 cells fit together into a 4 by 5 rectangle">  
<title>Staircase doubling for n = 4 (svg_diagram)</title>  
<rect x="50" y="30" width="40" height="40" fill="`#4a90d9`" />  
<rect x="90" y="30" width="160" height="40" fill="`#e8913a`" />  
<rect x="50" y="70" width="80" height="40" fill="`#4a90d9`" />  
<rect x="130" y="70" width="120" height="40" fill="`#e8913a`" />  
<rect x="50" y="110" width="120" height="40" fill="`#4a90d9`" />  
<rect x="170" y="110" width="80" height="40" fill="`#e8913a`" />  
<rect x="50" y="150" width="160" height="40" fill="`#4a90d9`" />  
<rect x="210" y="150" width="40" height="40" fill="`#e8913a`" />  
<g stroke="`#ffffff`" stroke-width="1.5" opacity="0.8">  
<line x1="90" y1="30" x2="90" y2="190" /><line x1="130" y1="30" x2="130" y2="190" />  
<line x1="170" y1="30" x2="170" y2="190" /><line x1="210" y1="30" x2="210" y2="190" />  
<line x1="50" y1="70" x2="250" y2="70" /><line x1="50" y1="110" x2="250" y2="110" />  
<line x1="50" y1="150" x2="250" y2="150" />  
</g>  
<text x="150" y="20" text-anchor="middle" font-size="13" fill="currentColor">n + 1 = 5 columns</text>  
<text x="150" y="212" text-anchor="middle" font-size="13" fill="currentColor">n = 4 rows</text>  
<text x="50" y="233" font-size="13" fill="currentColor">Blue: 1+2+3+4 = S Orange: 4+3+2+1 = S</text>  
<text x="50" y="252" font-size="13" fill="currentColor">Together: 4 × 5 = 20 = 2S, so S = 10</text>  
</svg>

In symbols, every column adds to $n+1$, and there are $n$ columns:

$$
2S = \underbrace{(n+1) + (n+1) + \dots + (n+1)}_{n \text{ times}} = n(n+1) \;\Longrightarrow\; \sum_{k=1}^{n} k = \frac{n(n+1)}{2}.
$$

**Check.** For $n=100$: $\frac{100\cdot101}{2} = 5050$ ✓, matching the prediction. For $n = 5$: $\frac{5\cdot 6}{2} = 15 = 1+2+3+4+5$ ✓. Odd $n$ works too, because the argument never needed $n$ to be even.

#### Derivation 2: the sum of squares (telescoping)

Pairing does not work for squares, so we use a different trick. We start from an identity whose terms **cancel in a chain** when added up. This is called telescoping, like a collapsing spyglass.

**Step 1: the identity.** Expanding $(k+1)^3$ gives

$$
(k+1)^3 - k^3 = 3k^2 + 3k + 1.
$$

This is the one place where $k^2$ appears on its own.

**Step 2: watch it work for $n=4$ before generalizing.**

| $k$ | $(k+1)^3 - k^3$ | $3k^2 + 3k + 1$ |
| --- | --- | --- |
| 1 | $8 - 1 = 7$ | $3+3+1 = 7$ |
| 2 | $27 - 8 = 19$ | $12+6+1 = 19$ |
| 3 | $64 - 27 = 37$ | $27+9+1 = 37$ |
| 4 | $125 - 64 = 61$ | $48+12+1 = 61$ |
| **Sum** | $7+19+37+61 = 124 = 5^3 - 1$ | $124$ |

On the left, every middle cube ($8$, $27$, $64$) appears once with a plus and once with a minus, so only $5^3$ and $1^3$ survive.

```mermaid
flowchart TD
    A["Identity: (k+1)^3 - k^3 = 3k^2 + 3k + 1"] --> B["Add both sides for k = 1 to n"]
    B --> C["Left side telescopes to (n+1)^3 - 1"]
    B --> D["Right side splits by linearity: 3(sum of k^2) + 3(sum of k) + n"]
    C --> E["Set equal, then substitute sum of k = n(n+1)/2"]
    D --> E
    E --> F["Solve for the sum of k^2"]
```

**Step 3: general $n$.** Left side: $(n+1)^3 - 1^3 = n^3 + 3n^2 + 3n$. Right side, by linearity: $3\sum k^2 + 3\sum k + n$. Setting them equal and substituting $\sum k = \frac{n(n+1)}{2}$:

$$
3\sum_{k=1}^{n} k^2 = n^3 + 3n^2 + 3n - \frac{3n(n+1)}{2} - n = n^3 + \tfrac{3}{2}n^2 + \tfrac{1}{2}n.
$$

**Step 4: factor.** Put everything over $2$ and reverse-expand the quadratic ($2n^2+3n+1 = (2n+1)(n+1)$):

$$
3\sum_{k=1}^{n} k^2 = \frac{2n^3 + 3n^2 + n}{2} = \frac{n(2n+1)(n+1)}{2} \;\Longrightarrow\; \boxed{\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}}.
$$

**Check.** For $n=4$: $\frac{4\cdot5\cdot9}{6} = 30 = 1+4+9+16$ ✓.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: split, pull out, substitute

Compute $\displaystyle\sum_{k=1}^{10} (3k^2 - 2k + 5)$.

1. **Split by linearity**, because each piece has a known formula: $3\sum k^2 - 2\sum k + \sum 5$.
2. **Squares formula** ($n=10$): $\frac{10\cdot11\cdot21}{6} = \frac{2310}{6} = 385$.
3. **Integer formula:** $\frac{10\cdot11}{2} = 55$.
4. **Constant:** $\sum_{k=1}^{10} 5 = 5 \cdot 10 = 50$, since there are 10 terms.
5. **Combine:** $3(385) - 2(55) + 50 = 1155 - 110 + 50 = 1095$.

**Verification by brute force.** The ten terms are $6, 13, 26, 45, 70, 101, 138, 181, 230, 285$, which add to $1095$ ✓.

#### Worked Example B: a range that doesn't start at 1

Compute $\displaystyle\sum_{k=5}^{12} k$. Our formulas start at $k=1$, so we **subtract the part we don't want**:

$$
\sum_{k=5}^{12} k = \sum_{k=1}^{12} k - \sum_{k=1}^{4} k = 78 - 10 = 68.
$$

The terms $k=1,\dots,4$ are the ones that must come off, so the second sum stops at $4$ (one below the start), not at $5$. **Count check:** $12-5+1 = 8$ terms with average $\frac{5+12}{2} = 8.5$, and $8 \times 8.5 = 68$ ✓.

#### Faded Step

> [!question] Faded Step  
> Evaluate $\displaystyle\sum_{k=3}^{8} (k^2 + 1)$ by filling in the blanks.
>
> 1. Number of terms: $8 - 3 + 1 = __$.
> 2. $\sum_{k=1}^{8} k^2 = \_\_$ and $\sum_{k=1}^{2} k^2 = \_\_$. (Which index do we stop the subtracted sum at, and why?)
> 3. $\sum_{k=3}^{8} k^2 = \_\_$.
> 4. $\sum_{k=3}^{8} 1 = \_\_$.
> 5. Total: $\_\_$.

> [!check]- Answer & Why
>
> 1. $6$ terms.
> 2. $\frac{8\cdot9\cdot17}{6} = 204$ and $1+4 = 5$. The subtracted sum stops at $2$ because the unwanted terms are $k=1,2$, one below the start index $3$.
> 3. $204 - 5 = 199$.
> 4. $6$, because adding $1$ six times gives the number of terms.
> 5. $199 + 6 = 205$.
>
> Brute-force check: $10+17+26+37+50+65 = 205$ ✓.

#### Misconception Repair 1: "$\sum k^2 = \left(\sum k\right)^2$"

**Refutation by counterexample ($n=3$):** $1+4+9 = 14$, but $(1+2+3)^2 = 36$.

**Why they differ.** Squaring a sum multiplies every term by every term. Even for two terms, $(1+2)^2 = 1^2 + 2^2 + \underbrace{2\cdot1\cdot2}_{\text{cross term}}$. The sum of squares keeps only the "diagonal" pieces, so the cross terms are missing. The formulas confirm the difference: $\sum k^2$ is a cubic in $n$, while $\left(\frac{n(n+1)}{2}\right)^2$ is a quartic.

**The rule behind it.** Linearity applies to sums, constants, and addition inside the sum. It does not apply to products of sums, so $\sum f(k)g(k) \ne \sum f(k) \cdot \sum g(k)$.

#### Misconception Repair 2: "a sum from $k=0$ to $n$ has $n$ terms"

**Refutation:** $\sum_{k=0}^{3} 2^k = 1 + 2 + 4 + 8 = 15$ has **4** terms, not 3. The count is $n - m + 1 = 3 - 0 + 1 = 4$. Starting at $0$ adds one extra term.

**Consequence.** $\sum_{k=0}^{n} k = \sum_{k=1}^{n} k$, because the extra term is $0$. But $\sum_{k=0}^{n} 1 = n+1$, not $n$. Always count the terms before pulling out a constant.

#### Boundary conditions

- Both closed forms assume the index runs **from $1$ to $n$** over consecutive integers. For other ranges, subtract as in Example B.
- For $n=0$ the sum is empty and equals $0$, and both formulas agree: they give $0$.
- Both formulas apply only to the consecutive-integer index pattern. An arbitrary list of numbers has no closed form this way.

---

### Bridge: why sums matter downstream

This is a preview; you only need arithmetic to follow it today.

1. **Machine learning.** A model's total error over data points is written $L(w) = \sum_{i=1}^{3} (w x_i - y_i)^2$. For data $(x,y) = (1,3),(2,5),(3,6)$ and $w=2$, the predictions are $2,4,6$, the errors are $-1,-1,0$, the squares are $1,1,0$, and $L(2) = 2$. Later units compute how $L$ changes with $w$, and linearity of sums will let you handle each data point separately.
2. **Area under $y = x^2$.** Take $n$ thin rectangles of width $\frac{1}{n}$ and heights $\left(\frac{k}{n}\right)^2$. The total area is $\sum_{k=1}^{n} \frac{1}{n}\cdot\frac{k^2}{n^2} = \frac{1}{n^3}\sum_{k=1}^{n} k^2$ (pulling out the constant) $= \frac{(n+1)(2n+1)}{6n^2}$. For $n=4$ this gives $\frac{30}{64} = 0.46875$, matching $\frac{5\cdot9}{96}$. The integral unit relies on exactly this formula.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1 (Causal explanation)  
> In the pairing derivation, (a) why does each column add to the same value $n+1$, and (b) why do we divide by $2$ at the end? Then explain in one sentence why the telescoping identity is useful for $\sum k^2$ but pairing is not.

> [!check]- Answer & Why  
> (a) Moving one column to the right raises the top number by 1 and lowers the bottom number by 1, so their sum never changes. The first column is $1+n$, so every column is $n+1$.
>
> (b) The list was written twice, once forward and once reversed, so the grand total counts the sum twice: $2S = n(n+1)$.
>
> Pairing relies on matching terms that add to a constant, which does not happen with $1, 4, 9, 16,\dots$ (the squares). The cubic identity does the job because its $k^2$ term appears on its own, and the cubes collapse to $(n+1)^3 - 1$ after adding.

> [!question] Exit Check 2 (Novel application, unaided)  
> Evaluate $\displaystyle\sum_{k=0}^{6} (k^2 - k)$. State the number of terms first, then compute with formulas, and confirm by listing the terms.

> [!check]- Answer & Why  
> Terms: $6 - 0 + 1 = 7$ (not $6$). The $k=0$ term is $0$, so we can use the sums from $1$ to $6$:  
> $\sum_{k=1}^{6} k^2 = \frac{6\cdot7\cdot13}{6} = 91$ and $\sum_{k=1}^{6} k = \frac{6\cdot7}{2} = 21$, so the total is $91 - 21 = 70$.
>
> Listing: $0, 0, 2, 6, 12, 20, 30$ adds to $70$ ✓. The split is legal because of linearity. The $k=0$ term vanishes only because $0^2 - 0 = 0$.

> [!question] Exit Check 3 (Derive, then apply)  
> Use only linearity and the formula for $\sum k$ to find a closed form for $\sum_{k=1}^{n} (2k-1)$ (the sum of the first $n$ odd numbers). Check your formula at $n=5$.

> [!check]- Answer & Why  
> $\sum_{k=1}^{n}(2k-1) = 2\cdot\frac{n(n+1)}{2} - n = n(n+1) - n = n^2$.
>
> The constant $-1$ summed $n$ times gives $-n$, a term-count step that is easy to forget. At $n=5$: $1+3+5+7+9 = 25 = 5^2$ ✓.

---

### Retention Anchors

**Core primitives**

- $\sum_{k=m}^{n} f(k) = f(m) + \dots + f(n)$ with both ends included. The index is a dummy variable.
- The number of terms is $n - m + 1$.
- $\sum_{k=1}^{n} k = \frac{n(n+1)}{2}$ and $\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}$.

**Causal edges**

- Regrouping addition and the distributive law give linearity, so constants pull out and sums split.
- Reversing and adding a list gives equal column totals, which gives $2S = n(n+1)$.
- Adding the identity $(k+1)^3 - k^3 = 3k^2+3k+1$ makes the cubes cancel in a chain. Linearity then isolates $\sum k^2$.

**Boundary conditions**

- The closed forms start at $k=1$. For a range $m$ to $n$, subtract the sum up to $m-1$.
- Count terms before pulling out a constant: $\sum_{k=0}^{n} 1 = n+1$.
- $\sum k^2 \ne \left(\sum k\right)^2$, since linearity does not extend to products of sums.
