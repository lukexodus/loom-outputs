---
deck: Learning::foundations_of_mathematics
tags: [weave, ch14]
status: draft
---

Q: [Ch14 / Right-Triangle Ratios] Why does $\sin\theta$ depend only on $\theta$ and not on the size of the right triangle?
A: Fixing $\theta$ and the right angle fixes the third angle, so all such triangles are similar and their side ratios are equal.
Extra: Scaling changes lengths, never ratios.

---

Q: [Ch14 / Right-Triangle Ratios] Why must $\sin\theta$ and $\cos\theta$ lie strictly between 0 and 1 for an acute $\theta$, while $\tan\theta$ has no upper bound?
A: Each leg is shorter than the hypotenuse, but the opposite leg can be arbitrarily larger than the adjacent leg.
Extra: Sine and cosine divide a leg by the hypotenuse, while tangent divides one leg by the other.

---

Q: [Ch14 / Right-Triangle Ratios] A right triangle has hypotenuse 10 and an acute angle of $35^\circ$. Which ratio gives the side opposite that angle, and what is the expression?
A: Sine, since it contains the known hypotenuse and the wanted opposite side: $\text{opp} = 10\sin 35^\circ$.
Extra: Pick the ratio containing the known side and the wanted side, then multiply to isolate.

---

Q: [Ch14 / Right-Triangle Ratios] Why is $\sin 2\theta = 2\sin\theta$ false? Give a numeric check at $\theta = 20^\circ$.
A: $\sin 40^\circ \approx 0.6428$ but $2\sin 20^\circ \approx 0.6840$.
Extra: Sine is not a linear scaling of its input, so doubling the angle does not double the ratio.

---

Q: [Ch14 / Radians & Unit Circle] Why is one radian the same angle on every circle, regardless of radius?
A: All circles are similar, so the number of radius-lengths of arc in one full turn is the constant $2\pi$ for every circle.
Extra: That is why $\theta = s/r$ is a pure number.

---

Q: [Ch14 / Radians & Unit Circle] A student reads "$\pi$ rad $\approx 3.14^\circ$." What is the error and the correct statement?
A: $\pi$ rad $= 180^\circ$. The 3.14 counts radius-lengths of arc, not degrees.
Extra: $1\text{ rad}\approx 57.3^\circ$, so the numbers differ by a factor of about 57.

---

Q: [Ch14 / Radians & Unit Circle] A circle has radius 5. What arc length is cut off by a central angle of 2 rad?
A: $s = r\theta = 5\cdot 2 = 10$.
Extra: This works only when $\theta$ is in radians.

---

Q: [Ch14 / Radians & Unit Circle] Why does the unit-circle definition ($\cos\theta = x$, $\sin\theta = y$) extend the right-triangle definition rather than replace it?
A: On the unit circle the hypotenuse equals the radius, which is 1, so adjacent/hyp and opposite/hyp reduce to the coordinates $x$ and $y$.
Extra: The coordinate version also works for angles that no triangle can hold.

---

Q: [Ch14 / Radians & Unit Circle] Why are sine and cosine defined for every real number, while the triangle definition covers only acute angles?
A: Any real input gives exactly one walk along the circle, hence exactly one landing point whose coordinates are the outputs.
Extra: Negative inputs walk clockwise, and sine can be zero or negative (for example $\sin\pi = 0$).

---

Q: [Ch14 / Radians & Unit Circle] Evaluate $\sin\frac{13\pi}{2}$ by reducing the angle first. What is the value?
A: $\frac{13\pi}{2} = 6\pi + \frac{\pi}{2}$, so the point is $(0,1)$ and $\sin = 1$.
Extra: Whole turns return to $(1,0)$, so strip multiples of $2\pi$ before locating the angle.

---

Q: [Ch14 / Radians & Unit Circle] On a circle of radius $r$ (not 1), where does the walk of angle $\theta$ land?
A: At $(r\cos\theta,\ r\sin\theta)$.
Extra: A radius of $r$ scales the unit-circle landing point by $r$.

---

Q: [Ch14 / Special Angles] Why is $\sin\frac{\pi}{4} = \frac{\sqrt2}{2}$ and not $\frac{1}{\sqrt2}$?
A: Half a unit square gives legs $\frac{1}{\sqrt2}$ when the hypotenuse is scaled to 1, and rationalizing gives $\frac{\sqrt2}{2}$.
Extra: The two forms are equal, but the rationalized form is the standard one.

---

Q: [Ch14 / Special Angles] In half an equilateral triangle with hypotenuse 1, which leg is opposite $\frac{\pi}{6}$ and which is opposite $\frac{\pi}{3}$?
A: The short leg $\frac12$ is opposite $\frac{\pi}{6}$, and the long leg $\frac{\sqrt3}{2}$ is opposite $\frac{\pi}{3}$.
Extra: The smaller side always sits opposite the smaller angle.

---

Q: [Ch14 / Special Angles] Why does the size of $\sin\theta$ depend only on the reference angle, while its sign depends on the quadrant?
A: Reflecting across an axis gives a congruent triangle, so the size is unchanged, and the quadrant fixes the signs of $x$ and $y$.
Extra: Position gives the sign, and the reference angle gives the size.

---

Q: [Ch14 / Special Angles] Find $\sin\frac{5\pi}{6}$ and $\cos\frac{5\pi}{6}$.
A: The reference angle is $\frac{\pi}{6}$ and the angle is in Quadrant II, so $\sin = \frac12$ and $\cos = -\frac{\sqrt3}{2}$.
Extra: The reference angle is measured to the $x$-axis, never the $y$-axis.

---

Q: [Ch14 / Special Angles] Why is tangent positive in Quadrants I and III only?
A: $\tan = y/x$, which is positive exactly when $x$ and $y$ have the same sign.
Extra: In Quadrants II and IV the signs differ, so tangent is negative.

---

Q: [Ch14 / Special Angles] Why is $\tan\frac{\pi}{2}$ undefined, and why do axis angles have no reference triangle?
A: At axis angles the point is read directly from the circle, and at $\frac{\pi}{2}$ it is $(0,1)$, so $\tan = 1/0$.
Extra: Tangent is undefined wherever $x = 0$.

---

Q: [Ch14 / Special Angles] Show numerically that $\sin(A+B) \ne \sin A + \sin B$ using $A=\frac{\pi}{6}$, $B=\frac{\pi}{3}$.
A: $\sin\frac{\pi}{2} = 1$, but $\frac12 + \frac{\sqrt3}{2} \approx 1.366$.
Extra: Trig functions do not distribute, so combine the angles first.

---

Q: [Ch14 / Graphs] Why does $y=\sin(2x)$ have period $\pi$ rather than $2\pi$?
A: The 2 makes the circle point move twice as fast, so one full turn takes $\frac{2\pi}{2}=\pi$.
Extra: Period is $\frac{2\pi}{B}$, so a bigger $B$ gives a shorter period.

---

Q: [Ch14 / Graphs] What is the phase shift of $y=\sin(2x-\pi)$?
A: $\frac{\pi}{2}$ to the right, because $2x-\pi = 2\left(x-\frac{\pi}{2}\right)$.
Extra: Factor out $B$ before reading the shift $C$.

---

Q: [Ch14 / Graphs] For $y = 3\sin x - 1$, what are the amplitude, midline and range?
A: Amplitude 3, midline $y=-1$, range $[-4, 2]$.
Extra: $A$ rescales the height around the midline $D$, and the midline shifts the whole graph.

---

Q: [Ch14 / Graphs] Contrast inside and outside changes in $y=A\sin(B(x-C))+D$: what does each group do?
A: $B$ and $C$ change the angle fed in (period and shift), while $A$ and $D$ change the height afterward (amplitude and midline).
Extra: Inside changes move the point around the circle, and outside changes rescale the output.

---

Q: [Ch14 / Graphs] What is the period of $y=\cos\!\left(\frac{\pi x}{3}\right)$?
A: $\frac{2\pi}{\pi/3} = 6$.
Extra: Use $\frac{2\pi}{B}$ with $B=\frac{\pi}{3}$.

---

Q: [Ch14 / Graphs] Why does $\tan x$ have vertical asymptotes, and where are they?
A: Where $\cos x = 0$ the height $\sin x$ is nonzero, so the ratio is nonzero over 0. This happens at $x=\frac{\pi}{2}+k\pi$.
Extra: On the unit circle $\sin$ and $\cos$ are never both 0, so holes cannot occur.

---

Q: [Ch14 / Graphs] Why does tangent have period $\pi$ when sine and cosine have period $2\pi$?
A: Adding $\pi$ lands on the opposite point, negating both $x$ and $y$, so the ratio $y/x$ is unchanged.
Extra: Sine and cosine individually change sign after $\pi$, and only their ratio repeats.

---

Q: [Ch14 / Core Identities] Where does $\sin^2\theta+\cos^2\theta=1$ come from, and how do you get $\tan^2\theta+1=\sec^2\theta$ from it?
A: It is the circle equation $x^2+y^2=1$. Dividing by $\cos^2\theta$ gives the tangent form.
Extra: This requires $\cos\theta\neq0$, so state that condition before dividing.

---

Q: [Ch14 / Core Identities] Why can $\cos 2\theta$ be written three ways, and how do you choose among them?
A: Substituting the Pythagorean identity converts $\cos^2\theta-\sin^2\theta$ into $2\cos^2\theta-1$ or $1-2\sin^2\theta$. Choose the form that cancels whatever is already in the expression.
Extra: For example, $1+\cos2\theta = 2\cos^2\theta$.

---

Q: [Ch14 / Core Identities] Why does the cosine difference formula hold, and which formulas follow from it?
A: Rotating the circle preserves chord length, so the chord from $P(\alpha)$ to $P(\beta)$ equals the chord from $P(\alpha-\beta)$ to $(1,0)$. Cofunctions then give the sine sum, and setting $\beta=\alpha$ gives the double-angle formulas.
Extra: One derivation yields the whole family.

---

Q: [Ch14 / Core Identities] If $\cos\theta=-\frac35$ and $\theta$ is in Quadrant II, find $\sin\theta$ and explain how the sign is chosen.
A: $\sin\theta=\frac45$, since the square root gives only $|\sin\theta|=\frac45$ and Quadrant II has $y>0$.
Extra: A square root recovers magnitude only, and the quadrant supplies the sign.

---

Q: [Ch14 / Core Identities] Why is starting a proof of an identity with "assume the two sides are equal" invalid?
A: It assumes the conclusion. Instead transform one side into the other, or transform both sides separately to a common form.
Extra: Valid proofs also hold only where both sides are defined.

---

Q: [Ch14 / Core Identities] What does $\sin^2\theta$ mean, and how does it differ from $\sin(\sin\theta)$?
A: $\sin^2\theta=(\sin\theta)^2$, the square of the output, not a function applied twice.
Extra: This notation is why the Pythagorean identity reads $\sin^2\theta+\cos^2\theta=1$.

---

Q: [Ch14 / Inverse Trig & Equations] Why is $\sin^{-1}x$ not equal to $\frac{1}{\sin x}$?
A: The $-1$ marks the inverse function, which takes a value to an angle, and $\frac{1}{\sin x}$ is the reciprocal $\csc x$.
Extra: The reciprocal is written $(\sin x)^{-1}$ or $\csc x$.

---

Q: [Ch14 / Inverse Trig & Equations] Solve $\sin x=\frac12$ on $[0,2\pi)$. Why does the calculator's answer not suffice?
A: $x=\frac{\pi}{6}$ and $\frac{5\pi}{6}$, because the inverse returns one angle from a fixed range and sine's partner is $\pi-\alpha$.
Extra: Cosine's partner is $-\alpha$ and tangent's is $\alpha+\pi$. Then add periods and trim to the interval.

---

Q: [Ch14 / Inverse Trig & Equations] Solve $2\sin^2x=\sin x$ on $[0,2\pi)$. Why is dividing by $\sin x$ an error?
A: Dividing loses the case $\sin x=0$. Factor instead: $\sin x(2\sin x-1)=0$ gives $x=0,\pi,\frac{\pi}{6},\frac{5\pi}{6}$.
Extra: Make one side zero and factor rather than divide by something that could be zero.

---

Q: [Ch14 / Inverse Trig & Equations] How many solutions does $\sin 3x=\frac12$ have on $[0,2\pi)$, and why?
A: Six. Setting $u=3x$ widens the interval to $[0,6\pi)$, which holds three periods with two solutions each.
Extra: Substitute $u$, widen the interval, solve, then divide back by 3.

---

Q: [Ch14 / Inverse Trig & Equations] An equation mixes $\sin x$ and $\cos x$ (or $\sin 2x$ and $\sin x$). What is the first move?
A: Use an identity to rewrite everything in one function of one angle, such as $\sin 2x=2\sin x\cos x$.
Extra: Then isolate or factor as usual.

---

Q: [Ch14 / Inverse Trig & Equations] Why must candidate solutions be checked after squaring both sides of a trig equation?
A: Squaring can introduce extraneous solutions, since $a=b$ and $a=-b$ give the same square.
Extra: Substitute each candidate back into the original equation.
