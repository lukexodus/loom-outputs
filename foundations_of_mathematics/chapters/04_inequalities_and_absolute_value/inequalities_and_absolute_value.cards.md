---
deck: Learning::foundations_of_mathematics
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Order Moves] Why does adding the same number $c$ to both sides of $a<b$ keep the inequality direction?
A: Both points slide the same distance, so the gap $b-a$ is unchanged and still positive.
Extra: Order is just the sign of the gap, and sliding never changes the gap.

---

Q: [Ch4 / Order Moves] Why does multiplying both sides of $a<b$ by a positive $c$ keep the direction?
A: The new gap is $c(b-a)$, a positive times a positive, so it stays positive.
Extra: A positive multiplier stretches or shrinks distances from zero but never moves a point to the other side.

---

Q: [Ch4 / Order Moves] Why does multiplying both sides of $a<b$ by a negative $c$ reverse the direction?
A: The new gap $c(b-a)$ is negative, so $cb$ lands left of $ca$.
Extra: Multiplying by a negative mirrors the line across zero, which swaps left and right.

---

Q: [Ch4 / Order Moves] Which of $x-3<-5$ and $-x<5$ requires reversing the symbol, and why?
A: Only $-x<5$, because solving it means multiplying by $-1$, giving $x>-5$. The first just needs $+3$, giving $x<-2$.
Extra: The trigger is multiplying or dividing *by* a negative, not a negative merely appearing.

---

Q: [Ch4 / Order Moves] Why can't you multiply $x<5$ by a letter $a$ the way you would in an equation?
A: The result depends on the sign of $a$: positive keeps the symbol, negative reverses it, and zero collapses both sides to $0$, so the strict inequality becomes false.
Extra: An equation preserves equality under any nonzero multiplier, but an inequality also has to preserve direction.

---

Q: [Ch4 / Linear Inequalities] Solve $-3x+4\ge 13$ and write the answer in interval notation.
A: $x\le -3$, which is $(-\infty,-3]$.
Extra: Subtract 4 to get $-3x\ge 9$, then dividing by $-3$ reverses $\ge$ to $\le$. Check: $x=-3$ gives $13$, so it is included.

---

Q: [Ch4 / Linear Inequalities] Why is "$x<2$ or $x>5$" never writable as $2>x>5$?
A: A chain means "and", so that would demand $x<2$ and $x>5$ at once, which no number satisfies.
Extra: An "or" answer has two separate pieces with a gap between them, and a chain describes one connected piece.

---

Q: [Ch4 / Linear Inequalities] Solve $-1\le 3-2x<7$ and give the interval.
A: $(-2,\,2]$.
Extra: Subtract 3 from all parts to get $-4\le -2x<4$. Dividing all parts by $-2$ reverses both symbols, giving $2\ge x>-2$.

---

Q: [Ch4 / Linear Inequalities] Why must an interval use a parenthesis, never a bracket, next to $\infty$?
A: $\infty$ is not a number, so there is no endpoint that could be included.
Extra: Brackets mean "this endpoint is in the set", and that claim only makes sense for an actual real number.

---

Q: [Ch4 / Linear Inequalities] Why does verifying a solution set need both an endpoint test and an interior test?
A: An interior point catches a wrong direction. An endpoint catches wrong inclusion, such as a bracket where a parenthesis belongs.
Extra: Add one test outside the set, which should fail, to confirm the boundary is in the right place.

---

Q: [Ch4 / Absolute Value] In $|x-a|$, what is $a$ and what do the bars do to $x-a$?
A: $a$ is the center, and $x-a$ is the signed movement from $a$ to $x$. The bars keep its length and drop its direction, so $|x-a|$ is the distance from $x$ to $a$.
Extra: $|x+3|=|x-(-3)|$ is centered at $-3$, not $3$.

---

Q: [Ch4 / Absolute Value] Why is $|x-a|<r$ a chain, but $|x-a|>r$ an "or"?
A: "Within $r$" needs both limits at once ($a-r<x<a+r$). "Farther than $r$" is satisfied on either side, so $x<a-r$ or $x>a+r$.
Extra: Close means trapped between two walls, and far means escaping through either one.

---

Q: [Ch4 / Absolute Value] Solve $|2x-1|\ge 5$.
A: $x\le -2$ or $x\ge 3$.
Extra: "At least 5 away" splits into $2x-1\le -5$ or $2x-1\ge 5$. Keep the two pieces separate and do not merge them into a chain.

---

Q: [Ch4 / Absolute Value] Write "$x$ is at least 3 units from $-2$" as an absolute value inequality and as a compound statement.
A: $|x+2|\ge 3$, which is $x\le -5$ or $x\ge 1$.
Extra: Center is $-2$ (since $x+2=x-(-2)$) and radius is $3$, so the boundary points are $-2\pm 3$.

---

Q: [Ch4 / Absolute Value] When solving $|x-2|<3$ by cases, why is the case $x\ge 2$ answer $2\le x<5$ and not just $x<5$?
A: Each case's answer must also satisfy that case's own condition, so you intersect $x<5$ with $x\ge 2$.
Extra: The other case ($x<2$) gives $-1<x<2$, and combining both cases yields $-1<x<5$.

---

Q: [Ch4 / Absolute Value] Why do $|u|<r$ and $|u|>r$ behave oppositely when $r<0$?
A: $|u|<r$ has no solutions and $|u|>r$ is true for every number.
Extra: A distance is never negative, so it can never be below a negative number and is always above one.

---

Q: [Ch4 / Absolute Value] What does $|u|\le 0$ solve to, and how does that differ from $|u|<0$?
A: $|u|\le 0$ gives only $u=0$, while $|u|<0$ has no solutions.
Extra: Distance zero is possible, so $\le$ admits the center point, but nothing is strictly less than zero.

---

Q: [Ch4 / Absolute Value] When does $|a+b|=|a|+|b|$ hold, and why does it fail otherwise?
A: It holds only when $a$ and $b$ have the same sign or one is zero.
Extra: With opposite signs, $a$ and $b$ partly cancel inside the bars but not outside, so $|a+b|<|a|+|b|$.

---

Q: [Ch4 / Absolute Value] Why does it matter that each rewrite of an absolute value inequality is an "if and only if"?
A: It guarantees the compound form and the original have exactly the same solution set, so no solutions are lost or added.
Extra: A one-way implication could introduce extra answers that fail when checked in the original.
