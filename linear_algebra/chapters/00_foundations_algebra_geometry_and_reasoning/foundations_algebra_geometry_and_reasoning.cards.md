---
deck: Learning::linear_algebra
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Signed Numbers] Why does $-3^2 = -9$ while $(-3)^2 = 9$?
A: The exponent binds before the minus, so $-3^2 = -(3\cdot 3)$. Parentheses make the minus part of the base.
Extra: Square first, then take the opposite, unless parentheses wrap the minus.

---

Q: [Ch0 / Fractions] Why is $\tfrac12+\tfrac13 \neq \tfrac25$, and what is the correct sum?
A: The pieces are different sizes, so you need a common bottom first: $\tfrac36+\tfrac26=\tfrac56$.
Extra: Sanity check: $\tfrac25 < \tfrac12$, but a sum of positives must exceed each addend.

---

Q: [Ch0 / Signed Numbers] Why does $5-(-2)=7$ rather than $3$?
A: Subtracting a negative is the same as adding a positive. Multiplying by $-1$ twice undoes itself.
Extra: Rewrite "minus a negative" as "plus a positive" before computing.

---

Q: [Ch0 / Fractions] Why does $\tfrac12 \div \tfrac14 = 2$, and why does "flip and multiply" work?
A: The question is how many quarters fit in a half, which is 2. Dividing by $\tfrac14$ is multiplying by 4, so $\tfrac12\cdot 4 = 2$.
Extra: Result $\tfrac18$ is the error signature of dividing straight across.

---

Q: [Ch0 / Distribution] Why does $-(x+y)$ become $-x-y$ and not $-x+y$?
A: A bare minus is a factor of $-1$, and a multiplier reaches every term inside the bracket.
Extra: Transfer: $3(x-2y)-(x-4y)=3x-6y-x+4y=2x-2y$.

---

Q: [Ch0 / Powers] Why is $(a+b)^2 \neq a^2+b^2$, and what is it?
A: It equals $a^2+2ab+b^2$. Squaring means writing the bracket twice, and the cross terms $ab$ appear twice.
Extra: Area model: a square of side $a+b$ holds two squares plus two $ab$ rectangles. Powers distribute over products, $(ab)^n=a^nb^n$, not over sums.

---

Q: [Ch0 / Spot-testing] You simplify $(x+3)^2$ to $x^2+9$. Why does testing $x=0$ fail to expose the error, and which test does?
A: At $x=0$ both give 9, so the test cannot see the missing $6x$. At $x=1$ you get 16 versus 10, which exposes it.
Extra: Avoid 0, 1, and equal values in spot-tests, because they make different expressions coincide.

---

Q: [Ch0 / Like Terms] Why can't $x + x^2$ be simplified to $x^3$?
A: Only terms with matching letters and powers combine by adding coefficients. $x\cdot x^2=x^3$ is a product, not a sum.
Extra: Test $x=2$: the sum is 6 but $x^3$ is 8.

---

Q: [Ch0 / Powers] Why does $x^m\cdot x^n = x^{m+n}$?
A: You are counting factors: $m$ copies of $x$ times $n$ copies of $x$ gives $m+n$ copies.
Extra: This is a counting statement about multiplication, so it does not apply to sums like $x^m + x^n$.

---

Q: [Ch0 / Linear Equations] Why can you do the same operation to both sides of an equation without changing its solutions?
A: Each such step is reversible, so the set of solutions is preserved and the scale stays balanced.
Extra: An operation applied to only some terms breaks the balance and changes the solutions.

---

Q: [Ch0 / Linear Equations] When people say "move a term across and flip its sign," what is actually happening?
A: You apply the inverse operation to both sides, which cancels the term on one side and shows up on the other. The sign changes because the operation is inverted.
Extra: Thinking "balance" instead of "moving" avoids errors like reading $-x$ as $x$.

---

Q: [Ch0 / Linear Equations] Solve $3(x-2)=x+6$ and name the cue for each step.
A: Parentheses mean distribute: $3x-6=x+6$. The unknown on both sides means subtract $x$: $2x=12$. So $x=6$.
Extra: Check in the original: $3(4)=12$ and $6+6=12$.

---

Q: [Ch0 / Linear Equations] Why check a solution in the original equation rather than in your last line of working?
A: Your working inherits any earlier mistake, so it can confirm a wrong answer. The original equation is independent of your steps.
Extra: The same rule applies to systems: check in both original equations.

---

Q: [Ch0 / Linear Equations] In $2x+3=11$, why undo the $+3$ before dividing by 2?
A: Undo operations in the reverse of the order they were applied. $x$ was doubled and then had 3 added, so remove the 3 first. This gives $2x=8$ and $x=4$.
Extra: Dividing first would require dividing every term, including the 3.

---

Q: [Ch0 / Points and Lines] Why do the solutions of $y = 2x+1$ form a straight line, while those of $y=x^2$ do not?
A: When $x$ and $y$ are only multiplied by fixed numbers and added, equal steps in $x$ give equal changes in $y$. In $y=x^2$, the points $(0,0),(1,1),(2,4)$ rise by 1 and then by 3.
Extra: Straight line means equal $x$-steps produce equal $y$-changes.

---

Q: [Ch0 / Points and Lines] Is $(2,5)$ on the line $3x-y=1$, and what principle decides it?
A: Yes, because $3(2)-5=1$ holds. A point is on the line exactly when substitution makes the equation true.
Extra: The line is the picture of all solutions, so "on the line" and "satisfies the equation" are the same statement.

---

Q: [Ch0 / Points and Lines] Why does a single equation in $x$ and $y$ not give one unique pair $(x,y)$?
A: Choosing one value determines the other, so there are infinitely many solutions, one for each point on the line.
Extra: A second condition is needed to pin down a single point, which leads to systems.

---

Q: [Ch0 / Systems] Why can two different lines never share exactly two points?
A: Two distinct points determine exactly one line, so two shared points would make the lines identical. Two different lines meet in 0 or 1 points.
Extra: A system has 0, 1, or infinitely many solutions, never exactly two.

---

Q: [Ch0 / Systems] During elimination the unknowns vanish. What does $0=0$ mean versus $0=4$?
A: $0=0$ means the equations describe the same line, so there are infinitely many solutions. $0=4$ means the lines are parallel, so there is no solution.
Extra: $0=4$ is a valid answer ("no solution"), not an algebra mistake.

---

Q: [Ch0 / Systems] After isolating $y$ from equation 1, why must you substitute it into equation 2 and not back into equation 1?
A: Substituting an expression into the equation it came from just returns an identity ($0=0$) and gives no new information.
Extra: You need the second condition to pin down the unknown.

---

Q: [Ch0 / Systems] Solve $x+y=5$ and $x-y=1$ by the right cue.
A: The $y$ terms are already opposites, so add: $2x=6$, $x=3$, and then $y=2$. The solution is $(3,2)$.
Extra: Verify in both original equations: $3+2=5$ and $3-2=1$. The answer is an ordered pair.

---

Q: [Ch0 / Pythagoras] Why does the area-rearrangement argument prove $a^2+b^2=c^2$?
A: Two equal big squares of side $a+b$ each contain four identical right triangles. Removing the triangles from both leaves equal areas, $a^2+b^2$ on one side and $c^2$ on the other.
Extra: This holds for right triangles, with $c$ as the hypotenuse.

---

Q: [Ch0 / Distance] Find the distance from $(1,2)$ to $(4,6)$ and say why the formula works.
A: The grid legs are 3 and 4, so the distance is $\sqrt{9+16}=5$. The distance formula is Pythagoras applied to those legs.
Extra: This assumes both axes use the same unit length. If one leg is 0, the distance is just the other leg.

---

Q: [Ch0 / Square Roots] Why is $\sqrt{(-5)^2}=5$ and not $-5$?
A: $\sqrt{A}$ is the side length of a square of area $A$, so it is zero or positive. In general $\sqrt{a^2}=|a|$.
Extra: Writing $\sqrt{a^2}=a$ silently assumes $a\ge 0$.

---

Q: [Ch0 / Unit Circle] Why must $(\cos\theta)^2+(\sin\theta)^2=1$ for every angle?
A: The tip $(\cos\theta,\sin\theta)$ lies on the circle of radius 1, so its distance from the origin is 1. Pythagoras then gives the identity.
Extra: Check at $60^\circ$: $\left(\tfrac12\right)^2+\left(\tfrac{\sqrt3}{2}\right)^2=\tfrac14+\tfrac34=1$.

---

Q: [Ch0 / Unit Circle] Without a calculator, find $(\cos150^\circ,\sin150^\circ)$.
A: $150^\circ$ is the mirror of $30^\circ$ across the up-axis, so flip only the across sign: $\left(-\tfrac{\sqrt3}{2},\tfrac12\right)$.
Extra: A tip in the second region has negative across and positive up, so $\cos<0$ and $\sin>0$.

---

Q: [Ch0 / Unit Circle] Why is "cosine and sine are never negative" false?
A: Triangle side lengths are positive, but $\cos\theta$ and $\sin\theta$ are signed coordinates of the tip. The triangle's sides have lengths $|\cos\theta|$ and $|\sin\theta|$.
Extra: Their signs come from which region the tip is in.

---

Q: [Ch0 / Quadratics] Why does $(x-2)(x-3)=6$ not mean "$x-2=6$ or $x-3=6$"?
A: Zero-product works only when the product equals 0. Many factor pairs multiply to 6, so neither factor is forced.
Extra: Get 0 on one side first: $x^2-5x=0$, so $x=0$ or $x=5$. Check: $(-2)(-3)=6$ and $(3)(2)=6$.

---

Q: [Ch0 / Quadratics] Why is solving $x^2=3x$ by dividing both sides by $x$ a mistake?
A: It loses the root $x=0$, and dividing by $x$ is illegal when $x=0$. Instead write $x(x-3)=0$, so $x=0$ or $x=3$.
Extra: Move everything to one side and factor rather than cancelling a variable.

---

Q: [Ch0 / Quadratics] Factoring $x^2-4x+1$ fails. Does that mean no solution, and what should you compute?
A: No. Compute $b^2-4ac=16-4=12>0$, so there are two real roots. They just aren't whole-number factorable: $x=2\pm\sqrt3$.
Extra: Failed factoring is a limit of the method, not evidence of no roots.

---

Q: [Ch0 / Quadratics] What does a negative discriminant tell you, and what does it not mean?
A: It means no real roots: no solution among the numbers you know. It does not mean you made an error.
Extra: Positive, zero, negative discriminant means two, one, no real roots. A quadratic never has more than two real roots.

---

Q: [Ch0 / Functions] Why is $f(x)$ not "$f$ times $x$"?
A: $f(x)$ is the output of the rule $f$ when its input is $x$. A function pairs each input with exactly one output.
Extra: The same input must always give the same output.

---

Q: [Ch0 / Composition] In $f(g(x))$, which function runs first, and why?
A: $g$ runs first. $f$ cannot run until its input exists, and that input is $g(x)$, so you read from the inside out.
Extra: The function written first acts last.

---

Q: [Ch0 / Composition] Let $f(x)=2x$ and $g(x)=x+3$. Compute $f(g(2))$ and $g(f(2))$. What does this show?
A: $f(g(2))=2\cdot5=10$ and $g(f(2))=4+3=7$. Order matters because the second function acts on whatever the first produced.
Extra: Order does not matter when both steps only add, as with $x+1$ and $x+3$, but this isn't true in general.

---

Q: [Ch0 / Composition] For $f(x)=\tfrac{12}{x}$ and $g(x)=x-2$, why is $f(g(2))$ undefined?
A: $g(2)=0$ and $f$ refuses 0, since $\tfrac{12}{0}$ is undefined. The inner output must be acceptable to the outer function.
Extra: Check the intermediate value, not just the starting input.

---

Q: [Ch0 / Subscripts] What is the difference between $x_2$ and $x^2$?
A: A low index is a label (the second item). A high index is a power, so $x^2=x\cdot x$.
Extra: Position carries the meaning: low means label, high means power.

---

Q: [Ch0 / Subscripts] Why is $a_{23}\neq a_{32}$, and how does $a_{ij}$ differ from $(x,y)$ order?
A: $a_{ij}$ means row then column, so go down $i$, then across $j$. Swapping gives a different entry or one outside the grid. $(x,y)$ goes across first.
Extra: An $m\times n$ matrix has $m$ rows and $n$ columns, in the same order as the subscripts.

---

Q: [Ch0 / Summation] How many terms does $\sum_{i=3}^{7}i$ have, and why not 4?
A: Five terms, because both endpoints are included: stop minus start plus 1 is $7-3+1=5$. The sum is $3+4+5+6+7=25$.
Extra: Read a sum as start (below), stop (above), body (right), then substitute and add.

---

Q: [Ch0 / Summation] Why does $\sum_{i=1}^{n}c = nc$ when the body contains no $i$?
A: The body is the same constant $c$ for every index value, so you add $c$ to itself $n$ times.
Extra: The index only controls how many terms there are, not their value.

---

Q: [Ch0 / Summation] How do $\sum_j a_{2j}$ and $\sum_i a_{i2}$ differ?
A: The moving index's slot sets the direction. $\sum_j a_{2j}$ walks across row 2, and $\sum_i a_{i2}$ walks down column 2.
Extra: A fixed slot is the row or column you stay in.

---

Q: [Ch0 / Derivations] Why can no number of checked examples prove "this holds for every $n$"?
A: There are infinitely many cases, so finite checking never covers them all. Example: $n^2-n+41$ is prime for $n=1,\dots,40$ but gives $41^2=1681$ at $n=41$.
Extra: With finitely many cases, checking all of them is a complete proof.

---

Q: [Ch0 / Derivations] What does a valid counterexample to "if $A$ then $B$" need, using "$2n+1$ is prime for every $n$" as a test?
A: It must satisfy the hypothesis and break the conclusion. Here $n=4$ gives $2n+1=9=3\cdot3$, which is not prime.
Extra: "Every" allows no exceptions, so one failure disproves the claim.

---

Q: [Ch0 / Derivations] "If $x=3$ then $x^2=9$" is true. Why can its converse fail?
A: The converse "if $x^2=9$ then $x=3$" fails at $x=-3$. Squaring is not reversible because of $\pm$.
Extra: A converse is a separate claim. Another example: divisible by 6 implies divisible by 3, but 9 is divisible by 3 and not by 6.

---

Q: [Ch0 / Derivations] Prove that the sum of two even numbers is even.
A: Even means $2a$ and $2b$ for whole numbers $a,b$. Then $2a+2b=2(a+b)$, which is 2 times a whole number, so it is even.
Extra: Placeholders make one argument cover every case, and each step cites a definition or rule.

---

Q: [Ch0 / Derivations] Why use a new letter for each independent quantity in a general argument?
A: Reusing one letter forces the quantities to be equal. Writing both evens as $2k$ gives $2k+2k=4k$, which only covers equal numbers.
Extra: A different letter for each independent quantity keeps the argument fully general.

---

Q: [Ch0 / Mixed Practice] Why can reading worked solutions not train method selection?
A: The solution has already made the choice for you. Choosing a method requires attempting unlabeled problems and reading their cues.
Extra: Cues include the number of unknowns, the number of conditions, and the shape of the expressions.

---

Q: [Ch0 / Mixed Practice] How does computing the discriminant before solving improve self-checking?
A: It gives a prediction (two, one, or no real roots), so your check becomes "does my answer match what I predicted?" instead of "does this look right?"
Extra: A mismatch between prediction and answer signals an error, whereas a negative discriminant by itself does not.

---

Q: [Ch0 / Mixed Practice] Why is checking against the original problem stronger than rechecking your own algebra?
A: Your working inherits its own mistakes, so it can agree with a wrong answer. The original conditions are independent of your steps.
Extra: Where possible, add a second route, such as a sketch for a system or substitution for an equation.
