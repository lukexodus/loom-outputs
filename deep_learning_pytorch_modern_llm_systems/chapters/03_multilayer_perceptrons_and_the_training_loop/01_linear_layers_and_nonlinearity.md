## Linear Layers and Nonlinearity

### Advance Organizer

You can already build a computation graph and get gradients from it. This unit asks **which function** that graph should compute.

| You already have | This unit adds | Next |
| --- | --- | --- |
| Models, losses, gradients, autograd | The basic building blocks of a neural network | Outputs for choosing among classes |

**The problem:** a model that only multiplies inputs by numbers and adds them up cannot express some very simple rules. Stacking more of those steps does not help. One small operation placed between them does.

**Two refreshers.**

- **Batched matrix multiplication:** `X @ W` with shapes `(N, d) @ (d, h)` gives `(N, h)`, the same as `einsum("nd,dh->nh", X, W)`.
- **The learning problem:** choose a model's adjustable numbers to make the loss small, and hope the result also works on inputs it has not seen (generalization).

**Words used below.**

- A **weight** is a number that multiplies an input.
- A **bias** is a constant added afterwards. This is a different meaning from the bias of an estimator.
- A **layer** is one processing step that turns a list of numbers into another list of numbers.

> [!question] Entry Prediction  
> A hallway light has two switches. It is **on** when exactly one switch is up, and off when both are down or both are up.
>
> You build a model from weighted sums only: multiply, add a constant, and feed the result into another weighted sum, as many times as you like. Can some stack of these reproduce the light's behavior exactly?
>
> **(a)** Yes, with 2 layers. **(b)** Yes, but it needs many layers. **(c)** No, never.
>
> Commit to a letter and one reason before reading on.

> [!check]- Answer & Why  
> **(c).** Any stack of weighted sums can be rewritten as a single weighted sum, and a single weighted sum cannot produce this pattern. You will prove both claims below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete rule

Code a switch as `0` (down) or `1` (up), and the light as `0` (off) or `1` (on). This rule is called **XOR** ("exclusive or": one or the other, but not both).

| $x_1$ | $x_2$ | light $y$ |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

#### Step 2 (worked): try one weighted sum

The model is $\hat y = w_1x_1 + w_2x_2 + b$. Demand that it match every row, one row at a time.

1. Row $(0,0)$ gives $b = 0$.
2. Row $(1,0)$ gives $w_1 + b = 1$, so $w_1 = 1$.
3. Row $(0,1)$ gives $w_2 + b = 1$, so $w_2 = 1$.
4. Row $(1,1)$ now predicts $1 + 1 + 0 = 2$, but the target is $0$.

The first three rows **force** every value, and the fourth contradicts them. No choice of weights works.

#### Step 3 (worked): stack two weighted sums

Perhaps two layers can do it. The first layer makes two in-between numbers, $z_1$ and $z_2$. The second combines them.

$$
z_1 = x_1 + x_2 \qquad z_2 = x_1 + x_2 - 1 \qquad \hat y = z_1 - 2z_2
$$

Substitute and distribute:

$$
\hat y = (x_1+x_2) - 2(x_1+x_2-1) = -x_1 - x_2 + 2
$$

The two layers turned into **one** weighted sum, with $w_1=-1$, $w_2=-1$ and $b=2$. Its outputs are `2, 1, 1, 0`. Only the first row is wrong.

#### Step 4 (worked): bend the middle

Keep every number the same. Change one thing: before the second layer sees $z_1$ and $z_2$, replace any negative value with $0$.

That operation is called **ReLU** ("rectified linear unit"):

$$
\text{ReLU}(z) = \max(0, z)
$$

So $h_1 = \text{ReLU}(z_1)$, $h_2 = \text{ReLU}(z_2)$, and $\hat y = h_1 - 2h_2$.

| $(x_1,x_2)$ | $(z_1,z_2)$ | $(h_1,h_2)$ after ReLU | $\hat y = h_1 - 2h_2$ | target |
| --- | --- | --- | --- | --- |
| (0,0) | (0, **−1**) | (0, **0**) | 0 | 0 |
| (0,1) | (1, 0) | (1, 0) | 1 | 1 |
| (1,0) | (1, 0) | (1, 0) | 1 | 1 |
| (1,1) | (2, 1) | (2, 1) | 0 | 0 |

All four rows match. ReLU changed exactly **one** value in the whole table, the bold $-1$, and that was enough.

#### Step 5: see what the middle layer did

**XOR before and after the hidden layer (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300" role="img">  
<title>XOR in input space and hidden space (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="300" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="120" y="24" text-anchor="middle" font-weight="bold">Input space: no line works</text>  
<text x="455" y="24" text-anchor="middle" font-weight="bold">Hidden space: one line works</text>  
<line x1="60" y1="240" x2="230" y2="240" stroke="`#555555`" />  
<line x1="60" y1="240" x2="60" y2="80" stroke="`#555555`" />  
<text x="235" y="244">x1</text>  
<text x="52" y="72">x2</text>  
<rect x="53" y="233" width="14" height="14" fill="`#ffffff`" stroke="`#c2410c`" stroke-width="3" />  
<circle cx="180" cy="240" r="8" fill="`#1d4ed8`" />  
<circle cx="60" cy="120" r="8" fill="`#1d4ed8`" />  
<rect x="173" y="113" width="14" height="14" fill="`#ffffff`" stroke="`#c2410c`" stroke-width="3" />  
<text x="60" y="263" text-anchor="middle">(0,0)</text>  
<text x="180" y="263" text-anchor="middle">(1,0)</text>  
<text x="74" y="116">(0,1)</text>  
<text x="194" y="116">(1,1)</text>  
<line x1="340" y1="240" x2="580" y2="240" stroke="`#555555`" />  
<line x1="340" y1="240" x2="340" y2="80" stroke="`#555555`" />  
<text x="583" y="244">h1</text>  
<text x="332" y="72">h2</text>  
<line x1="395" y1="240" x2="582" y2="146.5" stroke="`#111111`" stroke-width="2" stroke-dasharray="6 4" />  
<rect x="333" y="233" width="14" height="14" fill="`#ffffff`" stroke="`#c2410c`" stroke-width="3" />  
<circle cx="450" cy="240" r="8" fill="`#1d4ed8`" />  
<rect x="553" y="123" width="14" height="14" fill="`#ffffff`" stroke="`#c2410c`" stroke-width="3" />  
<text x="346" y="222">from (0,0)</text>  
<text x="450" y="263" text-anchor="middle">from (0,1) and (1,0)</text>  
<text x="545" y="112" text-anchor="middle">from (1,1)</text>  
<text x="480" y="177">h1 − 2·h2 = 0.5</text>  
<circle cx="190" cy="286" r="6" fill="`#1d4ed8`" />  
<text x="202" y="290">light on</text>  
<rect x="330" y="280" width="12" height="12" fill="`#ffffff`" stroke="`#c2410c`" stroke-width="3" />  
<text x="350" y="290">light off</text>  
</g>  
</svg>

The first layer plus ReLU **moved the points**. The two "on" inputs landed on the same spot, and now one straight line separates on from off.

The in-between list $(h_1, h_2)$ is called a **hidden representation**: a new description of the input that the network computes for its own later use. It is "hidden" because the data table has columns for inputs and targets, but none for $h$.

#### Step 6: the abstract rule

An **affine layer** is a weighted sum plus a bias, computed for several outputs at once:

$$
f(x) = xW + b
$$

| Object | Shape |
| --- | --- |
| input batch $X$ | `(N, d_in)` |
| weights $W$ | `(d_in, d_out)` |
| bias $b$ | `(d_out,)`, broadcast over the `N` rows |
| output | `(N, d_out)` |

Strictly, "linear" means no bias, and "affine" allows one. Deep learning code and papers usually say "linear layer" for both.

An **activation function** is a nonlinear function placed after a layer, here applied to each number separately. "Nonlinear" means its graph is not a single straight line. ReLU has a corner at $0$.

A **multilayer perceptron (MLP)** is a stack of affine layers with activation functions between them:

```mermaid
flowchart LR
    X["Input X<br/>(N, 2)"] --> A1["Affine layer 1<br/>X W1 + b1"]
    A1 --> Z["Z<br/>(N, 2)"]
    Z --> R["ReLU on each entry<br/>max(0, z)"]
    R --> H["Hidden representation H<br/>(N, 2)"]
    H --> A2["Affine layer 2<br/>H W2 + b2"]
    A2 --> Y["Output<br/>(N, 1)"]
```

#### Run it

```python
import torch

X = torch.tensor([[0., 0.], [0., 1.], [1., 0.], [1., 1.]])  # (4, 2)
y = torch.tensor([[0.], [1.], [1.], [0.]])                  # (4, 1)

W1 = torch.tensor([[1., 1.], [1., 1.]])   # (2, 2)
b1 = torch.tensor([0., -1.])              # (2,)
W2 = torch.tensor([[1.], [-2.]])          # (2, 1)
b2 = torch.tensor([0.])                   # (1,)

# With ReLU between the layers: solves XOR
H = torch.relu(X @ W1 + b1)               # (4, 2)
assert torch.equal(H @ W2 + b2, y)

# Without ReLU: two layers equal one layer
two_layers = (X @ W1 + b1) @ W2 + b2
W = W1 @ W2                               # (2, 1)
b = b1 @ W2 + b2                          # (1,)
assert torch.equal(two_layers, X @ W + b)
print(two_layers.flatten().tolist())      # [2.0, 1.0, 1.0, 0.0]
```

#### Faded example: your turn on the last step

> [!question] Flip the light  
> Keep the same hidden layer. You now want the output to be `1` when the switches **match** and `0` when they differ. Find $v_1, v_2, c$ in $\hat y = v_1h_1 + v_2h_2 + c$.
>
> The three distinct hidden points and their new targets are:
>
> - $(0,0) \to 1$, so $c = \_\_$
> - $(1,0) \to 0$, so $v_1 = \_\_$
> - $(2,1) \to 1$, so $v_2 = \_\_$

> [!check]- Answer & Why  
> $c = 1$. Then $v_1 + 1 = 0$ gives $v_1 = -1$. Then $2(-1) + v_2 + 1 = 1$ gives $v_2 = 2$.
>
> **Why it works:** the hidden layer had already arranged the points so that a weighted sum could finish the job. A different final rule needed only different final weights.

---

### First-Principles Mechanism & Misconceptions

#### Why affine layers collapse

Feed one affine layer into another and distribute:

$$
(xW_1 + b_1)W_2 + b_2 = x\underbrace{(W_1W_2)}_{W} + \underbrace{(b_1W_2 + b_2)}_{b}
$$

The result has the form $xW + b$ again. A third layer collapses into that, then a fourth, and so on. The argument uses only distributing and regrouping matrix products, so it holds for **any** weights and any compatible shapes.

#### Why one affine function cannot do XOR

An affine function has a midpoint property: its value halfway between two inputs is the average of its two values there.

The point $(0.5, 0.5)$ is halfway between $(0,0)$ and $(1,1)$, so the output there must be $(0+0)/2 = 0$. It is also halfway between $(0,1)$ and $(1,0)$, so it must be $(1+1)/2 = 1$. One input cannot have two outputs.

#### Why ReLU stops the collapse

The collapse needs to distribute $W_2$ across the sum from layer 1. ReLU sits in the way, and you cannot split it across a sum:

$$
\text{ReLU}(1 + (-1)) = 0 \quad\text{but}\quad \text{ReLU}(1) + \text{ReLU}(-1) = 1
$$

Which inputs get clipped depends on the input itself. So the network behaves like one affine function in one region and a different one in another.

#### Misconception 1: "More linear layers means a more powerful model"

> [!question] Predict  
> Model A is one affine layer. Model B is 100 affine layers with 1,000 numbers in each hidden list and no activations. Both take 2 inputs and give 1 output. Which can fit XOR better?

> [!check]- Answer & Why  
> **Refute:** neither is better. B has vastly more weights, but all of them collapse into one $W$ of shape `(2, 1)` and one $b$. Under mean squared error (the average of the squared misses), the best either can do on XOR is to predict $0.5$ for every row, for a loss of $0.25$.
>
> **Repair:** count the **functions** a model can express, not its weights. Depth adds expressive power when nonlinear activations separate the layers.
>
> **Boundary:** stacked affine layers express no more than one layer. They can express *less* if a middle list is too narrow, and gradient descent can behave differently on the stacked form.

#### Misconception 2: "An artificial neuron works like a brain cell"

One **artificial neuron** (also called a **unit**) is one output of a layer together with its activation:

$$
h_j = \text{ReLU}\Big(\sum_i x_i W_{ij} + b_j\Big)
$$

> [!question] Predict  
> A unit outputs $2.0$ on one input and $1.0$ on another. Does this mean a nerve cell in it fired twice as often, or that the network is imitating how a brain would process the input?

> [!check]- Answer & Why  
> **Refute:** $h_j$ is one number from a dot product, an addition and a max. Nothing fires and no time passes. Biological neurons communicate with brief pulses whose timing matters, and they do complex processing that this formula leaves out.
>
> **Repair:** the name records a historical inspiration. Reason about a unit as a **parameterized function**: its weights, its bias, its activation and its shapes. A claim about brains needs evidence from brains.

#### Boundary: "can represent" is not "will learn"

You have shown that weights solving XOR **exist**. That says nothing about whether gradient descent, starting somewhere else, reaches them.

Here is a starting point where it cannot. Both biases are $-5$, so both $z$ values are negative on all four inputs.

```python
W1 = torch.tensor([[1.0, 0.5], [0.5, 1.0]], requires_grad=True)
b1 = torch.tensor([-5.0, -5.0], requires_grad=True)
W2 = torch.tensor([[1.0], [-1.0]], requires_grad=True)
b2 = torch.tensor([0.0], requires_grad=True)

y_hat = torch.relu(X @ W1 + b1) @ W2 + b2   # H is all zeros
loss = ((y_hat - y) ** 2).mean()
loss.backward()

assert torch.all(W1.grad == 0)
assert torch.all(b1.grad == 0)
assert torch.all(W2.grad == 0)
assert b2.grad.item() == -1.0
```

Follow the local-times-upstream rule:

1. ReLU is flat for negative inputs, so its local derivative is $0$. Nothing reaches `W1` or `b1`.
2. `W2` multiplies hidden values that are all $0$, so its gradient is $0$ too.
3. Only `b2` can move. Changing `b2` leaves `H` at zero, so the next gradient has the same pattern.

Gradient descent can only push `b2` toward $0.5$. The loss heads to $0.25$, no better than a single affine layer, even though a zero-loss solution exists.

**A corner case.** At exactly $z = 0$, ReLU has no derivative. PyTorch uses $0$ there by convention.

**How far representation goes.** Results called *universal approximation theorems* say that a wide enough network with one hidden layer and a suitable activation can approximate any continuous function on a bounded region as closely as you like. These are statements about existence. They do not promise that training finds the weights, or that the result generalizes.

---

### Contrasting Cases

Rows 1 to 4 use the same weights as Step 4. Only the activation or its position changes. Row 5 uses new weights.

| Structure | Outputs for (0,0), (0,1), (1,0), (1,1) | Solves XOR? | Lesson |
| --- | --- | --- | --- |
| affine → affine | 2, 1, 1, 0 | No | Collapses to one layer |
| affine → **double it** → affine | 4, 2, 2, 0 | No | Non-example: doubling is linear, so it still collapses |
| affine → affine → ReLU | 2, 1, 1, 0 | No | ReLU is in the wrong place to reshape the points first |
| affine → **ReLU** → affine | 0, 1, 1, 0 | Yes | Nonlinearity **between** layers |
| affine → **square** → affine, with $z = x_1 - x_2$, $\hat y = z^2$ | 0, 1, 1, 0 | Yes | ReLU is not the only useful nonlinearity |

Row 3 cannot work with any weights. ReLU of one affine value would need that value to be exactly $1$ on the two "on" rows and at most $0$ on the two "off" rows. The midpoint property then requires the center to be both $1$ and at most $0$.

---

### Exit Check (Unassisted Production)

Close the sections above. Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Show from algebra that $(xW_1+b_1)W_2+b_2$ is a single affine layer. Name the new weights and bias. Then say which step fails if ReLU wraps the first layer.

> [!check]- Answer & Why  
> Distribute $W_2$: $xW_1W_2 + b_1W_2 + b_2$. So $W = W_1W_2$ and $b = b_1W_2 + b_2$.
>
> With $\text{ReLU}(xW_1+b_1)W_2$, you cannot distribute through ReLU, because in general $\text{ReLU}(a+c) \ne \text{ReLU}(a) + \text{ReLU}(c)$. No single $W$ and $b$ is guaranteed to reproduce it.

> [!question] 2. Discrimination  
> For each stack, answer two questions. Can it compute *anything* that one affine layer cannot? Can it solve XOR exactly?
>
> - **P:** affine → affine → affine
> - **Q:** affine → multiply by 3 → affine
> - **R:** affine → ReLU → affine
> - **S:** affine → affine → ReLU

> [!check]- Answer & Why
>
| Stack | Beyond one affine layer? | XOR? |
| --- | --- | --- |
| P | No | No |
| Q | No | No |
| R | Yes | Yes, with at least 2 hidden units |
| S | Yes | No |
>
> **S** is the trap. It is nonlinear (it can output $\max(0, x)$), but its two affine layers collapse first, leaving ReLU of a single affine value. Being nonlinear is necessary for XOR, not sufficient.

> [!question] 3. Novel transfer  
> Two sensors give any real numbers $a$ and $b$. Using one hidden layer with ReLU, choose $W_1, b_1, W_2, b_2$ so the network outputs the distance between the readings, $\lvert a - b\rvert$. State every shape. Then evaluate your network at $(0.5, 0.5)$ and compare it with the Step 4 network there.

> [!check]- Answer & Why  
> Use one unit for each direction of the difference: $h_1 = \text{ReLU}(a-b)$ and $h_2 = \text{ReLU}(b-a)$, then add them.
>
> $$
> W_1 = \begin{bmatrix}1 & -1\\ -1 & 1\end{bmatrix},\; b_1 = [0, 0],\; W_2 = \begin{bmatrix}1\\1\end{bmatrix},\; b_2 = [0]
> $$
>
> Shapes are `(2, 2)`, `(2,)`, `(2, 1)` and `(1,)`.
>
> **Why:** for any pair, one unit carries the size of the gap and the other is $0$.
>
> At $(0.5,0.5)$ this gives $0$. The Step 4 network gives $z = (1, 0)$, so it outputs $1$. Both fit all four XOR rows perfectly and still disagree between them. **The training rows alone do not decide how a model behaves elsewhere.**

> [!question] 4. Boundary  
> A classmate says: "My network is big enough to represent the answer, so if the loss stays high, gradient descent just needs more steps." Give a counterexample and its cause.

> [!check]- Answer & Why  
> Start the XOR network with both hidden biases at $-5$ and the other weights as in the script. Every hidden ReLU is off on every input, so `W1`, `b1` and `W2` receive zero gradient. More steps only adjust `b2`, and the loss approaches $0.25$, not $0$.
>
> **Cause:** representation is about which weights *exist*. Training depends on the gradients available from where you *are*.

> [!question] 5. Spiral link: shapes and the learning problem  
> (i) `X` is `(32, 5)`. A hidden layer has 8 units and the output has 3 numbers. Give the shapes of `W1`, `b1`, `H`, `W2`, `b2` and the output.
>
> (ii) A single affine layer has loss $0.25$ on the XOR training rows. Is this underfitting or overfitting?

> [!check]- Answer & Why  
> (i) `W1 (5, 8)`, `b1 (8,)`, `H (32, 8)`, `W2 (8, 3)`, `b2 (3,)`, output `(32, 3)`. The inner sizes of each matrix product must match, and the batch size `32` passes through.
>
> (ii) **Underfitting.** The model cannot match even the data it was fitted to, because its family of functions is too limited. More training or more copies of the same rows cannot fix that.

---

### Retention Anchors

**Primitives**

- **Affine layer:** $xW + b$, mapping `(N, d_in)` to `(N, d_out)`.
- **Activation function:** a nonlinearity between layers, for example $\text{ReLU}(z)=\max(0,z)$.
- **Hidden representation:** the computed in-between description of the input.

**Causal edges**

- Affine into affine → one affine (because matrix products distribute and regroup).
- Nonlinearity between layers → the collapse is blocked → points can be rearranged → a final affine layer can separate them.
- ReLU off on every input → zero gradient behind it → those weights do not move.

**Refuted**

- ~~Stacking linear layers adds expressive power.~~ It never does without nonlinearity between them.
- ~~An artificial neuron works like a brain cell.~~ It is a parameterized function with a borrowed name.
- ~~If a network can represent it, training will find it.~~ Existence and reachability are separate claims.
