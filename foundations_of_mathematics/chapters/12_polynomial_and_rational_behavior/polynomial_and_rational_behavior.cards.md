---
deck: Learning::foundations_of_mathematics
tags: [weave, ch12]
status: draft
---

Q: [Ch12 / Vertex form] Why does the sign of $a$ decide whether $k$ is a minimum or a maximum of $a(x-h)^2+k$?

A: $(x-h)^2 \ge 0$, so $a(x-h)^2$ can only move the output one way from $k$: up if $a>0$, down if $a<0$.

Extra: The squared term vanishes only at $x=h$, so $k$ is actually attained there.

---

Q: [Ch12 / Vertex form] What is the vertex of $f(x)=-2(x+3)^2+5$?

A: $(-3,\,5)$

Extra: The form is $(x-h)^2$, so $(x+3)^2=(x-(-3))^2$.

---

Q: [Ch12 / Completing the square] You rewrite $3x^2-12x+1$ as $3(x^2-4x)+1$ and add $4$ inside the bracket. What must you do outside it to keep the expression equal?

A: Subtract $12$, giving $3(x-2)^2-11$.

Extra: The added $4$ is multiplied by the factor $3$; check that $f(2)=-11$.

---

Q: [Ch12 / Quadratic symmetry] A parabola has $x$-intercepts $-1$ and $7$. What is its axis of symmetry?

A: $x=3$

Extra: Inputs equally far from $h$ give equal outputs, so $h$ is midway between the intercepts.

---

Q: [Ch12 / Optimization] A rectangle uses a wall as one side and $40$ m of fence for the other three. What width $x$, measured out from the wall, maximizes the area?

A: $x=10$ m

Extra: $A=x(40-2x)$ is a downward quadratic; the length is then $20$ m and $2(10)+20=40$.

---

Q: [Ch12 / Optimization domain] For $A(x)=x(40-2x)$, the site limits the width to $0<x\le 8$. Which width gives the largest area?

A: $x=8$

Extra: The vertex at $x=10$ is outside the domain, and $A$ is still increasing at the endpoint $8$.

---

Q: [Ch12 / Zero multiplicity] Why does a polynomial graph touch the $x$-axis without crossing at a zero of even multiplicity?

A: $(x-r)^{\text{even}}$ has the same sign on both sides of $r$, so the polynomial's sign does not flip.

Extra: The other factors keep a constant nonzero sign close to $r$.

---

Q: [Ch12 / Zero multiplicity] Both $(x-2)$ and $(x-2)^3$ cross the axis at $2$. How do their graphs differ near that zero?

A: $(x-2)^3$ flattens as it crosses; $(x-2)$ passes straight through.

Extra: Odd parity decides crossing, while higher multiplicity adds flattening.

---

Q: [Ch12 / Multiplicity] What is the lowest possible degree of a polynomial that crosses the axis at $-2$ and touches it at $3$?

A: $3$

Extra: The smallest odd multiplicity is $1$ and the smallest even multiplicity is $2$.

---

Q: [Ch12 / Degree vs real zeros] How many real zeros, counted with multiplicity, does the degree-4 polynomial $(x-1)^2(x^2+1)$ have?

A: $2$

Extra: $x^2+1$ adds to the degree but is never zero for real $x$.

---

Q: [Ch12 / End behavior] Why do $x^3+10^6$ and $x^3-10^6$ have the same end behavior?

A: For large enough $|x|$, the shared leading term $x^3$ dominates either constant.

Extra: The constant sets the $y$-intercept $p(0)$, not the ends.

---

Q: [Ch12 / End behavior] What are the end behaviors of $p(x)=-4x^5+100x^4+7$?

A: Rises to the left and falls to the right.

Extra: Odd degree with a negative leading coefficient wins eventually, even against the large $100x^4$ term.

---

Q: [Ch12 / Vertical asymptote] Why does a nonzero numerator over a denominator approaching $0$ produce a vertical asymptote?

A: Dividing by an ever smaller quantity makes the output's size grow without bound.

Extra: If the numerator also approaches $0$, check for common factors before deciding.

---

Q: [Ch12 / Hole vs asymptote] $\dfrac{x-2}{(x-2)^2}$ has a factor common to top and bottom. Does $x=2$ give a hole or a vertical asymptote?

A: A vertical asymptote.

Extra: It simplifies to $\dfrac{1}{x-2}$, so a denominator factor survives cancellation.

---

Q: [Ch12 / Hole height] What are the coordinates of the hole in $r(x)=\dfrac{x^2-x-2}{x^2-4}$?

A: $\left(2,\,\tfrac{3}{4}\right)$

Extra: Evaluate the simplified form $\dfrac{x+1}{x+2}$ at $2$; the original function is still undefined there.

---

Q: [Ch12 / Asymptote multiplicity] Near $x=1$, how does the behavior of $\dfrac{1}{(x-1)^2}$ differ from that of $\dfrac{1}{x-1}$?

A: $\dfrac{1}{(x-1)^2}$ goes to $+\infty$ on both sides; $\dfrac{1}{x-1}$ goes to $-\infty$ on the left and $+\infty$ on the right.

Extra: An even power preserves the sign across $1$, while an odd power flips it.

---

Q: [Ch12 / Horizontal asymptote] Why does a rational function approach $y=0$ when its denominator has the higher degree?

A: After dividing top and bottom by the denominator's highest power, the numerator approaches $0$ while the denominator approaches a nonzero constant.

Extra: The lower-power terms shrink to $0$ as $|x|$ grows.

---

Q: [Ch12 / Horizontal vs vertical asymptote] Why can a graph cross its horizontal asymptote but not its vertical asymptote?

A: A horizontal asymptote describes only large $|x|$ behavior, while a vertical asymptote lies at an input where the function is undefined.

Extra: $\dfrac{2x^2+x}{x^2+1}$ has asymptote $y=2$ and passes through $(2,2)$.

---

Q: [Ch12 / Rational equations] What is the solution set of $\dfrac{x^2-4}{x-2}=4$?

A: The empty set.

Extra: Simplifying suggests $x=2$, but that input is excluded; it marks the hole at $(2,4)$.
