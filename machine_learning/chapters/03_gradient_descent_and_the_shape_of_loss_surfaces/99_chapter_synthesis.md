## Chapter 3 Synthesis: Gradient Descent and the Shape of Loss Surfaces

The chapter asks one question in four parts: **which way do you step, where can that take you, how fast, and what if you only look at some of the data?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    X["Training features"] -->|"unequal spreads"| K["Unequal curvatures"]
    S["Standardize with training-only statistics"] -->|"evens out spreads"| K
    L["Loss function"] --> K
    L --> C{"Convex?"}
    C -->|"yes"| M["Any local minimum is global"]
    C -->|"no guarantee"| P["Downhill may end somewhere worse"]
    U["Update: w minus eta times gradient"] --> E{"eta below 2 / sharpest curvature?"}
    K -->|"sharpest direction sets the limit"| E
    E -->|"no, above the limit"| D["Divergence"]
    E -->|"yes"| V["Progress toward a minimum"]
    K -->|"flat directions"| F["Slow crawl"]
    F --> G["Small gradient can hide a large distance"]
    B["Mini-batch of size B"] -->|"right on average"| U
    B -->|"noise scales as 1 / sqrt B"| N["Jitter and hovering"]
    N -->|"larger B, smaller eta or decay"| V
```

The limit $2/c_{\text{sharpest}}$ is the full-batch rule for quadratic losses. Mini-batches can need a smaller step, because some batches are steeper than the average.

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | What to do | Cost of mixing them up |
| --- | --- | --- | --- |
| **Zig-zag** vs **divergence** | Both flip sign. The error shrinks in a zig-zag and grows in divergence. | Zig-zag: a smaller $\eta$ may help. Divergence: lower $\eta$ and check the gradient sign. | You abandon a working run, or keep a broken one. |
| **$\eta$ too small** vs **flat direction** | With small $\eta$, raising it speeds things up safely. With a flat direction, the sharp direction limits how far you can raise it. | Raise $\eta$, or standardize if spreads are the cause. | You raise $\eta$ until the run diverges. |
| **Small gradient** vs **close to the minimum** | Distance also depends on curvature. | Check flatness before trusting the stop. | You ship unfinished weights. |
| **Convex** vs **one unique solution** | Convex allows one, many or no minimizers. | Look for a direction with $Xa = 0$. | You read meaning into arbitrary weights. |
| **Standardization** vs **removing correlation** | It changes center and spread, not how columns move together. | Check for redundant columns separately. | You expect a fast run and still crawl. |
| **Mini-batch jitter** vs **a bug** | Jitter is bumpy around a falling or level trend. | Compare smoothed loss, or loss on the full training set. | You debug correct code. |
| **Epoch** vs **update** | One epoch has $\lceil n/B\rceil$ updates. | Compare runs by both updates and data passes. | You credit batch size for extra steps. |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The run that says it is done  
> You minimize $L = \tfrac12(w_1^2 + 0.01\,w_2^2)$ from $(1, 1)$ with $\eta = 1.5$. Training stops when the gradient length drops below $0.01$, which happens at step 8.
>
> Where are the weights? Is the run close to the minimum at $(0,0)$?

> [!check]- Answer & Why  
> Each direction has its own factor $(1-\eta c)$:
>
> - $w_1$: $1 - 1.5 = -0.5$, so it zig-zags and shrinks fast: $(-0.5)^8 \approx 0.0039$.
> - $w_2$: $1 - 0.015 = 0.985$, so it crawls: $0.985^8 \approx 0.886$.
>
> The gradient is $(w_1,\ 0.01w_2) \approx (0.0039,\ 0.0089)$, with length about $0.0097$. That passes the stopping test, but $w_2$ has covered only about 11% of its distance.
>
> **Why:** the loss is convex, so downhill leads to the right place. Convexity says nothing about how quickly you get there. You also cannot raise $\eta$ much, because the sharp direction requires $\eta < 2$.

> [!question] Problem 2: Two runs, two answers  
> A model predicts $\hat y = w_1x_1 + w_2x_2$. In the training data $x_2$ is an exact copy of $x_1$. The rows are $x = 1, 2$ with $y = 2, 4$. The loss is the sum of squared errors.
>
> Run A starts at $(0,0)$ and run B at $(3,-3)$, both with full-batch descent and $\eta = 0.02$. Do they reach the same weights? Would standardizing fix any difference?

> [!check]- Answer & Why  
> They do not. Run A reaches $(1,1)$ and run B reaches $(4,-2)$. Both have $w_1 + w_2 = 2$ and zero training loss.
>
> The two gradient components are always equal, so the difference $w_1 - w_2$ never changes from its starting value. The direction $a = (1,-1)$ gives $Xa = 0$, so the loss is flat along it.
>
> Standardizing does not help, because two identical columns stay identical.
>
> **Why it matters:** on a new row with $x_1 = 1$ and $x_2 = 0$, run A predicts $1$ and run B predicts $4$. Equal training loss does not mean equal behavior on new data.

> [!question] Problem 3: The unfair race  
> A teammate computes $m$ and $s$ from all the data, then splits off 1,000 training rows. Run A uses $B = 1000$ and run B uses $B = 10$, each for 20 epochs with the same $\eta$. Run B ends with lower loss but a bumpy curve. The teammate concludes: "Small batches find better minima, but my code has a bug."
>
> Find the problems.

> [!check]- Answer & Why
>
> 1. **Leakage.** Test rows influenced $m$ and $s$. Split first, fit on the training rows, then transform every row with the stored values.
> 2. **Unequal update counts.** Run A made $20$ updates and run B made $20 \times 100 = 2000$. This comparison cannot separate batch size from number of steps.
> 3. **Bumps are expected.** A batch of 10 gives a noisy gradient that is right only on average. Bumps alone are not evidence of a bug.
>
> Also, for squared-error linear regression the loss is convex, so there is no "better minimum" for small batches to find. Run A may simply not have arrived yet.

> [!question] Problem 4: Calming the jitter  
> A mini-batch run with $B = 25$ and constant $\eta$ falls quickly, then hovers. You want the gradient noise cut in half. What batch size do you need? What else could reduce the hovering?

> [!check]- Answer & Why  
> Noise scales like $1/\sqrt B$, so halving it needs four times the batch: $B = 100$. Each epoch then has about a quarter as many updates.
>
> You could instead lower $\eta$ or decay it over time. If you decay it, count $t$ across the whole run and do not reset it each epoch.

### Novel Transfer Challenge

> [!question] The courier's delivery-time model  
> A courier company predicts delivery minutes from **distance in metres** (training mean 3000, standard deviation 1500), **number of stops** (mean 3, standard deviation 1) and a **depot code** that equals 7 in every training row. It uses mean squared error.
>
> 1. With raw features and $\eta = 0.01$, the loss becomes `nan`. Why?
> 2. What should happen to the depot code during standardization?
> 3. After standardizing, training gives $v_{\text{dist}} = 6$, $v_{\text{stops}} = 2$ and intercept $c = 25$. What are the raw-unit weights and intercept?
> 4. Traffic patterns slowly change, and new rows arrive in date order. How would you keep the model updated?

> [!check]- Answer & Why  
> **1. Sharp direction.** The curvature along the distance weight is $2 \times \text{average}(x^2) = 2(3000^2 + 1500^2) = 22{,}500{,}000$. The safe step must be below roughly $2 / 22{,}500{,}000 \approx 9 \times 10^{-8}$. A step of $0.01$ is far above that, so the error grows until the numbers overflow.
>
> **2. Constant column.** Its $s$ is 0, so $(x-m)/s$ is undefined. Here, drop it, since it carries no information beyond the intercept in this data.
>
> **3. Map back.**
>
> - $w_{\text{dist}} = 6/1500 = 0.004$ minutes per metre.
> - $w_{\text{stops}} = 2/1 = 2$ minutes per stop.
> - $b = 25 - (0.004 \times 3000 + 2 \times 3) = 7$ minutes.
>
> Check with 4500 m and 4 stops. Scaled: $25 + 6(1) + 2(1) = 33$. Raw: $7 + 18 + 8 = 33$.
>
> **4. Track the drift.** Use mini-batches of recent rows, shuffled within that recent window. Keep $\eta$ from decaying to zero so the weights can still move. Keep $m$ and $s$ fixed between planned refits; if you refit them, use training rows only and convert or retrain the weights to match. Judge the model on later rows it has not trained on.
>
> **Synthesis:** scaling makes a safe and useful step size possible, convexity makes downhill trustworthy, and mini-batches let the model follow new data. None of these alone shows that predictions are good. Held-out data does that.
