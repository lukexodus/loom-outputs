## Chapter 2 Synthesis: From Counting Pictures to Probability Rules

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    E["Experiment: one outcome per trial"] --> L["Outcome list with no gaps and no overlaps"]
    L --> W["Weights: non-negative, total 1"]
    R["Stated reason for equal weights, such as symmetry"] --> EQ["Special case: favourable count over total count"]
    EQ --> W
    W --> EV["Event probability: sum the weights inside the event"]
    W -->|"satisfies"| AX["Axioms: non-negative, whole space is 1, disjoint pieces add"]
    AX --> NOT["Complement: 1 minus P of A"]
    AX --> OR["Addition: subtract the overlap once"]
    AX --> LEG["Legality check: every region is 0 or more, all total 1"]
    EV --> PRED["Predicted count: trials times probability"]
    PRED --> CMP["Compare observed count with simulated band, overall and over time"]
    CMP -->|"inside"| OK["Consistent, not proven"]
    CMP -->|"outside"| REV["Question the weights and assumptions"]
    REV --> W
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Complement** vs **addition rule** | You want "not A", or "none" is easier to count than "at least one" | You want "A or B" and know the overlap | Adding many cases when one subtraction would do |
| **Mutually exclusive** vs **complements** | The events share no outcome | They share no outcome **and** together cover everything | Writing $P(B) = 1 - P(A)$ while some outcomes are in neither |
| **A or B** vs **exactly one** | "Both" counts as success: subtract the overlap once | "Both" does not count: subtract it twice | Answering one question with the other's formula |
| **Counting outcomes** vs **summing weights** | There is a stated reason for equal weights | Weights differ, or are given | Treating a list of names as equally likely |
| **Legal model** vs **accurate model** | Checking that the numbers can all be true together | Checking that they match the real object | "It totals 1, so it is right" |
| **Predicted count** vs **observed count** | Stating what the model expects | Reporting what happened | Rejecting a model over any gap at all |
| **Overall totals** vs **checks over time** | Weights have a reason to stay fixed | Weights might drift | A high stretch and a low stretch cancel and hide the change |

### Interleaved Practice Set

Decide which idea each question needs before you calculate.

> [!question] Problem 1: The uneven die  
> A die has these weights for faces 1 to 6: 0.10, 0.10, 0.15, 0.15, 0.20, 0.30. Let A be "even" and B be "greater than 3".
>
> Find $P(A \text{ or } B)$, $P(\text{neither})$ and $P(\text{exactly one})$. A friend says $P(A \text{ or } B) = 4/6$. What went wrong?

> [!check]- Answer & Why
>
> - The weights total 1.00 and none is negative, so the model is legal.
> - $P(A) = 0.10 + 0.15 + 0.30 = 0.55$
> - $P(B) = 0.15 + 0.20 + 0.30 = 0.65$
> - Overlap, faces 4 and 6: $0.15 + 0.30 = 0.45$
> - $P(A \text{ or } B) = 0.55 + 0.65 - 0.45 = 0.75$
> - $P(\text{neither}) = 1 - 0.75 = 0.25$, which matches faces 1 and 3.
> - $P(\text{exactly one}) = 0.55 + 0.65 - 2(0.45) = 0.30$, which matches faces 2 and 5.
>
> The friend counted the right faces but gave them equal weights. Counting favourable over total only works when equal weights are justified.

> [!question] Problem 2: Two error reports  
> Each visit to a site may hit a login error (L), a payment error (P), both, or neither.
>
> - Report X: $P(L) = 0.6$, $P(P) = 0.5$, $P(\text{neither}) = 0.2$
> - Report Y: $P(L) = 0.6$, $P(P) = 0.1$, $P(\text{neither}) = 0.2$
>
> For each report, find $P(\text{both})$ and decide whether the report is legal.

> [!check]- Answer & Why  
> Work backwards: $P(L \text{ or } P) = 1 - 0.2 = 0.8$, so $P(\text{both}) = P(L) + P(P) - 0.8$.
>
> **Report X:** $P(\text{both}) = 0.3$. The four disjoint regions are L only 0.3, P only 0.2, both 0.3 and neither 0.2. All are non-negative and they total 1, so it is **legal**.
>
> **Report Y:** $P(\text{both}) = -0.1$. This breaks non-negativity, so it is **illegal**. No amount of data can rescue it, because the three numbers cannot all be true of the same visits.
>
> Report X being legal does not show that it is accurate.

> [!question] Problem 3: Three outcomes, three equal weights?  
> Two fair coins are tossed, and neither affects the other. Sam lists the outcomes as "0 heads, 1 head, 2 heads" and gives each weight $1/3$.
>
> 1. Is Sam's model legal?
> 2. What does it predict for "at least one head" in 1200 trials? What does a better model predict?
> 3. You observe 894. In simulations, the middle 95% of counts is 768 to 832 under Sam's model and 871 to 929 under the better one. What do you conclude?

> [!check]- Answer & Why
>
> 1. **Yes.** The list has no gaps or overlaps, and the weights are non-negative and total 1.
> 2. Sam: $P = 1 - 1/3 = 2/3$, giving **800**. Better: the equally likely outcomes are HH, HT, TH and TT, so $P = 1 - 1/4 = 3/4$, giving **900**. "1 head" covers two of these, so its weight should be $1/2$.
> 3. 894 is far outside Sam's band, which is strong evidence against his weights. It is inside the other band, so it is **consistent** with the four-outcome model, though not proof of it.

> [!question] Problem 4: A steady total  
> A server model says that for each request, $P(\text{slow}) = 0.20$, $P(\text{failed}) = 0.05$ and $P(\text{both}) = 0.04$.
>
> 1. What is the probability that a request is neither slow nor failed?
> 2. You see 130 slow requests out of 1000 in the morning and 270 out of 1000 in the afternoon. The simulated band for slow requests is 175 to 225 per 1000, and 365 to 435 per 2000. Does the model survive?

> [!check]- Answer & Why
>
> 1. $P(\text{slow or failed}) = 0.20 + 0.05 - 0.04 = 0.21$, so $P(\text{neither}) = 0.79$.
> 2. **Not as one fixed model for the whole day.** The total, 400, is exactly the predicted count. But 130 is below the morning band and 270 is above the afternoon band. The two departures cancel in the total.
>
> The data suggest that the chance of a slow request changed. They do not say why.

### Novel Transfer Challenge

> [!question] The museum case  
> A display case has three alarms: heat (H), moisture (M) and vibration (V). The maker's model gives these probabilities for any one night:
>
| Event | Probability |
| --- | --- |
| H | 0.10 |
| M | 0.20 |
| V | 0.12 |
| H and M | 0.05 |
| H and V | 0.03 |
| M and V | 0.06 |
| All three | 0.02 |
>
> 1. A guard says the chance of some alarm is $0.10 + 0.20 + 0.12 = 0.42$. Audit this.
> 2. Find $P(\text{at least one})$, $P(\text{none})$ and $P(\text{exactly one})$.
> 3. Logs show nights with at least one alarm: **90** of the first 300 and **132** of the next 300. Under your model, simulated bands are 75 to 105 per 300 nights and 158 to 202 per 600. What do you conclude? Does the second stretch show that the guard was right?

> [!check]- Answer & Why  
> **1.** Adding the three singles counts a night with two alarms twice and a night with all three alarms three times. The stated overlaps are not zero, so 0.42 is too high.
>
> **2.** Draw three circles and fill the regions from the centre outwards. Each "pair only" region is the pair minus the centre.
>
| Region | Probability |
| --- | --- |
| All three | 0.02 |
| H and M only | 0.03 |
| H and V only | 0.01 |
| M and V only | 0.04 |
| H only | $0.10 - 0.03 - 0.01 - 0.02 = 0.04$ |
| M only | $0.20 - 0.03 - 0.04 - 0.02 = 0.11$ |
| V only | $0.12 - 0.01 - 0.04 - 0.02 = 0.05$ |
>
> - $P(\text{at least one})$ is the sum of the seven disjoint regions: **0.30**.
> - $P(\text{none}) = 1 - 0.30 =$ **0.70**.
> - $P(\text{exactly one}) = 0.04 + 0.11 + 0.05 =$ **0.20**.
>
> All regions are non-negative and, with "none", total 1, so the model is legal.
>
> **3.** The model predicts 90 per 300 nights. The first stretch matches. The second, 132, is far above the band, and the total of 222 is also outside 158 to 202. One fixed set of weights with these values does not fit both stretches.
>
> This does **not** validate the guard's reasoning. His figure predicts 126 per 300, which is close to 132, and 0.42 would be correct if the alarms never overlapped while keeping the same individual probabilities. That is a different model from the one stated. To test it, check the logs for nights with two or more alarms, and check whether each alarm's own rate changed. A count near a prediction does not show that the model behind it is right.
