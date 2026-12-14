---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Derivative at a point] Why is the $0/0$ in the difference quotient at $h=0$ not a dead end?
A: The limit asks what the quotient approaches as $h \to 0$, not its value at $h = 0$. Algebra cancels the $h$ first, which leaves a quotient that is well-behaved near $0$.
Extra: The quotient is undefined at $h=0$ but has a clean limiting value, which is why the algebra step comes before the limit.

---

Q: [Ch2 / Derivative at a point] Why does shrinking $h$ turn a secant line into the tangent line?
A: The second point slides along the curve toward $(a, f(a))$, so the secant pivots about the fixed point. The tangent is the limiting position of that pivoting line.
Extra: Defining the tangent as the limit of secants avoids the false idea that a tangent is a line that "touches once."

---

Q: [Ch2 / Derivative at a point] What algebraic move removes the $0/0$ for $\sqrt{x}$, and why does it work?
A: Multiply by the conjugate $\sqrt{a+h}+\sqrt{a}$. The numerator becomes $(a+h)-a = h$, which cancels the denominator's $h$.
Extra: This gives $\dfrac{1}{\sqrt{a+h}+\sqrt{a}} \to \dfrac{1}{2\sqrt{a}}$.

---

Q: [Ch2 / Derivative at a point] Why does $\frac{d}{dx}\sqrt{x}=\frac{1}{2\sqrt{a}}$ require $a>0$?
A: At $a=0$ the quotient is $\sqrt{h}/h = 1/\sqrt{h} \to \infty$, a vertical tangent. For $x<0$, $\sqrt{x}$ is undefined, so no two-sided limit exists.
Extra: Boundary rule: the two-sided limit must exist and be finite.

---

Q: [Ch2 / Derivative at a point] Use the definition to find $f'(a)$ for $f(x)=1/x$. What trick clears the $0/0$?
A: Use a common denominator: $\dfrac{1}{a+h}-\dfrac{1}{a}=\dfrac{-h}{a(a+h)}$. The $h$ cancels, leaving $-\dfrac{1}{a(a+h)} \to -\dfrac{1}{a^2}$, for $a \neq 0$.
Extra: Choose the algebra tool by function type: expand for $x^2$, common denominator for $1/x$, conjugate for $\sqrt{x}$.

---

Q: [Ch2 / Derivative at a point] You know $f(a)$ and $f'(a)$. What is the tangent line, and what is it at $a=3$ for $f(x)=x^2$?
A: $y = f(a) + f'(a)(x-a)$. For $x^2$ at $a=3$: $y = 9 + 6(x-3)$.
Extra: It is the line through the point with the limiting secant slope.

---

Q: [Ch2 / Bridge to many inputs] For $g(x,y)=x^2+y$ at $(3,4)$, why does the $y$-term vanish when you change only $x$?
A: With $y$ held fixed, $y$ is a constant, so it cancels in $g(3+h,4)-g(3,4)$. That leaves $\frac{(3+h)^2-9}{h}=6+h \to 6$.
Extra: This is the same reason $\frac{d}{dx}5=0$: a quantity that doesn't change contributes no rise.

---

Q: [Ch2 / Bridge to many inputs] For $g(x,y)=x^2+y$ at $(3,4)$, the one-input slopes are $6$ and $1$. What will later chapters call the list $(6,1)$?
A: The gradient: the one-input slopes collected into a single list.
Extra: Each entry comes from the same single-variable difference quotient with the other inputs frozen.

---

Q: [Ch2 / Derivative as a function] A problem says "derive" or "prove" a derivative formula. Why can't you just cite the power rule?
A: These words require the difference quotient. The power rule is the result being established, so citing it would be circular.
Extra: "Slope at any input" means find $f'(x)$; "derive" or "prove" means go back to the limit definition.

---

Q: [Ch2 / Derivative as a function] Why is $\frac{d}{dx}5=0$ and not $5$?
A: The height never changes, so every secant rise is $0$ and every quotient is $0$.
Extra: The derivative measures change, not size.

---

Q: [Ch2 / Power rule] Contrast $\frac{d}{dx}x^3$ with $\frac{d}{dx}2^x$. Why does the power rule apply to one and not the other?
A: The power rule needs the variable in the base and a fixed exponent. In $2^x$ the variable is in the exponent, so $x\,2^{x-1}$ is wrong.
Extra: Check where the input variable sits before reaching for $n x^{n-1}$.

---

Q: [Ch2 / Power rule] In expanding $(x+h)^4$ for the derivative of $x^4$, which term survives to give $4x^3$, and why do the others not matter?
A: $4x^3h$ survives. Subtracting $x^4$ removes the first term. After dividing by $h$, the terms $6x^2h^2$, $4xh^3$ and $h^4$ still contain $h$ and vanish in the limit.
Extra: The shortcut $(x+h)^4 = x^4+h^4$ drops the middle terms and so drops the answer.

---

Q: [Ch2 / Linearity] Contrast a constant multiplier with a constant term in $\frac{d}{dx}(3x^2+7)$.
A: The multiplier $3$ stays, giving $3\cdot 2x$. The constant term $7$ becomes $0$. Result: $6x$.
Extra: A multiplier scales the rise; a standalone constant adds no change.

---

Q: [Ch2 / Linearity] Why is differentiating the factors of $(x+1)(x+2)$ separately wrong, and what is the fix at this stage?
A: Separately you get $1\cdot 1 = 1$, which is wrong. Expand to $x^2+3x+2$ and differentiate term by term: $2x+3$.
Extra: A product's change involves both factors changing together, so differentiating them separately drops that interaction.

---

Q: [Ch2 / Derivative as a function] Why must the final derivative expression contain no $h$?
A: $h$ is the dummy step variable that the limit eliminates. If $h$ remains, the limit step wasn't completed.
Extra: The sequence is: set up, expand, subtract, divide by $h$, then take the limit.

---

Q: [Ch2 / Local linearity] Use $f(a+h)\approx f(a)+f'(a)h$ to estimate $\sqrt{4.1}$.
A: With $a=4$, $h=0.1$, $f'(4)=\tfrac14$: $\sqrt{4.1}\approx 2+0.25(0.1)=2.025$.
Extra: The true value is about $2.02485$, so the error is tiny because $h$ is small and $a$ is nearby.

---

Q: [Ch2 / Local linearity] Why isn't "the error $E(h)\to 0$" enough to show a line approximates $f$ well at $a$? What stronger test is used?
A: Any continuous function has error $\to 0$ as $h \to 0$, even against a poor line. Differentiability requires $E(h)/h \to 0$: the error must shrink faster than the step.
Extra: Only the tangent slope makes the error vanish at this faster rate.

---

Q: [Ch2 / Local linearity] For $f(x)=x^2$ at $a$, why does halving the step quarter the error rather than halve it?
A: The linear-approximation error is exactly $E(h)=h^2$, so $E(h/2)=h^2/4$.
Extra: Error equals slope mismatch times step. The mismatch itself shrinks with $h$, which makes the error quadratic.

---

Q: [Ch2 / Local linearity] Why is the linear-approximation guarantee only local?
A: The guarantee is that $E(h)/h\to 0$ as $h\to 0$. Far from $a$, the slope mismatch accumulates over a larger step and the error grows.
Extra: A tangent line is accurate near the point of tangency, not everywhere along the curve.

---

Q: [Ch2 / Local linearity] How do $dy$ and $\Delta y$ differ, and when are they close?
A: $dy=f'(x)\,dx$ is the change along the tangent line; $\Delta y$ is the actual change in $f$. They are close when $dx$ is small.
Extra: Treating $dy/dx$ as "tiny ÷ tiny" is a misconception. The derivative is a limit, and $dy$ and $\Delta y$ are different quantities.

---

Q: [Ch2 / When derivatives fail] Contrast a corner with a vertical tangent in terms of one-sided slopes.
A: A corner has two different finite one-sided slopes. A vertical tangent has the same infinite slope from both sides.
Extra: $|x|$ at $0$ is a corner with slopes $\pm 1$. $x^{1/3}$ at $0$ is a vertical tangent with slope $+\infty$ on both sides.

---

Q: [Ch2 / When derivatives fail] How does a cusp differ from a vertical tangent, and what is an example?
A: Both have infinite slopes, but a cusp has opposite infinities on the two sides, while a vertical tangent has the same infinity on both sides. $x^{2/3}$ at $0$ is a cusp.
Extra: For $x^{2/3}$ the slope is $\tfrac{2}{3}x^{-1/3}$, which is $+\infty$ from the right and $-\infty$ from the left.

---

Q: [Ch2 / When derivatives fail] Why does differentiability at $a$ force continuity at $a$?
A: $f(a+h)-f(a)=\frac{f(a+h)-f(a)}{h}\cdot h \to f'(a)\cdot 0 = 0$. A finite slope times a vanishing run gives a vanishing rise.
Extra: The contrapositive: any discontinuity, such as a jump, rules out a derivative there.

---

Q: [Ch2 / When derivatives fail] Why is continuity necessary but not sufficient for differentiability?
A: Continuity says the rise vanishes as the run does. Differentiability requires the rise-to-run ratio to settle to one finite number. $|x|$ is continuous at $0$, but its one-sided slopes $\pm1$ disagree.
Extra: The ratio can fail to settle even when the rise vanishes, so the conditions are not equivalent.

---

Q: [Ch2 / When derivatives fail] Why does $|x|$ fail the zoom test at $0$ but pass it everywhere else?
A: At any zoom level $|x|$ stays a V at $0$, so no single line fits. Away from $0$, zooming in shows a straight line.
Extra: Differentiable means locally straight; a corner has no such line at any scale.

---

Q: [Ch2 / When derivatives fail] A function is $x^2$ for $x\le 1$ and $mx+b$ for $x>1$. What are $m$ and $b$ for it to be differentiable at $1$?
A: Matching slopes gives $m=2$. Matching values requires $1=m+b$, so $b=-1$.
Extra: Both conditions are needed. Equal slopes alone do not fix $b$, and equal values alone do not remove a corner.

---

Q: [Ch2 / When derivatives fail] If $f$ is not differentiable at $0$, is it non-differentiable everywhere?
A: No. Differentiability is a statement about one point, and $|x|$ is differentiable at every point except $0$.
Extra: The next chapter's combining rules assume the derivative exists at the point where they are applied.
