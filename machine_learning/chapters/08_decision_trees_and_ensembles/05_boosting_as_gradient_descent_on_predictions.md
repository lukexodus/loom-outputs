## Boosting as Gradient Descent on Predictions

### Advance Organizer

**Goal:** by the end you can derive boosting for squared loss, run it by hand, implement it, and choose how many trees to keep.

**Prerequisite refreshers**

- **Walking downhill (ch03.it01):** gradient descent repeats $w \leftarrow w - \eta \nabla L$, stepping against the slope by an amount set by the learning rate $\eta$.
- **Validation (ch04.it02):** rows held back from fitting are used to compare settings.
- **Regression trees (ch08.it03):** a tree splits the inputs into regions and predicts the mean training target in each, and a deep tree can change a lot when the data changes a little.

**Words used here**

- A **stump** is a tree with exactly one split and two leaves.
- An **ensemble** is a predictor built from several predictors.

**When this applies:** you have a numeric target, you use squared loss, and one shallow tree is too crude to capture the pattern.

> [!question] Entry Prediction  
> You have four training rows.
>
| $x$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $y$ | 2 | 4 | 9 | 13 |
>
> Your first model predicts the mean, 7, for every row. You will **add** a tree's output to that 7. What should the tree be trained to predict: $y$, $y - 7$, or $y$ on a fresh random resample?

> [!check]- Answer & Why  
> Train it on $y - 7 = [-5,-3,2,6]$. These are the errors still left to fix.
>
> A tree trained on $y$ and then added to 7 would count the baseline twice. At $x=4$, a perfect tree for $y$ would give $7 + 13 = 20$. A resample of $y$ is the bagging idea, which averages trees and does not add corrections.

### Conceptual Why + Worked Example

#### Start with the numbers being adjusted

In linear regression, gradient descent adjusted weights. Here, first imagine adjusting the **predictions themselves**, one number $F_i$ per training row. Use this loss:

$$
L = \sum_{i=1}^{n} \tfrac12 (y_i - F_i)^2
$$

The chain rule gives the slope with respect to one prediction:

$$
\frac{\partial L}{\partial F_i} = -(y_i - F_i) \quad\Rightarrow\quad -\frac{\partial L}{\partial F_i} = y_i - F_i = r_i
$$

So **for squared loss with the ½, the negative gradient is exactly the residual**. Without the ½ it is $2r_i$, and the factor 2 can be absorbed into $\eta$.

The **negative gradient used as a tree's training target** is called the **pseudo-residual**. "Pseudo" is there because under other losses it need not equal the ordinary residual.

#### Why a tree is needed

The step $F_i \leftarrow F_i + \eta r_i$ only changes predictions on training rows. It says nothing about a new $x$. So we fit a tree $h_m(x)$ to the pseudo-residuals and step with the tree:

$$
F_m(x) = F_{m-1}(x) + \eta\, h_m(x)
$$

The tree is an approximation of the downhill direction that works at any $x$.

After $M$ rounds you have an **additive stagewise model**:

$$
F_M(x) = F_0 + \eta \sum_{m=1}^{M} h_m(x)
$$

- **Additive:** tree outputs are summed.
- **Stagewise:** each round adds one tree and never refits the earlier ones.
- $\eta$ is the **per-tree step size**, also called shrinkage. It scales each tree's correction. This differs from ridge, which shrinks weights through a penalty.

#### Worked example, $\eta = 0.5$

**Round 0.** $F_0 = 7$, the constant with the smallest squared error. Residuals are $[-5,-3,2,6]$.

**Round 1.** Try every split of the **residuals**. SSE means the sum of squared errors inside the two leaves.

| Split at | Left mean | Right mean | SSE |
| --- | --- | --- | --- |
| 1.5 | $-5$ | $5/3$ | $40.67$ |
| **2.5** | $-4$ | $4$ | **$10$** |
| 3.5 | $-2$ | $6$ | $26$ |

Choose 2.5 because it has the smallest SSE. Add **half** of each leaf value: $F_1 = [5,5,9,9]$.

**Round 2.** Recompute residuals from $F_1$, because the errors have changed: $[-3,-1,0,4]$. The best split is now 3.5, with leaves $-4/3$ and $4$. So $F_2 = [13/3,\ 13/3,\ 25/3,\ 11]$.

| Model | Predictions | Training MSE (mean squared error) |
| --- | --- | --- |
| $F_0$ | $7, 7, 7, 7$ | $18.5$ |
| $F_1$ | $5, 5, 9, 9$ | $6.5$ |
| $F_2$ | $4.33, 4.33, 8.33, 11$ | $2.5$ |

Tree 2 could not have been trained before tree 1, since its targets depend on tree 1's output.

#### Why training error cannot tell you when to stop

Take a leaf with $n$ rows whose residual mean is $c$. After adding $\eta c$:

$$
\sum (r_i - \eta c)^2 = \sum r_i^2 - n c^2\, \eta(2-\eta)
$$

The subtracted term is never negative for $0 < \eta < 2$. So **training squared error never rises**, even when the tree is only chasing noise.

#### Early stopping

**Early stopping** means choosing the round count $M$ by validation error. Take three validation rows $(x,y)$: $(1.8, 4)$, $(3.2, 8)$, $(3.9, 11)$. They are hand-picked for illustration and never used to fit a tree.

| Rounds $M$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Training MSE | 18.50 | 6.50 | 2.50 | 1.14 |
| Validation MSE | 8.67 | 2.00 | **0.07** | 0.40 |

Round 3 improves training but worsens validation. Among these four choices, keep $M=2$.

```mermaid
flowchart TD
    A["Start: F = mean of training y"] --> B["Pseudo-residuals r = y - F on training rows"]
    B --> C["Fit a shallow tree h to (x, r)"]
    C --> D["Update F = F + eta * h"]
    D --> E["Record validation error"]
    E --> F{"Stop rule met?"}
    F -- no --> B
    F -- yes --> G["Keep trees up to the best validation round"]
```

A common stop rule is **patience**: stop after a set number of rounds with no new best validation error.

#### Runnable experiment

The data is a noisy sine curve. The noise variance is $0.3^2 = 0.09$, which is the irreducible part of the expected squared error.

```python
import numpy as np

def fit_stump(x, r):
    u = np.unique(x)
    best_sse, best = np.inf, None
    for t in (u[:-1] + u[1:]) / 2:          # midpoints between x values
        left = x <= t
        a, b = r[left].mean(), r[~left].mean()
        sse = np.sum((r - np.where(left, a, b)) ** 2)
        if sse < best_sse:
            best_sse, best = sse, (t, a, b)
    return best

def predict_stump(stump, x):
    t, a, b = stump
    return np.where(x <= t, a, b)

def boost(x_tr, y_tr, x_va, y_va, eta, rounds):
    f0 = y_tr.mean()                        # training targets only
    F_tr = np.full(len(y_tr), f0)
    F_va = np.full(len(y_va), f0)
    stumps = []
    train = [np.mean((y_tr - F_tr) ** 2)]
    val = [np.mean((y_va - F_va) ** 2)]
    for m in range(rounds):
        r = y_tr - F_tr                     # negative gradient
        s = fit_stump(x_tr, r)              # fit r, not y
        F_tr += eta * predict_stump(s, x_tr)
        F_va += eta * predict_stump(s, x_va)
        stumps.append(s)
        train.append(np.mean((y_tr - F_tr) ** 2))
        val.append(np.mean((y_va - F_va) ** 2))
    return f0, stumps, np.array(train), np.array(val)

def predict(f0, stumps, eta, x, M):
    F = np.full(len(x), f0)
    for s in stumps[:M]:
        F += eta * predict_stump(s, x)
    return F

rng = np.random.default_rng(0)
def sample(n):
    x = rng.uniform(0, 6, n)
    return x, np.sin(x) + rng.normal(0, 0.3, n)

(x_tr, y_tr), (x_va, y_va), (x_te, y_te) = sample(60), sample(60), sample(500)

for eta in (1.0, 0.1):
    f0, stumps, train, val = boost(x_tr, y_tr, x_va, y_va, eta, 1000)
    assert np.all(np.diff(train) <= 1e-12)  # training error never rises
    best_M = int(np.argmin(val))
    print(f"eta={eta}  best_M={best_M}")
    for M in sorted({0, 1, 10, 50, 1000, best_M}):
        print(f"  M={M:4d} train={train[M]:.3f} val={val[M]:.3f}")
    test = np.mean((y_te - predict(f0, stumps, eta, x_te, best_M)) ** 2)
    print(f"  test at best_M={test:.3f}")
```

**Output**

```text
eta=1.0  best_M=16
  M=   0 train=0.618 val=0.647
  M=   1 train=0.159 val=0.169
  M=  10 train=0.077 val=0.149
  M=  16 train=0.065 val=0.143
  M=  50 train=0.039 val=0.160
  M=1000 train=0.001 val=0.210
  test at best_M=0.128
eta=0.1  best_M=74
  M=   0 train=0.618 val=0.647
  M=   1 train=0.531 val=0.558
  M=  10 train=0.199 val=0.223
  M=  50 train=0.084 val=0.132
  M=  74 train=0.067 val=0.129
  M=1000 train=0.029 val=0.159
  test at best_M=0.119
```

The smaller step needed more rounds and scored somewhat better here. This is one seeded dataset, so treat that ranking as an observation, not a law. Choose $\eta$ and $M$ together.

### Faded Example

Use $\eta = 0.5$, stumps and squared loss.

| $x$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $y$ | 10 | 12 | 20 | 26 |

> [!question] Fill the missing steps
>
> 1. $F_0 = 17$. Residuals $r = $ ____
> 2. The best split is 2.5. Its leaf values are ____ and ____, so $F_1 = $ ____
> 3. New residuals $= $ ____
> 4. Best split among 1.5, 2.5, 3.5 is ____, so $F_2 = $ ____
> 5. Suppose validation MSE for $M = 0,1,2,3,4$ is $38, 12.5, 4.8, 5.3, 6.1$. Keep $M = $ ____

> [!check]- Answer & Why
>
> 1. $[-7,-5,3,9]$, the part of $y$ that 17 does not explain.
> 2. Leaves $-6$ and $6$, the residual means. $F_1 = [14,14,20,20]$, because only half of each is added.
> 3. $[-4,-2,0,6]$, recomputed from $F_1$.
> 4. The split SSEs are $34.67$, $20$ and $8$, so choose **3.5**. Its leaves are $-2$ and $6$, giving $F_2 = [13,13,19,23]$.
> 5. $M=2$, the lowest validation error. Training MSE would still be falling ($41, 14, 5, \dots$), so it cannot make this choice.

### Boundary Conditions & Failure Modes

#### Boosting versus bagging

| Question | Bagging / random forest | Boosting |
| --- | --- | --- |
| How are trees trained? | Independently, on resamples | In sequence, on current pseudo-residuals |
| What does a tree target? | $y$ | The negative gradient |
| How are they combined? | Average | Scaled sum added to $F_0$ |
| Typical base tree | Deep, high variance | Shallow, high bias |
| Main effect | Reduces variance | Mainly reduces bias at first |
| Very many trees | Error tends to level off | **Can overfit** |

As $M$ grows, flexibility grows: bias usually falls and variance usually rises. More bagged trees only average more of the same kind of predictor. That does not cure overfitting, but it does not keep adding flexibility either.

#### Where the procedure breaks

- **Step too large.** If a tree matched the residuals exactly, each round would leave $(1-\eta)r$. This converges for $0<\eta<2$ and diverges for $\eta>2$, just like overshooting in walking downhill.
- **Outliers.** A large error gives a large pseudo-residual under squared loss, so later trees may chase it.
- **Interactions.** A sum of stumps cannot represent an interaction between features, because each term uses only one feature. Deeper trees can.
- **Extrapolation.** Leaves are constants, so predictions stay flat beyond the outermost splits.
- **Leakage.** Early stopping cannot detect a feature that will be unavailable at prediction time if validation rows contain it too.
- **Wrong split design.** Use group or time-ordered validation when rows are grouped or ordered in time.
- **Selection optimism.** Validation error was used to choose $M$. Report performance on an untouched test set, or use nested cross-validation.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Data: $x = [1,2,3,4]$, $y = [3,5,4,12]$. Use squared loss, stumps and $\eta = 0.5$. Run two rounds. Give each chosen split, $F_2$, the training MSE after each round, and the prediction at $x = 3.8$.

> [!check]- Answer & Why  
> $F_0 = 6$ and $r = [-3,-1,-2,6]$.
>
> **Round 1:** split at 3.5 (SSE 2, against 38 and 34). Leaves are $-2$ and $6$, so $F_1 = [5,5,5,9]$.
>
> **Round 2:** $r = [-2,0,-1,3]$. Split at 3.5 again (SSE 2, against 8.67 and 10). Leaves are $-1$ and $3$, so $F_2 = [4.5,4.5,4.5,10.5]$.
>
> Training MSE goes $12.5 \to 3.5 \to 1.25$. The prediction at 3.8 is $10.5$.
>
> The same split can be chosen twice because a half step leaves part of that error in place.

> [!question] Transfer: a new loss and a suspicious report  
> A team predicts delivery times in date order.
>
> (a) They switch to the loss $\sum |y_i - F_i|$. For $y_i \neq F_i$, what should each new tree now target?
>
> (b) They shuffle all rows, pick $M$ using the "test" rows, and report that error. Name the problems and fix them.

> [!check]- Answer & Why  
> **(a)** The negative gradient is $\operatorname{sign}(y_i - F_i)$, either $+1$ or $-1$. It gives the direction of each error but not its size, so it differs from the ordinary residual. At $y_i = F_i$ the absolute value has no derivative, and a subgradient such as 0 can be used.
>
> **(b)** There are two problems. Shuffling lets later dates inform predictions about earlier ones (temporal leakage). Choosing $M$ on the test rows turns them into validation rows, so the reported error is optimistic.
>
> Split by time into train, then validation, then test. Fit trees on train, pick $M$ on validation, and evaluate the frozen model once on test.

### Retention Anchors

**Decision triggers**

- One shallow tree underfits: consider boosting.
- Training error falls while validation error rises: keep fewer rounds.
- You lower $\eta$: expect to need more rounds.

**Invariants**

- Each round computes targets from the **current** predictions.
- For $\tfrac12$ squared loss, pseudo-residual $= y - F$.
- With residual-mean leaves and $0<\eta<2$, training squared error does not rise.

**Error traps**

- "The trees are independent." They are not: tree $m$ depends on all earlier trees.
- "Each tree predicts $y$." It predicts the current negative gradient.
- "More trees are always safe." That intuition from bagging fails here.
- Forgetting $F_0$ or $\eta$ at prediction time.

**Next Steps:** ch08.it06, Gradient Boosting for Classification, applies the same "fit the negative gradient" idea with a classification loss.
