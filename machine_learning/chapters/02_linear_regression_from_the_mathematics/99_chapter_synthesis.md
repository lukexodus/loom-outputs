## Chapter 2 Synthesis: Linear Regression from the Mathematics

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    D["Training rows: inputs and targets"] --> P["Feature map φ builds the columns of X"]
    P --> M["Prediction ŷ = Xw, linear in the weights"]
    M --> R["Residual r = y − ŷ"]

    N["Assumption: independent Gaussian noise, constant variance"] --> ML["Maximize the likelihood"]
    ML -->|"logarithm gives constant − SSR / 2σ²"| S["Minimize squared error"]
    R --> S

    S -->|"set every partial derivative to zero"| E["Normal equations: XᵀXw = Xᵀy"]
    E -->|"one feature plus intercept"| F["Closed-form slope and intercept"]
    E --> O["Xᵀr = 0: ŷ is the projection of y onto the column space"]
    E --> U{"Are the columns independent?"}
    U -->|"yes"| U1["One unique set of weights"]
    U -->|"no"| U2["Many weight vectors, same predictions"]

    O --> G["Residual plot: is any shape left?"]
    G -->|"bend"| P
    G -->|"changing spread or dependence"| N

    O --> T["Training fit: R² and MSE"]
    T --> H["Held-out test set: does it predict new rows?"]
```

The arrows back from the residual plot are the working loop: fit, inspect what is left, then revise the columns or the noise assumption. Make those revisions without looking at the test set.

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **One-feature formulas** vs **normal equations** | There is one feature and an intercept. | There are several columns, including feature-mapped ones. | Fitting features one at a time and combining the slopes gives wrong weights when features are correlated. |
| **Residual** vs **noise** | You mean actual minus *fitted*, which you can compute. | You mean actual minus the *true* line, which you cannot observe. | Treating residuals summing to zero as proof that the noise is well behaved. |
| **Least squares** vs **maximum likelihood** | You want the closest fit under squared error. | You have stated a noise model and want the weights that make the data most likely. | Claiming the two always agree. The agreement shown here needs the Gaussian assumptions. |
| $X^\top r = 0$ vs **residual plot** | You are checking that the solver solved the problem. | You are checking whether the model suits the data. | A correctly solved wrong model passes the first check. |
| **Training score** vs **test score** | You are describing fit to the rows used. | You are estimating performance on unseen rows. | Extra columns look like progress because training error cannot rise. |
| **Linear in the weights** vs **linear in $x$** | You are asking whether the normal equations apply. | You are asking whether the graph is a straight line or flat surface. | Rejecting $w_0 + w_1x^2$ as "not linear regression". |
| **Trusting predictions** vs **trusting individual weights** | New inputs resemble the training inputs. | Columns are clearly independent and you need to interpret an effect. | Reading meaning into weights that could change greatly without changing the fit. |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: The check that passed  
> You have five rows: $x = (-2, -1, 0, 1, 2)$ and $y = (4, 2, 2, 4, 8)$.
>
> 1. Fit a straight line with an intercept.
> 2. Compute the residuals and $R^2$.
> 3. A teammate says, "Both residual invariants hold, so the line is the right model." Respond, and propose a fix.

> [!check]- Answer & Why  
> **Fit.** $\bar x = 0$ and $\bar y = 4$. The slope is $w = \sum x_iy_i / \sum x_i^2 = 10/10 = 1$, so $\hat y = 4 + x$.
>
> **Residuals.** $r = (2, -1, -2, -1, 2)$. Here $SSE = 14$ and $SST = 24$, so $R^2 = 1 - 14/24 \approx 0.417$.
>
> **The claim.** $\sum r_i = 0$ and $\sum x_ir_i = 0$ both hold. They show this is the best *straight line*. They say nothing about whether a line is the right shape. The residuals are positive, negative, then positive, which is a clear bend.
>
> **Fix.** Add an $x^2$ column. The normal equations become
>
> $$
> 5w_0 + 10w_2 = 20, \quad 10w_1 = 10, \quad 10w_0 + 34w_2 = 54
> $$
>
> which give $w = (2, 1, 1)$, so $\hat y = 2 + x + x^2$. It passes through all five points. That is a perfect *training* fit on very few rows, so it still needs checking on new data.

> [!question] Problem 2: Audit this code  
> `x` and `y` are one-dimensional NumPy arrays. The goal is to fit $\hat y = w_0 + w_1x + w_2x^2$.
>
> 
>
```python
X = np.column_stack([x, x**2])
w = np.linalg.inv(X.T @ X) @ X.T @ y
r = X @ w - y
print("check:", r.sum())
```
>
> The printed value is far from zero, and a teammate blames floating-point rounding. Find the problems.

> [!check]- Answer & Why
>
> 1. **The ones column is missing.** The code fits $w_1x + w_2x^2$, forcing the curve through the origin. Without that column, nothing forces the residuals to sum to zero. This explains the printout, not rounding.
> 2. **The inverse is unnecessary.** You only need to solve a system, and forming the inverse adds work and can lose accuracy.
> 3. **The residual sign is reversed.** It should be actual minus predicted.
>
> 
>
```python
X = np.column_stack([np.ones(len(x)), x, x**2])
w = np.linalg.solve(X.T @ X, X.T @ y)
r = y - X @ w
print("check:", X.T @ r)  # every entry should be near 0
```
>
> If the columns may be dependent or nearly so, `np.linalg.lstsq(X, y, rcond=None)[0]` is the sturdier choice, because it works from `X` directly.

> [!question] Problem 3: Two answers, one dataset  
> A model predicts a machine's power draw from temperature, using columns for ones, Celsius and Fahrenheit ($F = 32 + 1.8C$). Ana reports weights $(10, 2, 0)$. Ben reports $(-150, -7, 5)$, listed as intercept, Celsius, Fahrenheit.
>
> 1. Can both be least squares solutions?
> 2. Ben concludes that "power falls as Celsius rises." Is that justified?
> 3. Which set of weights has the higher Gaussian likelihood, at the same $\sigma$?

> [!check]- Answer & Why
>
> 1. **Yes, if one of them is.** Substitute into Ben's model: $-150 - 7C + 5(32 + 1.8C) = 10 + 2C$. The predictions are identical for every row that obeys the conversion.
> 2. **No.** The Fahrenheit column is built from the ones and Celsius columns, so the individual weights are not determined. You cannot change $C$ while holding $F$ fixed.
> 3. **Neither.** Same predictions give the same SSR, so the likelihood is the same. The data cannot choose between them.
>
> **Fix:** drop one temperature column, then interpret the remaining weight.

> [!question] Problem 4: One number is impossible  
> Polynomial models were fitted by least squares to the same training rows. Each one includes all the columns of the lower degrees.
>
| Degree | Training MSE | Test MSE |
| --- | --- | --- |
| 1 | 9.0 | 9.6 |
| 3 | 2.1 | 2.4 |
| 5 | 2.3 | 2.5 |
| 12 | 1.4 | 31.0 |
>
> Which entry signals a fault? What is happening at degree 12? What is wrong with choosing the degree from this table and then reporting its test MSE?

> [!check]- Answer & Why  
> **The fault** is the degree 5 training MSE of 2.3. Degree 5 can copy degree 3 by setting the extra weights to zero, so its best training error cannot exceed 2.1. Suspect a code bug, different rows, or numerical trouble from nearly collinear powers of $x$.
>
> **Degree 12** shows overfitting: training error is low while test error is large.
>
> **The evaluation problem:** if the test set picks the degree, it has influenced the model, so its score is likely to be optimistic. Choose using a separate **validation** set carved from the non-test data. Then use the test set once, for the final report. Fix the degree 5 fault before choosing anything.

### Novel Transfer Challenge

> [!question] The daily temperature cycle  
> A greenhouse sensor follows a 24-hour cycle. You want to fit
>
> $$
> \hat y = c + A\sin\left(\tfrac{2\pi t}{24} + \varphi\right)
> $$
>
> where $c$, $A$ and $\varphi$ are unknown. Your readings are:
>
| Hour $t$ | 0 | 6 | 12 | 18 |
| --- | --- | --- | --- | --- |
| Temperature $y$ | 17 | 27 | 21 | 15 |
>
> 1. $\varphi$ sits inside a sine. Can you still use linear least squares? *Hint:* expand $\sin(\theta + \varphi)$.
> 2. Fit the model and compute $R^2$.
> 3. A colleague says, "$R^2$ is above 0.95, so deploy it." What would you check first?
> 4. Readings taken minutes apart tend to share the same errors. What does this affect?

> [!check]- Answer & Why  
> **1. Change the parameters.** Let $\theta = 2\pi t/24$. Then
>
> $$
> A\sin(\theta + \varphi) = a\sin\theta + b\cos\theta, \quad a = A\cos\varphi, \quad b = A\sin\varphi
> $$
>
> The unknowns $c, a, b$ now enter linearly, with feature map $\phi(t) = (1, \sin\theta, \cos\theta)$.
>
> **2. Fit.** The columns are $(1,1,1,1)$, $(0,1,0,-1)$ and $(1,0,-1,0)$. They are mutually perpendicular, so $X^\top X$ is diagonal and each weight solves separately:
>
> - $c = 80/4 = 20$
> - $a = (27 - 15)/2 = 6$
> - $b = (17 - 21)/2 = -2$
>
> The predictions are $(18, 26, 22, 14)$ and the residuals are $(-1, 1, -1, 1)$. With $SSE = 4$ and $SST = 84$, $R^2 = 1 - 4/84 \approx 0.952$.
>
> Converting back, $A = \sqrt{a^2 + b^2} = \sqrt{40} \approx 6.32$ and $\varphi = \operatorname{atan2}(-2, 6) \approx -0.32$ radians.
>
> **3. Check new data.** Three weights fitted to four readings leave very little to test the shape. Collect more readings, plot residuals against time, and evaluate on **whole later days**. Randomly splitting neighbouring readings puts near-copies in both training and test, which makes the score look better than real forecasting would be.
>
> **4. The noise assumption.** The errors are no longer independent, so the likelihood is not a simple product of one term per reading. You can still compute the least squares fit, but the maximum likelihood argument from this chapter no longer justifies it.
