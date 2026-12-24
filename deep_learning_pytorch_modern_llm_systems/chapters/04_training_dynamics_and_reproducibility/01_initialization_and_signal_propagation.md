## Initialization and Signal Propagation

### Advance Organizer

**Where this fits.** You can build a multilayer network and run the training loop. Chapter 4 asks why training succeeds, fails or repeats. This first unit looks at the moment **before step 1**, when you choose the starting weights.

**The problem.** A deep network passes numbers through many layers. If each layer shrinks or stretches them a little, ten layers compound the effect.

**Two refreshers.**

- From ch03.it05: an `nn.Module` holds parameters, a `DataLoader` supplies mini-batches, and the loop runs forward, loss, zero, backward, step.
- From ch00.it12: a statistic computed from a finite random sample is an estimate, so it scatters around the expected value.

**Terms used here.**

| Term | Plain meaning |
| --- | --- |
| Initialization | The rule that picks the weights before training |
| RMS ("spread" in this unit) | Root mean square: square every number, average, take the square root |
| Fan-in $n_{in}$ | How many inputs one unit adds up |
| Fan-out $n_{out}$ | How many next-layer units one value feeds |
| Probe loss | A test loss, `sum(output * random_numbers)`, that sends a backward signal of RMS about 1 into the last layer |

> [!question] Entry Prediction  
> Three networks each have ten ReLU layers of width 512, no biases, and inputs with RMS 1. Weights are random with mean 0. Only their standard deviation differs: **0.03125**, **0.0625** or **0.125**.
>
> 1. Roughly what is the output RMS of each network at layer 10?
> 2. With the probe loss, is the backward signal at the input bigger or smaller than at layer 10?
>
> Write down six guesses before opening the answer.

> [!check]- Answer & Why  
> Output RMS is about **0.001**, **1** and **1000**. The backward signal at the input is also about 0.001, 1 and 1000 times the signal at layer 10.
>
> Each layer **multiplies** the spread by a factor, here about 0.5, 1 or 2. Multiplying ten times gives $0.5^{10}$, $1^{10}$ or $2^{10}$. If you guessed changes like "a few times smaller", you were probably adding effects instead of multiplying them.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Put a page through a photocopier set to 50%, then copy the copy, ten times. The image ends at $1/1024$ of its size. At 200% it ends 1024 times larger. Only 100% preserves it.

A layer is a noisier copier. Its "zoom setting" comes from the width, the weight scale and the activation function.

#### Step 2: One unit, two inputs

Take $z = w_1h_1 + w_2h_2$. Squaring gives:

$$
z^2 = w_1^2h_1^2 + w_2^2h_2^2 + 2w_1w_2h_1h_2
$$

Now average over random weights. Each weight has mean 0 and variance $\sigma^2$, and the two are independent of each other and of the inputs.

- $w_1^2$ averages to $\sigma^2$, and so does $w_2^2$.
- $w_1w_2$ averages to $0 \times 0 = 0$, so the **cross term disappears**.

So the average of $z^2$ is $\sigma^2(h_1^2 + h_2^2)$. With $n$ inputs it is $n\,\sigma^2 \times (\text{mean square of the inputs})$.

#### Step 3: Worked example, width 512, std 0.03125

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Before activation | $512 \times 0.03125^2 \times 1 = 0.5$ | 512 independent terms add, and the input mean square is 1 |
| 2. After ReLU | $0.5 / 2 = 0.25$ | $z$ is equally likely positive or negative, and ReLU zeroes the negative half of the squared mass |
| 3. Layer 1 RMS | $\sqrt{0.25} = 0.5$ | RMS is the square root of mean square |
| 4. Layer 2 | $512 \times 0.03125^2 \times 0.25 / 2 = 0.0625$, so RMS 0.25 | Layer 1's output is layer 2's input |
| 5. Layer 10 | RMS $= 0.5^{10} \approx 0.00098$ | The same factor applies each time |

#### Step 4: Faded example

> [!question] Fill the gaps  
> Same network, but with std $= \sqrt{2/(512+512)} \approx 0.0442$.
>
> 1. $n\sigma^2 = \;?$
> 2. Mean-square factor per layer after ReLU $= \;?$
> 3. RMS factor per layer $= \;?$
> 4. Layer 10 RMS $= \;?$

> [!check]- Answer & Why
>
> 1. $512 \times 2/1024 = 1$.
> 2. $1/2$, because ReLU removes half the mean square.
> 3. $\sqrt{1/2} \approx 0.707$, because RMS is a square root.
> 4. $0.707^{10} = 1/32 \approx 0.031$.
>
> A simulation of this case gave 0.034. This scale is called **Xavier**. It preserves spread for a linear layer, but it does not make up for ReLU's halving.

#### Step 5: The abstract rule

Let $q_\ell$ be the mean square of layer $\ell$'s output. For ReLU with zero-mean, symmetrically distributed random weights:

$$
q_\ell = \frac{n_{in}\sigma^2}{2}\,q_{\ell-1}, \qquad r = \sqrt{\frac{n_{in}\sigma^2}{2}}
$$

Here $r$ is the RMS factor per layer. With equal widths and $q_0 = 1$, layer $\ell$ has RMS $r^\ell$. This compounding is **activation variance across depth**. Strictly, the quantity tracked is the mean square, because ReLU outputs do not have mean zero.

---

### First-Principles Mechanism & Misconceptions

#### The backward pass compounds too

Reverse mode sends a gradient from layer $\ell$ to layer $\ell-1$ like this:

$$
g_{\ell-1} = W_\ell^\top\,(\text{mask}_\ell \odot g_\ell)
$$

The mask is 1 where ReLU was active and 0 elsewhere, and $\odot$ means elementwise multiply. Each entry of $g_{\ell-1}$ adds $n_{out}$ terms, and about half are masked. Assuming the weights, mask and incoming gradient are roughly independent, the RMS factor is $\sqrt{n_{out}\sigma^2/2}$.

- A factor below 1, repeated, gives **vanishing gradients**: the signal shrinks geometrically.
- A factor above 1, repeated, gives **exploding gradients**: it grows geometrically.

#### See it

The vertical axes use a **log scale**: each grid line is 10 times the one below. A constant multiplying factor therefore looks like a straight line. Read the backward panel from right to left.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" font-family="sans-serif" font-size="12" role="img">  
<title>(svg_diagram) Forward and backward spread across ten layers at three scales</title>  
<rect width="640" height="330" fill="`#ffffff`" />  
<text x="185" y="22" text-anchor="middle" fill="#222" font-size="13">Forward: RMS of h_l</text>  
<line x1="60" y1="70" x2="310" y2="70" stroke="`#e0e0e0`" /><text x="54" y="74" text-anchor="end" fill="#555">1000</text>  
<line x1="60" y1="100" x2="310" y2="100" stroke="`#e0e0e0`" /><text x="54" y="104" text-anchor="end" fill="#555">100</text>  
<line x1="60" y1="130" x2="310" y2="130" stroke="`#e0e0e0`" /><text x="54" y="134" text-anchor="end" fill="#555">10</text>  
<line x1="60" y1="160" x2="310" y2="160" stroke="`#e0e0e0`" /><text x="54" y="164" text-anchor="end" fill="#555">1</text>  
<line x1="60" y1="190" x2="310" y2="190" stroke="`#e0e0e0`" /><text x="54" y="194" text-anchor="end" fill="#555">0.1</text>  
<line x1="60" y1="220" x2="310" y2="220" stroke="`#e0e0e0`" /><text x="54" y="224" text-anchor="end" fill="#555">0.01</text>  
<line x1="60" y1="250" x2="310" y2="250" stroke="`#e0e0e0`" /><text x="54" y="254" text-anchor="end" fill="#555">0.001</text>  
<text x="60" y="272" text-anchor="middle" fill="#555">0</text>  
<text x="110" y="272" text-anchor="middle" fill="#555">2</text>  
<text x="160" y="272" text-anchor="middle" fill="#555">4</text>  
<text x="210" y="272" text-anchor="middle" fill="#555">6</text>  
<text x="260" y="272" text-anchor="middle" fill="#555">8</text>  
<text x="310" y="272" text-anchor="middle" fill="#555">10</text>  
<text x="185" y="290" text-anchor="middle" fill="#555">layer l</text>  
<polyline points="60,160.0 85,169.0 110,177.7 135,186.5 160,196.2 185,205.5 210,215.2 235,223.4 260,232.8 285,242.1 310,250.6" fill="none" stroke="`#1f77b4`" stroke-width="2.5" />  
<polyline points="60,160.0 85,160.0 110,159.7 135,159.6 160,160.3 185,160.1 210,159.9 235,160.1 260,160.1 285,160.4 310,160.4" fill="none" stroke="`#2ca02c`" stroke-width="2.5" />  
<polyline points="60,160.0 85,151.0 110,142.1 135,133.7 160,124.7 185,115.7 210,106.4 235,97.1 260,89.9 285,81.5 310,72.6" fill="none" stroke="`#d62728`" stroke-width="2.5" />  
<text x="495" y="22" text-anchor="middle" fill="#222" font-size="13">Backward: RMS of dL/dh_l</text>  
<line x1="370" y1="70" x2="620" y2="70" stroke="`#e0e0e0`" /><text x="364" y="74" text-anchor="end" fill="#555">1000</text>  
<line x1="370" y1="100" x2="620" y2="100" stroke="`#e0e0e0`" /><text x="364" y="104" text-anchor="end" fill="#555">100</text>  
<line x1="370" y1="130" x2="620" y2="130" stroke="`#e0e0e0`" /><text x="364" y="134" text-anchor="end" fill="#555">10</text>  
<line x1="370" y1="160" x2="620" y2="160" stroke="`#e0e0e0`" /><text x="364" y="164" text-anchor="end" fill="#555">1</text>  
<line x1="370" y1="190" x2="620" y2="190" stroke="`#e0e0e0`" /><text x="364" y="194" text-anchor="end" fill="#555">0.1</text>  
<line x1="370" y1="220" x2="620" y2="220" stroke="`#e0e0e0`" /><text x="364" y="224" text-anchor="end" fill="#555">0.01</text>  
<line x1="370" y1="250" x2="620" y2="250" stroke="`#e0e0e0`" /><text x="364" y="254" text-anchor="end" fill="#555">0.001</text>  
<text x="370" y="272" text-anchor="middle" fill="#555">0</text>  
<text x="420" y="272" text-anchor="middle" fill="#555">2</text>  
<text x="470" y="272" text-anchor="middle" fill="#555">4</text>  
<text x="520" y="272" text-anchor="middle" fill="#555">6</text>  
<text x="570" y="272" text-anchor="middle" fill="#555">8</text>  
<text x="620" y="272" text-anchor="middle" fill="#555">10</text>  
<text x="495" y="290" text-anchor="middle" fill="#555">layer l</text>  
<polyline points="370,250.0 395,241.0 420,232.1 445,223.2 470,214.1 495,205.1 520,196.1 545,187.2 570,177.9 595,168.9 620,160.0" fill="none" stroke="`#1f77b4`" stroke-width="2.5" />  
<polyline points="370,160.4 395,160.5 420,160.4 445,160.2 470,160.1 495,160.2 520,160.3 545,160.2 570,160.2 595,160.0 620,160.0" fill="none" stroke="`#2ca02c`" stroke-width="2.5" />  
<polyline points="370,70.3 395,79.3 420,88.2 445,97.1 470,106.0 495,114.9 520,124.1 545,133.3 570,142.1 595,151.1 620,160.0" fill="none" stroke="`#d62728`" stroke-width="2.5" />  
<line x1="70" y1="313" x2="92" y2="313" stroke="`#1f77b4`" stroke-width="3" /><text x="98" y="317" fill="#222">std 0.03125 (half He)</text>  
<line x1="270" y1="313" x2="292" y2="313" stroke="`#2ca02c`" stroke-width="3" /><text x="298" y="317" fill="#222">std 0.0625 (He)</text>  
<line x1="470" y1="313" x2="492" y2="313" stroke="`#d62728`" stroke-width="3" /><text x="498" y="317" fill="#222">std 0.125 (double He)</text>  
</svg>

The plotted values come from a NumPy 32-bit float simulation of this setup.

#### Run it yourself in PyTorch

`retain_grad()` asks PyTorch to keep `.grad` on an in-between (non-leaf) tensor.

```python
import math, torch
import matplotlib.pyplot as plt

torch.manual_seed(0)
n, depth, B = 512, 10, 1024          # width, layers, batch size

def rms(t):
    return t.pow(2).mean().sqrt().item()

def measure(std):
    Ws = [(torch.randn(n, n) * std).requires_grad_() for _ in range(depth)]
    h = [torch.randn(B, n).requires_grad_()]
    for W in Ws:
        h.append(torch.relu(h[-1] @ W.T))    # (B,n) @ (n,n) -> (B,n)
    for t in h[1:]:
        t.retain_grad()
    (h[-1] * torch.randn(B, n)).sum().backward()   # probe loss
    return [rms(t) for t in h], [rms(t.grad) for t in h]

he = math.sqrt(2 / n)
results = {m: measure(m * he) for m in (0.5, 1.0, 2.0)}

fig, axes = plt.subplots(1, 2, figsize=(10, 4))
for m, (fwd, bwd) in results.items():
    axes[0].semilogy(range(depth + 1), fwd, marker="o", label=f"{m} x He")
    axes[1].semilogy(range(depth + 1), bwd, marker="o", label=f"{m} x He")
axes[0].set_title("forward RMS"); axes[1].set_title("backward RMS")
for ax in axes:
    ax.set_xlabel("layer"); ax.legend()
plt.show()

assert results[0.5][0][-1] < 0.002 and results[0.5][1][0] < 0.002
assert 0.7 < results[1.0][0][-1] < 1.4
assert results[2.0][0][-1] > 300 and results[2.0][1][0] > 300
```

#### Why weight gradients are small or large at every layer

A weight gradient combines the layer's **input** (from the forward pass) with the gradient **arriving at its output** (from the backward pass).

```mermaid
flowchart LR
  A["Forward side of layer l<br/>input spread follows r^(l-1)"] --> C["Weight gradient of layer l<br/>follows r^(l-1) x r^(10-l) = r^9"]
  B["Backward side of layer l<br/>arriving spread follows r^(10-l)"] --> C
  C --> D["Same factor at every layer<br/>r = 0.5 gives 1/512<br/>r = 2 gives 512"]
```

So in this equal-width, bias-free ReLU network with a probe loss, "vanishing" does **not** mean that only the early weights get tiny gradients. All ten do.

#### Xavier and He scaling

| Name | Weight variance $\sigma^2$ | Designed for |
| --- | --- | --- |
| **Xavier** | $\dfrac{2}{n_{in}+n_{out}}$ | Linear layers, or tanh near zero where $\tanh(z)\approx z$ |
| **He** (also called Kaiming) | $\dfrac{2}{n_{in}}$ | ReLU: the extra 2 cancels the halving |

Forward preservation wants a variance based on $n_{in}$. Backward preservation wants one based on $n_{out}$. Xavier compromises between them. The He formula shown is the forward (`fan_in`) version.

In PyTorch these are `nn.init.xavier_normal_` and `nn.init.kaiming_normal_(w, nonlinearity="relu")`. A linear layer stores its weight with shape `(out_features, in_features)`.

#### Misconception 1: "All-zero weights are a neutral start"

> [!question] Predict  
> Inputs are $x=(1,2)$. Two ReLU hidden units feed one linear output, $y = v_1h_1 + v_2h_2$. **All six weights are 0.** The loss is $\tfrac12(y-3.5)^2$. Which weights receive a nonzero gradient?

> [!check]- Answer & Why  
> **None.** Both $h_i$ are 0, so each output-weight gradient $(y-3.5)h_i$ is 0. The gradient reaching each hidden unit is $(y-3.5)v_i = 0$, so the hidden-weight gradients are 0 too. Every later step repeats this exactly.

**Refute, even for nonzero constants.** Set all six weights to 0.5 and use learning rate 0.1:

| Quantity | Unit 1 | Unit 2 |
| --- | --- | --- |
| $h_i = 0.5(1) + 0.5(2)$ | 1.5 | 1.5 |
| $y = 1.5$, so $dy = y - 3.5 = -2$ |  |  |
| Gradient of $v_i$: $dy \times h_i$ | −3 | −3 |
| Gradient at $h_i$: $dy \times v_i$ | −1 | −1 |
| Gradient of incoming weights | (−1, −2) | (−1, −2) |
| New incoming weights | (0.6, 0.7) | (0.6, 0.7) |
| New $v_i$ | 0.8 | 0.8 |

> [!question] Faded: do step 2  
> Compute $h_i$, $y$, and the new weights for both units. Do the units differ now?

> [!check]- Answer & Why  
> $h_i = 0.6 + 1.4 = 2.0$. Then $y = 0.8(2)+0.8(2) = 3.2$ and $dy = -0.3$.
>
> New $v_i = 0.8 + 0.1(0.6) = 0.86$. The gradient at $h_i$ is $-0.3 \times 0.8 = -0.24$, so the new incoming weights are $(0.624, 0.748)$ for **both** units.
>
> They are still identical. The two weights inside one unit differ because the two inputs differ, but the two **units** remain copies. Equal values and equal gradients produce equal updates.

**Repair.** You need **symmetry breaking**: give interchangeable units different starting weights, normally by drawing them at random. Then they compute different things and receive different gradients. Random weights can do this even when biases start at zero.

#### Misconception 2: "A poor start only slows training"

> [!question] Predict  
> A ten-hidden-layer ReLU classifier has 10 classes. You train it for 500 plain gradient-descent steps at 0, 0.5, 1 and 2 times He std. A uniform guess gives loss $\ln 10 \approx 2.303$. Which runs end below that?

> [!check]- Answer & Why  
> Only **1 times He**. Zero cannot move, 0.5 times barely moves within this budget, and 2 times blows up.

**Refute with a run.** The reference results below come from a NumPy simulation of the script that follows: width 128, no biases, learning rate 0.05.

| Scale | Loss at step 0 | Loss at step 500 | Largest first-layer gradient at step 0 |
| --- | --- | --- | --- |
| 0 | 2.303 | 2.303 | exactly 0 |
| 0.5 × He | 2.303 | 2.303 | about 0.00004 |
| 1 × He | 3.56 | 1.04 | about 0.05 |
| 2 × He | about 5400 | `nan` (not a number) | about 56 |

```python
import math, torch
from torch import nn

torch.manual_seed(0)
n = 128
X = torch.randn(20000, n)
Y = (X @ torch.randn(n, 10)).argmax(dim=1)     # a learnable 10-class rule

def train(mult):
    layers = []
    for _ in range(10):
        layers += [nn.Linear(n, n, bias=False), nn.ReLU()]
    layers.append(nn.Linear(n, 10, bias=False))
    model = nn.Sequential(*layers)             # runs the layers in order
    with torch.no_grad():
        for m in model:
            if isinstance(m, nn.Linear):
                m.weight.normal_(0.0, mult * math.sqrt(2 / m.in_features))
    opt = torch.optim.SGD(model.parameters(), lr=0.05)
    loss_fn = nn.CrossEntropyLoss()
    for step in range(501):
        i = torch.randint(0, len(X), (128,))
        loss = loss_fn(model(X[i]), Y[i])
        opt.zero_grad()
        loss.backward()
        if step % 100 == 0:
            g = model[0].weight.grad.abs().max().item()
            print(mult, step, loss.item(), g)
        opt.step()

for mult in (0, 0.5, 1, 2):
    train(mult)
```

**Repair.** Poor initialization can stall or break training. Zero weights here are a **permanent** stall. The 0.5 run shows a stall over 500 steps, which does not prove it could never escape.

#### Boundary conditions

The formulas are estimates that rest on these assumptions:

- **Independence.** Weights are independent of one another and of their inputs. This holds forward at initialization, is only approximate backward, and is not guaranteed after updates.
- **Weight distribution.** Weights have mean 0 and are symmetric around it.
- **Activation.** The factor ½ belongs to ReLU. Another activation needs another calculation.
- **Inputs and biases.** The numbers above assume input mean square 1 and no biases.
- **Width.** A finite layer scatters around the prediction.

---

### Contrasting Cases

All use width 512 and ten layers. Measured values come from the NumPy simulation.

| Case | Layer-10 forward RMS | Backward at input ÷ backward at output | Verdict |
| --- | --- | --- | --- |
| ReLU, He | 0.97 | 0.97 | Preserved |
| ReLU, Xavier | 0.034 | 0.033 | Shrinks, because the ReLU halving is not compensated |
| ReLU, std $1/\sqrt{3n}$ | 0.00012 | 0.00013 | Vanishes |
| tanh, std $1/\sqrt{n}$ | 0.23 | 0.27 | Drifts down slowly |
| tanh, std $5/\sqrt{n}$ | 0.91 | **193** | Forward looks stable, backward explodes |

**The third row matters in practice.** `nn.Linear` by default draws weights uniformly from $\pm 1/\sqrt{n_{in}}$, which has variance $1/(3n_{in})$. That gives $r=\sqrt{1/6}\approx 0.41$ in a plain ReLU stack. The default is **not** He-for-ReLU scaling.

**The last row is the warning.** tanh traps outputs between −1 and 1, so a flat forward curve can hide trouble. Outputs pinned near ±1 are called **saturated**. Always inspect both directions.

**Non-example of a good start:** set every weight to one constant chosen so the output RMS looks reasonable. The scale may pass, but every unit in a layer is a copy. Correct spread and broken symmetry are **separate** requirements.

---

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening it.

> [!question] 1. Mechanism recall  
> Derive the ReLU forward factor $n_{in}\sigma^2/2$. Explain where the cross terms go and where the ½ comes from. Then give the value of $\sigma^2$ that preserves mean square.

> [!check]- Answer & Why  
> For $z=\sum_k W_k h_k$, the mean of $z^2$ is a double sum of $E[W_kW_m]\,E[h_kh_m]$. When $k\ne m$, $E[W_kW_m]=0$ because the weights are independent with mean 0. The $n_{in}$ remaining terms give $n_{in}\sigma^2 q_{\ell-1}$.
>
> $z$ is symmetric around 0, and ReLU zeroes the negative half, so the mean square halves. Setting $n_{in}\sigma^2/2=1$ gives $\sigma^2 = 2/n_{in}$.

> [!question] 2. Discrimination  
> Two ReLU hidden units see the same inputs, and both are active. Which setups can make the units differ after one update?  
> (a) Identical incoming weights and identical outgoing weights.  
> (b) Identical incoming weights and different outgoing weights.  
> (c) Every weight zero.

> [!check]- Answer & Why  
> **Only (b).** Its two $h_i$ start equal, but the gradient at each is $dy \times v_i$, and the $v_i$ differ. With nonzero $dy$ and inputs, the incoming weights get different updates.
>
> (a) preserves the copies. (c) has no gradient at all. This assumes $dy \neq 0$.

> [!question] 3. Novel transfer  
> A bias-free ten-layer ReLU network has width 1024, inputs of RMS 1, and every weight std set to 0.02. Find $r$ and the layer-10 RMS. Say what happens to the gradients, then propose a std. Also give the Xavier std for a single layer with 784 inputs and 100 outputs.

> [!check]- Answer & Why  
> $r^2 = 1024 \times 0.02^2 / 2 = 0.2048$, so $r \approx 0.45$. Layer-10 RMS is $r^{10} \approx 0.00036$.
>
> With a probe loss, the backward signal at the input is also about 0.00036 of the top signal. Weight gradients scale as $r^9$, about 0.0008 of their He-case size.
>
> Use He: $\sqrt{2/1024} \approx 0.044$. A "small, safe-looking" constant such as 0.02 ignores width.
>
> Xavier for 784 → 100 is $\sqrt{2/884} \approx 0.048$.

> [!question] 4. Spiral link: reverse mode by hand, and estimators  
> (a) A ten-layer chain of scalars has $h_\ell = w_\ell h_{\ell-1}$, $h_0=1$, every $w_\ell = 0.5$, and loss $= h_{10}$. Find $\partial \mathcal{L}/\partial w_\ell$ for any layer $\ell$.  
> (b) At std 0.03125, theory predicts layer-10 RMS 0.000977 and a simulation gave 0.000955. Is the theory wrong?

> [!check]- Answer & Why  
> (a) The local input is $h_{\ell-1} = 0.5^{\ell-1}$. The upstream gradient at $h_\ell$ is $0.5^{10-\ell}$. Their product is $0.5^9 = 1/512$ for **every** layer. Forward and backward factors combine exactly as in the diagram.
>
> (b) No. The theory gives an expected value over random weights. One network is one finite draw, so its measured spread is an estimate that scatters around that value. A larger batch does not remove the randomness of that one weight draw. Wider layers reduce it.

---

### Retention Anchors

**Primitives**

- Spread = RMS. Depth **multiplies** per-layer factors.
- ReLU forward factor: $\sqrt{n_{in}\sigma^2/2}$. Backward uses $n_{out}$.
- Xavier: $\sigma^2 = 2/(n_{in}+n_{out})$. He: $\sigma^2 = 2/n_{in}$.

**Causal edges**

- Factor < 1 → repeated across depth → vanishing signal.
- Factor > 1 → repeated across depth → exploding signal.
- Identical units → identical gradients → identical updates.
- Random starting weights → symmetry broken.

**Refuted**

- "Zeros are neutral." They block learning in this ReLU network.
- "Bad initialization is only slower." It can stall or blow up training.
- "A stable forward pass means healthy gradients." The saturated tanh case disproves it.

**Next:** with a sensible starting point, the next unit studies how the update rule uses these gradients.
