## Linear Independence

### Advance Organizer

**Where you are.** In the last unit you built *linear combinations* (scale some arrows, then add them tip-to-tail) and the *span* (every point you can reach that way). A span can be a single point, a line, or a whole plane.

**The problem this unit solves.** Suppose you are handed two arrows. Are both of them really helping you reach new places, or is one just repeating the other? Answering this by looking at a picture is quick but unreliable. Answering it by algebra is slower but certain. You will learn both, and how to make them agree.

**Tools you already have.**

- *Span* tells you which points are reachable.
- *Elimination and substitution* (from Two Equations, Two Unknowns) solve two equations for two unknowns. A pair of equations can have exactly one solution or infinitely many solutions, and that distinction is exactly what this unit uses.

**New terms, defined as we go.**

- **Redundant vector:** a vector you could delete without shrinking the span, because the remaining vectors already reach everything it reaches.
- **Linearly dependent / linearly independent:** a pair of vectors is *dependent* if one of them is redundant, and *independent* if neither is.
- **Zero-combination test:** an algebra test that settles dependence using the equation $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$.

All vectors in this unit have two components, like $(2,1)$.

> [!question] Entry Prediction  
> Take $\mathbf{a} = (1,2)$ and $\mathbf{b} = (3,6)$. Sketch both from the origin. If you build every linear combination $c_1\mathbf{a} + c_2\mathbf{b}$, will the span be a point, a line, or the whole plane? Does $\mathbf{b}$ add anything that $\mathbf{a}$ alone could not reach?
>
> > [!check]- Answer & Why  
> > The span is a **line**, and $\mathbf{b}$ adds nothing. Since $\mathbf{b} = (3,6) = 3\cdot(1,2) = 3\mathbf{a}$, the arrow $\mathbf{b}$ points along the same line as $\mathbf{a}$ and is just a stretched copy of it. Any combination $c_1\mathbf{a} + c_2\mathbf{b} = (c_1 + 3c_2)\,\mathbf{a}$ is still a scalar multiple of $\mathbf{a}$, so the second vector never leaves $\mathbf{a}$'s line. Having two arrows did not give two independent directions of travel.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case

Imagine walking on a flat field where you may only take two kinds of moves. Move $\mathbf{a}$ is "1 step east, 2 steps north." Move $\mathbf{b}$ is "3 steps east, 6 steps north." You can repeat each move any number of times, or run it backward (a negative scale).

Because $\mathbf{b}$ is exactly three copies of $\mathbf{a}$, you can only ever walk along one straight road. Now replace $\mathbf{b}$ with $\mathbf{c} = (1,3)$. That move points off the road, and mixing $\mathbf{a}$ and $\mathbf{c}$ lets you leave the road and reach other places.

#### Step 2: The structural picture

The left panel shows a **dependent** pair (both arrows on one line). The right panel shows an **independent** pair (two different directions).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto">  
 <title id="t1">Dependent versus independent pair of vectors (svg_diagram)</title>  
 <desc id="d1">Left: a=(1,2) and b=(3,6) lie along one line through the origin. Right: u=(2,1) and v=(1,3) point in different directions.</desc>  
 <g fill="none" stroke="currentColor" stroke-width="1" opacity="0.5">  
 <line x1="30" y1="240" x2="260" y2="240" /><line x1="80" y1="270" x2="80" y2="20" />  
 <line x1="350" y1="240" x2="610" y2="240" /><line x1="400" y1="270" x2="400" y2="20" />  
 </g>  
 <line x1="80" y1="240" x2="140" y2="120" stroke="currentColor" stroke-dasharray="4 4" opacity="0.35" />  
 <line x1="140" y1="120" x2="170" y2="60" stroke="currentColor" stroke-dasharray="4 4" opacity="0.35" />  
 <line x1="80" y1="240" x2="110" y2="180" stroke="`#c0392b`" stroke-width="3" marker-end="url(#arrA)" />  
 <line x1="80" y1="240" x2="170" y2="60" stroke="`#2471a3`" stroke-width="2" marker-end="url(#arrB)" />  
 <text x="118" y="190" fill="`#c0392b`" font-size="14">a = (1,2)</text>  
 <text x="176" y="70" fill="`#2471a3`" font-size="14">b = (3,6) = 3a</text>  
 <text x="40" y="282" fill="currentColor" font-size="13">Dependent: b sits on a's line</text>  
 <line x1="400" y1="240" x2="460" y2="210" stroke="`#c0392b`" stroke-width="3" marker-end="url(#arrA)" />  
 <line x1="400" y1="240" x2="430" y2="150" stroke="`#2471a3`" stroke-width="3" marker-end="url(#arrB)" />  
 <text x="466" y="212" fill="`#c0392b`" font-size="14">u = (2,1)</text>  
 <text x="436" y="150" fill="`#2471a3`" font-size="14">v = (1,3)</text>  
 <text x="360" y="282" fill="currentColor" font-size="13">Independent: different directions</text>  
</svg>

#### Step 3: The invariant (the zero-combination test)

The picture suggests an algebra test. Ask: **can I scale the two vectors and add them to land exactly back at the origin, $\mathbf{0} = (0,0)$?**

You can always do this by the *trivial* choice $c_1 = 0$, $c_2 = 0$ (scale both by zero). That choice tells you nothing. The question is whether a **nontrivial** choice exists, meaning at least one of $c_1, c_2$ is not zero.

- In the dependent picture, "3 copies of $\mathbf{a}$ forward, then $\mathbf{b}$ backward" returns to the origin: $3\mathbf{a} - \mathbf{b} = \mathbf{0}$. A nontrivial return trip exists.
- In the independent picture, the only way to return to the origin is to do nothing.

> **Definition (zero-combination test).** Two vectors $\mathbf{v}_1, \mathbf{v}_2$ are **linearly independent** if the *only* solution of $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$ is $c_1 = c_2 = 0$. They are **linearly dependent** if some solution has $c_1 \neq 0$ or $c_2 \neq 0$.

Why this matches "redundant": if $c_1 \neq 0$, you can rearrange $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$ into $\mathbf{v}_1 = -\tfrac{c_2}{c_1}\mathbf{v}_2$. Then $\mathbf{v}_1$ is just a scalar multiple of $\mathbf{v}_2$, so it is redundant. If instead $c_2 \neq 0$, the same move makes $\mathbf{v}_2$ redundant.

```mermaid
flowchart TD
    A["Two vectors v1, v2"] --> B["Write c1*v1 + c2*v2 = 0 as two equations in c1, c2"]
    B --> C["Solve by elimination or substitution"]
    C --> D{"Only c1 = 0, c2 = 0 works?"}
    D -- "Yes: exactly one solution" --> E["INDEPENDENT: neither vector is redundant"]
    D -- "No: infinitely many solutions" --> F["DEPENDENT: pick any nonzero solution; one vector is a scalar multiple of the other"]
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: An independent pair

**Question.** Are $\mathbf{u} = (2,1)$ and $\mathbf{v} = (1,3)$ independent?

**Step 1: Write the zero-combination equation.** Scale each vector and add component by component:

$$
c_1(2,1) + c_2(1,3) = (0,0).
$$

*Why:* the test asks whether any scaling other than zero-and-zero returns to the origin.

**Step 2: Split into one equation per component.** First components: $2c_1 + c_2 = 0$. Second components: $c_1 + 3c_2 = 0$. *Why:* two vectors are equal only when their components are equal, so one vector equation becomes two ordinary equations, the kind you solved earlier.

**Step 3: Solve by substitution.** From the first equation, $c_2 = -2c_1$. Put that into the second: $c_1 + 3(-2c_1) = c_1 - 6c_1 = -5c_1 = 0$. So $c_1 = 0$, and then $c_2 = -2(0) = 0$. *Why:* dividing by $-5$ forces $c_1 = 0$, and the first equation then forces $c_2 = 0$.

**Step 4: Check by substitution.** $0\cdot(2,1) + 0\cdot(1,3) = (0,0)$ ✓. The solution is unique.

**Conclusion.** Only the trivial solution exists, so $\mathbf{u}$ and $\mathbf{v}$ are **independent**. This agrees with the picture: they point in visibly different directions.

#### Worked Example 2: A dependent pair

**Question.** Are $\mathbf{a} = (1,2)$ and $\mathbf{b} = (3,6)$ independent?

**Step 1: Equations.** $c_1(1,2) + c_2(3,6) = (0,0)$ gives

$$
c_1 + 3c_2 = 0, \qquad 2c_1 + 6c_2 = 0.
$$

**Step 2: Eliminate.** Subtract 2 times the first equation from the second: $(2c_1 + 6c_2) - 2(c_1 + 3c_2) = 0 - 0$, which simplifies to $0 = 0$. *Why:* the second equation is just double the first, so it contains no new information. This is the "infinitely many solutions" situation from two-equations-two-unknowns, where two equations describe the same line.

**Step 3: Describe the solutions.** Only one real equation remains, $c_1 = -3c_2$. Choose $c_2 = 1$ to get $c_1 = -3$.

**Step 4: Check by substitution.** $-3(1,2) + 1\cdot(3,6) = (-3,-6) + (3,6) = (0,0)$ ✓. A **nontrivial** solution exists.

**Conclusion.** $\mathbf{a}$ and $\mathbf{b}$ are **dependent**, and $\mathbf{b} = 3\mathbf{a}$ is the redundant vector.

> [!note] Two equations, two possible outcomes  
> The zero-combination equations always have the trivial solution $(0,0)$. So there are only two possibilities: that is the *only* solution (independent), or there are *infinitely many* (dependent). "No solution" can never happen here.

#### Faded Practice 1

Test $\mathbf{p} = (2,-1)$ and $\mathbf{q} = (-4,2)$. The equations are $2c_1 - 4c_2 = 0$ and $-c_1 + 2c_2 = 0$.

> [!question] Fill in the missing steps
>
> 1. Multiply the second equation by $2$. What do you notice about the result compared with the first equation?
> 2. Choose $c_2 = 1$ and find $c_1$.
> 3. Verify by substituting, and decide: dependent or independent?
>
> > [!check]- Answer & Why
> >
> > 1. Multiplying $-c_1 + 2c_2 = 0$ by $2$ gives $-2c_1 + 4c_2 = 0$, which is the first equation multiplied by $-1$. The equations are the same line, so only one real constraint remains.
> > 2. From $-c_1 + 2c_2 = 0$ we get $c_1 = 2c_2$, so $c_2 = 1$ gives $c_1 = 2$.
> > 3. $2(2,-1) + 1\cdot(-4,2) = (4,-2) + (-4,2) = (0,0)$ ✓. A nontrivial solution exists, so the pair is **dependent**. Indeed $\mathbf{q} = -2\mathbf{p}$: the arrows point in exactly opposite directions along one line. Opposite arrows are still dependent, because the scalar can be negative.

#### Faded Practice 2

Test $\mathbf{r} = (3,1)$ and $\mathbf{s} = (1,2)$. This time, set up the equations yourself.

> [!question] Decide independence by the zero-combination test  
> Write the two equations, solve them, and state your conclusion.
>
> > [!check]- Answer & Why  
> > The equations are $3c_1 + c_2 = 0$ and $c_1 + 2c_2 = 0$. From the first, $c_2 = -3c_1$. Substituting into the second gives $c_1 - 6c_1 = -5c_1 = 0$, so $c_1 = 0$ and $c_2 = 0$. The trivial solution is the only one, so $\mathbf{r}$ and $\mathbf{s}$ are **independent**. Sanity check with a sketch: $(3,1)$ is shallow and $(1,2)$ is steep, so they clearly do not share a line.

#### Misconception Repair

> [!warning] Misconception: "If two vectors are not perpendicular, they must be dependent."  
> **Why it feels right:** perpendicular vectors look like the most "different" pair, so people assume anything less is "too similar."
>
> **Refutation by counterexample.** Take $(1,0)$ and $(1,1)$. Their dot product is $1\cdot 1 + 0\cdot 1 = 1 \neq 0$, so they are **not** perpendicular. Yet the equations $c_1 + c_2 = 0$ and $c_2 = 0$ force $c_2 = 0$ and then $c_1 = 0$. They are **independent**. Also, the example $\mathbf{u} = (2,1)$, $\mathbf{v} = (1,3)$ above has dot product $2 + 3 = 5 \neq 0$ and is independent.
>
> **What independence really needs.** Only that the vectors do **not lie on the same line through the origin**. Any angle other than $0^\circ$ or $180^\circ$ works, not just $90^\circ$.
>
> **What is true.** The converse direction does hold: two nonzero perpendicular vectors are always independent. If $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$, take the dot product of both sides with $\mathbf{v}_1$. The perpendicular term vanishes, leaving $c_1|\mathbf{v}_1|^2 = 0$, so $c_1 = 0$. The same argument gives $c_2 = 0$. Perpendicular is *sufficient* for independence, not *necessary*, which is a standard if-then versus converse trap.

> [!warning] Special case: the zero vector  
> If one of the two vectors is $\mathbf{0} = (0,0)$, the pair is always dependent. Take $\mathbf{v}_1 = \mathbf{0}$: then $1\cdot\mathbf{v}_1 + 0\cdot\mathbf{v}_2 = \mathbf{0}$ is a nontrivial solution. The zero vector adds nothing to any span.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain **why** finding a nonzero solution to $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$ means one of the vectors is redundant (does not enlarge the span).
>
> > [!check]- Answer & Why  
> > Suppose a solution has $c_1 \neq 0$. Rearranging gives $\mathbf{v}_1 = -\tfrac{c_2}{c_1}\mathbf{v}_2$, so $\mathbf{v}_1$ is a scalar multiple of $\mathbf{v}_2$ and lies on its line. Any combination $a\mathbf{v}_1 + b\mathbf{v}_2$ then equals $\left(b - a\tfrac{c_2}{c_1}\right)\mathbf{v}_2$, a multiple of $\mathbf{v}_2$ alone. Deleting $\mathbf{v}_1$ therefore loses nothing: $\mathbf{v}_1$ was redundant. (If instead $c_2 \neq 0$, the same argument shows $\mathbf{v}_2$ is redundant.) The key causal step is that a nonzero coefficient lets you solve for that vector in terms of the other.

> [!question] Novel application  
> The vectors $\mathbf{w}_1 = (1,k)$ and $\mathbf{w}_2 = (2,6)$ depend on a number $k$. For which value of $k$ are they dependent? For all other values, what is true? Defend your answer with both the algebra and a picture.
>
> > [!check]- Answer & Why  
> > **Algebra.** The equations are $c_1 + 2c_2 = 0$ and $kc_1 + 6c_2 = 0$. From the first, $c_1 = -2c_2$. Substituting into the second gives $-2kc_2 + 6c_2 = (6 - 2k)c_2 = 0$. A nonzero $c_2$ is allowed exactly when $6 - 2k = 0$, i.e. $k = 3$. Check: $-2(1,3) + 1\cdot(2,6) = (-2,-6) + (2,6) = (0,0)$ ✓.
> >
> > **Picture.** For $k = 3$, $\mathbf{w}_1 = (1,3)$ and $\mathbf{w}_2 = (2,6) = 2\mathbf{w}_1$ lie on the same line, so the pair is dependent. For any other $k$, $\mathbf{w}_1$ points in a different direction from $\mathbf{w}_2$.
> >
> > **Conclusion.** The pair is dependent **only** when $k = 3$. For every other $k$, we must have $c_2 = 0$ and then $c_1 = 0$, so the pair is **independent**. The algebra and the picture agree.

---

### Retention Anchors

**Core primitives**

- **Redundant vector:** one that already lies in the span of the others, so deleting it does not shrink the span.
- **Dependent pair:** one vector is a scalar multiple of the other (they lie on one line through the origin).
- **Independent pair:** neither is a scalar multiple of the other (different directions).
- **Zero-combination test:** solve $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$. Only $c_1 = c_2 = 0$ means independent. Any nonzero solution means dependent.

**Causal edges**

- Vector equation $\rightarrow$ two component equations $\rightarrow$ solve by elimination or substitution.
- Equations that collapse to one (e.g., $0 = 0$ appears) $\Rightarrow$ infinitely many solutions $\Rightarrow$ dependent.
- A nonzero coefficient lets you solve for that vector in terms of the other $\Rightarrow$ that vector is redundant.
- For a dependent pair, the span is a line (or a point if both vectors are zero), not a larger region.

**Boundary conditions**

- The trivial solution $c_1 = c_2 = 0$ **always** works, so it proves nothing. Look for the *nontrivial* one.
- A pair containing the zero vector is always dependent.
- Opposite arrows (negative scalar multiples) are dependent.
- Not perpendicular does **not** imply dependent. Perpendicular and nonzero **does** imply independent, but the reverse fails.
- This unit tests only **two vectors with two components each**. The next unit uses independent vectors to describe locations precisely.
