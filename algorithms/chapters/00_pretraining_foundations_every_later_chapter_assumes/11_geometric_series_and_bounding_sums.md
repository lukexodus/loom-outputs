## Geometric series and bounding sums

### Advance Organizer

**Goal.** By the end you can (1) derive a formula for $1 + r + r^2 + \dots + r^k$, (2) say which end of that sum carries most of its weight, (3) bound a messy sum by cutting it into pieces, and (4) show that $1 + \tfrac12 + \tfrac13 + \dots + \tfrac1n \le 1 + \log_2 n$.

**What you already have, in one line each:**

- *Inequalities and bounds:* to bound an expression, replace it by something simpler that is at least as big (or at most as small), keeping the inequality direction straight.
- *Exponents:* $r^k$ means $k$ copies of $r$ multiplied, and $r^a \cdot r^b = r^{a+b}$.
- *Logarithms:* $\log_2 n$ is how many times you halve $n$ to reach 1.
- *Summation notation:* $\sum_{i=0}^{k} r^i$ means "add $r^i$ for $i = 0, 1, \dots, k$."

**When this applies.** Whenever you must total a cost that changes from step to step, such as a loop whose rounds get steadily bigger or smaller. You will meet this constantly when counting how much work an algorithm does.

**Three terms, defined now.** A **geometric series** is a sum where each term is the previous term times one fixed number $r$ (the **ratio**). A **closed form** is a formula with no "$\dots$" in it. A **crude bound** replaces every term by the largest term.

> [!question] Entry Prediction  
> A loop runs rounds numbered $i = 0, 1, 2, \dots, 10$. Round $i$ does $2^i$ steps, so the last round does $2^{10} = 1024$ steps. Roughly how many steps in total?  
> (a) about $10 \times 1024$ (b) about $2 \times 1024$ (c) about $1024^2$
>
> Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > **(b).** The total is $1 + 2 + 4 + \dots + 1024 = 2047$, just under $2 \times 1024$. The tempting answer (a) pictures eleven rounds each as big as the biggest. But the rounds are far from equal. Each earlier round is half the size of the next, so all the earlier rounds together only add up to about one more copy of the last round. The rest of this unit explains why.

### Conceptual Why + Worked Example

#### Multiply-and-subtract

Let $S = 1 + r + r^2 + \dots + r^k$. The trick is to build a second copy of the sum shifted by one position, so that nearly everything cancels.

```
 S  = 1 + r + r² + ... + r^k
rS  =     r + r² + ... + r^k + r^(k+1)
```

Multiplying by $r$ turns each term into the next term, so the two lists share every term from $r$ through $r^k$. Subtract the second line from the first. The shared terms cancel, leaving only the first term of $S$ and the extra last term of $rS$:

$$
S - rS = 1 - r^{k+1}.
$$

Factor the left side as $S(1-r)$ and divide by $1 - r$:

$$
S = \frac{1 - r^{k+1}}{1 - r} = \frac{r^{k+1} - 1}{r - 1} \qquad (r \ne 1).
$$

The division is allowed only when $r \neq 1$. Both forms are the same fraction, and you can pick whichever keeps the numbers positive.

**Check with numbers.** For $r = 2$, $k = 4$: $1+2+4+8+16 = 31$, and $\frac{2^5 - 1}{2 - 1} = 31$. ✓ For $r = \tfrac12$, $k = 3$: $1 + \tfrac12 + \tfrac14 + \tfrac18 = \tfrac{15}{8}$, and $\frac{1 - 1/16}{1/2} = \tfrac{15}{8}$. ✓

#### Which end controls the sum?

The closed form shows which term dominates, meaning which one accounts for most of the total.

| Ratio | What the closed form says | Controlling term |
| --- | --- | --- |
| $0 < r < 1$ | $r^{k+1} > 0$, so the numerator $1 - r^{k+1} < 1$, giving $S < \dfrac{1}{1-r}$ for **every** $k$. Also $S \ge 1$. | **First term.** $S$ is between $1$ and a fixed constant times $1$. |
| $r = 1$ | Formula invalid. All $k+1$ terms equal 1. | Neither. $S = k+1$. |
| $r > 1$ | $S = \dfrac{r^{k+1}-1}{r-1} < \dfrac{r^{k+1}}{r-1} = \dfrac{r}{r-1}\, r^k$. Also $S \ge r^k$. | **Last term.** $S$ is between $r^k$ and a fixed constant times $r^k$. |

For $r = 2$ the constant is $\frac{2}{2-1} = 2$, so $2^k \le 1 + 2 + \dots + 2^k < 2 \cdot 2^k$. The sum is **not** about $k$ times its largest term. For $r = \tfrac12$ the constant is $\frac{1}{1/2} = 2$, so the sum stays below $2$ no matter how many terms you add.

If the first term is $a$ instead of $1$, factor it out: $a + ar + \dots + ar^k = a(1 + r + \dots + r^k)$.

```mermaid
flowchart TD
  A["A sum of terms"] --> B{"Is each term a fixed ratio r times the previous one?"}
  B -- yes --> C{"Compare r with 1"}
  C -- "r below 1" --> D["First term controls: sum is below first term / (1 - r)"]
  C -- "r equals 1" --> E["All terms equal: sum is count times term"]
  C -- "r above 1" --> F["Last term controls: sum is below last term x r/(r-1)"]
  B -- no --> G["Cut into pieces and bound each piece by its biggest term times its count"]
```

#### Worked Example: cost of a doubling loop

Let $n = 2^m$. A loop has rounds $i = 0, 1, \dots, m$, and round $i$ costs $2^i$ steps. Since $\log_2 n = m$, there are $\log_2 n + 1$ rounds.

1. **Write the total as a sum.** $T = \sum_{i=0}^{m} 2^i$. *Reason:* this is the geometric form with $r = 2$ and $k = m$.
2. **Apply the closed form.** $T = \dfrac{2^{m+1} - 1}{2 - 1} = 2^{m+1} - 1$. *Reason:* $r = 2 \ne 1$, so the formula applies.
3. **Rewrite in terms of $n$.** $2^{m+1} = 2 \cdot 2^m = 2n$, so $T = 2n - 1 < 2n$. *Reason:* the exponent law $2^{m+1} = 2 \cdot 2^m$, and $2^m = n$ by the choice of $m$.
4. **Compare with the crude bound.** Crude bound: $(m+1) \cdot n = n(\log_2 n + 1)$. The true total is below $2n$. *Reason:* the crude bound treats every round as costing as much as the last one, but the rounds before it are tiny. The last term controls.

Check with $n = 16$ ($m = 4$): $1 + 2 + 4 + 8 + 16 = 31 = 2 \cdot 16 - 1$. ✓

### Crude Bounds, Split Bounds, and the Harmonic Sum

#### Crude and split bounds

When no tidy closed form exists, you bound the sum instead:

- **Crude upper bound.** Every term is at most the largest term, so sum $\le$ (number of terms) $\times$ (largest term).
- **Split bound.** Cut the sum into pieces and bound each differently. For a *lower* bound on a sum of positive terms, you may simply throw pieces away, since dropping positive terms can only shrink the total.

**Example.** Take $S = 1 + 2 + \dots + n$ with $n$ even, and pretend you do not know the pairing formula.

- *Upper:* $n$ terms, each at most $n$, so $S \le n \cdot n = n^2$.
- *Lower:* drop the first $n/2$ terms. The remaining terms are $\tfrac n2 + 1, \dots, n$. There are $\tfrac n2$ of them, each at least $\tfrac n2$, so $S \ge \tfrac n2 \cdot \tfrac n2 = \tfrac{n^2}{4}$.

So $\tfrac{n^2}{4} \le S \le n^2$. For $n = 10$: $25 \le 55 \le 100$. ✓ The constants are loose, but you now know the sum grows like $n^2$.

#### The harmonic sum

The **harmonic sum** is $H_n = 1 + \tfrac12 + \tfrac13 + \dots + \tfrac1n$. Its terms shrink toward zero, but they are not a fixed ratio apart. Neither the geometric formula nor the pairing trick applies, so we **group in powers of two**. Group $j$ holds the terms with denominators $2^j$ up to $2^{j+1} - 1$:

| Group $j$ | Denominators | Number of terms | Each term is at most | Group total is at most |
| --- | --- | --- | --- | --- |
| 0 | 1 | 1 | $1$ | $1$ |
| 1 | 2, 3 | 2 | $\tfrac12$ | $1$ |
| 2 | 4 to 7 | 4 | $\tfrac14$ | $1$ |
| 3 | 8 to 15 | 8 | $\tfrac18$ | $1$ |
| general | $2^j$ to $2^{j+1}-1$ | $2^j$ | $\tfrac{1}{2^j}$ | $2^j \cdot \tfrac{1}{2^j} = 1$ |

Each group has $2^j$ terms, and each term is at most the first term of its group, $\tfrac{1}{2^j}$. So every group contributes at most 1.

Now take any $n \ge 1$ and let $m = \lfloor \log_2 n \rfloor$, so $2^m \le n < 2^{m+1}$. Groups $0$ through $m$ cover every denominator from $1$ to $2^{m+1} - 1$, which includes $1$ to $n$. Adding extra positive terms can only raise a total, so

$$
H_n \le (\text{groups } 0..m) \le \underbrace{1 + 1 + \dots + 1}_{m+1 \text{ ones}} = m + 1 \le 1 + \log_2 n.
$$

The last step uses $m = \lfloor \log_2 n \rfloor \le \log_2 n$. Check with $n = 8$: $H_8 \approx 2.72 \le 1 + 3 = 4$. ✓

#### Shrinking terms do not guarantee a bounded sum

The grouping also works in reverse. Group $j$ of the *later* terms, denominators $2^j + 1$ to $2^{j+1}$, has $2^j$ terms, each at least $\tfrac{1}{2^{j+1}}$. So each such group is at least $\tfrac12$, and

$$
H_{2^m} \ge 1 + \tfrac m2.
$$

This grows without limit as $m$ grows, even though the terms $\tfrac1i$ shrink toward zero. Compare $1 + \tfrac12 + \tfrac14 + \dots$, which never passes 2. Terms going to zero is not enough. What matters is *how fast* they shrink: halving at every step is fast enough, but $\tfrac1i$ is too slow.

### Faded Example

> [!question] Fill in the blanks  
> Let $S = 1 + \tfrac13 + \tfrac19 + \dots + \left(\tfrac13\right)^k$, so $r = \tfrac13$.
>
> 1. Multiplying by $\tfrac13$: $\tfrac13 S = \;\_\_\_\_\_$
> 2. Subtracting: $S - \tfrac13 S = \;\_\_\_\_\_$, so $\tfrac23 S = \;\_\_\_\_\_$
> 3. Solving: $S = \;\_\_\_\_\_$
> 4. Since $\left(\tfrac13\right)^{k+1} > 0$, we get $S < \;\_\_\_\_\_$ for every $k$.
> 5. Which end controls the sum, first or last term? By what constant factor?
>
> > [!check]- Answer & Why
> >
> > 1. $\tfrac13 S = \tfrac13 + \tfrac19 + \dots + \left(\tfrac13\right)^{k+1}$. Each term moves one place along, so the shared terms line up for cancelling.
> > 2. $S - \tfrac13 S = 1 - \left(\tfrac13\right)^{k+1}$, so $\tfrac23 S = 1 - \left(\tfrac13\right)^{k+1}$. Everything cancels except the very first term and the extra last one.
> > 3. $S = \tfrac32\left(1 - \left(\tfrac13\right)^{k+1}\right)$. Dividing by $\tfrac23$ is the same as multiplying by $\tfrac32$.
> > 4. Subtracting a positive number from 1 gives something below 1, so $S < \tfrac32$.
> > 5. The **first term** controls (ratio below 1): $1 \le S < \tfrac32 \cdot 1$. Check with $k = 2$: $1 + \tfrac13 + \tfrac19 = \tfrac{13}{9} \approx 1.44$, and $\tfrac32 \cdot \tfrac{26}{27} = \tfrac{13}{9}$. ✓

### Boundary Conditions & Failure Modes

- **$r = 1$.** The closed form divides by zero. Do not use it. All $k+1$ terms equal 1, so $S = k+1$.
- **Ratio close to 1.** The constant $\tfrac{1}{1-r}$ is still fixed, but large: for $r = 0.99$ it is $100$. "First term controls" is true for each fixed $r$ but says little until $k$ is huge. Always report the constant.
- **Terms that shrink but not geometrically.** The harmonic sum has no ratio. Applying "$r < 1$, so bounded" would be wrong, since $H_{2^m} \ge 1 + \tfrac m2$ grows without limit.
- **Crude bound too weak.** For $1 + 2 + \dots + 2^k$ the crude bound gives $(k+1)2^k$, but the truth is below $2 \cdot 2^k$. Use the crude bound only when the terms are all roughly equal in size.
- **Negative ratio.** The closed form still holds for $r \ne 1$, but the "between first/last term and a constant times it" claims were derived for positive $r$. Do not copy them to alternating signs without re-checking.
- **Off-by-one in the term count.** $\sum_{i=0}^{k}$ has $k+1$ terms, and the last exponent in the closed form is $k+1$. Test with $k = 0$: the sum is just $1$, and $\frac{1 - r}{1 - r} = 1$. ✓

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem and transfer  
> **(a)** Derive a closed form for $S = 1 + 4 + 16 + \dots + 4^k$. Say which end controls it and find a constant $c$ so that $4^k \le S < c \cdot 4^k$.
>
> **(b) Transfer.** Let $n = 2^m$. An algorithm runs rounds $i = 0, 1, \dots, m$, and round $i$ handles $n / 2^i$ items. Show the total number of items handled is less than $2n$.
>
> **(c) Transfer.** Without a calculator, give an upper bound on $1 + \tfrac12 + \dots + \tfrac1{1000}$, using $\log_2 1000 < 10$.
>
> > [!check]- Answer & Why  
> > **(a)** Multiply by 4 and subtract: $S - 4S = 1 - 4^{k+1}$, so $S = \dfrac{4^{k+1} - 1}{3}$. Here $r = 4 > 1$, so the **last term** controls. Since $4^{k+1} - 1 < 4 \cdot 4^k$, we get $S < \tfrac43 \cdot 4^k$, so $c = \tfrac43$. And $S \ge 4^k$ because the last term is one of the positive terms. Check with $k = 2$: $21 = \tfrac{63}{3}$, and $16 \le 21 < \tfrac43 \cdot 16 \approx 21.3$. ✓
> >
> > **(b)** The total is $\sum_{i=0}^{m} \dfrac{n}{2^i} = n \sum_{i=0}^{m} \left(\tfrac12\right)^i$. Pulling out the constant $n$ leaves a geometric series with $r = \tfrac12 < 1$, which is below $\tfrac{1}{1 - 1/2} = 2$. So the total is less than $2n$. The **first term** controls: the first round alone handles $n$ items, and all the later rounds together handle fewer than another $n$. The tempting crude bound, $(m+1)\,n$, is far too large.
> >
> > **(c)** By the harmonic bound, $H_{1000} \le 1 + \log_2 1000 < 1 + 10 = 11$. (The real value is about $7.5$, so the bound is safe but loose.) The idea is that grouping into powers of two turns about a thousand tiny terms into at most eleven groups, each worth at most 1.

### Retention Anchors

**Decision triggers**

| You see... | Do this |
| --- | --- |
| Each term is a fixed multiple of the one before | Multiply by $r$, subtract, solve for $S$ |
| That multiple is below 1 | First term controls; sum $< \tfrac{\text{first}}{1-r}$ |
| That multiple is above 1 | Last term controls; sum $< \tfrac{r}{r-1} \times$ last |
| Terms are nearly equal | Crude bound: count $\times$ largest |
| Terms vary but no fixed ratio | Split into pieces; for a lower bound, drop positive pieces |
| Terms like $\tfrac1i$ | Group by powers of two: each group is at most 1, and there are at most $1 + \log_2 n$ groups |

**Invariants to carry forward**

- Multiply-and-subtract works because shifting a geometric series by one place makes all middle terms identical.
- A geometric series with $r > 1$ has total within a constant factor of its last term. With $r < 1$, within a constant factor of its first term.
- $H_n \le 1 + \log_2 n$, and $H_{2^m} \ge 1 + \tfrac m2$, so $H_n$ grows like $\log n$.

**Error traps**

- Believing "terms shrink to zero, so the sum is bounded." The harmonic sum is the standing refutation.
- Believing $1 + 2 + \dots + 2^k$ is about $k \cdot 2^k$. It is less than $2 \cdot 2^k$.
- Using the closed form at $r = 1$.
- Miscounting terms: $\sum_{i=0}^{k}$ has $k+1$ terms.
- Forgetting to state the constant. "Bounded" without a number is not a bound.
