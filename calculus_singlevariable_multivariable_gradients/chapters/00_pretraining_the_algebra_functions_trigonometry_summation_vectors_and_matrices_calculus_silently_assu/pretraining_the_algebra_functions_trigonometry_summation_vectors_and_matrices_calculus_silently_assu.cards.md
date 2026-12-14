---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Functions] $y=x^2$ sends both $2$ and $-2$ to $4$. Why is it still a function of $x$, while $x=y^2$ is not?
A: A function may share outputs between inputs, but each input gets only one output. In $x=y^2$, the input $x=4$ gives both $y=2$ and $y=-2$.
Extra: On a graph, this failure appears as a vertical line hitting twice.

---

Q: [Ch00 / Function notation] If $f(x)=x^2+3x$, what is $f(x+h)$ before simplifying?
A: $(x+h)^2+3(x+h)$
Extra: The whole input replaces every copy of $x$ before the rule runs.

---

Q: [Ch00 / Domain] What is the real domain of $\dfrac{\sqrt{x-2}}{x-5}$?
A: $x\ge 2$ with $x\ne 5$
Extra: Every restriction must hold at once: the root needs $x-2\ge0$, and the denominator cannot be zero.

---

Q: [Ch00 / Composition] For $f(u)=u^2$ and $g(x)=\sqrt{x}$, why is $f(g(x))=x$ not valid at $x=-4$?
A: The inner function $g$ cannot accept $-4$, so the pipeline fails at its first stage.
Extra: Simplifying a composite formula does not enlarge its domain.

---

Q: [Ch00 / Decomposition] Split $h(x)=\sqrt{3x+1}$ into $f(g(x))$ using its last operation.
A: Inner $g(x)=3x+1$; outer $f(u)=\sqrt{u}$
Extra: The outer function sees only the middle value $u$. This split is the first step of the future chain rule.

---

Q: [Ch00 / Composition vs product] How do the inputs differ in $f(g(x))$ and $f(x)\,g(x)$?
A: In $f(g(x))$, $f$ receives $g$'s output. In $f(x)\,g(x)$, both functions receive $x$.
Extra: Composition is a series pipeline; a product is two parallel branches that are multiplied.

---

Q: [Ch00 / Expansion] Why does $(a+b)^2$ contain $2ab$?
A: In $(a+b)(a+b)$, the product $a\cdot b$ arises once and $b\cdot a$ arises once.
Extra: Every term in one bracket must meet every term in the other.

---

Q: [Ch00 / Testing algebra] Why is $a=1,\ b=0$ a poor test of $(a+b)^2=a^2+b^2$?
A: The zero erases the missing $2ab$ term, so the false rule appears to work.
Extra: Use unequal nonzero values such as $2$ and $3$; a passing test is still not a proof.

---

Q: [Ch00 / Binomial powers] In $(x+h)^n$ for integer $n\ge1$, why is the coefficient of $x^{n-1}h$ equal to $n$?
A: Exactly one of the $n$ brackets supplies $h$, and there are $n$ ways to choose which one.
Extra: All remaining terms after $x^n+nx^{n-1}h$ contain at least $h^2$.

---

Q: [Ch00 / Factoring] Contrast the factorization of $x^2-9$ with the expansion of $(x-3)^2$.
A: $x^2-9=(x-3)(x+3)$, while $(x-3)^2=x^2-6x+9$
Extra: Opposite signs in $(x-3)(x+3)$ make the middle terms cancel.

---

Q: [Ch00 / Completing the square] What is the smallest value of $x^2-6x+11$, and where does it occur?
A: It is $2$, at $x=3$, because the expression equals $(x-3)^2+2$.
Extra: A real square cannot be negative, so its minimum is zero.

---

Q: [Ch00 / Completing the square] Why is $(b/2)^2$ the number that completes $x^2+bx$?
A: $(x+p)^2=x^2+2px+p^2$, so matching $2p=b$ forces $p=b/2$.
Extra: Add and subtract it to keep the expression's value unchanged.

---

Q: [Ch00 / Cancellation] Why can't the $3$s be struck out to turn $\dfrac{x+3}{3}$ into $x+1$?
A: The denominator divides every term, giving $\dfrac{x}{3}+1$.
Extra: Cancel only a factor of the whole numerator and the whole denominator.

---

Q: [Ch00 / Cancellation domain] How does $\dfrac{x^2-9}{x-3}$ differ from $x+3$?
A: They agree for $x\ne3$, but the fraction is undefined at $x=3$.
Extra: Cancelling a factor does not restore an input where that factor was zero.

---

Q: [Ch00 / Conjugates] For $h\ne0$, how can $\dfrac{\sqrt{x+h}-\sqrt{x}}{h}$ be rewritten so the lone $h$ cancels? Assume $x\ge0$ and $x+h\ge0$.
A: Multiply top and bottom by the conjugate to get $\dfrac{1}{\sqrt{x+h}+\sqrt{x}}$.
Extra: The conjugate creates a difference of squares, leaving $(x+h)-x=h$ on top.

---

Q: [Ch00 / Common denominators] Write $\dfrac{1}{x+h}-\dfrac{1}{x}$ as one fraction.
A: $\dfrac{-h}{x(x+h)}$, with $x\ne0$ and $x+h\ne0$
Extra: Keep parentheses in $x-(x+h)$ so the minus sign reaches both terms.

---

Q: [Ch00 / Zero-product property] Why does dividing $x^2=3x$ by $x$ lose a solution?
A: Division assumes $x\ne0$, but $x=0$ solves the equation.
Extra: Factor as $x(x-3)=0$ and follow both branches.

---

Q: [Ch00 / Zero-product property] Solve $(x-2)(x-3)=6$.
A: $x=0$ or $x=5$, from $x(x-5)=0$
Extra: A product of $6$ does not fix either factor, so first make one side zero.

---

Q: [Ch00 / Systems] Find all intersection points of $y=x^2$ and $y=x+2$.
A: $(2,4)$ and $(-1,1)$
Extra: Each $x$ branch keeps its own $y$, and each pair must satisfy both equations.

---

Q: [Ch00 / Secant lines] What is the average rate of change of $f(x)=x^2$ from $x=1$ to $x=3$?
A: $\dfrac{9-1}{3-1}=4$
Extra: This is the secant slope for the whole interval, not the rate at one instant.

---

Q: [Ch00 / Secant lines] For $f(x)=x^2$ and $h\ne0$, what is the secant slope between inputs $x$ and $x+h$?
A: $2x+h$
Extra: The interval width $h$ must be nonzero because it is the denominator.

---

Q: [Ch00 / Slope] Contrast the slopes of horizontal and vertical lines.
A: A horizontal line has slope $0$; a vertical line has no defined slope.
Extra: Horizontal means $\Delta y=0$, while vertical makes the denominator $\Delta x=0$.

---

Q: [Ch00 / Slope] Why does $y/x$ fail to give the slope of $y=2x+1$?
A: The line does not pass through the origin, so $y/x$ includes the effect of the intercept.
Extra: Slope compares changes, $\Delta y/\Delta x$, not coordinate values.

---

Q: [Ch00 / Exponents] For $a\ne0$, why must $a^0=1$ if the product law is to remain true?
A: $a^m a^0=a^{m+0}=a^m$, so $a^0$ must leave $a^m$ unchanged.
Extra: Zero and negative exponents are defined to preserve the counting laws.

---

Q: [Ch00 / Inverse functions] Why does restricting $f(x)=x^2$ to $x\ge0$ make an inverse possible?
A: Each output then comes from only one input, so it can be undone uniquely: $f^{-1}(y)=\sqrt{y}$ for $y\ge0$.
Extra: Without the restriction, output $4$ could have come from $2$ or $-2$.

---

Q: [Ch00 / Logarithms] Evaluate $\log_2(1/8)$.
A: $-3$, because $2^{-3}=1/8$
Extra: A log's input must be positive, but its output may be negative.

---

Q: [Ch00 / Logarithms] Why does a logarithm turn multiplication into addition?
A: A log returns an exponent, and multiplying equal-base powers adds their exponents.
Extra: $\log(MN)=\log M+\log N$ requires $M,N>0$; there is no matching rule for $\log(M+N)$.

---

Q: [Ch00 / Radians] A circle of radius $4$ has a $90^\circ$ central angle. What arc length does it cut off?
A: $4\cdot\dfrac{\pi}{2}=2\pi$
Extra: $s=r\theta$ requires $\theta$ in radians.

---

Q: [Ch00 / Unit circle] Why does $\sin^2\theta+\cos^2\theta=1$ for every angle?
A: The point $(\cos\theta,\sin\theta)$ is always distance $1$ from the origin.
Extra: This is Pythagoras on the unit circle, with signs disappearing when squared.

---

Q: [Ch00 / Quadrants] If $\sin\theta=3/5$ and $\theta$ is in quadrant II, what is $\cos\theta$?
A: $-4/5$
Extra: The identity gives the size; the quadrant gives the sign.

---

Q: [Ch00 / Trig boundary] Which input choice quickly disproves $\sin(a+b)=\sin a+\sin b$?
A: $a=b=\pi/6$ gives $\sqrt3/2$ on the left and $1$ on the right.
Extra: Sine does not distribute over addition.

---

Q: [Ch00 / Distance] Which interval satisfies $|x-4|<0.5$?
A: $(3.5,\,4.5)$
Extra: These are the points less than $0.5$ from $4$; strict inequality excludes the endpoints.

---

Q: [Ch00 / Inequalities] How does the solution of $|x+1|>2$ differ in shape from that of $|x+1|<2$?
A: "Greater than" gives two outer pieces, $x<-3$ or $x>1$; "less than" gives one interval, $-3<x<1$.
Extra: The distance is measured from $-1$, since $x+1=x-(-1)$.

---

Q: [Ch00 / Triangle inequality] Why can $|a+b|$ be smaller than $|a|+|b|$?
A: When $a$ and $b$ have opposite signs, they partly or fully cancel.
Extra: The triangle inequality is an upper bound; equality holds when the signs do not oppose.

---

Q: [Ch00 / Error bounds] Two added measurements each have error smaller than $0.05$ in size. What bound is guaranteed for the sum's error?
A: Smaller than $0.1$
Extra: $|e_1+e_2|\le|e_1|+|e_2|<0.05+0.05$.

---

Q: [Ch00 / Summation] Evaluate $\displaystyle\sum_{k=11}^{20}k$ using sums that start at $1$.
A: $210-55=155$
Extra: Subtract through $10$, not $11$, so the first wanted term remains.

---

Q: [Ch00 / Summation] Why is $\displaystyle\sum_{k=0}^{4}3$ equal to $15$ rather than $12$?
A: Both endpoints count, giving $4-0+1=5$ copies of $3$.
Extra: The number of terms from $m$ through $n$ is $n-m+1$.

---

Q: [Ch00 / Arithmetic sum] Why does writing $1+2+\dots+n$ backward and adding it to itself help?
A: Every column totals $n+1$, and there are $n$ columns, so $2S=n(n+1)$.
Extra: Halving removes the second copy of the sum.

---

Q: [Ch00 / Linearity boundary] Using $k=1,2$, show why $\sum k^2$ cannot be replaced by $\left(\sum k\right)^2$.
A: $1^2+2^2=5$, but $(1+2)^2=9$.
Extra: Squaring the total introduces cross terms; linearity covers only sums and constant multiples.

---

Q: [Ch00 / Dot product] What does $(2,1)\cdot(-1,2)$ reveal about the two vectors?
A: It equals $0$, so these nonzero vectors are perpendicular.
Extra: A zero dot product does not require either vector to be zero.

---

Q: [Ch00 / Projection] What is the signed length of the shadow of $u=(3,4)$ along $v=(2,0)$?
A: $u\cdot\hat v=3$
Extra: Normalize $v$ first so that its length does not change the answer.

---

Q: [Ch00 / Angle] If nonzero $u$ is multiplied by a negative number, how does its angle $\theta$ with $v$ change?
A: It becomes $\pi-\theta$.
Extra: The arrow reverses, whereas positive scaling leaves the angle unchanged.

---

Q: [Ch00 / Matrix-vector product] In terms of the columns of $A=[\,c_1\ c_2\,]$, what is $A\begin{pmatrix}x\quad y\end{pmatrix}$?
A: $x\,c_1+y\,c_2$
Extra: The columns are where the basis vectors land, and the input entries set how to blend them.

---

Q: [Ch00 / Building matrices] Construct the matrix for a $90^\circ$ counterclockwise rotation from where the basis vectors land.
A: $\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$
Extra: $(1,0)$ lands at $(0,1)$ and $(0,1)$ lands at $(-1,0)$, giving the two columns.

---

Q: [Ch00 / Matrix composition] In $(AB)\mathbf v$, why does $B$ act first?
A: The product means $A(B\mathbf v)$, so $\mathbf v$ enters $B$ and that output enters $A$.
Extra: This is the same inside-out order as $f(g(x))$.

---

Q: [Ch00 / Matrix shapes] What shape is $AB$ when $A$ is $2\times3$ and $B$ is $3\times4$?
A: $2\times4$
Extra: The inner sizes must match because each row of $A$ is dotted with a column of $B$.

---

Q: [Ch00 / Commutativity] Why do two plane rotations about the same point commute, unlike matrices in general?
A: Either order turns through the same total angle: $R(a)R(b)=R(a+b)=R(b)R(a)$.
Extra: This is a property of this special family, not permission to reorder arbitrary matrix products.
