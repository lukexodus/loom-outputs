## The Zero Product Property

### Advance Organizer

**Where this fits.** So far in this chapter, factoring has been a way to *rewrite* an expression: $x^2 - 5x + 6$ and $(x-2)(x-3)$ are two names for the same number. This unit makes factoring *solve equations*.

**The problem it solves.** In $x^2 - 5x + 6 = 0$ the unknown appears in two different forms, $x^2$ and $x$. You cannot collect it into one place, because $x^2$ and $x$ are not like terms. Factoring puts the unknown into separate pieces that are multiplied. A single fact about zero then lets you split one hard equation into simple ones.

**Quick refreshers.**

- *Factoring quadratic trinomials (ch07.it04):* $x^2 + bx + c$ becomes $(x+p)(x+q)$ when $pq = c$ and $p + q = b$.
- *Moves that preserve solutions (ch03.it01):* a move is safe when the new equation has exactly the same solution set as the old one, so it must be reversible.

**New terms, defined as they appear.** A *root* of an equation is a number that makes it true. It is another word for a solution. A *quadratic equation* is an equation whose highest power of $x$ is 2.

> [!question] Entry Prediction  
> Two numbers $a$ and $b$ are multiplied, and the result is $0$. What can you say for certain about $a$ and $b$? Now suppose instead that $a \cdot b = 6$. Can you say anything equally definite about $a$ or $b$? Commit to an answer before opening the check.

> [!check]- Answer & Why  
> **Product $0$:** at least one of $a$, $b$ must be $0$. **Product $6$:** nothing that definite. $a = 2, b = 3$ works, and so do $a = 12, b = \tfrac12$ and $a = -1, b = -6$. Neither number has to be $6$, or any particular value. The rest of the unit explains why zero is special: it forces one of the factors, while $6$ forces nothing.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (rectangles)

Picture a rectangle with side lengths $a$ and $b$. Its area is $a \cdot b$ (distribution as an area picture).

| Target area | Possible side pairs $(a, b)$ | What is forced? |
| --- | --- | --- |
| $6$ | $(1, 6)$, $(2, 3)$, $(0.5, 12)$, $(1.5, 4)$, … endlessly many | Nothing. Neither side has to be $6$. |
| $0$ | $(0, 5)$, $(0, 100)$, $(7, 0)$, $(0, 0)$, … | One side is always $0$. |

A rectangle with area $0$ has collapsed flat, so at least one side has length $0$.

#### Stage 2: Representational (a table of values)

Let $a = x - 2$ and $b = x - 3$. Here is the product $(x-2)(x-3)$ at several values of $x$:

| $x$ | $x - 2$ | $x - 3$ | Product |
| --- | --- | --- | --- |
| 0 | $-2$ | $-3$ | $6$ |
| 1 | $-1$ | $-2$ | $2$ |
| **2** | **0** | $-1$ | **0** |
| **3** | $1$ | **0** | **0** |
| 4 | $2$ | $1$ | $2$ |
| 5 | $3$ | $2$ | $6$ |

Two things stand out:

- The product is $0$ only in the two rows where a factor is $0$.
- The product is $6$ at $x = 0$ and $x = 5$, yet in neither row is a factor equal to $6$. This is the trap in the first misconception below.

The rows with product $0$ are the points $(2, 0)$ and $(3, 0)$ on the graph of $y = (x-2)(x-3)$. These are its **intercepts** with the $x$-axis (ch05.it01). Solving "product $= 0$" is the same job as finding where that graph meets the axis.

#### Stage 3: Abstract (the rule and its reason)

> **Zero Product Property.** For any numbers $a$ and $b$:
>
> $$
> ab = 0 \iff a = 0 \ \text{ or } \ b = 0.
> $$

"Or" here is the inclusive *or* from compound inequalities: at least one of the two statements is true, and both may be.

**Why it is true.** Each line has its reason beside it.

| Line | Reason |
| --- | --- |
| 1. Suppose $ab = 0$. If $a = 0$ we are done, so assume $a \neq 0$. | Case analysis |
| 2. Then $a$ has a reciprocal $\tfrac1a$. | Reciprocals exist only for nonzero numbers (this is the "why division by zero is undefined" fact) |
| 3. $\tfrac1a(ab) = \tfrac1a \cdot 0$ | Same operation on both sides |
| 4. $\left(\tfrac1a \cdot a\right) b = 0$, so $1 \cdot b = 0$ | Associative property, inverse, and "anything times $0$ is $0$" |
| 5. $b = 0$ | Identity |

So either $a = 0$, or $a \neq 0$ and $b = 0$. Either way, $a = 0$ or $b = 0$.

**The other direction (the converse).** If $a = 0$ or $b = 0$, then $ab = 0$, because multiplying by zero gives zero. Both directions hold, which is why the rule uses "if and only if".

**Why not $6$?** Repeat the proof with $ab = 6$. Line 3 gives $b = \tfrac{6}{a}$, and that answer changes as $a$ changes. The reciprocal trick only pins $b$ down when the right-hand side is $0$, because $\tfrac1a \cdot 0$ is still $0$.

#### Solving by factoring

The rule becomes a method. The flow below shows the order of the steps.

```mermaid
flowchart TD
  A["Equation with x in several forms"] --> B["Move every term to one side so the other side is 0"]
  B --> C["Factor the nonzero side"]
  C --> D["Set each factor that contains x equal to 0"]
  D --> E["Solve each small equation"]
  E --> F["Join the cases with 'or': the solution set holds every value from any case"]
  F --> G["Verify each value by substituting into the ORIGINAL equation"]
```

**Worked Example 1: $x^2 - 5x + 6 = 0$**

| Step | Work | Reason |
| --- | --- | --- |
| 1 | Zero is already alone on the right. | The rule needs $0$ on one side. |
| 2 | Find $p, q$ with $pq = 6$ and $p + q = -5$: $p = -2$, $q = -3$. So $(x-2)(x-3) = 0$. | Sum-product pattern |
| 3 | $x - 2 = 0 \ \text{ or } \ x - 3 = 0$ | Zero product property |
| 4 | $x = 2 \ \text{ or } \ x = 3$ | Undo each operation |
| 5 | Check $x=2$: $(0)(-1) = 0$ ✓. Check $x=3$: $(1)(0) = 0$ ✓. | Verification by substitution |

The solution set is $\{2, 3\}$.

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** Factoring turns a sum of mixed pieces into a product. The property says that a product equal to $0$ must have a zero factor. Each possible zero factor becomes one simple case, and the "or" joins the cases so no root is dropped.

**Boundary conditions.** The rule has three requirements:

1. **The right side must be exactly $0$.** No other target number works.
2. **The left side must be a *product*.** $(x-2) + (x-3) = 0$ is a sum, so it does not split into cases.
3. **Only factors containing $x$ create cases.** In $2x(x-3) = 0$, the factor $2$ would need $2 = 0$, which is never true, so it adds no case.

#### Misconception 1: "(x − 2)(x − 3) = 6 gives x − 2 = 6 or x − 3 = 6"

> [!question] Predict  
> A student reasons: "The product is $6$, so one factor is $6$." They get $x - 2 = 6 \Rightarrow x = 8$. Substitute $x = 8$ into $(x-2)(x-3)$. Does the equation hold?

> [!check]- Answer & Why  
> $(8-2)(8-3) = 6 \cdot 5 = 30 \neq 6$. The claimed root fails. In the table above, the values that really give $6$ are $x = 0$ and $x = 5$, and no factor equals $6$ in either row. Many pairs of numbers multiply to $6$, so one factor being $6$ is not forced.

**Refute.** The student applied a rule that only works for $0$ to a target of $6$. They proved nothing about why $6$ would force a factor.

**Repair.** Make the target $0$ first.

**Worked Example 2: $(x-2)(x-3) = 6$**

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $x^2 - 5x + 6 = 6$ | Expand: product of binomials |
| 2 | $x^2 - 5x = 0$ | Subtract $6$ from both sides (reversible) |
| 3 | $x(x - 5) = 0$ | Factor out the common factor $x$ |
| 4 | $x = 0 \ \text{ or } \ x - 5 = 0$ | Zero product property |
| 5 | $x = 0 \ \text{ or } \ x = 5$ | Solve each case |
| 6 | $x=0$: $(-2)(-3) = 6$ ✓. $x=5$: $(3)(2) = 6$ ✓. | Verify in the *original* equation |

#### Misconception 2: "Dividing x² = 5x by x keeps every solution"

> [!question] Predict  
> A student divides both sides of $x^2 = 5x$ by $x$ and gets $x = 5$. Test $x = 0$ in the original equation. Is it a solution? What does that say about the division?

> [!check]- Answer & Why  
> $0^2 = 0$ and $5 \cdot 0 = 0$, so $x = 0$ **is** a solution. The division threw it away. Dividing by $x$ is only a reversible move when $x \neq 0$, and here $x = 0$ is one of the candidate roots. The step contains a hidden division by zero.

**Refute.** "Same operation on both sides" is only safe when the operation can be undone. Dividing by an expression that might be $0$ cannot be undone, so the new equation can have fewer solutions than the old one.

**Repair.** Never divide by the unknown. Move everything to one side and factor instead.

**Worked Example 3: $x^2 = 5x$**

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $x^2 - 5x = 0$ | Subtract $5x$ from both sides (reversible) |
| 2 | $x(x-5) = 0$ | Factor out the common factor $x$ |
| 3 | $x = 0 \ \text{ or } \ x = 5$ | Zero product property |

Both roots survive. Factoring never divides by the unknown, so no root can slip away.

> [!question] Faded Example 1: $x^2 + x - 12 = 0$  
> Complete the blanks.
>
> 1. Zero is already alone. ✓
> 2. Find $p, q$ with $pq = $ ___ and $p + q = $ ___. Then write the factored form.
> 3. Write the two cases joined by "or".
> 4. Solve each case, then verify one root in the original equation.

> [!check]- Answer & Why  
> 2. $pq = -12$ and $p + q = 1$ give $p = 4$, $q = -3$. So $(x+4)(x-3) = 0$.  
> 3. $x + 4 = 0 \ \text{ or } \ x - 3 = 0$.  
> 4. $x = -4 \ \text{ or } \ x = 3$. Check $x = 3$: $9 + 3 - 12 = 0$ ✓.
>
> *Why:* the sum-product pattern turned a trinomial into a product, and the property turned the product into two one-step equations. Solution set: $\{-4, 3\}$.

> [!question] Faded Example 2: $2x^2 = 6x$  
> Do the steps yourself, in order: move terms, factor out the greatest common factor, split into cases, solve. Which factor gives *no* case, and why?

> [!check]- Answer & Why  
> $2x^2 - 6x = 0$, so $2x(x - 3) = 0$. The factors containing $x$ are $x$ and $x - 3$, so $x = 0 \ \text{ or } \ x = 3$. The constant factor $2$ gives no case: $2 = 0$ is never true. Dividing both sides by $2x$ at the start would have lost $x = 0$, just as in Misconception 2.

---

### Contrasting Cases

Look at the four solvable examples, then the two non-examples.

| Equation | Product with $0$ on one side? | Cases | Solution set |
| --- | --- | --- | --- |
| $(x-2)(x-3) = 0$ | ✓ | $x - 2 = 0$ or $x - 3 = 0$ | $\{2, 3\}$ |
| $x(x-5) = 0$ | ✓ (one factor is just $x$) | $x = 0$ or $x - 5 = 0$ | $\{0, 5\}$ |
| $2x(x-3)(x+1) = 0$ | ✓ (three factors with $x$, plus a constant) | $x = 0$ or $x - 3 = 0$ or $x + 1 = 0$ | $\{-1, 0, 3\}$ |
| $(x-3)(x-3) = 0$ | ✓ (both cases agree) | $x - 3 = 0$ or $x - 3 = 0$ | $\{3\}$ |
| **Non-example:** $(x-2)(x-3) = 6$ | ✗ (target is $6$) | None yet; first rearrange | $\{0, 5\}$, found only after moving $6$ across |
| **Non-example:** $(x-2) + (x-3) = 0$ | ✗ (a sum) | Cannot split | $\{2.5\}$, found by collecting $x$ |

**What stays the same:** every solvable row has $0$ on one side and a product on the other.

**What varies:**

- The number of cases equals the number of factors that contain $x$.
- A nonzero constant factor adds no case.
- Two cases can produce the same value, so the solution set can be smaller than the number of cases.

**Why the non-examples fail:** one has the wrong target, and the other has the wrong operation.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why $(x-2)(x-3) = 6$ cannot be split into "$x-2 = 6$ or $x-3 = 6$", but $(x-2)(x-3) = 0$ can be split into "$x-2 = 0$ or $x-3 = 0$". Use the reciprocal idea.

> [!check]- Answer & Why  
> If $ab = 0$ and $a \neq 0$, multiplying both sides by $\tfrac1a$ gives $b = \tfrac1a \cdot 0 = 0$, so $b$ is forced to be $0$. With $ab = 6$, the same step gives $b = \tfrac6a$. That depends on $a$ and does not force either number to be $6$. Only a right-hand side of $0$ stays the same after multiplying by $\tfrac1a$.

> [!question] 2. Discrimination  
> Which of these can be split into cases *immediately*, with no rearranging?  
> (a) $(x+1)(x-4) = 0$ (b) $(x+1)(x-4) = 4$ (c) $x(x+7) = 0$ (d) $(x+1) + (x-4) = 0$

> [!check]- Answer & Why  
> **(a) and (c).** Both are a product equal to $0$. (b) has target $4$, so it needs $0$ on one side first. (d) is a sum, so the property does not apply; it is solved by collecting $x$.

> [!question] 3. Novel transfer  
> Solve $x^2 + 2x = 15$ and $4x^2 = 9x$. For the second equation, say why dividing by $x$ would be a mistake.

> [!check]- Answer & Why  
> **First:** $x^2 + 2x - 15 = 0$, so $(x+5)(x-3) = 0$ and $x = -5 \ \text{ or } \ x = 3$. **Second:** $4x^2 - 9x = 0$, so $x(4x - 9) = 0$ and $x = 0 \ \text{ or } \ x = \tfrac94$. Dividing both sides by $x$ would lose $x = 0$, since the move is only reversible when $x \neq 0$.

> [!question] 4. Spiral link (implication and intercepts)  
> (i) Use the "if and only if" form of the property to state a true "if-then" sentence whose conclusion is $(x-2)(x-3) \neq 0$. (ii) Find where the graph of $y = x^2 - 4x - 12$ crosses the $x$-axis.

> [!check]- Answer & Why  
> (i) "If $x \neq 2$ and $x \neq 3$, then $(x-2)(x-3) \neq 0$." This is the contrapositive of "if $(x-2)(x-3) = 0$, then $x = 2$ or $x = 3$", so it is true exactly when the original is. (ii) The crossings are where $y = 0$: $(x-6)(x+2) = 0$, so $x = 6$ or $x = -2$. The points are $(6, 0)$ and $(-2, 0)$. Intercepts are solutions of "expression $= 0$".

---

### Retention Anchors

**Primitives**

- **Zero product property:** $ab = 0 \iff a = 0 \text{ or } b = 0$.
- **Solving by factoring:** move to $0$, factor, split into cases, solve each case, verify.
- **Cases joined by "or":** the solution set is every value that satisfies at least one case.

**Causal edges**

- Factoring makes the unknown appear in separate multiplied pieces, and the property turns the product into cases.
- Multiplying by $\tfrac1a$ keeps the right side at $0$, which is why only $0$ forces a factor.
- Graph intercepts are the solutions of "expression $= 0$".

**Refuted misconceptions**

- ✗ "Product $= 6$ means a factor is $6$": many pairs multiply to $6$. Rearrange to $0$ first.
- ✗ "Divide $x^2 = 5x$ by $x$": this is a hidden division by zero that loses $x = 0$. Factor instead.
- ✗ "Any factor can give a case": a nonzero constant factor gives none.
