## Chapter 7 Synthesis: Discrete Distributions as Stories With Assumptions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Bernoulli trial: success or not, with probability p"]
    T --> A{"Same p and independent trials?"}
    A -->|"Yes: fix n, count successes"| B["Binomial: path count x one path probability"]
    A -->|"Yes: repeat until first success"| G["Geometric: failures, then one success"]
    A -->|"No or doubtful"| X["Audit: changing p, shared causes, no replacement"]

    B --> I["Write the count as a sum of indicators"]
    I -->|"add probabilities: independence not needed"| M["Mean = np"]
    I -->|"independence lets variances add"| V["Variance = np(1-p)"]

    G --> TL["P(X > k) = (1-p)^k"]
    B -.->|"zero successes in k trials"| TL
    TL --> ML["Memorylessness: a fresh future after failures"]
    ML --> E["First-step equation gives mean wait 1/p"]

    B -->|"n large, p small, np = lambda"| P["Poisson: rare events in a window"]
    R["One at a time, independent stretches, constant rate"] --> P
    P --> PV["Mean = variance = lambda"]

    V --> D{"Does the data spread match?"}
    PV --> D
    D -->|"No: for example, clumps"| X
    D -->|"Yes"| S["Model survives this check, but is not proven"]
```

**The thread running through the chapter:** first ask how the number is produced, then check the assumptions, and only then pick a formula.

### Side-by-Side Discrimination Table

**The three stories**

|  | Binomial | Geometric | Poisson |
| --- | --- | --- | --- |
| **Question** | How many successes in $n$ tries? | Which try gives the first success? | How many events in this window? |
| **Fixed in advance** | Number of tries | Stop at first success | Length of window |
| **Possible values** | $0, 1, \dots, n$ | $1, 2, 3, \dots$ | $0, 1, 2, \dots$ |
| **Parameter** | $n, p$ | $p$ | $\lambda$ |
| **Mean** | $np$ | $1/p$ | $\lambda$ |
| **Variance** | $np(1-p)$ | Not derived in this chapter | $\lambda$ |
| **Typical failure** | Small batch without replacement, shared causes | Learning, fatigue, hidden outage, retry cap | Bursts, changing or mixed rates |

**Pairs that are easy to confuse**

| Confusion | How to tell them apart |
| --- | --- |
| Binomial vs. geometric | Is the number of **tries** fixed (binomial) or random (geometric)? |
| Binomial vs. Poisson | Poisson has no natural ceiling. It approximates a binomial when $n$ is large and $p$ is small. |
| Same $p$ vs. independent | Equal individual chances do not stop outcomes from moving together. |
| Mean rule vs. variance rule | Means of indicators always add. Variances add under independence, but not automatically otherwise. |
| Tries $X$ vs. failures $Y$ | $Y = X - 1$, so $E[Y] = 1/p - 1$. |
| Memorylessness vs. "I'm due" | Under the geometric model, past failures change nothing. With a hidden cause, they can make success **less** likely. |
| Good fit vs. correct model | A matching histogram or mean supports a model but does not verify how the data were produced. |

### Interleaved Practice Set

Before calculating, say which story you are using and why.

> [!question] 1. The sales calls  
> Each call ends in a sale with probability $0.2$, independently of the other calls.
>
> a) What is the chance the first 5 calls all fail?  
> b) Given that they did, what is the chance the **next** 5 also all fail?  
> c) In 5 calls, what is the chance of at least 2 sales?  
> d) In 10 calls, what are the mean and standard deviation of the number of sales?

> [!check]- Answer & Why  
> **a)** This is a geometric tail: $P(X>5) = 0.8^5 \approx 0.328$.
>
> **b)** Also $\approx 0.328$. Under constant $p$ and independence, the process is memoryless.
>
> **c)** The number of tries is fixed, so use the binomial and its complement:
>
> - $P(0) = 0.8^5 = 0.32768$
> - $P(1) = 5(0.2)(0.8^4) = 0.4096$
> - $P(\ge 2) = 1 - 0.32768 - 0.4096 \approx 0.263$
>
> **d)** Mean $= 10(0.2) = 2$. Variance $= 10(0.2)(0.8) = 1.6$, so the standard deviation is $\sqrt{1.6} \approx 1.26$.
>
> **Why it matters:** one set of calls supports two different questions. "How long until?" and "how many out of?" need different models.

> [!question] 2. The chip factory  
> A shift makes 600 chips. Assume each is defective with probability $0.005$, independently.
>
> a) Estimate the chance of at least 2 defective chips in a shift.  
> b) Records from many shifts show a mean of about 3 defects but a variance of about 11. What do you conclude?

> [!check]- Answer & Why  
> **a)** The exact model is binomial. Since $n$ is large and $p$ is small, Poisson with $\lambda = np = 3$ is a good approximation:
>
> $$
> P(X\ge 2) = 1 - e^{-3}(1+3) \approx 0.801
> $$
>
> The exact binomial answer is about $0.802$.
>
> **b)** The model predicts a variance of $600(0.005)(0.995) \approx 2.99$, or about 3 under Poisson. A variance near 11 is far larger, even though the mean matches.
>
> A likely explanation is a defect rate that differs between shifts, or a shared cause that makes defects cluster. The data alone do not say which. Check the time order, machines and material batches.
>
> **Why it matters:** the mean can look right while the probabilities of unusually good or bad shifts are badly wrong.

> [!question] 3. The small box  
> A box holds 10 parts, 3 of them defective. You inspect 4 **without replacement**.
>
> a) Find the chance of seeing no defective parts.  
> b) What is the expected number of defective parts you see?  
> c) Can you use $np(1-p)$ for the variance?  
> d) What changes if the box holds 10,000 parts, 3,000 of them defective?

> [!check]- Answer & Why  
> **a)** The chance changes after each draw, so multiply along the path:
>
> $$
> \frac{7}{10}\cdot\frac{6}{9}\cdot\frac{5}{8}\cdot\frac{4}{7} = \frac{1}{6} \approx 0.167
> $$
>
> The binomial formula would give $0.7^4 \approx 0.240$, which is a large error.
>
> **b)** $4(0.3) = 1.2$. Each draw, viewed before any results are known, has a $0.3$ chance of being defective, and indicator means add even with dependence.
>
> **c)** No. The draws are dependent. Finding a defective part makes another one less likely, so the spread is **smaller** than $4(0.3)(0.7) = 0.84$.
>
> **d)** Each draw barely changes what remains, so binomial is now a good approximation: the chance of no defective parts is about $0.240$.

> [!question] 4. Retry, then give up  
> A request succeeds on each try with probability $0.6$, independently. The system stops after success or after **3 tries**.
>
> a) What is the chance a request fails completely?  
> b) What is the expected number of tries made?  
> c) For 200 independent requests, find the mean and standard deviation of the number that fail completely.  
> d) Would a server outage affect your answer to c)?

> [!check]- Answer & Why  
> **a)** All three tries fail: $0.4^3 = 0.064$.
>
> **b)** The cap means the number of tries is not geometric. List the cases:
>
| Tries made | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Probability | $0.6$ | $0.4(0.6)=0.24$ | $0.4^2=0.16$ |
>
> The expected value is $1(0.6) + 2(0.24) + 3(0.16) = 1.56$. This is below the uncapped $1/0.6 \approx 1.67$.
>
> **c)** Each request is now one Bernoulli trial where "success" means **total failure**. The count is binomial:
>
> - Mean $= 200(0.064) = 12.8$
> - Standard deviation $= \sqrt{200(0.064)(0.936)} \approx 3.46$
>
> **d)** Yes. An outage is a shared cause that makes many requests fail together. Independence breaks, so the binomial spread no longer applies and will likely understate the risk of a very bad batch.

### Novel Transfer Challenge

> [!question] The meteor camera  
> A night-sky camera records meteors. Assume they arrive one at a time, independently, at a constant average of **6 per hour**. Software splits each hour into six 10-minute blocks and marks each block "active" if it contains **at least one** meteor.
>
> a) What is the chance a given block is active?  
> b) Find the mean and standard deviation of the number of active blocks in an hour. Why is the mean not 6?  
> c) Counting from the start, what is the expected number of the first active block?  
> d) Find the chance that the first 3 blocks are all empty in **two different ways**.  
> e) On a real night, clouds drift over for long stretches. After 3 empty blocks, a student says, "An active block is due." Respond.

> [!check]- Answer & Why  
> **a)** Start with Poisson. A 10-minute block has $\lambda = 6 \times \tfrac{1}{6} = 1$, so
>
> $$
> p = 1 - e^{-1} \approx 0.632
> $$
>
> **b)** Each block is now a Bernoulli trial. The blocks do not overlap, so they are independent, and they share the same $p$. The number of active blocks is Binomial$(6, 0.632)$.
>
> - Mean $= 6(0.632) \approx 3.79$
> - Standard deviation $= \sqrt{6(0.632)(0.368)} \approx 1.18$
>
> The mean is below 6 because a block with three meteors still counts as **one** active block. The software counts blocks, not meteors.
>
> **c)** The first active block follows a geometric model, so the mean is $1/p \approx 1.58$. This assumes watching continues until an active block appears, even past one hour.
>
> **d)**
>
> - Geometric tail: $(1-p)^3 = (e^{-1})^3 = e^{-3} \approx 0.050$
> - Poisson over 30 minutes: $\lambda = 3$, so $P(0) = e^{-3} \approx 0.050$
>
> The two stories agree because they describe the same event.
>
> **e)** Under the original assumptions, the next block still has a $0.632$ chance of being active. Nothing is ever "due."
>
> With drifting clouds, the assumptions fail. The **recorded** rate is no longer constant, and neighboring blocks are linked. Three empty blocks are evidence that clouds may be present, which would make the next block **less** likely to be active. How much less depends on how often clouds occur and how long they stay.
>
> **What would test the model:** compare the results with a cloud-cover log, and check whether empty blocks cluster in time more than the independent model predicts.

**Final self-check.** For any new problem, can you say what one number counts, what is fixed, which assumption is weakest, and what evidence would make you drop the model?
