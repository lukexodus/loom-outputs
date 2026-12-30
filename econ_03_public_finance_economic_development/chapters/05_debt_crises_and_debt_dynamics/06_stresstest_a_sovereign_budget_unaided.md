## Stress-Test a Sovereign Budget, Unaided

### Advance Organizer

Ireland's government debt was roughly a quarter of GDP in 2007. By 2012 it was well over 100%. Growth collapsed, tax revenue fell, and the government took on large bank losses. A forecast that extended the calm years would have missed all of this.

**Goal.** Given an unfamiliar budget, you will build a small debt table yourself, push it with bad news, and say what would break it.

**Use this procedure when** someone claims that a budget or debt plan is "sustainable", meaning it can carry on without the debt getting out of hand.

**What you already have:**

- **The debt equation:** last year's debt ratio grows with interest, shrinks with GDP growth, and is then changed by the budget.
- **Spirals and surprises:** interest rates can feed on fear, and debts can appear from outside the deficit.
- **Budget politics:** a planned budget is a political promise, and it may not be kept.

**Two new ideas:**

- A **scenario projection** runs the same equation several times with different assumed futures. The **baseline** is the official or most likely future. A **shock** is a specific piece of bad news.
- A **fragility-aware verdict** judges both where debt is heading and how easily that answer could flip.

> [!question] Entry Prediction  
> Meridia's debt is 80% of GDP. The average interest rate on it is 4%, and nominal GDP (measured in today's money, including inflation) grows 5% a year. The government spends 0.5% of GDP more than it collects, before interest.
>
> The forecast shows debt falling, so the finance minister calls it sustainable. **How far below 5% must growth fall for debt to rise instead: about 3 points, 1 point, or less than half a point?**

> [!check]- Answer & Why  
> **Less than half a point.** At about 4.65% growth, debt stops falling. The baseline shows the *direction* under one set of assumptions. It does not show the *margin of safety*. You have to calculate that separately.

### Conceptual Why

The equation, with everything measured as a percentage of GDP, is:

$$
d_t = d_{t-1}\times\frac{1+r_t}{1+g_t} - p_t + j_t
$$

| Symbol | Meaning | Watch out for |
| --- | --- | --- |
| $d_t$ | Debt ratio at the end of year $t$ | $d_{t-1}$ is last year's |
| $r_t$ | **Average** interest rate on all the debt | Not just the rate on new loans |
| $g_t$ | GDP growth rate | Nominal if $r$ is nominal |
| $p_t$ | Primary balance (revenue minus non-interest spending) | Surplus is positive, deficit is negative |
| $j_t$ | Debt jump outside the deficit | Bank rescue, called guarantee, currency loss |

Each step of the procedure answers a different question.

```mermaid
flowchart TD
    A[Collect starting debt, r, g, p and hidden risks] --> B[Run the baseline]
    B --> C[Change one input at a time]
    C --> D[Combine shocks that can arrive together]
    D --> E[Find the breakeven values]
    E --> F[Judge how plausible a breach is]
    F --> G[Verdict: path, breaking point, warning signs]
```

- **Baseline:** where does the plan say debt goes?
- **One shock at a time:** which input matters most?
- **Combined shock:** what if the bad news arrives together? A slump can weaken growth and the budget at once, and worried lenders can then raise rates.
- **Breakeven:** how large an error flips the answer?
- **Plausibility:** is an error that large believable?

A **breakeven value** is the value of one input at which debt stays exactly flat, holding the others fixed. You find it by setting $d_t = d_{t-1}$ and solving for that input.

### Worked Example: Meridia, Three Years

**Step 1: Set up the spreadsheet.** Put the year in column A, then $r$, $g$, $p$, $j$ and debt in columns B to F. Row 2 is the starting year, with `F2` = 80. In `F3` type:

`=F2*(1+B3)/(1+C3)-D3+E3`

Copy it down to row 5. *Why:* each row starts from the row above, so a bad year carries into every later year. Enter rates as percentages (4%), and enter debt, $p$ and $j$ as plain points of GDP (80, -0.5, 0).

**Step 2: Run the baseline.** For year 1:

$$
80\times\frac{1.04}{1.05}-(-0.5)=79.74
$$

*Why:* this reproduces the official claim before you challenge it. If you cannot reproduce it, something is being assumed that you have not been told.

**Step 3: Shock one input at a time.** Make one copy of the table per scenario.

- **Interest:** new borrowing costs 3 points more, and a third of the debt is replaced each year. The *average* rate therefore climbs gradually: 5%, 6%, 7%.
- **Growth:** $g$ is 2% instead of 5%.
- **Budget:** $p$ is -2.5 instead of -0.5.
- **Bank rescue:** $j$ is 10 in year 2.

*Why one at a time:* you can see which input does the damage. *Why phase in the rate:* old loans keep their old rate until they are repaid.

**Step 4: Combine.** Apply the interest, growth and budget shocks together.

| Scenario | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Baseline | 80 | 79.74 | 79.48 | 79.22 |
| Interest | 80 | 80.50 | 81.77 | 83.82 |
| Growth | 80 | 82.07 | 84.18 | 86.33 |
| Budget | 80 | 81.74 | 83.46 | 85.17 |
| Bank rescue | 80 | 79.74 | 89.48 | 89.13 |
| Combined | 80 | 84.85 | 90.68 | 97.63 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 290" role="img" aria-label="Meridia debt paths under six scenarios" style="max-width:100%;height:auto">  
<title>Meridia scenario paths (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="11">  
<text x="10" y="14">Debt, % of GDP (axis starts at 75) (svg_diagram)</text>  
<text x="40" y="254">75</text><text x="40" y="208">80</text><text x="40" y="162">85</text><text x="40" y="116">90</text><text x="40" y="70">95</text>  
<text x="60" y="270">Year 0</text><text x="175" y="270">Year 1</text><text x="295" y="270">Year 2</text><text x="415" y="270">Year 3</text>  
<text x="440" y="45">Combined 97.6</text><text x="440" y="122">Bank rescue 89.1</text><text x="440" y="145">Growth 86.3</text><text x="440" y="160">Budget 85.2</text><text x="440" y="175">Interest 83.8</text><text x="440" y="215">Baseline 79.2</text>  
</g>  
<path d="M60 250H430M60 250V25" stroke="currentColor" stroke-width="1" fill="none" />  
<path d="M60 204H430" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2 4" fill="none" />  
<g fill="none" stroke-width="2.5">  
<polyline points="70,204 190,206 310,209 430,211" stroke="`#2a9d5c`" />  
<polyline points="70,204 190,199 310,188 430,169" stroke="`#3b82c4`" stroke-dasharray="7 3" />  
<polyline points="70,204 190,185 310,166 430,146" stroke="`#d98c1f`" />  
<polyline points="70,204 190,188 310,172 430,156" stroke="`#8b5fbf`" stroke-dasharray="3 3" />  
<polyline points="70,204 190,206 310,117 430,120" stroke="`#888888`" stroke-dasharray="10 3 2 3" />  
<polyline points="70,204 190,159 310,106 430,42" stroke="`#d04545`" />  
</g>  
</svg>

The combined path ends 18.41 points above the baseline. The interest, growth and budget gaps added separately give only 17.66. The shocks **compound**: a weaker budget adds debt, and that extra debt then meets a higher $r$ and a lower $g$.

**Step 5: Find the breakevens** for year 1, one input at a time.

| Input | Baseline | Debt is flat at | Room for error |
| --- | --- | --- | --- |
| Average rate $r$ | 4% | 4.34% | 0.34 points |
| Growth $g$ | 5% | 4.65% | 0.35 points |
| Primary balance $p$ | -0.5 | -0.76 | 0.26 points of GDP |

The budget breakeven is the familiar debt-stabilising balance:

$$
p^*=\frac{r-g}{1+g}\,d=\frac{0.04-0.05}{1.05}\times 80=-0.76
$$

*Why:* a breakeven does not depend on which shock sizes you happened to choose.

**Step 6: Judge plausibility.** Ask what you learned from budget politics. Has this government met past budget targets? Is spending parked off the books? Does an independent watchdog check the growth forecast? Deficit bias and status-quo defaults make a promised $p$ easier to announce than to deliver.

Then check what the ratio table hides. With a third of Meridia's debt falling due yearly, its rollover need (old debt to replace plus the new deficit) is about 30% of GDP. A lending freeze could cause a liquidity crisis even while the baseline ratio is falling.

**Step 7: Write the verdict.** Use these three labels. They are teaching categories, not official thresholds.

| Verdict | Test |
| --- | --- |
| **Robust** | Debt stays manageable under each plausible shock, including combined ones |
| **Fragile** | Baseline is manageable, but a plausible shock causes a sustained rise or a large jump |
| **Unsustainable as planned** | Baseline itself keeps rising with no believable stopping point |

> **Meridia is fragile.** The baseline falls by only about a quarter of a point a year. It reverses if the average rate exceeds 4.34%, growth drops below 4.65%, or the primary deficit exceeds 0.76% of GDP. A combined shock takes debt near 98% in three years. I would watch the rate on new borrowing, actual growth, budget results against plan, and bank health. My call would improve if the government reliably ran a balance well above breakeven and lengthened its loans.

### Faded Example: Sorrel

Sorrel's debt is 60% of GDP, and 40% of it is owed in US dollars. Baseline: $r=7\%$, $g=8\%$, $p=0$.

> [!question] Fill in the blanks
>
| Scenario | Year 1 | Year 2 |
| --- | --- | --- |
| Baseline | 59.44 | 58.89 |
| Growth ($g=4\%$) | 61.73 | 63.51 |
| Interest ($r=9\%$, then $11\%$) | **A** | **B** |
| Currency (dollar costs 30% more in local money, year 1) | **C** | **D** |
| Combined (all three shocks) | **E** | **F** |
>
> **G:** What is the breakeven average rate in year 1 of the baseline?
>
> **H:** Give a verdict, including what breaks the path.

> [!check]- Answer & Why  
> **A = 60.56, B = 62.24.** Each year uses that year's rate and the previous year's debt.
>
> **C = 66.64, D = 66.03.** Dollar debt is $0.4\times60=24$ points. It becomes 30% larger in local money, so $j=7.2$. The ratio falls again in year 2 but stays far above the baseline. Check the *level* as well as the *direction*.
>
> **E = 70.08, F = 74.80.** Year 1 is $60\times1.09/1.04+7.2$. Year 2 is $70.08\times1.11/1.04$.
>
> **G = 8%.** With $p=0$ and $j=0$, debt is flat when $r=g$. The room for error is 1 point.
>
> **H: Fragile.** The baseline declines gently. A currency fall adds a large jump, slow growth produces a rise, and the combination adds about 15 points in two years. Watch the exchange rate, dollar repayments due, dollar earnings and reserves, and borrowing costs. The verdict would improve with more debt in local currency.

### Boundary Conditions and Failure Modes

| The table breaks when... | Why | What to do |
| --- | --- | --- |
| Rates depend on the debt itself | A fixed $r$ misses the self-fulfilling spiral | Link $r$ to last year's debt |
| Inputs move together | The sheet changes only what you type | Build combined scenarios deliberately |
| Debt is hidden or off-budget | The starting figure or $j$ is too small | List guarantees, state firms, banks, pensions |
| Cash runs short | A ratio does not show repayment dates | Check rollover need, currency and creditors |
| Real and nominal figures are mixed | $r$ and $g$ are no longer comparable | Put both on the same basis |

For the first problem, one illustrative formula for `B3` is `=4%+0.05%*MAX(0,F2-80)`. It adds 0.05 percentage points of interest for each point of debt above 80. The 0.05 is an assumption for testing, not an established constant.

Two further limits matter:

- Your scenarios are **not probabilities**. A combined path shows what could happen under stated assumptions, not how likely it is.
- "$r<g$" does not by itself mean safe. A large enough primary deficit still raises debt. Debt may eventually level off, but possibly far above anything lenders would finance.

### Exit Check (Unassisted Problem and Transfer)

> [!question] Exit 1: Dravia  
> Debt is 100% of GDP. The government forecasts $r=2\%$, $g=4\%$ and $p=-2$, and says that because $r<g$, debt is safe.
>
> Using a two-year table, test (a) the baseline, (b) $r$ rising to 3% then 4%, (c) $g=2\%$, and (d) both shocks together. Write the formula you would use, find the baseline breakeven $p$, and give a verdict.

> [!check]- Answer & Why  
> Formula, using the same layout: `=F2*(1+B3)/(1+C3)-D3+E3`
>
| Scenario | Year 1 | Year 2 |
| --- | --- | --- |
| Baseline | 100.08 | 100.15 |
| Interest | 101.04 | 103.04 |
| Growth | 102.00 | 104.00 |
| Combined | 102.98 | 107.00 |
>
> Breakeven: $p^*=(0.02-0.04)/1.04\times100=-1.92$. The planned -2 is slightly weaker, so debt **rises** a little even with $r<g$.
>
> The baseline rise does stop. At $d=104$, $p^*=-2$, so debt levels off there if the assumptions hold forever.
>
> **Verdict: fragile.** Either single shock removes the gap between $g$ and $r$ by year 2 or earlier. Debt then keeps rising while the deficit continues. In the combined case, $r$ ends above $g$ and the rise speeds up. The plan depends on growth staying above the interest rate. Watch that gap and the primary balance.

> [!question] Exit 2: Transfer to a city  
> A city cannot print money. Its debt is 150% of annual revenue, $r=5\%$, revenue grows 3%, and its primary surplus is 4% of revenue. It has also guaranteed a pension fund.
>
> A major employer may leave. In that case revenue shrinks 2%, the surplus falls to 1, and a pension shortfall of 30 points may land on the city. All ratios are measured against revenue. What is your one-year verdict?

> [!check]- Answer & Why
>
| Scenario | Debt after one year |
| --- | --- |
| Baseline | $150\times1.05/1.03-4=148.91$ |
| Employer leaves | $150\times1.05/0.98-1=159.71$ |
| Employer leaves and pension is called | $159.71+30=189.71$ |
>
> **Fragile.** The baseline breakeven surplus is about 2.91, so the planned 4 looks comfortable. That comfort depends on a tax base that one employer can damage.
>
> Revenue replaces GDP as the base because it is what the city can draw on. Residents and firms can also move away. Raising tax rates could then shrink the base further, giving the shrinking tax-base spiral. Detroit, which filed for bankruptcy in 2013, is a well-known case of a city whose base had been shrinking for decades.

### Retention Anchors

**Decision triggers**

- "Debt is forecast to fall" → ask **by how much, and what reverses it?**
- "$r$ is below $g$" → compare $p$ with $p^*$ and test whether the gap can close.
- "The government guarantees it" → add a $j$ scenario.
- "Borrowed in foreign currency" → shock the exchange rate.

**Invariants**

- Each year starts from the previous year's debt.
- $r$ is the average rate, and it must be on the same real or nominal basis as $g$.
- A verdict names the path, the breaking point, its plausibility and the warning signs.

**Error traps**

- **One baseline settles sustainability.** It settles only what follows from one set of assumptions.
- Testing shocks only one at a time.
- Looking at direction and ignoring a jump in level.
- Treating a falling ratio as proof that repayments can be financed this year.
