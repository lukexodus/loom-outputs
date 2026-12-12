## Which Algebra Rules Survive

### Advance Organizer

**Where this fits.** In Chapter 4 you learned that a matrix is a motion of the plane, and that a product $AB$ means "do $B$ first, then $A$." Two refreshers from earlier units:

- The columns of $AB$ are $A$ applied to the columns of $B$.
- A single **counterexample** (one concrete case where a claim fails) disproves a claim. Proving a claim for *all* cases needs an argument written with symbols.

**The problem this unit solves.** Your algebra habits were all built on numbers. Some of them still work for matrices, and some quietly break. If you use a broken habit, you get wrong answers that look reasonable. This unit sorts the habits using four ideas, each defined here:

| Term | Plain meaning |
| --- | --- |
| **Associativity** | Moving the brackets in a product of three things does not change the result. |
| **Distributivity** | Multiplication spreads over addition. |
| **Commute** | Two things *commute* if swapping their order changes nothing. *Non-commutativity* means order can matter. |
| **Cancel** | Dropping a common factor from both sides of an equation, as in going from $ab = ac$ to $b = c$. |

**Status of claims.** Everything below is established mathematics, and every numerical claim is backed by a hand computation shown on the page. The only labeled item is a guess about what learners tend to expect, marked **[Inference]**.

> [!question] Entry Prediction  
> Here are five habits from number algebra. Before reading on, commit to a guess for each. Will it **always hold**, or **fail sometimes**, when the letters are 2×2 matrices?
>
> 1. $ab = ba$
> 2. $(ab)c = a(bc)$
> 3. $a(b + c) = ab + ac$
> 4. If $ab = ac$ and $a \neq 0$, then $b = c$
> 5. If $ab = 0$, then $a = 0$ or $b = 0$

> [!check]- Answer & Why  
> Habits **2 and 3 survive**. Habits **1, 4 and 5 fail**. The survivors hold because a matrix product is *composition of motions*, and composition has structure that does not depend on the particular numbers. The failures hold only for numbers, because numbers have special properties that matrices lack. Numbers always commute, and a nonzero number can always be divided out. The rest of this unit explains each verdict with a computation.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: order of everyday actions

Put on socks, then shoes. Now put on shoes, then socks. Same two actions, very different outcomes. Matrix motions are the same: the *order* is part of the recipe.

You already met this with functions. Let $f(x) = x + 1$ and $g(x) = 2x$, and start from 3:

- Double first, then add 1: $f(g(3)) = f(6) = 7$.
- Add 1 first, then double: $g(f(3)) = g(4) = 8$.

A matrix is a function that moves vectors, so we should expect the same behavior.

#### Step 2. Representational: trace one vector

Let $R$ rotate the plane 90° counterclockwise, with columns $(0,1)$ and $(-1,0)$. Let $D$ stretch horizontally by 2, with columns $(2,0)$ and $(0,1)$:

$$
R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad D = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}.
$$

Track the vector $e_1 = (1,0)$ through both orders:

| Product | First motion | Second motion | Where $e_1$ lands |
| --- | --- | --- | --- |
| $DR$ (rotate, then stretch) | $R e_1 = (0,1)$ | $D(0,1) = (0,1)$ | $(0,1)$ |
| $RD$ (stretch, then rotate) | $D e_1 = (2,0)$ | $R(2,0) = (0,2)$ | $(0,2)$ |

The same starting vector lands in two different places, so $DR \neq RD$.

#### Step 3. Abstract: the rule

> **Non-commutativity.** For matrices, $AB = BA$ is *not* a law. For some pairs it happens to be true, and for others it fails.

One counterexample like the one above is enough to refute "always equal." It does not say the two are *never* equal, as the Contrasting Cases section shows.

---

#### Worked Example 1. Compute both products in full

Compute $DR$ and $RD$ as matrices. Each column of a product is the left matrix applied to a column of the right matrix.

**Computing $DR$.** The columns of $R$ are $(0,1)$ and $(-1,0)$.

- $D(0,1) = (0,1)$, because the stretch does not touch the second component.
- $D(-1,0) = (-2,0)$.
- So $DR = \begin{pmatrix} 0 & -2 \quad  1 & 0 \end{pmatrix}$.

**Computing $RD$.** The columns of $D$ are $(2,0)$ and $(0,1)$.

- $R(2,0) = (0,2)$, since the rotation sends $(1,0)$ to $(0,1)$ and this vector is twice as long.
- $R(0,1) = (-1,0)$.
- So $RD = \begin{pmatrix} 0 & -1 \quad  2 & 0 \end{pmatrix}$.

The matrices differ, and the first column of each matches the table above.

> [!question] Faded Example 1  
> Let $S = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$ (a shear) and $P = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ (flatten every vector onto the $x$-axis). I will give you $SP = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$. Compute $PS$, then say whether $S$ and $P$ commute.

> [!check]- Answer & Why  
> The columns of $S$ are $(1,0)$ and $(1,1)$. Applying $P$ to each:
>
> - $P(1,0) = (1,0)$
> - $P(1,1) = (1,0)$, since $P$ keeps only the first component.
>
> So $PS = \begin{pmatrix} 1 & 1 \quad  0 & 0 \end{pmatrix}$. This is not equal to $SP$, so they do not commute. Geometrically, in $PS$ the shear moves $e_2$ to $(1,1)$ before the flattening, so $e_2$ ends at $(1,0)$. In $SP$ the flattening sends $e_2$ to the origin first, and the shear leaves the origin alone.

---

### First-Principles Mechanism & Misconceptions

#### Associativity: why the brackets do not matter

Take three matrices $A$, $B$, $C$ and any vector $v$. Because a product means "do the right one first":

$$
((AB)C)\,v = (AB)(Cv) = A\big(B(Cv)\big), \qquad (A(BC))\,v = A\big((BC)v\big) = A\big(B(Cv)\big).
$$

Both bracketings turn into the same instruction: **apply $C$, then $B$, then $A$**. The brackets only decide which two steps get bundled into one matrix first.

Two matrices that send *every* vector to the same place are equal. In particular they send $e_1$ and $e_2$ to the same places, so their columns agree. Therefore:

$$
(AB)C = A(BC).
$$

```mermaid
flowchart LR
  v([v]) --> C[C first]
  C --> B[B second]
  B --> A[A third]
  A --> w([same result either way])
  X["(AB)C bundles A and B"] -.-> B
  X -.-> A
  Y["A(BC) bundles B and C"] -.-> C
  Y -.-> B
```

The diagram shows one chain of three steps. The two bracketings are two ways of grouping that chain, not two different chains.

#### Worked Example 2. Confirm associativity on numbers

Use $A = S$ (shear), $B = R$ (rotation), $C = D$ (stretch). We already have $RD = \begin{pmatrix} 0 & -1 \quad  2 & 0 \end{pmatrix}$.

**Left grouping, $S(RD)$.** The columns of $RD$ are $(0,2)$ and $(-1,0)$.

- $S(0,2) = (0+2, 2) = (2,2)$.
- $S(-1,0) = (-1,0)$.
- So $S(RD) = \begin{pmatrix} 2 & -1 \quad  2 & 0 \end{pmatrix}$.

**Right grouping, $(SR)D$.** First, $SR$: the columns of $R$ are $(0,1)$ and $(-1,0)$.

- $S(0,1) = (1,1)$ and $S(-1,0) = (-1,0)$.
- So $SR = \begin{pmatrix} 1 & -1 \quad  1 & 0 \end{pmatrix}$.

Now apply $SR$ to the columns of $D$:

- $(SR)(2,0) = 2\cdot(1,1) = (2,2)$.
- $(SR)(0,1) = (-1,0)$.
- So $(SR)D = \begin{pmatrix} 2 & -1 \quad  2 & 0 \end{pmatrix}$.

The two groupings agree, as the argument predicted. Note that the *order* of the letters never changed. Associativity moves brackets, not letters.

---

#### Distributivity: two versions, because order matters

Multiplication spreads over addition, but since $AB \neq BA$ in general, a factor on the left and a factor on the right are different statements:

$$
A(B + C) = AB + AC, \qquad (B + C)A = BA + CA.
$$

**Why the left version holds.** For any vector $v$:

$$
\big(A(B+C)\big)v = A\big((B+C)v\big) = A(Bv + Cv) = A(Bv) + A(Cv) = (AB + AC)v.
$$

- The second equality holds because adding matrices entry by entry adds their columns, so $(B+C)v = Bv + Cv$.
- The third equality is linearity of $A$ (it respects addition of vectors).

**Why the right version holds.**

$$
\big((B+C)A\big)v = (B+C)(Av) = B(Av) + C(Av) = (BA + CA)v.
$$

In both cases the two sides agree on every vector, so they are equal matrices.

#### Worked Example 3. Distributivity with shadows

Let $P = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ (shadow on the $x$-axis) and $Q = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$ (shadow on the $y$-axis). The two shadows add back to the whole vector, so $P + Q = I$.

Check $S(P+Q) = SP + SQ$:

- Left side: $S(P+Q) = SI = S = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$.
- $SP = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ (computed earlier).
- $SQ$: the columns of $Q$ are $(0,0)$ and $(0,1)$, and $S(0,1) = (1,1)$, so $SQ = \begin{pmatrix} 0 & 1 \quad  0 & 1 \end{pmatrix}$.
- Sum: $SP + SQ = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix} = S$. ✓

> [!question] Faded Example 2  
> Check the *right* version, $(P+Q)S = PS + QS$. You already know $PS = \begin{pmatrix} 1 & 1 \quad  0 & 0 \end{pmatrix}$. Compute $QS$, add, and compare with $(P+Q)S$.

> [!check]- Answer & Why  
> The columns of $S$ are $(1,0)$ and $(1,1)$. Applying $Q$ (which keeps only the second component):
>
> - $Q(1,0) = (0,0)$
> - $Q(1,1) = (0,1)$
>
> So $QS = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$, and $PS + QS = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$. Since $P + Q = I$, the left side is $IS = S$, which is the same matrix. ✓ The rule holds because $P$ and $Q$ each process the *same* motion $S$ first and their outputs are then added.

---

#### Misconception 1. "If $AB = 0$, then $A = 0$ or $B = 0$"

**[Inference]** Many learners expect this rule to carry over from numbers. It is the habit behind solving $(x-1)(x-2) = 0$ by setting each factor to zero. The prediction below is based on how that habit usually transfers.

> [!question] Predict  
> Take $P = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ and $Q = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$. Neither is the zero matrix. Is $PQ$ the zero matrix?

> [!check]- Answer & Why  
> Yes. The columns of $Q$ are $(0,0)$ and $(0,1)$. Applying $P$: $P(0,0) = (0,0)$, and $P(0,1) = (0,0)$ because $P$ keeps only the first component and this vector has none. So $PQ = \begin{pmatrix} 0 & 0 \quad  0 & 0 \end{pmatrix}$, even though neither factor is zero.

**Refute.** The picture explains it. $Q$ sends every vector onto the $y$-axis, since $Q(x,y) = (0,y)$. $P$ sends every vector onto the $x$-axis and sends the whole $y$-axis to the origin. First squash onto the $y$-axis, then squash the $y$-axis to a point, and everything ends at the origin. This one pair is a counterexample, and it refutes the rule.

**Repair.** The same shape of argument rescues the quadratic habit. For numbers, $(x-1)(x-2) = 0$ forces $x = 1$ or $x = 2$. For matrices, let $M = \begin{pmatrix} 1 & 0 \quad  0 & 2 \end{pmatrix}$. Then $M - I = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$ and $M - 2I = \begin{pmatrix} -1 & 0 \quad  0 & 0 \end{pmatrix}$, and their product is the zero matrix. Using distributivity and $MI = IM = M$, that product expands to $M^2 - 3M + 2I$, so $M$ satisfies the quadratic. Yet $M \neq I$ and $M \neq 2I$. The number rule "one factor must be zero" does **not** transfer.

What *is* true is the **converse direction**: if $A = 0$ or $B = 0$, then $AB = 0$. The "if" holds, but its converse fails.

#### Misconception 2. Cancelling a common matrix

For numbers, $ab = ac$ with $a \neq 0$ lets us conclude $b = c$ by dividing by $a$. For matrices, we have no safe matrix version of that step.

**Worked counterexample.** Keep $P$ and take

$$
B = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}, \qquad C = \begin{pmatrix} 1 & 2 \\ 7 & -9 \end{pmatrix}.
$$

- Columns of $B$: $(1,3)$ and $(2,4)$. Applying $P$ gives $(1,0)$ and $(2,0)$, so $PB = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$.
- Columns of $C$: $(1,7)$ and $(2,-9)$. Applying $P$ gives $(1,0)$ and $(2,0)$, so $PC = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$.

So $PB = PC$ and $P \neq 0$, but $B \neq C$.

**Why.** $P$ discards the second component. Whatever differences $B$ and $C$ have in their bottom rows are erased before the result is written down, so the output cannot reveal them. Cancelling is only safe when the matrix never sends two different vectors to the same place. Later units show how to test for that. Until you have checked it, treat cancelling as unavailable.

> [!question] Faded Example 3  
> With the same $P$ and $B = \begin{pmatrix} 1 & 2 \quad  3 & 4 \end{pmatrix}$, build a different matrix $C \neq B$ with $PB = PC$. Explain your choice in one sentence.

> [!check]- Answer & Why  
> One answer is $C = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$. $P$ keeps only each column's first component, and $C$ has the same first components as $B$ (1 and 2) in its top row, so $PC = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix} = PB$. Any matrix with top row $(1, 2)$ and *any* bottom row works, because $P$ erases the bottom row.

---

### Contrasting Cases

**Do these pairs commute?** (Computed by hand with the column rule.)

| Pair | $AB$ | $BA$ | Commute? |
| --- | --- | --- | --- |
| Rotation by 90° ($R$) and rotation by 180° ($-I$) | $\begin{pmatrix} 0 & 1 \quad  -1 & 0 \end{pmatrix}$ | $\begin{pmatrix} 0 & 1 \quad  -1 & 0 \end{pmatrix}$ | **Yes** |
| Scaling by 2 ($2I$) and shear $S$ | $\begin{pmatrix} 2 & 2 \quad  0 & 2 \end{pmatrix}$ | $\begin{pmatrix} 2 & 2 \quad  0 & 2 \end{pmatrix}$ | **Yes** |
| Stretch $D$ and rotation $R$ (non-example) | $DR = \begin{pmatrix} 0 & -2 \quad  1 & 0 \end{pmatrix}$ | $RD = \begin{pmatrix} 0 & -1 \quad  2 & 0 \end{pmatrix}$ | **No** |

**Lesson.** Two rotations about the same point commute because turning by 90° then 180° ends in the same orientation as 180° then 90°. Scaling by 2 commutes with everything because it just doubles each output. Commuting is a coincidence of *particular* pairs, never something to assume.

**Cancellation, side by side.**

| Matrix $A$ | Does $AB = AC \Rightarrow B = C$? | Reason |
| --- | --- | --- |
| $2I$ | **Yes** | $2B = 2C$ entry by entry, so halve every entry. |
| $P$ (flatten onto the $x$-axis) | **No** | $P$ sends different vectors to the same place; the earlier example shows $PB = PC$ with $B \neq C$. |

**Common thread.** Associativity and distributivity hold for every choice of matrices, because they follow from "a product is a composition and acts on every vector." Commuting, cancelling, and the zero-product rule depend on the particular matrices, so they cannot be used as general laws.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why $(AB)C = A(BC)$ for all matrices. Your answer should name the shared instruction both sides reduce to, and explain why agreeing on every vector is enough to make two matrices equal.

> [!check]- Answer & Why  
> Both sides, applied to a vector $v$, reduce to "apply $C$, then $B$, then $A$," so they send every vector to the same place. The brackets only decide which two steps are bundled into one matrix first. Two matrices that agree on every vector agree on $e_1$ and $e_2$, so their columns match, and matrices with the same columns are equal.

> [!question] 2. Discrimination  
> Which of these hold for **all** 2×2 matrices?  
> (a) $(AB)C = A(BC)$ (b) $AB = BA$ (c) $(B+C)A = BA + CA$ (d) if $AB = AC$ and $A \neq 0$, then $B = C$ (e) if $AB = 0$, then $A = 0$ or $B = 0$ (f) if $A = 0$, then $AB = 0$

> [!check]- Answer & Why  
> Exactly **(a), (c) and (f)**.
>
> - (a) and (c) follow from composition and linearity.
> - (f) holds because the zero matrix sends every vector to the origin, so anything applied after it stays there.
> - (b) fails for $D$ and $R$.
> - (d) fails for $P$ with different bottom rows in $B$ and $C$.
> - (e) fails for $PQ = 0$.

> [!question] 3. Novel transfer: a nonzero matrix that squares to zero  
> Find a 2×2 matrix $N \neq 0$ with $NN = 0$. Verify it by computing columns, and say what $N$ does geometrically.

> [!check]- Answer & Why  
> Take $N = \begin{pmatrix} 0 & 1 \quad  0 & 0 \end{pmatrix}$, with columns $(0,0)$ and $(1,0)$.
>
> - First column of $NN$: $N(0,0) = (0,0)$.
> - Second column of $NN$: $N(1,0) = (0,0)$, since $(1,0)$ is $e_1$ and the first column of $N$ is zero.
>
> So $NN = 0$ while $N \neq 0$. Geometrically, $N$ sends $e_2 \to e_1$ and $e_1 \to$ origin, so applying it twice sends $e_2 \to e_1 \to$ origin. Even "$x^2 = 0 \Rightarrow x = 0$" fails for matrices.

> [!question] 4. Novel transfer: expanding a square  
> For numbers, $(a+b)^2 = a^2 + 2ab + b^2$. For matrices, expand $(A+B)(A+B)$ using only the rules that survive. State which rule justifies each step, and say what changes about the middle term.

> [!check]- Answer & Why  
> $(A+B)(A+B) = A(A+B) + B(A+B)$ by right distributivity, then $= AA + AB + BA + BB$ by left distributivity. The middle terms are $AB + BA$, which equals $2AB$ only if $A$ and $B$ commute. For example, with $A = P$ and $B = S$ from earlier: $(P+S)^2 = \begin{pmatrix} 4 & 3 \quad  0 & 1 \end{pmatrix}$, and $P^2 + PS + SP + S^2$ gives the same matrix, but $P^2 + 2PS + S^2 = \begin{pmatrix} 4 & 4 \quad  0 & 1 \end{pmatrix}$ does not.

> [!question] 5. Spiral link (quadratics and factoring)  
> Solve $x^2 - 7x + 12 = 0$ by factoring and the zero-product property. Then show that $M = \begin{pmatrix} 3 & 0 \quad  0 & 4 \end{pmatrix}$ satisfies $M^2 - 7M + 12I = 0$ even though $M$ is neither $3I$ nor $4I$.

> [!check]- Answer & Why  
> For numbers: $(x-3)(x-4) = 0$, so $x = 3$ or $x = 4$, because a product of two numbers is zero only if one factor is. For the matrix, $M - 3I = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$ and $M - 4I = \begin{pmatrix} -1 & 0 \quad  0 & 0 \end{pmatrix}$. Their product is the zero matrix, and by distributivity (with $MI = IM = M$) that product equals $M^2 - 7M + 12I$. But $M \neq 3I$ and $M \neq 4I$, so the zero-product step that finishes the number problem is exactly the step that is unavailable for matrices.

---

### Retention Anchors

**Lean primitives**

- A product $AB$ is a *composition*: do $B$, then $A$.
- Two matrices that agree on every vector (equivalently, on $e_1$ and $e_2$) are equal.

**Causal edges**

- Composition of three steps is one chain, so brackets only choose a grouping, which gives **associativity**.
- Matrix addition adds columns and matrices respect vector addition, so multiplication spreads over addition, which gives **distributivity** (left and right are separate statements).
- Order of motions matters (socks, then shoes), so **non-commutativity** is the default, and commuting is a coincidence of particular pairs.
- A matrix like $P$ sends different vectors to the same place, so its output cannot reveal what differed, which gives **failure of cancellation**.

**Refuted misconceptions**

- ✗ "$AB = BA$": refuted by $DR \neq RD$.
- ✗ "$AB = AC$, $A \neq 0 \Rightarrow B = C$": refuted by $PB = PC$.
- ✗ "$AB = 0 \Rightarrow A = 0$ or $B = 0$": refuted by $PQ = 0$ (and by $NN = 0$).
- ✓ What remains true: if $A = 0$ or $B = 0$, then $AB = 0$.
