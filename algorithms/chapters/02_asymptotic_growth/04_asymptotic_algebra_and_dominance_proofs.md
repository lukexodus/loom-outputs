## Asymptotic algebra and dominance proofs

### Advance Organizer

**Goal.** By the end you can simplify a messy cost expression and **prove** the simplification is correct. You will also prove why $\log n$, $n$, $n\log n$, $n^2$ and $2^n$ come in that order.

**Refreshers**

- **Bounds:** $f = O(g)$ is an upper bound, $f = \Omega(g)$ is a lower bound, and $f = \Theta(g)$ means both hold.
- **Logarithms:** $\log_2 n = x$ means $2^x = n$, and $\log_2$ gets larger as $n$ gets larger.
- **Induction:** prove a starting case, then prove that $P(k)$ forces $P(k+1)$.

The definition everything rests on:

$$
f(n) = O(g(n)) \iff \text{there exist } c > 0 \text{ and } n_0 \text{ such that } f(n) \le c \cdot g(n) \text{ for all } n \ge n_0
$$

The pair $c, n_0$ is called the **witnesses**: the specific numbers that prove the claim.

**Conventions.** $n$ is a positive integer, every cost function here is never negative, and $\log$ means $\log_2$ unless another base is written.

**When to use this.** You have a cost built by adding or multiplying pieces, or you need to show that one growth rate is truly larger than another.

---

### Entry Prediction

> [!question] Predict before reading
>
> 1. Let $f(n) = 5n$ and $g(n) = 2n$. Both are $O(n)$. Is $f(n) - g(n)$ equal to zero?
> 2. Is $n^3 \le 2^n$ true at $n = 1$? At $n = 5$? At $n = 10$?

> [!check]- Answer & Why
>
> 1. **No.** $5n - 2n = 3n$. The label $O(n)$ says "at most a constant times $n$". It does not say *which* constant, so two things with the same label need not be equal.
> 2. **True, false, true:** $1 \le 2$, then $125 > 32$, then $1000 \le 1024$. A claim can hold, fail, and then hold again. This is why a proof needs a **threshold** $n_0$ and an argument covering everything beyond it.

---

### Conceptual Why + Worked Example

#### Part 1: The sum rule

**Concrete.** Take $f(n) = n^2$ and $g(n) = 100n$. The symbol $\max(f, g)$ means "whichever of the two is larger at this $n$".

| $n$ | $f$ | $g$ | $f+g$ | $\max(f,g)$ | $2\max(f,g)$ |
| --- | --- | --- | --- | --- | --- |
| 10 | 100 | 1,000 | 1,100 | 1,000 | 2,000 |
| 100 | 10,000 | 10,000 | 20,000 | 10,000 | 20,000 |
| 1,000 | 1,000,000 | 100,000 | 1,100,000 | 1,000,000 | 2,000,000 |

The larger function changes, but the sum never exceeds twice the larger one.

**Abstract.** Prove $f + g = O(\max(f,g))$.

| Step | Why |
| --- | --- |
| $f(n) \le \max(f(n), g(n))$ | The maximum is at least as big as each input. |
| $g(n) \le \max(f(n), g(n))$ | Same reason. |
| $f(n) + g(n) \le 2\max(f(n), g(n))$ | Inequalities pointing the same way can be added. |

Witnesses: $c = 2$, $n_0 = 1$. ∎

Also $\max(f,g) \le f+g$, because neither function is negative. So $f + g = \Theta(\max(f,g))$: **a two-term sum grows exactly like its larger term.**

**General form.** Suppose $f_1 = O(g_1)$ with witnesses $c_1, n_1$, and $f_2 = O(g_2)$ with witnesses $c_2, n_2$. For all $n \ge \max(n_1, n_2)$, where both promises are active:

$$
f_1 + f_2 \le c_1 g_1 + c_2 g_2 \le (c_1 + c_2)\max(g_1, g_2)
$$

#### Part 2: The product rule

Use the same two assumptions. For all $n \ge \max(n_1, n_2)$:

$$
f_1 \cdot f_2 \le (c_1 g_1)(c_2 g_2) = (c_1 c_2)(g_1 g_2)
$$

So $f_1 f_2 = O(g_1 g_2)$. Multiplying inequalities is allowed **only because every quantity is non-negative**. The new witness $c_1 c_2$ is still a fixed number.

#### Part 3: The log base is only a constant factor

**Concrete.** $\log_2 64 = 6$ and $\log_4 64 = 3$. Also $\log_2 1024 = 10$ and $\log_4 1024 = 5$. The ratio stays at 2.

**Abstract.** Take bases $a, b > 1$ and let $x = \log_a n$.

| Step | Why |
| --- | --- |
| $a^x = n$ | This is what a logarithm means. |
| $x \log_b a = \log_b n$ | Take $\log_b$ of both sides and bring the exponent down. |
| $\log_a n = \dfrac{1}{\log_b a} \cdot \log_b n$ | Divide by $\log_b a$, which is positive. |

The fraction does not depend on $n$, so $\log_a n = \Theta(\log_b n)$. This is why we write $O(\log n)$ with no base.

#### Part 4: Simplify $(n^2 + n\log n + 50)\log n$

```mermaid
flowchart TD
    P["Product: (n^2 + n log n + 50) * log n"] --> S["Left factor: a sum"]
    P --> L["Right factor: log n"]
    S -->|"sum rule: largest term wins"| T["Theta(n^2)"]
    T -->|"product rule"| R["Theta(n^2 log n)"]
    L -->|"product rule"| R
```

First we need the helper fact $\log n \le n$. It is the same as $n \le 2^n$. By induction: $1 \le 2$, and if $k \le 2^k$ then $k+1 \le 2^k + 2^k = 2^{k+1}$.

Now take $n \ge 8$.

| Step | Why |
| --- | --- |
| $50 \le n^2$ | $n^2 \ge 64$ here. |
| $n\log n \le n^2$ | Multiply $\log n \le n$ by $n$. |
| $n^2 + n\log n + 50 \le 3n^2$ | Add three terms, each at most $n^2$. |
| $(\ldots)\log n \le 3n^2\log n$ | Multiply by $\log n$, which is positive here. |
| $(\ldots)\log n \ge n^2\log n$ | Dropping non-negative terms can only make it smaller. |

So the expression is $\Theta(n^2 \log n)$, with lower constant 1, upper constant 3, and $n_0 = 8$. ∎

#### Part 5: A polynomial stays below an exponential

Prove $n^3 \le 2^n$ for all $n \ge 10$.

**Idea (ratio argument).** Compare how much each side is multiplied by when $n$ goes up by 1. The right side is multiplied by exactly 2. The left side is multiplied by

$$
\frac{(k+1)^3}{k^3} = \left(1 + \frac{1}{k}\right)^3
$$

| $k$ | Left side multiplies by | Right side multiplies by |
| --- | --- | --- |
| 2 | about 3.38 | 2 |
| 10 | about 1.33 | 2 |
| 100 | about 1.03 | 2 |

Early on the polynomial grows faster, which explains the failures at small $n$. From $k = 10$ onward the exponential multiplies by more, so a lead, once held, is never lost.

**Base case.** $n = 10$: $1000 \le 1024$.

**Inductive step.** Assume $k^3 \le 2^k$ for some $k \ge 10$.

| Step | Why |
| --- | --- |
| $(k+1)^3 = k^3\left(1+\frac1k\right)^3$ | Factor out $k^3$. |
| $\le k^3 (1.1)^3 = 1.331\,k^3$ | $k \ge 10$ gives $\frac1k \le 0.1$. |
| $\le 2k^3$ | $1.331 \le 2$. |
| $\le 2 \cdot 2^k = 2^{k+1}$ | **The induction hypothesis is used here.** |

So $n^3 \le 2^n$ for all $n \ge 10$, which gives $n^3 = O(2^n)$ with $c = 1$, $n_0 = 10$. ∎

#### Part 6: Why the growth ladder is a theorem

"$g$ is a **strictly higher rung** than $f$" means two provable things: $f = O(g)$ is true, and $g = O(f)$ is false.

**Helper fact K:** $n$ is **not** $O(\log n)$. Suppose someone offers $c$ and $n_0$. Choose a whole number $m$ that is at least $10$, greater than $c$, and at least $n_0$. Set $n = 2^m$, so $n \ge n_0$ and $\log n = m$. Then

$$
n = 2^m \ge m^3 \ge m^2 = m \cdot m > c \cdot m = c\log n
$$

The offered witnesses fail, and they were arbitrary, so no witnesses exist. ∎

| Rung | $f = O(g)$ holds because | $g = O(f)$ fails because |
| --- | --- | --- |
| $\log n \to n$ | $\log n \le n$ | Fact K |
| $n \to n\log n$ | $n \le n\log n$ for $n \ge 2$ | $n\log n \le cn$ forces $\log n \le c$, false once $n > 2^c$ |
| $n\log n \to n^2$ | $n\log n \le n^2$ | $n^2 \le cn\log n$ forces $n \le c\log n$, against Fact K |
| $n^2 \to 2^n$ | $n^2 \le n^3 \le 2^n$ for $n \ge 10$ | $2^n \ge n^3 = n \cdot n^2 > cn^2$ once $n \ge 10$ and $n > c$ |

```mermaid
flowchart LR
    A["log n"] -->|"strictly below"| B["n"]
    B -->|"strictly below"| C["n log n"]
    C -->|"strictly below"| D["n^2"]
    D -->|"strictly below"| E["2^n"]
```

The ladder is therefore not a list to memorise. Each arrow is a pair of short proofs you can rebuild.

---

### Faded Example

> [!question] A. Prove $(3n + 20)(\log_4 n + 6) = \Theta(n\log n)$  
> Fill in each blank. Work with $n \ge 20$.
>
> 1. $\log_4 n =$ ____ $\cdot \log_2 n$
> 2. $3n + 20 \le$ ____ $\cdot n$
> 3. Since $\log_2 n \ge 1$, we get $\log_4 n + 6 \le$ ____ $\cdot \log_2 n$
> 4. Upper bound on the product: ____ $\cdot n\log_2 n$, by the ____ rule
> 5. Lower bound on the product: ____ $\cdot n\log_2 n$

> [!check]- Answer & Why
>
> 1. $\tfrac12$, because $\log_2 4 = 2$. Changing base only introduces a constant.
> 2. $4$, because $20 \le n$.
> 3. $6.5$, because $6 \le 6\log_2 n$, and $0.5 + 6 = 6.5$.
> 4. $26 = 4 \times 6.5$, by the product rule.
> 5. $1.5 = 3 \times 0.5$. Keep $3n$ from the first factor and $\log_4 n$ from the second; dropping the other non-negative terms only lowers the value.
>
> Witnesses: lower 1.5, upper 26, $n_0 = 20$.

> [!question] B. Prove $n^2 \le 2^n$ for all $n \ge 4$
>
> 1. Base case: ____
> 2. Assume ____ for some $k \ge 4$.
> 3. $(k+1)^2 = k^2 \cdot$ ____
> 4. Because $k \ge 4$, that factor is at most ____, which is at most 2.
> 5. Finish the chain to $2^{k+1}$ and mark where the assumption is used.

> [!check]- Answer & Why
>
> 1. $4^2 = 16 \le 16 = 2^4$.
> 2. $k^2 \le 2^k$.
> 3. $\left(1 + \frac1k\right)^2$.
> 4. $(5/4)^2 = 25/16$.
> 5. $(k+1)^2 \le 2k^2 \le 2 \cdot 2^k = 2^{k+1}$. The assumption is used in the second inequality.
>
> Only $P(k)$ was needed, so ordinary (weak) induction is enough. Well-ordering explains why it works: a smallest failing $n \ge 4$ cannot exist, since the case just below it is true and would force it to be true.

---

### Boundary Conditions & Failure Modes

#### Trap 1: "$O(n) - O(n) = 0$"

$O(n)$ is a claim about an upper bound, not a quantity that can cancel.

| $f(n)$ | $g(n)$ | Both $O(n)$? | $f(n) - g(n)$ |
| --- | --- | --- | --- |
| $n$ | $n$ | yes | $0$ |
| $5n$ | $2n$ | yes | $3n$ |
| $n$ | $7$ | yes | $n - 7$ |

The cause is that inequalities **cannot be subtracted**. We have $10 \le 10$ and $2 \le 9$, yet $10 - 2 > 10 - 9$. If $f, g$ are $O(n)$ and $f \ge g$, all you may conclude is $f - g \le f$, so $f - g = O(n)$.

#### Trap 2: "$2^{2n} = O(2^n)$ because constants can be dropped"

Suppose $2^{2n} \le c \cdot 2^n$ for all $n \ge n_0$. Dividing by $2^n$ gives $2^n \le c$, which is false for large $n$. So the claim is **false**.

| Expression | Rewritten | $O(2^n)$? |
| --- | --- | --- |
| $2^{n+3}$ | $8 \cdot 2^n$ (constant factor) | yes |
| $3 \cdot 2^n$ | constant factor | yes |
| $2^{2n}$ | $2^n \cdot 2^n = 4^n$ (factor grows with $n$) | **no** |

The same care applies to a log inside an exponent. $2^{\log_2 n} = n$, but $4^{\log_2 n} = (2^{\log_2 n})^2 = n^2$. A base that is harmless for a plain logarithm matters in an exponent.

#### Trap 3: Using the sum rule on a growing number of terms

"Each term of $1 + 2 + \cdots + n$ is $O(n^0)$, a constant, so the sum is $O(n)$." This is wrong. Term $i$ needs a constant of at least $i$, and no single $c$ covers them all. The arithmetic series gives $n(n+1)/2 = \Theta(n^2)$. The sum rule applies to a **fixed** number of terms.

#### Trap 4: Dividing bounds

There is no quotient rule. Take $f_1 = g_1 = n$, $f_2 = 1$, $g_2 = n$. Both $f_1 = O(g_1)$ and $f_2 = O(g_2)$ hold. But $f_1/f_2 = n$ is not $O(g_1/g_2) = O(1)$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Simplify and prove  
> Find a $\Theta$ bound for $(5n + n\log n + 9)(n + 100)$. State your witnesses.

> [!check]- Answer & Why  
> **$\Theta(n^2\log n)$.** Take $n \ge 100$, so $\log n > 5$.
>
> - $5n \le n\log n$ and $9 \le n\log n$, so the first factor is at most $3n\log n$.
> - $n + 100 \le 2n$.
> - Upper bound: $6n^2\log n$.
> - Lower bound: $(n\log n)(n) = n^2\log n$.
>
> Witnesses: lower 1, upper 6, $n_0 = 100$. The largest term of each sum controls it, and the product rule combines them.

> [!question] 2. Prove and use  
> Prove $n^4 \le 2^n$ for all $n \ge 16$. Then use it to show that $2^n$ is not $O(n^3)$.

> [!check]- Answer & Why  
> **Base:** $16^4 = 65{,}536 = 2^{16}$.
>
> **Step:** assume $k^4 \le 2^k$ with $k \ge 16$. Then $(k+1)^4 = k^4(1+\frac1k)^4 \le k^4(17/16)^4$. Since $(17/16)^4 < 1.3 \le 2$, this is at most $2k^4 \le 2^{k+1}$.
>
> **Disproof:** take any $c > 0$ and $n_0$. Pick $n$ at least 16, at least $n_0$, and greater than $c$. Then $2^n \ge n^4 = n \cdot n^3 > c\,n^3$. Every offered pair of witnesses fails.
>
> **Why the extra power:** proving one power higher leaves a spare factor of $n$, which eventually beats any constant.

> [!question] 3. Transfer: which of these are $O(2^n)$?  
> $A(n) = 2^{n+10}$, $B(n) = 2^{2n} - 2^n$, $C(n) = 4^{\log_2 n}$

> [!check]- Answer & Why
>
> - **A: yes.** $2^{n+10} = 1024 \cdot 2^n$, so $c = 1024$.
> - **B: no.** $2^{2n} - 2^n = 2^n(2^n - 1)$. The multiplier $2^n - 1$ exceeds every constant eventually. Subtracting a smaller term did not cancel the growth.
> - **C: yes.** $C(n) = n^2$, and $n^2 \le 2^n$ for $n \ge 4$. It is not $\Theta(2^n)$, since $2^n$ is not $O(n^2)$.

---

### Retention Anchors

**Decision triggers**

| You see | Do this |
| --- | --- |
| A fixed number of added terms | Keep the largest (sum rule). |
| Factors multiplied | Bound each, then multiply (product rule). |
| A different log base | Treat it as a constant factor. |
| A variable or a log in an exponent | Rewrite with exponent laws **before** simplifying. |
| Polynomial against exponential | Use the ratio $(1+1/k)^d \le 2$ inside induction, where $d$ is the power. |
| "Is not $O$" | Take arbitrary $c, n_0$ and build an $n$ that breaks them. |

**Facts that always hold here**

- $\max(f,g) \le f+g \le 2\max(f,g)$ for non-negative $f, g$.
- Witnesses $c$ and $n_0$ are fixed numbers and never depend on $n$.
- When combining two bounds, use the later threshold, $\max(n_1, n_2)$.

**Error traps**

- Cancelling or dividing $O$ terms.
- Treating $2^{2n}$ like $2 \cdot 2^n$.
- Summing $n$ terms as though there were a fixed number of them.
- Checking a few values and calling it a proof.
