## Chapter 6 Synthesis: Fat Tails and Extreme Events

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q{"How do the causes combine?"}
    Q -->|"many, small, independent, added"| BELL["Bell shape in the middle<br/>Thin tails if the recipe holds"]
    Q -->|"shared cause"| CORR["Failures arrive together"]
    Q -->|"load shifts or results loop back"| CASC["Cascade or reinforcing feedback"]
    Q -->|"steps multiply"| MULT["A few enormous paths"]

    CORR -->|"can fatten"| FAT["Heavier tail than a bell predicts"]
    CASC -->|"can fatten"| FAT
    MULT -->|"can fatten"| FAT

    FAT --> DOM["Largest cases carry more of the total"]
    DOM --> SLOW["Running average settles slowly"]
    SLOW -->|"if the tail thins very slowly"| NONE["No finite mean to settle on"]

    BELL --> SIG["Sigma distance gives a probability<br/>only as good as the shape"]
    FAT --> SIG
    SIG --> READ["Read the summary:<br/>What lies beyond it?<br/>How many exposures, and what links them?<br/>Can you survive the path?"]
    SLOW --> READ
```

**The chapter in one line:** first ask how outcomes are produced, then decide how far to trust a spread, an average or a "1-in-T" claim.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Bell** vs **fat tail** | Many small independent effects add up | Very large cases stay much more likely than a bell allows | Judging the far tail from a good fit in the middle |
| **Standard deviation** vs **tail probability** | You are describing how spread out data are | You are asking how often a line is crossed (needs a shape) | Turning "6 sigma" into odds without checking the shape |
| **Slow** vs **failed convergence** | A finite mean exists but short records may miss it | There is no finite mean | Trusting a flat-looking running average |
| **Correlated failure** vs **cascade** | A shared dependency makes parts fail together | One failure *raises the chance* of the next | Adding a backup that shares the cause or takes on the load |
| **Average** vs **typical** | You want the mean across all outcomes | You want the middle outcome (the median) | Expecting the average under multiplicative growth |
| **Percentile loss** vs **tail average** | You want the point where the worst 1% (say) begins | You want the mean size of losses past that point | Calling the 99th percentile the worst case |
| **Return period** vs **schedule** | You are stating a long-run average spacing | You have a truly timed event, such as a planned shutdown | "It just happened, so we are safe" |

### Interleaved Practice Set

> [!question] Problem 1: Five warehouses  
> Each of 5 warehouses has a "1-in-50-year flood" level. You care about the next 10 years.  
> (a) If floods at the sites are independent, what is the chance that at least one site floods at least once?  
> (b) You learn all five sit on the same river. Take the extreme case where they always flood together. What happens to that chance, and to the chance of losing all five in one year?

> [!check]- Answer & Why  
> **(a)** Each year has $p = 1/50 = 0.02$. There are $5 \times 10 = 50$ site-years.
>
> $$
> 1 - 0.98^{50} \approx 64\%
> $$
>
> **(b)** With perfect linking there are only 10 separate chances, one per year:
>
> $$
> 1 - 0.98^{10} \approx 18\%
> $$
>
> The chance of losing **all five in a given year** jumps from $0.02^5$ (about 1 in 312 million) to $0.02$ (1 in 50).
>
> **Why:** linking does not change the long-run average number of site floods (1 per 10 years here). It bunches them. Trouble comes less often but much bigger.

> [!question] Problem 2: The six-sigma day  
> Using two calm years, an analyst estimates a daily standard deviation of 1%, with a mean near zero. A 6% loss would break the firm. She says, "That is 6 sigma, about 1 in a billion days under a bell."  
> In stormy periods the standard deviation is 2%. Under a bell, a one-sided 3-sigma event has a chance of about 0.00135 per day. What does this do to her claim over 250 stormy trading days? Assume days are independent.

> [!check]- Answer & Why  
> In a storm, the 6% line is only $6/2 = 3$ sigma away. The daily chance becomes about 1 in 740, more than a million times her figure.
>
> $$
> 1 - (1 - 0.00135)^{250} \approx 29\%
> $$
>
> **Why:** the spread was estimated from a record that was missing a branch. The 29% still assumes a bell within the storm, so the real tail could be heavier.
>
> Apply the three questions: how was the spread estimated, why this shape, and what branch is missing?

> [!question] Problem 3: Two claim books  
> In both books, 10% of claims exceed 1 million. Above that, each doubling in size is **4 times rarer** in Book A and **2 times rarer** in Book B.  
> (a) What share of claims in each book exceeds 8 million?  
> (b) In which book can you expect the running average to settle, if the rule holds without limit?

> [!check]- Answer & Why  
> **(a)** Going from 1 to 8 million is three doublings.
>
> - Book A: $10\% / 4^3 \approx 0.16\%$
> - Book B: $10\% / 2^3 = 1.25\%$
>
> **(b)** Only Book A.
>
> - In **B**, each new doubling band has half as many claims, each about twice as large. Every band adds about the same amount to the mean, so the total never stops growing. There is no finite mean.
> - In **A**, each band has a quarter as many claims at twice the size. Each band adds half as much as the one before, so the total levels off.
>
> **Boundary:** a real policy cap would give Book B a finite mean, but the average could still settle very slowly.

> [!question] Problem 4: The attractive bet  
> Each year your whole savings either rise 50% or fall 40%, with equal chance. A friend says, "The average is +5% a year, so most people will gain." Check this over two years, starting with 100.

> [!check]- Answer & Why
>
| Path | Ending value |
| --- | --- |
| Up, up | 225 |
| Up, down | 90 |
| Down, up | 90 |
| Down, down | 36 |
>
> The average is $441/4 = 110.25$, so the +5% per year is correct. But **3 of 4 paths lose money**, and the typical result is 90.
>
> **Why:** gains and losses multiply, and one large winning path lifts the average. A correct expected value does not tell you what one person on one path is likely to get.

### Novel Transfer Challenge

> [!question] The ticket sale  
> A ticketing site has 4 servers, each able to handle 100 requests per second. Load is shared equally among working servers. Typical load is 300. The vendor says:
>
> - "The 99th percentile load, measured by minute, is 340. Capacity is 400, so we are 99% safe."
> - "Each server has a 1% chance per day of failing. Two failing on the same day is 1 in 10,000."
>
> You also learn that users who time out automatically retry, and all four servers use one power unit.
>
> Find at least four weaknesses in the vendor's reassurance, then suggest fixes.

> [!check]- Answer & Why
>
> 1. **The percentile is where the tail starts.** 1% of minutes is about 14 minutes a day above 340. The claim says nothing about how high the load goes then, and ticket sales may produce sharp surges.
> 2. **Losing one server is already dangerous.** At a load of 340, three servers must each take about 113, above their limit of 100. Even the typical load of 300 puts them exactly at the limit.
> 3. **Cascade and feedback.** An overloaded server may fail and push its load to the other two. Timeouts then cause retries, which raise the load further. This loop is reinforcing.
> 4. **The "two failures" figure is wrong even with independence.** 1 in 10,000 is for one *named* pair. There are 6 possible pairs, so the chance that some two or more fail is about 6 in 10,000 per day. Over 5 years (1,825 days), that is about **66%**.
> 5. **Independence is doubtful.** One power unit can take down all four at once. Its failure rate is not given, and the server rates cannot tell you it.
>
> **Fixes:**
>
> - Add enough spare servers to carry surge load with at least one down.
> - Use separate power supplies.
> - Limit and delay retries.
> - Turn away or queue excess requests before servers overload (a dampening response).
> - Ask for the load beyond the 99th percentile, especially during major sales.
>
> **Synthesis:** total capacity (400) looked larger than the load (340), but safety depends on what happens *after* something breaks, and on what can break several things together.
