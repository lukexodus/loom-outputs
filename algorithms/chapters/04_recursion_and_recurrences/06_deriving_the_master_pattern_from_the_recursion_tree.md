## Deriving the master pattern from the recursion tree

### Advance Organizer

**Where you are.** You can draw a recursion tree, add up its cost level by level, and check a guessed bound by induction (the substitution method). Here you do the tree sum **once, with letters**, and get the answer for a whole family of recurrences.

**Refreshers.**

- A **recursion tree** has one node per call. Its total cost is the sum of the local work at all nodes.
- The **substitution method** proves a guessed bound by induction with one fixed constant.
- A **logarithm** $\log_b n$ is the exponent you put on $b$ to get $n$. It also counts how many times you can divide $n$ by $b$ before reaching 1, when $n$ is a power of $b$.

**The family.** We call this shape the **template**:

$$
T(n) = a\,T(n/b) + \Theta(n^d), \qquad T(1) = \Theta(1)
$$

| Symbol | Meaning | Requirement |
| --- | --- | --- |
| $a$ | number of recursive calls made by each call | constant, $a \ge 1$ |
| $b$ | factor by which the input size shrinks | constant, $b > 1$ |
| $d$ | exponent of the local work (work outside the recursive calls) | constant, $d \ge 0$ |

The **master pattern** is the three-case solution of this template. Throughout, $n$ is an exact power of $b$, so every size divides cleanly. Rounding sizes up or down gives the same $\Theta$ answers for this template, a standard result that is not proved here.

> [!question] Entry Prediction  
> Start with $T(n) = 4T(n/2) + n$. You may make **one** improvement:
>
> - **A:** reduce the local work from $n$ to $1$.
> - **B:** keep the local work, but make only $1$ recursive call instead of $4$.
>
> Which one lowers the growth rate? Write down your choice and a reason.

> [!check]- Answer & Why  
> **Only B.** The original is $\Theta(n^2)$, and A is still $\Theta(n^2)$. B gives $\Theta(n)$.
>
> In the original, most of the cost sits in the huge number of bottom-level calls. A leaves that number unchanged. B removes almost all of those calls.

### Concrete-to-Abstract Model

#### Concrete: one tree shape, three local costs

```python
def work(n):              # n is a power of 2
    if n == 1:
        return            # base case: cost 1
    for k in range(n):    # local work: n steps (d = 1)
        pass
    for j in range(4):    # a = 4 calls
        work(n // 2)      # b = 2
```

Take $n = 8$. The table shows the total work on each level for local work $n$, $n^2$, and $n^3$.

| Level | Nodes | Size | $d=1$ | $d=2$ | $d=3$ |
| --- | --- | --- | --- | --- | --- |
| 0 (root) | 1 | 8 | 8 | 64 | 512 |
| 1 | 4 | 4 | 16 | 64 | 256 |
| 2 | 16 | 2 | 32 | 64 | 128 |
| 3 (leaves) | 64 | 1 | 64 | 64 | 64 |
| **Total** |  |  | **120** | **256** | **960** |
| Change per level |  |  | $\times 2$ | $\times 1$ | $\times \tfrac12$ |

The tree is identical in all three columns. Only the **multiplier from one level to the next** differs, and it decides where the cost collects: at the bottom, evenly, or at the top.

#### Representational: the general tree

```mermaid
flowchart TD
  A["Level 0: 1 node of size n<br/>level total: c n^d"]
  B["Level 1: a nodes of size n/b<br/>level total: c n^d r"]
  C["Level i: a^i nodes of size n/b^i<br/>level total: c n^d r^i"]
  D["Level L = log_b n: a^L leaves of size 1<br/>level total: t a^L"]
  A -->|"multiply by r = a / b^d"| B
  B -->|"multiply by r again each level"| C
  C -->|"continue until size is 1"| D
```

Here $c$ is the constant in the local work and $t$ is the cost of one base case.

#### Abstract step 1: the level total

Level $i$ has $a^i$ nodes, each of size $n/b^i$. By the exponent laws:

$$
a^i \cdot c\left(\frac{n}{b^i}\right)^d = c\,n^d\left(\frac{a}{b^d}\right)^i = c\,n^d r^i, \qquad r = \frac{a}{b^d}
$$

**Why $r$ matters:** going down one level multiplies the node count by $a$ and divides each node's work by $b^d$.

#### Abstract step 2: counting the leaves

The size reaches 1 at depth $L = \log_b n$, so there are $a^{\log_b n}$ leaves. To see this as a power of $n$, write $a$ as $b^{\log_b a}$:

$$
a^{\log_b n} = \left(b^{\log_b a}\right)^{\log_b n} = \left(b^{\log_b n}\right)^{\log_b a} = n^{\log_b a}
$$

For $a=4$, $b=2$, $n=8$: $4^3 = 64 = 8^2$.

#### Abstract step 3: the leaves are the next term of the series

Since $b^L = n$, we have $r^L = a^L / n^d$, so $a^L = n^d r^L$. The leaf level therefore fits the same pattern as the levels above it, with a possibly different constant in front. So the whole tree is, up to constant factors, **one geometric series**:

$$
T(n) = \Theta\!\left(n^d \sum_{i=0}^{L} r^i\right)
$$

(For the lower bound use the smaller of the two cost constants, and for the upper bound the larger.)

#### Abstract step 4: compare $r$ with 1

| Ratio | Bound on $\sum_{i=0}^{L} r^i$ | $T(n)$ | Name |
| --- | --- | --- | --- |
| $r<1$ (that is, $a<b^d$) | between $1$ and $\frac{1}{1-r}$ | $\Theta(n^d)$ | root-dominated |
| $r=1$ (that is, $a=b^d$) | exactly $L+1$ | $\Theta(n^d \log n)$ | balanced |
| $r>1$ (that is, $a>b^d$) | between $r^L$ and $r^L \cdot \frac{r}{r-1}$ | $\Theta(n^{\log_b a})$ | leaf-dominated |

In the last row, $n^d r^L = a^L = n^{\log_b a}$, which is the leaf count. The base of the logarithm in the middle row only changes a constant factor.

Because $r>1$ exactly when $\log_b a > d$, you can equivalently compare the leaf exponent $\log_b a$ with the local exponent $d$.

**The invariant of this model:** for a template recurrence, every step down the internal levels multiplies the level total by the same constant $r$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the template applies

Solve $T(n) = 2T(n/4) + \Theta(\sqrt{n})$.

1. **Check the shape.** $a=2$, $b=4$, and $\sqrt n = n^{1/2}$ gives $d = \tfrac12$. All are allowed constants, so the derivation holds.
2. **Find the multiplier.** $r = 2/4^{1/2} = 1$. Twice as many nodes, each doing half as much work.
3. **Sum.** Every level costs about $\sqrt n$, and there are $\log_4 n + 1$ levels.
4. **Conclude.** $T(n) = \Theta(\sqrt n \log n)$.
5. **Sanity check** at $n=16$, taking the constants as 1: the level totals are $4, 4, 4$.

#### Misconception 1: "If I memorize the table, I can solve any recurrence"

[Inference] A tempting move on $T(n) = 4T(n/2) + n^2\log_2 n$ is to ignore the logarithm, set $d=2$, and answer $\Theta(n^2 \log n)$. **This is wrong.**

The local work is not $\Theta(n^d)$ for any $d$:

- If $d \le 2$, the ratio $n^2\log n / n^d$ grows without limit, so no upper constant works.
- If $d > 2$, the ratio shrinks to 0, because $\log n$ grows more slowly than any positive power of $n$. No positive lower constant works.

The table does not cover this case, but the **tree still does**.

#### Worked example 2: go back to the tree

Solve $T(n) = 4T(n/2) + n^2\log_2 n$ with $T(1)=1$. Let $L = \log_2 n$.

1. **Level total** (compute it again, do not assume it): $4^i \cdot (n/2^i)^2 \cdot \log_2(n/2^i) = n^2 (L-i)$. The powers of 4 cancel, but the logarithm still changes from level to level.
2. **Sum the internal levels** $i = 0, \dots, L-1$: this is $n^2(L + (L-1) + \dots + 1) = n^2 \frac{L(L+1)}{2}$, an arithmetic series.
3. **Add the leaves:** $4^L = n^2$.
4. **Conclude:** $T(n) = n^2\left(\frac{L(L+1)}{2} + 1\right) = \Theta(n^2 \log^2 n)$, where $\log^2 n$ means $(\log n)^2$.
5. **Check** at $n=2$: directly, $4\cdot 1 + 4 \cdot 1 = 8$. The formula gives $4(1+1) = 8$.

#### Faded example: your turn

> [!question] Finish the argument  
> Solve $T(n) = 2T(n/4) + n\log_2 n$ with $T(1)=1$, where $n = 4^L$.
>
> Given: the total on internal level $i$ is
>
> $$
> 2^i \cdot \frac{n}{4^i}\log_2\frac{n}{4^i} = \frac{n(\log_2 n - 2i)}{2^i}
> $$
>
> Supply (1) an upper bound on the sum of the internal levels, (2) the leaf cost, (3) a lower bound on $T(n)$, and (4) the $\Theta$ result. Does a second logarithm appear?

> [!check]- Answer & Why
>
> 1. Since $\log_2 n - 2i \le \log_2 n$, the internal sum is at most $n\log_2 n \sum_i (1/2)^i \le 2n\log_2 n$. Replacing the shrinking logarithm by the root's value makes each term simpler and no smaller.
> 2. There are $2^L = n^{\log_4 2} = \sqrt n$ leaves, each costing 1.
> 3. For $n \ge 4$, the root alone costs $n\log_2 n$, so $T(n) \ge n \log_2 n$.
> 4. $T(n) = \Theta(n\log n)$.
>
> **No second logarithm appears.** The level totals shrink at least as fast as a geometric series with ratio $\tfrac12$, so the root controls the sum. In worked example 2, many levels each contributed a comparable share. A logarithm in the local work does not by itself tell you the answer.

#### Misconception 2: "Every $aT(n/b) + f(n)$ fits the table"

Here $f(n)$ means any local-work function. The table needs more than this general shape.

| Check | Example that fails it | What to do |
| --- | --- | --- |
| $f(n) = \Theta(n^d)$ | $f(n) = n\log n$ or $n/\log n$ | sum the tree level by level |
| $a$ is a constant | $n\,T(n/2) + 1$ | recount the nodes on each level |
| subproblem size is $n/b$, with constant $b>1$ | $2\,T(\sqrt n) + 1$ | recompute the sizes and the depth |

Can you still use the table to **bound** a failing case? Sometimes. For worked example 2, $d=2$ gives a lower bound of $n^2\log n$, and $d=2.1$ gives an upper bound of $O(n^{2.1})$. Both are true, but they do not match, so neither yields a $\Theta$ result.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting the table, explain why comparing $a$ with $b^d$ determines where the cost of a template recurrence collects.

> [!check]- Answer & Why  
> One level down, there are $a$ times as many nodes, and each does $1/b^d$ times as much local work. So the level total is multiplied by $a/b^d$.
>
> - If $a < b^d$, the totals shrink geometrically and the first term (root) controls the sum.
> - If $a = b^d$, the totals are equal, so you multiply one level's cost by the number of levels.
> - If $a > b^d$, the totals grow geometrically and the last term (leaves) controls the sum.

> [!question] 2. Choose a parameter  
> For $T(n) = a\,T(n/4) + \Theta(n^2)$, what is the largest integer $a$ that still gives $\Theta(n^2)$? What happens at the next integer?

> [!check]- Answer & Why  
> Root domination needs $a < 4^2 = 16$, so the largest is $a = 15$.
>
> At $a=16$ every level costs about $n^2$, giving $\Theta(n^2\log n)$. The extra logarithm is the number of levels.

> [!question] 3. New recurrence  
> Solve $T(n) = 2T(n/2) + n/\log_2 n$ for $n \ge 2$, with $T(1) = 1$ and $n$ a power of 2. Say why the table does not apply, then derive a $\Theta$ bound.

> [!check]- Answer & Why  
> **Why not the table:** $n/\log n$ is not $\Theta(n^d)$. It eventually falls below every constant multiple of $n$, yet grows faster than $n^d$ for every $d<1$.
>
> **Tree:** let $L = \log_2 n$. Level $i < L$ has $2^i$ nodes of size $n/2^i$, so its total is
>
> $$
> 2^i \cdot \frac{n/2^i}{L-i} = \frac{n}{L-i}
> $$
>
> **Sum:** as $i$ runs from $0$ to $L-1$, the denominator runs from $L$ down to $1$. The internal cost is $n\left(1 + \tfrac12 + \dots + \tfrac1L\right)$, which is $n$ times a harmonic sum.
>
> **Leaves:** they cost $n$ in total.
>
> **Result:** grouping in powers of two shows that the harmonic sum up to $L$ is $\Theta(\log L)$. So, for $n \ge 4$, $T(n) = \Theta(n \log\log n)$, where $\log\log n$ is the logarithm of $\log n$.
>
> The answer lies strictly between $n$ and $n\log n$. No single choice of $d$ could have produced it.

### Retention Anchors

**Core primitives**

- Level multiplier: $r = a/b^d$
- Depth: $\log_b n$
- Leaf count: $a^{\log_b n} = n^{\log_b a}$
- Template total: $n^d$ times a geometric series in $r$

**Causal edges**

- $r<1$ → the root controls → $\Theta(n^d)$
- $r=1$ → all levels match → $\Theta(n^d\log n)$
- $r>1$ → the leaves control → $\Theta(n^{\log_b a})$

**Boundary conditions**

- Use the table only when $a \ge 1$, $b>1$, and $d \ge 0$ are constants, every call has size $n/b$, the local work is $\Theta(n^d)$, and the base case costs $\Theta(1)$.
- If any check fails, rebuild the tree: count the nodes, find each node's size and work, then sum the levels.
- If a level sum suggests a bound you are unsure of, verify it by substitution.
