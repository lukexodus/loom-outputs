## Choosing k and Doubting Clusters

### Advance Organizer

In ch09.it01 you built **k-means**. It alternates between assigning each point to its nearest **centroid** (a group's mean point) and moving each centroid to the mean of its group. You had to supply $k$, the number of groups.

This unit asks two questions:

1. **Which $k$?**
2. **Should you believe the groups at all?**

Clustering is **unsupervised**, meaning there is no target $y$ to check answers against. You only have **internal scores**: numbers computed from the data and the group labels, with no outside truth. You will use three:

| Tool | Question it answers |
| --- | --- |
| Elbow heuristic | Where do extra groups stop shrinking the within-group error much? |
| Silhouette score | Is each point closer to its own group than to the next one? |
| Stability across resamples | Do I get the same groups if the data changes a little? |

> [!question] Entry Prediction  
> Take eight evenly spaced points, $1,2,\dots,8$. There are no gaps and no clumps. You run k-means for $k=1,2,3,4$.
>
> 1. Will the error curve show a sharp bend at some $k$?
> 2. A score from $-1$ to $1$ measures how well separated the groups are. For $k=2$, will it be near $0$ or above $0.5$?

> [!check]- Answer & Why  
> There **is** a sharp bend at $k=2$, and the score is about $0.54$. Cutting any evenly filled stretch into pieces shrinks distances to the centres, and the first cut helps most. Both results come from geometry and from the act of cutting. Neither shows that two groups exist. You will verify both numbers below.

---

### Intuition to Formalism

#### Concrete scenario: six customers

A shop records monthly visits for six customers: $1, 2, 3, 9, 10, 11$.

A **partition** is a split of the points into non-overlapping groups. Recall the k-means objective $J$, the within-cluster sum of squares: square each point's distance to its group mean, then add.

| $k$ | A best partition | $J$ | Drop in $J$ |
| --- | --- | --- | --- |
| 1 | {1,2,3,9,10,11} | 100 |  |
| 2 | {1,2,3} {9,10,11} | 4 | 96 |
| 3 | {1,2,3} {9} {10,11} | 2.5 | 1.5 |
| 4 | {1,2} {3} {9} {10,11} | 1 | 1.5 |

The **elbow heuristic** says to plot $J$ against $k$ and pick the $k$ where the curve bends from steep to flat. A *heuristic* is a rule of thumb with no guarantee. Here the bend is at $k=2$.

#### Silhouette: worked example

The elbow judges the whole curve by eye. The silhouette gives each point a number. For point $i$:

- $a(i)$ is the mean distance to the **other** points in its own group ("how close am I to my group?").
- $b(i)$ is the mean distance to the points of the **nearest other** group. Compute the mean for each other group and keep the smallest.

$$
s(i)=\frac{b(i)-a(i)}{\max\big(a(i),\,b(i)\big)}
$$

These are plain distances, not squared. A point alone in its group has no $a(i)$, so by convention $s(i)=0$. The **silhouette score** of a partition is the mean of all $s(i)$.

**Step 1, $k=2$, point 1.** Its group mates are 2 and 3, so $a=(1+2)/2=1.5$. The other group is 9, 10, 11, so $b=(8+9+10)/3=9$. Then $s=(9-1.5)/9=0.83$.

**Step 2, repeat.** The right-hand group mirrors the left.

| Point | $a$ | $b$ | $s$ |
| --- | --- | --- | --- |
| 1 (and 11) | 1.5 | 9 | 0.83 |
| 2 (and 10) | 1 | 8 | 0.88 |
| 3 (and 9) | 1.5 | 7 | 0.79 |

**Step 3, average:** $(0.833+0.875+0.786)/3 = 0.83$.

**Step 4, compare with $k=3$**, using {1,2,3} {9} {10,11}:

| Point | $a$ | $b$ | $s$ | Why |
| --- | --- | --- | --- | --- |
| 1 | 1.5 | 8 | 0.81 | nearest other group is {9} |
| 2 | 1 | 7 | 0.86 |  |
| 3 | 1.5 | 6 | 0.75 |  |
| 9 | none |  | 0 | alone |
| 10 | 1 | 1 | 0 | equally close to 9 and to 11 |
| 11 | 1 | 2 | 0.50 |  |

The mean is $0.49$. Splitting a tight group put points 10 and 11 right next to a rival group. The silhouette prefers $k=2$. (Other $k=3$ splits tie on $J=2.5$, and they also score $0.49$.)

> [!question] Faded Example  
> Visits are $1, 3, 8, 10, 12$, split as {1,3} {8,10,12}.
>
| Point | $a$ | $b$ | $s$ |
| --- | --- | --- | --- |
| 1 | 2 | 9 | 0.78 |
| 3 | 2 | 7 | 0.71 |
| 8 | **?** | **?** | **?** |
| 10 | 2 | 8 | 0.75 |
| 12 | 3 | 10 | 0.70 |
>
> Fill in point 8 and the mean score. Why is point 8 the weakest?

> [!check]- Answer & Why  
> $a=(2+4)/2=3$ and $b=(7+5)/2=6$, so $s=(6-3)/6=0.50$. The mean is $(0.778+0.714+0.50+0.75+0.70)/5=0.69$. Point 8 sits on the edge of its group facing the other group, so its $a$ is large and its $b$ is small.

---

#### Stability: change the data, watch the groups

A group worth naming should not vanish when a few rows change. Use **bootstrap resampling** (from ch06.it06): draw $n$ rows with replacement.

```mermaid
flowchart TD
    A["All n points"] --> B["Fit k-means: reference labels"]
    A --> C["Draw n rows with replacement"]
    C --> D["Fit k-means on the resample: new centroids"]
    D --> E["Label ALL n original points by nearest new centroid"]
    B --> F["Compare the two labelings pair by pair"]
    E --> F
    F --> G["Repeat B times, report mean and spread"]
    G -.-> C
```

You cannot compare labels directly, because "group 0" in one run may be "group 1" in the next. Compare **pairs** instead. For every pair of points, ask whether both labelings agree on "together" or "apart". The fraction that agree is the **pair agreement** (also called the Rand index).

**Worked trace on $1,\dots,8$.**

1. The reference split is {1,2,3,4} {5,6,7,8}.
2. One resample is $1,2,4,5,5,6,7,8$.
3. Its best split is {1,2} {4,5,5,6,7,8}, with centroids $1.5$ and $5.83$.
4. The boundary is halfway, at $3.67$. The original points become {1,2,3} {4,5,6,7,8}.
5. Only point 4 moved. It forms 7 pairs, and all 7 flip. There are $8\times7/2=28$ pairs, so agreement is $21/28=0.75$.

One resample is noisy. Over 1,000 resamples the mean on this line is about $0.87$.

**Agreement does not start at zero.** Suppose two labelings are random and independent, with $k$ equal-sized groups. A pair is "together" in each with probability about $1/k$. So chance agreement is about

$$
\left(\tfrac1k\right)^2+\left(1-\tfrac1k\right)^2
$$

That is $0.50$ for $k=2$ and $0.56$ for $k=3$. Read every stability score against this floor.

#### The abstract rule

> Internal scores describe a **partition of this data under this distance**. The elbow reads how error falls, the silhouette reads separation, and stability reads repeatability. None of them reads whether the groups are real or useful.

---

### First-Principles Mechanism & Misconceptions

#### Why $J$ always falls

Take the best solution with $k$ centroids. Add one more centroid on a point that is not already a centroid. No point's nearest-centroid distance can grow, and that point's distance drops to zero. So the **best achievable** $J$ never rises as $k$ grows, and it reaches $0$ when every distinct point has its own centroid.

This is why "choose the $k$ with the smallest $J$" is useless. (An actual k-means run can stop at a local minimum, so your computed curve may wobble. Use several restarts.)

#### Misconception 1: "The elbow reveals the true number of clusters"

> [!question] Predict  
> For $1,\dots,8$, compute the drops in $J$ given $J = 42, 10, 4.5, 2$ for $k=1$ to $4$. Where is the elbow, and how many true groups are there?

> [!check]- Answer & Why  
> The drops are $32, 5.5, 2.5$, a textbook elbow at $k=2$. Yet the points are evenly spaced.

**Refute.** A clear bend appears with no gap anywhere in the data.

**Repair.** For an evenly filled line of length $L$ cut into $k$ equal pieces, each point's average squared distance to its piece's centre is $(L/k)^2/12$. So $J$ is proportional to $1/k^2$. Going from 1 to 2 removes about 75% of the error by arithmetic alone. An elbow says "extra groups help less from here". It does not say why.

#### Misconception 2: "The algorithm returned clusters, so the data has clusters"

**Predict.** You give k-means a uniformly filled rectangle and ask for 2 groups. Does it refuse, or report a weak result?

**Refute.** It never refuses. The assignment step gives every point a label whatever the data looks like. The rectangle is simply cut across the middle, and the experiment below shows that the cut is also highly repeatable.

**Repair.** Treat output as a *proposed* partition. Run the same scores on a **structureless control**: fake data with similar size and shape but no groups. A score is only informative if your data clearly beats the control. This echoes the null hypothesis of no difference. Choosing the control is your assumption about what "no groups" looks like.

#### Run the check yourself

```python
import numpy as np

def sqdist(X, C):                      # (n, k) squared distances
    return ((X[:, None, :] - C[None, :, :]) ** 2).sum(axis=2)

def kmeans(X, k, rng, restarts=10):
    best_J = np.inf
    for _ in range(restarts):
        C = X[[rng.integers(len(X))]]              # k-means++ start
        for _ in range(k - 1):
            d2 = sqdist(X, C).min(axis=1)
            C = np.vstack([C, X[rng.choice(len(X), p=d2 / d2.sum())]])
        for _ in range(100):
            z = sqdist(X, C).argmin(axis=1)
            new = np.array([X[z == j].mean(axis=0) if np.any(z == j) else C[j]
                            for j in range(k)])
            if np.allclose(new, C):
                break
            C = new
        J = sqdist(X, C).min(axis=1).sum()
        if J < best_J:
            best_J, best_C = J, C
    return best_J, best_C, sqdist(X, best_C).argmin(axis=1)

def silhouette(X, z):
    D = np.sqrt(sqdist(X, X))                      # plain distances
    s = np.zeros(len(X))                           # singletons stay 0
    for i in range(len(X)):
        own = z == z[i]
        if own.sum() > 1:
            a = D[i, own].sum() / (own.sum() - 1)  # self-distance is 0
            b = min(D[i, z == c].mean() for c in np.unique(z) if c != z[i])
            s[i] = (b - a) / max(a, b)
    return s.mean()

def pair_agreement(z1, z2):
    same1 = z1[:, None] == z1[None, :]
    same2 = z2[:, None] == z2[None, :]
    upper = np.triu_indices(len(z1), k=1)          # each pair once
    return (same1[upper] == same2[upper]).mean()

def stability(X, k, rng, B=100):
    ref = kmeans(X, k, rng)[2]
    scores = []
    for _ in range(B):
        rows = rng.integers(0, len(X), size=len(X))  # with replacement
        C = kmeans(X[rows], k, rng)[1]
        scores.append(pair_agreement(ref, sqdist(X, C).argmin(axis=1)))
    return np.mean(scores), np.percentile(scores, 10)

def make(shape, rng, n=300):
    u, v = rng.random(n), rng.random(n)
    angle = 2 * np.pi * v
    if shape == "blobs":
        centre = np.repeat([-3.0, 3.0], n // 2)
        return rng.normal(0, 1, (n, 2)) + np.c_[centre, np.zeros(n)]
    if shape == "disc":
        return np.sqrt(u)[:, None] * np.c_[np.cos(angle), np.sin(angle)]
    if shape == "strip":
        return np.c_[4 * u, v]
    if shape == "rings":
        r = np.repeat([1.0, 5.0], n // 2) + rng.normal(0, 0.1, n)
        return r[:, None] * np.c_[np.cos(angle), np.sin(angle)]

# self-check against the hand calculation
X_hand = np.array([[1], [2], [3], [9], [10], [11]], dtype=float)
assert np.isclose(silhouette(X_hand, np.array([0, 0, 0, 1, 1, 1])), 0.8313, atol=1e-4)

for shape in ["blobs", "disc", "strip", "rings"]:
    rng = np.random.default_rng(0)
    X = make(shape, rng)
    J = np.array([kmeans(X, k, rng)[0] for k in range(1, 7)])
    S = [silhouette(X, kmeans(X, k, rng)[2]) for k in range(2, 7)]
    print(shape)
    print("  J_k / J_1   :", np.round(J / J[0], 2))
    print("  silhouette  :", np.round(S, 2))
    for k in (2, 3):
        mean, p10 = stability(X, k, rng)
        print(f"  stability k={k}: mean {mean:.2f}, p10 {p10:.2f}")
    if shape == "rings":
        truth = np.repeat([0, 1], 150)
        print("  true rings silhouette:", round(silhouette(X, truth), 2))
        print("  k=2 vs true rings    :", round(pair_agreement(truth, kmeans(X, 2, rng)[2]), 2))
```

---

### Contrasting Cases

These results come from the script above (seed 0, NumPy 2.5.4). `p10` is the 10th percentile: 90% of resamples scored at least this high.

| Data (300 points) | Built-in groups | $J_2/J_1$, $J_3/J_1$ | Silhouette, $k=2$ | Stability, $k=2$: mean / p10 |
| --- | --- | --- | --- | --- |
| Two round blobs | 2 | 0.17, 0.14 | 0.71 | 1.00 / 1.00 |
| Uniform disc | none | 0.61, 0.37 | 0.37 | 0.84 / 0.58 |
| Uniform 4×1 strip | **none** | 0.29, 0.15 | 0.57 | **0.98 / 0.95** |
| Non-example: two rings | 2 | 0.69, 0.45 | 0.42 | 0.76 / 0.53 |

- **Blobs:** all three tools point to 2.
- **Disc:** there is no preferred direction to cut, so the boundary swings between resamples. The low p10 exposes this.
- **Strip:** there is a preferred cut (across the long side), so a structureless shape is **stable**. Stability rules out some fragile results. It does not certify real ones.
- **Rings:** the tools fail in the other direction. Real groups exist, but k-means cuts straight across them (pair agreement with the truth is $0.59$). The *true* ring labels score a silhouette of only $0.27$, while $k=6$ scores $0.60$. Both k-means and the silhouette favour compact groups.

**Reading the sign of $s(i)$.** For points $1,2,3,9$ split as {1,2} {3,9}, point 3 has $a=6$ and $b=1.5$, so $s=-0.75$. A negative value means the point is on average closer to another group than to its own.

**Where these tools break:**

- The silhouette needs $k\ge2$, so it can never answer "there is only one group".
- All three depend on distance. Changing a feature's units, or standardizing, can change the groups.
- Unstable results can come from the optimiser (poor local minima) as well as from the data.
- Usefulness needs an outside test, such as whether treating the groups differently improves an outcome measured on new customers.

---

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Explain why the best $J$ cannot rise when $k$ increases. Then explain why stability compares pairs of points and not group numbers.

> [!check]- Answer & Why  
> Keep the old centroids and add one more: every point can still use its old centroid, so no distance grows. Group numbers are arbitrary names, so two identical partitions can carry swapped numbers. "Are these two points together?" does not depend on the names.

> [!question] 2. Discrimination  
> A report on 300 customers with two features says: "Elbow at $k=2$, silhouette $0.55$, stability $0.97$. We have proven there are two customer types." What is wrong, and what two checks would you demand?

> [!check]- Answer & Why  
> A uniform 4×1 strip produces similar numbers with no types at all, so these scores cannot separate "two types" from "one stretched cloud". Demand (1) the same scores on a structureless control with similar ranges and shape, plus a scatter plot to look for a gap; and (2) an outside test of usefulness on information not used to form the groups. Even passing both supports the grouping without proving it.

> [!question] 3. Novel transfer  
> On songs described by audio features, stability is $0.72$ at $k=2$ and $0.70$ at $k=4$, with roughly equal group sizes. A colleague says the two are about equally stable. Do you agree?

> [!check]- Answer & Why  
> No. The chance floors are $0.50$ for $k=2$ and $(1/4)^2+(3/4)^2=0.625$ for $k=4$. The result at $k=2$ is $0.22$ above its floor, and the result at $k=4$ only $0.075$ above. Rescaled as $(\text{score}-\text{floor})/(1-\text{floor})$, they are $0.44$ and $0.20$. Raw agreement is not comparable across different $k$.

> [!question] 4. Spiral link (ch06.it06 and ch09.it01)  
> You try $k=2,\dots,8$, pick the highest silhouette, and report that number as evidence. What is the problem? Separately, how would you tell whether low stability comes from the optimiser or from the data?

> [!check]- Answer & Why  
> Reporting the maximum of seven tries is **selection optimism**: the winner is partly lucky. Report all seven, show the spread across resamples, and confirm the chosen $k$ on data not used to choose it. Run the same selection procedure on the control too. For the optimiser, raise the number of restarts. If stability improves, poor local minima from alternating minimization were contributing. If it stays low, the partition is sensitive to which rows you happened to sample.

---

### Retention Anchors

**Primitives**

- Elbow: the bend in $J$ against $k$.
- Silhouette: $s=(b-a)/\max(a,b)$, averaged over points, with singletons scoring $0$.
- Stability: resample, refit, relabel all points, then measure pair agreement.

**Causal edges**

- More centroids → best $J$ cannot rise → minimum $J$ cannot choose $k$.
- Point closer to a rival group → $b<a$ → negative silhouette.
- A shape with a preferred cut → repeatable partition → high stability, with or without real groups.
- Larger $k$ → higher chance floor for pair agreement.

**Refuted misconceptions**

- ✗ "The elbow reveals the true $k$." Evenly spaced points have an elbow.
- ✗ "Returned clusters mean the data has clusters." k-means labels every dataset.

**Boundary:** no internal score proves that clusters are real or useful.
