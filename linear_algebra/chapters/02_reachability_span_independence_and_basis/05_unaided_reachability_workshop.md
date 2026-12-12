## Unaided Reachability Workshop

*Chapter 2 of 8 · Unit 24 of 53 · capstone of the chapter on reachability (what you can reach by combining vectors)*

### Advance Organizer

**Where you are.** Over the last four units you built a toolkit, one piece at a time, each with its own prompt:

| Unit | Tool | Question it answers |
| --- | --- | --- |
| ch02.it01 | Linear combination, span | "Which points can I reach by scaling and adding these vectors?" |
| ch02.it02 | Independence, zero-combination test | "Is any vector a wasted ingredient?" |
| ch02.it03 | Basis, coordinates | "What is the smallest kit that still reaches everything, and what recipe hits a given target?" |
| ch02.it04 | 3D and *n* components | Quick refresher: the same ideas work with 3, 4, or *n* components, and a span can be a point, a line, a plane, or more, always through the origin. |

**The problem this unit solves.** Until now each tool came with its own prompt, such as "test independence here." Real problems hand you a pile of vectors with no instructions. This unit turns the four tools into one routine you run on your own. It introduces two named ideas:

1. **Span-and-independence diagnosis.** This is a fixed routine you run on any unfamiliar set of vectors. *Diagnosis* here simply means working out what is going on before anyone tells you.
2. **Defending a claim with picture and algebra.** Every conclusion must come with two kinds of evidence, a geometric reason and a calculation, and the two must agree.

**Why it matters next.** In Chapter 3 space itself starts to move. The questions "what can be reached?" and "what is redundant?" come back in a new form, and you will need to answer them without help.

---

> [!question] Entry Prediction  
> In the plane, take $\mathbf{u}=(1,2)$, $\mathbf{v}=(3,6)$, $\mathbf{w}=(2,1)$, $\mathbf{z}=(5,5)$. Build the set up one vector at a time: $\{\mathbf{u}\}$, then $\{\mathbf{u},\mathbf{v}\}$, then $\{\mathbf{u},\mathbf{v},\mathbf{w}\}$, then $\{\mathbf{u},\mathbf{v},\mathbf{w},\mathbf{z}\}$.  
> **Predict** the span at each stage (point, line, or whole plane). Which of the three additions actually make the span bigger? Commit to an answer before opening.

> [!check]- Answer & Why
>
> - $\{\mathbf{u}\}$: a **line** through the origin in direction $(1,2)$.
> - $\{\mathbf{u},\mathbf{v}\}$: the **same line**. Since $\mathbf{v}=3\mathbf{u}$, $\mathbf{v}$ points along a direction you already had.
> - $\{\mathbf{u},\mathbf{v},\mathbf{w}\}$: the **whole plane**. $\mathbf{w}=(2,1)$ is not a multiple of $(1,2)$, so it adds a genuinely new direction.
> - $\{\mathbf{u},\mathbf{v},\mathbf{w},\mathbf{z}\}$: still the **whole plane**. The plane is already everything, so there is no room left to grow.
>
> Only **one** of the three additions enlarged the span. The cause is this: a new vector enlarges the span only when it points somewhere you could not already reach. If you predicted "each new vector adds something," keep that in mind. The misconception section below takes it apart.

---

### Concrete-to-Abstract Model

#### Concrete: sliders on a robot arm

Picture a robot arm with several **sliders**. Each slider pushes the hand along one fixed direction, by any amount, forward or backward. The places the hand can reach form the **span** of the slider directions.

Now suppose you install a new slider whose direction can already be produced by combining the old ones. The arm reaches no new places. The new slider is **redundant**, which means it duplicates reach you already had. In algebra terms, the set of slider directions is now **dependent**.

#### Representational: the entry example drawn

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 330 300" width="330" height="300" role="img" aria-labelledby="svgt1">  
<title id="svgt1">Redundant versus new direction in the plane (svg_diagram)</title>  
<line x1="20" y1="260" x2="310" y2="260" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="285" x2="40" y2="15" stroke="currentColor" stroke-width="1" />  
<text x="300" y="276" font-size="11" fill="currentColor">x</text>  
<text x="46" y="22" font-size="11" fill="currentColor">y</text>  
<line x1="28" y1="284" x2="160" y2="20" stroke="`#7f8c8d`" stroke-width="1.5" stroke-dasharray="6,4" />  
<text x="165" y="28" font-size="11" fill="`#7f8c8d`">span{u, v} is a line</text>  
<line x1="40" y1="260" x2="145" y2="50" stroke="`#2471a3`" stroke-width="5" opacity="0.45" marker-end="url(#ah2)" />  
<text x="152" y="58" font-size="12" fill="`#2471a3`">v = (3,6) = 3u, redundant</text>  
<line x1="40" y1="260" x2="75" y2="190" stroke="`#c0392b`" stroke-width="2.5" marker-end="url(#ah1)" />  
<text x="80" y="195" font-size="12" fill="`#c0392b`">u = (1,2)</text>  
<line x1="40" y1="260" x2="110" y2="225" stroke="`#1e8449`" stroke-width="2.5" marker-end="url(#ah3)" />  
<text x="116" y="230" font-size="12" fill="`#1e8449`">w = (2,1), leaves the line</text>  
<text x="150" y="250" font-size="11" fill="currentColor">adding w fills the plane</text>  
</svg>

What the drawing shows is the **structure**. $\mathbf{v}$ lies on the dashed line, so it adds nothing. $\mathbf{w}$ leaves the line, so it adds a dimension.

#### Abstract: the invariant

An **invariant** is a fact that stays true however you rearrange the work. This is the one that drives the whole unit:

$$
\text{dimension of the span} = \text{number of genuinely new directions} = \text{size of any basis of the span}
$$

It is the same number whichever order you list the vectors in, and whichever redundant ones you discard. Counting new directions therefore tells you the shape of the span: 0 means a point, 1 a line, 2 a plane, 3 all of 3D, and so on up to $n$ for all of $n$-space.

---

### The Diagnosis Routine

The **keep-or-drop sweep** puts the invariant into practice. Walk through the vectors in order and keep each one only if it **cannot** be built from the vectors you have already kept. The zero vector is always dropped, because it adds no direction.

```mermaid
flowchart TD
  A["Given: vectors v1..vk with n components, plus an optional target t"] --> B["Take the next vector in the list"]
  B --> C{"Can it be built from the vectors already kept?"}
  C -- "yes: dependent" --> D["Drop it. The span is unchanged."]
  C -- "no: new direction" --> E["Keep it. The dimension goes up by 1."]
  D --> F{"More vectors left?"}
  E --> F
  F -- yes --> B
  F -- no --> G["Kept vectors = a basis of the span. Count = dimension."]
  G --> H{"Target t: does t = x1 b1 + x2 b2 + ... have a solution?"}
  H -- "consistent" --> I["Coordinates (x1, x2, ...) relative to the basis"]
  H -- "inconsistent" --> J["t lies outside the span"]
  I --> K["Defend every claim: picture and algebra must agree"]
  J --> K
```

**The defense contract.** Each claim type has its own geometric reason and its own **certificate**, a small piece of algebra anyone can check in seconds.

| Claim | Picture evidence | Algebra certificate |
| --- | --- | --- |
| "The set is **dependent**." | One arrow lies in the line or plane of the others. | A zero combination that is not all zeros, e.g. $\mathbf{c}-2\mathbf{a}-3\mathbf{b}=\mathbf{0}$. |
| "The set is **independent**." | Each arrow leaves the span of the ones before it. | The zero-combination test forces every coefficient to be 0. |
| "The span is a line, a plane, or all of space." | Count the arrows that point in genuinely new directions. | Count the vectors kept in the sweep. |
| "$\mathbf{t}$ has coordinates $(x_1,x_2,\dots)$." | Tip-to-tail path to $\mathbf{t}$. | Substitute the coordinates back in and check they reproduce $\mathbf{t}$. |
| "$\mathbf{t}$ is **outside** the span." | $\mathbf{t}$ sticks out of the line or plane. | The equations contradict each other, or a perpendicular witness (defined below) gives a nonzero dot product. |

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example (every step explained)

**Given:** in 3D, $\mathbf{a}=(1,0,2)$, $\mathbf{b}=(0,1,1)$, $\mathbf{c}=(2,3,7)$, with targets $\mathbf{t}=(3,1,7)$ and $\mathbf{s}=(1,1,4)$. No instructions come with them.

**Step 1: Sweep $\mathbf{a}$.** $\mathbf{a}\neq\mathbf{0}$, so **keep** it. *Why:* any single nonzero vector adds one direction.

**Step 2: Sweep $\mathbf{b}$.** Could $\mathbf{b}$ be a multiple of $\mathbf{a}$, say $\mathbf{b}=k\mathbf{a}$? The first components give $0=k\cdot 1$, so $k=0$. But the second components give $1=k\cdot0=0$, which is impossible. So **keep** $\mathbf{b}$. *Why:* with only two vectors, "dependent" means exactly "one is a multiple of the other" (ch02.it02).

**Step 3: Sweep $\mathbf{c}$.** Try $\mathbf{c}=x\mathbf{a}+y\mathbf{b}$:

$$
x(1,0,2)+y(0,1,1)=(x,\;y,\;2x+y)=(2,3,7)
$$

The first two components force $x=2$ and $y=3$. The third component is the real test: $2(2)+3=7$. ✓ So $\mathbf{c}=2\mathbf{a}+3\mathbf{b}$, and we **drop** $\mathbf{c}$. *Why:* the first two components decide $x$ and $y$, and the third either agrees or it doesn't. Here it agrees.

**Step 4: Conclude.** The set $\{\mathbf{a},\mathbf{b},\mathbf{c}\}$ is **dependent**, with certificate $\mathbf{c}-2\mathbf{a}-3\mathbf{b}=\mathbf{0}$. The basis of the span is $\{\mathbf{a},\mathbf{b}\}$, the dimension is 2, and so the span is a **plane through the origin**, not all of 3D.

**Step 5: Coordinates of $\mathbf{t}=(3,1,7)$.** Solve $(x,y,2x+y)=(3,1,7)$. This gives $x=3$, $y=1$, and the third-component check is $6+1=7$ ✓. So $\mathbf{t}=3\mathbf{a}+1\mathbf{b}$, with coordinates $(3,1)$ relative to $\{\mathbf{a},\mathbf{b}\}$.

**Step 6: Target $\mathbf{s}=(1,1,4)$.** The first two components force $x=1$, $y=1$, but then the third gives $2+1=3\neq4$. ✗ So $\mathbf{s}$ is **outside** the span.

#### Step 7: Defend with a picture (a second, independent check)

A **perpendicular witness** is a vector $\mathbf{n}$ that is perpendicular to both basis vectors. It is not a new tool, only a dot-product calculation you already know. It works because of linearity: if $\mathbf{n}\cdot\mathbf{a}=0$ and $\mathbf{n}\cdot\mathbf{b}=0$, then for every combination,

$$
\mathbf{n}\cdot(x\mathbf{a}+y\mathbf{b})=x(\mathbf{n}\cdot\mathbf{a})+y(\mathbf{n}\cdot\mathbf{b})=0.
$$

In words: **everything in the plane has dot product 0 with $\mathbf{n}$.** So if some vector has a nonzero dot product with $\mathbf{n}$, it cannot be in the plane.

**Finding $\mathbf{n}=(n_1,n_2,n_3)$:**

- $\mathbf{n}\cdot\mathbf{a}=0$ gives $n_1+2n_3=0$.
- $\mathbf{n}\cdot\mathbf{b}=0$ gives $n_2+n_3=0$.
- Choose $n_3=1$. Then $n_1=-2$ and $n_2=-1$, so $\mathbf{n}=(-2,-1,1)$.

**Testing each vector against $\mathbf{n}$:**

| Vector | Dot product with $\mathbf{n}$ | Verdict | Agrees with algebra? |
| --- | --- | --- | --- |
| $\mathbf{c}$ | $-4-3+7=0$ | flat in the plane | ✓ |
| $\mathbf{t}$ | $-6-1+7=0$ | flat in the plane | ✓ |
| $\mathbf{s}$ | $-2-1+4=1\neq0$ | tilts out of the plane | ✓ |

Both lines of evidence agree, so every claim is defended.

> [!note] Default stated  
> When a problem names no order for the vectors, sweep them in the order listed. A different order may keep different vectors, but the **dimension** comes out the same every time, because that is the invariant.

#### Faded Example: you finish the steps

**Given:** $\mathbf{p}=(1,1,0)$, $\mathbf{q}=(0,1,1)$, $\mathbf{r}=(1,0,1)$, with target $\mathbf{t}=(2,3,1)$.

**Done for you:** the zero-combination test sets $x\mathbf{p}+y\mathbf{q}+z\mathbf{r}=\mathbf{0}$, which gives

$$
(x+z,\;x+y,\;y+z)=(0,0,0).
$$

> [!question] Faded step 1: Independent or dependent?  
> Solve the three equations $x+z=0$, $x+y=0$, $y+z=0$. Is $x=y=z=0$ the **only** solution?

> [!check]- Answer & Why  
> The first equation gives $x=-z$. The second gives $y=-x=z$. Substituting into the third gives $z+z=0$, so $z=0$, and then $x=0$ and $y=0$.
>
> Because all zeros is the only solution, the set is **independent**. *Why this settles it:* a dependent set always has some zero combination with at least one nonzero coefficient (ch02.it02). Here no such combination exists.

> [!question] Faded step 2: Span and dimension?  
> Using your result from step 1, what is the span of $\{\mathbf{p},\mathbf{q},\mathbf{r}\}$? Is the set a basis of something?

> [!check]- Answer & Why  
> There are three independent vectors in 3D, so the dimension is 3 and the span is **all of 3D**. The set is a **basis of 3D**. *Why:* each vector the sweep keeps adds one dimension, and 3D has room for exactly 3.

> [!question] Faded step 3: Coordinates of $\mathbf{t}=(2,3,1)$  
> Solve $x+z=2$, $x+y=3$, $y+z=1$. Hint: add all three equations together first.

> [!check]- Answer & Why  
> Adding all three gives $2(x+y+z)=6$, so $x+y+z=3$. Subtract each original equation from this:
>
> - Subtract $x+y=3$: $z=0$.
> - Subtract $x+z=2$: $y=1$.
> - Subtract $y+z=1$: $x=2$.
>
> **Substitution check:** $2(1,1,0)+1(0,1,1)+0(1,0,1)=(2,3,1)$ ✓. The coordinates are $(2,1,0)$. *Why the hint works:* each variable appears in exactly two of the equations, so the sum treats all three variables evenly.

> [!question] Faded step 4: Defend the claim "span = all of 3D" with a picture  
> Describe the geometric evidence that matches your algebra.

> [!check]- Answer & Why  
> $\mathbf{p}$ and $\mathbf{q}$ span a plane. A witness perpendicular to both is $\mathbf{n}=(1,-1,1)$; check: $1-1+0=0$ and $0-1+1=0$. Now $\mathbf{r}\cdot\mathbf{n}=1-0+1=2\neq0$, so $\mathbf{r}$ tilts **out** of that plane and adds a third direction.
>
> *Picture:* two arrows lie in a flat sheet, and the third stands off the sheet. *Algebra:* only the all-zeros combination gives $\mathbf{0}$. Both agree on 3 dimensions.

#### Misconception Repair: "Adding more vectors always enlarges the span" [Inference: a common pattern]

**Why it feels true.** In the early examples each new vector usually did add a direction: one arrow gives a line, two give a plane. The habit "more ingredients means more dishes" carries over without being checked.

**The counterexamples you have already computed:**

- Adding $\mathbf{c}$ to $\{\mathbf{a},\mathbf{b}\}$: the span stayed the same plane, because $\mathbf{c}=2\mathbf{a}+3\mathbf{b}$.
- Adding $\mathbf{z}=(5,5)$ in the entry prediction: the span stayed the whole plane.
- Adding $\mathbf{m}=(4,4,4)$ to $\{\mathbf{p},\mathbf{q},\mathbf{r}\}$: since $\mathbf{p}+\mathbf{q}+\mathbf{r}=(2,2,2)$, we have $\mathbf{m}=2\mathbf{p}+2\mathbf{q}+2\mathbf{r}$. The span is still all of 3D. It **cannot** grow, because 3D has no fourth direction to offer.

**The general argument** (it works for every case, not just these). Suppose $\mathbf{v}_{\text{new}}=c_1\mathbf{s}_1+\dots+c_k\mathbf{s}_k$. Then any combination that uses $\mathbf{v}_{\text{new}}$ can be rewritten without it:

$$
\alpha_1\mathbf{s}_1+\dots+\alpha_k\mathbf{s}_k+\beta\mathbf{v}_{\text{new}}=(\alpha_1+\beta c_1)\mathbf{s}_1+\dots+(\alpha_k+\beta c_k)\mathbf{s}_k
$$

This uses only substitution and the distributive property. So every point you can reach with $\mathbf{v}_{\text{new}}$, you could already reach without it.

**The corrected rule:**

> Adding a vector enlarges the span **if and only if** the vector lies **outside** the current span.
>
> - Adding a vector **never shrinks** the span: give it coefficient 0 and you keep all of your old reach.
> - In $n$-space, any set of **more than $n$** vectors is dependent, so from that point on, additions cannot enlarge the span at all.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> A classmate says: "I had two independent vectors in 3D, added a third, and the span didn't grow. I must have made an arithmetic mistake." In two or three sentences, explain the condition under which the span would **not** grow, and give one quick test that decides it.

> [!check]- Answer & Why  
> There need not be any mistake. The span stays the same exactly when the third vector **already lies in the plane** of the first two, meaning it is a combination of them.
>
> **Quick test:** find a perpendicular witness $\mathbf{n}$ for the first two vectors and dot it with the third. A result of 0 means the third vector is in the plane and the span does not grow. A nonzero result means the third vector leaves the plane and the span becomes all of 3D.
>
> *Why this is the right cause:* the span grows if and only if the new vector is outside the current span. The number of vectors listed does not matter.

> [!question] Exit 2: Novel application in 4D (no prompts)  
> Vectors with four components: $\mathbf{e}=(1,0,1,0)$, $\mathbf{f}=(0,1,0,1)$, $\mathbf{g}=(1,1,1,1)$, $\mathbf{h}=(1,-1,1,-1)$. A peer claims: "Four vectors in 4D, so they span all of 4D."  
> Run the full diagnosis: span, independence, basis, dimension, the coordinates of $(3,2,3,2)$, and whether $(1,0,0,0)$ is reachable. Defend each claim with both a picture and algebra.

> [!check]- Answer & Why  
> **Sweep:**
>
> - Keep $\mathbf{e}$, since it is nonzero.
> - Keep $\mathbf{f}$: it is not a multiple of $\mathbf{e}$, because $\mathbf{e}$ has a 0 where $\mathbf{f}$ has a 1.
> - Drop $\mathbf{g}$, since $\mathbf{g}=\mathbf{e}+\mathbf{f}$.
> - Drop $\mathbf{h}$, since $\mathbf{h}=\mathbf{e}-\mathbf{f}$.
>
> **Verdict:** the set is **dependent**, with certificates $\mathbf{g}-\mathbf{e}-\mathbf{f}=\mathbf{0}$ and $\mathbf{h}-\mathbf{e}+\mathbf{f}=\mathbf{0}$. The basis is $\{\mathbf{e},\mathbf{f}\}$ and the dimension is **2**, so the span is a plane inside 4D. The peer's claim fails: having four vectors is not the same as having four directions.
>
> **Algebra picture:** every combination has the form $x\mathbf{e}+y\mathbf{f}=(x,y,x,y)$. Reachable points always have **1st component = 3rd** and **2nd component = 4th**.
>
> **Targets:**
>
> - $(3,2,3,2)$ matches that pattern with $x=3$, $y=2$. The coordinates are $(3,2)$. Check: $3\mathbf{e}+2\mathbf{f}=(3,2,3,2)$ ✓.
> - $(1,0,0,0)$ has 1st component $1$ but 3rd component $0$, so it breaks the pattern and is **unreachable**. As a witness check, $\mathbf{n}=(1,0,-1,0)$ is perpendicular to both $\mathbf{e}$ and $\mathbf{f}$, while $\mathbf{n}\cdot(1,0,0,0)=1\neq0$. This confirms the target lies outside the span.
>
> *Transfer point:* the routine worked unchanged in a dimension you cannot draw. The "picture" became a pattern that every reachable vector obeys.

---

### Retention Anchors

**Core primitives**

| Primitive | One-line meaning |
| --- | --- |
| Keep-or-drop sweep | Keep a vector only if the already-kept vectors cannot build it. |
| Dimension | The number of kept vectors, which equals the number of genuinely new directions. |
| Certificate | A small checkable calculation that proves a claim. |
| Perpendicular witness | A vector with dot product 0 against every basis vector. A nonzero dot product against $\mathbf{t}$ proves $\mathbf{t}$ is outside the span. |

**Causal edges**

- New vector outside the span → the span grows by one dimension.
- New vector inside the span → the set becomes dependent → the span is unchanged.
- Kept vectors → independent and spanning → a basis → unique coordinates for each reachable target.
- Inconsistent equations, or a nonzero witness dot product → the target is unreachable.

**Boundary conditions**

- A span is always a point, line, plane, or higher flat piece **through the origin**. It never shrinks when you add vectors.
- In $n$-space there are at most $n$ independent vectors. Any $n$ independent vectors span all of $n$-space. Fewer than $n$ vectors cannot span all of it.
- The zero vector in a set makes the set dependent automatically.
- Coordinates are defined **only** relative to a basis. A dependent set gives a target more than one recipe.
- Defense rule: when the picture and the algebra disagree, you have made an error. Recheck before claiming anything.
