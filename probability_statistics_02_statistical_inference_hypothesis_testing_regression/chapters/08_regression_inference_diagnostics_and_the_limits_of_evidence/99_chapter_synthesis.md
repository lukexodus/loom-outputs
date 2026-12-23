## Chapter 8 Synthesis: Regression Inference, Diagnostics and the Limits of Evidence

### Cross-Unit Mental Model Map

Read from top to bottom. How the data were collected limits everything that follows.

```mermaid
flowchart TD
    A["Question and plan"] --> B["How the data arise: sampling, assignment, grouping"]
    B --> C["Choose predictors and model shape"]
    C --> D["Fit the line: b0 and b1"]
    D --> E["Check residuals and influential points"]

    E -->|"bend: revise shape and count it as a data-based choice"| C
    E -->|"conditions believable"| F["Table formulas: s, SE, t, p, interval"]
    E -->|"funnel or groups"| G["Resampling that matches the data"]

    W["Slope wobble: noise, spread of x, sample size"] --> F
    W --> G

    F --> H["Mean-response and prediction intervals"]
    F --> I["Claim: description, association or causation"]
    G --> I
    H --> I

    C -->|"searched the same rows"| J["p-values too small, winner usually inflated"]
    J -->|"remedy"| K["Untouched or fresh rows"]
    K --> I

    B -->|"sets the highest claim and its reach"| I
```

### Side-by-Side Discrimination Table

| A vs B | Use A when you ask | Use B when you ask | Failure if you swap them |
| --- | --- | --- | --- |
| Residual standard error $s$ vs SE of slope | How far do points typically fall from the line? | How much would the slope change between samples? | Thinking a precise slope means small scatter |
| Mean-response vs prediction interval | Where is the average at $x_0$? | Where will one new case land at $x_0$? | Promising far too narrow a range for one case |
| Pairs vs residual bootstrap | Are rows independent, with spread possibly unequal? | Is the line right and the noise equally spread? | The residual version erases a funnel |
| Bootstrap vs shuffle-y | How uncertain is the slope? | Could a slope this large arise with no association? | Reading a distribution centered at 0 as an interval for the slope |
| Leverage vs influence | Is this $x$ unusual? | Does the fit change much without this point? | Deleting a harmless far point, or missing a harmful one |
| Small p-value vs large slope | Is the data hard to reconcile with zero slope? | How much does $y$ differ per unit of $x$? | Calling a tiny effect important |
| Training $R^2$ vs holdout error | How closely does the model fit these rows? | How well does it predict untouched rows? | Rewarding overfitting |
| Random sampling vs random assignment | Can this speak for a population? | Can this support cause and effect? | Claiming reach or causation the design never earned |

### Interleaved Practice Set

Decide which idea each part needs before you calculate.

> [!question] 1. Tomorrow's iced drinks  
> A café records the daily high temperature $x$ (°C) and iced drinks sold $y$ on 27 consecutive days. The fit is $\hat y = -40 + 6.0x$, with $s = 12$, $\text{SE}(b_1) = 1.5$, $\bar x = 30$ and $t^* = 2.060$.
>
> 1. Find the t statistic and the 95% interval for the slope.
> 2. Tomorrow will be 30°C. The owner wants a range for tomorrow's sales. Compute it.
> 3. Name two reasons for caution.

> [!check]- Answer & Why  
> **1.** $t = 6.0/1.5 = 4.0$. The interval is $6.0 \pm 2.060(1.5)$, or about **2.9 to 9.1** drinks per °C.
>
> **2.** Tomorrow is one new day, so use a **prediction interval**. The forecast is $\hat y = 140$. Since $x_0 = \bar x$:
>
> $$
> 140 \pm 2.060 \times 12\sqrt{1 + 1/27} \approx 140 \pm 25.2
> $$
>
> The range is about **115 to 165** drinks. For comparison, the interval for the *average* 30°C day is about 135 to 145.
>
> **3.** Consecutive days may not be independent (paydays, holidays or a week-long heat wave). The prediction interval also relies on roughly normal, equal-spread noise, so check the residuals, including a plot against date.
>
> **Why:** a clearly nonzero slope can still leave a wide range for one day.

> [!question] 2. The study app  
> A school logs app minutes and score gains for 250 students in 10 classrooms. Students chose how long to use the app. The residual plot shows a funnel, and students in the same classroom tend to miss the line in the same direction. The regression table reports $p = 0.0001$.
>
> What is wrong with trusting that p-value? What would you do, and what may you claim?

> [!check]- Answer & Why  
> **Two conditions look broken.** The funnel shows unequal spread, and the shared classroom misses show that rows are not independent. The usual SE and p-value may be badly off, often too optimistic when rows are grouped.
>
> **What to do:** run a pairs bootstrap on **whole classrooms**. Draw 10 classrooms with replacement, keep all their students, refit and repeat. With only 10 groups, treat the result as rough.
>
> **What not to do:** a residual bootstrap would break the classroom grouping and erase the link between spread and $x$.
>
> **Claim:** at most an **association**. Students who chose more minutes may also differ in motivation. More students would not remove that problem.

> [!question] 3. The winning predictor  
> An analyst tries 40 predictors of customer spending on 100 rows. None was planned in advance. The best one has $p = 0.01$, and the report presents it alone.
>
> 1. If none of the 40 were truly related, how many would you expect to reach $p < 0.05$?
> 2. Does the winner pass a Bonferroni correction?
> 3. The analyst now splits the same 100 rows and "validates" the winner on 30 of them. Is that enough?

> [!check]- Answer & Why  
> **1.** $40 \times 0.05 = $ **2** false positives on average.
>
> **2.** The threshold is $0.05/40 = 0.00125$. Since $0.01$ is larger, it **does not pass**.
>
> **3.** **No.** Those 30 rows already helped choose the winner, so they are not held out. Test this one predictor on **new rows**. Alternatively, start over by splitting before any search, but on data already explored this cannot fully undo what the analyst has seen.
>
> **Why:** luck gets 40 chances to produce a winner. Failing the correction does not prove there is no effect. It means the evidence is not yet strong enough.

> [!question] 4. Two fertilizer plans  
> You can randomly assign 20 pots to fertilizer doses. Plan A uses 10 pots at dose 4 and 10 at dose 6. Plan B uses 10 at dose 2 and 10 at dose 8. Assume a straight line and the same noise.
>
> Which plan gives the steadier slope, and by how much? What does that plan fail to check?

> [!check]- Answer & Why  
> Both have $\bar x = 5$. Plan A has $S_{xx} = 20(1^2) = 20$. Plan B has $S_{xx} = 20(3^2) = 180$.
>
> Because $\text{SE} \propto 1/\sqrt{S_{xx}}$, **Plan B's SE is one third of Plan A's**. Plan A would need 9 times as many pots, or 180, to match it at the same noise level.
>
> **The catch:** with only two doses, neither plan can reveal a bend between or beyond them. Adding pots at a middle dose gives up a little slope precision in return for a check on the straight-line assumption.

### Novel Transfer Challenge

> [!question] The fish-farm supplement  
> A farm randomly assigns supplement doses to **8 tanks**, with 30 fish in each. The dose goes into the tank water, so all fish in a tank share it.
>
> An analyst fits weight gain on dose using all 240 fish. They try 6 outcomes and report only weight gain, with $p = 0.03$. You also learn that a heater failed in one highest-dose tank.
>
> When you refit using the 8 tank averages, you get $b_1 = 4.0$ grams per dose unit, $\text{SE} = 2.0$ and $t^* = 2.447$ (6 degrees of freedom).
>
> Defend a verdict: What is the unit of analysis? What does the evidence show? How will you handle the heater tank? What would change your answer?

> [!check]- Answer & Why  
> **Unit of analysis:** the **tank**, because dose was assigned to tanks. The 240 fish are not 240 independent tests of the dose.
>
> **Estimate:** $t = 4.0/2.0 = 2.0$. The interval is $4.0 \pm 2.447(2.0)$, or about **−0.9 to 8.9** grams per dose unit. The two-sided p-value is about 0.09. The data are compatible with no effect and also with a sizable benefit.
>
> **Six outcomes:** a Bonferroni threshold is $0.05/6 \approx 0.0083$. Even the reported $0.03$ would fail it, and all six outcomes should be disclosed.
>
> **Heater tank:** its dose is at the edge of the $x$ range, so it has relatively high leverage. Verify the failure, then show the fit with and without that tank. Do not delete it silently or keep whichever result looks better. A documented equipment failure can justify exclusion, ideally under a rule written in advance.
>
> **Verdict:** random assignment makes a causal question answerable, but this study has **not clearly shown** an effect. The heater failure also weakens the clean comparison. Any conclusion applies most directly to fish and conditions like these.
>
> **What would change the answer:** a new experiment with more tanks, one outcome chosen in advance, doses including middle values, heater monitoring and a tank-level analysis. An interval well above zero there would strengthen the causal claim.
>
> **Why:** design sets the unit, diagnostics question the fragile point, inference sizes the uncertainty and the search history limits what the p-value means.
