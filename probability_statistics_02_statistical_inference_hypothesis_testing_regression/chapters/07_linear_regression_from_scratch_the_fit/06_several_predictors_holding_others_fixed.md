## Several Predictors: Holding Others Fixed

### Advance Organizer

So far a fit used **one predictor** (an input column, $x$) to predict an **outcome** (the column being predicted, $y$). Real outcomes move with several things at once, and those things move with each other.

| You already have | This unit adds |
| --- | --- |
| Slope: a predicted difference in $y$ per 1-unit difference in $x$ | A slope that compares rows **alike on another predictor** |
| Simpson's paradox: a pooled trend can reverse inside groups | A calculation that makes the within-group comparison |
| Least squares is a projection onto the columns | Projection onto **more** columns, and what fails when two nearly coincide |

Three new terms:

- **Multiple regression:** a least-squares fit with two or more predictors.
- **Adjusted coefficient:** the number multiplying one predictor in that fit, with the other predictors in the model.
- **Collinearity:** predictors that nearly (or exactly) repeat one another's information.

> [!question] Entry Prediction  
> Six students, with invented data. *Quiz* is a score out of 10 taken **before** any tutoring.
>
| Student | Tutoring hours $x$ | Prior quiz $z$ | Exam $y$ |
| --- | --- | --- | --- |
| A | 5 | 4 | 64 |
| B | 7 | 4 | 70 |
| C | 4 | 6 | 68 |
| D | 4 | 6 | 68 |
| E | 1 | 8 | 72 |
| F | 3 | 8 | 78 |
>
> One line through all six has slope $-1$: each extra tutoring hour goes with 1 point **less**. If you compare only students with the **same quiz score**, will the slope be about $-1$, about 0, or positive? Commit before opening.

> [!check]- Answer & Why  
> **Positive: $+3$.** Among quiz-4 students, 2 more hours go with 6 more points (A to B). Among quiz-8 students, the same holds (E to F).
>
> **Why the pooled line disagrees:** students with low quiz scores took more hours *and* scored lower. The pooled line mixes "more hours" with "weaker starting point".

### Intuition to Formalism (Concreteness Fading)

#### Concrete: see the two comparisons

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 360" role="img" aria-label="Pooled slope is negative while same-quiz slopes are positive">  
<title>Pooled slope versus same-quiz slopes (svg_diagram)</title>  
<rect width="500" height="360" fill="`#ffffff`" />  
<text x="250" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Pooled versus same-quiz comparisons (svg_diagram)</text>  
<line x1="60" y1="300" x2="470" y2="300" stroke="`#333333`" />  
<line x1="60" y1="40" x2="60" y2="300" stroke="`#333333`" />  
<g font-size="11" fill="`#333333`" text-anchor="middle">  
<text x="60" y="316">0</text><text x="160" y="316">2</text><text x="260" y="316">4</text><text x="360" y="316">6</text><text x="460" y="316">8</text>  
<text x="44" y="304">60</text><text x="44" y="174">70</text><text x="44" y="44">80</text>  
<text x="260" y="340">Tutoring hours</text>  
<text x="18" y="170" transform="rotate(-90 18 170)">Exam score</text>  
</g>  
<line x1="85" y1="124.5" x2="435" y2="215.5" stroke="`#555555`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="310" y1="248" x2="410" y2="170" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="110" y1="144" x2="210" y2="66" stroke="`#c25a00`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="310" cy="248" r="6" /><circle cx="410" cy="170" r="6" /></g>  
<g fill="`#c25a00`"><circle cx="110" cy="144" r="6" /><circle cx="210" cy="66" r="6" /></g>  
<rect x="254" y="190" width="12" height="12" fill="`#222222`" />  
<g font-size="12" fill="`#111111`">  
<text x="318" y="262">A</text><text x="418" y="168">B</text><text x="270" y="194">C, D (quiz 6)</text><text x="94" y="140">E</text><text x="194" y="62">F</text>  
<text x="222" y="72">quiz 8: +3 per hour</text>  
<text x="338" y="248">quiz 4: +3 per hour</text>  
<text x="300" y="136">all six: -1 per hour</text>  
<line x1="330" y1="141" x2="312" y2="180" stroke="`#555555`" />  
</g>  
</svg>

This is Simpson's paradox with a number attached. Sorting into quiz groups works here because several students share each score. With many distinct quiz values, or several variables, the groups become tiny or empty. We need a calculation that does the same job.

#### Representational: strip the quiz out of both columns

**Step 1. Predict hours from quiz.** A one-predictor fit gives $\hat{x} = 10 - z$ (a hat means "predicted"). Keep the **residual** $r_x = x - \hat{x}$: hours beyond what the quiz score predicts.

**Step 2. Predict exam from quiz.** The fit is $\hat{y} = 58 + 2z$. Keep $r_y = y - \hat{y}$.

| Student | $x$ | $\hat{x}$ | $r_x$ | $y$ | $\hat{y}$ | $r_y$ | $r_x r_y$ | $r_x^2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 5 | 6 | −1 | 64 | 66 | −2 | 2 | 1 |
| B | 7 | 6 | 1 | 70 | 66 | 4 | 4 | 1 |
| C | 4 | 4 | 0 | 68 | 70 | −2 | 0 | 0 |
| D | 4 | 4 | 0 | 68 | 70 | −2 | 0 | 0 |
| E | 1 | 2 | −1 | 72 | 74 | −2 | 2 | 1 |
| F | 3 | 2 | 1 | 78 | 74 | 4 | 4 | 1 |
| **Sum** |  |  | 0 |  |  | 0 | **12** | **4** |

**Step 3. Fit $r_y$ on $r_x$.** Both residual columns average 0, so

$$
b_x = \frac{\sum r_x r_y}{\sum r_x^2} = \frac{12}{4} = 3
$$

**Why each step:** Steps 1 and 2 remove everything a straight line in quiz score can account for. Step 3 relates only what is left. C and D took exactly the hours their quiz predicts, so $r_x = 0$ and they add nothing to this slope.

```mermaid
flowchart LR
    X["Predictor x"] --> A["Fit x from z, keep residual r_x"]
    Z["Other predictor z"] --> A
    Z --> B["Fit y from z, keep residual r_y"]
    Y["Outcome y"] --> B
    A --> C["Slope of r_y on r_x"]
    B --> C
    C --> D["Adjusted coefficient of x, given z"]
```

#### Abstract: the invariant rule

Multiple regression chooses $b_0, b_x, b_z$ together to minimize the sum of squared errors in

$$
\hat{y} = b_0 + b_x x + b_z z
$$

**The rule:** the coefficient of $x$ equals the slope of ($y$ with the other predictors removed) on ($x$ with the other predictors removed). With three or more predictors, remove **all** the others. This result is known as the Frisch–Waugh–Lovell theorem.

For our data the full fit is $\hat{y} = 28 + 3x + 5z$. Read $3$ as: between two students with the same quiz score, one more tutoring hour goes with a predicted 3 more points.

#### Faded Example

Delivery times, invented data:

| Trip | Distance km $x$ | Stops $z$ | Minutes $y$ |
| --- | --- | --- | --- |
| 1 | 3 | 2 | 30 |
| 2 | 5 | 2 | 32 |
| 3 | 7 | 4 | 46 |
| 4 | 9 | 4 | 52 |

Given: $\hat{x}$ from stops is $4, 4, 8, 8$, and $\hat{y}$ from stops is $31, 31, 49, 49$.

> [!question] Faded Step  
> Compute $r_x$, $r_y$, and the adjusted coefficient of distance. The one-predictor slope of minutes on distance is 4. Will yours match it?

> [!check]- Answer & Why  
> $r_x = -1, 1, -1, 1$ and $r_y = -1, 1, -3, 3$.
>
> $$
> b_x = \frac{1 + 1 + 3 + 3}{4} = 2
> $$
>
> **It does not match 4.** Longer trips also had more stops. The one-predictor slope credits distance with the minutes that come with those extra stops. Comparing trips with equal stops, each km goes with 2 more minutes.

#### Run it from scratch

The script uses only loops and lists. Its last block is used in the collinearity section below.

```python
def mean(v):
    total = 0
    for a in v:
        total = total + a
    return total / len(v)

def fit_line(x, y):                 # returns intercept, slope
    mx, my = mean(x), mean(y)
    top, bottom = 0, 0
    for i in range(len(x)):
        top += (x[i] - mx) * (y[i] - my)
        bottom += (x[i] - mx) ** 2
    slope = top / bottom
    return my - slope * mx, slope

def residuals(x, y):                # part of y that x does not predict
    a, b = fit_line(x, y)
    return [y[i] - (a + b * x[i]) for i in range(len(x))]

def adjusted_slope(x, other, y):
    return fit_line(residuals(other, x), residuals(other, y))[1]

hours = [5, 7, 4, 4, 1, 3]
quiz  = [4, 4, 6, 6, 8, 8]
exam  = [64, 70, 68, 68, 72, 78]
print(round(fit_line(hours, exam)[1], 2))
print(round(adjusted_slope(hours, quiz, exam), 2))
print(round(adjusted_slope(quiz, hours, exam), 2))

logged   = [2, 4, 6, 8]
reported = [2.1, 3.9, 5.9, 8.1]
for last in [76.1, 77.1, 75.1]:
    score = [64.1, 67.9, 71.9, last]
    b1 = adjusted_slope(logged, reported, score)
    b2 = adjusted_slope(reported, logged, score)
    print(last, round(b1, 2), round(b2, 2), round(b1 + b2, 2))
```

[Inference] Expected output, traced by hand and not executed here:

```plaintext
-1.0
3.0
5.0
76.1 1.0 1.0 2.0
77.1 -1.35 3.5 2.15
75.1 3.35 -1.5 1.85
```

### First-Principles Mechanism & Misconceptions

#### Why residuals on residuals works

Split $x$ into two pieces: $x = \hat{x} + r_x$, where $\hat{x}$ is built from $z$. Then

$$
\hat{y} = (b_0 + b_z z + b_x \hat{x}) + b_x r_x
$$

The bracket uses only the constant column and $z$. The residual $r_x$ is **orthogonal** (at right angles) to both. In a projection, directions at right angles can be fitted separately. So $b_x$ is decided by $r_x$ alone.

#### Misconception 1: "Each coefficient equals its one-predictor slope"

**Predict:** we know hours alone gives $-1$. So hours in the two-predictor fit should also be $-1$.

**Refute:** it is $+3$.

**Repair:** the two are linked exactly:

$$
\text{one-predictor slope} = b_x + b_z \times (\text{slope of } z \text{ on } x)
$$

$$
-1 = 3 + 5 \times (-0.8)
$$

The one-predictor slope includes whatever travels with $x$. The two agree only when the second term is zero: $b_z = 0$, or $z$ has no linear association with $x$.

#### Misconception 2: "Controlling for variables makes a coefficient causal"

**Predict:** we held quiz fixed, so one tutoring hour *causes* 3 extra points.

**Refute:** suppose an unrecorded variable $m$ exists: $m = 1$ for students with a scholarship goal (B and F), else 0. Now check this formula against all six rows:

$$
\hat{y} = 56 + 0x + 2z + 6m
$$

> [!question] Check the rival explanation  
> Compute the predictions for B, E and F. What happened to the role of tutoring?

> [!check]- Answer & Why  
> B: $56 + 8 + 6 = 70$. E: $56 + 16 = 72$. F: $56 + 16 + 6 = 78$. All exact, as are the other three rows.
>
> **Tutoring's coefficient is now 0.** In this invented story, motivated students both booked more hours than their quiz predicted and scored higher. The original $+3$ was carrying $m$.

**Repair:** an adjusted coefficient is a comparison among rows alike on the **measured** predictors, in the way the model describes them. It says nothing about unmeasured ones. [Inference] In a real tutoring programme, motivation is a plausible variable of this kind. Randomly assigning hours would break its systematic link with $x$; adding more columns cannot promise that.

A closer fit is not proof either. Adding a predictor can never raise the sum of squared errors, so $R^2$ does not drop.

#### "Adequately modelled" is a second condition

Daily electricity use $y$ depends **only** on temperature: $y = 50 + 3z^2$, where $z$ is degrees away from a comfortable temperature. Ice trays used, $x$, plays no part.

| $z$ | −2 | −1 | 0 | 1 | 2 |
| --- | --- | --- | --- | --- | --- |
| Ice trays $x$ | 5 | 5 | 2 | 1 | 7 |
| Electricity $y$ | 62 | 53 | 50 | 53 | 62 |

> [!question] Predict  
> You "control for temperature" using a straight line in $z$. Will the coefficient of ice trays be 0?

> [!check]- Answer & Why  
> **No, it is 1.75.** A straight line in $z$ is flat for both $x$ and $y$ here, so nothing gets removed: $b_x = 42/24 = 1.75$.
>
> Adding $z^2$ as another predictor gives $b_x = 0$, because $50 + 3z^2$ then fits $y$ exactly. Temperature was measured, but the first model described it with the wrong shape.

#### Collinearity: when two predictors are nearly one

Now predict exam score from hours **logged** by the tutor ($x_1$) and hours **reported** by the student ($x_2$). The columns are almost identical: their correlation is about 0.999.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 220" role="img" aria-label="Two nearly parallel predictors leave only a tiny separate direction">  
<title>Nearly redundant predictors (svg_diagram)</title>  
<rect width="500" height="220" fill="`#ffffff`" />  
<text x="250" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Centred predictor vectors (svg_diagram)</text>  
<line x1="40" y1="160" x2="390" y2="160" stroke="`#1f5fbf`" stroke-width="3" marker-end="url(#ah)" />  
<line x1="40" y1="160" x2="390" y2="115" stroke="`#c25a00`" stroke-width="3" marker-end="url(#ah)" />  
<line x1="390" y1="158" x2="390" y2="119" stroke="`#b00020`" stroke-width="3" stroke-dasharray="5 3" />  
<g font-size="12" fill="`#111111`">  
<text x="180" y="180">x1: logged hours</text>  
<text x="150" y="122">x2: reported hours</text>  
<text x="398" y="136">residual of x2</text>  
<text x="398" y="151">(all that is new)</text>  
<text x="40" y="208">Angle exaggerated for visibility; the true angle is under 3 degrees.</text>  
</g>  
</svg>

The residual of $x_2$ after removing $x_1$ is only $0.1, -0.1, -0.1, 0.1$. So the denominator $\sum r^2$ is just $0.04$. Raising the last exam score by 1 point changes the coefficient of $x_2$ by

$$
\frac{0.1 \times 1}{0.04} = 2.5
$$

| Last score | $b_1$ (logged) | $b_2$ (reported) | $b_1 + b_2$ |
| --- | --- | --- | --- |
| 76.1 | 1.00 | 1.00 | 2.00 |
| 77.1 | −1.35 | 3.50 | 2.15 |
| 75.1 | 3.35 | −1.50 | 1.85 |

**The individual coefficients swing and even change sign; their sum barely moves.** The data say a lot about what happens when both kinds of hours rise together, and very little about one rising while the other stays put.

Boundaries to remember:

- **Exact redundancy** (the same time in hours and in minutes): the residual column is all zeros, the slope is $0/0$, and no unique coefficients exist.
- **Predictions** for usual combinations of predictors can stay steady while coefficients swing. Unusual combinations, such as 5 logged but 7 reported, are extrapolation and can swing widely.
- **Three or more predictors** can be collinear even when no single pair looks alarming. The test is whether one predictor's residual, after removing all the others, is tiny.

#### A trap: shopping for controls

With 5 optional control variables there are $2^5 = 32$ possible sets, so up to 32 different "adjusted coefficients of $x$". Trying them and reporting the favourite is selective reporting. A p-value quoted as if that had been the only analysis understates how easily chance could produce such a find. A small p-value also cannot show that the right variables were included. Choose controls, with reasons, **before** looking at the coefficient.

This unit describes one dataset. The jitter table above is a stress test, not a statement about uncertainty across new samples; that question comes next.

### Contrasting Cases

| Case | Predictors | What happens | Lesson |
| --- | --- | --- | --- |
| Tutoring and quiz | Strongly associated | $-1$ becomes $+3$ | Adjustment can reverse a sign |
| Balanced design (below) | Uncorrelated | $3$ stays $3$ | Adjustment need not move the slope |
| Logged and reported hours | Nearly redundant | $b_1, b_2$ swing widely | Separate roles are poorly pinned down |
| **Non-example:** ice trays | Temperature modelled as a line | $1.75$, though trays play no part | Listing a variable is not the same as adjusting for it adequately |

**Balanced design:** $x = 1, 3, 1, 3$ with $z = 4, 4, 8, 8$ and $y = 63, 69, 83, 89$. Each value of $x$ appears once at each value of $z$. Both the one-predictor and adjusted slopes are 3. This is why blocking with balanced assignment is so clean: the columns, once centred, are orthogonal.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: how do you get the coefficient of $x$ in a fit on $x$ and $z$ using only one-predictor fits? Why does a row with $r_x = 0$ not affect that slope?

> [!check]- Answer & Why  
> Fit $x$ on $z$ and keep $r_x$. Fit $y$ on $z$ and keep $r_y$. The slope of $r_y$ on $r_x$ is the coefficient.
>
> A row with $r_x = 0$ adds $0 \times r_y$ to the top and $0^2$ to the bottom. Its $x$ is exactly what $z$ predicts, so it offers no separate variation in $x$.

> [!question] 2. Novel transfer  
> A shop records ads run ($x$), holiday season ($z$: 0 = no, 1 = yes) and sales in thousands ($y$).
>
> $x = 1, 2, 3, 5, 6, 7$  
> $z = 0, 0, 0, 1, 1, 1$  
> $y = 22, 21, 20, 34, 33, 32$
>
> The one-predictor slope of sales on ads is about $+2.43$. Find the adjusted slope and interpret it.

> [!check]- Answer & Why  
> With a 0/1 predictor, the fit from $z$ is just each group's mean. The $x$ means are 2 and 6; the $y$ means are 21 and 33.
>
> $r_x = -1, 0, 1, -1, 0, 1$  
> $r_y = 1, 0, -1, 1, 0, -1$
>
> $$
> b_x = \frac{-4}{4} = -1
> $$
>
> Among periods of the same season type, one more ad goes with 1 thousand **fewer** predicted sales. The positive pooled slope arose because holidays had both more ads and higher sales. This does **not** show that ads reduce sales: price changes or competitor activity were not measured.

> [!question] 3. Discrimination  
> Which problem is each one? (a) A fit uses height in cm and height in inches, each rounded. (b) A coffee coefficient is adjusted for age but not for smoking. (c) Income is related to health in a U shape, and the model includes income as a straight line while studying another predictor.

> [!check]- Answer & Why  
> (a) **Collinearity:** the two columns differ almost only by rounding, so their separate coefficients rest on rounding error.  
> (b) **Unmeasured or omitted variable:** if smoking is linked to both coffee and the outcome, the coffee coefficient carries part of it.  
> (c) **Inadequate modelling:** income is in the model, but its curved part is left behind and can load onto other coefficients.

> [!question] 4. Spiral link: projection  
> Using the column picture, why can nearly redundant predictors give steady fitted values but unsteady coefficients?

> [!check]- Answer & Why  
> Fitted values are the projection of $y$ onto the space spanned by the columns. Coefficients are the recipe for building that point from the columns. When two columns point almost the same way, reaching a small sideways distance takes a large positive amount of one and a large negative amount of the other. A small change in the target point then changes the recipe a lot.

> [!question] 5. Spiral link: selection effects  
> Admission to a programme depends on both talent and effort. An analyst studies the link between them and "controls for" admission. Is adding this predictor safer than leaving it out?

> [!check]- Answer & Why  
> **No.** Admission is a **collider**: a result of both variables. Comparing people with the same admission status can create an association that is not there in the whole population (less talent is offset by more effort among the admitted). Which variables to adjust for depends on how the data arose, not on having as many columns as possible.

### Retention Anchors

**Primitives**

- Multiple regression: one projection onto the constant column and all predictor columns.
- Adjusted coefficient: slope of $y$-residuals on $x$-residuals, after removing the other predictors.
- Collinearity: a predictor has little variation left once the others are removed.

**Causal edges**

- Associated predictors, with a nonzero other coefficient → one-predictor and adjusted slopes differ.
- Tiny $\sum r_x^2$ → small changes in $y$ can move $b_x$ a lot.
- Omitted or wrongly shaped variable → its influence can remain in $b_x$.

**Refuted**

- ✗ "Each coefficient equals its one-predictor slope." Here it was $-1$ versus $+3$.
- ✗ "Controlling makes it causal." A rival model with an unmeasured variable fitted the same six scores exactly, with 0 for tutoring.
