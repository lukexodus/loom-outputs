## Momentum, Adam, and AdamW

### Advance Organizer

**Goal.** Compute two optimizer steps by hand, then write AdamW yourself and check it against `torch.optim`.

**Refresher (mini-batch SGD loop).** Each iteration clears gradients, runs the forward pass, computes the loss, calls `backward()`, then takes a step that applies $w \leftarrow w - \eta g$.

**When this applies.** You already have a gradient and must turn it into a weight change. Only the step line of the loop changes.

**Words used here**

| Term | Plain meaning |
| --- | --- |
| Optimizer | The code that turns gradients into weight changes |
| State | Numbers the optimizer remembers between steps |
| Running average | A blend of "what I remembered" and "what I just saw" |
| $w, g, \eta, t$ | Weight, its gradient, learning rate, step number (starting at 1) |

Every formula below works **entry by entry**: each number in a weight tensor gets its own calculation and its own memory.

> [!question] Entry Prediction  
> A model has two weights, both equal to 1. Their gradients are $10$ and $0.1$, and $\eta = 0.1$.
>
> 1. How far does SGD move each weight?
> 2. Guess: on its first step, will Adam also move the first weight 100 times farther than the second?

> [!check]- Answer & Why
>
> 1. SGD moves them by $\eta g$, which is $1.0$ and $0.01$. One learning rate serves two very different gradient sizes.
> 2. No. Adam moves **both by about 0.1**. It divides each gradient by that weight's own typical gradient size, so the factor of 100 cancels. The worked example shows the arithmetic.

---

### Conceptual Why + Worked Example

#### The problem

Recall that the gradient vector collects one partial derivative per weight, and stepping against it goes downhill. Those partial derivatives can differ hugely in size. They can also flip sign from one mini-batch to the next.

We use these **made-up gradients** so the arithmetic stays visible. Start at $w = (1, 1)$ with $\eta = 0.1$.

| Step | Gradient for $w_1$ | Gradient for $w_2$ |
| --- | --- | --- |
| 1 | $10$ | $0.1$ |
| 2 | $10$ (same direction) | $-0.1$ (flipped) |

**Plain SGD baseline:** step 1 gives $(0,\ 0.99)$ and step 2 gives $(-1,\ 1.00)$. The second weight went forward and then straight back.

#### Idea 1: momentum (remember the direction)

**Momentum** steps along an accumulated gradient, stored in a buffer $b$:

$$
b_t = \mu\, b_{t-1} + g_t, \qquad w_t = w_{t-1} - \eta\, b_t, \qquad b_0 = 0
$$

We use $\mu = 0.9$, so 90% of the old buffer is kept.

| Step | Buffer $b$ | New $w$ | Why |
| --- | --- | --- | --- |
| 1 | $(10,\ 0.1)$ | $(0,\ 0.99)$ | Nothing remembered yet, so it matches SGD |
| 2 | $0.9(10, 0.1) + (10, -0.1) = (19,\ -0.01)$ | $(-1.9,\ 0.991)$ | Agreeing gradients add up, opposing ones nearly cancel |

Unrolled with summation notation, $b_t = \sum_{i=1}^{t} \mu^{t-i} g_i$. Older gradients get smaller weights. For a constant gradient $g$, the buffer approaches $g/(1-\mu) = 10g$, so steps can become 10 times larger than SGD's.

PyTorch does **not** multiply $g_t$ by $(1-\mu)$ by default. Some textbooks do, and their numbers will not match.

#### Idea 2: per-parameter adaptive scaling (give each weight its own step size)

**Adam** keeps two running averages for each weight:

$$
m_t = \beta_1 m_{t-1} + (1-\beta_1)\,g_t \qquad \text{(average gradient: direction)}
$$

$$
v_t = \beta_2 v_{t-1} + (1-\beta_2)\,g_t^2 \qquad \text{(average squared gradient: size)}
$$

Both start at 0, which makes early values too small. At step 1, $m_1 = 0.1\,g_1$, ten times too small. **Bias correction** repairs this:

$$
\hat m_t = \frac{m_t}{1-\beta_1^t}, \qquad \hat v_t = \frac{v_t}{1-\beta_2^t}, \qquad w_t = w_{t-1} - \eta\,\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}
$$

Why this divisor works:

- Unrolled, $m_t = (1-\beta_1)\sum_{i=1}^t \beta_1^{t-i} g_i$. The weights in front of the $g_i$ add to $1-\beta_1^t$. Dividing by that total turns $m_t$ into a true weighted mean.
- $\sqrt{\hat v_t}$ is the typical magnitude of this weight's gradient. Dividing by it removes the gradient's units and scale.
- $\epsilon$ is a tiny number that prevents division by zero.

The usual settings are $\beta_1 = 0.9$, $\beta_2 = 0.999$, $\epsilon = 10^{-8}$. ($v$ is often called the "variance" estimate, but it does not subtract the mean first.)

**Hand trace** ($\epsilon$ is negligible here):

| Quantity | $w_1$, step 1 | $w_2$, step 1 | $w_1$, step 2 | $w_2$, step 2 |
| --- | --- | --- | --- | --- |
| $g$ | $10$ | $0.1$ | $10$ | $-0.1$ |
| $m$ | $1.0$ | $0.01$ | $1.9$ | $-0.001$ |
| $v$ | $0.1$ | $0.00001$ | $0.1999$ | $0.00001999$ |
| $\hat m$ | $10$ | $0.1$ | $10$ | $-0.005263$ |
| $\hat v$ | $100$ | $0.01$ | $100$ | $0.01$ |
| $\eta\,\hat m/\sqrt{\hat v}$ | $0.1$ | $0.1$ | $0.1$ | $-0.005263$ |
| New $w$ | $0.9$ | $0.9$ | $0.8$ | $0.905263$ |

The steady weight keeps moving by $\eta$. The flip-flopping weight barely moves, because its mean is near zero while its typical size is not. Because each entry is rescaled separately, Adam's step no longer points in the steepest-descent direction.

#### Idea 3: decoupled weight decay (shrink weights separately)

**Weight decay** pulls weights toward zero, to discourage large values. $\lambda$ sets its strength. There are two ways to do it.

- **L2 penalty:** add $\frac{\lambda}{2}\sum_i w_i^2$ to the loss. The gradient becomes $g + \lambda w$, which then passes through $m$ and $v$.
- **Decoupled decay (AdamW):** first shrink $w \leftarrow (1-\eta\lambda)\,w$, then run Adam on the **unchanged** $g$.

```mermaid
flowchart TD
    W["old weight w"] --> D["AdamW decay: w x (1 - eta x lambda)"]
    G["gradient g from backward"] --> M["m: running mean of g"]
    G --> V["v: running mean of g squared"]
    M --> MH["m_hat: bias corrected"]
    V --> VH["v_hat: bias corrected"]
    MH --> R["ratio = m_hat / (sqrt v_hat + eps)"]
    VH --> R
    D --> U["new w = decayed w - eta x ratio"]
    R --> U
    W -. "Adam with L2 instead: lambda x w is added to g" .-> G
```

The diagram shows both routes. AdamW uses the solid decay box and skips the dashed arrow. L2 uses the dashed arrow and skips the decay box.

PyTorch's documentation likewise says AdamW's decay does not accumulate in the momentum nor variance. [docs.pytorch.org](https://docs.pytorch.org/docs/main/generated/torch.optim.AdamW.html)

**Same trace with** $\lambda = 0.1$, so $1-\eta\lambda = 0.99$:

| Method | $w$ after step 1 | $w$ after step 2 |
| --- | --- | --- |
| Adam, no decay | $(0.9,\ 0.9)$ | $(0.8,\ 0.905263)$ |
| Adam + L2 | $(0.9,\ 0.9)$ | $(0.800003,\ 0.836796)$ |
| AdamW | $(0.89,\ 0.89)$ | $(0.7811,\ 0.886363)$ |

**AdamW step 1:** decay gives $0.99$, then Adam subtracts $0.1$, giving $0.89$.

**AdamW step 2:** $0.89 \times 0.99 = 0.8811$. Then subtract $0.1$ for $w_1$ and add $0.005263$ for $w_2$.

**Misconception refuted: "weight decay and an L2 penalty are the same thing."** At step 1, L2 had **no visible effect**. It changed the gradients to $10.1$ and $0.2$, but Adam's division cancelled the change in size. At step 2, the stored history moved $w_2$ to a very different place from AdamW.

They **are** identical under plain SGD without momentum:

$$
w - \eta(g + \lambda w) = (1-\eta\lambda)\,w - \eta g
$$

With momentum or Adam, the L2 term enters the optimizer's memory, so the two differ.

#### Implementation

The trailing underscore means in-place. `add_(g, alpha=c)` adds $c \cdot g$. `addcmul_(g, g, value=c)` adds $c \cdot g \cdot g$. `@torch.no_grad()` turns graph recording off for the whole method.

```python
import torch
torch.set_default_dtype(torch.float64)   # tight numerical comparison

class MyAdamW:
    def __init__(self, params, lr=1e-3, betas=(0.9, 0.999),
                 eps=1e-8, weight_decay=0.01):
        self.params = list(params)
        self.lr, self.eps, self.wd = lr, eps, weight_decay
        self.b1, self.b2 = betas
        # each parameter tensor gets its own memory, same shape as itself
        self.state = [{"t": 0,
                       "m": torch.zeros_like(p),
                       "v": torch.zeros_like(p)} for p in self.params]

    @torch.no_grad()                     # updating weights is not part of the model
    def step(self):
        for p, s in zip(self.params, self.state):
            if p.grad is None:           # no gradient: skip entirely
                continue
            g, m, v = p.grad, s["m"], s["v"]
            s["t"] += 1                  # count from 1, or 1 - beta**t is zero
            p.mul_(1 - self.lr * self.wd)                  # decoupled decay
            m.mul_(self.b1).add_(g, alpha=1 - self.b1)     # direction
            v.mul_(self.b2).addcmul_(g, g, value=1 - self.b2)  # size
            m_hat = m / (1 - self.b1 ** s["t"])            # do not overwrite m
            v_hat = v / (1 - self.b2 ** s["t"])
            p.sub_(self.lr * m_hat / (v_hat.sqrt() + self.eps))

def train(make_opt):
    x = torch.tensor([[1., 2.], [3., -1.], [0.5, 0.5]])    # (3, 2)
    y = torch.tensor([[1.], [0.], [2.]])                   # (3, 1)
    W = torch.tensor([[0.3], [-0.2]], requires_grad=True)  # (2, 1)
    b = torch.tensor([0.1], requires_grad=True)            # (1,)
    opt = make_opt([W, b])
    for _ in range(50):
        W.grad = None; b.grad = None
        loss = ((x @ W + b - y) ** 2).mean()
        loss.backward()
        opt.step()
    return W.detach(), b.detach()

kw = dict(lr=0.05, weight_decay=0.1)
mine = train(lambda p: MyAdamW(p, **kw))
ref  = train(lambda p: torch.optim.AdamW(p, **kw))
for a, r in zip(mine, ref):
    assert torch.allclose(a, r, rtol=1e-10, atol=1e-12)
print("matches torch.optim.AdamW")
```

This test and the traces above were checked with PyTorch 2.5.1 on CPU. PyTorch's defaults are lr=0.001, betas=(0.9, 0.999), eps=1e-08, weight_decay=0.01. Note that AdamW applies decay even if you never ask for it. [docs.pytorch.org](https://docs.pytorch.org/docs/2.14/generated/torch.optim.AdamW.html)

**Cost.** Momentum stores one extra number per weight and Adam stores two. For one million `float32` weights, that is about 4 MB versus 8 MB of state.

---

### Faded Example

One weight: $w_0 = 2$, $\eta = 0.01$, $\lambda = 0.1$, $\beta_1 = 0.9$, $\beta_2 = 0.999$. Ignore $\epsilon$. Gradients are $g_1 = -3$, then $g_2 = 1$.

**Step 1 (done for you)**

1. Decay: $2 \times (1 - 0.001) = 1.998$
2. $m_1 = -0.3$ and $v_1 = 0.009$
3. $\hat m_1 = -3$ and $\hat v_1 = 9$
4. $w_1 = 1.998 - 0.01 \times (-3/3) = 2.008$

> [!question] Step 2: fill in the blanks
>
> 1. Decayed weight = ____
> 2. $m_2$ = ____ and $\hat m_2$ = ____
> 3. $v_2$ = ____ and $\hat v_2$ = ____
> 4. $w_2$ = ____
> 5. The new gradient is positive. Which way did the Adam part move $w$, and why?

> [!check]- Answer & Why
>
> 1. $2.008 \times 0.999 = 2.005992$. Decay uses the current weight.
> 2. $m_2 = 0.9(-0.3) + 0.1(1) = -0.17$ and $\hat m_2 = -0.17/0.19 = -0.894737$.
> 3. $v_2 = 0.999(0.009) + 0.001(1) = 0.009991$ and $\hat v_2 = 0.009991/0.001999 = 4.998$.
> 4. $w_2 = 2.005992 - 0.01 \times (-0.894737/2.23562) = 2.009994$.
> 5. It moved **up**. The remembered mean is still negative, since the earlier $-3$ outweighs the new $+1$. Momentum can keep moving against the current gradient.

---

### Boundary Conditions & Failure Modes

#### "Adam removes the need to choose a learning rate" (false)

Adam's first step has size about $\eta$ for any gradient much larger than $\epsilon$. So $\eta$ directly sets how far weights move. Here is Adam on $L = \tfrac12 w^2$, starting at $w=1$:

| $\eta$ | $w$ after step 1 | Loss after 100 steps | What happened |
| --- | --- | --- | --- |
| $0.001$ | $0.999$ | $0.41$ | Barely moved from the starting loss of $0.5$ |
| $0.1$ | $0.9$ | $0.0000043$ | Good progress |
| $10$ | $-9$ | $0.00035$ | Loss first jumped from $0.5$ to $40.5$ |

The large rate recovered on this very simple bowl-shaped loss. Do not expect that from a deep network.

#### Faster training loss does not guarantee better validation

One training example has inputs $(0.2, 0.1)$ and target $0.3$. There are two weights starting at zero, with prediction $0.2w_1 + 0.1w_2$. Many weight pairs fit it perfectly.

The validation example has inputs $(1, 0)$ and target $1.5$. Both losses are $\tfrac12(\text{error})^2$, with $\eta = 0.1$ and no decay.

> [!question] Predict  
> Adam reaches near-zero training loss far sooner than SGD. Must it also finish with lower validation loss?

> [!check]- Answer & Why  
> No. See the measured run below. The training example cannot tell the perfect fits apart, and the two optimizers head toward different ones.

| Steps | SGD train | SGD validation | Adam train | Adam validation |
| --- | --- | --- | --- | --- |
| 10 | $0.041$ | $1.04$ | $0.00026$ | $0.17$ |
| 100 | $0.017$ | $0.53$ | $0.0000004$ | $0.126$ |
| 1000 | $0.000002$ | $0.047$ | about $0$ | $0.125$ |

SGD heads to $w = (1.2, 0.6)$. Adam heads to $w = (1, 1)$, because its rescaling gives both weights equal steps here.

Adam leads early on **both** losses, then SGD ends better on validation. This does not show that SGD is better in general. A different validation rule could favor $(1,1)$. Compare optimizers on validation results, after trying suitable learning rates for each.

#### Zero gradient versus no gradient

> [!question] Predict  
> A weight has moved under AdamW for several steps. On the next step, does it stay put if `p.grad` is all zeros? What if `p.grad` is `None`?

> [!check]- Answer & Why  
> With **zeros**, it usually moves. The buffer $m$ is still nonzero, and decay still applies. With **`None`**, PyTorch skips the parameter: no decay, no state update, no step count increase.

#### Other ways it breaks

| Symptom or mistake | Cause |
| --- | --- |
| Optimizer created inside the loop | Memory resets, so every step is "step 1" with size near $\eta$ and no momentum |
| Gradients not cleared | `.grad` adds up across `backward()` calls, so the optimizer sees the wrong $g$ |
| Gradients far smaller than $\epsilon$ | $\epsilon$ dominates the divisor and steps shrink well below $\eta$ |
| `float16` weights and state | $10^{-8}$ rounds to zero, so a zero gradient history can give $0/0$ |

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] 1. Two AdamW steps by hand  
> $w_0 = -1$, $\eta = 0.05$, $\lambda = 0.2$, default $\beta_1, \beta_2$. Gradients are $g_1 = 0.002$ and $g_2 = 0.004$. Find $w_1$ and $w_2$. Then compare the size of the first step with SGD's $\eta g_1$.

> [!check]- Answer & Why  
> **Step 1:** decay gives $-0.99$. Here $\hat m_1 = 0.002$ and $\sqrt{\hat v_1} = 0.002$, so the ratio is about 1. Thus $w_1 \approx -1.04$.
>
> **Step 2:** decay gives $-1.04 \times 0.99 = -1.0296$.
>
> - $m_2 = 0.00058$, so $\hat m_2 = 0.0030526$.
> - $v_2 = 1.9996 \times 10^{-8}$, so $\hat v_2 = 1.0003 \times 10^{-5}$.
> - The ratio is $0.96518$, so $w_2 = -1.0296 - 0.048259 = -1.077859$.
>
> SGD's first gradient step would be only $0.0001$. AdamW's is about $0.05$, because it rescales small gradients. The weight moves away from zero because the positive gradient push (about 0.05) beats the decay pull (about 0.01).

> [!question] 2. Write it from blank  
> Write `MyAdamW.__init__` and `step` without looking. Run them through `train` and the `assert`. If it fails, name the bug before fixing it.

> [!check]- Answer & Why  
> Check these in order:
>
> - **State persists** between calls, with separate $m$, $v$, $t$ per parameter.
> - **$t$ increases before** bias correction, which avoids dividing by zero.
> - **Decay multiplies $w$** and is never added to $g$.
> - **$v$ uses $g^2$**, not $m^2$.
> - **Corrected values are temporaries.** Overwriting $m$ with $\hat m$ corrupts the next step.
> - **$\epsilon$ is added after** the square root.

> [!question] 3. Transfer: a changed loss  
> A colleague changes the loss from the mean over 32 examples to the **sum**, from the first step onward. Every data gradient is now 32 times larger. With the same $\eta$ and $\lambda$, what happens to the steps of (a) SGD, (b) AdamW, (c) Adam with L2?

> [!check]- Answer & Why  
> (a) **SGD:** the gradient step becomes 32 times larger, so its $\eta$ is now effectively 32 times bigger.
>
> (b) **AdamW:** almost unchanged, apart from the effect of $\epsilon$. The factor 32 appears in both $\hat m$ and $\sqrt{\hat v}$ and cancels. The decay never depended on the gradient.
>
> (c) **Adam with L2:** it changes. The combined gradient is $32g + \lambda w$, so the penalty's share becomes much smaller. In effect, you weakened regularization without touching $\lambda$.
>
> **Caveat:** if the switch happens midway through training, $m$ adapts faster than $v$. AdamW steps can then be temporarily much larger than before.

---

### Retention Anchors

**Decision triggers**

| When you see | Think |
| --- | --- |
| Gradients that keep flipping sign | Momentum cancels the back-and-forth |
| Weights with very different gradient sizes | Adaptive scaling |
| Adam-style optimizer and you want decay | AdamW, and set `weight_decay` deliberately |
| Training loss falls faster | Check validation before declaring a winner |

**Invariants**

- Momentum: $b \leftarrow \mu b + g$, then step by $\eta b$.
- Adam: $m$ gives direction, $\sqrt{v}$ gives scale, and both need bias correction.
- AdamW: shrink $w$, then take the Adam step on the raw gradient.
- Each weight entry has its own memory.

**Error traps**

- "Adam picks the learning rate for me." It does not. $\eta$ still sets the step size.
- "L2 and weight decay are interchangeable." Only in special cases, such as plain SGD with matching $\lambda$.
- "My textbook's momentum matches PyTorch's." Check for an extra $(1-\mu)$ factor first.
