---
deck: Learning::foundations_of_mathematics
tags: [weave, ch11]
status: draft
---

Q: [Ch11 Functions / What Counts as a Function] Suppose a rule gave input $2$ two outputs, $7$ and $8$. What breaks if you still write $f(2)$?
A: $f(2)$ no longer names one number, so $7 = f(2) = 8$ would force $7 = 8$.
Extra: "Exactly one output per input" is what lets $f(2)$ stand in equations like an ordinary number.

---

Q: [Ch11 Functions / What Counts as a Function] A graph contains the points $(3, 1)$ and $(3, 5)$. Can it be the graph of a function?
A: No. Input $3$ has two outputs.
Extra: Equal $x$-coordinates put both points on one vertical line, and one such counterexample is enough to rule the rule out.

---

Q: [Ch11 Functions / Notation] A student rewrites $f(3)$ as $3f$. What is the error?
A: $f$ names a rule, not a number; $f(3)$ means "apply rule $f$ to $3$", not multiplication.
Extra: The parentheses mark an input slot, so there is nothing to multiply.

---

Q: [Ch11 Functions / Substitution] For $f(x) = x^2$, how do $f(x + h)$ and $f(x) + f(h)$ differ?
A: $f(x+h) = x^2 + 2xh + h^2$, while $f(x) + f(h) = x^2 + h^2$. They differ by $2xh$.
Extra: The whole input $(x+h)$ goes into the slot and must be expanded; functions do not distribute over addition in general.

---

Q: [Ch11 Functions / Natural Domain] Find the natural domain of $\dfrac{\sqrt{x - 2}}{x - 5}$.
A: $x \ge 2$ and $x \ne 5$.
Extra: Each operation that can fail (the even root, the division) creates its own requirement, and the requirements are joined with "and".

---

Q: [Ch11 Functions / Natural Domain] $\dfrac{x^2 - 9}{x - 3}$ simplifies to $x + 3$. Is $3$ in its domain?
A: No. The domain is all reals except $3$.
Extra: Excluded values come from the formula as originally written, before any cancelling.

---

Q: [Ch11 Functions / Range] You have shown $f(x) = x^2 + 1$ never outputs a value below $1$. Have you proved the range is $[1, \infty)$?
A: Not yet. You must also show every $y \ge 1$ is actually produced, for example by $x = \sqrt{y - 1}$.
Extra: The bound rules values out; the existence check rules values in. A range argument needs both.

---

Q: [Ch11 Functions / Piecewise Rules] $f(x) = x$ for $x \le 2$ and $f(x) = 3$ for $x \ge 2$. Why is this not a function?
A: The conditions overlap at $x = 2$, which gets two outputs, $2$ and $3$.
Extra: Piecewise conditions must not overlap and must cover the domain, so each input gets exactly one output.

---

Q: [Ch11 Functions / Piecewise Range] Find the range of $f(x) = x^2$ for $x < 0$ and $f(x) = x + 1$ for $x \ge 0$.
A: $(0, \infty)$.
Extra: Pool the pieces: $x^2$ on $x < 0$ gives $(0, \infty)$ (the strict $<$ excludes $0$), and $x + 1$ on $x \ge 0$ gives $[1, \infty)$, which is already inside.

---

Q: [Ch11 Functions / Transforming Graphs] Why does $y = f(x - 3)$ shift the graph right rather than left?
A: To hand $f$ the same number as before, $x$ must be $3$ larger, so each output appears $3$ units later.
Extra: Input-side changes act in reverse; the key-input test settles the direction.

---

Q: [Ch11 Functions / Transforming Graphs] $(2, 4)$ lies on $y = x^2$. Where does it go on $y = 3f(2(x - 1)) - 5$, with $f(x) = x^2$?
A: $(2, 7)$.
Extra: Use $(x_0, y_0) \mapsto \left(\dfrac{x_0}{b} + h,\ a y_0 + k\right)$ with $b = 2$, $h = 1$, $a = 3$, $k = -5$. Check: $3 \cdot 2^2 - 5 = 7$.

---

Q: [Ch11 Functions / Transforming Graphs] Where is the corner of $y = \lvert 2x - 6 \rvert$?
A: At $x = 3$.
Extra: Factor first, $2x - 6 = 2(x - 3)$. In $f(bx - c)$ the key input is $c/b$, not $c$.

---

Q: [Ch11 Functions / Transformation Order] Do $2\lvert x \rvert + 3$ and $2(\lvert x \rvert + 3)$ have the same graph?
A: No. At $x = 0$ they give $3$ and $6$.
Extra: A stretch multiplies everything already added, so in the second form the shift is doubled. On the same coordinate, scale first, then shift.

---

Q: [Ch11 Functions / Transformations ↔ Composition] Write $y = (x - 3)^2$ as a composition, and say which layer causes the reversed (rightward) shift.
A: Inner $g(x) = x - 3$, outer $f(u) = u^2$. The inner layer causes it.
Extra: The inner layer changes the input before $f$ sees it, which is why input-side changes act in reverse.

---

Q: [Ch11 Functions / Composition Order] With $f(x) = x + 1$ and $g(x) = x^2$, compare $f(g(1))$ and $g(f(1))$.
A: $f(g(1)) = 2$; $g(f(1)) = 4$.
Extra: The inner function's output becomes the outer function's input, so swapping the layers changes the result.

---

Q: [Ch11 Functions / Composition vs Product] With $f(x) = x + 1$ and $g(x) = 2x$, compare $f(g(3))$ and $f(3) \cdot g(3)$.
A: $f(g(3)) = 7$; $f(3) \cdot g(3) = 24$.
Extra: Composing chains the functions in series; multiplying runs them side by side and combines the outputs.

---

Q: [Ch11 Functions / Composite Domain] Find the domain of $f(g(x))$ for $f(x) = \sqrt{x}$ and $g(x) = 4 - x$.
A: $x \le 4$.
Extra: Require $g(x) \ge 0$, so $4 - x \ge 0$. Dividing $-x \ge -4$ by $-1$ reverses the inequality.

---

Q: [Ch11 Functions / Composite Domain] $f(x) = x^2$ and $g(x) = \sqrt{x}$ give $f(g(x)) = (\sqrt{x})^2 = x$. Is the composite's domain all reals?
A: No. It is $x \ge 0$.
Extra: Find the domain from the chain before simplifying, because $x$ must first be a valid input to $g$.

---

Q: [Ch11 Functions / Decomposition] Decompose $h(x) = \sqrt{3x^2 + 1}$ into $f(g(x))$ with the standard choice.
A: Inner $g(x) = 3x^2 + 1$; outer $f(u) = \sqrt{u}$.
Extra: Evaluating at a number, the square root is the last operation, so it is the outer layer. Recompose to verify.

---

Q: [Ch11 Functions / Inverse Notation] Using $f(x) = 2x + 3$ at $x = 1$, show that $f^{-1}(x) \ne \dfrac{1}{f(x)}$.
A: $f^{-1}(1) = -1$, but $\dfrac{1}{f(1)} = \dfrac{1}{5}$.
Extra: The $-1$ means "undoes", not a power.

---

Q: [Ch11 Functions / Finding Inverses] To invert $f(x) = 2x + 3$, why subtract $3$ before dividing by $2$?
A: Adding $3$ was applied last, so it must be removed first.
Extra: Undo operations outside in, in the reverse of the order they were applied.

---

Q: [Ch11 Functions / One-to-One] What goes wrong if you swap the input and output columns of $y = x^2$ on all reals?
A: Input $4$ would get two outputs, $2$ and $-2$, so the result is not a function.
Extra: Swapping gives a function only when $f$ is one-to-one. Restricting the domain to $x \ge 0$ repairs it.

---

Q: [Ch11 Functions / Inverse Domain] $f(x) = \sqrt{x} + 2$. What is the domain of $f^{-1}$?
A: $[2, \infty)$.
Extra: The domain of $f^{-1}$ is the range of $f$. The formula $(x - 2)^2$ alone would wrongly suggest all reals.

---

Q: [Ch11 Functions / Verifying Inverses] Take $f(x) = x^2$ on all reals and $g(x) = \sqrt{x}$. Why is checking only $f(g(x)) = x$ not enough?
A: That direction passes, but $g(f(-3)) = 3 \ne -3$.
Extra: One composition can pass while the other fails, so verify both. Here $g(f(x)) = \lvert x \rvert$.

---

Q: [Ch11 Functions / Reflection in y = x] Why are $(a, b)$ and $(b, a)$ mirror images in the line $y = x$?
A: Their midpoint lies on $y = x$, and the segment joining them has slope $-1$, perpendicular to $y = x$.
Extra: Midpoint $\left(\tfrac{a+b}{2}, \tfrac{a+b}{2}\right)$; slope $\dfrac{a - b}{b - a} = -1$. So the graph of $f^{-1}$ mirrors the graph of $f$.
