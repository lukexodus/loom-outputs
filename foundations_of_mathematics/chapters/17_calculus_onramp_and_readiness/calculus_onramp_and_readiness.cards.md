---
deck: Learning::foundations_of_mathematics
tags: [weave, ch17]
status: draft
---

Q: [Ch17 / Difference Quotient] In the subtraction $f(x+h)-f(x)$, a term with no $h$ survives. What does that signal?
A: An error upstream, usually a mis-expansion or a dropped parenthesis carrying a minus sign.
Extra: Every $h$-free term in $f(x+h)$ is exactly a term of $f(x)$, so it must cancel. That is what lets you factor $h$ out of the top.

---

Q: [Ch17 / Difference Quotient] $f$ has $x$ in a denominator. Which move do you choose, and why not just expand?
A: Combine the top over a common denominator first, then multiply by $\frac1h$.
Extra: There is nothing to expand. The $h$ in the numerator only becomes visible as a factor once the two fractions are merged into one.

---

Q: [Ch17 / Difference Quotient] Contrast: for a polynomial versus a difference of square roots, how does the way you expose the factor $h$ differ?
A: A polynomial gets expanded, subtracted, and factored. Square roots get multiplied top and bottom by the conjugate.
Extra: The conjugate turns the difference of roots into a difference of radicands, which contains $h$ as a plain factor. Conjugating only the top changes the value.

---

Q: [Ch17 / Difference Quotient] Why is cancelling $h$ against one term of a sum like $\frac{2xh+h^2}{h}\to 2x+h^2$ wrong, while cancelling it from $h(2x+h)$ is fine?
A: Only a common factor of the whole numerator can cancel. Cancelling inside a sum changes the value.
Extra: The valid cancellation also carries the condition $h\neq0$, which is why the final result is stated for $h\neq0$.

---

Q: [Ch17 / Difference Quotient] Your simplified quotient for $f(x)=x^2$ is $2x+h$. What two-number check would catch a slip, using $x=1,h=2$?
A: Compute the original quotient directly: $\frac{f(3)-f(1)}{2}=\frac{9-1}{2}=4$. Then check that $2(1)+2=4$ agrees.
Extra: Because it recomputes from the definition rather than reusing your algebra, it is an independent check.

---

Q: [Ch17 / Limits as Approach] Why can the value $f(a)$ not affect $\lim_{x\to a}f(x)$?
A: The limit only looks at outputs for inputs near $a$ but not equal to $a$, so the point itself is never consulted.
Extra: That is why a function with a hole or with a wrongly redefined value at $a$ keeps the same limit.

---

Q: [Ch17 / Limits as Approach] Contrast the three behaviors that mean "no limit": a jump, unbounded growth, and oscillation. What do they share?
A: In each, the outputs fail to settle toward a single number from both sides.
Extra: A jump disagrees between left and right. Unbounded growth passes every number. Oscillation keeps cycling. In all three, no single number is approached.

---

Q: [Ch17 / Limits as Approach] What three conditions together define continuity at $a$?
A: The value $f(a)$ exists, the limit as $x\to a$ exists, and the two are equal.
Extra: Each failure has its own picture: a hole is a missing value, a jump is a missing limit, and a displaced point is a mismatch.

---

Q: [Ch17 / Limits as Approach] A student says "a limit can never be reached, so $f(x)$ never equals the limit." Where is the flaw?
A: The limit describes where outputs head, not whether they hit it. Outputs may equal the limit, as with a constant function, or may not.
Extra: The definition makes no claim about outputs equalling the limit, so "never reached" is an extra assumption.

---

Q: [Ch17 / Evaluating Limits] Substitution into $\lim_{x\to a}$ gives a nonzero number over $0$. What does this tell you, and what is your next move?
A: There is no finite limit. Examine the left and right sides separately to see whether each grows without bound and whether they agree.
Extra: A shrinking denominator with a nonzero top makes outputs grow in size, so no finite number is approached.

---

Q: [Ch17 / Evaluating Limits] Contrast the forms $\frac{k}{0}$ ($k\neq0$) and $\frac00$ on substitution. Why do they call for different responses?
A: $\frac{k}{0}$ means no finite limit. $\frac00$ means substitution stalled and tells you nothing yet, so you rewrite and substitute again.
Extra: Treating $\frac00$ as "does not exist" confuses a failed method with a failed limit.

---

Q: [Ch17 / Evaluating Limits] Why is "$\frac00=1$" or "$\frac00=0$" invalid as a general rule?
A: Different $\frac00$ forms give different limits, so no single value fits.
Extra: $\frac{3x}{x}\to3$ and $\frac{x^2}{x}\to0$ as $x\to0$, and both are $\frac00$ on substitution.

---

Q: [Ch17 / Evaluating Limits] Why does algebraically rewriting a $\frac00$ expression preserve the limit?
A: The rewritten expression equals the original for every $x\neq a$, and the limit only uses inputs with $x\neq a$.
Extra: The two expressions can differ at $x=a$ itself, such as a hole, without changing the limit.

---

Q: [Ch17 / Evaluating Limits] Apply: for $\lim_{x\to2}\frac{x^2-4}{x-2}$, which factor is cancelled, and what must you justify?
A: Factor the top as $(x-2)(x+2)$ and cancel $(x-2)$, justified because $x-2\neq0$ when $x\neq2$. The limit is $4$.
Extra: Finish by checking a table of values on both sides of $2$ to confirm the outputs approach $4$.

---

Q: [Ch17 / Secant to Tangent] Why can't you set $h=0$ in $\frac{f(a+h)-f(a)}{h}$ to find $f'(a)$?
A: At $h=0$ the quotient is $\frac00$. You must simplify with $h\neq0$ first, then let $h\to0$.
Extra: Cancelling $h$ is legal only because the limit never uses $h=0$, which is what leaves a quotient with a meaningful limit.

---

Q: [Ch17 / Secant to Tangent] Contrast average rate of change and instantaneous rate of change in terms of the difference quotient.
A: Average rate is the secant slope for a fixed window $h$. Instantaneous rate is the limit of that slope as $h\to0$, the tangent slope $f'(a)$.
Extra: The first needs two points. The second needs the whole limiting process.

---

Q: [Ch17 / Secant to Tangent] For $f(x)=x^2$, why does the quotient simplify to $2a+h$, and what follows?
A: Expanding gives $\frac{2ah+h^2}{h}=2a+h$ for $h\neq0$. Letting $h\to0$ gives $f'(a)=2a$.
Extra: The leftover $h$ in $2a+h$ is the error from using a window of width $h$, and the limit removes it.

---

Q: [Ch17 / Secant to Tangent] Apply: a square tile has area $A=s^2$. What is $\frac{dA}{ds}$ at $s=3$ m, with units?
A: $2s=6\ \text{m}^2/\text{m}$.
Extra: Units are output per input, so it means area grows by about $6\ \text{m}^2$ per metre of side length at that size.

---

Q: [Ch17 / Secant to Tangent] Why is $\frac{dy}{dx}$ not a fraction you can cancel like ordinary numerator and denominator?
A: It is a single symbol for the limit $\lim_{h\to0}\frac{f(a+h)-f(a)}{h}$, not a ratio of independent quantities.
Extra: Treating it as a fraction ignores that both parts shrink to zero in the limiting process.

---

Q: [Ch17 / Secant to Tangent] Why does a straight-line graph give a difference quotient that does not depend on $h$?
A: A straight line has the same slope between any two of its points, so every secant is the line itself.
Extra: A bending graph changes slope across the window, so the quotient depends on $h$ and the limit is needed.

---

Q: [Ch17 / Secant to Tangent] A tangent line is defined by slope as a limit. Why is "meets the curve exactly once" a bad definition?
A: Tangent lines can meet a curve elsewhere, and non-tangent lines can meet it only once.
Extra: The tangent to $y=x^3-3x$ at $(1,-2)$ also meets the curve at $(-2,-2)$. A vertical line meets $y=x^2$ once without being tangent.

---

Q: [Ch17 / Secant to Tangent] What must hold about left and right secant slopes for a single tangent slope to exist at $a$?
A: The slopes from the left and from the right must approach the same number.
Extra: If they disagree, as at a corner, there is no single local direction, so no tangent slope.

---

Q: [Ch17 / Accumulation and Area] Why does the right-endpoint sum overestimate for a rising function while the left-endpoint sum underestimates?
A: On each strip a rising function is largest at the right edge and smallest at the left edge, so right heights are too tall and left heights too short.
Extra: For a falling function the labels swap. A function that rises then falls breaks the rule.

---

Q: [Ch17 / Accumulation and Area] Why does $R_n-L_n=[f(b)-f(a)]\Delta x$ shrink to $0$ as $n\to\infty$?
A: The gap depends on $\Delta x=\frac{b-a}{n}$, which goes to $0$ while $f(b)-f(a)$ stays fixed.
Extra: Both estimates are squeezed toward the same number, which is why the limit exists for such functions.

---

Q: [Ch17 / Accumulation and Area] Contrast a single rectangle sum with the area under a curve. Which is exact?
A: Each rectangle sum is an estimate. The area is the limit the sums approach as $n\to\infty$, and that limit is exact.
Extra: "Area can only be approximate" confuses the estimates with the number they approach.

---

Q: [Ch17 / Accumulation and Area] How can you cross-check a rectangle-sum limit when the region is a triangle or trapezoid?
A: The limit must equal the area from the geometry formula for that shape.
Extra: This is an independent check, since the geometry formula does not reuse the summation algebra.

---

Q: [Ch17 / Accumulation and Area] Apply: what does the sum $\sum_{i=1}^{n}f(x_i)\Delta x$ mean in plain terms for a speed $f$ over time?
A: Each term is speed times a short time span, giving a small distance. The sum is the total distance estimate.
Extra: Height times width generalizes to rate times input-step giving an accumulated quantity.

---

Q: [Ch17 / Capstone] Why does recording excluded values or the domain first help catch extraneous solutions?
A: Candidates that violate the recorded restrictions can be rejected on the spot, before they look like valid answers.
Extra: Operations such as squaring or multiplying by an expression can introduce solutions that the original equation never allowed.

---

Q: [Ch17 / Capstone] Why is an independent check, not a rerun of your own arithmetic, the right way to verify an answer?
A: A check that follows the same path repeats the same mistake, while a second route, substitution, or table of values can expose it.
Extra: Independence is what gives the check evidential value. Agreement along the same path proves nothing.

---

Q: [Ch17 / Capstone] Contrast reading a worked solution with producing one. What does each show about readiness?
A: Reading shows you can follow the moves. Producing one unaided shows you can choose them.
Extra: Readiness is evidence of unaided production, so the capstone requires doing problems without references.

---

Q: [Ch17 / Capstone] Why does asking "where is the unknown, what is the last operation, what breaks under substitution?" lead to a method?
A: These questions identify the problem's structure, and structure determines which moves are valid and efficient.
Extra: A $\frac00$ on substitution points to factoring or a conjugate, while a denominator pointing to a restricted domain is recorded first.

---

Q: [Ch17 / Capstone] A problem fits more than one structure. What criterion decides which method is acceptable?
A: Any method that keeps every move reversible, or that checks for extraneous roots, is acceptable.
Extra: The aim is a reliable result, so reversibility or an explicit check matters more than which route you take.

---

Q: [Ch17 / Transfer] You see $f(x)=\sqrt{x}$ and must form the difference quotient. Which move do you choose, and what do you get for the top after applying it?
A: Multiply top and bottom by the conjugate $\sqrt{x+h}+\sqrt{x}$, so the top becomes $(x+h)-x=h$.
Extra: The $h$ then cancels from the top and bottom for $h\neq0$, leaving $\frac{1}{\sqrt{x+h}+\sqrt{x}}$ and a limit of $\frac{1}{2\sqrt{x}}$.

---

Q: [Ch17 / Transfer] How does the difference-quotient algebra in the first unit feed the tangent-slope definition in the unit on secants?
A: The simplified quotient is the secant slope for width $h$, and letting $h\to0$ in it gives the tangent slope.
Extra: The algebra's job is to expose the factor $h$ so that the limit is no longer $\frac00$.
