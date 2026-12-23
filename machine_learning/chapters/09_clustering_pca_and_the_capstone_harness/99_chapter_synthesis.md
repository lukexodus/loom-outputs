## Chapter 9 Synthesis: Clustering, PCA and the Capstone Harness

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Plan: population, metric, data budget, decision rule"] --> S["Split rows before fitting anything"]
    S --> T["Training rows: fit centring and scaling"]
    T --> D["Squared distances"]
    T --> C["Covariance matrix C"]
    D --> KM["k-means: assign, then average"]
    KM -->|"soften labels, add weights and variances"| GM["Gaussian mixture fitted by EM"]
    KM --> Q["Elbow, silhouette, stability"]
    GM --> H["Validation likelihood"]
    Q --> K["Choose K and keep doubting it"]
    H --> K
    C --> E["Eigenvectors: power iteration and deflation"]
    E --> PCA["PCA: project onto the top k directions"]
    KM -.-|"shared aim: small squared reconstruction error"| PCA
    K --> F["Freeze the pipeline, apply it to held-out rows"]
    PCA --> F
    F --> L["One loss per row, paired comparison, interval"]
    L --> R["Apply the decision rule"]
```

**The thread through the chapter:** k-means replaces each row with a centre, and PCA replaces it with a point on a flat subspace. Both learn that replacement from data, so both belong inside the training side of the harness.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| k-means vs Gaussian mixture | Compact groups of similar spread, one label per row is enough | Groups differ in size or spread, or membership is uncertain | Reading a hard label as certainty, or a responsibility as proof the model is right |
| Elbow vs silhouette | You want to see where extra centroids stop paying off | You want to compare how separated the partitions are | Treating either one's preferred $k$ as the true number of groups |
| Silhouette vs stability | Asking "are points closer to their own group?" | Asking "do I get the same partition after resampling?" | A repeatable cut through structureless data gets called a discovery |
| Centring vs standardizing | Always for covariance and PCA | Units are arbitrary or unrelated | No centring: the mean contaminates $C$. No scaling: large units dominate |
| PCA vs feature selection | Blending correlated features is acceptable | You must keep original, named columns | Calling component 1 "the most important feature" |
| Explained variance vs predictive score | Judging how well $X$ is reconstructed | Judging how well $y$ is predicted | Discarding a low-variance direction that carries the signal |
| Objective never getting worse vs best solution | Checking that the code behaves ($J$ down, $L$ up) | Judging solution quality, using several restarts | "It converged, so we are done" |
| Validation vs test | Choosing $k$, $K$, scaling or model | Reporting the frozen choice once | An optimistic reported score |

### Interleaved Practice Set

> [!question] Problem 1: Three numbers about one point  
> The 1-D data are $0, 2, 4, 10, 12$. With $K=2$, k-means has converged to $\{0,2,4\}$ and $\{10,12\}$.
>
> 1. Compute $J$.
> 2. Compute the silhouette of the point $4$, using plain distances.
> 3. A two-component mixture has means $2$ and $11$, both variances $9$, and equal weights. Find the responsibility of the first component for $4$.
> 4. A teammate says, "$K=3$ is better because $J$ is lower." Respond.

> [!check]- Answer & Why
>
> 1. $J=(4+0+4)+(1+1)=10$.
> 2. $a=(4+2)/2=3$ and $b=(6+8)/2=7$, so $s=(7-3)/7\approx0.57$.
> 3. The squared distances are $4$ and $49$. So $r_1=1/(1+e^{-(49-4)/18})=1/(1+e^{-2.5})\approx0.92$.
> 4. The best $J$ at $K=3$ is $4$, but a lower value is expected from adding a centroid. Two different partitions reach it: $\{0,2\},\{4\},\{10,12\}$ and $\{0\},\{2,4\},\{10,12\}$. That tie warns that restarts or resamples can flip the answer. The mean silhouette also drops, from about $0.73$ at $K=2$ to about $0.38$ or $0.40$.
>
> **Why:** $J$ measures tightness, $s$ compares a point's own group with the nearest rival, and $r_1$ is a probability *inside an assumed model*. None of them proves the groups are real.

> [!question] Problem 2: One new row through PCA  
> Training data: height has mean $170$ and standard deviation $10$. Weight has mean $70$ and standard deviation $8$. Their correlation is $0.8$. You standardize and keep one component. A held-out row is height $190$, weight $78$.
>
> 1. Find the eigenvalues, the first component and its explained variance ratio.
> 2. Project and reconstruct the row in standardized units. What is its squared error?
> 3. About how many power iteration steps shrink the leftover ratio 1000 times?
> 4. What happens if you centre this row using the mean of a test batch that contains only this row?

> [!check]- Answer & Why
>
> 1. $C=\begin{bmatrix}1&0.8\quad 0.8&1\end{bmatrix}$ has eigenvalues $1.8$ and $0.2$. The first component is $u_1=(1,1)/\sqrt2$, with ratio $1.8/2=0.9$.
> 2. Using the **training** statistics, $z=(2,1)$. The score is $3/\sqrt2\approx2.12$, the reconstruction is $(1.5,1.5)$, and the squared error is $0.25+0.25=0.5$.
> 3. $\lambda_2/\lambda_1=1/9$. Since $9^3=729$ and $9^4=6561$, it takes $4$ steps.
> 4. The row becomes $(0,0)$ after centring and reconstructs perfectly. The error looks excellent and means nothing.
>
> **Why:** the mean, scale and components are all learned parameters. New rows reuse them.

> [!question] Problem 3: Find the leaks  
> A teammate has 1000 independent labelled rows. They standardize all rows, fit PCA and k-means on all rows, and add the component scores and cluster number as features to logistic regression. They then run 5-fold cross-validation for $k=2,\dots,8$ clusters and report the best mean score. "PCA and k-means never saw $y$, so nothing leaked."
>
> Name the problems and give the repaired order of steps.

> [!check]- Answer & Why  
> **Problems**
>
> - Scaling, PCA and centroids were fitted using held-out rows. Not seeing $y$ does not make this safe.
> - $k$ was chosen and reported from the same scores, which adds optimism.
> - The cluster number is an arbitrary name, so it should not enter the model as an ordered quantity.
>
> **Repair**
>
> 1. Fix the metric, baseline and decision rule.
> 2. Make outer folds for reporting.
> 3. Inside each outer training part, use inner folds to choose $k$.
> 4. Within every fit, learn the scaler, PCA, centroids and classifier from training rows only. One-hot encode the cluster label.
> 5. Apply the frozen steps to the outer held-out rows and keep one loss per row.
> 6. Compare with the baseline using paired differences and an interval.

> [!question] Problem 4: Three training logs  
> Diagnose each one.
>
> - **A** (k-means, $J$ per iteration): $84.0,\ 51.2,\ 47.9,\ 49.3,\ 46.0$
> - **B** (EM, log-likelihood): $-310,\ -262,\ -241,\ -240.9,\ -240.9$
> - **C** (EM, log-likelihood): $-305,\ -250,\ -190,\ -40,\ +210$, with one variance now $10^{-11}$

> [!check]- Answer & Why
>
> - **A is a bug.** $J$ rose from $47.9$ to $49.3$. Check that assignment and update use the same scaled data and squared distance, and that each centre is the mean.
> - **B is normal convergence.** It may still be a local optimum, so compare several restarts.
> - **C is component collapse.** $L$ rises as it should, but one component is shrinking onto a point (or identical points). Add a variance floor and restart.
>
> **Why:** monotonic progress can expose a bug, as in A, but it cannot certify a sensible solution, as C shows.

### Novel Transfer Challenge

> [!question] The bakery oven  
> A commercial oven records 12 temperature sensors every minute for six months. It runs bread and pastry programmes. The maintenance log lists 9 faults, all in months 5 and 6. A teammate fits standardized PCA on all six months, sets a reconstruction error threshold low enough to catch all 9 faults, and reports "9 out of 9".
>
> 1. Design an honest evaluation.
> 2. With $k=2$, training eigenvalues are $7.2$ and $3.6$, and the other ten sum to $1.2$. Find the explained variance ratio and the average squared reconstruction error.
> 3. Minute P has $\lVert z\rVert^2=20$ and kept scores $(4,\ 1)$. Minute Q has $\lVert z\rVert^2=50$ and kept scores $(7,\ 0.5)$. Compute both errors. Why is Q still worrying?

> [!check]- Answer & Why  
> **1. Honest design**
>
> - Decide in advance what counts as a detection, how many false alarms per day are acceptable and what baseline to beat, such as fixed limits on each sensor.
> - Split by time. Fit the scaler and PCA on fault-free minutes from months 1 to 3. Set the threshold on month 4 from the false alarm limit. Freeze it, then evaluate months 5 and 6.
> - Handle the two programmes deliberately. If the programme is recorded, use it (for example, one model per programme) instead of trying to rediscover it by clustering.
> - Compare both methods on the same 9 events. Report catches and false alarms. Minutes are dependent, so resample whole days or events, not single rows. With only 9 events, expect a wide interval.
>
> **2.** The total variance is $12$, so the ratio is $(7.2+3.6)/12=0.90$. The average squared error is $1.2$.
>
> **3.** Because the components are orthonormal, error = $\lVert z\rVert^2$ minus the sum of squared scores.
>
> - P: $20-16-1=3$, which is 2.5 times the training average.
> - Q: $50-49-0.25=0.75$, which is below average.
>
> Q lies close to the learned subspace but far along it: $7/\sqrt{7.2}\approx2.6$ standard deviations on component 1. If all sensors overheat together, reconstruction error can miss it. Monitor the component scores as well as the error.
>
> **Why:** this combines PCA geometry, the two operating modes, leak-free fitting, time-aware splitting and paired evidence. A threshold tuned to the faults you then report is a choice made after seeing the answers.
