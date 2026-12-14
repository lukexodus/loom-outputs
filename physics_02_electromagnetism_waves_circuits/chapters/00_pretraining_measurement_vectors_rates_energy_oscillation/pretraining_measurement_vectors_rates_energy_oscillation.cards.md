---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Units & Scaling] Your derived formula for a force reduces to kg·m/s instead of kg·m/s². What should you do with it, and why?
A: Reject it immediately.
Extra: Both sides of a valid formula must reduce to the same unit, so a mismatch means the formula itself is wrong, not just the arithmetic.

---

Q: [Ch00 / Units & Scaling] A formula passes your unit check. Why can't you conclude it is correct?
A: Unit checks cannot detect missing or extra pure numbers such as $\tfrac12$, 2 or $\pi$.
Extra: Those factors carry no units, so a formula can be off by them and still balance dimensionally.

---

Q: [Ch00 / Units & Scaling] A 3 MΩ resistor and a 3 mΩ resistor are confused for each other. By what factor do they differ?
A: $10^{9}$.
Extra: M $=10^{6}$ and m $=10^{-3}$, so the ratio is $10^{6}/10^{-3}=10^{9}$; case-sensitive symbols matter.

---

Q: [Ch00 / Units & Scaling] Why does skipping a prefix conversion (e.g. using mm as if it were m) produce a badly wrong prediction rather than a slightly wrong one?
A: The answer ends up off by a power of ten.
Extra: Prefixes are multipliers of $10^{n}$, so a missed one scales the result by $10^{n}$, not by a small percentage.

---

Q: [Ch00 / Units & Scaling] Why does doubling the distance from a point source cut the effect on a fixed small patch to $\tfrac14$?
A: The same output spreads over 4 times the area.
Extra: Area of a sphere scales as $r^2$, so doubling $r$ gives $4\times$ the area and $\tfrac14$ the effect per patch.

---

Q: [Ch00 / Units & Scaling] Contrast: for which kinds of source does the inverse-square pattern fail?
A: Tightly directed beams and sources stretched along a wire.
Extra: Inverse-square assumes a point-like source spreading freely in all directions; other geometries give other power laws.

---

Q: [Ch00 / Units & Scaling] If output $\propto$ input$^{3}$ and the input is scaled by 2, what happens to the output?
A: It scales by $2^3=8$.
Extra: Output $\propto$ input$^{n}$ means scaling the input by $k$ scales the output by $k^{n}$.

---

Q: [Ch00 / Triangles & Radians] A student says "cosine is the horizontal component." What is the correct statement, and when does the student's version break?
A: Cosine goes with the side adjacent to the angle; it is horizontal only if the angle is measured from the horizontal.
Extra: Measure the angle from the vertical and the horizontal component becomes $\sin$, so always mark where the angle sits first.

---

Q: [Ch00 / Triangles & Radians] An arc of length 3 m is cut on a circle of radius 1.5 m. What angle does it subtend, and why is no conversion needed?
A: $\theta=s/r=2$ rad.
Extra: Radians are defined as arc length over radius, so the ratio is already the angle with no extra factor.

---

Q: [Ch00 / Triangles & Radians] Why does $\sin\theta\approx\theta$ stop being trustworthy above about 0.2 rad?
A: The next term in $\sin\theta\approx\theta-\theta^3/6$ becomes non-negligible.
Extra: The relative error is about $\theta^2/6$, roughly 0.7% at 0.2 rad, and it grows quickly beyond that; the approximation also only works in radians.

---

Q: [Ch00 / Triangles & Radians] If you double a sphere's radius, why do area and volume scale differently, and by how much?
A: Area scales by 4 and volume by 8.
Extra: Area formulas contain two lengths ($r^2$) and volume formulas contain three ($r^3$).

---

Q: [Ch00 / Triangles & Radians] You compute a wire's cross-sectional area as $\pi d^2$ using a 2 mm diameter. What are the two errors to check for?
A: Diameter used where the radius belongs, and mm not converted to m.
Extra: The formula is $\pi r^2$, so the error is a factor of 4 from using $d$, compounded by a prefix error of $10^{6}$ in area.

---

Q: [Ch00 / Vectors] Why does walking 3 m east then 4 m north put you 5 m away, not 7 m?
A: Perpendicular components add as a right triangle, not as a straight line.
Extra: Magnitudes only add directly when the arrows point the same way; otherwise add components and use $\sqrt{x^2+y^2}$.

---

Q: [Ch00 / Vectors] For the vector $(-3,\,4)$, your calculator gives $\arctan(4/-3)=-53.1°$. What is the correct direction and why?
A: About $126.9°$ from the $+x$ axis.
Extra: arctan cannot see the signs of both components separately, so check the quadrant (here $x<0$, $y>0$) and add $180°$ if needed.

---

Q: [Ch00 / Vectors] You rotate your coordinate axes. What changes and what stays fixed for a given arrow?
A: The components change; the arrow's length does not.
Extra: The arrow is a physical object, and only its description relative to the axes depends on the axes.

---

Q: [Ch00 / Vectors] What is the unit vector in the direction of $(3,\,4)$, and what makes it a unit vector?
A: $(0.6,\,0.8)$, with length 1.
Extra: Divide the vector by its magnitude (5), which keeps the direction and sets the length to 1.

---

Q: [Ch00 / Vectors] Two charges symmetrically placed on either side of a point each push on it with equal-size arrows angled up and down. What should you look for before adding any numbers?
A: Components that cancel, here the vertical ones.
Extra: Mirror-image arrows give equal and opposite components, so only the shared direction survives and the sum can be found by adding one component.

---

Q: [Ch00 / Vectors] Why does Python's `math.cos(60)` not return 0.5?
A: It expects radians, so 60 is read as 60 rad.
Extra: Convert first with `math.radians(60)`; mixing degrees into radian-based tools is a standard silent error.

---

Q: [Ch00 / Rates of Change] Why does the starting value of a quantity not affect its rate of change?
A: It appears in both readings and cancels on subtraction.
Extra: Rate $=\Delta(\text{quantity})/\Delta t$, and a constant offset drops out of $\Delta$.

---

Q: [Ch00 / Rates of Change] Contrast: what does a secant line give and what does the tangent line give?
A: The secant slope is the average rate over an interval; the tangent slope is the instantaneous rate (the derivative).
Extra: The derivative is the limit of secant slopes as the interval shrinks.

---

Q: [Ch00 / Rates of Change] A ball thrown upward has $v=0$ at the top. Why is $a\neq0$ there?
A: Velocity is passing through zero while still changing, so $a=dv/dt\neq 0$.
Extra: Rate of change depends on how $v$ is changing, not on its value at that instant (here $a=-g$).

---

Q: [Ch00 / Rates of Change] An object has negative $a$. Why can you not conclude it is slowing down?
A: Slowing depends on the signs of $v$ and $a$ together; opposite signs slow it, equal signs speed it up.
Extra: A negative $a$ with negative $v$ means the object is speeding up in the negative direction.

---

Q: [Ch00 / Rates of Change] Why does $x=|t|$ have no derivative at $t=0$?
A: The slopes from the left ($-1$) and the right ($+1$) disagree, so the short-interval ratios do not settle on one value.
Extra: A corner or jump breaks the "looks straight when zoomed in" condition that a derivative needs.

---

Q: [Ch00 / Force & Circular Motion] A ball moves in a circle at constant speed. Why must the net force be non-zero, and what direction does it have?
A: The velocity direction is changing, so there is acceleration; the net force points toward the centre.
Extra: Force perpendicular to velocity changes direction without changing speed, with size $mv^2/r$.

---

Q: [Ch00 / Force & Circular Motion] A car travels at 20 m/s round a bend of radius 50 m. What is its centripetal acceleration?
A: $a_c=v^2/r=8\ \text{m/s}^2$ toward the centre.
Extra: $20^2/50=400/50=8$; the force needed is $ma_c$, supplied by friction or banking.

---

Q: [Ch00 / Force & Circular Motion] If you double a circling object's speed at fixed radius, how does the required inward force change?
A: It becomes 4 times larger.
Extra: $F=mv^2/r$ is quadratic in $v$; doubling $r$ at fixed $v$ would instead halve it.

---

Q: [Ch00 / Force & Circular Motion] The string holding a whirling ball is cut. Where does the ball go, and what does that show about "centrifugal force"?
A: It flies off along the tangent, not outward.
Extra: With no inward force there is no acceleration, so the ball moves in a straight line; in the ground frame no outward force acts on it.

---

Q: [Ch00 / Force & Circular Motion] Contrast: third-law force pairs vs the forces in a free-body diagram. Why do third-law pairs never cancel each other?
A: They act on different objects, and a free-body diagram includes only forces on the chosen object.
Extra: Cancellation requires forces on the same object, so action-reaction pairs never appear together in one diagram.

---

Q: [Ch00 / Dot, Cross & Torque] Trigger check: when the question is "how much of this lies along that?", which product do you use and what kind of quantity results?
A: The dot product, which gives a number (scalar).
Extra: $\vec A\cdot\vec B=|A||B|\cos\theta$ projects one vector onto another; the cross product ($\sin\theta$, a vector) is for what turns or is perpendicular.

---

Q: [Ch00 / Dot, Cross & Torque] Why is the dot product zero at 90° but the cross product zero at 0° and 180°?
A: Dot goes as $\cos\theta$ (no overlap at 90°); cross goes as $\sin\theta$ (no perpendicular part when parallel or antiparallel).
Extra: Swapping the two trig functions is the standard error trap.

---

Q: [Ch00 / Dot, Cross & Torque] A student computes $\vec F\times\vec r$ instead of $\vec r\times\vec F$ for torque. What goes wrong?
A: The sign flips, giving the wrong rotation direction.
Extra: The cross product is anti-symmetric, $A\times B=-B\times A$, and $\vec r$ must be measured from the pivot.

---

Q: [Ch00 / Dot, Cross & Torque] A force acts along the line from the pivot to its point of application. What torque does it produce, and why?
A: Zero torque.
Extra: Only the sideways part of the force turns anything, and torque is lever arm times that sideways component ($rF\sin\theta$, with $\theta=0$ here).

---

Q: [Ch00 / Dot, Cross & Torque] Where does $\vec r\times\vec F$ point relative to the plane containing $\vec r$ and $\vec F$?
A: Perpendicular to the plane, along the right-hand-rule direction.
Extra: A cross product is always perpendicular to both inputs, so it can never lie in their plane.

---

Q: [Ch00 / Dot, Cross & Torque] Why does a force always perpendicular to the motion (like centripetal force) do zero work?
A: The dot product of force and displacement is zero when they are at 90°.
Extra: $W=\vec F\cdot d\vec l$ keeps only the part of $F$ along the motion, so it can turn the velocity without changing the speed.

---

Q: [Ch00 / Derivative Rules] Why does $\dfrac{d}{dt}\sin(kt)=k\cos(kt)$ rather than $\cos(kt)$?
A: Chain rule: the inner function $kt$ changes at rate $k$, multiplying the outer derivative.
Extra: Dropping $k$ is the top error, and the minus sign on $\cos\to-\sin$ is the next one.

---

Q: [Ch00 / Derivative Rules] Why must angles be in radians for $\dfrac{d}{d\theta}\sin\theta=\cos\theta$ to hold without an extra factor?
A: In radians, $\sin\theta\approx\theta$ for small $\theta$, so the slope at the origin is exactly 1.
Extra: In degrees an extra factor of $\pi/180$ would appear in every derivative.

---

Q: [Ch00 / Derivative Rules] A position is $x=5t^3+2$. What is the velocity, and what happened to the $+2$?
A: $v=15t^2$; the constant has zero derivative.
Extra: Vertical shifts never change slopes, and the power rule brings the exponent down and lowers it by one.

---

Q: [Ch00 / Integrals] Why does a thinner slice make a Riemann sum more accurate on a smooth curve?
A: Less change happens inside each slice, so the rectangle fits the curve better.
Extra: The definite integral is the value these sums settle toward as the slices shrink.

---

Q: [Ch00 / Integrals] Velocity is $v(t)$ and goes negative for part of a trip. Contrast $\int v\,dt$ with $\int |v|\,dt$.
A: The first is net displacement; the second is total distance travelled.
Extra: Area below the axis counts negative in the integral, so use $|v|$ when you want the total amount moved.

---

Q: [Ch00 / Integrals] What are the units of $\int P\,dt$ when $P$ is in watts and $t$ is in seconds?
A: Joules.
Extra: The integral's units are the height's units times the width's units: W·s = J.

---

Q: [Ch00 / Exponentials & Logs] Why does a rate proportional to the current value produce $y=Ae^{kt}$?
A: Larger value gives larger rate, so equal time steps change the value by equal ratios.
Extra: $e^{kt}$ is the function satisfying $\tfrac{d}{dt}e^{kt}=k\,e^{kt}$, i.e. rate $=k\times$ its own value.

---

Q: [Ch00 / Exponentials & Logs] Given $y=Ae^{kt}$, how do you find the time $t$ at which $y$ reaches a target value, and what's the result?
A: Divide by $A$, take $\ln$, divide by $k$: $t=\frac1k\ln\frac yA$.
Extra: $\ln$ undoes $e^{x}$, so taking it isolates the exponent $kt$.

---

Q: [Ch00 / Exponentials & Logs] A quantity grows as $e^{0.1t}$ with $t$ in minutes. How long does it take to double?
A: $\ln2/0.1\approx 6.9$ minutes.
Extra: Set $e^{0.1t}=2$ and take $\ln$; the doubling time depends only on $k$, not on the starting value.

---

Q: [Ch00 / Exponentials & Logs] A student writes $\ln(a+b)=\ln a+\ln b$. What is the correct rule, and what does that rule rely on?
A: $\ln(ab)=\ln a+\ln b$ holds for products, not sums.
Extra: Logs turn multiplication into addition because they are exponents; adding inside the log has no such shortcut.

---

Q: [Ch00 / Exponentials & Logs] Why must the argument of $\ln$ be dimensionless (e.g. $kt$ and $y/A$)?
A: $\ln$ is defined through exponents, and an exponent of a unit-bearing quantity has no meaning.
Extra: This also means $y/A$ must be a ratio of like units, which is a built-in unit check.

---

Q: [Ch00 / Antiderivatives] Contrast $\int \frac{1}{r^2}dr$ and $\int \frac1r dr$. What are the results?
A: $-1/r$ for the first; $\ln r$ for the second (for $r>0$).
Extra: The power rule "raise and divide" works for every $n\neq-1$; $n=-1$ would divide by zero, so it needs $\ln$.

---

Q: [Ch00 / Antiderivatives] You integrate $1/r^2$ from $r=-1$ to $r=1$ and get $-2$. Why is that answer invalid?
A: The integrand blows up at $r=0$ inside the limits, so the rule does not apply.
Extra: Check for breaks or blow-ups between the limits first; a positive function cannot integrate to a negative number.

---

Q: [Ch00 / Antiderivatives] Why can you drop the "+ constant" in a definite integral?
A: It cancels in $F(b)-F(a)$.
Extra: Always evaluate both limits; reporting $F(b)$ alone is a common error.

---

Q: [Ch00 / Antiderivatives] Compute $\int_0^{\pi/k}\sin(kt)\,dt$ and name the trap it exposes.
A: $2/k$.
Extra: $\left[-\cos(kt)/k\right]_0^{\pi/k}=(1+1)/k$; assuming $F(0)=0$ is wrong because $\cos 0=1$.

---

Q: [Ch00 / First-Order Rate Equations] In $dx/dt=(x_{\text{final}}-x)/\tau$, why does the change slow down as time passes?
A: The gap $x_{\text{final}}-x$ sets the rate, and the changing value shrinks the gap.
Extra: Loop: gap sets rate, rate changes value, value shrinks gap, rate falls.

---

Q: [Ch00 / First-Order Rate Equations] What fraction of the gap remains after one time constant $\tau$, and after three?
A: About 37% after one; about 5% after three.
Extra: Each $\tau$ multiplies the gap by $e^{-1}\approx0.37$, so three give $e^{-3}\approx0.05$.

---

Q: [Ch00 / First-Order Rate Equations] How long does it take for the gap to shrink from $g_0$ to 1% of $g_0$?
A: $t=\tau\ln100\approx4.6\,\tau$.
Extra: The formula $t=\tau\ln(g_0/g)$ comes from solving $g=g_0e^{-t/\tau}$ for $t$.

---

Q: [Ch00 / First-Order Rate Equations] Why must the Euler step satisfy $\Delta t\ll\tau$ in `x = x + (x_final - x) / tau * dt`?
A: The rate is assumed constant over each step, which holds only if the gap barely changes within $\Delta t$.
Extra: A step comparable to $\tau$ overshoots or gives a visibly wrong curve.

---

Q: [Ch00 / First-Order Rate Equations] When sketching the curve, how can you tell where the first tangent line hits $x_{\text{final}}$?
A: At $t=\tau$.
Extra: The initial slope is $(x_{\text{final}}-x_0)/\tau$, so a straight line at that slope covers the whole gap in time $\tau$, but the true curve bends away and flattens.

---

Q: [Ch00 / Work & Energy] A force of 10 N acts at 90° to the displacement of 5 m. How much work does it do, and what does that tell you about "force times distance"?
A: Zero work.
Extra: Only the part of the force aligned with the motion counts: $W=\int\vec F\cdot d\vec l$.

---

Q: [Ch00 / Work & Energy] Contrast: why can you define potential energy for gravity but not for sliding friction?
A: Gravity's work is the same on every route (conservative); friction's work depends on the route.
Extra: A potential energy $U$ requires path-independent work, since $\Delta U=-W_{cons}$ must be a single number.

---

Q: [Ch00 / Work & Energy] Why does potential energy belong to a system rather than a single object?
A: It arises from the interaction between objects (e.g. Earth and ball), not from one object alone.
Extra: $\Delta U$ is defined by the work done by the interaction force, which needs both partners.

---

Q: [Ch00 / Work & Energy] A frictionless drop from 5 m: what is the speed at the bottom?
A: $v=\sqrt{2gh}\approx 9.9\ \text{m/s}$.
Extra: Setting $mgh=\tfrac12mv^2$ cancels the mass; $K_i+U_i=K_f+U_f$ when no other work is done.

---

Q: [Ch00 / Work & Energy] A force acts opposite to the motion. What happens to $K$, and why?
A: $K$ decreases.
Extra: The aligned component is negative, so $W<0$, and net work equals the change in kinetic energy.

---

Q: [Ch00 / Oscillation & SHM] What loop produces simple harmonic motion?
A: Displacement gives a restoring force, which gives acceleration, which builds velocity, which changes the displacement.
Extra: With a force proportional to displacement and no damping, this gives $x''=-\omega^2x$.

---

Q: [Ch00 / Oscillation & SHM] Why doesn't a larger amplitude make an ideal spring oscillate faster?
A: $A$ does not appear in $\omega^2=k/m$.
Extra: Larger $A$ gives larger speeds ($v_{\max}=A\omega$) that cover the larger distance in the same period.

---

Q: [Ch00 / Oscillation & SHM] Where in the cycle are speed and acceleration each at their maximum?
A: Speed at the centre ($a=0$); acceleration at the ends ($v=0$).
Extra: The restoring force is largest at maximum displacement, while the speed has finished building at the centre.

---

Q: [Ch00 / Oscillation & SHM] Quadrupling the mass on an ideal spring changes the period by what factor?
A: Doubles it.
Extra: $T=2\pi\sqrt{m/k}$, so $T\propto\sqrt m$ and $\sqrt4=2$.

---

Q: [Ch00 / Oscillation & SHM] If you double the amplitude of an ideal oscillator, what happens to $E$ and $v_{\max}$?
A: $E$ quadruples; $v_{\max}$ doubles.
Extra: $E=\tfrac12kA^2$ and $v_{\max}=A\omega$ with $\omega$ unchanged.

---

Q: [Ch00 / Oscillation & SHM] Which quantities in $x=A\cos(\omega t+\varphi)$ come from the equation and which from the starting conditions?
A: $\omega$ comes from the equation; $A$ and $\varphi$ come from the initial conditions.
Extra: $\omega^2=k/m$ is built into the system, while where and how fast it starts fixes the amplitude and phase.

---

Q: [Ch00 / Oscillation & SHM] Why does the exactly sinusoidal, amplitude-independent period fail for a pendulum released at a large angle?
A: The restoring force goes as $\sin\theta$, not $\theta$, so it is no longer proportional to displacement.
Extra: Proportionality holds only when $\sin\theta\approx\theta$ (small angles in radians), as does the same limit for an over-stretched spring or damped motion.

---

Q: [Ch00 / Oscillation & SHM] Velocity leads position by a quarter cycle, and acceleration is opposite to position. Why does this follow from the derivatives?
A: $x=A\cos(\omega t+\varphi)$ gives $v=-A\omega\sin(\cdot)$ and $a=-A\omega^2\cos(\cdot)=-\omega^2x$.
Extra: Each derivative of a sinusoid shifts it by a quarter cycle and scales it by $\omega$.

---

Q: [Ch00 / Simultaneous Equations] Two unknowns, and you have two measurements. What do you write, and what must be true for a unique solution?
A: One equation per measurement; the equations must be independent and consistent.
Extra: A unique solution needs as many independent, consistent equations as unknowns.

---

Q: [Ch00 / Simultaneous Equations] When do you choose substitution rather than elimination?
A: When one equation already says "unknown = expression."
Extra: If no unknown is isolated, scale the equations to match one unknown's coefficients, then add or subtract.

---

Q: [Ch00 / Simultaneous Equations] While scaling an equation by 3, a student multiplies only the left side. What is the mistake?
A: The operation must apply to both sides, including the right-hand number.
Extra: Otherwise the new equation is no longer equivalent to the original, and the solution is wrong.

---

Q: [Ch00 / Simultaneous Equations] Elimination ends with $0=5$. What does this tell you?
A: The data contradict each other; recheck the setup.
Extra: By contrast, $0=0$ means one equation was a rewritten copy of the other, so there are not enough independent equations.

---

Q: [Ch00 / Simultaneous Equations] Why check a solution in every original equation, not just the last one used?
A: A solution must satisfy all equations, and an arithmetic slip may only show in the ones you did not use.
Extra: The last unknown was found from one equation, so it passes that one automatically.

---

Q: [Ch00 / Simultaneous Equations] You have three unknowns. What is the efficient plan?
A: Eliminate the same unknown from two different pairs of equations to get a two-unknown system.
Extra: Solve the 2×2 system, then substitute back to find the third unknown.
