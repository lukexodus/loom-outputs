## Independent vs Common-Cause Defaults

### Advance Organizer

In **Default Arithmetic** you priced the *average* damage from lending:

$$
\text{expected loss} = \text{probability of default} \times \text{loss given default} \times \text{exposure}
$$

That is the chance of non-payment, times the share you fail to recover, times the amount at risk. In **Counting Risk**, you read a probability as "how many times out of many tries" and averaged cases by how often each occurs.

This unit asks a question the average cannot answer: **do the defaults arrive a few at a time, or all at once?** A lender can survive the first pattern and be destroyed by the second, even when both have the same long-run average. The next unit, on pooling and tranching loans, builds on this.

> [!question] Entry Prediction  
> Two lenders each make 100 loans of $1 million. Each has a $12 million equity cushion and loses $0.6 million per default, so **20 defaults in one year wipe it out**. On average, 10% of each lender's loans default per year.
>
> - **Lender A:** borrowers fail for their own separate reasons.
> - **Lender B:** borrowers share one economy. In 4 years out of 5, each has a 5% chance of default. In 1 year out of 5, each has a 30% chance.
>
> Out of 1,000 years, roughly how often is each lender wiped out? Write down two numbers.

> [!check]- Answer & Why  
> **A: about 2 years in 1,000. B: about 200 years in 1,000.**
>
> The averages match, but B's borrowers get into trouble *together*. In a bad year B expects about 30 defaults, well past the fatal 20. If you guessed similar numbers, you were using the average to answer a question about clustering. The rest of the unit shows how to count the difference.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (two towns and fire)

Two towns each have 20 houses, and burned houses are rebuilt before the next year.

- **Town A** loses 2 houses every year to separate accidents: a stove here, faulty wiring there.
- **Town B** loses 1 house a year for four years. Then a dry, windy season arrives and 6 houses in one district burn.

Over five years, each town loses 10 houses. A fire brigade sized for 2 houses a year copes in Town A and is overwhelmed in Town B.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Two rows of five town snapshots. Town A loses two scattered houses every year. Town B loses one house in each of the first four years and six neighboring houses in the fifth. Both lose ten houses in total.](Attachments/ch05_it06_v1.jpg)
*Same total damage, different arrival: Town B's losses bunch into one year.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

**How the picture maps to lending:** a house is a loan, a burned house is a default, and the dry windy season is a shared cause. **Where it breaks:** fire jumps from house to house, but in the lending numbers below, borrowers do not infect one another. They only share the same kind of year. Also, the bad year has no schedule. It can come first, or twice in a row.

#### Step 2: Name the three ideas

- **Common (systematic) shock:** one event that raises the default chance of many borrowers at once, such as a recession, a jump in interest rates or a major employer closing.
- **Default correlation:** the tendency of borrowers to default in the same period more often than separate causes would produce (positive correlation). If one borrower's default tells you nothing about another's, they are **independent** (zero correlation). Negative correlation, where they fail together *less* often, is possible but not our focus.
- **Tail outcome:** a result far out at the bad end of what could happen, much worse than average. "20 or more defaults out of 100" is one.

#### Step 3: Representational (worked example with two loans)

Take just two loans, A and B, each with a 10% average chance of default. Count over 1,000 years.

**World 1: independent.**

1. A defaults in 10% of 1,000 years, which is **100 years**.
2. A's trouble says nothing about B, so B defaults in 10% of *those* 100 years. **Both default in 10 years.**

**World 2: common shock.** There are 200 bad years (30% chance each) and 800 calm years (5% chance each).

1. **Check the average.** A defaults in $200 \times 0.30 + 800 \times 0.05 = 60 + 40 = 100$ years. It is still 10%.
2. **Count joint defaults in bad years.** Once you know the year is bad, each borrower's remaining luck is separate, so you can apply the 30% twice: $200 \times 0.30 \times 0.30 = 18$.
3. **Count joint defaults in calm years:** $800 \times 0.05 \times 0.05 = 2$.
4. **Add:** both default in **20 years**, double World 1.

Filling in the other possibilities the same way gives this:

| Per 1,000 years | Neither defaults | Exactly one | Both default | Total defaults |
| --- | --- | --- | --- | --- |
| Independent | 810 | 180 | **10** | 200 |
| Common shock | 820 | 160 | **20** | 200 |

The total is unchanged. The shared shock creates **more years with no defaults and more years with both**, and fewer in between. It pushes results toward the extremes.

Here is another way to see the correlation. In World 2, A defaults in 100 years, and B also defaults in 20 of them. So once you hear that A has defaulted, B's chance is 20%, not 10%. A's default is a clue that this is probably a bad year.

#### Step 4: Your turn (faded example)

> [!question] Three loans, all default  
> Use the same two worlds, now with three loans, over **10,000 years**. How often do all three default?
>
> - Independent: $10{,}000 \times 0.10 \times 0.10 \times 0.10 = \ ?$
> - Common shock, bad years: $2{,}000 \times 0.30^3 = 54$
> - Common shock, calm years: $\ ? \times \ ?^3 = \ ?$
> - Common shock total: $\ ?$

> [!check]- Answer & Why
>
> - Independent: **10 years**.
> - Calm years: $8{,}000 \times 0.05^3 = 1$.
> - Common shock total: $54 + 1 = 55$ **years**, or 5.5 times as often.
>
> Almost all the triple defaults come from bad years. Calm years make up 80% of history but contribute 1 case out of 55.

#### Step 5: Abstract (the invariant rule)

Let $w$ be the share of years that are bad. The average default chance is a weighted average:

$$
\bar p = w\,p_{\text{bad}} + (1-w)\,p_{\text{calm}}
$$

The chance that two particular loans both default is:

$$
\text{independent: } \bar p^{\,2} \qquad \text{common shock: } w\,p_{\text{bad}}^2 + (1-w)\,p_{\text{calm}}^2
$$

**The rule:** an average fixes *how many* defaults occur in the long run. It does not fix *how they bunch*. When the two kinds of year have different default chances, joint defaults are more frequent than in the independent world.

---

### First-Principles Mechanism & Misconceptions

#### Why more loans help in one world and stall in the other

With many independent loans, one borrower's bad luck is offset by another's good luck. The share that defaults settles close to 10%.

A common shock is **one draw applied to every loan**, so there is nothing for it to cancel against. More loans smooth out individual luck, leaving a default share near 30% in bad years and near 5% in calm ones.

> [!question] Predict: does adding loans remove the danger?  
> The disaster is "20% or more of loans default in a year." Guess what happens to its chance in each world as the number of loans rises from 20 to 100 to 1,000.

> [!check]- Answer & Why  
> These are computer-calculated values, rounded. You are not expected to derive them.
>
| Number of loans | Independent | Common shock |
| --- | --- | --- |
| 20 | 13% | 19% |
| 100 | 0.2% | 20% |
| 1,000 | effectively 0 | 20% |
>
> **Refuted:** "Holding many loans always rules out a large loss."
>
> **Repair:** more loans shrink the risk from *separate* bad luck. They do not shrink the chance of the *shared* bad year. Here the disaster chance levels off at $w = 20\%$. Even independent loans do not make a large loss impossible, only very unlikely when there are many of them.

#### Same expected loss, different fate

> [!question] Predict: are Lenders A and B equally risky?  
> Each has an expected loss of $100 \times 0.10 \times \$0.6\text{m} = \$6\text{m}$ per year. A colleague says, "Same expected loss, same risk." What does B lose in a calm year and in a bad year, using the expected default counts?

> [!check]- Answer & Why
>
> - Calm year: $5 \times \$0.6\text{m} = \$3\text{m}$.
> - Bad year: $30 \times \$0.6\text{m} = \$18\text{m}$, more than the $12 million of equity.
> - Average: $0.8 \times \$3\text{m} + 0.2 \times \$18\text{m} = \$6\text{m}$.
>
> **Refuted:** "Portfolios with equal expected loss are equally risky." (A *portfolio* is the collection of loans a lender holds.)
>
> **Repair:** expected loss is the long-run average. Survival depends on whether any single year's loss exceeds the cushion. These figures ignore interest earned, which would add some protection in both worlds.

#### A top rating is not a promise about bunching

A rating grades how likely a borrower is to fail to pay, and some agencies also weigh how much would be lost. AAA is the top grade. A grade for one borrower does not, by itself, tell you who else fails in the same year.

> [!question] Predict: two very safe loans  
> Each has only a 0.1% average chance of default (an illustrative figure, not an agency statistic). Independently, both default in 1 year per million. Now suppose all the risk sits in a 1-in-100 shock year, when each has a 10% chance, and there is no risk otherwise. How often do both default?

> [!check]- Answer & Why  
> The average is unchanged: $0.01 \times 10\% = 0.1\%$.
>
> Both default in $0.01 \times 0.10 \times 0.10 = 0.0001$ of years, which is **1 in 10,000**, or 100 times as often.
>
> **Refuted:** "AAA means low tail risk."
>
> **Repair:** a low chance for each loan can coexist with a much higher chance of joint failure than independence suggests. Ask what would make highly rated borrowers fail together.

#### How clustered defaults become a run

```mermaid
flowchart TD
    S["Common shock: one cause"] --> A["Borrower A weakens"]
    S --> B["Borrower B weakens"]
    S --> C["Borrower C weakens"]
    A --> M["Many defaults in one year"]
    B --> M
    C --> M
    M --> E["Lender's equity shrinks"]
    E --> R["Depositors and repo lenders pull cash"]
    R --> F["Forced sales at lower prices"]
    F -->|"further losses"| E
```

Suppose Lender B suffers 15 defaults. It loses $9 million and has $3 million of equity left, so it is still solvent (assets exceed liabilities). Worried funders then withdraw $30 million. If loans can be sold only at 85 cents per dollar of recorded value, raising that cash means selling about $35.3 million of loans at a loss of about $5.3 million. That exceeds the remaining $3 million.

A cash shortage has created insolvency. During a panic you cannot judge the two separately, because the sale price and the funders' willingness to stay both affect whether the lender survives.

#### Boundary conditions

- **Very low thresholds can reverse the comparison.** A shared shock also creates more unusually good years. The clear warning concerns *large* clusters.
- **Inside each kind of year we assumed separate luck.** Defaults can also pass directly between firms, as when a supplier fails because its main customer did. That contagion adds more bunching.
- **A hedge does not remove all of this.** A position that gains when interest rates jump does nothing for a factory closure unrelated to rates. It can also demand cash through margin calls before any offsetting benefit arrives.
- **Two states are a simplification.** Real economies have many shades between calm and bad.

---

### Contrasting Cases

| Case | What links the borrowers | Verdict |
| --- | --- | --- |
| **1. One-factory town:** 100 home loans to workers at one plant | The plant closing hits incomes and local house prices together | Strong common shock |
| **2. "Diversified" firms:** 100 industries, but every debt comes due next year | A rate jump or credit crunch hits all their refinancing at once | Common shock despite the variety |
| **3. Non-example:** 100 risky borrowers, 20% default chance each, separate causes | No shared driver | Many defaults every year, but **no correlation** |

Case 3 matters because **risky and correlated are different properties**. Its losses are large but fairly predictable, so a lender can plan a cushion and a loan price around them. Cases 1 and 2 might look safer for years and then fail badly.

A large real example is the US in 2007–2009, when house prices fell across much of the country and mortgage defaults rose in many regions together. Spreading loans across cities offered less protection than separate local luck would have implied.

The same logic applies to withdrawals. At Silicon Valley Bank in March 2023, many large uninsured depositors belonged to the same technology and venture-capital circle. Rising rates had cut the value of the bank's bonds, and those connected depositors rushed to leave together. These were withdrawals, not loan defaults, but "many customers" again did not mean many independent decisions.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why adding loans reduces disaster risk for independent borrowers but cannot remove it under a common shock.

> [!check]- Answer & Why  
> Independent borrowers' separate luck offsets, so the default share settles near its average. A common shock moves every borrower's chance in the same direction at once, so nothing offsets it. In a large portfolio, the chance of disaster approaches the chance of the shared bad state, provided that state's default rate exceeds the disaster threshold.

> [!question] 2. Discrimination  
> Which portfolio gives the strongest sign of default correlation, and why?
>
> - **X:** 15% of loans default every single year, for scattered reasons.
> - **Y:** 1% default in most years, but 25% defaulted in the year oil prices collapsed, mostly firms that depend on oil.
> - **Z:** one very large borrower defaulted and nobody else did.

> [!check]- Answer & Why  
> **Y.** Defaults bunched in one period and have an identifiable shared cause. X is high risk without evidence of bunching. Z is a large single exposure: dangerous, but one default cannot show that borrowers fail together.

> [!question] 3. Novel transfer  
> A parts maker sells on credit to 500 customers. In 1 year in 10, each customer has a 22% chance of not paying. Otherwise the chance is 2%.
>
> 1. What is the average chance?
> 2. Per 10,000 years, how often do two particular customers both fail to pay, compared with independent customers at the same average?
> 3. Roughly how often do more than 10% of all 500 fail to pay, in each world?

> [!check]- Answer & Why
>
> 1. $0.1 \times 22\% + 0.9 \times 2\% = 4\%$.
> 2. Common shock: $1{,}000 \times 0.22^2 + 9{,}000 \times 0.02^2 = 48.4 + 3.6 = 52$. Independent: $10{,}000 \times 0.04^2 = 16$. Joint failure is 3.25 times as frequent.
> 3. Common shock: about **1 year in 10**, because bad years sit near 22% and calm years near 2%. Independent: **almost never**, because the share stays near 4%.
>
> The calculation carries over because unpaid sales on credit are exposures that can default.

> [!question] 4. Spiral link: counting risk and the credit cycle  
> Treat each year in Lender B's world as a fresh draw, with a 0.8 chance of being calm. What is the chance of five calm years in a row? What might the lender wrongly conclude, and how could the credit cycle make that mistake costlier?

> [!check]- Answer & Why  
> $0.8^5 \approx 0.33$, about **1 chance in 3**.
>
> The lender would see a 5% default rate for five years and might conclude it is safer than Lender A at 10%, although both average 10%. Calm can encourage looser lending standards, thinner spreads and more leverage. The shared bad year would then meet weaker borrowers and a smaller cushion. Real good and bad years tend to come in stretches, so fresh yearly draws are a simplification.

---

### Retention Anchors

**Primitives**

- **Common shock:** one cause, many borrowers.
- **Default correlation:** defaults bunch more (or less) than separate causes would produce.
- **Tail outcome:** a result far worse than average.

**Causal edges**

- Shared cause → default chances rise together → clustered losses → equity shrinks.
- Shrinking equity → funding flees → forced sales → further losses.
- More loans → less separate-luck risk, while the shared-shock risk remains.

**Refuted**

- "Many loans rule out a large loss." They do not if the loans share a cause.
- "Equal expected loss means equal risk." The timing and bunching of losses decide survival.
- "A top rating means low tail risk." A single borrower's grade does not show who fails alongside it.

**One question to carry forward:** *What single event could hurt many of these borrowers, and their lender's funding, at the same time?*
