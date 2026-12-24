## Generalization and Regularization

### Advance Organizer

You can already run the forward → loss → zero → backward → step cycle. This unit asks whether the trained model works on examples it did **not** train on.

- **From ch00.it13:** a model with parameters is fitted by lowering a loss, and *generalization* means the loss also stays low on new examples.
- **From ch03.it05:** an `nn.Module` holds the parameters, a `DataLoader` supplies mini-batches, and a validation loop measures loss on held-out data without updating anything.

You will add four tools:

| Term | Plain meaning |
| --- | --- |
| **Generalization gap** | How much worse the loss is on held-out data than on training data |
| **Dropout** | Randomly zeroing some values during training |
| **Early stopping** | Keeping the weights from the best validation epoch and quitting when progress stops |
| **Train versus eval mode** | A switch that tells layers such as dropout how to behave |

**Regularization** means a change to training intended to improve performance on new data, often at some cost to the fit on training data.

> [!question] Entry Prediction  
> A layer outputs `[2, 4, 6, 8]`, and the next layer adds them up, giving 20. During training, you zero each number with probability 0.5. When you later use the model, you zero nothing.
>
> What sum does the next layer see **on average** during training? Why might that be a problem?

> [!check]- Answer & Why  
> The average is **10**, because each number is present only half the time. When you use the model, the sum is **20**. The next layer would be trained on inputs of one size and then used on inputs twice as large. Dropout needs a correction for this, which you will trace below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one training run

These numbers are made up to show a common pattern. Both losses are measured the same way, with dropout switched off.

| Epoch | Training loss | Validation loss | Validation − training |
| --- | --- | --- | --- |
| 1 | 1.20 | 1.25 | 0.05 |
| 2 | 0.80 | 0.90 | 0.10 |
| 3 | 0.55 | 0.70 | 0.15 |
| 4 | 0.40 | **0.62** | 0.22 |
| 5 | 0.28 | 0.65 | 0.37 |
| 6 | 0.18 | 0.72 | 0.54 |
| 7 | 0.10 | 0.83 | 0.73 |

Training loss falls every epoch. Validation loss falls, reaches its lowest point at epoch 4, then rises. After epoch 4 the model keeps getting better at the training examples and worse at the held-out ones.

#### Representational: the same run as a picture

**Loss curves (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img">  
<title>Training and validation loss by epoch (svg_diagram)</title>  
<line x1="50" y1="270" x2="530" y2="270" stroke="currentColor" />  
<line x1="50" y1="270" x2="50" y2="20" stroke="currentColor" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="24" y="274">0.0</text><text x="24" y="184">0.5</text><text x="24" y="94">1.0</text>  
<text x="56" y="288">1</text><text x="131" y="288">2</text><text x="206" y="288">3</text><text x="281" y="288">4</text><text x="356" y="288">5</text><text x="431" y="288">6</text><text x="506" y="288">7</text>  
<text x="270" y="305">epoch</text><text x="56" y="20">loss</text>  
<text x="292" y="262">best validation (epoch 4)</text>  
<text x="518" y="190">gap 0.73</text>  
<text x="360" y="40">solid: validation</text><text x="360" y="58">dashed: training</text>  
</g>  
<polyline points="60,45 135,108 210,144 285,158 360,153 435,140 510,121" fill="none" stroke="`#dc2626`" stroke-width="3" />  
<polyline points="60,54 135,126 210,171 285,198 360,220 435,238 510,252" fill="none" stroke="`#2563eb`" stroke-width="3" stroke-dasharray="7 4" />  
<line x1="285" y1="270" x2="285" y2="100" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="510" y1="121" x2="510" y2="252" stroke="currentColor" stroke-width="1.5" />  
</svg>

#### Abstract: the generalization gap

$$
G = L_{\text{val}} - L_{\text{train}}
$$

A growing $G$ together with a rising $L_{\text{val}}$ is the signature of **overfitting**. The gap is a diagnostic. The quantity you want to lower is $L_{\text{val}}$, which stands in for loss on new data.

#### Early stopping: acting on the curve

**Early stopping** follows three rules:

1. After each epoch, if validation loss is a new best, save a copy of the weights.
2. Otherwise, add one to a counter of epochs without improvement.
3. When the counter reaches the **patience** (the number of bad epochs you will tolerate), stop and restore the saved copy.

**Worked trace with patience 2**

| Epoch | Val loss | New best? | Counter | Action |
| --- | --- | --- | --- | --- |
| 1–3 | 1.25, 0.90, 0.70 | yes | 0 | save each time |
| 4 | 0.62 | yes | 0 | save |
| 5 | 0.65 | no | 1 | continue, since one bad epoch may be noise |
| 6 | 0.72 | no | 2 | stop and restore epoch 4 |

You stop at epoch 6 but **use the epoch 4 weights**. Epoch 7 never runs.

> [!question] Faded Example: fill the two blanks
>
> 
>
```python
def early_stop(val_losses, patience):
    best, best_epoch, bad = float("inf"), 0, 0
    for epoch, val in enumerate(val_losses, start=1):  # counts 1, 2, 3, ...
        if val < best:
            best, best_epoch, bad = val, epoch, ____
        else:
            bad += 1
            if ____:
                break
    return best_epoch, epoch

run = [1.25, 0.90, 0.70, 0.62, 0.65, 0.72, 0.83]
assert early_stop(run, patience=2) == (4, 6)
```

> [!check]- Answer & Why  
> The blanks are `0` and `bad == patience`.
>
> The counter resets to 0 because patience counts bad epochs **in a row**. Without the reset, scattered noisy epochs would add up and stop a run that is still improving. The function returns two different epochs because the best one and the last one you ran are not the same.

#### Dropout: concrete trace

A **mask** is a list of 0s and 1s with the same shape as the values: 0 means drop, 1 means keep. The drop probability is $p$. PyTorch uses **inverted dropout**: it divides the survivors by $1-p$ during training.

Take $x = [2,4,6,8]$, $p = 0.5$, and suppose the random mask is `[1, 0, 1, 1]`.

| Step | Values | Sum | Why |
| --- | --- | --- | --- |
| Input | `[2, 4, 6, 8]` | 20 | Starting values |
| Apply mask | `[2, 0, 6, 8]` | 16 | Remove the dropped value |
| Divide by 0.5 | `[4, 0, 12, 16]` | 32 | Make up for values that are missing on average |

The sum is 32, not 20. The correction does **not** restore the sum on each pass. The opposite mask `[0, 1, 0, 0]` gives `[0, 8, 0, 0]`, with sum 8. At $p=0.5$ these two masks are equally likely, and their average is $(32+8)/2 = 20$. Every mask pairs off this way, so the average over all masks is 20.

#### Dropout: the invariant rule

Let $m_i$ be 1 with probability $1-p$ and 0 with probability $p$, for $p<1$.

$$
\text{training: } y_i = \frac{m_i x_i}{1-p} \qquad \text{evaluation: } y_i = x_i
$$

$$
\mathbb{E}[y_i] = (1-p)\cdot\frac{x_i}{1-p} + p\cdot 0 = x_i
$$

The *expected* (long-run average) training output equals the evaluation output, so no rescaling is needed when you use the model.

Backpropagation follows the local-times-upstream rule:

$$
\frac{\partial L}{\partial x_i} = \frac{\partial L}{\partial y_i}\cdot\frac{m_i}{1-p}
$$

A dropped value receives **zero gradient through dropout** on that pass.

> [!question] Faded Example: forward and backward  
> Let $x = [4, 8, 12, 16]$, $p = 0.2$, mask `[0, 1, 1, 0]`, and $L = \sum_i y_i$. Find $y$ and $\partial L / \partial x$. (A four-value mask need not drop exactly 20% of them.)

> [!check]- Answer & Why  
> The scale is $1/(1-0.2) = 1.25$.
>
> $y = [0, 10, 15, 0]$ and $\partial L/\partial x = [0, 1.25, 1.25, 0]$.
>
> Each output of a sum has upstream gradient 1. The local derivative is the mask times the scale, the same factor used going forward.

#### Train versus eval mode

Every `nn.Module` has a true/false attribute called `training`. `model.train()` sets it to `True` and `model.eval()` sets it to `False`, for the module **and all its child modules**. `nn.Dropout` reads it to decide which formula to use.

```python
import torch
from torch import nn

x = torch.tensor([2., 4., 6., 8.], requires_grad=True)
drop = nn.Dropout(p=0.5)

drop.train()
y = drop(x)                                   # a fresh random mask on each call
assert torch.all((y == 0) | (y == 2 * x))     # dropped, or kept and doubled
y.sum().backward()
assert torch.equal(x.grad, 2.0 * (y != 0))    # gradient follows the mask

drop.eval()
z = drop(x)
assert torch.equal(z, x)                      # nothing dropped or scaled
assert z.requires_grad                        # gradients are still tracked
```

If you call the function form `torch.nn.functional.dropout` inside your own module, pass `training=self.training`. Its default is `training=True`, so `model.eval()` alone will not switch it off.

#### Putting it together

```python
import copy
import torch

def evaluate(model, loader, loss_fn):
    model.eval()                      # layer behavior: dropout off
    total, n = 0.0, 0
    with torch.no_grad():             # autograd: record no graph
        for xb, yb in loader:
            total += loss_fn(model(xb), yb).item() * len(xb)
            n += len(xb)
    return total / n                  # per-example mean, even if the last batch is small

def fit(model, train_loader, val_loader, loss_fn, opt, max_epochs=50, patience=2):
    best_val, best_state, bad = float("inf"), None, 0
    for epoch in range(max_epochs):
        model.train()                 # evaluate() left the model in eval mode
        for xb, yb in train_loader:
            loss = loss_fn(model(xb), yb)
            opt.zero_grad()
            loss.backward()
            opt.step()
        val = evaluate(model, val_loader, loss_fn)
        if val < best_val:
            best_val, bad = val, 0
            best_state = copy.deepcopy(model.state_dict())
        else:
            bad += 1
            if bad == patience:
                break
    model.load_state_dict(best_state)
    return best_val
```

`state_dict()` is a dictionary from names to the module's tensors, and `load_state_dict` copies saved values back. The `deepcopy` matters: the dictionary refers to the live tensors, which `opt.step()` changes in place. Without a copy, your "best" weights would silently follow the latest ones. The code assumes `loss_fn` returns the mean over a batch.

### First-Principles Mechanism & Misconceptions

#### Why the gap appears, and why each fix can help

Training lowers loss on the examples it sees. A flexible model can do that in two ways: by learning patterns that also hold for new examples, or by fitting accidents of this particular sample. Training loss cannot tell these apart. Held-out loss can.

| Fix | Causal idea | Cost or risk |
| --- | --- | --- |
| More training data from the same source | Accidents of individual examples are harder to fit and matter less | Data costs time and money |
| Dropout | No later layer can count on a particular value being present (a useful intuition, not a proof) | Noisier, often slower training |
| Weight decay | Pulls weights toward zero, discouraging large weights | Too much prevents fitting real patterns |
| Early stopping | Limits how long the model can keep fitting accidents | Stopping too soon underfits |
| Smaller model | Less freedom to fit accidents | May be unable to represent the pattern |

#### Misconception 1: "`model.eval()` turns off gradient tracking"

**Predict:** after `model.eval()`, is `model(x).requires_grad` true or false?

> [!question] Commit before opening  
> Write down `True` or `False`, with a reason.

> [!check]- Answer & Why  
> **It is `True`** for a model with trainable parameters. `eval()` changes layer behavior. It does not tell autograd to stop recording.

**Refute:**

```python
model = nn.Sequential(nn.Linear(4, 8), nn.ReLU(), nn.Dropout(0.5), nn.Linear(8, 1))
x = torch.ones(2, 4)

model.eval()
assert model(x).requires_grad             # graph is still recorded
with torch.no_grad():
    assert not model(x).requires_grad     # now it is not
```

**Repair:** treat these as two independent switches.

|  | Gradient tracking on | Inside `torch.no_grad()` |
| --- | --- | --- |
| `model.train()` | Normal training | Dropout **still drops**, no graph |
| `model.eval()` | Dropout off, gradients available for inspection | Normal validation and inference (using the trained model) |

#### Misconception 2: "More regularization always improves validation loss"

**Predict:** you raise dropout from 0.2 to 0.8. The gap shrinks. Did the model improve?

> [!question] Choose the best $p$  
> Illustrative results:
>
| $p$ | Training loss | Validation loss | Gap |
| --- | --- | --- | --- |
| 0.0 | 0.10 | 0.83 | 0.73 |
| 0.2 | 0.25 | 0.55 | 0.30 |
| 0.5 | 0.42 | 0.58 | 0.16 |
| 0.8 | 0.95 | 1.00 | 0.05 |

> [!check]- Answer & Why  
> **Choose $p = 0.2$**, the lowest validation loss. At 0.8 the gap is tiny because the model does badly on **both** sets. So much is removed that it underfits.

**Refute:** the gap shrinks all the way down the table, while validation loss falls and then rises.

**Repair:** choose the amount of regularization by validation loss. Use the gap to decide which direction to try next.

#### Boundary conditions

- **Different source:** suppose training and validation photos were taken in daylight, but the model is used at night. Dropout, weight decay, early stopping, and more daylight data are not repairs for this. You need data that represents night conditions.
- **Reused validation data:** if you pick the stopping epoch and $p$ using validation loss, that loss becomes an optimistic estimate. Report final performance on a test set you did not use for choices.
- **Noisy curves:** a small rise may come from the particular validation sample. Patience protects against reacting to one bad epoch, but guarantees nothing.
- **Dropout's average:** the expectation rule holds for the dropout layer's output. After later nonlinear layers, eval mode is generally **not** exactly the average over all masks.

#### Choosing a next step

```mermaid
flowchart TD
    A["Measure train and validation loss in eval mode"] --> B{"Training loss too high for the task?"}
    B -- Yes --> U["Underfitting: try less regularization, longer training, or a bigger model"]
    B -- No --> C{"Validation loss far above training loss?"}
    C -- Yes --> O["Overfitting: try more data, dropout, weight decay, early stopping, or a smaller model"]
    C -- No --> D{"Loss also low on data from the place of use?"}
    D -- Yes --> K["Keep the model"]
    D -- No --> S["Source mismatch: get data that represents that place"]
```

"Too high" and "far above" depend on the task and the accuracy you need. There is no universal threshold.

### Contrasting Cases

| Case | Train | Validation | Reading | Sensible move |
| --- | --- | --- | --- | --- |
| A: overfit | 0.05 | 0.90 | Low training loss, large gap | Add regularization or data |
| B: underfit | 1.40 | 1.45 | Both high, small gap | Reduce regularization or increase model size |
| C: healthy, if 0.25 meets the need | 0.21 | 0.25 | Both low, small gap | Keep, then check on test data |
| D: measurement artifact | 0.60, averaged during training with dropout on | 0.45, in eval mode | Unlike quantities are being compared | Re-measure both with `evaluate` |

**Non-example of a problem these tools solve:** training loss 0.20, validation loss 0.22, loss at the place of use 1.30. The first two show no large gap. The failure is a source mismatch.

**Related contrast:** the overfit-one-batch test *wants* the model to memorize, to check that the training code can learn at all. Switch regularization off for it: set dropout to 0 and weight decay to 0.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why does training-mode dropout divide survivors by $1-p$? Show the calculation for one value.

> [!check]- Answer & Why  
> A value survives with probability $1-p$, so
>
> $$
> \mathbb{E}[y] = (1-p)\frac{x}{1-p} + p\cdot 0 = x
> $$
>
> Without division, the average would be $(1-p)x$, while evaluation would supply $x$. The division matches the **averages**, not every individual pass.

> [!question] 2. Trace a new vector  
> Let $x = [3, -6, 9, 12]$, $p = 0.25$, mask `[1, 1, 0, 1]`, and $L=\sum_i y_i$. Give the training output, the gradient with respect to $x$, and the eval output.

> [!check]- Answer & Why  
> The scale is $1/0.75 = 4/3$.
>
> - Training output: $[4, -8, 0, 16]$
> - Gradient: $[4/3, 4/3, 0, 4/3]$
> - Eval output: $[3, -6, 9, 12]$
>
> The third value is dropped, so neither its value nor its gradient passes through. Eval mode uses no mask and no scaling.

> [!question] 3. Discriminate  
> Name the problem and one move for each. All losses are measured in eval mode, and the target is about 0.3.
>
> - Run X: train 1.90, validation 1.95
> - Run Y: train 0.05, validation 1.10
> - Run Z: train 0.20, validation 0.22, field data 1.30

> [!check]- Answer & Why
>
> - **X underfits:** training loss itself is far from the target. Reduce regularization, train longer, or enlarge the model.
> - **Y overfits:** the model fits training data but not held-out data. Try more data, dropout, weight decay, early stopping, or a smaller model.
> - **Z has a source mismatch**, assuming field data is measured correctly with the same loss. Obtain data that represents field conditions. A small train–validation gap says nothing certain about a different source.

> [!question] 4. Novel transfer: find the silent bug
>
> 
>
```python
model.train()
for epoch in range(20):
    train_one_epoch(model, train_loader)     # updates weights, never sets mode
    model.eval()
    val = val_loss(model, val_loader)        # uses no_grad, never sets mode
```
>
> What happens, why is there no error, and how do you fix it?

> [!check]- Answer & Why  
> Epoch 1 trains with dropout. Epochs 2–20 train **without** it, because `model.eval()` stays in effect until something changes it. Training in eval mode is legal and gradients still flow, so nothing raises an error.
>
> Move `model.train()` inside the loop, before `train_one_epoch`. A guard such as `assert model.training` at the start of that function would catch the mistake.

> [!question] 5. Spiral link: model, loss, and validation loop  
> A classmate says, "My training loss is 0.001, so the model has learned the task, and `no_grad` in my validation loop makes `eval()` unnecessary." Correct both claims.

> [!check]- Answer & Why  
> Low training loss shows the parameters fit the **training examples**. Generalization must be measured on held-out data (ch00.it13).
>
> `no_grad` controls graph recording, while `eval()` controls layer behavior. A validation loop with dropout needs `eval()` to turn it off, and normally uses `no_grad` to save memory and computation (ch03.it05).

### Retention Anchors

**Primitives**

- Gap: $G = L_{\text{val}} - L_{\text{train}}$, with both measured the same way.
- Dropout in training: mask, then divide by $1-p$. In eval: pass values through unchanged.
- Early stopping: save the best, count bad epochs in a row, restore the best.

**Causal edges**

- Fitting accidents of the training sample → lower training loss without matching validation gains → wider gap.
- Random removal plus scaling → noisy training with the same expected dropout output.
- Too much regularization → failure to fit real patterns → higher validation loss.
- `train()` / `eval()` → layer behavior. `no_grad()` → graph recording.

**Refuted misconceptions**

- `model.eval()` does **not** turn off gradient tracking.
- A smaller gap or more regularization does **not** necessarily mean a better model.

**Next Steps**

Before continuing, run `early_stop` with patience 1 and 3 on `[1.0, 0.8, 0.85, 0.7, 0.75, 0.78, 0.9]`, predicting each result first. Then continue to ch04.it05, Reproducible Runs, which covers how to run a training experiment so that it can be repeated and compared.

> [!question] Predict both results  
> What does `early_stop` return for each patience?

> [!check]- Answer & Why  
> Patience 1 returns `(2, 3)`: it quits at the first bad epoch and misses the later improvement. Patience 3 returns `(4, 7)`: it survives the bump, finds 0.7 at epoch 4, then stops after three bad epochs. More patience costs extra training but can get past temporary rises.
