## Unaided Matrix Operations Workshop

### Advance Organizer

**Goal.** Starting from a blank page, evaluate an expression such as $SR - 2I$ or $(AB)^{\mathsf T} + 3C$ by hand, then check your result against the motions (or tables) it came from.

**What you already have**

- **Which algebra rules survive (ch04.it03):** you may regroup brackets and distribute, but you may not swap factors or cancel them.
- **Transpose and symmetry (ch04.it04):** transposing turns rows into columns, and $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$.
- **Earlier links:** a matrix's columns are where the basis vectors land (ch03.it05), a product $AB$ means "do $B$, then $A$" (ch04.it01), and the inner sizes of a product must match (ch04.it02).

**When this procedure applies:** any time an expression combines two or more of multiplying, adding, scaling and transposing.

**One term to learn first.** A **test vector** is a small vector that you choose and feed through your final matrix and, separately, through the original expression. If the two outputs differ, something is wrong.

> [!question] Entry Prediction  
> Let $S=\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ (a shear), $R=\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$ (a quarter turn counterclockwise) and $v=\begin{bmatrix}3\quad 1\end{bmatrix}$.
>
> You need $SRv$. A classmate says, "Shearing first is easier, so I'll shear $v$ and then turn it." Predict: will they get the right vector?

> [!check]- Answer & Why  
> **No.** $SRv$ means turn first, then shear, because the factor next to $v$ acts first.
>
> - Correct: $Rv=\begin{bmatrix}-1\quad 3\end{bmatrix}$, then $S(Rv)=\begin{bmatrix}5\quad 3\end{bmatrix}$.
> - Classmate: $Sv=\begin{bmatrix}5\quad 1\end{bmatrix}$, then $R(Sv)=\begin{bmatrix}-1\quad 5\end{bmatrix}$.
>
> They computed $RSv$, which answers a different question. Shearing before turning and turning before shearing are different motions.

### Conceptual Why + Worked Example

#### Why the method works

A product is a **composition** (one motion followed by another). So there are always two ways to find where a vector ends up:

1. **Build, then apply:** combine everything into one matrix $M$, then compute $Mv$.
2. **Apply step by step:** push $v$ through the original factors one at a time, rightmost first.

The rules guarantee that these agree. For example, $(SR-2I)v = S(Rv) - 2v$. Route 2 never uses your matrix-times-matrix work, so it can expose mistakes in that work.

#### The four moves

| Move | Ask yourself | Why it comes here |
| --- | --- | --- |
| 1. **Shapes** | What is each size $m\times n$? What size is the answer? | An impossible expression is caught before any arithmetic. |
| 2. **Order** | Which brackets do I compute first? Which motion acts first? | Brackets may move; factors keep their left-to-right order. |
| 3. **Compute** | Products, then scaling, then adding (unless brackets say otherwise). | This is the usual order of operations. |
| 4. **Test** | Does a test vector give the same output by both routes? | This compares the answer with what it is supposed to do. |

Moves 1 and 2 together are **planning shapes and order**. Move 4 is **checking a product with test vectors**.

```mermaid
flowchart TD
    E["Expression SR - 2I and a test vector v"] --> P["Plan shapes and order"]
    P --> A["Route 1: build M = SR - 2I"]
    A --> B["Compute Mv"]
    P --> C["Route 2: compute Rv, then apply S"]
    C --> D["Subtract 2v"]
    B --> Q{"Same output?"}
    D --> Q
    Q -- "no" --> F["An error exists: locate it"]
    Q -- "yes" --> G["Passes this test"]
```

#### Worked example: find $M = SR - 2I$

**Move 1, shapes.** $S$ is $2\times2$ and $R$ is $2\times2$, so $SR$ is $2\times2$. We subtract $2I$, with $I$ the $2\times2$ identity, because only matrices of the same shape can be subtracted.

**Move 2, order.** $R$ acts first and $S$ second. The product is written $SR$ and stays that way.

**Move 3, compute.** Each entry is a row of $S$ dotted with a column of $R$:

$$
SR=\begin{bmatrix}(1)(0)+(2)(1) & (1)(-1)+(2)(0)\\ (0)(0)+(1)(1) & (0)(-1)+(1)(0)\end{bmatrix}=\begin{bmatrix}2&-1\\1&0\end{bmatrix}
$$

$$
M=\begin{bmatrix}2&-1\\1&0\end{bmatrix}-\begin{bmatrix}2&0\\0&2\end{bmatrix}=\begin{bmatrix}0&-1\\1&-2\end{bmatrix}
$$

Only the diagonal changes, because $2I$ is zero everywhere else.

**Move 4, test** with $v=\begin{bmatrix}3\quad 1\end{bmatrix}$.

- Route 1: $Mv=\begin{bmatrix}-1\quad 1\end{bmatrix}$.
- Route 2: $S(Rv)-2v=\begin{bmatrix}5\quad 3\end{bmatrix}-\begin{bmatrix}6\quad 2\end{bmatrix}=\begin{bmatrix}-1\quad 1\end{bmatrix}$. The routes agree.

#### How much does a test prove?

Suppose you had slipped and written $W=\begin{bmatrix}-1&0\quad 1&-2\end{bmatrix}$ (wrong top row).

| Test vector | Correct $Mv$ | Wrong $Wv$ | Error caught? |
| --- | --- | --- | --- |
| $(0,0)$ | $(0,0)$ | $(0,0)$ | No: every matrix sends zero to zero |
| $(1,1)$ | $(-1,-1)$ | $(-1,-1)$ | **No: a coincidence** |
| $(3,1)$ | $(-1,1)$ | $(-3,1)$ | Yes |

(Vectors are written as pairs here to save space.)

So **one test vector can reveal an error, but it cannot prove the matrix correct.** For proof, test every standard basis vector: $e_1=(1,0)$ and $e_2=(0,1)$ in this case. $Me_1$ is the first column of $M$ and $Me_2$ is the second. If both match Route 2, every column is right, so the whole matrix is right.

Here Route 2 gives $S(Re_1)-2e_1=(0,1)$ and $S(Re_2)-2e_2=(-1,-2)$. These are exactly the columns of $M$. ✓

**Practical default:** use one vector with different nonzero entries as a quick check, and all basis vectors when you need certainty.

### Faded Example

> [!question] Fill the blanks  
> Let $A=\begin{bmatrix}1&2\quad 3&0\end{bmatrix}$, $B=\begin{bmatrix}0&1\quad 2&-1\end{bmatrix}$, $C=\begin{bmatrix}1&1\quad 0&-1\end{bmatrix}$. Find $N=(AB)^{\mathsf T}+3C$.
>
> 1. **Shapes:** every matrix is $2\times2$, so $N$ is $\boxed{\ ?\ }$.
> 2. **Product:** $AB=\begin{bmatrix}4&-1\quad  \boxed{?}&\boxed{?}\end{bmatrix}$
> 3. **Transpose:** $(AB)^{\mathsf T}=\boxed{\ ?\ }$
> 4. **Scale and add:** $N=\boxed{\ ?\ }$
> 5. **Test** with $v=\begin{bmatrix}2\quad 1\end{bmatrix}$. Route 1: $Nv=\boxed{\ ?\ }$
> 6. Route 2, without using $AB$: $(AB)^{\mathsf T}v = \boxed{?}^{\mathsf T}\big(\boxed{?}^{\mathsf T}v\big)$. Then add $3(Cv)$.

> [!check]- Answer & Why
>
> 1. $2\times2$. Transposing a square matrix keeps its size.
> 2. $AB=\begin{bmatrix}4&-1\quad 0&3\end{bmatrix}$. The second row of $A$, $(3,0)$, is dotted with each column of $B$.
> 3. $(AB)^{\mathsf T}=\begin{bmatrix}4&0\quad -1&3\end{bmatrix}$. Rows become columns.
> 4. $N=\begin{bmatrix}4&0\quad -1&3\end{bmatrix}+\begin{bmatrix}3&3\quad 0&-3\end{bmatrix}=\begin{bmatrix}7&3\quad -1&0\end{bmatrix}$. Every entry of $C$ is scaled by 3.
> 5. $Nv=\begin{bmatrix}17\quad -2\end{bmatrix}$.
> 6. $B^{\mathsf T}(A^{\mathsf T}v)$. We have $A^{\mathsf T}v=\begin{bmatrix}5\quad 4\end{bmatrix}$, then $B^{\mathsf T}\begin{bmatrix}5\quad 4\end{bmatrix}=\begin{bmatrix}8\quad 1\end{bmatrix}$. Adding $3(Cv)=\begin{bmatrix}9\quad -3\end{bmatrix}$ gives $\begin{bmatrix}17\quad -2\end{bmatrix}$. ✓
>
> **Why the order flips in step 6:** this is the proven rule $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$. It does not give permission to swap factors in general. It also makes Route 2 independent: it checks both your product and your transpose.

### Boundary Conditions & Failure Modes

#### "Can't I reorder the factors to make it easier?"

No. You may **regroup** (move brackets), but you may not **reorder** (swap factors).

(svg_diagram) **Same vector, same two motions, different order, different landing point**

<svg viewBox="0 0 380 230" width="100%" style="max-width:480px" role="img" aria-label="Turn then shear sends (3,1) to (5,3). Shear then turn sends (3,1) to (-1,5).">  
 <title>(svg_diagram) Order of motions changes the result</title>  
 <g stroke="currentColor" stroke-width="1" opacity="0.35">  
 <line x1="40" y1="200" x2="340" y2="200" />  
 <line x1="120" y1="215" x2="120" y2="25" />  
 </g>  
 <g fill="none" stroke-width="2">  
 <line x1="120" y1="200" x2="210" y2="170" stroke="currentColor" />  
 <path d="M210 170 L90 110 L270 110" stroke="`#2f7fd6`" />  
 <path d="M210 170 L270 170 L90 50" stroke="`#d2691e`" stroke-dasharray="6 4" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="210" cy="170" r="4" />  
 <circle cx="90" cy="110" r="3" />  
 <circle cx="270" cy="170" r="3" />  
 </g>  
 <circle cx="270" cy="110" r="6" fill="`#2f7fd6`" />  
 <rect x="84" y="44" width="12" height="12" fill="`#d2691e`" />  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="196" y="190">v (3,1)</text>  
 <text x="30" y="114">Rv (−1,3)</text>  
 <text x="278" y="174">Sv (5,1)</text>  
 <text x="278" y="106">SRv (5,3)</text>  
 <text x="100" y="42">RSv (−1,5)</text>  
 <text x="120" y="224">solid: turn, then shear · dashed: shear, then turn</text>  
 </g>  
</svg>

Some special pairs do give the same result in either order (anything paired with $I$, for instance). That has to be shown for the particular pair; it is never assumed.

**Regrouping is the legal shortcut.** If $A$ is $2\times3$, $B$ is $3\times2$ and $v$ is $2\times1$:

| Bracketing | Multiplications needed | Same answer? |
| --- | --- | --- |
| $(AB)v$ | $12+4=16$ | Yes |
| $A(Bv)$ | $6+6=12$ | Yes, and less work |
| $BAv$ (reordered) | Not allowed: $A$ would receive a vector of size 2 but needs size 3 | No |

#### Other places the procedure breaks

| Trap | What goes wrong | Repair |
| --- | --- | --- |
| Inner sizes differ | The product does not exist. | Stop at Move 1 and re-read the problem. |
| Writing $SR-2$ | A number cannot be subtracted from a matrix. | Write $SR-2I$ if that is what is meant. |
| Cancelling a factor | $AB=AC$ does not guarantee $B=C$. | Compute both sides. |
| $(A+B)^2=A^2+2AB+B^2$ | $AB$ and $BA$ may differ. | Write $A^2+AB+BA+B^2$. |
| Route 2 reuses your product | The same mistake appears on both sides. | Start Route 2 from the original factors. |
| One test passes | An error may be hidden. | Test all basis vectors for certainty. |

### Exit Check (Unassisted Problem & Transfer)

Work on blank paper and write all four moves before opening an answer.

> [!question] Unassisted problem  
> Let $A=\begin{bmatrix}1&-1&0\quad 2&0&1\end{bmatrix}$, $B=\begin{bmatrix}1&0\quad 2&1\quad 0&3\end{bmatrix}$, $C=\begin{bmatrix}0&1\quad 1&0\end{bmatrix}$.
>
> Compute $Q=CAB-2I$. State all shapes first, and check your answer with $v=\begin{bmatrix}1\quad 2\end{bmatrix}$.

> [!check]- Answer & Why  
> **Shapes:** $(2\times2)(2\times3)(3\times2)$ gives $2\times2$, so $I$ is $2\times2$.
>
> **Order:** $B$ acts first, then $A$, then $C$.
>
> **Compute:** $AB=\begin{bmatrix}-1&-1\quad 2&3\end{bmatrix}$. Then $C(AB)=\begin{bmatrix}2&3\quad -1&-1\end{bmatrix}$, since this $C$ swaps the two rows. So $Q=\begin{bmatrix}0&3\quad -1&-3\end{bmatrix}$.
>
> **Test, Route 1:** $Qv=\begin{bmatrix}6\quad -7\end{bmatrix}$.
>
> **Test, Route 2:** $Bv=(1,4,6)$, then $A(Bv)=(-3,8)$, then $C$ gives $(8,-3)$. Subtracting $2v=(2,4)$ gives $(6,-7)$. ✓
>
> **If you got** $\begin{bmatrix}-3&-1\quad 3&0\end{bmatrix}$, you computed $ABC-2I$. Its output on $v$ is $(-5,3)$, so the test catches it. The shapes could not warn you, because $ABC$ is also $2\times2$.

> [!question] Transfer: a bakery's three-day cost
>
> - $T=\begin{bmatrix}3&1\quad 1&2\end{bmatrix}$: units of ingredient per item. Rows are flour and sugar; columns are bread and cake.
> - $O=\begin{bmatrix}2&0&4\quad 1&5&2\end{bmatrix}$: items ordered. Rows are bread and cake; columns are Monday, Tuesday and Wednesday.
> - $p=\begin{bmatrix}2&3\end{bmatrix}$: price per unit of flour and of sugar.
>
> Find the cost for each day. Then check the three-day total by a second route, using a test vector. Explain why $OT$ is not an option.

> [!check]- Answer & Why  
> **Plan by meaning and shape:** orders become ingredients, and ingredients become cost. That is $pTO$, with shapes $(1\times2)(2\times2)(2\times3)=1\times3$, one cost per day.
>
> **Compute:** $TO=\begin{bmatrix}7&5&14\quad 4&10&8\end{bmatrix}$, so $p(TO)=\begin{bmatrix}26&40&52\end{bmatrix}$.
>
> **Check:** the test vector $s=(1,1,1)$ means "add up all three days". Apply it one factor at a time: $Os=(6,8)$, then $T(6,8)=(26,22)$, then $p$ gives $2(26)+3(22)=118$. Route 1 gives $26+40+52=118$. ✓
>
> **Why not $OT$:** the shapes are $(2\times3)(2\times2)$, and the inner sizes 3 and 2 differ. In meaning, $O$ expects a quantity for each day, but $T$ produces a quantity for each ingredient.
>
> **Limit of this check:** a total would not notice two days' costs written in each other's places. To check each day separately, use $s=(1,0,0)$, $(0,1,0)$ and $(0,0,1)$.

### Retention Anchors

**Decision triggers**

- You see a matrix expression → write the shapes under it before doing any arithmetic.
- You want less work → move the brackets, often by applying matrices to the vector one at a time.
- You have a final matrix → send a test vector through it and, separately, through the original expression.
- You need proof rather than a spot check → test every standard basis vector.

**Invariants (always true when the shapes fit)**

- $(AB)v=A(Bv)$: the rightmost factor acts first.
- $(AB)C=A(BC)$: regrouping is safe.
- $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$: transposing reverses the order.

**Error traps**

- Swapping factors for convenience.
- Treating "the shapes still fit" as "the answer is still right".
- Trusting a test with the zero vector, or treating one passing test as proof.

**One sentence to carry forward:** *plan the shapes, keep the order, compute, then make the matrix prove that it does what the expression says.*
