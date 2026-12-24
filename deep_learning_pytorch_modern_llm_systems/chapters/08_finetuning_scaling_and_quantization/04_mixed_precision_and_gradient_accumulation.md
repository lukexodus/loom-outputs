## Mixed Precision and Gradient Accumulation

### Advance Organizer

**Goal.** Build one training step that uses 16-bit numbers for much of the arithmetic and processes a large batch in smaller pieces. You will also test that the pieces give the same gradient as the whole.

**Prerequisite refreshers**

- **Loss masking (ch08.it02):** positions whose label is `-100` are ignored, so only the remaining "counted" tokens contribute to the loss.
- **Dtypes and memory (ch01.it05):** a `float32` value takes 4 bytes, while a 16-bit value takes 2.
- **Clipping and schedules (ch04.it03):** you clip the norm of the gradient before the optimizer step, and the schedule sets the learning rate for each step.

**When this applies**

| Problem | Tool |
| --- | --- |
| Activations (the in-between results of the forward pass) use too much memory, or arithmetic is slow | Mixed precision |
| The batch you want does not fit in memory at once | Gradient accumulation |

A **micro-batch** is one small piece that fits in memory. The **effective batch** is all the micro-batches that contribute to one optimizer step.

### Entry Prediction

> [!question]  
> Each of the 4 micro-batches has the same size, and `loss_fn` returns a mean.
>
> 
>
```python
optimizer.zero_grad()
for x, y in micro_batches:      # 4 pieces
    loss = loss_fn(model(x), y)
    loss.backward()
optimizer.step()
```
>
> 1. How does the gradient compare with the one from a single combined batch?
> 2. Should this finish sooner than the combined batch, if the combined batch fits in memory?
> 3. Which 16-bit format stores `1.001` more accurately, `float16` or `bfloat16`?

> [!check]- Answer & Why
>
> 1. It is **4 times too large**. `.grad` adds across `backward()` calls, so you added four means instead of averaging them.
> 2. **No.** All the same examples still go through forward and backward, one piece after another. Accumulation lowers peak memory, the largest amount in use at any moment. It does not reduce the arithmetic.
> 3. **`float16`.** It has more mantissa bits. The advantage of `bfloat16` is range, not precision.

### Conceptual Why + Worked Example

#### Part 1: Two ways to spend 16 bits

Recall from ch00.it06 that exponent bits set how large or small a number can be. Mantissa bits set how finely you can tell neighboring numbers apart.

| Format | Exponent bits | Mantissa bits | Gap just above 1 | Largest finite value |
| --- | --- | --- | --- | --- |
| `float32` | 8 | 23 | about 0.00000012 | about $3.4\times10^{38}$ |
| `float16` | 5 | 10 | about 0.00098 | 65504 |
| `bfloat16` | 8 | 7 | about 0.0078 | about $3.4\times10^{38}$ |

Each format also has 1 sign bit. Run this:

```python
import torch

for dtype in (torch.float16, torch.bfloat16):
    values = torch.tensor([1.001, 70000.0, 1e-8]).to(dtype)
    print(dtype, values.tolist())
```

**Output**

```text
torch.float16 [1.0009765625, inf, 0.0]
torch.bfloat16 [1.0, 70144.0, 1.0011717677116394e-08]
```

| Input | `float16` | `bfloat16` | Why |
| --- | --- | --- | --- |
| 1.001 | close | rounded to 1.0 | `float16` has smaller gaps |
| 70000 | `inf` (overflow) | 70144, approximate | `bfloat16` has more range |
| 0.00000001 | 0 (underflow) | kept, approximately | `bfloat16` has more range |

**Misconception refuted: "`bfloat16` is more precise than `float16`."** It is less precise. It survives very large and very small values better.

#### Part 2: `autocast` chooses a dtype for each operation

`torch.autocast` marks a region of code in which PyTorch picks the dtype operation by operation. Matrix multiplications and linear layers can run in 16 bits. On a CUDA GPU (an NVIDIA graphics processor), sensitive operations such as `log_softmax` and cross-entropy run in `float32`.

```python
lin = torch.nn.Linear(8, 4)          # weights are float32
x = torch.randn(2, 8)                # shape (2, 8)

with torch.autocast(device_type="cpu", dtype=torch.bfloat16):
    h = lin(x)                       # shape (2, 4)

h.sum().backward()                   # backward goes outside the region
print(lin.weight.dtype, h.dtype, lin.weight.grad.dtype)
```

**Output**

```text
torch.float32 torch.bfloat16 torch.float32
```

**Why this design?** An update such as `1.0 + 0.001` disappears in `bfloat16`, as Part 1 showed. So the weights and their `.grad` stay in `float32`, while suitable calculations use 16 bits.

The memory saving is mainly in activations. For shape `(8, 512, 768)`, one activation tensor takes 12 MiB in `float32` and 6 MiB in 16 bits (1 MiB is 1,048,576 bytes).

#### Part 3: Loss scaling rescues tiny `float16` gradients

During backward, some in-between gradients are also held in `float16`. A true value of $10^{-8}$ becomes 0 there. Converting to `float32` afterward cannot bring it back.

**Loss scaling** multiplies the loss by a large number $S$, called the scale factor, before backward. By the chain rule, every gradient is then multiplied by $S$ too. You divide by $S$ before updating the weights.

```python
g = torch.tensor(1e-8)                     # the true gradient, float32
S = 65536.0

print(g.to(torch.float16).item())          # stored directly
stored = (g * S).to(torch.float16)         # scaled, then stored
print((stored.float() / S).item())         # unscaled in float32
```

**Output** (second value rounded)

```text
0.0
9.997e-09
```

$$
\nabla_\theta (S\cdot L) = S\cdot\nabla_\theta L
$$

`torch.amp.GradScaler` manages this for you. Scaling helps networks with `float16` gradients converge because it reduces gradient underflow. [docs.pytorch.org](https://docs.pytorch.org/docs/main/notes/amp_examples.html)

| Call | What it does |
| --- | --- |
| `scaler.scale(loss)` | Returns the loss multiplied by $S$ |
| `scaler.unscale_(optimizer)` | Divides `.grad` by $S$ and checks for `inf` or NaN ("not a number") |
| `scaler.step(optimizer)` | Takes the step, or skips it if bad values were found (it unscales first if you have not) |
| `scaler.update()` | Lowers $S$ after bad values, and raises it after a long run of good steps |

`bfloat16` has about the same range as `float32`, so it normally needs no scaler.

#### Part 4: Accumulation, traced by hand

Take one weight $w=1$, prediction $wx$, and per-example loss $\tfrac12(wx-y)^2$. The gradient for one example is $(wx-y)\,x$.

| Micro-batch | $x$ | $y$ | $wx-y$ | Gradient | Micro-batch mean |
| --- | --- | --- | --- | --- | --- |
| A | 1 | 3 | −2 | −2 |  |
| A | 2 | 4 | −2 | −4 | −3 |
| B | 1 | 0 | 1 | 1 |  |
| B | 3 | 3 | 0 | 0 | 0.5 |

- Whole batch: $(-2-4+1+0)/4 = -1.25$
- Average of the two means: $(-3)/2 + 0.5/2 = -1.25$
- Sum of the two means: $-3 + 0.5 = -2.5$, which is twice too large

With plain gradient descent and learning rate 0.1, the correct new weight is 1.125. The unnormalized version gives 1.25.

```python
def grad_of(chunks, divide=True):
    w = torch.tensor(1.0, requires_grad=True)
    K = len(chunks)                       # number of micro-batches
    for x, y in chunks:
        loss = 0.5 * ((w * x - y) ** 2).mean()
        (loss / K if divide else loss).backward()   # adds into w.grad
    return w.grad.item()

x = torch.tensor([1., 2., 1., 3.])
y = torch.tensor([3., 4., 0., 3.])
pieces = [(x[:2], y[:2]), (x[2:], y[2:])]

full = grad_of([(x, y)])
acc = grad_of(pieces)
bad = grad_of(pieces, divide=False)
assert abs(full - acc) < 1e-6
print(full, acc, bad)
```

**Output**

```text
-1.25 -1.25 -2.5
```

**The general rule.** Let micro-batch $k$ have $n_k$ counted items, let $N=\sum_k n_k$, and let $\ell_i$ be the loss of item $i$. Regrouping the sum (ch00.it05) gives:

$$
L=\frac1N\sum_{k=1}^{K}\sum_{i\in k}\ell_i=\sum_{k=1}^{K}\frac{n_k}{N}L_k
$$

Here $L_k$ is the mean loss of micro-batch $k$. Dividing by $K$ is correct only when all $n_k$ are equal. **Summing each micro-batch's losses and dividing by $N$** is correct in both cases.

#### Part 5: The complete step

This extends the mini-batch loop from ch03.it04: several forward and backward passes, then **one** update.

```mermaid
flowchart TD
    Z["zero_grad once"] --> F["Forward one micro-batch under autocast"]
    F --> L["Summed loss divided by N"]
    L --> B["Scale by S, then backward adds into .grad"]
    B -->|"more micro-batches"| F
    B -->|"all done"| U["unscale_ divides .grad by S"]
    U --> C["Clip the total gradient norm"]
    C --> Q{"inf or NaN found?"}
    Q -->|"no"| S["Optimizer updates weights"]
    Q -->|"yes"| K["Update is skipped"]
    S --> P["scaler.update adjusts S"]
    K --> P
```

**Example.** Here `labels` are already aligned with the logits (the shift is done), and padding is on the right.

```python
import torch
import torch.nn.functional as F

device_type = "cuda" if torch.cuda.is_available() else "cpu"
use_bf16 = device_type == "cpu" or torch.cuda.is_bf16_supported()
amp_dtype = torch.bfloat16 if use_bf16 else torch.float16
scaler = torch.amp.GradScaler(device_type, enabled=(amp_dtype == torch.float16))

def train_step(model, optimizer, scheduler, micro_batches):
    optimizer.zero_grad()                         # once per update
    # N must be known before the first backward
    N = sum((lab != -100).sum().item() for _, lab in micro_batches)
    assert N > 0
    total = 0.0

    for ids, labels in micro_batches:             # each (B, T), on the device
        with torch.autocast(device_type=device_type, dtype=amp_dtype):
            logits = model(ids)                   # (B, T, V)
            loss = F.cross_entropy(
                logits.flatten(0, 1),             # (B*T, V)
                labels.flatten(),                 # (B*T,)
                ignore_index=-100,
                reduction="sum",                  # sum now, divide by global N
            ) / N
        scaler.scale(loss).backward()             # gradients stay scaled
        total += loss.item()

    scaler.unscale_(optimizer)                    # once, after all pieces
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)  # true norm
    scaler.step(optimizer)
    scaler.update()                               # once per effective batch
    scheduler.step()                              # counts updates, not pieces
    return total                                  # mean loss over N tokens
```

With `enabled=False`, the scaler passes the loss through and calls the ordinary optimizer step, so one code path serves both formats.

**Key Points**

- Keep $S$ fixed while accumulating. If gradients are unscaled or $S$ changes partway, differently scaled gradients get added together and cannot be recovered. [docs.pytorch.org](https://docs.pytorch.org/docs/2.15/notes/amp_examples.html)
- Call `update` only after stepping on a full effective batch. [docs.pytorch.org](https://docs.pytorch.org/docs/main/notes/amp_examples.html)

### Faded Example

Two micro-batches have these per-token losses: A is `[2.0, 1.0, 3.0]` and B is `[6.0]`.

> [!question]  
> **Step 1.** What is the mean loss of the combined batch?  
> **Step 2.** What do you get by averaging the two micro-batch means?  
> **Step 3.** Fill in the seven blanks.
>
> 
>
```python
optimizer.zero_grad()
N = ________                                             # (1)
for ids, labels in micro_batches:
    with torch.autocast(device_type=device_type, dtype=amp_dtype):
        logits = model(ids)
        loss = F.cross_entropy(logits.flatten(0, 1), labels.flatten(),
                               ignore_index=-100,
                               reduction=____) / ____    # (2), (3)
    scaler.____(loss).backward()                         # (4)
scaler.____(optimizer)                                   # (5)
torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
scaler.____(optimizer)                                   # (6)
scaler.____()                                            # (7)
```

> [!check]- Answer & Why  
> **Step 1:** $(2+1+3+6)/4 = 3.0$.
>
> **Step 2:** A has mean 2.0 and B has mean 6.0, so their average is 4.0. This gives B's single token as much weight as A's three tokens together.
>
> **Step 3:**
>
> 1. `sum((lab != -100).sum().item() for _, lab in micro_batches)` counts every token that contributes.
> 2. `"sum"` keeps each token's contribution unaveraged.
> 3. `N` gives every counted token weight $1/N$.
> 4. `scale` protects small `float16` gradients.
> 5. `unscale_` restores true sizes before clipping.
> 6. `step` updates the weights, unless bad values were found.
> 7. `update` sets $S$ for the next effective batch.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Unequal token counts | Dividing by $K$ weights tokens unequally | Sum, then divide by global $N$ |
| Batch normalization | Each micro-batch computes its own statistics, so the result differs from the large batch | Do not claim equivalence. Layer normalization works within each example and avoids this |
| Dropout | Random masks differ between the two runs | Turn dropout off with `model.eval()` for the comparison test, then restore `model.train()` |
| Rounding | A different order of addition changes the last digits | Compare with a tolerance, not `==` |
| Forward overflow in `float16` | An activation above the range becomes `inf`. Loss scaling acts too late to help | Use `bfloat16` if supported, or run that operation in `float32` |
| Clipping before `unscale_` | The threshold is compared with a norm that is $S$ times too large | Unscale first |
| Clipping inside the loop | Clips partial sums, which changes the result | Clip once, after the last backward |

**Skipped updates.** An occasional skip is normal while the scaler finds a suitable $S$. Repeated skips suggest a real problem in the data, model, or learning rate. Note that `train_step` still advances the scheduler after a skip.

**Misconception refuted: "Gradient accumulation makes training faster."** It performs $K$ forward and backward passes for one update. Its purpose is fitting a larger effective batch into memory. It can be slower than running that batch at once. Mixed precision can improve speed on suitable hardware, but that is a separate effect that you should measure.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Problem 1: Calculate  
> Micro-batch A has 10 counted tokens, mean loss 4.0, and mean gradient 0.8 for some weight. Micro-batch B has 30 counted tokens, mean loss 2.0, and mean gradient −0.4.
>
> Find the combined loss and gradient. Then find the gradient you would get by dividing each mean by $K=2$, and compare the update directions.

> [!check]- Answer & Why  
> The weights are $10/40=0.25$ and $30/40=0.75$.
>
> - Loss: $0.25(4.0)+0.75(2.0)=2.5$
> - Gradient: $0.25(0.8)+0.75(-0.4)=-0.1$
> - Dividing by $K$: $0.5(0.8)+0.5(-0.4)=0.2$
>
> Gradient descent subtracts the gradient. The correct gradient **increases** the weight, while the wrong one **decreases** it. Unequal counts can change the direction of an update, not only its size.

> [!question] Problem 2: Write the test  
> From an empty file, write an assert-based test showing that accumulation matches the full batch for a small token model. Use ignored labels with unequal counts.

> [!check]- Answer & Why
>
> 
>
```python
import torch
import torch.nn.functional as F

torch.manual_seed(0)
model = torch.nn.Sequential(
    torch.nn.Embedding(11, 8),
    torch.nn.LayerNorm(8),
    torch.nn.Linear(8, 11),
).double()

ids = torch.randint(0, 11, (4, 5))       # (B=4, T=5)
labels = torch.randint(0, 11, (4, 5))
labels[0, 1:] = -100                     # make the counts unequal
labels[1, 3:] = -100

def grads(chunks):
    model.zero_grad()
    N = sum((lab != -100).sum().item() for _, lab in chunks)
    for x, lab in chunks:
        s = F.cross_entropy(model(x).flatten(0, 1), lab.flatten(),
                            ignore_index=-100, reduction="sum")
        (s / N).backward()
    return torch.cat([p.grad.flatten() for p in model.parameters()])

full = grads([(ids, labels)])
split = grads([(ids[:2], labels[:2]), (ids[2:], labels[2:])])
assert torch.allclose(full, split, rtol=1e-10, atol=1e-12)
```
>
> The pieces have 4 and 10 counted tokens. `float64` and no autocast isolate the accumulation logic from 16-bit rounding. The model has no dropout or batch normalization. Test the logic this way first, then add mixed precision and expect a looser match.

> [!question] Problem 3: Transfer  
> A run uses `float16`, plain gradient descent, $S=65536$, and a clipping threshold of 1.0. The true gradient norm is 0.5. The code clips after the last `backward()` but never calls `unscale_`, so `scaler.step` unscales afterward. What norm reaches the weight update?

> [!check]- Answer & Why  
> Clipping sees $0.5\times65536=32768$. It shrinks that to about 1.0. `step` then divides by 65536, giving about $1/65536\approx0.000015$.
>
> The intended norm was 0.5, below the threshold, so it should not have changed at all. The update is about 32,768 times too small. No error is raised, so the symptom is a loss that barely moves. Call `unscale_` before clipping.

### Retention Anchors

**Decision triggers**

| If you see | Then think |
| --- | --- |
| Out of memory at your intended batch size | Smaller micro-batches plus accumulation |
| `float16` | `GradScaler` |
| `bfloat16` | Usually no scaler, but coarser rounding |
| Ignored labels or varying lengths | Count $N$ across the whole effective batch |

**Invariants**

- One effective batch means one `zero_grad`, $K$ backward calls, and one optimizer step.
- Order: scale → backward (repeat) → unscale → clip → step → update.
- Every counted token has weight $1/N$.

**Common error traps**

- Averaging micro-batch means when their counts differ.
- Stepping the scheduler once per micro-batch.
- Expecting loss scaling to repair overflow in the forward pass.

**Conclusion**

Mixed precision changes **which number format** suitable operations use. Loss scaling protects small `float16` gradients. Accumulation changes **when** you update, and it matches a large batch only when the loss is normalized correctly and the layers do not depend on the batch.

**Next Steps**

Keep your Problem 2 test as a reference check. The next unit, ch08.it05, covers training across multiple devices.
