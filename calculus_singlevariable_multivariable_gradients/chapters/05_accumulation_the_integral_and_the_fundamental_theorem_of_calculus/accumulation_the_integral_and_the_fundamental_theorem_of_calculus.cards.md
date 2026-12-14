---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Accumulation from rates] A graph plots power (kW) against time (h). What does the area under it measure, and in what unit?
A: Accumulated energy, in kWh.
Extra: Each slice is rate × time, so the units multiply: kW × h = kWh.

---

Q: [Ch05 / Left-right bracketing] A car's speed falls steadily. Is the left-endpoint sum too high or too low for the distance?
A: Too high.
Extra: Each slice's starting speed is its largest speed, so "left underestimates" holds only for increasing rates.

---

Q: [Ch05 / Bracket width] Speed rises steadily from 2 to 14 m/s. How narrow must equal time slices be for the left and right sums to differ by at most 6 m?
A: At most 0.5 s.
Extra: For a one-direction rate, the gap is $\lvert v_{\text{end}}-v_{\text{start}}\rvert\,\Delta t = 12\,\Delta t$.

---

Q: [Ch05 / Bracketing boundary] Why can left and right sums fail to bracket the true value when a rate rises and then falls within a slice?
A: The rate can exceed (or drop below) both endpoint values inside the slice.
Extra: Trapping needs a one-direction rate on each slice, so split at turning points or sample more finely.

---

Q: [Ch05 / Riemann setup] For $\int_1^3 f(x)\,dx$ with $n$ equal slices, what is the right endpoint $x_i$?
A: $x_i = 1+\dfrac{2i}{n}$
Extra: $x_i=a+i\,\Delta x$, and omitting the starting point $a$ shifts every sample to the wrong place.

---

Q: [Ch05 / Sum vs integral] How does $R_{1000000}$ differ in kind from $\int_a^b f(x)\,dx$?
A: $R_{1000000}$ is one finite approximation, while the integral is the limit of $R_n$ as $n\to\infty$.
Extra: A large $n$ can make the error small, but it does not turn an approximation into the definition.

---

Q: [Ch05 / Computing the limit] Why find a closed form for the sum before taking $n\to\infty$?
A: It replaces a growing number of terms with a single formula in $n$ that limit laws can act on.
Extra: Equal widths help because the constant $\Delta x$ factors out of the sum.

---

Q: [Ch05 / Signed area] If $\int_a^b f(x)\,dx=0$, must the region between $f$ and the axis have zero area?
A: No. Positive and negative parts can cancel.
Extra: $\int_0^4 (x-2)\,dx=0$, yet the total area is $4$.

---

Q: [Ch05 / Net vs total] A velocity is $v(t)=6-2t$ m/s on $[0,5]$. What is the total distance travelled?
A: $13$ m ($9$ m forward plus $4$ m back).
Extra: Split where $v=0$ (at $t=3$) and add absolute values, since the plain integral gives displacement, $5$ m.

---

Q: [Ch05 / Swapping limits] Why does $\int_b^a f = -\int_a^b f$?
A: Reversing direction makes $\Delta x$ negative, so every term $f(x_i)\,\Delta x$ changes sign.
Extra: The sign of an integral depends on both the sign of $f$ and the direction of travel.

---

Q: [Ch05 / Additivity] Given $\int_0^7 f=10$ and $\int_5^7 f=-2$, what is $\int_0^5 f$?
A: $12$
Extra: $\int_0^7=\int_0^5+\int_5^7$, so removing a negative piece raises the total.

---

Q: [Ch05 / Linearity boundary] Linearity splits $\int(f+g)$. Why does it not give $\int fg=\int f\cdot\int g$?
A: A sum of products is not the product of the separate sums.
Extra: With $f=g=x$ on $[0,3]$, $\int x^2\,dx=9$ but $\left(\int x\,dx\right)^2=20.25$.

---

Q: [Ch05 / Bounds] Without an antiderivative, bound $\int_0^2\sqrt{1+x^3}\,dx$ using its minimum and maximum.
A: Between $2$ and $6$.
Extra: $1\le f\le 3$ on the whole interval of width $2$, and splitting the interval would tighten the bounds.

---

Q: [Ch05 / Average value] For $f(x)=x^2$ on $[0,3]$, is the average value equal to the average of the endpoint values?
A: No. The average value is $3$, while the endpoint average is $4.5$.
Extra: $f_{\text{avg}}=\frac{1}{b-a}\int_a^b f$ weighs every point of the interval, not just the two ends.

---

Q: [Ch05 / FTC part 1] Why does accumulated area $A(x)=\int_a^x f$ grow at rate $f(x)$?
A: The new sliver over $[x,x+h]$ has area $\approx f(x)\,h$, so $\frac{A(x+h)-A(x)}{h}\to f(x)$.
Extra: The sliver is squeezed between $m_h h$ and $M_h h$, and continuity sends both $m_h$ and $M_h$ to $f(x)$.

---

Q: [Ch05 / Continuity boundary] If $f$ has a jump at $c$, what happens to $A(x)=\int_a^x f$ at $c$?
A: $A$ stays continuous but has a corner, so $A'(c)$ does not exist.
Extra: The slopes on the two sides approach the two different heights of $f$.

---

Q: [Ch05 / Lower limit] Why do $\int_1^x f$ and $\int_5^x f$ have the same derivative?
A: They differ only by the constant $\int_1^5 f$.
Extra: Only movement of an edge adds or removes area as $x$ changes.

---

Q: [Ch05 / Moving upper limit] What is $\dfrac{d}{dx}\displaystyle\int_2^{x^2}\sin t\,dt$?
A: $2x\sin(x^2)$
Extra: The height at the edge, $\sin(x^2)$, is multiplied by the speed of the edge, $2x$.

---

Q: [Ch05 / Moving lower limit] For continuous $f$, what is $\dfrac{d}{dx}\displaystyle\int_x^3 f(t)\,dt$?
A: $-f(x)$
Extra: Moving the left edge rightward removes area, matching the sign flip from swapping limits.

---

Q: [Ch05 / FTC part 2] Why may any antiderivative be used in $F(b)-F(a)$?
A: Antiderivatives on an interval differ by a constant, which cancels in the subtraction.
Extra: $(F(b)+C)-(F(a)+C)=F(b)-F(a)$.

---

Q: [Ch05 / Evaluation theorem proof] With $A(x)=\int_a^x f=F(x)+C$, what fact determines $C$?
A: $A(a)=0$, so $C=-F(a)$.
Extra: An interval of zero width has accumulated nothing, and this yields $A(b)=F(b)-F(a)$.

---

Q: [Ch05 / Initial condition] A particle has $v(t)=3t^2$ and $s(0)=5$. What is $s(2)$?
A: $13$
Extra: $\int_0^2 v=8$ is only the change in position, so the starting value must be added.

---

Q: [Ch05 / Power rule exception] Why does $\int\frac1x\,dx$ need $\ln\lvert x\rvert$ instead of the power rule?
A: The power rule would give $\frac{x^0}{0}$, which is undefined.
Extra: $\ln\lvert x\rvert+C$ applies on an interval that does not contain $0$.

---

Q: [Ch05 / FTC trap] Why is $\int_{-1}^{1}x^{-2}\,dx=\left[-x^{-1}\right]_{-1}^{1}=-2$ invalid?
A: The integrand has an infinite discontinuity at $0$, so the theorem does not apply.
Extra: A negative result for a positive integrand is a warning, and here the area is unbounded.

---

Q: [Ch05 / Trig antiderivative] Evaluate $\int_0^{\pi}\sin x\,dx$.
A: $2$
Extra: The antiderivative is $-\cos x$, which you can confirm by differentiating it.

---

Q: [Ch05 / Substitution trigger] Why does substitution solve $\int 2x\,e^{x^2}dx$ but not $\int e^{x^2}dx$?
A: Only the first contains the inner function's derivative, $2x$, as a factor.
Extra: A missing constant can be repaired, but a missing variable factor cannot.

---

Q: [Ch05 / Repair factor] Find $\int x^2\cos(x^3)\,dx$.
A: $\frac13\sin(x^3)+C$
Extra: $du=3x^2\,dx$, so $x^2\,dx=\frac13\,du$, and differentiating the answer checks the factor.

---

Q: [Ch05 / Variable-factor trap] In $\int e^{x^2}dx$ with $u=x^2$, why can't $\frac{1}{2x}$ be moved outside the integral?
A: It varies with $x$, and only constants factor out of an integral.
Extra: $dx=\frac{du}{2x}$ still leaves an $x$-dependent factor inside the integrand.

---

Q: [Ch05 / Definite substitution] For $\int_0^2 2x(x^2+1)^3\,dx$ with $u=x^2+1$, what are the $u$-limits?
A: From $1$ to $5$.
Extra: Limits are values of the integration variable, so convert with $u(0)$ and $u(2)$.

---

Q: [Ch05 / Substitution logic] Which derivative rule does substitution reverse?
A: The chain rule.
Extra: $\frac{d}{dx}F(u(x))=F'(u(x))\,u'(x)$, so an integrand of that shape integrates back to $F(u(x))+C$.

---

Q: [Ch05 / Log pattern] Find $\displaystyle\int\frac{2x}{x^2+1}\,dx$.
A: $\ln(x^2+1)+C$
Extra: The numerator is the derivative of the denominator, giving $\int\frac{du}{u}$, and no absolute value is needed since $x^2+1>0$.
