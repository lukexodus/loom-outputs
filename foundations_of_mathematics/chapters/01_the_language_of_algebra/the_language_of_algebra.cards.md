---
deck: Learning::foundations_of_mathematics
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Variables and Substitution] Why do you put the substituted value in parentheses, e.g. $x^2$ with $x=-3$?
A: The parentheses make the value act as one quantity, so signs and powers apply to all of it.
Extra: $(-3)^2 = 9$, but writing $-3^2$ would give $-9$, which is a different expression.

---

Q: [Ch1 / Variables and Substitution] Evaluate $x^2 - 2x$ when $x = -3$.
A: $(-3)^2 - 2(-3) = 9 + 6 = 15$.
Extra: A letter obeys number rules, so sign rules and order of operations apply unchanged after substitution.

---

Q: [Ch1 / Variables and Substitution] Expression vs. equation: what is the key difference?
A: An expression names a number once its letters are filled in. An equation joins two expressions with $=$ and is a claim that may hold or fail.
Extra: $x + 2$ can be evaluated, but $x + 2 = 5$ is true only for some values of $x$.

---

Q: [Ch1 / Variables and Substitution] A student reads $3a$ as "three apples." What is wrong with this reading?
A: A letter is a number, not a label for an object. $3a$ means $3 \cdot a$.
Extra: Because $a$ is a number, ordinary arithmetic rules apply to $3a$.

---

Q: [Ch1 / Variables and Substitution] Must $x$ and $y$ stand for different numbers?
A: No. They may be equal. Only copies of the same letter within one evaluation are forced to agree.
Extra: With $x = y = 4$, the expression $x + y$ is $8$. Both letters being $4$ is allowed.

---

Q: [Ch1 / Variables and Substitution] Why is $\dfrac{6}{x-2}$ undefined at $x = 2$?
A: The substitution makes the denominator $0$, and division by zero has no value.
Extra: Substitution can fail even when the expression looks fine, so check denominators first.

---

Q: [Ch1 / Expression Trees] Why does the order of operations determine an expression's tree?
A: It decides which operation is performed last, and the last operation names the expression (sum or product).
Extra: $2 + 3 \cdot 4$ is a sum, because the multiplication happens first and addition is last.

---

Q: [Ch1 / Expression Trees] Contrast: $2 + 3\cdot 4$ vs. $(2+3)\cdot 4$. Why do the values differ?
A: The parentheses change the last operation from $+$ to $\times$, giving $14$ vs. $20$.
Extra: The same symbols can give different trees, and a different tree means a different value.

---

Q: [Ch1 / Expression Trees] Terms vs. factors: how do you tell which is which?
A: Terms are the pieces of a sum. Factors are the pieces of a product.
Extra: Which one applies depends on the last operation at that level of the tree.

---

Q: [Ch1 / Expression Trees] In $5 - 2(x+1)$, what are the terms, and what are the factors of the second term?
A: The terms are $5$ and $-2(x+1)$. The second term's factors are $-2$ and $(x+1)$.
Extra: Subtraction means adding the opposite, so the minus sign stays attached to the term after it.

---

Q: [Ch1 / Expression Trees] Why can't the $3$'s cancel in $\dfrac{x+3}{3}$?
A: Reducing divides the whole numerator and whole denominator by a shared factor. Here $3$ is only a term inside the numerator.
Extra: Test $x = 6$: $\frac{9}{3} = 3$, not $6$, so the "cancelled" answer $x$ fails.

---

Q: [Ch1 / Properties] Commutative vs. associative: what does each change, and what does each leave unchanged?
A: Commutative changes the order. Associative changes the grouping. Both leave the value unchanged.
Extra: Together they let you reorder and regroup a whole sum or a whole product.

---

Q: [Ch1 / Properties] Why does cancelling work, as in $x + (-x) = 0$?
A: An inverse combines with its number to give the identity, and the identity then drops out.
Extra: Additive inverse gives $0$ and multiplicative inverse gives $1$.

---

Q: [Ch1 / Properties] Subtraction isn't commutative, so why can you still rearrange the terms of $a - b + c$?
A: Rewrite it as $a + (-b) + c$. Addition is commutative and associative, so the terms can move with their signs.
Extra: $5 - 3 \ne 3 - 5$, but $5 + (-3) = (-3) + 5$.

---

Q: [Ch1 / Properties] Compute $25 \cdot 7 \cdot 4$ efficiently and name the properties used.
A: Reorder and regroup to $(25 \cdot 4) \cdot 7 = 100 \cdot 7 = 700$, using commutativity and associativity of multiplication.
Extra: Both properties are needed here, since the factors move and the grouping changes.

---

Q: [Ch1 / Properties] Why can't associativity turn $2\cdot(3+4)$ into $(2\cdot 3)+4$?
A: Regrouping works only within one operation and does not cross between addition and multiplication.
Extra: The values are $14$ vs. $10$. Crossing between the two operations requires the distributive property.

---

Q: [Ch1 / Properties] Why does $0$ have no reciprocal?
A: A reciprocal must multiply with the number to give the multiplicative identity $1$, and nothing times $0$ gives $1$.
Extra: This is why dividing by $0$ is unavailable once division is rewritten as multiplying by a reciprocal.

---

Q: [Ch1 / Distributive Property] Why does $a(b+c) = ab + ac$?
A: Multiplying by $a$ means $a$ copies of the whole group, so every added term inside gets multiplied.
Extra: In the area picture, one rectangle of width $a$ and length $b+c$ splits into two rectangles of areas $ab$ and $ac$.

---

Q: [Ch1 / Distributive Property] Why does $-(a - b)$ become $-a + b$?
A: The leading minus is a factor of $-1$, and subtraction is adding the opposite, so $-1$ flips the sign of every term.
Extra: Forgetting to flip the second term is the classic error, giving $-a - b$.

---

Q: [Ch1 / Distributive Property] Factor $12x + 18$ and explain why this factor is the best choice.
A: $6(2x + 3)$. Pulling out the GCF leaves the smallest remaining terms.
Extra: Expand back to confirm you recover $12x + 18$.

---

Q: [Ch1 / Distributive Property] Does distribution apply to $2(3x)$? Why or why not?
A: No. Distribution needs a factor times a group of added terms, and $3x$ is a product, not a sum.
Extra: Here you simply multiply: $2(3x) = 6x$.

---

Q: [Ch1 / Like Terms and Ledger] Simplify $3(x-2) + 5x$, stating the order of moves.
A: Expand first: $3x - 6 + 5x$. Then combine like terms: $8x - 6$.
Extra: Parentheses get expanded first, and the minus stays attached to its term as adding the opposite.

---

Q: [Ch1 / Like Terms and Ledger] When like terms combine, why does only the coefficient change?
A: Combining reverses the distributive property: $3x + 5x = (3+5)x$, so the shared variable part stays.
Extra: A lone $x$ has coefficient $1$, so $x + 4x = 5x$.

---

Q: [Ch1 / Like Terms and Ledger] Why is $3x + 2 \neq 5x$, and why does testing $x = 1$ fail to expose this?
A: A term with $x$ and a constant are different kinds of term and do not merge. At $x = 1$, both sides equal $5$ by coincidence.
Extra: Use $x = 2$ or $3$. At $x = 2$ the sides are $8$ vs. $10$.

---

Q: [Ch1 / Like Terms and Ledger] Contrast $x + x$ with $x \cdot x$.
A: $x + x = 2x$ (two copies added), while $x \cdot x = x^2$ (a product).
Extra: At $x = 3$: $x + x = 6$ but $x^2 = 9$.

---

Q: [Ch1 / Like Terms and Ledger] A numerical check of your simplification matches. What does that prove?
A: Only a sanity check. A match doesn't prove the step is correct, but a mismatch always means an error.
Extra: Every line must give the same number as the line above for any value of the variable.

---

Q: [Ch1 / Like Terms and Ledger] Why write a reason beside every rewrite step?
A: The reason is what makes a step defensible, so a long chain can be justified from start to finish.
Extra: This habit leads into the next chapter's question of what makes a step trustworthy.
