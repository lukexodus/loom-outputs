## Chapter 7 Synthesis: Linear Regression from Scratch: The Fit

### Cross-Unit Mental Model Map

[Inference] The links between units below are a synthesis of the chapter's anchors.

```mermaid
flowchart TD
    A["Scatterplot: direction, form, strength, unusual points"] --> B{"Roughly straight?"}
    B -->|"No"| N["A straight-line summary can mislead"]
    B -->|"Yes"| C["Correlation r: tightness, no units"]
    B -->|"Yes"| D["Residual = observed - predicted, vertical"]
    D --> E["Score a line with SSE"]
    E --> F["Grid search: try, score, keep smallest"]
    E --> G["Projection: residual orthogonal to 1 and x"]
    F -. "approximates" .-> G
    G --> H["Slope b and intercept a"]
    G --> I["R² = 1 - SSE/SST"]
    C -->|"one predictor: R² = r²"| I
    C --> J["Predicted z_y = r times z_x"]
    J --> K["Extreme groups move toward the mean on average"]
    G -->|"add columns"| L["Adjusted slopes: others held fixed"]
    M["Confounder"] -->|"can create or distort"| H
    H --> Q{"Causal reading?"}
    L -->|"adjusts only for what is included and well shaped"| Q
    R["Random assignment"] -->|"supports"| Q
    K -->|"before/after change needs a comparison"| R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Covariance **B:** Correlation | You need the sign, or an ingredient for a calculation | You want to judge tightness across different units | Calling a covariance "large" when the units made it large |
| **A:** Correlation $r$ **B:** Slope $b$ | Asking how closely points follow a straight line | Asking how much predicted $y$ differs per unit of $x$ | Reading a steep line as a strong association |
| **A:** $r$ **B:** $R^2$ | You need direction and tightness | You need the share of variance accounted for | Losing the sign: $R^2$ cannot tell you up from down |
| **A:** SSE **B:** SAE | You want the least-squares line, where big misses count heavily | You want to check how much big misses are steering the fit | Deleting a point just because the two fits disagree |
| **A:** Grid search **B:** Projection | You want to see "best" being found, or to try another score | You want the exact least-squares line | Accepting a winner on the grid's edge |
| **A:** Residuals sum to 0 **B:** Residuals orthogonal to $x$ | Checking the level | Checking the tilt | Passing the first check and assuming the slope is right |
| **A:** One-predictor slope **B:** Adjusted slope | Describing the overall pattern between $x$ and $y$ | Comparing cases with the other predictors held fixed | Assuming the two must share a sign |
| **A:** Confounding **B:** Regression to the mean | A third variable affects both $x$ and $y$ | A group was chosen for being extreme, then measured again | Crediting an action for a change either one could explain |

### Interleaved Practice Set

[Unverified] All scenarios and data below are invented for practice.

> [!question] Problem 1: Two students, two lines  
> Data: $x = 1, 2, 3, 4, 5$ and $y = 2, 4, 5, 4, 5$.
>
> Ana proposes $\hat y = 4$. Ben proposes $\hat y = 2.2 + 0.6x$. Ana says, "My residuals sum to zero, so my line fits well."
>
> 1. Test Ana's claim.
> 2. Compare the two SSE values and explain the gap.
> 3. Find $R^2$ for Ben's line.

> [!check]- Answer & Why  
> **1.** Ana's residuals are $-2, 0, 1, 0, 1$. They do sum to 0, but that checks only the level. Multiply each residual by its $x$ and add: $-2 + 0 + 3 + 0 + 5 = 6$, not 0. The tilt is wrong.
>
> **2.** Ben's residuals are $-0.8, 0.6, 1.0, -0.6, -0.2$. Both checks give 0, so his is the least-squares line.
>
> - Ben's SSE is $2.4$.
> - Ana's SSE is $6$.
> - The differences between their predictions are $d = -1.2, -0.6, 0, 0.6, 1.2$, so $d \cdot d = 3.6$.
> - $2.4 + 3.6 = 6$. Any other line pays Ben's SSE **plus** $d \cdot d$.
>
> **3.** SST $= 6$, so $R^2 = 1 - 2.4/6 = 0.6$. The line accounts for 60% of the variance in $y$ in these data.
>
> [Verified] Arithmetic checked by hand.

> [!question] Problem 2: The search that hit a wall  
> Data: $(1,1), (2,2), (3,3), (4,4), (10,0)$.
>
> Cara searches slopes from $0$ to $2$ and gets the winner $\hat y = 2 + 0x$. She concludes, "There is no relationship."
>
> 1. What should make her suspicious?
> 2. The least-squares line is $\hat y = 2.8 - 0.2x$. Which point has the largest residual?
> 3. What happens to $r$ if $(10,0)$ is left out?

> [!check]- Answer & Why  
> **1.** The winning slope sits on the **edge** of her grid. She should widen it to include negative slopes. "Best" meant best only among the lines she tried.
>
> **2.** The residuals are $-1.6, -0.4, 0.8, 2.0, -0.8$. The largest in size belongs to $(4,4)$, **not** to the unusual point $(10,0)$. The far-off point pulls the line toward itself and so shrinks its own residual.
>
> **3.** With all five points, $r \approx -0.45$. Without $(10,0)$, $r = 1$. One point reverses the direction.
>
> This does not permit deleting it. Check whether it is a recording error or a real case, and report how much the result depends on it.
>
> [Verified] Arithmetic checked by hand.

> [!question] Problem 3: The tutoring success story  
> Two tests each have mean 70 and SD 10, with $r = 0.6$ between them when nothing is done. The lowest scorers on test 1 average 55. After tutoring, they average 63 on test 2.
>
> The school reports an 8-point gain with $p < 0.001$ and says tutoring caused it. Evaluate the claim.

> [!check]- Answer & Why
>
> - The group's test 1 average is $z_x = (55 - 70)/10 = -1.5$.
> - With no tutoring, the predicted average is $\hat z_y = 0.6 \times (-1.5) = -0.9$, which is a score of **61**.
> - So about 6 of the 8 points are expected from regression to the mean alone.
> - The remaining 2 points *might* reflect tutoring, but could also be chance or something else that changed.
>
> The small p-value speaks against "the average did not change." It does not say **why** it changed. A randomly assigned untreated group of equally low scorers would answer that.
>
> Note that $R^2 = 0.36$ here, so test 1 accounts for only 36% of the variance in test 2.
>
> [Inference] This assumes a straight-line relationship, and that the means and SDs would have stayed the same without tutoring.

> [!question] Problem 4: Does studying cause errors?
>
| Student | Hours studied $x$ | Hard course $z$ | Errors $y$ |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 9 |
| 2 | 3 | 0 | 7 |
| 3 | 5 | 1 | 13 |
| 4 | 7 | 1 | 11 |
>
> The one-predictor line is $\hat y = 7.6 + 0.6x$. The two-predictor fit is $\hat y = 10 - x + 8z$.
>
> 1. Why did the slope change sign?
> 2. If $x$ is recorded in minutes, what changes?
> 3. The two-predictor fit has $R^2 = 1$. Does it prove studying reduces errors?

> [!check]- Answer & Why  
> **1.** Hard-course students both study more and make more errors. The one-predictor slope mixes the two courses together. **Within** each course, 2 more hours goes with 2 fewer errors, so the adjusted slope is $-1$.
>
> **2.** The slope on time becomes $-1/60$ errors per minute. The predictions, the residuals and $R^2$ stay the same.
>
> **3.** No. $R^2 = 1$ says the line matches these four rows exactly. It says nothing about unmeasured variables, such as prior knowledge. It is also not the probability that the model is right.
>
> [Verified] Both fits and the within-course comparison checked by hand.

### Novel Transfer Challenge

> [!question] The pipe liner dispute  
> A water utility records leaks on 40 pipe segments. In 2025 the mean is 10 and the SD is 4. The **8 worst** segments, averaging 18 leaks, get a new liner.
>
> In 2026 the lined segments average 11 leaks and the other 32 average 9. In untreated years, the year-to-year correlation is $r = 0.5$. Assume an untreated 2026 would have had the same mean and SD as 2025.
>
> - **Manager:** "Leaks fell from 18 to 11. The liner prevented 7 leaks per segment."
> - **Auditor:** "I regressed 2026 leaks on a column that is 1 if lined and 0 if not. The slope is positive, so the liner causes leaks."
>
> 1. What intercept and slope did the auditor get?
> 2. Evaluate both claims.
> 3. Design a better trial with the same 8 liners.

> [!check]- Answer & Why  
> **1.** With a 0/1 predictor, the least-squares line passes through both group averages. The intercept is $9$ (unlined) and the slope is $11 - 9 = +2$.
>
> **2. Manager:** The lined group was picked for being extreme. Its $z$-score was $(18 - 10)/4 = 2$. With no liner, the prediction is $0.5 \times 2 = 1$, or **14 leaks**. So 4 of the 7-leak drop is expected anyway. About 3 remain as a *possible* liner effect.
>
> **Auditor:** The groups were unequal before any liner went in. The unlined group averaged 8 leaks in 2025, so its 2026 prediction is **9**. With no treatment, you would expect a gap of $14 - 9 = 5$. The observed gap is only 2. Earlier condition confounds the comparison, and the positive slope does not show harm.
>
> **3.** Take the 16 worst segments and **randomly** choose 8 to line. Compare the 2026 averages of the two halves. Both were selected the same way, so both should regress toward the mean similarly, and random assignment breaks the link between prior condition and treatment. With only 8 per group, chance differences can still be sizable, so report the uncertainty too.
>
> [Verified] Arithmetic checked by hand. [Inference] The 3-leak difference is an estimate under the stated assumptions, not proof of an effect.
