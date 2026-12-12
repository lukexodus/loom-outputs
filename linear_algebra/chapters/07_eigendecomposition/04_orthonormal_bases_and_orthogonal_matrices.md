## Orthonormal Bases and Orthogonal Matrices

### Advance Organizer

**Where you are.** In this chapter you learned that a basis matrix $P$ lets you describe the same motion in new coordinates, and that $P^{-1}$ translates ordinary coordinates into the new ones. That translation has a price: finding $P^{-1}$ means running the 2×2 inverse formula or row operations (or, in 3D, much more).

**Three refreshers.**

- *Change of basis:* if the columns of $P$ are a basis, the coordinates $c$ of a vector $v$ satisfy $v = Pc$, so $c = P^{-1}v$.
- *Transpose:* $A^{T}$ swaps rows and columns, so row $i$ of $A^{T}$ is column $i$ of $A$.
- *Component formula:* $u\cdot v = |u||v|\cos\theta$, so perpendicular vectors have dot product $0$, and $u\cdot u = |u|^2$.

**The problem this unit solves.** For most bases you must pay the inverse price. For one special kind of basis, $P^{-1}$ is simply $P^{T}$ (swap rows and columns). That is free, and the coordinates become a handful of dot products.

**Three new ideas** (each defined where it first appears):

1. **Orthonormal basis**: a basis of unit vectors that are pairwise perpendicular.
2. **Coordinates by dot products**: $c_k = v\cdot u_k$.
3. **Orthogonal matrix**: a square matrix $Q$ with $Q^{T} = Q^{-1}$.

The next unit studies symmetric matrices in eigen-decomposition and uses the tools built here.

> [!question] Entry Prediction  
> Take a 2×2 matrix $Q$ whose two columns, $u_1$ and $u_2$, each have length $1$ and are perpendicular to each other. Predict what $Q^{T}Q$ equals. *Hint:* entry $(i,j)$ of $Q^{T}Q$ is "row $i$ of $Q^{T}$ dotted with column $j$ of $Q$." Commit to an answer and a one-sentence reason before opening the check.

> [!check]- Answer & Why  
> $Q^{T}Q = I$, the identity matrix. Row $i$ of $Q^{T}$ is column $i$ of $Q$, so entry $(i,j)$ of $Q^{T}Q$ is $u_i\cdot u_j$. On the diagonal that is $u_i\cdot u_i = |u_i|^2 = 1$ (unit length). Off the diagonal it is $u_i\cdot u_j = 0$ (perpendicular). Ones on the diagonal and zeros elsewhere is exactly $I$.

### Concrete-to-Abstract Model

#### Step 1 (concrete): a tilted pair of axes

Take $u_1 = \left(\tfrac35, \tfrac45\right)$ and $u_2 = \left(-\tfrac45, \tfrac35\right)$.

- Length: $u_1\cdot u_1 = \tfrac{9}{25}+\tfrac{16}{25} = 1$ and $u_2\cdot u_2 = \tfrac{16}{25}+\tfrac{9}{25} = 1$.
- Perpendicular: $u_1\cdot u_2 = -\tfrac{12}{25}+\tfrac{12}{25} = 0$.

Both have length 1 and they are perpendicular, so they form an **orthonormal basis**. "Ortho" comes from a Greek word for "right-angled," and "normal" here means "normalized to length 1." (Perpendicular unit vectors are automatically independent. The same dot trick you are about to see proves it: if $c_1u_1+c_2u_2=0$, dotting with $u_1$ gives $c_1=0$, and dotting with $u_2$ gives $c_2=0$.) Two independent vectors in 2D are a basis.

#### Step 2 (representational): coordinates are shadows

Take $w = (2,1)$. For a *unit* vector $u$, the dot product $w\cdot u$ is the signed length of the shadow of $w$ on the line through $u$. Compute:

$$
w\cdot u_1 = \tfrac{6}{5}+\tfrac{4}{5} = 2, \qquad w\cdot u_2 = -\tfrac{8}{5}+\tfrac{3}{5} = -1.
$$

The diagram drops perpendicular shadows from the tip of $w$ onto each tilted axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 250" width="420" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto;color:inherit">  
 <title id="t1">(svg_diagram) Coordinates of w from perpendicular shadows on the u1 and u2 axes</title>  
 <desc id="d1">Two perpendicular tilted axes through the origin. The vector w = (2,1) casts perpendicular dashed shadows onto them, landing at 2 u1 on the first axis and at minus 1 u2 on the second axis.</desc>  
 <line x1="75" y1="230" x2="210" y2="50" stroke="currentColor" stroke-opacity=".35" />  
 <line x1="200" y1="230" x2="40" y2="110" stroke="currentColor" stroke-opacity=".35" />  
 <line x1="120" y1="170" x2="150" y2="130" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <line x1="120" y1="170" x2="80" y2="140" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <line x1="120" y1="170" x2="220" y2="120" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
 <line x1="220" y1="120" x2="180" y2="90" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="220" y1="120" x2="160" y2="200" stroke="currentColor" stroke-dasharray="4 3" />  
 <circle cx="180" cy="90" r="3" fill="currentColor" />  
 <circle cx="160" cy="200" r="3" fill="currentColor" />  
 <text x="154" y="126" font-size="11" fill="currentColor">u₁</text>  
 <text x="62" y="136" font-size="11" fill="currentColor">u₂</text>  
 <text x="226" y="118" font-size="11" fill="currentColor">w = (2, 1)</text>  
 <text x="186" y="86" font-size="11" fill="currentColor">2·u₁</text>  
 <text x="166" y="208" font-size="11" fill="currentColor">−1·u₂</text>  
 <text x="104" y="184" font-size="11" fill="currentColor">0</text>  
</svg>

The shadows land at $2u_1$ and $-1u_2$, so $w = 2u_1 - u_2$. Check by components: $2u_1 - u_2 = \left(\tfrac65+\tfrac45,\ \tfrac85-\tfrac35\right) = (2,1)$ ✓.

This works only because the axes are perpendicular. With slanted axes, a perpendicular shadow does not land where the parallelogram corner of the coordinates is.

#### Step 3 (abstract): why $c_k = v\cdot u_k$ always works

Let $u_1,\dots,u_n$ be an orthonormal basis and write $v = c_1u_1+\dots+c_nu_n$. Dot both sides with $u_k$. By linearity of the dot product:

$$
v\cdot u_k = \sum_{j=1}^{n} c_j\,(u_j\cdot u_k).
$$

Orthonormality gives $u_j\cdot u_k = 0$ when $j\ne k$ and $u_k\cdot u_k = 1$. Every term vanishes except $j=k$, so

$$
\boxed{c_k = v\cdot u_k}.
$$

No system to solve and no inverse to compute. Each coordinate is one dot product.

#### Step 4 (matrix form): $Q^{T}Q = I$

Put the basis vectors in the columns of $Q = [\,u_1\ \cdots\ u_n\,]$. Entry $(i,j)$ of $Q^{T}Q$ is column $i$ of $Q$ dotted with column $j$ of $Q$:

$$
(Q^{T}Q)_{ij} = \sum_{k} Q_{ki}Q_{kj} = u_i\cdot u_j = \begin{cases}1 & i=j\\ 0 & i\neq j\end{cases}
$$

So $Q^{T}Q = I$. The matrix $Q^{T}$ multiplies $Q$ to give the identity, so it undoes $Q$: $Q^{T} = Q^{-1}$. A square matrix with this property is an **orthogonal matrix**.

```mermaid
flowchart LR
  A["Each column has length 1: ui . ui = 1"] --> C["Entry (i,j) of Q^T Q is ui . uj"]
  B["Columns pairwise perpendicular: ui . uj = 0 for i not equal j"] --> C
  C --> D["Q^T Q = I"]
  D --> E["Q^T undoes Q: Q^T = Q^-1"]
  E --> F["Coordinates c = Q^T v, row k is uk, so ck = uk . v"]
```

In our example $Q = \begin{pmatrix}\tfrac35 & -\tfrac45\quad  \tfrac45 & \tfrac35\end{pmatrix}$, and $Q^{T}w = (2,-1)$ reproduces the shadows.

**Invariant:** *unit-length columns and perpendicular columns are both required, and together they are equivalent to $Q^{T}Q = I$.* Because "orthogonal matrix" really means orthonormal columns, the name is a historical quirk. Plain "perpendicular columns" is not enough, as the next section shows.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: coordinates without solving

**Problem.** Show that $u_1=\left(\tfrac5{13},\tfrac{12}{13}\right)$ and $u_2=\left(-\tfrac{12}{13},\tfrac5{13}\right)$ are an orthonormal basis, then find the coordinates of $v=(1,5)$.

1. **Check lengths.** $u_1\cdot u_1=\tfrac{25+144}{169}=1$ and $u_2\cdot u_2=\tfrac{144+25}{169}=1$. *Why:* these are the diagonal entries of $Q^{T}Q$.
2. **Check perpendicularity.** $u_1\cdot u_2=\tfrac{-60+60}{169}=0$. *Why:* this is the off-diagonal entry. Both conditions pass, so the dot-product formula is licensed.
3. **Coordinates by dot products.**  
   $c_1 = v\cdot u_1 = \tfrac5{13}+\tfrac{60}{13}=\tfrac{65}{13}=5$, and $c_2 = v\cdot u_2=-\tfrac{12}{13}+\tfrac{25}{13}=\tfrac{13}{13}=1$. *Why:* each is the shadow of $v$ on one axis.
4. **Check by rebuilding.** $5u_1+1u_2=\left(\tfrac{25-12}{13},\tfrac{60+5}{13}\right)=(1,5)$ ✓.
5. **Sanity sketch.** $v$ leans steeply upward, like $u_1$, so a large positive $c_1$ is plausible. $u_2$ points up and to the left, only partly aligned with $v$, so a small positive $c_2$ is plausible ✓.

#### Faded step

> [!question] Your turn  
> Let $u_1=\left(\tfrac8{17},\tfrac{15}{17}\right)$ and $u_2=\left(-\tfrac{15}{17},\tfrac8{17}\right)$, and let $v=(0,17)$.
>
> Step 1 (done for you): $u_1\cdot u_1=\tfrac{64+225}{289}=1$.  
> Step 2: compute $u_2\cdot u_2$ and $u_1\cdot u_2$.  
> Step 3: compute the coordinates $c_1,c_2$ of $v$.  
> Step 4: verify by rebuilding $v$ from $c_1u_1+c_2u_2$.

> [!check]- Answer & Why  
> Step 2: $u_2\cdot u_2=\tfrac{225+64}{289}=1$ and $u_1\cdot u_2=\tfrac{-120+120}{289}=0$, so the basis is orthonormal.  
> Step 3: $c_1=v\cdot u_1=17\cdot\tfrac{15}{17}=15$ and $c_2=v\cdot u_2=17\cdot\tfrac{8}{17}=8$.  
> Step 4: $15u_1+8u_2=\left(\tfrac{120-120}{17},\tfrac{225+64}{17}\right)=(0,17)$ ✓.  
> *Why it works:* Step 2 is what makes Step 3 legal, because the dot-product formula needs both unit length and perpendicularity. Step 4 is the same test-vector habit you used to check matrix products.

#### Misconception repair: "perpendicular columns are enough"

**The tempting claim:** *if the columns of a matrix are perpendicular, it is orthogonal.*

**Counterexample.** Take $N=\begin{pmatrix}3&-4\quad 4&3\end{pmatrix}$ with columns $b_1=(3,4)$ and $b_2=(-4,3)$.

- They are perpendicular: $b_1\cdot b_2 = -12+12 = 0$.
- But each has length $5$, and $N^{T}N=\begin{pmatrix}25&0\quad 0&25\end{pmatrix}=25I\neq I$.

So $N^{T}\neq N^{-1}$. In fact $N^{-1}=\tfrac1{25}N^{T}$.

The shortcut also fails. For $w=(2,1)$, the dot products are $w\cdot b_1=10$ and $w\cdot b_2=-5$. The true coordinates relative to $b_1,b_2$ are $\left(\tfrac25,-\tfrac15\right)$, since $\tfrac25b_1-\tfrac15b_2=(2,1)$. The dot products are too big by exactly $b_k\cdot b_k=25$. In the derivation, the surviving term was $c_k(b_k\cdot b_k)$, not $c_k\cdot 1$.

| Property of the columns | Entries of $Q^{T}Q$ it controls | If it fails |
| --- | --- | --- |
| Pairwise perpendicular | Off-diagonal entries $=0$ | $Q^{T}Q$ has nonzero off-diagonal entries |
| Each has length 1 | Diagonal entries $=1$ | Diagonal entries are $b_k\cdot b_k\neq 1$ (here $25$) |

**Repair:** normalize each column by dividing it by its length. Here $b_1/5=u_1$ and $b_2/5=u_2$ recover the orthonormal basis from Step 1 above. The statement "$Q^{T}Q=I$ $\iff$ columns are orthonormal" holds in both directions, because the entries of $Q^{T}Q$ literally *are* those dot products.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In the derivation of $c_k = v\cdot u_k$, identify the exact step where $u_k\cdot u_k=1$ is used and the exact step where $u_j\cdot u_k=0$ is used. What does the formula become if the basis is perpendicular but each $u_k$ has length $\ell_k$?

> [!check]- Answer & Why  
> After dotting $v=\sum_j c_ju_j$ with $u_k$, the sum is $\sum_j c_j(u_j\cdot u_k)$. The fact $u_j\cdot u_k=0$ for $j\ne k$ wipes out every term except $j=k$. The fact $u_k\cdot u_k=1$ then turns the surviving term $c_k(u_k\cdot u_k)$ into plain $c_k$. If $|u_k|=\ell_k$, the surviving term is $c_k\ell_k^2$, so $c_k=\dfrac{v\cdot u_k}{\ell_k^2}$. This is exactly the "divide by $25$" correction in the counterexample above, and the correction disappears when $\ell_k=1$.

> [!question] Novel application (3D)  
> Let $Q=\tfrac13\begin{pmatrix}1&2&-2\quad 2&1&2\quad 2&-2&-1\end{pmatrix}$ and $v=(3,6,0)$.  
> (a) How many dot products must you check to confirm that the columns are orthonormal?  
> (b) Find the coordinates of $v$ relative to the columns of $Q$ without solving any system, and verify by rebuilding $v$.  
> (c) Compare $c_1^2+c_2^2+c_3^2$ with $v\cdot v$.

> [!check]- Answer & Why  
> The columns are $u_1=\tfrac13(1,2,2)$, $u_2=\tfrac13(2,1,-2)$, $u_3=\tfrac13(-2,2,-1)$.  
> (a) Three lengths plus three perpendicular pairs ($u_1u_2$, $u_1u_3$, $u_2u_3$) make 6 dot products. For example, $u_1\cdot u_1=\tfrac{1+4+4}{9}=1$ and $u_1\cdot u_3=\tfrac{-2+4-2}{9}=0$. The remaining four checks come out the same way, so $Q^{T}Q=I$ and $Q^{T}=Q^{-1}$.  
> (b) $c_1=v\cdot u_1=\tfrac{3+12+0}{3}=5$, $c_2=v\cdot u_2=\tfrac{6+6+0}{3}=4$, and $c_3=v\cdot u_3=\tfrac{-6+12+0}{3}=2$. Rebuild: $5u_1+4u_2+2u_3=\tfrac13(5+8-4,\ 10+4+4,\ 10-8-2)=(3,6,0)$ ✓.  
> (c) $c_1^2+c_2^2+c_3^2=25+16+4=45$ and $v\cdot v=9+36=45$. The match is not a coincidence. Expanding $v\cdot v=\sum_{j,k}c_jc_k(u_j\cdot u_k)$ leaves only $\sum_k c_k^2$, because orthonormality kills the cross terms. Coordinates in an orthonormal basis keep the vector's length, which is a handy self-check.

### Retention Anchors

**Core primitives**

- **Orthonormal basis:** basis vectors with $u_i\cdot u_i=1$ and $u_i\cdot u_j=0$ for $i\ne j$.
- **Coordinates by dot products:** $c_k=v\cdot u_k$, the signed shadow of $v$ on the unit vector $u_k$.
- **Orthogonal matrix:** a square $Q$ with orthonormal columns, equivalently $Q^{T}Q=I$, equivalently $Q^{T}=Q^{-1}$.

**Causal edges**

- Entry $(i,j)$ of $Q^{T}Q$ equals $u_i\cdot u_j$, so unit columns set the diagonal to 1 and perpendicular columns set the off-diagonal to 0.
- $Q^{T}Q=I$ means $Q^{T}$ undoes $Q$, so $c=Q^{-1}v=Q^{T}v$, and row $k$ of $Q^{T}$ is $u_k$.
- Dotting $v=\sum c_ju_j$ with $u_k$ keeps only $j=k$, because of orthonormality.
- Orthonormal coordinates preserve length: $\sum c_k^2=v\cdot v$.

**Boundary conditions**

- Perpendicular alone is not enough. Perpendicular columns of length $\ell_k$ give $Q^{T}Q$ with $\ell_k^2$ on the diagonal, and the coordinate formula becomes $c_k=\dfrac{v\cdot u_k}{\ell_k^2}$.
- Normalizing each column (divide by its length) repairs a perpendicular set.
- Since $Q^{T}=Q^{-1}$, also $QQ^{T}=I$, so the *rows* of an orthogonal matrix are orthonormal as well.
- The definition requires a square matrix. Orthonormal columns that aren't a full basis don't give an inverse.
