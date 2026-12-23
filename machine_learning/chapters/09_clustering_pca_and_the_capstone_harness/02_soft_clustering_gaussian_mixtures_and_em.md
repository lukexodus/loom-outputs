## Soft Clustering: Gaussian Mixtures and EM

### Advance Organizer

**Position.** Chapter 9, unit 61 of 65. k-Means gave every point exactly one cluster. This unit lets a point belong partly to several, which is called **soft clustering**.

**Problem solved.** A help desk logs call durations. There are two kinds of call, quick resets and longer faults, but nobody recorded which was which. You want each kind's typical duration, spread and share of calls, plus how plausible each kind is for every call.

**Refreshers on prerequisites**

| Prerequisite | One-sentence refresher |
| --- | --- |
| Probability and conditioning | Bayes' rule turns "how likely is this data if the kind is $k$" into "how likely is kind $k$ given this data". |
| Random variables | A Gaussian density is a bell curve set by a mean $\mu$ (centre) and a variance $\sigma^2$ (squared spread). |
| Least squares as maximum likelihood | Under Gaussian noise, the parameters that make the data most likely are those that minimise squared error. |
| k-Means | It alternates between assigning points to the nearest centre and moving each centre to its points' mean, and its objective never increases. |

> [!question] Entry Prediction  
> Call durations are $\{1, 2, 4, 6\}$ minutes, with starting centres at $2$ and $5$. k-Means would give $\{1,2\}$ to the left centre and move it to $1.5$.  
> Suppose instead every point gives **part** of itself to **both** centres, with nearer centres getting more. Will the new left centre be below $1.5$, exactly $1.5$, or above it? Write down your reason.

> [!check]- Answer & Why  
> **Above $1.5$** (it comes out at about $2.22$). Points $4$ and $6$ now send a fraction of themselves to the left centre, and that pulls it rightward. For the same reason the right centre lands below $5$, at about $4.46$. The worked example computes both.

### Concrete-to-Abstract Model

#### The story that generates the data

Imagine each call is produced in two steps. First, a kind $k$ is picked with probability $\pi_k$. Second, a duration is drawn from that kind's bell curve. You see the duration, but the kind is hidden.

```mermaid
flowchart LR
    W["Shares of each kind"] --> Z["Hidden kind k"]
    Z --> X["Observed duration x"]
    P["Mean and variance of kind k"] --> X
    X -. "Bayes rule runs backwards" .-> Z
```

A **mixture model** is this story written as a density. A call can arise from kind 1 **or** kind 2, so the two routes add:

$$
p(x)=\sum_{k=1}^{K}\pi_k\,g_k(x),\qquad g_k(x)=\frac{1}{\sqrt{2\pi\sigma_k^2}}\exp\!\left(-\frac{(x-\mu_k)^2}{2\sigma_k^2}\right)
$$

| Symbol | Name | Meaning |
| --- | --- | --- |
| $K$ | number of components | how many kinds you assume (you choose it) |
| $g_k$ | component $k$ | the bell curve of kind $k$ |
| $\pi_k$ | mixing weight | share of kind $k$; all $\pi_k\ge 0$ and they sum to 1 |
| $\pi$ (no subscript) | the constant | $3.14159\ldots$, unrelated to $\pi_k$ |
| $\theta$ | parameters | all the $\pi_k,\mu_k,\sigma_k^2$ together |

A Gaussian allows negative values and durations cannot be negative, so this is an approximation.

#### Responsibility: Bayes' rule on the hidden kind

The **responsibility** $r_{ik}$ is the probability, under the current parameters, that point $x_i$ came from component $k$:

$$
r_{ik}=\frac{\pi_k\,g_k(x_i)}{\sum_{j}\pi_j\,g_j(x_i)}
$$

Here $\pi_k$ is the **prior** (belief before seeing the duration), $g_k(x_i)$ is how well kind $k$ explains it, and the denominator is $p(x_i)$. Each point's responsibilities sum to 1.

#### The chicken-and-egg loop

- If you knew each point's kind, you could fit each bell curve separately by maximum likelihood.
- If you knew the bell curves, Bayes' rule would tell you about each point's kind.

**Expectation-maximization (EM)** alternates between the two. The **E step** computes responsibilities with $\theta$ fixed. The **M step** updates $\theta$ with responsibilities fixed.

```mermaid
flowchart TD
    I["Initial parameters"] --> E["E step: responsibilities via Bayes rule"]
    E --> L["Record log-likelihood"]
    L --> C{"Gain below tolerance?"}
    C -- "no" --> M["M step: weighted shares, means, variances"]
    M --> E
    C -- "yes" --> S["Stop"]
```

#### Deriving the M step

The goal is to maximise the log-likelihood $L(\theta)=\sum_i \ln\sum_k \pi_k g_k(x_i)$. The sum **inside** the logarithm stops the log from splitting it, so setting derivatives to zero gives equations tangled across components. EM instead maximises an easier score, with every $r_{ik}$ held fixed:

$$
Q(\theta)=\sum_i\sum_k r_{ik}\Big[\ln\pi_k-\tfrac12\ln(2\pi\sigma_k^2)-\frac{(x_i-\mu_k)^2}{2\sigma_k^2}\Big]
$$

Read it as a log-likelihood in which point $i$ counts as a fraction $r_{ik}$ of a point for component $k$. Define the **soft count** $N_k=\sum_i r_{ik}$.

**Mean.** Only the squared term contains $\mu_k$:

$$
\frac{\partial Q}{\partial\mu_k}=\sum_i r_{ik}\frac{x_i-\mu_k}{\sigma_k^2}=0\;\Rightarrow\;\mu_k=\frac{\sum_i r_{ik}x_i}{N_k}
$$

This is weighted least squares, the same link between Gaussians and squared error that you met in linear regression.

**Variance.** Write $v=\sigma_k^2$ and $s=\frac1{N_k}\sum_i r_{ik}(x_i-\mu_k)^2$:

$$
\frac{\partial Q}{\partial v}=\frac{N_k\,(s-v)}{2v^2}=0\;\Rightarrow\;\sigma_k^2=s
$$

$Q$ rises while $v<s$ and falls once $v>s$, so this is a maximum.

**Weights.** Maximise $\sum_k N_k\ln\pi_k$ subject to $\sum_k\pi_k=1$. With a Lagrange multiplier $\lambda$, $N_k/\pi_k=\lambda$. Summing $N_k=\lambda\pi_k$ over $k$ gives $\lambda=n$, the number of points, so:

$$
\pi_k=\frac{N_k}{n}
$$

#### The invariant: the log-likelihood never falls

Primes mark the parameters after an M step. Let $a_{ik}=\dfrac{\pi'_k g'_k(x_i)}{\pi_k g_k(x_i)}$.

**Step 1.** By the definition of $r_{ik}$, the change for one point is $\ln\dfrac{p'(x_i)}{p(x_i)}=\ln\sum_k r_{ik}a_{ik}$.

**Step 2.** The log of a weighted average is at least the weighted average of the logs. To prove it, note that $\ln u\le u-1$ for $u>0$, because $u-1-\ln u$ has its minimum value $0$ at $u=1$. Let $m=\sum_k r_{ik}a_{ik}$ and apply this to $u=a_{ik}/m$:

$$
\sum_k r_{ik}\ln a_{ik}-\ln m\;\le\;\sum_k r_{ik}\frac{a_{ik}}{m}-1=0
$$

**Step 3.** Sum over all points:

$$
L(\theta')-L(\theta)\;\ge\;\sum_{i,k}r_{ik}\ln a_{ik}=Q(\theta')-Q(\theta)\;\ge\;0
$$

The last inequality holds because the M step maximised $Q$. $\blacksquare$

As with k-means, two alternating steps each move in the safe direction. The guarantee does **not** say EM finds the best possible $\theta$. Different starting points can end at different answers.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one full EM iteration

Data are $\{1,2,4,6\}$. Start with $\pi=(0.5,0.5)$, $\mu=(2,5)$, $\sigma^2=(4,4)$.

**E step.** Weights and variances are equal, so the constants in front cancel. Compute $e_k=\exp(-(x-\mu_k)^2/8)$, then $r_1=e_1/(e_1+e_2)$. *Why:* Bayes' rule only needs the two routes relative to each other.

| $x$ | $e_1$ | $e_2$ | $r_1$ | $r_2$ |
| --- | --- | --- | --- | --- |
| 1 | 0.882 | 0.135 | 0.867 | 0.133 |
| 2 | 1.000 | 0.325 | 0.755 | 0.245 |
| 4 | 0.607 | 0.882 | 0.407 | 0.593 |
| 6 | 0.135 | 0.882 | 0.133 | 0.867 |

**Starting score.** For the log-likelihood the constant matters: $p(x)=0.5\cdot\frac{1}{\sqrt{8\pi}}(e_1+e_2)$. This gives $p=(0.102,0.132,0.149,0.102)$ and $L=\sum\ln p=-8.506$.

**M step: soft counts and weights.** $N_1=2.162$ and $N_2=1.838$, so $\pi=(0.541,0.459)$. *Why:* component 1 now owns slightly more than half of the data.

**M step: means.** *Why:* each point pulls in proportion to its responsibility.

$$
\mu_1=\frac{0.867(1)+0.755(2)+0.407(4)+0.133(6)}{2.162}=\frac{4.804}{2.162}=2.222,\qquad\mu_2=\frac{8.196}{1.838}=4.460
$$

**M step: variances**, using the **new** means. *Why:* the derivation maximised over mean and variance together.

$$
\sigma_1^2=\frac{0.867(1.493)+0.755(0.049)+0.407(3.161)+0.133(14.275)}{2.162}=2.089,\qquad\sigma_2^2=2.860
$$

**Check.** The new parameters give $L=-8.143$, which is higher than $-8.506$, as the proof requires.

#### Faded step 1: an E step

> [!question] Your turn  
> $\pi=(0.8,0.2)$, $\mu=(0,4)$, $\sigma^2=(1,1)$. Find both responsibilities for $x=2$.

> [!check]- Answer & Why  
> **$(0.8,\;0.2)$.** The point is equally far from both means and the variances match, so $g_1(2)=g_2(2)$ and they cancel. Only the prior is left. k-Means would call this a tie, while a mixture also uses how common each kind is.

#### Faded step 2: an M step

> [!question] Your turn  
> Data are $\{0,2,6\}$, with $r_{i1}=(0.9,0.6,0.1)$ and $r_{i2}=1-r_{i1}$. Compute $N_k,\pi_k,\mu_k,\sigma_k^2$.

> [!check]- Answer & Why
>
|  | $N_k$ | $\pi_k$ | $\mu_k$ | $\sigma_k^2$ |
| --- | --- | --- | --- | --- |
| component 1 | 1.6 | 0.533 | 1.125 | 2.484 |
| component 2 | 1.4 | 0.467 | 4.429 | 4.673 |
>
> Divide by the **soft count** $N_k$, not by 3. The mean is a weighted average, so its denominator is the total weight.

#### Code: spherical components in $d$ dimensions

A **spherical** component has one variance shared by all $d$ features: the same spread in every direction (circles in 2-D). Treating the features as independent within a component, multiply $d$ one-dimensional bell curves:

$$
g_k(x)=(2\pi\sigma_k^2)^{-d/2}\exp\!\left(-\frac{\lVert x-\mu_k\rVert^2}{2\sigma_k^2}\right)
$$

The E step works in logs. It subtracts each row's largest value before exponentiating (the "log-sum-exp" trick), so tiny densities do not all round to zero.

```python
import numpy as np

def log_joint(X, pi, mu, var):                      # X (n,d), mu (K,d), pi and var (K,)
    d = X.shape[1]
    sq = ((X[:, None, :] - mu[None, :, :]) ** 2).sum(axis=2)          # (n,K)
    return np.log(pi) - 0.5 * d * np.log(2 * np.pi * var) - sq / (2 * var)

def e_step(X, pi, mu, var):
    lj = log_joint(X, pi, mu, var)
    top = lj.max(axis=1, keepdims=True)
    log_px = top + np.log(np.exp(lj - top).sum(axis=1, keepdims=True))
    return np.exp(lj - log_px), log_px.sum()        # responsibilities, L
```

> [!question] Faded code  
> Fill in `var`. It needs the right divisor for $d$ features and a **variance floor** (a smallest allowed value, explained under boundary conditions).
>
> 
>
```python
def m_step(X, r, floor):
    n, d = X.shape
    N = r.sum(axis=0)
    assert N.min() > 0, "empty component"
    mu = (r.T @ X) / N[:, None]
    sq = ((X[:, None, :] - mu[None, :, :]) ** 2).sum(axis=2)
    var = ...
    return N / n, mu, var
```

> [!check]- Answer & Why
>
> 
>
```python
    var = np.maximum((r * sq).sum(axis=0) / (d * N), floor)
```
>
> `sq` adds squared differences over $d$ features, but `var` is the spread **per feature**, hence `d * N`. Forgetting `d` makes variances $d$ times too large.
>
> The floor keeps the guarantee: $Q$ rises up to $v=s$ and falls afterwards, so the best allowed value is $\max(s,\text{floor})$. This needs the starting variances to respect the floor too.

The fitting loop starts from k-means++ centres and **asserts** the invariant on every iteration. The tolerance allows for floating-point round-off.

```python
def init_centres(X, K, rng):                         # k-means++ seeding
    centres = [X[rng.integers(len(X))]]
    for _ in range(K - 1):
        d2 = ((X[:, None, :] - np.array(centres)[None]) ** 2).sum(axis=2).min(axis=1)
        centres.append(X[rng.choice(len(X), p=d2 / d2.sum())])
    return np.array(centres)

def fit(X, K, rng, floor=1e-2, iters=500):
    pi = np.full(K, 1 / K)
    mu = init_centres(X, K, rng)
    var = np.full(K, max(X.var(axis=0).mean(), floor))
    history = []
    for _ in range(iters):
        r, ll = e_step(X, pi, mu, var)
        if history:
            assert ll >= history[-1] - 1e-8, "log-likelihood fell"
        history.append(ll)
        if len(history) > 1 and history[-1] - history[-2] < 1e-8:
            break
        pi, mu, var = m_step(X, r, floor)
    return pi, mu, var, history
```

#### Misconception 1: "Responsibilities are hard assignments"

They are not. The point $x=4$ had $r=(0.41,0.59)$, so it helped move **both** means.

| Update rule | Left mean | Right mean |
| --- | --- | --- |
| Hard: each point goes to one centre | 1.500 | 5.000 |
| Soft: each point is split | 2.222 | 4.460 |

Hard assignment appears only as a limit. With equal weights and a shared variance shrinking towards 0, the nearest mean's responsibility approaches 1 (ties aside), and EM behaves like k-means.

A responsibility of $0.59$ is also a probability **according to the fitted model**. If the model is wrong, that number can be wrong too.

#### Misconception 2: "Higher likelihood from more components means a better model"

Take the best $K$-component model, copy one component, and give each copy half its weight. The density is unchanged. So the best achievable **training** likelihood with $K+1$ components is never lower than with $K$, whether or not the extra component reflects anything real.

This experiment draws data from **three** groups, fits on 60 points and scores 600 held-out points. It keeps the best of 20 starts by training score.

```python
def sample(n, rng):
    centres = np.array([[0.0, 0.0], [4.0, 0.0], [2.0, 3.5]])
    z = rng.integers(3, size=n)
    return centres[z] + rng.normal(size=(n, 2))

rng = np.random.default_rng(0)
X_train, X_val = sample(60, rng), sample(600, rng)
for K in [1, 2, 3, 5, 8, 12]:
    runs = [fit(X_train, K, rng) for _ in range(20)]
    pi, mu, var, h = max(runs, key=lambda run: run[3][-1])
    val = e_step(X_val, pi, mu, var)[1]
    print(f"K={K:2d} train={h[-1]/len(X_train):.3f} val={val/len(X_val):.3f} "
          f"min_var={var.min():.3f}")
```

| $K$ | Train $L$ per point | Held-out $L$ per point | Smallest variance |
| --- | --- | --- | --- |
| 1 | -4.089 | -4.135 | 3.495 |
| 2 | -3.976 | -4.076 | 0.673 |
| 3 | -3.770 | **-3.865** | 0.810 |
| 5 | -3.610 | -4.069 | 0.010 (at floor) |
| 8 | -3.435 | -4.228 | 0.010 (at floor) |
| 12 | -3.259 | -4.383 | 0.010 (at floor) |

Training score keeps rising while held-out score peaks and then falls: overfitting. This is one seeded dataset, so it does not show that held-out scores always peak at the true number. If you use held-out data to pick $K$, keep a separate untouched test set for the final report.

#### Boundary condition: collapse

Put component 1's mean exactly on the point $x=1$ and shrink its standard deviation $\sigma_1$. Component 2 stays broad ($\mu=4$, $\sigma^2=4$), with equal weights, so it still covers the other points.

| $\sigma_1$ | $L$ |
| --- | --- |
| $1$ | -8.26 |
| $10^{-3}$ | -2.62 |
| $10^{-6}$ | 4.29 |
| $10^{-12}$ | 18.10 |

The density at $x=1$ grows like $1/\sigma_1$, so **$L$ has no upper limit**. A huge likelihood here means one point has been memorised. (Densities can exceed 1, so a positive $L$ is legal.)

The variance floor prevents this. It has squared data units, so choose it relative to your feature scale.

#### Other places the model breaks

| Situation | Consequence | Response |
| --- | --- | --- |
| Features on very different scales | One shared variance fits badly, and large-scale features dominate | Standardize using training data only |
| Elongated or curved groups | One group may be split across several circles | Do not read components as real categories |
| Poor start | EM settles on a worse solution | Use several starts at the same $K$ and floor |
| Component order | "Component 1" may mean a different group on another run | Match components by their parameters |

### Exit Check (Production & Transfer)

Answer all four before opening any key.

> [!question] 1. Causal explanation  
> In your own words, why can one exact EM iteration not lower $L$?

> [!check]- Answer & Why  
> The E step sets responsibilities from the current parameters. With those weights, the gain in $L$ is **at least** the gain in $Q$, because the log of a weighted average is at least the average of the logs. The M step chooses parameters that do not lower $Q$. So the gain in $L$ is at least zero. An answer that only says "each step maximises the likelihood" is incomplete: the M step maximises $Q$, not $L$ directly.

> [!question] 2. Transfer: diagnose a run  
> A colleague fits sensor readings. $L$ jumps sharply, one component has variance $10^{-12}$ and weight close to $1/n$, and they report "a much better model". What happened, and what would you change?

> [!check]- Answer & Why  
> That component has **collapsed** onto about one point ($\pi_k\approx1/n$ means a soft count near 1). The gain comes from a density spike, which says nothing about new readings. Add a variance floor suited to the data's scale, rerun with several starts, and compare models on held-out data. Repeated identical readings can cause the same collapse with a larger weight.

> [!question] 3. Unassisted computation  
> Component A has $\mu=0,\sigma^2=1$. Component B has $\mu=4,\sigma^2=9$. Weights are equal. Which is more responsible for $x=-3$, and by how much? The mean of A is closer.

> [!check]- Answer & Why  
> Dropping shared constants, $\ln g_A=-\tfrac12\ln1-\tfrac{9}{2}=-4.50$ and $\ln g_B=-\tfrac12\ln 9-\tfrac{49}{18}=-3.82$. So $r_A=0.336$ and $r_B=0.664$.
>
> **B wins despite the farther mean.** Its wider spread makes a value 7 units away less surprising than 3 units is for the narrow A. Keep the $-\tfrac12\ln\sigma^2$ term: it is what charges B for spreading its probability thinly.

> [!question] 4. Unassisted production  
> From a blank file, write `e_step` and `m_step`. Then change the E step so each row of `r` is 1 for its largest entry and 0 elsewhere. Must your "never falls" assert on the mixture $L$ still hold?

> [!check]- Answer & Why  
> **Check your original code first:** every row of `r` sums to 1, the soft counts sum to $n$, and the worked example gives $L$ going from $-8.506$ to $-8.143$.
>
> **With hard rows, the guarantee is gone.** Step 1 of the proof used $r_{ik}$ equal to the Bayes responsibility. With 0/1 values, a gain in $Q$ no longer guarantees a gain in the mixture $L$. A particular run may still rise, but that does not prove it must.

### Retention Anchors

**Core primitives**

- **Mixture:** $p(x)=\sum_k\pi_k g_k(x)$, meaning "pick a hidden kind, then draw from it".
- **Responsibility:** prior times fit, divided by the total over components.
- **Updates:** $N_k=\sum_i r_{ik}$, $\pi_k=N_k/n$, $\mu_k$ is the weighted mean, $\sigma_k^2$ is the weighted mean squared distance divided by $d$.

**Causal edges**

- Current parameters → responsibilities → weighted fits → new parameters.
- Exact E step + M step that does not lower $Q$ → $L$ does not fall.
- More components → more flexibility → training score can rise while held-out score falls.

**Boundary conditions**

- No variance floor → a component can collapse and $L$ can grow without limit.
- Never falling is not the same as reaching the global best.
- Responsibilities are only as trustworthy as the model and its $K$.
