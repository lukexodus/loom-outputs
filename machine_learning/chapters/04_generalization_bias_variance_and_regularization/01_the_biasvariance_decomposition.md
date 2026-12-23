## The Bias-Variance Decomposition

### Advance Organizer

**Where you are.** This unit opens the part of the course on generalization, meaning how well a fitted model does on data it has not seen. You already know that test error can be much larger than training error. This unit explains **what that expected error is made of**.

**What you need, in one line each:**

- **Expectation and variance:** $E[Z]$ is the probability-weighted average of a random quantity $Z$, and $\text{Var}(Z)=E[(Z-E[Z])^2]$ measures its spread.
- **Samples and estimators:** a different random sample gives a different estimate, so an estimator is itself random.
- **Training vs. test error:** low error on the data used for fitting does not guarantee low error on new data.
- **Feature maps:** adding columns such as $x^2$ and $x^3$ lets a linear-in-the-weights model draw curves.

**Two words used throughout:**

- A **learner** is the *procedure* that takes a training set and produces a prediction rule.
- A **model** is the *particular rule* it produced from one particular training set.

"Fit a straight line by least squares" is a learner. "$\hat y = 1 + 2x$" is a model.

---

> [!question] Entry Prediction  
> The true rule is $f(x)=2x$, but each observed label has random noise of $+1$ or $-1$, each with probability ½. Training inputs are split equally between $x=1$ and $x=3$.
>
> Your learner ignores $x$ and always predicts the **average of the training labels**. You care about its expected squared error on a new label at $x=3$.
>
> You go from 2 training points to 2,000,000. What happens to that error?
>
> 1. It falls to the noise level, 1.
> 2. It falls, but stalls well above 1.
> 3. It does not change at all.
>
> Commit to one, and write down why.

> [!check]- Answer & Why  
> **Option 2.** The error falls from 5.5 toward 5, not toward 1.
>
> More data makes the average label more stable. But the thing it stabilizes around is 4 (halfway between $f(1)=2$ and $f(3)=6$), while the truth at $x=3$ is 6. A steadier wrong answer is still wrong. The rest of this unit derives the numbers 5.5 and 5.

---

### Concrete-to-Abstract Model

#### Step 1: A world small enough to list completely

Keep $f(x)=2x$ with noise $\pm1$. The training set has two points, one at $x=1$ and one at $x=3$. We ask for a prediction at the **query point** $x_0=3$, where the truth is $f(3)=6$.

Each of the two noise values has 2 options, so there are exactly **4 equally likely training sets**. We compare two learners:

- **Mean learner:** predict the average of the two training labels.
- **1-nearest-neighbor (1-NN) learner:** predict the label of the closest training input, here the one at $x=3$.

| Noise at $x{=}1$, $x{=}3$ | Training labels | Mean predicts | 1-NN predicts |
| --- | --- | --- | --- |
| $+1,+1$ | 3, 7 | 5 | 7 |
| $+1,-1$ | 3, 5 | 4 | 5 |
| $-1,+1$ | 1, 7 | 4 | 7 |
| $-1,-1$ | 1, 5 | 3 | 5 |
| **Average prediction** |  | **4** | **6** |

#### Step 2: See the two different kinds of wrongness

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 262" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Predictions at x = 3 across four training sets (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-weight="bold">Predictions at x = 3 across four training sets (svg_diagram)</text>  
<line x1="400" y1="45" x2="400" y2="232" stroke="`#10b981`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="408" y="46" fill="`#10b981`">truth f(3) = 6</text>  
<text x="80" y="62" font-weight="bold">Mean learner</text>  
<circle cx="160" cy="95" r="7" fill="`#3b82f6`" />  
<circle cx="240" cy="95" r="7" fill="`#3b82f6`" />  
<circle cx="240" cy="79" r="7" fill="`#3b82f6`" />  
<circle cx="320" cy="95" r="7" fill="`#3b82f6`" />  
<polygon points="240,105 234,116 246,116" fill="currentColor" />  
<text x="228" y="119" text-anchor="end">average 4</text>  
<line x1="400" y1="112" x2="256" y2="112" stroke="`#ef4444`" stroke-width="2" />  
<polygon points="248,112 258,107 258,117" fill="`#ef4444`" />  
<text x="324" y="131" text-anchor="middle" fill="`#ef4444`">bias = −2</text>  
<text x="80" y="162" font-weight="bold">1-NN learner</text>  
<circle cx="320" cy="195" r="7" fill="`#f59e0b`" />  
<circle cx="320" cy="179" r="7" fill="`#f59e0b`" />  
<circle cx="480" cy="195" r="7" fill="`#f59e0b`" />  
<circle cx="480" cy="179" r="7" fill="`#f59e0b`" />  
<polygon points="400,205 394,216 406,216" fill="currentColor" />  
<text x="412" y="220">average 6 (bias 0)</text>  
<line x1="80" y1="232" x2="560" y2="232" stroke="currentColor" />  
<g text-anchor="middle">  
<text x="80" y="250">2</text><text x="160" y="250">3</text><text x="240" y="250">4</text><text x="320" y="250">5</text><text x="400" y="250">6</text><text x="480" y="250">7</text><text x="560" y="250">8</text>  
</g>  
</svg>

- The mean learner's dots are **bunched** but **centered in the wrong place**.
- The 1-NN dots are **centered correctly** but **spread more widely**.

#### Step 3: Name the three ingredients

| Name | Plain meaning | Formula at $x_0$ | Mean | 1-NN |
| --- | --- | --- | --- | --- |
| **Irreducible noise** | Scatter of the new label around the truth | $\sigma^2=\text{Var}(\varepsilon)$ | 1 | 1 |
| **Bias of the learner** | Average prediction minus truth | $E_D[\hat f_D(x_0)]-f(x_0)$ | $-2$ | 0 |
| **Variance of the learner** | Spread of predictions as the training set changes | $E_D\big[(\hat f_D(x_0)-E_D[\hat f_D(x_0)])^2\big]$ | 0.5 | 1 |

Here $D$ is a random training set, $\hat f_D$ is the model learned from it, and $E_D$ means "average over all possible training sets."

This is your earlier estimator bias and variance, with one specific target: $\hat f_D(x_0)$ is an **estimator of $f(x_0)$**.

For the mean learner, the variance comes from the predictions 5, 4, 4, 3 around their average 4:

$$
\frac{1^2+0^2+0^2+(-1)^2}{4}=0.5
$$

**Conjecture from the picture:** expected squared error = noise + bias² + variance. That gives $1+4+0.5=5.5$ for the mean learner and $1+0+1=2$ for 1-NN. Now we prove it.

#### Step 4: Derive it line by line

**Setup.** A new label is $y_0=f(x_0)+\varepsilon$. We assume:

- $E[\varepsilon]=0$ and $\text{Var}(\varepsilon)=\sigma^2$.
- The new noise $\varepsilon$ is **independent of the training set** $D$.
- The loss is **squared** error.

Use short names: $f=f(x_0)$ (fixed), $h=\hat f_D(x_0)$ (random, depends on $D$), and $m=E_D[h]$ (fixed).

**Line 1.** Substitute $y_0$, then add and subtract $m$:

$$
y_0-h=\underbrace{\varepsilon}_{\text{noise}}+\underbrace{(f-m)}_{\text{minus the bias}}+\underbrace{(m-h)}_{\text{fluctuation}}
$$

Adding and subtracting $m$ changes nothing numerically. It separates the *systematic* miss from the *training-set-dependent* miss.

**Line 2.** Square the three-part sum:

$$
(y_0-h)^2=\varepsilon^2+(f-m)^2+(m-h)^2+2\varepsilon(f-m)+2\varepsilon(m-h)+2(f-m)(m-h)
$$

**Line 3.** Take the expectation over both $D$ and $\varepsilon$. By linearity, handle one term at a time:

| Term | Its expectation | Why |
| --- | --- | --- |
| $\varepsilon^2$ | $\sigma^2$ | $E[\varepsilon^2]=\text{Var}(\varepsilon)+(E[\varepsilon])^2$, and the mean is 0 |
| $(f-m)^2$ | bias² | Nothing in it is random |
| $(m-h)^2$ | variance | This is the definition of $\text{Var}(h)$ |
| $2\varepsilon(f-m)$ | 0 | $f-m$ is a constant and $E[\varepsilon]=0$ |
| $2\varepsilon(m-h)$ | 0 | **Independence** gives $2E[\varepsilon]\,E[m-h]$, and $E[\varepsilon]=0$ |
| $2(f-m)(m-h)$ | 0 | $f-m$ is a constant and $E[m-h]=m-m=0$ |

**Result, the expected squared-error decomposition:**

$$
\boxed{E\big[(y_0-\hat f_D(x_0))^2\big]=\sigma^2+\text{Bias}^2+\text{Variance}}
$$

We never assumed Gaussian noise, a linear model, or any particular learner. To get the expected error over all inputs, average each of the three terms over $x_0$.

```mermaid
flowchart TD
    G["Data source: y = f(x) + noise"] --> D["Many possible training sets"]
    D --> L["Same learner fits each one"]
    L --> P["Cloud of predictions at x0"]
    P --> B["Center of cloud minus f(x0): bias"]
    P --> V["Spread around the center: variance"]
    G --> Y["Fresh label at x0: noise"]
    B --> E["Expected squared error = noise + bias² + variance"]
    V --> E
    Y --> E
```

**Why "irreducible"?** No learner using only $x$ can predict the fresh $\varepsilon$. The word is relative to your inputs: a new informative feature, available at prediction time, could explain part of what now looks like noise.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: check the formula by brute force

Take the mean learner. At $x_0=3$ the fresh label is 7 or 5, each with probability ½, independently of the training set.

| Prediction $h$ | Error if $y_0=7$ | Error if $y_0=5$ | Average |
| --- | --- | --- | --- |
| 5 | 4 | 0 | 2 |
| 4 | 9 | 1 | 5 |
| 4 | 9 | 1 | 5 |
| 3 | 16 | 4 | 10 |

The overall average is $(2+5+5+10)/4=5.5$, which equals $1+4+0.5$. ✓

The direct route needed all 8 combinations. The decomposition also tells you **why** the error is 5.5: most of it (4) is bias.

#### Faded example: you finish it

> [!question] A flatter truth  
> Change only the truth: $f(1)=4$ and $f(3)=5$. Noise is still $\pm1$, and $x_0=3$.
>
> 1. The four training label pairs are (5, 6), (5, 4), (3, 6), (3, 4). Fill in the four predictions for each learner.
> 2. Mean learner: bias² = ____, variance = ____, total = ____.
> 3. 1-NN learner: bias² = ____, variance = ____, total = ____.
> 4. Which learner wins, and what changed compared with before?

> [!check]- Answer & Why  
> **Mean learner** predicts 5.5, 4.5, 4.5, 3.5. The average is 4.5, so the bias is $-0.5$ and bias² = 0.25. Variance = 0.5. Total = $1+0.25+0.5=1.75$.
>
> **1-NN** predicts 6, 4, 6, 4. The average is 5, so bias² = 0. Variance = 1. Total = 2.
>
> **The mean learner now wins.** The truth barely changes with $x$, so ignoring $x$ costs little bias (0.25), while averaging two labels saves 0.5 in variance. Neither learner is best in every world. A rigid learner wins when the bias it adds is smaller than the variance it saves.

#### Worked example B: measure all three by simulation

Now use curves. The truth is $f(x)=\sin(\pi x)$ and the noise is Gaussian with $\sigma=0.3$. The learner is a least-squares polynomial. A higher degree means a more **flexible** learner.

The plan is to generate 5,000 training sets, fit each one, and examine the cloud of predictions. To keep it simple, the training inputs stay fixed and only the label noise is redrawn. The derivation also holds if the inputs are redrawn.

```python
import numpy as np

rng = np.random.default_rng(0)
sigma = 0.3
T = 5000                          # number of simulated training sets
xq = np.linspace(-1, 1, 101)      # query inputs

def f(x):
    return np.sin(np.pi * x)

def design(x, degree):            # columns 1, x, x^2, ..., x^degree
    return np.column_stack([x**j for j in range(degree + 1)])

def simulate(degree, n):
    x = np.linspace(-1, 1, n)
    X = design(x, degree)
    # Y has shape (n, T): each column is one training set's labels
    Y = f(x)[:, None] + rng.normal(0, sigma, size=(n, T))
    # normal equations, solved for all T columns at once
    W = np.linalg.solve(X.T @ X, X.T @ Y)
    return design(xq, degree) @ W  # shape (101, T)

for n in (20, 200):
    for degree in (1, 3, 9):
        P = simulate(degree, n)
        # average across training sets (axis=1), then across query points
        bias2 = np.mean((P.mean(axis=1) - f(xq))**2)
        var = np.mean(P.var(axis=1))
        total = sigma**2 + bias2 + var
        print(f"n={n:3d} degree={degree}  noise={sigma**2:.4f}  "
              f"bias2={bias2:.4f}  var={var:.4f}  sum={total:.4f}")
```

**Why each key step is there:**

- **Many columns in `Y`:** bias and variance are averages over training sets, so we need many of them.
- **`P.mean(axis=1)`:** this is $m$, the center of the cloud at each query point.
- **Subtracting `f(xq)`:** bias compares with the **truth**, not with noisy labels.
- **`P.var(axis=1)`:** this is the spread of the cloud, and the truth plays no part in it.

#### Read the results

| $n$ | Degree | Noise | Bias² | Variance | Sum |
| --- | --- | --- | --- | --- | --- |
| 20 | 1 | 0.0900 | 0.2076 | 0.0087 | 0.3063 |
| 20 | 3 | 0.0900 | 0.0053 | 0.0162 | **0.1115** |
| 20 | 9 | 0.0900 | 0.0000 | 0.0424 | 0.1324 |
| 200 | 1 | 0.0900 | 0.2032 | 0.0009 | 0.2941 |
| 200 | 3 | 0.0900 | 0.0048 | 0.0018 | 0.0966 |
| 200 | 9 | 0.0900 | 0.0000 | 0.0047 | **0.0947** |

- **At $n=20$**, degree 1 underfits (large bias). Degree 9 has more variance than it needs. Degree 3 has the lowest total.
- **At $n=200$**, variance is much lower, so the extra flexibility of degree 9 becomes affordable.
- A printed bias² of 0.0000 means it rounds to zero at four decimals, not that it is exactly zero.

#### Faded code step

> [!question] Check the left-hand side  
> The code computed the **right-hand side** of the formula. Inside the inner loop, add code that measures the expected squared error **directly**, then compare it with `total`.
>
> 
>
```python
rng_new = np.random.default_rng(1)   # put this before the loops
# inside the inner loop:
y_new = ________________________
direct = ______________________
assert abs(direct - total) < 0.005
```

> [!check]- Answer & Why
>
> 
>
```python
y_new = f(xq)[:, None] + rng_new.normal(0, sigma, size=P.shape)
direct = np.mean((y_new - P)**2)
```
>
> The labels must be **fresh**, with noise that played no part in fitting, because the derivation used that independence to remove a cross term.
>
> The six direct values are about 0.306, 0.112, 0.132, 0.294, 0.096 and 0.095. They differ slightly from the sums because 5,000 trials still leave some sampling noise.

#### Misconception 1: "I can read bias and variance off my trained model"

Look back at the first table ($f(x)=2x$):

- The mean learner, trained on labels (3, 7), predicts **5**.
- The 1-NN learner, trained on labels (3, 5), also predicts **5**.

Both miss the truth (6) by the same amount. Yet 1-NN's miss is entirely fluctuation ($0$ bias, $-1$ deviation), while the mean's miss is a bias of $-2$ partly offset by a $+1$ deviation.

**Repair:** bias and variance are properties of a **learner, data source, sample size and query point**. One trained model gives one dot, and one dot has no center or spread. In the simulation we could make many dots only because we *knew* $f$ and could generate new data. With one real dataset and unknown $f$, you cannot compute these terms exactly.

#### Misconception 2: "More data will fix underfitting"

Give the mean learner $n$ points, half at each input. Its prediction is 4 plus the average of $n$ noise values, so:

$$
\text{error at }x_0=3:\quad \underbrace{1}_{\text{noise}}+\underbrace{4}_{\text{bias}^2}+\underbrace{1/n}_{\text{variance}}\;\to\;5
$$

The simulation agrees: degree 1 went from 0.306 to only 0.294 with ten times the data.

**Repair:** here, more data lowers **variance**. It does not let a straight line bend. To reduce this bias, change the learner, for example by adding features such as $x^3$.

#### Boundary: the split does not carry over to 0-1 loss

**0-1 loss** scores 1 for a wrong class and 0 for a right one. Suppose the true class at $x_0$ is always 1 (no noise), and across training sets your learner predicts 1 with probability 0.4.

The expected 0-1 loss is **0.6**. Now try natural stand-ins for the three terms:

- "Average prediction" becomes the majority vote, which is 0. It is wrong, so "bias" = 1.
- "Variance" is the chance of disagreeing with the majority, 0.4.
- Adding gives $0+1+0.4=1.4$, not 0.6.

Here variation actually **helps**: $0.6 = 1 - 0.4$, because straying from a wrong majority means being right. Other definitions exist for 0-1 loss, but the simple rule "noise + bias² + variance" does not transfer unchanged.

---

### Exit Check (Production & Transfer)

Work on paper without looking back.

> [!question] 1. Transfer: choose k  
> Training inputs are fixed at $x = 0,1,2,3,4$. The truth is $f(x)=x^2$, and each label has independent noise with mean 0 and $\sigma^2=4$. A **k-nearest-neighbor** learner averages the labels of the $k$ closest inputs. The query point is $x_0=2$.
>
> (a) For $k=1,3,5$, compute noise, bias², variance and the total.  
> (b) Explain *causally* why the total changes the way it does as $k$ grows.

> [!check]- Answer & Why  
> The average of $k$ independent noise values has variance $4/k$. The truth at $x_0$ is 4.
>
| $k$ | Inputs used | Average prediction | Bias² | Variance | Total |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | 4 | 0 | 4 | 8 |
| 3 | 1, 2, 3 | 14/3 | 4/9 | 4/3 | about 5.78 |
| 5 | all | 6 | 4 | 4/5 | 8.8 |
>
> Noise is 4 in every row.
>
> **Why:** a larger $k$ averages more noisy labels, so the errors partly cancel and variance falls. It also pulls in points farther from $x_0$, where the truth is different, so bias grows. At $k=3$ the variance saved is much larger than the bias² added, compared with $k=1$. At $k=5$ the added bias dominates. A **larger** $k$ means a **less** flexible learner.

> [!question] 2. Explain a suspicious zero  
> In the first example ($f(x)=2x$, noise $\pm1$), a teammate scores 1-NN at $x_0=3$ using **the training label at $x=3$** as the "new" label. They get error 0 on every training set, though the formula predicts 2.
>
> (a) Which line of the derivation fails, and why?  
> (b) Compute the value of the term that no longer vanishes.  
> (c) Write the rule this implies for honest evaluation.

> [!check]- Answer & Why  
> **(a)** The term $2E[\varepsilon(m-h)]$. The "new" noise is now the same noise used in training, so $\varepsilon$ and $h$ are **not independent**, and the expectation of the product cannot be split.
>
> **(b)** Here $h=6+\varepsilon$ and $m=6$, so $m-h=-\varepsilon$. The term is $2E[\varepsilon(-\varepsilon)]=-2$. The total is $1+0+1-2=0$, exactly what the teammate saw.
>
> **(c)** Labels used to score a model must play no part in producing it. Otherwise the score is **leaked**: it rewards reproducing noise that will not repeat on new data.

---

### Retention Anchors

**Core primitives**

- **Noise** $\sigma^2$: how much a fresh label scatters around the truth.
- **Bias:** average prediction over training sets, minus the truth.
- **Variance:** spread of predictions over training sets.
- **Decomposition:** expected squared error = noise + bias² + variance.

**Proof in one breath:** write the error as noise + (truth − average) + (average − prediction), square, take expectations, and all cross terms vanish.

**Causal edges, as typical tendencies rather than laws**

- More flexibility usually means lower bias and higher variance.
- More data usually lowers variance. It does not repair the bias of a too-rigid model.
- A larger $k$ in k-NN lowers variance and can raise bias.

**Boundary conditions**

- The additive split shown here is for **squared loss**, not 0-1 loss.
- It needs zero-mean noise and evaluation noise **independent of training**.
- It describes an **average over training sets**, not the error of one trained model.
- "Irreducible" is relative to the inputs you have.
