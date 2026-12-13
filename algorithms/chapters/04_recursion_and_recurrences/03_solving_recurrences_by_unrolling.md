## Solving recurrences by unrolling

### Advance Organizer

**Goal.** Turn a recurrence such as $T(n) = 2T(n/2) + n$ into a **closed form**, meaning a formula for $T(n)$ with no $T$ and no unfinished sum on the right side.

**What you need from earlier:**

- **Deriving a recurrence:** the cost of a call is its local work plus the costs of its recursive calls, and the base case has its own cost.
- **Multi-step rewriting:** when you substitute an expression for a symbol, wrap it in brackets so that any multiplier reaches every term.
- **Logarithms:** $\log_2 n$ is the number of halvings that take $n$ down to $1$, when $n$ is a power of two.
- **Geometric series:** $1 + r + \dots + r^{k-1} = \dfrac{1-r^k}{1-r}$ for $r \ne 1$.

**Words used here:**

- To **unroll** is to unfold the recurrence by repeated substitution.
- A **level** is one round of that substitution.
- The **per-level cost** is the non-$T$ amount that one round adds.
- The **depth** is the number of rounds needed to reach the base case.

**When the procedure applies.** Use it when the right side refers to one smaller size (possibly multiplied, as in $2T(n/2)$), that size shrinks in a regular way, and you know the base case.

```mermaid
flowchart TD
    A["Unroll a few levels"] --> B["Write a guess for the form after k levels"]
    B --> C{"Does the step from k to k+1 hold?"}
    C -- "No" --> A
    C -- "Yes" --> D["Set the size inside T equal to the base size and solve for k"]
    D --> E["Substitute that depth and sum the per-level costs"]
    E --> F["Check against a small n computed by hand"]
```

> [!question] Entry Prediction  
> Let $T(1) = 1$ and $T(n) = 2T(n/2) + n$. Before reading on, predict two things: how many substitutions take $T(8)$ down to $T(1)$, and the value of $T(8)$.

> [!check]- Answer & Why  
> **Three substitutions**, because the size goes $8 \to 4 \to 2 \to 1$. The depth counts how many times the size can shrink, so it is not automatically $n$.
>
> **$T(8) = 32$.** Working upward: $T(2) = 2(1) + 2 = 4$, then $T(4) = 2(4) + 4 = 12$, then $T(8) = 2(12) + 8 = 32$.
>
> Computing upward works for one particular $n$. Unrolling gives a formula for every power of two.

### Conceptual Why + Worked Example A: shrink by one

**Why unrolling is legal.** A recurrence is an equation that holds for *every* size above the base case. So it also holds for the smaller size on its own right side. Replacing that smaller term by its equal changes how the expression looks, but not its value. You stop at the base case, where the recurrence no longer applies and a known number takes over.

**The code:**

```python
def total(a, n):              # sum of a[0], ..., a[n-1]
    if n == 0:
        return 0
    return total(a, n - 1) + a[n - 1]
```

With constants $c, d > 0$, its cost is $T(0) = d$ and $T(n) = T(n-1) + c$ for $n \ge 1$.

**Step 1: unroll.**

$$
\begin{aligned}
T(n) &= T(n-1) + c && \text{the recurrence at size } n\\
&= [\,T(n-2) + c\,] + c = T(n-2) + 2c && \text{the recurrence at size } n-1\\
&= [\,T(n-3) + c\,] + 2c = T(n-3) + 3c && \text{the recurrence at size } n-2
\end{aligned}
$$

**Step 2: write the $k$-th form and prove it.** The guess is $T(n) = T(n-k) + kc$ for $0 \le k \le n$. The rows above only *suggest* this, so prove it by induction on $k$.

- **Base case, $k = 0$:** the claim says $T(n) = T(n)$, which is true.
- **Step:** assume the claim for some $k < n$. Then $n - k \ge 1$, so the recurrence still applies: $T(n-k) = T(n-k-1) + c$. Substituting gives $T(n) = T(n-(k+1)) + (k+1)c$.

**Step 3: find the depth.** The base case is at size $0$, so set $n - k = 0$, which gives $k = n$.

**Step 4: substitute and sum.** Each of the $n$ levels added $c$:

$$
T(n) = T(0) + \sum_{i=1}^{n} c = d + cn
$$

So $T(n) = \Theta(n)$.

**Step 5: check.** By hand, $T(1) = d + c$ and $T(2) = d + 2c$. Both match the formula.

### Worked Example B: split in two, halve the size

Here $T(1) = 1$ and $T(n) = 2T(n/2) + n$. Take $n$ to be a power of two, so every halved size is a whole number. This is the cost pattern of a function that does $n$ units of work and then calls itself twice on inputs of half the size.

**Concrete, then general.** Read the $n = 8$ column first, then the column for any $n$.

| Levels unrolled | $n = 8$ | Any $n$ |
| --- | --- | --- |
| 0 | $T(8)$ | $T(n)$ |
| 1 | $2T(4) + 8$ | $2T(n/2) + n$ |
| 2 | $4T(2) + 8 + 8$ | $4T(n/4) + n + n$ |
| 3 | $8T(1) + 8 + 8 + 8$ | $8T(n/8) + n + n + n$ |

The second level is where most errors happen. The recurrence at size $n/2$ says $T(n/2) = 2T(n/4) + n/2$. The local work is now $n/2$, because the input is $n/2$. Therefore:

$$
2\,[\,2T(n/4) + n/2\,] + n = 4T(n/4) + n + n
$$

The outer $2$ multiplies **both** terms inside the brackets.

> [!question] Is two levels enough?  
> Looking only at rows 1 and 2, a student guesses that after $k$ levels, $T(n) = 2k \cdot T\!\left(\dfrac{n}{2k}\right) + kn$. Does this fit rows 1 and 2? Is it right?

> [!check]- Answer & Why  
> It fits both rows: $k = 1$ gives $2T(n/2) + n$, and $k = 2$ gives $4T(n/4) + 2n$.
>
> It is **wrong**. At $k = 3$ it predicts $6T(n/6) + 3n$, while actual substitution gives $8T(n/8) + 3n$. The numbers $2, 4$ can continue as $6$ (adding two) or $8$ (doubling). Two examples cannot decide between them. The recurrence decides, because each level *multiplies* the count by $2$ and *divides* the size by $2$.

**Prove the $k$-th form.** Claim: $T(n) = 2^k\,T(n/2^k) + kn$ for $0 \le k \le \log_2 n$.

- **Base case, $k = 0$:** $1 \cdot T(n) + 0 = T(n)$.
- **Step:** assume the claim for some $k < \log_2 n$. Then $n/2^k \ge 2$, so the recurrence applies:

$$
\begin{aligned}
T(n) &= 2^k\left[\,2\,T\!\left(\frac{n}{2^{k+1}}\right) + \frac{n}{2^k}\,\right] + kn && \text{expand } T(n/2^k)\\
&= 2^{k+1}\,T\!\left(\frac{n}{2^{k+1}}\right) + (k+1)\,n && 2^k \cdot \frac{n}{2^k} = n
\end{aligned}
$$

**Find the depth.** Set the size equal to the base size: $n/2^k = 1$, so $2^k = n$, so $k = \log_2 n$.

**Sum the per-level costs.** Number the levels $i = 0, 1, \dots, k-1$. Level $i$ has a multiplier of $2^i$ in front of a local cost of $n/2^i$, so it adds $n$:

$$
\sum_{i=0}^{\log_2 n - 1} 2^i \cdot \frac{n}{2^i} = \sum_{i=0}^{\log_2 n - 1} n = n\log_2 n
$$

**Add the base term.** It is $2^k\,T(1) = n \cdot 1 = n$. Do not drop it.

$$
T(n) = n\log_2 n + n
$$

On powers of two this is $\Theta(n \log n)$. At $n = 8$ it gives $8 \cdot 3 + 8 = 32$, which matches the upward computation in your entry prediction.

### Faded Example: one call on half the size

```python
def halvings(n):              # n is a power of two
    if n == 1:
        return 0
    return 1 + halvings(n // 2)
```

Its cost is $T(1) = d$ and $T(n) = T(n/2) + c$ for $n \ge 2$.

> [!question] Fill the blanks
>
> 1. **Unroll:** $T(n) = T(n/2) + c =$ ______ $=$ ______
> 2. **$k$-th form:** $T(n) =$ ______, valid for ______ $\le k \le$ ______
> 3. **Induction step:** the recurrence may be applied to $T(n/2^k)$ because ______, and it gives ______
> 4. **Depth:** set ______ $= 1$, so $k =$ ______
> 5. **Sum and finish:** $T(n) =$ ______ $= \Theta($______$)$

> [!check]- Answer & Why
>
> 1. $T(n/4) + 2c = T(n/8) + 3c$. Each level halves the size once and adds one $c$.
> 2. $T(n) = T(n/2^k) + kc$, for $0 \le k \le \log_2 n$. There is no multiplier in front of $T$, because there is only one recursive call.
> 3. When $k < \log_2 n$, we have $n/2^k \ge 2$, which is above the base case. So $T(n/2^k) = T(n/2^{k+1}) + c$, and therefore $T(n) = T(n/2^{k+1}) + (k+1)c$.
> 4. $n/2^k = 1$, so $k = \log_2 n$. This is the number of halvings from $n$ to $1$.
> 5. $T(n) = T(1) + \displaystyle\sum_{i=1}^{\log_2 n} c = c\log_2 n + d = \Theta(\log n)$.

### Boundary Conditions & Failure Modes

**The depth depends on how the size shrinks and where it stops.**

| Size change per level | Base size | Depth |
| --- | --- | --- |
| $n \to n-1$ | $0$ | $n$ |
| $n \to n-1$ | $1$ | $n-1$ |
| $n \to n-2$, with $n$ even | $0$ | $n/2$ |
| $n \to n/2$, with $n$ a power of two | $1$ | $\log_2 n$ |

**The size may miss the base case.** With $T(n) = T(n-2) + c$ and only $T(0)$ given, $n = 5$ goes $5 \to 3 \to 1 \to -1$. You need a second base case at size $1$.

**Halving may not give whole numbers.** Code uses `n // 2`, which means $\lfloor n/2 \rfloor$. The formulas above were proved only for powers of two. For example, if $T(n) = 2T(\lfloor n/2 \rfloor) + n$ and $T(1) = 1$, then $T(3) = 5$, but $n\log_2 n + n$ is about $7.75$ at $n = 3$. State the restriction on $n$ with your answer.

**You may unroll past the base case.** The recurrence is valid only above the base size. This is why every $k$-th form needs a range for $k$.

**No pattern may appear.** If you cannot write one expression for level $k$ and justify the step to $k+1$, you have not solved the recurrence. A guess that matches a few values is still only a guess.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Let $T(0) = 2$ and $T(n) = T(n-3) + 5$, where $n$ is a multiple of $3$. Find a closed form. Show the $k$-th form, the induction step, the depth and the sum, then check $n = 6$.

> [!check]- Answer & Why  
> **Unroll:** $T(n-3) + 5 = T(n-6) + 10 = T(n-9) + 15$.
>
> **$k$-th form:** $T(n) = T(n-3k) + 5k$ for $0 \le k \le n/3$.
>
> **Induction:** $k = 0$ gives $T(n)$. If $k < n/3$, then $n - 3k \ge 3$, so $T(n-3k) = T(n-3k-3) + 5$. Hence $T(n) = T(n-3(k+1)) + 5(k+1)$.
>
> **Depth:** $n - 3k = 0$ gives $k = n/3$.
>
> **Sum:** $T(n) = T(0) + \displaystyle\sum_{i=1}^{n/3} 5 = \dfrac{5n}{3} + 2$.
>
> **Check:** $T(3) = 7$ and $T(6) = 12$. The formula gives $10 + 2 = 12$.
>
> The depth is $n/3$, not $n$. The result is still $\Theta(n)$ because $1/3$ is a constant factor.

> [!question] Transfer: a new case  
> A function does $n$ units of work, then makes **one** call on half the input: $T(1) = 1$ and $T(n) = T(n/2) + n$, with $n$ a power of two. First predict whether this is $\Theta(n\log n)$. Then solve it.

> [!check]- Answer & Why  
> It is **not** $\Theta(n \log n)$. It is $\Theta(n)$.
>
> **Unroll:** $T(n/2) + n = T(n/4) + \dfrac{n}{2} + n = T(n/8) + \dfrac{n}{4} + \dfrac{n}{2} + n$.
>
> **$k$-th form:** $T(n) = T(n/2^k) + \displaystyle\sum_{i=0}^{k-1} \dfrac{n}{2^i}$ for $0 \le k \le \log_2 n$.
>
> **Induction:** $k = 0$ gives an empty sum, so the claim is $T(n)$. If $k < \log_2 n$, then $T(n/2^k) = T(n/2^{k+1}) + n/2^k$, which adds exactly the term $i = k$ to the sum.
>
> **Depth:** $k = \log_2 n$.
>
> **Sum:** this is a geometric series with ratio $1/2$, and $(1/2)^k = 1/n$:
>
> $$
> n \cdot \frac{1 - 1/n}{1 - 1/2} = 2n - 2
> $$
>
> **Total:** $T(n) = T(1) + 2n - 2 = 2n - 1$. At $n = 4$: $T(2) = 3$ and $T(4) = 7$, which matches.
>
> There are $\log_2 n$ levels, but their costs are not equal. They shrink by half each time, so the first term, $n$, controls the sum. Depth alone never gives the total.

### Retention Anchors

**Decision triggers**

| You see | Expect to do |
| --- | --- |
| $T(n-s)$ with fixed step $s$ | Solve $n - sk = \text{base size}$ for $k$ |
| $T(n/2)$ | Solve $n/2^k = \text{base size}$ for $k$ |
| A multiplier such as $2T(\cdot)$ | Carry the multiplier into the local cost at every level |
| Per-level costs all equal | Multiply the cost by the number of levels |
| Per-level costs changing by a fixed ratio | Use the geometric series formula |

**The invariant:** after every level, the expression still equals $T(n)$.

**Five moves:** unroll, prove the $k$-th form, find the depth, sum (including the base term), check a small $n$.

**Error traps**

- Treating a pattern from two levels as proven.
- Assuming the depth is $n$.
- Writing $n$ as the local cost at size $n/2$, where it should be $n/2$.
- Forgetting the multiplier on the base term, as in $2^k\,T(1)$.
- Simplifying so early that the pattern disappears. Keeping $n + n + n$ visible for a moment helps.
