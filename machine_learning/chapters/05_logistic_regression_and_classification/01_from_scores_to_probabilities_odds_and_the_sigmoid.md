## From Scores to Probabilities: Odds and the Sigmoid

### Advance Organizer

So far your models predicted a **number**. Now the question is **yes or no**: will this student pass? This is **binary classification**, which means predicting one of two categories, called **classes**. We code them as $y = 1$ (pass) and $y = 0$ (fail).

A bare yes or no hides how sure the model is, so we want a probability $p$ that $y = 1$, given the features. The problem is that a weighted sum of features can be any number, while a probability must stay between 0 and 1. This unit builds the bridge between them.

Three refreshers:

- **Exponentials and logarithms:** $\ln$ (log to base $e$) undoes $e^x$, and $e^{a+b} = e^a e^b$.
- **Conditional probability:** $P(y=1 \mid x)$ is the probability of passing among cases with features $x$.
- **Many features:** a model can combine features as $z = w_0 + w_1x_1 + w_2x_2$, where $w_0$ is the intercept and the other $w$'s are **weights**.

We call $z$ the **score**. In this unit the weights are given to you. The next unit shows how to learn them from data.

```mermaid
flowchart LR
    X["Features x1, x2"] -->|"weighted sum"| Z["Score z<br/>any real number"]
    Z -->|"odds = e^z"| O["Odds<br/>greater than 0"]
    O -->|"p = odds / (1 + odds)"| P["Probability p<br/>between 0 and 1"]
    P -->|"p above 0.5"| C["Predict class 1"]
```

> [!question] Entry Prediction  
> A model's score goes up by exactly 1 for each extra hour of study. Ana is currently at $p = 0.50$ and Ben is at $p = 0.95$. Both study one more hour.
>
> Who gains more probability? Write down a guess for each new $p$ before reading on.

> [!check]- Answer & Why  
> Ana moves to about $0.731$ (a gain of $0.231$). Ben moves to about $0.981$ (a gain of $0.031$).
>
> Equal steps in the score are **not** equal steps in probability. Ben has little room left below 1. The rest of the unit shows the exact rule. If you guessed equal gains, keep that guess in mind, because we will test it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: counting students

Suppose that out of 100 students who studied 4 hours, 80 pass and 20 fail.

- **Probability** compares passes with *everyone*: $80/100 = 0.8$.
- **Odds** compare passes with *failures*: $80/20 = 4$, read as "4 to 1".

So for a probability $p$ strictly between 0 and 1:

$$
\text{odds} = \frac{p}{1-p}, \qquad p = \frac{\text{odds}}{1+\text{odds}}
$$

The **log-odds** (also called the **logit**) is $\ln(\text{odds})$.

| $p$ | odds | log-odds |
| --- | --- | --- |
| 0.1 | 1/9 | −2.197 |
| 0.2 | 1/4 | −1.386 |
| 0.5 | 1 | 0 |
| 0.8 | 4 | +1.386 |
| 0.9 | 9 | +2.197 |

Probability is trapped between 0 and 1. Odds are free upward but cannot go below 0. Log-odds can be **any** real number, and they are symmetric around 0. That matches what a score can be.

#### Representational: odds that double

Now suppose each extra hour **doubles the odds** of passing, and the odds are even (1 to 1) at 2 hours.

| hours $x$ | odds | log-odds $z$ | $p$ | change in $p$ |
| --- | --- | --- | --- | --- |
| 0 | 1/4 | −1.386 | 0.200 |  |
| 1 | 1/2 | −0.693 | 0.333 | +0.133 |
| 2 | 1 | 0 | 0.500 | +0.167 |
| 3 | 2 | +0.693 | 0.667 | +0.167 |
| 4 | 4 | +1.386 | 0.800 | +0.133 |
| 5 | 8 | +2.079 | 0.889 | +0.089 |

Read down the columns. Odds are multiplied by 2 each time. Log-odds **add** $\ln 2 \approx 0.693$ each time, because logs turn products into sums. Probability changes by a different amount from row to row.

The log-odds column is a straight line in $x$:

$$
z = w_0 + w_1 x, \qquad w_1 = \ln 2, \quad w_0 = -2\ln 2
$$

#### Abstract: the invariant rule

**Modeling assumption of logistic regression:** the log-odds are a linear function of the features.

$$
\ln\frac{p}{1-p} = z = w_0 + w_1x_1 + \dots + w_dx_d
$$

This is a choice we make, not a law of nature. To get $p$ back, solve for it:

| Step | Reason |
| --- | --- |
| $\dfrac{p}{1-p} = e^z$ | apply $\exp$, which undoes $\ln$ |
| $p = e^z - p\,e^z$ | multiply by $1-p$ and expand |
| $p\,(1+e^z) = e^z$ | collect the $p$ terms |
| $p = \dfrac{e^z}{1+e^z}$ | divide by $1+e^z$, which is never 0 |
| $p = \dfrac{1}{1+e^{-z}}$ | divide top and bottom by $e^z$ |

That last expression is the **sigmoid function**, named for its S shape:

$$
\sigma(z) = \frac{1}{1+e^{-z}}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 265" role="img" font-size="12">  
<title>Sigmoid curve with two equal score steps (svg_diagram)</title>  
<line x1="30" y1="220" x2="450" y2="220" stroke="currentColor" />  
<line x1="240" y1="220" x2="240" y2="15" stroke="currentColor" opacity="0.4" />  
<line x1="30" y1="120" x2="450" y2="120" stroke="currentColor" stroke-dasharray="4 4" opacity="0.4" />  
<line x1="30" y1="20" x2="450" y2="20" stroke="currentColor" stroke-dasharray="4 4" opacity="0.4" />  
<polyline fill="none" stroke="`#2563eb`" stroke-width="2.5" points="30,219.5 65,218.7 100,216.4 135,210.5 170,196.2 205,166.2 240,120 275,73.8 310,43.8 345,29.5 380,23.6 415,21.3 450,20.5" />  
<polyline fill="none" stroke="`#dc2626`" stroke-width="2.5" points="240,120 275,120 275,73.8" />  
<polyline fill="none" stroke="`#dc2626`" stroke-width="2.5" points="345,29.5 380,29.5 380,23.6" />  
<g fill="currentColor">  
<text x="282" y="102">z 0→1: p +0.231</text>  
<text x="350" y="48">z 3→4: p +0.029</text>  
<text x="8" y="224">0</text>  
<text x="2" y="124">0.5</text>  
<text x="8" y="24">1</text>  
<text x="92" y="236">−4</text>  
<text x="237" y="236">0</text>  
<text x="377" y="236">4</text>  
<text x="215" y="258">score z</text>  
</g>  
</svg>

Three facts to keep:

1. $\sigma(0) = 0.5$.
2. $\sigma(z)$ is always strictly between 0 and 1, and it rises as $z$ rises.
3. $\sigma(-z) = 1 - \sigma(z)$. Flipping the sign of the score swaps the probabilities of the two classes.

#### Faded Example: convert by hand

A student has $p = 0.75$. One extra hour adds $w_1 = \ln 3$ to the score.

> [!question] Fill in the steps
>
> 1. Current odds = ____
> 2. Current score $z$ = ____
> 3. New score, then new odds = ____
> 4. New $p$ = ____
> 5. After one **more** hour, $p$ = ____

> [!check]- Answer & Why
>
> 1. $0.75/0.25 = 3$.
> 2. $\ln 3 \approx 1.099$.
> 3. $\ln 3 + \ln 3 = \ln 9$, so the odds are 9. Adding in log-odds means multiplying the odds.
> 4. $9/10 = 0.90$, a gain of $0.15$.
> 5. The odds become 27, so $p = 27/28 \approx 0.964$, a gain of only $0.064$. The same weight produces a smaller probability gain as $p$ nears 1.

### First-Principles Mechanism & Misconceptions

#### Where the yes/no line falls

The natural default is to predict class 1 when it is more probable than class 0, that is, when $p > 0.5$. The dividing set is where $p = 0.5$:

$$
p = 0.5 \iff \text{odds} = 1 \iff z = 0
$$

With two features this reads $w_0 + w_1x_1 + w_2x_2 = 0$, which is the equation of a straight line (as long as $w_1$ and $w_2$ are not both zero). It is the **linear decision boundary**.

**Worked example.** Let $x_1$ be hours studied, $x_2$ hours slept, and $(w_0, w_1, w_2) = (-6,\ 1,\ 0.5)$.

1. **Set the score to zero**, because that is where $p = 0.5$: $-6 + x_1 + 0.5x_2 = 0$.
2. **Isolate $x_2$**, so it can be plotted: $x_2 = 12 - 2x_1$.
3. **Find two points**, because two points fix a line: $(0, 12)$ and $(6, 0)$.
4. **Test one point off the line** to learn which side is which. At $(0,0)$, $z = -6$ and $p \approx 0.0025$, so the origin's side is class 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 440" role="img" font-size="12">  
<title>Linear decision boundary and parallel probability lines (svg_diagram)</title>  
<line x1="60" y1="390" x2="310" y2="390" stroke="currentColor" />  
<line x1="60" y1="390" x2="60" y2="30" stroke="currentColor" />  
<line x1="60" y1="30" x2="240" y2="390" stroke="`#2563eb`" stroke-width="3" />  
<line x1="60" y1="150" x2="180" y2="390" stroke="currentColor" stroke-dasharray="6 4" />  
<line x1="120" y1="30" x2="300" y2="390" stroke="currentColor" stroke-dasharray="6 4" />  
<line x1="150" y1="210" x2="198" y2="186" stroke="`#dc2626`" stroke-width="2.5" />  
<polygon points="198,186 186,186 191,196" fill="`#dc2626`" />  
<circle cx="120" cy="150" r="4" fill="currentColor" />  
<circle cx="180" cy="150" r="4" fill="currentColor" />  
<circle cx="120" cy="270" r="4" fill="currentColor" />  
<g fill="currentColor">  
<text x="128" y="148">A</text>  
<text x="188" y="148">B</text>  
<text x="128" y="268">C</text>  
<text x="202" y="184">w = (1, 0.5)</text>  
<text x="44" y="20">p = 0.5</text>  
<text x="110" y="20">p ≈ 0.88</text>  
<text x="66" y="145">p ≈ 0.12</text>  
<text x="57" y="406">0</text>  
<text x="117" y="406">2</text>  
<text x="177" y="406">4</text>  
<text x="237" y="406">6</text>  
<text x="297" y="406">8</text>  
<text x="40" y="274">4</text>  
<text x="40" y="154">8</text>  
<text x="36" y="34">12</text>  
<text x="130" y="430">x₁: hours studied</text>  
<text transform="translate(18 270) rotate(-90)">x₂: hours slept</text>  
</g>  
</svg>

Point A $(2,8)$ has $z = 0$, so $p = 0.5$. Point B $(4,8)$ has $z = +2$, so $p \approx 0.881$. Point C $(2,4)$ has $z = -2$, so $p \approx 0.119$.

**Why is $w = (w_1, w_2)$ drawn at a right angle to the line?** Take any two points $a$ and $b$ on the boundary. Both have score 0, so $w \cdot (a - b) = z(a) - z(b) = 0$. A zero dot product means perpendicular. Also, $w$ is the gradient of $z$, so it points toward rising $p$.

With more than two features, $z = 0$ defines a flat plane or its higher-dimensional version, called a **hyperplane**.

#### The same ideas in code

```python
import numpy as np

def sigmoid(z):
    return 1.0 / (1.0 + np.exp(-z))

def log_odds(p):                      # requires 0 < p < 1
    return np.log(p / (1.0 - p))

def predict_proba(X, w):
    """X has shape (n, d); w has shape (d+1,) with w[0] the intercept."""
    return sigmoid(w[0] + X @ w[1:])

w = np.array([-6.0, 1.0, 0.5])
X = np.array([[2.0, 8.0], [4.0, 8.0], [2.0, 4.0]])   # A, B, C
assert np.allclose(predict_proba(X, w), [0.5, 0.881, 0.119], atol=1e-3)

z = np.linspace(-5, 5, 11)
assert np.allclose(log_odds(sigmoid(z)), z)          # the two are inverses
assert np.allclose(sigmoid(-z), 1 - sigmoid(z))      # symmetry
```

#### Misconception 1: "Logistic regression is least squares on 0/1 labels"

> [!question] Predict  
> Fit an ordinary least-squares line to hours $x = 1,2,3,4$ with labels $y = 0,0,1,1$. It crosses 0.5 at $x = 2.5$. Now add one student with $x = 14$ who passed. That agrees with the pattern. Does the crossing move?

> [!check]- Answer & Why (Refute)  
> **It moves, and it breaks a correct prediction.**
>
> - Original line: $\hat y = -0.5 + 0.4x$. At $x=1$ it outputs $-0.1$, and at $x=4$ it outputs $1.1$. Neither is a probability.
> - New line: $\hat y \approx 0.314 + 0.0596x$. The crossing moves to about $x = 3.12$.
> - The student at $x = 3$, who passed, now gets about $0.49$ and is predicted to fail.
>
> Squared error treats an output far above 1 as a large mistake, even for a passing student. The line flattens to reduce that penalty.

**Repair.** Logistic regression differs in two ways. First, its output is $\sigma(w_0 + w_1x)$, so a huge score just means $p$ close to 1. Second, its weights are **not** chosen by squared error. They come from maximum likelihood, which you will derive next.

You also cannot rescue least squares by converting the labels to log-odds first. A label of 0 gives $\ln 0$, which heads to $-\infty$, and a label of 1 requires dividing by $1 - 1 = 0$.

#### Misconception 2: "Each unit of a feature adds a fixed amount of probability"

> [!question] Predict  
> In the doubling table, going from 2 to 3 hours added $0.167$. If that amount were fixed, what would $p$ be at 8 hours?

> [!check]- Answer & Why (Refute)  
> It would be $0.5 + 6(0.167) \approx 1.5$, which is impossible. The real value has odds $2^6 = 64$, so $p = 64/65 \approx 0.985$.

**Repair.** A one-unit increase in $x_j$, with the other features held fixed:

- **adds** $w_j$ to the log-odds,
- **multiplies** the odds by $e^{w_j}$,
- changes $p$ by an amount that **depends on where you start**.

To see why, differentiate $\sigma(z) = (1+e^{-z})^{-1}$ with the chain rule:

$$
\sigma'(z) = \frac{e^{-z}}{(1+e^{-z})^2} = \sigma(z)\,\big(1-\sigma(z)\big)
$$

So the slope of $p$ along $x_j$ is $w_j\,p(1-p)$. It is steepest at $p = 0.5$, where it equals $w_j/4$, and it is nearly flat close to 0 or 1. You can confirm the formula with a central finite difference:

```python
h = 1e-5
numeric = (sigmoid(z + h) - sigmoid(z - h)) / (2 * h)
assert np.allclose(numeric, sigmoid(z) * (1 - sigmoid(z)), atol=1e-8)
```

A weight describes how the **model's** prediction changes. It does not show that studying *causes* passing.

#### Boundary condition: XOR-shaped classes

**XOR** ("exclusive or") means class 1 when exactly one of two yes/no features is on.

|  | $x_2 = 0$ | $x_2 = 1$ |
| --- | --- | --- |
| $x_1 = 0$ | class 0 | class 1 |
| $x_1 = 1$ | class 1 | class 0 |

**Claim:** no straight line separates these classes.

**Proof.** Suppose some weights put every point strictly on its correct side.

- The class 0 points require $w_0 < 0$ and $w_0 + w_1 + w_2 < 0$. Adding them gives $2w_0 + w_1 + w_2 < 0$.
- The class 1 points require $w_0 + w_1 > 0$ and $w_0 + w_2 > 0$. Adding them gives $2w_0 + w_1 + w_2 > 0$.

The same quantity cannot be both negative and positive, so no such weights exist. ∎

**Fix: add a feature.** Use the interaction term $x_1x_2$:

$$
z = -1 + 2x_1 + 2x_2 - 4x_1x_2
$$

The four corners now score $-1, +1, +1, -1$, all on the correct side. The model is still linear in its **weights**. In the original $(x_1, x_2)$ plane, $z$ factors as $-4(x_1 - 0.5)(x_2 - 0.5)$, so the boundary is a **cross** made of two lines. This is the feature-map idea you used to get curves from linear weights.

### Contrasting Cases

| Weights $(w_0,w_1,w_2)$ | $p = 0.5$ set | $p$ at B $(4,8)$ | What it teaches |
| --- | --- | --- | --- |
| $(-6, 1, 0.5)$ | $x_2 = 12 - 2x_1$ | 0.881 | reference case |
| $(-12, 2, 1)$ | same line | 0.982 | doubling all weights steepens $p$ without moving the line |
| $(6, -1, -0.5)$ | same line | 0.119 | negating all weights swaps the sides |
| $(-3, 1, 0)$ | vertical line $x_1 = 3$ | 0.731 | a zero weight means that feature is ignored |

**Non-example:** $z = -25 + x_1^2 + x_2^2$. Here $z = 0$ is a circle of radius 5. The model is linear in its weights over the features $x_1^2, x_2^2$, but its boundary is **not** linear in $x_1, x_2$.

#### Faded Example: draw a boundary

Take $(w_0, w_1, w_2) = (-4,\ 2,\ -1)$.

> [!question] Complete and sketch
>
> 1. Boundary equation solved for $x_2$: ____
> 2. Two points on it: ____ and ____
> 3. Score at $(0,0)$, and the class on that side: ____
> 4. Is class 1 above or below the line? ____
> 5. $p$ at $(4, 1)$: ____

> [!check]- Answer & Why
>
> 1. $-4 + 2x_1 - x_2 = 0$, so $x_2 = 2x_1 - 4$.
> 2. For example, $(2,0)$ and $(4,4)$.
> 3. $z = -4$, so the origin's side is class 0.
> 4. **Below** (to the right of) the line. Because $w_2 < 0$, increasing $x_2$ lowers the score. Never assume "above" means class 1.
> 5. $z = -4 + 8 - 1 = 3$, so $p \approx 0.953$.

### Exit Check (Unassisted Production)

Close the notes above and work on paper.

> [!question] 1. Mechanism recall  
> Explain why we make the log-odds linear rather than $p$ itself. Then derive $p$ as a function of $z$.

> [!check]- Answer & Why  
> A linear score ranges over all real numbers. So do log-odds, but $p$ must stay between 0 and 1, so a linear $p$ would eventually leave that range.
>
> From $\ln\frac{p}{1-p} = z$: $\frac{p}{1-p} = e^z$, then $p(1+e^z) = e^z$, so $p = \frac{1}{1+e^{-z}}$.

> [!question] 2. Discrimination  
> (a) Convert $p = 0.2$ to odds and log-odds. (b) What $p$ does the opposite score give? (c) If $w_1 = 0.7$, which is true for one more unit of $x_1$: $p$ rises by 0.7, $p$ is multiplied by about 2.01, or the odds are multiplied by about 2.01?

> [!check]- Answer & Why  
> (a) Odds $= 1/4$ and log-odds $\approx -1.386$.  
> (b) $1 - 0.2 = 0.8$, by the symmetry $\sigma(-z) = 1-\sigma(z)$.  
> (c) Only the **odds** are multiplied by $e^{0.7} \approx 2.01$. Adding to $p$ or multiplying $p$ by a fixed amount could push it above 1.

> [!question] 3. Draw it  
> For $(w_0,w_1,w_2) = (3, -1, -1)$, sketch the $p = 0.5$ line, shade the class 1 side, and find $p$ at $(1,1)$.

> [!check]- Answer & Why  
> The line is $x_1 + x_2 = 3$, through $(3,0)$ and $(0,3)$. At the origin $z = 3 > 0$, so shade the origin's side (below the line). At $(1,1)$, $z = 1$ and $p \approx 0.731$.

> [!question] 4. Novel transfer  
> Seedlings thrive (class 1) between 15 °C and 25 °C and fail outside that range. Can $z = w_0 + w_1x$ capture this, where $x$ is temperature? If not, design a score that does.

> [!check]- Answer & Why  
> No. That score only rises, only falls, or stays constant as $x$ grows, so it cannot be positive in the middle and negative at both ends.
>
> Add the feature $x^2$. One valid choice is $z = -0.1(x-15)(x-25) = -37.5 + 4x - 0.1x^2$. It is zero at 15 and 25, and at 20 it equals $2.5$, giving $p \approx 0.924$. Other positive multiples of $(x-15)(25-x)$ keep the same boundary points but change the steepness.

> [!question] 5. Spiral link: exponent rules  
> Prove that $\text{odds}(x+1)/\text{odds}(x)$ does not depend on $x$ when $z = w_0 + w_1x$. Then, for $w_1 > 0$, find the increase in $x$ that doubles the odds.

> [!check]- Answer & Why  
> $\dfrac{e^{w_0 + w_1(x+1)}}{e^{w_0 + w_1x}} = e^{w_1}$, because exponents subtract under division and everything involving $x$ cancels.
>
> To double the odds you need $e^{w_1\Delta} = 2$, so $\Delta = \ln 2 / w_1$.

### Retention Anchors

**Primitives**

- Odds $= p/(1-p)$, and $p = \text{odds}/(1+\text{odds})$.
- Score $z$ = log-odds, and $p = \sigma(z) = 1/(1+e^{-z})$.
- The boundary is $p = 0.5 \iff z = 0$.

**Causal edges**

- Feature $+1$ → score $+w_j$ → odds $\times e^{w_j}$ → change in $p$ depends on the starting $p$.
- Linear score → flat boundary in the features you supplied.
- New features → the boundary can curve in the original inputs.

**Refuted**

- ✗ "It is least squares on 0/1 labels." The model passes the score through a sigmoid, and the weights are fitted by a different rule.
- ✗ "Each unit adds fixed probability." It adds fixed **log-odds**.
- ✗ "Any two classes can be split by a line." XOR cannot without a new feature.

**Next:** where the weights come from, starting from the likelihood of the observed labels.
