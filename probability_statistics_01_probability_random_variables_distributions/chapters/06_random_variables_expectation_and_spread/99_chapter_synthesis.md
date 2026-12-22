## Chapter 6 Synthesis: Random Variables, Expectation and Spread

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Chance model: outcomes and their weights"] --> RV["Random variable: rule from outcome to number"]
    RV --> PMF["PMF: lump of probability at each value"]
    PMF -->|"accumulate from the left"| CDF["CDF: probability up to and including x"]
    PMF -->|"weight values and add"| EV["Expectation: balance point"]
    PMF -->|"transform values, keep weights"| GX["Expectation of g of X"]
    EV --> LIN["Linearity: expected sum = sum of expectations"]
    LIN -->|"count = sum of indicators"| IND["Expected count = sum of chances"]
    EV -->|"measure distance from it"| VAR["Variance: average squared deviation"]
    GX -->|"choose g = squared deviation"| VAR
    VAR -->|"square root"| SD["Standard deviation: original units"]
    RV -->|"two rules on the same outcomes"| JT["Joint table: weights on pairs"]
    JT -->|"row and column totals"| PMF
    JT --> VS["Variance of a sum: depends on co-movement"]
    VAR --> VS
    VS -->|"independent trials: variances add"| SM["SD of sample mean = sigma / root n"]
    LIN -->|"mean of sample mean = mu"| SM
    SM --> LLN["Law of large numbers: averages settle near the expectation"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| $X$ vs $x$ | You mean the rule | You mean one particular value | Solving for $X$ as if it were one unknown number |
| PMF $p(x)$ vs CDF $F(x)$ | The question says "exactly" | The question says "at most" or asks about a range | Reading a running total as a single lump |
| $<$ vs $\le$ | The endpoint is excluded | The endpoint is included | Losing or double-counting the lump at the endpoint |
| $E[X]$ vs most likely value | You want the long-run average | You want the value with the tallest PMF bar | Forecasting that one play will give $E[X]$ |
| $E[g(X)]$ vs $g(E[X])$ | You want the average cost, score or time | Safe as a shortcut when $g(x)=ax+b$ | Plugging the mean into a cap, square or threshold |
| Expected count vs $P(\text{at least one})$ | You want the average number of events | You want the chance that any event happens | Treating a sum of chances as the "any" chance |
| Variance vs SD | You are combining independent spreads | You are describing spread in original units | Adding SDs directly |
| $E[X+Y]$ vs $\text{Var}(X+Y)$ | Means always add | Variances add under independence | Carrying "no independence needed" over to variance |
| $2X$ vs $X_1+X_2$ | One result is doubled | Two separate results are added | Assuming equal means imply equal spread |
| Sample total vs sample mean | You track the accumulated amount | You track the amount per trial | Expecting the total's gap to shrink because the mean's does |

### Interleaved Practice Set

> [!question] 1. The capped prize  
> A spinner gives a number $X$ with this CDF at its only possible values: $F(0)=0.4$, $F(1)=0.7$, $F(2)=0.9$, $F(6)=1$.
>
> You pay ₱12 to play and receive ₱10 per point, but only up to 3 points.
>
> 1. Find $P(0<X\le 2)$ and $P(X<2)$.
> 2. Find $E[X]$.
> 3. Find the expected net result per play.
> 4. A friend says, "The average spin is above 1.2, so the game makes money." Is the friend right?

> [!check]- Answer & Why  
> **PMF first.** The jumps of the CDF give $p(0)=0.4$, $p(1)=0.3$, $p(2)=0.2$, $p(6)=0.1$.
>
> 1. $P(0<X\le 2)=F(2)-F(0)=0.5$. $P(X<2)=F(1)=0.7$, because the lump at 2 is excluded.
> 2. $E[X]=0(0.4)+1(0.3)+2(0.2)+6(0.1)=1.3$.
> 3. $E[\min(X,3)]=0+0.3+0.4+3(0.1)=1.0$. The expected net is $10(1.0)-12=-₱2$.
> 4. No. Plugging in the mean gives $10(1.3)-12=+₱1$, which even has the wrong sign. The cap cuts the rare 6 down to 3, so you must apply the cap to each value **before** averaging. The last step, multiplying by 10 and subtracting 12, is linear and safe.

> [!question] 2. Two backup jobs  
> Each of two backup jobs fails with probability 0.1. Let $N$ be the number of failures. Compare:
>
> - **Model A:** the failures are independent.
> - **Model B:** a shared power supply makes both fail together or both succeed.
>
> For each model, find $E[N]$, $\text{Var}(N)$ and $P(N\ge 1)$. A ₱500 penalty applies only if **both** fail. What is the expected penalty?

> [!check]- Answer & Why
>
|  | Model A | Model B |
| --- | --- | --- |
| $P(N=0), P(N=1), P(N=2)$ | $0.81, 0.18, 0.01$ | $0.90, 0, 0.10$ |
| $E[N]$ | $0.2$ | $0.2$ |
| $\text{Var}(N)$ | $0.18$ | $0.36$ |
| $P(N\ge 1)$ | $0.19$ | $0.10$ |
| Expected penalty | ₱5 | ₱50 |
>
> **Why:** each job's indicator has expectation 0.1, so linearity gives 0.2 in both models. Variances add $(0.09+0.09)$ only in Model A. In Model B, the jobs move together, so the spread is larger.
>
> The shared cause lowers the chance of **some** failure but makes the costly **double** failure ten times as likely. The mean alone cannot show this.

> [!question] 3. The patient player  
> A game's net result $W$ is $+₱18$ with probability 0.1 and $-₱2$ with probability 0.9. Plays are independent.
>
> 1. Find $E[W]$ and $\text{SD}(W)$.
> 2. Compare doubling the stake on one play $(2W)$ with playing twice $(W_1+W_2)$.
> 3. For 36 plays and for 3600 plays, find the SD of the average and of the total.
> 4. After 20 straight losses, is a win due?

> [!check]- Answer & Why
>
> 1. $E[W]=18(0.1)-2(0.9)=0$. $\text{Var}(W)=324(0.1)+4(0.9)=36$, so the SD is ₱6.
> 2. Both have mean 0. $\text{Var}(2W)=4(36)=144$, so the SD is ₱12. $\text{Var}(W_1+W_2)=36+36=72$, so the SD is about ₱8.49. Separate independent plays can partly offset each other, while one doubled play cannot.
>
| Plays | SD of average $(6/\sqrt n)$ | SD of total $(6\sqrt n)$ |
| --- | --- | --- |
| 36 | ₱1 | ₱36 |
| 3600 | ₱0.10 | ₱360 |
>
> 4. No. Independence means the next win chance is still 0.1. A run of 20 losses has probability $0.9^{20}\approx 0.12$ for a given block of 20 plays, so it is not very unusual. Later plays dilute its effect on the average without repaying it.

### Novel Transfer Challenge

> [!question] Pooled build testing  
> A team checks software builds in batches of 4. One combined test runs first. If it passes, all 4 builds are cleared. If it fails, each of the 4 is then tested alone. Assume the combined test is perfectly accurate and each build is broken independently with probability 0.1.
>
> Let $T$ be the number of tests used on one batch.
>
> 1. Give the PMF of $T$ and find $E[T]$. Is pooling better on average than testing all 4 alone?
> 2. There are 25 independent batches. Find the expected total number of tests and its SD.
> 3. Now suppose the 4 builds **within** a batch always break together, still with probability 0.1. What happens to $E[T]$?
> 4. A colleague computes: "A batch has 0.4 broken builds on average, which is less than 1, so a batch usually needs just 1 test, and $E[T]=1$." Find the error.

> [!check]- Answer & Why
>
> 1. All 4 pass with probability $0.9^4=0.6561$. So $P(T=1)=0.6561$ and $P(T=5)=0.3439$.
>
>    $E[T]=1(0.6561)+5(0.3439)=2.3756$. This beats 4 individual tests on average, although an unlucky batch uses 5.
> 2. Linearity gives $25(2.3756)=59.39$ tests, compared with 100 individual tests.
>
>    Write $T=1+4I$, where $I$ indicates a failed batch. Then $\text{Var}(T)=16(0.3439)(0.6561)\approx 3.610$. Independent batches let variances add: $\text{Var}(\text{total})\approx 90.25$, so the SD is about 9.50 tests.
> 3. A batch now fails with probability 0.1, so $E[T]=1(0.9)+5(0.1)=1.4$. Each build's own chance of being broken is unchanged, but the breakages cluster into fewer batches, so pooling saves more. Dependence changes the result here because $T$ depends on whether **at least one** build is broken.
> 4. An expected count of 0.4 is not the chance of at least one, which is 0.3439. "Usually 1 test" is true under the independent model, but the most likely value is not the expectation. The rare-looking 5-test case happens often enough to raise $E[T]$ to 2.3756.
