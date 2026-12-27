## Chapter 7 Synthesis: Formal Decision Rules

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Decision: choices, states, payoffs"] --> B{"Defensible probabilities?"}

    B -->|Yes| C["Expected value: average amount"]
    C --> D["Expected utility: score outcomes, then weight"]
    D --> E["Certainty equivalent and risk premium"]
    C --> F["Growth factor: repeated compounding path"]
    F --> E

    B -->|No| G["Payoff table"]
    G --> H["Maximin: guard the worst payoff"]
    G --> I["Minimax regret: guard the largest miss"]
    G --> J["Equal odds: an explicit probability claim"]

    E --> K{"Can a result change the action?"}
    H --> K
    I --> K
    J --> K
    K -->|Yes| L["Value the information, then compare with fee and delay"]
    K -->|No| M["Information adds nothing to this choice"]

    L --> N{"Ruin or irreversible harm possible?"}
    M --> N
    N -->|Yes| O["Cap the downside or stage with a real stop gate"]
    N -->|No| P["Commit using the stated rule"]
    O --> Q["Learn, then continue or stop"]
    Q --> B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Expected value** vs **expected utility** | The average amount is what matters and losses are easily absorbed | The worth of outcomes to this decision maker differs from their money amounts | Averaging money first, then looking up utility |
| **Expected utility** vs **growth factor** | You have a utility table for this decision maker | Results compound over repeated exposure | Treating either score as a guarantee against ruin |
| **Certainty equivalent** vs **expected value** | You want the sure swap for the gamble | You want the probability-weighted average | Reversing the premium: it is EV − CE |
| **Perfect** vs **imperfect information** | You need a ceiling on what any study is worth | You are pricing an actual study that can be wrong | Paying the ceiling price for a flawed study |
| **Detection rate** vs **updated chance** | Asking how often the test flags a condition that is there | Asking how likely the condition is, given a flag | Swapping the two |
| **Maximin** vs **minimax regret** | Protecting a minimum payoff matters most | Limiting how far you fall short of the best choice matters most | Expecting both to pick the same option |
| **Equal odds** vs **no odds** | You can defend treating the listed states as equally likely | You cannot, so you use a rule that needs no probabilities | Calling equal odds neutral |
| **Staged commitment** vs **installments** | You can stop after learning something | You owe the full amount however it is scheduled | Calling any split payment "staged" |

### Interleaved Practice Set

> [!question] Problem 1: The food cart  
> A vendor has ₱40,000. She can keep it, or put all of it into a season that leaves her with ₱70,000 or ₱20,000, each with probability 0.5.
>
> Her utility scores are: ₱20,000 → 30, ₱37,000 → 60, ₱40,000 → 65, ₱70,000 → 90.
>
> 1. What do expected value and expected utility each recommend?
> 2. Find her certainty equivalent and risk premium from the utility table.
> 3. If she could repeat this season many times, staking everything each time, what does the growth factor say?

> [!check]- Answer & Why
>
> 1. **EV** of the season is 0.5(70,000) + 0.5(20,000) = **₱45,000**, which beats ₱40,000. **EU** is 0.5(90) + 0.5(30) = **60**, which is below 65. Expected utility says keep the money.
> 2. A utility of 60 matches a sure ₱37,000, so **CE = ₱37,000**. The **risk premium** is 45,000 − 37,000 = **₱8,000**. She is risk averse here.
> 3. The factors are 1.75 and 0.5. The typical growth per season is √(1.75 × 0.5) = √0.875 ≈ **0.935**, a shrinking path. The growth-matched CE is about ₱37,417.
>
> The two CEs are close but come from different methods, so they need not agree. Refusing this positive-EV gamble is not automatically irrational.

> [!question] Problem 2: The product launch  
> A small firm can launch a product or not. A launch gains ₱100k with probability 0.6 and loses ₱80k with probability 0.4. Not launching gives ₱0.
>
> A market study says "good" 80% of the time when the product would succeed, and 30% of the time when it would fail. It costs ₱12k and causes no delay.
>
> 1. Judging by expected value, should the firm buy the study?
> 2. The firm has only ₱60k in reserve. What does your answer to part 1 miss?

> [!check]- Answer & Why  
> **Choose now:** EV(launch) = 0.6(100) − 0.4(80) = ₱28k, so launch.
>
> **Ceiling:** with perfect information the value is 0.6(100) + 0.4(0) = ₱60k, so perfect information is worth 60 − 28 = **₱32k**.
>
> **Update:**
>
> - P(good) = 0.6(0.8) + 0.4(0.3) = 0.60
> - P(success | good) = 0.48 / 0.60 = 0.80
> - P(success | bad) = 0.12 / 0.40 = 0.30
>
> **Choose again:**
>
> - After "good", EV(launch) = 0.8(100) − 0.2(80) = ₱64k, so launch.
> - After "bad", EV(launch) = 0.3(100) − 0.7(80) = −₱26k, so don't launch.
>
> **Value:** 0.6(64) + 0.4(0) = ₱38.4k. Subtract ₱28k to get **₱10.4k**. The fee is ₱12k, so don't buy it on expected value.
>
> **Part 2:** an ₱80k loss exceeds the ₱60k reserve. Plain expected value is not enough when one branch ruins you. Even after a "good" result, that branch still has a 20% chance. Look for a smaller pilot with a survivable loss and a real stop gate.

> [!question] Problem 3: Three crops  
> A farmer has no probabilities she trusts. Payoffs are in thousands of pesos.
>
| Choice | Dry | Normal | Wet |
| --- | --- | --- | --- |
| A: hardy | 50 | 60 | 45 |
| B: high-yield | 10 | 90 | 100 |
| C: mixed | 40 | 70 | 70 |
>
> 1. Apply maximin, minimax regret and equal odds.
> 2. An adviser splits "Dry" into "Dry" and "Very dry", with identical payoffs. Which answers change?

> [!check]- Answer & Why  
> **Maximin:** the worst payoffs are 45, 10 and 40, so choose **A**.
>
> **Minimax regret:** the column bests are 50, 90 and 100.
>
| Choice | Dry | Normal | Wet | Largest |
| --- | --- | --- | --- | --- |
| A | 0 | 30 | 55 | 55 |
| B | 40 | 0 | 0 | 40 |
| C | 10 | 20 | 30 | **30** |
>
> Choose **C**.
>
> **Equal odds:** A ≈ 51.7, B ≈ 66.7, C = 60, so choose **B**.
>
> **After the split:** equal odds gives A = 51.25, B = 52.5 and C = 55, so the choice flips to **C**. Maximin and minimax regret don't change, because a duplicated column adds no new worst payoff or larger regret.
>
> No weather changed, only the list. That is why equal odds is a real probability claim.

> [!question] Problem 4: The solar contract  
> A cooperative will sign a non-cancellable ₱900,000 solar contract, paid in three parts. A member calls this "staged". Another proposes a ₱20,000 sunlight study, but the members agree they will sign the same contract whatever it says.
>
> Assess both claims and suggest one better design.

> [!check]- Answer & Why
>
> - **Not staged:** the cooperative owes all three payments and cannot stop after learning something.
> - **Study worth ₱0 for this choice:** every result leads to the same action, so paying ₱20,000 only adds cost. It could matter if a result could change the size, supplier or decision to sign.
> - **Better design:** install one section first, set a measured output target in advance, and keep the right to cancel the rest. This reduces exposure while the cooperative is still uncertain. It may cost more per panel or slow the rollout.

### Novel Transfer Challenge

> [!question] The island predator  
> Rats are destroying an island's crops. The council can set traps, or release a non-native predator. If the predator turns on native birds, the damage is permanent. The scores below are net benefit.
>
| Choice | Predator targets rats | Predator targets birds |
| --- | --- | --- |
| Release | 100 | −200 |
| Trap | 30 | 30 |
>
> 1. With no trustworthy odds, what do maximin and minimax regret choose?
> 2. An ecologist estimates a 0.9 chance that the predator targets rats. What does expected value choose, and at what probability does the choice flip?
> 3. A penned trial costs 5. It raises a warning 80% of the time if the predator would target birds, and 10% of the time if it would not. It causes no costly delay. Using the 0.9 estimate, is it worth buying?
> 4. The trial raises no warning. Should the council release across the whole island at once?

> [!check]- Answer & Why  
> **1. No odds**
>
> - **Maximin:** the worst payoffs are −200 for release and 30 for trapping, so **trap**.
> - **Minimax regret:** release has regrets of 0 and 230. Trapping has regrets of 70 and 0. The smaller maximum is 70, so **trap**.
>
> **2. With p = 0.9**
>
> - EV(release) = 0.9(100) + 0.1(−200) = 70, which beats 30, so release.
> - The flip point solves 100p − 200(1 − p) = 30, giving p = 230/300 ≈ **0.77**.
>
> **3. The trial**
>
> - P(warning) = 0.1(0.8) + 0.9(0.1) = 0.17
> - P(birds | warning) = 0.08 / 0.17 ≈ 0.47. This is far from the 80% detection rate.
> - After a warning, EV(release) ≈ −41, so trap and get 30.
> - P(no warning) = 0.83, and P(birds | no warning) = 0.02 / 0.83 ≈ 0.024.
> - After no warning, EV(release) ≈ 92.8, so release.
> - Value with the trial = 0.17(30) + 0.83(92.8) ≈ 82.1.
> - The trial is worth 82.1 − 70 = **12.1**. After the fee of 5, the net gain is about **7.1**, so buy it on expected value.
>
> **4. After no warning**
>
> Not automatically. About a 2.4% chance of permanent harm remains, based on inputs that could be wrong. A pen may also miss behaviour that appears only in the wild.
>
> A safer design releases a small number of **sterilised** predators in a contained area, sets stop conditions in advance, and confirms they can be recovered. This helps only if containment and recovery actually work. It gives up some speed and benefit to limit the worst case. Trapping while you learn also avoids letting the rat damage continue unchecked.
>
> A score of −200 cannot by itself express that the loss is irreversible. State that constraint separately from the average.
