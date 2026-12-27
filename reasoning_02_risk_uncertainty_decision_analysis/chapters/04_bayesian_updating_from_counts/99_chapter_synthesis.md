## Chapter 4 Synthesis: Bayesian Updating from Counts

One idea runs through this chapter: **keep the possibilities that could have produced what you saw, and weight each by how readily it would have produced it.** Counting alarms, using Bayes' rule, multiplying odds and reweighting failure rates are all versions of this.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    RC["Reference class<br/>Which cases are like this one?"] --> PR["Prior P(H)"]
    DR["Detection rate P(E|H)"] --> LR["Likelihood ratio<br/>P(E|H) / P(E|not H)"]
    FA["False-alarm rate P(E|not H)"] --> LR
    PR --> UP["Update<br/>posterior odds = prior odds x LR"]
    LR --> UP
    CT["Count tree or Bayes' rule<br/>real alarms / all alarms"] -. "same calculation" .-> UP
    UP --> PO["Posterior P(H|E)"]
    PO --> NEW{"Next report:<br/>new observation or echo?"}
    NEW -- "Adds something new" --> AGAIN["Posterior becomes the prior<br/>Apply what this report adds"]
    NEW -- "Pure copy, LR = 1" --> SAME["Belief stays put"]
    AGAIN --> UP
    GRID["Grid of failure rates<br/>each with a prior weight"] --> W["Reweight each rate by<br/>how likely it made the record"]
    REC["Short record<br/>of trials"] --> W
    W --> SPR["Posterior spread"]
    SPR --> NEXT["Chance the next trial fails"]
    PO --> DEC{"Above or below<br/>break-even?"}
    NEXT --> DEC
    COST["Cost of acting vs<br/>loss from missing"] --> DEC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when you ask... | Use the second when you ask... | Failure mode |
| --- | --- | --- | --- |
| $P(E \mid H)$ vs $P(H \mid E)$ | "If the problem is real, how often do I see this sign?" | "I see the sign. How likely is the problem?" | Reading a 90% detection rate as a 90% chance of a problem |
| False-alarm rate vs share of alarms that are false | "Of the **non-problems**, how many get flagged?" | "Of the **flags**, how many are non-problems?" | Thinking a 5% false-alarm rate means only 5% of alarms are wrong |
| Detection rate vs likelihood ratio | "How often does the sign catch real cases?" | "How much more often does the sign appear when the claim is true than when it is false?" | Calling a sign strong when it is just as common without the problem |
| Probability vs odds | "What share of all cases?" | "How many cases for, per case against?" | Multiplying a probability by the LR. Convert first: odds $o$ means probability $o/(1+o)$ |
| New observation vs echo | Someone looked separately, so apply $LR_{2 \mid 1}$ | Someone repeated the first report, so the LR is 1 | Counting copies and growing confident for no reason |
| Two-claim update vs grid of rates | The question is yes or no: is there a problem? | The question is "how often does it fail?" | Treating "no failures yet" as "failure rate is 0%" |
| Posterior vs decision | "How likely is it?" | "Is it likely enough to act, given the costs?" | Ignoring a 10% risk because it is below 50% |

### Interleaved Practice Set

Before opening each answer, decide which tool fits: counts, odds, an echo check or a grid.

> [!question] Problem 1: Three red lights  
> 2% of shipments have a count error. A scanner flags 90% of shipments with errors and 6% of correct ones. A shipment is flagged. The flag then appears on a dashboard and in a supervisor's email, both fed by that one scan.
>
> A manual check costs $200 and would catch any error. A missed error costs $2,000. How likely is an error, and should you check?

> [!check]- Answer & Why  
> **Count 5,000 shipments.** 100 have errors and 90 of those are flagged. 4,900 are correct and 294 of those are flagged.
>
> $$
> P(\text{error} \mid \text{flag}) = \frac{90}{90 + 294} = \frac{90}{384} \approx 23\%
> $$
>
> **The echoes add nothing.** There was one scan, so there is one update. Counting it three times would multiply the prior odds by $15^3$ and give about 99%.
>
> **Check the shipment.** Break-even is $200 / 2{,}000 = 10\%$, and 23% is above it. The error is still unlikely, but checking is worth it.

> [!question] Problem 2: Ten clean runs, then a failure  
> A new process has one of three failure rates: 0%, 10% or 30%, equally likely at the start. It runs 10 times with no failures. Your rule is to launch only if the chance that the next run fails is below 5%.
>
> 1. Do you launch?
> 2. Before launch, an 11th run fails. What now?

> [!check]- Answer & Why  
> **1. Weight each rate by the chance of 10 clean runs.**
>
| Rate | Likelihood | Posterior |
| --- | --- | --- |
| 0% | 1 | 72.6% |
| 10% | $0.9^{10} \approx 0.349$ | 25.3% |
| 30% | $0.7^{10} \approx 0.028$ | 2.1% |
>
> Chance the next run fails: $0.253(0.10) + 0.021(0.30) \approx 3.1\%$. **Launch** under the rule. This is not proof of a 0% rate, and the 72.6% depends on how the grid was built.
>
> **2. Yesterday's posterior is now the prior.** Multiply each weight by the chance of a failure, then rescale. The 0% rate drops out, leaving about 80% on 10% and 20% on 30%. The next-run failure chance is about **14%**, so **do not launch**.

> [!question] Problem 3: The demo that "fits"  
> A colleague says, "70% of successful launches had a live demo, and ours has one. That supports success." You learn that 84% of failed launches also had a demo. Overall, 20% of launches succeed. What should you now believe?

> [!check]- Answer & Why
>
> $$
> LR = \frac{0.70}{0.84} = \frac{5}{6}
> $$
>
> Prior odds are $1:4$. Posterior odds are $\frac{1}{4} \times \frac{5}{6} = \frac{5}{24}$, so the probability is $5/29 \approx 17\%$.
>
> The demo **lowers** the chance from 20% to 17%. It is common among successes but even more common among failures. This does not show that demos cause failure.

> [!question] Problem 4: Which starting point?  
> A login monitor flags 95% of break-ins and 5% of normal logins. Among all logins, 1 in 1,000 is a break-in. Among logins from a new country, 1 in 20 is. A new-country login is flagged. One analyst says the chance of a break-in is about 2%, another says 50%. Who is right?

> [!check]- Answer & Why  
> The LR is $0.95 / 0.05 = 19$.
>
> - Using all logins: odds $\frac{1}{999} \times 19$, or about **1.9%**.
> - Using new-country logins: odds $\frac{1}{19} \times 19 = 1$, or **50%**.
>
> **50% is the better answer**, provided the 95% and 5% rates also hold for new-country logins.
>
> Check one thing: does the monitor flag logins *because* they come from a new country? If so, you would be using the same clue twice, once in the prior and again in the flag. You would then need the flag rates measured among new-country logins only.

### Novel Transfer Challenge

> [!question] The silent pond  
> A developer wants to drain a pond. Before any survey, you put the chance that a protected frog still lives there at 60%. If frogs are present, a night visit hears them 30% of the time. If they are absent, nothing is ever heard by mistake.
>
> Five visits on separate nights hear nothing. Assume these visits are independent, given whether frogs are present. Delaying the work costs $5,000 and avoids any harm. Draining a pond that still has frogs costs $50,000.
>
> 1. How likely is it that frogs are present? Should the developer drain?
> 2. How many silent nights in total would justify draining?
> 3. You then learn that all "five visits" were five volunteers on the **same cold night**, when frogs might all stay quiet. What changes?

> [!check]- Answer & Why  
> **1. Silence is evidence, with a likelihood under each claim.**
>
> - If frogs are present, five silent nights have probability $0.7^5 \approx 0.168$.
> - If frogs are absent, the probability is 1.
>
> So the LR is about 0.168. Prior odds are $60:40 = 1.5$, and posterior odds are $1.5 \times 0.168 \approx 0.252$. The chance frogs are present is about **20%**.
>
> Break-even is $5{,}000 / 50{,}000 = 10\%$. Since 20% is higher, **do not drain yet**, even though the frogs are probably gone.
>
> **2. Eight silent nights.** Seven leave the chance at about 11%. Eight bring it to about 8%, below break-even.
>
> **3. The five reports share one condition: the cold night.** Their silences are not separate pieces of evidence. If the cold made all five outcomes move together completely, they count as at most one visit. With an ordinary 30% detection rate, that would give odds of $1.5 \times 0.7 = 1.05$, or about **51%**.
>
> A cold night probably has a detection rate below 30%. That makes the silence weaker still and leaves the chance somewhere between 51% and the original 60%. Survey again on separate, suitable nights.
>
> **What you combined:** zero observed events, likelihood ratios, echoes and a break-even decision.

**Before writing any conclusion, ask:** Which group am I starting from? How often would I see this if I were wrong? Who actually looked? What would it cost to be wrong?
