## Exponent Laws from Counting Factors

### Advance Organizer

**Where this sits.** Chapter 6 opens the study of exponents and radicals. Every later move with powers depends on the four laws in this unit, including zero and negative exponents (next unit), roots, polynomials, and eventually derivatives of $x^n$ in calculus.

**Refresher (prerequisites).**

- **Powers and order of operations (ch00.it09):** $a^n$ means $n$ copies of $a$ multiplied together. An exponent applies only to the single thing immediately to its left. So $2\cdot 3^2 = 2\cdot 9$, and $-3^2 = -(3\cdot 3)$.
- **Expression trees (ch01.it02):** the *last operation* tells you what an expression *is*. $(xy)^3$ is a power of a **product**. $(x+y)^3$ is a power of a **sum**.

**Two words used throughout.**

- In $a^n$, the **base** is $a$, the thing being repeated.
- The **exponent** is $n$, the count of copies.

**Default for this unit.** Every exponent here is a positive whole number ($1, 2, 3, \dots$). Exponents like $0$ or $-2$ are not yet defined, and Unit 34 defines them.

**The problem this unit solves.** Writing out $x^{40}\cdot x^{25}$ factor by factor is slow and error-prone. Each law below is a shortcut for *counting* factors. You should be able to rebuild every law by writing factors out. That way you never need to memorize a law you can't justify, and you never apply one where its structure is missing.

---

> [!question] Entry Prediction  
> Without a calculator, write each expression as a **single power of 2**, then say in one sentence *why* you chose your exponent.  
> (a) $2^3 \cdot 2^4$ (b) $(2^3)^4$

> [!check]- Answer & Why  
> **(a) $2^7$.** Three 2's followed by four more 2's make one string of $3+4=7$ twos. The two groups simply join, so the counts **add**.  
> **(b) $2^{12}$.** $(2^3)^4$ means four copies of the block $2\cdot2\cdot2$. That is 4 groups of 3 factors, so $4\times 3 = 12$ factors. Repeated *groups* of factors **multiply** the counts.  
> If you wrote $2^{12}$ for (a), you multiplied when the groups were only joined end to end. This unit is built to repair exactly that confusion.

---

### Concrete-to-Abstract Model

#### Stage 1: Concrete (write every factor)

| Expression | Written out | Count of $x$'s | Single power |
| --- | --- | --- | --- |
| $x^2\cdot x^3$ | $(x\,x)(x\,x\,x)$ | $2+3$ | $x^5$ |
| $\dfrac{x^5}{x^2}$ | $\dfrac{x\,x\,x\,x\,x}{x\,x}$ | $5-2$ | $x^3$ |
| $(x^2)^3$ | $(x\,x)(x\,x)(x\,x)$ | $3\times 2$ | $x^6$ |
| $(xy)^3$ | $(xy)(xy)(xy) = (x\,x\,x)(y\,y\,y)$ | 3 each | $x^3y^3$ |

**Why the quotient row works.** The quotient row is a fraction (ch00.it05). Each matching pair $\dfrac{x}{x}$ equals $1$, which is legal **only if $x \neq 0$**. Removing a factor of $1$ is "reducing by a common factor," so the two cancelled pairs leave $x^3$.

**Why the product row works.** In the last row, the commutative and associative properties let us regroup the six factors so the $x$'s sit together and the $y$'s sit together.

#### Stage 2: Representational (factor strips)

Picture each power as a strip of boxes, one box per factor:

- **Product of same base:** two strips are laid **end to end**, so the lengths **add**.
- **Quotient:** a shorter strip is **matched against** a longer one and the matches are removed, so the lengths **subtract**.
- **Power of a power:** one strip is **stacked** $n$ times into a rectangle, so the area is length × copies, and the counts **multiply**.
- **Power of a product:** each box holds a pair $(x,y)$. Unpacking the pairs gives one strip of $x$'s and one strip of $y$'s, each with the original length.

The diagram below is the decision you make *before* using any law. It reads the structure of the expression first, then picks the law that structure allows.

```mermaid
flowchart TD
    A["Look at the expression's structure (last operation)"] --> B{"Product of powers<br/>with the SAME base?<br/>a^m · a^n"}
    B -- yes --> B1["Product law: exponents ADD<br/>a^(m+n)"]
    A --> C{"Quotient of powers<br/>with the SAME base?<br/>a^m / a^n, a ≠ 0"}
    C -- "yes, m > n" --> C1["Quotient law: exponents SUBTRACT<br/>a^(m−n)"]
    C -- "m ≤ n" --> C2["Count leftover factors by hand<br/>(m = n case: Unit 34)"]
    A --> D{"A power raised to a power?<br/>(a^m)^n"}
    D -- yes --> D1["Power of a power: exponents MULTIPLY<br/>a^(mn)"]
    A --> E{"Power of a PRODUCT or QUOTIENT?<br/>(ab)^n or (a/b)^n, b ≠ 0"}
    E -- yes --> E1["Exponent goes to EACH factor<br/>a^n b^n or a^n / b^n"]
    A --> F{"Power of a SUM or DIFFERENCE?<br/>(a + b)^n"}
    F -- yes --> F1["NO shortcut law.<br/>Simplify inside first, or multiply out."]
    A --> G{"Product of DIFFERENT bases?<br/>2^3 · 3^2"}
    G -- yes --> G1["Exponents do NOT combine.<br/>Evaluate, or rewrite bases first."]
```

#### Stage 3: Abstract (the four laws)

For any number $a$ and $b$ and positive whole numbers $m, n$:

$$
\textbf{Product law:}\quad a^m \cdot a^n = a^{m+n}
$$

$$
\textbf{Quotient law:}\quad \frac{a^m}{a^n} = a^{m-n}\qquad (a\neq 0,\ m>n)
$$

$$
\textbf{Power of a power:}\quad (a^m)^n = a^{mn}
$$

$$
\textbf{Power of a product / quotient:}\quad (ab)^n = a^n b^n,\qquad \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}\ (b\neq 0)
$$

**The invariant.** Each law is a statement about **counting factors of the same base**. The exponent arithmetic matches the way the strips combine:

| How the strips combine | Exponent arithmetic |
| --- | --- |
| joined | add |
| cancelled | subtract |
| stacked | multiply |
| unpacked | each factor gets the exponent |

**Where the power-of-a-quotient law comes from.** It is a fraction of a fraction (ch00.it05):

$$
\left(\tfrac{a}{b}\right)^3 = \tfrac{a}{b}\cdot\tfrac{a}{b}\cdot\tfrac{a}{b} = \tfrac{a\cdot a\cdot a}{b\cdot b\cdot b}
$$

This step uses the rule that fractions multiply numerator times numerator and denominator times denominator.

**Boundary of the quotient law.** If the bottom has *more* factors, the leftovers stay in the denominator. For example, $\dfrac{a^3}{a^5} = \dfrac{1}{a^2}$. If the counts are *equal*, everything cancels to $1$. Which exponent symbol, if any, should name those two results is exactly the question Unit 34 answers. Until then, we use the law only when $m>n$.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example (every line has a reason)

Simplify $\dfrac{(2x^3y)^2\cdot x^4}{4x^5}$, assuming $x \neq 0$.

| Line | Expression | Reason |
| --- | --- | --- |
| 1 | $(2x^3y)^2 = 2^2\,(x^3)^2\,y^2$ | Power of a product. The inside is a product of the three factors $2$, $x^3$, and $y$, so each one gets the exponent 2. |
| 2 | $= 4\,x^{6}\,y^2$ | $2^2 = 4$. Power of a power: 2 copies of 3 factors give $3\cdot 2 = 6$ factors. |
| 3 | $4x^6y^2\cdot x^4 = 4x^{10}y^2$ | Product law. Same base $x$: 6 factors joined to 4 factors give 10 factors. |
| 4 | $\dfrac{4x^{10}y^2}{4x^5} = \dfrac{4}{4}\cdot\dfrac{x^{10}}{x^5}\cdot y^2$ | Rewrite as a product of fractions (ch00.it05). |
| 5 | $= 1\cdot x^{5}\cdot y^2 = x^5y^2$ | $\tfrac44=1$. Quotient law: $10>5$ and $x\neq 0$, so the exponent is $10-5=5$. |

**Verification by substitution.** Try $x=1,\ y=2$.

- Original: $\dfrac{(2\cdot1\cdot2)^2\cdot 1}{4\cdot 1} = \dfrac{16}{4} = 4$.
- Result: $1^5\cdot 2^2 = 4$. ✓

**About the check.** A single check like this one cannot *prove* the simplification, because checking one case never proves a "for all" claim (ch02.it01). It can catch errors, though. The proof is the chain of reasons in the table.

#### Faded Example (you finish the last steps)

Simplify $\dfrac{(3a^2b^3)^3}{9a^4b}$, assuming $a, b \neq 0$.

- **Line 1:** $(3a^2b^3)^3 = 3^3\,(a^2)^3\,(b^3)^3$. *Reason: power of a product.*
- **Line 2:** $= 27\,a^6\,b^9$. *Reason: $3^3=27$, then power of a power ($2\cdot3$ and $3\cdot3$).*

> [!question] Faded Step  
> Finish the simplification of $\dfrac{27a^6b^9}{9a^4b}$. Give a reason for each line. Then explain why the lone $b$ in the denominator counts as $b^1$.

> [!check]- Answer & Why  
> Split the expression into a product of fractions:
>
> $$
> \dfrac{27}{9}\cdot\dfrac{a^6}{a^4}\cdot\dfrac{b^9}{b} = 3\,a^2\,b^8
> $$
>
> - $\tfrac{27}{9} = 3$ by ordinary division.
> - $\dfrac{a^6}{a^4} = a^{6-4} = a^2$ by the quotient law. This is allowed because $6>4$ and $a\neq 0$.
> - $\dfrac{b^9}{b} = b^{9-1} = b^8$, also by the quotient law.
>
> **Why $b = b^1$:** a lone $b$ is a strip with one box, meaning one factor of $b$. Cancelling one $b$ from nine leaves eight. If you wrote $b^9$, you forgot that the single $b$ is a factor too.

#### Misconception Repair 1: "$a^m\cdot a^n = a^{mn}$"

**Counterexample.** $2^2\cdot 2^3 = 4\cdot 8 = 32 = 2^5$. The claimed law predicts $2^{6} = 64$. Since $32 \neq 64$, the claim "for all $a, m, n$" is **false**. One counterexample is enough to refute a "for all" statement (ch02.it01).

**Causal diagnosis.** Write out the factors. $2^2\cdot 2^3$ is $(2\cdot2)(2\cdot2\cdot2)$: two strips laid **end to end**, so the counts add. Multiplying the exponents describes **stacking**, which is $(2^2)^3$. The error comes from merging the product law with the power-of-a-power law.

**Self-test.** Ask yourself: "Is a block being *copied* (multiply), or are two strips being *joined* (add)?"

#### Misconception Repair 2: "$(a+b)^n = a^n + b^n$"

**Counterexample.** Take $a=2$, $b=3$, $n=2$.

- Left side: $(2+3)^2 = 5^2 = 25$.
- Right side: $2^2 + 3^2 = 4 + 9 = 13$.
- Since $25 \neq 13$, the claim is false.

**Causal diagnosis via structure.** Inside $(a+b)$, the last operation is **addition**. The power-of-a-product law needs the inside to be a **product**, because the law works by *regrouping factors*. Commutativity and associativity allow that regrouping. No property lets you split *copies of a sum* into separate powers.

**Area picture.** Draw a $5\times 5$ square and split each side into $2+3$. Distribution as area gives four rectangles:

$$
2\cdot2,\quad 2\cdot3,\quad 3\cdot2,\quad 3\cdot3 \quad\Rightarrow\quad 4+6+6+9=25
$$

The shortcut $a^2+b^2$ keeps only the two corner squares. It silently drops the two $2\cdot 3$ rectangles.

**A trap.** The false rule happens to work when $a=0$ or $b=0$. For example, $(0+3)^2 = 0^2+3^2$. That makes $(a+b)^2 = a^2+b^2$ a **conditional equation** (true for some values), not an **identity** (true for all values). A few lucky checks can never establish an identity.

---

### Exit Check (Production & Transfer)

> [!question] Production: Explain the cause  
> A classmate says: "In $x^3\cdot x^4$ you add the exponents, but in $(x^3)^4$ you multiply them. That seems arbitrary."  
> Using factor counting, explain in 2–3 sentences why the two operations *must* differ.

> [!check]- Answer & Why  
> $x^3\cdot x^4$ is a string of 3 $x$'s **joined** to a string of 4 $x$'s, so it contains $3+4=7$ factors.  
> $(x^3)^4$ is the block $x\,x\,x$ **copied** 4 times, so it contains 4 groups of 3, which is $4\times3=12$ factors.  
> The operations differ because the structures differ: joining two groups calls for addition, while repeating one group calls for multiplication. The exponent arithmetic just records how the factors were assembled.

> [!question] Transfer A: Rewrite the bases first  
> Write $8^4\cdot 2^5$ as a single power of 2. Justify each step. Then explain why you could **not** combine $8^4\cdot 2^5$ directly into $16^9$ or $2^9$.

> [!check]- Answer & Why
>
> - $8 = 2^3$ by prime factorization.
> - So $8^4 = (2^3)^4 = 2^{12}$ by power of a power: 4 copies of 3 factors.
> - Then $2^{12}\cdot 2^5 = 2^{17}$ by the product law with the same base.
>
> **Why not combine directly?** The product law requires the **same base**. $8^4\cdot 2^5$ has bases 8 and 2, so the exponents cannot be added until both are written as powers of 2.
>
> - $16^9$ wrongly multiplies the bases *and* adds the exponents.
> - $2^9$ wrongly treats the 8's as if they were single 2's.
>
> Writing out the factors exposes both errors: each 8 contributes three 2's, not one.

> [!question] Transfer B: True for all, or not?  
> For each statement, decide whether it is true for all allowed values. If it is true, give the reason. If it is false, give a counterexample.  
> (a) $\dfrac{6^5}{2^5} = 3^5$ (b) $(x-1)^2 = x^2 - 1$ (c) $-2^4 = (-2)^4$

> [!check]- Answer & Why  
> **(a) True.**
>
> $$
> \dfrac{6^5}{2^5} = \left(\dfrac{6}{2}\right)^5 = 3^5
> $$
>
> This uses the power-of-a-quotient law read right to left. Both powers have the **same exponent**, so the quotient of the bases can be taken first. The quotient law does *not* apply here, because the bases differ.
>
> **(b) False.** Try $x=3$: $(3-1)^2 = 4$, but $3^2 - 1 = 8$. The inside of the parentheses is a **difference**, which is not a product, so no exponent law distributes over it.
>
> **(c) False.**
>
> - $-2^4 = -(2\cdot2\cdot2\cdot2) = -16$, because the exponent binds only to the 2 (ch00.it09).
> - $(-2)^4 = 16$, because four negative factors give a positive product.
>
> The base is different in the two expressions, so the values differ.

---

### Retention Anchors

**Core primitives**

- $a^n$ means $n$ factors of the base $a$, where $n$ is a positive whole number.
- Every law is a *count* of factors of one base.

**Causal edges (structure → arithmetic)**

| Structure | What happens to factors | Exponent arithmetic | Law |
| --- | --- | --- | --- |
| $a^m\cdot a^n$ | strips joined | add | $a^{m+n}$ |
| $a^m / a^n$ | matched pairs cancel to 1 | subtract | $a^{m-n}$ |
| $(a^m)^n$ | block copied $n$ times | multiply | $a^{mn}$ |
| $(ab)^n,\ (a/b)^n$ | pairs unpacked and regrouped | each factor gets $n$ | $a^nb^n,\ a^n/b^n$ |

**Boundary conditions (where the laws stop)**

- **Product and quotient laws need the same base.** For different bases, rewrite them first (e.g., $8 = 2^3$) or evaluate.
- **The quotient law needs $a\neq0$**, which hides a division by zero otherwise. In this unit it also needs $m>n$. The case $m = n$ waits for Unit 34.
- **Power of a quotient needs $b\neq 0$.**
- **No law distributes an exponent over $+$ or $-$.** $(a+b)^n \neq a^n+b^n$ in general, and the dropped cross rectangles in the area picture are the reason.
- **An exponent binds only to its immediate base.** $-3^2 \neq (-3)^2$ and $2\cdot3^2 \neq (2\cdot3)^2$.
- **When unsure, write out the factors.** If writing them out does not support a law, the law does not apply.
