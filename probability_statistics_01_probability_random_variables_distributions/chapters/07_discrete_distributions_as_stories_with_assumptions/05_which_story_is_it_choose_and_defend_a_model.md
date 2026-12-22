## Which Story Is It? Choose and Defend a Model

### Advance Organizer

So far you have started with a **story** (a description of how chance works) and computed probabilities from it. This unit runs the other way: you start with data and ask which story could have produced it. Three terms come first.

- A **generating mechanism** is the real process that produces each number, such as "test 20 chips and count the faulty ones."
- A **family** is a named type of probability rule with adjustable settings, such as binomial with settings $n$ and $p$.
- A **diagnostic** is a number or pattern that a story predicts and that you can compare with data.

Here are the earlier tools you need, one sentence each.

| Tool | Refresher |
| --- | --- |
| Arrangements and selections | $\binom{n}{k}$ counts the ways to choose $k$ items when order does not matter. |
| Build a model, then test it | A model assigns probabilities, and observed frequencies can count against it. |
| Binomial | For successes in $n$ independent tries with the same $p$, the mean is $np$ and the variance is $np(1-p)$. |
| Geometric | For the try on which the first success arrives, $P(X=k)=(1-p)^{k-1}p$ and the mean is $1/p$. |
| Poisson | For events in many tiny time slots, each with a small chance, $P(X=k)=e^{-\lambda}\lambda^k/k!$. |

### The four mystery datasets

These are constructed teaching data. Each column records 100 repetitions of some process. A table of how often each value occurred is called a **tally**.

| Value | A | B | C | D |
| --- | --- | --- | --- | --- |
| 0 | 12 | 14 | 45 | 0 |
| 1 | 27 | 26 | 5 | 41 |
| 2 | 28 | 27 | 17 | 23 |
| 3 | 20 | 18 | 5 | 15 |
| 4 | 9 | 10 | 13 | 8 |
| 5 | 3 | 4 | 3 | 5 |
| 6 | 1 | 1 | 8 | 4 |
| 7 | 0 | 0 | 1 | 2 |
| 8 | 0 | 0 | 3 | 1 |
| 9 | 0 | 0 | 0 | 1 |
| **Total** | **100** | **100** | **100** | **100** |

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. Which column looks least like the others?
> 2. Which two columns would be hardest to tell apart?
> 3. Can the numbers alone tell you which process made each column?

> [!check]- Answer & Why
>
> 1. C is a strong choice: it has many zeros and jumps up and down. D also differs because it never shows 0.
> 2. A and B are nearly twins.
> 3. No. The numbers can make some stories hard to believe, but different processes can produce nearly the same tally.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Compute two summaries (worked)

Columns A, B and C each have a mean of exactly 2. For A:

$$
\text{mean}=\frac{0(12)+1(27)+2(28)+3(20)+4(9)+5(3)+6(1)}{100}=\frac{200}{100}=2
$$

**Variance** is the average squared distance from the mean, so weight each squared distance by its tally.

| Value $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $(x-2)^2$ | 4 | 1 | 0 | 1 | 4 | 9 | 16 |
| Tally in A | 12 | 27 | 28 | 20 | 9 | 3 | 1 |
| Product | 48 | 27 | 0 | 20 | 36 | 27 | 16 |

The products add to 174, so the variance is $174/100=1.74$. The same steps give 1.92 for B and 5.30 for C.

The means match, but C is far more spread out. That is a clue about its mechanism.

#### Step 2: Reveal the stories

| Column | What one number records |
| --- | --- |
| A | Faulty chips among 20 tested from a very large production run |
| B | Support messages arriving in one 10-minute window |
| C | Customers entering a café in one 1-minute window |
| D | The attempt on which a device first connects |

A story suggests a **candidate** family. You must then examine each assumption the family makes.

#### Step 3: Audit and reject a candidate (worked: column C)

**Candidate:** Poisson with $\lambda=2$. The reason to try it is that C counts arrivals in equal time windows with no set maximum.

| Assumption | Evidence or doubt |
| --- | --- |
| The arrival rate is steady | Unknown, because the tally does not show when each window happened. |
| Arrivals come one at a time, not in clumps | Doubtful. Friends often enter together, and the counts 2, 4, 6 and 8 spike above their odd neighbors. |
| One arrival does not change the chance of another | Doubtful for the same reason: one friend entering makes another very likely. |

**Test the variance.** For Poisson, mean and variance are both $\lambda$. To see why, start with a binomial having $np=\lambda$. Its variance is $np(1-p)=\lambda(1-p)$, which approaches $\lambda$ as $p$ becomes tiny. C has mean 2 but variance 5.30.

**Test the zeros.** Poisson predicts $P(0)=e^{-2}\approx0.135$, or about 13.5 empty windows out of 100. C has 45.

**Is that just luck?** If the story were true, the number of empty windows in 100 separate windows would be binomial with $n=100$ and $p=0.135$. Its standard deviation (typical distance from the mean) is

$$
\sqrt{100(0.135)(0.865)}\approx3.4
$$

The gap is $45-13.5=31.5$, about nine standard deviations.

**Verdict:** reject this Poisson model. Group arrivals are a plausible explanation, which you could check by recording group sizes.

#### Step 4: A small-batch inspection (worked)

A box holds 10 parts, and 3 are faulty. You test 4 **without replacement**, meaning a tested part does not go back. Let $X$ be the number of faulty parts you find.

A binomial with $n=4$ and $p=0.3$ looks tempting. But after a faulty first part, the next chance of a fault is $2/9$. After a good first part, it is $3/9$. The tries are not independent.

So count directly. There are $\binom{10}{4}=210$ equally likely selections. To get $k$ faulty parts, choose $k$ of the 3 faulty and $4-k$ of the 7 good.

| $k$ | Count | Exact probability | Binomial $(4, 0.3)$ |
| --- | --- | --- | --- |
| 0 | $1\times35=35$ | 0.167 | 0.240 |
| 1 | $3\times35=105$ | 0.500 | 0.412 |
| 2 | $3\times21=63$ | 0.300 | 0.265 |
| 3 | $1\times7=7$ | 0.033 | 0.076 |
| 4 | impossible | 0 | 0.008 |

Both have mean $4(0.3)=1.2$. The exact variance is 0.56, while the binomial variance is 0.84. **A matching mean can hide a wrong model.**

Now use a box of 1,000 parts with 300 faulty, and test 4:

$$
P(X=0)=\frac{700}{1000}\cdot\frac{699}{999}\cdot\frac{698}{998}\cdot\frac{697}{997}\approx0.2395
$$

The binomial gives $0.7^4=0.2401$. Removing a few parts from a large box barely changes the fraction left. Here the binomial is a good **approximation**, although the draws are still not exactly independent. A common rule of thumb allows this when the sample is at most about one tenth of the batch. How close is close enough depends on the decision you are making.

#### Step 5: Your turn (faded: column D)

**Candidate:** geometric, because D records the try on which the first success arrives. It assumes each try has the same chance $p$ and that tries are independent.

A useful diagnostic is this: among the runs still waiting, the fraction that succeeds on the next try should stay about the same.

| Try | Still waiting before it | Succeed on it | Fraction |
| --- | --- | --- | --- |
| 1 | 100 | 41 | 0.41 |
| 2 | 59 | 23 | 0.39 |
| 3 | ? | 15 | ? |
| 4 | ? | 8 | ? |

> [!question] Complete the audit  
> Fill in the four missing values. Then state what the pattern supports and what it does not prove.

> [!check]- Answer & Why  
> Try 3 has $59-23=36$ still waiting, so the fraction is $15/36\approx0.42$. Try 4 has $36-15=21$, so the fraction is $8/21\approx0.38$.
>
> The fractions stay near 0.4, which fits a constant chance of success. This is the memorylessness idea seen in data.
>
> It does not prove independent tries. For example, you would still want to know whether one device made all the attempts, or whether a long run of failures changed how it behaved.
>
> Note that $p$ can be estimated as $1/\text{mean}=1/2.44\approx0.41$. The model's mean then matches automatically, so that match is not extra evidence.

#### Step 6: The general rule

```mermaid
flowchart TD
    Q{"What does one number record?"}
    Q -->|"Successes in a set number of tries"| S{"Drawn without replacement from a small batch?"}
    Q -->|"Try of the first success"| G["Candidate: geometric"]
    Q -->|"Events in a window, no set maximum"| P["Candidate: Poisson"]
    S -->|"Yes"| E["Count selections exactly"]
    S -->|"No"| B["Candidate: binomial"]
    G --> A["Audit every assumption"]
    P --> A
    B --> A
    A --> T{"Data contradict the model by more than luck?"}
    T -->|"Yes"| R["Reject and look for the broken assumption"]
    T -->|"No"| K["Keep provisionally, not proven"]
```

| Family | Assumptions to defend | Diagnostics |
| --- | --- | --- |
| Binomial | Set $n$, two outcomes per try, same $p$, independent tries | Values 0 to $n$; variance $=\text{mean}\times(1-p)$ |
| Geometric | Two outcomes per try, same $p$, independent tries, stop at first success | Values 1, 2, 3, …; steady success fraction among those waiting |
| Poisson | Steady rate, no clumps, independent arrivals | Values 0, 1, 2, …; variance near the mean |

**Invariant rule:** choose a candidate from the mechanism, test its predictions against data, and keep "not rejected" separate from "proven."

### First-Principles Mechanism & Misconceptions

#### Why clumps widen the spread

Suppose groups arrive as Poisson with mean 1 per window, and every group is a pair. The customer count is $X=2G$, where $G$ is the number of groups.

$$
E[X]=2(1)=2,\qquad \text{Var}(X)=2^2(1)=4
$$

The variance is twice the mean because people no longer arrive separately. One random event moves the count by two. Such a model also never gives an odd count, so the real café must include some other group sizes.

#### Why a shared cause also widens the spread

Imagine each batch of 20 chips comes from either a good day ($p=0.05$) or a bad day ($p=0.15$), with equal chances. Within a day, chips are independent.

> [!question] Predict, then run  
> Both processes below average 2 faulty chips. Will their variances match?

```python
import random

def count_successes(n, p):
    hits = 0
    for _ in range(n):
        if random.random() < p:
            hits = hits + 1
    return hits

def mean_and_variance(values):
    mean = sum(values) / len(values)
    total = 0
    for x in values:
        total = total + (x - mean) ** 2
    return mean, total / len(values)

random.seed(1)
steady = []
mixed = []
for _ in range(100000):
    steady.append(count_successes(20, 0.10))
    p_today = random.choice([0.05, 0.15])   # one rate for the whole batch
    mixed.append(count_successes(20, p_today))

print(mean_and_variance(steady))
print(mean_and_variance(mixed))
```

> [!check]- Answer & Why  
> No. Both means will be close to 2. The steady variance will be close to 1.8, and the mixed variance close to 2.75.
>
> The extra spread comes from the day changing. Good days center at 1 and bad days at 3. The average spread within a day is 1.75, and the day centers add $1^2=1$ more.
>
> The chips are independent *inside* a day but dependent *overall*: finding one faulty chip makes a bad day more likely, which raises the chance for the others.

#### Misconception 1: "The shape picks the distribution"

**Predict:** A looks like a textbook Poisson shape. Does that make it Poisson?

**Refute:** Compare the two candidates for one observed value of 2.

- Binomial $(20, 0.1)$ gives probability 0.285.
- Poisson $(2)$ gives probability 0.271.

The ratio is only about 1.05. If the 100 repetitions are independent under each model, you can multiply the ratios for all 100 values. For column A, a computer calculation gives about **1.6 to 1** in favor of binomial. That is weak evidence.

**Repair:** use the mechanism. A has exactly 20 tested chips, so 21 faults is impossible. Binomial respects that limit, while Poisson gives it a tiny positive probability. Poisson can still be a useful approximation here without being the literal story.

#### Misconception 2: "A close histogram shows the assumptions hold"

**Predict:** B fits Poisson well. Does this show that its rate was steady?

**Refute:** Take B's 100 counts and suppose they occurred in order from smallest to largest, with every quiet window early and every busy window late. The tally and histogram are unchanged, yet the steady-rate story is clearly doubtful. A tally throws away time order.

**Repair:** plot or list the counts in time order, and ask about shared causes such as outages that trigger many messages.

#### The hidden inversion and base rate

"This data is likely if the model is true" is different from "the model is likely given this data."

Here is a hypothetical set of 1,000 message streams. Only 200 truly meet the Poisson assumptions. A visual fit check passes 90% of those and 30% of the other 800.

| Stream type | Total | Pass the check |
| --- | --- | --- |
| Meets assumptions | 200 | 180 |
| Does not | 800 | 240 |
| **All** | **1,000** | **420** |

Although $P(\text{pass}\mid\text{meets})=0.90$, we get

$$
P(\text{meets}\mid\text{pass})=180/420\approx0.43
$$

Reading 90% as the answer reverses the condition. It also ignores the **base rate**, the share that met the assumptions before any check.

#### Boundary conditions

- **Small samples give weak tests.** Even truly Poisson data will rarely have variance exactly equal to its mean. With 100 windows and a mean near 2, variance divided by mean commonly lands around 0.7 to 1.3. A's 0.87 and B's 0.96 are unremarkable, while C's 2.65 is far outside.
- **One diagnostic is not a full audit.** Variance near the mean can occur in data that are not Poisson.
- **Impossible values are decisive.** If the data are recorded correctly, one value outside a model's possible values defeats that exact model.
- **Useful is different from true.** An approximation may be accurate enough for one question and too rough for another, especially one about rare large counts.

### Contrasting Cases

| Story | Choice | What decides it |
| --- | --- | --- |
| Count sixes in 12 die rolls | Binomial | Set number of tries; same chance; independent rolls |
| Count rolls until the first six | Geometric | The number of tries is the random quantity |
| Count aces in 5 cards dealt from 52 | Exact selection count; binomial is a possible approximation | No replacement; 5 of 52 is just under one tenth |
| **Non-example:** draw cards without replacement until the first ace | Not geometric | The chance changes: $4/52$, then $4/51$ after a non-ace |
| **Non-example:** count café customers who arrive in groups | Not simple Poisson | Arrivals are clumped |

### Exit Check (Unassisted Production)

Answer without looking back. Write your reasoning before opening each key.

> [!question] 1. Mechanism recall  
> Why can arrivals in pairs make the variance larger than the mean? Use $X=2G$ with $G$ Poisson with mean 3.

> [!check]- Answer & Why  
> The mean is $2(3)=6$. The variance is $2^2(3)=12$. Doubling the values doubles the mean but multiplies the variance by four, because variance uses squared distances. In the story, two arrivals are tied to one cause.

> [!question] 2. Discrimination  
> A box has 8 parts, 2 of them faulty, and you test 3 without replacement. Find the exact probability of no faults. Compare it with the binomial value, and say whether you would use the binomial.

> [!check]- Answer & Why  
> Exact: $\binom{6}{3}/\binom{8}{3}=20/56\approx0.357$. Binomial: $(0.75)^3\approx0.422$.
>
> Do not use it here. You remove 3 of 8 parts, so each result noticeably changes what remains. The sample is far above the one-tenth rule of thumb.

> [!question] 3. Novel transfer  
> A library counts books returned in 50 five-minute windows.
>
| Returns | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Windows | 24 | 3 | 7 | 6 | 10 |
>
> Test a Poisson model. Find the mean, variance and expected number of zero windows, using $e^{-1.5}\approx0.223$. Judge the zeros against luck and give a verdict on each assumption.

> [!check]- Answer & Why  
> Mean: $(3+14+18+40)/50=1.5$.
>
> Variance: $[24(2.25)+3(0.25)+7(0.25)+6(2.25)+10(6.25)]/50=132.5/50=2.65$.
>
> Expected zeros: $50(0.223)\approx11.2$, but there are 24. The standard deviation of the zero count is $\sqrt{50(0.223)(0.777)}\approx2.9$, so the gap is over four standard deviations. **Reject** the Poisson model.
>
> - Steady rate: unknown without time order, and changing rates could explain the extra spread.
> - No clumps: doubtful, since one person may return several books.
> - Independent arrivals: doubtful for the same reason.
>
> The data reject the model but do not tell you which explanation is correct.

> [!question] 4. Defend a model  
> You count how many of the next 30 people in a lunch line belong to your class. Classmates often queue together. Name a candidate family, assess each assumption, and say what data would count against it.

> [!check]- Answer & Why  
> A starting candidate is binomial.
>
> - Set $n$: supported, since you count 30 people, assuming the line has that many.
> - Two outcomes: supported, since each person is in your class or not.
> - Same $p$: doubtful if different classes reach lunch at different times.
> - Independence: doubtful because classmates queue together.
>
> Over many comparable lines, variance well above $30p(1-p)$, by more than luck would explain, would count against it. So would long blocks of classmates far more often than the model predicts. From the story alone, I would not trust the binomial model without that check.

> [!question] 5. Direction of conditioning  
> A fit check passes 95% of streams that meet a model's assumptions and 40% of those that do not. Only 10% of streams meet them. A stream passes. What is the chance it meets the assumptions?

> [!check]- Answer & Why  
> Out of 1,000 streams, 100 meet the assumptions and 95 of them pass. The other 900 include 360 that pass. The answer is $95/(95+360)=95/455\approx0.21$.
>
> The answer is not 95%, because that is the chance of passing *given* the assumptions hold. Most passing streams come from the much larger group that does not meet them.

> [!question] 6. Spiral link: examples and counterexamples  
> A student says, "Ten datasets matched my model, so it is always right. And any surprising result disproves it." Correct both claims.

> [!check]- Answer & Why  
> Matching examples support a model but do not establish an "always" claim. A surprising result is also not automatically a disproof, because chance produces unusual results.
>
> An impossible, correctly recorded value defeats the exact model. A possible but highly unlikely pattern is evidence against it, with strength depending on how unlikely it is compared with rival explanations.

### Retention Anchors

**Primitives**

- Mechanism: how one number is produced.
- Audit: give evidence or doubt for every assumption.
- Diagnostics: possible values, mean, variance, tally pattern, and time order when available.

**Causal edges**

- Arrivals in clumps → spread above the simple Poisson prediction.
- A shared changing rate → overall dependence and extra spread.
- Sampling without replacement → each result changes what remains.
- Small sample from a large batch → little change per draw → binomial is a good approximation.

**Refuted misconceptions**

- Shape does not identify a mechanism.
- A close histogram does not verify assumptions.
- $P(\text{fit}\mid\text{model})$ is not $P(\text{model}\mid\text{fit})$, and base rates matter.
- A matching mean does not establish independence or the right spread.

**One sentence to keep:** a model can survive a test without being proven, so say what supports it, what remains doubtful and what would make you reject it.
