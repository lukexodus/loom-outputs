---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Surfaces] Why is the graph of $z=f(x,y)$ a surface rather than a curve?
A: Each floor point $(x,y)$ gets its own height, so the points $(x,y,f(x,y))$ fill out a 2D sheet in 3D.
Extra: With one input, the graph $(x,f(x))$ has only a 1D family of points, so it is a curve.

---

Q: [Ch6 / Level curves vs slices] What does a level curve hold fixed, and what does a slice hold fixed?
A: A level curve holds the output fixed ($f(x,y)=c$) and lets both inputs vary. A slice holds one input fixed and lets the output vary with the other.
Extra: A level curve is drawn flat on the input map, while a slice is an ordinary one-variable function with its own graph.

---

Q: [Ch6 / Level curves] Why can't a level curve "climb" uphill?
A: Height is $c$ at every point on it, by definition.
Extra: Climbing happens when you cross from one contour to another, never while moving along one.

---

Q: [Ch6 / Contour spacing] Why do closer contours mean a steeper surface?
A: Equal height steps over a smaller horizontal gap give a larger rise over run.
Extra: This holds only when the contours are drawn at equal height steps.

---

Q: [Ch6 / Contour spacing] Why do the contours of the bowl $x^2+y^2$ get tighter as you move outward?
A: The $x$-slice $x^2$ has secant slope $x_1+x_2$, which grows with distance from the origin, so equal height steps need smaller horizontal gaps.
Extra: Equivalently, the contour radii are $\sqrt c$, and equal steps in $c$ give shrinking radius gaps.

---

Q: [Ch6 / Contours never cross] Why can two different level curves never cross?
A: A crossing point would need two different heights, but $f$ assigns exactly one output to each input.
Extra: A single contour can meet itself, as the $c=0$ contour does at the origin of the saddle $x^2-y^2$.

---

Q: [Ch6 / Saddle] Why is the $c=0$ level set of $x^2-y^2$ a pair of crossing lines?
A: $x^2-y^2=0$ factors as $y=\pm x$, two lines that meet at the origin.
Extra: The crossing is one contour touching itself, which is allowed, not two different contours meeting.

---

Q: [Ch6 / Saddle] Why do the contours of $x^2-y^2$ for $c>0$ open left-right rather than up-down?
A: $x^2=c+y^2\ge c>0$ forces $|x|\ge\sqrt c$, so the curve lives on the left and right sides.
Extra: For $c<0$ the roles swap: $y^2=x^2-c\ge -c$, so the branches open up-down.

---

Q: [Ch6 / Dimension boundary] Pictures stop working past two inputs. What still works for $f(x_1,\dots,x_n)$?
A: Slices (freeze all but one input) and level sets ($f=c$) are still defined by the same algebra.
Extra: You lose the sketch, but not the meaning of the objects.

---

Q: [Ch6 / Partial derivatives] Why is $\partial f/\partial x$ just an ordinary one-variable derivative?
A: Freezing $y=y_0$ leaves the slice $g(x)=f(x,y_0)$, and $\partial f/\partial x$ is $g'(x)$.
Extra: The slice is a function of $x$ alone, so the single-variable limit definition applies directly.

---

Q: [Ch6 / Partial derivatives] Write the limit definition of $\partial f/\partial x$ at $(x,y)$.
A: $\displaystyle\lim_{h\to0}\frac{f(x+h,y)-f(x,y)}{h}$
Extra: $y$ is the same in both terms; only the $x$-input moves.

---

Q: [Ch6 / Partial derivatives] Find $f_x$ for $f=x^2y+y^3$.
A: $f_x=2xy$.
Extra: $y$ is a factor of the first term, so it stays. $y^3$ is a separate term with no $x$ in it, so it differentiates to $0$.

---

Q: [Ch6 / Frozen inputs] In $\partial/\partial x$, why does $y$ survive in $5xy$ but vanish in $x+y$?
A: In $5xy$ the frozen $y$ multiplies the moving part, so it scales the derivative. In $x+y$ the frozen $y$ is a separate constant term, and constants differentiate to $0$.
Extra: Ask whether the frozen quantity is a factor or a stand-alone term.

---

Q: [Ch6 / Units] Temperature $T(x,y)$ is in °C and $x,y$ are in meters. What are the units of $\partial T/\partial x$, and what does it mean?
A: °C per meter: the temperature change per meter as you walk in the $x$-direction with $y$ held fixed.
Extra: Partial derivatives have units of output per unit of the moving input.

---

Q: [Ch6 / Existence of partials] Does $f_x(0,0)$ exist for $f(x,y)=|x|+y$?
A: No. The $x$-slice $|x|$ has a corner at $0$, so the one-sided limits are $-1$ and $+1$ and the two-sided limit fails.
Extra: A partial exists only if its two-sided limit exists, and $f_y(0,0)=1$ exists anyway.

---

Q: [Ch6 / Partials vs differentiability] Why can both partials exist at a point without guaranteeing continuity or a tangent plane there?
A: Partials only probe $f$ along the two axis lines through the point, so they say nothing about approaches from other directions.
Extra: A tangent plane needs the function to behave well in every direction, not only along the axes.

---

Q: [Ch6 / Notation] Which variable is differentiated first in $f_{xy}$, and which in $\dfrac{\partial^2 f}{\partial x\,\partial y}$?
A: In $f_{xy}$, $x$ is first. In $\dfrac{\partial^2 f}{\partial x\,\partial y}$, $y$ is first.
Extra: Subscripts read left to right and Leibniz denominators read right to left. Check which convention a source uses before comparing answers.

---

Q: [Ch6 / Second partials] What does $f_{xx}>0$ say about the surface?
A: The $x$-slice bends upward (concave up), exactly as $f''>0$ does for a one-variable function.
Extra: $f_{xx}$ is $g''$ for the slice $g(x)=f(x,y_0)$.

---

Q: [Ch6 / Mixed partials] Compute $f_{xy}$ and $f_{yx}$ for $f=x^2y^3$.
A: Both equal $6xy^2$.
Extra: $f_x=2xy^3$ gives $f_{xy}=6xy^2$, and $f_y=3x^2y^2$ gives $f_{yx}=6xy^2$. Polynomials have continuous second partials, so they must agree.

---

Q: [Ch6 / Mixed partials] Why do $f_{xy}$ and $f_{yx}$ usually agree?
A: Both are limits of the same four-corner difference $\frac{f(x+h,y+k)-f(x+h,y)-f(x,y+k)+f(x,y)}{hk}$, taken in different orders. Continuous second partials let the limit orders swap.
Extra: The equality is a theorem that rests on continuity, not a notational law.

---

Q: [Ch6 / Mixed partials boundary] When can $f_{xy}\ne f_{yx}$, and what is the classic counterexample?
A: When the second partials are not continuous at the point, as for $f=\dfrac{xy(x^2-y^2)}{x^2+y^2}$ with $f(0,0)=0$, where $f_{xy}(0,0)=-1$ but $f_{yx}(0,0)=1$.
Extra: Suspect points where a formula divides by zero or a function is defined piecewise. Polynomials, exponentials, sines and cosines are safe wherever defined.

---

Q: [Ch6 / Many variables] For $L(w_1,\dots,w_n)$, why are there $n^2$ ordered second partials?
A: Each of the $n$ first partials can be differentiated with respect to any of the $n$ variables.
Extra: If mixed partials are equal, only $n(n+1)/2$ of them are distinct.

---

Q: [Ch6 / Loss gradient] For $L=(\hat y-t)^2$ with $\hat y=\sum_i w_ix_i$, find $\partial L/\partial w_i$.
A: $2(\hat y-t)\,x_i$.
Extra: By the chain rule, the outer derivative is $2(\hat y-t)$. The inner derivative $\partial\hat y/\partial w_i=x_i$, because every other $w_jx_j$ term is frozen and differentiates to $0$.

---

Q: [Ch6 / Loss Hessian] For the same $L$, why is $\dfrac{\partial^2L}{\partial w_j\,\partial w_i}=2x_ix_j$?
A: Differentiating $2(\hat y-t)x_i$ with respect to $w_j$ treats $x_i$ as a constant and uses $\partial\hat y/\partial w_j=x_j$, giving $2x_jx_i$.
Extra: The result is symmetric in $i$ and $j$, consistent with equality of mixed partials for these smooth functions.
