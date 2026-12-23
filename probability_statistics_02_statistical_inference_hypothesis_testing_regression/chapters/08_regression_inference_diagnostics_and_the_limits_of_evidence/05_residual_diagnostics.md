## Residual Diagnostics

### Advance Organizer

**Goal:** look at what a fitted line got wrong, name which assumption broke, say which claim that damages, apply a remedy, and state what is still unfixed.

**Refreshers:**

- **Regression table:** each coefficient has an estimate, a standard error (its typical sample-to-sample wobble), and a t-test and interval built from that standard error.
- **Bell curve failures:** strong skew and heavy tails can make normal-based shortcuts inaccurate.
- **Resampling limits:** a bootstrap is trustworthy only if the way you resample copies the way the data were produced.

**When to use this:** after fitting a regression and before believing its table.

The table's formulas assume a **signal-plus-noise model**, $y = a + bx + \text{error}$, with these conditions on the **errors**:

| Condition | Plain meaning |
| --- | --- |
| Straight signal | At every $x$, the errors average zero |
| Equal spread | Errors scatter about equally widely at every $x$ |
| Independence | One row's error tells you nothing about another's |
| Roughly normal errors | Matters mainly for small samples and prediction intervals |

You never see the errors. You see **residuals** (observed $y$ minus the line's **fitted value**), which are your stand-ins for them. A **residual plot** puts fitted values (or $x$) on the horizontal axis and residuals on the vertical axis.

> [!question] Entry Prediction  
> Five points: $x = 1,2,3,4,5$ and $y = 1,4,9,16,25$. The fitted line is $\hat y = -7 + 6x$, with $R^2 = 0.96$ and slope p-value about $0.003$.
>
> Before calculating, predict the **signs** of the five residuals from left to right. Are they a random mix?

> [!check]- Answer & Why  
> The fitted values are $-1, 5, 11, 17, 23$, so the residuals are $+2, -1, -2, -1, +2$.
>
> They form a U shape. The line is too low at both ends and too high in the middle, because the data bend and the line cannot.
>
> A high $R^2$ says the line removes much of the variation in $y$. A small p-value says a zero slope fits poorly. **Neither says a straight line is the right shape.**

### Conceptual Why + Worked Example

#### The procedure and why it works

Least squares forces the residuals to be orthogonal to the column of ones and to the column of $x$. So they always sum to zero and have no leftover **straight-line** trend. Any pattern that remains (a bend, a changing width, a clump) is something the line could not absorb.

```mermaid
flowchart TD
    A["1. Fit the line and compute residuals"] --> B["2. Ask how rows were collected: groups, repeats, time order"]
    B --> C["3. Plot residuals: look for a bend or changing width"]
    C --> D["4. Find far-off x values and refit without them"]
    D --> E["5. Name the broken condition and the damaged claim"]
    E --> F["6. Apply a remedy and re-plot"]
    F --> G["7. State what is still unfixed"]
```

#### Worked example A: a bend and a funnel

Eight separate dishes of bacteria are grown, two for each number of days. Size is in thousands of cells.

| Day $x$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Two dish sizes $y$ | 8, 12 | 16, 24 | 32, 48 | 64, 96 |
| Fitted value from $\hat y = -20 + 23x$ | 3 | 26 | 49 | 72 |
| Residuals | 5, 9 | −10, −2 | −17, −1 | −8, 24 |

**Step 1: read the middle of each pair.** The pair averages of the residuals are $+7, -6, -9, +8$. That is a U shape, so the straight-signal condition is broken.

**Step 2: read the width of each pair.** The gaps are $4, 8, 16, 32$. The spread grows with size (a **funnel**), so equal spread is broken too.

**Step 3: name the damage.** The line's predictions are biased in a patterned way. It even predicts a size of $-20$ at day 0, which is impossible. The single "typical error" in the table is too big for small dishes and too small for large ones.

**Step 4: choose a remedy from the cause.** Growth multiplies, and noise here multiplies too (bigger colonies vary by more cells). Logarithms turn products into sums, so fit $\log_2 y$ instead of $y$.

| Day $x$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $\log_2 y$ | 3, 3.58 | 4, 4.58 | 5, 5.58 | 6, 6.58 |
| Residuals from $2.29 + 1.00x$ | ∓0.29 | ∓0.29 | ∓0.29 | ∓0.29 |

**Step 5: re-plot.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 250" width="100%" role="img">  
<title>Residuals before and after the log transform (svg_diagram)</title>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="40" y="18">Raw y: bend and funnel (svg_diagram)</text>  
<text x="360" y="18">log2 y: level, even band</text>  
<text x="8" y="134">0</text>  
<text x="330" y="134">0</text>  
<text x="55" y="232">1</text><text x="115" y="232">2</text><text x="175" y="232">3</text><text x="235" y="232">4 (day)</text>  
<text x="375" y="232">1</text><text x="435" y="232">2</text><text x="495" y="232">3</text><text x="555" y="232">4 (day)</text>  
<circle cx="60" cy="110" r="5" /><circle cx="60" cy="94" r="5" />  
<circle cx="120" cy="170" r="5" /><circle cx="120" cy="138" r="5" />  
<circle cx="180" cy="198" r="5" /><circle cx="180" cy="134" r="5" />  
<circle cx="240" cy="162" r="5" /><circle cx="240" cy="34" r="5" />  
<circle cx="380" cy="101" r="5" /><circle cx="380" cy="159" r="5" />  
<circle cx="440" cy="101" r="5" /><circle cx="440" cy="159" r="5" />  
<circle cx="500" cy="101" r="5" /><circle cx="500" cy="159" r="5" />  
<circle cx="560" cy="101" r="5" /><circle cx="560" cy="159" r="5" />  
</g>  
<g stroke="currentColor" stroke-dasharray="4 4" fill="none">  
<line x1="25" y1="130" x2="270" y2="130" />  
<line x1="345" y1="130" x2="590" y2="130" />  
</g>  
</svg>

The two panels use different units, so compare their **shapes**, not their heights.

**Step 6: translate back.** A slope of $1.00$ on the $\log_2$ scale means size **doubles** each day. Undoing the log gives $\hat y \approx 4.9 \times 2^x$.

**Step 7: state what is unfixed.**

- At day 4 this predicts $78.4$, while the two dishes average $80$. Undoing a log gives a typical **multiplicative middle**, which here is below the average.
- Logs need every $y$ to be positive.
- A log does nothing about rows that depend on each other.

**When the shape is a bend without multiplication**, add a term instead. For the entry data, fitting $y = a + bx + cx^2$ gives $a=0, b=0, c=1$ and removes the U. Since $x$ and $x^2$ move together, $b$ can no longer be read alone as "the slope". Real noisy data should leave a patternless band, not zeros.

#### Misconception: "x and y must be normally distributed"

Delivery time is $8, 10, 12$ minutes for three bike trips ($x=0$) and $28, 30, 32$ for three van trips ($x=1$). Here $x$ takes only two values, and $y$ forms two separate clumps. The fit is $\hat y = 10 + 20x$, and the residuals are $-2, 0, 2, -2, 0, 2$: one centred clump.

**The model places no normality condition on $x$ or on the pooled $y$ values.** The condition concerns the errors around the line. Even there, a slope interval can tolerate mild non-normality in large samples through the central limit theorem. Heavy tails or strong skew can still break it.

#### Worked example B: leverage versus influence

- **Leverage:** how unusual a point's $x$ is, which gives it the *potential* to tilt the line. It ignores $y$.
- **Influence:** how much the fit *actually* changes when the point is removed.

For one predictor, leverage is

$$
h_i = \frac1n + \frac{(x_i-\bar x)^2}{\sum_j (x_j-\bar x)^2}
$$

Start with $(1,3), (2,3), (3,7), (4,7), (5,10)$, whose line is $0.6 + 1.8x$. Add **one** extra point at a time.

| Added point | New line | Its leverage | Its residual |
| --- | --- | --- | --- |
| P = (15, 27.6) | $0.6 + 1.8x$ | 0.94 | 0 |
| Q = (15, 12) | $4.0 + 0.6x$ | 0.94 | −1 |
| R = (3, 17) | $2.43 + 1.8x$ | 0.17 | 9.17 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 260" width="100%" role="img">  
<title>Same leverage, different influence (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="40" y1="225.8" x2="584" y2="24.2" />  
<line x1="40" y1="202" x2="584" y2="134.8" stroke-dasharray="7 5" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<circle cx="74" cy="209" r="5" /><circle cx="108" cy="209" r="5" /><circle cx="142" cy="181" r="5" /><circle cx="176" cy="181" r="5" /><circle cx="210" cy="160" r="5" />  
<circle cx="550" cy="36.8" r="6" /><circle cx="550" cy="146" r="6" />  
<text x="530" y="28">P</text><text x="546" y="168">Q</text>  
<text x="40" y="20">Solid: base line, also the fit with P (svg_diagram)</text>  
<text x="40" y="40">Dashed: fit with Q</text>  
<text x="300" y="248">x (P and Q are both at x = 15)</text>  
</g>  
</svg>

- **P has high leverage and does not move the line**, because it agrees with the trend. This refutes "every high-leverage point strongly changes the line". It does shrink the slope's standard error from $0.35$ to $0.08$, so your *confidence* now leans heavily on one point.
- **Q cuts the slope from 1.8 to 0.6**, yet its residual is tiny. It pulled the line toward itself, so a residual plot alone can miss it.
- **R has a huge residual but leaves the slope alone**, because it sits at the average $x$. It moves only the intercept.

**Remedy:** check the far point for a recording or unit error. If it is genuine, report the fit with and without it, and gather more data between $x=5$ and $x=15$. **Unfixed:** these data cannot tell you what happens in that gap.

#### Worked example C: dependent errors

**Dependent errors** means some rows' errors move together. Typical causes are repeated measurements on one person, students sharing a teacher, or readings taken close together in time.

Take the extreme case. Eight students give a slope of $2.0$ with standard error $0.8$, so $t = 2.5$ and $p \approx 0.047$. Someone copies every row five times, giving 40 rows.

1. The line is identical, because every point is simply counted five times.
2. The standard-error formula sees "40 independent students". Its new value is $0.8 \times \sqrt{6/38} \approx 0.32$.
3. Now $t \approx 6.3$ and $p < 0.0001$.
4. No new information arrived. The effective sample size is still 8.

**Why:** the formula counts rows and cannot know they are copies. Real clusters are less extreme than exact copies, but the same mechanism operates.

**Remedy: cluster resampling.** Draw **whole students** with replacement, bring all of each drawn student's rows, refit, and repeat. The spread of the slopes is the standard error. Here it behaves like resampling the original eight.

| Method | Unequal spread? | Clustered rows? |
| --- | --- | --- |
| Table formula | No | No |
| Residual bootstrap | No | No |
| Pairs bootstrap (resample rows) | Yes, for slope uncertainty | No |
| Cluster bootstrap | Yes, for slope uncertainty | Yes, with enough clusters |
| Row-shuffling permutation test | No guarantee | No |

None of these repairs a bend. They only measure the uncertainty of whatever line you chose to fit.

**Unfixed:** eight clusters is few, so even the cluster bootstrap is rough and often too narrow. It also cannot create information that was never collected.

For time order, plot residuals in the order collected. A sequence like $+3,+4,+2,+3,-2,-4,-3,-3$ has long same-sign runs, which suggests dependence. Resampling single rows destroys that order, and this unit offers no repair for one unbroken time series.

### Faded Example

Three points, $(1,2), (2,3), (3,4)$, give the line $\hat y = 1 + x$. A fourth point $(10,4)$ is added.

> [!question] Fill the missing steps  
> Given: $n=4$, $\bar x = 4$, $\bar y = 3.25$, $\sum (x-\bar x)^2 = 50$.
>
> 1. Leverage of the new point $=$ ____
> 2. $\sum (x-\bar x)(y - \bar y) =$ ____
> 3. New slope $=$ ____ and intercept $=$ ____
> 4. Residual of the new point $=$ ____
> 5. Is it influential, and how do you know?
> 6. What will you report?

> [!check]- Answer & Why
>
> 1. $h = 1/4 + 36/50 = 0.97$. Its $x$ is far from the others.
> 2. $3.75 + 0.50 - 0.75 + 4.50 = 8$.
> 3. Slope $= 8/50 = 0.16$. Intercept $= 3.25 - 0.16 \times 4 = 2.61$.
> 4. $4 - (2.61 + 1.6) = -0.21$.
> 5. Yes. The slope falls from $1$ to $0.16$ when it is included. The small residual does **not** clear it, because the point dragged the line toward itself.
> 6. Check the record, show both fits, and say that the slope depends on one observation. Deleting it silently would be selective reporting. Keeping it silently would hide how fragile the result is.

### Boundary Conditions & Failure Modes

- **Small samples mislead the eye.** Random errors can look like a funnel or a bend. To calibrate, simulate several datasets of the same size from a well-behaved model and compare their residual plots with yours.
- **A clean plot is not proof.** It means you saw no problem. Clustering may be hidden unless you plot or label by group, and confounding need not leave any trace.
- **Leave-one-out can miss a team.** Two similar far-off points can support each other, so removing only one changes little.
- **Leverage cutoffs are rough.** A common flag is $h > 4/n$ for one predictor. With $n=4$ that cutoff is $1$, which makes it useless. Refit and compare.
- **Normal errors matter for individual predictions.** The central limit theorem helps averages and slopes, but it does not make one new observation's error normal.
- **Do not shop for a p-value.** Trying logs, squared terms and deletions until $p < 0.05$ uses researcher degrees of freedom, and the printed p-value no longer has its advertised error rate. Choose a remedy from the design and the residual pattern, and report every fit you tried.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: diagnose  
> A café fits daily sales against temperature, using eight independent days. The residuals are:
>
| Temperature | 10 | 20 | 30 | 40 |
| --- | --- | --- | --- | --- |
| Two residuals | −1, +1 | −3, +3 | −6, +6 | −10, +10 |
>
> Name the broken condition, the damaged claim, a remedy, and what stays unfixed.

> [!check]- Answer & Why  
> **Pattern:** a funnel with no bend, since each pair averages zero. Equal spread is broken.
>
> **Damage:** the table uses one spread everywhere, $s = \sqrt{292/6} \approx 7.0$. Prediction intervals are therefore far too wide at 10 degrees and too narrow at 40. The slope's formula standard error is also unreliable. The slope estimate itself is not biased by unequal spread when the mean really is straight.
>
> **Remedy:** use a pairs bootstrap for the slope, because it keeps each residual's size attached to its temperature. A residual bootstrap would scatter large residuals onto cool days.
>
> A log of sales is worth trying only if sales are positive and noise is plausibly multiplicative. It can also bend a relationship that was straight, so re-plot.
>
> **Unfixed:** the pairs bootstrap does not correct the prediction interval's width. With eight days, the estimate of how spread changes is very rough.

> [!question] Problem 2: transfer  
> Twelve patients each log weekly exercise hours and a mobility score for 10 weeks. An analyst fits all 120 rows and reports $p = 0.001$. Eleven patients exercise 2 to 8 hours per week. One exercises about 40. Patients chose their own hours.
>
> What would you check and do, and what would still be unsettled?

> [!check]- Answer & Why  
> **Dependence:** rows from one patient share that person's traits. There are 120 rows but far fewer than 120 independent people. Plot residuals by patient and resample **whole patients**.
>
> **Leverage:** the 40-hour patient contributes 10 far-off rows. Remove that **whole patient**, not one row, because the other nine rows would still hold the line in place. Report both fits.
>
> **Shape and spread:** plot residuals against fitted values for a bend or funnel, since benefits might level off at high hours.
>
> **Unsettled:** twelve clusters give rough uncertainty. A bootstrap sample may omit the unusual patient or include them several times, so inspect the slope histogram for separate clumps. The range between 8 and 40 hours is nearly empty. Because patients chose their hours, healthier people may both exercise more and move better. That is confounding, and no transformation or resampling of these columns removes it.

### Retention Anchors

| You see | Broken | Damaged claim | Try | Still check |
| --- | --- | --- | --- | --- |
| Bend | Straight signal | Shape and predictions | Added term or transform | Re-plot; do not extrapolate |
| Funnel | Equal spread | Standard errors, prediction widths | Log, or pairs bootstrap for slope | Meaning after a log; individual intervals |
| Far-off $x$ that moves the fit | Not necessarily any condition | Stability of the slope | Verify, show both fits, collect more | The unsampled gap |
| Groups or repeats | Independence | Standard errors and p-values | Cluster resampling | Few clusters, confounding |

- **Trigger:** before reading the p-value, ask how the rows were collected.
- **Invariant:** leverage is about unusual $x$; influence is about change in the fit.
- **Invariant:** error conditions concern what is left around the line, not the raw shape of $x$ or $y$.
- **Trap:** a high $R^2$ and a small p-value can accompany the wrong model.
- **Trap:** a small residual does not mean a point is harmless.
