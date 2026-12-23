## Chapter 0 Synthesis: Foundations: Code, Algebra, Vectors, Calculus and Chance

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CODE["Functions: contract, hand cases, asserts"] --> OBJ["fit learns state, predict reads it"]
    CODE --> SUM["Sigma notation is a loop with a total"]

    SUM --> LOG["Logs turn products into sums"]
    SUM --> DOT["Dot product, norm, distance, projection"]
    DOT --> MAT["Matrix product: many dot products"]
    MAT --> NP["NumPy: shapes, axes, broadcasting"]
    MAT --> SOLVE["Elimination solves Aw = b"]
    SOLVE --> RANK["Rank decides none, one or many answers"]

    SUM --> DER["Derivative: local slope"]
    DER --> CHAIN["Chain rule: multiply along paths, add across"]
    CHAIN --> GRAD["Gradient: all partial slopes"]
    DOT --> GRAD
    NP --> CHECK["Central difference check"]
    GRAD --> CHECK

    SUM --> PROOF["Proofs and counterexamples"]
    PROOF --> RANK

    PROB["Probability and conditioning"] --> RV["Random variables and distributions"]
    RV --> EXP["Expectation, variance, covariance"]
    SUM --> EXP
    EXP --> SAMP["Estimators, bias, standard error"]
    LOG --> PROB

    OBJ --> TRUST["Can I trust this number?"]
    CHECK --> TRUST
    SAMP --> TRUST
    RANK --> TRUST
```

Read it as three strands. **Build** covers code, objects and arrays. **Solve** covers sums, vectors, matrices and slopes. **Doubt** covers proof, chance and sampling noise. All three meet at one question: can you trust the number on your screen?

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| `return` vs `print` | code needs the value | a person needs to see it | result is `None` |
| `fit` vs `predict` | learning from data | applying learned state | scoring rows leak into learning |
| `axis=0` vs `axis=1` | one answer per column | one answer per row | silent error on square data |
| `*` vs `@` | matching entries | rows dotted with columns | wrong values or wrong shape |
| $\sum y_i^2$ vs $(\sum y_i)^2$ | square, then add | add, then square | missing cross terms |
| Dot product vs distance | alignment and length together | how far apart two points are | long vectors look "similar" |
| Elimination vs rank | finding the weights | asking whether they are unique | trusting one of many answers |
| Derivative vs gradient | one input | several inputs | a single slope where a list is needed |
| Hand gradient vs central check | computing the slope | testing that computation | a sign error goes unnoticed |
| Proof vs passing tests | claim covers every allowed case | you want evidence on chosen cases | "it worked" read as "it is always true" |
| $P(A\mid B)$ vs $P(B\mid A)$ | $B$ is what you observed | $A$ is what you observed | base rate ignored |
| Mutually exclusive vs independent | events cannot co-occur | one tells nothing about the other | multiplying when the joint chance is 0 |
| Zero covariance vs independence | no straight-line co-movement | no information either way | curved links missed |
| Standard deviation vs standard error | scatter of single values | scatter of an estimate | uncertainty badly misjudged |

### Interleaved Practice Set

Try each on paper before opening the answer.

> [!question] Problem 1: The model that only remembers the end  
> You want predictions $\hat y = wx$, with $w$ chosen to minimize $L(w)=\sum_i (y_i - wx_i)^2$.
>
> 
>
```python
class SlopeModel:
    def fit(self, xs, ys):
        for i in range(len(xs)):
            top = 0
            bottom = 0
            top = top + xs[i] * ys[i]
            bottom = bottom + xs[i] * xs[i]
        self.w_ = top / bottom

    def predict(self, x):
        return self.w_ * x
```
>
> Use `xs = [1, 2, 3]` and `ys = [3, 2, 7]`.
>
> 1. What is `w_` after `fit`, and why?
> 2. Derive the correct $w$ and give its value.
> 3. Compute the residuals $r$ and the dot product $x \cdot r$. What does the result mean?
> 4. Write one assert that catches the bug.

> [!check]- Answer & Why
>
> 1. Both accumulators are reset on every pass, so only the last row survives: $w = 21/9 = 7/3 \approx 2.33$.
> 2. By the chain rule, $L'(w) = -2\sum x_i(y_i - wx_i)$. Setting this to zero gives $w = \dfrac{\sum x_iy_i}{\sum x_i^2} = \dfrac{28}{14} = 2$. Since $L''(w) = 2\sum x_i^2 = 28 > 0$, this is a minimum.
> 3. $r = (1, -2, 1)$ and $x \cdot r = 1 - 4 + 3 = 0$. The residual is perpendicular to $x$, so $wx$ is the **projection** of $y$ onto $x$.
> 4. After `m = SlopeModel()` and `m.fit([1, 2, 3], [3, 2, 7])`, write `assert abs(m.w_ - 2.0) < 1e-9, "wrong slope"`.
>
> The fix is to move `top = 0` and `bottom = 0` above the loop. The calculus and the projection are the same condition seen twice.

> [!question] Problem 2: No error, wrong loss
>
> 
>
```python
X = np.array([[1., 0.], [0., 1.], [1., 1.]])
w = np.array([1., 2.])
y = np.array([[2.], [2.], [5.]])
loss = np.mean((y - X @ w) ** 2)
```
>
> 1. Give the shapes of `X @ w` and `y - X @ w`.
> 2. What value does the code compute, and what value was intended?
> 3. For the intended loss $L = \frac13\sum_i r_i^2$ with $r = y - Xw$, find the gradient with respect to $w$.
> 4. Check the first component with a central difference.

> [!check]- Answer & Why
>
> 1. `X @ w` has shape `(3,)`. Subtracting it from a `(3, 1)` array broadcasts to `(3, 3)`.
> 2. The predictions are $(1,2,3)$. The code averages nine squared differences and gets $33/9 = 11/3$. The intended residuals are $(1, 0, 2)$, so the intended loss is $5/3$. Fix it with `y = y.reshape(-1)`, then `assert y.shape == (3,)`.
> 3. $\nabla L = -\frac{2}{3}X^Tr$. Here $X^Tr = (3, 2)$, so $\nabla L = (-2, -\frac43)$.
> 4. Moving $w_1$ by $+h$ gives residuals $(1-h, 0, 2-h)$, and moving it by $-h$ gives $(1+h, 0, 2+h)$. So $\dfrac{L(w_1+h) - L(w_1-h)}{2h} = \dfrac{-12h/3}{2h} = -2$. ✓
>
> A gradient check run on the broadcast version could still pass against that version's own gradient. It tests the slope of the function you coded, not whether you coded the right function.

> [!question] Problem 3: Two temperatures, one truth  
> A data table has columns `[1, C, F]`: a constant, Celsius and Fahrenheit, with $F = 1.8C + 32$ exactly. It has 500 rows with many different temperatures.
>
> A teammate claims: "We have far more rows than weights, so the best weights are unique."
>
> 1. Prove or disprove the claim.
> 2. What is the rank of $X$? Is $X^TX$ invertible?
> 3. Would two models with different weights ever disagree on a new row?

> [!check]- Answer & Why
>
> 1. **False.** Take $w_a = (0, 0, 1)$, which predicts $F$. Take $w_b = (32, 1.8, 0)$, which predicts $32 + 1.8C = F$. The weights differ, but every prediction matches, so their losses are equal. Adding the zero recipe $(32, 1.8, -1)$ to any best $w$ gives another best $w$.
> 2. The rank is 2: the columns `1` and `C` are independent, and `F` is a combination of them. $X^TX$ is $3 \times 3$ but **not** invertible, because the same zero recipe sends it to zero.
> 3. Yes, if the new row breaks the relationship, for example through a mistyped $F$. Then $w_a$ follows the typed $F$ and $w_b$ follows $C$.
>
> Row count does not create independent columns. One counterexample is enough to defeat the general claim.

> [!question] Problem 4: The alarm and the small test set  
> Fraud occurs in 1% of transactions. A flagger catches 90% of fraud and falsely flags 5% of honest transactions.
>
> 1. Find $P(\text{fraud} \mid \text{flag})$.
> 2. Compare the flagger's accuracy with a rule that never flags.
> 3. On 100 independent test rows, a different model is right on 90. Estimate the standard error of its accuracy.
> 4. Someone copies every row four times and recomputes. What happens to the naive standard error, and to the real uncertainty?

> [!check]- Answer & Why
>
> 1. $\dfrac{0.01 \times 0.90}{0.01 \times 0.90 + 0.99 \times 0.05} = \dfrac{0.009}{0.0585} = \dfrac{2}{13} \approx 0.154$. Most flags are false.
> 2. The flagger is right with probability $0.009 + 0.99 \times 0.95 = 0.9495$. Never flagging scores $0.99$ but catches no fraud. Accuracy alone hides what you care about.
> 3. Each row is a 0/1 value with mean $0.9$. With divisor $n-1$, $s = \sqrt{\frac{100}{99}\times 0.9 \times 0.1} \approx 0.302$, so $\text{SE} = s/\sqrt{100} \approx 0.030$.
> 4. The naive value with $n = 400$ drops to about $0.015$. The real uncertainty stays near $0.030$, because copies add no information. The formula assumed independent rows.

### Novel Transfer Challenge

> [!question] Blending two thermometers  
> Two sensors measure the same true temperature $T$. Their readings are $X = T + e_X$ and $Y = T + e_Y$. Both errors have mean 0, with $\mathrm{Var}(e_X) = 4$ and $\mathrm{Var}(e_Y) = 1$. You report $Z = aX + (1-a)Y$.
>
> 1. Is $Z$ unbiased for every $a$?
> 2. With independent errors, which $a$ gives the smallest error variance? Should you simply throw away the noisier sensor?
> 3. Now suppose $e_X = 2e_Y$ always. What happens with your $a$ from part 2? Which $a$ is best now?
> 4. In practice the variances are unknown and estimated from calibration readings. In a `fit`/`predict` design, where does $a$ get computed?

> [!check]- Answer & Why
>
> 1. Yes. $E[Z - T] = aE[e_X] + (1-a)E[e_Y] = 0$.
> 2. $V(a) = 4a^2 + (1-a)^2$, since the covariance is zero. Then $V'(a) = 8a - 2(1-a) = 0$ gives $a = 0.2$, and $V'' = 10 > 0$. The variance is $V(0.2) = 0.8$, which beats the better sensor alone ($1$). **Keep the noisy sensor**, with a small weight.
> 3. The error is $Z - T = 2a\,e_Y + (1-a)\,e_Y = (1+a)\,e_Y$, so $V(a) = (1+a)^2$. At $a = 0.2$ this is $1.44$, **worse** than using $Y$ alone. If negative weights are allowed, $a = -1$ gives $Z = 2Y - X = T$ exactly. If you require $0 \le a \le 1$, the best choice is the end point $a = 0$.
> 4. In `fit`, using calibration rows only, stored as `self.a_`. `predict` reads it and changes nothing. Its value is an **estimate**, so it would vary from one calibration sample to another.
>
> **Why this matters:** one rule for combining readings can help or hurt depending entirely on covariance. Check the assumption about how errors arise before you trust the formula.
