---
deck: Learning::foundations_of_mathematics
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Coordinate Plane] A student plots five solutions of an equation and says "the graph is those five dots." What is wrong?
A: Dots are only samples; every pair that satisfies the equation is on the graph, plotted or not.
Extra: The equation decides membership, so the graph usually has infinitely many points beyond the ones drawn.

---

Q: [Ch5 / Coordinate Plane] A graph of height versus time shows a hill-shaped curve. Does the ball or person actually travel over a hill?
A: Not necessarily; each point records a (time, height) pair, and the axes are quantities, not physical directions.
Extra: Reading a graph as a picture of the scene confuses "height at a time" with "path through space."

---

Q: [Ch5 / Coordinate Plane] Why does finding an x-intercept reduce to solving a one-unknown equation?
A: Any point on the x-axis has $y = 0$, so substituting $y = 0$ leaves an equation in $x$ alone.
Extra: The y-intercept works the same way with $x = 0$.

---

Q: [Ch5 / Coordinate Plane] Substituting $y = 0$ into a line's equation gives the false statement $0 = 3$. What does that tell you about the graph?
A: The line has no x-intercept; it never crosses the x-axis.
Extra: No value of $x$ can make a false statement true, so no point of the form $(x, 0)$ is a solution.

---

Q: [Ch5 / Coordinate Plane] Contrast: how do you find the x-intercept versus the y-intercept of a graph from its equation?
A: x-intercept: set $y = 0$ and solve for $x$. y-intercept: set $x = 0$ and solve for $y$.
Extra: Each intercept lies on one axis, and the axis you sit on forces the *other* coordinate to be 0.

---

Q: [Ch5 / Similar Triangles] Why do two matching angles in two triangles guarantee the triangles are similar?
A: The angle sum is $180^\circ$, so the third angles are forced to match too, giving the same shape.
Extra: Same shape means one scale factor $k$ turns every side into its corresponding side.

---

Q: [Ch5 / Similar Triangles] In similar triangles, why is the ratio of two sides *within* one triangle equal to the ratio of the corresponding sides in the other?
A: Every side is multiplied by the same $k$, and $k$ cancels in the ratio: $\frac{ka}{kb} = \frac{a}{b}$.
Extra: This within-triangle ratio is exactly what later becomes slope.

---

Q: [Ch5 / Similar Triangles] A triangle has sides 3, 4, 5. A student adds 2 to every side to get 5, 6, 7 and calls it similar. Why is that wrong?
A: Similarity requires multiplying all sides by one $k$; adding changes short sides proportionally more than long ones.
Extra: Check: $5/3 \neq 6/4 \neq 7/5$, so no single scale factor exists.

---

Q: [Ch5 / Similar Triangles] Triangle 1 has sides 6 and 9; the corresponding side of a similar triangle is 4 for the 6. What is the other side, and how do you know?
A: $6$; the scale factor is $k = \frac{4}{6} = \frac{2}{3}$, and $9 \cdot \frac{2}{3} = 6$.
Extra: Pair sides by position, find $k$ from the known pair, then apply it to the rest.

---

Q: [Ch5 / Slope] What does slope $m$ mean in words, and what form lets you use it to predict?
A: Output change per 1 unit of input; predict with $\Delta y = m \cdot \Delta x$.
Extra: Its units are output units per input unit, such as L/min or °F per °C.

---

Q: [Ch5 / Slope] Why does a straight line have exactly one slope, while a curve does not?
A: On a line the tilt is the same everywhere, so every slope triangle is similar and rise/run is constant; on a curve the tilt changes, so the ratio depends on which two points you pick.
Extra: The chain is: same tilt, plus the right angle and the angle sum, gives similar triangles and equal ratios.

---

Q: [Ch5 / Slope] Contrast: a student says "slope is rise over run" and another says "run over rise." Which fits "output change per unit of input," and why?
A: Rise over run; "per input" puts the input change in the denominator.
Extra: Flipping it answers a different question: input needed per unit of output.

---

Q: [Ch5 / Slope] Line A passes through $(0, 100)$ with slope $0$; line B passes through $(0, 0)$ with slope $2$. Which has the larger slope, and what misconception does this expose?
A: Line B. Slope compares changes between points, not the height of the line.
Extra: A line can be high and flat, so height is one output value, not a rate.

---

Q: [Ch5 / Slope] Why can't you find the rate by dividing total output by total input whenever you like?
A: That only equals the slope if the output was 0 when the input was 0; rates use *changes* in output and input.
Extra: With a nonzero start, e.g. $y = 5 + 2x$, $y/x$ changes with $x$ while the slope stays $2$.

---

Q: [Ch5 / Slope] A road has a 7% grade. What is its slope as a number, and as a rise/run ratio?
A: $m = 0.07 = \frac{7}{100}$, meaning 7 units of rise per 100 units of run.
Extra: Percent grade is just slope written as a percentage.

---

Q: [Ch5 / Slope] Why is the slope of a vertical line undefined, while a horizontal line has slope $0$?
A: Vertical has run $0$, so $\frac{\Delta y}{0}$ divides by zero; horizontal has rise $0$, so $\frac{0}{\Delta x} = 0$.
Extra: Two points with equal $x$-values signal a vertical line $x = c$.

---

Q: [Ch5 / Equations of Lines] You are given two points and asked for the line's equation. What do you do first, and why must the subtraction order be consistent?
A: Compute the slope $\frac{y_2 - y_1}{x_2 - x_1}$ using the same order on top and bottom, then substitute into point-slope with either point.
Extra: Mixing the order flips one sign and gives $-m$ instead of $m$.

---

Q: [Ch5 / Equations of Lines] Why does it not matter which of the two given points you use as the anchor in point-slope form?
A: Both points lie on the same line, so both give the same line; the slope is identical between any two of its points.
Extra: After rearranging, both versions simplify to the same $y = mx + b$.

---

Q: [Ch5 / Equations of Lines] Contrast: what does $b$ in $y = mx + b$ represent versus the x-intercept, and how do you get each?
A: $b$ is the $y$-value at $x = 0$ (set $x = 0$); the x-intercept is the $x$-value at $y = 0$ (set $y = 0$).
Extra: In a real setting, $b$ is the starting amount and $m$ carries the rate's units.

---

Q: [Ch5 / Equations of Lines] A line is parallel to $y = 3x + 1$ and passes through $(2, 0)$. Write its equation.
A: $y = 3(x - 2)$, i.e. $y = 3x - 6$.
Extra: Parallel means copy the slope; the new point sets a different $b$.

---

Q: [Ch5 / Equations of Lines] A line is perpendicular to $y = 3x + 1$. What slope does it have, and what is the invariant behind that?
A: $-\frac{1}{3}$, because perpendicular slopes multiply to $-1$.
Extra: Flip the fraction and change the sign.

---

Q: [Ch5 / Equations of Lines] How do you read the slope from $2x + 4y = 8$?
A: Solve for $y$: $y = -\frac{1}{2}x + 2$, so the slope is $-\frac{1}{2}$.
Extra: The coefficient of $x$ in standard form is not the slope until $y$ is isolated.

---

Q: [Ch5 / Equations of Lines] Writing point-slope for the point $(-1, 4)$ with slope $2$, a student writes $y - 4 = 2(x - 1)$. What went wrong and what is correct?
A: The sign slip: $x - (-1) = x + 1$, so it should be $y - 4 = 2(x + 1)$.
Extra: Writing parentheses around the negative coordinate prevents this error.

---

Q: [Ch5 / Equations of Lines] Rewriting $y - 3 = 2(x + 5)$, a student gets $y - 3 = 2x + 5$. What is the mistake?
A: The slope was multiplied by only one term; it must distribute to both: $2x + 10$.
Extra: The check is substitution: the original anchor point must still satisfy your rearranged equation.

---

Q: [Ch5 / Systems] When should you lean toward substitution versus elimination?
A: Substitution when a variable is already isolated or has coefficient $\pm 1$; elimination when coefficients match, are opposites, or are easy multiples.
Extra: Both reduce the system to one unknown, so choose whichever needs less rearranging.

---

Q: [Ch5 / Systems] After solving a system, you get $x = 3$. Why is the problem not finished?
A: A solution is an ordered pair, so you still need $y$, and the pair must check in both original equations.
Extra: Recall line: reduce to one unknown, recover the other, check both.

---

Q: [Ch5 / Systems] Why do you keep an original equation beside a newly created one during elimination?
A: Two conditions are needed to pin down two unknowns, and the combined equation alone carries only part of that information.
Extra: The new equation is one piece of an equivalent system, not the system itself.

---

Q: [Ch5 / Systems] A pair satisfies one equation of a system but not the other. Is it a solution?
A: No; a solution must satisfy all equations in the system at once.
Extra: Geometrically, it lies on one line but not at the intersection.

---

Q: [Ch5 / Systems] Solve: $y = 2x + 1$ and $3x + y = 11$. What is the solution, and how do you verify it?
A: $(2, 5)$: substituting gives $3x + 2x + 1 = 11$, so $x = 2$ and $y = 5$; both equations check.
Extra: Substitute the pair into *each* original equation, not just one.

---

Q: [Ch5 / Counting Solutions] Why do two lines with different slopes meet exactly once?
A: The vertical gap between them changes steadily, so it passes through zero at exactly one $x$-value.
Extra: Different slopes give one solution (intersecting lines).

---

Q: [Ch5 / Counting Solutions] Why does having the same slope not settle the number of solutions?
A: The gap between the lines is constant, so the intercepts decide whether it is always zero (coincident) or never zero (parallel).
Extra: Same slope with different $b$ gives no solution; same slope with the same $b$ gives infinitely many.

---

Q: [Ch5 / Counting Solutions] Contrast: after valid solving steps you reach $0 = 0$ in one case and $0 = 18$ in another. What does each mean?
A: $0 = 0$ means coincident lines (infinitely many solutions); $0 = 18$ means parallel lines (no solution).
Extra: A true statement holds for every $x$; a false one holds for none.

---

Q: [Ch5 / Counting Solutions] Are $2x + 4y = 8$ and $y = -\frac{1}{2}x + 2$ different lines?
A: No, they are the same line (coincident), so the system has infinitely many solutions.
Extra: Rearrange into $y = mx + b$ before comparing; different-looking equations can describe one line.

---

Q: [Ch5 / Counting Solutions] Transfer: what habit lets you classify a system's solution count before solving anything?
A: Rewrite both as $y = mx + b$, compare $m$, then compare $b$ only if the $m$ values match.
Extra: Different $m$ gives one solution; same $m$, different $b$ gives none; same $m$ and same $b$ gives infinitely many.

---

Q: [Ch5 / Counting Solutions] A system has one vertical line $x = 2$ and one line with slope $3$. How many solutions, and why can't you compare slopes?
A: Exactly one; a vertical line has no slope, so compare $x$-values instead, and the slanted line crosses $x = 2$ once.
Extra: Two vertical lines compare by $x$-value: equal means coincident, unequal means parallel.
