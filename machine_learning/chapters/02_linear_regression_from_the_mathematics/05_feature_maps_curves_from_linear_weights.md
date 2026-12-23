## Feature Maps: Curves from Linear Weights

### Advance Organizer

**Where you are.** You can fit $\hat y = w_0 + w_1x_1 + \dots + w_px_p$ by solving the normal equations. Here $\hat y$ ("y-hat") means the model's prediction, and each $w$ is a **weight**, a number the fit chooses.

**The problem.** Many relationships bend. This unit shows how to fit curves **with the same solver**, by changing only the columns you give it.

**What you need first:**

| Prerequisite | One-line refresher |
| --- | --- |
| Design matrix $X$ | One row per example, one column per input, plus a column of 1s for the intercept. |
| Normal equations | Solve $X^\top X w = X^\top y$ to get the weights with the smallest squared error. |
| Training vs. test error | Error on the rows used for fitting vs. on rows held out from fitting. |
| Mean squared error (MSE) | The average of (prediction − truth)². |

Two words used below: a **polynomial** is a sum of powers of $x$, such as $1 + x + x^2$. Its **degree** is the highest power, here 2.

> [!question] Readiness check  
> For the model $\hat y = 1 + 3x$ and the point $x = 2$, $y = 5$, what is the squared error?

> [!check]- Answer & Why  
> The prediction is $1 + 3(2) = 7$. The error is $7 - 5 = 2$, so the squared error is $4$. MSE averages this quantity over all rows.

---

> [!question] Entry Prediction  
> Five points are $(-2,3), (-1,1), (0,1), (1,3), (2,7)$. They bend upward.
>
> 1. Can the normal equations produce a curve through all five?
> 2. If you keep adding columns $x^2, x^3, x^4, \dots$, what happens to training error? To test error?
>
> Write your answers down before reading on.

> [!check]- Answer & Why
>
> 1. Yes. Add a column containing $x^2$. The solver does not care how a column was made.
> 2. With the same training rows, the best training error can never go up. Test error has no such guarantee, and it can become enormous.
>
> The rest of the unit shows why.

---

### Concrete-to-Abstract Model

#### Step 1: A straight line fails

Fit $\hat y = w_0 + w_1 x$ to the five points. The normal equations give $w_0 = 3$ and $w_1 = 1$.

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- |
| true $y$ | 3 | 1 | 1 | 3 | 7 |
| line $\hat y$ | 1 | 2 | 3 | 4 | 5 |
| residual $y - \hat y$ | 2 | −1 | −2 | −1 | 2 |

The MSE is $14/5 = 2.8$. The residuals go positive, negative, positive. That pattern says the line is missing a bend.

#### Step 2: Add one column

Build each row as $[1,\ x,\ x^2]$ and call the new matrix $\Phi$ (capital "phi"):

$$
\Phi=\begin{bmatrix}1&-2&4\\1&-1&1\\1&0&0\\1&1&1\\1&2&4\end{bmatrix},\qquad \Phi^\top\Phi=\begin{bmatrix}5&0&10\\0&10&0\\10&0&34\end{bmatrix},\qquad \Phi^\top y=\begin{bmatrix}15\\10\\44\end{bmatrix}
$$

Now solve, exactly as before:

1. The middle equation is $10w_1 = 10$, so $w_1 = 1$.
2. The first is $5w_0 + 10w_2 = 15$, so $w_0 = 3 - 2w_2$.
3. The third is $10w_0 + 34w_2 = 44$. Substituting gives $30 + 14w_2 = 44$, so $w_2 = 1$ and $w_0 = 1$.

The fit is $\hat y = 1 + x + x^2$. At $x=-2$ it gives $3$, and at $x=2$ it gives $7$. All five residuals are zero.

#### Step 3: Name what you did

A **feature map** $\phi$ is a fixed recipe that turns one row's raw inputs into a list of columns. Here $\phi(x) = [1, x, x^2]$. Using one is also called **basis expansion**, because each column is a building block (a "basis" piece) of the final curve.

```mermaid
flowchart LR
    A["Training inputs x"] --> B["Feature map: 1, x, x squared"]
    B --> C["Design matrix Φ"]
    Y["Training targets y"] --> D["Normal equations"]
    C --> D
    D --> E["Weights w"]
    F["New input x"] --> G["Same feature map"]
    G --> H["Prediction: w · φ(x)"]
    E --> H
```

Notice two rules in the diagram:

- A new input must pass through the **same** map used in fitting.
- $\phi$ uses only inputs you will have at prediction time. A column computed from $y$ would be a leak.

#### Step 4: The invariant, "linear in the parameters"

A model is **linear in the parameters** when it has the form

$$
\hat y = w_0\,\phi_0(x) + w_1\,\phi_1(x) + \dots + w_m\,\phi_m(x)
$$

Each weight multiplies a number that **contains no weights**, and the results are added. The columns may bend $x$ however they like.

A quick test: take the partial derivative $\partial \hat y / \partial w_j$. For a model of this form, no weight appears in the answer.

| Model | Linear in the weights? | Why |
| --- | --- | --- |
| $w_0 + w_1x + w_2x^2$ | Yes | $x^2$ is just a number once $x$ is known. |
| $w_0 + w_1\sin x + w_2e^x$ | Yes | The columns are $1, \sin x, e^x$. |
| $w_0 + e^{w_1x}$ | No | $\partial\hat y/\partial w_1 = x e^{w_1x}$ still contains $w_1$. |
| $w_0 + \sin(w_1x)$ | No | The weight is inside the sine. |

**Invariant:** choose $\phi$ first, and the unknown weights enter linearly. The squared-error problem is then the one you already solved, with $\Phi$ in place of $X$:

$$
\Phi^\top\Phi\, w = \Phi^\top y
$$

**Boundary:** a unique solution needs independent columns. For a degree-$d$ polynomial in one input, that means at least $d+1$ **different** $x$ values.

> [!question] Checkpoint  
> Is $\hat y = w_0 + w_1 \log x + w_2 / x$ (for $x>0$) linear in the parameters? Is it a straight line in $x$?

> [!check]- Answer & Why  
> It **is** linear in the parameters, with $\phi(x) = [1, \log x, 1/x]$. It is **not** a straight line in $x$. "Linear" describes how the weights enter, and says nothing about the shape against $x$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: Raise the degree and watch both errors

The data is artificial, so we know the truth: $y = \sin(3x)$ plus random noise. There are 15 training rows and 1,000 test rows, with $x$ between $-1$ and $1$.

```python
import numpy as np

def phi(x, d):
    """One row per input; columns 1, x, x^2, ..., x^d."""
    return np.column_stack([x**j for j in range(d + 1)])

def fit(P, y):
    return np.linalg.solve(P.T @ P, P.T @ y)   # normal equations

def mse(P, w, y):
    return np.mean((P @ w - y) ** 2)

rng = np.random.default_rng(42)
def make_data(n):
    x = rng.uniform(-1, 1, n)
    y = np.sin(3 * x) + rng.normal(0, 0.2, n)
    return x, y

x_tr, y_tr = make_data(15)
x_te, y_te = make_data(1000)

previous = np.inf
for d in [1, 2, 3, 5, 7, 9, 11]:
    w = fit(phi(x_tr, d), y_tr)          # learn from training rows only
    train = mse(phi(x_tr, d), w, y_tr)
    test = mse(phi(x_te, d), w, y_te)    # same map, same weights
    assert train <= previous + 1e-9      # self-check: never goes up
    previous = train
    print(f"{d:2d}  train={train:.4f}  test={test:.4f}")
```

Results from running this script with NumPy 2.5.4:

| Degree | Train MSE | Test MSE | Reading |
| --- | --- | --- | --- |
| 1 | 0.1616 | 0.2000 | Underfits: too stiff |
| 2 | 0.1481 | 0.2232 | Train improved, test got **worse** |
| 3 | 0.0186 | 0.0449 | Large improvement |
| 5 | 0.0140 | 0.0495 | Slightly worse on test |
| 7 | 0.0131 | 0.0532 | Slightly worse again |
| 9 | 0.0126 | 0.1327 | Overfitting is clear |
| 11 | 0.0050 | 145,456.6 | Wild swings |

**Why training error cannot rise.** A degree-3 curve is also a degree-5 curve with $w_4 = w_5 = 0$. The degree-5 search includes that choice, so its best training error is at least as low.

**Why test error can rise.** The solver is scored only on the 15 training rows. Between and beyond those points, nothing in the training loss restrains the curve.

**Keep the test honest.** If you pick degree 3 *because* of the test column, the test rows have helped choose your model. Its test MSE is then no longer a clean estimate for unseen data. A later unit handles how to choose.

#### See the boundary

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img">  
<title>Degree 3 versus degree 11 fits (svg_diagram)</title>  
<rect x="140" y="30" width="104" height="240" fill="#888" opacity="0.12" />  
<line x1="60" y1="150" x2="540" y2="150" stroke="#888" stroke-width="0.5" />  
<path d="M 72 149 L 88 162 L 103 174 L 118 185 L 133 194 L 148 202 L 164 207 L 179 210 L 194 210 L 209 207 L 224 202 L 239 195 L 255 185 L 270 174 L 285 163 L 300 150 L 315 137 L 330 126 L 346 115 L 361 105 L 376 98 L 391 93 L 406 90 L 421 90 L 437 93 L 452 98 L 467 106 L 482 115 L 497 126 L 512 138 L 528 151" fill="none" stroke="#888" stroke-width="1.5" stroke-dasharray="5 4" />  
<path d="M 72 122 L 83 141 L 94 157 L 105 171 L 116 183 L 127 192 L 138 199 L 148 205 L 159 209 L 170 210 L 181 211 L 192 210 L 202 208 L 213 204 L 224 200 L 235 194 L 246 188 L 257 182 L 268 174 L 278 167 L 289 159 L 300 151 L 311 142 L 322 134 L 332 127 L 343 119 L 354 112 L 365 106 L 376 101 L 387 96 L 398 92 L 408 90 L 419 89 L 430 89 L 441 90 L 452 94 L 462 99 L 473 105 L 484 114 L 495 126 L 506 139 L 517 155 L 528 173" fill="none" stroke="`#2a7de1`" stroke-width="2.5" />  
<path d="M 124 31 L 124 269 M 138 270 L 140 30 M 222 30 L 233 168 L 244 196 L 255 180 L 266 164 L 277 169 L 288 192 L 299 220 L 310 235 L 320 230 L 331 203 L 342 164 L 353 124 L 364 96 L 375 84 L 386 85 L 397 93 L 408 97 L 419 93 L 430 85 L 441 85 L 452 102 L 463 134 L 473 152 L 484 114 L 495 31 M 501 30 L 503 61 L 505 97 L 506 137 L 507 175 L 508 221 L 509 270" fill="none" stroke="`#e8590c`" stroke-width="1.5" />  
<g fill="#888">  
<circle cx="419" cy="100" r="4" /><circle cx="274" cy="167" r="4" /><circle cx="455" cy="111" r="4" /><circle cx="386" cy="84" r="4" /><circle cx="124" cy="190" r="4" /><circle cx="506" cy="135" r="4" /><circle cx="413" cy="98" r="4" /><circle cx="424" cy="76" r="4" /><circle cx="139" cy="199" r="4" /><circle cx="279" cy="173" r="4" /><circle cx="244" cy="196" r="4" /><circle cx="485" cy="111" r="4" /><circle cx="362" cy="100" r="4" /><circle cx="440" cy="89" r="4" /><circle cx="275" cy="165" r="4" />  
</g>  
<g fill="#888" font-size="12" text-anchor="middle">  
<text x="83" y="290">x = −1</text><text x="300" y="290">x = 0</text><text x="517" y="290">x = 1</text>  
<text x="192" y="25">gap in training data</text>  
<text x="40" y="34">y = 2</text><text x="40" y="274">y = −2</text>  
</g>  
<text x="150" y="307" fill="`#2a7de1`" font-size="12">solid blue: degree 3</text>  
<text x="300" y="307" fill="`#e8590c`" font-size="12">orange: degree 11</text>  
<text x="430" y="307" fill="#888" font-size="12">dashed: truth</text>  
</svg>

The orange curve leaves the picture where it goes beyond $\pm 2$. It does so in two kinds of places:

- **Outside the training range** (here $-0.81$ to $0.95$). At $x=-1$, degree 11 predicts about $3262$, while $\sin(-3) \approx -0.14$.
- **In a wide gap inside the range** (between $-0.74$ and $-0.26$). Near $x=-0.61$, it reaches about $42$.

Degree 3 is not safe far outside either. At $x = 1.2$ it predicts about $-1.57$, while $\sin(3.6) \approx -0.44$.

#### Misconception repairs

**"Linear regression can only fit straight lines."** False. Step 2 fit a parabola exactly. In a 3D plot with axes $x$, $x^2$ and $y$, the model is a flat plane. The inputs can only lie where the second coordinate equals the square of the first, so viewed against $x$ alone you see a curve.

**"Raising the degree always improves test error."** False. In the table, going from degree 1 to 2 made test error worse, and degree 11 was far worse still. The guarantee covers **training** error only. These exact values belong to this dataset. I also ran seeds 0, 1, 2, 3, 4 and 7, and in each, degree 11 had far larger test error than degree 3.

#### Worked Example B: Interaction terms

An **interaction term** is a column that multiplies two different inputs, such as $x_1x_2$. It lets the effect of one input **depend on** the other.

Made-up plant data: $x_1$ = extra light (0 or 1), $x_2$ = extra water (0 or 1), $y$ = growth in cm.

| $x_1$ | $x_2$ | $y$ | Effect you can read off |
| --- | --- | --- | --- |
| 0 | 0 | 2 | Starting point |
| 1 | 0 | 3 | Light alone adds 1 |
| 0 | 1 | 4 | Water alone adds 2 |
| 1 | 1 | 9 | Both add 7, which is more than $1+2$ |

**Without the product**, $\phi = [1, x_1, x_2]$. The normal equations give $\hat y = 1 + 3x_1 + 4x_2$, with predictions $1, 4, 5, 8$. Every row is off by 1, so MSE $=1$. This model forces light to add the same amount with or without water.

**With the product**, $\phi = [1, x_1, x_2, x_1x_2]$. Go row by row:

1. Row $(0,0)$ gives $w_0 = 2$.
2. Row $(1,0)$ gives $w_0 + w_1 = 3$, so $w_1 = 1$.
3. Row $(0,1)$ gives $w_0 + w_2 = 4$, so $w_2 = 2$.
4. Row $(1,1)$ gives $2 + 1 + 2 + w_3 = 9$, so $w_3 = 4$.

The effect of light is now $\partial\hat y/\partial x_1 = 1 + 4x_2$. It is 1 without extra water and 5 with it.

**Column growth.** With $p$ raw inputs, a full degree-2 map has $1$ constant, $p$ originals, $p$ squares and $p(p-1)/2$ pairwise products. For $p = 10$, that is $66$ columns. More columns mean more flexibility, so check test error.

#### Faded Practice

> [!question] Your turn: finish the fit  
> Data: $(-1, 4), (0, 1), (1, 2)$. Use $\phi(x) = [1, x, x^2]$.
>
> 1. Given: the first row of $\Phi$ is $[1, -1, 1]$. Write the other two.
> 2. Compute $\Phi^\top\Phi$ and $\Phi^\top y$: ______
> 3. Solve for $w$: ______
> 4. Predict at $x = 3$, and say whether you trust it.

> [!check]- Answer & Why
>
> 1. The rows are $[1,0,0]$ and $[1,1,1]$.
> 2. $\Phi^\top\Phi = \begin{bmatrix}3&0&2\quad 0&2&0\quad 2&0&2\end{bmatrix}$ and $\Phi^\top y = \begin{bmatrix}7\quad -2\quad 6\end{bmatrix}$.
> 3. The middle equation gives $w_1=-1$. Subtracting the third equation from the first gives $w_0 = 1$. Then $w_2 = 2$.
> 4. $1 - 3 + 2(9) = 16$. **Do not trust it** on this evidence: $x=3$ is far outside $[-1,1]$.
>
> The training error is zero, but 3 independent columns can always match 3 rows exactly. That zero says nothing about new data.

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> A classmate says: "Degree 11 has training MSE 0.0050 and degree 3 has 0.0186, so degree 11 is better." Explain why the training comparison was bound to come out this way or tie, and why it does not settle the question.

> [!check]- Answer & Why  
> Every degree-3 curve is also a degree-11 curve with the extra weights set to zero. The degree-11 search therefore cannot do worse on the training rows. The training loss never looks between or beyond those rows, where a flexible curve can swing. Held-out rows expose this: test MSE was 0.0449 for degree 3 and 145,456.6 for degree 11.

> [!question] 2. Transfer to a new setting  
> You predict a cooling bill from outdoor temperature $t$ and air-conditioner hours $h$. You suspect each hour costs more on hotter days.
>
> a. Write a feature map that allows this.  
> b. Which are linear in the parameters? A: $w_0 + w_1 e^{t/10}$. B: $w_0e^{w_1t}$. C: $w_0 + w_1\sqrt h + w_2t^2$.  
> c. A teammate adds the column "bill amount ÷ hours". What is wrong?

> [!check]- Answer & Why  
> a. $\phi(t,h) = [1, t, h, th]$. The effect of an hour is $w_2 + w_3t$, so it changes with temperature. It rises with temperature if $w_3 > 0$.
>
> b. A and C are linear: each column can be computed without knowing any weight. B is not, because $w_1$ sits inside the exponential.
>
> c. It is a **leak**. The bill is the target $y$, which is unknown at prediction time.

> [!question] 3. Produce it unaided  
> Write `quad_map(X)` for an array with two input columns, returning all terms up to degree 2. Generate 20 random rows, make noise-free targets from $y = 1 + 2x_1 - x_2 + 0.5x_1^2 + 3x_1x_2 - 2x_2^2$, fit with the normal equations, and `assert` that you recover the weights.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np

def quad_map(X):
    x1, x2 = X[:, 0], X[:, 1]
    return np.column_stack([np.ones(len(X)), x1, x2, x1**2, x1*x2, x2**2])

rng = np.random.default_rng(0)
X = rng.uniform(-1, 1, (20, 2))
true_w = np.array([1.0, 2.0, -1.0, 0.5, 3.0, -2.0])

P = quad_map(X)
y = P @ true_w
w = np.linalg.solve(P.T @ P, P.T @ y)

assert P.shape == (20, 6)
assert np.allclose(w, true_w)
```
>
> Recovery works because the targets are an exact combination of the columns, with no noise, and the six columns are independent on these rows. Your column order may differ. If so, reorder `true_w` to match.

If any answer was shaky, go back to the matching piece: question 1 to Worked Example A, question 2 to Step 4 and Worked Example B, question 3 to Step 3.

---

### Retention Anchors

**Core primitives**

- **Feature map $\phi$:** a fixed recipe from raw inputs to columns.
- **Linear in the parameters:** weights multiply weight-free numbers, and the results are added.
- **Interaction term:** a product such as $x_1x_2$, so one input's effect can depend on another.

**Causal edges**

- New columns → more flexible shapes → same normal equations.
- Larger nested model → training MSE stays equal or falls.
- More flexibility → test MSE may fall (less underfitting) or rise (overfitting).

**Boundary conditions**

- A unique solution needs independent columns.
- A model with a weight inside $\exp$ or $\sin$ cannot be solved this way as written.
- High-degree polynomials can swing wildly outside the training range and in gaps within it.
- Fit on training rows, apply the same $\phi$ to new rows, and never build a feature from the target.

**One sentence to keep:** the curve bends in $x$, but the unknowns still enter in a straight, additive way.
