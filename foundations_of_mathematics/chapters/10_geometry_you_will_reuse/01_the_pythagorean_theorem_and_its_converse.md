## The Pythagorean Theorem and Its Converse

### Advance Organizer

**Where you are.** This is the first unit of Chapter 10, *Geometry You Will Reuse*. The unit connects three earlier ideas to one famous relationship among side lengths.

**Quick refreshers.**

- **Similar triangles** (Chapter 5): triangles with the same shape, where every pair of matching sides has the same ratio.
- **Roots** (Chapter 6): $\sqrt{N}$ means the *nonnegative* number whose square is $N$, so $\sqrt{169}=13$ and not $-13$.
- **Multiplying polynomials** (Chapter 7): $(a+b)^2 = a^2 + 2ab + b^2$. The middle term $2ab$ is easy to forget, and it matters here.

**New vocabulary.** A **right angle** is a square corner, $90^\circ$. A **right triangle** has one right angle. Its two sides that form the right angle are the **legs**. The side opposite the right angle is the **hypotenuse**, and this unit calls its length $c$. The legs have lengths $a$ and $b$. All lengths are positive numbers in the same unit.

**The problem this unit solves.** Two questions come up constantly:

1. I know a triangle has a right angle and I know two sides. What is the third?
2. I know all three sides. Does the triangle have a right angle?

The first question uses the **theorem**. The second uses its **converse**, which is a separate statement that needs its own justification.

> [!question] Entry Prediction  
> A right triangle has legs of length $3$ and $4$. Commit to a guess before reading on: is the hypotenuse **(a)** $7$, **(b)** $5$, **(c)** $6$, or **(d)** impossible to tell from the legs alone?

> [!check]- Answer & Why  
> The answer is **(b) 5**. Choice (a) is the common trap: $3+4=7$ is the length of the path along *both* legs, but the hypotenuse is a straight shortcut across, so it must be shorter than $7$. The legs do determine the hypotenuse, so (d) is wrong. The reason is the area picture below, where squares of side $3$ and $4$ have areas $9$ and $16$, and $9+16=25$ is the area of a square of side $5$.

### Concrete-to-Abstract Model

#### Step 1: A grounded case

Take the $3$-$4$-$5$ right triangle and build a square on each side. Their areas are $3^2=9$, $4^2=16$, and $5^2=25$. Notice that $9+16=25$. The claim is that this is no accident: in *every* right triangle, the square on the hypotenuse has the same area as the two squares on the legs combined.

#### Step 2: A picture that explains why

Take a big square whose side is $a+b$, which is $3+4=7$ here. Cut it in two different ways. Both cuts use the **same four right triangles**, each with legs $a$ and $b$ (identical copies, meaning one fits exactly on top of another).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 210" role="img" aria-label="(svg_diagram) The same big square of side a+b cut two ways" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>(svg_diagram) The same big square of side a+b cut two ways, using the same four triangles</title>  
<g stroke="currentColor" stroke-width="1.5">  
<polygon points="80,30 160,30 160,90" fill="currentColor" fill-opacity="0.3" />  
<polygon points="160,90 160,170 100,170" fill="currentColor" fill-opacity="0.3" />  
<polygon points="100,170 20,170 20,110" fill="currentColor" fill-opacity="0.3" />  
<polygon points="20,110 20,30 80,30" fill="currentColor" fill-opacity="0.3" />  
<polygon points="80,30 160,90 100,170 20,110" fill="currentColor" fill-opacity="0.08" />  
<rect x="200" y="30" width="80" height="80" fill="currentColor" fill-opacity="0.08" />  
<rect x="280" y="110" width="60" height="60" fill="currentColor" fill-opacity="0.08" />  
<polygon points="280,30 340,30 340,110" fill="currentColor" fill-opacity="0.3" />  
<polygon points="280,30 280,110 340,110" fill="currentColor" fill-opacity="0.3" />  
<polygon points="200,110 280,110 280,170" fill="currentColor" fill-opacity="0.3" />  
<polygon points="200,110 200,170 280,170" fill="currentColor" fill-opacity="0.3" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="90" y="104">c² = 25</text>  
<text x="50" y="22">a = 3</text>  
<text x="120" y="22">b = 4</text>  
<text x="240" y="74">b² = 16</text>  
<text x="310" y="144">a² = 9</text>  
<text x="240" y="22">b = 4</text>  
<text x="310" y="22">a = 3</text>  
<text x="90" y="196">Cut 1: c² + 4 triangles</text>  
<text x="270" y="196">Cut 2: a² + b² + 4 triangles</text>  
</g>  
</svg>

In Cut 1 the tilted middle shape is a square, for two reasons:

- Each of its four sides is the hypotenuse of one of the identical triangles, so all four sides equal $c$.
- At each corner of the middle shape, three angles sit along a straight line, which totals $180^\circ$. Two of them are the acute (smaller than $90^\circ$) angles of triangles, and by the triangle angle sum they add to $180^\circ-90^\circ=90^\circ$. The remaining angle is $180^\circ-90^\circ=90^\circ$.

In Cut 2, the two rectangles are each $a$ by $b$. Each rectangle is split by a diagonal into two identical triangles. This is the same area picture you used for distribution.

#### Step 3: The invariant, with a reason beside every line

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Big square area $= c^2 + T$, where $T$ is the total area of the four triangles | Cut 1: the tilted square plus the triangles |
| 2 | Big square area $= a^2 + b^2 + T$ | Cut 2: two squares plus the same triangles |
| 3 | $c^2 + T = a^2 + b^2 + T$ | Both lines are the area of one square, and equality is chainable |
| 4 | $c^2 = a^2 + b^2$ | Subtract $T$ from both sides |

This proof never needed a triangle area formula. The triangle area $T$ cancelled. As a consistency check, expanding $(a+b)^2 = a^2+2ab+b^2$ shows that $T = 2ab$, which is the two rectangles. With $3$ and $4$: $49 = 25 + 24$, and $24 = 2\cdot 3\cdot 4$. ✓

**The Pythagorean Theorem.** *If a triangle has a right angle, then $a^2+b^2=c^2$, where $c$ is the hypotenuse.*

#### Step 4: The converse

You know from implications that **the converse** of "If P then Q" is "If Q then P", and a true statement's converse is not automatically true. The converse here is:

*If a triangle has sides $a$, $b$, $c$ with $a^2+b^2=c^2$, then it has a right angle, opposite the side $c$.*

It needs its own proof:

1. Build a new triangle $R$ with a right angle whose legs are exactly $a$ and $b$. Call its hypotenuse $h$. *(Such a triangle can always be drawn.)*
2. $h^2 = a^2+b^2$. *(The theorem, applied to $R$.)*
3. $c^2 = a^2+b^2$. *(Given.)*
4. So $h^2 = c^2$. *(Both equal $a^2+b^2$.)*
5. $h = c$. *(Square-root property: $h=\pm c$, but lengths are positive.)*
6. The original triangle and $R$ have all three pairs of matching sides equal, so every ratio is $1$. The triangles are therefore similar and have the same angles. *(Similarity: equal ratios of all corresponding sides.)*
7. $R$ has a right angle between sides $a$ and $b$, so the original does too, opposite $c$.

```mermaid
flowchart LR
  R["Triangle has a right angle"] -->|"Theorem: proved by the area cuts"| S["a² + b² = c² (c is the hypotenuse)"]
  S -->|"Converse: proved by building a right triangle R"| R
```

Together the two arrows say "right angle **if and only if** $a^2+b^2=c^2$". The theorem's contrapositive also holds: if $a^2+b^2\neq c^2$, the triangle is *not* right.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: Using the theorem (right angle known → find a side)

A right triangle has legs $5$ and $12$. Find the hypotenuse.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $c$ is the side opposite the right angle, so $a=5$, $b=12$ | The hypotenuse is never a leg, so label it first |
| 2 | $c^2 = 5^2 + 12^2$ | The theorem, valid because the triangle is right |
| 3 | $c^2 = 25 + 144 = 169$ | Powers before addition |
| 4 | $c = \sqrt{169} = 13$ | Square-root property. We reject $-13$ because a length is positive |

#### Worked Example B: Using the converse (three sides known → decide)

Is a triangle with sides $8$, $15$, $17$ a right triangle?

| Step | Work | Why |
| --- | --- | --- |
| 1 | Let $c = 17$, the **longest** side | A right angle sits opposite the longest side, so test with it as $c$ |
| 2 | $a^2+b^2 = 64+225 = 289$ | Compute the legs' side |
| 3 | $c^2 = 17^2 = 289$ | Compute the other side |
| 4 | $289 = 289$, so the triangle is right, with the right angle opposite the side $17$ | The converse |

If you wrongly chose $c=15$, you would get $64+289=353\neq225$ and falsely conclude "not right". The longest side must play the role of $c$.

> [!question] Faded Step  
> A right triangle has hypotenuse $25$ and one leg $7$. Complete the blanks to find the other leg $b$.
>
> 1. $7^2 + b^2 = \underline{\quad}^2$ (the theorem)
> 2. $b^2 = \underline{\quad} - \underline{\quad}$ (same operation on both sides: subtract $7^2$)
> 3. $b^2 = \underline{\quad}$
> 4. $b = \underline{\quad}$ (why not a second answer?)

> [!check]- Answer & Why
>
> 1. $7^2+b^2=25^2$, since $25$ is the hypotenuse and sits alone on one side.
> 2. $b^2 = 25^2 - 7^2$. Subtracting $49$ from both sides keeps the equation balanced.
> 3. $b^2 = 625-49 = 576$.
> 4. $b=\sqrt{576}=24$. The equation $b^2=576$ also has the solution $-24$, but $b$ is a length, so only the positive root fits. Verify: $49+576=625=25^2$ ✓.

#### Misconception Repair

**Myth 1: "In a right triangle, $a+b=c$."**  
Test it on $3$-$4$-$5$: $3+4=7\ne5$. The deeper reason is that if $c=a+b$, then $c^2=(a+b)^2=a^2+2ab+b^2$. That is larger than $a^2+b^2$ by $2ab$, which is positive. This would contradict the theorem. The theorem has *squares* of the sides, and squaring a sum creates the cross term $2ab$ that squaring the parts separately does not.

**Myth 2: "The relation $a^2+b^2=c^2$ holds in every triangle."**  
A counterexample is enough to refute a "for all" claim. Take sides $2$, $3$, $4$ with $c=4$ the longest: $4+9=13$, but $4^2=16$. By the contrapositive, this triangle is not right. The theorem's hypothesis, *a right angle*, is what makes the relation true.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (explain).** In the area proof, the same four triangles appear in both cuts. Why does that let you conclude $c^2=a^2+b^2$, and what would break if the two cuts used different triangles?
>
> **Part 2 (apply).** A carpenter checks whether the corner of a frame is square by measuring $90$ cm along one edge, $120$ cm along the other, and the straight distance between those two marks. (a) She reads $150$ cm. Is the corner square? (b) A second frame reads $148$ cm for the same marks. What can she conclude, and which statement justifies it?

> [!check]- Answer & Why  
> **Part 1.** Both cuts fill the *same* big square, so their total areas are equal. Since the triangle pieces are identical in the two cuts, they contribute the same area $T$ to both sides, and subtracting $T$ leaves $c^2=a^2+b^2$. If the cuts used different triangles, the $T$ values would differ and would not cancel, so the equation would not follow.
>
> **Part 2.** (a) Take $c=150$, the longest. $90^2+120^2=8100+14400=22500$, and $150^2=22500$. These are equal, so the converse says the corner is square. The units are cm², which cancel out of the comparison. (b) $148^2=21904\neq 22500$. If the corner were right, the theorem would force equality, so by the theorem's **contrapositive** the corner is *not* square. The theorem rules out a right angle here, and no separate converse is needed for this conclusion.

### Retention Anchors

**Core primitives**

- Right triangle, legs $a,b$, hypotenuse $c$ (opposite the right angle, always the longest side).
- Theorem: right angle $\Rightarrow a^2+b^2=c^2$.
- Converse: $a^2+b^2=c^2$ (with $c$ the longest) $\Rightarrow$ right angle.

**Causal edges**

- Equal area of one square, cut two ways, plus the same four triangles, gives $c^2=a^2+b^2$.
- $(a+b)^2$ contains the extra $2ab$, which is why $a+b\ne c$.
- Same three side lengths means similar triangles (all ratios $1$), so the angles match. That is why the converse works.
- Triangle angle sum gives the tilted middle shape its $90^\circ$ corners.

**Boundary conditions**

- The theorem needs a right angle. It fails in general triangles, as $2,3,4$ shows.
- $c$ is the hypotenuse, or in a converse test the longest side, never just any side.
- Solving $x^2=N$ for a length means taking the positive root.
- Use the theorem to find a side. Use the converse to decide whether an angle is right. If $a^2+b^2\neq c^2$, the triangle is not right.

Next up, ch10.it02 puts this relation to work.
