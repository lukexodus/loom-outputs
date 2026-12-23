## Least Squares as Maximum Likelihood

### Advance Organizer

**Where you are.** You can already fit a line, or a model with many features, by making the sum of squared residuals as small as possible. This unit answers the question left open: **why squares**, and not absolute values or fourth powers?

**Three refreshers:**

- **Logarithms (ch00.it04):** $\ln$ is the inverse of $e^{(\cdot)}$, turns products into sums, and gets bigger whenever its input gets bigger.
- **Random variables (ch00.it15):** a random variable is a number that varies by chance, and for a continuous one the area under its **density** curve gives probability.
- **Normal equations (ch02.it02):** the weights minimizing $\lVert y - Xw\rVert^2$ satisfy $X^\top X w = X^\top y$.

**Words used below:**

- **Noise:** the part of an observed value that the model's prediction does not account for.
- **$\prod_{i=1}^{n}$:** like $\sum$, but you *multiply* the terms.
- **argmax:** the input that makes a function largest (argmin makes it smallest).

**The problem solved.** You will state an assumption about how the data were produced, and show that least squares follows from it.

> [!question] Entry Prediction  
> A plant is measured with a shaky ruler on days $x = 0, 1, 2$. The readings are $y = 1, 4, 4$ cm. Two candidate lines:
>
> - **Line A:** $\hat y = 1.5 + 1.5x$. It passes through **none** of the points.
> - **Line B:** $\hat y = 1 + 1.5x$. It passes exactly through **two** of the points.
>
> Suppose ruler errors follow a bell curve centred on zero, and small errors are more common than large ones. Under which line are these three readings more plausible? Write down your choice and one reason.

> [!check]- Answer & Why  
> **Line A**, by a factor of about 1.46. Line B gets two perfect hits but needs one error of 1.5 cm. Line A needs errors of 0.5, 1 and 0.5 cm. Under a bell curve, the penalty grows with the *square* of the error, so one large miss costs more than several moderate ones. You will compute both numbers below.

### Concrete-to-Abstract Model

#### Step 1: Say how a reading is produced (the noise model)

A **noise model** is a stated assumption about how observed values scatter around the model's predictions. Ours is:

$$
y_i = x_i \cdot w + \varepsilon_i, \qquad \varepsilon_i \sim \text{Gaussian}(0, \sigma^2)
$$

- $x_i = (1, \text{day}_i)$ is one row of the design matrix, and $w = (\text{intercept}, \text{slope})$.
- $\varepsilon_i$ is the random ruler error on reading $i$.
- The errors are **independent**, and all have the **same** standard deviation $\sigma$.

Adding the fixed number $x_i \cdot w$ to a Gaussian moves its centre and leaves its spread alone. So each $y_i$ is Gaussian, centred on the line, with variance $\sigma^2$.

We take $\sigma = 1$ cm as known, to keep the arithmetic simple.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 310" width="100%" style="max-width:460px" role="img">  
<title>Gaussian noise centred on line A (svg_diagram)</title>  
<text x="10" y="18" font-size="13" fill="currentColor">Line A with a bell curve at each day (svg_diagram)</text>  
<line x1="35" y1="280" x2="440" y2="280" stroke="currentColor" stroke-width="1" />  
<line x1="80" y1="75" x2="80" y2="280" stroke="currentColor" stroke-width="0.7" stroke-dasharray="2 4" />  
<line x1="220" y1="45" x2="220" y2="280" stroke="currentColor" stroke-width="0.7" stroke-dasharray="2 4" />  
<line x1="360" y1="30" x2="360" y2="280" stroke="currentColor" stroke-width="0.7" stroke-dasharray="2 4" />  
<line x1="38" y1="208.5" x2="402" y2="91.5" stroke="`#2f7ed8`" stroke-width="2" />  
<polyline fill="none" stroke="`#d9822b`" stroke-width="1.5" points="82.2,270 86.7,255 96.2,240 110.2,225 124,210 129.9,195 124,180 110.2,165 96.2,150 86.7,135 82.2,120" />  
<polyline fill="none" stroke="`#d9822b`" stroke-width="1.5" points="222.2,225 226.7,210 236.2,195 250.2,180 264,165 269.9,150 264,135 250.2,120 236.2,105 226.7,90 222.2,75" />  
<polyline fill="none" stroke="`#d9822b`" stroke-width="1.5" points="362.2,180 366.7,165 376.2,150 390.2,135 404,120 409.9,105 404,90 390.2,75 376.2,60 366.7,45 362.2,30" />  
<line x1="80" y1="210" x2="124" y2="210" stroke="`#d9822b`" stroke-width="3" />  
<line x1="220" y1="120" x2="250.2" y2="120" stroke="`#d9822b`" stroke-width="3" />  
<line x1="360" y1="120" x2="404" y2="120" stroke="`#d9822b`" stroke-width="3" />  
<circle cx="80" cy="210" r="5" fill="currentColor" />  
<circle cx="220" cy="120" r="5" fill="currentColor" />  
<circle cx="360" cy="120" r="5" fill="currentColor" />  
<text x="130" y="222" font-size="12" fill="currentColor">density 0.352</text>  
<text x="164" y="116" font-size="12" fill="currentColor">0.242</text>  
<text x="410" y="125" font-size="12" fill="currentColor">0.352</text>  
<text x="66" y="298" font-size="12" fill="currentColor">day 0</text>  
<text x="206" y="298" font-size="12" fill="currentColor">day 1</text>  
<text x="346" y="298" font-size="12" fill="currentColor">day 2</text>  
</svg>

The thick orange bar at each point is the height of the bell curve at the observed reading. A point near the line gets a long bar.

#### Step 2: Score each reading, then combine

The Gaussian density of a residual $r = y - \hat y$ is

$$
\frac{1}{\sqrt{2\pi\sigma^2}}\, e^{-r^2/(2\sigma^2)}
$$

| Day | $y$ | A: $\hat y$ | A: $r$ | A: density | B: $\hat y$ | B: $r$ | B: density |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1.5 | −0.5 | 0.352 | 1.0 | 0 | 0.399 |
| 1 | 4 | 3.0 | +1.0 | 0.242 | 2.5 | +1.5 | 0.130 |
| 2 | 4 | 4.5 | −0.5 | 0.352 | 4.0 | 0 | 0.399 |
| **Product** |  |  |  | **0.0300** |  |  | **0.0206** |

We multiply because the errors are independent.

The **likelihood of parameters** $w$ is the density of the data you actually observed, computed as if $w$ were the weights, and viewed as a function of $w$:

$$
L(w) = \prod_{i=1}^{n} p(y_i \mid x_i; w)
$$

Read $p(y_i \mid x_i; w)$ as "the density of $y_i$, given input $x_i$, computed using weights $w$". The data stay fixed while $w$ changes.

**Maximum likelihood estimation (MLE)** is the rule: choose the $w$ with the largest likelihood.

$$
\hat w = \arg\max_w L(w)
$$

#### Step 3: Take logs

The **log-likelihood** is $\ln L(w)$. It helps in three ways:

1. **Same winner.** If $L(w_1) > L(w_2) > 0$, then $\ln L(w_1) > \ln L(w_2)$. So the argmax does not move.
2. **Easier algebra.** The product becomes a sum, and $\ln$ undoes the exponential.
3. **Safer computing.** $0.35^{1000}$ is about $10^{-456}$, which a standard Python float stores as 0. The sum of 1000 logs is an ordinary number.

```mermaid
flowchart TD
    A["Noise model: y_i = x_i · w + e_i, with e_i Gaussian(0, σ²)"] -->|"shift each Gaussian by x_i · w"| B["Density of each y_i, centred on the line"]
    B -->|"uses independence"| C["Likelihood L(w) = product of n densities"]
    C -->|"ln is increasing, so same best w"| D["Log-likelihood = sum of n log densities"]
    D -->|"uses one shared σ"| E["ln L(w) = constant − SSR(w) / (2σ²)"]
    E -->|"drop the constant, flip the sign"| F["Minimize SSR(w)"]
    F --> G["Normal equations: XᵀX w = Xᵀy"]
```

Here **SSR** means the sum of squared residuals.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: the derivation

**1. Write the likelihood.** *Why: independence lets densities multiply.*

$$
L(w) = \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi\sigma^2}} \exp\!\left(-\frac{(y_i - x_i\cdot w)^2}{2\sigma^2}\right)
$$

**2. Take $\ln$.** *Why: a product becomes a sum, and $\ln(e^z) = z$.*

$$
\ln L(w) = \sum_{i=1}^{n}\left[-\tfrac{1}{2}\ln(2\pi\sigma^2) - \frac{(y_i - x_i\cdot w)^2}{2\sigma^2}\right]
$$

**3. Split the sum.** *Why: sums are linear, and $\sigma$ is the same in every row, so it factors out.*

$$
\ln L(w) = \underbrace{-\tfrac{n}{2}\ln(2\pi\sigma^2)}_{\text{no } w \text{ here}} \;-\; \underbrace{\frac{1}{2\sigma^2}}_{\text{positive}} \sum_{i=1}^{n}(y_i - x_i\cdot w)^2
$$

**4. Read off the winner.** *Why: a constant does not change which $w$ wins. Multiplying by a positive number does not either. The minus sign turns "largest" into "smallest".*

$$
\arg\max_w \ln L(w) = \arg\min_w \lVert y - Xw\rVert^2
$$

**The maximum likelihood weights are the least-squares weights.**

**5. Solve for the plant data.** *Why: you already know how to find this minimum.*

$$
X^\top X = \begin{bmatrix}3 & 3\\ 3 & 5\end{bmatrix},\quad X^\top y = \begin{bmatrix}9\\12\end{bmatrix} \;\Rightarrow\; \hat w = (1.5,\ 1.5)
$$

So Line A is the best of *all* lines, not just better than B.

**6. Check the numbers.** $\ln L_A = -2.757 - \tfrac{1.5}{2} = -3.507$ and $\ln L_B = -2.757 - \tfrac{2.25}{2} = -3.882$. The gap is $0.375$, and $e^{0.375} \approx 1.46$, matching $0.0300 / 0.0206$.

If $X$ does not have full column rank, several weight vectors tie for both the smallest SSR and the largest likelihood. The equivalence still holds, but the winner is not unique.

#### Runnable check

```python
import numpy as np

def log_likelihood(w, X, y, sigma):
    """Return ln L(w) for independent Gaussian noise with one shared sigma."""
    r = y - X @ w                              # one residual per row
    n = len(y)
    return -n / 2 * np.log(2 * np.pi * sigma**2) - np.sum(r**2) / (2 * sigma**2)

X = np.array([[1.0, 0.0], [1.0, 1.0], [1.0, 2.0]])
y = np.array([1.0, 4.0, 4.0])
w_ls = np.linalg.solve(X.T @ X, X.T @ y)       # solves the linear system Aw = b

assert np.allclose(w_ls, [1.5, 1.5])
assert np.isclose(log_likelihood(w_ls, X, y, 1.0), -3.50682, atol=1e-4)

rng = np.random.default_rng(0)
for sigma in [0.5, 1.0, 10.0]:
    for _ in range(1000):
        other = w_ls + rng.normal(size=2)      # a randomly nudged candidate
        assert log_likelihood(other, X, y, sigma) < log_likelihood(w_ls, X, y, sigma)

print("least-squares weights beat every nudged candidate")
```

Changing $\sigma$ changes the likelihood *values*, but not *which* $w$ wins. The random trials illustrate the result, and the derivation above is what proves it.

#### Faded Practice

> [!question] Complete the derivation  
> Three readings of one fixed length are $y = 2, 3, 10$. The model is $y_i = c + \varepsilon_i$, with independent Gaussian errors and $\sigma = 2$.
>
> **Given:**
>
> $$
> \ln L(c) = -\tfrac{3}{2}\ln(8\pi) - \tfrac{1}{8}\left[(2-c)^2 + (3-c)^2 + (10-c)^2\right]
> $$
>
> 1. Maximizing $\ln L(c)$ is the same as minimizing ______, because ______.
> 2. Setting the derivative to zero gives $\hat c =$ ______.
> 3. $\ln L(\hat c) - \ln L(3) =$ ______, so $L(\hat c)/L(3) \approx$ ______.

> [!check]- Answer & Why
>
> 1. Minimize $(2-c)^2 + (3-c)^2 + (10-c)^2$. The first term has no $c$, and the factor $\tfrac18$ is positive, while the minus sign flips max into min.
> 2. $-2[(2-c)+(3-c)+(10-c)] = 0$ gives $15 - 3c = 0$, so $\hat c = 5$. The second derivative is $6 > 0$, confirming a minimum. This is the **mean**: under this noise model, averaging is maximum likelihood.
> 3. SSR at 5 is $9+4+25 = 38$. SSR at 3 is $1+0+49 = 50$. The difference in $\ln L$ is $(50-38)/8 = 1.5$, so the ratio is $e^{1.5} \approx 4.48$.

#### Misconception Repair 1: "Likelihood is the probability that the parameters are correct"

**It is not.** Likelihood scores the *data* under each candidate.

Toss a coin twice and get two heads. Compare two candidates for its chance of heads, $\theta$:

| Candidate | $L(\theta) = \theta^2$ |
| --- | --- |
| Fair, $\theta = 0.5$ | 0.25 |
| Two-headed, $\theta = 1$ | 1.00 |

The likelihoods add to 1.25, so they cannot be probabilities of the two candidates. Densities can even exceed 1 on their own: with $\sigma = 0.1$, the density at zero residual is about 3.99.

To get the probability of a candidate, **Bayes' rule** also needs how common each candidate was *before* the data. If only 1 coin in 1000 is two-headed:

$$
P(\text{two-headed} \mid HH) = \frac{1 \times 0.001}{1 \times 0.001 + 0.25 \times 0.999} \approx 0.004
$$

The two-headed candidate has the highest likelihood, yet only a 0.4% probability.

#### Misconception Repair 2: "Linear regression requires Gaussian features"

**It does not.** Look at step 1 of the derivation: every density is for $y_i$ *given* $x_i$. The features are treated as known numbers and never get a distribution. The Gaussian assumption is about the **errors**.

Here the feature is a 0/1 flag, which is nothing like a bell curve:

```python
import numpy as np

rng = np.random.default_rng(1)
flag = np.repeat([0.0, 1.0], 1000)
y = 2 + 5 * flag + rng.normal(0, 1, size=2000)
X = np.column_stack([np.ones(2000), flag])
w = np.linalg.solve(X.T @ X, X.T @ y)
assert np.allclose(w, [2, 5], atol=0.3)
```

Even $y$ taken all together has two humps, near 2 and near 7. That is fine, because the scatter *around each prediction* is Gaussian.

#### Boundary: where the justification breaks

The normal equations will return numbers in every case below. What you lose is the claim that those numbers are the maximum likelihood weights.

| Broken assumption | Example | What goes wrong in the derivation |
| --- | --- | --- |
| Independence | One bad ruler position affects several readings together | The densities can no longer simply be multiplied |
| Constant variance | A good ruler on some days, a poor one on others | $\sigma$ differs by row and cannot be factored out |
| Gaussian shape | Errors spread uniformly within a fixed limit | The log densities are not squared residuals |

**Counterexample for shape.** Readings of one length are $0, 5, 5$, and errors are uniform on $[-2.6,\, 2.6]$. Least squares gives the mean, $c \approx 3.33$. That makes the first error $-3.33$, which is impossible under this model, so $L = 0$. The choice $c = 2.5$ keeps all errors within the limit and has $L = (1/5.2)^3 \approx 0.0071$.

These conditions are about this *justification*. Meeting them also assumes the straight-line form is right. A **residual plot** helps you check: a curve suggests the wrong form, and a funnel shape suggests unequal variance.

### Exit Check (Production & Transfer)

Work on paper, without scrolling up.

> [!question] 1. Explain the chain  
> In 4 to 6 sentences, explain to a colleague why Gaussian noise leads to squared residuals. Say where you use (a) the Gaussian shape, (b) independence, (c) constant variance, and (d) the logarithm.

> [!check]- Answer & Why  
> A complete answer links these steps:
>
> - **Gaussian shape:** each density contains $e^{-r^2/(2\sigma^2)}$, which is where the square comes from.
> - **Independence:** the likelihood of all the data is the product of the individual densities.
> - **Logarithm:** it turns the product into a sum and cancels the exponential. It keeps the same maximizer because it is strictly increasing.
> - **Constant variance:** $1/(2\sigma^2)$ factors out of the sum, leaving a constant minus a positive multiple of SSR.
>
> So the largest likelihood occurs at the smallest SSR. If your answer said "we use logs to get squares", revise it: the square is already inside the Gaussian, and the log only exposes it.

> [!question] 2. New situation: two instruments  
> The same length is measured twice. A precise instrument reads $10$ cm ($\sigma_1 = 1$). A rough one reads $20$ cm ($\sigma_2 = 2$). The errors are independent and Gaussian. Find the maximum likelihood length $c$. Is it the plain average? Why or why not?

> [!check]- Answer & Why  
> Dropping the terms without $c$:
>
> $$
> \ln L(c) = \text{constant} - \frac{(10-c)^2}{2} - \frac{(20-c)^2}{8}
> $$
>
> Set the derivative to zero: $(10-c) + \dfrac{20-c}{4} = 0$, so $\hat c = 12$. The second derivative is $-1.25 < 0$, confirming a maximum.
>
> The plain average, 15, is what equal-weight least squares gives. Here each squared residual is divided by its **own** variance, so the precise reading counts four times as much. A 5 cm miss by the precise instrument is far less plausible than a 5 cm miss by the rough one.

> [!question] 3. Audit a claim  
> A colleague says: "Line A has likelihood 0.030 and line B has 0.021, so A has a 59% chance of being right. Also, our feature is heavily skewed, so least squares cannot be maximum likelihood." Correct both claims.

> [!check]- Answer & Why  
> **First claim:** $0.030 / (0.030 + 0.021) \approx 0.59$ is a probability only if you *also* assume that A and B are the only possible lines and were equally probable beforehand. Likelihood alone supplies neither assumption.
>
> **Second claim:** a skewed feature does not affect the derivation, which treats each $x_i$ as given. What needs checking is the errors: independent, Gaussian and of constant variance.

### Retention Anchors

**Core primitives**

- **Noise model:** an assumption about how observations scatter around predictions.
- **Likelihood:** the density of the fixed data, viewed as a function of the weights.
- **Maximum likelihood estimation:** choose the weights with the largest likelihood.
- **Log-likelihood:** $\ln L$, a sum with the same maximizer.

**Causal edges**

- Independence → the likelihood is a product.
- Logarithm → the product becomes a sum.
- Gaussian shape → each term contains a squared residual.
- One shared $\sigma$ → $\ln L = \text{constant} - \text{SSR}/(2\sigma^2)$.
- Therefore maximum likelihood = least squares.

**Boundary conditions**

- The equivalence shown here needs **independent, Gaussian errors with constant variance** around a correctly specified line.
- Without them, the fit can still be computed, but this argument no longer justifies it.
- It places **no Gaussian requirement on the features**.
- Likelihood is **not** the probability that the weights are correct.
