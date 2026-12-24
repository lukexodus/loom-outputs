## Schedules, Clipping, and Debugging Training

### Advance Organizer

**Goal.** You will write a learning-rate schedule and a gradient clip, test a training pipeline on one batch, and turn a bad loss curve into a *named cause plus an experiment that can rule it out*.

**Refreshers.**

- **Initialization and signal propagation:** the starting weight scale decides whether activations and gradients keep a usable size across layers, vanish, or explode.
- **Momentum, Adam, and AdamW:** these optimizers build each update from running averages of past gradients, and AdamW applies weight decay as a separate shrinking step.

**When this applies.** Use it for any training loop built on forward, loss, zero, backward, step, especially when the loss does something you did not expect.

**Words used below.**

| Term | Plain meaning |
| --- | --- |
| Step | One parameter update from one mini-batch |
| Loss curve | Loss plotted against step number |
| Plateau | The curve goes flat while the loss is still too high |
| Oscillation | The curve swings up and down |
| Divergence | The loss or the weights keep growing |
| `inf` / `NaN` | Floating-point "too big to store" / "not a number" (an undefined result) |

> [!question] Entry Prediction  
> A 10-class classifier reports a loss near 2.30 at step 0, step 100, and step 500. Note that $\ln 10 \approx 2.303$. You can afford to train 50 times longer. Predict what happens, and say what the value 2.30 tells you.

> [!check]- Answer & Why  
> A loss of $\ln 10$ is what you get by giving every one of the 10 classes probability $1/10$. The model is still guessing.
>
> You cannot tell from the curve whether more steps will help. If the optimizer was built with the wrong parameters, or the gradient never reaches the weights, then 50 times more steps repeat the same nothing. **A stalled loss is a symptom to diagnose. More epochs help only when the loss is still moving down, just slowly.**

---

### Conceptual Why + Worked Example

#### Part 1: Step size shapes the curve

Take the smallest possible model: one weight $w$, with loss $L(w) = 5w^2$. The gradient is $10w$. A gradient-descent update with learning rate $\eta$ is

$$
w \leftarrow w - \eta \cdot 10w = (1 - 10\eta)\,w
$$

So every step multiplies $w$ by the same factor. Start at $w = 1$:

| $\eta$ | Factor | Loss at steps 0, 1, 2, 3 | What you see |
| --- | --- | --- | --- |
| 0.01 | 0.9 | 5.00, 4.05, 3.28, 2.66 | Slow descent |
| 0.05 | 0.5 | 5.00, 1.25, 0.31, 0.08 | Fast descent |
| 0.2 | −1 | 5.00, 5.00, 5.00, 5.00 | **Flat**, while $w$ flips between 1 and −1 |
| 0.25 | −1.5 | 5.00, 11.25, 25.31, 56.95 | Divergence |

The row for $\eta = 0.2$ matters: a flat loss can come from a rate that is too **large**. The exact thresholds belong to this toy problem under plain gradient descent, but the lesson carries over: the same symptom can have opposite causes.

#### Part 2: Warmup and decay schedule

A **learning-rate schedule** is a rule that picks $\eta$ from the step number. A common one has two phases:

- **Warmup:** raise the rate gradually from a small value to its peak. The usual explanation is that early weights are random and Adam's running averages rest on very few gradients, so large early steps are risky.
- **Decay:** lower the rate afterwards. Mini-batch gradients are noisy, and smaller steps make the weights jitter less as they settle.

With step index $t = 0, 1, \dots, T-1$, warmup length $W$, and peak $\eta_{\max}$, the linear version is

$$
\eta(t) = \begin{cases} \eta_{\max}\dfrac{t+1}{W} & t < W \\[2mm] \eta_{\max}\dfrac{T-t}{T-W} & t \ge W \end{cases}
$$

For $T = 10$, $W = 3$, $\eta_{\max} = 0.1$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 220" role="img" style="max-width:440px;width:100%;color:inherit">  
<title>Linear warmup and decay schedule (svg_diagram)</title>  
<line x1="50" y1="180" x2="420" y2="180" stroke="currentColor" />  
<line x1="50" y1="25" x2="50" y2="180" stroke="currentColor" />  
<line x1="128" y1="30" x2="128" y2="180" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="50,133 89,87 128,40 167,40 206,60 244,80 283,100 322,120 361,140 400,160" />  
<g fill="currentColor"><circle cx="50" cy="133" r="3" /><circle cx="89" cy="87" r="3" /><circle cx="128" cy="40" r="3" /><circle cx="167" cy="40" r="3" /><circle cx="206" cy="60" r="3" /><circle cx="244" cy="80" r="3" /><circle cx="283" cy="100" r="3" /><circle cx="322" cy="120" r="3" /><circle cx="361" cy="140" r="3" /><circle cx="400" cy="160" r="3" /></g>  
<g fill="currentColor" font-size="12" font-family="sans-serif"><text x="18" y="44">0.1</text><text x="30" y="184">0</text><text x="62" y="30">warmup</text><text x="240" y="50">decay</text><text x="46" y="197">0</text><text x="124" y="197">2</text><text x="396" y="197">9</text><text x="200" y="213">step t</text></g>  
</svg>

The optimizer stores its settings in a list of dictionaries called `param_groups`. To apply a schedule, overwrite `"lr"` there before each step.

```python
def lr_at(t, total, warmup, peak):
    if t < warmup:
        return peak * (t + 1) / warmup             # t+1, so step 0 is not a zero-size step
    return peak * (total - t) / (total - warmup)   # fraction of decay still remaining

def close(a, b):                                   # floats round, so do not test with ==
    return abs(a - b) < 1e-12

assert close(lr_at(0, 10, 3, 0.1), 0.1 / 3)
assert close(lr_at(2, 10, 3, 0.1), 0.1)            # end of warmup
assert close(lr_at(9, 10, 3, 0.1), 0.1 / 7)        # last step
```

Another common shape, *cosine decay*, follows a smooth curve from the peak downward instead of a straight line. You use it the same way.

#### Part 3: Gradient-norm clipping

One unusual batch can produce a huge gradient and throw the weights far away. **Gradient-norm clipping** caps the length of the gradient.

Treat *all* parameter gradients as one long vector. Its length, the **global norm**, is the square root of the sum of all squared entries. If that exceeds a threshold $c$, multiply every entry by $c / \lVert g \rVert$.

**By hand:** let `w.grad = [3, 4]` and `b.grad = [12]`, with $c = 6.5$.

1. Norm: $\sqrt{9 + 16 + 144} = 13$.
2. It exceeds 6.5, so the scale is $6.5 / 13 = 0.5$.
3. Result: `[1.5, 2]` and `[6]`.

Because every entry shares one scale, the **direction is unchanged**. Only the length shrinks.

```python
import torch

w = torch.nn.Parameter(torch.zeros(2))
b = torch.nn.Parameter(torch.zeros(1))
w.grad = torch.tensor([3.0, 4.0])
b.grad = torch.tensor([12.0])

total = torch.nn.utils.clip_grad_norm_([w, b], max_norm=6.5)   # trailing _ : edits .grad in place

assert abs(total.item() - 13.0) < 1e-5                         # returns the norm BEFORE clipping
assert torch.allclose(w.grad, torch.tensor([1.5, 2.0]))
assert torch.allclose(b.grad, torch.tensor([6.0]))
```

Clip **after** `backward()` (the gradients now exist) and **before** `step()` (they have not been used yet).

#### Misconception check: "clipping cures divergence"

Return to $L(w) = 5w^2$ with the divergent rate $\eta = 0.25$. Add clipping at $c = 1$ and start at $w = 0.9$:

| $w$ | Raw gradient | Used gradient | Next $w$ | Loss at $w$ |
| --- | --- | --- | --- | --- |
| 0.90 | 9 | 1 | 0.65 | 4.05 |
| 0.65 | 6.5 | 1 | 0.40 | 2.11 |
| 0.40 | 4 | 1 | 0.15 | 0.80 |
| 0.15 | 1.5 | 1 | −0.10 | 0.11 |
| −0.10 | −1 | −1 | 0.15 | 0.05 |
| 0.15 | 1.5 | 1 | −0.10 | 0.11 |

The explosion is gone, but $w$ now bounces between 0.15 and −0.10 **forever**. The rate is still too high. Clipping limited the damage and left the cause in place.

It also cannot repair bad numbers. With PyTorch's default settings, one `NaN` gradient makes the global norm `NaN`, and multiplying by the resulting scale spreads `NaN` to every gradient.

#### Part 4: The overfit-one-batch test

Before a long run, ask a much easier question: **can this pipeline memorize 8 examples?** Train on the same batch again and again. A working pipeline with enough model capacity and consistent labels should drive the loss close to 0.

Keep the model, loss, and optimizer you intend to use, but remove what deliberately holds the fit back (here, weight decay). Use a constant rate so the schedule is not one more suspect.

```python
import torch
from torch import nn

torch.manual_seed(0)                       # same random starting numbers on a rerun
x = torch.randn(8, 20)                     # (batch=8, features=20)
y = torch.randint(0, 10, (8,))             # (batch=8,) integer class ids

model = nn.Sequential(nn.Linear(20, 64), nn.ReLU(), nn.Linear(64, 10))
opt = torch.optim.AdamW(model.parameters(), lr=1e-2, weight_decay=0.0)
loss_fn = nn.CrossEntropyLoss()            # takes raw logits and applies log-softmax itself

for step in range(300):
    logits = model(x)                      # (8, 10)
    loss = loss_fn(logits, y)              # scalar: mean over the 8 examples
    opt.zero_grad()
    loss.backward()
    norm = torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    opt.step()
    if step % 50 == 0:
        print(step, loss.item(), norm.item())   # expect the first loss near ln(10)

assert loss.item() < 0.01, "cannot memorize 8 examples: investigate before scaling up"
```

The labels here are random, and the test can still pass. That tells you exactly what it checks: gradients flow and updates reduce the loss. It does **not** check that your labels are correct, or how the model does on unseen data.

#### Part 5: From symptom to experiment

A good debugging experiment is one where **your candidate causes predict different outcomes**. Change one thing at a time.

| Symptom | Likely cause | Discriminating experiment |
| --- | --- | --- |
| `NaN` at the first loss, before any update | Bad input values, or undefined math such as `log(0)` or `0/0` | Assert `torch.isfinite(x).all()`; check intermediate results in order |
| `NaN` after some normal steps | Rate too high, causing overflow; or one bad batch | Rerun with rate ÷ 10; inspect the batch at the first bad step |
| Flat from the start | Weights not updating | Print the gradient norm; compare a weight before and after `step()` |
| Flat, weights changing | Rate too small or too large, or a data or loss bug | One-batch test; try rate × 10 and ÷ 10 separately |
| Jagged | Rate too high, or noise from small batches | Track the loss on one fixed *probe batch* that you only measure |

Why `NaN` follows overflow: the largest 32-bit float is about $3.4 \times 10^{38}$. Anything beyond it becomes `inf`, and operations such as `inf - inf` or `0 * inf` give `NaN`. To locate a `NaN` born in the backward pass, temporarily set `torch.autograd.set_detect_anomaly(True)`. It slows training and raises an error pointing to the operation involved.

```mermaid
flowchart TD
    A["Loss curve looks wrong"] --> B{"NaN or inf present?"}
    B -- "Yes" --> C{"At the first loss, before any update?"}
    C -- "Yes" --> D["Check inputs, targets, and hand-written math"]
    C -- "No" --> E["Find first bad step: inspect batch, test lower rate"]
    B -- "No" --> F{"Can it overfit one batch?"}
    F -- "No" --> G["Check gradients, weight changes, loss inputs, rate"]
    F -- "Yes" --> H{"Full-data curve shape?"}
    H -- "Flat" --> I["Check rate and input-label alignment"]
    H -- "Jagged" --> J["Use probe batch: noise or step size?"]
```

**Worked diagnosis.** This log is invented for illustration. The run uses 200 warmup steps.

| Step | Loss | Gradient norm (before clipping) |
| --- | --- | --- |
| 0 | 2.31 | 1.2 |
| 100 | 1.10 | 1.5 |
| 200 | 0.82 | 1.4 |
| 201 | 0.85 | 48 |
| 202 | 6.90 | 310 |
| 203 | NaN | NaN |

1. **Read the order.** The loss at step 202 is measured *after* the update from step 201. So the large gradient at 201 is the first sign of trouble.
2. **Name two causes.** (H1) The peak rate is too high; the failure arrives just as warmup ends. (H2) Step 201's batch contains extreme values. The timing hints at H1 but proves nothing.
3. **Experiment 1.** Pull that batch's examples using their logged indices. Check finiteness, minimum, and maximum. An extreme value supports H2.
4. **Experiment 2.** If the data look normal, rerun with the peak rate divided by 10. If the spike disappears, H1 is supported.
5. **Then choose the fix.** For H1, lower the peak. For H2, repair the data. Clipping is a reasonable guard against occasional large gradients, but it does not replace either repair.

---

### Faded Example

First compute by hand:

- **(i)** Gradients are `[6, 8]` and `[0, 24]`, with $c = 13$. Give the clipped gradients.
- **(ii)** For $T = 100$, $W = 10$, $\eta_{\max} = 3 \times 10^{-4}$, give $\eta(4)$ and $\eta(55)$.

Then fill blanks A to D. The code reuses `lr_at`, `model`, `opt`, and `loss_fn` from above.

```python
total, warmup, peak = 100, 10, 3e-3

for step in range(total):
    x = torch.randn(8, 20)                      # (8, 20)
    y = x[:, :10].argmax(dim=1)                 # (8,) a learnable rule
    lr = ______                                 # A
    for group in opt.param_groups:
        ______                                  # B
    loss = loss_fn(model(x), y)
    opt.zero_grad()
    ______                                      # C
    norm = ______                               # D: cap the global norm at 1.0
    opt.step()
```

> [!question] Complete the loop  
> Write your answers to (i), (ii), and A to D. Then say why D cannot go before C.

> [!check]- Answer & Why  
> **(i)** The norm is $\sqrt{36 + 64 + 0 + 576} = 26$, so the scale is 0.5. The result is `[3, 4]` and `[0, 12]`. One norm covers both tensors; clipping each separately would change the overall direction.
>
> **(ii)** $\eta(4) = 3\times10^{-4} \cdot 5/10 = 1.5\times10^{-4}$. $\eta(55) = 3\times10^{-4} \cdot 45/90 = 1.5\times10^{-4}$. The same rate occurs once going up and once coming down.
>
> 
>
```python
lr = lr_at(step, total, warmup, peak)                                    # A
group["lr"] = lr                                                         # B
loss.backward()                                                          # C
norm = torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)  # D
```
>
> D cannot precede C because `zero_grad()` has just cleared the old gradients and `backward()` has not yet produced new ones. There would be nothing to clip, and the fresh gradients would then reach `step()` unclipped.

---

### Boundary Conditions & Failure Modes

**One-batch test**

- *A failure is not always a code bug.* The model may be too small, or the rate badly chosen.
- *The floor may be above 0.* If two identical inputs have different labels, the best the model can do is give each label probability 0.5.
- *A pass is narrow evidence.* Misaligned labels can be memorized too. Print a few input-label pairs and read them.

**Clipping**

- *Threshold too low:* if nearly every step is clipped, you are changing the training behavior, not catching rare spikes. Log the returned norm and compare it with $c$.
- *It caps the gradient, not every optimizer's step.* Under plain gradient descent the step length is at most $\eta c$. Momentum and Adam build the step from history, so that simple bound does not describe them.

**Schedules**

- *$T$ counts steps, not epochs.* Compute it as epochs × batches per epoch. Passing the number of epochs ends the decay far too early.
- *The linear formula needs $0 \le t < T$ and $W < T$.*

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Implement from memory  
> Write `clip_by_global_norm(grads, max_norm)` for a list of tensors without using `clip_grad_norm_`. Edit in place and return the norm from before clipping. Add asserts for `[[2, -4]]` and `[4]` with `max_norm=3`, then with `max_norm=10`.
>
> Also give the rate at steps 1, 3, and 8 for $T=12$, $W=4$, $\eta_{\max}=0.8$.

> [!check]- Answer & Why
>
> 
>
```python
import torch

def clip_by_global_norm(grads, max_norm):
    total = torch.sqrt(sum((g ** 2).sum() for g in grads))  # one norm over everything
    if total > max_norm:                                    # only ever shrink
        for g in grads:
            g.mul_(max_norm / total)                        # in place, shared scale
    return total

a, b = torch.tensor([[2.0, -4.0]]), torch.tensor([4.0])     # shapes (1, 2) and (1,)
assert abs(clip_by_global_norm([a, b], 3.0).item() - 6.0) < 1e-6
assert torch.allclose(a, torch.tensor([[1.0, -2.0]]))
assert torch.allclose(b, torch.tensor([2.0]))

a, b = torch.tensor([[2.0, -4.0]]), torch.tensor([4.0])
clip_by_global_norm([a, b], 10.0)
assert torch.equal(a, torch.tensor([[2.0, -4.0]]))          # under the cap: untouched
assert torch.equal(b, torch.tensor([4.0]))
```
>
> Rates: step 1 gives $0.8 \cdot 2/4 = 0.4$; step 3 gives 0.8; step 8 gives $0.8 \cdot 4/8 = 0.4$.
>
> Note that `NaN > max_norm` is `False`, so this version silently leaves a `NaN` gradient in place. A real loop should check that the returned norm is finite.

> [!question] 2. Name a cause and an experiment  
> **A.** The very first loss printed is `NaN`. A teammate proposes lowering the learning rate.
>
> **B.** A 10-class one-batch test falls from 2.30 and flattens at 1.46. Ten times more steps do not move it. *Hint: what is the smallest cross-entropy possible if the values entering the loss's softmax are confined to the range 0 to 1?*
>
> **C.** With batch size 4, the per-step loss swings between 0.4 and 1.6 while drifting downward.

> [!check]- Answer & Why  
> **A.** The rate cannot be the cause: no update has happened yet. Suspect the inputs or the forward math. Check `torch.isfinite` on the inputs, then on each layer's output in order. The first non-finite result locates the fault.
>
> **B.** A likely cause is applying softmax in the model and then again inside `CrossEntropyLoss`. The inner output lies between 0 and 1, so the best case is a 1 for the correct class and 0 for the other nine. The outer softmax then gives probability $e/(e+9)$, and the loss is $\ln(e+9) - 1 \approx 1.461$. **Experiment:** print one row of what enters the loss. If it is non-negative and sums to 1, it is already a probability row. Remove the extra softmax and rerun; the loss should pass below 1.46.
>
> **C.** The candidates are batch noise and too large a rate. Record the loss on a fixed probe batch. A smooth probe curve beside a jagged training curve points to sampling noise. Large swings in the probe loss point to step size. To confirm, change one at a time: batch size 64 should cut the standard error of the gradient to about a quarter ($\sqrt{4/64}$), while rate ÷ 10 tests the step-size explanation.

> [!question] 3. Transfer: the extended run  
> A run used `lr_at` with `total=1000`, `warmup=100`, `peak=1e-3`. A colleague extends the loop to 1500 steps but leaves `total` unchanged. The loss falls until about step 1000, then climbs. What is happening, and would clipping fix it?

> [!check]- Answer & Why  
> Past $T$, the numerator $T - t$ is negative. At step 1200 the rate is $10^{-3} \cdot (1000 - 1200)/900 \approx -2.2 \times 10^{-4}$. A negative rate reverses the update's direction, so the optimizer pushes the loss **up**.
>
> Clipping would not fix this. It can only shrink the gradient; the sign of the rate stays wrong.
>
> **Experiment:** log the rate next to the loss. **Fix:** plan the full length up front with `total=1500`, and add `assert 0 <= t < total` inside `lr_at` so the mistake fails loudly.

---

### Retention Anchors

**Decision triggers**

- New or edited pipeline → overfit one batch.
- `NaN` → ask first whether any update had happened.
- Flat loss → check that weights change before training longer.
- Jagged loss → separate batch noise from step size with a probe batch.
- Occasional gradient spikes → consider clipping, after checking the data and rate.

**Invariants**

- Loop order: set rate → forward → loss → zero → backward → clip → step.
- Global-norm clipping changes length, never direction, of the gradient.
- Log loss, learning rate, and pre-clip gradient norm together.

**Error traps**

- "More epochs will fix the stall."
- "Clipping will fix the divergence."
- "It memorized one batch, so it will work on new data."
- Changing three settings at once, then not knowing which one mattered.

**Next:** the one-batch test says nothing about unseen data. The next unit takes up that question.
