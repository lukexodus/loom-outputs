## 3×3 Determinants

### Advance Organizer

**Goal.** Compute the determinant of a 3×3 matrix by hand, explain where each sign comes from, and spot some answers before calculating.

**What you already have:**

- **2×2 determinant:** for $\begin{bmatrix}p&q\quad r&s\end{bmatrix}$, the number $ps-qr$ is the signed area scale factor, where a minus sign means the picture was flipped.
- **Three dimensions:** three arrows that don't lie in one plane span all of 3D space, while three arrows in one plane are linearly dependent.
- **Matrix columns:** the columns of a matrix are where the basis arrows $\mathbf e_1,\mathbf e_2,\mathbf e_3$ land.

**When this applies:** only to square 3×3 matrices, which move 3D space to 3D space.

**From area to volume.** The matrix with columns $(2,0,0)$, $(0,3,0)$, $(0,0,4)$ turns a cube of side 1 into a box measuring $2\times3\times4$. The volume goes from $1$ to $24$.

In general the cube becomes a **slanted box** (mathematicians call it a *parallelepiped*) whose three edges are the columns $\mathbf u,\mathbf v,\mathbf w$. Because the evenly spaced grid stays evenly spaced, every small cube is changed in the same way, so all volumes are multiplied by the same number.

> **Volume scale factor:** the number that every volume gets multiplied by. The **determinant** is this factor with a sign attached.

We write it as $\det[\mathbf u,\mathbf v,\mathbf w]$, meaning the determinant of the matrix with those columns. The sign is $+$ if $\mathbf u,\mathbf v,\mathbf w$ can be matched, in order, by the thumb, index and middle finger of your right hand (as $\mathbf e_1,\mathbf e_2,\mathbf e_3$ can). It is $-$ if you need your left hand, which means space has been mirrored.

> [!question] Entry Prediction  
> Let $\mathbf u=(1,2,0)$, $\mathbf v=(0,1,3)$ and $\mathbf w=\mathbf u+\mathbf v=(1,3,3)$. Without any formula, predict $\det[\mathbf u,\mathbf v,\mathbf w]$.

> [!check]- Answer & Why  
> **It is 0.** Adding $\mathbf u$ and $\mathbf v$ tip to tail never leaves the plane they span. All three edges lie in one flat sheet, so the "box" has no thickness and no volume.
>
> Keep this example. Any correct method must give 0 for it, and a very tempting wrong method does not.

### Conceptual Why + Worked Example

#### Step 1: Volume is base area times height

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 265" role="img" aria-label="Slanted box with edges u, v, w and its height (svg_diagram)" style="max-width:440px;width:100%;background:`#ffffff`">  
<title>Slanted box: base area times height (svg_diagram)</title>  
<polygon points="80,225 260,225 340,175 160,175" fill="`#cfe3ff`" />  
<g stroke="`#555555`" stroke-width="1.5" fill="none">  
<path d="M260,225 L340,175 L390,45 L210,45 L130,95 L310,95 L260,225" />  
<path d="M310,95 L390,45" />  
<path d="M160,175 L340,175 M160,175 L210,45" stroke-dasharray="5,4" />  
</g>  
<line x1="80" y1="225" x2="160" y2="175" stroke="`#7b2cbf`" stroke-width="3" stroke-dasharray="7,4" />  
<polygon points="160,175 147,177 153,187" fill="`#7b2cbf`" />  
<line x1="80" y1="225" x2="260" y2="225" stroke="`#1b7f3b`" stroke-width="3" />  
<polygon points="260,225 248,219 248,231" fill="`#1b7f3b`" />  
<line x1="80" y1="225" x2="130" y2="95" stroke="`#c1121f`" stroke-width="3" />  
<polygon points="130,95 120,104 131,109" fill="`#c1121f`" />  
<line x1="130" y1="95" x2="130" y2="208" stroke="`#111111`" stroke-width="2" stroke-dasharray="3,3" />  
<path d="M130,198 L140,198 L140,208" stroke="`#111111`" fill="none" />  
<g font-family="sans-serif" font-size="15" fill="`#111111`">  
<text x="88" y="150" fill="`#c1121f`" font-weight="bold">u</text>  
<text x="190" y="244" fill="`#1b7f3b`" font-weight="bold">v</text>  
<text x="150" y="195" fill="`#7b2cbf`" font-weight="bold">w</text>  
<text x="136" y="140">height</text>  
<text x="225" y="205">base</text>  
<text x="10" y="20">Volume = base area × height (svg_diagram)</text>  
</g>  
</svg>

Think of a stack of playing cards. Pushing the stack sideways makes it slant, but the volume stays the same. So only the **height** straight above the base matters.

#### Step 2: Linearity in each column

Hold $\mathbf v$ and $\mathbf w$ fixed, so the base is fixed. Count height as positive on one side of the base and negative on the other.

- If you stretch $\mathbf u$ by a factor $c$, its height is multiplied by $c$.
- If you build $\mathbf u$ tip to tail from two arrows, their heights add.

So:

$$
\det[c\,\mathbf u,\mathbf v,\mathbf w]=c\det[\mathbf u,\mathbf v,\mathbf w]
$$

$$
\det[\mathbf u_1+\mathbf u_2,\mathbf v,\mathbf w]=\det[\mathbf u_1,\mathbf v,\mathbf w]+\det[\mathbf u_2,\mathbf v,\mathbf w]
$$

This is **linearity in each column**. Any pair of edges can serve as the base, so it works for whichever column you choose, **one column at a time**.

Two consequences follow.

1. **Dependent columns give zero.** Two equal columns make a flat box. If $\mathbf w=s\mathbf u+t\mathbf v$, then $\det[\mathbf u,\mathbf v,\mathbf w]=s\det[\mathbf u,\mathbf v,\mathbf u]+t\det[\mathbf u,\mathbf v,\mathbf v]=0+0$.
2. **Swapping two columns flips the sign.** Put $\mathbf u+\mathbf v$ in both of the first two slots. The result is 0. Expanding it gives $0=\det[\mathbf u,\mathbf v,\mathbf w]+\det[\mathbf v,\mathbf u,\mathbf w]$, because the other two pieces have repeated columns.

#### Step 3: Split the first column

Name the entries:

$$
A=\begin{bmatrix}a&b&c\\d&e&f\\g&h&i\end{bmatrix}
$$

The first column is $a\mathbf e_1+d\mathbf e_2+g\mathbf e_3$. Linearity splits the volume into three simpler ones, where $\mathbf v,\mathbf w$ are columns 2 and 3:

$$
\det A=a\det[\mathbf e_1,\mathbf v,\mathbf w]+d\det[\mathbf e_2,\mathbf v,\mathbf w]+g\det[\mathbf e_3,\mathbf v,\mathbf w]
$$

Look at the first piece. Any part of $\mathbf v$ or $\mathbf w$ pointing along $\mathbf e_1$ contributes nothing, because it produces a repeated column. So we may replace $b$ and $c$ with 0. Now $\mathbf v$ and $\mathbf w$ lie flat in a plane, and $\mathbf e_1$ sticks straight out of it with height 1. The volume is just a **2×2 area**.

The same happens for $\mathbf e_2$ and $\mathbf e_3$. To get each sign, test the easiest case, where the flat 2×2 determinant equals $+1$. The sign depends on how the plane sits relative to $\mathbf e_1$, $\mathbf e_2$ or $\mathbf e_3$, so one test settles it.

| Piece | Rows left for the area | Test case | Value of the piece |
| --- | --- | --- | --- |
| $\det[\mathbf e_1,\mathbf v,\mathbf w]$ | 2 and 3 | $\det[\mathbf e_1,\mathbf e_2,\mathbf e_3]=+1$ | $+(ei-fh)$ |
| $\det[\mathbf e_2,\mathbf v,\mathbf w]$ | 1 and 3 | $\det[\mathbf e_2,\mathbf e_1,\mathbf e_3]=-1$ (one swap) | $-(bi-ch)$ |
| $\det[\mathbf e_3,\mathbf v,\mathbf w]$ | 1 and 2 | $\det[\mathbf e_3,\mathbf e_1,\mathbf e_2]=+1$ (two swaps) | $+(bf-ce)$ |

Putting them together:

$$
\det A = a(ei-fh)\;-\;d(bi-ch)\;+\;g(bf-ce)
$$

This is **cofactor expansion** down column 1.

- The **minor** of an entry is the 2×2 determinant left after crossing out that entry's row and column.
- The **cofactor** is the minor with its position sign attached.

To expand down column 2, swap it to the front. That one swap flips all three signs. Column 3 needs two swaps to reach the front while keeping the other columns in order, so its signs flip twice. The result is a checkerboard of **position signs**:

$$
\begin{bmatrix}+&-&+\\-&+&-\\+&-&+\end{bmatrix}
$$

#### Worked example

$$
A=\begin{bmatrix}2&1&3\\1&4&0\\3&2&1\end{bmatrix}
$$

**Expand down column 1**, which has entries $2,1,3$ and position signs $+,-,+$.

| Entry | Cross out | Minor | Signed term | Why this sign |
| --- | --- | --- | --- | --- |
| $2$ | row 1, col 1 | $4\cdot1-0\cdot2=4$ | $+2(4)=8$ | position is $+$ |
| $1$ | row 2, col 1 | $1\cdot1-3\cdot2=-5$ | $-1(-5)=5$ | position is $-$ |
| $3$ | row 3, col 1 | $1\cdot0-3\cdot4=-12$ | $+3(-12)=-36$ | position is $+$ |

$$
\det A=8+5-36=-23
$$

**Meaning:** every volume is multiplied by $23$, and space is mirrored.

**Self-check down column 2** (signs $-,+,-$):

$$
-1(1)+4(-7)-2(-3)=-1-28+6=-23\ ✓
$$

Two different columns agree, which is a good test of your arithmetic.

#### Triangular shortcut

A matrix is **triangular** if all entries on one side of the main diagonal (top-left to bottom-right) are 0.

- **Zeros below:** expanding down column 1 leaves only $a(ei-f\cdot0)=aei$.
- **Zeros above:** column 3 is $(0,0,i)$, so only $+i(ae-0\cdot d)=aei$ survives.

In both cases, **the determinant is the product of the diagonal entries.** For example:

$$
\det\begin{bmatrix}2&7&-4\\0&3&9\\0&0&5\end{bmatrix}=2\cdot3\cdot5=30
$$

The off-diagonal numbers slant the box but don't change its volume.

#### Choosing your route

```mermaid
flowchart TD
    A["3×3 matrix"] --> B{"Can you see that one column<br/>is built from the others?"}
    B -- Yes --> Z["det = 0"]
    B -- "No or unsure" --> C{"Triangular?"}
    C -- Yes --> D["Multiply the main diagonal"]
    C -- No --> E["Pick the column with the most zeros"]
    E --> F["For each entry: position sign × entry × minor"]
    F --> G["Add the three terms"]
    G --> H["Check using another column"]
```

### Faded Example

$$
B=\begin{bmatrix}1&2&4\\3&0&2\\2&1&5\end{bmatrix}
$$

> [!question] Fill in the missing steps  
> We expand down **column 2** because it contains a zero.
>
> 1. The position signs for column 2 are: ___, ___, ___
> 2. Minor of the entry $2$ (cross out row 1, column 2): $3\cdot5-2\cdot2=11$
> 3. The middle term is zero because: ___
> 4. Minor of the entry $1$ (cross out row 3, column 2): ___
> 5. $\det B=$ ___
> 6. What happens to volume and orientation? ___

> [!check]- Answer & Why
>
> 1. $-,+,-$. Column 2 needs one swap to reach the front, which flips the column 1 pattern.
> 2. Given: $11$.
> 3. Its entry is $0$. Zero times any minor is zero, so you don't need to compute that minor.
> 4. The remaining block is $\begin{bmatrix}1&4\quad 3&2\end{bmatrix}$, so the minor is $1\cdot2-4\cdot3=-10$.
> 5. $\det B=-(2)(11)+0-(1)(-10)=-22+10=-12$.
> 6. Volumes are multiplied by $12$, and the negative sign means space is mirrored.

### Boundary Conditions & Failure Modes

#### "Every term gets a plus sign" is false

Go back to the flat box from your prediction:

$$
M=\begin{bmatrix}1&0&1\\2&1&3\\0&3&3\end{bmatrix}
$$

Down column 1, the minors of $1$ and $2$ are $-6$ and $-3$, and the third entry is $0$.

| Method | Calculation | Result |
| --- | --- | --- |
| All plus (**wrong**) | $1(-6)+2(-3)$ | $-12$ |
| Position signs (**right**) | $1(-6)-2(-3)$ | $0$ |

The wrong method claims that a completely flat box has volume 12. The minus sign comes from the mirroring found in the $\mathbf e_2$ piece, so it cannot be dropped.

#### Other traps

- **Mixing up the signs.** The position sign is separate from the entry's own sign. A $-3$ in a minus position contributes $-(-3)=+3$ times its minor.
- **Using the shortcut on the wrong diagonal.** In the matrix below, the main diagonal product is $0$, but the matrix is not triangular. It is the identity with columns 1 and 3 swapped, so its determinant is $-1$.

$$
\begin{bmatrix}0&0&1\\0&1&0\\1&0&0\end{bmatrix}
$$

- **Scaling the whole matrix.** $\det(2A)=8\det A$, because each of the three columns contributes a factor of $2$.
- **Adding whole matrices.** Linearity applies to one column while the other two stay fixed. In general, $\det(A+B)\ne\det A+\det B$. With $I$ as the identity matrix, $\det(I+I)=8$, while $\det I+\det I=2$.
- **Looking only for equal columns.** Dependence can be hidden, as in $\mathbf w=\mathbf u+\mathbf v$.
- **Non-square matrices.** A 3×2 matrix has no determinant. It sends a flat 2D input into 3D, so there is no 3D volume scale factor to measure.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> Compute $\det C$. Then say what the matrix does to a solid of volume $2$.
>
> $$
> C=\begin{bmatrix}1&0&2\\-2&3&1\\0&4&5\end{bmatrix}
> $$

> [!check]- Answer & Why  
> Expand down column 1, since it contains a zero:
>
> $$
> \det C=+1(3\cdot5-1\cdot4)-(-2)(0\cdot5-2\cdot4)+0
> $$
>
>
>
> $$
> =11+2(-8)=-5
> $$
>
> The solid ends up with volume $2\times|-5|=10$ and is mirrored. Volume uses the absolute value, and the sign reports orientation.

> [!question] 2. Transfer  
> An animation program moves 3D objects using the matrix below, where $k$ is a setting you can adjust.
>
> $$
> D=\begin{bmatrix}1&0&1\\2&1&4\\0&3&k\end{bmatrix}
> $$
>
> For which $k$ does every solid object get squashed flat? Confirm your answer by describing how the columns are related.

> [!check]- Answer & Why  
> "Squashed flat" means the volume scale factor is $0$. Expand down column 1:
>
> $$
> \det D=1(k-12)-2(0\cdot k-1\cdot3)+0=k-12+6=k-6
> $$
>
> So $\det D=0$ exactly when $k=6$.
>
> **Confirmation:** column 3 is then $(1,4,6)$, which equals (column 1) $+\,2\,$(column 2): $(1,2,0)+(0,2,6)=(1,4,6)$. The third edge lies in the plane of the first two, so the box has no height.

### Retention Anchors

**Decision triggers**

- A column is visibly built from the others: the answer is $0$.
- All zeros are on one side of the main diagonal: multiply the diagonal.
- Otherwise: expand down the column with the most zeros.

**Invariants**

- $|\det|$ is the volume scale factor.
- A negative sign means mirrored, and zero means flattened.
- Every column choice gives the same value.
- Swapping two columns flips the sign.

**Error traps**

- Forgetting the checkerboard of signs.
- Confusing a position sign with an entry's sign.
- Crossing out the wrong row or column.
- Assuming $\det(2A)=2\det A$.

**One-line rebuild:** split one column into basis arrows, and each piece becomes a signed 2×2 area.

**Next:** you will combine these tools, unaided, to decide when a motion can be undone.
