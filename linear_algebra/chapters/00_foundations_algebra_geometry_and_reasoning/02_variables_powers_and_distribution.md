## Variables, Powers, and Distribution

### Advance Organizer

**Goal.** By the end of this unit you will be able to take an expression like $3(x - 2y) - (x + y)$, open up the brackets, merge the pieces that belong together, and arrive at a shorter expression that means the same thing. Here that expression is $2x - 7y$. Then you will **test** your answer by plugging in numbers.

**Refresher from ch00.it01 (Signed Numbers and Fractions).** A negative times a negative is positive, a negative times a positive is negative, and subtracting a number is the same as adding its opposite: $a - b = a + (-b)$.

**New vocabulary, defined before use:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Variable** | A letter standing in for a number we have not fixed yet. It is a placeholder, like an empty box. Inside one expression, the same letter always means the same number. | In $3x + x$, both $x$'s are the same number. |
| **Expression** | A recipe of numbers, letters, and operations, with no "=" sign. | $3(x - 2y)$ |
| **Term** | One piece of an expression, separated from the others by $+$ or $-$. The sign in front belongs to the term. | $2x - 7y$ has terms $2x$ and $-7y$. |
| **Coefficient** | The number multiplying the letters in a term. | In $-7y$, the coefficient is $-7$. |
| **Power** | $x^n$ means $n$ copies of $x$ multiplied together. $n$ is the **exponent**. | $x^3 = x \cdot x \cdot x$ |
| **Like terms** | Terms with exactly the same letters raised to exactly the same powers. | $3x^2$ and $-5x^2$ are like; $3x^2$ and $3x$ are not. |
| **Distributive property** | Multiplying a bracket means multiplying *every* term inside it. | $a(b + c) = ab + ac$ |

*Scope default:* this unit uses whole-number exponents $1, 2, 3, \dots$ only. Zero and negative exponents are left for later.

**When this procedure applies:** whenever an expression has brackets multiplied by something (including an invisible $-1$), or has repeated letters that could be merged. Later in this course, vector expressions like $3(\mathbf{u} - 2\mathbf{v}) - (\mathbf{u} + \mathbf{v})$ will simplify by exactly the same moves. That is why we drill this now.

---

> [!question] Entry Prediction  
> A classmate simplifies $3(x - 2y) - (x + y)$ and gets $2x - 5y$.  
> **Before reading on:** do you think that is right? If you think it is wrong, where would you guess the slip happened? Commit to a guess.

> [!check]- Answer & Why  
> It is **wrong**. The correct result is $2x - 7y$. The classmate treated $-(x + y)$ as $-x + y$, so the minus sign changed only the first term in the bracket. That gives $3x - 6y - x + y = 2x - 5y$.  
> The minus in front of a bracket is really "multiply by $-1$," and multiplication reaches **every** term inside: $-(x + y) = -x - y$.  
> **Number test with $x = 5,\ y = 2$:** the original is $3(5 - 4) - (5 + 2) = 3 - 7 = -4$. The classmate's answer is $10 - 10 = 0$, which does not match. The correct answer is $10 - 14 = -4$, which matches.

---

### Conceptual Why + Worked Example

#### Step 1. Concrete: why distribution works

You have **3 boxes**. Each box holds 10 pencils, and then 4 are removed from each box. Count the pencils two ways:

- **Box by box:** each box has $10 - 4 = 6$, so the total is $3 \times 6 = 18$.
- **Totals first:** $3 \times 10 = 30$ pencils went in, $3 \times 4 = 12$ came out, so the total is $30 - 12 = 18$.

The two counts must agree, so $3(10 - 4) = 3\cdot 10 - 3\cdot 4$. The multiplier "3" had to reach **both** the 10 and the 4. Missing either one would give a wrong count.

#### Step 2. Representational: a multiplication grid

Write the outside multiplier on the left and the terms inside the bracket across the top. Every cell is one product you must include.

| $\times$ | $x$ | $-2y$ |
| --- | --- | --- |
| $3$ | $3x$ | $-6y$ |

So $3(x - 2y) = 3x - 6y$. The grid makes it impossible to "forget" a cell.

#### Step 3. Abstract: the rule

$$
a(b + c) = ab + ac \qquad a(b - c) = ab - ac
$$

A bare minus in front of a bracket is a hidden $-1$: $\;-(b + c) = (-1)(b + c) = -b - c$.

#### Why like terms combine

$3x + 5x$ means "3 copies of the number $x$, plus 5 more copies," which is $8$ copies: $8x$. You can only count copies of **the same thing**. So $3x + 5y$ cannot be merged, and neither can $x + x^2$, because $x$ and $x^2$ are different quantities (try $x = 3$: one is $3$, the other is $9$).

#### Why powers multiply by adding exponents

$x^2 \cdot x^3 = (x \cdot x)(x \cdot x \cdot x)$, which is 5 copies of $x$ multiplied together, so it equals $x^5$. Count the factors and you get $x^m \cdot x^n = x^{m+n}$.

A spiral link to signed numbers: $(-3)^2 = (-3)(-3) = 9$, but $-3^2 = -(3 \cdot 3) = -9$. Order of operations says the exponent acts **before** the minus unless brackets say otherwise.

---

#### The procedure

```mermaid
flowchart TD
    A["Expression with brackets"] --> B{"Is there a multiplier or a minus sign in front of a bracket?"}
    B -- "Yes" --> C["Distribute: multiply EVERY term inside, signs included"]
    B -- "No" --> D["Group like terms: same letters, same powers"]
    C --> D
    D --> E["Add coefficients of like terms"]
    E --> F["Spot-test: plug in numbers (avoid 0, 1, and equal values) into original AND result"]
    F -- "Values match" --> G["Accept (one match is evidence, not proof)"]
    F -- "Values differ" --> H["Error exists: recheck each sign in step C"]
    H --> C
```

#### Worked Example: simplify $3(x - 2y) - (x + y)$

| Step | Work | Why this step is allowed |
| --- | --- | --- |
| 1 | $3(x - 2y) = 3x - 6y$ | Distribute the 3 to **both** terms: $3 \cdot x$ and $3 \cdot (-2y) = -6y$ (positive × negative = negative). |
| 2 | $-(x + y) = -x - y$ | The minus is $-1$; distribute it to **both** terms: $(-1)x = -x$ and $(-1)y = -y$. |
| 3 | $3x - 6y - x - y$ | Write all the terms in one line, each carrying its own sign. |
| 4 | $(3x - x) + (-6y - y)$ | Group like terms: $x$-terms together, $y$-terms together. Reordering is safe because each sign travels with its term. |
| 5 | $2x - 7y$ | Add coefficients: $3 - 1 = 2$; $-6 - 1 = -7$. Note $-y$ has a hidden coefficient of $-1$. |

**Spot-test with $x = 5,\ y = 2$:**

- Original: $3(5 - 2\cdot 2) - (5 + 2) = 3(1) - 7 = -4$
- Result: $2(5) - 7(2) = 10 - 14 = -4$ ✓

**Why avoid 0, 1, and equal values?** Choosing $y = 0$ would erase every $y$-term, so a wrong $y$-coefficient would slip through. Choosing $x = y$ cannot catch swapped letters. Choosing 1 hides power mistakes, since $1^2 = 1^3 = 1$.

---

#### Worked Example 2: refuting $(a + b)^2 = a^2 + b^2$

**Numbers first.** Take $a = 2,\ b = 3$. Then $(2 + 3)^2 = 5^2 = 25$, but $2^2 + 3^2 = 4 + 9 = 13$. Since $25 \ne 13$, the claim is false.

**Why it fails.** The square means "the whole bracket times itself": $(a + b)^2 = (a + b)(a + b)$. Distribute twice, letting every term in the first bracket meet every term in the second:

| $\times$ | $a$ | $b$ |
| --- | --- | --- |
| $a$ | $a^2$ | $ab$ |
| $b$ | $ba$ | $b^2$ |

Adding all four cells: $a^2 + ab + ba + b^2 = a^2 + 2ab + b^2$. Here $ab$ and $ba$ are like terms, because multiplication order does not matter.

The naive answer keeps only the diagonal cells and drops the two **cross terms** $2ab$.

**Re-test:** $4 + 2(2)(3) + 9 = 4 + 12 + 9 = 25$ ✓

---

### Faded Example

Simplify $4(2m - n) - 3(m - 2n)$. Some steps are done for you; fill in the blanks.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $4(2m - n) = 8m - 4n$ | Distribute 4 to both terms. |
| 2 | $-3(m - 2n) = \;\boxed{\;?\;}$ | Distribute $-3$ to **both** terms, minding signs. |
| 3 | $8m - 4n + \boxed{\;?\;}$ | Line up all the terms. |
| 4 | $\boxed{\;?\;}$ | Combine like terms. |
| 5 | Test with $m = 3,\ n = 2$: original $= \boxed{?}$, result $= \boxed{?}$ | Both must match. |

> [!question] Fill the four blanks  
> What goes in Step 2, Step 4, and the two values in Step 5?

> [!check]- Answer & Why  
> **Step 2:** $-3m + 6n$. Here $(-3)(m) = -3m$ and $(-3)(-2n) = +6n$, because a negative times a negative is positive. Writing $-3m - 6n$ is the "minus reaches only the first term" error in disguise.  
> **Step 4:** $8m - 4n - 3m + 6n = (8 - 3)m + (-4 + 6)n = 5m + 2n$.  
> **Step 5:** original $= 4(6 - 2) - 3(3 - 4) = 16 - 3(-1) = 16 + 3 = 19$. Result $= 15 + 4 = 19$ ✓. Notice the test itself exercised signed-number arithmetic: $-3 \cdot (-1) = +3$.

> [!question] Faded power step  
> Simplify $2x^2 \cdot 3x^3 - x^5$. The first move is done: $2 \cdot 3 \cdot x^2 \cdot x^3$. Finish it.

> [!check]- Answer & Why  
> $2 \cdot 3 = 6$ and $x^2 \cdot x^3 = x^{2+3} = x^5$ (count the factors: 2 + 3 = 5 copies of $x$). That gives $6x^5 - x^5 = 5x^5$, since these are like terms with the same letter and the same power.  
> Test with $x = 2$: $2(4)\cdot 3(8) - 32 = 192 - 32 = 160$, and $5 \cdot 32 = 160$ ✓.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Correct handling |
| --- | --- | --- |
| Minus before a bracket | Changing only the first sign | $-(p - q + r) = -p + q - r$. Flip **every** sign inside. |
| Exponent on a sum | $(a + b)^2 \to a^2 + b^2$ | Powers do **not** distribute over $+$ or $-$. Write the bracket out twice and distribute. |
| Exponent on a product | (this one is safe) | $(ab)^2 = ab \cdot ab = a^2b^2$, by reordering the factors. Powers *do* spread over multiplication. |
| Exponent scope | $2x^2$ read as $(2x)^2$ | $2x^2 = 2 \cdot x \cdot x$, while $(2x)^2 = 4x^2$. An exponent touches only what is immediately to its left. |
| Distributing over multiplication | $3(xy) \to 3x \cdot 3y$ | Distribution is for brackets with $+$ or $-$ inside. $3(xy) = 3xy$, with the 3 used once. |
| Unlike terms | $x + x^2 \to x^3$, or $2x + 3y \to 5xy$ | Leave them alone. Merging needs the same letters **and** the same powers. |
| Fractions (spiral to ch00.it01) | $\dfrac{2}{x + y} \to \dfrac{2}{x} + \dfrac{2}{y}$ | Splitting works on a **numerator**: $\dfrac{x + y}{2} = \dfrac{x}{2} + \dfrac{y}{2}$. It does **not** work on a denominator. Test with $x = 1, y = 3$: $\tfrac{2}{4} = 0.5$, but $2 + \tfrac{2}{3} \approx 2.67$. |
| The spot-test itself | A match at one point can be luck | A **mismatch** proves an error. A match is strong evidence, not proof. Test at a second, different pair of values when the stakes are high, and avoid 0, 1, and equal values. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Simplify $2(3a - b) - 4(a - 2b) + a$. Then spot-test your answer with $a = 2,\ b = 3$.

> [!check]- Answer & Why  
> Distribute: $6a - 2b - 4a + 8b + a$. The $-4$ reaches $-2b$, giving $+8b$.  
> Combine: $a$-terms $6 - 4 + 1 = 3$; $b$-terms $-2 + 8 = 6$. **Result: $3a + 6b$.**  
> Test: original $= 2(6 - 3) - 4(2 - 6) + 2 = 6 - 4(-4) + 2 = 6 + 16 + 2 = 24$. Result $= 6 + 18 = 24$ ✓.  
> If you got $3a - 10b$, the $-4$ never reached the $-2b$. If you got $a + \dots$, you dropped the lone $+a$, which has a hidden coefficient of $1$.

> [!question] Transfer 1: a squared difference  
> Expand $(x - 3)^2$. Before you start, predict whether the answer is $x^2 - 9$. Then expand and test with $x = 5$.

> [!check]- Answer & Why  
> The answer is **not** $x^2 - 9$; that keeps only the diagonal again. Write the bracket out twice: $(x - 3)(x - 3)$. The grid cells are $x^2,\ -3x,\ -3x,\ (+9)$, and $(-3)(-3) = +9$.  
> **Result: $x^2 - 6x + 9$.**  
> Test: $(5 - 3)^2 = 4$, and $25 - 30 + 9 = 4$ ✓. The wrong guess gives $25 - 9 = 16$, which does not match.

> [!question] Transfer 2: diagnose someone else's work  
> A student writes $-(2a - 3b + c) = -2a - 3b + c$.  
> Find every error, give the correct expansion, and prove the student is wrong with one numerical test.

> [!check]- Answer & Why  
> Only the first sign was flipped. Distributing $-1$ to each term gives $(-1)(2a) = -2a$, $(-1)(-3b) = +3b$, and $(-1)(c) = -c$.  
> **Correct: $-2a + 3b - c$.** The student made two errors: the $b$-term and the $c$-term.  
> Test with $a = 2, b = 3, c = 4$: original $= -(4 - 9 + 4) = -(-1) = 1$. Student's version $= -4 - 9 + 4 = -9$, which does not match. Correct version $= -4 + 9 - 4 = 1$ ✓.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A number or letter touching a bracket | Distribute it to **every** term inside. |
| A bare minus before a bracket | Treat it as $-1$ and flip **every** sign inside. |
| A bracket with an exponent, like $(\ldots)^2$ | Write the bracket out that many times; never square term by term. |
| Several terms with matching letters **and** powers | Add their coefficients (a lone $x$ has coefficient $1$; a lone $-x$ has $-1$). |
| A finished simplification | Spot-test the original and the result at the same numbers, avoiding 0, 1, and equal values. |

**Invariants (always true)**

- Simplifying never changes an expression's value. Original and result agree for **every** choice of numbers.
- $a(b + c) = ab + ac$, and the multiplier reaches each term.
- $x^m \cdot x^n = x^{m+n}$, because you are counting factors.
- $(ab)^n = a^n b^n$, but $(a + b)^n \ne a^n + b^n$ in general.

**Error traps**

1. $-(x + y) \to -x + y$: the minus stopped after one term.
2. $(a + b)^2 \to a^2 + b^2$: the cross terms $2ab$ vanished.
3. $-3^2 \to 9$: the exponent binds before the minus, so $-3^2 = -9$.
4. $x + x^2 \to x^3$: unlike terms were merged.
5. Testing with $0$ or $1$ and trusting a "match" that those values could not have caught.
