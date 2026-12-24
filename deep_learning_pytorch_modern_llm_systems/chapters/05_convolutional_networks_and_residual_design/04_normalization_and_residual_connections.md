## Normalization and Residual Connections

### Advance Organizer

You can already build convolutional networks. Making them **deep** (many layers stacked) raises two problems:

1. The numbers flowing forward can drift to very large or very small sizes.
2. The gradients flowing backward can shrink or blow up, because backpropagation multiplies one local derivative per layer.

This unit adds three tools:

| Tool | Plain meaning | Main job |
| --- | --- | --- |
| **Batch normalization** (BatchNorm) | Re-center and re-scale each feature using a group of examples | Control the size of values |
| **Layer normalization** (LayerNorm) | Re-center and re-scale each example using its own features | Control the size of values |
| **Residual connection** | Add a block's input to its output | Give gradients a direct route back |

Three refreshers:

- **Initialization** (ch04.it01): weight scale affects whether signals grow or shrink with depth.
- **Generalization** (ch04.it04): training error and validation error answer different questions, and some layers behave differently in train and eval mode.
- **Convolution shapes** (ch05.it02): image batches have shape `(N, C, H, W)`: examples, channels, height, width.

To **normalize** a group of numbers means to subtract their mean, then divide by their standard deviation. The result has mean 0 and standard deviation 1. A **feature** is one measured value that every example has, such as one column of a table.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. BatchNorm and LayerNorm both "subtract a mean and divide by a standard deviation". Given the same table of numbers, do they give the same output?
> 2. You stack 20 layers, each multiplying its input by 0.1. The gradient reaching the input is tiny. You change each layer to *add its input back*, with no new weights. What happens to that gradient?

> [!check]- Answer & Why
>
> 1. Generally **no**. The formula is the same, but they take the mean over *different groups of numbers*.
> 2. It goes from $10^{-20}$ to about $6.7$. Each layer's local derivative changes from $0.1$ to $1 + 0.1 = 1.1$. You will verify both results below.

### Intuition to Formalism (Concreteness Fading)

#### Part A: One table, two ways to normalize

Four examples pass through a layer that outputs two features. The tensor `X` has shape `(N=4, D=2)`.

|  | feature A | feature B |
| --- | --- | --- |
| example 1 | 1 | 5 |
| example 2 | 3 | 7 |
| example 3 | 3 | 7 |
| example 4 | 9 | 13 |

**Worked Example: BatchNorm works down each column.**

| Step | Feature A | Why |
| --- | --- | --- |
| Mean | $(1+3+3+9)/4 = 4$ | Find the center of this feature across examples |
| Deviations | $-3, -1, -1, 5$ | Re-center so the mean is 0 |
| Variance | $(9+1+1+25)/4 = 9$ | Average squared distance from the center |
| Std | $\sqrt{9} = 3$ | Return to the original units |
| Output | $-1, -\tfrac13, -\tfrac13, \tfrac53$ | Divide so the spread becomes 1 |

Feature B has mean 8 and the same deviations, so it produces the **same** output column.

**Worked Example: LayerNorm works across each row.**

| Row | Mean | Std | Output |
| --- | --- | --- | --- |
| (1, 5) | 3 | 2 | (−1, +1) |
| (3, 7) | 5 | 2 | (−1, +1) |
| (3, 7) | 5 | 2 | (−1, +1) |
| (9, 13) | 11 | 2 | (−1, +1) |

Compare what survived:

- **BatchNorm** keeps "example 4 is larger than example 1" and erases "feature B is larger than feature A".
- **LayerNorm** keeps "B is larger than A within this example" and erases "example 4 is larger than example 1".

Every row gives ±1 here only because a row has just two numbers. Longer rows keep more detail.

#### Faded Example

> [!question] Complete the missing entries  
> `Z` has shape `(2, 4)`:
>
|  | f1 | f2 | f3 | f4 |
| --- | --- | --- | --- | --- |
| example 1 | 1 | 3 | 3 | 9 |
| example 2 | 9 | 3 | 3 | 1 |
>
> - LayerNorm, row 1 (done for you): mean 4, std 3, output $(-1, -\tfrac13, -\tfrac13, \tfrac53)$.
> - LayerNorm, row 2: ______
> - BatchNorm, all four columns: ______

> [!check]- Answer & Why
>
> - **LayerNorm row 2:** mean 4, std 3, output $(\tfrac53, -\tfrac13, -\tfrac13, -1)$. It uses only row 2's own numbers.
> - **BatchNorm:** column f1 is $\{1, 9\}$, which becomes $\{-1, +1\}$. Columns f2 and f3 are $\{3, 3\}$, which become $\{0, 0\}$. Column f4 is $\{9, 1\}$, which becomes $\{+1, -1\}$.
> - **What to notice:** with only two examples, BatchNorm can output only −1, 0 or +1. How far apart the two values were is lost.

#### The abstract rule

For one group of values $x_1, \dots, x_m$:

$$
\mu = \frac1m\sum_{i=1}^m x_i,\qquad \sigma^2 = \frac1m\sum_{i=1}^m (x_i-\mu)^2,\qquad y_i = \gamma\,\frac{x_i-\mu}{\sqrt{\sigma^2+\varepsilon}} + \beta
$$

- $\varepsilon$ (epsilon) is a tiny number, $10^{-5}$ by default in PyTorch, that prevents division by zero. The hand calculations ignore it.
- $\gamma$ (scale) and $\beta$ (shift) are **learned parameters**, starting at 1 and 0. They let training choose a different spread and center if that lowers the loss.

The only difference between the two methods is **which numbers form a group**:

| Input shape | BatchNorm: reduce over | LayerNorm: reduce over |
| --- | --- | --- |
| `(N, D)` | `dim=0`, giving D means | `dim=1`, giving N means |
| `(N, C, H, W)` | `dim=(0,2,3)`, giving C means | `dim=(1,2,3)`, giving N means* |

*This is `nn.LayerNorm([C, H, W])`. LayerNorm normalizes over whichever **trailing** (last) axes you name.

#### Part B: Adding the input back

Start with one number. Let $x = 2$ and let the layer be $f(x) = 0.1x$.

| Design | Output | Derivative with respect to $x$ |
| --- | --- | --- |
| Plain: $y = f(x)$ | 0.2 | 0.1 |
| Residual: $y = x + f(x)$ | 2.2 | $1 + 0.1 = 1.1$ |

A **residual connection** computes $x + f(x)$. The path carrying $x$ unchanged is the **shortcut**. The layers computing $f$ are the **branch**.

```mermaid
flowchart TD
    X["input x"] --> F["branch: f(x), has weights"]
    X -->|"shortcut: x unchanged"| P(("add"))
    F --> P
    P --> Y["output y = x + f(x)"]
    Y -.->|"gradient g arrives"| P
    P -.->|"g, unchanged, via shortcut"| X
    P -.->|"g enters branch"| F
    F -.->|"J transposed times g"| X
```

Solid arrows are the forward pass. Dotted arrows are the backward pass.

Addition has local derivative 1 for both of its inputs, so it hands the upstream gradient $g$ to **both** paths. The two contributions are then summed at $x$:

$$
\nabla_x L = \underbrace{g}_{\text{shortcut}} + \underbrace{J_f^{\top} g}_{\text{branch}} = (I + J_f)^{\top} g
$$

Here $J_f$ is the branch's Jacobian (its table of partial derivatives), and $I$ is the **identity matrix**: ones on the diagonal, zeros elsewhere, so that $Ig = g$.

### First-Principles Mechanism & Misconceptions

#### Why the shortcut helps with depth

Stack 20 copies of $f(h) = 0.1h$. The chain rule multiplies one factor per layer:

| Design | Gradient at the input |
| --- | --- |
| Plain | $0.1^{20} = 10^{-20}$ |
| Residual | $1.1^{20} \approx 6.73$ |

Expanding a product such as $(1+a)(1+b)$ gives $1 + a + b + ab$. The leading **1** is a route that skips every branch, so small branch derivatives cannot erase it.

There is a second benefit. If a branch outputs zero, the block simply passes its input through. Extra blocks therefore only need to learn a **correction** to what they received. The original ResNet paper (He et al., 2015) reported that a plain 56-layer network had *higher training error* than a plain 20-layer one. That is not overfitting, since the deeper network fit even the training data worse. Residual networks removed this problem in their experiments.

#### Boundaries of the residual model

- **A path is not a guarantee.** If $f'(x) = -1$, then $1 + f'(x) = 0$ and the two paths cancel.
- **Explosion is still possible.** With $f(h) = 0.5h$ over 50 layers, the factor is $1.5^{50} \approx 6.4 \times 10^8$.
- **Shapes must match.** If the branch changes the channel count or image size, the shortcut needs its own transformation, usually a $1\times1$ convolution (a filter covering one pixel position that mixes channels).

#### Misconception 1: "BatchNorm and LayerNorm average over the same axes"

> [!question] Predict  
> You feed one particular example through each layer in train mode, then replace the *other* examples in its batch. Whose output for your example can change?

> [!check]- Answer & Why  
> **Refute:** only BatchNorm's can change. A feature value of 3 in the batch $\{1,3,3,9\}$ becomes $-\tfrac13$. The same 3 in the batch $\{3,5,5,11\}$ (mean 6, std 3) becomes $-1$.
>
> **Repair:** BatchNorm groups values **across examples**, so batchmates affect each other. LayerNorm groups values **within one example**, so batchmates are irrelevant.

#### Train mode versus eval mode

A prediction should not depend on which other inputs happen to arrive with it. So BatchNorm keeps **running statistics**: a slowly updated average of the means and variances seen during training.

|  | Train mode | Eval mode |
| --- | --- | --- |
| BatchNorm uses | this batch's mean and variance | stored running values |
| BatchNorm updates storage | yes | no |
| LayerNorm uses | this example's mean and variance | the same |

PyTorch updates with `running = 0.9 * running + 0.1 * batch_value`, starting from mean 0 and variance 1. (BatchNorm calls the 0.1 `momentum`; it is unrelated to optimizer momentum.)

For feature A after **one** batch:

- Running mean: $0.9(0) + 0.1(4) = 0.4$
- Running variance: $0.9(1) + 0.1(12) = 2.1$

The 12 is $36/3$. PyTorch normalizes the batch by dividing by $N$, but stores the variance estimate that divides by $N-1$.

In eval mode the value 9 now becomes $(9-0.4)/\sqrt{2.1} \approx 5.93$, compared with $1.67$ in train mode. The stored values have not yet caught up with the data.

#### Run it: check the hand work

```python
import torch
from torch import nn

X = torch.tensor([[1., 5.], [3., 7.], [3., 7.], [9., 13.]])

def normalize(x, dim):
    mu = x.mean(dim=dim, keepdim=True)
    var = x.var(dim=dim, correction=0, keepdim=True)  # divide by N
    return (x - mu) / torch.sqrt(var + 1e-5)

bn = nn.BatchNorm1d(2)   # new modules start in train mode
ln = nn.LayerNorm(2)

assert torch.allclose(bn(X), normalize(X, dim=0), atol=1e-5)
assert torch.allclose(ln(X), normalize(X, dim=1), atol=1e-5)
assert torch.allclose(bn.running_mean, torch.tensor([0.4, 0.8]))
assert torch.allclose(bn.running_var, torch.tensor([2.1, 2.1]))

bn.eval()
assert abs(bn(X)[3, 0].item() - 5.9345) < 1e-3

def input_gradient(residual, depth=20, w=0.1):
    x = torch.tensor(1.0, requires_grad=True)
    h = x
    for _ in range(depth):
        branch = w * h
        h = h + branch if residual else branch
    h.backward()
    return x.grad.item()

assert abs(input_gradient(False) / 1e-20 - 1) < 1e-4
assert abs(input_gradient(True) - 1.1**20) < 1e-4
print("all checks passed")
```

#### Boundaries of normalization

- **Tiny batches hurt BatchNorm.** Statistics from a few examples are noisy. With two examples per feature, only −1, 0 and +1 survive. With one, `BatchNorm1d` raises an error in train mode.
- **Image batches differ slightly.** `BatchNorm2d` also averages over height and width, so it has more numbers per channel. They come from the same few images, though, and are often similar to each other.
- **Why BatchNorm helps is still debated.** The original paper credited reduced "internal covariate shift" (changing input distributions between layers). Later work (Santurkar et al., 2018) challenged that explanation. What it computes is certain; the full reason it speeds training is not.

#### Misconception 2: "Residual connections help mainly by adding parameters"

> [!question] Predict  
> A block is `nn.Linear(8, 8)` followed by ReLU, where ReLU$(z) = \max(0, z)$. How many parameters do you add by changing `return out` to `return x + out`?

> [!check]- Answer & Why  
> **Refute: zero.** Both versions have $8 \times 8$ weights plus 8 biases, for 72 parameters. Addition has nothing to learn.
>
> **Repair:** the benefit comes from changing the **computation graph**. There is now a route from output to input whose local derivative is 1. A $1\times1$ shortcut used to fix a shape mismatch does add parameters, but that is not the source of the basic benefit.

#### Putting them together: a residual convolution block

```python
class ResidualBlock(nn.Module):
    def __init__(self, c_in, c_out, stride=1):
        super().__init__()
        # bias=False: BatchNorm subtracts the mean, then has its own shift
        self.conv1 = nn.Conv2d(c_in, c_out, 3, stride, 1, bias=False)
        self.bn1 = nn.BatchNorm2d(c_out)
        self.conv2 = nn.Conv2d(c_out, c_out, 3, 1, 1, bias=False)
        self.bn2 = nn.BatchNorm2d(c_out)
        if stride == 1 and c_in == c_out:
            self.shortcut = nn.Identity()      # returns x unchanged
        else:
            self.shortcut = nn.Sequential(
                nn.Conv2d(c_in, c_out, 1, stride, bias=False),
                nn.BatchNorm2d(c_out))

    def forward(self, x):
        out = torch.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        return torch.relu(out + self.shortcut(x))

block = ResidualBlock(16, 32, stride=2)
assert block(torch.randn(4, 16, 32, 32)).shape == (4, 32, 16, 16)
```

This follows the original ResNet design. Its final ReLU sits **after** the addition, so even the shortcut's gradient is blocked wherever the sum is negative. A later variant (He et al., 2016) moves normalization and ReLU inside the branch to leave the shortcut clean.

### Contrasting Cases

#### Normalization

| Case | Statistics come from | Depends on batchmates? | Train and eval differ? |
| --- | --- | --- | --- |
| BatchNorm | each feature or channel, across the batch | Yes, in train mode | Yes |
| LayerNorm | each example's own values | No | No |
| **Non-example:** standardizing the dataset once before training | the whole training set, computed once | No | No |

The non-example prepares **inputs**. It is not a layer and does not recompute anything for hidden values as the weights change.

One more contrast: LayerNorm gives $(1,3,3,9)$ and $(2,6,6,18)$ the same output (ignoring $\varepsilon$). Use it knowing that it discards an example's overall scale and offset.

#### Shortcuts

| Design | Derivative along the shortcut, per block | Over 20 blocks |
| --- | --- | --- |
| $y = x + f(x)$ | 1 | 1 |
| $y = x + f(\text{Norm}(x))$ | 1; the norm is only in the branch | 1 |
| **Non-example:** $y = 0.5\,(x + f(x))$ | 0.5 | about $10^{-6}$ |

The non-example still contains an addition, but it repeatedly shrinks the direct route. The useful property is an **unobstructed** path, not the presence of a plus sign.

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> Derive $dy/dx$ for $y = x + f(x)$. Explain where each term comes from, and give one case where the gradient still vanishes.

> [!check]- Answer & Why  
> $dy/dx = 1 + f'(x)$. The value $x$ reaches $y$ by two paths, and derivatives over multiple paths are **added**. The shortcut contributes 1 and the branch contributes $f'(x)$. If $f'(x) = -1$, they cancel. The shortcut preserves a route, but does not guarantee a nonzero total.

> [!question] 2. Discrimination  
> An image tensor has shape `(8, 16, 32, 32)`. For `BatchNorm2d(16)` and `LayerNorm([16, 32, 32])` in train mode, how many means does each compute, and over how many numbers each?

> [!check]- Answer & Why
>
> - **BatchNorm2d:** 16 means (one per channel), each over $8 \times 32 \times 32 = 8192$ numbers.
> - **LayerNorm:** 8 means (one per image), each over $16 \times 32 \times 32 = 16384$ numbers.
>
> BatchNorm keeps the channel axis separate. LayerNorm, as specified here, keeps the example axis separate. Note that LayerNorm's learned $\gamma$ and $\beta$ have shape `(16, 32, 32)`, one pair per element, while its means are one per image.

> [!question] 3. Novel transfer  
> A deployed image classifier containing BatchNorm gives different scores for the same photo depending on which other photos are in the request. Name the likely cause and the fix. Would `torch.no_grad()` alone solve it?

> [!check]- Answer & Why  
> The model is probably still in **train mode**, so it normalizes with the current request's statistics. Call `model.eval()`.
>
> `no_grad()` alone does not solve it: it stops gradient recording but does not change layer behavior. Train mode would also keep altering the running statistics, so reload the trained checkpoint if they may have been contaminated.

> [!question] 4. Spiral link: reductions and broadcasting (ch01.it02)  
> `X` has shape `(4, 2)`. What goes wrong with `X - X.mean(dim=1)`, and how do you fix it? Why would a square tensor be more dangerous?

> [!check]- Answer & Why  
> `X.mean(dim=1)` has shape `(4,)`. Broadcasting aligns **trailing** axes, comparing 2 with 4, so it raises an error. Use `keepdim=True` to get shape `(4, 1)`.
>
> For a square `(4, 4)` tensor, the shape `(4,)` broadcasts without error, but subtracts row means along columns. The code runs and gives wrong values.

> [!question] 5. Spiral link: signal propagation (ch04.it01)  
> Suppose $x$ has variance 1, and each of 4 residual blocks adds a branch output with variance 1 that is independent of its input. What is the final variance? What does this suggest about deep residual networks?

> [!check]- Answer & Why  
> Variances of independent quantities add: $1 + 4(1) = 5$. The shortcut keeps the old signal while each branch adds to it, so scale can grow with depth. Normalization and careful initialization help control this. Independence is a simplifying assumption; real branch outputs are generally related to their inputs.

### Retention Anchors

**Primitives**

- Normalize: subtract the mean, divide by $\sqrt{\sigma^2+\varepsilon}$, then apply learned $\gamma$ and $\beta$.
- BatchNorm: one set of statistics **per feature or channel, across examples**.
- LayerNorm: one set of statistics **per example**, over its named trailing axes.
- Residual connection: $y = x + f(x)$.

**Causal edges**

- BatchNorm uses batch statistics → outputs depend on batchmates → tiny batches are unreliable.
- BatchNorm stores running statistics → `train()` and `eval()` behave differently.
- Addition copies the upstream gradient → the shortcut bypasses the branch's derivatives.
- Anything placed on the shortcut → also multiplies the direct gradient.

**Refuted misconceptions**

- ✗ "BatchNorm and LayerNorm use the same axes." They group different numbers.
- ✗ "Residual connections work by adding parameters." Plain addition adds none.
- ✗ "A residual connection makes vanishing or exploding gradients impossible." It gives a direct path, but paths can cancel and products can still grow.
