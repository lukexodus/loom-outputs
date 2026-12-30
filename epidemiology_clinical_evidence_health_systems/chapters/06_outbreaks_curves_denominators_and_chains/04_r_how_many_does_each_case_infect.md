## R: How Many Does Each Case Infect?

### Advance Organizer

You can already read an outbreak curve by onset date, tell a shared source from person-to-person spread, and compute an attack rate. Those tools describe what **has happened**. This unit asks what happens **next**.

| Question | Tool |
| --- | --- |
| When did people get sick? | Epidemic curve |
| What share of those exposed got sick? | Attack rate, secondary attack rate |
| **Is each batch of cases bigger or smaller than the last?** | **Reproduction number (this unit)** |

**Refresher:** the *secondary attack rate* is the share of a case's contacts who become infected. *Adding* puts on the same amount each step, while *multiplying* scales by the same factor each step.

All outbreak numbers below are invented for teaching unless a source is named.

> [!question] Entry Prediction  
> A *generation* is one link in a chain of spread: the people infected by the previous batch of cases.
>
> A city's latest generation has 1,000 new cases. New control measures mean each case now infects **0.9** people on average, and this holds. Over the next 10 generations, about how many more people get infected?
>
> A) None B) About 100 C) About 900 D) More than 5,000

> [!check]- Answer & Why  
> **D, about 5,860.** The next generation is 900, then 810, then 729, and so on. Each batch is smaller, but each one is still made of real people. The 10th batch still has about 349 cases. Shrinking is different from stopping.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete chain

A cough illness arrives in a student dormitory. Ana has it first. An arrow means "infected".

```mermaid
flowchart TD
    A["Generation 0: Ana"] --> B["Ben"]
    A --> C["Cara"]
    B --> D["Dev"]
    B --> E["Ema"]
    B --> F["Fay"]
    C --> G["Gil"]
```

Ana infects 2. In the next generation, Ben infects 3 and Cara infects 1. Their **average** is still 2. So the generations run 1, then 2, then 4.

The number that matters for the chain is the average across cases, even though individual people differ.

#### Step 2: The same idea as a table

Start with 80 new cases and try three different averages.

| Generation | Each case infects 2 | Each case infects 1 | Each case infects 0.5 |
| --- | --- | --- | --- |
| 0 | 80 | 80 | 80 |
| 1 | 160 | 80 | 40 |
| 2 | 320 | 80 | 20 |
| 3 | 640 | 80 | 10 |
| **Pattern** | **Growth** | **Plateau** | **Decline** |

A *plateau* means new cases hold level. People are still getting sick, 80 of them every generation.

#### Step 3: The abstract rule

The **reproduction number** is the average number of people that one case infects. Each generation is the previous one multiplied by it:

$$
\text{next generation} = R \times \text{current generation}
$$

After $n$ generations, if $R$ stays the same:

$$
\text{new cases in generation } n = \text{starting cases} \times R^n
$$

There are two versions, and they answer different questions.

| Name | Plain meaning |
| --- | --- |
| **Basic reproduction number**, $R_0$ ("R-nought") | Average infections per case at the start, when nobody is immune and nobody has yet acted to stop spread |
| **Effective reproduction number**, $R$ (often $R_t$, "R at time t") | Average infections per case under the conditions that exist now |

The **threshold at one** is the dividing line:

- $R > 1$: each generation is larger than the last (growth).
- $R = 1$: each case replaces itself (plateau).
- $R < 1$: each generation is smaller than the last (decline).

#### Worked example

**Situation:** each case has, on average, 20 close contacts (people exposed enough to catch it) during the whole time the case is *infectious* (able to pass it on). The secondary attack rate is 10%. The current generation has 50 cases.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find $R$ | $20 \times 0.10 = 2$ | Contacts exposed, times the share who catch it, gives infections per case |
| 2. Compare with 1 | $2 > 1$ | This sets the direction before any forecasting |
| 3. Step the chain | 50 → 100 → 200 → 400 | Each generation's cases become the next generation's sources |
| 4. Conditions change: contacts fall to 8 | $8 \times 0.10 = 0.8$ | $R$ describes current conditions, so it must be recalculated |
| 5. Step on from 400 | 400 → 320 → 256 → about 205 | Multiply by the new $R$, starting from where the outbreak is now |

Step 5 starts at 400, not 50. Lowering $R$ changes what comes next, but it does not remove the cases already there.

#### Your turn (faded example)

> [!question] Finish the chain  
> Each case has 25 close contacts while infectious, the secondary attack rate is 8%, and the current generation has 500 cases.
>
> 1. *Done for you:* $R = 25 \times 0.08 = 2$, so the outbreak is growing.
> 2. Contacts fall to 10. What is the new $R$?
> 3. What are the next two generations?
> 4. What is the largest number of contacts per case at which the outbreak does not grow?

> [!check]- Answer & Why  
> 2. $R = 10 \times 0.08 = 0.8$. Fewer exposures mean fewer chances to pass it on.  
> 3. $500 \times 0.8 = 400$, then $400 \times 0.8 = 320$.  
> 4. Set $R = 1$: contacts $\times\ 0.08 = 1$, so contacts $= 12.5$. This is an average, so a fraction is fine. Above 12.5 the chain grows, and below it the chain shrinks.

### First-Principles Mechanism & Misconceptions

#### Why $R$ can change

A germ does not infect anyone by itself. Each new infection needs an exposure, and that exposure has to succeed.

```mermaid
flowchart LR
    H["Crowding and behaviour"] --> K["Contacts per infectious case"]
    I["Germ, type of contact, air flow, immunity"] --> S["Share of contacts infected"]
    K --> R["R: infections per case"]
    S --> R
    R --> U["Above 1: growth"]
    R --> P["Equal to 1: plateau"]
    R --> D["Below 1: decline"]
```

The germ matters, but it is only one input. The formula "contacts × secondary attack rate" is a simplification that treats cases and contacts in terms of averages. It still shows the causal levers.

#### Misconception 1: "$R_0$ is a fixed property of the germ"

> [!question] Predict  
> The same germ reaches two places where nobody is immune. The secondary attack rate is 10% in both. In a scattered farming village, a case has 6 close contacts. In a packed hostel, a case has 30. What is $R_0$ in each?

> [!check]- Answer & Why  
> Village: $6 \times 0.10 = 0.6$. Hostel: $30 \times 0.10 = 3$. The same germ tends to die out in one place and grows in the other, because people meet differently.

**Refute:** if $R_0$ belonged to the germ alone, both answers would match.

**Repair:** read $R_0$ as belonging to a germ **in a particular population and setting**. Measles is often quoted as 12 to 18. However, a 2017 systematic review (Guerra and colleagues, *Lancet Infectious Diseases*) found published estimates from about 4 to about 200. Differences in settings and in calculation methods both contribute. A borrowed value should prompt the question "measured where, when and how?"

#### Misconception 2: "Once $R$ is just below 1, new cases stop"

> [!question] Predict  
> Two cities each have 1,000 cases in the current generation. City X has $R = 0.9$ and City Y has $R = 0.5$. How big is the third generation from now in each?

> [!check]- Answer & Why  
> City X: $1000 \times 0.9^3 = 729$. City Y: $1000 \times 0.5^3 = 125$. Both are declining, but at very different paces per generation.

**Refute:** City X is below the threshold and still has 729 new cases three generations later.

**Repair:** being below 1 sets the **direction**. How far below 1, and how many cases you start with, set how long the tail is. If control measures are lifted during the tail and $R$ rises above 1, growth resumes from the cases still there.

#### Where the simple model needs care

- **Small numbers are noisy.** With three cases, all might happen to infect nobody even though $R = 2$. A few might also cause a short flare when $R < 1$. $R$ is an average.
- **Real curves blur the generations.** People are infected on different days, so an epidemic curve rarely shows neat separate steps.
- **Recent bars can mislead.** Reporting delay makes the latest onset dates look low, which can fake $R < 1$.
- **Detection must be steady.** Suppose you find half of all cases in both of two generations: 20 then 30 still gives the true ratio of 1.5. If detection jumps from half to all, you see 20 then 60, and $R$ falsely looks like 3.

### Contrasting Cases

| Case | What you see | Reading |
| --- | --- | --- |
| **A. Big cut, still growing** | $R$ falls from 3 to 1.5 (a 50% relative cut) | Above 1, so growth continues, more gently |
| **B. Smaller cut, now shrinking** | $R$ falls from 1.2 to 0.9 (a 25% relative cut) | Crosses 1, so the direction flips |
| **C. Plateau** | 200 new cases, generation after generation | $R = 1$; the outbreak is ongoing |
| **Non-example** | 60 of 200 wedding guests fall ill from one dish, with no onward spread | A 30% attack rate from a shared source, with no person-to-person chain for $R$ to describe |

Compare A and B. A headline saying "transmission halved" reports a **relative** change. You need the starting $R$ to know whether cases will now fall, just as you need a baseline risk to interpret a relative risk reduction.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the same germ can have $R$ above 1 this month and below 1 next month.

> [!check]- Answer & Why  
> $R$ depends on how many people each case exposes and what share of them become infected. Changes in behaviour, crowding, air flow or immunity can change either one. The germ can stay the same while the conditions for spread change. A complete answer links the change in conditions to one of those two quantities, then to the threshold at 1.

> [!question] 2. Discrimination  
> Label each as $R_0$, effective $R$, secondary attack rate or attack rate.
>
> (a) 12 of a patient's 48 household and work contacts became infected.  
> (b) Early in an outbreak of a new germ, before any immunity or precautions, cases averaged 2.5 infections each.  
> (c) After schools changed routines, cases now average 0.9 infections each.  
> (d) 90 of 300 people at a camp became ill.

> [!check]- Answer & Why  
> (a) Secondary attack rate, $12/48 = 25\%$: a share of one case's contacts. (b) $R_0$: the starting conditions, in that population. (c) Effective $R$: current conditions. (d) Attack rate, 30%: a share of an exposed group. Both attack rates are proportions and cannot exceed 100%. A reproduction number counts people infected per case and can be larger than 1.

> [!question] 3. Novel transfer  
> A town official says: "Measles has an $R_0$ of 15, so our 20 cases will produce 300 more." Local tracing shows that the previous 20 cases, under current conditions, infected 14 people in total. Judge the claim.

> [!check]- Answer & Why  
> The local effective $R$ is $14/20 = 0.7$, which projects about 14 cases in the next generation, not 300. The official applied a basic number from other conditions to the town as it is now. Two cautions remain: 20 cases is a small sample, so chance matters, and missed cases or changing conditions could alter the estimate. "Below 1" also does not mean the town can stop watching.

> [!question] 4. Spiral link: adding versus multiplying  
> Outbreak P runs 100 → 150 → 200 → 250. Outbreak Q runs 100 → 150 → 225 → about 338. Which has a constant $R$? What is happening to $R$ in the other? Which would be a straight line on a ratio (log) axis, plotted by generation?

> [!check]- Answer & Why  
> **Q** has a constant $R$ of 1.5, because every step multiplies by 1.5. It is therefore the straight line on a ratio axis. **P** adds 50 each time, so its ratios are 1.5, then about 1.33, then 1.25. Its $R$ is falling but still above 1. Rising case counts and a falling $R$ can happen together.

### Retention Anchors

**Primitives**

- $R_0$: infections per case at the start, with no immunity or control, in a given setting.
- Effective $R$: infections per case under current conditions.
- Threshold at one: above grows, equal holds, below declines.

**Causal edges**

- Contacts per case × share infected → $R$
- $R$ × current generation → next generation
- Change in conditions → change in $R$ → new direction or pace, starting from current cases

**Refuted misconceptions**

- ~~$R_0$ is fixed for a germ.~~ It depends on population, setting and how it was estimated.
- ~~$R$ just below 1 ends the outbreak at once.~~ Cases shrink generation by generation and can leave a long tail.
- ~~A big percentage cut in $R$ guarantees decline.~~ What matters is whether the new $R$ is below 1.
