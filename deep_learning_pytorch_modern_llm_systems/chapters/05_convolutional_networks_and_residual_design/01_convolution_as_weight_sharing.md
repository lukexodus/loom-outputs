## Convolution as Weight Sharing

### Advance Organizer

A **linear layer** (ch03.it01) computes weighted sums $y = Wx + b$, usually giving every output its own weight for every input. A **tensor** (ch01.it01) is an indexed grid of numbers, so `X[i:i+3, j:j+3]` cuts out the 3×3 piece starting at row `i`, column `j`.

An image raises a problem for the linear layer. A vertical line is the same shape on the left as on the right, but a linear layer has separate weights for each place, so what it learns about one place does not carry over to another.

**Convolution** solves this with one small set of weights that is reused at every position.

| Term | Plain meaning |
| --- | --- |
| **Kernel** | A small grid of weights, here 3×3 |
| **Patch** | The piece of the input, the same size as the kernel, currently being read |
| **Output map** | The grid of scores, one per position of the kernel |
| **Shift** (translation) | Moving the input's contents some cells up, down, left, or right |

> [!question] Entry Prediction  
> A 5×5 image $X$ holds a vertical bar. A 3×3 kernel $K$ slides over it. At each stop, you multiply matching cells and add.
>
> $$
> X=\begin{bmatrix}0&1&0&0&0\\0&1&0&0&0\\0&1&0&0&0\\0&1&0&0&0\\0&1&0&0&0\end{bmatrix}\qquad K=\begin{bmatrix}-1&2&-1\\-1&2&-1\\-1&2&-1\end{bmatrix}
> $$
>
> 1. How many places can the kernel sit entirely inside the image?
> 2. If the bar moves one column right, do the scores stay the same, move right, or become unrelated?

> [!check]- Answer & Why
>
> 1. **Nine.** There are 3 places across and 3 down, so the output map is 3×3.
> 2. **They move right.** The same nine weights are used everywhere, so a window that follows the bar sees the same patch and gives the same score. One column at the edge of the output is new, because it has no earlier counterpart.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one stencil, many positions

Picture checking a wall for vertical cracks with one small stencil. You hold it over one spot, score how well the wall matches, then slide it along. You do not make a new stencil for each spot.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 230" role="img" style="max-width:100%;height:auto">  
<title>One window of a sliding kernel produces one output cell (svg_diagram)</title>  
<rect width="600" height="230" fill="`#ffffff`" />  
<rect x="50" y="40" width="30" height="150" fill="`#cfe3ff`" />  
<path d="M20 40H170M20 70H170M20 100H170M20 130H170M20 160H170M20 190H170M20 40V190M50 40V190M80 40V190M110 40V190M140 40V190M170 40V190" stroke="#777" fill="none" />  
<rect x="20" y="40" width="90" height="90" fill="none" stroke="`#d9600a`" stroke-width="4" />  
<path d="M250 70H340M250 100H340M250 130H340M250 160H340M250 70V160M280 70V160M310 70V160M340 70V160" stroke="`#d9600a`" fill="none" />  
<rect x="450" y="70" width="30" height="30" fill="`#ffe0c2`" />  
<path d="M450 70H540M450 100H540M450 130H540M450 160H540M450 70V160M480 70V160M510 70V160M540 70V160" stroke="#777" fill="none" />  
<path d="M352 115H436" stroke="#333" stroke-width="2" />  
<path d="M436 109L446 115L436 121Z" fill="#333" />  
<g font-family="sans-serif" font-size="14" fill="#111" text-anchor="middle">  
<text x="35 65 95 125 155" y="60">01000</text>  
<text x="35 65 95 125 155" y="90">01000</text>  
<text x="35 65 95 125 155" y="120">01000</text>  
<text x="35 65 95 125 155" y="150">01000</text>  
<text x="35 65 95 125 155" y="180">01000</text>  
<text x="265" y="90">-1</text><text x="295" y="90">2</text><text x="325" y="90">-1</text>  
<text x="265" y="120">-1</text><text x="295" y="120">2</text><text x="325" y="120">-1</text>  
<text x="265" y="150">-1</text><text x="295" y="150">2</text><text x="325" y="150">-1</text>  
<text x="465" y="90">6</text><text x="495" y="90">?</text><text x="525" y="90">?</text>  
<text x="465" y="120">?</text><text x="495" y="120">?</text><text x="525" y="120">?</text>  
<text x="465" y="150">?</text><text x="495" y="150">?</text><text x="525" y="150">?</text>  
<text x="95" y="25">input, 5×5</text>  
<text x="295" y="55">kernel, 3×3</text>  
<text x="495" y="55">output, 3×3</text>  
<text x="394" y="105">multiply, add</text>  
<text x="300" y="218">(svg_diagram) The orange window produces only the orange output cell</text>  
</g>  
</svg>

#### Worked Example: all nine scores

**Step 1: read the top-left patch.** *Why:* this output looks only at a 3×3 neighbourhood, not at all 25 pixels. That is **local connectivity**.

**Step 2: multiply matching cells and add.** Each patch row is `[0, 1, 0]`, so each row gives $0(-1) + 1(2) + 0(-1) = 2$. Three rows give **6**. *Why:* this is a dot product, and it is large when bright pixels line up with positive weights.

**Step 3: move one column right and reuse the same weights.** The patch rows are now `[1, 0, 0]`, giving $-1$ each, so the score is **−3**. *Why:* we want the same test at every position. That is **weight sharing**.

**Step 4: move right again.** The patch is all zeros, so the score is **0**.

**Step 5: move down.** Every image row is identical, so the other two output rows repeat the first.

**Step 6: shift the bar one column right** and repeat.

|  | Output column 0 | Output column 1 | Output column 2 |
| --- | --- | --- | --- |
| Original bar (every row) | 6 | −3 | 0 |
| Shifted bar (every row) | −3 | 6 | −3 |

The values `6, −3` moved one column right. The old `0` fell off the right edge, and a new `−3` appeared on the left.

#### Faded Example: you finish it

> [!question] Complete the steps  
> This kernel scores "brighter below than above". The image is dark in rows 0–1 and bright (all ones) in rows 2–4.
>
> $$
> K=\begin{bmatrix}-1&-1&-1\\0&0&0\\1&1&1\end{bmatrix}
> $$
>
> **Given:** with the window's top row at 0, the score is (sum of the patch's bottom row) − (sum of its top row) $= 3 - 0 = 3$, at all three column positions.
>
> 1. Find output rows 1 and 2.
> 2. Shift the image down one row, filling the new top row with zeros. Predict the new output before computing all of it.

> [!check]- Answer & Why
>
> 1. Row 1 compares image row 3 with row 1: $3-0=3$. Row 2 compares row 4 with row 2: $3-3=0$, because there is no change in brightness inside that window. The output rows are `[3,3,3]`, `[3,3,3]`, `[0,0,0]`.
> 2. The new rows are `[0,0,0]`, `[3,3,3]`, `[3,3,3]`. The first two old rows move down by one. Only the new top row needs computing: image row 2 is now dark, so $0-0=0$.

#### Abstract: the rule

For our sizes, with row and column counting from 0:

$$
Y_{i,j}=\sum_{a=0}^{2}\sum_{b=0}^{2}K_{a,b}\,X_{i+a,\,j+b}+\text{bias}
$$

$(i,j)$ says where the window is, and $(a,b)$ says where you are inside it. $K$ and the bias carry no $(i,j)$, which is weight sharing written in symbols. The examples here use a bias of 0.

---

### First-Principles Mechanism & Misconceptions

#### Why the output follows the input

Let $X'$ be $X$ shifted right by one column, so $X'_{r,c}=X_{r,c-1}$. Then for any output column $j\ge 1$:

$$
Y'_{i,j}=\sum_{a,b}K_{a,b}X'_{i+a,\,j+b}=\sum_{a,b}K_{a,b}X_{i+a,\,j-1+b}=Y_{i,\,j-1}
$$

The new score at column $j$ is the old score at column $j-1$. This property is **translation equivariance**: shifting the input shifts the output correspondingly. The middle step works only because $K$ is the same at both positions.

```mermaid
flowchart TD
    L["Local connectivity: each score reads one small patch"] --> P["Far fewer connections"]
    S["Weight sharing: every position uses one kernel"] --> Q["Far fewer distinct weights"]
    S --> E["Translation equivariance: output shifts with input"]
    B["Borders: some windows do not exist"] -. "limits it" .-> E
    T["Stride above 1: some positions are skipped"] -. "limits it" .-> E
```

#### A linear layer with a pattern in it

Take one image row, `[0,1,0,0,0]`, and a 3-weight kernel `[-1,2,-1]`. Sliding it is the same as one matrix product (ch00.it07):

$$
\begin{bmatrix}-1&2&-1&0&0\\0&-1&2&-1&0\\0&0&-1&2&-1\end{bmatrix}\begin{bmatrix}0\\1\\0\\0\\0\end{bmatrix}=\begin{bmatrix}2\\-1\\0\end{bmatrix}
$$

The zeros are local connectivity. The repeated diagonals are weight sharing. So a convolution is a restricted linear layer, and it still needs a nonlinearity after it for the same reason as any other linear layer.

For the 5×5 to 3×3 case, not counting biases:

| Layer | Inputs each score reads | Own weights per score? | Total weights |
| --- | --- | --- | --- |
| Ordinary linear | 25 | yes | $9\times25=225$ |
| Local only | 9 | yes | $9\times9=81$ |
| Local and shared (convolution) | 9 | no | $9$ |

#### Boundary conditions: where exact equivariance breaks

**Borders.** We only place windows that fit fully inside the image. Move the bar to column 0 and the output rows become `[-3, 0, 0]`. The score of 6 is gone, because no window can be centred on column 0. Exact equivariance needs the pattern's responses to stay inside the output (or an endless or wrap-around grid).

**Stride** is how many cells the window jumps each time. So far it has been 1. Here is a stride of 2 on a 7-cell row with kernel `[-1,2,-1]`, so windows start at cells 0, 2, and 4:

| Input | Output | Relation to the first |
| --- | --- | --- |
| `[0,1,0,0,0,0,0]` | `[2, 0, 0]` | starting point |
| shifted by 1 | `[-1, -1, 0]` | not a shifted copy |
| shifted by 2 | `[0, 2, 0]` | shifted by 1 output cell |

With stride 2, only shifts that are multiples of 2 line up with the window positions.

#### Misconception 1: "CNNs are automatically invariant to shifts, rotations, and size"

A **CNN** (convolutional neural network) is a network built from layers like this one. **Invariant** means the output does not change at all.

> [!question] Predict  
> Rotate the vertical bar so it lies flat along row 1. What does the vertical-line kernel output? What if the bar stays vertical but becomes 3 columns wide (columns 1–3)?

> [!check]- Refute & Repair  
> **Rotated:** every score is **0**. Where the bar is inside the window, one kernel row `[-1,2,-1]` meets `[1,1,1]`, which sums to zero. The output is neither unchanged nor a rotated copy of the old one.
>
> **Wider:** each output row is `[3, 0, 3]`. The detector responds near the two sides and gives zero at the centre, which is a different pattern from the thin bar's.
>
> **Repair:** convolution gives *equivariance to shifts*, within the limits above. Shifting changes the output by moving it, so it is not invariance. Nothing in weight sharing handles rotation or size. Invariance needs something more, such as later steps that discard position or training examples that show the variations, and neither guarantees it fully.

#### Misconception 2: "Deep learning flips the kernel, as textbook convolution does"

Textbook (mathematical) convolution rotates the kernel by 180° before sliding it. PyTorch's "convolution" does not. Its proper name is **cross-correlation**. The vertical-line kernel looks identical after a 180° rotation, so it cannot reveal the difference.

> [!question] Predict  
> The image is all zeros except a 1 at its centre. The kernel holds `1 2 3 / 4 5 6 / 7 8 9`. Using the unflipped rule above, what is the output?

> [!check]- Refute & Repair  
> The output is `9 8 7 / 6 5 4 / 3 2 1`.
>
> The kernel appears rotated *because it was not flipped*. As the window moves right, the fixed bright pixel sits further left inside it, so it meets the kernel's weights in reverse order. Textbook convolution would return `1 2 3 / 4 5 6 / 7 8 9`.
>
> **Repair:** in PyTorch, `K[0,0]` multiplies the patch's top-left pixel. Training can learn either orientation, but hand-set weights or kernels copied from signal-processing code must account for the difference.

#### Run it

[Unverified] I traced these checks by hand and did not execute the code.

```python
import torch
import torch.nn.functional as F

def slide(X, K):                          # X: (5, 5), K: (3, 3)
    Y = torch.zeros(3, 3)                 # 3 window positions per side
    for i in range(3):                    # top row of the window
        for j in range(3):                # left column of the window
            patch = X[i:i+3, j:j+3]       # (3, 3)
            Y[i, j] = (patch * K).sum()   # the same K every time
    return Y

bar = torch.zeros(5, 5);   bar[:, 1] = 1
moved = torch.zeros(5, 5); moved[:, 2] = 1
K = torch.tensor([[-1., 2., -1.]] * 3)

Y, Y_moved = slide(bar, K), slide(moved, K)
assert Y[0].tolist() == [6, -3, 0]
assert Y_moved[0].tolist() == [-3, 6, -3]
assert torch.equal(Y_moved[:, 1:], Y[:, :-1])   # equivariant on the overlap
assert not torch.equal(Y_moved, Y)              # not invariant

dot = torch.zeros(5, 5); dot[2, 2] = 1
A = torch.arange(1., 10.).reshape(3, 3)
# F.conv2d requires 4 axes; [None, None] adds two of size 1 (next unit)
built_in = F.conv2d(dot[None, None], A[None, None])[0, 0]
assert torch.equal(built_in, slide(dot, A))       # PyTorch does not flip
assert torch.equal(built_in, A.flip(0, 1))        # so A appears rotated
print("all checks passed")
```

---

### Contrasting Cases

A sensor trace steps from 0 to 1. The kernel `[-1,0,1]` scores a rise. Compare it with a version that has a different kernel at each position (local connectivity **without** sharing): `[-1,0,1]`, `[0,1,0]`, `[1,0,0]`.

| Input | Shared kernel | Unshared kernels |
| --- | --- | --- |
| `[0,0,1,1,1]` | `[1, 1, 0]` | `[1, 1, 1]` |
| `[0,0,0,1,1]` (shifted right) | `[0, 1, 1]` | `[0, 0, 0]` |
| Did the output shift with the input? | **Yes** | **No** |

Locality alone does not give equivariance. Sharing does.

**Non-example: unordered table columns.** Four columns A, B, C, D hold unrelated measurements. A width-2 kernel `[1,-1]` subtracts each column from its left neighbour.

| Column order | Values | Output |
| --- | --- | --- |
| A, B, C, D | `[5,1,4,2]` | `[4, -3, 2]` |
| A, C, B, D (same record) | `[5,4,1,2]` | `[1, 3, -1]` |

Merely reordering the columns changed which quantities get compared. An ordinary linear layer can absorb a fixed reordering by reordering its weights to match. [Inference] Convolution is therefore usually a poor fit for such tables, because "next to" and "the same rule everywhere" have no meaning there.

| Data | Are neighbours meaningful? | Is one pattern useful in many places? | Convolution a sensible starting assumption? |
| --- | --- | --- | --- |
| Image pixels | yes | often | yes |
| Sensor readings over time | yes | often | yes |
| Unordered table columns | no | no | no |

---

### Exit Check (Unassisted Production)

Write each answer before opening its key. Do not scroll back.

> [!question] E1. Mechanism recall  
> Explain why weight sharing makes the output shift with the input. What fails if each position has its own kernel?

> [!check]- Answer & Why  
> After a shift, the patch that was at one position is now at the neighbouring position. With one kernel, the same patch meets the same weights and gives the same score, just at the new location. With separate kernels, the same patch meets different weights at its new location, so its score can be anything.

> [!question] E2. Novel transfer by hand  
> A 5×5 image is zero except a 1 at row 1, column 1. The kernel is below.
>
> $$
> K=\begin{bmatrix}1&0&0\\0&2&0\\0&0&3\end{bmatrix}
> $$
>
> (a) Compute the 3×3 output.  
> (b) Move the 1 to row 2, column 2. Which new entries can you copy from (a), and what is the whole new output?

> [!check]- Answer & Why  
> (a) `2 0 0 / 0 1 0 / 0 0 0`. At position (0,0), the pixel meets the kernel's centre weight, 2. At (1,1), it meets the top-left weight, 1.
>
> (b) The input moved down 1 and right 1, so the old top-left 2×2 block of scores moves to the new bottom-right 2×2 block. Row 0 and column 0 must be computed afresh. The result is `3 0 0 / 0 2 0 / 0 0 1`. The **3** could not be copied: no earlier window had the pixel in its bottom-right corner.

> [!question] E3. Discrimination: which operation ran?  
> A 5×5 image has a single 1 at its centre. The kernel's only non-zero weight is a 5 at its **top-middle**. A colleague's function returns a 5 at the **top-middle** of the output. Does it behave like PyTorch?

> [!check]- Answer & Why  
> **No.** Without flipping, a centre dot produces the kernel rotated by 180°, so PyTorch puts the 5 at the **bottom-middle**. An output matching the kernel's orientation means the function flipped it, as textbook convolution does.

> [!question] E4. Discrimination: equivariant, invariant, or neither?  
> (a) A bar moves right, and its scores move right with it.  
> (b) A final yes/no answer "line present" is the same before and after the bar moves.  
> (c) A bar is rotated, and all scores become zero.  
> (d) With stride 2, a one-cell shift turns `[2,0,0]` into `[-1,-1,0]`.

> [!check]- Answer & Why  
> (a) **Equivariant:** the output changes in step with the input.  
> (b) **Invariant** for this case: the output is unchanged. A convolution's output map alone does not provide this.  
> (c) **Neither:** the output did not stay the same or rotate with the input.  
> (d) **Neither** for this shift: the windows skip the position needed to line up. A two-cell shift would move the output by one cell.

> [!question] E5. Spiral link to matrices and linear layers  
> A kernel `[p, q]` slides with stride 1 over a 4-number input. Write the matrix. How many distinct weights does it have, and how many would an ordinary linear layer with the same input and output sizes have (no bias)? Would stacking two such layers with nothing between them add nonlinearity?

> [!check]- Answer & Why
>
> $$
> \begin{bmatrix}p&q&0&0\\0&p&q&0\\0&0&p&q\end{bmatrix}
> $$
>
> It has **2** distinct weights, compared with $3\times4=12$. Stacking adds **no** nonlinearity, because a matrix times a matrix is still one matrix. An activation function between them is what changes this.

> [!question] E6. Code from a blank cell  
> Write `slide1d(x, w)` for a 5-element `x` and a 3-element `w`. Add one assert that shows shift equivariance.

> [!check]- Answer & Why
>
> 
>
```python
import torch

def slide1d(x, w):               # x: (5,), w: (3,)
    y = torch.zeros(3)
    for i in range(3):
        y[i] = (x[i:i+3] * w).sum()
    return y

w  = torch.tensor([-1., 2., -1.])
x  = torch.tensor([0., 1., 0., 0., 0.])
x2 = torch.tensor([0., 0., 1., 0., 0.])   # x shifted right
assert torch.equal(slide1d(x2, w)[1:], slide1d(x, w)[:-1])
```
>
> The outputs are `[2,-1,0]` and `[-1,2,-1]`. The assert compares only the overlap, because the first new entry has no earlier counterpart. Comparing the whole outputs would test invariance, which is false here.

---

### Retention Anchors

**Primitives**

- **Local connectivity:** each score reads only a small patch.
- **Weight sharing:** every position uses the same kernel and bias.
- **Translation equivariance:** shift the input, and the output shifts correspondingly.

**Causal edges**

- Small patches → fewer connections.
- One reused kernel → fewer weights, and the same patch gets the same score anywhere.
- Missing border windows or a stride above 1 → exact equivariance can fail.
- Unordered columns → neighbourhoods are arbitrary → convolution's assumption does not fit.

**Refuted misconceptions**

- ~~CNNs are automatically invariant to shift, rotation, and size.~~ Convolution is shift-**equivariant** within limits.
- ~~PyTorch flips the kernel.~~ It computes cross-correlation, with no flip.
