## Chapter 7 Synthesis: Support Vector Machines and Kernels

This chapter follows one question: **which boundary leaves the most room, and how do we find it when the data are messy or curved?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Feature scaling, fitted inside each training fold"] --> A["Signed distance and geometric margin"]
    A -->|"set closest y f to 1"| B["Hard margin: shortest w gives widest street"]
    B -->|"overlapping classes give no solution"| C["Soft margin: slack equals hinge loss, weighted by C"]
    C -->|"work on w and b directly"| S["Primal: subgradient descent"]
    C -->|"put a price on each constraint"| L["Lagrangian and KKT conditions"]
    L -->|"eliminate w, b and slack"| D["Dual: one alpha per point, between 0 and C"]
    D -->|"bias penalized or absent"| CA["Single-coordinate ascent"]
    D -->|"sum of alpha y must be zero"| P["Pair updates (SMO)"]
    D -->|"data appear only as dot products"| K["Kernel replaces the dot product"]
    K -->|"validity test"| V["Gram matrix symmetric and positive semidefinite"]
    K -->|"one flexible choice"| R["RBF kernel: gamma sets the reach"]
    F --> R
    R --> T["Tune C and gamma jointly, report with nested CV"]
    C --> T
    CA --> G["Duality gap checks the optimization"]
    P --> G
    G -->|"converge before comparing settings"| T
```

### Side-by-Side Discrimination Table

**First, where does a point sit?** These rules hold at the soft-margin optimum, with margin $m = y f(x)$.

| Margin | Position | Hinge loss | Dual weight |
| --- | --- | --- | --- |
| $m>1$ | Outside the street, correct | $0$ | $\alpha=0$ |
| $m=1$ | On the street edge | $0$ | $0\le\alpha\le C$ |
| $0<m<1$ | Inside the street, correct | $1-m$ | $\alpha=C$ |
| $m\le 0$ | On the boundary or wrong side | $1-m$ | $\alpha=C$ |

**Second, the pairs that are easy to confuse:**

| Pair (A / B) | Use A when | Use B when | Failure if mixed up |
| --- | --- | --- | --- |
| Functional / geometric margin | Writing constraints after fixing the scale | Comparing actual distances | Doubling $w$ and $b$ looks like a "better" margin |
| Hard / soft margin | The data are separable and you trust every point | Classes overlap or labels are noisy | Hard margin has no solution, or bends to one odd point |
| Primal subgradient / dual ascent | Many more points than features | Many more features than points, or you need a kernel | A slow solver, or an $n\times n$ matrix that does not fit |
| Single-coordinate / SMO | Bias is penalized or absent | $b$ is unpenalized | One-at-a-time moves break or stall on $\sum_i\alpha_iy_i=0$ |
| Penalized / unpenalized bias | You want the simpler box-only dual | You want $b$ left free | Two correct solvers disagree because their objectives differ |
| $C$ / $\gamma$ | Changing how much violations cost | Changing how far each point's influence reaches (RBF) | Tuning one alone misses good pairs |
| Linear / RBF kernel | A flat boundary is adequate | The boundary is curved and similarity is local | Underfitting on one side, memorising on the other |
| Small duality gap / good validation score | Asking "did the solver finish?" | Asking "does it work on new data?" | A perfectly solved bad model gets shipped |
| SVM score / probability | You need a class decision or ranking | You need calibrated risk (calibrate separately) | A score of 0.9 is read as "90%" |

### Interleaved Practice Set

> [!question] Mixed Problem 1: The crowded street  
> A 1D soft-margin SVM (unpenalized $b$, $C=2$) proposes $f(x)=x$, so $w=1$ and $b=0$.
>
| Point | A | B | E | F | C | D |
| --- | --- | --- | --- | --- | --- | --- |
| $x$ | $-2$ | $-1$ | $0.5$ | $0.5$ | $1$ | $3$ |
| $y$ | $-1$ | $-1$ | $-1$ | $+1$ | $+1$ | $+1$ |
>
> 1. Find each margin and hinge loss.
> 2. Find an $\alpha$ for every point and prove that the proposal is optimal.
> 3. A classmate computes $g_w$ from the active points only, gets a non-zero value, and says "not optimal". What went wrong?

> [!check]- Answer & Why  
> **1. Margins** $m=yx$:
>
| Point | A | B | E | F | C | D |
| --- | --- | --- | --- | --- | --- | --- |
| $m$ | $2$ | $1$ | $-0.5$ | $0.5$ | $1$ | $3$ |
| Hinge | $0$ | $0$ | $1.5$ | $0.5$ | $0$ | $0$ |
>
> F is classified correctly and **still pays a loss**.
>
> **2. Dual weights.** A and D are outside the street, so $\alpha=0$. E and F have $m<1$, so $\alpha=C=2$.
>
> - $\sum\alpha_iy_i=0$ gives $-\alpha_B-2+2+\alpha_C=0$, so $\alpha_B=\alpha_C$.
> - $w=\sum\alpha_iy_ix_i$ gives $1=\alpha_B+(-1)+1+\alpha_C$, so $\alpha_B=\alpha_C=0.5$.
>
> **Certificate:** $P=\tfrac12(1)^2+2(1.5+0.5)=4.5$, and $D=(0.5+2+2+0.5)-\tfrac12(1)^2=4.5$. The gap is zero, so both are optimal.
>
> **3. Kinks.** Using only E and F gives $g_w=1-2[(-1)(0.5)+(+1)(0.5)]=1$. But B and C sit exactly at $m=1$, where the hinge has a corner and *many* subgradients. Each may contribute with any weight from $0$ to $C$. Using $0.5$ each gives $g_w=1-0.5-0.5=0$.
>
> Stepping along $-1$ anyway would **raise** the objective. A rise after one subgradient step does not by itself mean there is a bug.
>
> **Bonus:** delete A and D and the solution does not change, because their $\alpha$ is zero.

> [!question] Mixed Problem 2: "Both weights are non-zero, so we're done"  
> Two points have labels $y_1=+1$ and $y_2=-1$. An RBF kernel gives $K_{11}=K_{22}=1$ and $K_{12}=0.5$. There is no bias term and $C=10$. Start at $\alpha=(0,0)$.
>
> 1. Run one pass of coordinate ascent.
> 2. Your teammate says training is finished. Check this.
> 3. What changes if $C=1$?

> [!check]- Answer & Why  
> With a kernel, the slope is $g_i=1-y_if(x_i)$, where $f(x)=\sum_j\alpha_jy_jK(x_j,x)$. The step divides by $K_{ii}$.
>
> **1.** For point 1: $g_1=1$, so $\alpha_1=1$. For point 2: $f(x_2)=0.5$, so $g_2=1-(-1)(0.5)=1.5$ and $\alpha_2=1.5$.
>
> **2.** It is not finished.
>
> - Margins are $y_1f(x_1)=0.25$ and $y_2f(x_2)=1$.
> - $\lVert w\rVert^2=1^2+1.5^2-2(1)(1.5)(0.5)=1.75$.
> - $P=0.875+10(0.75)=8.375$.
> - $D=2.5-0.875=1.625$.
>
> The gap is $6.75$. The update to $\alpha_2$ disturbed point 1. Further passes approach $\alpha=(2,2)$, where both margins equal $1$ and $P=D=2$.
>
> **3.** With $C=1$, the second step is clipped and $\alpha=(1,1)$ is already optimal. Both margins are $0.5$, and $P=D=1.5$. Both points are classified correctly but lie inside the street, because the cap makes finishing the job "too expensive".

> [!question] Mixed Problem 3: Audit the report  
> Find every problem in this project report.
>
> 1. "Our custom similarity gives the Gram matrix $\begin{pmatrix}1&2\quad 2&1\end{pmatrix}$ on two rows. It is symmetric, so it is a kernel."
> 2. "We switched to RBF on 50,000 rows and will store the full Gram matrix in 8-byte numbers."
> 3. "We standardized all the data, then ran cross-validation."
> 4. "We picked the best $\gamma$ with $C=1$, then picked the best $C$."
> 5. "Training accuracy is 100% and validation is 61%, so we will raise $\gamma$."
> 6. "Our final accuracy is the best cross-validation score from the search."

> [!check]- Answer & Why
>
> 1. **Invalid.** With $c=(1,-1)$, $c^\top Kc=1-2-2+1=-2$. A squared length cannot be negative, so no feature map exists.
> 2. **Memory.** $50{,}000^2=2.5\times10^9$ entries, which is about **20 GB**. Compute entries as needed, or consider a linear or approximate method.
> 3. **Leakage.** Fit the mean and standard deviation on each training fold only.
> 4. **Separate search.** The effect of $C$ depends on $\gamma$. Search pairs jointly.
> 5. **Wrong direction.** This pattern suggests high variance. Try a smaller $\gamma$, and search smaller $C$ along with it.
> 6. **Optimistic.** That score was used to choose the settings. Use nested CV or an untouched test set.

> [!question] Mixed Problem 4: Change the ruler  
> A hard-margin SVM with **no bias** has two positive examples, $z_1=(1,1)$ and $z_2=(3,2)$.
>
> 1. Use KKT to find $w$ and both prices $\alpha_i$.
> 2. Now record the first feature in units that make its numbers 10 times larger. Solve again.
> 3. Do the two models classify the original point $(-0.5,\,2)$ the same way?

> [!check]- Answer & Why  
> **1.** Guess that only $z_1$ is tight. Balance gives $w=\alpha_1z_1$, and $w\cdot z_1=1$ gives $2\alpha_1=1$. So $\alpha_1=0.5$ and $w=(0.5,0.5)$.
>
> Check $z_2$: $w\cdot z_2=2.5\ge1$. It has room to spare, so $\alpha_2=0$. All KKT conditions hold, and the problem is convex, so this is optimal.
>
> **2.** Now $z_1=(10,1)$ and $z_2=(30,2)$. Then $101\,\alpha_1=1$ and $w=(10,1)/101$. Point $z_2$ is still slack.
>
> **3.** **No.** The first model's score is $0.5(-0.5)+0.5(2)>0$, so it predicts $+1$. In the new units the point is $(-5,2)$, and the score is $(-50+2)/101<0$, so it predicts $-1$.
>
> The information is the same, but "shortest $w$" means something different after rescaling. This is why scaling is part of the model.

### Novel Transfer Challenge

> [!question] Sorting DNA snippets  
> A lab labels short DNA strings as "binds" ($+1$) or "does not bind" ($-1$). Strings are not rows of numbers, so you define $k(s,t)$ by counting every 2-letter chunk in each string and taking the dot product of the counts. For example, `AAAA` contains `AA` three times.
>
> Training data: `AAAA` is $+1$ and `TTTT` is $-1$. Use no bias and $C=1$.
>
> 1. Is $k$ a valid kernel?
> 2. Solve the dual and score the new snippet `AAAT`.
> 3. A biologist reads the score as "the probability of binding". Respond.
> 4. What score does `GCGC` get, and what does it mean?
> 5. Real snippets vary a lot in length. What could go wrong, and how would you fix it?
> 6. You want to choose the chunk length and $C$. Snippets cut from the same gene are nearly identical. Design an honest evaluation.

> [!check]- Answer & Why  
> **1. Yes.** It is a dot product of explicit count vectors, so $c^\top Kc$ is a squared length and cannot be negative.
>
> **2.** $K_{11}=K_{22}=3^2=9$ and $K_{12}=0$. Each coordinate step gives $\alpha_i=1/9$, which is inside $[0,1]$. One pass is enough here **only because the two points do not interact**. Check: $P=D=1/9$.
>
> `AAAT` has `AA` twice and `AT` once, so $k(\text{AAAA},\text{AAAT})=6$ and $k(\text{TTTT},\text{AAAT})=0$. The score is $6/9\approx0.67$. Predict **binds**. The point falls inside the street.
>
> **3.** $0.67$ is not a 67% chance. It is an SVM score. A probability needs calibration on data not used to fit the model.
>
> **4.** It shares no chunks with either training string, so its score is $0$. The model has **no evidence** either way. This resembles an RBF model far from all its data.
>
> **5.** Long strings have large counts, so they can dominate through length alone. Normalize:
>
> $$
> k'(s,t)=\frac{k(s,t)}{\sqrt{k(s,s)\,k(t,t)}}
> $$
>
> This is still valid, because it is a dot product of unit-length count vectors. It plays a role like feature scaling. It assumes every string has at least 2 letters.
>
> **6.**
>
> - Keep all snippets from one gene in the same fold, so near-copies cannot leak.
> - Use an inner loop to choose chunk length and $C$ **together**.
> - Use an outer loop, also split by gene, to report performance.
> - Longer chunks make matches rarer and more specific. Like a large $\gamma$, this can encourage memorising.
>
> **The transferable idea:** an SVM does not need your data to start as a table of numbers. It needs a **valid similarity**, and you still have to tune and test it honestly.
