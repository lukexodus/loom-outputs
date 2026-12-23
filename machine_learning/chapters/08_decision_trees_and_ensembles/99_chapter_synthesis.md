## Chapter 8 Synthesis: Decision Trees and Ensembles

The chapter follows one thread. A **split** builds a **tree**, a single tree can be **unstable or too simple**, and **ensembles** address those weaknesses. **Importance** scores then help you inspect what a fitted model relies on.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Choose a split: largest drop in impurity or SSE"] -->|"repeat on each child"| B["One decision tree"]
    B -->|"class labels"| C["Leaf gives a class or class proportions"]
    B -->|"numeric targets"| D["Leaf gives the mean target"]
    B -->|"deep tree"| E["Flexible but unstable: high variance"]
    B -->|"very shallow tree"| F["Too simple: high bias"]
    E -->|"average many bootstrap trees"| G["Bagging"]
    G -->|"random features at each split"| H["Random forest: less correlated trees"]
    F -->|"add trees one after another"| I["Boosting"]
    I -->|"squared loss"| J["Fit residuals y - F"]
    I -->|"log loss"| K["Fit y - p, add in log-odds"]
    H --> L["Inspect with feature importance"]
    J --> L
    K --> L
    L -->|"surprising dominance"| M["Audit for leakage and split design"]
    N["Validation data"] -.->|"chooses depth and leaf size"| B
    N -.->|"chooses number of rounds"| I
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure to watch for |
| --- | --- | --- | --- |
| **Impurity decrease** vs **SSE decrease** | Targets are classes | Targets are numbers | Taking an unweighted average of child impurities |
| **Single tree** vs **random forest** | You need a short, readable set of rules | You need steadier predictions | Reading one tree's thresholds as facts about the world |
| **Bagging** vs **random forest** | Trying all features at each split still gives varied trees | A few strong features make the trees look alike | Making $m$ so small that each tree becomes weak |
| **Random forest** vs **boosting** | Deep trees vary too much | Shallow trees underfit | Assuming "more trees" behaves the same in both |
| **OOB score** vs **final test score** | Comparing forest settings during development | Reporting performance once, at the end | Trusting OOB on grouped or time-ordered rows |
| **Impurity importance** vs **permutation importance** | You want a quick look at what built the splits | You want to know how much held-out score depends on a column | Treating either one as evidence of cause |

**What goes in a leaf?**

| Model | Leaf value | Scale of the output |
| --- | --- | --- |
| Classification tree | Majority class, or class proportions | Class or probability |
| Regression tree | Mean of $y$ | Same units as $y$ |
| Boosting, $\tfrac12$ squared loss | Mean of current residuals $y-F$ | A correction to $F$ |
| Boosting, log loss | $\sum r / \sum h$ (add $\lambda$ to the bottom if regularizing) | A correction in log-odds |

In the boosting rows, the learning rate (written $\eta$ or $\nu$) shrinks each correction before it is added.

### Interleaved Practice Set

> [!question] Problem 1: One split, two viewpoints  
> Six rows are sorted by a feature $x = 1,2,3,4,5,6$ with labels $y = 0,0,1,0,1,1$.
>
> 1. Find the Gini decrease for the cut $x \le 2.5$.
> 2. Boosting with log loss starts at $F_0 = 0$ and uses this same cut. With $\nu = 0.5$ and $\lambda = 0$, what probability does each side get after one tree?
> 3. Now find the Gini decrease for $x \le 4.5$. What does the comparison warn you about?

> [!check]- Answer & Why  
> **1.** The parent is half ones, so its Gini is $0.5$. The left side $\{0,0\}$ has Gini $0$. The right side $\{1,0,1,1\}$ has Gini $1 - 0.75^2 - 0.25^2 = 0.375$.
>
> $$
> \Delta = 0.5 - \left(\tfrac{2}{6}\cdot 0 + \tfrac{4}{6}\cdot 0.375\right) = 0.25
> $$
>
> **2.** Since $F_0=0$, every row has $p=0.5$, $r = y - 0.5$ and $h = 0.25$.
>
| Side | $\sum r$ | $\sum h$ | Leaf | New $F = 0 + 0.5 \times$ leaf | $p=\sigma(F)$ |
| --- | --- | --- | --- | --- | --- |
| Left | $-1$ | $0.5$ | $-2$ | $-1$ | about $0.27$ |
| Right | $+1$ | $1.0$ | $+1$ | $0.5$ | about $0.62$ |
>
> **3.** The left side $\{0,0,1,0\}$ has Gini $0.375$ and the right side $\{1,1\}$ has Gini $0$, so $\Delta$ is again $0.25$. The two cuts **tie**. Tie-breaking decides the tree's structure, and changing one label could change the winner. This is where tree instability comes from.

> [!question] Problem 2: The very large house  
> A model predicts house price from floor area and other features. The largest training house is 200 m². A client asks about a 400 m² house. Compare what a single regression tree, a random forest and a gradient-boosted model can do. All use constant leaves.

> [!check]- Answer & Why
>
> - **Single tree:** the leaf value is a mean of training prices, so it cannot exceed the highest training price.
> - **Random forest:** it averages such means, so it stays within the training price range too.
> - **Gradient boosting:** it **adds** corrections instead of averaging target means, so its output *can* go outside the training range.
>
> None of the three continues the price-per-area trend. With other features held fixed, every area beyond the largest area threshold gets the same prediction. Being able to leave the target range is not the same as being able to extrapolate.

> [!question] Problem 3: "Just add more trees"  
> **Team A** has a random forest. At a fixed input, take $\sigma^2 = 4$ and $\rho = 0.25$. They want to go from 10 trees to 1000.
>
> **Team B** has a boosted model. After round 80, training loss keeps falling but validation loss rises. They also want more trees.
>
> Advise both teams. For Team A, also consider a smaller $m$ that gives $\rho = 0.10$ and $\sigma^2 = 4.5$.

> [!check]- Answer & Why  
> **Team A.** Use $\rho\sigma^2 + (1-\rho)\sigma^2/B$.
>
| Setting | Variance |
| --- | --- |
| $\rho=0.25$, $B=10$ | $1 + 0.3 = 1.3$ |
| $\rho=0.25$, $B=1000$ | $1 + 0.003 = 1.003$ |
| $\rho=0.10$, $\sigma^2=4.5$, $B=1000$ | $0.45 + 0.004 \approx 0.454$ |
>
> More trees help a little, but the variance cannot drop below the floor $\rho\sigma^2 = 1$. A smaller $m$ lowers that floor here. It may also raise bias, so check prediction error and not variance alone.
>
> **Team B.** Do not add rounds. Keep the number of rounds where validation loss was lowest, around 80. Each new tree depends on the earlier ones and keeps fitting what is left, including noise.

> [!question] Problem 4: The suspiciously good forest  
> A forest predicts hospital readmission. Each patient has several visit rows. OOB accuracy is very high, and `patient_record_number` ranks first in impurity importance. What is going wrong, and what would you do?

> [!check]- Answer & Why  
> Two problems reinforce each other.
>
> - **Too many split opportunities.** A record number has many distinct values, so it offers many thresholds. That can inflate its impurity importance.
> - **Grouped rows.** A tree that did not draw one visit has often drawn another visit from the same patient. The record number lets it recognize that patient, so OOB looks optimistic.
>
> **Fix:** remove the identifier, split **by patient** so that no patient appears on both sides, refit, and measure permutation importance on the held-out patients. Simply switching to permutation importance on the old row split would not remove the leakage.

### Novel Transfer Challenge

> [!question] Predicting oxygen crashes on a fish farm  
> A farm wants to predict, **each evening**, whether a pond will run low on oxygen by morning. It has two years of daily rows from 40 ponds. Only 2% of rows are crashes.
>
> A colleague's model is set up like this:
>
> - Gradient boosting with 2000 rounds, $\nu = 0.3$, depth 8, $\lambda = 0$
> - A random row split, with the number of rounds chosen on the test set
> - Features include water temperature in °C **and** in °F, `pond_id`, and `aerator_run_overnight`
>
> The aerator flag dominates importance. Both temperature columns score near zero in permutation importance.
>
> 1. In the first round, a leaf holds just 2 rows, both crashes. How far does it move their predicted probability? What changes with $\lambda = 1$?
> 2. Should the farm conclude that temperature does not matter?
> 3. List the changes you would make before trusting the model.

> [!check]- Answer & Why  
> **1.** At the start, $p = 0.02$ and $F_0 = \ln(0.02/0.98) \approx -3.89$. Each row has $r = 0.98$ and $h = 0.0196$.
>
|  | Leaf $= \dfrac{\sum r}{\sum h + \lambda}$ | New $F = F_0 + 0.3 \times$ leaf | New $p$ |
| --- | --- | --- | --- |
| $\lambda = 0$ | $1.96 / 0.0392 = 50$ | $\approx 11.11$ | above $0.999$ |
| $\lambda = 1$ | $1.96 / 1.0392 \approx 1.89$ | $\approx -3.33$ | about $0.035$ |
>
> Without regularization, two rows push the model from 2% to near certainty in one step. Rare classes, tiny leaves and near-zero $\sum h$ make a risky mix.
>
> **2.** No. The °C and °F columns carry the same information, so shuffling one lets the other cover for it. Keep one of them, or shuffle both **together**. Even then, the score describes what this model relies on, not what causes crashes.
>
> **3.** Suggested changes:
>
> - **Remove `aerator_run_overnight`.** It is not known in the evening when the prediction is made. It may also be a response to the very problem being predicted.
> - **Split by time:** train on earlier days, validate on later ones and test on the latest. If the model must work on new ponds, also hold out whole ponds.
> - **Question `pond_id`.** It can help for the same 40 ponds, but it cannot describe a new one.
> - **Choose rounds on validation data**, and use the test set only once.
> - **Restrain the trees:** try a smaller depth and $\nu$, and a larger `min_leaf` and $\lambda$.
> - **Do not judge by accuracy alone.** Always predicting "no crash" would be about 98% accurate while catching nothing. Check log loss and how many real crashes are caught.
