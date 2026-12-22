## Chapter 4 Synthesis: Bayes' Rule: Updating With Evidence

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Hypotheses: no overlap, nothing left out"] --> B["Priors: how common each one is"]
    C["Protocol: how the evidence reaches you"] --> D["Likelihoods: P(this evidence, given each hypothesis)"]
    R["Test error rates: sensitivity and false-positive rate"] --> D
    A --> D
    B --> E["Products: prior x likelihood"]
    D --> E
    E --> F["P(E): sum of ALL the products"]
    E --> G["Posterior: each product divided by P(E)"]
    F --> G
    D --> H{"Likelihood compared with P(E)"}
    F --> H
    H -->|"above"| I["Probability rises"]
    H -->|"below"| J["Probability falls"]
    H -->|"equal"| K["Probability stays put"]
    T["10,000-people count"] -.->|"same calculation in whole numbers"| E
    X["Protocol unknown"] -.->|"likelihoods undetermined"| D
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode | Self-check |
| --- | --- | --- | --- | --- |
| $P(E \mid H)$ vs $P(H \mid E)$ | You assume $H$ and ask how often $E$ follows | You saw $E$ and ask how believable $H$ is | Reading "99% sensitive" as "99% sure" | What comes after the bar? |
| Prior vs posterior | You have not yet used this evidence | You have used it | Ignoring how rare the condition was | Is the result already counted? |
| Sensitivity vs false-positive rate | Looking **with** the condition | Looking **without** it | Assuming the two must total 100% | Which group is my whole? |
| Likelihood vs $P(E)$ | Asking how well one explanation produces $E$ | Asking how often $E$ happens overall | Dividing by only some routes to $E$ | Did I add every row? |
| *What* you saw vs *how* you came to see it | The fact alone is the same under every procedure that could deliver it | Different procedures make that fact more or less likely | Calling two remaining options 50–50 | What rule produced this observation? |
| Test sensitivity vs sensitivity analysis | Finding positives among true cases | Changing an assumption and recomputing | One word, two unrelated jobs | Am I describing a test, or stress-testing my answer? |

### Interleaved Practice Set

> [!question] Problem 1: The night alarm  
> On a given night there is an intruder (prior 1%), a roaming cat (9%), or neither (90%). The alarm sounds with probability 95%, 40% and 1% respectively. It sounds. A neighbour says, "It catches 95% of intruders, so there's a 95% chance this is one."
>
> Find the three posteriors. Then say what goes wrong if you leave out "neither".

> [!check]- Answer & Why
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| Intruder | 0.01 | 0.95 | 0.0095 | 17.4% |
| Cat | 0.09 | 0.40 | 0.0360 | 66.1% |
| Neither | 0.90 | 0.01 | 0.0090 | 16.5% |
| **Total** | 1.00 |  | 0.0545 | 100% |
>
> The neighbour quoted $P(\text{alarm} \mid \text{intruder})$ instead of $P(\text{intruder} \mid \text{alarm})$.
>
> Without "neither", the sum is 0.0455, giving intruder 20.9% and cat 79.1%. These still total 100%, so the total cannot warn you that a route to the alarm is missing.

> [!question] Problem 2: Who gets tested?  
> A test has 90% sensitivity and a 5% false-positive rate. In the general population, 2% have the condition. At a clinic that tests only people with a certain symptom, 20% have it. Assume the error rates are the same in both groups.
>
> Find the posterior after a positive result in each setting. Why do they differ?

> [!check]- Answer & Why  
> Count 10,000 people in each setting.
>
| Setting | True positives | False positives | Posterior |
| --- | --- | --- | --- |
| General population | 180 | 490 | $180/670 \approx 27\%$ |
| Symptom clinic | 1,800 | 400 | $1800/2200 \approx 82\%$ |
>
> The rule for who gets tested changes the relevant group, and so changes the prior. "I tested positive" is not enough information until you know how you came to be tested.

> [!question] Problem 3: Two ways to hear "red"  
> A bag holds three cards: red/red, red/blue and blue/blue. One is drawn at random.
>
> - **Protocol A:** you are shown one randomly chosen face, and it is red.
> - **Protocol B:** a friend checks both faces and truthfully answers "yes" to "Is there any red?"
>
> Under each protocol, what is the probability that the card is red/red?

> [!check]- Answer & Why
>
| Card | Prior | Likelihood, A | Product, A | Likelihood, B | Product, B |
| --- | --- | --- | --- | --- | --- |
| Red/red | 1/3 | 1 | 1/3 | 1 | 1/3 |
| Red/blue | 1/3 | 1/2 | 1/6 | 1 | 1/3 |
| Blue/blue | 1/3 | 0 | 0 | 0 | 0 |
>
> - **A:** $\dfrac{1/3}{1/3 + 1/6} = \dfrac{2}{3}$
> - **B:** $\dfrac{1/3}{1/3 + 1/3} = \dfrac{1}{2}$
>
> Both rule out blue/blue. They differ in how readily the red/blue card produces what you learned.

> [!question] Problem 4: Guess the direction first  
> Machines A, B and C make 50%, 30% and 20% of all brackets. Their defect rates are 2%, 3% and 6%. You pick up a defective bracket.
>
> Before computing any posterior, say which machines become more probable and which less. Then find which machine is now most probable.

> [!check]- Answer & Why  
> $P(\text{defect}) = 0.010 + 0.009 + 0.012 = 0.031$.
>
> Compare each likelihood with 3.1%. A (2%) and B (3%) fall, while C (6%) rises. B falls only slightly because its rate is close to the average.
>
> The posteriors are A $10/31 \approx 32\%$, B $9/31 \approx 29\%$ and C $12/31 \approx 39\%$.
>
> C is most probable despite making the fewest brackets. That does not make it certain: most defective brackets (19 of every 31) still come from A or B.

### Novel Transfer Challenge

> [!question] The empty search  
> A lost hiker is in either the North valley (prior 60%) or the South valley (prior 40%). A search team sweeps the North valley. If the hiker is there, one sweep finds them 75% of the time. If not, it cannot find them. The sweep comes back empty.
>
> 1. What is the probability that the hiker is in the North now?
> 2. A second North sweep also finds nothing. It has the same 75% detection rate, whether or not the first one missed. What is the probability now?
> 3. Go back to the first sweep. You then learn that fog limited its detection rate to 37.5%. Redo part 1. What should the coordinator take from this?

> [!check]- Answer & Why  
> The evidence is "nothing found". Its likelihood is the **miss** rate for North and 1 for South.
>
> **1.** North: $0.6 \times 0.25 = 0.15$. South: $0.4 \times 1 = 0.40$.
>
> $$
> P(\text{North} \mid \text{empty}) = \frac{0.15}{0.55} = \frac{3}{11} \approx 27\%
> $$
>
> **2.** Yesterday's posterior is today's prior. North: $\frac{3}{11} \times \frac{1}{4} = \frac{3}{44}$. South: $\frac{8}{11} \times 1 = \frac{32}{44}$.
>
> $$
> P(\text{North} \mid \text{two empty sweeps}) = \frac{3}{35} \approx 9\%
> $$
>
> **3.** North: $0.6 \times 0.625 = 0.375$. South: $0.4$.
>
> $$
> P(\text{North} \mid \text{empty, fog}) = \frac{0.375}{0.775} \approx 48\%
> $$
>
> The same report, "we found nothing", moves North from 60% to 27% after a clear sweep but only to 48% after a foggy one. Ask how thoroughly the team could look before writing off a valley. An empty search lowers the probability, but it reaches zero only if a sweep could not have missed.
