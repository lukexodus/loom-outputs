## RBF Kernels and Tuning Flexibility Honestly

### Advance Organizer

**Where you are.** This is the last unit on Support Vector Machines (SVMs).

**What you bring.**

- *The kernel trick:* a kernel $K(x,z)$ returns a feature-space dot product without ever building the features.
- *Nested cross-validation:* an inner loop chooses settings, an outer loop scores that whole choosing procedure, and a sealed test set is opened once.

**The problem solved.** A linear SVM draws a flat boundary. The **RBF kernel** (radial basis function, where "radial" means it depends only on distance) can draw curved ones. It adds a setting, $\gamma$, that interacts with $C$, so you need to choose both without fooling yourself.

**Convention used here.** The score is $f(x)=\sum_j \alpha_j y_j K(x_j,x)$, with labels $y_j\in\{-1,+1\}$. There is no separate intercept $b$, which keeps the one-variable dual update sufficient. Predict $+1$ if $f(x)\ge 0$. Libraries usually include $b$, so their numbers can differ.

> [!question] Entry Prediction  
> You have 160 noisy points shaped as two interleaved half-circles ("moons"). At $C=10$, you try $\gamma=1$ and $\gamma=100$. Which gets higher **training** accuracy? Which gets higher accuracy on **new** points? Write down both guesses and a reason.

> [!check]- Answer & Why  
> Measured by the code below:
>
| $\gamma$ | training | new points |
| --- | --- | --- |
| 1 | 0.906 | 0.881 |
| 100 | 1.000 | 0.833 |
>
> At $\gamma=100$ each training point influences only its immediate surroundings, so the model can fit every point, noise included. That helps the training score and hurts on new points.

### Concrete-to-Abstract Model

#### Case: three voters

A new point $q$ has one $+1$ neighbour at distance 0.5 and two $-1$ neighbours at distance 1.5. Each neighbour votes with strength $e^{-\gamma d^2}$, where $d$ is its distance. Take every $\alpha_j=1$.

| $\gamma$ | vote of the $+1$ point | total vote of the two $-1$ points | score | prediction |
| --- | --- | --- | --- | --- |
| 1 | 0.779 | 0.211 | $+0.568$ | $+1$ |
| 0.1 | 0.975 | 1.597 | $-0.622$ | $-1$ |

The data did not change. Only the **reach** of each vote changed, and the prediction flipped.

#### Name the parts

$$
K(x,z)=\exp\!\left(-\gamma\,\lVert x-z\rVert^2\right),\qquad \gamma>0
$$

The **bandwidth parameter $\gamma$** controls how fast similarity fades. It works inversely: **large $\gamma$ means a narrow bump**. (Some books write $\gamma = 1/(2\sigma^2)$, where $\sigma$ is the width.)

**Similarity against distance (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" role="img" aria-label="Similarity bumps for three gamma values (svg_diagram)" width="100%">  
<line x1="30" y1="200" x2="570" y2="200" stroke="currentColor" stroke-width="1" />  
<line x1="300" y1="30" x2="300" y2="200" stroke="currentColor" stroke-width="0.5" />  
<line x1="30" y1="120" x2="570" y2="120" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2 4" />  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="2.5" points="30,135 48,127 66,119 84,110 102,101 120,93 138,84 156,76 174,68 192,61 210,55 228,50 246,46 264,43 282,41 300,40 318,41 336,43 354,46 372,50 390,55 408,61 426,68 444,76 462,84 480,93 498,101 516,110 534,119 552,127 570,135" />  
<polyline fill="none" stroke="`#f59e0b`" stroke-width="2.5" stroke-dasharray="8 4" points="30,200 48,200 66,200 84,199 102,199 120,197 138,194 156,188 174,177 192,162 210,141 228,116 246,88 264,64 282,46 300,40 318,46 336,64 354,88 372,116 390,141 408,162 426,177 444,188 462,194 480,197 498,199 516,199 534,200 552,200 570,200" />  
<polyline fill="none" stroke="`#ef4444`" stroke-width="2.5" stroke-dasharray="3 3" points="30,200 210,200 228,200 237,199 246,196 255,187 264,168 273,135 282,93 291,55 300,40 309,55 318,93 327,135 336,168 345,187 354,196 363,199 372,200 570,200" />  
<g fill="currentColor" font-size="12">  
<text x="26" y="216">-3</text><text x="296" y="216">0</text><text x="564" y="216">3</text>  
<text x="240" y="235">signed distance from a training point</text>  
<text x="305" y="34">1</text><text x="34" y="115">0.5</text>  
</g>  
<g font-size="13">  
<text x="440" y="60" fill="`#3b82f6`">γ = 0.1 (solid)</text>  
<text x="440" y="78" fill="`#f59e0b`">γ = 1 (long dash)</text>  
<text x="440" y="96" fill="`#ef4444`">γ = 10 (dotted)</text>  
</g>  
</svg>

Similarity falls to one half at $d=\sqrt{\ln 2/\gamma}$: about 2.63, 0.83 and 0.26 for these three curves.

#### Invariants

- $0 < K \le 1$, and $K(x,x)=1$.
- The RBF Gram matrix is positive semidefinite for every $\gamma>0$. For two points with similarity $k$: $c^\top Kc=(c_1+kc_2)^2+(1-k^2)c_2^2\ge 0$.
- It is a dot product in a feature space with infinitely many coordinates. This is an established result, used here without derivation.
- Only the product $\gamma d^2$ matters. Multiplying all features by $s$ is the same as multiplying $\gamma$ by $s^2$.

#### Predict the boundary shape

| Setting | What to expect | Bias-variance reading |
| --- | --- | --- |
| small $\gamma$, modest $C$ | smooth, gently curved or nearly straight | higher bias |
| moderate $\gamma$ | follows the broad shape of the classes | often a useful balance |
| large $\gamma$ | tight curves and islands around points | higher variance |
| small $C$ | individual weights are tightly capped | violations are tolerated |
| large $C$ | hard points may receive large weights | boundary may bend to fit them |

This is like k-nearest neighbours, where nearby points decide. kNN gives $k$ points a full vote and the rest none. The RBF score lets votes fade smoothly, using weights $\alpha_j$ learned from the data.

> [!question] Check the limit  
> If $\gamma$ is enormous, what is $K(x_i,x_j)$ for two different points? What happens to the score far from all training data?

> [!check]- Answer & Why  
> $K(x_i,x_j)\approx 0$, so the Gram matrix is close to the identity. The update then gives $\alpha_i\approx\min(C,1)$, and every training point gets a correct-sign score from itself. Far from the data all similarities are near 0, so $f\approx 0$ and the model has almost no evidence. With an intercept, the score would approach $b$ instead. Note that even a small positive $C$ does not prevent this memorisation in our model.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: XOR by hand

Negative points: $(0,0),(1,1)$. Positive points: $(0,1),(1,0)$. No straight line separates them.

**Step 1: compute similarities.** Choose $\gamma=\ln 2$, so $K=2^{-d^2}$. *Why:* it gives clean numbers. Neighbouring corners ($d^2=1$) have $k=0.5$, and diagonal corners ($d^2=2$) have $k^2=0.25$.

**Step 2: use symmetry.** All four points play the same role, so try one shared value $\alpha$.

**Step 3: compute any training margin.** It gets one vote from itself, one from its diagonal partner, and two opposing votes:

$$
y_i f(x_i)=\alpha\,(1+k^2-2k)=\alpha(1-k)^2=0.25\,\alpha
$$

**Step 4: apply the box.** The update aims for margin 1, which needs $\alpha=4$, but the box caps it: $\alpha=\min(C,4)$. *Why this solves the dual:* either the margin equals 1, or $\alpha=C$ with margin at most 1. Those are the KKT conditions.

**Step 5: predict $q=(0.2,0.8)$ with $C=10$.** The similarities are 0.624 to each negative, 0.946 to $(0,1)$ and 0.412 to $(1,0)$.

$$
f(q)=4\,(0.946+0.412-2\times0.624)\approx 0.44\quad\Rightarrow\quad +1
$$

#### Faded step

> [!question] Your turn  
> Repeat with $\gamma=\ln 4$. Find $k$, then $\alpha$ and the training margin for $C=1$ and for $C=10$. Which points are support vectors?

> [!check]- Answer & Why  
> $k=0.25$, so the margin is $\alpha(0.75)^2=0.5625\,\alpha$ and $\alpha=\min(C,16/9)$.
>
> - $C=1$: $\alpha=1$, margin $0.5625$, hinge loss $0.4375$ per point. The box is binding.
> - $C=10$: $\alpha=16/9$, margin exactly 1.
>
> All four are support vectors in both cases, because every $\alpha>0$. A narrower bump reduces cancellation from neighbours, so less weight is needed.

#### Misconception 1: "γ and C can be tuned separately"

The $C$ needed to reach margin 1 in XOR is $1/(1-e^{-\gamma})^2$:

| $\gamma$ | $C$ needed | margin at $C=1$ | margin at $C=100$ |
| --- | --- | --- | --- |
| 0.1 | about 110 | 0.009 | 0.906 |
| 1 | about 2.5 | 0.400 | 1 |
| 10 | about 1.0 | 1.000 | 1 |

The same $C=1$ is a very tight cap at one $\gamma$ and barely a cap at another. So **the meaning of $C$ depends on $\gamma$**.

In this symmetric XOR case the boundary stays at the lines $x_1=0.5$ and $x_2=0.5$ for every $\gamma$ and $C$. Only the score sizes change. To see shapes change, we need less symmetric data.

#### Runnable experiment: joint search inside nested CV

A **joint search over $\gamma$ and $C$** scores every pair in a grid (a table of candidate values, spaced by factors of 10).

```mermaid
flowchart TD
    A["Development data"] --> B["Outer split into 5 folds"]
    B --> C["Outer training part"]
    B --> H["Held-out outer fold"]
    C --> D["Inner split into 4 folds"]
    D --> E["Every gamma and C pair: scale on inner train, fit, score on inner validation"]
    E --> F["Pick the best pair jointly"]
    F --> G["Refit that pair on the whole outer training part"]
    G --> S["Score once on the held-out fold"]
    H --> S
```

```python
import numpy as np

GAMMAS = [0.01, 0.1, 1, 10, 100]
CS = [0.1, 1, 10]

def moons(n, noise, seed):
    rng = np.random.default_rng(seed)
    half = n // 2
    t = rng.uniform(0, np.pi, size=n)
    X = np.column_stack([np.cos(t), np.sin(t)])
    X[half:] = np.column_stack([1 - np.cos(t[half:]), 0.5 - np.sin(t[half:])])
    X += rng.normal(0, noise, size=X.shape)
    y = np.where(np.arange(n) < half, -1, 1)
    return X, y

def rbf(A, B, gamma):
    d2 = ((A[:, None, :] - B[None, :, :]) ** 2).sum(axis=2)
    return np.exp(-gamma * d2)

def fit_dual(K, y, C, max_epochs=1000, tol=1e-3):
    alpha = np.zeros(len(y))
    f = np.zeros(len(y))                      # current scores on training rows
    for _ in range(max_epochs):
        biggest = 0.0
        for i in range(len(y)):
            new = min(max(alpha[i] + (1 - y[i] * f[i]) / K[i, i], 0.0), C)
            step = new - alpha[i]
            f += step * y[i] * K[:, i]
            alpha[i] = new
            biggest = max(biggest, abs(step))
        if biggest < tol:
            break
    return alpha

def fit_score(Xtr, ytr, Xte, yte, gamma, C):
    mean, std = Xtr.mean(axis=0), Xtr.std(axis=0)   # training rows only
    Ztr, Zte = (Xtr - mean) / std, (Xte - mean) / std
    alpha = fit_dual(rbf(Ztr, Ztr, gamma), ytr, C)
    scores = rbf(Zte, Ztr, gamma) @ (alpha * ytr)
    return np.mean(np.where(scores >= 0, 1, -1) == yte)

def stratified_folds(y, k, seed):
    rng = np.random.default_rng(seed)
    fold = np.empty(len(y), dtype=int)
    for label in np.unique(y):
        idx = rng.permutation(np.where(y == label)[0])
        fold[idx] = np.arange(len(idx)) % k
    return fold

def joint_search(X, y, seed):
    fold = stratified_folds(y, 4, seed)
    table = np.array([[np.mean([fit_score(X[fold != v], y[fold != v],
                                          X[fold == v], y[fold == v], g, C)
                                for v in range(4)])
                       for g in GAMMAS] for C in CS])
    i, j = np.unravel_index(np.argmax(table), table.shape)   # first max wins ties
    return GAMMAS[j], CS[i], table

def nested_cv(X, y):
    outer = stratified_folds(y, 5, seed=1)
    rows = []
    for o in range(5):
        dev, held = outer != o, outer == o
        g, C, table = joint_search(X[dev], y[dev], seed=2)
        rows.append((g, C, table.max(), fit_score(X[dev], y[dev], X[held], y[held], g, C)))
    return rows

assert np.allclose(rbf(np.zeros((1, 2)), np.ones((1, 2)), 0.5), np.exp(-1.0))

X, y = moons(160, 0.35, seed=0)
results = nested_cv(X, y)
for row in results:
    print("gamma=%g C=%g inner=%.3f outer=%.3f" % row)
rows = np.array(results)
print("mean inner %.3f  mean outer %.3f  sd %.3f" % (rows[:, 2].mean(), rows[:, 3].mean(), rows[:, 3].std(ddof=1)))
g, C, table = joint_search(X, y, seed=2)
print(np.round(table, 3)); print("final", g, C)

# Teaching experiments only: a large fresh sample that real projects do not have
Xn, yn = moons(4000, 0.35, seed=99)
print("gamma train fresh (C=10)")
for gm in [0.01, 0.1, 1, 10, 100, 1000, 10000]:
    print(gm, round(fit_score(X, y, X, y, gm, 10), 3), round(fit_score(X, y, Xn, yn, gm, 10), 3))
for d in [0, 2, 10, 50]:
    rng = np.random.default_rng(5)
    A = np.hstack([X, rng.normal(size=(len(X), d))])
    B = np.hstack([Xn, rng.normal(size=(len(Xn), d))])
    gg, CC, _ = joint_search(A, y, seed=2)
    print(d, "frozen", round(fit_score(A, y, B, yn, g, C), 3), "retuned", gg, CC, round(fit_score(A, y, B, yn, gg, CC), 3))
```

#### Read the nested result honestly

| Outer fold | chosen $\gamma$, $C$ | best inner score | outer score |
| --- | --- | --- | --- |
| 1 | 10, 0.1 | 0.898 | 0.812 |
| 2 | 10, 0.1 | 0.914 | 0.875 |
| 3 | 0.01, 0.1 | 0.828 | 0.906 |
| 4 | 1, 10 | 0.875 | 0.844 |
| 5 | 0.01, 0.1 | 0.844 | 0.844 |
| **mean** |  | **0.872** | **0.856** |

- **Report 0.856** (fold-to-fold standard deviation 0.036) as the estimate for the procedure. The inner mean is selection-optimistic.
- The chosen pair varies between folds. With this little data, several pairs score similarly, so do not claim one "true" $\gamma$.
- To build the final model, run the joint search on all development data, then refit. Open the sealed test set once.

Before trusting a score, check solver convergence. Over this grid, the largest KKT violation measured in a separate check was about 0.017. A side run on less noisy moons with $C=100$ stopped at 300 passes, far from converged, and scored 0.79 instead of 0.85. That looked like a tuning effect but was a solver failure.

#### Faded step: one setting at a time

The final joint search printed this table of cross-validation scores:

| $C$ \ $\gamma$ | 0.01 | 0.1 | 1 | 10 | 100 |
| --- | --- | --- | --- | --- | --- |
| 0.1 | .850 | .850 | .831 | .862 | .825 |
| 1 | .838 | .838 | .838 | .856 | .825 |
| 10 | .838 | .825 | **.894** | .812 | .825 |

> [!question] Where does the shortcut stop?  
> Fix $C=0.1$ and pick the best $\gamma$. Then fix that $\gamma$ and pick the best $C$. What do you get?

> [!check]- Answer & Why  
> Row $C=0.1$ picks $\gamma=10$ (0.862). Column $\gamma=10$ then keeps $C=0.1$. The shortcut stops at 0.862 and never visits $(\gamma=1, C=10)$, which scores 0.894. The good value of each setting depends on the other.
>
> On the fresh sample the pairs score 0.866 and 0.881, in the same order. The gap is small, and a shortcut will not always fail. It simply cannot guarantee that it has found the best pair in the grid.

#### Misconception 2: "A more flexible kernel always generalizes better"

At $C=10$:

| $\gamma$ | 0.01 | 0.1 | 1 | 10 | 100 | 10000 |
| --- | --- | --- | --- | --- | --- | --- |
| training | .838 | .844 | .906 | .975 | 1.000 | 1.000 |
| fresh | .828 | .833 | **.881** | .822 | .833 | .770 |

Training accuracy rises with $\gamma$. Fresh accuracy does not. Flexibility lowers some bias but can add more variance than it removes.

#### Where the model breaks

**Feature scale.** At $\gamma=1, C=10$, multiplying the second feature by 1000 *without standardization* drops fresh accuracy from 0.881 to 0.669. The large feature dominates every distance. With standardization it stays at 0.881. Always fit the mean and standard deviation on training rows only.

**Irrelevant features.** Adding pure-noise columns gave:

| noise columns | 0 | 2 | 10 | 50 |
| --- | --- | --- | --- | --- |
| $\gamma=1, C=10$ kept | .881 | .794 | .730 | .618 |
| retuned | .881 | .826 | .830 | .765 |

Every noise column adds to the squared distance, so useful differences get drowned. Retuning helps, mostly by lowering $\gamma$, but does not recover the lost accuracy. After standardization, typical squared distances grow with the number of features, so $1/(\text{number of features})$ is a sensible **centre** for a $\gamma$ grid, not an answer.

#### See the shapes

Before running this, predict the picture for $\gamma=0.01$, $1$ and $100$. Then append it to the script and change `gamma`. It needs `matplotlib`.

```python
import matplotlib.pyplot as plt

gamma, C = 1, 10
Z = (X - X.mean(axis=0)) / X.std(axis=0)   # a picture only, not an evaluation
alpha = fit_dual(rbf(Z, Z, gamma), y, C)
a, b = np.meshgrid(np.linspace(-2.5, 2.5, 150), np.linspace(-2.5, 2.5, 150))
grid = np.column_stack([a.ravel(), b.ravel()])
scores = (rbf(grid, Z, gamma) @ (alpha * y)).reshape(a.shape)
plt.contour(a, b, scores, levels=[0])
plt.scatter(Z[:, 0], Z[:, 1], c=y)
plt.title(f"gamma={gamma}, C={C}")
plt.show()
```

### Exit Check (Production & Transfer)

Answer on paper before opening each key.

> [!question] 1. Derive it  
> Two points: $x_1=-1$ with $y_1=-1$, and $x_2=+1$ with $y_2=+1$. Using symmetry, find the optimal $\alpha$ for any $\gamma$ and $C$. What happens to the required $C$ as $\gamma\to 0$?

> [!check]- Answer & Why  
> The squared distance is 4, so $k=e^{-4\gamma}$. With $\alpha_1=\alpha_2=\alpha$, each margin is $\alpha(1-k)$, hence
>
> $$
> \alpha=\min\!\left(C,\ \frac{1}{1-e^{-4\gamma}}\right)
> $$
>
> As $\gamma\to0$, $k\to1$ and the required value grows without limit (about $1/(4\gamma)$). The two points look almost identical to a very wide bump, so large weights are needed to tell them apart.

> [!question] 2. Explain it  
> A colleague says: "$\gamma=1000$, $C=1000$ gets 100% on the data, so it is our best model." Give the causal chain that shows why this does not follow.

> [!check]- Answer & Why  
> A huge $\gamma$ makes each bump very narrow. Different training points then look unrelated, so each mostly explains only itself. A large $C$ allows whatever weight is needed. A perfect training score is therefore possible even with noisy labels, and it says little about new points. The claim needs performance on data not used to fit or choose, obtained by nested CV and then one look at the sealed test set.

> [!question] 3. Transfer it  
> You predict machine faults from temperature (°C), pressure (pascals) and 40 other sensor channels of unknown value. Each machine contributes many rows, and the model must work on **new machines**. Design the tuning and evaluation.

> [!check]- Answer & Why
>
> - **Split by machine** in the sealed test set, outer folds and inner folds. Otherwise rows from one machine sit on both sides (group leakage).
> - **Standardize inside each training fold.** Otherwise the units set the distances, or validation statistics leak in.
> - **Search $\gamma$ and $C$ jointly** on a factor-of-10 grid. With 42 features, centre $\gamma$ near $1/42\approx0.02$.
> - **Treat irrelevant channels as a risk.** Any channel selection must happen inside the training folds.
> - **Choose the metric from fault costs**, since faults are probably rare.
> - **Check convergence**, and widen the grid if the best pair sits on an edge.
> - **Report the outer score**, refit on all development data, and open the test set once. Also compare against a baseline and a linear SVM.

### Retention Anchors

**Core primitives**

- $K(x,z)=e^{-\gamma\lVert x-z\rVert^2}$ is similarity that fades with distance.
- Large $\gamma$ means short reach. $C$ caps each point's weight.

**Causal edges**

- $\gamma$ up → more local influence → training fit can improve → variance risk rises.
- $\gamma$ changes how similar points look → the effect of a given $C$ changes → search both **jointly**.
- Choosing on validation scores → optimism → estimate the whole procedure with **nested CV**.

**Boundary conditions**

- Feature scale changes what "near" means, so standardize fold-locally.
- Many irrelevant features weaken the meaning of distance.
- A narrow bump can memorise, and far from all data it has almost no evidence.
- An unconverged solver can imitate a tuning effect.

**One sentence to keep:** *Predict from reach ($\gamma$) and weight cap ($C$), tune the two together, and report only what the tuning never saw.*
