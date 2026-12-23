## Stochastic and Mini-Batch Gradient Descent

### Advance Organizer

**Goal.** By the end you can predict how batch size changes the jitter of a loss curve, and you can write a seeded training loop that logs what happened.

**Two things you need from earlier:**

- A sample mean is an **estimator**. It changes from sample to sample, and its typical error is its standard error, $\sigma/\sqrt{\text{sample size}}$.
- Standardizing features, using training statistics only, lets one learning rate suit every direction of the loss surface.

**When this procedure applies.** Your training loss is an average over $n$ rows:

$$
L(w)=\frac1n\sum_{i=1}^{n}\ell_i(w)
$$

Here $\ell_i(w)$ is the loss on row $i$ alone. The full gradient must visit all $n$ rows to make **one** update. With millions of rows that is slow, so we estimate the gradient from a few rows and step more often.

**Words used below:**

| Term | Meaning |
| --- | --- |
| **Batch** $\mathcal B$, size $B$ | The rows used for one update |
| **Full-batch** | $B=n$ |
| **Mini-batch** | $1<B<n$ |
| **Stochastic** (SGD) | Strictly $B=1$. "Stochastic" means random. Many libraries say "SGD" for any batch size. |

The **mini-batch gradient** is the average gradient over the batch only:

$$
g_{\mathcal B}=\frac1B\sum_{i\in\mathcal B}\nabla\ell_i(w)
$$

It is an average, not a sum, throughout this unit.

> [!question] Entry Prediction  
> The model predicts one constant, $w$, for every row. The targets are $y=1,3,5,7$, and $\ell_i(w)=(w-y_i)^2$. You start **exactly at the minimum**, $w=4$. You draw the single row $y=7$ and take one step with $\eta=0.25$.
>
> Does $w$ stay at 4? Does the loss over all four rows go up, down, or stay the same?

> [!check]- Answer & Why  
> $w$ moves to **5.5** and the full loss **rises** from 5 to 7.25.
>
> The row's gradient is $2(4-7)=-6$, so $w \leftarrow 4-0.25(-6)=5.5$. The *full* gradient at 4 is zero, but this one row does not know that. It only knows that its own target is higher. Nothing is broken.

---

### Conceptual Why + Worked Example

#### Part 1: Each batch gives a different guess

Keep $y=1,3,5,7$ and stand at $w=0$. Each row's gradient is $2(0-y_i)$, giving $-2,-6,-10,-14$. The full gradient is their average, **$-8$**.

Now list **every** possible batch of size 2:

| Batch (targets) | $g_{\mathcal B}$ | Error compared with $-8$ |
| --- | --- | --- |
| {1, 3} | $-4$ | $+4$ |
| {1, 5} | $-6$ | $+2$ |
| {1, 7} | $-8$ | $0$ |
| {3, 5} | $-8$ | $0$ |
| {3, 7} | $-10$ | $-2$ |
| {5, 7} | $-12$ | $-4$ |
| **Average of all six** | **$-8$** | **$0$** |

**Misconception refuted: "each mini-batch gradient equals the full gradient."** Only two of the six do. What is true is that they are right **on average**.

#### Why the average is right, and how far off one guess is

1. Pick the batch at random, with every row equally likely to fill each slot.
2. The expected gradient in one slot is then $\sum_i \frac1n\nabla\ell_i(w)=\nabla L(w)$.
3. $g_{\mathcal B}$ averages $B$ slots, and expectation is linear, so $E[g_{\mathcal B}]=\nabla L(w)$.

So $g_{\mathcal B}$ is an **unbiased estimator** of the full training gradient. The "population" being sampled is your $n$ training rows.

For its spread, let $\sigma^2$ be the variance of the per-row gradients (here $\sigma^2=20$):

| How rows are drawn | Variance of $g_{\mathcal B}$ | Our case, $B=2$ |
| --- | --- | --- |
| With replacement (a row can repeat) | $\sigma^2/B$ | $10$ |
| Without replacement (no repeats) | $\dfrac{\sigma^2}{B}\cdot\dfrac{n-B}{n-1}$ | $6.67$ |

You can check $6.67$ from the table: $(16+4+0+0+4+16)/6$.

The rule to remember, when $B$ is much smaller than $n$: **typical gradient error $\approx \sigma/\sqrt B$**. Four times the batch gives half the noise, at four times the cost per step.

#### Part 2: Epochs and shuffling

Drawing rows completely at random can miss some rows for a long time. The usual procedure is:

- **Shuffle** the row order.
- Cut it into consecutive batches.
- Update once per batch.

One full pass is an **epoch**. It contains $\lceil n/B\rceil$ updates, where $\lceil\cdot\rceil$ means "round up". The last batch may be smaller. Then **reshuffle** and repeat.

```mermaid
flowchart TD
    A["Set w, t = 0, seeded generator"] --> B["Start epoch: shuffle row numbers"]
    B --> C["Slice the next B row numbers"]
    C --> D["Gradient on those rows at current w"]
    D --> E["Step: w becomes w minus eta_t times gradient"]
    E --> F["t = t + 1, write a log row"]
    F --> G{"Rows left in this epoch?"}
    G -- yes --> C
    G -- no --> H{"Epochs left?"}
    H -- yes --> B
    H -- no --> I["Return w and log"]
```

#### Worked trace: two epochs by hand

Setup: $w_0=0$, $B=2$, constant $\eta=0.25$.

- The batch gradient is $2(w-m)$, where $m$ is the batch's mean target.
- The update is therefore $w-0.5(w-m)=(w+m)/2$: move **halfway** to the batch mean.
- The full loss works out to $L(w)=(w-4)^2+5$.

| Update | Epoch | Batch | Batch loss (before step) | $g_{\mathcal B}$ | $w$ after | Full loss after |
| --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  |  | 0 | 21 |
| 1 | 1 | {5, 7} | 37 | $-12$ | 3 | 6 |
| 2 | 1 | {1, 3} | 2 | $+2$ | 2.5 | **7.25** ↑ |
| 3 | 2 | {1, 7} | 11.25 | $-3$ | 3.25 | 5.56 |
| 4 | 2 | {3, 5} | 1.56 | $-1.5$ | 3.625 | 5.14 |

Read the two loss columns separately:

- **Batch loss** (37, 2, 11.25, 1.56) jumps partly because *different rows are being graded* each time.
- **Full loss** rose at update 2 because batch {1, 3} pulled $w$ toward 2, away from 4.

**Misconception refuted: "a noisy loss curve always means a bug."** Every line of this trace is correct arithmetic.

#### Part 3: Hovering, and learning-rate decay

Here are the four possible one-row steps from the minimum:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 145" width="100%" role="img" style="max-width:560px">  
 <title>One-row steps away from the minimum (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="2" fill="none">  
 <line x1="60" y1="105" x2="500" y2="105" />  
 <line x1="280" y1="20" x2="280" y2="112" stroke-dasharray="4 4" />  
 <line x1="280" y1="40" x2="196" y2="40" />  
 <line x1="280" y1="40" x2="364" y2="40" />  
 <line x1="280" y1="75" x2="256" y2="75" />  
 <line x1="280" y1="75" x2="304" y2="75" />  
 </g>  
 <g fill="currentColor" font-size="13" font-family="sans-serif">  
 <polygon points="190,40 199,35 199,45" />  
 <polygon points="370,40 361,35 361,45" />  
 <polygon points="250,75 259,70 259,80" />  
 <polygon points="310,75 301,70 301,80" />  
 <circle cx="100" cy="105" r="5" />  
 <circle cx="220" cy="105" r="5" />  
 <circle cx="340" cy="105" r="5" />  
 <circle cx="460" cy="105" r="5" />  
 <text x="180" y="30" text-anchor="middle">row y=1: w=2.5</text>  
 <text x="380" y="30" text-anchor="middle">row y=7: w=5.5</text>  
 <text x="244" y="79" text-anchor="end">y=3: w=3.5</text>  
 <text x="316" y="79">y=5: w=4.5</text>  
 <text x="100" y="128" text-anchor="middle">1</text>  
 <text x="220" y="128" text-anchor="middle">3</text>  
 <text x="280" y="128" text-anchor="middle">4 (min)</text>  
 <text x="340" y="128" text-anchor="middle">5</text>  
 <text x="460" y="128" text-anchor="middle">7</text>  
 </g>  
</svg>

No row lets $w$ rest at 4. With a constant step, $w$ keeps **hovering** around the minimum.

**How wide is the hover?** Assume batches are drawn with replacement, and let $e=w-4$ with batch mean $m$:

$$
e_{\text{new}}=(1-2\eta)\,e+2\eta\,(m-4)
$$

The first part shrinks old error; the second injects new noise with variance $4\eta^2\cdot 5/B$. The spread settles when $V=(1-2\eta)^2V+4\eta^2\cdot5/B$, which gives

$$
V=\frac{5\eta}{B\,(1-\eta)}
$$

| $\eta$ | $B$ | $V$ (average excess loss above 5) |
| --- | --- | --- |
| 0.25 | 1 | 1.67 |
| 0.25 | 4 | 0.42 |
| 0.025 | 1 | 0.13 |

So a **larger batch** or a **smaller step** narrows the hover.

**Learning-rate decay** means shrinking $\eta$ as training goes on: large steps to travel, small steps to settle. A common form is **inverse-time decay**, where $t$ counts updates:

$$
\eta_t=\frac{\eta_0}{1+t/\tau}
$$

At $t=\tau$ the step has halved. A good schedule has $\eta_t\to0$, so the noise dies out, while $\sum_t\eta_t=\infty$, so $w$ can still travel any distance. Inverse-time decay has both.

**Worked instance.** Choose $\eta_t=\dfrac{1}{2(t+1)}$. The update becomes

$$
w_{t+1}=w_t-\frac{w_t-m_t}{t+1}=\frac{t\,w_t+m_t}{t+1}
$$

That is a **running average** of the batch means. On the same epoch-1 batches: $w_1=6$, then $w_2=(6+2)/2=4$, exactly the minimizer, because every row has now been used once. Its noise shrinks as more batches are averaged in, just like a standard error.

#### Part 4: The seeded, logged training loop

Each design choice has a reason:

| Line | Why |
| --- | --- |
| `default_rng(seed)` created once | The same seed reproduces the run, so you can debug it |
| `permutation(n)` inside the epoch loop | A fresh order every epoch |
| `len(idx)`, not `batch_size` | The last batch may be short |
| Log batch loss **and** full loss | Separates "different rows" from "weights moved" |

Logging the full loss after every update costs a full pass each time. It is fine for 200 rows. On large data, log it once per epoch.

```python
import numpy as np

def full_loss(X, y, w):
    return np.mean((X @ w - y) ** 2)

def train(X, y, batch_size, lr0, epochs, seed, decay_tau=None):
    rng = np.random.default_rng(seed)          # one generator per run
    n, d = X.shape
    w = np.zeros(d)
    log = []                                   # one row per update
    t = 0                                      # counts updates, not epochs
    for epoch in range(epochs):
        order = rng.permutation(n)             # fresh shuffle each epoch
        for start in range(0, n, batch_size):
            idx = order[start:start + batch_size]
            Xb, yb = X[idx], y[idx]
            r = Xb @ w - yb
            batch_loss = np.mean(r ** 2)       # measured BEFORE the step
            grad = (2 / len(idx)) * (Xb.T @ r)
            lr = lr0 if decay_tau is None else lr0 / (1 + t / decay_tau)
            w = w - lr * grad
            t += 1
            log.append((t, epoch, lr, batch_loss, full_loss(X, y, w)))
    return w, np.array(log)

# 200 training rows: y = 3 + 2x + noise
data_rng = np.random.default_rng(0)
x_raw = data_rng.uniform(0, 10, size=200)
y = 3 + 2 * x_raw + data_rng.normal(0, 2, size=200)
x = (x_raw - x_raw.mean()) / x_raw.std()       # statistics from training rows only
X = np.column_stack([np.ones(200), x])
w_star = np.linalg.solve(X.T @ X, X.T @ y)     # exact minimizer, for reference
L_star = full_loss(X, y, w_star)

runs = [("B=1", 1, None), ("B=4", 4, None), ("B=16", 16, None),
        ("B=200", 200, None), ("B=1 decay", 1, 200)]
for name, B, tau in runs:
    excess, jitter = [], []
    for seed in range(20):
        w, log = train(X, y, B, 0.05, 30, seed, tau)
        late = log[log[:, 1] >= 20]            # last 10 epochs
        excess.append(np.mean(late[:, 4] - L_star))
        jitter.append(np.std(late[:, 3]))
    print(f"{name:10s} updates={len(log):5d} excess={np.mean(excess):.4f} "
          f"batch_loss_std={np.mean(jitter):.2f}")

# self-checks
a, _ = train(X, y, 16, 0.05, 3, seed=7)
b, _ = train(X, y, 16, 0.05, 3, seed=7)
assert np.array_equal(a, b)                    # same seed, same run

w_sgd, _ = train(X, y, 200, 0.05, 5, seed=3)
w_gd = np.zeros(2)
for _ in range(5):
    w_gd = w_gd - 0.05 * (2 / 200) * X.T @ (X @ w_gd - y)
assert np.allclose(w_sgd, w_gd)                # B = n is full-batch descent

_, log = train(X, y, 1, 0.05, 30, seed=1)
print("B=1, seed 1: full loss rose on", int(np.sum(np.diff(log[:, 4]) > 0)),
      "of", len(log) - 1, "consecutive update pairs")
```

Output (NumPy 2.5.4; other versions may differ slightly):

```text
B=1        updates= 6000 excess=0.4085 batch_loss_std=7.74
B=4        updates= 1500 excess=0.0727 batch_loss_std=3.67
B=16       updates=  390 excess=0.0100 batch_loss_std=1.81
B=200      updates=   30 excess=1.2169 batch_loss_std=0.88
B=1 decay  updates= 6000 excess=0.0034 batch_loss_std=7.27
B=1, seed 1: full loss rose on 3043 of 5999 consecutive update pairs
```

**How to read it** ("excess" is full loss minus the best possible full loss):

- From $B=1$ to 4 to 16, batch-loss jitter roughly **halves** each time, matching $1/\sqrt B$.
- Excess loss falls at least as fast as $1/B$.
- $B=200$ has the largest excess because 30 epochs gave it only **30 updates**. It is still walking downhill. Its 0.88 is that downhill trend, not sampling noise.
- Decay cut the $B=1$ excess about 120-fold, yet batch-loss jitter barely changed. The weights are nearly still, but each row still has a different error.
- The $B=1$ run is healthy even though the full loss rose after about half of its updates.

---

### Faded Example

The model is $\hat y=wx$, so row $i$ has gradient $2x_i(x_iw-y_i)$.

| Row | A | B | C | D |
| --- | --- | --- | --- | --- |
| $x$ | 1 | 2 | 1 | 2 |
| $y$ | 3 | 4 | 1 | 8 |

Use $w_0=0$, $\eta=0.1$, batch size 2, shuffled order **B, C, D, A**.

**Step 1 (done for you).** Batch {B, C}: the row gradients are $2\cdot2(0-4)=-16$ and $2\cdot1(0-1)=-2$. Their average is $-9$, so $w_1=0-0.1(-9)=0.9$.

> [!question] Fill the gaps
>
> 1. Batch {D, A}: compute $g_{\mathcal B}$ and $w_2$.
> 2. Compute the **full** gradient at $w=0$. Did step 1 use it?
> 3. Complete the four blanks. `x` and `y` are 1-D arrays of length `n`.
>
> 
>
```python
rng = np.random.default_rng(seed)
w = 0.0
for epoch in range(epochs):
    order = ________                 # (a)
    for start in range(0, n, B):
        idx = ________               # (b)
        grad = ________              # (c)
        w = ________                 # (d)
```

> [!check]- Answer & Why  
> **1.** D gives $4(1.8-8)=-24.8$ and A gives $2(0.9-3)=-4.2$. The average is $g_{\mathcal B}=-14.5$, so $w_2=0.9+1.45=2.35$. Both rows are evaluated at the **new** $w=0.9$, because step 2 starts where step 1 ended.
>
> **2.** $\frac14\sum 2x_i(0-y_i)=-\frac{2}{4}(3+8+1+16)=-14$. Step 1 used $-9$. It was an estimate with the right sign and the wrong size.
>
> **3.**
>
> - (a) `rng.permutation(n)`: every row appears once per epoch, in a new order.
> - (b) `order[start:start + B]`: slicing handles a short last batch.
> - (c) `2 * np.mean(x[idx] * (x[idx] * w - y[idx]))`: a mean over the batch, so the step size does not grow with $B$.
> - (d) `w - eta * grad`: the same update rule as before, with an estimated gradient.

---

### Boundary Conditions & Failure Modes

**1. Data that can be fit exactly does not cause hovering.** If some $w^\*$ gives every row zero residual, every row's gradient is zero there. Noise vanishes as you arrive. Hovering comes from rows that *disagree* at the minimum.

**2. A step safe for full-batch can diverge for $B=1$.** Take two rows with $y=x$: $x=1$ and $x=3$. The answer is $w=1$. With $\eta=0.15$:

| Update type | Error $w-1$ is multiplied by |
| --- | --- |
| Full-batch | $-0.5$ (converges) |
| Row $x=1$ | $0.7$ |
| Row $x=3$ | $-1.7$ |
| One epoch of $B=1$ | $-1.19$ (diverges) |

The exact fit does not save you. A single large row has steeper curvature than the average.

**3. Decay that is too fast stalls.** On $y=1,3,5,7$, use the **full** gradient (no noise at all) with $\eta_t=0.25\cdot0.5^t$. The steps add up to too little distance, and $w$ stops near **2.84** instead of 4. A flat loss curve does not prove you reached the minimum.

**4. No shuffling lets row order steer the weights.** With rows always in order 1, 3, 5, 7, $B=1$, $\eta=0.25$, the weight settles into a repeating cycle: $3.27\to3.13\to4.07\to5.53$. It ends every epoch high, at 5.53.

**5. "Unbiased" has a precise scope.** It holds for a randomly drawn batch at a given $w$. Under shuffling, later batches in an epoch come from the rows left over, and $w$ already depends on the earlier ones. So unbiasedness is exact for the first batch of an epoch and only approximate afterwards.

**6. Sampling does not repair scaling.** An ill-conditioned surface stays ill-conditioned. Compute scaling statistics once from the training rows, not separately per batch and never using test rows.

**Noise or bug?** Run these checks:

| Check | What a healthy loop does |
| --- | --- |
| Set $B=n$ with a small $\eta$ on this convex loss | Full loss never rises |
| Run twice with one seed | Identical logs |
| Freeze $w$, average all batch gradients of an epoch ($n$ divisible by $B$) | Equals the full gradient |
| Plot full loss over many updates | Downward trend, then a band |

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] 1. By hand  
> A constant model has targets $2,4,9$ and squared loss. You are at $w=5$.
>
> - (a) Find each row's gradient and the full gradient.
> - (b) Find the variance of $g_{\mathcal B}$ for $B=1$, and for $B=2$ drawn without replacement.
> - (c) Take one step on the row $y=9$ with $\eta=0.1$. What happens to the full loss?

> [!check]- Answer & Why
>
> - (a) $2(5-y)$ gives $6, 2, -8$. The full gradient is $0$, so $w=5$ is the minimum.
> - (b) For $B=1$: $(36+4+64)/3\approx34.67$. For $B=2$ the batches give $4,-1,-3$, so the variance is $(16+1+9)/3\approx8.67$. This matches $\frac{34.67}{2}\cdot\frac{3-2}{3-1}$.
> - (c) $w=5-0.1(-8)=5.8$. The full loss rises by $(5.8-5)^2=0.64$. A zero full gradient does not make each row's gradient zero.

> [!question] 2. Predict the run  
> $n=1000$, $B=32$, 5 epochs, $\eta_0=0.2$, $\tau=50$.
>
> - (a) How many updates are there, and how big is the last batch of an epoch?
> - (b) What is $\eta_t$ at $t=150$?
> - (c) In a separate comparison, $B$ changes from 8 to 128 at fixed $w$. What happens to the typical gradient noise?

> [!check]- Answer & Why
>
> - (a) $\lceil1000/32\rceil=32$ updates per epoch, so 160 in total. The last batch has $1000-31\cdot32=8$ rows.
> - (b) $0.2/(1+3)=0.05$.
> - (c) $B$ is 16 times larger, so noise falls to about $1/\sqrt{16}=1/4$. Each step also costs 16 times as many rows.

> [!question] 3. Write it from a blank file  
> Generate 300 rows with 3 standardized features plus an intercept, from known weights plus Gaussian noise. Write a seeded mini-batch loop with inverse-time decay that logs `(epoch, lr, full_loss)` once per epoch. Add three asserts: reproducibility, closeness to the normal-equation solution, and improvement over the starting loss.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np
g = np.random.default_rng(0)
Z = g.normal(size=(300, 3))
Z = (Z - Z.mean(axis=0)) / Z.std(axis=0)
X = np.column_stack([np.ones(300), Z])
y = X @ np.array([1.0, 2.0, -3.0, 0.5]) + g.normal(0, 1, 300)

def loss(w):
    return np.mean((X @ w - y) ** 2)

def fit(seed, B=20, eta0=0.05, tau=100, epochs=40):
    rng = np.random.default_rng(seed)
    w, t, log = np.zeros(4), 0, []
    for epoch in range(epochs):
        order = rng.permutation(len(y))
        for s in range(0, len(y), B):
            i = order[s:s + B]
            lr = eta0 / (1 + t / tau)
            w = w - lr * (2 / len(i)) * X[i].T @ (X[i] @ w - y[i])
            t += 1
        log.append((epoch, lr, loss(w)))
    return w, log

w, log = fit(1)
w_star = np.linalg.solve(X.T @ X, X.T @ y)
assert np.array_equal(w, fit(1)[0])
assert np.allclose(w, w_star, atol=0.1)
assert log[-1][2] < loss(np.zeros(4))
```
>
> Why it is built this way: `t` is not reset each epoch, or the decay would restart. The closeness check uses a tolerance because a sampled method only approaches $w^\*$. Exact equality would be the wrong test.

> [!question] 4. Transfer: a moving target  
> A sensor sends one reading at a time. You track its level with a constant model, squared loss, and one update per reading. The first 100 readings centre on 20. Then the true level jumps to 30 for the next 100. Which schedule should you use: $\eta_t=\frac{1}{2(t+1)}$ or a constant $\eta=0.05$? Should you shuffle?

> [!check]- Answer & Why  
> Use the **constant** step. The decaying schedule is the average of *all* readings, so it ends near 25, a level the sensor never had at either time. With $\eta=0.05$ each update keeps $0.9$ of the old error, and $0.9^{100}$ is nearly zero, so the estimate follows the jump to 30. The price is some hovering.
>
> **Do not shuffle.** Here the order carries the information you want to track, and future readings are not available at prediction time. Decay assumes the minimum stays put.

> [!question] 5. Transfer: judge a report  
> A colleague says, "My batch loss jumps between 1 and 10 on every step, so my gradient is wrong." What do you tell them, and what do you run?

> [!check]- Answer & Why  
> The jumps alone prove nothing, because each batch grades different rows. Log the full loss at intervals to see the trend. Then run with $B=n$ and a small step: on a convex loss it should never rise. You can also compare the gradient code with a central finite-difference check on one fixed batch. A wrong gradient fails that comparison however noisy the curve looks.

---

### Retention Anchors

**Decision triggers**

| You see | Think |
| --- | --- |
| Full gradient too slow | Use mini-batches |
| Jitter too large late in training | Larger $B$, smaller $\eta$, or decay |
| Loss grows without bound | $\eta$ too large for the steepest rows |
| Regular pattern repeating each epoch | Check shuffling |
| Target drifts over time | Keep the step from decaying to zero |

**Invariants**

- A randomly drawn batch gradient is right **on average**, not each time.
- Gradient noise scales like $1/\sqrt B$.
- With a constant step and data that cannot be fit exactly, weights hover around the minimum.
- One epoch is $\lceil n/B\rceil$ updates.

**Error traps**

- Comparing batch sizes by epochs without noticing the different update counts.
- Summing the batch gradient, so the step size silently grows with $B$.
- Resetting $t$ every epoch.
- Calling every bumpy curve a bug, or every flat curve converged.
