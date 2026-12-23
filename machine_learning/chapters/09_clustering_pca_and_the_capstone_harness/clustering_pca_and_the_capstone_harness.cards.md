---
deck: Learning::machine_learning
tags: [weave, ch09]
status: draft
---

Q: [Ch09 / k-Means] A cluster of 10 points has cost 40 with its centre at the mean. What is the cost if the centre moves 3 units away from the mean?
A: $40 + 10 \times 3^2 = 130$.
Extra: Moving off the mean adds $m\lVert\mu-c\rVert^2$, so the mean is the best centre when labels are fixed.

---

Q: [Ch09 / k-Means] Within one run, on fixed data, $J$ goes $52 \to 47 \to 49$. What should you conclude?
A: There is a bug.
Extra: Both exact assignment and exact mean updates can only lower $J$ or leave it unchanged, apart from tiny rounding effects.

---

Q: [Ch09 / k-Means] What does convergence guarantee, as opposed to a globally optimal clustering?
A: Only that neither reassigning points nor moving centres can lower $J$ on its own.
Extra: A poor start can stop at such a point, which is why you use k-means++ and several restarts.

---

Q: [Ch09 / k-Means] You cluster customers using age in years and income in pesos. What must you consider doing before measuring distances?
A: Standardize the features.
Extra: Otherwise the feature with the larger numerical spread can dominate the distances because of its units.

---

Q: [Ch09 / k-Means] Two runs produce the same groups, but clusters 1 and 2 are swapped. Are the clusterings different?
A: No. They are the same partition.
Extra: Cluster numbers are arbitrary names, not class identities.

---

Q: [Ch09 / k-Means] The true groups are long, curved strips. Why might many more restarts still fail to recover them?
A: The lowest-$J$ solution itself may cut across the strips.
Extra: Restarts address poor optimization, not a mismatch between the objective and the group shape.

---

Q: [Ch09 / GMM] How does a GMM responsibility differ from a k-means label?
A: A responsibility splits a point probabilistically across components, while k-means assigns it wholly to one cluster.
Extra: Responsibilities are conditional on the fitted model and chosen $K$, so they can be confidently wrong.

---

Q: [Ch09 / GMM] Component priors are $0.8$ and $0.2$, and their densities at $x$ are $0.1$ and $0.4$. What is component 1's responsibility?
A: $0.08/(0.08+0.08) = 0.5$.
Extra: Responsibility weighs both prior and fit before normalizing across components.

---

Q: [Ch09 / GMM] In a spherical GMM with $d=3$, a component's responsibility-weighted mean squared distance is 12. What is $\sigma_k^2$?
A: $12/3 = 4$.
Extra: The squared distance adds 3 coordinate deviations, while $\sigma_k^2$ is the variance per coordinate.

---

Q: [Ch09 / EM] Why does the observed log-likelihood $L$ not fall after an exact E step followed by an M step that does not lower $Q$?
A: The E step makes the lower bound touch $L$, and the M step does not lower that bound.
Extra: This guarantees no decrease, not arrival at the global maximum.

---

Q: [Ch09 / GMM] Why can a Gaussian mixture's likelihood grow without limit when there is no variance floor?
A: A component can centre on one point and shrink its variance toward zero.
Extra: The density at that point grows without bound while other components can still cover the remaining data.

---

Q: [Ch09 / GMM] Adding components raises the training log-likelihood but lowers the held-out log-likelihood. What does this indicate?
A: The added flexibility is overfitting the training sample.
Extra: Compare choices of $K$ on data not used to fit the parameters.

---

Q: [Ch09 / Choosing k] Why can't you choose $k$ by taking the smallest achievable $J$?
A: Adding centroids cannot increase the best achievable $J$.
Extra: With one centroid at every distinct point, $J$ reaches zero without showing useful structure.

---

Q: [Ch09 / Elbow] Does a visible elbow show that the data has that many real groups?
A: No.
Extra: Even evenly spaced points can produce an elbow, so it is a heuristic rather than proof.

---

Q: [Ch09 / Silhouette] A point has $a=4$ and $b=2$. What is its silhouette value?
A: $(2-4)/4 = -0.5$.
Extra: It is closer on average to a rival cluster than to the other members of its own.

---

Q: [Ch09 / Stability] Why can a dataset with no real groups still give highly stable clusters?
A: Its shape can favour the same cut in every resample.
Extra: Stability shows that a partition repeats, not that the groups are real or useful.

---

Q: [Ch09 / Stability] With random, independent, evenly sized labels, is 85% pair agreement more impressive at $k=2$ or $k=10$?
A: At $k=2$, where chance agreement is about 50%, compared with 82% at $k=10$.
Extra: Larger $k$ makes most pairs "different" in both labelings, which raises the chance floor.

---

Q: [Ch09 / Covariance] What goes wrong if you compute $X^\top X/(n-1)$ without centring $X$?
A: The mean's location contaminates the matrix, so the top direction may mostly reflect the offset from the origin.
Extra: Covariance describes variation around the mean.

---

Q: [Ch09 / Eigenvectors] For $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$, what eigenvalue belongs to $v=(1,1)^\top$?
A: $\lambda=3$, since $Av=(3,3)^\top$.
Extra: An eigenvector stays on its line and is only scaled, possibly with a flip.

---

Q: [Ch09 / Power Iteration] Why does repeated multiplication by a covariance matrix turn a starting vector toward the top eigenvector?
A: The component with the largest eigenvalue grows fastest relative to the others.
Extra: This needs a unique top eigenvalue and a start with a non-zero component along its eigenvector.

---

Q: [Ch09 / Power Iteration] Which converges more slowly: $\lambda_2/\lambda_1=0.5$ or $0.99$, assuming non-negative eigenvalues?
A: $0.99$.
Extra: Shrinking the leftover ratio 1000 times takes 688 steps rather than 10.

---

Q: [Ch09 / Deflation] After forming $C-\lambda_1u_1u_1^\top$ with unit $u_1$, what happens to the eigenvalue along $u_1$?
A: It becomes zero.
Extra: For symmetric $C$, orthogonal eigenvectors keep their eigenvalues, so iteration can find the next component.

---

Q: [Ch09 / Eigenvectors] A $2\times2$ symmetric covariance matrix has equal eigenvalues. Which direction is the top one?
A: No direction is uniquely top, since every non-zero vector is an eigenvector.
Extra: Here $C=\lambda I$, meaning equal variance in every direction.

---

Q: [Ch09 / PCA] For $C=\operatorname{diag}(4,1)$, what is the variance along $v=(1,1)^\top/\sqrt{2}$?
A: $v^\top Cv = 2.5$.
Extra: The formula requires unit $v$, otherwise vector length inflates or shrinks the result.

---

Q: [Ch09 / PCA] Covariance eigenvalues are $6,3,1$. What is the training reconstruction error when keeping 2 components?
A: $1$, the discarded eigenvalue.
Extra: This equality requires summed squared row errors divided by $n-1$, matching $C$; dividing by $n$ gives $(n-1)/n$ times as much.

---

Q: [Ch09 / PCA] How does keeping one principal component differ from keeping one original feature?
A: A component can blend every feature, whereas feature selection keeps one existing column.
Extra: PCA compression may therefore still require all original measurements for each new row.

---

Q: [Ch09 / PCA] Why can PCA with a high explained variance ratio still hurt prediction?
A: A discarded low-variance direction may carry the information about $y$.
Extra: PCA ignores the target, so compare choices of $k$ on validation performance.

---

Q: [Ch09 / PCA] When transforming a test row, which mean do you subtract?
A: The stored training mean.
Extra: Test rows must use the learned transformation, not help define a new one.

---

Q: [Ch09 / PCA] With centred but unscaled data, how do you reconstruct a row from its scores $z$?
A: $\hat{x}=\mu+Vz$.
Extra: If features were standardized, also undo the scaling before adding the mean.

---

Q: [Ch09 / PCA] One implementation returns component $v$ and another returns $-v$. Is either wrong for that reason?
A: No. Both define the same component line.
Extra: The scores flip sign too, leaving the reconstruction unchanged.

---

Q: [Ch09 / Leakage] You fit PCA on all rows and then cross-validate a classifier. Why is this leakage even though PCA ignores labels?
A: Held-out features influenced the fitted transformation.
Extra: Fit every learned preprocessing step inside each training fold.

---

Q: [Ch09 / Model Comparison] Why fix the metric, margin and decision rule before looking at scores?
A: To stop the observed results from steering what counts as winning.
Extra: Choosing after seeing scores makes the reported result optimistic.

---

Q: [Ch09 / Model Comparison] Why compare two models' losses row by row on the same data?
A: Pairing measures their difference while cancelling row difficulty that both share.
Extra: Report an interval for the difference, since its mean alone hides uncertainty.

---

Q: [Ch09 / Validation Splits] You will train on past records and predict future ones. Why can random folds mislead?
A: They can train on the future while testing on the past.
Extra: Time-ordered splits better mimic deployment when rows are not exchangeable.

---

Q: [Ch09 / Bootstrap] What uncertainty is missed by bootstrapping only the test-row losses of two already fitted models?
A: Variation from retraining the models on different training data.
Extra: A row bootstrap also assumes roughly independent rows, so grouped data needs a different resampling unit.

---

Q: [Ch09 / Scope] A model wins on last quarter's data from one region. Can you claim it will win in another region?
A: Not from that evaluation alone.
Extra: The evidence is limited to the evaluated population, time window and metric.
