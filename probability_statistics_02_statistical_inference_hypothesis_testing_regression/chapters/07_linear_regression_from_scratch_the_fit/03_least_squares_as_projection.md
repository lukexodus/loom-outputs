## Least Squares as Projection

### Advance Organizer

**Where you are.** You have looked at scatterplots, measured covariance and correlation, and fitted a line by trying many intercepts and slopes. This unit gets the best line **exactly**, with a few lines of arithmetic. The next unit is about reading what the fitted numbers say.

**The problem it solves.** A search can only find a line that is on its grid, and it does not explain *why* that line wins.

**Two refreshers.**

- **Fit by search:** for each candidate line $y = a + bx$, you computed the sum of squared errors (SSE) and kept the pair $(a, b)$ with the smallest one.
- **Projection:** the multiple of a list $v$ closest to a list $y$ is $\frac{y\cdot v}{v\cdot v}\,v$, and what is left over (the residual) has dot product 0 with $v$.

**Words used here.**

- **Fitted value:** the height of the line at a data point's $x$.
- **Residual:** actual $y$ minus fitted value.
- **Orthogonal:** perpendicular, which means the dot product is 0.
- $\mathbf{1}$: the list of all ones, such as $(1,1,1,1)$.

The data for this unit are four made-up study sessions.

| Session | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $x$ (hours) | 1 | 2 | 4 | 5 |
| $y$ (quiz score) | 3 | 7 | 8 | 10 |

> [!question] Entry Prediction  
> A line $a + bx$ has two ingredients: a constant part and a part that follows $x$. So you try two projections.
>
> - Projecting $y$ onto $\mathbf{1}$ gives the multiple $7$.
> - Projecting $y$ onto $x$ gives the multiple $99/46 \approx 2.15$.
>
> Is $y = 7 + 2.15x$ (a) the least-squares line, (b) close to it, or (c) far from it? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(c), far from it.** At the middle value $x = 3$ this line has height about $13.46$, above every score in the data. Its SSE is about $174.5$.
>
> **Why:** each projection was done as if the other did not exist. The 7 already supplies the typical height of $y$. The list $x$ has all positive entries, so projecting onto it supplies height **again**. The two lists overlap ($\mathbf{1}\cdot x = 12$, not 0), and the overlap gets counted twice.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: every line is a list of four heights

Choose any $a$ and $b$ and write down the line's height at each of the four sessions.

| Choice | Heights at $x = 1,2,4,5$ | Same thing as | SSE against $y$ |
| --- | --- | --- | --- |
| $a=7,\ b=0$ | $(7,7,7,7)$ | $7\cdot\mathbf{1} + 0\cdot x$ | 26 |
| $a=2,\ b=2$ | $(4,6,10,12)$ | $2\cdot\mathbf{1} + 2\cdot x$ | 10 |
| $a=2.5,\ b=1.5$ | $(4,5.5,8.5,10)$ | $2.5\cdot\mathbf{1} + 1.5\cdot x$ | 3.5 |

The lists $\mathbf{1}$ and $x$ are called **columns**, because a data table stacks them vertically. The set of **every** list you can build as $a\cdot\mathbf{1} + b\cdot x$ is the **column space** of $\mathbf{1}$ and $x$. It is the menu of all height lists that some straight line can produce.

SSE is the squared length of $y$ minus the chosen list. So "find the best line" means **"find the list in the column space closest to $y$."** That is projection again, now onto a flat sheet built from two lists instead of onto the multiples of one.

#### Representational: two different pictures

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 340" width="100%" font-family="sans-serif" font-size="13">  
<title>One fit drawn in two spaces (svg_diagram)</title>  
<text x="50" y="22" fill="currentColor" font-weight="bold">Scatterplot: one dot per session</text>  
<text x="390" y="22" fill="currentColor" font-weight="bold">List space: one point per whole list</text>  
<path d="M50 40 L50 290 L330 290" fill="none" stroke="currentColor" />  
<line x1="50" y1="240" x2="320" y2="60" stroke="`#3b82f6`" stroke-width="2" />  
<line x1="95" y1="230" x2="95" y2="210" stroke="`#e0524d`" stroke-width="3" />  
<line x1="140" y1="150" x2="140" y2="180" stroke="`#e0524d`" stroke-width="3" />  
<line x1="230" y1="130" x2="230" y2="120" stroke="`#e0524d`" stroke-width="3" />  
<circle cx="95" cy="230" r="5" fill="currentColor" />  
<circle cx="140" cy="150" r="5" fill="currentColor" />  
<circle cx="230" cy="130" r="5" fill="currentColor" />  
<circle cx="275" cy="90" r="5" fill="currentColor" />  
<text x="92" y="307" fill="currentColor">1</text>  
<text x="137" y="307" fill="currentColor">2</text>  
<text x="227" y="307" fill="currentColor">4</text>  
<text x="272" y="307" fill="currentColor">5</text>  
<text x="335" y="294" fill="currentColor">x</text>  
<text x="34" y="44" fill="currentColor">y</text>  
<text x="60" y="328" fill="currentColor">Residuals are four vertical gaps</text>  
<polygon points="390,250 610,250 700,170 480,170" fill="currentColor" fill-opacity="0.09" stroke="currentColor" stroke-opacity="0.4" />  
<line x1="450" y1="230" x2="555" y2="230" stroke="currentColor" stroke-width="2" />  
<polygon points="565,230 553,225 553,235" fill="currentColor" />  
<text x="540" y="246" fill="currentColor">1</text>  
<line x1="450" y1="230" x2="497" y2="193" stroke="currentColor" stroke-width="2" />  
<polygon points="505,187 499,198 492,190" fill="currentColor" />  
<text x="476" y="187" fill="currentColor">x_c</text>  
<line x1="450" y1="230" x2="580" y2="205" stroke="`#3b82f6`" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="450" y1="230" x2="580" y2="80" stroke="currentColor" stroke-width="1.5" />  
<line x1="580" y1="205" x2="580" y2="80" stroke="`#e0524d`" stroke-width="3" />  
<path d="M568 207 L568 195 L580 193" fill="none" stroke="currentColor" />  
<circle cx="580" cy="205" r="5" fill="`#3b82f6`" />  
<circle cx="580" cy="80" r="5" fill="currentColor" />  
<text x="540" y="65" fill="currentColor">y = (3, 7, 8, 10)</text>  
<text x="590" y="145" fill="currentColor">e = y − p</text>  
<text x="590" y="210" fill="currentColor">p (fitted list)</text>  
<text x="390" y="285" fill="currentColor">Shaded sheet = column space</text>  
<text x="390" y="307" fill="currentColor">The residual list is ONE arrow, square to the sheet</text>  
<text x="390" y="328" fill="currentColor">(schematic: the real space has 4 directions)</text>  
</svg>

The list $x_c$ in the right panel is explained next.

#### Worked Example: center, then project twice

**Step 1. Center $x$.** *Centering* means subtracting the mean from every entry. The mean of $x$ is 3, so

$$
x_c = x - 3\cdot\mathbf{1} = (-2,-1,1,2).
$$

*Why:* we want a second column that does not overlap with $\mathbf{1}$. Now $\mathbf{1}\cdot x_c = -2-1+1+2 = 0$.

**Step 2. Check that the menu is unchanged.** $x_c$ is built from $x$ and $\mathbf{1}$, and $x = x_c + 3\cdot\mathbf{1}$ rebuilds $x$. *Why it matters:* anything buildable from $\mathbf{1}$ and $x$ is buildable from $\mathbf{1}$ and $x_c$. The sheet is the same; only the two directions used to describe it have changed.

**Step 3. Project onto $\mathbf{1}$.**

$$
c_0 = \frac{y\cdot\mathbf{1}}{\mathbf{1}\cdot\mathbf{1}} = \frac{28}{4} = 7
$$

*Why:* this is the level. It is just the mean of $y$.

**Step 4. Project onto $x_c$.**

$$
b = \frac{y\cdot x_c}{x_c\cdot x_c} = \frac{-6-7+8+20}{4+1+1+4} = \frac{15}{10} = 1.5
$$

*Why:* this is the tilt. Because $x_c$ is orthogonal to $\mathbf{1}$, it cannot re-count any of the level.

**Step 5. Add the two pieces and return to $x$.**

$$
p = 7 + 1.5\,(x-3) = 2.5 + 1.5x
$$

So the intercept is $a = 2.5$ and the slope is $b = 1.5$, the pair with SSE 3.5 in the table above.

**Step 6. Check the residuals.** $e = y - p = (-1,\ 1.5,\ -0.5,\ 0)$.

- $e\cdot\mathbf{1} = -1 + 1.5 - 0.5 + 0 = 0$
- $e\cdot x = -1 + 3 - 2 + 0 = 0$

#### Run it: formula against search

This script does the projection, then repeats your brute-force search. The form `[... for v in x]` builds a new list with one entry per value.

```python
x = [1, 2, 4, 5]
y = [3, 7, 8, 10]
ones = [1, 1, 1, 1]

def dot(u, v):
    total = 0
    for i in range(len(u)):
        total = total + u[i] * v[i]
    return total

# projection
x_bar = dot(x, ones) / len(x)
x_c = [v - x_bar for v in x]
c0 = dot(y, ones) / dot(ones, ones)
b = dot(y, x_c) / dot(x_c, x_c)
a = c0 - b * x_bar
e = [y[k] - (a + b * x[k]) for k in range(len(x))]
print("projection", a, b, dot(e, e))
print("checks", dot(e, ones), dot(e, x))

# search
best_sse = 1000000
for i in range(-20, 21):        # intercepts -10, -9.5, ..., 10
    for j in range(-20, 21):    # slopes     -10, -9.5, ..., 10
        a_try = i * 0.5
        b_try = j * 0.5
        miss = [y[k] - (a_try + b_try * x[k]) for k in range(len(x))]
        if dot(miss, miss) < best_sse:
            best_sse = dot(miss, miss)
            best_a = a_try
            best_b = b_try
print("search", best_a, best_b, best_sse)
```

Output:

```plaintext
projection 2.5 1.5 3.5
checks 0.0 0.0
search 2.5 1.5 3.5
```

#### Faded Example

> [!question] Fill in the missing steps  
> New data: $x = (0,2,4,6)$ and $y = (4,5,11,12)$.
>
> 1. Mean of $x$ is 3, so $x_c = (-3,-1,1,3)$.
> 2. Level: $c_0 = \ ?$
> 3. Slope: $b = \ ?$
> 4. Intercept: $a = \ ?$
> 5. Residuals $e = \ ?$, then $e\cdot\mathbf{1} = \ ?$ and $e\cdot x = \ ?$

> [!check]- Answer & Why
>
> - $c_0 = 32/4 = 8$, the mean of $y$.
> - $b = \dfrac{-12-5+11+36}{9+1+1+9} = \dfrac{30}{20} = 1.5$.
> - $a = 8 - 1.5\times 3 = 3.5$. The level 8 is the height at the **mean** of $x$, so you step back 3 units to reach $x = 0$.
> - $e = (0.5,\ -1.5,\ 1.5,\ -0.5)$, with SSE 5.
> - $e\cdot\mathbf{1} = 0$ and $e\cdot x = 0 - 3 + 6 - 3 = 0$. Both zeros confirm that $p$ is the closest list on the sheet. A nonzero value would signal an arithmetic slip.

#### Abstract: the invariant rule

For any data where $x$ takes at least two different values:

$$
x_c = x - \bar{x}\,\mathbf{1}, \qquad b = \frac{y\cdot x_c}{x_c\cdot x_c}, \qquad a = \bar{y} - b\,\bar{x}
$$

$$
e\cdot\mathbf{1} = 0 \quad\text{and}\quad e\cdot x = 0
$$

Here $\bar x$ and $\bar y$ are the means. If you divide the top and bottom of $b$ by $n-1$, you get **covariance of $x$ and $y$ divided by variance of $x$**, two quantities you already know.

---

### First-Principles Mechanism & Misconceptions

#### Why a square-on residual is the smallest

Let $p$ be a list on the sheet whose residual $e$ is orthogonal to both columns. Take any other line's list $q$, and call the step between them $d = q - p$. Then $y - q = e - d$, so

$$
\text{SSE}_q = (e-d)\cdot(e-d) = e\cdot e \;-\; 2\,e\cdot d \;+\; d\cdot d.
$$

The step $d$ is also built from $\mathbf{1}$ and $x$. Since $e$ is orthogonal to both, $e\cdot d = 0$. Therefore

$$
\text{SSE}_q = \text{SSE}_p + d\cdot d.
$$

This is Pythagoras: squared lengths add across a right angle. The extra term $d\cdot d$ is never negative, so **no line can beat $p$**. For example, moving the intercept from 2.5 to 2 gives $d = (-0.5,-0.5,-0.5,-0.5)$, and the SSE rises from 3.5 to $3.5 + 1 = 4.5$.

The same reasoning shows that the residual is orthogonal to **every** list on the sheet, including $x_c$, not only to the two you started with.

#### Why centering splits one problem into two

```mermaid
flowchart TD
    A["Center x to get x_c"] --> B["Dot product of ones and x_c is 0"]
    B --> C["Residual check against ones: slope term drops out"]
    B --> D["Residual check against x_c: level term drops out"]
    C --> E["Level c0 = mean of y"]
    D --> F["Slope b = y.x_c / x_c.x_c"]
    E --> G["Intercept a = c0 - b times mean of x"]
    F --> G
```

Write $e = y - c_0\mathbf{1} - b\,x_c$. Requiring $e\cdot\mathbf{1}=0$ would normally involve both unknowns. But the $b$ term is multiplied by $x_c\cdot\mathbf{1} = 0$, so only $c_0$ remains. The check against $x_c$ loses $c_0$ for the same reason.

#### Misconception 1: "Residuals sum to zero, so the line fits well"

> [!question] Predict  
> The line $y = 37 - 10x$ goes steeply **downhill** through data that rise. Can its residuals add to exactly zero?

> [!check]- Answer & Why  
> **Refute:** yes. Its heights are $(27, 17, -3, -13)$, so the residuals are $(-24,-10,11,23)$. They sum to 0, yet the SSE is 1326 compared with 3.5.
>
> **Why:** *every* line through the point of means $(3, 7)$ has residuals summing to zero, because large positive and negative misses cancel. The sum checks only the **level**. The tilt is checked by $e\cdot x$, which here is $115$, far from 0.
>
> **Repair:** both zeros together say "this is the least-squares line." Neither says "this line describes the data well." The best available line can still be poor (see Case B below).

#### Misconception 2: "The projection picture is the scatterplot"

> [!question] Predict  
> In the scatterplot, the residual segments are vertical, not at right angles to the blue line. Does this contradict "the residual is orthogonal"?

> [!check]- Answer & Why  
> **Refute:** no. The right angle is not in the scatterplot.
>
|  | Scatterplot | List space |
| --- | --- | --- |
| One axis per | variable ($x$, $y$) | session (4 axes) |
| A dot is | one session | a whole list |
| $y$ is | four dots | one point |
| The residuals are | four vertical gaps | one arrow $e$ |
| The right angle is | not shown | between $e$ and the sheet |
>
> **Why:** the gaps are vertical because an error is measured in $y$ only. Measuring at right angles to the line in the scatterplot would minimize a different quantity and can give a different line.
>
> **Repair:** minimize vertical gaps in the scatterplot, which is the same as dropping a perpendicular in list space.

#### Boundary conditions

**When $x$ never varies, there is no unique slope.** Suppose $x = (3,3,3,3)$. Then $x_c = (0,0,0,0)$ and $b = \frac{0}{0}$, which is undefined. The column $x$ is just $3\cdot\mathbf{1}$, so the sheet shrinks to the multiples of $\mathbf{1}$. The closest list is still $(7,7,7,7)$, but $(a,b) = (7,0)$, $(4,1)$ and $(-2,3)$ all produce it. The data hold no information about tilt.

**What the fit does not establish.** Projection is arithmetic that finds the closest line.

- It does not show that $x$ causes $y$. That argument needs random assignment.
- It does not show the pattern holds in a wider population. That argument needs suitable sampling.
- It gives no p-value and no measure of uncertainty.
- Trying many different $x$ variables and reporting only the one with the smallest SSE is selective reporting.

---

### Contrasting Cases

| Case | Data and line | $e\cdot\mathbf{1}$ | $e\cdot x$ | SSE | Verdict |
| --- | --- | --- | --- | --- | --- |
| A: worked example | $x=(1,2,4,5)$, $y=(3,7,8,10)$, line $2.5+1.5x$ | 0 | 0 | 3.5 | Least squares, small misses |
| B: curved pattern | $x=(-2,-1,0,1,2)$, $y=(4,1,0,1,4)$, line $2+0x$ | 0 | 0 | 14 | Least squares, **poor description** |
| C: wrong tilt | Data of A, line $37-10x$ | 0 | 115 | 1326 | **Not** least squares |
| D: non-example | $x=(3,3,3,3)$, $y=(3,7,8,10)$, any line with $a+3b=7$ | 0 | 0 | 26 | **No unique slope** |

**Read B against A.** Both pass both checks. In B, $y$ is exactly $x^2$, a perfect rule that no straight line can follow. Its residuals $(2,-1,-2,-1,2)$ form a U shape, which a residual plot shows at once and the two zeros cannot.

**Read D against B.** B has a definite slope, and that slope is 0. D has no definite slope at all. "The slope is zero" and "the slope cannot be determined" are different findings.

---

### Exit Check (Unassisted Production)

Work each one on paper before opening its answer.

> [!question] 1. Mechanism recall  
> Why can you find the level and the slope by two separate projections after centering, but not before?

> [!check]- Answer & Why  
> After centering, $\mathbf{1}\cdot x_c = 0$. In each residual condition the other unknown is multiplied by this zero and drops out. Before centering, $\mathbf{1}\cdot x$ is generally not 0, so each projection claims part of what the other also explains. If $x$ already has mean 0, it is already centered.

> [!question] 2. Discrimination  
> Data: $x=(1,2,3)$, $y=(2,2,5)$. Which line is the least-squares line?
>
> - A: $y = 3$
> - B: $y = 1 + x$
> - C: $y = 1.5x$

> [!check]- Answer & Why
>
| Line | Residuals | $e\cdot\mathbf{1}$ | $e\cdot x$ | SSE |
| --- | --- | --- | --- | --- |
| A | $(-1,-1,2)$ | 0 | 3 | 6 |
| B | $(0,-1,1)$ | 0 | 1 | 2 |
| C | $(0.5,-1,0.5)$ | 0 | 0 | 1.5 |
>
> **C.** All three have residuals summing to zero, so that check cannot separate them. Only C is also orthogonal to $x$. B looks tempting because it passes exactly through one point and has a small SSE, but its nonzero $e\cdot x$ shows that changing the tilt can still improve it.

> [!question] 3. Fit from scratch  
> Three made-up garden plots: $x$ = grams of fertiliser $(10,20,30)$, $y$ = weeds counted $(9,8,1)$. Find the intercept and slope, verify both residual checks, and name one conclusion the fit does not support.

> [!check]- Answer & Why
>
> - $\bar x = 20$, so $x_c = (-10,0,10)$, and $\bar y = 6$.
> - $b = \dfrac{-90+0+10}{200} = -0.4$. The negative sign means the line runs downhill.
> - $a = 6 - (-0.4)(20) = 14$.
> - Fitted values $(10,6,2)$, residuals $(-1,2,-1)$.
> - $e\cdot\mathbf{1} = 0$ and $e\cdot x = -10+40-30 = 0$.
>
> The fit alone does not show that fertiliser reduces weeds. Nothing says the amounts were randomly assigned, so the plots may differ in other ways, such as sunlight.

> [!question] 4. Novel transfer  
> Add 100 to every $x$ in the worked example, giving $(101,102,104,105)$. Without refitting from the start, what happens to the slope, the intercept and the residuals? What would the search script report?

> [!check]- Answer & Why
>
> - **Slope:** unchanged at 1.5, because $x_c$ is still $(-2,-1,1,2)$.
> - **Intercept:** $a = 7 - 1.5\times 103 = -147.5$.
> - **Residuals:** unchanged. The new $x$ is the old $x$ plus $100\cdot\mathbf{1}$, so the column space is the same sheet and the closest list is the same.
> - **Search:** its grid stops at $-10$ and $10$, so it **cannot** reach $-147.5$. It would still print a "best" pair, which would be only the best on that grid. Projection has no grid to fall outside of.

> [!question] 5. Spiral link  
> Earlier you projected onto one list and checked one dot product. What changed here, what stayed the same, and why must your earlier grid search agree?

> [!check]- Answer & Why  
> **Changed:** you project onto a sheet built from two columns, so there are two orthogonality checks. **Same:** the closest point is the one whose residual is square to everything you are projecting onto. **Agreement:** the search and the projection minimize the same SSE over the same kind of line. The search tries points on the sheet one at a time, while projection goes straight to the foot of the perpendicular. They match exactly when that point is on the grid. Otherwise the search can only get as close as its grid allows.

---

### Retention Anchors

**Primitives**

- **Column space of $\mathbf{1}$ and $x$:** every height list some line can produce.
- **Centering:** $x_c = x - \bar x\,\mathbf{1}$, which is orthogonal to $\mathbf{1}$ and leaves the column space unchanged.
- **Least squares:** the list in that space closest to $y$.

**Causal edges**

- Center $x$ → columns orthogonal → level and slope separate into two projections.
- Residual orthogonal to every column → any other line adds $d\cdot d$ to the SSE.
- $x$ never varies → $x_c$ is all zeros → no unique slope.

**Refuted**

- "Residuals sum to zero, so the fit is good." The sum checks only the level.
- "Both checks are zero, so a line is right for these data." They show only that it is the best line.
- "The right angle is in the scatterplot." It is in list space.
