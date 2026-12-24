## Convolution Shapes, Channels, and Pooling

*Every shape, parameter count, and pixel span in this unit was checked in PyTorch 2.15.0 on a CPU.*

### Advance Organizer

**Goal.** Before you create a three-layer CNN (convolutional neural network), you will be able to work out on paper:

1. the shape of every layer's output,
2. the number of learned values (**parameters**) in every layer,
3. how large a patch of the input can affect one output number.

**Prerequisite refreshers**

- **Convolution (ch05.it01):** a small grid of weights, called a **kernel**, slides over the input, and the same weights take a dot product at every position.
- **`nn.Module` (ch03.it05):** a class that registers its layers' parameters, so `model.parameters()` can list them.
- **Named shapes (ch01.it01):** a batch of images has shape `(N, C, H, W)`, meaning number of images, channels, height, width.

**When this procedure applies:** a single chain of convolution and pooling layers, each feeding the next.

**The order of ideas.** We need output length first, because you cannot count shapes without it. Channels come next, then pooling. Receptive field comes last, because it builds on kernel size and step size.

> [!question] Entry Prediction  
> You run this code. What is `y.shape`, and how many weights (not counting biases) does `conv` hold?
>
> 
>
```python
conv = nn.Conv2d(3, 8, kernel_size=3)   # 3 channels in, 8 channels out
y = conv(torch.zeros(2, 3, 32, 32))
```

> [!check]- Answer & Why  
> `y.shape` is `(2, 8, 30, 30)`, and there are **216** weights.
>
> - The height and width shrink to 30 because a window of width 3 has only 30 places to start along a length of 32.
> - "3×3" describes only the window's height and width. The kernel also covers all 3 input channels, so it has $3\times3\times3=27$ weights. There are 8 such kernels: $8\times27=216$.
>
> If you guessed 9 weights, Step 2 repairs that.

### Conceptual Why + Worked Example

#### Step 1: Padding and stride (one channel, one direction)

Take the input `[2, 5, 1, 4, 3]` (length 5) and a window of width 3.

Two settings control where the window goes:

- **Padding** $p$: the number of zeros added to **each** end.
- **Stride** $s$: how many places the window moves each time.

| Setting | Padded input | Windows | Output length |
| --- | --- | --- | --- |
| $p=0, s=1$ | `2 5 1 4 3` | `251`, `514`, `143` | 3 |
| $p=1, s=1$ | `0 2 5 1 4 3 0` | `025`, `251`, `514`, `143`, `430` | 5 |
| $p=1, s=2$ | `0 2 5 1 4 3 0` | `025`, `514`, `430` | 3 |

**Why the formula works.** After padding, the length is $n+2p$. A window of width $k$ can start no later than position $n+2p-k$, counting from 0. Starts are $0, s, 2s, \dots$. Count how many whole steps fit, then add 1 for the starting position:

$$
n_{\text{out}}=\left\lfloor\frac{n+2p-k}{s}\right\rfloor+1
$$

$\lfloor\ \rfloor$ means "round down", because a window that only partly fits is not used. For images, apply the formula to height and to width **separately**.

> [!question] Checkpoint 1  
> Input length 8, $k=3$, $p=1$, $s=2$. What is the output length? Is any padded position never read?

> [!check]- Answer & Why  
> $\lfloor (8+2-3)/2\rfloor+1=\lfloor 3.5\rfloor+1=4$.
>
> The padded length is 10 (positions 0 to 9). Windows start at 0, 2, 4, 6, so the last one covers 6, 7, 8. Position 9 is never read. Rounding down is this discarding of a leftover.

#### Step 2: Input and output channels

A **channel** is one full grid of numbers. A color image has 3 (red, green, blue). Deeper layers can have many, and each output grid is also called a **feature map**.

**Concrete case:** 2 input channels, window width 3, at one position.

|  | Values under window | Weights for output A | Weights for output B |
| --- | --- | --- | --- |
| Input channel 1 | `[1, 2, 0]` | `[1, 0, -1]` | `[0, 1, 0]` |
| Input channel 2 | `[3, 1, 1]` | `[0, 2, 1]` | `[-1, 0, 0]` |
| Bias |  | 1 | 0 |

- Output A: channel 1 gives $1$, channel 2 gives $3$. Total $1+3+1=\mathbf{5}$.
- Output B: channel 1 gives $2$, channel 2 gives $-3$. Total $2-3+0=\mathbf{-1}$.

**The principle:**

- One output channel uses **one kernel slice per input channel**, adds all those dot products, then adds one bias.
- Each output channel has its **own** set of weights.

So a kernel for a `Conv2d` layer has $C_{\text{in}}\times k\times k$ weights, and:

$$
\text{parameters}=C_{\text{out}}\,(C_{\text{in}}\,k^2)+C_{\text{out}}
$$

The last term is the biases. $H$ and $W$ do not appear, because the same weights are reused at every position. PyTorch stores the weights with shape `(C_out, C_in, k, k)`.

> [!question] Checkpoint 2  
> For `nn.Conv2d(8, 16, kernel_size=3)`, give the weight shape and total parameter count. Then give the count if the images become twice as wide.

> [!check]- Answer & Why  
> Weight shape `(16, 8, 3, 3)`, so $16\times8\times9=1152$ weights, plus 16 biases, for **1168**. Wider images leave it at 1168. A wider image gives more window positions, not more weights.

#### Step 3: Pooling

**Pooling** shrinks each feature map by summarizing small windows with a fixed rule. **Max pooling** keeps the largest value. **Average pooling** takes the mean. Here the windows are 2×2 with stride 2:

```text
input (4×4)        max pool     average pool
1 3 | 2 0
4 2 | 1 1          4  2         2.50  1.00
----+----          2  8         0.75  6.50
0 0 | 5 6
1 2 | 7 8
```

Three facts follow from the rule:

- **Pooling learns nothing.** "Take the maximum" has no weights and no bias, so `list(nn.MaxPool2d(2).parameters())` is `[]`.
- **It works on each channel separately**, so $C$ is unchanged.
- **Its output size uses the Step 1 formula.** In `nn.MaxPool2d(2)` the window is 2 and the stride defaults to 2. (`Conv2d` stride defaults to 1.)

> [!question] Checkpoint 3  
> What do `nn.MaxPool2d(2)` outputs look like for an input of shape `(4, 16, 7, 7)`? How many parameters are used?

> [!check]- Answer & Why  
> `(4, 16, 3, 3)` with **0** parameters. $\lfloor(7-2)/2\rfloor+1=3$. The 7th row and column are never read. Batch size and channel count pass through unchanged.

#### Step 4: Receptive field

The **receptive field** of an output number is the region of the original input that can affect it.

**Concrete case:** two layers, each of width 3, stride 1. One final output reads 3 middle values. Each of those reads 3 input values, and their windows overlap. Together they cover **5** inputs.

**Paths from input to one output (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 230" width="100%" role="img">  
<title>Receptive field of two width-3 layers, with path counts (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.2" fill="none">  
<path d="M160 60L220 120M220 60L220 120M280 60L220 120M220 60L280 120M280 60L280 120M340 60L280 120M280 60L340 120M340 60L340 120M400 60L340 120M220 120L280 180M280 120L280 180M340 120L280 180" />  
<circle cx="160" cy="55" r="9" /><circle cx="220" cy="55" r="9" /><circle cx="280" cy="55" r="9" /><circle cx="340" cy="55" r="9" /><circle cx="400" cy="55" r="9" />  
<circle cx="220" cy="120" r="9" /><circle cx="280" cy="120" r="9" /><circle cx="340" cy="120" r="9" />  
<circle cx="280" cy="185" r="9" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="160" y="30">1</text><text x="220" y="30">2</text><text x="280" y="30">3</text><text x="340" y="30">2</text><text x="400" y="30">1</text>  
<text x="60" y="30">paths</text><text x="60" y="60">input</text><text x="60" y="125">middle</text><text x="60" y="190">output</text>  
</g>  
</svg>

**General recipe.** Track two numbers while moving from the input toward the output:

- $r$: receptive field width, starting at 1,
- $j$ (the "jump"): how many input pixels separate two neighboring positions at the current layer, starting at 1.

For each convolution **or pooling** layer, update in this order:

$$
r_{\text{new}}=r+(k-1)\,j \qquad\qquad j_{\text{new}}=j\times s
$$

**Why:** a new window spans $k$ neighboring positions. It reaches $k-1$ steps beyond the first one, and each step is $j$ input pixels. A stride then spreads the next layer's positions farther apart.

> [!question] Checkpoint 4  
> Apply the recipe to two width-3, stride-1 layers. Then change the first layer's stride to 2.

> [!check]- Answer & Why  
> Stride 1: $r=1+2\cdot1=3$, then $3+2\cdot1=\mathbf{5}$, matching the diagram.
>
> First stride 2: $r=3$ and $j=2$, then $3+2\cdot2=\mathbf{7}$. A stride does not widen its own layer's window. It widens what **later** layers see.

#### Full worked example: three convolution layers

`ReLU` is the activation function $\max(0,x)$. It changes values, not shapes, and has no parameters.

```mermaid
flowchart TD
    A["Input (N,3,32,32)"] -->|"conv1: 3→8, k3 s1 p1, then ReLU"| B["(N,8,32,32)"]
    B -->|"pool1: 2×2"| C["(N,8,16,16)"]
    C -->|"conv2: 8→16, k3 s1 p1, then ReLU"| D["(N,16,16,16)"]
    D -->|"pool2: 2×2"| E["(N,16,8,8)"]
    E -->|"conv3: 16→32, k3 s2 p1"| F["(N,32,4,4)"]
```

| Layer | Height = width | Parameters | $r$ | $j$ |
| --- | --- | --- | --- | --- |
| input | 32 |  | 1 | 1 |
| conv1 | $(32+2-3)/1+1=32$ | $8\cdot3\cdot9+8=224$ | $1+2\cdot1=3$ | 1 |
| pool1 | $(32-2)/2+1=16$ | 0 | $3+1\cdot1=4$ | 2 |
| conv2 | $(16+2-3)/1+1=16$ | $16\cdot8\cdot9+16=1168$ | $4+2\cdot2=8$ | 2 |
| pool2 | $(16-2)/2+1=8$ | 0 | $8+1\cdot2=10$ | 4 |
| conv3 | $\lfloor(8+2-3)/2\rfloor+1=4$ | $32\cdot16\cdot9+32=4640$ | $10+2\cdot4=18$ | 8 |

**Totals:** 6032 parameters, and a theoretical receptive field of **18×18** pixels.

**Why these choices give these shapes:** $k=3, p=1, s=1$ keeps height and width unchanged, so only pooling shrinks them in the first two blocks. The third layer shrinks by using stride 2.

Now confirm your paper work with code:

```python
import torch
from torch import nn

class SmallCNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.features = nn.Sequential(          # runs the layers in order
            nn.Conv2d(3, 8, kernel_size=3, padding=1), nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(8, 16, kernel_size=3, padding=1), nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(16, 32, kernel_size=3, stride=2, padding=1),
        )

    def forward(self, x):
        return self.features(x)

model = SmallCNN()
assert model(torch.zeros(2, 3, 32, 32)).shape == (2, 32, 4, 4)
assert sum(p.numel() for p in model.parameters()) == 6032
```

`numel()` means "number of elements". These layers behave the same in train and eval mode. Keep calling `model.eval()` for validation anyway, since layers such as dropout do change.

### Faded Example

Input is `(N, 1, 28, 28)`. The first row is done. Fill in the rest.

| Layer | Output shape | Parameters | $r$ | $j$ |
| --- | --- | --- | --- | --- |
| `Conv2d(1, 6, 5)` | `(N,6,24,24)` | $6\cdot1\cdot25+6=156$ | 5 | 1 |
| `MaxPool2d(2)` | ? | ? | ? | ? |
| `Conv2d(6, 16, 5)` | ? | ? | ? | ? |
| `MaxPool2d(2)` | ? | ? | ? | ? |
| `Conv2d(16, 32, 3, stride=2, padding=1)` | ? | ? | ? | ? |

> [!question] Fill the four missing rows  
> Also give the total parameter count. Write each substitution, not only the result.

> [!check]- Answer & Why
>
| Layer | Output shape | Parameters | $r$ | $j$ |
| --- | --- | --- | --- | --- |
| pool | `(N,6,12,12)` | 0 | $5+1\cdot1=6$ | 2 |
| conv | `(N,16,8,8)` | $16\cdot6\cdot25+16=2416$ | $6+4\cdot2=14$ | 2 |
| pool | `(N,16,4,4)` | 0 | $14+1\cdot2=16$ | 4 |
| conv | `(N,32,2,2)` | $32\cdot16\cdot9+32=4640$ | $16+2\cdot4=24$ | 8 |
>
> **Total: 7212.**
>
> - The second convolution has no padding, so $12-5+1=8$.
> - The last layer is $\lfloor(4+2-3)/2\rfloor+1=2$.
> - Its $C_{\text{in}}$ is 16, the previous convolution's $C_{\text{out}}$, because pooling leaves channels unchanged.

### Boundary Conditions & Failure Modes

#### The theoretical receptive field is an outer limit

In the diagram, the center input has 3 paths to the output and each edge input has 1. Add a third width-3 layer and the counts become `1, 3, 6, 7, 6, 3, 1`. If all weights are 1, these counts are exactly the input gradients (summing over paths):

```python
x = torch.zeros(1, 1, 11, requires_grad=True)
y = x
for _ in range(2):
    y = torch.nn.functional.conv1d(y, torch.ones(1, 1, 3))
y[0, 0, 3].backward()                 # the middle output
print(x.grad[0, 0].tolist())          # [0,0,0,1,2,3,2,1,0,0,0] as floats
```

Real weights differ from 1, so real influence differs from these counts. Luo and colleagues (2016) analyzed this and reported that influence inside the receptive field is asymptotically Gaussian (bell-shaped, in the limit of their analysis), and that the strongly influential region covers only part of the theoretical one. [arxiv](https://arxiv.org/pdf/1701.04128)

So "$r=18$" means **pixels outside an 18×18 patch cannot affect that output**. It does not mean all pixels inside matter equally.

#### Other places the procedure breaks

| Situation | What happens |
| --- | --- |
| Output near the image border | Part of its window lies on padding. In `SmallCNN`, the top-left output sees only 11×11 real pixels, not 18×18. |
| $(n+2p-k)$ not divisible by $s$ | Leftover rows or columns are skipped, with no error. |
| Kernel larger than the padded input | PyTorch raises a `RuntimeError`. |
| `padding="same"` (keep the input size) with stride above 1 | `Conv2d` raises a `ValueError`. |
| Changed `dilation` (gaps inside the kernel) or `groups` (channels split into separate sets) | The formulas here assume both are left at their default of 1. |

#### Pooling and small shifts

Max pooling ignores **some** small shifts, not all. With windows of width 2:

| Input | Output |
| --- | --- |
| `[0, 5, 0, 0]` | `[5, 0]` |
| `[5, 0, 0, 0]` (shifted left) | `[5, 0]`, unchanged |
| `[0, 0, 5, 0]` (shifted right) | `[0, 5]`, changed |

The second shift crossed a window boundary.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> Input is `(N, 4, 40, 56)`. For each layer give the output shape and parameter count. Then give the total parameters and the final receptive field.
>
> 
>
```python
net = nn.Sequential(
    nn.Conv2d(4, 10, 5, stride=2, padding=2), nn.ReLU(),
    nn.MaxPool2d(2),
    nn.Conv2d(10, 20, 3, padding=1, bias=False), nn.ReLU(),
    nn.Conv2d(20, 40, 3, stride=2),
)
```

> [!check]- Answer & Why
>
| Layer | Output shape | Parameters | $r$ | $j$ |
| --- | --- | --- | --- | --- |
| conv1 | `(N,10,20,28)` | $10\cdot4\cdot25+10=1010$ | 5 | 2 |
| pool | `(N,10,10,14)` | 0 | 7 | 4 |
| conv2 | `(N,20,10,14)` | $20\cdot10\cdot9=1800$ | 15 | 4 |
| conv3 | `(N,40,4,6)` | $40\cdot20\cdot9+40=7240$ | 23 | 8 |
>
> **Total 10050; receptive field 23×23.**
>
> - Height and width differ, so compute each one. For conv1: $\lfloor39/2\rfloor+1=20$ and $\lfloor55/2\rfloor+1=28$.
> - `bias=False` removes conv2's 20 bias values.
> - conv3 has no padding: $\lfloor7/2\rfloor+1=4$ and $\lfloor11/2\rfloor+1=6$.

> [!question] Transfer A: larger images  
> The same `net` now receives `(N, 4, 80, 112)`. Which changes: output shape, parameter count, receptive field?

> [!check]- Answer & Why  
> Only the output shape changes, to `(N,40,9,13)`. The sizes go 40×56, then 20×28, then 20×28, then 9×13. Parameters depend on channels and kernel size. Receptive field depends on kernel sizes and strides. Note that 9×13 is not simply double 4×6, because of the rounding and the missing padding.

> [!question] Transfer B: two small kernels or one large one  
> All layers have 16 channels in and 16 out, stride 1, with biases. Compare one 5×5 convolution with two stacked 3×3 convolutions: receptive field and parameters.

> [!check]- Answer & Why  
> Both have a receptive field of **5**: $1+4=5$ and $1+2+2=5$.
>
> One 5×5 layer has $16\cdot16\cdot25+16=6416$ parameters. Two 3×3 layers have $2\,(16\cdot16\cdot9+16)=4640$.
>
> Equal receptive field does not make them the same function or guarantee equal accuracy. These counts say nothing about accuracy.

> [!question] Transfer C: a shape error  
> Your images have shape `(2, 32, 32, 3)`, and `nn.Conv2d(3, 8, 3)` raises an error saying it got 32 channels. Why? How do you fix it?

> [!check]- Answer & Why  
> `Conv2d` reads a 4-D input as `(N, C, H, W)`, so it took the second axis, 32, as channels. Use `x.permute(0, 3, 1, 2)` to **reorder the axes**, giving `(2, 3, 32, 32)`. Do not use `reshape(2, 3, 32, 32)`: it produces the right shape but mixes up which numbers belong to which pixel and channel.

**Ready to move on** when you can solve the unassisted problem with no notes and explain why each parameter formula has no $H$ or $W$. The next unit, ch05.it03, implements `Conv2d` and compares it against an MLP.

### Retention Anchors

**Decision triggers**

| When you need | Use |
| --- | --- |
| Output height or width | $\lfloor(n+2p-k)/s\rfloor+1$, once per direction |
| Convolution parameters | $C_{\text{out}}C_{\text{in}}k^2 + C_{\text{out}}$ (drop the last term if `bias=False`) |
| Pooling parameters | 0 |
| Receptive field | $r \leftarrow r+(k-1)j$, **then** $j \leftarrow js$ |

**Invariants** (with the default settings used here)

- Each layer's $C_{\text{in}}$ equals the number of channels coming out of the layer before it.
- Pooling keeps $N$ and $C$.
- Image size changes shapes, not convolution parameter counts or theoretical receptive field width.

**Error traps**

- "A 3×3 convolution has 9 weights." That holds only for 1 channel in and 1 channel out, without bias.
- "Pooling learns which values to keep." Its rule is fixed.
- "Everything in the receptive field matters equally." The theoretical field is only the outer limit.
