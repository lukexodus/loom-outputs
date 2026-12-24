## Mini-Batch SGD and the Canonical Loop

### Advance Organizer

**Goal.** Write a training loop from a blank file, predict how many times it updates the weights, and explain what breaks when old gradients are not cleared.

**What you already have**

- **Backpropagating an MLP (ch03.it03):** you can push gradients backward through each layer by the chain rule.
- **PyTorch autograd (ch02.it05):** `loss.backward()` computes gradients and *adds* them into each leaf tensor's `.grad`.
- **Sampling and estimators (ch00.it12):** an average over a random sample estimates the average over everything, with some spread.
- **The learning problem (ch00.it13):** a model has adjustable numbers, and a loss scores how wrong its predictions are.

**New words, in plain terms**

| Term | Meaning |
| --- | --- |
| Example | One input together with its correct answer (its *target*) |
| Mini-batch (or batch) | A small group of $B$ examples used for one update |
| Full batch | All $N$ examples used for one update |
| SGD | *Stochastic* (involving randomness) gradient descent: the downhill step from ch00.it10, using a randomly chosen batch |
| Optimizer | A PyTorch object that holds your weight tensors and applies the update to them |
| Epoch | One pass in which every example is used once |
| Canonical loop | The standard form of the training code |

**When this procedure applies.** Use it when your weights are adjustable by gradients and the loss is an average of one score per example. It is most useful when computing the gradient on all the data for every step would be slow or would not fit in memory.

> [!question] Entry Prediction  
> A model has one weight $w$ and predicts the number $w$ for every input. The four targets are $1, 3, 5, 7$, and the loss is the **mean squared error**: the average of $(w - \text{target})^2$. The best value is $w = 4$, and you are at $w = 2$.
>
> 1. You take one downhill step using **only** the example with target $1$. Does $w$ move toward $4$ or away from it?
> 2. You compute a loss and call `opt.step()` **without** calling `loss.backward()` first (nothing has ever called it). What happens to $w$?

> [!check]- Answer & Why
>
> 1. **Away.** For that one example the gradient is $2(2-1) = +2$. Gradient descent subtracts it, so $w$ goes down. That example only "wants" $w = 1$ and knows nothing about the other three.
> 2. **Nothing.** `step()` only *reads* gradients that already exist. It does not compute them. With no gradient stored, plain SGD skips the weight and raises no error.

---

### Conceptual Why + Worked Example

#### Part 1: A batch gradient is a noisy estimate

Stay with $w = 2$ and targets $1, 3, 5, 7$. Each example has its own gradient, $g_i = 2(w - y_i)$, where $y_i$ is target number $i$.

| Target $y_i$ | $1$ | $3$ | $5$ | $7$ | **Average** |
| --- | --- | --- | --- | --- | --- |
| Gradient at $w=2$ | $+2$ | $-2$ | $-6$ | $-10$ | $\mathbf{-4}$ |

The **full-data gradient** is $-4$, which says "increase $w$".

Now take batches of two. The batch gradient is the average of its two entries. There are only six possible pairs, so we can list them all.

| Batch targets | {1,3} | {1,5} | {1,7} | {3,5} | {3,7} | {5,7} |
| --- | --- | --- | --- | --- | --- | --- |
| Batch gradient | $0$ | $-2$ | $-4$ | $-4$ | $-6$ | $-8$ |

Two facts are visible here.

- **Single batches disagree with the full data.** {1,3} says "don't move", and {5,7} says "move twice as hard". This refutes the idea that every mini-batch gradient matches the full-data direction.
- **On average they are right.** $(0-2-4-4-6-8)/6 = -4$, exactly the full gradient.

An estimator whose average equals the true value is **unbiased** (ch00.it12). "Noisy" means that any one draw can miss.

**Why this holds in general.** Let $g$ be the full gradient and $\hat g_B$ the batch gradient. If every group of $B$ examples is equally likely to be chosen, each example lands in the batch with probability $B/N$. So:

$$
\mathbb{E}[\hat g_B] = \frac{1}{B}\sum_{i=1}^{N} \frac{B}{N}\, g_i = \frac{1}{N}\sum_{i=1}^{N} g_i = g
$$

#### Part 2: Bigger batches are less noisy

The table shows the standard deviation of the batch gradient across all possible batches in our example.

| Batch size $B$ | 1 | 2 | 3 | 4 (full) |
| --- | --- | --- | --- | --- |
| Average over all batches | $-4$ | $-4$ | $-4$ | $-4$ |
| Spread (standard deviation) | $4.47$ | $2.58$ | $1.49$ | $0$ |

Here no example can appear twice in a batch, so the noise reaches zero at $B = N$. When examples are drawn independently (repeats allowed), the spread is the standard error $\sigma/\sqrt{B}$, where $\sigma$ is the spread of single-example gradients. **Four times the batch gives only half the noise.** For small batches from a large dataset, the two ways of sampling behave almost the same.

The trade is simple. A small batch gives a cheap, rough direction, so you get many updates per pass. A large batch gives a costlier, steadier direction, so you get fewer.

#### Part 3: Epochs and shuffling

To use all the data without always grouping it the same way:

1. At the start of each epoch, **shuffle** the row numbers into a random order.
2. Cut that order into consecutive slices of size $B$.
3. Do one update per slice.

The number of updates per epoch is $\lceil N/B \rceil$, where $\lceil\ \rceil$ means "round up".

With $N = 1000$ and $B = 32$, we get $1000/32 = 31.25$, so there are **32 updates**. The first 31 batches hold $992$ examples, and the last holds only $8$. If you choose to skip that short batch, there are 31 updates.

The first batch of a freshly shuffled epoch is a random sample, so the unbiasedness argument applies exactly. Later batches come from the leftovers, after $w$ has already reacted to earlier ones. Treat "unbiased estimate" as a very good working approximation for them.

#### Part 4: The five-step cycle

```mermaid
flowchart TD
    E["Start of epoch: shuffle the row numbers"] --> S["Take the next slice of B row numbers"]
    S --> F["1 Forward: reads w, produces predictions"]
    F --> L["2 Loss: one scalar for this batch"]
    L --> Z["3 Zero: clears the old w.grad"]
    Z --> BW["4 Backward: writes the new w.grad"]
    BW --> U["5 Step: reads w.grad, changes w"]
    U --> Q{"Rows left in this epoch?"}
    Q -->|yes| S
    Q -->|no| N{"Epochs left?"}
    N -->|yes| E
    N -->|no| D["Done"]
```

| Step | Code | Why it is there |
| --- | --- | --- |
| Forward | `y_hat = xb @ w` | Predictions must come from the *current* weights |
| Loss | `loss = ((y_hat - yb) ** 2).mean()` | `backward()` needs a single number to start from |
| Zero | `opt.zero_grad()` | `.grad` adds up, so last batch's gradient must go |
| Backward | `loss.backward()` | **This computes the gradients** |
| Step | `opt.step()` | **This changes the weights:** $w \leftarrow w - \eta \cdot$ `w.grad` |

Here $\eta$ is the learning rate. The zero step may sit anywhere after the previous `step()` and before the next `backward()`. It must never sit between `backward()` and `step()`.

In current PyTorch, `zero_grad()` by default sets `.grad` to `None` instead of a tensor of zeros. The effect on the next `backward()` is the same: it starts fresh.

#### Part 5: Worked trace, by hand and then in code

**Setup:** $w = 2$, $\eta = 0.25$, $B = 2$. Suppose the shuffle gave row order `[2, 0, 3, 1]`. Rows are numbered from 0, so the targets arrive as $(5, 1)$ and then $(7, 3)$.

For a batch in this model, the gradient is $2(w - \text{batch target mean})$.

| Update | Batch targets | Batch loss | Gradient | New $w$ |
| --- | --- | --- | --- | --- |
| 1 | 5, 1 | $(9+1)/2 = 5$ | $2(2-3) = -2$ | $2 + 0.5 = 2.5$ |
| 2 | 7, 3 | $(20.25+0.25)/2 = 10.25$ | $2(2.5-5) = -5$ | $2.5 + 1.25 = 3.75$ |

The batch loss went **up**, from $5$ to $10.25$, yet training is working. The two numbers score different examples. On all four examples, the loss fell from $9$ to $5.0625$.

```python
import torch

x = torch.ones(4, 1)                              # (N, 1): every input is 1
y = torch.tensor([[1.], [3.], [5.], [7.]])        # (N, 1): targets
w = torch.full((1, 1), 2.0, requires_grad=True)   # (1, 1): leaf tensor
opt = torch.optim.SGD([w], lr=0.25)               # list of tensors to update

N, B = x.shape[0], 2
order = torch.tensor([2, 0, 3, 1])   # fixed for hand-checking; normally torch.randperm(N)

for start in range(0, N, B):         # start = 0, then 2
    idx = order[start:start + B]     # row numbers for this batch
    xb, yb = x[idx], y[idx]          # pick those rows: each (B, 1)
    y_hat = xb @ w                   # 1 forward: (B,1) @ (1,1) -> (B,1)
    loss = ((y_hat - yb) ** 2).mean()  # 2 loss: scalar
    opt.zero_grad()                  # 3 zero
    loss.backward()                  # 4 backward: fills w.grad
    grad = w.grad.item()             # .item() turns a 1-number tensor into a float
    opt.step()                       # 5 step: changes w in place
    print(loss.item(), grad, w.item())

assert w.item() == 3.75
```

Expected output:

```text
5.0 -2.0 2.5
10.25 -5.0 3.75
```

For real training, wrap the batch loop in `for epoch in range(EPOCHS):` and call `order = torch.randperm(N)` inside it. `randperm(N)` returns the numbers $0$ to $N-1$ in random order, giving a new shuffle each epoch.

#### Part 6: Prove that `step()` does not compute gradients

```python
import torch

w = torch.tensor(2.0, requires_grad=True)
opt = torch.optim.SGD([w], lr=0.25)
loss = (w - 1.0) ** 2

opt.step()
print(w.item(), w.grad)    # 2.0 None        -> no gradient, no change
loss.backward()
print(w.item(), w.grad)    # 2.0 tensor(2.)  -> gradient exists, w untouched
opt.step()
print(w.item())            # 1.5             -> now w moves
```

`backward()` writes `.grad` and leaves `w` alone. `step()` changes `w` using whatever `.grad` holds.

#### Part 7: What breaks without zeroing

In the trace above, deleting `zero_grad()` leaves $-2$ in `.grad` when update 2 arrives. PyTorch adds the new $-5$, so the step uses $-7$ and $w$ jumps to $4.25$ instead of $3.75$.

To see the damage without batch noise, use the full batch every time.

```python
import torch

y = torch.tensor([1., 3., 5., 7.])

def run(zero, steps=8):
    w = torch.tensor(2.0, requires_grad=True)
    opt = torch.optim.SGD([w], lr=0.25)
    history = []
    for _ in range(steps):
        loss = ((w - y) ** 2).mean()
        if zero:
            opt.zero_grad()
        loss.backward()
        opt.step()
        history.append(w.item())
    return history

print(run(zero=True))
print(run(zero=False))
```

| Update | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Zeroed $w$ | 3.00 | 3.50 | 3.75 | 3.88 | 3.94 | 3.97 | 3.98 | 3.99 |
| Not zeroed $w$ | 3.00 | 4.50 | 5.75 | 6.13 | 5.44 | 4.03 | 2.61 | 1.88 |

With zeroing, the distance to $4$ halves at every update. Without it, each step carries the sum of *all past* gradients. The weight overshoots, swings back, and after 8 updates is farther from $4$ than where it started. On this problem the swinging never dies out. No error message appears.

---

### Faded Example

Now the same loop trains a two-layer MLP (multilayer perceptron) to decide whether two input numbers have the same sign. `F.cross_entropy(logits, labels)` computes the stable log-softmax, takes the negative log-probability of each correct class, and averages over the batch.

> [!question] Fill blanks A to G  
> Predict G **before** running anything.
>
> 
>
```python
import torch
import torch.nn.functional as F

torch.manual_seed(0)                   # reruns draw the same random numbers
N, D, H, C = 100, 2, 16, 2
X = torch.randn(N, D)                  # (100, 2)
y = (X[:, 0] * X[:, 1] > 0).long()     # (100,): class 0 or 1

W1 = torch.randn(D, H).requires_grad_()            # (2, 16)
b1 = torch.zeros(H, requires_grad=True)            # (16,)
W2 = (0.1 * torch.randn(H, C)).requires_grad_()    # (16, 2)
b2 = torch.zeros(C, requires_grad=True)            # (2,)
opt = torch.optim.SGD([W1, b1, W2, b2], lr=0.2)

def forward(xb):                       # xb: (b, 2)
    h = torch.relu(xb @ W1 + b1)       # (b, 16)
    return h @ W2 + b2                 # (b, 2) logits

def full_loss():
    with torch.no_grad():              # measuring only, no graph needed
        return F.cross_entropy(forward(X), y).item()

before = full_loss()
B, EPOCHS, updates = 16, 30, 0
for epoch in range(EPOCHS):
    order = ________                   # A: new random row order
    for start in range(0, N, B):
        idx = ________                 # B: this batch's row numbers
        logits = forward(X[idx])
        loss = ________                # C
        ________                       # D
        ________                       # E
        ________                       # F
        updates += 1

assert updates == ________             # G
assert full_loss() < before
```

> [!check]- Answer & Why
>
| Blank | Code | Why |
| --- | --- | --- |
| A | `torch.randperm(N)` | Each epoch gets a new grouping, and each row appears once |
| B | `order[start:start + B]` | Consecutive slices of the shuffle cover all rows; the last slice is automatically shorter |
| C | `F.cross_entropy(logits, y[idx])` | The labels must come from the **same rows** as the inputs |
| D | `opt.zero_grad()` | Removes the previous batch's gradients from all four tensors |
| E | `loss.backward()` | Computes and stores the four gradients |
| F | `opt.step()` | Updates all four tensors using those gradients |
| G | `210` | $\lceil 100/16 \rceil = 7$ updates per epoch, times $30$ epochs; the seventh batch has $4$ examples |
>
> The five-step cycle is the same as in the one-weight example. Only the forward computation, the loss, and the list of tensors changed.

---

### Boundary Conditions & Failure Modes

#### Batches that do not represent the data

The "noisy but correct on average" view **assumes each batch is a representative sample**. Suppose the data is sorted and never shuffled, so every epoch sees targets $(1,3)$ and then $(5,7)$. Starting at $w = 2$ with $\eta = 0.25$:

| Epoch | After batch (1,3) | After batch (5,7) |
| --- | --- | --- |
| 1 | 2.00 | 4.00 |
| 2 | 3.00 | 4.50 |
| 3 | 3.25 | 4.63 |
| Long run | 3.33 | 4.67 |

Every epoch ends pulled toward whichever group came last. With this fixed learning rate, $w$ cycles between $3.33$ and $4.67$ and never settles at $4$. Shuffling removes this repeated, order-driven pull, although random jitter remains.

#### Other ways the procedure goes wrong

| Situation | What happens | What to do |
| --- | --- | --- |
| Very small batch | Some steps point the wrong way | Lower the learning rate or raise $B$ |
| Learning rate too large | Steps overshoot; in the one-weight model, $\eta > 1$ diverges | Lower $\eta$ |
| Zeroing between backward and step | The fresh gradient is erased and nothing updates | Keep backward and step together |
| Short last batch with a mean loss | Each of its examples counts for more than usual | Usually acceptable; skip it if it causes jumps |
| Predictions `(b, 1)`, targets `(b,)` | Subtraction broadcasts to `(b, b)`, giving the wrong loss | Make both shapes match before the loss |
| Keeping `loss` tensors in a running total | Graph objects stay referenced and memory can grow | Add `loss.item()` instead |

---

### Exit Check (Unassisted Problem & Transfer)

Work from a blank file, without scrolling up.

> [!question] 1. Write the loop  
> Build data with `X = torch.randn(200, 3)` and `y = X @ torch.tensor([[2.0], [-1.0], [0.5]]) + 0.5`. Train a weight `w` of shape `(3, 1)` and a bias `b` of shape `(1,)`, both starting at zero, with mean squared error, `lr=0.1`, batch size 64, for 5 epochs.
>
> Before running, predict the updates per epoch, the size of the last batch, and the total updates. Assert the total, and assert that the full-data loss ends below one tenth of its starting value.

> [!check]- Answer & Why  
> $\lceil 200/64 \rceil = 4$ updates per epoch. The last batch has $200 - 3 \times 64 = 8$ examples. The total is $20$.
>
> 
>
```python
import torch

torch.manual_seed(0)
N, D, B, EPOCHS = 200, 3, 64, 5
X = torch.randn(N, D)                                   # (200, 3)
y = X @ torch.tensor([[2.0], [-1.0], [0.5]]) + 0.5      # (200, 1)
w = torch.zeros(D, 1, requires_grad=True)
b = torch.zeros(1, requires_grad=True)
opt = torch.optim.SGD([w, b], lr=0.1)

def full_loss():
    with torch.no_grad():
        return ((X @ w + b - y) ** 2).mean().item()

before, updates = full_loss(), 0
for epoch in range(EPOCHS):
    order = torch.randperm(N)
    for start in range(0, N, B):
        idx = order[start:start + B]
        y_hat = X[idx] @ w + b                  # (b, 1)
        loss = ((y_hat - y[idx]) ** 2).mean()   # scalar
        opt.zero_grad()
        loss.backward()
        opt.step()
        updates += 1

assert updates == 20
assert full_loss() < 0.1 * before
```
>
> **Check your reasoning:** the shuffle is inside the epoch loop, inputs and targets use the same `idx`, and both `w` and `b` are in the optimizer's list. A tensor left out of that list never changes.

> [!question] 2. Trace the bug  
> One-weight model, targets `[0, 2, 4, 10]`, start $w = 1$, $\eta = 0.25$, $B = 2$, row order `[3, 0, 1, 2]`. Give $w$ after each of the two updates, first with zeroing and then without.

> [!check]- Answer & Why  
> The batches are targets $(10, 0)$ with mean $5$, then $(2, 4)$ with mean $3$.
>
|  | Update 1 | Update 2 |
| --- | --- | --- |
| With zeroing | gradient $2(1-5) = -8$, so $w = 3$ | gradient $2(3-3) = 0$, so $w = 3$ |
| Without zeroing | gradient $-8$, so $w = 3$ | stored $-8 + 0 = -8$, so $w = 5$ |
>
> The second batch is already satisfied and asks for no change. The buggy loop moves anyway, because it replays the first batch's gradient.

> [!question] 3. Transfer: turn the "bug" into a tool  
> Targets are `[1, 3, 5, 7]`, $w = 2$, $\eta = 0.25$. You want **one update equal to a full batch of 4**, but memory holds only 2 examples at a time. How do you arrange the calls, and what must you do to each chunk's mean loss? What changes if the chunks have sizes 3 and 1?

> [!check]- Answer & Why  
> Zero once, call `backward()` on each chunk, then call `step()` once. Because `.grad` adds up, you must scale each chunk's mean loss by its **share of the examples**.
>
> 
>
```python
import torch

y = torch.tensor([1., 3., 5., 7.])
w = torch.tensor(2.0, requires_grad=True)
opt = torch.optim.SGD([w], lr=0.25)

opt.zero_grad()
for chunk in (y[:2], y[2:]):
    loss = ((w - chunk) ** 2).mean() * (len(chunk) / len(y))
    loss.backward()      # adds this chunk's share into w.grad
opt.step()               # one update

assert w.item() == 3.0
```
>
> The chunk gradients are $0$ and $-8$. Each has weight $1/2$, so the sum is $-4$, the full-batch gradient, and $w = 3$. Without scaling you would get $-8$, a step twice as large.
>
> For sizes 3 and 1 the weights are $3/4$ and $1/4$. The same code handles this. Dividing both by the number of chunks would give the single example too much influence.
>
> Accumulating gradients is correct when it is deliberate, scaled, and cleared after each `step()`.

**Passing standard:** you pass when your loop runs with both assertions, your hand trace matches, and you can say why chunk losses need scaling.

---

### Retention Anchors

**The cycle to write from memory**

> shuffle each epoch → for each batch: **forward → loss → zero → backward → step**

**Invariants**

- `backward()` writes gradients. `step()` changes weights.
- At each `step()`, `.grad` should hold only the gradient you intend to use for this update.
- A representative batch gradient is right *on average*, not every time.
- Updates per epoch are $\lceil N/B \rceil$, or $\lfloor N/B \rfloor$ (round down) if you skip the short batch.

**Decision triggers**

| If you see | Check first |
| --- | --- |
| Weights never change | Is `backward()` called? Is zeroing erasing the gradient? Is the tensor in the optimizer's list? |
| Loss swings or grows | Is zeroing missing? Is the learning rate too large? |
| Batch loss jumps up and down | Expected noise; compare the loss on the same full set of examples |
| Results lean toward the latest data | Is the data being reshuffled each epoch? |
| Batch does not fit in memory | Accumulate scaled chunk gradients, then step once |
