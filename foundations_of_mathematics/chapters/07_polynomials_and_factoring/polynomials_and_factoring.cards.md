---
deck: Learning::foundations_of_mathematics
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Polynomial Anatomy] Why can $3x^2$ and $5x$ never be merged into a single term?
A: They have different numbers of $x$ factors, so they are different kinds of items, like squares and lengths.
Extra: Merging only adds coefficients when the variable part is identical.

---

Q: [Ch7 / Polynomial Anatomy] Why does subtracting a polynomial flip the sign of every term inside it, not just the first?
A: Subtraction means adding the opposite, and the opposite must cancel the whole polynomial, so each term changes sign.
Extra: Flipping only the first term cancels only part of what you meant to remove.

---

Q: [Ch7 / Polynomial Anatomy] Contrast $x^2 + x^2$ with $x^2 \cdot x^2$. What does each give, and why?
A: $x^2 + x^2 = 2x^2$ and $x^2 \cdot x^2 = x^4$.
Extra: Adding counts how many copies you have, so the exponent stays. Multiplying stacks $x$ factors, so exponents add.

---

Q: [Ch7 / Polynomial Anatomy] What is the degree of $(x^3 + 2x) - (x^3 - 5)$, and why can't you read it from the original expression?
A: The result is $2x + 5$, so the degree is $1$.
Extra: Leading terms can cancel, so find the degree only after combining.

---

Q: [Ch7 / Polynomial Anatomy] Simplify $(3x^2 + 2x - 1) - (x^2 - 4x + 3)$ and check it with $x = 1$.
A: $2x^2 + 6x - 4$. At $x=1$ the original gives $4 - 0 = 4$ and the result gives $4$, so they match.
Extra: A substitution mismatch exposes a sign slip that rereading the work tends to hide.

---

Q: [Ch7 / Multiplying Polynomials] Why is $(a+b)^2 \ne a^2 + b^2$?
A: Expanding gives $a^2 + ab + ba + b^2$, and the two cross products combine into the missing $2ab$.
Extra: Squaring a sum means multiplying the whole sum by itself, so every term meets every term.

---

Q: [Ch7 / Multiplying Polynomials] Why do the middle terms vanish in $(a-b)(a+b)$?
A: The cross products are $+ab$ and $-ab$, which are opposites, so they cancel and leave $a^2 - b^2$.
Extra: This needs the same two pieces with opposite signs. $(a-b)(a+c)$ has no such cancellation.

---

Q: [Ch7 / Multiplying Polynomials] Expand $(2x - 3)^2$.
A: $4x^2 - 12x + 9$
Extra: Square the whole first term, $(2x)^2 = 4x^2$. The last term is $+9$ because $(-3)^2$ is positive.

---

Q: [Ch7 / Multiplying Polynomials] How many products arise in $(x+1)(x^2+x+1)$, and why does FOIL fail here?
A: There are $2 \times 3 = 6$ products, but FOIL names only 4 pairings.
Extra: The real rule is that every term of one factor meets every term of the other.

---

Q: [Ch7 / Multiplying Polynomials] Without fully expanding, what is the leading term of $(3x^2 + 1)(2x^3 - x)$, and why?
A: $6x^5$
Extra: The highest power in the product can only come from the leading term of each factor. Coefficients multiply and exponents add.

---

Q: [Ch7 / Multiplying Polynomials] Why does a student's wrong expansion $(x+1)^2 = x^2 + 1$ pass a check at $x = 0$ but fail at $x = 1$?
A: At $x = 0$ both sides equal $1$, by coincidence. At $x = 1$ the true value is $4$ and the wrong one is $2$.
Extra: One matching value can be a coincidence, so test two different values.

---

Q: [Ch7 / Factoring: Common Factors and Grouping] Why take out the GCF before trying any other factoring method?
A: It shrinks the remaining expression and often reveals a pattern that was hidden behind the shared factor.
Extra: Factoring later without it can leave a final answer that is not fully factored.

---

Q: [Ch7 / Factoring: Common Factors and Grouping] Factor $x^3 + x^2 + x$. What goes in the bracket for the last term?
A: $x(x^2 + x + 1)$. The last term leaves $1$.
Extra: Pulling out a whole term leaves $1$, not $0$ and not a blank. Expanding should return all three original terms.

---

Q: [Ch7 / Factoring: Common Factors and Grouping] Factor $x^3 + 2x^2 + 3x + 6$ and say why grouping works.
A: $x^2(x+2) + 3(x+2) = (x+2)(x^2+3)$. The repeated bracket $(x+2)$ is itself a common factor.
Extra: Treat a repeated bracket as a single object and pull it out.

---

Q: [Ch7 / Factoring: Common Factors and Grouping] Factor $x(x-3) + 2(3-x)$. What move makes the brackets match?
A: Rewrite $3 - x$ as $-(x-3)$, giving $(x-3)(x-2)$.
Extra: Opposite brackets differ by a sign, so factoring out $-1$ from one of them aligns them.

---

Q: [Ch7 / Factoring: Common Factors and Grouping] Why can't you pull a $2$ out of $2x^2 + 4x + 3$?
A: A common factor must divide every term, and $2$ does not divide $3$.
Extra: Most of the terms sharing a factor is not enough. Check each one.

---

Q: [Ch7 / Factoring Quadratic Trinomials] Why does factoring $x^2 + bx + c$ reduce to finding a pair with product $c$ and sum $b$?
A: Expanding $(x+m)(x+n)$ gives $x^2 + (m+n)x + mn$, so the middle coefficient is the sum and the constant is the product.
Extra: Factoring runs this expansion backwards.

---

Q: [Ch7 / Factoring Quadratic Trinomials] Factor $x^2 - 5x - 14$.
A: $(x-7)(x+2)$
Extra: The pair has product $-14$ and sum $-5$. The negative product means the signs differ, and the larger number takes the sign of the sum.

---

Q: [Ch7 / Factoring Quadratic Trinomials] Factor $x^2 - 7x + 12$. Why must both numbers be negative?
A: $(x-3)(x-4)$. The product $+12$ means the numbers share a sign, and the sum $-7$ makes that sign negative.
Extra: Skipping negative pairs is the main reason people wrongly say "does not factor".

---

Q: [Ch7 / Factoring Quadratic Trinomials] Factor $6x^2 + 5x - 6$ using the ac method.
A: $ac = -36$, and the pair summing to $5$ is $9$ and $-4$. Then $6x^2 + 9x - 4x - 6 = (2x+3)(3x-2)$.
Extra: Split the middle term with the pair, then group. The grouping works because both pairs leave the same bracket.

---

Q: [Ch7 / Factoring Quadratic Trinomials] Contrast $x^2 + 9$ with $x^2 + 6x + 9$. Which is $(x+3)^2$, and what test decides it?
A: Only $x^2 + 6x + 9$. A perfect square needs a middle term of $\pm 2AB$, here $2 \cdot x \cdot 3 = 6x$.
Extra: $(x+3)^2$ expands to $x^2 + 6x + 9$. $x^2 + 9$ has no middle term, and no integer pair has product $9$ and sum $0$.

---

Q: [Ch7 / Factoring Quadratic Trinomials] Factor $2x^2 + 10x + 12$ completely. Why keep the $2$ in the answer?
A: $2(x+2)(x+3)$
Extra: The $2$ is a factor of the original, so dropping it changes the value. Expanding the answer should return every original term.

---

Q: [Ch7 / Zero Product Property] Why must you move everything to one side so it equals $0$ before splitting into cases?
A: Only $0$ forces a factor to be $0$. A product like $6$ can come from many different pairs.
Extra: $(x-2)(x-3) = 6$ does not mean $x-2 = 6$ or $x-3 = 6$.

---

Q: [Ch7 / Zero Product Property] Why is dividing $x^2 = 5x$ by $x$ a mistake, and what is the correct solution?
A: It silently divides by $0$ when $x = 0$ and loses that root. Instead write $x(x-5) = 0$, giving $x = 0$ or $x = 5$.
Extra: Factor out the common term rather than cancelling it.

---

Q: [Ch7 / Zero Product Property] Solve $3(x-1)(x+4) = 0$. Why does the $3$ add no case?
A: $x = 1$ or $x = -4$. The $3$ is never $0$, so it can't make the product $0$.
Extra: Only factors that can equal $0$ give cases, so a nonzero constant factor gives none.

---

Q: [Ch7 / Zero Product Property] Solve $2x^2 = 7x + 4$.
A: $2x^2 - 7x - 4 = (x-4)(2x+1) = 0$, so $x = 4$ or $x = -\tfrac12$.
Extra: Rearrange to $0$, factor with the ac method, then solve each factor. Check $x=4$: $32 = 28 + 4$.

---

Q: [Ch7 / Zero Product Property] How do you find the $x$-intercepts of $y = x^2 - x - 6$, and why does that work?
A: Set $y = 0$ and factor: $(x-3)(x+2) = 0$, so the intercepts are $x = 3$ and $x = -2$.
Extra: A point on the $x$-axis has $y = 0$, so intercepts are the solutions of "expression $= 0$".

---

Q: [Ch7 / Polynomial Division and Factor Theorem] Why does substituting $x = r$ into $p(x)$ give the remainder on division by $x - r$?
A: In $p(x) = (x-r)q(x) + R$, putting in $x = r$ makes $(x-r)$ zero, so the quotient term vanishes and $p(r) = R$.
Extra: This is why the factor theorem follows: $R = 0$ exactly when $x - r$ divides $p$.

---

Q: [Ch7 / Polynomial Division and Factor Theorem] What is the remainder when $x^3 - 2x + 5$ is divided by $x + 1$?
A: $6$
Extra: Write $x + 1$ as $x - (-1)$, so $r = -1$. Then $p(-1) = -1 + 2 + 5 = 6$.

---

Q: [Ch7 / Polynomial Division and Factor Theorem] Solve $x^3 - 4x^2 + x + 6 = 0$ by starting with the factor theorem.
A: $p(2) = 0$, so $(x-2)$ is a factor. Dividing gives $(x-2)(x^2 - 2x - 3) = (x-2)(x-3)(x+1)$, so $x = 2, 3, -1$.
Extra: Find one root, divide to reduce the degree, factor the quadratic quotient, then apply the zero product property.

---

Q: [Ch7 / Polynomial Division and Factor Theorem] You test $p(r)$ and get $0$. Does that give you the quotient too? Contrast what substitution and division each provide.
A: No. Substitution gives only the remainder, which here shows $x - r$ is a factor. You still divide to get the quotient.
Extra: The quotient is what you factor further, so substitution finds a root and division finds what is left.

---

Q: [Ch7 / Polynomial Division and Factor Theorem] Divide $x^3 - 7x + 6$ by $x - 1$. What must you write before dividing?
A: Insert $0x^2$ to get $x^3 + 0x^2 - 7x + 6$. The quotient is $x^2 + x - 6$.
Extra: A missing power has coefficient $0$, and leaving the column out misaligns every later step. Check: $(x-1)(x^2+x-6) = x^3 - 7x + 6$.

---

Q: [Ch7 / Polynomial Division and Factor Theorem] When does the shortcut $R = p(r)$ fail, and what changes?
A: It fails when the divisor is not of the form $x - r$, for example a quadratic. The remainder can then still contain $x$.
Extra: Substitution works because a degree-1 divisor leaves a constant remainder.
