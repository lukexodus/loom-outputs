## LoRA: Low-Rank Adaptation

### Advance Organizer

**Where you are.** This is Chapter 8 on fine-tuning. You already know how to reuse a pretrained checkpoint and freeze parameters.

**Refreshers**

- **Freezing (ch08.it01):** setting `requires_grad=False` means a weight gets no gradient and training leaves it unchanged.
- **Matrix product (ch00.it07):** shape $(m\times k)(k\times n)$ gives $(m\times n)$, and the two inner sizes must match.

**The problem.** Training only a new output head leaves every inner layer's behaviour fixed. Training every weight allows more change, but each weight then needs a gradient and optimizer memory.

**LoRA's answer.** Freeze the original weight matrix $W$, and learn a *change* to it that is built from two thin matrices. That added pair is called an **adapter**.

> [!question] Entry Prediction  
> A linear layer has a $768\times768$ weight matrix (589,824 entries). You add a "rank 8" LoRA adapter and train it.
>
> 1. How many of the 589,824 *effective* weight entries can end up different: 8, 12,288, or all of them?
> 2. When you later run the trained model, will this layer need less, the same, or more weight memory than the original?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **All of them.** Rank limits the *pattern* of the change, not the number of entries it touches. The 12,288 is the number of values you train.
> 2. **The same or slightly more.** The original $W$ is still needed. The adapter is either added into $W$ (same memory) or stored beside it (more memory).

---

### Concrete-to-Abstract Model

#### A grounded case: 7 numbers change 12 entries

Take a thin column $B$ (3×1) and a thin row $A$ (1×4):

$$
B=\begin{bmatrix}2\\1\\-1\end{bmatrix},\quad A=\begin{bmatrix}1&3&-1&2\end{bmatrix},\quad BA=\begin{bmatrix}2&6&-2&4\\1&3&-1&2\\-1&-3&1&-2\end{bmatrix}
$$

You stored $3+4=7$ numbers, and all 12 entries of $BA$ are nonzero. However, those entries are not free to be anything. Every row of $BA$ is a multiple of the same row, $[1,3,-1,2]$.

#### New concept 1: matrix rank

A set of rows is **independent** if no row in it can be built by scaling and adding the others. The **rank** of a matrix is the largest number of independent rows it has. Counting independent columns always gives the same number.

The matrix $BA$ above has rank 1, because one row pattern builds all the rows.

```python
import torch
B = torch.tensor([[2.], [1.], [-1.]])
A = torch.tensor([[1., 3., -1., 2.]])
assert torch.linalg.matrix_rank(B @ A) == 1
```

#### New concept 2: the low-rank update $BA$

Choose a small number $r$. Make $A$ of shape $(r, d_{in})$ and $B$ of shape $(d_{out}, r)$. The inner sizes are both $r$, so $BA$ has shape $(d_{out}, d_{in})$, the same as $W$.

Each row of $BA$ is a weighted sum of the $r$ rows of $A$. Therefore **the rank of $BA$ is at most $r$**.

LoRA computes, for one input vector $x$:

$$
y = Wx + \text{bias} + s\,B(Ax),\qquad s=\frac{\alpha}{r}
$$

Here $\alpha$ is a number you choose. It sets the strength of the adapter, and dividing by $r$ is a convention that makes settings easier to compare across ranks.

#### Structure

In code, inputs are stored as rows with shape $(N, d_{in})$, where $N$ is the number of inputs. That is why the diagram shows transposes (ᵀ).

```mermaid
flowchart LR
    X["input x<br/>(N, d_in)"] --> W["FROZEN x Wᵀ + bias<br/>W: (d_out, d_in)"]
    X --> A["TRAINABLE z = x Aᵀ<br/>A: (r, d_in)"]
    A --> B["TRAINABLE z Bᵀ<br/>B: (d_out, r)"]
    B --> S["multiply by α / r"]
    W --> P(("+"))
    S --> P
    P --> Y["output y<br/>(N, d_out)"]
```

The narrow point is $z$: whatever the adapter does must pass through only $r$ numbers per input.

#### New concept 3: adapter merging

Matrix products can be regrouped, so $B(Ax)=(BA)x$. Factoring out $x$ gives:

$$
Wx + s\,B(Ax) = (W + s\,BA)\,x
$$

**Merging** means computing $W' = W + sBA$ once, storing it in place of $W$, and skipping the adapter path afterwards.

**The invariant:** merged and unmerged layers compute the same function. In computer arithmetic, their outputs agree up to floating-point rounding.

#### Counting trainable parameters

$$
\text{trainable} = \underbrace{r\cdot d_{in}}_{A} + \underbrace{d_{out}\cdot r}_{B} = r\,(d_{in}+d_{out})
$$

For $768\times768$ with $r=8$, this is $8\times1536=12{,}288$. That is $1/48$ of the 589,824 entries in $W$. The bias stays frozen here.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: forward, merge, and backward by hand

Let $d_{in}=3$, $d_{out}=2$, $r=1$, $\alpha=2$, so $s=2$. There is no bias.

$$
W=\begin{bmatrix}1&0&2\\0&1&1\end{bmatrix},\; A=\begin{bmatrix}1&1&0\end{bmatrix},\; B=\begin{bmatrix}1\\2\end{bmatrix},\; x=\begin{bmatrix}1\\2\\3\end{bmatrix}
$$

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Base path | $Wx=[7,5]$ | The frozen pretrained behaviour |
| 2. Squeeze | $z=Ax=3$ | The input is reduced to $r=1$ number |
| 3. Expand and scale | $sBz=2\cdot[1,2]\cdot3=[6,12]$ | The adapter's correction |
| 4. Add | $y=[13,17]$ | Unmerged output |
| 5. Merge | $W'=W+2BA=\begin{bmatrix}3&2&2\quad 4&5&1\end{bmatrix}$ | Fold the correction into the weights |
| 6. Verify | $W'x=[13,17]$ | Matches step 4 |

**Backward.** Use the toy loss $L=y_1+y_2$, so the upstream gradient is $g=\partial L/\partial y=[1,1]$. The local-times-upstream rule gives:

| Gradient | Formula | Value | Shape |
| --- | --- | --- | --- |
| $\partial L/\partial B$ | $s\,g\,z^\top$ | $[6,6]^\top$ | (2, 1), same as $B$ |
| $\partial L/\partial A$ | $s\,(B^\top g)\,x^\top$ | $2\cdot3\cdot[1,2,3]=[6,12,18]$ | (1, 3), same as $A$ |

$W$ gets no gradient because it is frozen.

#### Faded step 1: the first two training steps

> [!question] Fill in the blanks  
> Real LoRA training starts with $B=0$ and $A$ random. Here, keep $A=[1,1,0]$ and set $B=[0,0]^\top$.
>
> 1. The output is $y=$ ____.
> 2. $\partial L/\partial B=$ ____ and $\partial L/\partial A=$ ____.
> 3. After one gradient-descent step with learning rate 0.01, $B=$ ____.
> 4. On the next backward pass, $\partial L/\partial A=$ ____.

> [!check]- Answer & Why
>
> 1. $y=Wx=[7,5]$. A zero $B$ switches off the correction, so training starts exactly at the pretrained behaviour.
> 2. $\partial L/\partial B=[6,6]^\top$, because it depends on $z=Ax=3$, which is nonzero. $\partial L/\partial A=[0,0,0]$, because its signal must pass back through $B$, which is zero.
> 3. $B=[-0.06,-0.06]^\top$.
> 4. $2\cdot(-0.12)\cdot[1,2,3]=[-0.24,-0.48,-0.72]$. Once $B$ has moved, $A$ starts learning too.

#### Worked example B: the layer in PyTorch

```python
import torch
import torch.nn as nn

class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r: int, alpha: float):
        super().__init__()
        self.base = base
        for p in self.base.parameters():
            p.requires_grad_(False)          # freeze W and bias

        d_out, d_in = base.weight.shape      # PyTorch stores (out, in)
        kw = dict(device=base.weight.device, dtype=base.weight.dtype)
        self.A = nn.Parameter(torch.randn(r, d_in, **kw) / d_in**0.5)
        self.B = nn.Parameter(torch.zeros(d_out, r, **kw))
        self.scale = alpha / r
        self.merged = False

    def delta(self):
        return self.scale * (self.B @ self.A)   # (d_out, d_in)

    def forward(self, x):                        # x: (..., d_in)
        y = self.base(x)
        if not self.merged:
            z = x @ self.A.T                     # (..., r)
            y = y + self.scale * (z @ self.B.T)  # (..., d_out)
        return y
```

Why each choice matters:

- **`nn.Parameter`** registers `A` and `B` with the module (ch03.it05), so `parameters()` finds them.
- **Random `A`, zero `B`** gives an unchanged starting output while still letting gradients flow.
- **`(x @ A.T) @ B.T`** goes through the narrow size $r$. Building the full $BA$ on every call would waste work.

#### Faded step 2: write merge and unmerge

> [!question] Complete these two methods, then add them to the class
>
> 
>
```python
    @torch.no_grad()
    def merge(self):
        if ________:
            self.base.weight += ________
            self.merged = ________

    @torch.no_grad()
    def unmerge(self):
        if ________:
            self.base.weight -= ________
            self.merged = ________
```

> [!check]- Answer & Why
>
> 
>
```python
    @torch.no_grad()
    def merge(self):
        if not self.merged:
            self.base.weight += self.delta()
            self.merged = True

    @torch.no_grad()
    def unmerge(self):
        if self.merged:
            self.base.weight -= self.delta()
            self.merged = False
```
>
> The flag stops the update from being added or removed twice. `no_grad` is used because this edits stored weights and is not a training computation. `delta()` includes the scale, so leaving out $\alpha/r$ cannot happen by accident.

#### Verify it

Run this after adding your two methods.

```python
torch.manual_seed(0)
layer = LoRALinear(nn.Linear(768, 768), r=8, alpha=8)

trainable = sum(p.numel() for p in layer.parameters() if p.requires_grad)
assert trainable == 8 * (768 + 768)

x = torch.randn(4, 768)
ref = layer.base(x)
assert torch.equal(layer(x), ref)            # B = 0: no change yet

layer(x).pow(2).mean().backward()
assert layer.base.weight.grad is None        # frozen
assert layer.A.grad.abs().max() == 0         # blocked by B = 0
assert layer.B.grad.abs().max() > 0

with torch.no_grad():                        # stand-in for training
    layer.B.normal_(std=0.01)
unmerged = layer(x)
assert not torch.allclose(unmerged, ref, rtol=1e-4, atol=1e-4)

layer.merge()
assert torch.allclose(layer(x), unmerged, rtol=1e-4, atol=1e-4)

layer.unmerge()
assert torch.allclose(layer.base(x), ref, rtol=1e-4, atol=1e-4)
```

The line that makes `B` nonzero is essential. With `B = 0`, a merge test passes even if `merge()` does nothing. The `not torch.allclose` line confirms that the adapter's effect is larger than the tolerance you test with.

#### Misconception repair 1: "Rank $r$ means only $r$ weights change"

**False.** In the grounded case, rank 1 changed all 12 entries. Rank counts independent row patterns. It does not count edited entries, and it does not count trained values either: that count is $r(d_{in}+d_{out})$.

#### Misconception repair 2: "LoRA shrinks inference memory"

**False.** The full $W$ is still required. For our layer, using `float32` (4 bytes per number) and ignoring the bias:

| At inference | Weight numbers held | Bytes |
| --- | --- | --- |
| Original layer | 589,824 | 2,359,296 |
| Adapter kept separate | 602,112 | 2,408,448 |
| Adapter merged, then `A`, `B` discarded | 589,824 | 2,359,296 |

The saving is in **training**. With the Adam optimizer, each trained value needs a gradient and two running statistics:

- Full fine-tuning of $W$: $589{,}824\times3\times4 = 7{,}077{,}888$ bytes.
- Rank-8 LoRA: $12{,}288\times3\times4 = 147{,}456$ bytes.

This does not make total training memory 48 times smaller. The model weights and the intermediate values saved for the backward pass still take space.

Note that the `LoRALinear.merge()` above keeps `A` and `B` so that you can unmerge. To get the last row of the table, export the merged `base` layer on its own.

#### Boundary: when rank is too small

Suppose the new task needs a weight change with 8 independent patterns, such as the $8\times8$ identity matrix. A rank-$r$ product cannot reproduce it when $r<8$.

A standard linear-algebra result, not proven here, says the total squared error for this target can never go below $8-r$.

```python
torch.manual_seed(0)
target = torch.eye(8)                  # the desired change has rank 8

for r in [1, 2, 4, 8]:
    A = (0.1 * torch.randn(r, 8)).requires_grad_()
    B = torch.zeros(8, r, requires_grad=True)
    opt = torch.optim.Adam([A, B], lr=0.02)
    for _ in range(3000):
        err = ((B @ A - target) ** 2).sum()
        opt.zero_grad()
        err.backward()
        opt.step()
    final = ((B @ A - target) ** 2).sum().item()
    assert final >= 8 - r - 1e-3       # training cannot beat the floor
    print(r, final)                    # compare with 8 - r
```

More training steps cannot remove this floor. Only a larger $r$ can.

In a real model, this matters under a large **domain shift**, meaning the new task's data differs greatly from the pretraining data (for example, a language the model barely saw). A low rank may then be too restrictive. The original LoRA paper (Hu et al., 2021) also cautions that small ranks will not suit every task.

This toy shows the limit for one matrix. It does not tell you which rank a real task needs. Compare ranks using validation loss (ch03.it05).

**The other extreme:** for a $768\times768$ layer, $r=384$ gives $384\times1536=589{,}824$ trained values, as many as $W$ itself. Above that, LoRA trains *more* numbers than full fine-tuning of this matrix.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Causal explanation  
> A colleague sets **both** `A` and `B` to zero "to be extra safe." Only the adapter is trainable. Training runs without errors, but the model never changes. Explain why.

> [!check]- Answer & Why  
> The gradient for `B` is proportional to $z=Ax$, which is zero because `A` is zero. The gradient for `A` must pass back through `B`, which is also zero. Both gradients are zero, so neither matrix ever moves. A zero `B` alone already guarantees an unchanged starting output, while a nonzero `A` keeps `B` learnable.

> [!question] 2. Unaided production  
> From a blank file, write `LoRALinear` with `__init__`, `forward`, `merge`, and `unmerge`. Then write tests showing that:
>
> - the trainable count is correct for a $768\to3072$ layer with $r=16$;
> - merged and unmerged outputs match when the adapter is **active**.
>
> Also state the trainable count and the `float32` bytes for the adapter and for $W$.

> [!check]- Answer & Why
>
> - Shapes: `A` is (16, 768) and `B` is (3072, 16).
> - Trainable: $16\times(768+3072)=61{,}440$ values, or 245,760 bytes (240 KiB).
> - $W$: $768\times3072=2{,}359{,}296$ values, or 9,437,184 bytes (9 MiB). The ratio of $W$ to adapter is 38.4.
> - Your code must freeze the base, start `B` at zero, apply $\alpha/r$ in both `forward` and `merge`, and guard against double merging.
> - Your test must make `B` nonzero before comparing, or it cannot detect a broken merge.
> - Run it: every assertion should pass.

> [!question] 3. New situation: the reload bug  
> You call `merge()`, save `state_dict()`, and load it into a freshly built `LoRALinear` with the same settings. Its outputs differ from the ones you measured before saving. Why, and how do you fix it?

> [!check]- Answer & Why  
> The saved `base.weight` already contains $sBA$. `A` and `B` were saved too, but the `merged` flag is a plain attribute and is not in `state_dict()`. The fresh layer has `merged = False`, so it computes with $W+2sBA$: the update is applied twice.
>
> Fix it by calling `unmerge()` before saving, or by exporting only the merged `base` weights and bias into a plain `nn.Linear`.

> [!question] 4. Transfer: diagnosing a plateau  
> A rank-4 adapter on a very different domain reaches a much worse validation loss than full fine-tuning. What experiment tests whether rank is the cause?

> [!check]- Answer & Why  
> Train several ranks, such as 4, 16, and 64, keeping the data split, adapted layers, and training budget the same. Tune the learning rate equally for each, and repeat over a few seeds. If validation loss improves with rank beyond seed-to-seed variation, rank was probably limiting. If it stays flat, investigate other causes: which layers have adapters, the learning rate, or the data. Keep the test split untouched while choosing.

---

### Retention Anchors

**Core primitives**

- **Rank:** the number of independent row (or column) patterns in a matrix.
- **LoRA update:** $\Delta W=\frac{\alpha}{r}BA$, with $A:(r,d_{in})$ and $B:(d_{out},r)$.
- **Merge:** $W'=W+\frac{\alpha}{r}BA$.

**Causal edges**

- Narrow size $r$ → rank of the change is at most $r$ → fewer trained values, but fewer patterns available.
- $B=0$ → starting output is unchanged → `B` learns first, and `A` learns once `B` is nonzero.
- Regrouping and factoring → merged and unmerged layers compute the same function.

**Boundary conditions**

- A low rank can change every entry and still be unable to express the change a task needs.
- LoRA reduces trainable values and optimizer memory. It does not remove $W$ at inference.
- Merge for inference. Unmerge before training the adapter further or swapping it out. Repeated merging and unmerging can leave small rounding drift.
