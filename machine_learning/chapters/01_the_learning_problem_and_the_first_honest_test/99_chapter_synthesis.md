## Chapter 1 Synthesis: The Learning Problem and the First Honest Test

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Define row unit, prediction moment and target"] --> D["Table: features X and target y"]
    V["Availability check: known by prediction time?"] --> D
    D --> SP["Split the way the future will arrive"]
    SP --> TR["Training rows"]
    SP --> TE["Test rows: held out"]
    L["Loss: price of one miss"] --> B["Baseline: best constant, no features"]
    TR --> B
    TR --> S["Scaling numbers"]
    TR --> K["k-NN: stores rows, reads features"]
    S --> K
    C["Choose k and loss without test rows"] --> K
    L --> E["Average loss on test rows"]
    TE --> E
    B --> E
    K --> E
    E --> R["Noisy estimate of expected risk, reported with uncertainty"]
    K --> TRE["Training error"]
    TRE -. "can mislead about" .-> R
    D -. "shows association, not cause" .-> CA["Effect of an intervention needs separate evidence"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Feature / **B:** Target | The value is known at prediction time and used as input | The value is what you want to predict | The answer, or a consequence of it, leaks into $X$ |
| **A:** Supervised / **B:** Unsupervised | Rows have a target to predict | You look for structure with no target | Treating discovered groups as if they were verified answers |
| **A:** Prediction / **B:** Causal claim | You ask what value a new row is likely to have | You ask what changes if you intervene | Acting on a column that only shares a cause with the outcome |
| **A:** Squared loss, mean / **B:** Absolute loss, median | Large misses should count disproportionately | Cost grows in proportion to miss size | Far values move your answer more, or less, than the real cost justifies |
| **A:** Loss / **B:** Empirical risk | You price one miss | You average the price over recorded rows | Judging a model by one memorable miss |
| **A:** Baseline / **B:** k-NN | You need the bar to clear, with no features | Similar inputs should have similar answers | Praising a model that does no better than a constant |
| **A:** Small $k$ / **B:** Large $k$ | The pattern is local and the data supports fine detail | Targets are noisy and need more averaging | Overfitting with too small a $k$, underfitting with too large a $k$ |
| **A:** Training error / **B:** Test error | You inspect fit on rows that built the model | You estimate performance on new rows | Calling memorisation generalisation |
| **A:** Unavailable feature / **B:** Near-copies across the split | A column holds information from too late | Closely related rows sit in both train and test | Both inflate scores, but the first needs a column removed and the second a different split |

### Interleaved Practice Set

> [!question] Problem 1: Two winners  
> Two models and the no-feature baselines are scored on the same 5 test rows. Model A's absolute misses are 2, 2, 2, 2, 12. Model B misses by 5 on every row.
>
> The training-median baseline has a test mean absolute error of 4.5. The training-mean baseline has a test mean squared error of 30.
>
> Which model is better? Does your answer justify shipping it?

> [!check]- Answer & Why
>
| Predictor | Mean absolute error | Mean squared error |
| --- | --- | --- |
| Model A | $20/5 = 4$ | $160/5 = 32$ |
| Model B | $5$ | $25$ |
| Matching baseline | $4.5$ | $30$ |
>
> - **Absolute loss:** A wins and clears the baseline. B does not.
> - **Squared loss:** B wins and clears the baseline. A does not, because its single miss of 12 contributes 144.
>
> The loss should follow from what a miss costs, and you should fix it **before** seeing test scores.
>
> Neither result is strong evidence. There are only 5 rows, and the standard error of A's mean absolute error is about 2, far larger than its 0.5 lead over the baseline. If you also use these rows to pick the winner, the winner's score is optimistic.

> [!question] Problem 2: The neighbours change  
> You predict monthly rent (in thousands) **before a listing is published**. The columns are floor area (m²), distance to the train (km) and number of inquiries in the first week.
>
| Row | Area | Distance | Rent |
| --- | --- | --- | --- |
| A | 41 | 4.0 | 14 |
| B | 48 | 1.2 | 22 |
| C | 35 | 1.5 | 18 |
>
> The query is area 40, distance 1.0. The training standard deviations are 10 for area and 1.0 for distance.
>
> 1. Which columns may be features?
> 2. Predict with $k=2$, without and then with scaling (divide each difference by its standard deviation).
> 3. A teammate wants to compute the standard deviations from training and test rows together. Should you allow it?

> [!check]- Answer & Why  
> **1.** Area and distance may be features. First-week inquiries do not exist before publication, so they fail the availability check.
>
> **2.**
>
| Row | Unscaled distance | Scaled distance |
| --- | --- | --- |
| A | 3.16 | 3.00 |
| B | 8.00 | 0.82 |
| C | 5.02 | 0.71 |
>
> - Unscaled: neighbours A and C, so the prediction is $(14+18)/2 = 16$.
> - Scaled: neighbours C and B, so the prediction is $(18+22)/2 = 20$.
>
> Without scaling, a 3 km difference counts for less than an 8 m² difference only because of the units. Scaling changes that weighting. It does not by itself prove the new weighting is the best one.
>
> **3.** No. Test rows would then influence how the predictor is built. Compute the scaling from training rows and reuse it on every query.

> [!question] Problem 3: The score that collapsed  
> A team predicts days until a machine needs service. Each machine contributes many nearly identical rows. The model will be used on **newly installed machines**. All errors are mean squared error.
>
| Predictor | Training | Test: random rows | Test: whole machines held out |
| --- | --- | --- | --- |
| Training mean | 31 | 32 | 32 |
| $k=1$ | 0 | 3 | 28 |
| $k=5$ | 8 | 9 | 17 |
| $k=50$ | 26 | 25 | 27 |
>
> Explain the collapse of $k=1$. Diagnose $k=1$ and $k=50$. Can you report 17 as the expected error of $k=5$?

> [!check]- Answer & Why
>
> - **Collapse:** [Inference] With a random row split, a test row usually has a near-copy from the same machine in training. $k=1$ looks it up. New machines offer no such copy, so the machine-level split matches deployment.
> - **$k=1$:** overfitting. Its training error is 0 but its error on new machines is 28.
> - **$k=50$:** [Inference] underfitting. Its training and test errors are both high and not far below the baseline.
> - **Reporting 17:** not as an unbiased estimate, if you chose $k=5$ by looking at that column. Choose $k$ using machines held out from the **training** portion, then score once on untouched test machines.

> [!question] Problem 4: Budgets and wishlists  
> A shop wants to predict each customer's spending next month. Its raw table has one row per order. Five representative customers later spend 0, 0, 0, 10 and 90.
>
> 1. What should one modelling row be?
> 2. Using only these five values, what constant should you use to budget total revenue from 2,000 similar customers? What constant minimises average absolute miss?
> 3. Customers with wishlists spend more. Should the shop create wishlists for everyone to raise revenue?
> 4. The shop also wants to discover "shopping styles" with no predefined labels. What kind of task is this?

> [!check]- Answer & Why  
> **1.** One customer for one target month, with features known before that month starts. Customers with no orders must still appear, with target 0. An order table alone can silently drop them.
>
> **2.** For the total, use the mean, $100/5 = 20$, giving $2000 \times 20 = 40{,}000$. For average absolute miss, use the median, $0$. A median of 0 does not mean expected revenue is 0.
>
> **3.** Not on this evidence. Interest in the shop may lead customers both to make wishlists and to spend more. Testing the intervention, for example by randomly prompting some customers and not others, addresses the causal question.
>
> **4.** Unsupervised learning, because there is no target.

### Novel Transfer Challenge

> [!question] The fruit label  
> An exporter prints "good for $N$ more days" on each mango **at packing time**. The data covers 600 fruit from 30 orchard batches, with these columns: batch ID, weight at packing, firmness at packing, colour score on day 3, planned storage temperature and actual days until overripe.
>
> Promising too many days costs **3 units per day** of error. Promising too few costs **1 unit per day**.
>
> 1. Define the row, target and usable measurements. How would you split the data for use on future batches?
> 2. Five training fruit lasted 2, 4, 5, 6 and 13 days. Among the constants 4, 5 (the median) and 6 (the mean), which has the lowest average cost?
> 3. A query's five nearest training fruit lasted 5, 6, 8, 9 and 12 days. What should k-NN print?
> 4. What must you compare and report before trusting the labels?

> [!check]- Answer & Why  
> **1. Setup**
>
> - One row is one mango at packing, and the target is its days until overripe.
> - Weight, firmness and planned temperature are usable. The day-3 colour score arrives too late.
> - Hold out **whole batches**, preferably later harvests, so that the test resembles future use. Batch ID helps make the split. A new batch's ID has no history to learn from.
>
> **2. Best constant**
>
| Label | Costs for fruit lasting 2, 4, 5, 6, 13 | Average |
| --- | --- | --- |
| 4 | 6, 0, 1, 2, 9 | **3.6** |
| 5 | 9, 3, 0, 1, 8 | 4.2 |
| 6 | 12, 6, 3, 0, 7 | 5.6 |
>
> Print 4. Neither the mean nor the median is best, because the two directions of error have different prices. Being too optimistic costs more, so the best label moves lower.
>
> **3. Local prediction**
>
> Apply the same loss to the neighbours. Print **6**, not their mean of 8. The average costs for labels 5, 6 and 8 are 3.0, 2.8 and 4.0.
>
> k-NN first chooses which rows are relevant. The loss then determines how to summarise their targets. Before finding neighbours, scale the features using training rows only.
>
> **4. Honest report**
>
> - Compare k-NN with the best constant under this **same 3-to-1 loss**, on the same held-out batches.
> - Choose $k$ without the test batches, then score once.
> - Report average cost with its uncertainty. [Inference] Fruit within a batch are likely to behave alike, so 20 fruit from one batch carry less information than 20 from different batches. A standard error that treats every fruit as independent would probably be too small.
> - A link between storage temperature and shelf life in this data does not by itself establish what changing the temperature would do.
