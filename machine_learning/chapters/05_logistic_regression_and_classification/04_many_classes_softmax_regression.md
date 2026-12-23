## Many Classes: Softmax Regression

### Advance Organizer

**Where you are.** In ch05.it03 you built a regularized logistic classifier that turns one score into the probability of a "yes" and learns by gradient descent on cross-entropy.

**The new problem.** A support message must go to **exactly one** of three queues: billing, technical or other. One yes/no probability is no longer enough. You need one probability per queue, and together they must total 1.

A **class** here means one of the possible answers (not a Python class). **Softmax regression** is logistic regression extended to $K$ classes. It adds three ideas:

| New term | Plain meaning |
| --- | --- |
| **One-hot target** | The true answer written as a list with a 1 in the true class's slot and 0 elsewhere |
| **Softmax function** | A rule that turns $K$ scores into $K$ positive numbers that total 1 |
| **Multiclass cross-entropy** | The loss: minus the log of the probability given to the true class |

Conventions used here: classes are numbered from 0, and $\ln$ is the natural logarithm.

---

> [!question] Entry Prediction  
> A model gives three scores: billing 2, technical 1, other 0. It converts them into probabilities that total 1. Commit to answers before reading on.
>
> 1. If you add 10 to **all three** scores, do the probabilities change?
> 2. If you raise **only** the technical score from 1 to 3, what happens to the billing probability?

> [!check]- Answer & Why
>
> 1. **No change.** Softmax depends only on the *differences* between scores, and adding 10 to all of them leaves every difference the same.
> 2. **Billing falls**, from about 0.665 to 0.259, although its score never moved. All classes share one total of 1, so a gain for one is a loss for the others.

---

### Concrete-to-Abstract Model

#### One message, three scores

A message has two standardized features: $x_1 = 2$ (many money words) and $x_2 = -1$ (few error words). With the intercept entry, $x = [1, 2, -1]$.

Each class has its **own weight vector**. Stack them as the columns of a matrix $W$:

| Feature | Value | $w_0$ billing | $w_1$ technical | $w_2$ other |
| --- | --- | --- | --- | --- |
| intercept | 1 | 1 | 0 | 1 |
| $x_1$ | 2 | 0.5 | 1 | 0 |
| $x_2$ | −1 | 0 | 1 | 1 |
| **score** $z_k = x \cdot w_k$ |  | **2** | **1** | **0** |

A score can be any real number, so it is not yet a probability.

#### A tempting shortcut that fails

Apply the sigmoid to each score and you get $0.881,\ 0.731,\ 0.500$. These total $2.11$. Three separate yes/no answers do not form one choice among three.

#### Softmax in two moves

First exponentiate each score, which makes it positive. Then divide by the total, which makes the results add to 1.

| Class | Score | $e^{z}$ | Divide by 11.107 |
| --- | --- | --- | --- |
| billing | 2 | 7.389 | **0.665** |
| technical | 1 | 2.718 | **0.245** |
| other | 0 | 1.000 | **0.090** |

#### Scoring the answer

Suppose the message is truly **technical**. The one-hot target is $y = [0, 1, 0]$. The loss reads off the probability given to the truth:

$$
L = -\ln 0.245 = 1.408
$$

For comparison, guessing $1/3$ for every class costs $\ln 3 = 1.099$. On this message the model does **worse than an even guess**, because it leans toward the wrong queue.

```mermaid
flowchart LR
    X["Features x = 1, 2, -1"] --> Z0["billing score 2"]
    X --> Z1["technical score 1"]
    X --> Z2["other score 0"]
    Z0 --> E0["exp = 7.389"]
    Z1 --> E1["exp = 2.718"]
    Z2 --> E2["exp = 1.000"]
    E0 --> T["shared total = 11.107"]
    E1 --> T
    E2 --> T
    T --> P["probabilities: 0.665, 0.245, 0.090"]
    P --> L["loss = -ln 0.245 = 1.408"]
    Y["one-hot target: 0, 1, 0"] --> L
```

#### The general rule

For scores $z_0, \dots, z_{K-1}$, the **softmax function** is

$$
p_k = \frac{e^{z_k}}{\sum_{j=0}^{K-1} e^{z_j}}
$$

These properties always hold for finite scores, in exact arithmetic:

- **Valid distribution:** every $p_k > 0$ and $\sum_k p_k = 1$.
- **Order preserved:** the highest score gets the highest probability. So the predicted class, the one with the largest $p_k$, is also the one with the largest $z_k$.
- **Differences only:** $\ln(p_a / p_b) = z_a - z_b$. A score difference is the **log-odds** of class $a$ against class $b$.
- **Straight boundaries:** classes $a$ and $b$ tie where $x \cdot (w_a - w_b) = 0$, which is linear in $x$.

The "differences only" property also prevents overflow. Computing $e^{1000}$ directly fails on a computer. Subtracting the largest score from every score first changes no probability and makes the largest exponent $e^0 = 1$.

#### Where the loss comes from

The label follows a categorical distribution. Because $y$ is one-hot, the likelihood of the observed label is

$$
\prod_k p_k^{\,y_k}
$$

Every factor with $y_k = 0$ equals 1, leaving only the true class's probability. Taking minus the log, as you did for two classes, gives **multiclass cross-entropy**:

$$
L = -\sum_k y_k \ln p_k = -\ln p_{\text{true}}
$$

Over $n$ examples, average this value.

---

### Worked → Faded Practice + Misconception Repair

#### Derive the per-class gradient

**Step 1. Split the log.** Since $\ln p_k = z_k - \ln \sum_j e^{z_j}$ and $\sum_k y_k = 1$:

$$
L = -\sum_k y_k z_k + \ln \sum_j e^{z_j}
$$

*Why:* the one-hot property removes $y$ from the second term.

**Step 2. Differentiate with respect to one score $z_k$.** The first term gives $-y_k$. By the chain rule, the second gives $e^{z_k} / \sum_j e^{z_j}$, which is $p_k$. So

$$
\frac{\partial L}{\partial z_k} = p_k - y_k
$$

**Step 3. Pass through to the weights.** Since $z_k = x \cdot w_k$, we have $\nabla_{w_k} z_k = x$. Therefore

$$
\nabla_{w_k} L = (p_k - y_k)\, x
$$

**Step 4. Stack all examples.** Let $X$ be $n \times d$ (where $d$ counts the intercept column), $W$ be $d \times K$, and $P$ and $Y$ be $n \times K$. Then $Z = XW$, softmax is applied to each row, and

$$
\nabla_W L = \tfrac{1}{n}\, X^\top (P - Y)
$$

This is your $X^\top(p - y)$ from before, with one column per class.

#### Worked example: one gradient step

**1. Error per class.** $p - y = [0.665,\ -0.755,\ 0.090]$. The true class is negative (raise its score). The others are positive (lower their scores).

**2. Multiply by each feature.**

| Gradient row | billing | technical | other |
| --- | --- | --- | --- |
| intercept (×1) | 0.665 | −0.755 | 0.090 |
| $x_1$ (×2) | 1.330 | −1.511 | 0.180 |
| $x_2$ (×−1) | −0.665 | 0.755 | −0.090 |

Each row totals 0 (up to rounding), because $\sum_k p_k - \sum_k y_k = 1 - 1$.

**3. Update** with $W \leftarrow W - \eta \nabla L$ and $\eta = 0.1$. For this single example, each score moves by $-\eta (p_k - y_k)\lVert x \rVert^2$, where $\lVert x \rVert^2 = 6$.

|  | billing | technical | other | loss |
| --- | --- | --- | --- | --- |
| scores before | 2.000 | 1.000 | 0.000 |  |
| probabilities before | 0.665 | 0.245 | 0.090 | 1.408 |
| scores after | 1.601 | 1.453 | −0.054 |  |
| probabilities after | 0.487 | 0.420 | 0.093 | 0.867 |

Look at "other": its score **fell**, yet its probability **rose** slightly. Billing's score fell much more, which shrank the shared total.

#### The same mathematics in code

This adds an L2 penalty $\frac{\lambda}{2}\sum w^2$ that skips the intercept row, then checks the gradient by central finite differences.

```python
import numpy as np

def softmax(Z):                       # Z has shape (n, K)
    S = Z - Z.max(axis=1, keepdims=True)
    E = np.exp(S)
    return E / E.sum(axis=1, keepdims=True)

def loss_and_grad(W, X, labels, lam=0.0):
    n, K = X.shape[0], W.shape[1]
    Y = np.eye(K)[labels]             # one-hot rows, shape (n, K)
    Z = X @ W
    S = Z - Z.max(axis=1, keepdims=True)
    logP = S - np.log(np.exp(S).sum(axis=1, keepdims=True))
    loss = -(Y * logP).sum() / n + 0.5 * lam * (W[1:] ** 2).sum()
    G = X.T @ (softmax(Z) - Y) / n
    G[1:] += lam * W[1:]
    return loss, G

rng = np.random.default_rng(0)
X = np.column_stack([np.ones(5), rng.normal(size=(5, 2))])
W = rng.normal(size=(3, 4))           # 3 features, 4 classes
labels = np.array([0, 1, 2, 3, 1])
_, G = loss_and_grad(W, X, labels, lam=0.1)

eps = 1e-6
N = np.zeros_like(W)
for i in range(W.shape[0]):
    for k in range(W.shape[1]):
        D = np.zeros_like(W)
        D[i, k] = eps
        N[i, k] = (loss_and_grad(W + D, X, labels, 0.1)[0]
                   - loss_and_grad(W - D, X, labels, 0.1)[0]) / (2 * eps)

assert np.allclose(G, N, atol=1e-6)
assert np.allclose(softmax(X @ W).sum(axis=1), 1.0)
```

The multiclass loss is convex in $W$. Without a penalty, though, adding the same vector to every column of $W$ changes no probability, so the best weights are never unique.

#### Faded example A: finish the gradient

> [!question] Your turn  
> Use the same $W$ with a new message $x = [1, 0, 1]$ whose true class is **other** (class 2).
>
> Given: the scores are $[1, 1, 2]$, and $p \approx [0.212,\ 0.212,\ 0.576]$.
>
> Fill in: (a) $y$, (b) the loss, (c) the full $3 \times 3$ gradient.

> [!check]- Answer & Why  
> (a) $y = [0, 0, 1]$, with the 1 in the true class's slot.
>
> (b) $L = -\ln 0.576 \approx 0.551$. Only the true class's probability enters the loss.
>
> (c) $p - y = [0.212,\ 0.212,\ -0.424]$. The intercept row and the $x_2$ row both equal this, since both features are 1. The $x_1$ row is $[0, 0, 0]$.
>
> **Why the zero row:** $x_1 = 0$ contributed nothing to any score, so changing its weights could not change this example's loss.

#### Faded example B: two classes give back the sigmoid

> [!question] Complete the proof  
> With $K = 2$:
>
> $$
> p_1 = \frac{e^{z_1}}{e^{z_0} + e^{z_1}}
> $$
>
> 1. Divide the top and bottom by $e^{z_1}$. What do you get?
> 2. Which single weight vector $w$ makes this the logistic regression you know?
> 3. How does $\nabla_{w_0} L$ relate to $\nabla_{w_1} L$?

> [!check]- Answer & Why
>
> 1. $p_1 = \dfrac{1}{1 + e^{-(z_1 - z_0)}} = \sigma(z_1 - z_0)$.
> 2. $w = w_1 - w_0$, because $z_1 - z_0 = x \cdot (w_1 - w_0)$. Only the difference affects predictions.
> 3. Since $p_0 = 1 - p_1$ and $y_0 = 1 - y_1$, we get $p_0 - y_0 = -(p_1 - y_1)$. So $\nabla_{w_0} L = -\nabla_{w_1} L$.
>
> **A subtlety:** without a penalty, one step changes $w_1 - w_0$ by $-2\eta (p_1 - y_1)x$. The two-column version therefore matches binary gradient descent run with learning rate $2\eta$.

#### Misconception repair 1: "Each class gets an independent probability"

**False.** Every $p_k$ has all the scores in its denominator.

| Scores (billing, technical, other) | Probabilities |
| --- | --- |
| 2, 1, 0 | 0.665, 0.245, 0.090 |
| 2, **3**, 0 | **0.259**, 0.705, 0.035 |

**Boundary:** softmax assumes **exactly one true class per example**. If a message can be both "billing" and "technical", a target such as $[1, 1, 0]$ is not one-hot. Instead, train a separate sigmoid classifier for each tag. Each answers its own yes/no question, and the probabilities need not total 1.

#### Misconception repair 2: "A softmax output is a trustworthy confidence"

**False.** Softmax guarantees the *form* of a probability distribution, not that its numbers match how often the model is right.

| What you do | Scores | Largest probability |
| --- | --- | --- |
| Original message | 2, 1, 0 | 0.665 |
| Multiply all weights by 10 | 20, 10, 0 | 0.99995 |
| Feed an extreme input $x = [1, 20, 10]$ to the original $W$ | 11, 30, 11 | above 0.999999 |

In the second row the predicted class is identical, but the stated confidence jumps. In the third, the input has standardized features far outside the usual range, and the linear scores grow with it.

A spam message belonging to none of the three queues would also receive probabilities totaling 1. There is no "none of these" unless you add it as a class and train on examples of it.

---

### Exit Check (Production & Transfer)

Close the material above and work on paper.

> [!question] 1. Causal explanation  
> Derive $\partial L / \partial z_k$ from the softmax definition. Then explain in words why gradient descent raises the true class's score and lowers every other score, and why the $K$ derivatives total zero.

> [!check]- Answer & Why  
> $L = -\sum_k y_k z_k + \ln \sum_j e^{z_j}$, so $\partial L / \partial z_k = p_k - y_k$.
>
> For the true class, $p_k - 1 < 0$. Descent subtracts a negative number, so the score rises. For every other class, $p_k - 0 > 0$, so the score falls. The push is larger when the probability is further from its target.
>
> The total is $\sum_k p_k - \sum_k y_k = 1 - 1 = 0$. This matches the fact that shifting all scores equally cannot change the loss.

> [!question] 2. Compute by hand  
> A model that sorts fruit into apple, pear or plum gives scores $[\ln 6,\ \ln 3,\ 0]$. The fruit is a pear.  
> (a) Find the probabilities, the loss and the gradient with respect to the scores.  
> (b) What happens if you add 5 to every score?  
> (c) What happens if you double every score?

> [!check]- Answer & Why  
> (a) The exponentials are $6, 3, 1$, with total 10. So $p = [0.6, 0.3, 0.1]$, $L = -\ln 0.3 \approx 1.204$, and the gradient is $p - y = [0.6, -0.7, 0.1]$.
>
> (b) Nothing changes. The factor $e^5$ cancels from the top and bottom.
>
> (c) The exponentials become $36, 9, 1$, so $p \approx [0.783, 0.196, 0.022]$. Doubling widens the differences, which makes the output more extreme. The predicted class stays apple, so the model is now **more confident and still wrong**, and the loss rises to $-\ln(9/46) \approx 1.631$.

> [!question] 3. Transfer  
> A news site tags articles with *sports*, *business* and *health*. An article may carry two tags or none. A teammate proposes three-class softmax. Is that sound? What would you build, and what would the targets look like?

> [!check]- Answer & Why  
> It is not sound. Softmax forces the three probabilities to compete and total 1, which assumes exactly one tag is true. An article about a sports company's earnings should be able to score high on both *sports* and *business*.
>
> Build three separate logistic classifiers, one per tag. Each target is 0 or 1 for its own tag, so an article's labels might read $[1, 1, 0]$ or $[0, 0, 0]$. Judge them on held-out articles that played no part in fitting.

---

### Retention Anchors

**Core primitives**

- Scores: $Z = XW$, one weight column per class.
- Softmax: exponentiate, then divide by the row total.
- One-hot target: a single 1 marking the true class.
- Loss: $-\ln p_{\text{true}}$, averaged over examples.
- Gradient: $\frac{1}{n} X^\top (P - Y)$, plus any penalty term.

**Causal edges**

- One shared denominator → classes compete.
- Only score differences matter → subtracting the maximum is safe.
- Error $p_k - y_k$ → true score goes up, other scores go down.
- $K = 2$ → $\sigma(z_1 - z_0)$, ordinary logistic regression.
- Larger score differences → more extreme probabilities, whether or not the model is right.

**Boundary conditions**

- Exactly one of the listed classes must be true for each example.
- Class boundaries are linear in the features you supply. A feature map can bend them in the original inputs.
- A probability-shaped output is not evidence of reliability.
