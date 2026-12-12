## Chapter 4 Synthesis: Combining Motions: Matrix Operations

You started the chapter by asking what happens when one machine feeds into another. You now have a full toolkit: a product is a composition, shapes decide what is allowed, only some algebra rules survive, transposing reverses order, and any answer can be checked by running a test vector through it. This sheet ties those pieces together and then makes you use them in mixed order, because real problems don't arrive sorted by unit.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A matrix is a machine: fixes the origin, keeps the grid even"] --> B["Machine is fixed by where e1 and e2 land"]
    B --> C["Composition: AB does B first, then A"]
    C --> D["Columns of AB are A applied to columns of B"]
    D --> E["Entry rule: row from the left, column from the right"]
    E --> F["Shape rule: inner numbers match, result is m by p"]
    C --> G["Three steps form one chain: associativity"]
    C --> H["Output of step 1 is input of step 2: order matters, so AB is usually not BA"]
    B --> I["Addition adds columns: multiplication spreads over addition"]
    A --> J["Some machines flatten the grid: P sends different vectors to the same place"]
    J --> K["Cancellation fails and zero products can come from nonzero matrices"]
    E --> L["Transpose mirrors entries: same dot products in mirrored seats"]
    L --> M["Transposing reverses order: (AB) transpose is B transpose times A transpose"]
    L --> N["M transpose times M is always symmetric"]
    G --> O["Regroup brackets to apply matrices to a vector one at a time"]
    F --> P["Plan shapes before arithmetic"]
    H --> Q["Keep the order of factors"]
    O --> R["Verify: send a test vector through the final matrix and the original expression"]
    P --> R
    Q --> R
    K --> R
```

**How to read the map:** the top of the map is the geometry (machines, composition). The middle is the bookkeeping that follows from it (entry rule, shapes, which rules survive). The bottom is the workshop habit (plan shapes, keep order, verify). If a rule ever feels arbitrary, trace it back up the arrows to the motion it came from.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Typical failure mode |
| --- | --- | --- | --- |
| $AB$ vs $BA$ | You mean "do $B$, then $A$" | You mean "do $A$, then $B$" | Assuming they are equal. Swap-safe pairs (turn with turn, uniform scaling with anything) are special coincidences |
| Entry rule vs matching-entries rule | Computing $(AB)_{ij}$: row $i$ of the left, column $j$ of the right, $n$ products added | Never for matrix products | Multiplying entry by entry, or taking the row from the right matrix |
| "Shapes fit" vs "answer is right" | Deciding whether a product is *defined*: $(m\times n)(n\times p)$ | Deciding whether it is *correct*: test vectors, basis vectors | Treating a defined product as a correct one after you swapped factors for convenience |
| Regrouping $(AB)C = A(BC)$ vs reordering $AB \to BA$ | You want less work: move brackets only | Almost never | Regrouping is always safe. Reordering usually changes the answer |
| $(AB)^{\mathsf T}$ vs $A^{\mathsf T}B^{\mathsf T}$ | Transposing a product: $B^{\mathsf T}A^{\mathsf T}$, reversed | Never as a rewrite of $(AB)^{\mathsf T}$ | Forgetting to reverse. The result may be undefined or the wrong shape, and when defined it generally differs |
| $u^{\mathsf T}v$ vs $uv^{\mathsf T}$ | You want a single number (the dot product) | You want an $n\times n$ table | Mixing up which side the transposed vector goes on |
| Real-number cancellation vs matrix cancellation | $AB = AC$ with a matrix that keeps all information | Never assume it | Concluding $B = C$ when $A$ flattens vectors, or $AB = 0 \Rightarrow A=0$ or $B=0$ |
| Symmetric vs merely square | Checking $A^{\mathsf T}=A$, that is, $A_{ij}=A_{ji}$ | Checking only that rows equals columns in count | Calling every square matrix symmetric, or expecting a non-square one to be |
| One passing test vs proof | A quick spot check for catching errors | Testing $\mathbf e_1$ and $\mathbf e_2$ (every basis vector) | Trusting a test with the zero vector, or one lucky vector |

### Interleaved Practice Set

Do these in order without looking back at the unit pages. Each one pulls from more than one unit.

> [!question] **Problem 1: Stretch and turn**  
> Let $A=\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$ stretch horizontally by 2, and let $B=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ turn the plane 90° counterclockwise.
>
> (a) Build $AB$ by tracking where $\mathbf e_1$ and $\mathbf e_2$ land. Then build $BA$ the same way.  
> (b) Check $AB$ with $\mathbf v=(1,1)$ by computing it two ways: $AB\mathbf v$ directly, and $A(B\mathbf v)$.  
> (c) In one sentence, what does your result say about "$AB=BA$"?
>
> > [!check]- Answer & Why  
> > (a) For $AB$, the turn $B$ acts first. $\mathbf e_1=(1,0)$ turns to $(0,1)$, then the stretch leaves it at $(0,1)$. $\mathbf e_2=(0,1)$ turns to $(-1,0)$, then the stretch sends it to $(-2,0)$. So $AB=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}$.  
> > For $BA$, the stretch acts first. $\mathbf e_1$ stretches to $(2,0)$, then turns to $(0,2)$. $\mathbf e_2$ stays $(0,1)$, then turns to $(-1,0)$. So $BA=\begin{pmatrix}0&-1\quad 2&0\end{pmatrix}$.
> >
> > (b) $B\mathbf v=(-1,1)$, then $A(B\mathbf v)=(-2,1)$. Directly, $AB\mathbf v=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}\begin{pmatrix}1\quad 1\end{pmatrix}=(-2,1)$. They match, which is expected, since $AB$ is *defined* as the single machine that does $B$ then $A$.
> >
> > (c) $AB\neq BA$ here, so one counterexample refutes "always equal." The first step's output is the second step's input, so swapping the order changes what each machine receives.

> [!question] **Problem 2: Plan the shapes first**  
> $A$ is $2\times3$, $B$ is $3\times4$, and $\mathbf v$ is $4\times1$.
>
> (a) Is $AB\mathbf v$ defined? What shape is it?  
> (b) Count the multiplications for $(AB)\mathbf v$ versus $A(B\mathbf v)$. Which grouping is cheaper, and is it allowed?  
> (c) Is $A^{\mathsf T}B^{\mathsf T}$ defined?  
> (d) What shape is $(AB\mathbf v)^{\mathsf T}$, and what product of transposes equals it?
>
> > [!check]- Answer & Why  
> > (a) $(2\times3)(3\times4)$ gives $2\times4$, and $(2\times4)(4\times1)$ gives $2\times1$. Defined, with shape $2\times1$.
> >
> > (b) $(AB)\mathbf v$: forming $AB$ takes $2\cdot3\cdot4=24$ products, then applying it takes $2\cdot4=8$, total **32**. $A(B\mathbf v)$: $B\mathbf v$ is $3\times1$ and takes $3\cdot4=12$ products, then $A$ times that takes $2\cdot3=6$, total **18**. The second is cheaper, and it is allowed because regrouping is safe (associativity). Nothing was reordered.
> >
> > (c) $A^{\mathsf T}$ is $3\times2$ and $B^{\mathsf T}$ is $4\times3$. The inner numbers are $2$ and $4$, which do not match, so it is **undefined**. Same-looking shapes aren't enough, and only the inner numbers decide.
> >
> > (d) $(AB\mathbf v)^{\mathsf T}$ is $1\times2$. It equals $\mathbf v^{\mathsf T}B^{\mathsf T}A^{\mathsf T}$, with shapes $(1\times4)(4\times3)(3\times2)=1\times2$. The order is reversed, as the transpose rule requires.

> [!question] **Problem 3: A tempting cancellation**  
> Let $P=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ (it flattens everything onto the horizontal axis), $B=\begin{pmatrix}1&2\quad 3&4\end{pmatrix}$, and $C=\begin{pmatrix}1&2\quad 5&6\end{pmatrix}$.
>
> (a) Compute $PB$ and $PC$. A classmate says, "$PB=PC$ and $P\neq 0$, so $B=C$." Is that right?  
> (b) Let $Q=\begin{pmatrix}0&0\quad 0&1\end{pmatrix}$. Compute $PQ$. What does it say about "$AB=0$ means $A=0$ or $B=0$"?  
> (c) Explain in motion language why $P$ causes this trouble.
>
> > [!check]- Answer & Why  
> > (a) $PB=\begin{pmatrix}1&2\quad 0&0\end{pmatrix}$ and $PC=\begin{pmatrix}1&2\quad 0&0\end{pmatrix}$. They are equal, but $B\neq C$ because their bottom rows differ. The classmate is wrong: cancellation fails.
> >
> > (b) $PQ=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}\begin{pmatrix}0&0\quad 0&1\end{pmatrix}=\begin{pmatrix}0&0\quad 0&0\end{pmatrix}$, yet neither $P$ nor $Q$ is the zero matrix. So that claim is false. What *is* true is the reverse direction: if $A=0$ or $B=0$, then $AB=0$.
> >
> > (c) $P$ sends different vectors to the same place, namely any two vectors that differ only in height. Its output cannot reveal what differed, so you cannot undo it by "dividing." Here $B$ and $C$ differ only in the bottom row, which controls the vertical part of the landing places, and $P$ throws that part away.

> [!question] **Problem 4: Reversing under the transpose**  
> Let $A=\begin{pmatrix}1&2\quad 0&1\end{pmatrix}$ and $B=\begin{pmatrix}1&0\quad 3&1\end{pmatrix}$.
>
> (a) Compute $AB$ and then $(AB)^{\mathsf T}$.  
> (b) Compute $B^{\mathsf T}A^{\mathsf T}$ and $A^{\mathsf T}B^{\mathsf T}$. Which one matches (a)?  
> (c) Is $AB$ symmetric?  
> (d) Without computing any entries: for any $3\times2$ matrix $M$, what shape does $M^{\mathsf T}M$ have, and what special property does it always have?
>
> > [!check]- Answer & Why  
> > (a) $AB=\begin{pmatrix}1\cdot1+2\cdot3&1\cdot0+2\cdot1\quad 0\cdot1+1\cdot3&0\cdot0+1\cdot1\end{pmatrix}=\begin{pmatrix}7&2\quad 3&1\end{pmatrix}$, so $(AB)^{\mathsf T}=\begin{pmatrix}7&3\quad 2&1\end{pmatrix}$.
> >
> > (b) $B^{\mathsf T}=\begin{pmatrix}1&3\quad 0&1\end{pmatrix}$ and $A^{\mathsf T}=\begin{pmatrix}1&0\quad 2&1\end{pmatrix}$. Then $B^{\mathsf T}A^{\mathsf T}=\begin{pmatrix}7&3\quad 2&1\end{pmatrix}$, which **matches** (a). And $A^{\mathsf T}B^{\mathsf T}=\begin{pmatrix}1&3\quad 2&7\end{pmatrix}$, which does not. The transpose reverses the order.
> >
> > (c) No. The $(1,2)$ entry is $2$ and the $(2,1)$ entry is $3$, so $A_{ij}\neq A_{ji}$.
> >
> > (d) $(2\times3)(3\times2)$ gives $2\times2$. It is always symmetric because $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}(M^{\mathsf T})^{\mathsf T}=M^{\mathsf T}M$. Its entries are dot products of the columns of $M$, and each dot product appears in two mirrored seats.

### Novel Transfer Challenge

> [!question] **The sprite pipeline**  
> A small game applies three steps, in this order, to every point of a sprite (a character drawing):
>
> 1. $F=\begin{pmatrix}-1&0\quad 0&1\end{pmatrix}$ flips the sprite left-to-right.
> 2. $S=\begin{pmatrix}1&0\quad 0&3\end{pmatrix}$ stretches it vertically by 3.
> 3. $H=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ slants it (each point's $x$ gets its height $y$ added).
>
> The programmer must process 10,000 points and wants a single matrix.
>
> (a) Write the single matrix $M$ in the right factor order, and compute it.  
> (b) Check $M$ using the point $(2,1)$ by running it step by step through $F$, $S$, $H$, and separately through $M$.  
> (c) A teammate suggests two "speed-ups": swap $F$ and $S$, or swap $S$ and $H$. Which swap, if either, is safe? Use $\mathbf e_2$ or a matrix computation as evidence.  
> (d) The drawing library stores points as *rows*, $\mathbf v^{\mathsf T}$, and multiplies on the right. What single matrix $N$ should you give it so that $\mathbf v^{\mathsf T}N$ equals $(M\mathbf v)^{\mathsf T}$?
>
> > [!check]- Answer & Why  
> > (a) The first step acts first, so it sits rightmost: $M=HSF$. Compute $SF=\begin{pmatrix}1&0\quad 0&3\end{pmatrix}\begin{pmatrix}-1&0\quad 0&1\end{pmatrix}=\begin{pmatrix}-1&0\quad 0&3\end{pmatrix}$. Then $M=H(SF)=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}\begin{pmatrix}-1&0\quad 0&3\end{pmatrix}=\begin{pmatrix}-1&3\quad 0&3\end{pmatrix}$. Regrouping as $H(SF)$ is safe by associativity, and $M$ replaces three passes per point with one.
> >
> > (b) Step by step: $F(2,1)=(-2,1)$, then $S$ gives $(-2,3)$, then $H$ gives $(-2+3,\,3)=(1,3)$. With $M$: $\begin{pmatrix}-1&3\quad 0&3\end{pmatrix}\begin{pmatrix}2\quad 1\end{pmatrix}=(-2+3,\,3)=(1,3)$. They match. One passing test is a good sign but not proof, so for a proof you would check $\mathbf e_1$ and $\mathbf e_2$ too.
> >
> > (c) **Swapping $F$ and $S$ is safe.** $FS=\begin{pmatrix}-1&0\quad 0&3\end{pmatrix}=SF$, because both matrices are diagonal (one only changes $x$, the other only changes $y$). This is one of the special swap-safe cases, not a general rule.  
> > **Swapping $S$ and $H$ is not safe.** Applying $H$ before $S$ gives $SHF=\begin{pmatrix}1&1\quad 0&3\end{pmatrix}\begin{pmatrix}-1&0\quad 0&1\end{pmatrix}=\begin{pmatrix}-1&1\quad 0&3\end{pmatrix}\neq M$. With $\mathbf e_2$: the true pipeline gives $F\mathbf e_2=(0,1)\to(0,3)\to(3,3)$, while the swapped one gives $(0,1)\to(1,1)\to(1,3)$. Different landing places mean a different machine, because the stretch changes what the slant receives.
> >
> > (d) $(M\mathbf v)^{\mathsf T}=\mathbf v^{\mathsf T}M^{\mathsf T}$, so $N=M^{\mathsf T}=(HSF)^{\mathsf T}=F^{\mathsf T}S^{\mathsf T}H^{\mathsf T}=\begin{pmatrix}-1&0\quad 3&3\end{pmatrix}$. Note that the transposes appear in the *reverse* order from $HSF$, so in row convention the first step is again leftmost, next to the point. Check with $\mathbf v^{\mathsf T}=(2,1)$: $\begin{pmatrix}2&1\end{pmatrix}\begin{pmatrix}-1&0\quad 3&3\end{pmatrix}=(-2+3,\,0+3)=(1,3)$, the same landing place as before. Shapes: $(1\times2)(2\times2)=1\times2$.
