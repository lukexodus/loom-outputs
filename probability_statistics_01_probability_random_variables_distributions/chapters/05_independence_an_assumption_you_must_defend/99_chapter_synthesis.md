## Chapter 5 Synthesis: Independence: An Assumption You Must Defend

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Does knowing B change the chance of A?"]
    Q -->|No| I["Independent: product rule holds"]
    Q -->|Yes| D["Dependent: use conditional probabilities"]
    X["Mutually exclusive, both possible"] -->|forces| D

    I -->|"repeated independent trials"| T["Multiply one factor per trial"]
    T --> N["Probability of none"]
    N -->|"subtract from 1"| L["Probability of at least one"]

    C["Shared cause"] -->|"pushes both events"| D
    C -->|"condition on it"| CI["May be independent inside each condition"]
    CI -->|"multiply inside, then average"| J["Overall joint probability"]

    E["Two pieces of evidence"] --> K{"Independent once the truth is known?"}
    K -->|Yes| R["Prior odds times each likelihood ratio"]
    K -->|No| G["Use second result's rates given the first"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Independent** vs **mutually exclusive** | Knowing $B$ leaves $A$'s chance unchanged | $A$ and $B$ cannot both happen | You multiply when the overlap is actually 0 |
| **Independent given a condition** vs **independent overall** | The condition is known or fixed | The product test passes across the whole mixed population | A shared cause gets ignored and joint risk can be badly misjudged |
| **At least one** vs **all** | You want one or more: $1-(1-p)^n$ | You want every trial: $p^n$ | You answer a much stricter or looser question |
| **Exact sequence** vs **any order** | Each position is specified | Only the count matters | You count one arrangement when several qualify |
| **New evidence** vs **repeat or copy** | The second result has its own route to error | It can fail for the same reason as the first | You become far too confident |
| **Likelihood ratio** vs **posterior odds** | Measuring how strongly evidence favors a hypothesis | Stating where belief ends up, including the prior | A rare hypothesis looks much more likely than it is |

The multiplication rules for "at least one" and "all" above require independent trials with the same $p$.

### Interleaved Practice Set

> [!question] 1. The café counter  
> In 200 orders, 80 were takeaway, 50 included a pastry, and 20 were both.
>
> (a) In this sample, are "takeaway" and "pastry" independent?
>
> (b) Assume separate orders are independent, each with a 0.25 chance of including a pastry. What is the chance that at least one of the next 3 orders includes one?

> [!check]- Answer & Why  
> **(a)** $P(T)=0.40$, $P(\text{pastry})=0.25$, and their product is $0.10$. The observed overlap is $20/200=0.10$, so the two are independent **within this sample**. This supports independence in the café's wider business but does not prove it.
>
> **(b)** $1-0.75^3 = 1-0.421875 \approx 0.578$.
>
> Adding $3 \times 0.25 = 0.75$ counts orders that overlap. Also notice that (a) is about two features of **one** order, while (b) assumes independence between **different** orders. Showing one does not show the other.

> [!question] 2. Two internet lines  
> A storm occurs on 10% of days. On a storm day, each of two lines fails with probability 0.30. On other days, each fails with probability 0.02. Once the weather is known, the lines fail independently.
>
> What is the chance both fail on a random day? How does this compare with multiplying the two overall failure probabilities?

> [!check]- Answer & Why  
> Multiply inside each condition, then average:
>
> $$
> P(\text{both}) = 0.10(0.30^2) + 0.90(0.02^2) = 0.00936
> $$
>
> Each line's overall failure probability is $0.10(0.30)+0.90(0.02)=0.048$. Multiplying gives $0.048^2 \approx 0.0023$.
>
> The true joint risk is about **4 times larger**. In fact, $P(B \text{ fails} \mid A \text{ fails}) = 0.00936/0.048 = 0.195$. One failure makes a storm more likely, which makes the other failure more likely.

> [!question] 3. The suspicious email  
> 20% of emails are spam.
>
| Clue | Chance if spam | Chance if not spam |
| --- | --- | --- |
| Has a link | 0.60 | 0.20 |
| Says "prize" | 0.40 | 0.05 |
>
> Assume the clues are independent once you know whether the email is spam.
>
> (a) An email has both clues. What is the chance it is spam?
>
> (b) Are the two clues independent across all emails?

> [!check]- Answer & Why  
> **(a)** Prior odds are $1:4$. The likelihood ratios are $3$ and $8$.
>
> $$
> \tfrac14 \times 3 \times 8 = 6
> $$
>
> Odds of $6:1$ give a probability of $6/7 \approx 0.857$.
>
> **(b)** No.
>
> - $P(\text{link}) = 0.2(0.6)+0.8(0.2) = 0.28$
> - $P(\text{prize}) = 0.2(0.4)+0.8(0.05) = 0.12$
> - $P(\text{both}) = 0.2(0.6)(0.4)+0.8(0.2)(0.05) = 0.056$
>
> The product $0.28 \times 0.12 = 0.0336$ is not $0.056$. Spam status is a shared cause: the clues are independent inside each group but dependent overall.

> [!question] 4. The night sensor  
> A sensor gives a false alarm on any night with probability 0.1, independently of other nights. Consider 3 nights.
>
> (a) What is the chance of alarm, quiet, quiet, in that order?
>
> (b) What is the chance of exactly one alarm?
>
> (c) Are "no alarms" and "exactly one alarm" independent?

> [!check]- Answer & Why  
> **(a)** $0.1 \times 0.9 \times 0.9 = 0.081$.
>
> **(b)** The alarm can fall on any of 3 nights: $3 \times 0.081 = 0.243$.
>
> **(c)** No. They are mutually exclusive, so their overlap is 0. But $P(\text{none}) \times P(\text{exactly one}) = 0.729 \times 0.243 > 0$. Learning that one happened rules out the other.
>
> Independent **nights** do not make every pair of events built from those nights independent.

### Novel Transfer Challenge

> [!question] The aquarium's two thermometers  
> A fish tank overheats on 10% of afternoons. Two thermometers share one battery pack. The pack is weak on 20% of afternoons, whether or not the tank is overheating.
>
| Battery | Chance each reads HOT if overheating | Chance each reads HOT if not |
| --- | --- | --- |
| Good | 0.9 | 0.1 |
| Weak | 0.5 | 0.5 |
>
> Once you know **both** the tank's state and the battery's state, the readings are independent. Both read HOT.
>
> (a) A shop assistant works out each thermometer's overall rates and multiplies the two likelihood ratios. What answer do they get?
>
> (b) What is the correct chance of overheating?
>
> (c) How would your answer change if you checked the battery first?

> [!check]- Answer & Why  
> **(a) The tempting method.** For one thermometer:
>
> - $P(\text{HOT} \mid \text{over}) = 0.8(0.9)+0.2(0.5) = 0.82$
> - $P(\text{HOT} \mid \text{fine}) = 0.8(0.1)+0.2(0.5) = 0.18$
>
> Multiplying the ratio twice gives odds of $\tfrac19 \times \left(\tfrac{0.82}{0.18}\right)^2$, or a probability of about **0.70**. This wrongly treats the readings as independent once only the tank's state is known. The battery still links them.
>
> **(b) Keep the battery inside the calculation.**
>
> - $P(\text{both HOT} \mid \text{over}) = 0.8(0.81)+0.2(0.25) = 0.698$
> - $P(\text{both HOT} \mid \text{fine}) = 0.8(0.01)+0.2(0.25) = 0.058$
>
> $$
> P(\text{over} \mid \text{both HOT}) = \frac{0.1(0.698)}{0.1(0.698)+0.9(0.058)} = \frac{0.0698}{0.1220} \approx 0.57
> $$
>
> The shortcut overstated the case.
>
> **(c) Condition on the shared cause.**
>
> - **Good battery:** the combined likelihood ratio is $9 \times 9 = 81$. The odds become $9:1$, a probability of **0.90**.
> - **Weak battery:** each ratio is $0.5/0.5 = 1$. The probability stays at **0.10**, because the readings tell you nothing.
>
> **The chapter in one move:** before multiplying, ask what could affect both results. Then either find it out or average over it.
