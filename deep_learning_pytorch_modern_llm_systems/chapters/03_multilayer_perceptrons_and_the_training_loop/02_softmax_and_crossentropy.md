## Softmax and Cross-Entropy

### Advance Organizer

A **classifier** is a model that picks one **class** (category) for an input, such as "cat", "dog" or "bird" for a photo. You already know how a network builds a hidden representation and applies an affine layer to it. This unit covers the last step:

**hidden representation → affine layer → raw scores → probabilities → one loss number**

The problem it solves: the affine layer can output any real numbers, including negative ones. You need probabilities you can read, and a loss you can minimize.

**Quick refreshers**

- **Exponents and logs:** $e^{a+b}=e^a e^b$, $\ln(ab)=\ln a+\ln b$, and $\ln$ undoes $\exp$.
- **Floating point:** a float has a largest value it can hold. Going above it gives `inf` (overflow), and very tiny values round to `0` (underflow).
- **Probabilities:** a discrete distribution is a list of non-negative numbers that sum to 1. $p(y\mid x)$ means the probability of $y$ given $x$.
- **Reductions and broadcasting:** `sum` or `max` along a dimension collapses it, and `keepdim=True` leaves it there with size 1 so shapes still line up.

> [!question] Entry Prediction  
> A classifier gives raw scores for (cat, dog, bird):
>
> - Input A: `[2, 1, -1]`
> - Input B: `[102, 101, 99]`
>
> To get probabilities, you apply $e^{(\cdot)}$ to each score and divide by the total.
>
> 1. On paper, which input gives "cat" the higher probability?
> 2. In `float32` code, what comes out for B?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Neither. They are identical**, about 0.705. B is A plus 100 everywhere, and that shared amount cancels in the division.
> 2. **`[nan, nan, nan]`** (`nan` means "not a number"). `float32` tops out near $3.4\times10^{38}$, which is about $e^{88.7}$. So $e^{102}$ becomes `inf`, and `inf / inf` is `nan`.
>
> The math is fine, but the direct translation into code is not. You will fix it below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete problem

The raw scores for a photo are cat $=2$, dog $=1$, bird $=-1$. These raw, unbounded scores are called **logits**.

A first idea is to divide each score by their sum, which is $2$. That gives $(1.0,\ 0.5,\ -0.5)$. A probability of $-0.5$ is meaningless.

We need a transformation that:

1. makes every number positive,
2. keeps the ranking (a higher score stays higher),
3. makes the total equal 1.

The function $\exp$ handles the first two, because it is always positive and always increasing. Dividing by the total handles the third.

#### Step 2: Worked example

| Class | Logit $z$ | $e^{z}$ | Divide by total | Probability $p$ |
| --- | --- | --- | --- | --- |
| cat | 2 | 7.389 | 7.389 / 10.475 | **0.705** |
| dog | 1 | 2.718 | 2.718 / 10.475 | **0.259** |
| bird | −1 | 0.368 | 0.368 / 10.475 | **0.035** |
| **total** |  | 10.475 |  | 1.000 (up to rounding) |

This two-step recipe (exponentiate, then divide by the total) is **softmax**.

Now you learn the photo really is a **cat**. How badly did the model do? Look at the probability it gave to the truth, $0.705$, and take the negative natural log:

$$
\text{loss}=-\ln(0.705)=0.349
$$

**Why this measure?**

- The probability a model assigned to what actually happened is called the **likelihood**. We want it to be high.
- For independent examples, likelihoods **multiply** (chain rule of probability plus independence).
- A log turns that product into a sum, which is easier to average.
- The minus sign turns "make likelihood high" into "make loss low".

The result is the **negative log-likelihood** (NLL).

| Probability given to the true class | Loss $-\ln p$ |
| --- | --- |
| 0.99 | 0.010 |
| 0.5 | 0.693 |
| 0.1 | 2.303 |
| 0.01 | 4.605 |
| approaching 0 | grows without limit |

Being confidently wrong costs far more than being unsure.

#### Step 3: Faded example

> [!question] Fill in the blanks by hand  
> The logits are $z=[0,\ \ln 3,\ \ln 6]$ and the true class is the **middle** one.
>
> 1. $e^{z}$ = `[__, __, __]`
> 2. total = `__`
> 3. probabilities = `[__, __, __]`
> 4. loss = $-\ln(\_\_)\approx$ `__`
> 5. If you add 7 to all three logits, the loss becomes `__`.

> [!check]- Answer & Why
>
> 1. `[1, 3, 6]`, because $\exp$ undoes $\ln$ and $e^0=1$.
> 2. `10`
> 3. `[0.1, 0.3, 0.6]`
> 4. $-\ln(0.3)\approx 1.204$. Only the true class's probability enters the loss directly. The other logits still matter because they are part of the total.
> 5. Still **1.204**. Every exponential is multiplied by $e^7$, including the total, so the factor cancels.

#### Step 4: The abstract rule

For $C$ classes with logits $z_1,\dots,z_C$ and true class $c$:

$$
p_k=\frac{e^{z_k}}{\sum_{j=1}^{C}e^{z_j}}\qquad \text{loss}=-\ln p_c
$$

You will usually see the loss called **cross-entropy**. The general form compares a true distribution $q$ with a predicted one $p$:

$$
H(q,p)=-\sum_{k=1}^{C}q_k\ln p_k
$$

When you know the single correct class, $q$ is **one-hot**: 1 at the true class and 0 elsewhere. Every term except one vanishes, leaving $-\ln p_c$. So in this setting, **cross-entropy is the negative log-likelihood**.

---

### First-Principles Mechanism & Misconceptions

#### Only differences between logits matter

Add any constant $a$ to every logit:

$$
\frac{e^{z_k+a}}{\sum_j e^{z_j+a}}=\frac{e^a\,e^{z_k}}{e^a\sum_j e^{z_j}}=p_k
$$

A related fact is that $p_i/p_j=e^{z_i-z_j}$. A logit gap of 1 always means "about 2.72 times as probable", wherever the logits sit on the number line. A single logit means nothing on its own.

#### Log-sum-exp: the stable way to compute it

Take the log of softmax:

$$
\ln p_k = z_k-\underbrace{\ln\sum_j e^{z_j}}_{\text{log-sum-exp}}
$$

The dangerous part is the second term. Let $m=\max_j z_j$ and factor $e^m$ out of the sum:

$$
\ln\sum_j e^{z_j}=\ln\Big(e^m\sum_j e^{z_j-m}\Big)=m+\ln\sum_j e^{z_j-m}
$$

Why this is safe:

- Every exponent $z_j-m$ is at most 0, so **nothing can overflow**.
- The largest term is exactly $e^0=1$, so the sum lies between 1 and $C$. You **never take $\ln 0$**.
- Very small terms may underflow to 0. That is harmless, since they are negligible next to 1.

In code, it is best to subtract $m$ first and never add it back:

$$
\ln p_k=(z_k-m)-\ln\sum_j e^{z_j-m}
$$

This also avoids rounding error from adding and then subtracting a large $m$.

```mermaid
flowchart TD
  H["hidden representation"] --> A["affine layer"]
  A --> Z["logits z: C raw scores"]
  Z -->|"naive route"| E["exp of z"]
  E -->|"huge z gives inf / inf = nan"| P["probabilities p"]
  P -->|"tiny p rounds to 0, then log 0"| L["loss = minus log p of true class"]
  Z -->|"stable route"| S["shifted = z minus max z"]
  S --> LP["log p = shifted minus log of sum of exp shifted"]
  LP --> L
```

The naive route has **two** separate failures:

| Logits (`float32`) | What breaks | Naive result |
| --- | --- | --- |
| `[102, 101, 99]` | $e^z$ overflows | `nan` |
| `[0, 200]`, true class is the first | $p=e^{-200}$ underflows to 0 | loss `inf` (correct value: 200) |

The thresholds depend on the dtype. `float16` overflows once a logit passes about 11.09, which is an ordinary logit value.

#### Worked code, with shapes

A **batch** of $N$ examples has logits of shape `(N, C)`. Rows are examples and columns are classes.

| Expression | Shape | Meaning |
| --- | --- | --- |
| `z` | `(N, C)` | logits |
| `m = z.amax(dim=1, keepdim=True)` | `(N, 1)` | each row's largest logit |
| `shifted = z - m` | `(N, C)` | `m` broadcasts across the classes |
| `log_p` | `(N, C)` | log-probabilities |
| `log_p[torch.arange(N), target]` | `(N,)` | in row `i`, the entry at column `target[i]` |

`torch.arange(N)` is simply the row numbers `0, 1, ..., N-1`.

> [!question] Faded code: fill in the three blanks
>
> 
>
```python
import torch
import torch.nn.functional as F

def cross_entropy_from_logits(z, target):
    # z: (N, C) floats; target: (N,) integer class indices
    m = z.amax(dim=____, keepdim=____)
    shifted = z - m
    log_p = shifted - ____
    return -log_p[torch.arange(z.shape[0]), target]   # (N,)

z = torch.tensor([[2., 1., -1.], [1002., 1001., 999.], [0., 200., 0.]])
y = torch.tensor([0, 1, 0])
assert torch.allclose(cross_entropy_from_logits(z, y),
                      F.cross_entropy(z, y, reduction="none"))
```
>
> Also predict the three losses.

> [!check]- Answer & Why
>
> 
>
```python
m = z.amax(dim=1, keepdim=True)
log_p = shifted - shifted.exp().sum(dim=1, keepdim=True).log()
```
>
> The losses are about `[0.349, 1.349, 200.0]`.
>
> - `dim=1` reduces over **classes**. Using `dim=0` would mix different examples together.
> - `keepdim=True` gives `(N, 1)`. A shape of `(N,)` would line up against the class axis. That raises an error if `N != C`, and if `N == C` it **silently subtracts the wrong values**.
> - Row 2 is row 1 of the worked example plus 1000, with the true class "dog".
> - `reduction="none"` returns one loss per example. By default, PyTorch returns their mean.

#### Misconception 1: "`nn.CrossEntropyLoss` expects probabilities"

> [!question] Predict  
> Someone applies softmax to `[2, 1, -1]` and passes the resulting `[0.705, 0.259, 0.035]` into `nn.CrossEntropyLoss()` with true class 0. Does it raise an error? Is the loss 0.349?

> [!check]- Answer & Why  
> **Refute:** There is no error, and the loss is **0.766**, not 0.349.
>
> **Why:** the loss applies log-softmax internally, so softmax happens **twice**. The inputs now lie between 0 and 1, so their differences are at most 1. The second softmax flattens them to about `[0.465, 0.298, 0.238]`.
>
> A telltale sign: with 3 classes this bug can never produce a loss below about **0.551**, even for a perfect prediction. The best possible input, `[1, 0, 0]`, gives $-\ln\frac{e}{e+2}$.
>
> **Repair:** pass raw logits.
>
> 
>
```python
loss_fn = nn.CrossEntropyLoss()     # create the object once
loss = loss_fn(logits, target)      # logits (N, C), target (N,) int64
```
>
> PyTorch also accepts a probability distribution as the **target**. The **input** is still logits.

#### Misconception 2: "A softmax output of 0.99 means 99% trustworthy"

> [!question] Predict  
> Multiply the logits `[2, 1, -1]` by 5. Does the chosen class change? Does "cat" stay at about 0.705?

> [!check]- Answer & Why  
> **Refute:** The choice stays "cat", but its probability jumps to **0.993**. Both models make the same decision, with very different stated confidence.
>
> **Why:** softmax turns logit gaps into ratios. Scaling the logits stretches the gaps. Nothing in the softmax formula ties those gaps to how often the model is right. Softmax also has to share a total of 1 among the known classes, so a photo of a car still gets split among cat, dog and bird, possibly with one very high value.
>
> **Repair:** treat the outputs as model scores in probability form until you have checked **calibration**. A model is calibrated if, among predictions made with about 90% confidence, about 90% are correct. Check this on held-out data. Modern neural networks are often overconfident (Guo et al., 2017, *On Calibration of Modern Neural Networks*).

#### Boundary condition: exactly one class is true

Softmax assumes the classes are **mutually exclusive**: exactly one is correct. The probabilities compete, so raising one lowers the others.

---

### Contrasting Cases

Assume the true class is the first one unless stated otherwise.

| Case | Logits | Probabilities | Loss | Lesson |
| --- | --- | --- | --- | --- |
| Base | `[2, 1, -1]` | 0.705, 0.259, 0.035 | 0.349 | reference |
| Shifted +100 | `[102, 101, 99]` | 0.705, 0.259, 0.035 | 0.349 | adding changes nothing |
| Scaled ×5 | `[10, 5, -5]` | 0.993, 0.0067, 0.0000003 | 0.0067 | multiplying changes sharpness |
| Scaled, truth is third | `[10, 5, -5]` | same as above | 15.007 | confident and wrong is costly |
| All equal | `[0, 0, 0]` | ⅓, ⅓, ⅓ | $\ln 3=1.099$ | no preference gives $\ln C$ |

**Non-example: several labels can be true at once.** A photo can be tagged "dog", "beach" **and** "outdoor". Suppose all three logits are 4, meaning the model sees strong evidence for each.

| Method | dog | beach | outdoor |
| --- | --- | --- | --- |
| Softmax (wrong tool here) | 0.333 | 0.333 | 0.333 |
| Separate yes/no per label: $e^{z}/(e^{z}+1)$ | 0.982 | 0.982 | 0.982 |

The second method is called the **sigmoid**. It is a two-way softmax between $z$ ("yes") and a fixed 0 ("no"), applied to each label on its own.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Derive the log-sum-exp identity. Then explain why the shifted sum can neither overflow nor equal zero.

> [!check]- Answer & Why
>
> $$
> \ln\sum_j e^{z_j}=\ln\sum_j e^{m}e^{z_j-m}=\ln\Big(e^m\sum_j e^{z_j-m}\Big)=m+\ln\sum_j e^{z_j-m}
> $$
>
> With $m=\max_j z_j$, every exponent is at most 0, so each term is at most 1 and the sum is at most $C$. The term for the maximum is exactly 1, so the sum is at least 1.

> [!question] 2. Discrimination  
> Which of these should use softmax over its outputs?
>
> - (a) reading one handwritten digit from an image
> - (b) assigning genres to a movie, where several may apply
> - (c) choosing the single next word from a fixed vocabulary

> [!check]- Answer & Why  
> **(a) and (c)**, because exactly one option is correct. In (b), the labels do not compete, so each needs its own yes/no probability.

> [!question] 3. Transfer: diagnose a bug  
> A 10-class classifier starts with loss near 2.30. However long it trains, the loss never drops below about 1.46, even on examples it gets right. What do you suspect, and why those two numbers?

> [!check]- Answer & Why  
> **Softmax is being applied before `nn.CrossEntropyLoss`.**
>
> - $2.30\approx\ln 10$: all classes are about equally probable, which is normal at the start.
> - The floor: the best probability vector is one 1 and nine 0s. A second softmax gives the true class $e/(e+9)$, so the loss is $\ln(1+9/e)\approx1.461$.

> [!question] 4. Transfer: low precision  
> Logits `[12, 3]` are stored in `float16`, whose largest value is about 65,504. What does naive softmax return? What should the answer be?

> [!check]- Answer & Why  
> $e^{12}\approx162{,}755$ overflows to `inf`, while $e^3\approx 20$ is fine. The total is `inf`, so the result is `[inf/inf, 20/inf]` = `[nan, 0]`.
>
> Shifting by 12 gives exponentials of $1$ and $e^{-9}\approx0.000123$, so the answer is about `[0.9999, 0.0001]`.

> [!question] 5. Spiral link: why logs at all?  
> A model gives probability 0.5 to the truth on each of 200 independent examples. What happens if you multiply these in `float32`? What do you get with logs, and what is the mean NLL?

> [!check]- Answer & Why  
> The product is $0.5^{200}\approx 6\times10^{-61}$, which underflows to **0** in `float32`. The log-likelihood is $200\ln 0.5\approx-138.6$, an ordinary number. The mean NLL is $138.6/200=\ln 2\approx0.693$.
>
> Independence gives the product, logs turn it into a sum, and finite float range is why that matters in practice.

> [!question] 6. Produce it from a blank file  
> Write `softmax(z)` for logits of **any shape** whose last axis is the classes, such as `(2, 3, 4)`. It must survive huge logits. Do not call a library softmax inside it. Add asserts that test it.

> [!check]- Answer & Why
>
> 
>
```python
import torch

def softmax(z):
    shifted = z - z.amax(dim=-1, keepdim=True)
    e = shifted.exp()
    return e / e.sum(dim=-1, keepdim=True)

torch.manual_seed(0)
z = torch.randn(2, 3, 4)
assert torch.allclose(softmax(z), torch.softmax(z, dim=-1))
assert torch.allclose(softmax(z).sum(dim=-1), torch.ones(2, 3))
assert torch.allclose(softmax(z + 1000), softmax(z), atol=1e-4)
```
>
> - `dim=-1` means "the last axis", so the function works for any rank.
> - Both reductions need `keepdim=True` to broadcast correctly.
> - The last assert tests shift invariance and overflow safety together. Its tolerance is looser because `float32` numbers near 1000 are spaced more coarsely.

---

### Retention Anchors

**Primitives**

- **Logits:** raw, unbounded class scores.
- **Softmax:** exponentiate, then divide by the total.
- **Cross-entropy (one true class):** $-\ln p_c$, the negative log-likelihood.
- **Log-sum-exp:** $m+\ln\sum_j e^{z_j-m}$, where $m$ is the maximum.

**Causal edges**

- Shared factor $e^a$ cancels → only logit **differences** matter.
- Larger logit gaps → sharper probabilities.
- Independent likelihoods multiply → logs make them a sum.
- Exponentials have huge range and floats do not → subtract the maximum before exponentiating.

**Refuted misconceptions**

- ✗ "The loss wants probabilities." → ✓ `nn.CrossEntropyLoss` takes **logits** as input.
- ✗ "0.99 means 99% reliable." → ✓ Reliability must be **measured** on held-out data.

**Boundary:** softmax is for exactly one true class among those listed.
