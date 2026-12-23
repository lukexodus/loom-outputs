## Chapter 4 Synthesis: Generalization: Bias, Variance and Regularization

The chapter in one thread: a model has to work on **new** data. Error on new data has identifiable sources, regularization trades one source for another, and validation tells you how far to take that trade.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GOAL["Goal: low error on new data"] --> DEC["Expected squared error = noise + bias² + variance"]

    FLEX["More model flexibility"] -->|"typically lowers"| BIAS["Bias"]
    FLEX -->|"typically raises"| VAR["Variance"]
    DATA["More training rows"] -->|"usually lowers"| VAR
    BIAS --> DEC
    VAR --> DEC

    LAM["Larger λ"] -->|"limits"| FLEX
    LAM --> L2["Ridge (L2): shrinks weights smoothly"]
    LAM --> L1["Lasso (L1): kink at zero"]
    L1 --> ST["Soft-threshold: some weights exactly zero"]
    ST --> CD["Coordinate descent and regularization path"]

    SCALE["Standardize using training rows only"] --> L2
    SCALE --> L1

    CV["Validation or cross-validation"] -->|"chooses"| LAM
    CV -->|"chooses degree or k"| FLEX
    LC["Learning curve"] -->|"diagnoses"| BIAS
    LC -->|"diagnoses"| VAR

    CV --> REFIT["Refit on all development data"]
    REFIT --> TEST["Test set: score once, after all choices"]
    TEST -->|"estimates"| GOAL
```

### Side-by-Side Discrimination Table

| Confusable pair | Reach for A when | Reach for B when | Failure mode if confused |
| --- | --- | --- | --- |
| **A:** High bias / **B:** High variance | Training and validation error are close and both too high | Training error is much lower than validation error | You add data to a too-rigid model, or simplify a model that is already too simple |
| **A:** Validation or CV / **B:** Test set | You are still choosing something | All choices are final | The reported score is optimistic |
| **A:** Single validation split / **B:** k-fold CV | Data is plentiful or fitting is expensive | Data is small and one split would be noisy | A lucky split picks your setting |
| **A:** Learning curve / **B:** CV score against flexibility | You ask "would more rows help?" | You ask "which degree, k or λ?" | You read the wrong horizontal axis and draw the wrong conclusion |
| **A:** Ridge / **B:** Lasso | Many inputs may each contribute a little, or inputs are strongly correlated | You want a model that uses fewer inputs | You expect exact zeros from ridge, or a stable choice among near-duplicates from lasso |
| **A:** One-pass soft-thresholding / **B:** Coordinate descent | \(\frac1n X^\top X = I\) | Features are correlated | You treat a first pass as the lasso solution |
| **A:** Good prediction / **B:** Reliable feature selection | You care about error on new rows | You care whether the same features keep being picked | You report one selected set as "the true features" |

### Interleaved Practice Set

> [!question] 1. Two models and a squeeze  
> At one input, the truth is \(f(x)=10\) and the noise variance is \(\sigma^2=4\). Assume four equally likely training sets, giving these predictions:
>
> - Model A: 7, 7, 8, 6
> - Model B: 6, 14, 12, 8
>
> (a) Which model has the lower expected squared error at this input?  
> (b) Multiply every prediction of B by \(c=0.9\). What happens to the error, and which idea from this chapter is this?

> [!check]- Answer & Why  
> **(a)**
>
| Model | Average | Bias² | Variance | Noise + bias² + variance |
| --- | --- | --- | --- | --- |
| A | 7 | 9 | 0.5 | **13.5** |
| B | 10 | 0 | 10 | **14** |
>
> A wins slightly, even though it is biased and B is not.
>
> **(b)** The average becomes 9, so bias² = 1. The variance becomes \(0.9^2\times10=8.1\). The error is \(4+1+8.1=13.1\), which beats both A and B.
>
> This is **shrinkage**, the idea behind ridge: accept a little bias to remove more variance. Shrinking too far would reverse the gain. In real problems you don't know \(f(x)\), so you choose the amount of shrinkage by validation.

> [!question] 2. The suspiciously good score  
> You have 60 rows and 500 features. You pick the 20 features most correlated with \(y\) using all 60 rows. You then run 5-fold CV to choose a ridge \(\lambda\), and report the best CV score as the expected performance.
>
> Find the problems and repair the procedure.

> [!check]- Answer & Why  
> **Problem 1: leakage.** Feature selection used the labels of rows that later served as validation rows. With 500 features and only 60 rows, some will look predictive by chance.
>
> **Problem 2: the winning score is optimistic.** You picked it *because* it was the best.
>
> **Repair:**
>
> 1. Set aside a test set first.
> 2. Inside each CV round, standardize and select the 20 features using the training folds only, then fit ridge.
> 3. Choose \(\lambda\) by the average validation score, using the same folds for every candidate.
> 4. Repeat selection, scaling and fitting on all development data.
> 5. Score the test set once.
>
> Ridge does not undo leakage. Regularization controls how the model is fitted, while leakage corrupts how it is judged.

> [!question] 3. Same inputs, two penalties  
> Features are standardized with \(\frac1nX^\top X=I\), \(y\) is centred, and the least-squares weights are \(z=(3.0,,-0.4)\). Use \(\lambda=0.5\) in each objective:
>
> - Lasso: \(\frac{1}{2n}\text{RSS}+\lambda\lVert w\rVert_1\)
> - Ridge: \(\frac{1}{2n}\text{RSS}+\frac{\lambda}{2}\lVert w\rVert^2\)
>
> Find both solutions. Does a zero weight show that the second feature is irrelevant?

> [!check]- Answer & Why  
> **Lasso:** \(w_j=S(z_j,0.5)\), giving \(w=(2.5,,0)\).
>
> **Ridge:** for this scaling, \(w_j=z_j/(1+\lambda)\), giving \(w=(2.0,,-0.267)\).
>
> Lasso subtracts a fixed amount and cuts off at zero. Ridge divides by a common factor, so a nonzero weight stays nonzero.
>
> The zero does **not** prove irrelevance. It says that at this \(\lambda\), on this sample and scaling, the feature's contribution was too small to pay the penalty.
>
> The same number \(\lambda=0.5\) does not mean "equal strength" for the two penalties. Tune each one separately.

> [!question] 4. The expensive suggestion  
> A ridge model has training RMSE 8.0 and validation RMSE 8.5 with 1,000 rows. The learning curves have been flat since about 400 rows. You need an RMSE near 5. A teammate suggests collecting 10,000 more rows and increasing \(\lambda\) "to be safe".
>
> What do you do instead?

> [!check]- Answer & Why  
> The small gap and flat curves suggest that variance is **not** the main problem. More rows are unlikely to help much, and a larger \(\lambda\) would typically add bias.
>
> Try **lowering** \(\lambda\), adding informative inputs, or adding flexibility such as interactions or polynomial terms. Compare these by cross-validation.
>
> One caution: flat, high curves could also reflect large noise given your current inputs. The curves alone cannot separate bias from noise. If richer models don't help, new inputs may be the only way to reach 5, and it may not be reachable at all.

### Novel Transfer Challenge

> [!question] Cheap air-quality sensors  
> A city has one year of hourly data from 12 monitoring sites. Each site has a reference instrument (the target) and 200 candidate inputs from cheap sensors and weather feeds, many nearly duplicates. The city wants to predict pollution **at new sites, in the future**, using **few inputs**, because each one costs money.
>
> A teammate proposes: standardize the whole table, run lasso with random 10-fold CV, take the \(\lambda\) with the lowest error, and announce that the nonzero features "cause pollution".
>
> Design a better plan.

> [!check]- Answer & Why  
> **1. Match the split to the intended use.** Neighbouring hours at one site are very similar, so random folds let the model peek at near-copies of validation rows. For example:
>
> - Reserve 2 sites entirely, and reserve the last 3 months. The final test is those 2 sites in those months.
> - Develop on the other 10 sites in the first 9 months.
> - Build folds by holding out whole sites. If drift over time matters, also validate on later periods than you train on.
>
> **2. Keep preprocessing inside the folds.** Compute means and standard deviations from each round's training rows only.
>
> **3. Compute a path.** Start at \(\lambda_{\max}\), move downward with warm starts, and check the optimality conditions, since near-duplicate inputs can make coordinate descent slow.
>
> **4. Choose \(\lambda\) with cost in mind.** If a larger \(\lambda\) uses far fewer inputs and its CV error is only trivially worse relative to the variation between folds, prefer it. Decide this rule before looking at the test set.
>
> **5. Check selection stability.** Refit on different subsets of sites and count how often each input is chosen. Among near-duplicates, the choice may flip. Ridge is a useful prediction benchmark for what sparsity costs you.
>
> **6. Finish cleanly.** Refit on all development data, then score the reserved test data once.
>
> **7. Claim only what you showed.** A nonzero weight means the input helped predict in this model. It does not show that it causes pollution. A humidity reading might, for instance, simply help correct a sensor's error.
>
> **Remaining limit:** 2 test sites and 3 months give a noisy estimate, and one year of data cannot show how well the model holds up across different years.
