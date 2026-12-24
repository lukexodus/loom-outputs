## The Learning Problem: Model, Loss, Generalization

### Advance Organizer

So far you can write a function, compute a gradient, and take a downhill step. This unit joins those skills into the loop behind model training:

1. Guess with a function that has adjustable numbers.
2. Measure how wrong the guesses are.
3. Adjust the numbers to reduce that wrongness.
4. Check whether the result works on examples it did **not** adjust itself on.

Step 4 is the central problem. A program can become excellent at the examples it studied and still be poor on new ones. How well it does on new examples is called **generalization**.

**Running scenario:** you want to predict delivery time in minutes from distance in kilometers. All data here is invented for practice.

> [!question] Entry Prediction  
> Two predictors are checked against the same 4 past deliveries. Model A's average squared miss is **0.00**. Model B's is **1.25**. Which will be closer on *new* deliveries? Commit to A, B, or "cannot tell", and give a reason.

> [!check]- Answer & Why  
> **Cannot tell from these numbers.** Both scores come from deliveries the models were adjusted to fit. They show how well each model matches the past, not how it handles something new. In the worked case below, B turns out to be far better than A.

---

### Intuition to Formalism (Concreteness Fading)

#### A concrete scenario

Here are your four past deliveries:

| distance $x$ (km) | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| actual minutes $y$ | 5 | 9 | 8 | 12 |

Longer trips mostly take longer, but not perfectly: 3 km was faster than 2 km. Traffic and other things that distance cannot explain add scatter.

A reasonable guessing rule is "some minutes per km, plus some fixed minutes":

$$
\hat{y} = wx + b
$$

- $\hat{y}$ (read "y-hat") is the model's **guess**.
- $w$ is minutes added per km.
- $b$ is the starting minutes at 0 km.

#### Concept 1: parameterized model

A **parameterized model** is a function whose behavior depends on stored, adjustable numbers called **parameters**. Here the parameters are $w$ and $b$. The input $x$ changes with each delivery. The parameters stay fixed while guessing and change during training.

(Deep learning code often calls $b$ the "bias". That is a different meaning from the estimator bias you met in the last unit.)

#### Concept 2: loss function

A **loss function** turns "how wrong are the guesses?" into one number, where smaller is better. Ours is the **mean squared error (MSE)**: take each miss $e = \hat{y} - y$, square it, and average.

$$
L(w,b) = \frac{1}{n}\sum_{i=1}^{n}\big(wx_i + b - y_i\big)^2
$$

Here $n$ is the number of examples and $i$ labels each one. Squaring stops positive and negative misses from cancelling, and it makes one big miss cost more than several small ones.

Notice the switch in viewpoint. The data is now fixed, and the loss is a function of $w$ and $b$. That is why you can take its gradient.

#### Worked example: one training step by hand

**Step 0: start somewhere.** Take $w=0$, $b=0$. Every guess is 0, so

$$
L = \frac{25 + 81 + 64 + 144}{4} = 78.5
$$

**Step 1: find the slopes.** For one example the loss is $e^2$. By the chain rule, its derivative is $2e$ times the derivative of $e$. Since $e = wx + b - y$, the derivative of $e$ is $x$ with respect to $w$, and $1$ with respect to $b$. Averaging over examples:

$$
\frac{\partial L}{\partial w} = \frac{1}{n}\sum 2e_i x_i \qquad \frac{\partial L}{\partial b} = \frac{1}{n}\sum 2e_i
$$

At the start the misses are $-5, -9, -8, -12$:

- $\partial L/\partial w = \frac{2}{4}(-5 - 18 - 24 - 48) = -47.5$
- $\partial L/\partial b = \frac{2}{4}(-5 - 9 - 8 - 12) = -17$

**Step 2: move downhill.** Both slopes are negative, so *increasing* $w$ and $b$ lowers the loss. With learning rate $0.05$:

$$
w = 0 - 0.05(-47.5) = 2.375 \qquad b = 0 - 0.05(-17) = 0.85
$$

**Step 3: check.** You should confirm that the step helped:

| $x$ | guess $2.375x + 0.85$ | actual $y$ | miss $e$ | $e^2$ |
| --- | --- | --- | --- | --- |
| 1 | 3.225 | 5 | −1.775 | 3.151 |
| 2 | 5.600 | 9 | −3.400 | 11.560 |
| 3 | 7.975 | 8 | −0.025 | 0.001 |
| 4 | 10.350 | 12 | −1.650 | 2.723 |

The new loss is about $17.434 / 4 = 4.358$, down from 78.5.

#### Faded example: you take step two

> [!question] Your turn  
> Start from $w = 2.375$, $b = 0.85$ and use the misses in the table. Compute (a) both slopes and (b) the new $w$ and $b$ with learning rate $0.05$. Before calculating, predict whether $w$ will go up or down.

> [!check]- Answer & Why  
> The sum of misses is $-6.85$. The sum of miss × distance is $-1.775 - 6.8 - 0.075 - 6.6 = -15.25$.
>
> - $\partial L/\partial w = \frac{2}{4}(-15.25) = -7.625$
> - $\partial L/\partial b = \frac{2}{4}(-6.85) = -3.425$
> - $w = 2.375 + 0.38125 = 2.75625$
> - $b = 0.85 + 0.17125 = 1.02125$
>
> **Why $w$ goes up:** the guesses are still too low, so the miss-weighted slope is negative and the update adds to $w$. The loss falls to about 2.311. The slopes are much smaller than in step one because the misses are smaller.

#### Run it: the same steps as a loop

This is your class and `__call__` knowledge at work. The object *is* the parameterized model: it stores $w$ and $b$ and is called like a function. Type it into a blank file.

```python
train = [(1, 5), (2, 9), (3, 8), (4, 12)]      # (distance in km, minutes)
val   = [(1.5, 6), (2.5, 9), (3.5, 11)]        # explained in the next section
test  = [(1.8, 7.5), (3.2, 9.5)]               # explained in the next section

class LineModel:
    def __init__(self):
        self.w = 0.0
        self.b = 0.0
    def __call__(self, x):
        return self.w * x + self.b

def mse(model, data):
    total = 0.0
    for x, y in data:
        total += (model(x) - y) ** 2
    return total / len(data)

def gradient(model, data):
    dw = 0.0
    db = 0.0
    for x, y in data:
        error = model(x) - y
        dw += 2 * error * x
        db += 2 * error
    return dw / len(data), db / len(data)

model = LineModel()
lr = 0.05
for step in range(2001):
    if step in (0, 1, 2, 10, 50, 100, 500, 2000):
        print(step, round(mse(model, train), 3), round(mse(model, val), 3))
    dw, db = gradient(model, train)      # only training data steers the update
    model.w = model.w - lr * dw
    model.b = model.b - lr * db

assert abs(model.w - 2.0) < 1e-6
assert abs(model.b - 3.5) < 1e-6
assert abs(mse(model, train) - 1.25) < 1e-6
assert abs(mse(model, val) - 0.25) < 1e-6
print("all checks passed")
```

| step | 0 | 1 | 2 | 10 | 50 | 100 | 500 | 2000 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| train loss | 78.5 | 4.358 | 2.311 | 2.039 | 1.486 | 1.302 | 1.250 | 1.250 |
| validation loss | 79.333 | 3.597 | 0.669 | 0.336 | 0.180 | 0.182 | 0.250 | 0.250 |

The model settles at $\hat{y} = 2x + 3.5$. Training loss stops at 1.25, not 0, because no straight line passes through all four points.

#### Concept 3: train / validation / test split

The two extra lists in the code are deliveries kept out of the gradient. Each set has one job:

| set | used for | may it influence your decisions? |
| --- | --- | --- |
| **train** | computing gradients that set $w, b$ | yes, directly |
| **validation** | comparing your choices: model shape, learning rate, when to stop | yes, through you |
| **test** | one final estimate after all choices are frozen | no |

"Held-out" means any data kept away from the gradient updates.

```mermaid
flowchart LR
    D["All examples"] --> TR["Train set"]
    D --> VA["Validation set"]
    D --> TE["Test set (sealed)"]
    TR -->|"gradient updates"| M["Fitted model"]
    M --> C{"Score on validation"}
    VA --> C
    C -->|"change a choice and retrain"| M
    C -->|"choices frozen"| F["Score once on test"]
    TE --> F
```

The split sizes here are tiny so you can compute by hand. A 3-point average is a very noisy estimate (recall standard error), so the small rise from 0.180 to 0.250 above is weak evidence of anything.

#### Concept 4: underfitting versus overfitting

- **Underfitting:** the model misses the real pattern. It does poorly even on training data.
- **Overfitting:** the model fits quirks of the training examples that do not carry over. It does well on training data and much worse on held-out data.

To see both, compare the line with two other models:

- A **constant** model, $\hat{y} = c$, which ignores distance. Its best value is the average time, $c = 8.5$.
- A **cubic** model, $\hat{y} = p_0 + p_1u + p_2u^2 + p_3u^3$, with four parameters. Here $u = (x - 2.5)/1.5$ is just distance shifted and shrunk into the range −1 to 1, which helps gradient descent behave.

Append this to your script:

```python
class CubicModel:
    def __init__(self):
        self.p0 = 0.0
        self.p1 = 0.0
        self.p2 = 0.0
        self.p3 = 0.0
    def __call__(self, x):
        u = (x - 2.5) / 1.5
        return self.p0 + self.p1 * u + self.p2 * u**2 + self.p3 * u**3

def cubic_step(model, data, lr):
    g0 = g1 = g2 = g3 = 0.0
    for x, y in data:
        u = (x - 2.5) / 1.5
        error = model(x) - y
        g0 += 2 * error
        g1 += 2 * error * u
        g2 += 2 * error * u**2
        g3 += 2 * error * u**3
    n = len(data)
    model.p0 -= lr * g0 / n
    model.p1 -= lr * g1 / n
    model.p2 -= lr * g2 / n
    model.p3 -= lr * g3 / n

cubic = CubicModel()
for step in range(3001):
    if step in (10, 30, 60, 100, 200, 300, 1000, 3000):
        print(step, round(mse(cubic, train), 3), round(mse(cubic, val), 3))
    cubic_step(cubic, train, 0.1)
```

| step | 10 | 30 | 60 | 100 | 200 | 300 | 1000 | 3000 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| train loss | 2.501 | 1.037 | 0.482 | 0.287 | 0.119 | 0.051 | 0.000 | 0.000 |
| validation loss | 3.690 | 1.621 | 1.268 | 1.382 | 1.952 | 2.422 | 3.401 | 3.458 |

> [!question] Read the curves before looking at the picture  
> Using the table, say roughly where the cubic stops underfitting and starts overfitting. What tells you?

> [!check]- Answer & Why  
> Around step 60. Before that, **both** losses are falling, so more training is still picking up useful pattern. After that, training loss keeps falling while validation loss rises, so further gains are specific to the four training points. The same model can underfit early and overfit later.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 300" role="img">  
<title>Cubic model train and validation loss curves (svg_diagram)</title>  
<g stroke="#888" stroke-width="1" opacity="0.35">  
<line x1="60" y1="40" x2="560" y2="40" /><line x1="60" y1="90" x2="560" y2="90" /><line x1="60" y1="140" x2="560" y2="140" /><line x1="60" y1="190" x2="560" y2="190" />  
</g>  
<g stroke="#888" stroke-width="1.5">  
<line x1="60" y1="240" x2="560" y2="240" /><line x1="60" y1="30" x2="60" y2="240" />  
</g>  
<g fill="#888" font-size="12" font-family="sans-serif">  
<text x="45" y="244">0</text><text x="45" y="194">1</text><text x="45" y="144">2</text><text x="45" y="94">3</text><text x="45" y="44">4</text>  
<text x="52" y="258">10</text><text x="148" y="258">30</text><text x="252" y="258">100</text><text x="348" y="258">300</text><text x="450" y="258">1000</text><text x="535" y="258">3000</text>  
<text x="200" y="280">training step (log scale)</text>  
<text x="60" y="20">loss (MSE)</text>  
<text x="300" y="20">Cubic model (svg_diagram)</text>  
</g>  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="2.5" stroke-dasharray="7 4" points="60,115 156,188 217,216 262,226 323,234 358,237 464,240 560,240" />  
<polyline fill="none" stroke="`#f97316`" stroke-width="2.5" points="60,56 156,159 217,177 262,171 323,142 358,119 464,70 560,67" />  
<circle cx="217" cy="177" r="5" fill="`#f97316`" />  
<g font-size="12" font-family="sans-serif">  
<text x="160" y="150" fill="`#f97316`">lowest validation</text>  
<text x="470" y="58" fill="`#f97316`">validation</text>  
<text x="470" y="228" fill="`#3b82f6`">train</text>  
</g>  
</svg>

---

### First-Principles Mechanism & Misconceptions

#### Why the two curves can separate

The update rule contains only training examples. Nothing in it rewards doing well on any other delivery. So gradient descent will use any freedom the model has to shrink training misses, including misses caused by random scatter.

The cubic has four adjustable numbers and only four training points, which is enough freedom to pass through every one. To do so it must bend to match the odd 2 km and 3 km times.

This also connects to **estimator bias**. Training loss estimates how wrong the model will be on new data, but the parameters were chosen specifically to make that number small. On average it is therefore too optimistic. Held-out data gives a fairer estimate because it played no part in the choosing.

#### Misconception 1: "Low training loss means the model works"

> [!question] Predict  
> A new delivery is 3.5 km and takes 11 minutes. The line (train loss 1.25) guesses 10.5. The cubic has train loss 0.000 after 3000 steps. Will its guess be closer?

> [!check]- Answer & Why  
> **Refute:** no. The cubic guesses **8.75**, a miss of 2.25 minutes, while the line misses by 0.5. Across all three validation points the cubic scores 3.458 and the line 0.250.
>
> **Repair:** training loss answers "did the model fit what it saw?" Only held-out loss speaks to "does it work on new examples like these?"

Stopping the cubic near step 60 helps (validation about 1.27), but the line is still much better. So you choose the line.

#### Misconception 2: "Tuning on the test set is fine if no weights train on it"

(**Weights** is the usual word for a model's parameters.)

Suppose three model versions are **equally good**. On a particular test set, each one's loss comes out as 3 or 5, with probability ½ each. Its long-run average is 4. Treat the three scores as independent, which is a simplification.

> [!question] Predict  
> You test all three and report the lowest score. What value do you expect to report?

> [!check]- Answer & Why  
> You report 5 only if all three score 5, with probability $(½)^3 = ⅛$. Otherwise you report 3.
>
> $$
> E[\text{reported}] = 3 \cdot \tfrac78 + 5 \cdot \tfrac18 = 3.25
> $$
>
> **Refute:** you expect to report 3.25 although every version is really a 4. No parameter touched the test set. **Your selection did**, and it picked the lucky score.
>
> **Repair:** choose using validation. Freeze everything, then score the test set once. The validation score of the winner is optimistic for the same reason, which is why the separate test set exists.

In our example the frozen line scores **0.16** on the two test points (`print(mse(model, test))`).

#### Boundary: held-out scores only cover data like the held-out data

All the held-out deliveries are between 1 and 4 km. Suppose 10 km trips use a highway and really take about 15 minutes. The line guesses $2(10) + 3.5 = 23.5$, a miss of 8.5 minutes. The 0.16 test score gave no warning, because no test delivery was anything like this one.

The same applies to a different city, rainy season, or vehicle. Held-out scores can also mislead if near-copies of training examples leak into the held-out sets.

---

### Contrasting Cases

| model (same data) | train loss | validation loss | reading |
| --- | --- | --- | --- |
| constant $\hat{y}=8.5$ | 6.25 | 4.25 | **underfit**: ignores distance |
| line $2x+3.5$ | 1.25 | 0.25 | **best fit** of the three |
| cubic, 3000 steps | 0.00 | 3.46 | **overfit**: large gap |

"High" and "low" are relative. A training loss of 1.25 is fine here because the scatter prevents a simple rule from doing much better. Validation loss being below training loss is possible by luck of which points landed where.

**Non-example (neither underfitting nor overfitting):** set `lr = 0.2` for the line. The training loss goes 78.5 → 419 → 2287 → 12513. Each step overshoots the bottom by more than the last. This is a broken optimization. Fix the learning rate before judging whether the model is too simple or too flexible.

---

### Exit Check (Unassisted Production)

Close the material above and answer from memory.

> [!question] 1. Mechanism recall  
> For $\hat{y} = wx+b$ with MSE, write both slopes. Then explain why training loss can keep falling while validation loss rises.

> [!check]- Answer & Why  
> $\partial L/\partial w = \frac1n\sum 2e_ix_i$ and $\partial L/\partial b = \frac1n\sum 2e_i$, with $e_i = \hat{y}_i - y_i$.
>
> Both use only training examples. The updates therefore reward any change that fits those examples, including fitting their random quirks, and nothing in them measures performance elsewhere.

> [!question] 2. Discrimination  
> A well-built model on this task is known to reach a loss near 1. Diagnose each run:
>
> - (a) train 9.0, validation 9.2, both flat
> - (b) train 0.01, validation 7
> - (c) train 10, then 80, then 600
> - (d) train 1.0, validation 1.1, but loss is 20 when used in another city

> [!check]- Answer & Why
>
> - (a) **Underfitting.** It misses the pattern even on data it trained on.
> - (b) **Overfitting.** The gap shows training-specific fitting.
> - (c) **Divergence**, probably too large a learning rate or a gradient bug. It is not a fit diagnosis.
> - (d) **Different data.** Validation covered the original city only, so it could not measure this.

> [!question] 3a. Transfer: compute  
> Model $\hat{y} = wx$, data $(1,3)$ and $(2,6)$, start $w=0$, learning rate $0.1$. Do one step and give the loss before and after.

> [!check]- Answer & Why  
> The misses are $-3$ and $-6$. The slope is $\frac{2}{2}(-3\cdot1 - 6\cdot2) = -15$, so $w = 1.5$.
>
> The loss goes from $(9+36)/2 = 22.5$ to $(2.25+9)/2 = 5.625$. There is no $b$, so there is only one slope.

> [!question] 3b. Transfer: a new setting  
> A plant-disease classifier uses 10 near-identical photos of each plant. A student splits **individual photos** randomly into train and validation, and gets an excellent score. Why might it fail on new plants, and what split would you use?

> [!check]- Answer & Why  
> The same plant appears on both sides, so the model can score well by recognizing that plant and its background. Validation is then measuring "new photo of a familiar plant".
>
> Split **by plant**, so every photo of a plant goes into one set. The held-out data should be new in the same way real use will be new.

> [!question] 4. Spiral link: blank file  
> Without copying, write a function `fit_line(data, lr, steps)` that returns `w, b`. Test it with `assert` on $(0,1), (1,3), (2,5)$. State the expected values *before* running.

> [!check]- Answer & Why  
> These points lie exactly on $y = 2x+1$, so expect $w=2$, $b=1$.
>
> 
>
```python
def fit_line(data, lr, steps):
    w = 0.0
    b = 0.0
    for step in range(steps):
        dw = 0.0
        db = 0.0
        for x, y in data:
            error = w * x + b - y
            dw += 2 * error * x
            db += 2 * error
        w = w - lr * dw / len(data)
        b = b - lr * db / len(data)
    return w, b

w, b = fit_line([(0, 1), (1, 3), (2, 5)], 0.1, 2000)
assert abs(w - 2) < 1e-6
assert abs(b - 1) < 1e-6
```
>
> **Why this works as a test:** you know the right answer independently of the code. Both slopes are computed from the *old* `w` and `b` before either is updated, and the sums restart at zero on every step.

---

### Retention Anchors

**Primitives**

- Parameterized model: a function with adjustable stored numbers.
- Loss: one number for wrongness, lower is better.
- Train fits parameters, validation guides choices, test gives the final estimate.
- Underfit: poor even on train. Overfit: good on train, much worse held-out.

**Causal edges**

- Loss → gradient → parameter update → lower training loss (if the learning rate is suitable).
- Freedom to fit plus few examples → can fit scatter → train/validation gap.
- Choosing by a score → that score becomes optimistic.

**Refuted**

- ✗ "Low training loss means it works." → The cubic had 0.00 on train and 3.46 on validation.
- ✗ "Tuning on test is harmless without training on it." → Picking the best of three reported 3.25 for models worth 4.

**Boundary:** a held-out score speaks only for data like the held-out set.
