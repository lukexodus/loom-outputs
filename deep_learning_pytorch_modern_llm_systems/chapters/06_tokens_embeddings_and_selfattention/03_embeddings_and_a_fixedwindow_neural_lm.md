## Embeddings and a Fixed-Window Neural LM

### Advance Organizer

**Where you are.** In ch06.it02, a **bigram** model predicted the next token from only the one token before it. From ch03.it05 you know `nn.Module` (a container for a model and its trainable numbers), `DataLoader` (which serves mini-batches) and the validation loop.

**Problem solved.** One token of history is often too little: after `says`, is the next word `meow` or `woof`? We will show the model the last $n$ tokens and let it *learn* a list of numbers for each token.

**Symbols used throughout**

| Symbol | Meaning |
| --- | --- |
| $B$ | batch size: examples processed together |
| $n$ | window length: previous tokens the model sees |
| $V$ | vocabulary size: number of distinct tokens |
| $C$ | numbers stored per token |
| $H$ | width of the hidden layer |

> [!question] Entry Prediction  
> A model sees only the previous **2** tokens. Its training data contains these two sentences equally often:
>
> - `the cat quietly says meow .`
> - `the dog quietly says woof .`
>
> You train it for a very long time. What probability will it give `meow` after `the cat quietly says`: near 1, near 0.5, or does it depend on the model's size? Commit and give a reason.

> [!check]- Answer & Why  
> **Near 0.5.** The model receives only `quietly says`. Both sentences produce that same input, so it must produce the same output for both. A bigger model computes a more complicated function of the input, but it cannot recover `cat` from an input that does not contain it.

### Concrete-to-Abstract Model

#### 1. Grounded case: cut a sentence into windows

Take `the cat says meow .` with $n=2$. We add $n$ copies of `.` at the front as a start marker, so the first word also has a full window.

| Input window (2 tokens) | Target (next token) |
| --- | --- |
| `. .` | `the` |
| `. the` | `cat` |
| `the cat` | `says` |
| `cat says` | `meow` |
| `says meow` | `.` |

This is the **fixed context window**: every input has exactly $n$ tokens, and older tokens are dropped.

#### 2. Turn IDs into numbers: the embedding lookup table

A **token ID** is only a label. ID 6 is not "twice" ID 3. So we keep a table $E$ of shape $(V, C)$, with one row of $C$ trainable numbers per token. A token's row is its **embedding**, and fetching it is an **embedding lookup**.

With $C=2$:

| ID | token | row $E[\text{ID}]$ |
| --- | --- | --- |
| 0 | `cat` | $[0.5,\ -1.0]$ |
| 1 | `dog` | $[-0.5,\ 1.0]$ |
| 2 | `says` | $[1.0,\ 0.5]$ |

These are arbitrary values, like a random starting point. The window `cat says` is the IDs `[0, 2]`. Lookup returns rows 0 and 2, with shape $(2, 2)$. Laying them end to end (**concatenating**) gives

$$
x = [\underbrace{0.5,\ -1.0}_{\text{slot 0: cat}},\ \underbrace{1.0,\ 0.5}_{\text{slot 1: says}}]
$$

Each slot has a fixed place in $x$, so the next layer has separate weights for "`cat` two tokens back" and "`cat` one token back". Order is preserved.

#### 3. The whole path, with shapes

```mermaid
flowchart LR
    I["ids (B, n), whole numbers"] --> L["row lookup"]
    E["table E (V, C), trainable"] --> L
    L --> Em["e (B, n, C)"]
    Em --> X["x (B, n*C), concatenated"]
    X --> H["h = tanh of affine (B, H)"]
    H --> Z["logits z (B, V)"]
    Z --> Loss["cross-entropy, one scalar"]
    Y["targets (B,)"] --> Loss
```

- **Lookup** is integer indexing from ch01.it01. `E[ids]` has shape `ids.shape + (C,)`.
- **Hidden layer:** an affine layer followed by `tanh`, an activation that squashes each number into $(-1, 1)$.
- **Logits:** one raw score per vocabulary token. Softmax turns them into next-token probabilities.

This design follows the neural probabilistic language model of Bengio and colleagues (2003).

#### 4. Invariant

For any history $t_1, \dots, t_L$ with $L \ge n$:

$$
P(\text{next} \mid t_1, \dots, t_L) = f_\theta(t_{L-n+1}, \dots, t_L)
$$

Here $\theta$ means all trainable numbers. **Two histories with the same last $n$ tokens get the same prediction.**

The boundary applies to one forward pass. During training, text outside one window can still shape $\theta$ through *other* examples. It cannot tell the model which history it is looking at now.

#### Why not count windows, as with bigrams?

A count table needs one row per possible window, which is $V^n$ rows, and a never-seen window has no counts. The neural model takes only $n \cdot C$ input numbers, and it reuses a token's row wherever that token appears. This *can* help it handle unseen windows, though it does not guarantee correct answers for them.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: one forward and backward pass by hand

To keep the arithmetic small, use $V=5$ (`cat`, `dog`, `says`, `meow`, `woof`, with IDs 0 to 4), no hidden layer, and no bias: $z = xW$. The weights $W$ have shape $(4, 5)$:

| input number | cat | dog | says | meow | woof |
| --- | --- | --- | --- | --- | --- |
| $x_0$ (slot 0) | 0 | 0 | 0 | 1 | 0 |
| $x_1$ (slot 0) | 0 | 0 | 0 | 0 | 1 |
| $x_2$ (slot 1) | 0 | 0 | 0 | 1 | 1 |
| $x_3$ (slot 1) | 0 | 0 | 0 | 0 | 0 |

The input is `cat says` and the target is `meow`.

**Step 1: logits.** Each column of $W$ says how to build one score.

$$
z = [0,\ 0,\ 0,\ \underbrace{0.5 + 1.0}_{1.5},\ \underbrace{-1.0 + 1.0}_{0}]
$$

**Step 2: softmax.** Exponentiate, then divide by the sum. The exponentials are $[1, 1, 1, 4.4817, 1]$ with sum $8.4817$.

$$
p = [0.1179,\ 0.1179,\ 0.1179,\ 0.5284,\ 0.1179]
$$

**Step 3: loss.** $L = -\ln 0.5284 = 0.6379$.

**Step 4: gradient at the logits.** Use $p - y$, where $y$ is 1 at the target and 0 elsewhere.

$$
p - y = [0.1179,\ 0.1179,\ 0.1179,\ -0.4716,\ 0.1179]
$$

**Step 5: gradient at $x$.** By the vector-Jacobian product, $\nabla_x L = (p-y)W^\top$, with shapes $(1,5)(5,4) \to (1,4)$. Each input collects the error from the scores it feeds:

$$
\nabla_x L = [-0.4716,\ 0.1179,\ \underbrace{-0.4716+0.1179}_{-0.3537},\ 0]
$$

**Step 6: send it back to the table.** $x$ is a rearranged copy of two rows, so cut the gradient into the same two pieces.

| row of $E$ | gradient | why |
| --- | --- | --- |
| `cat` | $[-0.4716,\ 0.1179]$ | used in slot 0 |
| `says` | $[-0.3537,\ 0]$ | used in slot 1 |
| `dog`, `meow`, `woof` | $[0,\ 0]$ | not in the window |

`meow` was the target, yet its **input row** gets nothing. Being predicted and being read as input are different jobs.

**Step 7: update.** Use gradient descent with $\eta = 1$ (large, so the change is visible), updating only $E$.

- `cat` becomes $[0.9716,\ -1.1179]$.
- `says` becomes $[1.3537,\ 0.5]$.
- The `meow` logit rises to $2.3253$ and `woof` to $0.2358$.
- $P(\text{meow})$ rises from $0.528$ to $0.706$, and the loss falls to $0.349$.

The table learned from the prediction error.

#### Faded Example: your turn

> [!question] Faded step  
> Use the **original** $E$ and $W$. The input is `dog says` and the target is `woof`. You may use $e^{0.5} = 1.6487$ and $e^{2} = 7.3891$.
>
> 1. Find $x$ and $z$.
> 2. Find $P(\text{woof})$ and the loss.
> 3. Which rows of $E$ get gradient, and what are the values?
> 4. Now put this example and the worked one in a batch with **mean** loss. What is the gradient of the `says` row?

> [!check]- Answer & Why
>
> 1. $x = [-0.5,\ 1.0,\ 1.0,\ 0.5]$ and $z = [0, 0, 0, 0.5, 2.0]$.
> 2. The exponential sum is $3 + 1.6487 + 7.3891 = 12.0378$, so $P(\text{woof}) = 0.6138$ and $L = 0.488$.
> 3. $p - y = [0.0831, 0.0831, 0.0831, 0.1370, -0.3862]$. The `dog` row gets $[0.1370,\ -0.3862]$. The `says` row gets $[0.1370 - 0.3862,\ 0] = [-0.2492,\ 0]$. All other rows get zero.
> 4. $(-0.3537 + -0.2492)/2 = -0.3015$, so the gradient is $[-0.3015,\ 0]$.
>
> **Why add, then halve?** `says` influences the batch loss along two paths, one per example, and contributions along multiple paths are summed. Mean reduction scales each example's loss by $1/2$.

#### Runnable experiment: how the window limits the loss

Now $V=8$, with a hidden layer and four sentences. The training loop is the ch03.it04 cycle: forward, loss, zero, backward, step.

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import TensorDataset, DataLoader

words = [".", "the", "cat", "dog", "says", "quietly", "meow", "woof"]
stoi = {w: i for i, w in enumerate(words)}   # token -> ID
V = len(words)
sentences = [
    "the cat says meow .",
    "the dog says woof .",
    "the cat quietly says meow .",
    "the dog quietly says woof .",
]

def make_windows(n):
    X, Y = [], []
    for s in sentences:                       # windows never cross sentences
        ids = [stoi["."]] * n + [stoi[w] for w in s.split()]
        for t in range(n, len(ids)):
            X.append(ids[t - n:t])            # the n tokens before t
            Y.append(ids[t])                  # the token at t
    return torch.tensor(X), torch.tensor(Y)   # (N, n), (N,)

class WindowLM(nn.Module):
    def __init__(self, V, n, C=8, H=32):
        super().__init__()
        self.n = n
        self.emb = nn.Embedding(V, C)         # the table E: (V, C)
        self.hidden = nn.Linear(n * C, H)
        self.out = nn.Linear(H, V)

    def forward(self, ids):                   # (B, n), int64
        B, n = ids.shape
        assert n == self.n
        e = self.emb(ids)                     # (B, n, C)
        x = e.view(B, -1)                     # (B, n*C)
        h = torch.tanh(self.hidden(x))        # (B, H)
        return self.out(h)                    # (B, V) logits

def train(n, seed=0, epochs=300):
    torch.manual_seed(seed)
    X, Y = make_windows(n)
    loader = DataLoader(TensorDataset(X, Y), batch_size=8, shuffle=True)
    model = WindowLM(V, n)
    opt = torch.optim.AdamW(model.parameters(), lr=0.01, weight_decay=0.0)
    model.train()
    for _ in range(epochs):
        for xb, yb in loader:
            loss = F.cross_entropy(model(xb), yb)  # takes logits, not probabilities
            opt.zero_grad()
            loss.backward()
            opt.step()
    model.eval()
    with torch.no_grad():
        full = F.cross_entropy(model(X), Y).item()
    return model, full

@torch.no_grad()
def p_next(model, prefix):
    ids = [stoi["."]] * model.n + [stoi[w] for w in prefix.split()]
    logits = model(torch.tensor([ids[-model.n:]]))  # keep only the window
    return F.softmax(logits, dim=-1)[0]

for n, ambiguous in [(1, 12), (2, 10), (3, 8)]:
    model, loss = train(n)
    floor = ambiguous * math.log(2) / len(make_windows(n)[1])
    a = p_next(model, "the cat quietly says")[stoi["meow"]]
    b = p_next(model, "the dog quietly says")[stoi["meow"]]
    print(f"n={n} loss={loss:.4f} floor={floor:.4f} cat={a:.3f} dog={b:.3f}")
```

Output from a CPU run with PyTorch 2.5.1 (your last digits may differ):

```text
n=1 loss=0.3797 floor=0.3781 cat=0.486 dog=0.486
n=2 loss=0.3176 floor=0.3151 cat=0.494 dog=0.494
n=3 loss=0.2557 floor=0.2521 cat=1.000 dog=0.000
```

`cat` and `dog` are $P(\text{meow})$ after each animal's `quietly says`.

#### Reading the floor

If two examples have the **same window** but different targets, the model must give both the same probabilities. With a 50/50 split, the best it can do is 0.5 each, costing $-\ln 0.5 = \ln 2$ per example.

There are 22 targets in total. Some are unpredictable at any $n$ here (`cat` or `dog`; `says` or `quietly`). The others become predictable as the window grows. So the floor drops but never reaches zero.

With $n=1$, the model has the same information as your bigram baseline.

This toy has no validation split on purpose: it tests what the window can express, not generalization. On real text, hold out whole documents and run the ch03.it05 validation loop.

#### Misconception Repair 1: "A table lookup cannot receive gradients"

A **one-hot vector** is all zeros except a single 1 at the token's ID. Multiplying it by $E$ selects that row:

$$
[0,\ 0,\ 1,\ 0,\ 0] \; E = E[2]
$$

So **lookup equals one-hot times matrix**. In batched shapes, $(B,n,V) \times (V,C) \to (B,n,C)$. It is an ordinary matrix product, so it has an ordinary gradient. Lookup skips building the one-hot vectors and multiplying by all those zeros.

```python
torch.manual_seed(0)
E = torch.randn(5, 2, requires_grad=True)
ids = torch.tensor([[0, 2], [1, 2]])             # ID 2 appears twice

by_lookup = E[ids]
by_onehot = F.one_hot(ids, num_classes=5).float() @ E
assert torch.allclose(by_lookup, by_onehot)

by_lookup.sum().backward()
assert E.grad.tolist() == [[1., 1.], [1., 1.], [2., 2.], [0., 0.], [0., 0.]]
```

**Boundary conditions**

- The gradient goes to the **table values**. The integer IDs get no gradient, because you cannot nudge ID 2 to ID 2.01.
- "Zero gradient" does not always mean "unchanged". Weight decay, or momentum left over from earlier batches, can still move a row that is absent from the current batch.

#### Misconception Repair 2: "Embeddings are hand-written word definitions"

Nobody writes the rows. `nn.Embedding` fills them with random numbers, and training changes them. Train twice with different seeds:

```python
for seed in (0, 1):
    m, loss = train(3, seed=seed)
    row = m.emb.weight[stoi["cat"], :3].detach()
    p = p_next(m, "the cat quietly says")[stoi["meow"]]
    print(f"seed={seed} loss={loss:.4f} "
          f"cat_row={[round(v, 2) for v in row.tolist()]} p_meow={p:.4f}")
```

```text
seed=0 loss=0.2557 cat_row=[-1.36, -1.55, 0.93] p_meow=0.9996
seed=1 loss=0.2544 cat_row=[-0.51, -1.82, 0.83] p_meow=0.9996
```

The `cat` rows differ (first 3 of 8 numbers shown), while the behavior agrees.

**Why:** a coordinate has no preassigned meaning. If you swap columns 0 and 1 of $E$, and also swap the matching input weights of the hidden layer in every slot, the logits are unchanged apart from rounding. "Column 0 means animal" is therefore not built into the model. Trained rows can carry useful structure, but you would have to test for it.

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] Gate 1: Causal explanation  
> A colleague's $n=2$ model gives 0.5 for `meow` after `the cat quietly says`. They propose $C=512$, $H=4096$ and 100 times more epochs. Will it work? Explain the cause.

> [!check]- Answer & Why  
> **No.** The input is the IDs for `quietly says` for both animals. The same input through the same parameters gives the same output. $C$, $H$ and epochs change the function or how well it is fitted, not what goes into it. Here, $n \ge 3$ lets the animal into the window.

> [!question] Gate 2: Shapes and gradients  
> $B=32$, $n=5$, $V=1000$, $C=16$, $H=128$.
>
> 1. Give the shapes of `ids`, `e`, `x`, `h`, the logits, the loss and `emb.weight.grad`.
> 2. After one backward pass from cleared gradients, at most how many rows of that gradient are nonzero?

> [!check]- Answer & Why
>
> 1. `ids` $(32,5)$; `e` $(32,5,16)$; `x` $(32,80)$; `h` $(32,128)$; logits $(32,1000)$; loss is a scalar, shape $()$; the table gradient is $(1000,16)$.
> 2. **At most 160** ($32 \times 5$ lookups), and fewer if tokens repeat. A gradient always has its variable's shape, but rows that were never looked up hold zeros.

> [!question] Gate 3: Write it and prove the boundary  
> Your inputs are now longer histories of shape $(B,T)$ with $T \ge n$. Write `forward_history(model, history)` that returns $(B,V)$ logits, plus an assert-based test showing that tokens before the window cannot affect them.

> [!check]- Answer & Why
>
> 
>
```python
def forward_history(model, history):          # (B, T)
    ids = history[:, -model.n:]               # (B, n): the last n
    e = model.emb(ids)                        # (B, n, C)
    x = e.view(ids.shape[0], -1)              # (B, n*C)
    return model.out(torch.tanh(model.hidden(x)))

model, _ = train(3)
a = torch.randint(0, V, (4, 10))
b = a.clone()
b[:, :-3] = (b[:, :-3] + 1) % V               # change ALL older tokens
assert torch.equal(forward_history(model, a), forward_history(model, b))
```
>
> **Why it works:** slicing discards the older tokens before any computation. The `clone()` matters, because without it `b` would be the same tensor as `a` and the test would prove nothing. Changing every older token makes this a real test of the boundary.

> [!question] Gate 4: Transfer  
> A code completer uses $n=8$. It must choose `)` or `]`, and the matching opening bracket is 20 tokens back. In two equally common training cases, the last 8 tokens are identical but the openers differ. What is the best average loss on these cases? Would a window of 20 solve bracket matching in general?

> [!check]- Answer & Why  
> The model must give both cases the same probabilities, so the best is 0.5 each, for an average loss of $\ln 2 \approx 0.693$.
>
> A window that reaches the opener makes it *visible* in this case (it must cover all 20 positions back), though training still has to learn to use it. It does not solve the general problem: for any fixed $n$, code can place the opener farther back. A larger $n$ also makes the first layer's weight matrix, of shape $(n \cdot C, H)$ in math layout, grow with $n$.

### Retention Anchors

**Core primitives**

- **Embedding table** $E$ $(V,C)$: one trainable row per token ID.
- **Lookup = one-hot times $E$**, computed without the wasted multiplications.
- **Fixed context window:** the input is exactly the last $n$ IDs.

**Causal chain**

$$
(B,n) \xrightarrow{\text{lookup}} (B,n,C) \xrightarrow{\text{concatenate}} (B,nC) \to (B,H) \to (B,V) \to \text{loss}
$$

- Gradients flow back into the rows that were **used**.
- Repeated uses of a row **add** their gradients.
- Concatenation keeps each position in its own slot.

**Boundary conditions**

- Same last $n$ tokens means same prediction, whatever came earlier.
- More width or training cannot restore information missing from the input.
- A larger window helps only when the extra tokens carry useful information, and the model must still learn to use them.
- Embedding coordinates have no built-in meanings.
