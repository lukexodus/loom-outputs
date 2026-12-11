---
deck: Learning::foundations_of_mathematics
tags: [weave, ch10]
status: draft
---

Q: [Ch10 / Pythagorean Theorem: Proof] In the proof that cuts a square of side $a+b$ two ways, why does the result have to be $c^2 = a^2+b^2$?
A: Both arrangements fill the same big square with the same four right triangles. So the leftover regions, $c^2$ in one and $a^2+b^2$ in the other, must have equal area.
Extra: Equal totals minus equal pieces leave equal remainders. The triangle angle sum is what gives the tilted middle region its $90^\circ$ corners, which makes it a square of area $c^2$.

---

Q: [Ch10 / Pythagorean Theorem: Misconception] Why is $a+b \neq c$ for the sides of a right triangle?
A: $(a+b)^2 = a^2+b^2+2ab = c^2+2ab$, which is greater than $c^2$.
Extra: The extra $2ab$ term is positive for real side lengths, so the sum of the legs always exceeds the hypotenuse.

---

Q: [Ch10 / Converse: Why it works] Why does $a^2+b^2=c^2$, with $c$ the longest side, guarantee a right angle?
A: A right triangle with legs $a$ and $b$ has hypotenuse $c$. That gives two triangles with the same three side lengths, so they are similar with every ratio equal to $1$, and their angles match, including the $90^\circ$ angle.
Extra: Same three sides means same shape, which means same angles.

---

Q: [Ch10 / Theorem vs Converse] You know all three side lengths of a triangle and want to know whether it contains a right angle. Do you use the theorem or the converse?
A: The converse. Check whether $a^2+b^2=c^2$ with $c$ the longest side.
Extra: The theorem starts from a known right angle and finds a missing side. The converse starts from the sides and decides whether the angle is right.

---

Q: [Ch10 / Pythagorean Theorem: Boundary] Is a triangle with sides $2, 3, 4$ a right triangle?
A: No. $2^2+3^2 = 13$ and $4^2 = 16$, and $13 \neq 16$.
Extra: $a^2+b^2=c^2$ holds only when there is a right angle. When the test fails, the triangle is not right.

---

Q: [Ch10 / Converse: Boundary] In a converse test, which side has to play the role of $c$?
A: The longest side.
Extra: The hypotenuse is opposite the right angle and is always the longest side, so putting any other side in the $c$ slot makes the test meaningless.

---

Q: [Ch10 / Pythagorean Theorem: Application] A right triangle has hypotenuse $10$ and one leg $6$. Find the other leg.
A: $8$, from $\sqrt{100-36}=\sqrt{64}$.
Extra: $x^2=64$ has the solutions $\pm 8$, but a length has to be positive, so take the positive root.

---

Q: [Ch10 / Distance Formula: Origin] Why is the distance formula an application of the Pythagorean theorem?
A: The horizontal and vertical changes between two points are the legs of a right triangle, and the segment joining the points is its hypotenuse.
Extra: The horizontal and vertical legs meet at a right angle, and that right angle is what allows the theorem to be used.

---

Q: [Ch10 / Distance Formula: Symmetry] Why does $d$ come out the same whether you subtract $(x_2-x_1)$ or $(x_1-x_2)$?
A: Squaring gives the same result either way, since $(x_2-x_1)^2 = (x_1-x_2)^2$.
Extra: Squaring removes the sign, which is why direction and point order don't affect distance.

---

Q: [Ch10 / Distance Formula: Application] Find the distance between $(1, 2)$ and $(4, 6)$.
A: $5$
Extra: The changes are $3$ and $4$, which gives a $3$-$4$-$5$ right triangle: $\sqrt{9+16}=5$.

---

Q: [Ch10 / Midpoint: Application] Find the midpoint of $(-2, 5)$ and $(6, 1)$.
A: $(2, 3)$
Extra: Averaging the coordinates is the same as starting at one point and going half of each change, so the midpoint is halfway in both $x$ and $y$.

---

Q: [Ch10 / Circle Equation: Meaning] Why does $(x-h)^2+(y-k)^2=r^2$ describe a circle?
A: It says the squared distance from $(x,y)$ to $(h,k)$ equals $r^2$, so every point on the graph is exactly $r$ away from the center.
Extra: The circle equation is the distance formula with the distance held fixed at $r$.

---

Q: [Ch10 / Circle Equation: Reading the center] What are the center and radius of $(x+3)^2+(y-2)^2=25$?
A: Center $(-3, 2)$, radius $5$.
Extra: $x+3 = x-(-3)$. The minus signs in the standard form measure change from the center, so the signs you see in the equation are the opposite of the center's coordinates.

---

Q: [Ch10 / Circle Equation: Boundary $c=0$] What is the graph of $(x-1)^2+(y+2)^2=0$?
A: The single point $(1, -2)$.
Extra: A sum of two squares equals $0$ only when both squares are $0$. You can think of it as a circle of radius $0$.

---

Q: [Ch10 / Circle Equation: Boundary $c<0$] What is the graph of $(x-h)^2+(y-k)^2=-4$?
A: Nothing. The graph has no points.
Extra: A sum of squares can never be negative, so no point satisfies the equation.

---

Q: [Ch10 / Circumference: Why $\pi$ is constant] Why is $C/d$ the same number, $\pi$, for every circle?
A: All circles are similar, so scaling the diameter scales the circumference by the same factor.
Extra: Similar figures keep the same length ratios. This is why one constant works in $C=\pi d=2\pi r$.

---

Q: [Ch10 / Circle Area: Boundary] A circle has diameter $10$ cm. What is its area?
A: $25\pi\ \text{cm}^2$
Extra: The area formula uses the radius, so halve the diameter first. Putting $10$ into $\pi r^2$ gives $100\pi$, which is $4$ times too large.

---

Q: [Ch10 / Scaling: Application] Every length of a solid is multiplied by $3$. By what factor do its surface area and volume change?
A: Surface area $\times 9$, volume $\times 27$.
Extra: Count the length factors. Area has two, so $k^2$. Volume has three, so $k^3$.

---

Q: [Ch10 / Scaling: Misconception] Pizza B has twice the diameter of pizza A. How many times as much pizza is B?
A: $4$ times.
Extra: Area grows with $k^2$, not $k$, so doubling the lengths gives $\times 4$ the area, not $\times 2$.

---

Q: [Ch10 / Cone vs Cylinder] A cylinder has volume $90\ \text{cm}^3$. What is the volume of a cone with the same base radius and height?
A: $30\ \text{cm}^3$
Extra: A cone holds exactly $\tfrac13$ of the matching cylinder: $\tfrac13\pi r^2h$ versus $\pi r^2h$.

---

Q: [Ch10 / Sphere: Volume vs Surface Area] Why does sphere volume involve $r^3$ while sphere surface area involves $r^2$?
A: Volume is three-dimensional and has three length factors. Surface area is two-dimensional and has two.
Extra: The units follow the same pattern: volume in $\text{cm}^3$, surface area in $\text{cm}^2$.

---

Q: [Ch10 / Trapezoid Area: Application] A trapezoid has parallel sides $4$ and $10$ and height $5$. Find its area.
A: $35$
Extra: $\tfrac12(a+c)h$ is the average of the parallel sides times the height: $7 \times 5 = 35$.
