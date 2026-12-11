## Polynomial Division and the Factor Theorem

### Advance Organizer

**Where you are:** Chapter 7, Polynomials and Factoring. You can already solve an equation by factoring and then applying the zero product property.

**The problem this unit solves:** Try to factor $2x^3 - 3x^2 - 11x + 6$. There is no common factor, and grouping does not work in the order shown. This unit shows how **one known solution** can open up the whole expression.

**Two refreshers**

- **Zero product property:** if a product of numbers equals $0$, at least one of those numbers is $0$.
- **Implication and equivalence:** "if A then B" runs one way, while "A if and only if B" means each statement implies the other.

**Words used in this unit**

| Word or symbol | Plain meaning |
| --- | --- |
| $p(x)$ | A name for a polynomial that uses the variable $x$ |
| $p(3)$ | The value of that polynomial after substituting $(3)$ for every $x$ (it does **not** mean $p$ times $3$) |
| Cubic | A polynomial of degree $3$ |
| Root | A number that makes the polynomial equal $0$ |
| Dividend, divisor | The thing being divided, and the thing you divide by |
| Quotient, remainder | How many times the divisor goes in, and what is left over |

> [!question] Entry Prediction  
> Let $p(x) = x^3 - 4x^2 + 2x + 5$. You are going to divide it by $x - 3$.
>
> Without dividing, predict the remainder. Is there a single number you could substitute that would reveal it? Write down your guess and your reason.

> [!check]- Answer & Why  
> The remainder is $2$, which equals $p(3)$:
>
> $$
> p(3) = (3)^3 - 4(3)^2 + 2(3) + 5 = 27 - 36 + 6 + 5 = 2
> $$
>
> **Why 3?** It is the number that makes the divisor $x - 3$ equal to zero. The model below shows why that matters.
>
> If you guessed $5$ (the constant term), you found $p(0)$. That is the remainder for dividing by $x$, not by $x - 3$.

### Concrete-to-Abstract Model

#### Start with whole numbers

Dividing $47$ by $5$ gives quotient $9$ and remainder $2$. You can record this without any division sign:

$$
47 = 5 \cdot 9 + 2
$$

The remainder must be smaller than the divisor. Otherwise, the divisor would fit in at least once more.

#### Now do the same with a polynomial

**Long division with remainder** repeatedly removes the leading term (the highest-power term) of what is left.

```text
                 x²  −  x   −  1
          ┌──────────────────────────
   x − 3  │  x³ − 4x² + 2x + 5
             x³ − 3x²                 ← x²·(x − 3), then subtract
             ─────────
                 − x² + 2x + 5
                 − x² + 3x            ← (−x)·(x − 3), then subtract
                 ───────────
                        − x + 5
                        − x + 3       ← (−1)·(x − 3), then subtract
                        ───────
                              2       ← remainder
```

| Round | Question to ask | Add to quotient | What is left after subtracting |
| --- | --- | --- | --- |
| 1 | What times $x$ gives $x^3$? | $x^2$ | $-x^2 + 2x + 5$ |
| 2 | What times $x$ gives $-x^2$? | $-x$ | $-x + 5$ |
| 3 | What times $x$ gives $-x$? | $-1$ | $2$ |

Subtract the **whole** line each time. In round 1, $-4x^2 - (-3x^2) = -x^2$.

```mermaid
flowchart TD
    A["Look at the leading term of what is left"] --> B["Choose the quotient term that matches it"]
    B --> C["Multiply that term by the WHOLE divisor"]
    C --> D["Subtract the whole result"]
    D --> E{"Is the degree of what is left<br/>lower than the degree of the divisor?"}
    E -->|No| A
    E -->|Yes| F["Stop: what is left is the remainder"]
```

The result is:

$$
x^3 - 4x^2 + 2x + 5 = (x - 3)(x^2 - x - 1) + 2
$$

**Check by expanding:** $(x-3)(x^2-x-1) = x^3 - 4x^2 + 2x + 3$, and adding $2$ gives the original polynomial.

#### The invariant

An **invariant** is something that stays true at every step. Here it is:

$$
\text{dividend} = \text{divisor} \times \text{quotient so far} + \text{what is left}
$$

Each round moves a piece out of "what is left" and into the quotient, without changing the total.

#### Abstract form: the remainder theorem

Dividing any polynomial $p(x)$ by $x - r$, where $r$ is a fixed number, gives a quotient $q(x)$ and a remainder $R$:

$$
p(x) = (x - r)\,q(x) + R
$$

The divisor has degree $1$, so $R$ has degree $0$ or is zero. In both cases it is just a number. This equation is an **identity**: it is true for every $x$. So we may choose $x = r$.

| Line | Reason |
| --- | --- |
| $p(r) = (r - r)\,q(r) + R$ | Substitute $r$ for $x$ |
| $p(r) = 0 \cdot q(r) + R$ | $r - r = 0$ |
| $p(r) = R$ | Zero times any number is zero |

**Remainder theorem:** when $p(x)$ is divided by $x - r$, the remainder is $p(r)$.

Nothing was divided by zero here. We substituted into a statement that uses only multiplication and addition.

#### One more step: the factor theorem

Saying $x - r$ is a **factor** of $p(x)$ means $p(x) = (x - r)\,q(x)$ for some polynomial $q(x)$, with nothing left over.

**Factor theorem:** $x - r$ is a factor of $p(x)$ **if and only if** $p(r) = 0$.

- **Factor implies root:** if $p(x) = (x - r)\,q(x)$, then $p(r) = 0 \cdot q(r) = 0$.
- **Root implies factor:** if $p(r) = 0$, the remainder theorem gives $R = 0$, so $p(x) = (x - r)\,q(x)$.

```mermaid
flowchart TD
    A["p(x) = (x − r)·q(x) + R, true for every x"] --> B["Substitute x = r"]
    B --> C["The product part becomes 0"]
    C --> D["p(r) = R"]
    D -->|"p(r) = 0"| E["No remainder: x − r is a factor"]
    D -->|"p(r) ≠ 0"| F["Remainder left: x − r is not a factor"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Solve** $2x^3 - 3x^2 - 11x + 6 = 0$, given that $x = -2$ is a root.

**Step 1: Confirm the root.** This catches a sign error before you do any division.

$$
p(-2) = 2(-2)^3 - 3(-2)^2 - 11(-2) + 6 = -16 - 12 + 22 + 6 = 0
$$

**Step 2: Name the factor.** By the factor theorem, the factor is $x - (-2) = x + 2$.

**Step 3: Divide to find the other factor.**

```text
                 2x² − 7x  + 3
          ┌───────────────────────────
   x + 2  │  2x³ − 3x² − 11x + 6
             2x³ + 4x²                 ← 2x²·(x + 2)
             ─────────
                 − 7x² − 11x + 6
                 − 7x² − 14x           ← (−7x)·(x + 2)
                 ─────────────
                          3x + 6
                          3x + 6       ← 3·(x + 2)
                          ──────
                               0       ← remainder 0, as predicted
```

**Step 4 onward: finish with tools you already have.**

| Line | Reason |
| --- | --- |
| $(x + 2)(2x^2 - 7x + 3) = 0$ | Rewrite using the division result |
| $(x + 2)(2x - 1)(x - 3) = 0$ | ac method: $-6$ and $-1$ multiply to $6$ and add to $-7$ |
| $x + 2 = 0$ or $2x - 1 = 0$ or $x - 3 = 0$ | Zero product property |
| $x = -2$ or $x = \tfrac12$ or $x = 3$ | Solve each linear equation |

**Check one new root:** $p(3) = 54 - 27 - 33 + 6 = 0$.

The structure of the method is: the known root gives one linear factor, division leaves a quadratic, and the quadratic gives the remaining factors.

#### Faded practice

One new detail first. If a power of $x$ is missing, write it with coefficient $0$ to hold its column, just as the $0$ holds the tens place in $306$.

> [!question] Complete the solution  
> Solve $x^3 - 7x + 6 = 0$, given that $x = 2$ is a root.
>
> **Given:** $p(2) = 8 - 14 + 6 = 0$.
>
> **Given:** rewrite the dividend as $x^3 + 0x^2 - 7x + 6$. The first quotient term is $x^2$.
>
> **Your turn:** name the factor, finish the division, factor the quadratic, and list every root with a reason.

> [!check]- Answer & Why  
> **Factor:** $x - 2$, because it equals zero when $x = 2$.
>
> 
>
```text
                 x² + 2x  − 3
          ┌─────────────────────────
   x − 2  │  x³ + 0x² − 7x + 6
             x³ − 2x²
             ────────
                  2x² − 7x + 6
                  2x² − 4x
                  ────────
                      − 3x + 6
                      − 3x + 6
                      ────────
                             0
```
>
> **Factor the quotient:** $x^2 + 2x - 3 = (x + 3)(x - 1)$, because $3$ and $-1$ multiply to $-3$ and add to $2$.
>
> **Solve:** $(x - 2)(x + 3)(x - 1) = 0$, so by the zero product property $x = 2$ or $x = -3$ or $x = 1$.
>
> **Why the $0x^2$ matters:** subtracting $-2x^2$ creates a $+2x^2$ term. The placeholder gives it a clear column, so it is not accidentally combined with $-7x$.

#### Misconception repair: "root $r$ gives factor $(x + r)$"

> [!question] Test the claim  
> $p(x) = x^2 - 5x + 6$ has root $2$. A student says, "So $x + 2$ is a factor." Use substitution to test this.

> [!check]- Answer & Why  
> **The claim is false.** The expression $x + 2$ is $x - (-2)$, so the remainder on dividing by it is $p(-2)$:
>
> $$
> p(-2) = 4 + 10 + 6 = 20 \neq 0
> $$
>
> A remainder of $20$ means $x + 2$ is not a factor. The correct factor is $x - 2$, and indeed $p(x) = (x - 2)(x - 3)$.
>
> **Why:** a factor linked to a root must become zero **at that root**. At $x = r$, the expression $x - r$ gives $0$. The expression $x + r$ gives $2r$, which is zero only when $r = 0$.

| Root | Matching factor | Test: substitute the root |
| --- | --- | --- |
| $3$ | $x - 3$ | $3 - 3 = 0$ |
| $-2$ | $x + 2$ | $-2 + 2 = 0$ |
| $\tfrac12$ | $x - \tfrac12$, or equivalently $2x - 1$ in a factorization | $2\left(\tfrac12\right) - 1 = 0$ |

The form $2x - 1$ works because $2x - 1 = 2\left(x - \tfrac12\right)$. The extra $2$ can be absorbed from the other factor.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting the theorem's name, explain why the remainder on dividing $p(x)$ by $x - r$ must equal $p(r)$.

> [!check]- Answer & Why  
> Division lets us write $p(x) = (x - r)\,q(x) + R$, where $R$ is a number. This holds for every $x$, so it holds at $x = r$. There the factor $x - r$ is $0$, which makes the whole product $0$ and leaves $p(r) = R$.
>
> **A complete explanation has three links:** the equation is true for every $x$; choosing $x = r$ makes the product vanish; the remainder does not depend on $x$, so it is the same $R$ as before.

> [!question] 2. Transfer to a new situation  
> Find the number $k$ that makes $x + 3$ a factor of $x^3 + kx^2 - 4x - 12$. Then solve $x^3 + kx^2 - 4x - 12 = 0$ for that value of $k$.

> [!check]- Answer & Why  
> **Turn the factor into a condition.** The expression $x + 3$ is zero at $x = -3$, so we need $p(-3) = 0$.
>
> $$
> p(-3) = -27 + 9k + 12 - 12 = 9k - 27
> $$
>
> Setting $9k - 27 = 0$ gives $k = 3$.
>
> **Factor.** Dividing $x^3 + 3x^2 - 4x - 12$ by $x + 3$ gives quotient $x^2 - 4$ and remainder $0$. By difference of squares:
>
> $$
> (x + 3)(x - 2)(x + 2) = 0
> $$
>
> **Solve.** By the zero product property, $x = -3$ or $x = 2$ or $x = -2$.
>
> **Why this works:** the factor theorem converts a statement about *factors* into an ordinary equation for $k$. Grouping also confirms the result: $x^2(x + 3) - 4(x + 3) = (x + 3)(x^2 - 4)$.

### Retention Anchors

**Core primitives**

- **Division identity:** $p(x) = (x - r)\,q(x) + R$
- **Remainder theorem:** $R = p(r)$
- **Factor theorem:** $x - r$ is a factor if and only if $p(r) = 0$

**Causal chain**

$$
\text{substitute } r \;\Rightarrow\; (x - r) \text{ becomes } 0 \;\Rightarrow\; p(r) = R
$$

$$
p(r) = 0 \;\Rightarrow\; \text{factor } (x - r) \;\Rightarrow\; \text{divide} \;\Rightarrow\; \text{factor the quotient} \;\Rightarrow\; \text{zero product property}
$$

**Boundary conditions**

- Substitution gives the **remainder**, not the quotient. To get the quotient, you still have to divide (or factor another way).
- The shortcut $R = p(r)$ is for divisors of degree $1$ written as $x - r$. Dividing by a quadratic can leave a remainder that still contains $x$.
- Write $0$ placeholders for missing powers.
- Apply the zero product property only when one side is $0$ and the other side is a product. A nonzero remainder added on means the expression is not yet a product.
- This method needs a root to start from. Even then, the remaining quadratic might not factor with the tools you have so far.

**Retrieval cue:** *Which number makes the divisor zero? Substitute that number.*
