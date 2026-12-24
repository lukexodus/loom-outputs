## Gradients of Matrix Operations

### Advance Organizer

**Goal.** Suppose $Y = XW + b$, and you already know how the loss $L$ changes with each entry of $Y$. You will work out how $L$ changes with each entry of $X$, $W$ and $b$, and code it yourself.

**When this applies.** Use it during a backward pass, when you reach a matrix product or an added bias and the upstream gradient is a whole matrix.

**Quick refreshers**

- **Reverse-mode accumulation (ch02.it02):** walk the graph backward from the loss, multiply the upstream gradient by the local derivative, and add the results over all paths.
- **Matrix product (ch01.it03):** $(AB)_{ij}=\sum_k A_{ik}B_{kj}$, where $A_{ik}$ means "row $i$, column $k$ of $A$".
- **Broadcasting and reductions (ch01.it02):** broadcasting reuses a small tensor across a larger shape, and `sum(dim=k)` collapses axis `k`.

**Notation.** $L$ is a single number (a *scalar*). $G = \partial L/\partial Y$ is the upstream gradient. In code, `dW` means $\partial L/\partial W$, and likewise for `dX` and `db`. Each row of $X$ is one example.

> [!question] Entry Prediction
>
> $$
> X=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad G=\begin{bmatrix}1&-1\\2&1\end{bmatrix}
> $$
>
> $W$ is also $2\times2$. All of `X @ G`, `X.T @ G`, `G.T @ X` and `G @ X.T` produce a $2\times2$ result.
>
> 1. Which one is `dW`? Or are they all acceptable because the shape is right?
> 2. If $b$ has 2 entries and $G$ has 4, how do 4 numbers become 2?

> [!check]- Answer & Why
>
> 1. Only `X.T @ G`. A correct shape shows only that the numbers fit in the box, not that they are the right numbers. The derivation below follows each entry of $W$ to the outputs it affects.
> 2. Each entry of $b$ is reused in every row, so it affects $L$ along several paths. Add those paths: sum $G$ down the rows.

---

### Conceptual Why + Worked Example

#### Step 0: Set up the numbers

$$
X=\begin{bmatrix}1&2\\3&4\end{bmatrix},\ W=\begin{bmatrix}2&0\\1&3\end{bmatrix},\ b=\begin{bmatrix}10&20\end{bmatrix},\ G=\begin{bmatrix}1&-1\\2&1\end{bmatrix}
$$

$$
Y = XW+b=\begin{bmatrix}14&26\\20&32\end{bmatrix}
$$

We need a scalar loss whose gradient with respect to $Y$ is exactly $G$. The simplest choice multiplies matching entries and adds them all:

$$
L=\sum_{i,j}G_{ij}Y_{ij} = 14-26+40+32 = 60
$$

Here $G$ is held fixed, so raising $Y_{ij}$ by a tiny amount $h$ raises $L$ by $G_{ij}h$.

#### Step 1: Decide the shape of each answer

**A gradient takes its variable's shape.** $L$ is one number, so every entry of $W$ gets exactly one number: "how fast does $L$ change if I nudge this entry?" Arrange those numbers like $W$ itself. So `dW` has the shape of `W`, `dX` of `X`, and `db` of `b`.

*Why this helps:* a gradient-descent update `W - lr * dW` then lines up entry by entry.

#### Step 2: Derive `dW` one element at a time

Write out all four outputs:

| Output | Formula |
| --- | --- |
| $Y_{11}$ | $X_{11}W_{11}+X_{12}W_{21}+b_1$ |
| $Y_{12}$ | $X_{11}W_{12}+X_{12}W_{22}+b_2$ |
| $Y_{21}$ | $X_{21}W_{11}+X_{22}W_{21}+b_1$ |
| $Y_{22}$ | $X_{21}W_{12}+X_{22}W_{22}+b_2$ |

$W_{11}$ appears in $Y_{11}$ (multiplied by $X_{11}$) and in $Y_{21}$ (multiplied by $X_{21}$). That is two paths, so add them:

$$
\frac{\partial L}{\partial W_{11}} = X_{11}G_{11}+X_{21}G_{21} = (1)(1)+(3)(2)=7
$$

Do the same for the other three:

| Entry | Paths added | Value |
| --- | --- | --- |
| $W_{12}$ | $X_{11}G_{12}+X_{21}G_{22}$ | $-1+3=2$ |
| $W_{21}$ | $X_{12}G_{11}+X_{22}G_{21}$ | $2+8=10$ |
| $W_{22}$ | $X_{12}G_{12}+X_{22}G_{22}$ | $-2+4=2$ |

In each sum, the row index of $X$ and $G$ runs together. A matrix product sums over the *inner* index, so $X$ must be transposed to move that row index inside:

$$
\frac{\partial L}{\partial W_{kj}}=\sum_i X_{ik}G_{ij}\quad\Longrightarrow\quad \boxed{\frac{\partial L}{\partial W}=X^{T}G}=\begin{bmatrix}7&2\\10&2\end{bmatrix}
$$

#### Step 3: Derive `dX` the same way

$X_{11}$ appears in $Y_{11}$ (multiplied by $W_{11}$) and in $Y_{12}$ (multiplied by $W_{12}$):

$$
\frac{\partial L}{\partial X_{11}}=G_{11}W_{11}+G_{12}W_{12}=(1)(2)+(-1)(0)=2
$$

This time the **column** index of $G$ and $W$ runs together:

$$
\frac{\partial L}{\partial X_{ik}}=\sum_j G_{ij}W_{kj}\quad\Longrightarrow\quad \boxed{\frac{\partial L}{\partial X}=GW^{T}}=\begin{bmatrix}2&-2\\4&5\end{bmatrix}
$$

#### Step 4: Derive `db` by summing out the broadcast axis

$b$ has shape `(2,)`, but $XW$ has shape `(2, 2)`. Broadcasting reuses $b$ in both rows. So $b_1$ affects $Y_{11}$ and $Y_{21}$, each with local derivative 1:

$$
\frac{\partial L}{\partial b_1}=G_{11}+G_{21}=3,\qquad \frac{\partial L}{\partial b_2}=G_{12}+G_{22}=0
$$

**Summing out broadcast axes:** if the forward pass copied a value along an axis, the backward pass adds the gradient along that axis. Here that is `db = G.sum(dim=0)`.

#### The whole picture

Solid arrows are the forward pass. Dotted arrows carry gradients backward.

```mermaid
flowchart LR
    X["X (N×D)"] --> MM(("@"))
    W["W (D×M)"] --> MM
    MM --> P["P = XW (N×M)"]
    P --> AD(("+"))
    B["b (M)"] -->|"reused in all N rows"| AD
    AD --> Y["Y (N×M)"]
    Y --> L["L (one number)"]
    L -. "G = dL/dY" .-> Y
    Y -. "G, unchanged" .-> P
    Y -. "G summed over rows" .-> B
    P -. "G Wᵀ" .-> X
    P -. "Xᵀ G" .-> W
```

#### Step 5: See the table that backward never builds

The **Jacobian** is the table of every partial derivative of every output with respect to every input: one row per output, one column per input. For $Y$ with respect to $W$ here, it is $4\times4$. The last column below lists $G$, flattened row by row into a list $g$.

| output ↓ / input → | $W_{11}$ | $W_{12}$ | $W_{21}$ | $W_{22}$ | entry of $g$ |
| --- | --- | --- | --- | --- | --- |
| $Y_{11}$ | 1 | 0 | 2 | 0 | 1 |
| $Y_{12}$ | 0 | 1 | 0 | 2 | −1 |
| $Y_{21}$ | 3 | 0 | 4 | 0 | 2 |
| $Y_{22}$ | 0 | 3 | 0 | 4 | 1 |

A **vector-Jacobian product** (VJP) is $g$ times this table: take the dot product of $g$ with each column. The four results are $7, 2, 10, 2$. Reshaped to $2\times2$, that is exactly $X^TG$.

**Misconception: "Backward builds the full Jacobian matrix."** It computes the *result* of the VJP directly, using a short formula. Consider 64 examples with $D=M=512$, stored as `float32` (4 bytes per number):

| Object | Number of entries | Memory |
| --- | --- | --- |
| Jacobian of $Y$ with respect to $W$ | $(64\cdot512)\times(512\cdot512)=2^{33}$ | **32 GiB** |
| `dW = X.T @ G` | $512\times512=2^{18}$ | **1 MiB** |

(1 GiB is $2^{30}$ bytes and 1 MiB is $2^{20}$ bytes.) Most of that Jacobian would be zeros, because column $j$ of $Y$ never uses any column of $W$ except column $j$.

#### Step 6: Check the formulas in code

The check below nudges one entry at a time and measures the change in $L$, which is a finite-difference estimate.

```python
import torch

f64 = torch.float64   # extra precision keeps rounding noise small
X = torch.tensor([[1., 2.], [3., 4.]], dtype=f64)
W = torch.tensor([[2., 0.], [1., 3.]], dtype=f64)
b = torch.tensor([10., 20.], dtype=f64)
G = torch.tensor([[1., -1.], [2., 1.]], dtype=f64)

def loss(X, W, b):
    Y = X @ W + b              # b is broadcast down the rows
    return (G * Y).sum()       # so dL/dY is exactly G

def nudge_grad(P, h=1e-6):
    """Estimate dL/dP one entry at a time, using the current X, W, b."""
    base = loss(X, W, b)
    est = torch.zeros_like(P)          # same shape as P
    flat = P.view(-1)                  # a view: writing to it changes P
    for i in range(P.numel()):         # numel = number of entries
        old = flat[i].item()           # save as a plain Python number
        flat[i] = old + h
        est.view(-1)[i] = (loss(X, W, b) - base) / h
        flat[i] = old                  # restore
    return est

dW = X.T @ G
dX = G @ W.T
db = G.sum(dim=0)

for name, formula, P in [("dW", dW, W), ("dX", dX, X), ("db", db, b)]:
    assert formula.shape == P.shape, name
    assert (nudge_grad(P) - formula).abs().max() < 1e-4, name

# Right shape, wrong numbers:
for wrong in [X @ G, G.T @ X, G @ X.T]:
    assert wrong.shape == W.shape
    assert (wrong - dW).abs().max() > 1
print("all checks passed")
```

**Misconception: "Any transpose order that fits the shapes gives the right gradient."** The last loop disproves it. `G.T @ X` is sneaky: it is the transpose of the right answer, so its diagonal matches and only the off-diagonal entries reveal the error.

#### Step 7: Put the rules inside graph nodes

Each operation saves a closure that sends `out.grad` back to its inputs. Run this after the code above.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.grad = torch.zeros_like(data)
        self.backward_step = None

def matmul(A, B):
    out = Node(A.data @ B.data)
    def backward_step():
        A.grad += out.grad @ B.data.T      # += adds over paths
        B.grad += A.data.T @ out.grad
    out.backward_step = backward_step
    return out

def add_bias(P, c):                        # P: (N, M), c: (M,)
    out = Node(P.data + c.data)
    def backward_step():
        P.grad += out.grad
        c.grad += out.grad.sum(dim=0)      # undo the broadcast
    out.backward_step = backward_step
    return out

Xn, Wn, bn = Node(X), Node(W), Node(b)
P = matmul(Xn, Wn)
Y = add_bias(P, bn)
Y.grad = G.clone()       # clone = independent copy; start from G
Y.backward_step()        # last operation goes first
P.backward_step()

assert torch.equal(Wn.grad, dW)
assert torch.equal(Xn.grad, dX)
assert torch.equal(bn.grad, db)
```

---

### Faded Example

Now $b$ has shape `(1, 2)` and there are three examples:

$$
X=\begin{bmatrix}1&0\\2&1\\0&3\end{bmatrix},\ W=\begin{bmatrix}1&2\\0&1\end{bmatrix},\ b=\begin{bmatrix}5&-5\end{bmatrix},\ G=\begin{bmatrix}1&0\\0&2\\-1&1\end{bmatrix}
$$

> [!question] Fill in the missing steps  
> **Step A (done):** the shapes are `dW (2, 2)`, `dX (3, 2)`, `db (1, 2)`.
>
> **Step B (done):** $\partial L/\partial W_{11}=\sum_i X_{i1}G_{i1} = (1)(1)+(2)(0)+(0)(-1)=1$.
>
> **Step C:** compute all of `dW` by hand.
>
> **Step D:** compute `dX` by hand.
>
> **Step E:** compute `db`, keeping its shape.
>
> **Step F:** replace the blanks and run this after the Step 6 code.
>
> 
>
```python
X = torch.tensor([[1., 0.], [2., 1.], [0., 3.]], dtype=f64)
W = torch.tensor([[1., 2.], [0., 1.]], dtype=f64)
b = torch.tensor([[5., -5.]], dtype=f64)
G = torch.tensor([[1., 0.], [0., 2.], [-1., 1.]], dtype=f64)

dW = ______
dX = ______
db = ______

for formula, P in [(dW, W), (dX, X), (db, b)]:
    assert formula.shape == P.shape
    assert (nudge_grad(P) - formula).abs().max() < 1e-4
```

> [!check]- Answer & Why
>
> $$
> \text{dW}=X^TG=\begin{bmatrix}1&4\\-3&5\end{bmatrix},\quad \text{dX}=GW^T=\begin{bmatrix}1&0\\4&2\\1&1\end{bmatrix},\quad \text{db}=\begin{bmatrix}0&3\end{bmatrix}
> $$
>
> 
>
```python
dW = X.T @ G
dX = G @ W.T
db = G.sum(dim=0, keepdim=True)
```
>
> - **`dW`:** each entry of $W$ is used by every example, so its paths are summed over rows. The matrix product does that sum for you.
> - **`dX`:** each entry of $X$ feeds every output column in its own row, so its paths are summed over columns.
> - **`db`:** $b$ was stretched from 1 row to 3. Sum those rows and use `keepdim=True`, so the result stays `(1, 2)`. Without it you get `(2,)`, and the shape assert fails.

---

### Boundary Conditions & Failure Modes

The formulas assume **this operand order** and a **scalar loss**. For any 2-D product $C=AB$ with $G=\partial L/\partial C$:

$$
\frac{\partial L}{\partial A}=GB^T,\qquad \frac{\partial L}{\partial B}=A^TG
$$

The *other* operand is transposed and stays on its original side.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Order is $Y=WX$ | Copying `X.T @ G` for `dW` is wrong | Match the pattern $C=AB$: here `dW = G @ X.T` |
| Output is not a scalar and no upstream $G$ is given | "The gradient of $Y$" is not one matrix shaped like $W$ | Define the scalar loss, or state which $G$ you are propagating |
| Elementwise `A * B` | The matrix formulas do not apply | `dA = G * B` (then sum out any broadcast axes) |
| Same tensor used twice, as in `A @ A` | Keeping only one term loses a path | Add both: `G @ A.T + A.T @ G` |
| $X$ or $W$ changed in place before backward | The closure reads the new values, giving wrong gradients | Do not overwrite saved inputs until backward is done |
| Sizes happen to be equal | Shape errors no longer catch wrong formulas | Test with distinct sizes, such as $N=5$, $D=3$, $M=2$ |

---

### Exit Check (Unassisted Problem & Transfer)

Close the notes above before you start.

> [!question] 1. Unassisted problem  
> $Y=XW+b$, with
>
> $$
> X=\begin{bmatrix}1&2&0\\0&-1&1\end{bmatrix},\ W=\begin{bmatrix}1&0\\2&1\\0&3\end{bmatrix},\ b=\begin{bmatrix}4&4\end{bmatrix},\ G=\begin{bmatrix}2&1\\1&-1\end{bmatrix}
> $$
>
> (a) Compute `dW`, `dX` and `db`.  
> (b) Derive $\partial L/\partial W_{31}$ by listing its paths.  
> (c) How many entries would the Jacobian of $Y$ with respect to $X$ have?

> [!check]- Answer & Why  
> (a)
>
> $$
> \text{dW}=X^TG=\begin{bmatrix}2&1\\3&3\\1&-1\end{bmatrix},\quad \text{dX}=GW^T=\begin{bmatrix}2&5&3\\1&1&-3\end{bmatrix},\quad \text{db}=\begin{bmatrix}3&0\end{bmatrix}
> $$
>
> Each has the shape of its variable, and `db` sums the two rows of $G$ because $b$ was reused in both.
>
> (b) $W_{31}$ affects $Y_{11}$ through $X_{13}=0$ and $Y_{21}$ through $X_{23}=1$. So the gradient is $(0)(2)+(1)(1)=1$, which matches row 3, column 1 of `dW`.
>
> (c) There are 4 outputs and 6 inputs, so $4\times6=24$ entries. Backward returns only the 6 numbers in `dX`.

> [!question] 2. Transfer: a batch of matrices sharing one `W`  
> `X` has shape `(4, 5, 3)`, `W` has `(3, 2)`, `b` has `(2,)`, and `Y = X @ W + b`. You are given `G` with shape `(4, 5, 2)`. Write one line each for `dX`, `dW` and `db`, and justify every sum.

> [!check]- Answer & Why
>
> 
>
```python
dX = G @ W.T                               # (4, 5, 3)
dW = (X.transpose(1, 2) @ G).sum(dim=0)    # (3, 2)
db = G.sum(dim=(0, 1))                     # (2,)
```
>
> - **`dX`:** each of the 4 matrices in `X` is separate, so nothing is summed across the batch.
> - **`dW`:** one `W` is broadcast to all 4 matrices. Each gives its own $X^TG$ of shape `(3, 2)`, and those 4 paths add. An equivalent line is `torch.einsum('bnd,bnm->dm', X, G)`.
> - **`db`:** `b` was reused across both the batch axis and the row axis, so sum both.
> - **Trap:** transpose only the last two axes of `X`. `X.T` would reverse all three.

> [!question] 3. Debug it  
> A teammate writes `dW = G.T @ X`. It runs without error when $D=M$. Why is it wrong, and what two tests would expose it?

> [!check]- Answer & Why  
> `G.T @ X` equals $(X^TG)^T$, so entry $(k,j)$ holds the gradient belonging to $W_{jk}$. It has shape $M\times D$, which only looks correct when $D=M$.
>
> - Choose $D\ne M$, so that the shape assert fails.
> - Compare against a nudge estimate on an **off-diagonal** entry, or on all entries. Diagonal entries match by coincidence of the transpose.

---

### Retention Anchors

**Decision triggers**

- See `Y = X @ W`: the upstream gradient goes to `W` as `X.T @ G` and to `X` as `G @ W.T`.
- See a value reused by broadcasting: sum the gradient over the reused axes.
- Unsure about a formula: write one element, list every output it touches, and add the paths.

**Invariants**

- With a scalar loss, `grad.shape` equals `variable.shape`.
- Backward computes a vector-Jacobian product without building the Jacobian.

**Common error traps**

- Treating a matching shape as proof of correctness.
- Forgetting `keepdim=True` when the broadcast axis had size 1 in the original tensor.
- Reusing these formulas after swapping the operand order.

**Next:** PyTorch Autograd will compute these gradients automatically, and you now know what numbers to expect from it.
