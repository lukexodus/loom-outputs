## A Regularized Logistic Classifier from Scratch

### Advance Organizer

**Goal.** Build, without a machine learning library, a classifier that scales features, trains with mini-batches, penalizes large weights and reports whether training has converged.

**When it applies.** You have numeric features, a label that is 0 or 1, and reason to try a linear boundary on those features or on a feature map of them.

**What you need first, and why:**

| Earlier idea | One-sentence refresher | Why we need it now |
| --- | --- | --- |
| Cross-entropy and its gradient (ch05.it02) | The data gradient is $X^\top(p-y)$, divided by the row count when the loss is averaged. | It drives every update. |
| Mini-batch descent (ch03.it04) | A few shuffled rows give a noisy estimate of the full gradient. | This is the training loop. |
| Ridge penalty (ch04.it03) | Adding $\lambda\lVert w\rVert^2$, up to a constant factor, shrinks weights. | We attach it to log loss. |
| Convexity (ch03.it02) | On a convex function, every local minimum is global. | It tells us what "converged" buys. |

You also reuse training-only standardization (ch03.it03) and an object that stores state in `fit` for later use in `predict` (ch00.it02).

**Three new ideas:** the penalized log-loss objective, convexity of log loss, and convergence monitoring.

**Conventions here:** labels are 0 or 1, logs are natural, and **log loss** means the average cross-entropy over rows. Printed results come from running the code with NumPy 2.5.4.

> [!question] Entry Prediction  
> One feature $x=(-2,-1,1,2)$ has labels $y=(0,0,1,1)$. You run gradient descent on log loss with **no penalty**, starting at $w=0$, $b=0$, with $\eta=1$. After every row is classified correctly, what happens to $w$? Does training settle?

> [!check]- Answer & Why  
> The first gradient for $w$ is $\frac14\sum(0.5-y_i)x_i=-0.75$, so $w=0.75$. All four rows are already correct. The weight keeps growing anyway:
>
| Step | $w$ | Log loss |
| --- | --- | --- |
| 1 | 0.75 | 0.294 |
| 10 | 2.10 | 0.065 |
| 100 | 4.02 | 0.0091 |
| 1,000 | 6.23 | 0.00098 |
| 100,000 | 10.82 | 0.00001 |
>
> **Why:** a larger $w$ pushes each probability closer to its label, so the loss can always drop a little more. It approaches 0 but no finite $w$ reaches it. Descent follows log loss, not the count of correct rows.

### Conceptual Why + Worked Example

#### Part 1: Start with four rows

| Row | Hours studied | Practice problems | Passed $y$ | Scaled $s=(s_1,s_2)$ |
| --- | --- | --- | --- | --- |
| 1 | 2 | 10 | 0 | $(-1,-1)$ |
| 2 | 2 | 30 | 1 | $(-1,+1)$ |
| 3 | 6 | 10 | 1 | $(+1,-1)$ |
| 4 | 6 | 30 | 1 | $(+1,+1)$ |

The training means are $(4,20)$ and the standard deviations are $(2,10)$. Each scaled value is (value − mean) / standard deviation.

For each row, the model computes a score $z=w\cdot s+b$ and a probability $p=\sigma(z)=1/(1+e^{-z})$.

We want two things: probabilities that fit the labels, and weights that stay moderate. The **penalized log-loss objective** adds a cost for each:

$$
J(w,b)=\underbrace{\frac1n\sum_{i=1}^n\big[-y_i\ln p_i-(1-y_i)\ln(1-p_i)\big]}_{\text{fit the labels}}+\underbrace{\frac{\lambda}{2}\lVert w\rVert^2}_{\text{keep weights small}}
$$

Its gradient is:

$$
\nabla_wJ=\frac1n S^\top(p-y)+\lambda w,\qquad \frac{\partial J}{\partial b}=\frac1n\sum_i(p_i-y_i)
$$

Here $S$ is the matrix of scaled rows. The $\frac12$ cancels the 2 from differentiating the square.

**Why is $b$ left out of the penalty?** The intercept sets the overall level of the probabilities. Penalizing it would pull that level toward $p=0.5$, even when one class is much more common.

#### Part 2: Two updates by hand

Use $\lambda=0.1$, $\eta=1$, and all four rows as one batch.

**Step 1.** At zero weights every $p=0.5$, so $p-y=(0.5,-0.5,-0.5,-0.5)$. Averaging this gives $g_b=-0.25$. Weighting by each scaled column before averaging gives $g_w=(-0.25,-0.25)$. The penalty adds nothing because $w=0$. The update is $w=(0.25,0.25)$, $b=0.25$.

**Step 2.**

1. Scores are $z=(-0.25,0.25,0.25,0.75)$. All four rows are now on the correct side.
2. Probabilities are $p=(0.4378,0.5622,0.5622,0.6792)$.
3. Errors are $p-y=(0.4378,-0.4378,-0.4378,-0.3208)$.
4. The data gradient is $-0.1897$ for $b$ and for each weight.
5. The penalty adds $\lambda w=0.025$ to each **weight** gradient, giving $-0.1647$. The intercept gradient stays $-0.1897$.
6. The new values are $w=(0.4147,0.4147)$, $b=0.4397$.

$J$ went $0.6931\to0.5349\to0.4571$. It kept falling after all four rows were already correct.

> [!question] Checkpoint  
> A new student studied 8 hours and did 50 problems. Using the weights after step 2, what is $p$?

> [!check]- Answer & Why  
> Scale with the **stored training** statistics: $((8-4)/2,\ (50-20)/10)=(2,3)$. Then $z=0.4397+0.4147\times5=2.513$ and $p\approx0.925$. A single new row has no useful mean or spread of its own, and the weights only make sense on the training scale.

#### Part 3: Why downhill is enough here

Look at one row's loss as a function of its score. It simplifies to $\ell(z)=\ln(1+e^z)-yz$. Differentiate twice:

$$
\ell'(z)=\sigma(z)-y,\qquad \ell''(z)=\sigma(z)\,(1-\sigma(z))>0
$$

The curvature is always positive, so the curve bends upward everywhere. This is **convexity of log loss**.

Now include all rows and weights. Let $a_i=(1,s_i)$ and let $v=(v_b,v_w)$ be any nonzero direction. The curvature of $J$ along $v$ is:

$$
v^\top Hv=\frac1n\sum_i p_i(1-p_i)\,(a_i\cdot v)^2+\lambda\lVert v_w\rVert^2
$$

- If $v_w\ne0$ and $\lambda>0$, the second term is positive.
- If $v_w=0$, then $a_i\cdot v=v_b\ne0$, so the first term is positive.

So with $\lambda>0$, $J$ is **strictly** convex: it has at most one minimum.

A minimum also has to exist. It does when the training data contain **both classes**. Very large weights make the penalty huge. With bounded weights, a very large positive or negative $b$ makes the loss huge on one of the two classes. So $J$ cannot keep improving by running off to infinity.

#### Part 4: The whole pipeline

```mermaid
flowchart TD
    A["Training X, y"] --> B["fit: store mean and std from training X"]
    B --> C["Scale training X"]
    C --> D["Shuffle rows, take a mini-batch"]
    D --> E["Data gradient on batch"]
    E --> F["Add lambda times w to weight gradient only"]
    F --> G["Update w and b"]
    G -->|"more batches"| D
    G -->|"epoch ends"| H["Full training J and gradient norm"]
    H -->|"norm at or above tol and epochs remain"| D
    H -->|"norm below tol or epoch cap"| I["Stored mean, std, w, b"]
    J["New X"] --> K["predict: scale with stored mean and std"]
    I --> K
    K --> L["p = sigmoid of score"]
```

#### Part 5: The complete classifier

Save this as `lr.py`:

```python
import numpy as np

def sigmoid(z):
    # logaddexp(0, -z) is ln(1 + e^-z), computed without overflow
    return np.exp(-np.logaddexp(0.0, -z))

def objective(S, y, w, b, lam):
    z = S @ w + b
    # ln(1 + e^z) - y*z is the row loss; no log(0) can occur
    data = np.mean(np.logaddexp(0.0, z) - y * z)
    return data + 0.5 * lam * np.dot(w, w)     # b is not penalized

def gradient(S, y, w, b, lam):
    r = sigmoid(S @ w + b) - y
    gw = S.T @ r / len(y) + lam * w            # average data term only
    gb = np.mean(r)
    return gw, gb

class LogisticRegressionScratch:
    def __init__(self, lam=0.1, eta0=0.5, decay=0.05, epochs=500,
                 batch_size=16, tol=1e-3, seed=0):
        self.lam, self.eta0, self.decay = lam, eta0, decay
        self.epochs, self.batch_size = epochs, batch_size
        self.tol, self.seed = tol, seed

    def _scale(self, X):
        return (X - self.mean_) / self.std_

    def fit(self, X, y):
        self.mean_ = X.mean(axis=0)            # learned from training rows
        constant = X.max(axis=0) == X.min(axis=0)
        self.std_ = np.where(constant, 1.0, X.std(axis=0))  # no divide by 0
        S = self._scale(X)
        n, d = S.shape
        rng = np.random.default_rng(self.seed)
        self.w_, self.b_ = np.zeros(d), 0.0
        self.history_ = []
        for epoch in range(self.epochs):
            eta = self.eta0 / (1 + self.decay * epoch)   # quiets batch noise
            order = rng.permutation(n)
            for start in range(0, n, self.batch_size):
                idx = order[start:start + self.batch_size]
                gw, gb = gradient(S[idx], y[idx], self.w_, self.b_, self.lam)
                self.w_ = self.w_ - eta * gw
                self.b_ = self.b_ - eta * gb
            # monitor on ALL training rows, once per epoch
            gw, gb = gradient(S, y, self.w_, self.b_, self.lam)
            gnorm = np.sqrt(np.dot(gw, gw) + gb ** 2)
            J = objective(S, y, self.w_, self.b_, self.lam)
            self.history_.append((J, gnorm))
            if gnorm < self.tol:
                break
        return self

    def predict_proba(self, X):
        return sigmoid(self._scale(X) @ self.w_ + self.b_)

    def predict(self, X):
        # p >= 0.5 is the side of the linear boundary where z >= 0
        return (self.predict_proba(X) >= 0.5).astype(int)
```

#### Part 6: Run it and monitor convergence

```python
import numpy as np
from lr import *

def make(n, seed):
    rng = np.random.default_rng(seed)
    X = rng.normal([4.0, 20.0], [2.0, 10.0], size=(n, 2))
    z = 1.5 * (X[:, 0] - 4) / 2 + (X[:, 1] - 20) / 10 + 0.5
    y = (rng.random(n) < sigmoid(z)).astype(float)
    return X, y

Xtr, ytr = make(200, 1)
Xte, yte = make(1000, 2)          # held-out test set
m = LogisticRegressionScratch().fit(Xtr, ytr)
for e in (0, 1, -1):
    print(m.history_[e])
print(len(m.history_), m.w_, m.b_)
print((m.predict(Xtr) == ytr).mean(), (m.predict(Xte) == yte).mean())
```

**Convergence monitoring** means recording evidence that the optimizer is finishing its job:

| Epoch | $J$ | Gradient norm |
| --- | --- | --- |
| 1 | 0.5876 | 0.0670 |
| 2 | 0.5807 | 0.0273 |
| 48 (stopped) | 0.5792 | 0.00067 |

- The final values are $w\approx(0.747,0.538)$ and $b\approx0.138$. A separate optimizer (SciPy's BFGS) on the same objective gave $(0.745,0.538,0.136)$.
- Accuracy, the share of rows labeled correctly, is 75.0% on training and 78.4% on test.
- Test log loss is 0.501. Always predicting the training pass rate, 0.53, gives 0.688.

| What you see | Likely reading | What to try |
| --- | --- | --- |
| $J$ levels off, gradient norm below `tol` | Converged to your tolerance | Stop |
| $J$ rises or swings widely | Steps too large | Lower $\eta_0$ |
| $J$ still falling at the epoch cap | Not finished | More epochs, or check $\eta$, decay and scaling |
| $J$ jitters and the norm stalls | Mini-batch noise | More decay or larger batches |

#### Misconception 1: "Gradient descent maximizes training accuracy"

Compare two sets of predictions. Each number is the probability given to that row's **true** class.

|  | Row 1 | Row 2 | Row 3 | Row 4 | Accuracy | Log loss |
| --- | --- | --- | --- | --- | --- | --- |
| A | 0.51 | 0.51 | 0.51 | 0.01 | 3/4 | 1.656 |
| B | 0.90 | 0.90 | 0.45 | 0.45 | 2/4 | 0.452 |

Log loss prefers B, although A labels more rows correctly. Accuracy only changes when a row crosses the boundary. Between crossings its slope is zero, so it gives gradient descent no direction. Log loss changes smoothly with every weight.

### Faded Example

Use the four scaled rows from Part 1. The current values are $w=(0.5,0.5)$ and $b=0$, with $\lambda=0.2$ and $\eta=1$. The batch is **rows 2 and 3**.

> [!question] Fill in the steps
>
> 1. Scores $z$ = ____
> 2. Probabilities $p$ and errors $p-y$ = ____
> 3. Data gradient: for $w$ = ____ , for $b$ = ____
> 4. Full gradient including the penalty = ____
> 5. New $w$ and $b$ = ____
>
> Then complete the code:
>
> 
>
```python
r  = ______
gw = ______
gb = ______
```

> [!check]- Answer & Why
>
> 1. $z=(0,0)$, because the two scaled features cancel.
> 2. $p=(0.5,0.5)$ and $p-y=(-0.5,-0.5)$.
> 3. The data gradient for $w$ is $(0,0)$, because the two rows pull in opposite directions. For $b$ it is $-0.5$.
> 4. For $w$: $(0,0)+0.2\,(0.5,0.5)=(0.1,0.1)$. For $b$: still $-0.5$.
> 5. $w=(0.4,0.4)$ and $b=0.5$.
>
> 
>
```python
r  = sigmoid(S @ w + b) - y
gw = S.T @ r / len(y) + lam * w
gb = np.mean(r)
```
>
> **Why it matters:** the weights shrank although their data gradient was zero. That is the penalty acting alone. Divide by the **batch** size, and do not divide $\lambda w$ by it.

### Boundary Conditions & Failure Modes

#### Misconception 2: "Logistic regression cannot overfit"

Take 40 training rows and 30 features, of which only the first two affect the label:

```python
def make(n, seed):
    rng = np.random.default_rng(seed)
    X = rng.normal(size=(n, 30))
    y = (rng.random(n) < sigmoid(X[:, 0] + X[:, 1])).astype(float)
    return X, y

Xtr, ytr = make(40, 10)
Xva, yva = make(2000, 11)     # validation set
```

Training used full batches (`batch_size=40, decay=0, tol=1e-6, epochs=20000`) with $\eta=0.5$, except $\eta=0.05$ for $\lambda=10$. All four runs converged. Losses below exclude the penalty.

| $\lambda$ | Train log loss | Validation log loss | Train accuracy | Validation accuracy |
| --- | --- | --- | --- | --- |
| 0.01 | 0.124 | 1.401 | 100% | 58.1% |
| 0.1 | 0.318 | 0.758 | 92.5% | 58.6% |
| 1 | 0.546 | 0.671 | 90% | 58.6% |
| 10 | 0.669 | 0.689 | 62.5% | 52.5% |

At $\lambda=0.01$ the model is perfect on training rows. Its validation log loss is far worse than the 0.693 from always saying 0.5. That is overfitting: confident and often wrong. At $\lambda=10$ it underfits. Among these four, validation log loss selects $\lambda=1$. Choose $\lambda$ on validation data or by cross-validation, and keep the test set for the final report.

#### Separable data

Data are **linearly separable** when a straight boundary puts every row on its correct side. The entry prediction was such a case. Without a penalty there is no finite minimum. With $\lambda=0.1$, the weight settles at $w\approx1.458$.

**Figure: the penalty creates a minimum (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300" width="100%" role="img" aria-label="Without a penalty the loss keeps falling; with a penalty it has one minimum">  
<path d="M60,30 L60,250 L560,250" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M60,70 L75,93 L90,113 L105,132 L120,148 L135,162 L150,174 L165,184 L180,193 L195,200 L210,207 L225,213 L240,217 L255,222 L270,225 L285,228 L300,231 L315,233 L330,236 L345,237 L360,239 L375,240 L390,241 L405,242 L420,243 L435,244 L450,245 L465,245 L480,246 L495,246 L510,247 L525,247 L540,248" fill="none" stroke="`#d9822b`" stroke-width="2.5" />  
<path d="M60,70 L75,93 L90,113 L105,130 L120,144 L135,156 L150,166 L165,174 L180,180 L195,184 L210,187 L225,188 L240,188 L255,187 L270,185 L285,183 L300,179 L315,175 L330,170 L345,164 L360,158 L375,151 L390,143 L405,135 L420,126 L435,117 L450,108 L465,97 L480,87 L495,76 L510,64 L525,52 L540,40" fill="none" stroke="`#3b82c4`" stroke-width="2.5" />  
<line x1="60" y1="70" x2="480" y2="87" stroke="`#3b82c4`" stroke-width="1.5" stroke-dasharray="6 4" />  
<circle cx="235" cy="188" r="5" fill="`#3b82c4`" />  
<g fill="currentColor" font-size="13">  
<text x="200" y="171">minimum, w ≈ 1.46</text>  
<text x="200" y="65">dashed chord stays above its curve (convex)</text>  
<text x="395" y="185">with penalty</text>  
<text x="420" y="232">no penalty</text>  
<text x="55" y="268">0</text>  
<text x="175" y="268">1</text>  
<text x="295" y="268">2</text>  
<text x="415" y="268">3</text>  
<text x="535" y="268">4</text>  
<text x="290" y="290">weight w</text>  
<text x="20" y="22">objective</text>  
</g>  
</svg>

#### Other limits

- **Convex does not mean suitable.** Training finds the lowest penalized training objective within this model family. It does not show that the family suits the data, or that this $\lambda$ gives the best results on new rows.
- **Large $\eta\lambda$.** The penalty part of an update multiplies $w$ by $(1-\eta\lambda)$. With $\eta=0.5$ and $\lambda=10$ that factor is $-4$, so steps overshoot.
- **One class only.** The unpenalized intercept can grow without bound, so no minimum exists.
- **$\lambda$ conventions differ.** Here the data loss is a mean and the penalty is $\frac\lambda2\lVert w\rVert^2$. If the loss is a sum or the $\frac12$ is missing, the same number means a different strength.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Build it from a blank file  
> Without looking above, write:
>
> - `fit_logistic(X, y, lam, ...)`, returning `(mean, scale, w, b, history)`, where `history` lists $J$ after each epoch
> - `predict(X, mean, scale, w, b)`, returning 0/1 labels
>
> Use mini-batches, training statistics, an unpenalized intercept, the objective from Part 1, a gradient-norm stop with `tol=1e-3`, and protection for constant columns. Then run:
>
> 
>
```python
def make_data():
    rng = np.random.default_rng(1)
    X = rng.normal([4.0, 20.0], [2.0, 10.0], size=(200, 2))
    z = 1.5*(X[:, 0]-4)/2 + (X[:, 1]-20)/10 + 0.5
    y = (rng.random(200) < 1/(1 + np.exp(-z))).astype(float)
    return X, y

def check(fit_logistic, predict, lam=0.1):
    X, y = make_data()
    mean, scale, w, b, history = fit_logistic(X, y, lam=lam)
    assert np.allclose(mean, X.mean(axis=0)), "mean"
    assert np.allclose(scale, X.std(axis=0)), "scale"
    S = (X - mean) / scale
    r = 1/(1 + np.exp(-(S @ w + b))) - y
    g = np.r_[S.T @ r / len(y) + lam*w, r.mean()]
    assert np.linalg.norm(g) < 2e-3, "not at the minimum"
    assert history[-1] < np.log(2), "objective"
    labels = predict(X, mean, scale, w, b)
    assert np.array_equal(labels, (S @ w + b >= 0).astype(int)), "predict"
    Xc = np.c_[X, np.full(len(y), 0.1)]
    wc = fit_logistic(Xc, y, lam=lam)[2]
    assert np.isfinite(wc).all() and abs(wc[-1]) < 1e-8, "constant column"
    print("all checks passed")

check(fit_logistic, predict)
```

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np

def fit_logistic(X, y, lam, eta0=0.5, decay=0.05, epochs=500,
                 batch_size=16, tol=1e-3, seed=0):
    mean = X.mean(axis=0)
    constant = X.max(axis=0) == X.min(axis=0)
    scale = np.where(constant, 1.0, X.std(axis=0))
    S = (X - mean) / scale
    w, b, history = np.zeros(X.shape[1]), 0.0, []
    rng = np.random.default_rng(seed)

    def grads(rows):
        p = np.exp(-np.logaddexp(0, -(S[rows] @ w + b)))
        r = p - y[rows]
        return S[rows].T @ r / len(r) + lam * w, r.mean()

    for epoch in range(epochs):
        eta = eta0 / (1 + decay * epoch)
        order = rng.permutation(len(y))
        for start in range(0, len(y), batch_size):
            gw, gb = grads(order[start:start + batch_size])
            w, b = w - eta * gw, b - eta * gb
        z = S @ w + b
        history.append(np.mean(np.logaddexp(0, z) - y * z)
                       + 0.5 * lam * (w @ w))
        gw, gb = grads(np.arange(len(y)))
        if np.sqrt(gw @ gw + gb ** 2) < tol:
            break
    return mean, scale, w, b, history

def predict(X, mean, scale, w, b):
    return (((X - mean) / scale) @ w + b >= 0).astype(int)
```
>
> **Why the gradient assert is strong:** at the minimum of this exact objective the gradient is zero. On this data it catches a penalized intercept, a penalty divided by $n$, and a summed data gradient. A falling loss alone could miss these.

> [!question] Problem 2: A new case  
> Two features are drawn from a standard Gaussian. The label is 1 when $x_1^2+x_2^2>1.386$. With 400 training rows and $\lambda=0.01$, training converges. Training log loss is 0.689 and validation accuracy is 49.7%. A teammate says, "The objective is convex, so just train longer."
>
> Explain the failure, propose a fix that keeps your `fit` code unchanged, and say how you would test it.

> [!check]- Answer & Why  
> **Cause:** class 1 lies **outside a circle** and class 0 inside. A straight line cannot separate inside from outside. The gradient is already below tolerance, so the optimizer has essentially found the best this family offers. Longer training cannot change the family.
>
> **Fix:** add a feature map before fitting:
>
> 
>
```python
F = np.c_[X, X**2]    # x1, x2, x1^2, x2^2
```
>
> The model is still linear in its parameters, so the objective is still convex. Its boundary can now be a circle in the original space.
>
> **Test:** fit on the mapped training rows, apply the same map to validation rows, and compare log loss and accuracy. In my run with 2,000 validation rows:
>
| Features | Validation log loss | Validation accuracy |
| --- | --- | --- |
| $x_1,x_2$ | 0.696 | 49.7% |
| with squares | 0.206 | 97.0% |

### Retention Anchors

**Decision triggers**

- Label is 0 or 1 and you want a probability: consider penalized logistic regression.
- Perfect training accuracy with growing weights: check for separable data and strengthen the penalty.
- Converged but no better than a baseline: question the features before the optimizer.

**Invariants**

- Mean and standard deviation come from training rows and are reused unchanged.
- Gradient = average data gradient + $\lambda w$. The intercept gets no penalty.
- Judge convergence with $J$ and the gradient norm on all training rows.

**Error traps**

- Dividing $\lambda w$ by the batch size.
- Recomputing scaling statistics inside `predict`.
- Reading "convex" as "correct model".
- Reading "converged" as "generalizes".

**Explain it back:** why can $J$ keep falling while accuracy stays the same, and why does that not make $J$ the wrong thing to train on? A good answer mentions probabilities, the zero slope of accuracy, and the penalty.
