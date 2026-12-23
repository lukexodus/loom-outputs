## Tables of Counts: Chi-Square

### Advance Organizer

**Goal.** Given a table of counts, you will work out what "no connection" would look like, measure how far your data are from it, judge that distance by shuffling and by a smooth curve, and say what the result does *not* show.

**Two refreshers**

- **Permutation test:** if a label makes no difference, you may shuffle the labels, recompute your statistic each time, and see how unusual the real value is.
- **Independence:** two events are independent when knowing one does not change the probability of the other, so $P(A \text{ and } B)=P(A)\,P(B)$.

**Words for this unit**

- A **categorical variable** sorts each individual into a named group, such as *morning* or *tea*.
- A **table of counts** shows how many individuals fall in each combination of two such variables.
- A **cell** is one box in that table.
- The **margins** are the row totals and column totals.
- An **association** means the mix of one variable differs across the groups of the other.

**When the procedure applies:** you have two categorical variables, each individual is counted in exactly one cell, and you ask whether the two variables are associated.

**Running example.** A café records one order from each of 120 different customers.

| Observed | Coffee | Tea | Juice | **Total** |
| --- | --- | --- | --- | --- |
| Morning | 36 | 14 | 10 | **60** |
| Afternoon | 24 | 22 | 14 | **60** |
| **Total** | **60** | **36** | **24** | **120** |

> [!question] Entry Prediction
>
> 1. If time of day made no difference to drink choice, how many of the 60 morning customers would you expect in each column?
> 2. To score the total mismatch, you add up (observed − expected) over all six cells. What do you get?
> 3. If every count were 10 times larger, what would happen to the row percentages? What would happen to the strength of the evidence?

> [!check]- Answer & Why
>
> 1. **30, 18, 12.** Coffee, tea and juice make up 50%, 30% and 20% of all orders. "No difference" means morning customers follow that same mix.
> 2. **Zero**, for every possible table with these margins. The expected counts have the same totals as the observed ones, so surpluses and shortfalls cancel. A useful score must stop this cancelling.
> 3. The percentages **stay the same**, but the evidence gets **much stronger**. The same gap is far harder to produce by luck with 1,200 people than with 120. Keep this in mind, because it separates *strength* from *evidence*.

### Conceptual Why + Worked Example

Here is the whole procedure. The steps below walk through it.

```mermaid
flowchart TD
    A["Observed table of counts"] --> B["Margins: row totals, column totals, n"]
    B --> C["Expected counts: row total x column total / n"]
    A --> D["Chi-square: sum of (O - E) squared / E"]
    C --> D
    A --> E["Shuffle one variable many times"]
    E --> F["Chi-square for each shuffle: null distribution"]
    D --> G["p-value: share at least as large as observed"]
    F --> G
    C --> H{"Expected counts large enough?"}
    H -->|"Yes"| I["Smooth curve is a usable shortcut"]
    H -->|"No"| J["Rely on the shuffle"]
    A --> K["Row percentages: how big is the difference?"]
```

#### Step 1: Expected counts under independence

The **null hypothesis** here is that time of day and drink choice are independent.

If so, the chance that a customer is both *morning* and *coffee* is the product of the two separate chances. We estimate each chance from the margins:

$$
P(\text{morning and coffee}) = \frac{60}{120}\times\frac{60}{120} = 0.25
$$

Out of 120 customers, that is $120 \times 0.25 = 30$. One factor of 120 cancels, which gives the shortcut for any cell:

$$
E = \frac{\text{row total}\times\text{column total}}{n}
$$

This is the **expected count**: the average count the cell would have if the two variables were unrelated and the margins stayed as they are.

| Expected | Coffee | Tea | Juice | Total |
| --- | --- | --- | --- | --- |
| Morning | 30 | 18 | 12 | 60 |
| Afternoon | 30 | 18 | 12 | 60 |

> **Misconception: "Expected counts are what the researcher hopes to see."**  
> No. The café owner may *hope* that mornings are nearly all coffee. That hope appears nowhere in the formula. Expected counts come only from the margins and the assumption of independence. They describe the "nothing going on" world, which is the one you are testing against. They also need not be whole numbers.

#### Step 2: The chi-square statistic

Write $O$ for an observed count. The **chi-square statistic** ("kai-square", written $\chi^2$) is

$$
\chi^2=\sum_{\text{all cells}}\frac{(O-E)^2}{E}
$$

| Cell | $O$ | $E$ | $O-E$ | $(O-E)^2/E$ |
| --- | --- | --- | --- | --- |
| Morning, coffee | 36 | 30 | +6 | 1.200 |
| Morning, tea | 14 | 18 | −4 | 0.889 |
| Morning, juice | 10 | 12 | −2 | 0.333 |
| Afternoon, coffee | 24 | 30 | −6 | 1.200 |
| Afternoon, tea | 22 | 18 | +4 | 0.889 |
| Afternoon, juice | 14 | 12 | +2 | 0.333 |
| **Sum** | 120 | 120 | 0 | **4.844** |

**Why each operation is there**

- **Subtract:** this measures the mismatch in each cell.
- **Square:** surpluses and shortfalls can no longer cancel.
- **Divide by $E$:** counts naturally wobble by roughly $\sqrt{E}$. A miss of 4 is more surprising when you expected 12 than when you expected 1,200. So each term behaves roughly like a squared z-score.
- **Add:** this gives one number for the whole table.

A value of 0 means the table matches independence exactly. Larger means further away, *in any direction*.

#### Step 3: Shuffle to build the null distribution

Is 4.844 large? Write 120 drink orders on cards, shuffle them, and deal 60 to "morning" and 60 to "afternoon". This forces time of day and drink to be unrelated. Both margins stay fixed, so the expected counts are the same in every shuffle.

Run this script, or trace it.

```python
import random, math

rows = ["M"]*60 + ["A"]*60
drinks = (["coffee"]*36 + ["tea"]*14 + ["juice"]*10 +
          ["coffee"]*24 + ["tea"]*22 + ["juice"]*14)

def chi_square(rows, cols):
    n = len(rows)
    total = 0
    for r in ["M", "A"]:
        for c in ["coffee", "tea", "juice"]:
            seen = 0
            for i in range(n):
                if rows[i] == r and cols[i] == c:
                    seen = seen + 1
            expected = rows.count(r) * cols.count(c) / n
            total = total + (seen - expected)**2 / expected
    return total

observed = chi_square(rows, drinks)
random.seed(1)
B = 10000
extreme = 0
shuffled = drinks[:]                  # a copy we can scramble
for b in range(B):
    random.shuffle(shuffled)
    # the tiny 1e-9 stops rounding error from breaking exact ties
    if chi_square(rows, shuffled) >= observed - 1e-9:
        extreme = extreme + 1

print("observed chi-square:", round(observed, 3))
print("shuffle p-value:", round((extreme + 1) / (B + 1), 4))
print("curve p-value:", round(math.exp(-observed / 2), 4))  # this shortcut is for df = 2 only
```

```text
observed chi-square: 4.844
shuffle p-value: 0.0945
curve p-value: 0.0887
```

About 9.5% of shuffles gave a table at least as lopsided as the real one. We count only **large** values, because every kind of departure makes $\chi^2$ larger.

#### Step 4: Overlay the chi-square reference curve

The **chi-square reference curve** is a smooth approximation to the shuffle histogram. Mathematically, it is the distribution you get by squaring several independent standard normal draws (z-scores) and adding them.

How many draws? That number is the **degrees of freedom** (df): how many cells can vary freely once the margins are fixed.

$$
df=(\text{rows}-1)\times(\text{columns}-1)
$$

Here $df=(2-1)(3-1)=2$. Check it by hand: choose the morning coffee and tea counts, and the other four cells are forced by the totals.

**Figure: shuffle histogram with chi-square curve, df = 2 (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Histogram of 10,000 shuffled chi-square values with the chi-square curve for 2 degrees of freedom (svg_diagram)">  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<g fill="`#b8cbe0`" stroke="`#5b7ea6`" stroke-width="1">  
<rect x="50" y="72.4" width="35" height="197.6" />  
<rect x="85" y="173.5" width="35" height="96.5" />  
<rect x="120" y="190.6" width="35" height="79.4" />  
<rect x="155" y="230.1" width="35" height="39.9" />  
<rect x="190" y="243.6" width="35" height="26.4" />  
<rect x="225" y="253.1" width="35" height="16.9" />  
<rect x="260" y="260.6" width="35" height="9.4" />  
<rect x="295" y="266.4" width="35" height="3.6" />  
<rect x="330" y="264.8" width="35" height="5.2" />  
<rect x="365" y="268.8" width="35" height="1.2" />  
<rect x="400" y="268.3" width="35" height="1.7" />  
<rect x="435" y="268.9" width="35" height="1.1" />  
</g>  
<polyline fill="none" stroke="`#b03a2e`" stroke-width="2.5" points="50,30 67.5,83 85,124.4 102.5,156.6 120,181.7 155,216.4 190,237.5 225,250.3 260,258.1 295,262.8 330,265.6 400,268.4 470,269.4 610,269.9" />  
<line x1="219.5" y1="90" x2="219.5" y2="270" stroke="`#111111`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="50" y1="270" x2="610" y2="270" stroke="`#111111`" stroke-width="1" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="50" y="288" text-anchor="middle">0</text>  
<text x="190" y="288" text-anchor="middle">4</text>  
<text x="330" y="288" text-anchor="middle">8</text>  
<text x="470" y="288" text-anchor="middle">12</text>  
<text x="610" y="288" text-anchor="middle">16</text>  
<text x="330" y="312" text-anchor="middle">chi-square value</text>  
<text x="226" y="100">observed 4.84</text>  
<text x="330" y="60" fill="`#3d5f87`">bars: 10,000 shuffles</text>  
<text x="330" y="80" fill="`#b03a2e`">red line: curve, df = 2</text>  
</g>  
</svg>

The bars are lumpy because counts move in whole steps. The curve smooths over those lumps. Its p-value is the area to the right of 4.844, here **0.089**, close to the shuffle's 0.095.

Without software, compare $\chi^2$ with the value that leaves 5% of the curve to its right:

| df | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| 5% cutoff | 3.84 | 5.99 | 7.81 | 9.49 |

Since $4.84 < 5.99$, the p-value is above 0.05. For df = 2 only, the area to the right of $x$ is exactly $e^{-x/2}$.

#### Step 5: Say what the evidence supports

**Evidence.** At $\alpha=0.05$ we fail to reject independence. If drink and time were unrelated, a table at least this lopsided would turn up about 9% of the time.

- It does **not** mean there is a 9% chance that they are unrelated.
- It does **not** show that they are unrelated. A real difference may be too small for 120 customers to reveal clearly.

**Size.** Read the row percentages:

|  | Coffee | Tea | Juice |
| --- | --- | --- | --- |
| Morning | 60% | 23% | 17% |
| Afternoon | 40% | 37% | 23% |

A 20-point coffee gap could matter a lot to a café, even though the test did not reject.

**Now multiply every count by 10.** Each $O-E$ grows 10 times, its square grows 100 times, and $E$ grows 10 times. So $\chi^2$ grows 10 times, to **48.44**. The curve's p-value drops to about $3\times10^{-11}$. The percentages do not move at all.

> **Misconception: "A large chi-square means a strong association."**  
> No. $\chi^2$ mixes the size of the difference with the amount of data. The two café tables show *equally strong* differences with chi-square values of 4.84 and 48.44. Judge strength from the percentages and their differences. Judge evidence from the p-value.

### Faded Example

A shop shows 100 visitors a blue button and 100 other visitors a green one.

|  | Clicked | Did not | Total |
| --- | --- | --- | --- |
| Blue | 30 | 70 | 100 |
| Green | 46 | 54 | 100 |
| Total | 76 | 124 | 200 |

> [!question] Fill the blanks
>
> 1. Expected blue clicks: $100\times76/200 = 38$. The other three expected counts are ____, ____, ____.
> 2. The blue-click term is $(30-38)^2/38 = 1.684$. The other three terms are ____, ____, ____, so $\chi^2=$ ____.
> 3. df = ____. Compared with the 5% cutoff of ____, we ____ independence.
> 4. In words, the size of the difference is ____.

> [!check]- Answer & Why
>
> 1. **62, 38, 62.** Both rows have 100 visitors, so under independence they share the 76 clicks equally.
> 2. Blue no-click: $8^2/62=1.032$. Green click: $1.684$. Green no-click: $1.032$. So $\chi^2\approx\mathbf{5.43}$. All four cells miss by 8, but cells with smaller $E$ contribute more.
> 3. **df = 1**, cutoff **3.84**, so we **reject** independence. Once one cell is chosen, the margins force the other three.
> 4. Green was clicked by 46% and blue by 30%, a gap of **16 percentage points**. The statistic 5.43 does not tell you this.
>
> **Compare the two methods:** the curve gives $p\approx0.020$. Counting all possible shuffles gives $p\approx0.029$. Both are below 0.05, but the curve is only an approximation.

### Boundary Conditions & Failure Modes

#### 1. Small expected counts make the curve unreliable

Take 10 people in two groups of 5, with 5 "yes" answers overall.

|  | Yes | No |
| --- | --- | --- |
| Group A | 4 | 1 |
| Group B | 1 | 4 |

Every expected count is 2.5, and $\chi^2=3.6$. The curve gives $p=0.058$.

Now count the shuffles exactly. There are 252 ways to pick which 5 of the 10 answers go to group A. In 52 of them, A gets 0, 1, 4 or 5 "yes" answers, which is at least as lopsided as observed. So $p=52/252=\mathbf{0.206}$.

The curve is badly wrong here. A common rule of thumb asks for **every expected count to be at least 5**. It is a convention, not a guarantee. Check *expected* counts, not observed ones. If they are small, use the shuffle p-value. Shuffling fixes the calculation, but it cannot add information to a tiny table.

#### 2. Picking the comparison after looking

In the café data, suppose you notice the coffee gap and merge tea with juice into "other". The new 2 × 2 table gives $\chi^2=4.8$, df = 1, $p\approx0.028$. The original table gave $p\approx0.089$.

The data did not change. You chose the grouping *because* it looked extreme, so 0.028 overstates the evidence.

The same trap appears with many tables. Suppose 20 independent tables have no real association, and each has about a 5% chance of giving $p<0.05$. The chance that at least one does is about $1-0.95^{20}\approx 0.64$. Report every table and grouping you tried.

#### 3. Other ways it breaks

| Problem | Why it fails |
| --- | --- |
| One customer is counted on 30 visits | The orders are not independent. Both the curve and a card-by-card shuffle treat them as if they were. |
| You enter percentages instead of counts | $\chi^2$ depends on the amount of data, which percentages erase. |
| The categories have an order (small, medium, large) | $\chi^2$ ignores the order. Reshuffling the columns gives the same value. |
| You want to know *which* cell differs | $\chi^2$ is one score for the whole table. Large terms are clues, not separate tests. |

### Exit Check (Unassisted Problem & Transfer)

Work both problems before opening either answer.

> [!question] Problem 1: full procedure  
> A gym records whether each member renewed.
>
| Plan | Renewed | Left |
| --- | --- | --- |
| Basic | 22 | 28 |
| Plus | 62 | 38 |
| Family | 36 | 14 |
>
> Find the expected counts, $\chi^2$, df and the decision at $\alpha=0.05$. Say whether the curve is reasonable here, how you would shuffle, and what you can and cannot conclude.

> [!check]- Answer & Why  
> **Margins:** rows are 50, 100, 50; columns are 120 renewed and 80 left; $n=200$.
>
> **Expected (renewed, left):** Basic 30, 20. Plus 60, 40. Family 30, 20. Each row gets the overall 60/40 split.
>
> **Terms:** Basic $64/30+64/20=5.33$. Plus $4/60+4/40=0.17$. Family $36/30+36/20=3.00$. So $\chi^2=8.50$.
>
> **df** $=(3-1)(2-1)=2$. Since $8.50>5.99$, reject independence. The curve p-value is $e^{-4.25}\approx0.014$.
>
> **Curve check:** the smallest expected count is 20, so the curve is reasonable.
>
> **Shuffle:** keep the plan labels fixed, shuffle the 200 renewed/left outcomes, recompute $\chi^2$, and find the share at least 8.50 (using the add-one rule).
>
> **Conclusion:** there is evidence that plan and renewal are associated. Renewal rates are 44% (Basic), 62% (Plus) and 72% (Family). The test does not show *why* they differ, or that moving a member to another plan would change anything. It also does not say which pairs of plans differ.

> [!question] Problem 2: transfer  
> Study A: 2,000 of 20,000 users bought with layout 1, and 2,200 of 20,000 with layout 2. $\chi^2=10.64$.  
> Study B: 8 of 40 users bought with layout 3, and 16 of 40 with layout 4. $\chi^2=3.81$.
>
> (a) A colleague says, "A has the larger chi-square, so its layout effect is stronger." Respond.  
> (b) The colleague adds, "B found nothing, so layouts 3 and 4 perform the same." Respond.  
> (c) You then learn that A was one of 15 unrelated layout comparisons, and only this one was reported. What changes?

> [!check]- Answer & Why  
> **(a)** Wrong. A compares 10% with 11%, a gap of 1 point. B compares 20% with 40%, a gap of 20 points. A's observed difference is much smaller. Its chi-square is larger because it has 500 times as many users.
>
> **(b)** Wrong. With df = 1, 3.81 is just under the 3.84 cutoff (curve $p\approx0.051$; exact shuffle $p\approx0.087$). Failing to reject is not evidence of equality. The observed gap is large but uncertain.
>
> **(c)** The reported p-value (about 0.001) no longer tells the whole story, because it was selected from 15 tries. With nothing real anywhere, the chance of at least one $p<0.05$ in 15 independent tries is about $1-0.95^{15}\approx0.54$. A value near 0.001 is harder to get that way than 0.05, so it still counts for something, but the other 14 results must be reported alongside it.

### Retention Anchors

**Decision triggers**

- Two categorical variables and a table of counts: think chi-square.
- Any expected count below about 5: rely on the shuffle.
- "How strong is it?": read percentages and their differences.

**Invariants to check your work**

- Expected counts have the same row and column totals as observed counts.
- The $O-E$ values sum to zero in every row and column.
- $df=(\text{rows}-1)(\text{columns}-1)$.
- Multiply every count by $k$, and $\chi^2$ is multiplied by $k$.

**Error traps**

- Expected means "under independence", not "hoped for".
- A large $\chi^2$ is not a strong association.
- A large p-value does not prove independence.
- A p-value is not the probability that the null hypothesis is true.
- A grouping chosen after looking makes the p-value look better than it is.

**One-line recall:** *margins → expected → $\sum (O-E)^2/E$ → shuffle (curve as shortcut) → percentages for size.*
