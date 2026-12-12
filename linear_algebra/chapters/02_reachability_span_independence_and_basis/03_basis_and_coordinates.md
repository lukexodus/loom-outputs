## Basis and Coordinates

### Advance Organizer

**Where you are.** Chapter 2 asks what a collection of arrows can *reach*. You have seen that a **linear combination** (scale some vectors, then add them) reaches a set of points called the **span**. You have also seen that a vector is **redundant** if the others already reach it.

**Refresher (one sentence).** Vectors are *linearly independent* when the only way to combine them into the zero vector is to scale every one of them by $0$, so none of them is redundant.

**The problem this unit solves.** Knowing a set of vectors *can* reach a target is not enough. We want a reliable **address** for every point: one list of numbers that says exactly how to get there. That needs a choice of "building-block steps" with no waste and no gaps.

Three new terms, each defined where it first appears:

- **Basis:** a set of building-block vectors that reaches everything and wastes nothing.
- **Coordinates relative to a basis:** the scaling amounts that rebuild a vector from those blocks.
- **Dimension:** how many blocks a basis needs.

**Defaults used here.** We stay in the flat plane (vectors with two components). A basis is an *ordered* pair, so the first coordinate always goes with the first block vector.

### Entry Prediction

> [!question] Entry Prediction  
> The arrow $\mathbf v$ runs from the origin to the point $(4,5)$. Now someone redraws the grid so its two basic steps are $\mathbf b_1 = (2,1)$ and $\mathbf b_2 = (-1,1)$. These steps are tilted relative to the usual horizontal and vertical ones. They then describe $\mathbf v$ as "some number of $\mathbf b_1$ steps plus some number of $\mathbf b_2$ steps."
>
> Commit to one: **(a)** the arrow moves, but its numbers stay $(4,5)$; **(b)** the arrow stays exactly where it is, but its numbers change; **(c)** both stay the same.

> [!check]- Answer & Why  
> **(b).** The arrow is a displacement: "go from the origin to that spot." Redrawing the grid does not move the spot. It changes only the *language* we use to describe the trip. Different building blocks need different amounts, so the numbers change. You will compute them exactly below.

### Concrete-to-Abstract Model

#### Step 1. Concrete: the grid you already use

When you read $\mathbf v = (4,5)$, you are using this recipe:

$$
\mathbf v = 4\,\mathbf e_1 + 5\,\mathbf e_2, \qquad \mathbf e_1=(1,0),\ \mathbf e_2=(0,1).
$$

"Four steps right, five steps up." The numbers $4$ and $5$ are the scaling amounts for the **standard unit vectors**. You have been using a basis all along. It was just so familiar that it was invisible.

Now suppose the available steps are tilted: $\mathbf b_1=(2,1)$ and $\mathbf b_2=(-1,1)$. To reach the same spot, you walk along $\mathbf b_1$ for a while, then along $\mathbf b_2$. The next section works out how far.

#### Step 2. Representational: same arrow, new route

The solid arrow is $\mathbf v$. The dashed path is one way to reach its tip using the tilted steps: $3$ copies of $\mathbf b_1$, then $2$ copies of $\mathbf b_2$ (computed in the worked example).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 290" width="100%" role="img" style="max-width:520px;font-family:sans-serif;font-size:12px">  
<title>(svg_diagram) One arrow v = (4,5) reached by 3 steps of b1 then 2 steps of b2</title>  
<line x1="30" y1="250" x2="390" y2="250" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<line x1="50" y1="270" x2="50" y2="12" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<text x="38" y="264" fill="currentColor">O</text>  
<line x1="50" y1="250" x2="130" y2="210" stroke="`#1a73e8`" stroke-width="2.5" marker-end="url(#ab)" />  
<text x="128" y="228" fill="`#1a73e8`">b₁</text>  
<line x1="50" y1="250" x2="10" y2="210" stroke="`#188038`" stroke-width="2.5" marker-end="url(#ag)" />  
<text x="8" y="202" fill="`#188038`">b₂</text>  
<line x1="50" y1="250" x2="210" y2="50" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="198" y="40" text-anchor="end" fill="currentColor">v = (4,5)</text>  
<line x1="50" y1="250" x2="290" y2="130" stroke="`#1a73e8`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ab)" />  
<text x="205" y="200" fill="`#1a73e8`">3 steps of b₁</text>  
<line x1="290" y1="130" x2="210" y2="50" stroke="`#188038`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ag)" />  
<text x="268" y="84" fill="`#188038`">2 steps of b₂</text>  
</svg>

*Caption: $\mathbf b_1=(2,1)$, $\mathbf b_2=(-1,1)$. The dashed path ends at $(6,3)+(-2,2)=(4,5)$, exactly the tip of the solid arrow. The arrow never moved. Only the route description changed.*

#### Step 3. Abstract: the definitions

| Term | Meaning | In this example |
| --- | --- | --- |
| **Basis** | Two vectors (in the plane) that are linearly independent *and* whose span is the whole plane | $\mathbf b_1=(2,1)$, $\mathbf b_2=(-1,1)$ |
| **Coordinates relative to** a basis $B$ | The scalars $c_1, c_2$ with $\mathbf v = c_1\mathbf b_1 + c_2\mathbf b_2$ | $c_1=3,\ c_2=2$ |
| **Notation** | $[\mathbf v]_B=(c_1,c_2)$, read "$\mathbf v$ relative to $B$" | $[\mathbf v]_B=(3,2)$ |

**The invariant.** For a fixed basis, every vector has *exactly one* coordinate pair. Here is the general argument with symbols. Suppose two recipes gave the same vector:

$$
c_1\mathbf b_1+c_2\mathbf b_2 = d_1\mathbf b_1+d_2\mathbf b_2 .
$$

Subtracting gives $(c_1-d_1)\mathbf b_1+(c_2-d_2)\mathbf b_2=\mathbf 0$. By the zero-combination test, independence forces $c_1-d_1=0$ and $c_2-d_2=0$. So the recipes were the same. *Independence is what makes the address unique. Spanning is what makes the address exist.*

#### Step 4. What makes a pair a basis? (and what "dimension" means)

```mermaid
flowchart TD
  A["Two candidate steps b1, b2 in the plane"] --> B{"Independent? zero-combination test"}
  B -- "No: one is redundant" --> C["Not a basis: span is only a line or a point"]
  B -- "Yes" --> D["Span is the whole plane: b1, b2 is a basis"]
  D --> E["Every vector has exactly one coordinate pair"]
  E --> F["Find the pair by solving two equations"]
```

**Why independence gives a full plane.** Writing $c_1\mathbf b_1+c_2\mathbf b_2=\mathbf v$ component by component gives two equations in the unknowns $c_1,c_2$. Each equation is a line. Independent steps give lines that are not parallel, so they cross at exactly one point, and that point is the coordinate pair. Dependent steps give parallel lines, which have zero or infinitely many crossings. That is the "zero or infinitely many solutions" case from the two-equations unit.

**Dimension.** Count the vectors in a basis:

- One vector spans only a point or a line, so it cannot reach the whole plane.
- Three vectors in the plane always include a redundant one: two independent vectors already reach everything, so the third is in their span.
- Every basis of the plane therefore has exactly **2** vectors. We say the plane has **dimension 2**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example (every step explained)

**Task.** Find $[\mathbf v]_B$ for $\mathbf v=(4,5)$ and $B=\{\mathbf b_1=(2,1),\ \mathbf b_2=(-1,1)\}$.

1. **State the goal.** Find $c_1,c_2$ with $c_1(2,1)+c_2(-1,1)=(4,5)$. *Why:* coordinates are, by definition, the recipe that rebuilds $\mathbf v$ from the basis.
2. **Match components.** Two vectors are equal exactly when their components are equal:

   $$
   2c_1 - c_2 = 4 \qquad\text{(first components)}
   $$

   $$
   c_1 + c_2 = 5 \qquad\text{(second components)}
   $$
3. **Eliminate.** Add the equations. *Why:* the $c_2$ terms are $-c_2$ and $+c_2$, so they cancel. This gives $3c_1=9$, so $c_1=3$.
4. **Substitute back.** In $c_1+c_2=5$: $3+c_2=5$, so $c_2=2$.
5. **Check by substitution.** $3(2,1)+2(-1,1)=(6,3)+(-2,2)=(4,5)$ ✓
6. **Interpret.**

| Basis | Building blocks | Recipe | Coordinates |
| --- | --- | --- | --- |
| Standard | $\mathbf e_1,\mathbf e_2$ | $4\mathbf e_1+5\mathbf e_2$ | $(4,5)$ |
| Tilted $B$ | $\mathbf b_1,\mathbf b_2$ | $3\mathbf b_1+2\mathbf b_2$ | $(3,2)$ |

Same arrow, two address books.

#### Faded practice

**Faded step 1** (setup given, you finish). Basis $\mathbf b_1=(1,1)$, $\mathbf b_2=(1,-1)$, target $\mathbf v=(5,1)$. The component equations are $c_1+c_2=5$ and $c_1-c_2=1$.

> [!question] Solve for $c_1$ and $c_2$, then check by substitution.

> [!check]- Answer & Why  
> Adding the equations cancels $c_2$: $2c_1=6$, so $c_1=3$. Then $3+c_2=5$ gives $c_2=2$, so $[\mathbf v]_B=(3,2)$. Check: $3(1,1)+2(1,-1)=(3,3)+(2,-2)=(5,1)$ ✓. Adding worked because the $c_2$ coefficients were opposite, the same cue as in the worked example.

**Faded step 2** (you set it up too). Basis $\mathbf b_1=(1,2)$, $\mathbf b_2=(3,1)$, target $\mathbf v=(7,4)$.

> [!question] Write the two component equations, solve them (try substitution this time), and check.

> [!check]- Answer & Why  
> Equations: $c_1+3c_2=7$ and $2c_1+c_2=4$. From the first, $c_1=7-3c_2$. Substituting into the second gives $14-6c_2+c_2=4$, so $-5c_2=-10$ and $c_2=2$. Then $c_1=7-6=1$, so $[\mathbf v]_B=(1,2)$. Check: $1(1,2)+2(3,1)=(1,2)+(6,2)=(7,4)$ ✓. Neither elimination nor substitution is "the" method here. Pick whichever cancels or isolates a variable most cheaply.

#### Misconception repair

**Tempting belief** [Inference]: *a vector's coordinates are the same in every basis.*

**Refutation by counterexample.** The same arrow $\mathbf v$ has coordinates $(4,5)$ relative to the standard basis and $(3,2)$ relative to $B$. One arrow with two different number pairs settles it.

**Why the belief feels true.** The standard basis is so common that we read $(4,5)$ as *being* the arrow. Strictly, those numbers are the arrow's address relative to the standard blocks. Always ask, "coordinates relative to *which* basis?" Order matters too. Swapping $\mathbf b_1$ and $\mathbf b_2$ swaps the coordinates to $(2,3)$.

**Two boundary traps.**

- **The dot-product shortcut fails here.** Dotting $\mathbf v$ with $\mathbf b_1$ gives $4\cdot2+5\cdot1=13\neq3$. The shadow-reading trick from the component formula works when the basis vectors are unit length and perpendicular. Here $\mathbf b_1\cdot\mathbf b_2=-2+1=-1\neq0$, and $\mathbf b_1$ is not unit length. For tilted, non-perpendicular blocks, solve the two equations.
- **Not every pair is a basis.** Take $(1,2)$ and $(2,4)$. The equations are $c_1+2c_2=x$ and $2c_1+4c_2=y$. The second is twice the left side of the first, so they are parallel lines. Solutions exist only when $y=2x$. The vector $(1,0)$ is unreachable, so this pair is not a basis.

### Exit Check (Production & Transfer)

> [!question] **1. Causal explanation.** A classmate says: "$\mathbf v$ is $(4,5)$ in one grid and $(3,2)$ in another, so the vector must have changed." Write a two-sentence reply that explains what stayed fixed, what changed, and why.

> [!check]- Answer & Why  
> The arrow (the displacement from the origin to a particular spot) stayed fixed. What changed is the set of building-block steps, so the scaling amounts needed to rebuild the same arrow changed. Coordinates describe the arrow *relative to a chosen basis*. They are not a property of the arrow alone, just as "two blocks east" and "one block northeast, then one north" can describe the same trip.

> [!question] **2. Novel application (reverse direction).** Relative to $B=\{(1,2),(3,1)\}$, a vector has coordinates $[\mathbf w]_B=(2,-1)$. Find the vector's ordinary components (its coordinates relative to the standard basis).

> [!check]- Answer & Why  
> Coordinates are a recipe, so rebuild: $2(1,2)+(-1)(3,1)=(2,4)+(-3,-1)=(-1,3)$. Going from basis coordinates to ordinary components needs only scaling and adding, with no equations. Going the other way (the worked example) needs solving. Sketch check: two steps of $\mathbf b_1$ go up and right, and one step of $\mathbf b_2$ backwards pulls left and down, which plausibly lands left of the vertical axis.

> [!question] **3. Basis or not?** Is $\{(2,3),(4,6)\}$ a basis for the plane? Justify with the zero-combination test and say what it means for reachability.

> [!check]- Answer & Why  
> No. $2\cdot(2,3)-1\cdot(4,6)=(0,0)$ uses nonzero scalars, so the vectors are dependent and $(4,6)$ is redundant. Their span is just the line through $(2,3)$, so most points (such as $(1,0)$) cannot be reached and have no coordinates relative to this pair. A basis needs both independence and full reach.

> [!question] **4. Dimension.** Why can no basis of the plane contain three vectors, and why can none contain just one?

> [!check]- Answer & Why  
> One vector spans only a point or a line, so it cannot reach the whole plane. Among any three vectors in the plane, a basis-quality pair already reaches everything, so the third lies in their span, which makes it redundant and breaks independence. Both obstacles disappear at exactly two vectors, so the plane has dimension $2$.

### Retention Anchors

**Core primitives**

- **Basis:** independent vectors whose span is everything (here, the plane).
- **Coordinates relative to a basis:** the unique scalars $c_1,c_2$ in $\mathbf v=c_1\mathbf b_1+c_2\mathbf b_2$, written $[\mathbf v]_B$.
- **Dimension:** the number of vectors in a basis. The plane has dimension $2$.

**Causal edges**

- Spanning $\Rightarrow$ every vector *has* a recipe.
- Independence $\Rightarrow$ that recipe is *unique* (a second recipe would produce a nonzero zero-combination).
- Changing the basis changes the blocks, so the scalars change, while the arrow stays put.
- Finding coordinates means matching components, which gives two equations, solved by elimination or substitution. Always check by substitution.

**Boundary conditions**

- Coordinates always carry the phrase "relative to a basis," and the basis is ordered.
- Dependent pairs (like $(1,2),(2,4)$) fail: their equations are parallel lines, so some targets have no recipe.
- The dot-product shortcut for reading coordinates needs perpendicular unit-length blocks. For tilted, non-perpendicular blocks, solve the equations.
- This unit stays in the plane. The next unit (ch02.it04) asks what changes when there is more room to move.
