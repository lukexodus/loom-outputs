## Chapter 7 Synthesis: Polynomials and Factoring

### Cross-Unit Mental Model Map

Read the map from top to bottom. Arrows mean "makes this possible" or "can be undone by." Factoring is the reverse of multiplying, and the zero product property turns a factored expression into answers.

```mermaid
flowchart TD
    A["Polynomial anatomy: terms, degree, like terms"] --> B["Add and subtract: merge like terms, flip every sign when subtracting"]
    A --> C["Multiply: every term meets every term"]
    C --> D["Patterns: square of a binomial, difference of squares"]
    C -. "reverse" .-> E["Factor: GCF first, then grouping"]
    D -. "reverse" .-> F["Factor trinomials: sum-product pair, ac method, square patterns"]
    E --> F
    F --> G["Zero product property: move to 0, factor, split into cases"]
    G --> H["Solutions and graph intercepts"]
    A --> I["Factor theorem: p of r equals 0 means x minus r is a factor"]
    I --> J["Divide to get the quotient"]
    J --> F
    F --> K["Check: expand the answer or substitute test values"]
    C --> K
    B --> K
```

**How to use the map:** Every path ends at "check." Expanding or substituting is how you prove any step in this chapter, so build that habit early.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode to avoid |
| --- | --- | --- | --- |
| **Expanding** vs **Factoring** | You are given a product and want a sum of terms | You are given a sum and want a product | Mixing directions. Factoring must end as a *product*, and expanding it must return the original. |
| $(a+b)^2$ vs $(a-b)(a+b)$ | The same bracket is repeated: $a^2 \pm 2ab + b^2$ | The brackets have the same pieces with opposite signs: $a^2-b^2$ | Writing $(a+b)^2 = a^2+b^2$ loses the $2ab$ term. |
| **GCF** vs **grouping** | One shared factor divides every term | Four terms, with shared factors in pairs | Skipping the GCF, or taking out a whole term and leaving $0$ instead of $1$. |
| **Sum-product pair** vs **ac method** | $x^2+bx+c$ (leading coefficient 1) | $ax^2+bx+c$ with $a\neq 1$ | Using the sum-product shortcut when $a\neq 1$, or declaring "does not factor" before checking negative pairs. |
| $x^2+9$ vs $x^2-9$ | $x^2-9=(x-3)(x+3)$ (square *minus* square) | $x^2+9$ does not factor with these tools | Writing $x^2+9=(x+3)^2$. That gives $x^2+6x+9$. |
| **Zero product** vs "product $=6$" | The product equals **0**: each factor can be a case | The product equals a nonzero number: rearrange to $0$ first | Saying "a factor must be $6$." Many pairs multiply to $6$. |
| **Factoring** vs **dividing both sides by $x$** | You want every solution | Never for an equation like $x^2=5x$ | Dividing by $x$ hides a division by zero and loses $x=0$. |
| **Substitution** (remainder theorem) vs **long division** | You only need to know the remainder or whether $x-r$ is a factor | You need the quotient | Treating $p(r)$ as the quotient. Substitution only gives the remainder. |
| **Adding** vs **multiplying** exponents | Adding like terms: $x^2+x^2=2x^2$ | Multiplying: $x^2\cdot x^2=x^4$ | Adding terms and changing the exponent. |

### Interleaved Practice Set

> [!question] **Problem 1: Solve and be careful**  
> Solve $x^3 - 4x = 0$. A classmate starts by dividing both sides by $x$. Explain what goes wrong with that move, then solve it a safer way.

> [!check]- Answer & Why  
> **Answer:** $x = 0$, $x = 2$, or $x = -2$.
>
> **Steps:**
>
> 1. The right side is already $0$. Take out the GCF: $x^3-4x = x(x^2-4)$.
> 2. $x^2-4$ is a square minus a square, so it is $(x-2)(x+2)$. The full product is $x(x-2)(x+2)=0$.
> 3. Zero product property: $x=0$ or $x-2=0$ or $x+2=0$.
>
> **Why:** Dividing by $x$ secretly divides by zero when $x=0$, so the solution $x=0$ disappears. Factoring keeps every case. **Check:** expanding $x(x^2-4)$ gives $x^3-4x$ ✓. Substituting $x=2$ gives $8-8=0$ ✓.

> [!question] **Problem 2: Subtract, factor, solve**  
> Let $A = 5x^2 + 3x - 4$ and $B = 2x^2 - 3x + 20$.  
> (a) Find $A - B$ and state its degree.  
> (b) Factor $A-B$ completely.  
> (c) Solve $A - B = 0$.  
> (d) Check part (a) by substituting $x=1$.

> [!check]- Answer & Why  
> **(a)** Subtracting means adding the opposite, so *every* term of $B$ flips sign:  
> $5x^2+3x-4-2x^2+3x-20 = 3x^2+6x-24$. The degree is $2$, because the leading term $3x^2$ did not cancel.
>
> **(b)** GCF first: $3(x^2+2x-8)$. Now find a pair with product $-8$ and sum $2$. That pair is $4$ and $-2$. So the result is $3(x+4)(x-2)$.
>
> **(c)** $3(x+4)(x-2)=0$. The constant $3$ is never zero, so it gives no case. Then $x=-4$ or $x=2$.
>
> **(d)** $A(1)=5+3-4=4$ and $B(1)=2-3+20=19$, so $A-B=-15$. Also $3(1)+6(1)-24=-15$ ✓, and $3(5)(-1)=-15$ ✓.
>
> **Why:** The sign flip in subtraction is the step most often missed. Dropping the common factor $3$ would also change the answer.

> [!question] **Problem 3: Use a root to break a cubic**  
> Let $p(x)=x^3-2x^2-5x+6$.  
> (a) Find the remainder when $p(x)$ is divided by $x-2$. Is $x-2$ a factor?  
> (b) Show that $x-1$ is a factor, then factor $p(x)$ completely.  
> (c) Solve $p(x)=0$.

> [!check]- Answer & Why  
> **(a)** The remainder theorem says to substitute the number that makes $x-2$ zero, which is $2$. So $p(2)=8-8-10+6=-4$. The remainder is $-4$, not $0$, so $x-2$ is **not** a factor.
>
> **(b)** $p(1)=1-2-5+6=0$, so by the factor theorem $x-1$ is a factor. Dividing gives the quotient $x^2-x-6$. Check by expanding: $(x-1)(x^2-x-6)=x^3-x^2-6x-x^2+x+6=x^3-2x^2-5x+6$ ✓. Now factor the quotient with the sum-product pair (product $-6$, sum $-1$, so $-3$ and $2$): $x^2-x-6=(x-3)(x+2)$. Therefore $p(x)=(x-1)(x-3)(x+2)$.
>
> **(c)** Zero product property: $x=1$, $x=3$, or $x=-2$.
>
> **Why:** Substitution tells you *whether* a divisor works. Division gives the quotient. Only after the expression is a full product can you use the zero product property.

> [!question] **Problem 4: Spot the error, then repair it**  
> A student writes $(x+5)^2 - 25 = x^2$ because "the $25$s cancel."  
> (a) Use $x=1$ to show this is wrong.  
> (b) Expand and simplify correctly, then factor the result.  
> (c) Solve $(x+5)^2-25=0$.

> [!check]- Answer & Why  
> **(a)** At $x=1$ the left side is $6^2-25=11$, but $x^2=1$. These differ, so the claim is false. A single mismatch is enough to disprove it.
>
> **(b)** The student lost the middle term. The correct expansion is $(x+5)^2=x^2+10x+25$. So $(x+5)^2-25=x^2+10x$, which factors as $x(x+10)$.
>
> **(c)** $x(x+10)=0$ gives $x=0$ or $x=-10$.
>
> **Why:** $(a+b)^2 \neq a^2+b^2$ because the $2ab$ term is dropped. As a cross-check, $(x+5)^2-5^2$ is a difference of squares, which gives $(x+5-5)(x+5+5)=x(x+10)$. Two different routes agree. Note that one matching value can never *prove* two expressions equal, but one mismatch *does* prove them different.

### Novel Transfer Challenge

> [!question] **The storage box**  
> A designer says a box has volume $V(x)=x^3-7x+6$ cubic units, where $x$ is a length in metres. Each side length is a simple expression of the form $x$ plus or minus a number.  
> (a) The formula skips the $x^2$ term. Find a value $r$ that makes $V(r)=0$, then divide to find the quotient. (Try small whole numbers like $1$.)  
> (b) Factor $V(x)$ completely to find the three side lengths.  
> (c) For which values of $x$ is the volume zero?  
> (d) Side lengths must be positive. For which $x$ does the factored form describe a real box? Check your formula with $x=4$.

> [!check]- Answer & Why  
> **(a)** $V(1)=1-7+6=0$, so $x-1$ is a factor. Write the missing power with a zero placeholder: $x^3+0x^2-7x+6$. Dividing by $x-1$:
>
> - $x^3 \div x = x^2$. Subtract $x^3-x^2$, leaving $x^2-7x$.
> - $x^2 \div x = x$. Subtract $x^2-x$, leaving $-6x+6$.
> - $-6x \div x = -6$. Subtract $-6x+6$, leaving $0$.
>
> The quotient is $x^2+x-6$, and the remainder $0$ confirms the factor.
>
> **(b)** Factor the quotient: product $-6$, sum $1$ gives $3$ and $-2$. So $x^2+x-6=(x+3)(x-2)$ and $V(x)=(x-1)(x-2)(x+3)$. The side lengths are $x-1$, $x-2$ and $x+3$.
>
> **(c)** Zero product property: $V(x)=0$ when $x=1$, $x=2$, or $x=-3$.
>
> **(d)** All three sides are positive only when $x-2>0$, that is $x>2$. This also makes $x-1$ and $x+3$ positive. The zeros $x=1$ and $x=2$ are collapsed boxes, and $x=-3$ is outside the real situation. **Check at $x=4$:** the sides are $3$, $2$ and $7$, so the volume is $42$. The formula gives $64-28+6=42$ ✓.
>
> **Why:** This task uses most of the chapter. The zero placeholder keeps the columns lined up from anatomy and addition. The factor theorem finds the first factor. Division gives the quotient, trinomial factoring finishes the job, and the zero product property turns the product into answers. Substitution is the final proof. The algebra alone does not tell you which solutions make sense as a physical box, so always read the answers back in the context of the problem.
