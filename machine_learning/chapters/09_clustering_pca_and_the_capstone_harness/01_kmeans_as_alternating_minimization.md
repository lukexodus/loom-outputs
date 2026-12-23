## k-Means as Alternating Minimization

### Advance Organizer

**Goal.** By the end you can derive k-means from one formula, trace it by hand, prove that the formula's value never goes up, and code it with sensible starting points and restarts.

**The task.** You have rows of numbers and no target $y$ (an unsupervised task). You want to split the rows into groups of nearby points.

| New word | Plain meaning |
| --- | --- |
| **Cluster** | One group of points |
| **$k$** | The number of groups, which you choose before running |
| **Centroid** $\mu_j$ | The point that represents group $j$ (its "centre") |
| **Label** $z_i$ | The group number given to point $i$ |

**Refreshers you need**

- **Vectors and distance (ch00.it05):** $\lVert a-b\rVert^2$ is the squared distance, found by subtracting, squaring each entry and adding.
- **Claims and proofs (ch00.it13):** a proof justifies every step, and one counterexample sinks a "always" claim.
- **Loss and the best constant (ch01.it02):** under squared loss, the best single number to stand in for a list is its mean.
- **Convexity (ch03.it02):** for a convex function, any local minimum is also a global (overall best) minimum.

**Use k-means when** features are numeric, Euclidean distance is a meaningful measure of similarity, and you expect compact, roughly round groups of similar size.

> [!question] Entry Prediction  
> Four points form a wide rectangle: $A(0,0)$, $B(0,2)$, $C(6,0)$, $D(6,2)$. You place two centres at $(3,0)$ and $(3,2)$. Then you repeat two moves: each point joins its nearest centre, and each centre moves to the average of its points.
>
> Will this end with the left pair and right pair as the two groups? Commit to an answer before opening.

> [!check]- Answer & Why  
> **No.** $A$ and $C$ join the bottom centre, and $B$ and $D$ join the top one. The average of $A$ and $C$ is $(3,0)$, and the average of $B$ and $D$ is $(3,2)$. Nothing moves, ever.
>
> Add up each point's squared distance to its own centre. This grouping scores $4\times 9=36$. Left and right pairs, with centres $(0,1)$ and $(6,1)$, score $4\times 1=4$. The procedure can stop at an answer that is far from the best.

### Conceptual Why + Worked Example

#### Step 1: Write down what "tight groups" means

The **within-cluster sum of squares (WCSS)**, called $J$, adds up every point's squared distance to the centre of its own group:

$$
J(z,\mu)=\sum_{i=1}^{n}\lVert x_i-\mu_{z_i}\rVert^2
$$

Smaller $J$ means tighter groups. This is a total squared loss, as in ch01.it02, except that there are $k$ constants instead of one.

There are two kinds of unknown: the labels $z$ (whole-number choices) and the centres $\mu$ (positions). Solving for both together is hard. Solving for either one while the other is held still is easy. Doing that in turns is called **alternating minimization**. You met the same idea in lasso coordinate descent (ch04.it05): change one block, freeze the rest.

#### Step 2: Best labels when centres are fixed (assignment step)

Each point appears in exactly one term of $J$, and its label affects only that term. So make each term as small as possible: **give each point the label of its nearest centre**. On an exact tie, keep the old label.

#### Step 3: Best centres when labels are fixed (update step)

Try numbers first. For the group $\{1,2,6\}$, which centre $c$ gives the smallest sum of squared distances?

| $c$ | $(1-c)^2+(2-c)^2+(6-c)^2$ | Total |
| --- | --- | --- |
| 2 | $1+0+16$ | 17 |
| **3 (the mean)** | $4+1+9$ | **14** |
| 4 | $9+4+4$ | 17 |

Moving 1 away from the mean costs exactly $3\times 1^2=3$ extra. That pattern is general.

**Claim.** For points $x_1,\dots,x_m$ with mean $\mu$, and any point $c$:

$$
\sum_i\lVert x_i-c\rVert^2=\sum_i\lVert x_i-\mu\rVert^2+m\,\lVert\mu-c\rVert^2
$$

**Proof.**

1. Write $x_i-c=(x_i-\mu)+(\mu-c)$. This only adds and subtracts $\mu$.
2. Expand the square: $\lVert x_i-\mu\rVert^2+2(x_i-\mu)\cdot(\mu-c)+\lVert\mu-c\rVert^2$.
3. Sum over $i$. The middle term is $2\left[\sum_i(x_i-\mu)\right]\cdot(\mu-c)$.
4. Deviations from a mean add to zero, so the middle term vanishes. ∎

The extra cost $m\lVert\mu-c\rVert^2$ is never negative, and it is zero only when $c=\mu$. **So the mean is the single best centroid.**

#### Step 4: The loop

These two steps in turn are **k-means** (this form is often called Lloyd's algorithm).

```mermaid
flowchart TD
    S["Choose k starting centres"] --> A["Assignment: centres fixed, each point takes its nearest"]
    A --> Q{"First pass, or did any label change?"}
    Q -- "yes" --> U["Update: labels fixed, each centre moves to its mean"]
    U --> A
    Q -- "no" --> F["Stop: neither step can improve J"]
```

#### Step 5: Trace two full iterations

Six points: $P_1(1,1)$, $P_2(2,1)$, $P_3(1,3)$, $P_4(6,4)$, $P_5(7,5)$, $P_6(7,3)$. Take $k=2$ and start the centres on $P_1$ and $P_2$, a deliberately poor choice.

**Iteration 1, assignment.** Centres are $(1,1)$ and $(2,1)$.

| Point | Squared distance to $\mu_1$ | to $\mu_2$ | Label |
| --- | --- | --- | --- |
| $P_1$ | **0** | 1 | 1 |
| $P_2$ | 1 | **0** | 2 |
| $P_3$ | **4** | 5 | 1 |
| $P_4$ | 34 | **25** | 2 |
| $P_5$ | 52 | **41** | 2 |
| $P_6$ | 40 | **29** | 2 |

$J$ is the sum of the bold entries: $99$.

**Iteration 1, update.** $\mu_1$ is the mean of $P_1,P_3$, which is $(1,2)$. $\mu_2$ is the mean of $P_2,P_4,P_5,P_6$, which is $(5.5,\,3.25)$. Now $J=27.75$.

*Check with the identity:* group 2 had cost $95$, and its centre moved a squared distance of $3.5^2+2.25^2=17.3125$. So the new cost is $95-4(17.3125)=25.75$. Group 1 falls from $4$ to $2$. The total is $27.75$ ✓.

**Iteration 2, assignment.** $P_2$ is now at squared distance $2$ from $\mu_1$ and $17.3125$ from $\mu_2$, so it **switches to group 1**. All other labels stay. Now $J=12.4375$.

**Iteration 2, update.** $\mu_1=(4/3,\,5/3)$ and $\mu_2=(20/3,\,4)$. Now $J=6$.

One more assignment changes nothing, so stop. The values of $J$ were $99\to 27.75\to 12.4375\to 6$.

#### Step 6: Why $J$ never rises

**Claim.** No assignment or update step increases $J$, and with the tie rule above the loop stops after finitely many rounds.

**Proof.**

1. *Assignment:* each point either keeps its term or moves to a strictly closer centre. So $J$ cannot rise, and it strictly falls if any label changes.
2. *Update:* by the identity, replacing a centre with its group's mean cannot raise that group's cost. An empty group has no mean, so leave its centre where it is, which adds no cost.
3. *Stopping:* while labels keep changing, $J$ keeps strictly falling, so an earlier labelling cannot come back. There are at most $k^n$ labellings, so the changes must end. ∎

The proof says "never worse". It does **not** say "best possible".

#### Step 7: Why downhill is not enough here

**Misconception: "k-means finds the best possible clustering."** The rectangle refutes it.

**Figure 1 (svg_diagram): the same four points, two answers that never change**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 180" width="100%" role="img" aria-label="Left and right grouping with J equals 4, versus top and bottom grouping with J equals 36">  
<rect x="0" y="0" width="580" height="180" fill="`#ffffff`" />  
<g stroke="`#666666`" stroke-width="1.5" stroke-dasharray="4 3">  
<path d="M40 70 L40 130 M220 70 L220 130" />  
<path d="M340 130 L520 130 M340 70 L520 70" />  
</g>  
<g fill="`#1f5fbf`">  
<circle cx="40" cy="70" r="8" /><circle cx="40" cy="130" r="8" />  
<circle cx="340" cy="130" r="8" /><circle cx="520" cy="130" r="8" />  
</g>  
<g fill="`#c2571a`">  
<rect x="212" y="62" width="16" height="16" /><rect x="212" y="122" width="16" height="16" />  
<rect x="332" y="62" width="16" height="16" /><rect x="512" y="62" width="16" height="16" />  
</g>  
<g stroke="`#000000`" stroke-width="3">  
<path d="M34 94 L46 106 M46 94 L34 106 M214 94 L226 106 M226 94 L214 106" />  
<path d="M424 124 L436 136 M436 124 L424 136 M424 64 L436 76 M436 64 L424 76" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#000000`" text-anchor="middle">  
<text x="40" y="52">B</text><text x="220" y="52">D</text><text x="40" y="155">A</text><text x="220" y="155">C</text>  
<text x="340" y="52">B</text><text x="520" y="52">D</text><text x="340" y="155">A</text><text x="520" y="155">C</text>  
<text x="130" y="25">J = 4 (best)</text><text x="430" y="25">J = 36 (stuck)</text>  
<text x="290" y="174">Crosses are centres. Shape shows the group.</text>  
</g>  
</svg>

Nudge the stuck centres slightly and no label changes. Nearby, $J$ is therefore a bowl whose bottom is exactly where you stand: a **local minimum** with value $36$, while a value of $4$ exists elsewhere. A convex function cannot do that, so the guarantee from ch03.it02 does not apply. Finding the best k-means answer is NP-hard in general, meaning no efficient method is known that always finds it.

#### Step 8: Better starts (k-means++) and restarts

**k-means++ initialization** picks starting centres that tend to be spread out:

1. Pick the first centre uniformly at random from the data points.
2. For every point, compute $D(x)^2$, its squared distance to the nearest centre chosen so far.
3. Pick the next centre at random, with probability $D(x)^2/\sum D^2$.
4. Repeat steps 2 and 3 until you have $k$ centres.

On the six points, suppose the first draw is $P_1$:

| Point | $P_1$ | $P_2$ | $P_3$ | $P_4$ | $P_5$ | $P_6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $D^2$ | 0 | 1 | 4 | 34 | 52 | 40 |
| Chance | 0 | 0.008 | 0.031 | 0.260 | 0.397 | 0.305 |

The second centre lands in the far group with chance $126/131\approx 0.96$. A uniform pick among the other five points would give $3/5=0.6$.

It stays random, so a bad start is still possible. Its published guarantee (Arthur and Vassilvitskii, 2007) is about the **average**: expected $J$ is within a factor of order $\log k$ of the best. So also use **restarts**: run several times and keep the run with the lowest $J$.

#### Step 9: The complete code

```python
import numpy as np

def squared_distances(X, C):
    # Broadcasting: (n,1,d) - (1,k,d) gives (n,k,d); sum over features
    return ((X[:, None, :] - C[None, :, :]) ** 2).sum(axis=2)

def wcss(X, mu, z):
    # mu[z] lines up each row with its own centre
    return float(((X - mu[z]) ** 2).sum())

def assign(X, mu, z_old=None):
    d2 = squared_distances(X, mu)
    z = d2.argmin(axis=1)                  # nearest centre, numbered from 0
    if z_old is not None:                  # tie rule needed by the proof
        keep = d2[np.arange(len(X)), z_old] == d2[np.arange(len(X)), z]
        z[keep] = z_old[keep]
    return z

def update(X, z, mu_old):
    mu = mu_old.copy()
    for j in range(len(mu)):
        members = X[z == j]
        if len(members) > 0:               # empty group: centre stays put
            mu[j] = members.mean(axis=0)
    return mu

def lloyd(X, start, max_iter=100):
    mu = np.array(start, dtype=float)
    z = assign(X, mu)
    history = [wcss(X, mu, z)]             # J after every half-step
    for _ in range(max_iter):              # safety cap
        mu = update(X, z, mu)
        history.append(wcss(X, mu, z))
        z_new = assign(X, mu, z)
        if np.array_equal(z_new, z):
            break
        z = z_new
        history.append(wcss(X, mu, z))
    return mu, z, history

def plus_plus_seed(X, k, rng):
    centres = [X[rng.integers(len(X))]]
    for _ in range(k - 1):
        d2 = squared_distances(X, np.array(centres)).min(axis=1)
        # assumes at least k distinct points, so d2.sum() > 0
        centres.append(X[rng.choice(len(X), p=d2 / d2.sum())])
    return np.array(centres, dtype=float)

def kmeans(X, k, n_restarts=10, seed=0):
    rng = np.random.default_rng(seed)      # seeded, so repeatable
    runs = [lloyd(X, plus_plus_seed(X, k, rng)) for _ in range(n_restarts)]
    return min(runs, key=lambda run: run[2][-1])   # lowest final J

X = np.array([[1,1],[2,1],[1,3],[6,4],[7,5],[7,3]], dtype=float)
_, _, history = lloyd(X, X[[0, 1]])
assert np.allclose(history, [99, 27.75, 12.4375, 6])
assert np.all(np.diff(history) <= 1e-9)    # never rises (float tolerance)

R = np.array([[0,0],[0,2],[6,0],[6,2]], dtype=float)
assert lloyd(R, [[3,0],[3,2]])[2][-1] == 36    # one bad start: stuck
assert kmeans(R, k=2)[2][-1] == 4              # seeding + restarts
```

### Faded Example

Points on a line: $1, 2, 4, 9, 11$. Take $k=2$ with starting centres $1$ and $2$. Iteration 1 is done for you.

| Iteration | Group 1 | Group 2 | $J$ after assignment | New centres | $J$ after update |
| --- | --- | --- | --- | --- | --- |
| 1 | {1} | {2, 4, 9, 11} | 134 | 1 and 6.5 | 53 |
| 2 | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ |

> [!question] Fill the gaps
>
> 1. Complete iterations 2 and 3.
> 2. Show that the algorithm now stops.
> 3. On the rectangle, suppose k-means++ picks $A$ first. What is the chance that it picks $B$ second, leading to the stuck answer?

> [!check]- Answer & Why
>
| Iteration | Group 1 | Group 2 | $J$ after assignment | New centres | $J$ after update |
| --- | --- | --- | --- | --- | --- |
| 2 | {1, 2} | {4, 9, 11} | 33.75 | 1.5 and 8 | 26.5 |
| 3 | {1, 2, 4} | {9, 11} | 16.75 | 7/3 and 10 | 20/3 ≈ 6.67 |
>
> **Why points move:** after each update the right-hand centre shifts further right, so the small values end up closer to the left centre. First $2$ switches, then $4$.
>
> **Why it stops:** with centres $7/3$ and $10$, the point $4$ is $1.67$ from the left and $6$ from the right. No label changes.
>
> **k-means++:** the $D^2$ values from $A$ are $B=4$, $C=36$, $D=40$, with total $80$. So the chance of picking $B$ is $4/80=0.05$. Picking two different corners uniformly would give a bad pair $1/3$ of the time.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Poor starting centres | Stops at a high-$J$ answer | k-means++ and restarts |
| Features on different scales | The large-numbered feature controls distance | Standardize |
| Long, thin or curved groups | Groups get cut apart | Use another method or better features |
| Very unequal group sizes or spreads | Parts of a big group can be given to a small one | Inspect the groups |
| Outliers | The mean is dragged: $\{1,2,3,100\}$ has mean $26.5$ | Investigate them first |
| No real grouping | You still get up to $k$ groups | Don't treat output as proof of structure |

**Scale changes the answer.** Multiply the rectangle's vertical coordinate by 10, as a change of units might. Its height becomes $20$ and its width stays $6$. Now top and bottom pairs score $36$, while left and right pairs score $400$. The best grouping has flipped.

**Restarts cannot fix the wrong objective.** Take two horizontal strips with points at $x=0,2,4,6,8,10$, one strip at $y=0$ and one at $y=2$. Grouping by strip gives $J=140$. Cutting both strips into left and right halves gives $J=44$. k-means prefers the cut, because $J$ rewards compactness and knows nothing about "strips".

**Choosing $k$ is a separate problem.** The best achievable $J$ cannot rise when you add a centre, and it reaches $0$ when every distinct point has its own. So "smallest $J$" cannot choose $k$.

**Misconception: "cluster numbers are class labels."** The numbers are arbitrary names. Suppose the true classes are `[1,1,1,0,0,0]` and k-means returns `[0,0,0,1,1,1]`. Naive accuracy is $0\%$, yet the grouping matches perfectly. Swapping the names leaves $J$ unchanged. In general, groups need not match any class at all, because k-means never saw one.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> Points on a line: $0, 2, 10, 12, 20, 22$. Take $k=3$ with starting centres $0, 2, 12$.
>
> 1. Trace until it stops, giving $J$ after each half-step.
> 2. Find a grouping with smaller $J$. Why did the loop miss it?
> 3. With k-means++, if the first centre is $0$, what is the chance the second is $2$?
> 4. Prove that the update step cannot raise $J$.

> [!check]- Answer & Why
>
> 1. **Assignment:** groups {0}, {2}, {10, 12, 20, 22}, with $J=0+0+(4+0+64+100)=168$. **Update:** centres $0, 2, 16$, with $J=36+16+16+36=104$. **Assignment:** nothing changes ($10$ is $6$ from $16$ and $8$ from $2$). Stop.
> 2. Groups {0, 2}, {10, 12}, {20, 22} give $J=2+2+2=6$. The loop only moves one block at a time: points to fixed centres, then centres to fixed groups. It cannot merge two wasted centres and split the crowded group in one move.
> 3. $D^2$ values are $0, 4, 100, 144, 400, 484$, with total $1132$. The chance is $4/1132\approx 0.35\%$. A uniform pick among the other five would be $20\%$.
> 4. For each non-empty group with mean $\mu$ and old centre $c$, old cost equals new cost plus $m\lVert\mu-c\rVert^2$. The added term is at least zero, so new cost is at most old cost. Empty groups cost nothing. Summing over groups gives the result.

> [!question] Transfer: a new case  
> A teammate groups customers using age in years and yearly spend in pesos, with $k=2$ and one run. They compare cluster numbers with a churn column (who stopped buying), where 1 means churned. They report: "Accuracy is 12%, so the code is broken. More restarts will make cluster 1 mean churn."
>
> What is wrong with this reasoning, and how should a new customer be assigned?

> [!check]- Answer & Why
>
> - **Scale:** take customers (25 years, ₱20,000), (60, ₱20,500) and (25, ₱23,000). The first is at squared distance $35^2+500^2=251{,}225$ from the second and $3000^2=9{,}000{,}000$ from the third. Spend swamps age. Standardize both features.
> - **Label names:** 12% with two groups becomes 88% if you swap the names. A low raw score does not show broken code. The 88% also needs a comparison with a baseline: if few customers churn, guessing "stays" for everyone could score as well.
> - **Restarts:** they can help find a lower $J$. They cannot make $J$ care about churn, which was never an input.
> - **New customer:** scale with the means and standard deviations saved from the fitting data, then pick the nearest saved centroid. Do not refit for one new row. This is the fit/predict separation.

### Retention Anchors

**Decision triggers**

- "Group these numeric rows, no target" → consider k-means.
- Features have different units → standardize before measuring distance.
- About to trust one run → use k-means++ and several restarts, then keep the lowest $J$.
- Groups are long, curved or very uneven → question the method, not just the start.

**Invariants**

- Centres fixed → nearest centre is best.
- Labels fixed → the mean is best.
- $J$ never rises within a run. A real increase means there is a bug.
- $\text{cost at }c=\text{cost at mean}+m\lVert\mu-c\rVert^2$.

**Error traps**

- "It converged, so it is optimal." It only means neither step can improve alone.
- "Cluster 1 is class 1." Cluster numbers are arbitrary.
- "Lower $J$ means a better $k$." Larger $k$ allows lower $J$ automatically.
- Comparing $J$ across differently scaled data. The values are in different units.
