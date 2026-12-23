## Fit a Line by Search

### Advance Organizer

**Goal.** By the end, you can write a program that tries many straight lines, scores each one, and keeps the best. You can also predict how one unusual point moves the winner under two different scoring rules.

**Refreshers.**

- **Scatterplots:** each dot is one case, placed at its two measurements $(x, y)$.
- **Simulation loops:** you can repeat a calculation many times and keep track of a result.
- **Lines and vectors:** $a + bx$ is a line with intercept $a$ (height at $x=0$) and slope $b$, and a vector's dot product with itself is its squared length.

**When this procedure applies.** You have paired numbers, you want to predict $y$ from $x$, and the scatterplot looks roughly like a straight band. The code here is Python.

> [!question] Entry Prediction  
> Here are five points: $x = [1,2,3,4,5]$ and $y = [3,5,7,8,11]$. The line $1 + 2x$ passes **exactly through four of them**.
>
> 1. Must it be the best line?
> 2. If the last $y$ changes from 11 to 26, what happens to the best line?
>
> Write down your guesses before opening the answer.

> [!check]- Answer & Why
>
> 1. **It depends on how "best" is scored.** If you add up the *squared* misses, the line $1.1 + 1.9x$ beats it, although it passes through only one point.
> 2. Under squared scoring, the slope jumps from 1.9 to 4.9. Under absolute-value scoring, the line stays at $1 + 2x$.
>
> "Best" has no meaning until you name the score. The rest of this unit shows why.

### Conceptual Why + Worked Example

#### Step 1: Measure one miss

A **candidate line** is any line you are considering. At a given $x$, its height is written $\hat y$ (say "y-hat"):

$$
\hat y = a + bx
$$

The **residual** is the observed value minus the line's value:

$$
e = y - \hat y
$$

A positive residual means the point is above the line. A negative one means it is below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 250" role="img" style="max-width:420px;width:100%" font-family="sans-serif" font-size="12">  
<title>Residuals are vertical (svg_diagram)</title>  
<line x1="60" y1="220" x2="360" y2="70" stroke="`#2a7ae2`" stroke-width="2.5" />  
<line x1="200" y1="60" x2="200" y2="150" stroke="`#d9534f`" stroke-width="3" />  
<line x1="200" y1="60" x2="236" y2="132" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" opacity="0.6" />  
<circle cx="200" cy="60" r="5" fill="currentColor" />  
<circle cx="200" cy="150" r="4" fill="`#2a7ae2`" />  
<text x="200" y="48" text-anchor="middle" fill="currentColor">observed (x, y)</text>  
<text x="190" y="102" text-anchor="end" fill="`#d9534f`">residual: vertical</text>  
<text x="190" y="118" text-anchor="end" fill="`#d9534f`">y − ŷ</text>  
<text x="232" y="92" fill="currentColor">perpendicular:</text>  
<text x="232" y="108" fill="currentColor">NOT a residual</text>  
<text x="206" y="168" fill="currentColor">(x, ŷ) on the line</text>  
<text x="360" y="62" text-anchor="end" fill="`#2a7ae2`">ŷ = a + bx</text>  
</svg>

**Misconception: "A residual is the shortest, perpendicular distance to the line."** It is not. You are predicting $y$ *at a given $x$*, so the miss is measured with $x$ held fixed: straight up or down. The residual is then in the units of $y$. A slanted distance would mix the units of $x$ and $y$.

#### Step 2: Turn many misses into one score

Simply adding residuals fails, because positive and negative misses cancel. The flat line $\hat y = 6.8$ has residuals $-3.8, -1.8, 0.2, 1.2, 4.2$. They add to zero, yet the line ignores the upward trend completely.

Squaring makes every miss count as positive. The result is the **sum of squared errors (SSE)**, where "error" means residual:

$$
\text{SSE}(a,b) = \sum_{i=1}^{n} \big(y_i - (a + b x_i)\big)^2
$$

Here $i$ numbers the data points and $n$ is how many there are. Smaller is better.

#### Step 3: Score two lines by hand

| $x$ | $y$ | A: $\hat y = 1+2x$ | $e_A$ | $e_A^2$ | B: $\hat y = 1.1+1.9x$ | $e_B$ | $e_B^2$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 | 3 | 0 | 0 | 3.0 | 0.0 | 0.00 |
| 2 | 5 | 5 | 0 | 0 | 4.9 | 0.1 | 0.01 |
| 3 | 7 | 7 | 0 | 0 | 6.8 | 0.2 | 0.04 |
| 4 | 8 | 9 | −1 | 1 | 8.7 | −0.7 | 0.49 |
| 5 | 11 | 11 | 0 | 0 | 10.6 | 0.4 | 0.16 |
| **SSE** |  |  |  | **1.00** |  |  | **0.70** |

**Misconception: "The best line passes through the most points."** Line A hits four points and line B hits one, but B has the smaller SSE. The score uses *how far* every point is missed. It never counts exact hits. B accepts several small misses to shrink A's one larger miss.

**Link to vectors.** Stack B's residuals into the residual vector $[0, 0.1, 0.2, -0.7, 0.4]$. Its dot product with itself is 0.70, so SSE is that vector's squared length. This length is measured in a space with one direction per data point. It is not a perpendicular distance on the scatterplot.

#### Step 4: Search all the candidates

In *Maximum Likelihood by Grid Search*, you tried many parameter values, scored each, and kept the best. A **grid search over slope and intercept** does the same with two settings at once.

|  | Likelihood search | Line search |
| --- | --- | --- |
| What you vary | a parameter such as $p$ | the pair $(a, b)$ |
| Score | log-likelihood | SSE |
| Keep | the **largest** | the **smallest** |

```mermaid
flowchart TD
    A["Set best_score to infinity"] --> B["Take the next pair (a, b)"]
    B --> C["Compute a residual for every data point"]
    C --> D["Square the residuals and add them"]
    D --> E{"Lower than best_score?"}
    E -->|Yes| F["Store this score, a and b"]
    E -->|No| G{"Any pairs left?"}
    F --> G
    G -->|Yes| B
    G -->|No| H["Report the stored line"]
```

A **nested loop** is a loop inside a loop. For each intercept, the inner loop tries every slope.

```python
x = [1, 2, 3, 4, 5]
y = [3, 5, 7, 8, 11]

def sse(a, b):
    total = 0                              # restart for every new line
    for i in range(len(x)):
        residual = y[i] - (a + b * x[i])   # vertical miss
        total += residual ** 2             # ** 2 means "squared"
    return total

best_score = float("inf")                  # infinity: any real score beats it
for i in range(-100, 101):                 # intercepts -10.0 to 10.0
    a = i / 10                             # whole-number counter gives exact steps of 0.1
    for j in range(0, 101):                # slopes 0.0 to 10.0
        b = j / 10
        score = sse(a, b)
        if score < best_score:             # keep the SMALLEST
            best_score, best_a, best_b = score, a, b

print(best_a, best_b, round(best_score, 2))
```

Output: `1.1 1.9 0.7`. The program checked $201 \times 101 = 20{,}301$ lines and found line B.

#### Step 5: Add an outlier and change the score

An **outlier** is a point far from the pattern of the others. Change the last $y$ from 11 to 26 and rerun. The output is `-4.9 4.9 102.7`.

A second score is the **sum of absolute errors (SAE)**, $\sum |e_i|$. The bars mean "drop the minus sign". In code, replace `residual ** 2` with `abs(residual)`.

| Data | Smallest SSE | Smallest SAE |
| --- | --- | --- |
| last $y = 11$ | $1.1 + 1.9x$ | $1 + 2x$ |
| last $y = 26$ | $-4.9 + 4.9x$ | $1 + 2x$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 325" role="img" style="max-width:440px;width:100%" font-family="sans-serif" font-size="12">  
<title>An outlier drags the squared-error line (svg_diagram)</title>  
<line x1="50" y1="300" x2="410" y2="300" stroke="currentColor" />  
<line x1="50" y1="300" x2="50" y2="15" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle"><text x="85" y="316">1</text><text x="155" y="316">2</text><text x="225" y="316">3</text><text x="295" y="316">4</text><text x="365" y="316">5</text><text x="36" y="304">0</text><text x="36" y="204">10</text><text x="36" y="104">20</text></g>  
<line x1="85" y1="300" x2="365" y2="104" stroke="`#d9534f`" stroke-width="2.5" />  
<line x1="85" y1="270" x2="365" y2="190" stroke="`#2a7ae2`" stroke-width="2.5" stroke-dasharray="7 4" />  
<g stroke="`#d9534f`" stroke-width="1.5" stroke-dasharray="2 3"><line x1="85" y1="270" x2="85" y2="300" /><line x1="225" y1="230" x2="225" y2="202" /><line x1="295" y1="220" x2="295" y2="153" /><line x1="365" y1="40" x2="365" y2="104" /></g>  
<g fill="currentColor"><circle cx="85" cy="270" r="5" /><circle cx="155" cy="250" r="5" /><circle cx="225" cy="230" r="5" /><circle cx="295" cy="220" r="5" /><circle cx="365" cy="40" r="5" /></g>  
<g fill="`#d9534f`"><text x="91" y="290">+3.0</text><text x="219" y="220" text-anchor="end">−2.8</text><text x="301" y="180">−6.7</text><text x="373" y="76">+6.4</text></g>  
<text x="60" y="30" fill="`#d9534f`">solid: smallest SSE, −4.9 + 4.9x</text>  
<text x="60" y="48" fill="`#2a7ae2`">dashed: smallest SAE, 1 + 2x</text>  
</svg>

**Why squared error gets dragged.** Line $1+2x$ misses the outlier by 15. Reducing that miss to 14 lowers the squared score by $225 - 196 = 29$, but lowers the absolute score by only 1. Squaring therefore rewards the line for moving toward a distant point, even if other fits get worse.

You have seen this before with a single number. For a flat line, squared error picks the **mean** and absolute error picks the **median**. Changing 11 to 26 moves the mean from 6.8 to 9.8, while the median stays at 7.

**Notice the trap in the picture.** The largest squared-error residual is at $x=4$ (−6.7), an ordinary point. The outlier's residual is smaller (+6.4) because it pulled the line toward itself. "Delete the largest residual" would remove the wrong point.

### Faded Example

The data are $x = [1,2,3,4]$ and $y = [2,4,3,7]$.

> [!question] Fill the gaps  
> **Part A.** Complete line Q, then decide which line wins on SSE.
>
| $x$ | $y$ | P: $1+x$ | $e_P$ | Q: $0.5+1.4x$ | $e_Q$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | 2 | 0 | 1.9 | 0.1 |
| 2 | 4 | 3 | 1 | ? | ? |
| 3 | 3 | 4 | −1 | ? | ? |
| 4 | 7 | 5 | 2 | ? | ? |
>
> **Part B.** Fill blanks (1) to (5).
>
> 
>
```python
def sse(a, b):
    total = 0
    for i in range(len(x)):
        residual = ____          # (1)
        total += ____            # (2)
    return total

best_score = ____                # (3)
for i in range(-50, 51):
    a = i / 10
    for j in range(-50, 51):
        b = j / 10
        score = sse(a, b)
        if ____:                 # (4)
            ____                 # (5)
```

> [!check]- Answer & Why  
> **Part A.** Q's heights are 1.9, 3.3, 4.7, 6.1. Its residuals are 0.1, 0.7, −1.7, 0.9.
>
> SSE for Q is $0.01 + 0.49 + 2.89 + 0.81 = 4.20$. SSE for P is $0 + 1 + 1 + 4 = 6$. **Q wins**, although P passes through a point and Q passes through none.
>
> **Part B.**
>
> 1. `y[i] - (a + b * x[i])`, the observed value minus the line's height at the same $x$.
> 2. `residual ** 2`, so that opposite misses cannot cancel.
> 3. `float("inf")`. Starting at 0 would fail, since no SSE is below 0.
> 4. `score < best_score`, because we are minimizing.
> 5. `best_score, best_a, best_b = score, a, b`. Store the score *and* the line that produced it.
>
> Printing the stored values gives `0.5 1.4`, with a score of 4.2.

### Boundary Conditions & Failure Modes

| Failure | Concrete case | What to do |
| --- | --- | --- |
| **Winner on the grid edge** | With the outlier, limiting $b$ to 0–3 returns $a=0.8$, $b=3.0$, SSE 138.8 | Widen the range and rerun |
| **Grid too coarse** | With whole-number steps, the clean data return $1+2x$, not $1.1+1.9x$ | Use a finer step; the answer is only as precise as the grid allows |
| **SAE ties** | For $y=[3,4,7,8,26]$ at $x = 1$ to 5, every line through $(3,7)$ with slope 2 to 3 scores 17 | Report the tie; otherwise loop order silently picks the line |
| **SAE and a point far sideways** | For $x=[1,2,3,4,20]$, $y=[3,5,7,8,8]$, the SAE slope is about 0.17, though the first four points suggest about 2 | Plot the data; SAE is not immune to every outlier |
| **Curved pattern** | The search still returns a "best" straight line | Check the scatterplot; best among lines can still be poor |

**What the winning line cannot tell you.**

- **SSE is not a p-value.** It has units ($y$ squared) and no null distribution behind it.
- **Winning is not evidence of a real relationship.** A search finds a winner even in random noise. This fit gives no interval or test.
- **A slope is not proof of cause.** Confounding can produce a steep line.

Trying 20,301 lines is **not** 20,301 hypothesis tests, because the search only minimizes one score. However, switching scores or deleting points until you like the slope *is* a researcher degree of freedom. Choose the rule in advance when possible, and report every version you tried.

A formula can find the squared-error winner without a grid, which is the topic coming next. The search remains useful because it works when you change the scoring rule.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Write it from a blank file  
> Use $x = [0,1,2,3,4]$ and $y = [10,8,7,4,2]$. Then change the **first** $y$ to $-5$.
>
> 1. Before coding, predict which way each method's slope will move.
> 2. Write a grid search that reports $a$, $b$ and the score for both SSE and SAE, on both datasets.
> 3. Explain any difference in one or two sentences.

> [!check]- Answer & Why
>
> 
>
```python
x = [0, 1, 2, 3, 4]

def score(a, b, y, rule):
    total = 0
    for i in range(len(x)):
        r = y[i] - (a + b * x[i])
        if rule == "squared":
            total += r ** 2
        else:
            total += abs(r)
    return total

def fit(y, rule):
    best = float("inf")
    for i in range(-200, 201):
        for j in range(-100, 101):
            a, b = i / 10, j / 10
            s = score(a, b, y, rule)
            if s < best:
                best, best_a, best_b = s, a, b
    return best_a, best_b, round(best, 2)

for y in ([10, 8, 7, 4, 2], [-5, 8, 7, 4, 2]):
    for rule in ("squared", "absolute"):
        print(rule, fit(y, rule))
```
>
| Data | SSE: $(a, b, \text{score})$ | SAE: $(a, b, \text{score})$ |
| --- | --- | --- |
| Original | (10.2, −2.0, 0.8) | (10.0, −2.0, 1.0) |
| First $y=-5$ | (1.2, 1.0, 96.8) | (10.0, −2.0, 16.0) |
>
> **Why.** The low point is at the left end, so the squared-error line bends down on the left. Its slope flips from −2 to +1. Moving toward one very large miss reduces the squared total sharply. The SAE line stays with the other four points.
>
> The range had to include negative slopes. A range starting at 0 would have hidden the original trend.

> [!question] Problem 2: A new scoring rule  
> A courier predicts delivery minutes ($y$) from distance ($x$). Each minute *later* than predicted costs 3 units. Each minute *earlier* costs 1 unit.
>
> 1. How would you change the scoring lines?
> 2. Compared with the SAE line, would the new line tend to sit higher or lower? Why?

> [!check]- Answer & Why
>
> 
>
```python
if r > 0:
    total += 3 * r      # actual time was later than predicted
else:
    total += -r         # earlier than predicted, or exactly on time
```
>
> The line tends to sit **higher**. Points above the line are now expensive, so raising predictions reduces the costly misses. For a flat line, this rule picks a 0.75 quantile instead of the median. Nothing else in the search changes.

> [!question] Problem 3: Defend or reject  
> A teammate says: "I searched thousands of lines. My winner passes through more points than any other line, so it is the best. Its existence proves that distance causes delay." Identify each error.

> [!check]- Answer & Why
>
> - **"More points, so best":** SSE and SAE score the sizes of all residuals, not the number of exact hits. The teammate also needs to name the score used.
> - **"Its existence proves":** every search over a nonempty grid produces a winner, even for unrelated data.
> - **"Distance causes delay":** the fit describes an association in these data. Traffic or delivery area could be confounders. A causal claim needs a suitable design, such as random assignment.
>
> A defensible statement is: "Among the lines searched, this one had the smallest score under my chosen rule for this sample."

### Retention Anchors

**Decision triggers**

- Predicting $y$ from $x$ with a roughly straight pattern: fit a line.
- One point looks unusual: plot it, then compare SSE and SAE fits. A disagreement is a reason to investigate, not automatic permission to delete.
- The winner touches a grid edge: widen the grid.

**Invariants**

- Residual = observed − predicted, measured **vertically**.
- "Best" always means best **under a stated score**, among the lines considered.
- The procedure is: **try, score, keep the smallest**.

**Common error traps**

- Using perpendicular distances.
- Counting how many points the line hits.
- Forgetting to reset `total` for each new line.
- Assuming the largest residual identifies the outlier.
- Treating a fitted line as a significance test or a causal result.
