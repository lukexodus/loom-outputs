## Multiplication as Composition

### Advance Organizer

In Chapter 3 you learned that a matrix is a **machine**: it takes any arrow $\mathbf v$ and moves it to a new arrow $A\mathbf v$. Its two columns record the **landing places** of the standard arrows $\mathbf e_1 = (1,0)$ and $\mathbf e_2 = (0,1)$.

Chapter 4 asks what happens when you chain two machines. Suppose a graphics program must stretch a drawing and then turn it. It could push each of a thousand points through both machines. It would be far cheaper to build one matrix that does both jobs at once.

This unit shows how to build that single matrix. Following one transformation with another is called **composing** them, and the composed matrix is written $AB$. You will use the "function as input-output rule" and "composition" ideas from earlier chapters, with matrices as the rules.

```mermaid
flowchart LR
  v["arrow v"] -->|"first: apply B"| Bv["Bv"]
  Bv -->|"then: apply A"| ABv["A(Bv)"]
  v -.->|"one combined machine: AB"| ABv
```

*Refresher on prerequisites.* A function composition $f(g(x))$ runs $g$ first and $f$ second. A matrix times a vector, $A\mathbf v$, is $v_1$ times column 1 of $A$ plus $v_2$ times column 2 of $A$.

> [!question] Entry Prediction  
> Take the arrow $\mathbf e_1 = (1,0)$. Consider two moves: a **stretch** that doubles every $x$-coordinate (and leaves $y$ alone), and a **turn** of a quarter-circle counterclockwise.
>
> (a) Where does $\mathbf e_1$ end up if you stretch first, then turn?  
> (b) Where does it end up if you turn first, then stretch?  
> (c) Do the two orders give the same landing place? Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > (a) The stretch sends $(1,0)\to(2,0)$. The turn then sends $(2,0)\to(0,2)$.  
> > (b) The turn sends $(1,0)\to(0,1)$. The stretch doubles the $x$-coordinate, which is $0$, so the arrow stays $(0,1)$.  
> > (c) No: $(0,2)$ versus $(0,1)$. Each step acts on whatever the previous step produced, so swapping the steps changes what each step sees. This unit turns that observation into a method.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a grid printed on a rubber sheet

Picture a square grid printed on a rubber sheet, pinned at the origin. Machine $B$ stretches the sheet sideways to double its width. Machine $A$ then turns the sheet a quarter-turn counterclockwise. Both machines keep the origin fixed and keep the grid lines straight and evenly spaced.

The result is still a grid with a fixed origin and even spacing. So the two-step trip behaves like a single machine of the Chapter 3 kind. Such a machine is fully described by where $\mathbf e_1$ and $\mathbf e_2$ land.

Convention used in this unit: vectors are columns, and turns are counterclockwise.

#### Representational: track the two basis arrows

We use $B=\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$ (the stretch) and $A=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ (the quarter-turn).

| Arrow | After $B$ (stretch) | After $A$ (turn) = final landing |
| --- | --- | --- |
| $\mathbf e_1=(1,0)$ | $(2,0)$ | $(0,2)$ |
| $\mathbf e_2=(0,1)$ | $(0,1)$ | $(-1,0)$ |

The final column of landing places is the combined machine. Here is the same bookkeeping as a picture:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 200" role="img" aria-label="(svg_diagram) Landing places of e1 and e2 after B then A" style="max-width:420px;width:100%;height:auto;font-family:sans-serif">  
 <title>(svg_diagram) Tracking e1 and e2 through B (stretch) then A (quarter-turn)</title>  
 <line x1="30" y1="160" x2="285" y2="160" stroke="currentColor" stroke-opacity="0.45" />  
 <line x1="110" y1="188" x2="110" y2="25" stroke="currentColor" stroke-opacity="0.45" />  
 <text x="272" y="154" font-size="10" fill="currentColor">x</text>  
 <text x="116" y="32" font-size="10" fill="currentColor">y</text>  
 <path d="M155,160 Q177,134 198,158" fill="none" stroke="`#2a6fdb`" stroke-width="2" marker-end="url(#ab1)" />  
 <text x="172" y="136" font-size="11" fill="`#2a6fdb`">B</text>  
 <path d="M200,160 Q200,70 114,70" fill="none" stroke="`#2a6fdb`" stroke-width="2" marker-end="url(#ab1)" />  
 <text x="196" y="100" font-size="11" fill="`#2a6fdb`">A</text>  
 <path d="M110,115 Q65,115 65,156" fill="none" stroke="`#d9731a`" stroke-width="2" marker-end="url(#ab2)" />  
 <text x="76" y="108" font-size="11" fill="`#d9731a`">A</text>  
 <circle cx="155" cy="160" r="3.5" fill="`#2a6fdb`" />  
 <circle cx="200" cy="160" r="3.5" fill="`#2a6fdb`" />  
 <circle cx="110" cy="70" r="3.5" fill="`#2a6fdb`" />  
 <circle cx="110" cy="115" r="3.5" fill="`#d9731a`" />  
 <circle cx="65" cy="160" r="3.5" fill="`#d9731a`" />  
 <text x="124" y="178" font-size="10" fill="currentColor">e₁ (1,0)</text>  
 <text x="186" y="178" font-size="10" fill="currentColor">(2,0)</text>  
 <text x="118" y="66" font-size="10" fill="currentColor">(0,2)</text>  
 <text x="116" y="122" font-size="10" fill="currentColor">e₂ (0,1)</text>  
 <text x="30" y="178" font-size="10" fill="currentColor">(−1,0)</text>  
</svg>

*Blue is the path of $\mathbf e_1$. Orange is the path of $\mathbf e_2$, which $B$ leaves in place and $A$ then turns to $(-1,0)$.*

#### Abstract: the rule that makes the table work

The columns of the combined machine are $(0,2)$ and $(-1,0)$, so

$$
AB=\begin{pmatrix}0&-1\\2&0\end{pmatrix}.
$$

Look at where the numbers came from. The first column is $A(B\mathbf e_1)$. Since $B\mathbf e_1$ is the first column of $B$, call it $\mathbf b_1$, this equals $A\mathbf b_1$. In general:

$$
AB=\big(\,A\mathbf b_1\ \ A\mathbf b_2\,\big),\qquad (AB)\mathbf v=A(B\mathbf v).
$$

**The columns of $AB$ are $A$ applied to the columns of $B$.** The right-hand equation fixes the order: $B$ acts first and $A$ second, so you read the product **right to left**.

For symbols, let $A=\begin{pmatrix}a&b\quad c&d\end{pmatrix}$ and $B=\begin{pmatrix}p&q\quad r&s\end{pmatrix}$. Then $A\mathbf b_1=p\begin{pmatrix}a\quad c\end{pmatrix}+r\begin{pmatrix}b\quad d\end{pmatrix}$, and similarly for $\mathbf b_2$. This gives

$$
AB=\begin{pmatrix}ap+br & aq+bs\\ cp+dr & cq+ds\end{pmatrix}.
$$

You do not need to memorize this. The column method regenerates it whenever you need it.

---

### Worked Example (Complete)

**Goal:** Find $BA$ for the same $A$ and $B$, meaning turn first, then stretch. Then verify both products with a test vector.

1. **Find the landing places after $A$ (it acts first in $BA$).** These are the columns of $A$: $A\mathbf e_1=(0,1)$ and $A\mathbf e_2=(-1,0)$. *Why:* in $BA$, the matrix next to the arrow is $A$.
2. **Push each one through $B$.** $B(0,1)=0\cdot(2,0)+1\cdot(0,1)=(0,1)$. $B(-1,0)=-1\cdot(2,0)=(-2,0)$. *Why:* the second machine acts on what the first machine produced.
3. **Assemble the columns.** $BA=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}$.
4. **Verify with $\mathbf v=(1,1)$.**
   - $AB\mathbf v$: $B\mathbf v=(2,1)$, then $A(2,1)=(-1,2)$. The matrix $AB$ gives $(0\cdot1-1\cdot1,\ 2\cdot1+0)=(-1,2)$. ✓
   - $BA\mathbf v$: $A\mathbf v=(-1,1)$, then $B(-1,1)=(-2,1)$. The matrix $BA$ gives $(0-2,\ 1+0)=(-2,1)$. ✓

Both checks match the two-step trips, and $AB\neq BA$.

---

### First-Principles Mechanism & Misconceptions

#### Why right to left?

Read $AB\mathbf v$ as $A(B\mathbf v)$. The only product you can compute at the start is $B\mathbf v$, a matrix times a vector. That makes a new arrow, and only then can $A$ act on it. This is the same convention as $f(g(x))$, where $g$ sits next to $x$ and acts first. Matrices are written the way functions are, with the machine next to the input going first.

*Definition versus consequence:* "$B$ acts first" is a convention, chosen so matrices compose like functions. "The columns of $AB$ are $A\mathbf b_1, A\mathbf b_2$" is a consequence of that convention plus the fact that a combined machine is determined by where $\mathbf e_1, \mathbf e_2$ land.

**Boundary condition.** This works because both machines keep the origin fixed and keep the grid evenly spaced. Following one such machine by another preserves both properties, so a single matrix can stand in for the pair.

#### Misconception 1: "$AB$ means apply $A$ first, then $B$."

> [!question] Predict  
> Suppose this claim were true for our $A$ and $B$. Where would $\mathbf e_1$ land, and does that agree with the first column of $AB$ computed above, $(0,2)$?
>
> > [!check]- Answer & Why (Refute)  
> > Under the false reading, $\mathbf e_1\to A\mathbf e_1=(0,1)\to B(0,1)=(0,1)$. That is the first column of $BA$, not of $AB$. The "A first" reading produces the wrong matrix. Also, $A(B\mathbf v)$ has $B\mathbf v$ inside the brackets, so $B$ must finish first.

**Repair:** the matrix touching the vector goes first. Read right to left.

#### Misconception 2: "$AB=BA$, as with numbers."

> [!question] Predict  
> For our $A$ and $B$, do $AB$ and $BA$ match? How many differing columns would it take to settle the question?
>
> > [!check]- Answer & Why (Refute)  
> > $AB=\begin{pmatrix}0&-1\quad 2&0\end{pmatrix}$ and $BA=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}$, so they differ. One mismatched column is enough. A single counterexample defeats a claim of "always equal."

**Repair:** with numbers, each "machine" just scales a line, so order cannot matter. Matrices can turn and shear, so the order often matters.

---

### Contrasting Cases

Here is the swap-safe test. Track $\mathbf e_1$ and $\mathbf e_2$ through both orders. If both orders give the same landing places, the products are equal. One difference means they are not.

Let $R_{90}$ and $R_{180}$ be turns by $90°$ and $180°$, $T=\begin{pmatrix}3&0\quad 0&3\end{pmatrix}$ a uniform scaling, $H=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ a shear, and $F=\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ a reflection in the $x$-axis.

| Pair | Product, first one on the left | Swapped | Equal? | Reason |
| --- | --- | --- | --- | --- |
| $R_{90}$ and $R_{180}$ | $R_{90}R_{180}=\begin{pmatrix}0&1\quad -1&0\end{pmatrix}$ | same matrix | Yes | Turns add up in either order: $90°+180°=270°$. |
| $T$ and $H$ | $HT=\begin{pmatrix}3&3\quad 0&3\end{pmatrix}$ | same matrix | Yes | Scaling every arrow by 3 before or after $H$ is the same, by linearity. |
| $F$ and $H$ | $HF=\begin{pmatrix}1&-1\quad 0&-1\end{pmatrix}$ | $FH=\begin{pmatrix}1&1\quad 0&-1\end{pmatrix}$ | **No** | $\mathbf e_2$ goes to $(-1,-1)$ in one order and $(1,-1)$ in the other. |

**Non-example: adding is not composing.** Using $H+F=\begin{pmatrix}2&1\quad 0&0\end{pmatrix}$ sends $\mathbf e_1$ to $(2,0)$. That is the *sum* of two separate trips, $(1,0)+(1,0)$. The composition $HF$ sends $\mathbf e_1$ to $(1,0)$, which is one trip followed by another. The matrix $H+F$ does not do "reflect, then shear".

**Prediction heuristic.** Expect an order swap to be safe when both machines are pure turns about the origin, or when one is a uniform scaling. Two shears in the same direction also swap safely. Otherwise expect a difference, and let the tracking test decide.

---

### Faded Practice

#### Faded Example 1 (second half is yours)

Compute $HR$, where $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ is the quarter-turn and $H=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ is the shear. Turn first, then shear.

**Given:** $R\mathbf e_1=(0,1)$, then $H(0,1)=1\cdot(1,0)\cdot0+1\cdot(1,1)=(1,1)$. So column 1 of $HR$ is $(1,1)$.

> [!question] Your turn  
> Find column 2 of $HR$, assemble $HR$, and verify with the test vector $(1,2)$.
>
> > [!check]- Answer & Why  
> > $R\mathbf e_2=(-1,0)$. Then $H(-1,0)=-1\cdot(1,0)=(-1,0)$. So $HR=\begin{pmatrix}1&-1\quad 1&0\end{pmatrix}$.  
> > Verify: $R(1,2)=(-2,1)$, then $H(-2,1)=(-2+1,\,1)=(-1,1)$. The matrix gives $(1\cdot1-1\cdot2,\ 1\cdot1+0)=(-1,1)$. ✓ *Why it works:* each column of the product is the second machine applied to a column the first machine produced.

#### Faded Example 2 (you do all the steps)

> [!question] Your turn  
> Let $A=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$ (reflection in the line $y=x$) and $B=\begin{pmatrix}1&2\quad 0&1\end{pmatrix}$ (a shear). First, by tracking only $\mathbf e_1$ in both orders, predict whether $AB=BA$. Then compute $AB$.
>
> > [!check]- Answer & Why  
> > *Prediction:* in $AB$, $B\mathbf e_1=(1,0)$ and $A(1,0)=(0,1)$. In $BA$, $A\mathbf e_1=(0,1)$ and $B(0,1)=(2,1)$. The first columns differ, so $AB\neq BA$.  
> > *Computation:* column 1 is $A(1,0)=(0,1)$. Column 2: $B\mathbf e_2=(2,1)$, then $A(2,1)=(1,2)$. So $AB=\begin{pmatrix}0&1\quad 1&2\end{pmatrix}$. (For reference, $BA=\begin{pmatrix}2&1\quad 1&0\end{pmatrix}$.)

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two sentences, state (a) which of $A$ and $B$ acts first on $\mathbf v$ in $(AB)\mathbf v$, and (b) how to build the columns of $AB$.
>
> > [!check]- Answer & Why  
> > (a) $B$ acts first, because $(AB)\mathbf v=A(B\mathbf v)$ and $B\mathbf v$ is computed inside the brackets. (b) Column $j$ of $AB$ is $A$ applied to column $j$ of $B$, which is where the two-step trip lands $\mathbf e_j$. *Why:* the combined machine is determined by where $\mathbf e_1$ and $\mathbf e_2$ land, and $B$'s columns are exactly where the first step lands them.

> [!question] 2. Discrimination  
> Without computing any product, say which pairs you expect to give the same matrix in either order: (i) a $45°$ turn and a $10°$ turn; (ii) a shear and a quarter-turn; (iii) a uniform scaling by 2 and a reflection.
>
> > [!check]- Answer & Why  
> > (i) and (iii) are swap-safe. Turns about the origin simply add angles, and uniform scaling by 2 gives the same result before or after any linear machine. (ii) is not: for the shear $H$ and the quarter-turn $R$ above, $HR=\begin{pmatrix}1&-1\quad 1&0\end{pmatrix}$, but $RH=\begin{pmatrix}0&-1\quad 1&1\end{pmatrix}$.

> [!question] 3. Novel transfer  
> A program reflects the drawing in the $x$-axis, $F=\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$, and then turns it a quarter-turn counterclockwise, $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$. Write the single matrix for "reflect, then turn" in the correct order and compute it. Verify with $\mathbf v=(2,1)$.
>
> > [!check]- Answer & Why  
> > The product is $RF$, since $F$ acts first and sits next to $\mathbf v$. $F\mathbf e_1=(1,0)$ and $R(1,0)=(0,1)$. $F\mathbf e_2=(0,-1)$ and $R(0,-1)=(1,0)$. So $RF=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$.  
> > Verify: $F(2,1)=(2,-1)$, then $R(2,-1)=(0\cdot2+(-1)(-1),\ 2+0)=(1,2)$. The matrix gives $(0\cdot2+1\cdot1,\ 1\cdot2+0)=(1,2)$. ✓ (The swapped order $FR$ gives $\begin{pmatrix}0&-1\quad -1&0\end{pmatrix}$, a different matrix.)

> [!question] 4. Spiral link (functions)  
> Let $f(x)=x^2$ and $g(x)=x+1$. Compute $f(g(4))$ and $g(f(4))$. Which of these corresponds to "$AB\mathbf v$" if $f$ plays $A$ and $g$ plays $B$, and why is the difference unsurprising?
>
> > [!check]- Answer & Why  
> > $f(g(4))=f(5)=25$ and $g(f(4))=g(16)=17$. The first matches $AB\mathbf v$, because $g$ (like $B$) sits next to the input and acts first. Order already mattered for ordinary functions. Matrices are just functions on arrows, so a difference between $AB$ and $BA$ is expected.

---

### Retention Anchors

**Primitives**

- $AB$ is the single machine that does $B$ first, then $A$.
- Columns of $AB$ are $A\mathbf b_1$ and $A\mathbf b_2$: the second machine applied to the first machine's landing places.
- Read $AB\mathbf v$ right to left: $A(B\mathbf v)$.

**Causal edges**

- Both machines fix the origin and keep the grid even, so their composition does too, and one matrix can replace the pair.
- A machine is determined by where $\mathbf e_1$ and $\mathbf e_2$ land, so tracking those two arrows builds the product.
- The first step's output is the second step's input, so swapping the order usually changes the landing places.

**Refuted misconceptions**

- "$AB$ means $A$ first": false. $B$ acts first, because $B\mathbf v$ is inside the brackets.
- "$AB=BA$ always": false. A single counterexample (stretch and turn) refutes it. Swap-safe pairs exist, such as turns with turns or a uniform scaling with anything, but they are special.
