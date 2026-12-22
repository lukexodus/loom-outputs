## Chapter 8 Synthesis: Continuous Distributions, the Normal and Model Defense

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Histogram: share in each bin"] -->|"share ÷ width, narrow the bins"| D["Density: height is a rate"]
    D -->|"collect area from the left"| F["CDF: area so far"]
    F -->|"subtract two values"| P["Probability of an interval"]

    D -->|"flat from a to b"| U["Uniform model"]
    K["Poisson: no arrivals by time t"] -->|"still waiting at t"| E["Exponential model"]
    D -->|"decaying curve"| E

    U -->|"add or average many independent terms"| C["Central Limit Theorem"]
    E -->|"add or average many independent terms"| C
    C -->|"sums and means become roughly bell-shaped"| N["Normal model"]
    D -->|"symmetric bell"| N
    N -->|"standardize"| Z["z-score, then left area"]

    U --> P
    E --> P
    Z --> P

    P --> M["Written model: question, inputs, assumptions, calculation"]
    M -->|"is the calculation right?"| S["Simulation check"]
    M -->|"what if an assumption is wrong?"| T["Stress test"]
    S --> A["Defended answer"]
    T --> A
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **Density height** vs **probability** | Describing how tightly values pack near a point | Asking for the chance of a range | You read a height such as 3 as a "300% chance" |
| **Density** $f$ vs **CDF** $F$ | You need the shape, or an area to slice | You need "at most", "between" or a percentile | You subtract heights when you should subtract areas |
| **Uniform** vs **exponential** | Equal-width ranges inside fixed limits are equally likely | Waiting for an event with a constant rate and no upper limit | You invent a hard deadline, or assume flatness without evidence |
| **Exponential** vs **Poisson** | The random thing is the *time* to the next arrival | The random thing is the *number* of arrivals in a set time | You answer "how long" with a count model, or the reverse |
| **Raw values** vs **sums or means** | Asking about one item | Asking about a total or average of many comparable items | You use a bell for one skewed item because $n$ is large |
| **SD of a sum** $\sigma\sqrt{n}$ vs **SD of a mean** $\sigma/\sqrt{n}$ | The question is about a total | The question is about an average | Your z-score is off by a factor of $n$ in the spread |
| **Half-step** vs **no half-step** | A normal curve approximates whole-number counts | The total is already continuous | You shift a boundary that needs no shift, or miss half a bar |
| $P(\text{alarm} \mid \text{healthy})$ vs $P(\text{healthy} \mid \text{alarm})$ | Judging how often healthy items trigger alerts | Judging what an alert in hand means | You ignore the base rate |
| **Simulation check** vs **stress test** | Testing that the calculation matches the story | Testing how much the answer depends on the story | You treat agreement between code and formula as proof about reality |

### Interleaved Practice Set

Try each one before opening the answer. First decide *which tool applies*, then compute.

> [!question] Problem 1: The overheating alert  
> Healthy machines have temperatures that are Normal with mean 70 and SD 4. Faulty machines are Normal with mean 82 and SD 4. An alarm sounds above 78, and 1% of machines are faulty.
>
> An alarm sounds. What is the chance that the machine is faulty? Use $\Phi(1) = 0.8413$ and $\Phi(2) = 0.9772$.

> [!check]- Answer & Why  
> **Standardize the threshold for each group.**
>
> - Healthy: $z = (78-70)/4 = 2$, so $P(\text{alarm} \mid \text{healthy}) = 1 - 0.9772 = 0.0228$.
> - Faulty: $z = (78-82)/4 = -1$, so $P(\text{alarm} \mid \text{faulty}) = \Phi(1) = 0.8413$.
>
> **Bring in the base rate.**
>
> $$
> P(\text{faulty} \mid \text{alarm}) = \frac{0.01 \times 0.8413}{0.01 \times 0.8413 + 0.99 \times 0.0228} \approx 0.27
> $$
>
> **Why:** The alarm catches most faulty machines, but healthy machines are far more common. About 73% of alarms are false under this model.

> [!question] Problem 2: Accept or reject the model  
> For each story, say whether the proposed model is reasonable and why.
>
> - **A.** Time to the next website visitor during a steady hour with independent visits. *Proposed: exponential.*
> - **B.** Lifetime of a battery that becomes more likely to fail as it ages. *Proposed: exponential.*
> - **C.** Number of bad chips among 400 independent chips, each bad with chance 0.005. *Proposed: normal.*
> - **D.** A courier will arrive "between 2 and 4 pm", with nothing else known. *Proposed: uniform.*

> [!check]- Answer & Why
>
> - **A. Reasonable.** A steady rate and independent arrivals give an exponential wait.
> - **B. Reject as an exact model.** Aging changes the chance of surviving longer, so memorylessness fails.
> - **C. Poor choice.** The mean is $400 \times 0.005 = 2$ and the SD is about 1.41. The matched normal curve puts nearly 4% of its area below $-0.5$, where no count can be. A Poisson model with mean 2 fits much better: $P(0) = e^{-2} \approx 0.135$.
> - **D. Not yet justified.** Two limits do not show that the time is evenly spread between them. You could use uniform as a stated working assumption and then stress-test it.

> [!question] Problem 3: Forty-eight downloads  
> Each download time is uniform from 2 to 8 seconds, with mean 5 and SD about 1.732.
>
> 1. What is the chance that one download takes more than 7 seconds?
> 2. If 48 downloads are independent, estimate the chance that their total exceeds 264 seconds. Use $\Phi(2) = 0.9772$.
> 3. Now suppose one shared connection makes all 48 times identical. What is that chance?

> [!check]- Answer & Why
>
> 1. The area is width times height: $(8-7) \times \tfrac{1}{6} \approx 0.167$.
> 2. The total has mean $48 \times 5 = 240$ and SD $1.732 \times \sqrt{48} \approx 12$. Then $z = (264-240)/12 = 2$, so the chance is about $0.023$. No half-step is needed because time is continuous.
> 3. The total is $48X$. It exceeds 264 when $X > 5.5$, which has probability $(8-5.5)/6 \approx 0.42$.
>
> **Why:** Each download is still uniform and the mean total is still 240. Dependence removes the cancelling of fast and slow downloads, so the tail chance rises from about 2% to 42%.

> [!question] Problem 4: The quiet help desk  
> Tickets arrive independently at a steady rate of 3 per hour.
>
> 1. You have already waited 30 minutes with no ticket. What is the chance of waiting at least 30 more?
> 2. Find the median wait.
> 3. The density of the waiting time at time 0 equals 3 per hour. What does that say about the first minute?

> [!check]- Answer & Why
>
> 1. Memorylessness gives $P(T > 0.5) = e^{-3 \times 0.5} = e^{-1.5} \approx 0.22$. The 30 minutes already spent do not change it.
> 2. The median is $\ln 2 / 3 \approx 0.231$ hours, about 13.9 minutes. This is shorter than the 20-minute mean because a few long waits pull the mean up.
> 3. The height is a rate, so the chance is about height times width: $3 \times \tfrac{1}{60} = 0.05$. The exact value is $1 - e^{-0.05} \approx 0.049$.

### Novel Transfer Challenge

> [!question] The rooftop rain tank  
> A rooftop farm models each day's rainfall like this:
>
> - With probability 0.6, it is exactly 0 mm.
> - Otherwise, it is uniform from 0 to 20 mm.
>
> The daily mean is 4 mm and the daily SD is about 6.11 mm. The planning period is 90 days, and days are first assumed independent.
>
> 1. Can a density alone describe one day? Find the chance of at most 5 mm.
> 2. Find the approximate total that the farm will reach or exceed with 90% probability. A left area of 0.10 corresponds to $z \approx -1.28$.
> 3. Stress test: rain comes in 5-day spells, so all days in a spell are identical and the 18 spells are independent. What happens to your figure?
> 4. A simulation of the independent-day model agrees with part 2. What has that shown, and what has it not?

> [!check]- Answer & Why  
> **1. No.** There is a lump of probability 0.6 at exactly 0, and a density gives any single value zero probability. You need the lump *plus* a spread-out part:
>
> $$
> P(X \le 5) = 0.6 + 0.4 \times \tfrac{5}{20} = 0.70
> $$
>
> **2. About 286 mm.** The total has mean $90 \times 4 = 360$ and SD $6.11 \times \sqrt{90} \approx 58$. One day is far from bell-shaped, but a total of 90 independent days is roughly normal. So
>
> $$
> x = 360 - 1.28 \times 58 \approx 286
> $$
>
> **3. It falls to about 194 mm.** Each spell contributes $5X$, with SD $5 \times 6.11 = 30.55$. The total SD is $30.55 \times \sqrt{18} \approx 130$, while the mean stays 360. Then $360 - 1.28 \times 130 \approx 194$. With only 18 skewed terms, treat this normal figure as rough.
>
> **4. It supports the calculation, not the weather assumptions.** The code and the formula share the same story, so they can agree while both misdescribe real rain.
>
> **A defensible report:** "Assuming independent, similar days, we expect to reach at least about 286 mm with 90% probability. Under 5-day spells this drops to about 194 mm. Real records on spells and seasonal changes could change the answer, so the tank plan should not rely on 286 mm alone."
