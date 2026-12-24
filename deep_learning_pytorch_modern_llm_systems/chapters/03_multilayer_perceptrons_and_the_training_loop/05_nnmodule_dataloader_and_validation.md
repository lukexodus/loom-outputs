## nn.Module, DataLoader, and Validation

### Advance Organizer

**Where you are:** Chapter 3 (Multilayer Perceptrons and the Training Loop), unit 29 of 69.

**Refreshers:**

- **ch03.it04:** mini-batch SGD (stochastic gradient descent) repeats *forward → loss → zero gradients → backward → step* over shuffled batches, and one pass over the data is an epoch.
- **ch00.it02:** a class is a blueprint, and each instance keeps its own state in `self.something` attributes, usually set in `__init__`.

**The problem:** a hand-built MLP (multilayer perceptron: affine layers with activations between them) works, but you must track every weight tensor, cut every batch and write every measurement yourself. This unit hands those jobs to three tools.

| Job | Tool | New word, in plain terms |
| --- | --- | --- |
| Keep track of every trainable tensor | `nn.Module` | **Parameter registration:** the model records which tensors are trainable |
| Fetch examples and group them | `Dataset`, `DataLoader` | A Dataset returns *one* example; a DataLoader builds *batches* |
| Measure on data not used for updates | validation loop | Forward and loss only |

One more term: an **optimizer** is an object holding a list of tensors. For plain SGD, `opt.step()` does `p ← p − lr * p.grad` for each tensor `p` in that list, skipping any with no gradient. `opt.zero_grad()` clears the gradients of the same list.

### Entry Prediction

> [!question] Commit before reading on  
> A model stores its hidden layer in a plain Python list:
>
> 
>
```python
self.hidden = [nn.Linear(4, 8)]   # an affine layer: 4 numbers in, 8 out
self.out = nn.Linear(8, 3)
```
>
> `forward` uses both layers, and the optimizer is given `model.parameters()`. After one backward and one step:
>
> 1. How many numbers does `model.parameters()` contain: 27, 56, or 67?
> 2. Is the hidden weight's `.grad` still `None`?
> 3. Did the hidden weight change?

> [!check]- Answer & Why  
> **27; no, it has a gradient; no, it did not change.**  
> Autograd follows the *computation graph*, so the hidden weight receives a gradient. The optimizer follows the *registered parameter list*, which never saw the plain list. These are two separate bookkeeping systems.

### Concrete-to-Abstract Model

#### 1. The concrete case: a raw MLP

The network takes 4 features, makes 8 hidden values and outputs 3 class logits (raw scores before softmax). `B` is the batch size.

```python
import torch

W1 = (0.1 * torch.randn(4, 8)).requires_grad_()   # switch on gradient tracking
b1 = torch.zeros(8, requires_grad=True)
W2 = (0.1 * torch.randn(8, 3)).requires_grad_()
b2 = torch.zeros(3, requires_grad=True)
params = [W1, b1, W2, b2]                          # maintained by hand

def forward(x):                      # x: (B, 4)
    h = torch.relu(x @ W1 + b1)      # h: (B, 8)
    return h @ W2 + b2               # logits: (B, 3)
```

Count the trainable numbers: 4×8 + 8 + 8×3 + 3 = **67**. If you add a layer and forget to add it to `params`, nothing complains.

#### 2. The same network as a Module

`nn.Module` is PyTorch's base class for models and layers. `nn.Linear(in, out)` is a ready-made affine layer that creates its own weight and bias.

```python
from torch import nn

class MLP(nn.Module):
    def __init__(self, in_features, hidden, classes):
        super().__init__()                  # creates the empty registries; must be first
        self.hidden = nn.Linear(in_features, hidden)
        self.out = nn.Linear(hidden, classes)

    def forward(self, x):                   # x: (B, in_features)
        h = torch.relu(self.hidden(x))      # (B, hidden)
        return self.out(h)                  # (B, classes)

model = MLP(4, 8, 3)
for name, p in model.named_parameters():
    print(name, tuple(p.shape), p.numel())  # numel = number of elements
```

| Name printed | Shape | Count |
| --- | --- | --- |
| `hidden.weight` | (8, 4) | 32 |
| `hidden.bias` | (8,) | 8 |
| `out.weight` | (3, 8) | 24 |
| `out.bias` | (3,) | 3 |

`nn.Linear` stores its weight as **(out, in)** and computes `x @ weight.T + bias`. This is the transpose of the raw `W1` above. You call `model(x)`, and the inherited `__call__` runs your `forward`.

#### 3. How registration works

Every `self.name = value` goes through a Python method called `__setattr__`. `nn.Module` customizes it to inspect the value:

| You assign | Registered? |
| --- | --- |
| A Module, such as `nn.Linear(...)` | Yes, as a child, including its parameters |
| `nn.Parameter(tensor)` (a tensor labeled "trainable") | Yes |
| `torch.tensor(..., requires_grad=True)` | **No** |
| `[nn.Linear(...), ...]` (plain list) | **No** |
| `nn.ModuleList([...])` (a list that is itself a Module) | Yes, every element |

`model.parameters()` walks this tree of registered children.

```mermaid
flowchart TD
    M["model: MLP"] --> H["hidden: Linear"]
    M --> O["out: Linear"]
    H --> HW["weight (8, 4): 32"]
    H --> HB["bias (8,): 8"]
    O --> OW["weight (3, 8): 24"]
    O --> OB["bias (3,): 3"]
    M -. "plain list: stored, never walked" .-> L["list of layers"]
```

**Invariant:** training can change a tensor only if it is **in the optimizer's list** *and* **has a gradient**.

|  | Used in the loss (gets gradient) | Unused (gradient is `None`) |
| --- | --- | --- |
| **In optimizer list** | Trained | Never updated |
| **Not in list** | Never updated; `.grad` piles up | Never updated |

#### 4. Dataset and DataLoader

A **Dataset** is an interface with two methods: `__len__` (how many examples) and `__getitem__(i)` (return example `i`).

```python
from torch.utils.data import Dataset, DataLoader

class Points(Dataset):
    def __init__(self, X, y):
        self.X, self.y = X, y          # X: (N, 4), y: (N,)
    def __len__(self):
        return len(self.X)
    def __getitem__(self, i):
        return self.X[i], self.y[i]    # one example: shapes (4,) and ()

demo = Points(torch.randn(10, 4), torch.randint(0, 3, (10,)))
for xb, yb in DataLoader(demo, batch_size=4):
    print(tuple(xb.shape), tuple(yb.shape))
```

This prints `(4, 4) (4,)`, then `(4, 4) (4,)`, then `(2, 4) (2,)`. The last batch is smaller and is kept by default. With `shuffle=True`, each new pass uses a new order.

```mermaid
flowchart LR
    D["Dataset: one example by index"] --> L["DataLoader: order, group, stack"]
    L --> B["xb (B, 4), yb (B,)"]
    B --> F["logits (B, 3)"]
    F --> S["loss: one number"]
    S -->|training| T["zero, backward, step"]
    S -->|validation| V["add to a running total"]
```

#### 5. Boundary: default batching needs matching shapes

The default grouping step (called **collate**) stacks examples along a new first axis. Sequences of length 3 and 5 cannot form a rectangle, so you get an error like `stack expects each tensor to be equal size`.

You can supply your own `collate_fn`. This one pads short sequences with zeros:

```python
from torch.nn.utils.rnn import pad_sequence

def pad_collate(examples):                       # list of (x_i, y_i) pairs
    xs, ys = zip(*examples)                      # all x's, all y's
    lengths = torch.tensor([len(x) for x in xs])
    return pad_sequence(xs, batch_first=True), lengths, torch.stack(ys)
```

Pass it as `DataLoader(ds, batch_size=2, collate_fn=pad_collate)`. For 1-D inputs of length 3 and 5, the padded batch has shape (2, 5). Keep `lengths`, because the padding zeros are not real data and your model must account for that.

#### 6. The validation loop

A **validation loop** computes the loss on the validation split without updating anything. It uses `torch.no_grad()` (no graph is built) and calls neither `backward` nor `step`.

`F.cross_entropy(logits, labels)` takes raw logits and integer class labels and returns the **mean** negative log-likelihood of the batch. Batches can differ in size, so weight each mean by its size $n_k$:

$$
\bar{L} = \frac{\sum_k n_k \bar{L}_k}{\sum_k n_k}
$$

For batches of size 4, 4, 2 with mean losses 0.5, 0.5, 2.0:

- Correct: (4×0.5 + 4×0.5 + 2×2.0) / 10 = **0.8**
- Mean of the three means: **1.0**, which gives each example in the small batch too much weight

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a complete run

Run this after the `MLP` and `Points` definitions above.

```python
import torch.nn.functional as F

# Step 1: data. The label says which of the first three features is largest.
X = torch.randn(128, 4)
y = X[:, :3].argmax(dim=1)                    # (128,), values 0, 1, 2
train_ds = Points(X[:96], y[:96])
val_ds   = Points(X[96:], y[96:])             # 32 examples, never used to update

# Step 2: loaders
train_loader = DataLoader(train_ds, batch_size=20, shuffle=True)
val_loader   = DataLoader(val_ds, batch_size=20)

# Step 3: validation
def evaluate(model, loader):
    total, count = 0.0, 0
    with torch.no_grad():
        for xb, yb in loader:
            loss = F.cross_entropy(model(xb), yb)
            total += loss.item() * len(yb)    # .item(): tensor -> Python number
            count += len(yb)
    return total / count

# Step 4: model and optimizer
model = MLP(4, 8, 3)
opt = torch.optim.SGD(model.parameters(), lr=0.1)
assert sum(p.numel() for p in model.parameters()) == 67

# Step 5: train
before = evaluate(model, val_loader)
for epoch in range(20):
    for xb, yb in train_loader:
        loss = F.cross_entropy(model(xb), yb)
        opt.zero_grad()
        loss.backward()
        opt.step()
after = evaluate(model, val_loader)

assert after < before
print(before, after)
```

| Step | Why it is there |
| --- | --- |
| 1 | Separate validation data tests the model on examples that never shaped its weights (ch00.it13) |
| 2 | Shuffling varies the training batches; validation order does not affect the weighted mean |
| 3 | Turning batch means back into sums handles the uneven batches (20, then 12) |
| 4 | Checking the count *before* training catches missing layers early |
| 5 | The same loop as ch03.it04, with the loader and optimizer doing the bookkeeping |

#### Misconception 1: "A layer in a Python list is registered and trained"

**It is neither.** Run this to see the silent failure:

```python
class Broken(nn.Module):
    def __init__(self):
        super().__init__()
        self.hidden = [nn.Linear(4, 8)]        # plain list
        self.out = nn.Linear(8, 3)
    def forward(self, x):
        return self.out(torch.relu(self.hidden[0](x)))

broken = Broken()
opt = torch.optim.SGD(broken.parameters(), lr=0.1)
start_hidden = broken.hidden[0].weight.detach().clone()
start_out = broken.out.weight.detach().clone()

for xb, yb in train_loader:
    loss = F.cross_entropy(broken(xb), yb)
    opt.zero_grad()
    loss.backward()
    opt.step()

assert sum(p.numel() for p in broken.parameters()) == 27
assert broken.hidden[0].weight.grad is not None              # gradient arrived
assert torch.equal(broken.hidden[0].weight, start_hidden)    # value never moved
assert not torch.equal(broken.out.weight, start_out)         # output layer moved
```

No error appears, and the loss can still fall because the output layer learns on top of frozen random hidden values. The hidden `.grad` also keeps adding across batches, since `opt.zero_grad()` does not know about it.

**Repair:** `self.hidden = nn.ModuleList([nn.Linear(4, 8)])`. The count returns to 67. A `ModuleList` only stores and registers layers, so `forward` still calls them itself.

Registration also controls `model.to(device)`, which moves registered tensors. A layer in a plain list stays behind and can cause a device-mismatch error.

#### Misconception 2: "`nn.Linear(in, out)` holds in × out parameters"

By default it also has **one bias per output**:

$$
\text{count} = d_{\text{in}} \times d_{\text{out}} + d_{\text{out}}
$$

So `nn.Linear(4, 8)` holds 40 numbers, not 32. With `bias=False`, it holds 32.

#### Faded practice 1: count parameters

> [!question] How many parameters do `Linear(10, 16)`, `Linear(16, 16)` and `Linear(16, 2)` hold in total, with biases and without?

> [!check]- Answer & Why  
> With biases: (160 + 16) + (256 + 16) + (32 + 2) = **482**.  
> Without: 160 + 256 + 32 = **448**.  
> The difference, 34, equals the total number of outputs (16 + 16 + 2). Activations such as ReLU add no parameters.

#### Faded practice 2: complete the loop

> [!question] Fill the four blanks
>
> 
>
```python
def evaluate(model, loader):
    total, count = 0.0, 0
    with ______:
        for xb, yb in loader:
            loss = F.cross_entropy(model(xb), yb)
            total += ______
            count += ______
    return ______
```

> [!check]- Answer & Why  
> `torch.no_grad()`, `loss.item() * len(yb)`, `len(yb)`, `total / count`.  
> `no_grad` skips building a graph that would never be used. Multiplying by the batch size recovers the batch's summed loss, so every example counts equally. `.item()` keeps the running total a plain number.

### Exit Check (Production & Transfer)

Answer from memory before opening each key.

> [!question] 1. Causal explanation  
> Why can a layer have a non-`None` `.grad` and still never change?

> [!check]- Answer & Why  
> Gradients come from `backward()`, which follows the operations used to compute the loss. Updates come from `opt.step()`, which visits only the optimizer's list. A layer used in `forward` but left out of that list gets the first and not the second. So "it has a gradient" does not prove "it is being trained".

> [!question] 2. Transfer: audit this regression model
>
> 
>
```python
class Regressor(nn.Module):
    def __init__(self):
        super().__init__()
        self.inp = nn.Linear(6, 5)
        self.blocks = [nn.Linear(5, 5) for _ in range(2)]
        self.extra = nn.Linear(5, 5)
        self.head = nn.Linear(5, 1)
        self.scale = torch.tensor(1.0, requires_grad=True)

    def forward(self, x):
        h = torch.relu(self.inp(x))
        for layer in self.blocks:
            h = torch.relu(layer(h))
        return self.scale * self.head(h)
```
>
> What count does `parameters()` report? Which parts are never trained, and why? What is the count after repair, assuming `extra` is unwanted?

> [!check]- Answer & Why  
> **Reported: 71** (`inp` 35 + `extra` 30 + `head` 6).
>
| Part | Problem | `.grad` after backward |
| --- | --- | --- |
| `blocks` | Plain list, not registered | Filled |
| `extra` | Registered but unused | `None` |
| `scale` | Plain tensor, not registered | Filled |
>
> Only `inp` and `head` train (41 numbers).  
> **Repair:** wrap `blocks` in `nn.ModuleList`, use `self.scale = nn.Parameter(torch.tensor(1.0))`, and delete `extra`. Count: 35 + 60 + 6 + 1 = **102**.  
> A parameter count can include unused layers and omit used ones, so check both registration and gradients.

> [!question] 3. Transfer: validation arithmetic  
> A validation set has 50 examples and `batch_size=16`. The batch mean losses are 1.0, 1.0, 1.0 and 9.0. What are the batch sizes and the correct validation loss?

> [!check]- Answer & Why  
> Sizes are **16, 16, 16, 2**. The loss is (16 + 16 + 16 + 18) / 50 = **1.32**.  
> Averaging the four means gives 3.0, because it lets 2 examples carry a quarter of the weight.

> [!question] 4. Unassisted production  
> From a blank file, write `DeepMLP(widths)` so that `DeepMLP([5, 7, 7, 2])` builds three linear layers, with ReLU between them and none after the last. Add assertions for the parameter count and the output shape of a batch of 3.

> [!check]- Answer & Why
>
> 
>
```python
import torch
from torch import nn

class DeepMLP(nn.Module):
    def __init__(self, widths):
        super().__init__()
        self.layers = nn.ModuleList(
            [nn.Linear(a, b) for a, b in zip(widths[:-1], widths[1:])]
        )
    def forward(self, x):
        for layer in self.layers[:-1]:
            x = torch.relu(layer(x))
        return self.layers[-1](x)          # raw output, no ReLU

model = DeepMLP([5, 7, 7, 2])
assert sum(p.numel() for p in model.parameters()) == 114
assert model(torch.randn(3, 5)).shape == (3, 2)
```
>
> The count is 42 + 56 + 16 = 114. `ModuleList` is needed because the number of layers varies and each one must be registered. Leaving off the final ReLU keeps negative logits possible.

### Retention Anchors

**Core primitives**

- `nn.Module` holds a tree of registered parameters and child modules.
- `Dataset` returns one example; `DataLoader` orders, groups and collates.
- Validation is forward and loss under `no_grad`, weighted by batch size.

**Causal edges**

- Assigning a Module or Parameter to `self` → registered → appears in `parameters()` → can be given to the optimizer.
- Used in the loss → gets a gradient.
- In the optimizer's list **and** has a gradient → can be updated.

**Boundary conditions**

- The optimizer takes its list when it is created. Define all layers first, then create it.
- Default collate requires matching shapes; otherwise supply `collate_fn`.
- The `evaluate` function here is sufficient for models built from linear layers and ReLU, as used in this unit.

**Two-question audit for any model:** Does the parameter count match your hand count? After one backward, does every listed parameter have a gradient?
