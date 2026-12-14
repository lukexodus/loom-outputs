---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Product rule] In the rectangle model of $\Delta(fg)$, why does $(fg)'$ have exactly two terms?
A: Two factors change, so there are two first-order strips: $g\,\Delta f$ and $f\,\Delta g$. Each strip divided by $h$ gives one term.
Extra: The third piece, the corner $\Delta f\,\Delta g$, is second-order and drops out.

---

Q: [Ch03 / Product rule] Why does the corner term $\Delta f\,\Delta g$ vanish in $(fg)'$?
A: Dividing by $h$ gives $\frac{\Delta f}{h}\cdot\Delta g\to f'\cdot 0=0$.
Extra: One small change over $h$ gives a rate. A product of two small changes over a single $h$ still has one small factor left over.

---

Q: [Ch03 / Product rule] Which step of the product-rule proof needs "differentiable implies continuous"?
A: Showing $g(x+h)\to g(x)$, i.e. $\Delta g\to0$, so the corner term's rate vanishes.
Extra: Without continuity of $g$ at $x$, $\Delta g$ need not shrink and the corner term survives.

---

Q: [Ch03 / Product rule] Give a counterexample showing $(fg)'\neq f'g'$.
A: Take $f=g=x$. Then $(x^2)'=2x$, but $f'g'=1$.
Extra: The product rule sums two cross terms, $f'g+fg'$, and does not multiply the derivatives.

---

Q: [Ch03 / Product rule boundary] Give an example where $f$ is not differentiable at $a$ but $fg$ is.
A: $f=|x|$, $g=x$ at $a=0$. Then $fg=x|x|$ has derivative $0$ at $0$.
Extra: $g(0)=0$ flattens the corner, so the product rule is silent here but the product can still be differentiable.

---

Q: [Ch03 / Quotient rule] Why is $\left(\dfrac1g\right)'=-\dfrac{g'}{g^2}$ negative?
A: When $g$ grows, $1/g$ shrinks, so the rate has the opposite sign of $g'$.
Extra: The $g^2$ in the denominator comes from comparing $\frac1{g(x+h)}-\frac1{g(x)}$ over a common denominator.

---

Q: [Ch03 / Quotient rule] What is the quotient rule for $\left(\dfrac fg\right)'$, and how do you catch a flipped numerator?
A: $\dfrac{f'g-fg'}{g^2}$. Test with $f=1$, $g=x$, which must give $-1/x^2$, a falling function.
Extra: A flipped order $fg'-f'g$ gives $+1/x^2$, which is the wrong sign for a decreasing function.

---

Q: [Ch03 / Quotient rule trigger] When should you simplify before using the quotient rule, as with $x^5/x^2$?
A: Whenever the fraction cancels cleanly. Simplify to $x^3$, differentiate, and use the quotient rule as a check.
Extra: The quotient rule always works, but cancelling first removes avoidable algebra.

---

Q: [Ch03 / Quotient rule boundary] $x^5/x^2$ simplifies to $x^3$. Why can't you claim its derivative $3x^2$ holds at $x=0$?
A: The original expression is undefined at $0$ ($g=x^2=0$), so the result is valid only for $x\neq0$.
Extra: Read the domain off the original expression, never the simplified one.

---

Q: [Ch03 / Quotient rule trap] Why is "$f'/g'$" wrong for the derivative of a quotient?
A: On $x^5/x^2$ it gives $\frac52x^3$, but the true derivative of $x^3$ is $3x^2$.
Extra: Differentiation does not distribute over division, just as it does not distribute over products.

---

Q: [Ch03 / Quotient rule transfer] Differentiate $\dfrac{3x+1}{x^2+2}$.
A: $\dfrac{3(x^2+2)-(3x+1)(2x)}{(x^2+2)^2}=\dfrac{-3x^2-2x+6}{(x^2+2)^2}$
Extra: Put $(3x+1)(2x)$ in parentheses before subtracting so the minus sign hits every term.

---

Q: [Ch03 / Quotient rule trap] Why is cancelling $x^2$ out of $\dfrac{x^2+1}{x^2+3}$ invalid?
A: Only common factors cancel. $x^2$ is a term in a sum, not a factor of the whole numerator or denominator.
Extra: Cancelling terms across a sum produces a different function.

---

Q: [Ch03 / Chain rule] Why do the rates multiply in $(f\circ g)'(x)=f'(g(x))\,g'(x)$?
A: The inner function scales the input change by $g'(x)$, and the outer function scales that result by $f'(g(x))$.
Extra: Two local linear approximations compose into one, with slope equal to the product of the slopes.

---

Q: [Ch03 / Chain rule] At which point is the outer derivative evaluated?
A: At the inner value $g(x)$, so $f'(g(x))$ and not $f'(x)$.
Extra: The outer function only ever sees $g(x)$ as its input.

---

Q: [Ch03 / Chain rule transfer] Differentiate $(3x^2+1)^5$ using $u=3x^2+1$.
A: $5u^4\cdot6x=30x(3x^2+1)^4$
Extra: Routine: name $u$, differentiate each layer, multiply, substitute back.

---

Q: [Ch03 / Chain rule proof] Why write $\Delta y=[f'(u)+E(\Delta u)]\,\Delta u$ instead of dividing by $\Delta u$?
A: Dividing by $\Delta u$ fails when $\Delta u=0$. The error-term form stays valid in that case.
Extra: $E(\Delta u)\to0$ as $\Delta u\to0$, and $\Delta u\to0$ as $h\to0$ because $g$ is continuous.

---

Q: [Ch03 / Chain rule boundary] What two differentiability conditions does the chain rule require?
A: $g$ differentiable at $x$, and $f$ differentiable at $g(x)$.
Extra: If either fails, the rule is silent and the composition needs a direct limit check.

---

Q: [Ch03 / Chain rule vs notation] Why does "cancelling $du$" in $\frac{dy}{du}\cdot\frac{du}{dx}$ not prove the chain rule?
A: $dy/du$ is a limit of ratios, not a literal fraction. The cancellation only helps you remember the formula.
Extra: The real justification is the composed linear approximation, including the $\Delta u=0$ case.

---

Q: [Ch03 / Chain rule, several inputs] For $z=f(x,y)$ with $x=x(t)$, $y=y(t)$, what is $\dfrac{dz}{dt}$, and what does it require?
A: $f_x\,x'(t)+f_y\,y'(t)$. It requires $f$ to have a good tangent-plane approximation (differentiability).
Extra: Multiply rates along each path, then add the paths. Merely existing partial derivatives are not enough.

---

Q: [Ch03 / Multivariable transfer] Find $\partial_x$ of $\sin(xy)$.
A: $y\cos(xy)$
Extra: Freeze $y$ as a constant. The chain rule's inner derivative is $\partial_x(xy)=y$.

---

Q: [Ch03 / Exponentials] Why does $e^x$ have rate of change proportional to its own amount?
A: The exponent law gives $a^{x+h}=a^x a^h$, so the current amount factors out of the difference quotient: $a^x\cdot\frac{a^h-1}{h}$.
Extra: The leftover limit is a constant that depends only on $a$.

---

Q: [Ch03 / Exponentials] What is special about base $e$?
A: It is the base where $\lim_{h\to0}\frac{e^h-1}{h}=1$, so the proportionality constant is 1 and $(e^x)'=e^x$.
Extra: For any other base, that constant is $\ln a$.

---

Q: [Ch03 / Exponentials] How do you derive $(a^x)'=a^x\ln a$?
A: Rewrite $a^x=e^{x\ln a}$ and apply the chain rule. The inner derivative is $\ln a$.
Extra: This requires $a>0$. At $a=1$ the derivative is $0$, since $\ln1=0$ and $1^x$ is constant.

---

Q: [Ch03 / Logarithms] Why is $(\ln x)'=\dfrac1x$?
A: $\ln$ and $e^x$ are inverses, so their slopes at mirrored points are reciprocals. At the point $y=\ln x$, the slope of $e^y$ is $x$, so the slope of $\ln$ is $1/x$.
Extra: This requires $x>0$.

---

Q: [Ch03 / Logarithms transfer] Differentiate $\ln(x^2+1)$.
A: $\dfrac{2x}{x^2+1}$
Extra: In general $(\ln g)'=g'/g$, valid where $g>0$.

---

Q: [Ch03 / Exponentials vs power rule] Contrast $\frac{d}{dx}x^3$ with $\frac{d}{dx}3^x$.
A: $3x^2$ for the power rule (variable base). $3^x\ln3$ for the exponential (variable exponent).
Extra: Never apply the power rule when the variable is in the exponent. $x\,2^{x-1}$ is not the derivative of $2^x$.

---

Q: [Ch03 / Product + log transfer] Differentiate $x^2\ln x$.
A: $2x\ln x+x$
Extra: Product rule: $(x^2)'\ln x+x^2\cdot\frac1x$, valid for $x>0$.

---

Q: [Ch03 / Squeeze theorem] What does the squeeze theorem require of the two bounding walls?
A: $g\le f\le h$ near $a$, and $g$ and $h$ have the same limit $L$ at $a$. Then $f\to L$.
Extra: One wall alone, or walls with different limits, tells you nothing about $f$.

---

Q: [Ch03 / sin θ over θ] Why does the area comparison give $\sin\theta<\theta<\tan\theta$ for $0<\theta<\frac\pi2$?
A: Triangle $OAP$ sits inside the sector, and the sector sits inside triangle $OAQ$, so their areas are ordered $\frac12\sin\theta<\frac\theta2<\frac12\tan\theta$.
Extra: Dividing by $\sin\theta$ and taking reciprocals gives $\cos\theta<\frac{\sin\theta}{\theta}<1$, which squeezes the ratio to $1$.

---

Q: [Ch03 / sin θ over θ] How does the limit from the right extend to the left?
A: $\frac{\sin\theta}{\theta}$ is an even function, so the left limit equals the right limit.
Extra: The area comparison itself only works for $0<\theta<\frac\pi2$.

---

Q: [Ch03 / sin θ over θ boundary] What does $\lim_{\theta\to0}\frac{\sin\theta}{\theta}$ become if $\theta$ is in degrees?
A: $\dfrac{\pi}{180}$
Extra: Radians make arc length equal to $\theta$, which is why the limit is exactly $1$.

---

Q: [Ch03 / Trig limits contrast] Why is $\lim\frac{\sin\theta}{\theta}=1$ but $\lim\frac{\cos\theta-1}{\theta}=0$, when both are $0/0$?
A: $\cos\theta-1$ shrinks like $\theta^2$ (it equals $-\frac{\sin^2\theta}{\cos\theta+1}$), so one power of $\theta$ is left over and the ratio goes to $0$. $\sin\theta$ shrinks like $\theta$, so the ratio stays at $1$.
Extra: A $0/0$ form is a signal to investigate, since the answer depends on how fast each part shrinks.

---

Q: [Ch03 / Derivative of sine] In $\frac{\sin(x+h)-\sin x}{h}=\sin x\cdot\frac{\cos h-1}{h}+\cos x\cdot\frac{\sin h}{h}$, which term survives as $h\to0$, and why?
A: The $\cos x$ term survives, since $\frac{\sin h}{h}\to1$. The $\sin x$ term vanishes, since $\frac{\cos h-1}{h}\to0$.
Extra: So $(\sin x)'=\cos x$.

---

Q: [Ch03 / Derivative of cosine] Why is $(\cos x)'=-\sin x$ and not $+\sin x$?
A: The angle-addition formula $\cos(x+h)=\cos x\cos h-\sin x\sin h$ carries a minus sign, and it passes through the limit.
Extra: Check on the unit circle: just after $x=0$, cosine decreases, and $-\sin0$ gives slope $0$ followed by negative slope.

---

Q: [Ch03 / Derivative of tangent] Why does the quotient rule on $\frac{\sin x}{\cos x}$ give $\frac1{\cos^2x}$?
A: The numerator is $\cos x\cdot\cos x-\sin x\cdot(-\sin x)=\cos^2x+\sin^2x=1$.
Extra: This is valid only where $\cos x\neq0$, i.e. $x\neq\frac\pi2+k\pi$.

---

Q: [Ch03 / Trig + chain rule transfer] Differentiate $\sin(3x^2)$.
A: $6x\cos(3x^2)$
Extra: The "sin to cos" swap handles only the outer layer. Always multiply by the inner derivative $6x$.

---

Q: [Ch03 / Trig + chain rule boundary] What is $\frac{d}{dx}\sin(x^\circ)$ with $x$ in degrees?
A: $\dfrac{\pi}{180}\cos(x^\circ)$
Extra: Converting to radians is an inner function $u=\frac{\pi x}{180}$, so the chain rule contributes the factor $\frac{\pi}{180}$.
