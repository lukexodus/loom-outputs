## Constrained Optimization and the Lagrangian

### Advance Organizer

**Where this sits.** Your maximum-margin objective says "make the weights small, **subject to** every point being on the correct side with enough room." That is a minimization with rules attached. You trained a soft version with subgradients. This unit gives you the tools to reason about the rules exactly, and the next unit applies them to the SVM (support vector machine).

**Three refreshers**

- **Gradient:** $\nabla f$ is the vector of partial derivatives. It points in the direction of steepest increase.
- **Convex:** a bowl-shaped function. For a differentiable convex function with no rules attached, $\nabla f = 0$ marks a global minimum.
- **Counterexample:** one case that satisfies a claim's assumptions but breaks its conclusion disproves the claim.

**Words used below**

| Word | Plain meaning |
| --- | --- |
| Objective $f$ | The number you want to make small |
| Constraint | A rule a point must obey, written $g(x,y) \le 0$ |
| Feasible | Obeys every rule |
| Active | The point sits exactly on that rule's edge: $g = 0$ |
| Inactive | The point has room to spare: $g < 0$ |
| $p^*$ | The smallest objective value among feasible points |

**New ideas:** the Lagrange multiplier, the KKT conditions with complementary slackness, and the primal and dual problems.

> [!question] Entry Prediction  
> Minimize $f = x^2 + y^2$ (squared distance from the origin), subject to $x + y \ge 2$ and $x \le 3$.  
> Before reading on, write down: (1) the best point, (2) whether $\nabla f$ is zero there, (3) which of the two rules actually matter.

> [!check]- Answer & Why  
> (1) $(1,1)$, with cost $2$. (2) No, $\nabla f = (2,2)$. The zero-gradient point $(0,0)$ breaks the first rule. (3) Only $x+y \ge 2$. At $(1,1)$ you have $x = 1$, well inside $x \le 3$, so that rule is not holding you back.

### Concrete-to-Abstract Model

#### Step 1: Sketch it

Picture a post at the origin and a fence along $x+y=2$. You must stand on the far side of the fence, as close to the post as possible. Each circle below joins points of equal cost.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 420" width="100%" role="img">  
<title>Constrained minimum at (1,1) (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="420" fill="`#ffffff`" />  
<polygon points="110,70 390,350 390,70" fill="`#dbe9ff`" />  
<line x1="20" y1="270" x2="440" y2="270" stroke="`#555555`" />  
<line x1="150" y1="405" x2="150" y2="30" stroke="`#555555`" />  
<circle cx="150" cy="270" r="56.6" fill="none" stroke="`#999999`" stroke-dasharray="4 4" />  
<circle cx="150" cy="270" r="113.1" fill="none" stroke="`#333333`" stroke-width="1.5" />  
<circle cx="150" cy="270" r="144" fill="none" stroke="`#999999`" stroke-dasharray="4 4" />  
<line x1="110" y1="70" x2="390" y2="350" stroke="`#1a4fa0`" stroke-width="2.5" />  
<line x1="390" y1="40" x2="390" y2="380" stroke="`#1a4fa0`" stroke-width="1.5" />  
<line x1="230" y1="190" x2="275" y2="145" stroke="`#b00020`" stroke-width="2.5" marker-end="url(#ah-f)" />  
<line x1="230" y1="190" x2="185" y2="235" stroke="`#00695c`" stroke-width="2.5" marker-end="url(#ah-g)" />  
<circle cx="230" cy="190" r="5" fill="`#000000`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="236" y="204">(1,1)</text>  
<text x="280" y="142" fill="`#b00020`">∇f = (2,2)</text>  
<text x="180" y="254" fill="`#00695c`">μ∇g = (−2,−2)</text>  
<text x="250" y="90">feasible region</text>  
<text x="316" y="340">x + y = 2</text>  
<text x="396" y="55">x = 3</text>  
<text x="155" y="209">cost 0.5</text>  
<text x="103" y="158">cost 2</text>  
<text x="155" y="122">cost 3.24</text>  
<text x="434" y="286">x</text>  
<text x="136" y="36">y</text>  
</g>  
</svg>

The cost-0.5 circle never reaches the feasible region. The cost-2 circle **just touches** it. Larger circles cross into it but cost more.

#### Step 2: Substitute (walk along the fence)

The best point is on the fence, so set $y = 2 - x$:

$$
f = x^2 + (2-x)^2 = 2x^2 - 4x + 4
$$

The derivative $4x - 4 = 0$ gives $x = 1$, so $y = 1$. The second derivative is $4 > 0$, so this is a minimum.

#### Step 3: The multiplier (the same answer, seen through gradients)

Walking along the fence means moving in direction $d = (1,-1)$. If $\nabla f \cdot d$ were nonzero, one of the two directions along the fence would lower the cost. So at the best point, $\nabla f \cdot d = 0$: the gradient is **perpendicular to the fence**.

Write the rule as $g = 2 - x - y \le 0$. Its gradient $\nabla g = (-1,-1)$ is also perpendicular to the fence. Two such vectors lie on the same line, so one is a multiple of the other:

$$
\nabla f + \mu \nabla g = 0 \quad\Rightarrow\quad (2,2) + \mu(-1,-1) = 0 \quad\Rightarrow\quad \mu = 2
$$

The number $\mu$ is the **Lagrange multiplier**. (Many books write $\lambda$. Here $\mu$ avoids confusion with your regularization strength.)

**Why $\mu \ge 0$:** $\nabla g$ points toward breaking the rule. At a minimum, $\nabla f$ must point the opposite way, into the allowed side. If it pointed outward, stepping inward would lower the cost.

**What $\mu$ measures:** the price of the rule. Tighten it to $x+y \ge 2+\varepsilon$, and the best cost becomes $(2+\varepsilon)^2/2$. Its slope at $\varepsilon = 0$ is $2$, which equals $\mu$.

The **Lagrangian** packages the objective and all the rules into one function:

$$
L(x,y,\mu) = f(x,y) + \sum_i \mu_i\, g_i(x,y)
$$

Setting the gradient of $L$ with respect to $(x,y)$ to zero reproduces the equation above. For an **equality** rule $h = 0$, you add $\nu h$, and $\nu$ may have either sign.

#### Step 4: The invariant (KKT conditions)

KKT stands for Karush–Kuhn–Tucker. These four checks describe the solution:

| Condition | Statement | Meaning | At $(1,1)$ with $\mu = (2, 0)$ |
| --- | --- | --- | --- |
| Stationarity | $\nabla f + \sum \mu_i \nabla g_i = 0$ | The pushes balance | $(2,2) + 2(-1,-1) + 0 = 0$ |
| Primal feasibility | $g_i \le 0$ | Every rule is obeyed | $g_1 = 0$, $g_2 = -2$ |
| Dual feasibility | $\mu_i \ge 0$ | A rule can push, never pull | $2$ and $0$ |
| Complementary slackness | $\mu_i g_i = 0$ | Room to spare means zero price | $2 \cdot 0 = 0$, $0 \cdot (-2) = 0$ |

#### Step 5: Primal and dual problems

The **primal problem** is the one you started with: find the cheapest feasible point.

The **dual problem** comes at it from below. Fix a price $\mu \ge 0$, drop the rule, and minimize $L$ freely. Call the result $q(\mu)$. Then choose the price that makes $q$ largest.

For the fence, $L = x^2 + y^2 + \mu(2-x-y)$. Its free minimum is at $x = y = \mu/2$, which gives $q(\mu) = 2\mu - \mu^2/2$.

| $\mu$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $q(\mu)$ | 0 | 1.5 | **2** | 1.5 | 0 |

No value exceeds $p^* = 2$. This always holds (**weak duality**). For any feasible point $z$ and any $\mu \ge 0$:

$$
q(\mu) \;\le\; L(z,\mu) = f(z) + \sum \mu_i g_i(z) \;\le\; f(z)
$$

The first step holds because $q$ is the smallest value of $L$. The second holds because each $\mu_i g_i(z)$ is zero or negative.

#### Why KKT is enough for convex problems

Suppose $f$ and every $g_i$ are convex and differentiable, and the point $\hat z$ with prices $\hat\mu$ passes all four checks.

1. $L$ is convex in $(x,y)$, because it adds convex functions with non-negative weights.
2. Stationarity therefore makes $\hat z$ a global minimum of $L$, so $q(\hat\mu) = L(\hat z, \hat\mu)$.
3. Complementary slackness removes the extra terms, so $L(\hat z,\hat\mu) = f(\hat z)$.
4. Weak duality says $f(\hat z) = q(\hat\mu) \le p^*$. Since $\hat z$ is feasible, $f(\hat z) \ge p^*$. So $f(\hat z) = p^*$. ∎

This matches the standard result that points satisfying KKT for a convex problem are optimal. [web.stanford.edu](https://web.stanford.edu/class/ee364a/lectures/duality.pdf)

#### Boundary conditions

- **Without convexity, KKT is not sufficient.** Minimize $-x^2$ on $-1 \le x \le 2$. The point $x=0$ passes with zero prices, but it is a *maximum*. The point $x=-1$ passes with price $2$, but its value $-1$ loses to $-4$ at $x=2$.
- **Convex does not guarantee that prices exist.** Minimize $x$ subject to $x^2 \le 0$. Only $x=0$ is feasible, yet stationarity reads $1 + \mu \cdot 0 = 0$, which is impossible.
- **The standard repair is Slater's condition:** some point obeys the rules with room to spare ($g_i < 0$). For convex problems that satisfy it, a point is optimal exactly when KKT multipliers exist for it. [cs.cornell.edu](https://www.cs.cornell.edu/courses/cs6780/2009fa/materials/ee364a_duality.pdf)

### Worked -> Faded Practice + Misconception Repair

#### Procedure

```mermaid
flowchart TD
    A[Write every rule as g <= 0 and check convexity] --> B[Guess which rules are active]
    B --> C[Set active g = 0 and other prices to 0]
    C --> D[Solve stationarity with the active equations]
    D --> E{All rules obeyed?}
    E -- No --> B
    E -- Yes --> F{All prices >= 0?}
    F -- No --> B
    F -- Yes --> G[KKT point, optimal for a convex problem]
```

#### Worked example

Minimize $f = (x-3)^2 + (y-2)^2$ subject to:

$$
g_1 = x+y-3 \le 0,\quad g_2 = x - 1.5 \le 0,\quad g_3 = -y \le 0
$$

**Set up.** $f$ is a bowl and every rule is linear, so the problem is convex. The point $(1,1)$ obeys all rules with room to spare, so Slater's condition holds.

| Active guess | Candidate | Verdict | Why |
| --- | --- | --- | --- |
| none | $(3,2)$ | reject | $g_1 = 2 > 0$ |
| $g_1$ only | $(2,1)$ | reject | $g_2 = 0.5 > 0$ |
| $g_2$ only | $(1.5, 2)$ | reject | $g_1 = 0.5 > 0$ |
| $g_1, g_2$ | $(1.5, 1.5)$ | test prices | all rules obeyed |

**Find the prices.** At $(1.5,1.5)$, $\nabla f = (-3,-1)$, $\nabla g_1 = (1,1)$ and $\nabla g_2 = (1,0)$. Rule 3 is inactive, so $\mu_3 = 0$.

$$
x:\; -3 + \mu_1 + \mu_2 = 0 \qquad y:\; -1 + \mu_1 = 0
$$

So $\mu_1 = 1$ and $\mu_2 = 2$. Both are non-negative. The optimum is $(1.5,1.5)$ with $p^* = 2.5$. Rules 1 and 2 are active, and rule 3 is not.

**Cross-check by substitution.** With $x = 1.5$, the cost is $2.25 + (y-2)^2$. Rule 1 caps $y$ at $1.5$, which gives $2.5$.

#### Run it: solve and price-check with NumPy

The code tries each set of active rules. The block matrix `K` stacks the stationarity equations on top of the active-rule equations, giving one linear system. `combinations` lists every way to choose that many rules. The last loop is your central-difference check: nudge each limit `b[i]` and measure how the best cost changes. The expected slope is $-\mu_i$, because raising `b[i]` loosens the rule.

```python
from itertools import combinations
import numpy as np

c = np.array([3.0, 2.0])                  # unconstrained minimiser
A = np.array([[1.0, 1.0],                 # g1: x + y <= 3
              [1.0, 0.0],                 # g2: x     <= 1.5
              [0.0, -1.0]])               # g3: -y    <= 0
b = np.array([3.0, 1.5, 0.0])

def solve(b):
    """Return (point, multipliers) that pass all four KKT conditions."""
    for size in (0, 1, 2):
        for S in combinations(range(len(b)), size):
            As = A[list(S)]
            K = np.block([[2 * np.eye(2), As.T],
                          [As, np.zeros((size, size))]])
            if np.linalg.matrix_rank(K) < 2 + size:
                continue
            sol = np.linalg.solve(K, np.concatenate([2 * c, b[list(S)]]))
            p, mu = sol[:2], np.zeros(len(b))
            mu[list(S)] = sol[2:]
            if np.all(A @ p - b <= 1e-9) and np.all(mu >= -1e-9):
                return p, mu
    raise ValueError("no KKT point found")

def f(p):
    return np.sum((p - c) ** 2)

p, mu = solve(b)
print("p =", p, " mu =", mu, " f =", f(p))
assert np.allclose(2 * (p - c) + A.T @ mu, 0)   # stationarity
assert np.allclose(mu * (A @ p - b), 0)         # complementary slackness

h = 1e-4
for i in range(3):
    step = np.zeros(3)
    step[i] = h
    slope = (f(solve(b + step)[0]) - f(solve(b - step)[0])) / (2 * h)
    print(f"g{i+1}: d f*/d b = {slope:.4f}   -mu = {-mu[i]:.4f}")
    assert np.isclose(slope, -mu[i], atol=1e-6)
```

Output from running this script:

```
p = [1.5 1.5]  mu = [1. 2. 0.]  f = 2.5
g1: d f*/d b = -1.0000   -mu = -1.0000
g2: d f*/d b = -2.0000   -mu = -2.0000
g3: d f*/d b = 0.0000   -mu = -0.0000
```

Trying every active set works for a few rules only. With $m$ rules there can be up to $2^m$ sets.

#### Faded example

> [!question] Complete the solution  
> Minimize $f = x^2 + 2y^2$ subject to $x + y \ge 3$ and $x \le 5$.  
> **Given:** $g_1 = 3 - x - y$ and $g_2 = x - 5$. The problem is convex.  
> **Given:** $L = x^2 + 2y^2 + \mu_1(3-x-y) + \mu_2(x-5)$.  
> **You do:** choose the active set, write stationarity, solve, and run the remaining KKT checks.

> [!check]- Answer & Why  
> **Active set:** the free minimum $(0,0)$ breaks rule 1, so try $g_1$ active. That makes $\mu_2 = 0$.  
> **Stationarity:** $2x - \mu_1 = 0$ and $4y - \mu_1 = 0$, so $x = \mu_1/2$ and $y = \mu_1/4$.  
> **Active equation:** $3\mu_1/4 = 3$, so $\mu_1 = 4$ and $(x,y) = (2,1)$.  
> **Checks:** $g_1 = 0$, $g_2 = -3$, prices $(4,0)$. Both products $\mu_i g_i$ are zero. So $p^* = 6$.  
> **Why $x \neq y$:** moving in $y$ costs twice as much, so the solution uses less of it.

#### Misconception repair

**"Set the objective's gradient to zero, as before."** In the fence problem, $\nabla f = 0$ gives $(0,0)$, which is infeasible. At the true answer $\nabla f = (2,2)$. What becomes zero is $\nabla L$: the rule's push cancels the objective's pull.

**"Every constraint influences the optimum."** In the fence problem, deleting $x \le 3$ changes nothing, and so does moving it to $x \le 30$. A large enough change can matter: $x \le 0.5$ becomes active and moves the answer to $(0.5, 1.5)$.

**A subtle case: active does not imply a positive price.** Minimize $x^2+y^2$ subject to $x+y \ge 0$. The answer $(0,0)$ lies on the edge, yet $\mu = 0$. Complementary slackness allows both $\mu$ and $g$ to be zero.

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] A. Explain the cause  
> Why must $\nabla f$ be a non-positive multiple of $\nabla g$ at a minimum on a single active edge (with $\nabla g \ne 0$)? Why does an inactive rule get price zero?

> [!check]- Answer & Why  
> If $\nabla f$ had a component along the edge, moving one way along it would lower $f$. So $\nabla f$ is perpendicular to the edge, like $\nabla g$. If $\nabla f$ pointed the same way as $\nabla g$, stepping into the allowed side would lower $f$. Hence $\nabla f = -\mu \nabla g$ with $\mu \ge 0$.  
> An inactive rule still holds after any small step from the point, so it blocks no nearby improvement. It contributes no push.

> [!question] B. Solve a new problem  
> Choose two model weights to minimize $w_1^2 + w_2^2$ subject to $3w_1 + 4w_2 \ge 10$ and $w_1 \le 5$.  
> (i) Find the point, the prices and the active set.  
> (ii) Use the dual to certify your answer.  
> (iii) Change the second rule to $w_1 \le 1$ and solve again.

> [!check]- Answer & Why  
> Use $g_1 = 10 - 3w_1 - 4w_2$ and $g_2 = w_1 - 5$.  
> **(i)** With only $g_1$ active, $2w = \mu_1(3,4)$. Then $25\mu_1/2 = 10$, so $\mu_1 = 0.8$ and $w = (1.2, 1.6)$. Since $1.2 < 5$, $\mu_2 = 0$. The cost is $4$.  
> **(ii)** With $\mu_2 = 0$, $q = 10\mu_1 - 25\mu_1^2/4$. It peaks at $\mu_1 = 0.8$, where $q = 4$. A feasible cost equal to a lower bound cannot be beaten.  
> **(iii)** Now $(1.2,1.6)$ is infeasible, and both rules are active: $w = (1, 1.75)$. Stationarity gives $2 - 3\mu_1 + \mu_2 = 0$ and $3.5 - 4\mu_1 = 0$. So $\mu_1 = 0.875$ and $\mu_2 = 0.625$. The cost rises to $4.0625$, because a tighter rule cannot lower the best cost.

> [!question] C. Audit a claim  
> A classmate minimizes $-(x-1)^2$ on $0 \le x \le 3$, finds that $x = 0$ passes all four KKT checks, and declares it optimal. Judge the claim.

> [!check]- Answer & Why  
> The claim is false. At $x=0$, the price is $2$ and the value is $-1$. At $x=3$, the price is $4$ and the value is $-4$, which is lower. The point $x=1$ also passes KKT, and it is a maximum.  
> The objective is not convex, so step 2 of the sufficiency proof fails: a stationary point of $L$ need not minimize $L$. Here you must compare the candidates.

### Retention Anchors

**Core primitives**

- **Lagrangian:** $L = f + \sum \mu_i g_i$, with rules written $g_i \le 0$ and $\mu_i \ge 0$.
- **KKT:** balance, obey, non-negative price, and $\mu_i g_i = 0$.
- **Primal:** the best feasible cost. **Dual:** the best lower bound on it.

**Causal edges**

- An active edge can block downhill motion → it may carry a positive price.
- Room to spare → zero price.
- Non-negative prices and feasibility → $q(\mu) \le p^*$.
- Convexity → a stationary point of $L$ is its global minimum → KKT certifies optimality.

**Boundaries**

- Convex and differentiable: KKT is **sufficient**.
- Add Slater's condition: KKT is also **necessary**.
- Non-convex: a KKT point may be a maximum or merely a local minimum.

**Sources for the general theorems:** [Boyd and Vandenberghe, duality slides](https://web.stanford.edu/class/ee364a/lectures/duality.pdf), and an [earlier version hosted by Cornell](https://www.cs.cornell.edu/courses/cs6780/2009fa/materials/ee364a_duality.pdf).
