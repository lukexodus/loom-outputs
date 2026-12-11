---
deck: Learning::foundations_of_mathematics
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Moves That Preserve Solutions] Why does applying the same operation to both sides of an equation keep it true at a solution?
A: At a solution, the two sides are two names for one number, so the same operation applied to that one number gives one result on both sides.
Extra: This only works if the operation is defined at that solution. That is why division by $0$ breaks the argument.

---

Q: [Ch3 / Moves That Preserve Solutions] Why can dividing both sides of $x^2 = 3x$ by $x$ lose a solution?
A: At $x = 0$ the division is by $0$, which is undefined, so the "same operation keeps equality" argument fails there. The new equation $x = 3$ drops the solution $x = 0$.
Extra: Check: $0^2 = 3\cdot 0$ is true, so $x = 0$ was a real solution of the original.

---

Q: [Ch3 / Moves That Preserve Solutions] Why can squaring both sides of $x = 2$ create an extra solution?
A: Squaring cannot be undone. Both $2$ and $-2$ square to $4$, so $x^2 = 4$ accepts $-2$, which the original equation did not.
Extra: A move that cannot be undone breaks the way back, which causes extras.

---

Q: [Ch3 / Moves That Preserve Solutions] Contrast: what causes a *lost* solution, and what causes an *extra* solution?
A: Lost: an operation is undefined at a solution (hidden division by $0$). Extra: an operation cannot be undone (squaring, multiplying by $0$).
Extra: Loss breaks "same operation keeps equal." Extras break the way back.

---

Q: [Ch3 / Moves That Preserve Solutions] If a move turns $A$ into $B$ and only $A \Rightarrow B$ holds, what can you conclude about the solutions?
A: Every solution of $A$ is a solution of $B$, but $B$ may have extra solutions that $A$ never had.
Extra: Only a reversible move ($A \Leftrightarrow B$) guarantees the two equations have exactly the same solution set.

---

Q: [Ch3 / Moves That Preserve Solutions] What is "move across and flip the sign" really shorthand for?
A: Adding (or subtracting) the same term on both sides.
Extra: The shortcut has no justification of its own. The both-sides operation is what keeps the solution set unchanged.

---

Q: [Ch3 / Moves That Preserve Solutions] Starting from $x = 5$, you multiply both sides by $(x-2)$ to get $x(x-2) = 5(x-2)$. What goes wrong?
A: The new equation also has the solution $x = 2$, which the original does not. Both sides become $0$ at $x = 2$.
Extra: Multiplying by an expression that can equal $0$ is multiplying by $0$ at that point, which cannot be undone.

---

Q: [Ch3 / Solving Linear Equations] Why do you check a solution in the *original* equation rather than in the last line you wrote?
A: The original is the only statement your own work did not produce. A mistake in an earlier step can leave a last line that your wrong answer satisfies.
Extra: Checking catches solving errors. It does not catch a mistranslation of a story into an equation.

---

Q: [Ch3 / Solving Linear Equations] Why does multiplying both whole sides by the least common denominator clear fractions without changing the solutions?
A: Each denominator divides the least common denominator, so every fraction term becomes a whole-number term. A nonzero constant multiplier is also a reversible move.
Extra: The multiplier must hit the *whole* of each side, not just the fraction terms.

---

Q: [Ch3 / Solving Linear Equations] A student expands $3(x+4)$ as $3x + 4$. What is wrong, and how can you see it quickly?
A: The $3$ multiplies every part of the group, so the correct expansion is $3x + 12$. Testing $x = 0$ shows the mismatch: $3(0+4) = 12$ but $3\cdot 0 + 4 = 4$.
Extra: Distributing to the first term only is a standard error trap.

---

Q: [Ch3 / Solving Linear Equations] To solve $2x + 6 = 10$, a student writes $x + 6 = 5$. What went wrong, and what is the correct line?
A: They divided only $2x$ and $10$ by $2$ and left the $6$ alone. Dividing the whole of each side gives $x + 3 = 5$, so $x = 2$.
Extra: The student's line gives $x = -1$, and $2(-1) + 6 = 4 \ne 10$.

---

Q: [Ch3 / Solving Linear Equations] In $\frac{x}{3} + 2 = 5$, which operation do you undo first, and why?
A: Subtract $2$ first, because adding $2$ was the last operation applied to $x$. That gives $\frac{x}{3} = 3$, then multiply by $3$ to get $x = 9$.
Extra: Undo outside in: reverse the order in which the operations were applied. Check: $\frac{9}{3} + 2 = 5$.

---

Q: [Ch3 / Solving Linear Equations] Solve $5x - 3 = 2x + 9$. What is your first move, and why is it legal?
A: Subtract $2x$ from both sides to get $3x - 3 = 9$, then $3x = 12$, so $x = 4$. It is legal because the same term is removed from both whole sides.
Extra: Check in the original: $5\cdot 4 - 3 = 17$ and $2\cdot 4 + 9 = 17$.

---

Q: [Ch3 / One, None, or Every Number] Why does $x + 4 = x + 9$ end at $4 = 9$, and what does that mean for the solutions?
A: The $x$-parts match on both sides, so $x$ cancels and the ending compares plain numbers. $4 = 9$ is false for every $x$, so there is no solution.
Extra: This is a contradiction.

---

Q: [Ch3 / One, None, or Every Number] $2(x+3) = 2x + 6$ simplifies to $6 = 6$. What does that tell you about the solution set, and why?
A: Every number is a solution. After $x$ cancels, the remaining statement is true no matter which $x$ you started with.
Extra: This is an identity equation. The conclusion is trustworthy only if every move was reversible.

---

Q: [Ch3 / One, None, or Every Number] Why is "$0 = 0$ means $x = 0$" a misreading?
A: $0 = 0$ contains no $x$ and is true whatever $x$ is, so it means every number is a solution, not the single value $0$.
Extra: "$x = 0$" would be a claim about one value. "$0 = 0$" is a claim about no value in particular.

---

Q: [Ch3 / One, None, or Every Number] When the $x$-terms collect to $0 \cdot x$, why can't you divide to isolate $x$?
A: $0 \cdot x$ equals $0$ for every $x$, so $x$ no longer influences either side, and dividing by $0$ is undefined anyway.
Extra: That is why the equation ends in a comparison of plain numbers instead of "$x = $ something."

---

Q: [Ch3 / One, None, or Every Number] What decides whether a linear equation in one unknown has exactly one solution or not?
A: If the $x$-parts on the two sides differ, $x$ survives and you can divide to get one solution. If they match, $x$ cancels and a true or false number statement remains.
Extra: True ending gives every number. False ending gives no number.

---

Q: [Ch3 / One, None, or Every Number] Classify $3x - 2 = 3(x + 1)$ as one solution, every number, or no solution.
A: No solution. Expanding gives $3x - 2 = 3x + 3$, the $x$ cancels, and $-2 = 3$ is false.
Extra: The $x$-parts match ($3x$ both sides), which signals cancellation.

---

Q: [Ch3 / One, None, or Every Number] Why can multiplying both sides of $x + 1 = 4$ by $0$ make the "$0 = 0$, every number" conclusion untrustworthy?
A: Multiplying by $0$ cannot be undone, so the ending $0 = 0$ no longer matches the original. The original has only $x = 3$.
Extra: An ending is only a valid verdict on the original equation when every move was reversible.

---

Q: [Ch3 / One, None, or Every Number] Why is the single equation $x + 4 = x + 9$ enough to refute "every equation has exactly one solution"?
A: A universal claim fails if even one case fails, and this equation has no solution.
Extra: $x + x = 2x$ is a second counterexample with the opposite problem: every number works.

---

Q: [Ch3 / One, None, or Every Number] Contrast an *identity equation* with the *identity elements* $0$ and $1$.
A: An identity equation is true for every value of $x$ (for example $x + x = 2x$). The identity elements are specific numbers that leave others unchanged under addition ($0$) or multiplication ($1$).
Extra: Same word, different objects: one is a property of an equation, the other is a number.

---

Q: [Ch3 / Rearranging Formulas] Solve $A = P + Prt$ for $P$. Why must you factor, and what condition goes with the answer?
A: $P$ appears in two terms, so factor it out: $A = P(1 + rt)$, then $P = \dfrac{A}{1 + rt}$ with $1 + rt \ne 0$.
Extra: Quick check: $P = 100$, $r = 0.05$, $t = 2$ gives $A = 110$, and $110 / 1.1 = 100$.

---

Q: [Ch3 / Rearranging Formulas] A student solves $A = P + Prt$ by subtracting $Prt$ and writes $P = A - Prt$. Why is this not finished?
A: $P$ still appears on the right-hand side, so $P$ is not isolated.
Extra: Final test: is the target missing from the other side?

---

Q: [Ch3 / Rearranging Formulas] Why is $\dfrac{a+b}{a} \ne b$, and what is the correct split?
A: The $a$ in the denominator divides each term of the sum, so $\dfrac{a+b}{a} = 1 + \dfrac{b}{a}$. You cannot cancel across a sum.
Extra: Test with $a = 2$, $b = 3$: $\frac{5}{2} = 2.5$, not $3$.

---

Q: [Ch3 / Rearranging Formulas] Solve $d = rt$ for $t$ and state the condition. What happens if the condition fails?
A: $t = \dfrac{d}{r}$ with $r \ne 0$. If $r = 0$, then $d = 0\cdot t = 0$ for every $t$, so $d$ cannot determine $t$.
Extra: A letter stands for an unknown number that could be $0$, so dividing by it needs a written condition.

---

Q: [Ch3 / Rearranging Formulas] Why does testing a rearranged formula with concrete numbers work as a check?
A: The non-target letters are fixed numbers throughout, so the formula must hold for any concrete choice. One failing set of numbers exposes an error.
Extra: Passing a few cases raises confidence but does not prove the rearrangement correct.

---

Q: [Ch3 / From Words to Equations] Let $S$ be the number of students and $P$ the number of professors. Write "there are 6 times as many students as professors," and give a small-number test.
A: $S = 6P$. With $P = 2$, this gives $S = 12$.
Extra: The reversed $6S = P$ would give $S = \frac{1}{3}$ when $P = 2$, which fails the test.

---

Q: [Ch3 / From Words to Equations] Why does letting $S$ mean just "students" (a label) instead of "the number of students" tend to produce reversed equations?
A: A label does not say which amount is the larger or the multiple, so the coefficient gets attached by word order instead of by what is built from what.
Extra: Naming the letter with its meaning and unit forces the question "which amount is a multiple of which?"

---

Q: [Ch3 / From Words to Equations] Why is $x = 3.5$ acceptable for the length of a board but a problem for the number of students?
A: Counts of people or objects must be whole numbers. Measurements like length or money can have fractional parts.
Extra: A fractional or negative count signals a translation or story problem, while a negative temperature can be meaningful.

---

Q: [Ch3 / From Words to Equations] Why does substituting your answer into your own equation fail to catch a mistranslation?
A: It only shows the answer fits the equation you wrote. If that equation misstates the story, the check passes anyway.
Extra: Substitution catches solving errors. Rereading the story against the answer catches translation errors.

---

Q: [Ch3 / From Words to Equations] Your equation from a word problem simplifies to a contradiction in one case and to an identity in another. What does each suggest?
A: Contradiction: the story's conditions conflict, or you mistranslated. Identity: your equation does not pin down the unknown.
Extra: In both cases, return to the story's sentences before trusting any algebra.

---

Q: [Ch3 / From Words to Equations] A solution of "12 students" looks believable. Is that enough to trust it?
A: No. Check it against every sentence of the story, since a believable size can survive a reversed relationship or a missed condition.
Extra: Translate the relationship, test it with small numbers, then solve, and finally reread the story.
