## Vectors, the dot product, norm, and angle

### Advance Organizer

**Where you are.** This is the last stretch of pre-training. Later chapters will treat a point in the plane or in space as one object with several numbers inside it. A **vector** is exactly that kind of object. Gradients, which you will meet much later, are vectors. The dot product, a single operation, will tell you how long they are, whether they point the same way, and how much one "shadows" another.

**What you already have (one-line refreshers).**

- *Unit circle trigonometry (ch00.it09):* for an angle $\theta$, the point on the unit circle is $(\cos\theta, \sin\theta)$, and $\sin^2\theta + \cos^2\theta = 1$.
- *Expanding products (ch00.it03):* $(a+b)^2 = a^2 + 2ab + b^2$, and an expansion can be tested with numbers.
- *Pythagorean theorem:* in a right triangle, $c^2 = a^2 + b^2$.

**The problem this unit solves.** Given two arrows, how do you get their lengths and the angle between them using only arithmetic on their coordinates, with no protractor?

> [!question] Entry Prediction  
> Take $u = (1, 0)$ and $v = (1, 1)$. Compute the number $1\cdot 1 + 0\cdot 1$. Without learning any formula yet, predict: does this number have anything to do with the angle between the arrows from the origin to $u$ and to $v$? Sketch both arrows and guess what the angle is.
>
> > [!check]- Answer & Why  
> > The arrow $u$ lies along the x-axis, and $v$ rises one unit for each unit it goes right, so the angle is $45^\circ = \pi/4$. The number is $1$. By itself, $1$ looks unrelated to $\pi/4$. By the end of this unit you will see that $1 = |u||v|\cos\theta = 1\cdot\sqrt2\cdot\frac{1}{\sqrt2}$. The number hides the angle inside it. If you guessed "unrelated," that was reasonable, because the connection is not visible until the lengths are included.

---

### Concrete-to-Abstract Model

#### Step 1: A vector is a list, and also an arrow

A **vector** is an ordered list of numbers, such as $u = (3, 4)$. Order matters: $(3,4) \ne (4,3)$. Read it two ways:

- **As a list:** the 1st entry is 3 and the 2nd is 4.
- **As an arrow:** start at the origin $(0,0)$ and end at the point $(3,4)$ on the coordinate plane.

Both readings describe the same object. The list is easy to compute with, and the arrow is easy to see. You will use both.

**Two operations, both entry by entry:**

| Operation | Rule | Example with $u=(3,4)$, $v=(1,-2)$ |
| --- | --- | --- |
| Addition | $u+v = (u_1+v_1,\ u_2+v_2)$ | $(4, 2)$ |
| Scaling by a number $c$ | $cu = (cu_1, cu_2)$ | $2u = (6, 8)$, $-u = (-3,-4)$ |

As arrows, adding means placing $v$'s tail at $u$'s tip. Scaling stretches the arrow by $|c|$, and a negative $c$ flips it to point the other way.

**Subtraction** is addition of $-v$. As an arrow, $u - v$ points *from the tip of $v$ to the tip of $u$*. The check is that $v + (u-v) = u$, so going along $v$ and then along $u-v$ lands you at $u$. We will need this shortly.

The same rules work for lists of any length. A vector in space is $(x, y, z)$, and a vector with $n$ entries is $(u_1, \dots, u_n)$.

#### Step 2: Dot product and norm

The **dot product** multiplies matching entries and adds the results:

$$
u\cdot v = \sum_{i=1}^{n} u_i v_i = u_1v_1 + u_2v_2 + \dots + u_nv_n
$$

It is a loop over the index $i$ (sigma notation), and its output is **one number**, not a vector.

The **norm** (length) of $u$ is $|u| = \sqrt{u\cdot u}$. This is the Pythagorean theorem in disguise:

- In the plane, $u=(x,y)$ is the diagonal of an $x$-by-$y$ rectangle, so $|u| = \sqrt{x^2+y^2} = \sqrt{u\cdot u}$.
- In space, $(x,y,z)$: the floor diagonal $\sqrt{x^2+y^2}$ is perpendicular to the vertical side $z$. Applying Pythagoras again gives $|u| = \sqrt{x^2+y^2+z^2}$, which is again $\sqrt{u\cdot u}$.

A **unit vector** has norm 1. To turn any nonzero $u$ into one, divide by its length: $\hat u = \dfrac{u}{|u|}$. This keeps the direction and sets the length to 1. For $u = (1,2,2)$:

$$
|u| = \sqrt{1+4+4} = 3,\qquad \hat u = \left(\tfrac13, \tfrac23, \tfrac23\right),\qquad |\hat u|^2 = \tfrac19+\tfrac49+\tfrac49 = 1 \ \checkmark
$$

Two algebraic facts follow from the sigma-notation rules (pull out constants, split sums):

- $(cu)\cdot v = c\,(u\cdot v)$
- $u\cdot(v+w) = u\cdot v + u\cdot w$

Together these let you expand dot products like ordinary products. In particular:

$$
(u-v)\cdot(u-v) = u\cdot u - 2\,u\cdot v + v\cdot v \qquad (\ast)
$$

#### Step 3: Where the angle comes from

Put two vectors with lengths $a=|v|$ and $b=|u|$ tail to tail at the origin, with angle $\theta$ between them. They form a triangle with third side $u-v$. Because rotating or moving a triangle does not change its side lengths, we may place $v$ along the x-axis.

(svg_diagram)  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" width="320" role="img">

<title>(svg_diagram) Vectors u and v from a common origin O with angle θ between them; the dashed side u − v runs from the tip of v to the tip of u</title>  
<g stroke="currentColor" fill="none" stroke-width="2" color="currentColor">  
<line x1="40" y1="200" x2="258" y2="200" marker-end="url(#ah)" />  
<line x1="40" y1="200" x2="178" y2="62" marker-end="url(#ah)" />  
<line x1="260" y1="200" x2="182" y2="64" stroke-dasharray="6 4" marker-end="url(#ah)" />  
<path d="M 80 200 A 40 40 0 0 0 68.3 171.7" stroke-width="1.5" />  
</g>  
<g fill="currentColor" font-size="15" font-family="sans-serif">  
<text x="150" y="220">v = (a, 0), length a</text>  
<text x="86" y="120">u</text>  
<text x="236" y="120">u − v</text>  
<text x="84" y="188">θ</text>  
<text x="22" y="204">O</text>  
</g>  
</svg>

With $v = (a, 0)$, the tip of $u$ is $(b\cos\theta,\ b\sin\theta)$. This is the unit-circle point $(\cos\theta,\sin\theta)$ stretched by $b$. The side $u - v$ has coordinates $(b\cos\theta - a,\ b\sin\theta)$, so its squared length is:

$$
|u-v|^2 = (b\cos\theta - a)^2 + (b\sin\theta)^2 = b^2\cos^2\theta - 2ab\cos\theta + a^2 + b^2\sin^2\theta
$$

Group the $b^2$ terms and use $\sin^2\theta+\cos^2\theta=1$:

$$
|u-v|^2 = a^2 + b^2 - 2ab\cos\theta \qquad (\ast\ast)
$$

This is the **law of cosines**. It is the Pythagorean theorem plus a correction term, and the correction vanishes when $\cos\theta = 0$, a right angle.

Now we have two expressions for the same quantity $|u-v|^2$. From $(\ast)$ with $u\cdot u = |u|^2$ and $v\cdot v=|v|^2$:

$$
|u|^2 - 2\,u\cdot v + |v|^2 \;=\; |u|^2 + |v|^2 - 2|u||v|\cos\theta
$$

Cancel $|u|^2 + |v|^2$ from both sides and divide by $-2$:

$$
\boxed{u\cdot v = |u|\,|v|\cos\theta}
$$

This works in any dimension, because any two nonzero vectors from a common tail lie in a flat plane. The triangle's side lengths are all that was used.

**Reading the formula.** For $0\le\theta\le\pi$, the sign of $\cos\theta$ is the sign of the unit-circle x-coordinate:

| $\theta$ | $\cos\theta$ | $u\cdot v$ | Meaning |
| --- | --- | --- | --- |
| $0\le\theta<\pi/2$ | $>0$ | positive | arrows lean the same way |
| $\theta=\pi/2$ | $0$ | zero | **perpendicular** |
| $\pi/2<\theta\le\pi$ | $<0$ | negative | arrows lean opposite ways |

**Angle and projection.** Solving for the angle:

$$
\cos\theta = \frac{u\cdot v}{|u||v|} = \hat u\cdot\hat v
$$

The cosine of the angle is the dot product of the two unit vectors. Also, $u\cdot\hat v = |u|\cos\theta$ is the signed length of the "shadow" of $u$ on the line through $v$. This is called the **scalar projection**.

**Invariant:** the dot product combines *length × length × alignment*, and the alignment is exactly $\cos\theta$.

**Boundaries.**

- The angle formula divides by $|u||v|$, so both vectors must be **nonzero**. The zero vector has no direction, so no angle is defined.
- Scaling $u$ by $c>0$ multiplies $u\cdot v$ by $c$ but leaves $\theta$ unchanged. The angle lives in the *normalized* ratio $\frac{u\cdot v}{|u||v|}$, where the scale cancels. (A negative $c$ flips the sign of $u\cdot v$ and changes $\theta$ to $\pi-\theta$.)

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: angle between $a=(1,1,0)$ and $b=(0,1,1)$

| Step | Work | Why |
| --- | --- | --- |
| 1. Dot product | $a\cdot b = 1\cdot0 + 1\cdot1 + 0\cdot1 = 1$ | Multiply matching entries, then add. One number out. |
| 2. Norms | $\lvert a\rvert = \sqrt{1+1+0} = \sqrt2$, $\ \lvert b\rvert=\sqrt{0+1+1}=\sqrt2$ | Norm is $\sqrt{u\cdot u}$. |
| 3. Cosine | $\cos\theta = \dfrac{1}{\sqrt2\cdot\sqrt2} = \dfrac12$ | The angle formula, solved for $\cos\theta$. |
| 4. Angle | $\theta=\pi/3$ | Exact value from the special triangle ($\cos\pi/3 = 1/2$). |
| 5. Sanity check | $\cos\theta>0$ and $a\cdot b>0$, so the angle is acute: $\pi/3<\pi/2$ ✓ | The sign table agrees. |

#### Faded example (you fill in the hidden steps)

Find the angle between $u=(1,\sqrt3)$ and $v=(\sqrt3,1)$.

> [!question] Faded Step  
> Compute (1) $u\cdot v$, (2) $|u|$ and $|v|$, (3) $\cos\theta$, and (4) $\theta$ using the exact values at $0,\pi/6,\pi/4,\pi/3,\pi/2$.
>
> > [!check]- Answer & Why
> >
> > 1. $u\cdot v = 1\cdot\sqrt3 + \sqrt3\cdot1 = 2\sqrt3$.
> > 2. $|u|=\sqrt{1+3}=2$ and $|v|=\sqrt{3+1}=2$.
> > 3. $\cos\theta = \dfrac{2\sqrt3}{2\cdot2} = \dfrac{\sqrt3}{2}$.
> > 4. $\theta=\pi/6$.
> >
> > *Why this is right:* $u$ is at $60^\circ$ from the x-axis ($\tan = \sqrt3$) and $v$ is at $30^\circ$, so they differ by $30^\circ = \pi/6$. The dot-product route reproduced the geometry with only arithmetic.

#### Misconception repair 1: "The dot product of two vectors is a vector"

**Refutation by computation.** $(2,1)\cdot(3,5) = 6+5 = 11$. The output is a single number, a **scalar**. Each term $u_iv_i$ is a product of numbers, and the sigma collapses all of them into one sum, so nothing remains to be a list. (Also check the formula: $|u||v|\cos\theta$ is length times length times a cosine, which is plainly a number.)

#### Misconception repair 2: "$u\cdot v = 0$ only when $u$ or $v$ is the zero vector"

**Refutation by counterexample.** Take $u=(2,1)$ and $v=(-1,2)$. Neither is zero, yet $u\cdot v = -2+2 = 0$. Since both are nonzero, the angle formula gives $\cos\theta=0$, so $\theta=\pi/2$. The correct statement is: **for nonzero vectors, $u\cdot v=0$ exactly when they are perpendicular.** The zero vector is just one trivial way to get a zero.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> Let $u,v$ be nonzero with angle $\theta$. Explain *why* replacing $u$ by $5u$ multiplies $u\cdot v$ by 5 but does not change $\theta$. Use both the coordinate definition and the angle formula, and state the one case where scaling *would* change $\theta$.
>
> > [!check]- Answer & Why  
> > **Coordinates:** $(5u)\cdot v = \sum 5u_iv_i = 5\sum u_iv_i = 5\,(u\cdot v)$, since a constant factors out of a sum.  
> > **Angle formula:** $|5u| = 5|u|$, so $\cos\theta = \dfrac{(5u)\cdot v}{|5u||v|} = \dfrac{5\,(u\cdot v)}{5|u||v|}$. The 5 cancels, so $\cos\theta$ and $\theta$ are unchanged. Geometrically, stretching an arrow does not turn it.  
> > **The exception:** a *negative* scale. Using $c=-5$, the numerator gets $-5$ and the denominator gets $|-5|=+5$, so $\cos\theta$ flips sign and $\theta$ becomes $\pi-\theta$, because the arrow now points the opposite way. Scaling by $0$ gives the zero vector, where the angle is undefined.

> [!question] Exit 2: Novel application (perpendicularity and a unit vector)  
> (a) Find $k$ so that $p=(k,\,2,\,1)$ is perpendicular to $q=(3,\,1,\,-5)$.  
> (b) Normalize $q$ to a unit vector. Give the exact form and verify its length is 1.
>
> > [!check]- Answer & Why  
> > (a) Perpendicular (both vectors nonzero) means $p\cdot q=0$: $3k + 2 - 5 = 0\Rightarrow 3k=3\Rightarrow k=1$. Check: $(1,2,1)\cdot(3,1,-5)=3+2-5=0$ ✓.  
> > (b) $|q|=\sqrt{9+1+25}=\sqrt{35}$, so $\hat q=\dfrac{1}{\sqrt{35}}(3,1,-5)$. Check: $\dfrac{9+1+25}{35}=1$ ✓. Dividing by the length scales every entry equally, so the direction is kept and only the length changes.

> [!question] Exit 3: Transfer (a "score" from a dot product)  
> A simple scoring rule takes a weight list $w=(2,-1)$ and an input $x=(1,2)$ and outputs the score $w\cdot x$. (i) Compute the score. (ii) What does the sign of the score say about the angle between $w$ and $x$? (iii) What does your result mean geometrically?
>
> > [!check]- Answer & Why  
> > (i) $w\cdot x = 2\cdot1+(-1)\cdot2 = 0$.  
> > (ii) A zero score with both vectors nonzero means $\cos\theta=0$, so $\theta=\pi/2$. Positive scores mean the input leans in the direction of $w$ (acute angle), and negative scores mean it leans against it (obtuse angle).  
> > (iii) The input $x$ sits exactly on the boundary between "leans with $w$" and "leans against $w$", the line perpendicular to $w$. Many machine-learning models make decisions with exactly this kind of weighted sum, which is why the sign of a dot product matters.

---

### Retention Anchors

**Core primitives**

- A vector is an ordered list of numbers and also an arrow from the origin. Add and scale entry by entry.
- $u\cdot v=\sum u_iv_i$ gives **one number**. $|u|=\sqrt{u\cdot u}$. $\hat u=u/|u|$ has length 1.
- $u\cdot v=|u||v|\cos\theta$, so $\cos\theta=\hat u\cdot\hat v$.

**Causal edges**

- Pythagoras gives the norm, which equals $\sqrt{u\cdot u}$.
- Expanding $(u-v)\cdot(u-v)$ gives one expression for $|u-v|^2$. The unit circle plus $\sin^2+\cos^2=1$ gives the law-of-cosines expression. Equating them gives the angle formula.
- The sign of $\cos\theta$ gives the sign of $u\cdot v$: positive means acute, zero means perpendicular, and negative means obtuse.
- $u\cdot\hat v=|u|\cos\theta$ is the shadow of $u$ on $v$'s line.

**Boundary conditions**

- The angle formula needs **nonzero** vectors.
- Scaling by a positive number scales $u\cdot v$ but not $\theta$. A negative scale replaces $\theta$ by $\pi-\theta$.
- $u\cdot v=0$ for nonzero vectors means perpendicular, not "one is zero."

**Forward bridge (preview only; nothing here is used yet).** Later, when a function of several variables is differentiated, the slopes along each axis will be collected into one vector called the **gradient**. The rate of change in any chosen direction will then be that gradient dotted with a unit vector. The same formula above shows why the rate is largest when the direction aligns with the gradient ($\cos\theta=1$), and why moving perpendicular to it ($\cos\theta=0$) changes nothing at first order. That fact underlies physics fields and gradient-based learning, and you now have the tool it rests on.
