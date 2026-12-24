## Implement Conv2d and Compare Against an MLP

### Advance Organizer

**Goal.** By the end you can, without help:

1. Compute a 2D convolution with loops, and again with `F.unfold` and one matrix product.
2. Derive the gradient of a shared weight.
3. Check your code against PyTorch's `F.conv2d`.
4. Compare a convolutional network (CNN) with a multilayer perceptron (MLP) fairly.

**Refreshers.**

- **Shapes (ch05.it02):** an image batch is `(N, C, H, W)`: images, channels, height, width. Each output side has length `floor((n + 2·padding − k) / stride) + 1`.
- **Matrix gradients (ch02.it04):** if $Y = WP$ and $G = \partial L/\partial Y$, then $\partial L/\partial W = GP^\top$ and $\partial L/\partial P = W^\top G$.
- **Reproducibility (ch04.it05):** record the seeds and configuration so that a run can be repeated.

**When this applies.** Use this procedure when your input is a grid and you want to apply the same small set of weights at every location.

Two terms are used throughout. A **kernel** is that small block of weights. A **patch** is the piece of input the kernel is currently sitting on.

> [!question] Entry Prediction  
> A 1D signal is `x = [2, 5, 1, 3]`. A kernel `[w0, w1]` slides along it, giving `y[i] = w0·x[i] + w1·x[i+1]` for `i = 0, 1, 2`. The loss is `L = y[0] + y[1] + y[2]`.
>
> What is $\partial L/\partial w_0$: **2**, **1**, or **8**?

> [!check]- Answer & Why  
> **8.** The single number `w0` is used three times, multiplying 2, then 5, then 1. Each use is a separate path from `w0` to `L`, and gradients from separate paths add: $2+5+1=8$.
>
> Answering 2 keeps only the first position, and 1 keeps only the last. Likewise $\partial L/\partial w_1 = 5+1+3 = 9$.

---

### Conceptual Why + Worked Example

#### Step 1: Convolve by hand

Take one image, one input channel, one output channel, stride 1 and no padding.

$$
X=\begin{bmatrix}1&2&0\\0&1&3\\2&1&1\end{bmatrix},\qquad K=\begin{bmatrix}1&0\\-1&2\end{bmatrix}
$$

The output is 2×2, because $(3-2)+1=2$. At each position, multiply the patch by the kernel entry by entry, then add.

| Output | Patch (rows) | Calculation | Value |
| --- | --- | --- | --- |
| `y[0,0]` | `[1 2] [0 1]` | 1·1 + 0·2 − 1·0 + 2·1 | **3** |
| `y[0,1]` | `[2 0] [1 3]` | 1·2 + 0·0 − 1·1 + 2·3 | **7** |
| `y[1,0]` | `[0 1] [2 1]` | 1·0 + 0·1 − 1·2 + 2·1 | **0** |
| `y[1,1]` | `[1 3] [1 1]` | 1·1 + 0·3 − 1·1 + 2·1 | **2** |

**Why it works this way:** reusing `K` everywhere means a pattern is detected by the same weights wherever it appears.

A naming note: PyTorch's "convolution" does not flip the kernel. Mathematics texts call this unflipped operation *cross-correlation*.

#### Step 2: The same numbers with `unfold`

**Unfold-based convolution** first copies every patch into its own column, then does one matrix product. `F.unfold(X, 2)` turns our image into a matrix `P`:

| Kernel slot ↓ / position → | (0,0) | (0,1) | (1,0) | (1,1) | weight |
| --- | --- | --- | --- | --- | --- |
| top-left | 1 | 2 | 0 | 1 | 1 |
| top-right | 2 | 0 | 1 | 3 | 0 |
| bottom-left | 0 | 1 | 2 | 1 | −1 |
| bottom-right | 1 | 3 | 1 | 1 | 2 |

Flatten the kernel to the row `[1, 0, −1, 2]` and multiply it by `P`. The result is `[3, 7, 0, 2]`, the four values from Step 1.

**Why:** a convolution is one small affine layer applied to every patch. Unfold lines the patches up so that one matrix product handles them all.

With many channels the shapes are as follows. `L` is the number of patch positions, and `K = C_in·kH·kW` is the number of values in one patch.

```mermaid
flowchart LR
    X["X: (N, C_in, H, W)"] -->|"unfold: copy each patch into a column"| P["P: (N, K, L)"]
    W["W: (C_out, C_in, kH, kW)"] -->|"reshape"| Wm["Wm: (C_out, K)"]
    P --> M["Wm @ P: (N, C_out, L)"]
    Wm --> M
    M -->|"add bias, reshape L into Ho × Wo"| Y["Y: (N, C_out, Ho, Wo)"]
```

Inside each column, values are ordered by channel, then kernel row, then kernel column. This is the same order that `W.reshape(C_out, -1)` produces, so matching entries meet.

#### Step 3: The gradient of a shared weight

Suppose the layers after this one send back this upstream gradient:

$$
G=\frac{\partial L}{\partial Y}=\begin{bmatrix}1&-1\\2&3\end{bmatrix}
$$

The top-left weight touched four inputs (1, 2, 0, 1), one per position.

```mermaid
flowchart LR
    w["one weight K[0,0]"] -->|"× 1"| a["y[0,0], upstream 1"]
    w -->|"× 2"| b["y[0,1], upstream −1"]
    w -->|"× 0"| c["y[1,0], upstream 2"]
    w -->|"× 1"| d["y[1,1], upstream 3"]
    a --> L["loss L"]
    b --> L
    c --> L
    d --> L
```

Apply local-times-upstream on each path, then add the paths:

$$
\frac{\partial L}{\partial K_{00}} = (1)(1)+(-1)(2)+(2)(0)+(3)(1) = 2
$$

This is the **gradient summed over shared positions**. It is the `+=` rule from your reverse-mode work by hand (ch02.it02). Doing all four weights at once means adding four patches, each scaled by its upstream value:

$$
\frac{\partial L}{\partial K}= 1\begin{bmatrix}1&2\\0&1\end{bmatrix} -1\begin{bmatrix}2&0\\1&3\end{bmatrix} +2\begin{bmatrix}0&1\\2&1\end{bmatrix} +3\begin{bmatrix}1&3\\1&1\end{bmatrix} =\begin{bmatrix}2&13\\6&3\end{bmatrix}
$$

> **Misconception refuted: "A shared weight gets its gradient from one position."** If you write `=` where you need `+=`, only the last position survives. You get $3\cdot$`[[1,3],[1,1]]` = `[[3,9],[3,3]]`, which is wrong in every entry. The shape is still correct, so no error is raised.

In general, with image `n`, output channel `o`, input channel `c`, kernel slot `(u, v)`, stride `s`, and `X` already padded:

$$
\frac{\partial L}{\partial W_{o,c,u,v}}=\sum_{n}\sum_{i}\sum_{j} G_{n,o,i,j}\,X_{n,c,\;is+u,\;js+v}\qquad \frac{\partial L}{\partial b_o}=\sum_{n,i,j}G_{n,o,i,j}
$$

#### Step 4: The full implementation

Save this as `conv.py`. `F.pad` adds a border of zeros. The einsum `"ncuv,ocuv->no"` multiplies matching entries and sums over channel and kernel slots, for every image and output channel.

```python
import torch
import torch.nn.functional as F

def out_size(n, k, stride, padding):
    return (n + 2 * padding - k) // stride + 1

def conv2d_loops(x, w, b=None, stride=1, padding=0):
    N, C_in, H, W = x.shape
    C_out, C_w, kH, kW = w.shape
    assert C_in == C_w, "input channels must match"
    Ho = out_size(H, kH, stride, padding)
    Wo = out_size(W, kW, stride, padding)
    xp = F.pad(x, (padding, padding, padding, padding))  # zero border
    y = x.new_zeros(N, C_out, Ho, Wo)
    for i in range(Ho):
        for j in range(Wo):
            top, left = i * stride, j * stride
            patch = xp[:, :, top:top + kH, left:left + kW]      # (N, C_in, kH, kW)
            y[:, :, i, j] = torch.einsum("ncuv,ocuv->no", patch, w)
    if b is not None:
        y = y + b.reshape(1, C_out, 1, 1)
    return y

def conv2d_unfold(x, w, b=None, stride=1, padding=0):
    N, C_in, H, W = x.shape
    C_out, C_w, kH, kW = w.shape
    assert C_in == C_w, "input channels must match"
    P = F.unfold(x, (kH, kW), stride=stride, padding=padding)  # (N, C_in*kH*kW, L)
    Y = w.reshape(C_out, -1) @ P                               # (N, C_out, L)
    if b is not None:
        Y = Y + b.reshape(1, C_out, 1)
    Ho = out_size(H, kH, stride, padding)
    Wo = out_size(W, kW, stride, padding)
    return Y.reshape(N, C_out, Ho, Wo)
```

The loop version is easy to read, so it serves as your reference. The unfold version removes the Python loops.

#### Step 5: Match `F.conv2d`, values and gradients

```python
from conv import *
torch.manual_seed(0)
for stride, padding in [(1, 0), (1, 1), (2, 1), (3, 2)]:
    x = torch.randn(2, 3, 7, 8, dtype=torch.float64, requires_grad=True)
    w = torch.randn(5, 3, 3, 2, dtype=torch.float64, requires_grad=True)
    b = torch.randn(5, dtype=torch.float64, requires_grad=True)
    ref = F.conv2d(x, w, b, stride=stride, padding=padding)
    G = torch.randn_like(ref)                       # random upstream gradient
    ref_grads = torch.autograd.grad(ref, (x, w, b), G)
    for fn in (conv2d_loops, conv2d_unfold):
        y = fn(x, w, b, stride=stride, padding=padding)
        assert y.shape == ref.shape
        torch.testing.assert_close(y, ref)
        for mine, theirs in zip(torch.autograd.grad(y, (x, w, b), G), ref_grads):
            torch.testing.assert_close(mine, theirs)
    print(f"stride={stride} padding={padding} shape={tuple(ref.shape)} OK")
```

All four settings pass under PyTorch 2.16.0 on a CPU.

**Why the test is built this way:**

- Unequal sizes (7 by 8 images, 3 by 2 kernels) expose swapped height and width.
- Several channels expose ordering mistakes.
- A random `G` exposes gradient errors that an all-ones `G` can hide.
- `float64` keeps rounding differences small.

#### Step 6: Compare a CNN with an MLP fairly

A **controlled architecture comparison** holds everything you can fixed, changes the architecture, and repeats over several seeds.

| Held the same | Allowed to differ |
| --- | --- |
| Training, validation and test data | Layer types |
| Parameter count (4932 vs 4921) | Selected learning rate |
| Optimizer (AdamW: adaptive scaling with decoupled weight decay) | Arithmetic per image (see Boundary Conditions) |
| 400 steps of 64 examples |  |
| Five learning rates tried per model, chosen on validation |  |
| Seeds 0 to 4 |  |

The data is synthetic, so nothing needs downloading. Each 12×12 noisy image contains one 3×3 line shape at a random position. There are two tasks on the same kind of image:

- **what:** which of four shapes is it?
- **where:** which quarter of the image is it in?

The CNN ends with **global max pooling**: for each channel, it keeps only the largest value over all positions. Save this as `compare.py`.

```python
import torch, statistics as stats
import torch.nn as nn
import torch.nn.functional as F
from conv import conv2d_unfold

SHAPES = torch.tensor([
    [[0,0,0],[1,1,1],[0,0,0]],   # horizontal bar
    [[0,1,0],[0,1,0],[0,1,0]],   # vertical bar
    [[1,0,0],[0,1,0],[0,0,1]],   # diagonal
    [[0,0,1],[0,1,0],[1,0,0]],   # anti-diagonal
], dtype=torch.float32)

def make_data(task, n, seed):
    g = torch.Generator().manual_seed(seed)
    x = 0.3 * torch.randn(n, 1, 12, 12, generator=g)
    top = torch.randint(0, 10, (n,), generator=g)
    left = torch.randint(0, 10, (n,), generator=g)
    shape = torch.randint(0, 4, (n,), generator=g)
    for i in range(n):
        x[i, 0, top[i]:top[i]+3, left[i]:left[i]+3] += 1.5 * SHAPES[shape[i]]
    if task == "what":                                   # which shape?
        y = shape
    else:                                                # which quadrant?
        y = 2 * (top >= 5).long() + (left >= 5).long()
    return x, y

class MyConv(nn.Module):
    def __init__(self, c_in, c_out, k):
        super().__init__()
        self.w = nn.Parameter(torch.empty(c_out, c_in, k, k))
        self.b = nn.Parameter(torch.zeros(c_out))
        nn.init.kaiming_normal_(self.w, nonlinearity="relu")   # He scaling
    def forward(self, x):
        return conv2d_unfold(x, self.w, self.b)

class CNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.c1, self.c2 = MyConv(1, 16, 3), MyConv(16, 32, 3)
        self.out = nn.Linear(32, 4)
    def forward(self, x):
        h = F.relu(self.c2(F.relu(self.c1(x))))
        return self.out(h.amax(dim=(2, 3)))              # max over all positions

class MLP(nn.Module):
    def __init__(self):
        super().__init__()
        self.hid, self.out = nn.Linear(144, 33), nn.Linear(33, 4)
        nn.init.kaiming_normal_(self.hid.weight, nonlinearity="relu")
        nn.init.zeros_(self.hid.bias)
    def forward(self, x):
        return self.out(F.relu(self.hid(x.flatten(1))))

def n_params(m):
    return sum(p.numel() for p in m.parameters())

@torch.no_grad()
def accuracy(model, data):
    model.eval()
    x, y = data
    return (model(x).argmax(1) == y).float().mean().item()

def train(Model, seed, lr, train_data, steps=400, batch=64):
    torch.manual_seed(seed)                       # controls initialisation
    model = Model()
    g = torch.Generator().manual_seed(seed)       # controls batch order
    opt = torch.optim.AdamW(model.parameters(), lr=lr, weight_decay=0.01)
    x, y = train_data
    order = torch.empty(0, dtype=torch.long)
    for _ in range(steps):
        if len(order) < batch:
            order = torch.randperm(len(x), generator=g)
        idx, order = order[:batch], order[batch:]
        loss = F.cross_entropy(model(x[idx]), y[idx])
        opt.zero_grad()
        loss.backward()
        opt.step()
    return model

LRS = [0.001, 0.003, 0.01, 0.03, 0.1]
SEEDS = [0, 1, 2, 3, 4]

def compare(task):
    tr = make_data(task, 512, seed=10)
    va = make_data(task, 500, seed=11)
    te = make_data(task, 2000, seed=12)
    acc = {}
    for Model in (CNN, MLP):
        val = {lr: accuracy(train(Model, 100, lr, tr), va) for lr in LRS}
        lr = max(val, key=val.get)                # tune on validation only
        acc[Model] = [accuracy(train(Model, s, lr, tr), te) for s in SEEDS]
        tr_acc = accuracy(train(Model, 0, lr, tr), tr)
        print(f"{task:5s} {Model.__name__} train(seed0)={tr_acc:.3f} params={n_params(Model())} lr={lr} "
              f"seeds={[round(a, 3) for a in acc[Model]]} "
              f"mean={stats.mean(acc[Model]):.3f} sd={stats.stdev(acc[Model]):.3f}", flush=True)
    diff = [c - m for c, m in zip(acc[CNN], acc[MLP])]
    print(f"{task:5s} CNN-MLP per seed: {[round(d, 3) for d in diff]}")

if __name__ == "__main__":
    torch.use_deterministic_algorithms(True)
    torch.set_num_threads(1)
    for task in ("what", "where"):
        compare(task)
```

#### Step 7: Read the results

Measured test accuracy (chance is 0.25):

| Task | Model | Seed 0 | 1 | 2 | 3 | 4 | Mean | SD |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| what | CNN | .987 | .990 | .994 | .992 | .988 | **.990** | .003 |
| what | MLP | .329 | .315 | .313 | .317 | .329 | .321 | .008 |
| where | CNN | .626 | .631 | .667 | .656 | .640 | .644 | .017 |
| where | MLP | .792 | .791 | .799 | .798 | .801 | **.796** | .004 |

**The winner flips with the task.**

- On *what*, weight sharing helps: a shape learned at one position is recognised at others. The MLP scores 1.000 on training data for seed 0 but about 0.32 on test data, which is a large generalization gap.
- On *where*, position is the answer, and global max pooling discards most of it. The MLP has separate weights for every pixel, so it keeps position.

> **Misconception refuted: "Higher accuracy on one seed proves the better architecture."** Look at CNN on *where*. The same code and data give 0.626 with seed 0 and 0.667 with seed 2. A 4-point "improvement" seen in single runs could be seed variation alone.

The supported claim is narrow: *at this parameter budget, training budget and data size, the CNN wins on "what" and the MLP wins on "where".*

---

### Faded Example

Now write the backward pass yourself as a custom autograd Function. The input gradient is already done.

It uses `F.fold`, the partner of `unfold`. `fold` puts patch columns back at their image locations and **adds** wherever they overlap. That is the shared-position sum again, this time for input pixels.

```python
from conv import *

class Conv2dFn(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x, w, b, stride, padding):
        P = F.unfold(x, w.shape[2:], stride=stride, padding=padding)
        ctx.save_for_backward(P, w)
        ctx.meta = (x.shape, stride, padding)
        return conv2d_unfold(x, w, b, stride, padding)

    @staticmethod
    def backward(ctx, G):
        P, w = ctx.saved_tensors
        x_shape, stride, padding = ctx.meta
        N, C_out = G.shape[:2]
        Gc = G.reshape(N, C_out, -1)                     # (N, C_out, L)
        W = w.reshape(C_out, -1)                         # (C_out, K)
        grad_w = ...   # BLANK 1: shape of w
        grad_b = ...   # BLANK 2: shape (C_out,)
        grad_P = W.T @ Gc                                # (N, K, L)
        grad_x = F.fold(grad_P, x_shape[2:], w.shape[2:], stride=stride, padding=padding)
        return grad_x, grad_w, grad_b, None, None

for stride, padding in [(1, 0), (2, 1), (3, 0)]:
    torch.manual_seed(1)
    x = torch.randn(2, 2, 6, 7, dtype=torch.float64, requires_grad=True)
    w = torch.randn(3, 2, 3, 3, dtype=torch.float64, requires_grad=True)
    b = torch.randn(3, dtype=torch.float64, requires_grad=True)
    assert torch.autograd.gradcheck(
        lambda x, w, b: Conv2dFn.apply(x, w, b, stride, padding), (x, w, b))
print("gradcheck OK")
```

`gradcheck` runs the central-difference check for you.

> [!question] Fill the two blanks  
> Before coding, state which dimensions of `Gc (N, C_out, L)` and `P (N, K, L)` are summed away for `grad_w`, and which survive. Then write both lines.

> [!check]- Answer & Why
>
> 
>
```python
grad_w = torch.einsum("nol,nkl->ok", Gc, P).reshape(w.shape)
grad_b = Gc.sum(dim=(0, 2))
```
>
> **Why `grad_w`:** one weight is shared across all images (`n`) and all positions (`l`), so both are summed. The output channel `o` and patch slot `k` identify the weight, so they survive. This is $\sum_n G_n P_n^\top$.
>
> **Why `grad_b`:** the bias is broadcast over images and positions, so you sum out those broadcast axes. Its local derivative is 1.

---

### Boundary Conditions & Failure Modes

| Failure | What you see | Cause and fix |
| --- | --- | --- |
| Wrong column order | Correct shape, wrong values | The weight flattening must follow channel, row, column order. Test with `C_in > 1`. |
| Assignment instead of accumulation | Forward passes, gradients fail | Contributions from shared positions must add. |
| Memory blow-up | Out-of-memory error | `unfold` makes real copies of overlapping pixels. |
| Exact equality test | `==` fails on tiny differences | Different operation orders round differently. Use a tolerance. |
| Unsupported options | Results cannot match | This code has no dilation (gaps inside the kernel) or channel groups (separate channel subsets). |

**Memory, worked out.** Take `N=64`, `C_in=64`, 224×224 images, a 3×3 kernel and padding 1, in float32. The input takes about 0.82 GB. The unfolded matrix takes about 7.4 GB, which is 9 times as much. Treat this implementation as a learning tool and use `F.conv2d` for real training.

**Where the comparison stops applying:**

- **Equal parameters is not equal compute.** Per image, this CNN does about 309,000 multiply-and-add operations and the MLP about 4,900. That is roughly 63 times more. A compute-matched comparison could come out differently.
- **Seeds here cover only initialisation and batch order.** The data was held fixed, so the standard deviation says nothing about drawing a new dataset.
- **Tuning was limited.** It used one setting (learning rate) and one tuning seed. The MLP on *what* chose the largest value in the grid. In a separate check, 0.3 and 1.0 gave lower validation accuracy.
- **One dataset family.** These results do not transfer automatically to photographs, other image sizes or larger training sets.

---

### Exit Check (Unassisted Problem & Transfer)

Close the code above before you start.

> [!question] 1. Hand calculation  
> `x = [1, 2, 3, 4, 5]`, kernel `w = [1, 0, 2]`, bias 0, stride 2, no padding. The upstream gradient is `g = [2, −1]`. Find the output, $\partial L/\partial w$, $\partial L/\partial b$ and $\partial L/\partial x$.

> [!check]- Answer & Why  
> The patches are `[1,2,3]` and `[3,4,5]`, so the output is `[7, 13]`.
>
> - $\partial L/\partial w$ = 2·`[1,2,3]` − 1·`[3,4,5]` = `[−1, 0, 1]`. Each patch is scaled by its upstream value, then added.
> - $\partial L/\partial b$ = 2 − 1 = `1`.
> - $\partial L/\partial x$ = `[2, 0, 3, 0, −2]`. The first position sends 2·`w` to `x[0..2]`, and the second sends −1·`w` to `x[2..4]`. They overlap at `x[2]`: 4 − 1 = 3.

> [!question] 2. Build it from a blank file  
> Write `conv2d_unfold(x, w, b, stride, padding)` without looking. It passes only if Step 5's test (keeping only your function in the inner loop) succeeds for all four settings. Then write one sentence explaining why the test includes `C_in = 3`.

> [!check]- Answer & Why  
> The required moves are:
>
> 1. Unfold `x` to `(N, C_in·kH·kW, L)`.
> 2. Reshape `w` to `(C_out, C_in·kH·kW)`.
> 3. Matrix-multiply to get `(N, C_out, L)`.
> 4. Add `b` reshaped to `(1, C_out, 1)`.
> 5. Compute `Ho` and `Wo`, and reshape to `(N, C_out, Ho, Wo)`.
>
> Several input channels matter because an ordering mistake between channels and kernel slots cannot show up with only one channel.

> [!question] 3. Transfer: a new padding rule  
> **Wrap-around padding** fills each border with pixels from the opposite side of the image. Suppose both CNN layers use it (`F.pad(x, (1,1,1,1), mode="circular")`) on the *where* task, keeping global max pooling. Predict the test accuracy and explain it.

> [!check]- Answer & Why  
> **About 0.25, which is chance.** Measured over five seeds at learning rate 0.03: 0.238 to 0.257.
>
> With wrap-around borders, shifting the input shifts the feature maps by the same amount (translation equivariance, now with no edges). Global max pooling then ignores the shift. The noise looks statistically the same everywhere, so nothing left over tells you the quadrant.
>
> [Inference] This also explains why the original CNN scored 0.644: its unpadded borders gave weak clues about position. The more general lesson is that padding is part of the architecture, not only a way to fix shapes.

> [!question] 4. Judge a claim  
> A teammate compares the MLP with a two-hidden-layer MLP (widths 30 and 16, 4914 parameters) on *where*. They run each once and get 0.792 (one layer, seed 0) and 0.798 (two layers, seed 3). They conclude that depth helps.
>
> The full results for seeds 0 to 4 (learning rates chosen on validation) are:
>
> - One layer: `.792 .791 .799 .798 .801`
> - Two layers: `.758 .789 .785 .798 .791`
>
> Is the conclusion supported?

> [!check]- Answer & Why  
> **No.** The mean is 0.796 for one layer and 0.784 for two. Paired by seed, the one-layer model is ahead or tied every time. The teammate compared a lower run of one model with the highest run of the other.
>
> The reverse claim also needs care. The mean gap is about 1.2 points. With 2000 test examples at about 80% accuracy, the standard error of one accuracy is $\sqrt{0.8\times0.2/2000}\approx 0.9$ points. A sound report says the one-layer model was slightly ahead on this test set, gives all seeds, and does not claim that depth hurts in general.

---

### Retention Anchors

**Decision triggers**

- Same weights used in several places → **add** their gradients.
- Writing a new layer → compare outputs **and** gradients with a reference, using unequal sizes and several channels.
- "Architecture A is better" → ask: better on which data, at which budget, over how many seeds?

**Invariants**

- `unfold` gives `(N, C_in·kH·kW, L)`, where `L = Ho·Wo`.
- `grad_w.shape == w.shape`, and `grad_x.shape == x.shape`.
- Forward copies patches out with `unfold`. The input gradient adds them back with `fold`.

**Common error traps**

- `=` where `+=` is needed.
- Matching shapes mistaken for matching values.
- Choosing the learning rate on the test set.
- Calling equal parameter counts "equal budgets" without reporting compute.
- Comparing one run of each model.
