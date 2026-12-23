## Chapter 6 Synthesis: Leak-Free Evaluation Harnesses

The chapter answers one question: **will this score still mean something when the model is used for real?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Deployment: when we predict, on whom, and what errors cost"]
    B["Leakage audit: target, preprocessing, group, temporal"]
    C["Harness: fit on training rows only, split like deployment"]
    D["Choose model, calibrator and threshold on validation data"]
    E["Picking the best noisy score causes optimism"]
    F["Nested CV estimates how well the choosing procedure does"]
    G["Freeze every choice, then take one sealed test look"]
    H["Ranking quality: ROC, AUC, PR"]
    I["Probability quality: calibration"]
    J["Decision quality: confusion matrix, precision, recall, cost"]
    K["Uncertainty: paired bootstrap of the right units"]
    L["Honest claim: difference established or not established"]

    A -->|"defines what information is allowed"| B
    B -->|"repairs are enforced in code"| C
    C --> D
    D --> E
    E -->|"measured without reusing choice rows"| F
    D --> G
    A -->|"error costs shape the threshold"| D
    G --> H
    G --> I
    G --> J
    H --> K
    J --> K
    K --> L
    F --> L
    L -->|"if it changes a choice, you need new test data"| D
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Precision **B:** Recall | "How many flags are correct?" | "How many real positives did we catch?" | You catch more fraud but overlook the flood of false alarms |
| **A:** AUC **B:** Calibration | "Are positives ranked above negatives?" | "Does a score of 0.2 mean about 20%?" | A cost-derived threshold is applied to scores that are not probabilities |
| **A:** ROC curve **B:** PR curve | "What are TPR and FPR across thresholds?" | "How trustworthy are flags for a rare class?" | A strong ROC curve hides poor precision |
| **A:** Target leakage **B:** Preprocessing contamination | "Does a feature carry the answer?" | "Did graded rows help prepare the model?" | You fix the pipeline but keep a column that reveals the answer |
| **A:** Group split **B:** Time split | "Will it work on new people or devices?" | "Will it work on the future?" | The model is tested on an easier task than the real one |
| **A:** Stratification **B:** Group split | "Does each fold have a similar class mix?" | "Is each entity kept on one side?" | Balanced folds still share the same entities |
| **A:** Nested CV **B:** Sealed test set | "How well does my choosing procedure do?" | "How well does my frozen model do?" | A procedure's score is reported as one model's test result |
| **A:** Paired bootstrap **B:** Separate intervals | "How large is the gap between two models?" | "How uncertain is each model alone?" | Overlapping intervals are wrongly read as "no difference" |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: Same ranking, different bills  
> Model A gives well-calibrated fraud probabilities. Model B's score is always A's score **squared**. A false alarm costs $10, a missed fraud costs $90, and correct decisions cost nothing. Both models use $t = C_{FP}/(C_{FP}+C_{FN})$.
>
> (a) Do they have the same AUC?  
> (b) What does each do with a transaction that A scores at 0.20?  
> (c) How could you fix B?

> [!check]- Answer & Why  
> **(a)** Yes. Squaring numbers between 0 and 1 keeps their order, so ROC, AUC and PR are unchanged.
>
> **(b)** $t = 10/(10+90) = 0.10$. A scores 0.20 and **flags**. B scores 0.04 and **does not flag**.
>
> A is calibrated, so the chance of fraud is 0.20. Flagging has an expected cost of $0.8 \times 10 = \$8$. Not flagging costs $0.2 \times 90 = \$18$. A makes the better decision.
>
> **(c)** Either calibrate B, or change B's threshold to $0.10^2 = 0.01$. In real work you would not know the exact transformation, so you would learn the calibrator or threshold from validation data, never from the sealed test set.

> [!question] Problem 2: Is the cheaper model really better?  
> A sealed test set has 2,000 unrelated transactions, including 20 frauds. A false alarm costs $5 and a miss costs $200.
>
| Model | TP | FN | FP | TN |
| --- | --- | --- | --- | --- |
| X | 14 | 6 | 30 | 1950 |
| Y | 15 | 5 | 60 | 1920 |
>
> (a) Find precision, recall and total cost for each.  
> (b) A paired bootstrap gives a 95% interval of [−$190, +$460] for cost(X) − cost(Y). What can you claim?

> [!check]- Answer & Why  
> **(a)**
>
| Model | Precision | Recall | Total cost |
| --- | --- | --- | --- |
| X | $14/44 \approx 0.32$ | $14/20 = 0.70$ | $30(5) + 6(200) = \$1{,}350$ |
| Y | $15/75 = 0.20$ | $15/20 = 0.75$ | $60(5) + 5(200) = \$1{,}300$ |
>
> **(b)** Y was $50 cheaper **on this test set**, but the interval includes zero. A real cost advantage is **not established**. This does not prove the two models are equal.
>
> One extra miss is worth $200, four times the observed gap. With only 20 frauds, the ranking is fragile.

> [!question] Problem 3: The audit  
> A team predicts fraud **at the moment of payment**. The model will score future payments from both old and new cards. Their setup:
>
> 1. One feature is `chargeback_filed`.
> 2. Another is each merchant's fraud rate, computed from all rows.
> 3. They scale the data and select features using all rows and labels.
> 4. They use shuffled random 5-fold cross-validation, with many rows per card.
>
> Name each problem and its repair. Then say why a passed shuffled-label test would not clear them.

> [!check]- Answer & Why
>
| Problem | Type | Repair |
| --- | --- | --- |
| `chargeback_filed` is recorded after the payment | Target and temporal leakage | Remove it |
| Merchant rate uses graded and future labels | Target, preprocessing and temporal leakage | Use only labels already known at each prediction time, from training data when evaluating |
| Scaling and selection use all rows | Preprocessing contamination | Put both inside the pipeline |
| Random folds mix past, future and cards | Temporal leakage, and group leakage for the new-card task | Split by time, and report separately on cards unseen in training |
>
> **Why the shuffle test is not enough:**
>
> - With shuffled labels, `chargeback_filed` no longer matches the target. The score can fall to chance even though the column is illegitimate.
> - A merchant rate computed **before** shuffling also loses its link to the new labels. The test must shuffle first and then rerun every step that uses labels.
> - Scaling uses no labels, so this test is not designed to detect it.
> - Shuffling row labels can destroy the time and card patterns that made the real score too easy.

> [!question] Problem 4: Three numbers, one report  
> Ravi tries 60 configurations with 5-fold CV. The winner has AUC 0.91. He freezes it and gets 0.84 on the sealed test set. Disappointed, he tries more changes and keeps the one with the best test score, 0.87.
>
> What does each number mean?

> [!check]- Answer & Why
>
> - **0.91** is the winning score from a search. It is likely optimistic, because picking the best of 60 noisy scores favors lucky ones.
> - **0.84** is the legitimate test result for the first frozen model, assuming the harness has no other leak. Report it with an interval.
> - **0.87** is no longer a test score. The test rows helped choose the model, so they now act as validation data.
>
> To evaluate the new model, Ravi needs **new untouched data**. Nested CV could estimate how well his search procedure performs, but it cannot make the used test set unused again.
>
> The gap from 0.91 to 0.84 is not proof of selection optimism alone. Noise, leakage or a change in the data could also contribute.

### Novel Transfer Challenge

> [!question] The wind farm  
> A company has hourly sensor readings from 40 turbines. Each row is labeled "fails within the next 7 days". The model will be used on future readings from these turbines **and** on a brand new wind farm.
>
> A vendor reports 99% accuracy and AUC 0.99 from random 5-fold CV, with threshold 0.5. One input is `open_repair_ticket`. A missed failure costs $50,000 and a needless inspection costs $1,000.
>
> How would you audit this claim and rebuild the evaluation?

> [!check]- Answer & Why  
> **1. Fix the prediction moment.** Ask when `open_repair_ticket` is filled in. If it reflects symptoms or work recorded after the prediction time, remove it.
>
> **2. Split like deployment.**
>
> - For the new farm, hold out whole turbines. Holding out a whole farm is better, if you have data from several.
> - For the future, train on earlier data and test on later data.
> - Leave a **7-day gap** before the test period. At the training cutoff, you would not yet know the labels for the previous 7 days.
>
> **3. Protect the pipeline.** Fit scaling, imputation and feature selection on training rows only. Make choices on validation data, then take one test look.
>
> **4. Distrust the headline.** If failures are rare, a model that never raises an alarm can have high accuracy. Report precision, recall, the PR curve and cost.
>
> **5. Count the right thing.** One failure can produce 168 positive hourly rows. Missing one row is not a separate $50,000 loss. Define the real decision, such as one inspect-or-skip choice per turbine per week, and price errors at that level.
>
> **6. Set the threshold.** If scores are calibrated probabilities for that decision, and correct decisions cost nothing, then $t = 1{,}000/51{,}000 \approx 0.02$, far below 0.5. A correct alarm would normally still need a paid inspection, so check this assumption and compare total costs on validation data.
>
> **7. State the uncertainty.** Rows from one turbine are related, so resample whole turbines, or time blocks within them if the question is about future performance on those turbines. With few failures, expect wide intervals. Calibration and precision may also change at the new farm, and a bootstrap interval does not cover that shift.
