## Chapter 5 Synthesis: Logistic Regression and Classification

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Raw inputs"] -->|"feature map, training mean and std"| X["Features x"]
    X --> Z["Linear scores z<br/>(log-odds or class scores)"]
    W["Weights and intercept"] --> Z
    Z -->|"two classes"| S["Sigmoid: one probability p"]
    Z -->|"one of K classes"| M["Softmax: K probabilities"]
    Y["Observed labels"] --> L["Likelihood gives cross-entropy"]
    S --> L
    M --> L
    L --> J["Objective J = data loss + penalty"]
    J --> G["Gradient: inputs times errors + λw"]
    G -->|"descent step"| W
    S --> T["Threshold"]
    M --> A["Argmax"]
    T --> D["Class decision"]
    A --> D
    D --> E["Held-out evaluation against a baseline"]
    E -->|"poor result: question the features"| X
```

The loop through $J$ and the gradient **fits** the model. The path through the decision and held-out data **judges** it.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| Score $z$ vs probability $p$ | Adding feature effects (log-odds) | Stating the chance of a class | Claiming each feature unit adds fixed probability |
| Softmax vs separate sigmoids | Exactly one class is true | Several labels can be true together | Softmax forces co-occurring labels to compete |
| Cross-entropy vs squared error | Fitting a probabilistic classifier | Fitting a numeric target, as in linear regression | Confidently wrong rows barely move under squared error on a sigmoid |
| $J$ vs accuracy | Training and judging convergence | Reporting how often decisions are right | Accuracy has zero slope almost everywhere, so it cannot guide descent |
| Penalty $\lambda$ vs threshold $t$ | Controlling weight size during fitting | Changing which errors you make at decision time | Refitting with a new $\lambda$ when only the alarm level needed to change |
| New feature vs more optimization | The current boundary shape cannot fit the pattern | $J$ or the gradient norm shows you have not converged | Running XOR longer and expecting progress |
| Converged vs generalizes | Describing the optimizer on training rows | Describing performance on unseen rows | Shipping a model that only finished training |

### Interleaved Practice Set

> [!question] 1. One row, end to end  
> A fitted model has $b=-1$, $w_1=0.8$, $w_2=-0.5$ on standardized features. The training statistics are: $x_1$ mean 10, std 2; $x_2$ mean 50, std 10. A new row has raw values $x_1=14$, $x_2=40$, and its true label turns out to be $0$.
>
> 1. Find $p$ and this row's loss.
> 2. Ignoring the penalty, which way would a gradient step on this row move $b$, $w_1$ and $w_2$?
> 3. What would go wrong if `predict` computed the mean and std from this one row?

> [!check]- Answer & Why
>
> 1. The standardized values are $(2, -1)$, so $z = -1 + 0.8(2) + (-0.5)(-1) = 1.1$. Then $p = \sigma(1.1) \approx 0.750$. The loss is $-\ln(1-p) = \ln(1+e^{1.1}) \approx 1.387$.
> 2. The error is $p-y \approx 0.750$. The gradient is about $0.750$ for $b$, $1.50$ for $w_1$ and $-0.75$ for $w_2$. Descent subtracts it, so **$b$ decreases, $w_1$ decreases and $w_2$ increases**. All three changes lower $z$ for this row.
> 3. A single row has std $0$, so you would divide zero by zero. With a larger batch it would not crash, but each row's prediction would depend on which other rows came with it.

> [!question] 2. Review this training step  
> The first column of `X_b` is all ones, and `w[0]` is the intercept.
>
> 
>
```python
z = X_b @ w
p = 1 / (1 + np.exp(-z))
loss = -np.mean(y_b*np.log(p) + (1-y_b)*np.log(1-p))
grad = (X_b.T @ (p - y_b) + lam * w) / len(y_b)
w -= lr * grad
```
>
> Find the problems and say how you would check your fix.

> [!check]- Answer & Why
>
> - `np.log(p)` or `np.log(1-p)` can give `inf` or `nan` when the sigmoid saturates.
> - $\lambda w$ is divided by the batch size, so changing the batch size changes the penalty strength.
> - The intercept is penalized.
> - `loss` is only the batch data loss. It is not $J$, so it should not be used to judge convergence.
>
> 
>
```python
z = X_b @ w
p = np.exp(-np.logaddexp(0, -z))      # sigmoid
pen = w.copy()
pen[0] = 0
grad = X_b.T @ (p - y_b) / len(y_b) + lam * pen
w -= lr * grad

# monitor on ALL training rows
za = X @ w
J = np.mean(np.logaddexp(0, za) - y*za) + 0.5*lam*np.sum(w[1:]**2)
```
>
> Check it with finite differences: compare the gradient formula against small changes in $J$, using the **same rows** for both.

> [!question] 3. Same winner, different loss  
> A three-class model gives scores $(2, 1, 0)$. The true class is the second one.
>
> 1. Find the probabilities, the loss and the error vector $p-y$.
> 2. What changes if you add $100$ to every score?
> 3. What changes if you multiply every score by $5$?

> [!check]- Answer & Why
>
> 1. $p \approx (0.665,\ 0.245,\ 0.090)$. The loss is $-\ln 0.245 \approx 1.408$. The error is $(0.665,\ -0.755,\ 0.090)$, which sums to zero. Descent pushes the true score up and the other two down.
> 2. **Nothing changes** mathematically, because only score differences matter. In code, subtract the maximum first to avoid overflow.
> 3. $p \approx (0.993,\ 0.0067,\ 0.00005)$, and the loss rises to about $5.01$. The argmax is the same, so accuracy is unchanged. The model has become far more confident in the same wrong answer.

> [!question] 4. Stuck at chance  
> You train on the four XOR points using $x_1, x_2 \in \{0,1\}$. Starting from zero weights, the gradient is zero and the loss stays at $0.693$. A teammate suggests a larger learning rate. What do you do instead, and what new risk appears?

> [!check]- Answer & Why  
> A larger step times a zero gradient is still zero. The loss is convex, so this is already the best that a linear boundary can do: every $p=0.5$, and the loss is $\ln 2$.
>
> Add the feature $x_1x_2$. For example, $z = k(2x_1 + 2x_2 - 4x_1x_2 - 1)$ with $k>0$ classifies all four points correctly.
>
> The new risk is that the data is now **separable**. Without a penalty, increasing $k$ keeps lowering the loss, so no finite best weights exist. A small positive $\lambda$ keeps them finite while still allowing a correct fit.

### Novel Transfer Challenge

> [!question] The greenhouse monitor  
> Each pot is in exactly one watering state: **dry**, **fine** or **waterlogged**. The only input is standardized soil moisture $x$. A softmax model has learned:
>
> $$
> z_{\text{dry}}=-2x,\qquad z_{\text{fine}}=1,\qquad z_{\text{wet}}=2x
> $$
>
> 1. For which $x$ does the model predict **fine**? What are the probabilities at $x=0.5$?
> 2. A colleague proposes a simpler binary model, "fine or not fine", using $x$ alone. What goes wrong, and what is the fix?
> 3. The team now wants to detect **mold**, which can appear in any watering state. Should it be a fourth softmax class?
> 4. Missing mold is costly, so they want an alert when $p_{\text{mold}} > 0.2$. What score does that correspond to?

> [!check]- Answer & Why
>
> 1. Fine wins when $1>-2x$ and $1>2x$, so for $-0.5<x<0.5$. At $x=0.5$ the scores are $(-1, 1, 1)$, giving probabilities of about $(0.063,\ 0.468,\ 0.468)$. A softmax boundary is a **tie between the top scores**, not necessarily a point where $p=0.5$.
> 2. A linear binary score in one feature changes sign at most once, so it cannot select a middle interval. Add $x^2$: for example, $z_{\text{fine}} = k(0.25-x^2)$ with $k>0$. The three-class model manages the interval because it compares three lines.
> 3. **No.** Mold is not mutually exclusive with the watering states. Keep the softmax for watering and add a separate sigmoid model for mold. It will probably need inputs beyond soil moisture, such as humidity, and you should test that on held-out data.
> 4. $z = \ln(0.2/0.8) = \ln 0.25 \approx -1.386$. This changes the decision rule, not the fitted weights. Choose the threshold using validation data, and check that the probabilities are reliable enough to support it.
