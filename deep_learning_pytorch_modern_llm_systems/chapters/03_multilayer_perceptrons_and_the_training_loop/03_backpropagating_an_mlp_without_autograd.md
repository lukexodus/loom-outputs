## Backpropagating an MLP Without Autograd

### Advance Organizer

**Goal.** Write the forward and backward computations for this network using only raw tensors, and get the same gradients as autograd:

**linear → ReLU → linear → cross-entropy**

An **MLP** (multilayer perceptron) is a stack of linear layers with activation functions between them. The **forward pass** computes the loss from the inputs. The **backward pass** starts at the loss and computes the gradient for every parameter.

**Refreshers**

- **Matrix gradients:** for $Z = AW + b$, if you already know $\partial L/\partial Z$, you can get the gradients for $A$, $W$ and $b$ without building a Jacobian.
- **Linear layers and nonlinearity:** a linear (affine) layer computes $AW + b$, and ReLU replaces each entry $z$ with $\max(0, z)$.
- **Softmax and cross-entropy:** softmax turns a row of logits into probabilities $p$, and cross-entropy is $-\log$ of the probability given to the correct class.

**Notation.** `dZ` means $\partial L/\partial Z$, and it always has the same shape as `Z`. A **batch** is $N$ examples stacked as rows.

| Name | Meaning | Shape |
| --- | --- | --- |
| `X` | inputs | (N, D) |
| `W1`, `b1` | first layer | (D, M), (M,) |
| `Z1`, `H` | before and after ReLU | (N, M) |
| `W2`, `b2` | second layer | (M, C), (C,) |
| `Z2` | logits | (N, C) |

Here $D$ is the number of input features, $M$ the hidden width and $C$ the number of classes.

**When this applies.** You can use this procedure for any straight chain of layers. The shortcut for the top layer, derived below, is specific to softmax paired with cross-entropy.

> [!question] Entry Prediction  
> The first layer computes `Z1 = X @ W1 + b1`.
>
> 1. If you know `X`, `W1`, `b1` and `Z1`, can you compute `dW1`?
> 2. With $N = 2$, you change the loss from the *mean* over examples to the *sum*. What happens to `dW1`?

> [!check]- Answer & Why
>
> 1. **No.** These values tell you how `W1` affects `Z1`, but not how `Z1` affects the loss. That second part, `dZ1`, depends on the ReLU, on `W2`, on the logits and on the labels.
> 2. **It doubles.** The sum is $N$ times the mean, so every gradient is $N$ times larger.

### Conceptual Why + Worked Example

#### Step 1: Nudge one logit and watch the loss

Take one example with three classes. Let $k = \ln 2 \approx 0.693147$ and the logits be $[k, k, 0]$.

Exponentiating gives $[2, 2, 1]$, so $p = [0.4, 0.4, 0.2]$. The correct class is 0, so $L = -\ln 0.4 \approx 0.9163$.

Write the correct answer as a **one-hot** row $y = [1, 0, 0]$: a 1 at the correct class and 0 elsewhere. Now add 0.001 to one logit at a time.

| Logit nudged | Change in loss | Change ÷ 0.001 | $p - y$ |
| --- | --- | --- | --- |
| $z_0$ (correct) | −0.000600 | −0.600 | −0.6 |
| $z_1$ | +0.000400 | +0.400 | 0.4 |
| $z_2$ | +0.000200 | +0.200 | 0.2 |

The measured slopes match $p - y$. Raising the correct logit lowers the loss, and raising a wrong logit raises it.

#### Step 2: Why the slope is $p - y$

Let $t$ be the correct class. Since log turns a quotient into a difference:

$$
L = -\log\frac{e^{z_t}}{\sum_j e^{z_j}} = -z_t + \log\sum_j e^{z_j}
$$

Differentiate with respect to any logit $z_c$:

- The first term, $-z_t$, contributes $-1$ if $c = t$, and 0 otherwise. That is $-y_c$.
- The second term contributes $e^{z_c} / \sum_j e^{z_j}$ by the chain rule. That is $p_c$.

$$
\frac{\partial L}{\partial z_c} = p_c - y_c
$$

This is the **softmax-cross-entropy gradient**. You never need to build the softmax Jacobian.

#### Step 3: Divide by $N$ once

With a batch, the loss is usually the mean of the per-example losses:

$$
L = \frac{1}{N}\sum_{n} L_n
$$

Row $n$ of the logits affects only $L_n$, so:

$$
\texttt{dZ2} = \frac{P - Y}{N}
$$

This is **mean-reduction scaling**. Every lower gradient is computed from `dZ2`, so the $1/N$ carries down automatically. Dividing again lower in the network makes those gradients $N$ times too small.

> **Misconception: "Sum and mean losses give identical gradients."**  
> They point in the same direction, but the sum gradient is $N$ times larger. In the update $W \leftarrow W - \eta\,\texttt{dW}$, switching to sum without changing the learning rate $\eta$ has the same effect as multiplying $\eta$ by $N$.

#### Step 4: Go backward, one layer at a time

A **layer-by-layer backward pass** visits the operations in reverse order. Each one receives the gradient for its output (the upstream gradient) and returns gradients for its inputs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img">  
<title>Forward and backward flow through a two-layer MLP (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="290" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="12" y="20" text-anchor="start" fill="`#1f4e99`">Forward: compute and save (svg_diagram)</text>  
<g fill="`#eef3fb`" stroke="`#1f4e99`">  
<rect x="20" y="55" width="70" height="36" rx="5" />  
<rect x="170" y="55" width="70" height="36" rx="5" />  
<rect x="320" y="55" width="70" height="36" rx="5" />  
<rect x="470" y="55" width="70" height="36" rx="5" />  
<rect x="630" y="55" width="70" height="36" rx="5" />  
</g>  
<g fill="`#111111`">  
<text x="55" y="78">X</text><text x="205" y="78">Z1</text><text x="355" y="78">H</text><text x="505" y="78">Z2</text><text x="665" y="78">L</text>  
</g>  
<g stroke="`#1f4e99`" stroke-width="1.5" marker-end="url(#f)">  
<line x1="90" y1="73" x2="168" y2="73" /><line x1="240" y1="73" x2="318" y2="73" /><line x1="390" y1="73" x2="468" y2="73" /><line x1="540" y1="73" x2="628" y2="73" />  
</g>  
<g fill="`#1f4e99`" font-size="11">  
<text x="130" y="48">@ W1 + b1</text><text x="280" y="48">ReLU</text><text x="430" y="48">@ W2 + b2</text><text x="585" y="48">cross-entropy</text>  
</g>  
<text x="12" y="128" text-anchor="start" fill="`#b23b00`">Backward: reverse order</text>  
<g fill="`#fdf0ea`" stroke="`#b23b00`">  
<rect x="170" y="140" width="70" height="36" rx="5" />  
<rect x="320" y="140" width="70" height="36" rx="5" />  
<rect x="470" y="140" width="70" height="36" rx="5" />  
<rect x="160" y="235" width="90" height="36" rx="5" />  
<rect x="460" y="235" width="90" height="36" rx="5" />  
</g>  
<g fill="`#111111`">  
<text x="205" y="163">dZ1</text><text x="355" y="163">dH</text><text x="505" y="163">dZ2</text><text x="205" y="258">dW1, db1</text><text x="505" y="258">dW2, db2</text>  
</g>  
<g stroke="`#b23b00`" stroke-width="1.5" stroke-dasharray="5 3" marker-end="url(#g)" fill="none">  
<path d="M665,91 L665,158 L542,158" /><line x1="470" y1="158" x2="392" y2="158" /><line x1="320" y1="158" x2="242" y2="158" /><line x1="505" y1="176" x2="505" y2="233" /><line x1="205" y1="176" x2="205" y2="233" />  
</g>  
<g fill="`#b23b00`" font-size="11">  
<text x="602" y="175">(P − Y) / N</text><text x="431" y="193">dZ2 @ W2ᵀ</text><text x="281" y="193">× (Z1 &gt; 0)</text><text x="560" y="210">uses saved H</text><text x="260" y="210">uses saved X</text>  
</g>  
</g>  
</svg>

| Order | Operation reversed | Rule | Why |
| --- | --- | --- | --- |
| 1 | cross-entropy | `dZ2 = (P - Y) / N` | Steps 2 and 3 |
| 2 | `Z2 = H @ W2 + b2` | `dW2 = H.T @ dZ2` | each weight is scaled by an entry of `H` |
| 2 |  | `db2 = dZ2.sum(0)` | `b2` was broadcast to all rows, so sum them |
| 2 |  | `dH = dZ2 @ W2.T` | `H` reaches the logits through `W2` |
| 3 | `H = relu(Z1)` | `dZ1 = dH * (Z1 > 0)` | slope is 1 if active, 0 if negative |
| 4 | `Z1 = X @ W1 + b1` | `dW1 = X.T @ dZ1`, `db1 = dZ1.sum(0)` | same rules as step 2 |

The `*` in row 3 is **elementwise**: it multiplies matching entries. Each row of the table is a vector-Jacobian product written in compact form.

#### Step 5: A full trace with numbers

Use $N=2$, $D=2$, $M=2$, $C=3$, with zero biases and $k=\ln 2$.

$$
X=\begin{bmatrix}1&2\\2&-1\end{bmatrix},\quad W_1=\begin{bmatrix}1&-1\\0&1\end{bmatrix},\quad W_2=\begin{bmatrix}k&0&0\\0&k&0\end{bmatrix},\quad t=[0,2]
$$

**Forward**

| Quantity | Row 0 | Row 1 |
| --- | --- | --- |
| `Z1` | [1, 1] | [2, −3] |
| `H` | [1, 1] | [2, **0**] |
| `Z2` | [k, k, 0] | [2k, 0, 0] |
| `P` | [0.4, 0.4, 0.2] | [2/3, 1/6, 1/6] |
| correct-class probability | 0.4 | 1/6 |

$L = \tfrac12(-\ln 0.4 - \ln\tfrac16) \approx 1.3540$

**Backward**

**① Top gradient.** Subtract 1 at each correct class, then divide by 2.

$$
P-Y=\begin{bmatrix}-0.6&0.4&0.2\\2/3&1/6&-5/6\end{bmatrix}\Rightarrow \texttt{dZ2}=\begin{bmatrix}-0.3&0.2&0.1\\1/3&1/12&-5/12\end{bmatrix}
$$

**② Second layer.** `W2` connects `H` to the logits, so pair `H` with `dZ2`.

$$
\texttt{dW2}=H^\top\texttt{dZ2}=\begin{bmatrix}1&2\\1&0\end{bmatrix}\texttt{dZ2}=\begin{bmatrix}11/30&11/30&-11/15\\-0.3&0.2&0.1\end{bmatrix}
$$

`db2 = [1/30, 17/60, −19/60]`, the sum of the two rows of `dZ2`.

**③ Pass the signal to `H`.** Do this with the same `W2` used in the forward pass.

$$
\texttt{dH}=\texttt{dZ2}\,W_2^\top=\begin{bmatrix}-0.3k&0.2k\\k/3&k/12\end{bmatrix}
$$

**④ ReLU.** `Z1[1,1] = -3` was clipped to 0. Changing it slightly leaves the output at 0, so its gradient is blocked.

$$
\texttt{dZ1}=\begin{bmatrix}-0.3k&0.2k\\k/3&\mathbf{0}\end{bmatrix}
$$

**⑤ First layer**

$$
\texttt{dW1}=X^\top\texttt{dZ1}=\begin{bmatrix}11k/30&k/5\\-14k/15&2k/5\end{bmatrix}\approx\begin{bmatrix}0.254&0.139\\-0.647&0.277\end{bmatrix}
$$

`db1 = [k/30, k/5]` ≈ [0.023, 0.139].

**Sanity check.** Each row of `P` and of `Y` sums to 1, so each row of `dZ2` sums to 0. It follows that `db2` and each row of `dW2` also sum to 0.

#### Step 6: Code it and compare with autograd

`torch.arange(N)` makes `[0, ..., N-1]`. Indexing with `[rows, t]` picks one entry per row: the correct class.

```python
import torch

def forward(X, t, W1, b1, W2, b2):
    Z1 = X @ W1 + b1
    H = torch.relu(Z1)
    Z2 = H @ W2 + b2
    # log-softmax, computed stably
    logp = Z2 - torch.logsumexp(Z2, dim=1, keepdim=True)
    rows = torch.arange(X.shape[0])
    loss = -logp[rows, t].mean()
    return loss, (X, Z1, H, logp)

def backward(t, W2, saved):
    X, Z1, H, logp = saved
    N = X.shape[0]
    rows = torch.arange(N)

    dZ2 = logp.exp()          # P (a new tensor)
    dZ2[rows, t] -= 1         # P - Y
    dZ2 /= N                  # mean reduction: only here

    dW2 = H.T @ dZ2
    db2 = dZ2.sum(dim=0)
    dH = dZ2 @ W2.T

    dZ1 = dH * (Z1 > 0)

    dW1 = X.T @ dZ1
    db1 = dZ1.sum(dim=0)
    return dW1, db1, dW2, db2

torch.manual_seed(0)
N, D, M, C = 5, 4, 6, 3
X = torch.randn(N, D, dtype=torch.float64)
t = torch.randint(0, C, (N,))
params = [torch.randn(s, dtype=torch.float64, requires_grad=True)
          for s in [(D, M), (M,), (M, C), (C,)]]
W1, b1, W2, b2 = params

loss, saved = forward(X, t, *params)
loss.backward()                      # autograd's answer
with torch.no_grad():
    manual = backward(t, W2, saved)  # your answer

for name, p, g in zip(["W1", "b1", "W2", "b2"], params, manual):
    assert g.shape == p.shape, name
    assert torch.allclose(g, p.grad, rtol=1e-6, atol=1e-9), name
print("all four gradients match autograd")
```

[Verified] On PyTorch 2.5.1 (CPU), all assertions pass. For an independent check that does not rely on autograd, compare a few entries with central differences of `forward`.

#### Step 7: The first layer depends on everything above it

> **Misconception: "A layer's gradient needs no signal from the layer above."**

In the trace, change only the second label from class 2 to class 0. `X`, `W1`, `Z1` and `H` stay the same, but:

|  | `dW1` |
| --- | --- |
| labels `[0, 2]` | [[0.254, 0.139], [−0.647, 0.277]] |
| labels `[0, 0]` | [[−0.439, 0.139], [−0.300, 0.277]] |

The new label changes `dZ2`, which changes `dH`, then `dZ1`, then `dW1`. A layer supplies its **local derivative**, and the layers above supply **how much its output matters**. You need both.

### Faded Example

> [!question] Fill in steps ① to ⑤  
> Biases are zero, $k = \ln 2$, the loss is the mean, and `t = [1, 2]`.
>
> $$
> X=\begin{bmatrix}3&1\\1&2\end{bmatrix},\quad W_1=\begin{bmatrix}1&0\\-2&1\end{bmatrix},\quad W_2=\begin{bmatrix}k&0&0\\0&0&k\end{bmatrix}
> $$
>
> The forward pass is done for you:
>
|  | Row 0 | Row 1 |
| --- | --- | --- |
| `Z1` | [1, 1] | [−3, 2] |
| `H` | [1, 1] | [0, 2] |
| `Z2` | [k, 0, k] | [0, 0, 2k] |
| `P` | [0.4, 0.2, 0.4] | [1/6, 1/6, 2/3] |
>
> 1. `dZ2 = ____`
> 2. `dW2 = ____`, `db2 = ____`
> 3. `dH = ____`
> 4. `dZ1 = ____`
> 5. `dW1 = ____`, `db1 = ____`

> [!check]- Answer & Why  
> **①** Subtract 1 at column 1 of row 0 and column 2 of row 1, then divide by 2.  
> `dZ2 = [[0.2, −0.4, 0.2], [1/12, 1/12, −1/6]]`
>
> **②** `dW2 = H.T @ dZ2 = [[0.2, −0.4, 0.2], [11/30, −7/30, −2/15]]`  
> `db2 = [17/60, −19/60, 1/30]`, summed over examples because the bias is shared.
>
> **③** `dH = dZ2 @ W2.T = [[0.2k, 0.2k], [k/12, −k/6]]`. The middle class has zero weights in `W2`, so it sends nothing back to `H`. It still affects `p` through the softmax.
>
> **④** `Z1[1,0] = -3` is inactive, so `dZ1 = [[0.2k, 0.2k], [0, −k/6]]`.
>
> **⑤** `dW1 = X.T @ dZ1 = [[0.6k, 13k/30], [0.2k, −2k/15]]`  
> `db1 = dZ1.sum(0) = [0.2k, k/30]`

### Boundary Conditions & Failure Modes

#### The $p-y$ shortcut needs softmax and cross-entropy together

Keep the logits $[k,k,0]$ and target $[1,0,0]$, but use squared error on the probabilities, $L=\tfrac12\sum_c (p_c-y_c)^2$.

| Loss after softmax | Gradient at the logits |
| --- | --- |
| cross-entropy | [−0.6, 0.4, 0.2] |
| squared error | [−0.224, 0.176, 0.048] |

With cross-entropy, the derivative of the log cancels terms from the softmax derivative. Squared error has no log, so the full softmax Jacobian remains in the chain.

One related case has the same form: two-class softmax with one logit fixed at 0 (called a **sigmoid**) paired with cross-entropy. It is a special case of the same pairing.

#### Other places it breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Loss is averaged over something other than examples | dividing by `N` gives the wrong scale | count the terms the loss actually averages |
| `W2` is updated before `dH` is computed | `dH` no longer matches the forward pass | compute all four gradients, then update |
| An entry of `Z1` is exactly 0 | ReLU has no unique derivative there | match the convention of the forward operation |
| `log(softmax(Z2))` computed naively | overflow or `log(0)` | use `logsumexp` |

[Verified] On PyTorch 2.5.1, `torch.relu` uses gradient 0 at exactly zero, while `clamp(min=0)` uses 1. The mask `Z1 > 0` matches `torch.relu`. A central difference at that point gives about 0.5 for the ReLU slope, matching neither.

### Exit Check (Unassisted Problem & Transfer)

Work both problems without looking above.

> [!question] Problem 1: the whole pass by hand  
> Biases are zero, $k=\ln 2$, the loss is the mean cross-entropy, and `t = [1, 0]`.
>
> $$
> X=\begin{bmatrix}1&-1\\0&2\end{bmatrix},\quad W_1=\begin{bmatrix}2&1\\1&-1\end{bmatrix},\quad W_2=\begin{bmatrix}k&0\\0&k\end{bmatrix}
> $$
>
> 1. Compute `Z1`, `H`, `Z2` and `P`.
> 2. Compute `dW2`, `db2`, `dW1` and `db1`.
> 3. State `dW1` if the loss were a sum over examples.

> [!check]- Answer & Why  
> **Forward:** `Z1 = [[1, 2], [2, −2]]`, `H = [[1, 2], [2, 0]]`, `Z2 = [[k, 2k], [2k, 0]]`, `P = [[1/3, 2/3], [0.8, 0.2]]`. The loss is about 0.3143.
>
> **Top:** `dZ2 = (P − Y)/2 = [[1/6, −1/6], [−0.1, 0.1]]`
>
> **Second layer:** `dW2 = H.T @ dZ2 = [[−1/30, 1/30], [1/3, −1/3]]` and `db2 = [1/15, −1/15]`
>
> **Through `H` and ReLU:** `dH = k · dZ2`. Since `Z1[1,1] < 0`, `dZ1 = [[k/6, −k/6], [−0.1k, 0]]`
>
> **First layer:** `dW1 = [[k/6, −k/6], [−11k/30, k/6]]` and `db1 = [k/15, −k/6]`
>
> **Sum loss:** multiply by $N=2$, giving `dW1 = [[k/3, −k/3], [−11k/15, k/3]]`. The factor enters at `dZ2` and every later line is linear in it.

> [!question] Problem 2 (transfer): a deeper network with a different loss  
> The forward pass is:
>
> 
>
```python
Z1 = X @ W1 + b1;  H1 = torch.relu(Z1)
Z2 = H1 @ W2 + b2; H2 = torch.relu(Z2)
Z3 = H2 @ W3 + b3
loss = 0.5 * ((Z3 - Y) ** 2).sum(dim=1).mean()
```
>
> There is no softmax, and `Y` has the same shape as `Z3`, namely (N, C).
>
> 1. Write the backward pass.
> 2. Would replacing the loss with `torch.nn.functional.mse_loss(Z3, Y)` keep the same gradients?

> [!check]- Answer & Why
>
> 
>
```python
N = X.shape[0]
dZ3 = (Z3 - Y) / N       # power rule; the 0.5 cancels the 2

dW3 = H2.T @ dZ3; db3 = dZ3.sum(0); dH2 = dZ3 @ W3.T
dZ2 = dH2 * (Z2 > 0)

dW2 = H1.T @ dZ2; db2 = dZ2.sum(0); dH1 = dZ2 @ W2.T
dZ1 = dH1 * (Z1 > 0)

dW1 = X.T @ dZ1;  db1 = dZ1.sum(0)
```
>
> 1. Only the top line comes from the loss. Below it, the same linear and ReLU rules repeat. `dZ3` resembles $p-y$, but it comes from differentiating squared error with no softmax.
> 2. **No.** By default, `mse_loss` averages over all $N \times C$ entries and has no factor of 0.5. Its gradients are $2/C$ times those above. They coincide only when $C=2$.

### Retention Anchors

**Decision triggers**

- **Softmax followed by cross-entropy:** start with `(P - Y)` and apply the loss's reduction.
- **Any other loss:** derive the top gradient from that loss.
- **Linear layer:** `dW = input.T @ dOut`, `dIn = dOut @ W.T`, `db = dOut.sum(0)`.
- **ReLU:** mask with `input > 0`.

**Invariants**

- Every gradient has the shape of its variable.
- For softmax with cross-entropy, each row of `dZ2` sums to 0.
- The backward pass runs in the reverse order of the forward pass.

**Common error traps**

| Trap | Symptom |
| --- | --- |
| Forgetting `/ N` | all gradients are $N$ times too large |
| Dividing by `N` a second time | some gradients are $N$ times too small |
| Using `dZ2.mean(0)` for `db2` | `db2` alone is divided by `N` again |
| Skipping the ReLU mask | first-layer gradients are wrong whenever a unit is inactive |
| Using $p-y$ with another loss | shapes are fine but values are wrong |

The last trap shows why a shape check is not enough. Compare the values too.
