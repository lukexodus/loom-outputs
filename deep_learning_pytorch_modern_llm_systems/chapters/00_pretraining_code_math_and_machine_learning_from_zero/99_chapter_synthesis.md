## Chapter 0 Synthesis: Pre-Training: Code, Math, and Machine Learning from Zero

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    FN["Functions: loop, accumulate, return, assert"]
    CLS["Classes: state kept on self"]
    ALG["Algebra and composition"]
    LOG["Exponents and logs: products become sums"]
    SUM["Sums, indices, means"]
    FLT["Floating point: finite range and precision"]
    MAT["Matrices: many dot products at once"]
    DER["Derivative: local sensitivity"]
    CHN["Chain rule: multiply link slopes"]
    GRD["Gradient and downhill step"]
    PRB["Probability and conditioning"]
    EST["Variance, sampling, estimators"]
    MODEL["Model: function with stored parameters"]
    LOSS["Loss: one number for wrongness"]
    TRAIN["Training: update parameters"]
    GEN["Generalization: judge on held-out data"]

    FN -->|"packaged with memory"| CLS
    CLS -->|"holds parameters"| MODEL
    MAT -->|"computes outputs"| MODEL
    ALG -->|"chains rules"| MODEL
    MODEL -->|"predictions"| LOSS
    PRB -->|"scores predictions"| LOSS
    LOG -->|"turns products into sums"| LOSS
    SUM -->|"averages over examples"| LOSS
    FLT -->|"forces safe formulas"| LOSS
    DER --> CHN
    ALG -->|"inner and outer parts"| CHN
    CHN -->|"one slope per parameter"| GRD
    LOSS -->|"what we differentiate"| GRD
    GRD -->|"new = old - rate x gradient"| TRAIN
    TRAIN -->|"changes stored state"| MODEL
    PRB --> EST
    SUM --> EST
    EST -->|"how much to trust a score"| GEN
    LOSS -->|"measured on unseen examples"| GEN
    GEN -->|"guides model choices"| MODEL
```

**The chapter in one sentence:** a model is code holding numbers, the loss says how wrong those numbers are, the gradient says how to change them, and held-out data says whether the change helped beyond the examples used.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if mixed up |
| --- | --- | --- | --- |
| `return` vs `print` | Other code needs the value | A person wants to look at it | The caller receives `None` |
| `b = a` vs `b = a.copy()` (lists) | You want two names for one list | You want a separate snapshot | Your "backup" changes along with the original |
| Local variable vs `self.name` | The value matters only during this call | The value must survive to the next call | The object forgets, or keeps stale state |
| $f(g(x))$ vs $g(f(x))$ | $g$ runs first | $f$ runs first | A different rule, usually a different answer |
| $\ln(ab)$ vs $\ln(a+b)$ | Positive factors: split into $\ln a + \ln b$ | A sum inside: leave it, or factor first | Splitting a sum gives a wrong value |
| Mean of group means vs pooled mean | Each **group** should count equally | Each **example** should count equally | Small groups get too much weight |
| Exponent bits vs mantissa bits | You are asking about range | You are asking about precision | Expecting a huge range to also mean fine detail |
| Element-wise product vs matrix product | Matching positions stay separate | Rows combine with columns and get summed | Code may run and still mean the wrong thing |
| Add slopes vs multiply slopes | Terms sit side by side in a sum | One step feeds the next | Missing or invented factors in the gradient |
| Gradient vs update | You want the uphill slopes | You want the new parameters | Adding the gradient moves uphill |
| $P(A \mid B)$ vs $P(B \mid A)$ | You already know $B$ | You already know $A$ | Wrong denominator |
| Standard deviation vs standard error | Describing how individual values spread | Describing how an estimate would vary across samples | Badly misjudging how certain a result is |
| Bias vs variance of an estimator | It is off in the same direction on average | It jumps around between samples | Collecting more data to fix an offset that will remain |
| Validation vs test | Choosing between options | Giving the final estimate after choices are made | The reported score is optimistic |

### Interleaved Practice Set

> [!question] Problem 1: The long document  
> A model gave these probabilities to the correct next words. A learner scores them with:
>
> 
>
```python
import math

def avg_nll(probs):
    product = 1.0
    for p in probs:
        product = product * p
    print(-math.log(product) / len(probs))
```
>
> 1. What happens for `avg_nll([0.5, 0.25])`, and what does the call give back?
> 2. What happens for `avg_nll([0.1] * 400)`?
> 3. Rewrite the function and give two asserts with hand-derived answers.

> [!check]- Answer & Why
>
> 1. It prints about `1.0397` but gives back `None`, because there is no `return`.
> 2. The true product is $10^{-400}$. That is too close to zero even for Python's 64-bit floats, so `product` becomes `0.0` and `math.log(0.0)` raises `ValueError`.
> 3. Add the logs instead of multiplying the probabilities:
>
> 
>
```python
def avg_nll(probs):
    total = 0.0
    for p in probs:
        total = total - math.log(p)
    return total / len(probs)

assert abs(avg_nll([0.5, 0.25]) - 1.5 * math.log(2)) < 1e-12
assert abs(avg_nll([0.1] * 400) - math.log(10)) < 1e-12
```
>
> **Why:** $-\ln 0.5 - \ln 0.25 = \ln 2 + 2\ln 2 = 3\ln 2$, and dividing by 2 terms gives $1.5\ln 2$. The log form never builds the tiny product. It still needs every probability to be greater than 0.

> [!question] Problem 2: The backup that wasn't
>
> 
>
```python
class Linear:
    def __init__(self, w):
        self.w = w

    def __call__(self, x):
        total = 0.0
        for i in range(len(x)):
            total = total + self.w[i] * x[i]
        return total

start = [1.0, 0.0]
model = Linear(start)
saved = model.w
```
>
> The input is $x = [2, 1]$, the target is $t = 4$, and the loss is $L = (\text{prediction} - t)^2$.
>
> 1. Find the loss and the gradient with respect to the two weights.
> 2. Update `model.w` **in place** with learning rate $0.05$. What do `saved` and `start` hold now?
> 3. Compare the new loss with what a learning rate of $0.3$ would give.

> [!check]- Answer & Why
>
> 1. The prediction is $1 \cdot 2 + 0 \cdot 1 = 2$, so $L = (2-4)^2 = 4$. By the chain rule, $\partial L/\partial w_i = 2(\text{prediction} - t)\,x_i$, giving $[-8, -4]$.
> 2. The new weights are $[1.4, 0.2]$. Both `saved` and `start` show `[1.4, 0.2]`, because all the names refer to **one list**. A real snapshot is `saved = model.w.copy()`, taken before the update.
> 3. At $0.05$ the prediction is $3$ and the loss is $1$. At $0.3$ the weights would be $[3.4, 1.2]$, the prediction $8$, and the loss $16$.
>
> **Why:** the negative gradient gave a useful direction both times. The larger step went so far past the target that the local estimate no longer applied.

> [!question] Problem 3: Softplus at 1000
>
> 
>
```python
def softplus(w):
    return math.log(1 + math.exp(w))
```
>
> 1. Why does `softplus(1000)` fail, although the true answer is very close to 1000?
> 2. Use algebra to write a form that is safe for large positive `w`.
> 3. What is the slope at $w = 0$ and, approximately, at $w = 1000$?
> 4. A teammate checks the slope at 1000 using $h = 10^{-17}$ and gets exactly `0.0`. Is the slope really zero?

> [!check]- Answer & Why
>
> 1. The inner step $e^{1000}$ is beyond the float range. `math.exp` raises `OverflowError`; the matching PyTorch tensor operations would give `inf`.
> 2. Factor out $e^w$:
>
>
>    $$
>    \ln(1+e^w) = \ln\!\big(e^w(e^{-w}+1)\big) = w + \ln(1+e^{-w})
>    $$
>
> 
>
```python
def softplus(w):
    if w > 0:
        return w + math.log(1 + math.exp(-w))
    return math.log(1 + math.exp(w))
```
>
> 3. The slope is $\dfrac{e^w}{1+e^w}$: exactly $0.5$ at $0$, and very close to $1$ at $1000$.
> 4. No. Near 1000, `w + 1e-17` and `w - 1e-17` both round to `w`, so the two outputs are identical. A two-sided check with $h = 10^{-5}$ gives about 1.
>
> **Why:** two formulas that are equal in algebra can behave very differently on a computer. The log split is legal here because it was applied to a **product**, after factoring.

> [!question] Problem 4: The validation report
>
| Sentence length | Correct | Wrong | Total |
| --- | --- | --- | --- |
| Short | 60 | 20 | 80 |
| Long | 5 | 15 | 20 |
>
> A teammate reports: "Accuracy is $(75\% + 25\%)/2 = 50\%$."
>
> 1. What is the accuracy over all examples?
> 2. Find $P(\text{correct} \mid \text{long})$ and $P(\text{long} \mid \text{correct})$.
> 3. Treating the 100 examples as independent draws, estimate the standard error of the accuracy.
> 4. Another model scores 68% on the same examples. Is it clearly better?

> [!check]- Answer & Why
>
> 1. $65/100 = 65\%$. The teammate's 50% gives 20 long sentences the same weight as 80 short ones. It answers a different question: the average across length groups.
> 2. $P(\text{correct} \mid \text{long}) = 5/20 = 0.25$. $P(\text{long} \mid \text{correct}) = 5/65 \approx 0.077$.
> 3. Score each example 1 or 0. The variance is about $0.65 \times 0.35 = 0.2275$, so $\text{SE} \approx \sqrt{0.2275/100} \approx 0.048$. (Using $n-1$ changes this very little.)
> 4. Not on this evidence. The 3-point gap is smaller than the uncertainty in a single score. Since both models saw the same examples, comparing them item by item would be a sharper check. If the 68% model was picked as the best of many tries, its score is also likely optimistic.
>
> **Why:** first decide what is being averaged, then ask how much that average could move with a different sample.

### Novel Transfer Challenge

> [!question] The solar dryer  
> A farm wants a warning when rain is likely within the hour. Each row of $X$ holds two yes/no signals (humidity jump, dark cloud), and $y = 1$ means it rained.
>
> $$
> X = \begin{bmatrix}1 & 0\\ 0 & 1\\ 1 & 1\end{bmatrix}, \quad y = \begin{bmatrix}1\\0\\1\end{bmatrix}, \quad w = \begin{bmatrix}0\\0\end{bmatrix}
> $$
>
> For each row, $z = w \cdot x$, the predicted rain probability is $p = \dfrac{e^z}{1+e^z}$, and the loss is $L = \ln(1+e^z) - yz$. The training loss is the mean over rows.
>
> 1. Give the shape of $Xw$, then find the three probabilities and the mean loss.
> 2. Derive $\partial L / \partial w_j$ for one row. Then find the gradient of the mean loss.
> 3. Take one step with learning rate $0.6$ and find the new mean loss. Use $e^{0.2} \approx 1.2214$.
> 4. Later, the team collects minute-by-minute readings for 30 days, randomly assigns **individual minutes** to train or test, and gets a test loss of $0.05$. On the next month the loss is $0.9$. What went wrong, and what would you change?

> [!check]- Answer & Why
>
> 1. $(3 \times 2)(2 \times 1) \rightarrow 3 \times 1$. Every $z$ is 0, so every $p = 0.5$. The mean loss is $\ln 2 \approx 0.693$.
> 2. The outer slope with respect to $z$ is $p - y$, and the inner slope $\partial z/\partial w_j$ is $x_j$. So $\partial L/\partial w_j = (p-y)\,x_j$. The row errors $p - y$ are $[-0.5,\ 0.5,\ -0.5]$, so
>
>    $$
>    g_1 = \frac{-0.5 + 0 - 0.5}{3} = -\frac13, \qquad g_2 = \frac{0 + 0.5 - 0.5}{3} = 0
>    $$
> 3. The new weights are $[0.2,\ 0]$, so $z = [0.2,\ 0,\ 0.2]$. Rows 1 and 3 each have loss $\ln(2.2214) - 0.2 \approx 0.598$. Row 2 stays at $0.693$. The mean is about $0.630$, which is lower than before.
> 4. Neighboring minutes are nearly copies of each other, so the test set contained close twins of training examples. It did not measure performance on new days. The many minutes are also not independent draws, so treating them that way overstates certainty. Split by **whole time blocks**: train on earlier days, validate on later ones, and keep a final later period untouched for testing. Collect across different weather seasons too.
>
> **Why this connects the chapter:** matrix multiplication made the predictions, logs and probability defined the loss, the chain rule produced the gradient, and one update lowered the training loss. None of that shows the model generalizes. A new-month loss of $0.9$ is worse than the $0.693$ from always answering 50%.
