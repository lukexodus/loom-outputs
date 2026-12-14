---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch00]
status: draft
---

Q: [Ch0 · Units] Why does converting 5 km to metres give a bigger number (5000) even though the quantity hasn't changed?
A: A metre is a smaller unit, so more copies of it are needed to cover the same quantity.
Extra: Quantity = number × unit, so the number and the unit size trade off while the quantity stays fixed.

---

Q: [Ch0 · Units] Why can you multiply a quantity by a conversion factor like $\dfrac{1000\ \text{m}}{1\ \text{km}}$ without changing it?
A: The numerator and denominator are the same physical amount in different units, so the fraction equals 1.
Extra: Choose the orientation that cancels the unit you want to remove.

---

Q: [Ch0 · Dimension Check] You compute $v/t$ with $v = 20\ \text{m/s}$ and $t = 5\ \text{s}$, intending a distance. What do the leftover units tell you?
A: They are $\text{m/s}^2$, not m, so you divided where you should have multiplied.
Extra: Units multiply and divide along with the numbers, so a wrong leftover unit exposes a wrong operation.

---

Q: [Ch0 · Dimension Check] Both sides of an equation have matching dimensions. Is the equation proven correct?
A: No. It is only not ruled out; mismatched dimensions would prove it wrong.
Extra: The check is one-sided: it can falsify an equation but never confirm it.

---

Q: [Ch0 · Dimension Check] $mv^2$ and $\tfrac12 mv^2$ have identical units. What does this show about the dimension check?
A: It cannot detect a wrong pure-number factor such as 2 or $\tfrac12$.
Extra: Pure numbers carry no units, so they are invisible to unit bookkeeping.

---

Q: [Ch0 · Units] You need $3\ \text{km} + 200\ \text{m}$. Both are lengths, so why can't you just add 3 and 200?
A: The units differ. Convert first (3000 m + 200 m = 3200 m), then add.
Extra: Same dimension is not enough; the units must also match before the numbers can be combined.

---

Q: [Ch0 · Units] For which kind of motion is $d = vt$ used at this stage?
A: Steady (constant) speed only.
Extra: If the speed changes, one number for $v$ no longer describes the whole trip, which is why rate graphs and area come later.

---

Q: [Ch0 · Algebra] You reach $x^2 = 25$. Why write $x = \pm 5$ rather than $x = 5$?
A: Both $5$ and $-5$ square to 25, and taking the root must respect both signs.
Extra: After writing $\pm$, ask what the physical situation allows (a length cannot be negative).

---

Q: [Ch0 · Algebra] If $y = kx$ and the input is multiplied by 3, what happens to $y$? What if $y = kx^2$?
A: For $kx$, $y$ is multiplied by 3. For $kx^2$, $y$ is multiplied by 9.
Extra: The scaling factor on the output is $f$ for a linear dependence and $f^2$ for a squared one.

---

Q: [Ch0 · Algebra] A quantity follows $y = kx^2$. The input is multiplied by 5 and $y$ started at 2. What is the new $y$?
A: $y = 50$, because $2 \times 5^2 = 50$.
Extra: $k$ must stay the same within one scaling comparison, and it cancels in the ratio.

---

Q: [Ch0 · Algebra] Why is "double the input, double the output" a trap?
A: It only holds for linear relations. Doubling a square's side gives 4 copies of the area.
Extra: Counter-test with a square: the output scales by $f^2$ when the quantity depends on a square.

---

Q: [Ch0 · Algebra] You have two unknowns and one equation. What do you need, and what is the solving move?
A: You need a second independent fact. Isolate one unknown from one equation, then substitute it into the other.
Extra: Substituting back into the same equation just gives $0 = 0$ and teaches you nothing.

---

Q: [Ch0 · Algebra] You substitute $a = 80 - b$ into $3a$. What do you get, and what is the common mistake?
A: $3(80 - b) = 240 - 3b$. The mistake is dropping the brackets and getting $240 - b$.
Extra: The multiplier distributes to every term inside the bracket.

---

Q: [Ch0 · Algebra] You've solved two linked equations. What must be true of your solution?
A: It must satisfy both original equations, so plug it back into each.
Extra: A value that fits only one equation answers a different problem.

---

Q: [Ch0 · Rate as Slope] How do you compute an average rate between two points on a graph, and what does it equal geometrically?
A: $\Delta\text{quantity} \div \Delta t$, with $\Delta$ = later − earlier. It is the slope of the line joining the two points.
Extra: Its units are quantity units ÷ time units.

---

Q: [Ch0 · Rate as Slope] A position graph passes through (2 s, 10 m) and (5 s, 4 m). What is the average rate, and what does its sign mean?
A: $\dfrac{4-10}{5-2} = -2\ \text{m/s}$. The negative sign means the quantity is decreasing.
Extra: Quantity increasing gives positive slope, and quantity decreasing gives negative slope.

---

Q: [Ch0 · Rate as Slope] How do you get an instantaneous rate from average rates?
A: Shrink the stretch around the point. The average slopes approach the slope of the tangent line there.
Extra: This works because a smooth curve looks nearly straight up close.

---

Q: [Ch0 · Rate as Slope] A quantity's graph is very high at $t = 3$. Does that mean its rate is large there?
A: No. Height is the value of the quantity, and slope is the rate.
Extra: A high flat stretch has a zero rate, and a low steep stretch has a large one.

---

Q: [Ch0 · Rate as Slope] Why does a corner in a graph have no single instantaneous rate?
A: The slopes approaching from the two sides disagree, so the shrinking-stretch ratios settle on two different values.
Extra: A jump fails differently: the ratios never settle at all.

---

Q: [Ch0 · Rate as Slope] A car's average speed over a trip is 60 km/h. Why can't you say it was going 60 km/h at every instant?
A: The average hides stops, speed-ups and reversals within the trip.
Extra: Only the instantaneous rate (the tangent slope) describes a single moment.

---

Q: [Ch0 · Accumulation] A rate graph shows a constant rate $r$ for time $t$. How is the change in quantity found, and how does it appear on the graph?
A: Change = $r \times t$, which is the area of the rectangle between the rate graph and zero.
Extra: This is the same fact as $d = vt$, now read as an area.

---

Q: [Ch0 · Accumulation] Why must the area under a rate graph be signed?
A: Where the rate is negative the quantity falls, so that region contributes negative change.
Extra: Area above the zero line adds change, and area below it subtracts change.

---

Q: [Ch0 · Accumulation] A tank starts at 50 L. The inflow rate rises steadily from 0 to 4 L/s over 10 s. What is the final volume?
A: Area $= \tfrac12(10)(4) = 20\ \text{L}$, so the final volume is $50 + 20 = 70\ \text{L}$.
Extra: Final value = starting value + change, and the area gives only the change.

---

Q: [Ch0 · Accumulation] Slope and area both link a volume graph and a rate graph. Which direction does each go?
A: Slope takes the volume graph to the rate graph. Area takes the rate graph to the change in volume.
Extra: They are inverse operations: slope undoes accumulation, and accumulation undoes slope.

---

Q: [Ch0 · Accumulation] A rate graph is falling but still above zero. Is the quantity rising or falling?
A: Rising, but more and more slowly.
Extra: The sign of the rate decides rise or fall, and the rate graph's own slope only says whether the rate is shrinking.

---

Q: [Ch0 · Accumulation] Why do narrower strips give a better estimate of the area under a curved rate graph?
A: Each thin strip is nearly flat, so a rectangle fits it closely and the leftover error shrinks.
Extra: This is why time-stepping with a smaller $\Delta t$ gets more accurate.

---

Q: [Ch0 · Triangles] Why does knowing a triangle's angles fix all its side ratios, whatever its size?
A: Same angles mean the same shape, and a scaled copy multiplies every side by the same factor, so ratios are unchanged.
Extra: One small measurement therefore predicts any larger similar triangle.

---

Q: [Ch0 · Triangles] A right triangle has hypotenuse 10 and one leg 6. Find the other leg and say which side gets squared with which.
A: $a^2 = 10^2 - 6^2 = 64$, so $a = 8$. The hypotenuse is $c$ in $a^2 + b^2 = c^2$.
Extra: The hypotenuse is the longest side, so a leg can never exceed it.

---

Q: [Ch0 · Triangles] You are given the hypotenuse and want the side adjacent to an angle. Which ratio, and why?
A: Cosine: $\cos\theta = \text{adj}/\text{hyp}$, so $\text{adj} = \text{hyp}\cos\theta$.
Extra: Pick the ratio that contains both the known side and the wanted side.

---

Q: [Ch0 · Triangles] If you measure from the other acute angle of the same right triangle, what happens to "opposite" and "adjacent"?
A: They swap, so sine and cosine swap roles.
Extra: Opposite and adjacent are defined from the chosen angle, never from the triangle alone.

---

Q: [Ch0 · Triangles] A 5 m ramp makes 30° with the ground. How high is the rise, and what quick checks apply?
A: $\text{rise} = 5\sin30^\circ = 2.5\ \text{m}$. Checks: the rise is at most the ramp length, and it would go to 0 at 0°.
Extra: At 90° the run should go to 0, so a result that violates these limits points to a wrong ratio.

---

Q: [Ch0 · Triangles] You compute $\sin30^\circ$ and get $-0.988$. What went wrong?
A: The calculator is in radian mode, not degree mode.
Extra: The correct value is 0.5, which is a fast test to run before trusting a trig result.

---

Q: [Ch0 · Triangles] Given $\sin30^\circ = 0.5$ and $\sin60^\circ = 0.866$, why can't you say sine is proportional to angle?
A: Doubling the angle from 30° to 60° does not double the sine (it does not give 1.0).
Extra: Sine rises with angle but more and more slowly.

---

Q: [Ch0 · Triangles] Why is tangent called the slope of the angle?
A: $\tan\theta = \text{opp}/\text{adj} = \text{rise}/\text{run}$.
Extra: A ramp rising 1 m over a 4 m run has angle $\tan^{-1}(1/4) \approx 14^\circ$.

---

Q: [Ch0 · Triangles] A triangle is not a right triangle. Can you apply opp/hyp and adj/hyp directly?
A: No. Those ratio definitions apply directly only to right triangles.
Extra: For other shapes, split into right triangles first.

---

Q: [Ch0 · Vectors] Why can you add vector components along perpendicular axes separately?
A: Perpendicular directions do not affect each other, so each axis behaves like an independent one-dimensional sum.
Extra: This is what lets a slanted arrow be treated as two plain signed numbers.

---

Q: [Ch0 · Vectors] You walk 3 m east then 4 m north. What is your displacement magnitude, and why isn't it 7 m?
A: It is 5 m, from $\sqrt{3^2 + 4^2}$. Magnitudes add directly only for parallel arrows pointing the same way.
Extra: The two legs are the short sides of a right triangle, and the displacement is its hypotenuse.

---

Q: [Ch0 · Vectors] How do you draw $\vec A + \vec B$, and how do you draw $\Delta\vec A$ when before and after share a tail?
A: The sum goes tip to tail. $\Delta\vec A$ = after − before, drawn from the tip of before to the tip of after.
Extra: "After minus before" fixes the arrow's direction.

---

Q: [Ch0 · Vectors] A velocity changes from 5 m/s east to 5 m/s north. Is $\Delta\vec v$ zero, and what is it?
A: No. $\Delta\vec v = (0,5) - (5,0) = (-5, +5)$ m/s, magnitude about 7.07 m/s.
Extra: A change in direction alone changes the components, even when the magnitude is constant.

---

Q: [Ch0 · Vectors] For $\vec A = (-3, 4)$ your calculator gives $\tan^{-1}(4/-3) = -53^\circ$. Why is that not the direction?
A: The ratio loses the signs. With a negative x and positive y, the arrow points into the second quadrant, about 127° from the +x axis.
Extra: Inverse tangent gives an angle, and the component signs say which way it faces.

---

Q: [Ch0 · Vectors] You compute $\sqrt{A_x^2 + A_y^2}$ for a vector. What must be true of the basis directions?
A: They must be perpendicular, so the components are the legs of a right triangle.
Extra: Pythagoras applies only because the two components meet at a right angle.

---

Q: [Ch0 · Vectors] Why can't you add a velocity vector to a force vector, even in the same 2D axes?
A: They are different kinds of quantity with different units, so the sum has no meaning.
Extra: Add or subtract only the same kind of quantity, in the same units, on the same basis.

---

Q: [Ch0 · Time-Stepping] What condition tells you a quantity can be time-stepped?
A: You know where it starts and have a rule for its rate.
Extra: With a start state and a rate rule, each step's change is rate × $\Delta t$.

---

Q: [Ch0 · Time-Stepping] Inside a time-step loop, why read all rates from the old state before updating any variable?
A: Otherwise some rates would use a half-updated state, mixing values from two different moments.
Extra: The loop order is read, then update, so every change comes from the start of the step.

---

Q: [Ch0 · Time-Stepping] A tank holds 100 L and its rate is $-0.1V$ per second. After one step with $\Delta t = 1\ \text{s}$, what is $V$?
A: The rate is $-10$ L/s, so $V = 100 + (-10)(1) = 90\ \text{L}$.
Extra: The units check as L = L + (L/s)(s).

---

Q: [Ch0 · Time-Stepping] You run a simulation for 2 s with $\Delta t = 0.05\ \text{s}$. How many steps, and which invariant is this?
A: 40 steps. Step count × $\Delta t$ must equal the total time.
Extra: A mismatch means the loop ran too long or too short.

---

Q: [Ch0 · Time-Stepping] Why does this stepping method (often called Euler's method) have error when the rate changes?
A: It uses the rate from the start of the step and holds it fixed, even though the rate keeps changing during the step.
Extra: For smooth rates, halving $\Delta t$ roughly halves the error.

---

Q: [Ch0 · Time-Stepping] A simulation prints 8 decimal places. Does that show it is accurate to 8 places?
A: No. The digits show what was calculated, not how accurate it is.
Extra: Rerun with a smaller $\Delta t$ and see which digits stay the same.

---

Q: [Ch0 · Time-Stepping] How does one loop update connect to the area idea from accumulation?
A: Each update adds one thin strip of area, rate × $\Delta t$.
Extra: The loop is the strip-summing from the area method, done one strip at a time.
