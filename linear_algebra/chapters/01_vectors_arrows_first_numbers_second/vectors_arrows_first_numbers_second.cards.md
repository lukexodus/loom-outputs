---
deck: Learning::linear_algebra
tags: [weave, ch01]
status: draft
---

[Ch1 / Vectors as Movements]  
Q: Why does sliding an arrow so that its tail and tip both shift by the same amount leave its components unchanged?
A: Components are differences of coordinates (tip minus tail), and a shared shift cancels in every difference.
Extra: The tail only sets where the arrow sits; the components say what the movement is.

---

[Ch1 / Vectors as Movements]  
Q: A vector and a point are both written as two numbers. When do they coincide, and why are they still different objects?
A: They share numbers only when the vector's tail is the origin. A vector says how you moved, and a point says where you are.
Extra: Moving the tail changes the arrow's position but never its components, so a vector can't be a location.

---

[Ch1 / Vectors as Movements]  
Q: An arrow runs from tail $(1,2)$ to tip $(4,-1)$. What are its components?
A: $(3,-3)$.
Extra: Arrow to numbers is tip minus tail: $(4-1,\,-1-2)$. Right and up are positive, so the vertical change is negative.

---

[Ch1 / Vectors as Movements]  
Q: A vector with components $(-1,4)$ starts at $(2,3)$. Where is its tip?
A: $(1,7)$.
Extra: Numbers to arrow is tail plus components: $(2-1,\,3+4)$.

---

[Ch1 / Vectors as Movements]  
Q: Two arrows start at different points and have identical components. Are they the same vector or different vectors?
A: The same vector.
Extra: Equality means equal components and nothing else, and start position is not part of the vector.

---

[Ch1 / Adding, Scaling, Subtracting]  
Q: Why is it legal to move $\mathbf{v}$ so its tail sits on $\mathbf{u}$'s tip when forming $\mathbf{u}+\mathbf{v}$?
A: Moving an arrow without changing its components does not change the vector.
Extra: Tip-to-tail placement is only a relocation, so the sum is $(u_1+v_1,\,u_2+v_2)$ however you draw it.

---

[Ch1 / Adding, Scaling, Subtracting]  
Q: When does $\|\mathbf{u}+\mathbf{v}\|=\|\mathbf{u}\|+\|\mathbf{v}\|$ hold, and why does it fail otherwise?
A: It holds only when the arrows point the same way. Otherwise the sum arrow is the shortcut across a detour.
Extra: A straight path is the only one with no wasted travel; any bend makes the direct arrow shorter.

---

[Ch1 / Adding, Scaling, Subtracting]  
Q: What do the sign and the size of $c$ each control in $c\,\mathbf{u}$?
A: The sign sets the direction (negative reverses it), and the size $|c|$ sets the stretch.
Extra: Every component is multiplied by $c$, so the arrow stays on the same line through the origin of its direction.

---

[Ch1 / Adding, Scaling, Subtracting]  
Q: Without computing components, how can you check that an arrow really is $\mathbf{u}-\mathbf{v}$?
A: Add $\mathbf{v}$ to it. The result must be $\mathbf{u}$.
Extra: Geometrically, with both arrows starting together, $\mathbf{u}-\mathbf{v}$ runs from the tip of $\mathbf{v}$ to the tip of $\mathbf{u}$.

---

[Ch1 / Adding, Scaling, Subtracting]  
Q: Compute $\mathbf{u}-\mathbf{v}$ for $\mathbf{u}=(2,5)$ and $\mathbf{v}=(-1,3)$, and name the sign trap.
A: $(3,2)$.
Extra: The trap is the first component, $2-(-1)=3$, not $1$. A negative component of $\mathbf{v}$ flips the operation to addition.

---

[Ch1 / Deriving Vector Algebra Rules]  
Q: Why does $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ hold for every pair of vectors?
A: Vector addition adds matching components, and number addition commutes in each position.
Extra: The vector claim becomes one number claim per position, so a rule about numbers proves the rule for all vectors. The picture is a parallelogram whose two routes meet at the same corner.

---

[Ch1 / Deriving Vector Algebra Rules]  
Q: You check $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ with $c=2$, $\mathbf{u}=(1,2)$, $\mathbf{v}=(3,0)$ and it works. Is the rule now proven?
A: No. A single numeric pair never proves a rule.
Extra: A symbolic derivation proves it by distributing $c$ over $u_i+v_i$ in each position. A single counterexample, by contrast, would disprove it.

---

[Ch1 / Deriving Vector Algebra Rules]  
Q: How are $\mathbf{u}-\mathbf{v}$ and $\mathbf{v}-\mathbf{u}$ related, and why are they not equal in general?
A: They are negatives of each other, $\mathbf{v}-\mathbf{u}=-(\mathbf{u}-\mathbf{v})$, because number subtraction does not commute.
Extra: Both arrows lie along the same line between the two tips but point in opposite directions.

---

[Ch1 / Length and Unit Vectors]  
Q: Why can you not get the length of $(3,4)$ by adding components ($3+4=7$)?
A: The components are the legs of a right triangle, and the length is the hypotenuse: $\sqrt{9+16}=5$.
Extra: Adding the legs overshoots the hypotenuse unless the arrow lies along an axis. This is the Pythagorean theorem in vector form.

---

[Ch1 / Length and Unit Vectors]  
Q: Find $\|\mathbf{v}\|$ for $\mathbf{v}=(-6,8)$.
A: $10$.
Extra: $\sqrt{(-6)^2+8^2}=\sqrt{100}$. Squaring removes the negative sign, so length is never negative.

---

[Ch1 / Length and Unit Vectors]  
Q: If $\|\mathbf{u}\|=\sqrt5$, what is $\|-3\mathbf{u}\|$, and what does the minus sign do?
A: $3\sqrt5$. The minus sign reverses direction and has no effect on length.
Extra: Scaling multiplies length by $|c|$, so the absolute value keeps the size and discards the sign.

---

[Ch1 / Length and Unit Vectors]  
Q: Why must you multiply by the positive $\frac{1}{\|\mathbf{v}\|}$ to normalize, and what would a negative factor do?
A: A positive factor keeps the direction and only changes the size. A negative factor would flip the arrow.
Extra: Normalizing preserves the signs of the components. Only the zero vector cannot be normalized, since its length is 0.

---

[Ch1 / Length and Unit Vectors]  
Q: Normalize $(3,4)$ and give the one-line check that the result is correct.
A: $\left(\tfrac35,\tfrac45\right)$. Check that $\tfrac{9}{25}+\tfrac{16}{25}=1$.
Extra: A correct unit vector always has squared components that sum to 1.

---

[Ch1 / The Dot Product as a Shadow]  
Q: How do you read the sign of $\mathbf{u}\cdot\mathbf{v}$ from the picture?
A: Positive means the arrows lean together, zero means perpendicular, and negative means they lean apart.
Extra: $\|\mathbf{v}\|\ge0$, so the direction of the shadow of $\mathbf{u}$ on $\mathbf{v}$'s line alone fixes the sign.

---

[Ch1 / The Dot Product as a Shadow]  
Q: Why does $\mathbf{u}\cdot\mathbf{v}=0$ for nonzero arrows mean they are perpendicular?
A: A zero-length shadow means the perpendicular drop lands on a single point, which only happens at a right angle.
Extra: The shadow discards the sideways part of $\mathbf{u}$, so zero shadow means $\mathbf{u}$ is entirely sideways.

---

[Ch1 / The Dot Product as a Shadow]  
Q: Is the dot product a vector or a number, and how does it differ from the projection?
A: The dot product is a number (two arrows in, one number out). The projection is an arrow.
Extra: The shadow is only a step along the way to the dot product, and mixing the two up is a common error.

---

[Ch1 / Deriving the Component Formula]  
Q: Why do the cross terms vanish when expanding $(u_1\vec i+u_2\vec j)\cdot(v_1\vec i+v_2\vec j)$?
A: $\vec i\cdot\vec j=0$ because the axis arrows are perpendicular, so only $u_1v_1\,\vec i\cdot\vec i+u_2v_2\,\vec j\cdot\vec j$ survive.
Extra: With $\vec i\cdot\vec i=\vec j\cdot\vec j=1$ this leaves $u_1v_1+u_2v_2$.

---

[Ch1 / Deriving the Component Formula]  
Q: What two facts about $\vec i$ and $\vec j$ does the short formula $u_1v_1+u_2v_2$ rely on, and what happens if either fails?
A: They must be perpendicular and have length 1. If either fails, extra or rescaled terms appear.
Extra: Unequal lengths would put non-1 factors on the squared terms, and non-perpendicular axes would revive the cross terms.

---

[Ch1 / Deriving the Component Formula]  
Q: Use the component formula backward to find the angle between $(3,0)$ and $(2,2)$.
A: $45^\circ$.
Extra: The dot product is 6, and $\|\mathbf{u}\|\|\mathbf{v}\|=3\cdot2\sqrt2=6\sqrt2$, so $\cos\theta=\tfrac1{\sqrt2}$.

---

[Ch1 / Deriving the Component Formula]  
Q: When are $\cos\theta$ and the projection of $\mathbf{u}$ onto $\mathbf{v}$ undefined?
A: When $\mathbf{v}$ is the zero vector (and for $\cos\theta$, when either vector is zero), because the denominator is 0.
Extra: The zero arrow has no direction, so there is no line to cast a shadow on.

---

[Ch1 / Unaided Vector Workshop]  
Q: A question asks "how much of $\mathbf{u}$ points along $\mathbf{v}$?" What is the two-step tool?
A: Normalize $\mathbf{v}$, then dot $\mathbf{u}$ with the unit vector.
Extra: The dot product is shadow length times $\|\mathbf{v}\|$, so dotting with a unit direction leaves the shadow length.

---

[Ch1 / Unaided Vector Workshop]  
Q: Contrast $\mathbf{u}=(3,4)$ dotted with $(0,2)$ and with $(0,1)$. Which gives the shadow length, and why?
A: $(0,1)$ gives $4$, the shadow length. $(0,2)$ gives $8$, which is twice too large.
Extra: Only a unit direction has $\|\mathbf{v}\|=1$. Dotting with an unnormalized direction scales the answer by its length.

---

[Ch1 / Unaided Vector Workshop]  
Q: For $\mathbf{u}=(3,4)$ onto the direction $\mathbf{v}=(1,0)$, how do you verify the projection using the leftover?
A: The projection is $(3,0)$ and the leftover is $(0,4)$. The leftover dotted with $\mathbf{v}$ is $0$, so it is perpendicular.
Extra: The invariant is original = shadow + leftover, with the leftover perpendicular to the direction, which gives a built-in self-check for every projection.

---

[Ch1 / Unaided Vector Workshop]  
Q: Why is a shadow never longer than the arrow casting it, and how does this link to the range of $\cos\theta$?
A: The shadow length is $\|\mathbf{u}\|\,|\cos\theta|$, and $|\cos\theta|\le1$.
Extra: This is why $\cos\theta$ always lies between $-1$ and $1$. A computed value outside that range signals an error.

---

[Ch1 / Unaided Vector Workshop]  
Q: Why sketch a vector problem even when it looks like pure arithmetic?
A: The sketch is the only check independent of the formula you chose, so it catches wrong inputs such as order or normalization.
Extra: A formula is only as good as the ingredients fed to it. The sketch takes about ten seconds and audits those ingredients.
