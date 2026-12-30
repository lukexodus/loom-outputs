## Averages Hide Superspreaders

*All town and village numbers below are invented for teaching. Their results follow by arithmetic from the stated rules. Real-world findings are cited.*

### Advance Organizer

You already have $R$, the **average** number of people each case infects. You also know that small groups wobble: with only a few draws, luck can push results far from the average.

We need both ideas first, because this unit is about what an average leaves out, and why that matters most when cases are few.

| Already secured | This unit adds | Used next |
| --- | --- | --- |
| $R$, chance, herd immunity, control layers | How unevenly cases spread, and where to aim control | Judging an outbreak dashboard |

> [!question] Entry Prediction  
> Two diseases both have $R = 2$.
>
> - In **Even Town**, every case infects exactly 2 people.
> - In **Lumpy Town**, 9 cases in 10 infect nobody, and 1 case in 10 infects 20.
>
> One infected traveller visits each of 100 separate villages. For each disease, in about how many villages does the outbreak stop by itself? Commit to two numbers.

> [!check]- Answer & Why  
> **Even Town: 0. Lumpy Town: about 92.**
>
> In Even Town, every chain goes 1, 2, 4, 8 while there are still plenty of people to infect. In Lumpy Town, 90 first travellers in 100 infect nobody, and a few later chains also die. The other villages, about 8, grow fast enough to keep the average at 2.

### Intuition to Formalism

#### Step 1: Ten cases, three patterns

Each number is how many people one case infected. Each row totals 20, so each row has an average of 2.

| Pattern | Ten cases | Share caused by the top 2 cases |
| --- | --- | --- |
| A: identical | 2 2 2 2 2 2 2 2 2 2 | $4/20 = 20\%$ |
| B: mild variation | 0 1 1 1 2 2 2 3 3 5 | $8/20 = 40\%$ |
| C: very uneven | 0 0 0 0 0 0 1 1 2 16 | $18/20 = 90\%$ |

Row B is the sort of spread luck can produce even when everyone is equally infectious. Row C is far more uneven than that.

The single case with 16 is a **superspreading event**: one case or one gathering that produces many times more new infections than $R$.

The unevenness in row C is called **overdispersion**: case-to-case counts vary *more than luck alone would produce*.

#### Step 2: Follow 100 villages

| After one traveller arrives | Even Town | Lumpy Town |
| --- | --- | --- |
| Villages with no first-round infections | 0 | about 90 |
| Average first-round infections per village | 2 | 2 |
| Average second-round infections per village | 4 | 4 |
| Villages with no second-round infections | 0 | about 91 |
| Villages with 80 or more second-round infections | 0 | about 1 |

A "round" is one step along the chain of who infected whom.

The averages match. The experiences do not. In Lumpy Town, roughly 9 villages share all the second-round cases, which is about 45 cases each.

#### Step 3: The rule

$$
R = \text{average secondary cases per case}
$$

$R$ tells you the expected growth over many cases. It does **not** tell you what a typical case does.

With the same $R$, more overdispersion means:

1. more introductions fizzle, and
2. the ones that take off can do so explosively.

A study of several diseases reported this pattern: strong superspreading can ignite explosive epidemics, but the same volatility makes fizzling more likely. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7094981)

Papers often summarise unevenness with a number called $k$. It runs opposite to what you might expect: a smaller $k$ means more uneven spread. For SARS in Singapore, the estimate was 0.16, which is very uneven. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7094981)[nature.berkeley.edu](https://nature.berkeley.edu/~getz/Preprints/LloydSmith_Nature_Total.pdf)

> [!question] Faded check  
> Ten cases infect: 0, 0, 0, 0, 0, 0, 0, 3, 3, 9.  
> Find $R$, the share of cases that infect nobody, and the share of transmission caused by the biggest case.

> [!check]- Answer & Why  
> Total is 15, so $R = 15/10 = 1.5$. Seven of ten (70%) infect nobody. The biggest case causes $9/15 = 60\%$.
>
> Most cases here infect fewer people than $R$. A few large counts pull the average up.

### First-Principles Mechanism & Misconceptions

#### Why the same average behaves differently

At the start, the whole outbreak depends on one or two people. In Lumpy Town, the first draw is either 0 or 20, never 2.

Even a big first event is not a guarantee. The chance that all 20 new cases infect nobody is $0.9^{20}$, about 12%.

With many cases, luck averages out. Take 1,000 Lumpy Town cases. You expect about 100 to be big spreaders, giving about 2,000 new cases. About 96 times in 100, the total lands between 1,620 and 2,380.

So unevenness matters most when cases are few: at the start of an outbreak, or near its end.

#### Misconception: "If $R$ is 2, each person infects about two others"

> [!question] Predict  
> A new disease has $R = 2$. Ten travellers arrive separately, and none infects anyone. An official says, "That proves $R$ is below 1 here." Using Lumpy Town, how surprising is this result?

> [!check]- Answer & Why  
> **Not very surprising.** The chance is $0.9^{10}$, about 35%, even though $R = 2$.
>
> **Refute:** $R = 2$ is a total divided by a number of cases. No individual has to infect 2. In Lumpy Town, *nobody* does.
>
> **Repair:** Read $R$ as "new cases per case, averaged over many cases". Then ask how unevenly those new cases are shared.

#### Is a superspreader a special kind of person?

Not necessarily. The person, the setting and the timing can all matter.

At a 2.5-hour choir practice in Washington State in 2020, 61 people attended, including one with symptoms. Investigators reported 32 confirmed and 20 probable secondary COVID-19 cases, an attack rate of 53.3% to 86.7%. They noted that people who release unusually many airborne particles might have contributed. [cdc](https://www.cdc.gov/mmwr/volumes/69/wr/mm6919e6.htm)

In Hong Kong's early COVID-19 data, social settings were linked to more secondary cases than households. An estimated 19% of cases seeded 80% of local transmission. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/32943787/)

"Superspreading **event**" is often the more useful phrase, because it points to conditions you can change without blaming a person.

### Where Control Pays Off

#### Limiting big events

Suppose a rule stops any one case from infecting more than 5 people, and the blocked infections do not happen elsewhere.

| Policy | Even Town $R$ | Lumpy Town $R$ |
| --- | --- | --- |
| No action | 2 | $0.1 \times 20 = 2$ |
| Cap each case at 5 | 2 (cap never used) | $0.1 \times 5 = 0.5$ |
| Halve everyone's transmission | 1 | 1 |

In Lumpy Town, the cap changes what only 1 case in 10 does, yet pushes $R$ well below 1. The catch: you must be able to identify and limit the risky conditions **before** the event.

#### Backward contact tracing

**Forward contact tracing** starts with a case and asks, "Whom did you infect?"

**Backward contact tracing** asks, "Where did you catch it?" It then traces forward from that source to find the others it infected.

```mermaid
flowchart TD
    S["Source: infected 20"]
    A["Case you found"]
    B["19 others from<br/>the same source"]
    C["Found case's own infections:<br/>none, 9 times in 10"]
    S -->|infected| A
    S -->|infected| B
    A -->|forward trace| C
    A -.->|1. trace back| S
    S -.->|2. then trace forward| B
```

**Worked example, Lumpy Town**

1. You find a case who was infected inside the town.
2. Their source cannot be a non-spreader, since non-spreaders infect nobody.
3. So the source infected 20, and 19 others are waiting to be found.
4. Tracing only forward from your case finds 2 on average, and usually none.

The reason: **big spreaders leave more cases behind, so a found case is likely to lead back to one.**

> [!question] Faded example  
> Of 100 cases, 70 infect nobody, 20 infect 2 each, and 10 infect 16 each.  
> Pick one of the *newly infected* people. What is the chance their source infected 16? How does that compare with the 10% share of such spreaders among all cases?

> [!check]- Answer & Why  
> New infections are $20 \times 2 = 40$ plus $10 \times 16 = 160$, for 200 in total ($R = 2$).
>
> The chance is $160/200 = 80\%$, not 10%. You picked a random **infection**, not a random **spreader**. A source with 16 infections gets 16 chances to be picked through them.

A modelling study of COVID-19 estimated that backward tracing would reach a source with 3 to 10 times more infections than average, typically raising the share of later cases prevented by a factor of 2 to 3. This was a model, not a field trial. [research.ed.ac.uk](https://www.research.ed.ac.uk/en/publications/implication-of-backward-contact-tracing-in-the-presence-of-overdi/)

Speed matters. With 4 to 6 days between infection generations, slow tracing may reach people after they have already passed it on. [lshtm](https://lshtm.ac.uk/node/118466)

### Contrasting Cases

| Situation | Superspreading? | Why |
| --- | --- | --- |
| $R = 2$; 1 case in 10 infects 20 | Yes | Far above the average |
| $R = 0.8$; 4 cases in 100 infect 20, the rest nobody | Yes | Big events can occur even when $R < 1$ |
| Nearly every case infects about 12 | No | Large spread, but typical for this disease |
| Equally infectious people, $R = 2$; one infects 4 | No | Ordinary luck |
| **Non-example:** a contaminated water pipe makes 60 people ill | No | Shared source, not one person's onward spread |

For scale: if everyone were equally infectious with $R = 2$, the standard luck-only calculation gives about 14 cases in 100 infecting nobody, and about 1 in 900 infecting 8 or more.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two sentences why a disease with $R = 2$ can fizzle after most introductions.

> [!check]- Answer & Why  
> $R$ is an average, and a few very large counts can supply most of it while most cases infect nobody. One introduction is a single draw, so it usually lands on "nobody".

> [!question] 2. Discrimination  
> Disease X: 100 cases each infect 3. Disease Y: 95 cases infect nobody and 5 infect 30 each. Which has the higher $R$? Which shows superspreading?

> [!check]- Answer & Why  
> X has $R = 3$. Y has $R = 150/100 = 1.5$. **Y** shows superspreading despite its lower $R$. Superspreading is about unevenness, not how large the average is.

> [!question] 3. Novel transfer: a policy  
> For disease Y, compare (a) capping each case at 10 infections with (b) cutting every case's transmission by 40%. Find both values of $R$ and state one assumption you would check.

> [!check]- Answer & Why  
> (a) $R = 0.05 \times 10 = 0.5$. (b) $R = 1.5 \times 0.6 = 0.9$. Both are below 1, and the cap goes further.
>
> Check that risky events can be identified in advance, that people follow the cap, and that the activity does not simply move elsewhere. Also weigh the costs and harms of each policy.

> [!question] 4. Novel transfer: a study claim  
> A report says, "We traced our cases back to their sources. Those sources infected 11 people on average, so $R = 11$." Judge it.

> [!check]- Answer & Why  
> **The conclusion does not follow.** Tracing back from cases over-selects big spreaders and can never land on someone who infected nobody. This is a form of selection bias. Estimating $R$ needs the secondary counts for a fair set of cases, including the zeros.

> [!question] 5. Spiral link: luck and herd immunity  
> In Lumpy Town, a random half of people become fully immune. What is the new $R$? Can one case still infect 10 or more people who would otherwise have been among its 20?

> [!check]- Answer & Why  
> $R = 2 \times 0.5 = 1$, which is the threshold. **Yes.** A would-be event of 20 still reaches 10 or more about 6 times in 10, because each contact is immune with only a 50% chance.
>
> An average at the threshold does not rule out a large single event. With few cases, luck still decides a lot.

### Retention Anchors

**Primitives**

- **Superspreading event:** one case or gathering producing far more infections than $R$.
- **Overdispersion:** case-to-case variation beyond what luck alone gives.
- **Backward contact tracing:** find the source, then trace forward from it.

**Causal edges**

- Uneven spread + few cases → frequent fizzles and occasional explosions.
- Many cases → luck averages out and totals become more predictable.
- Big spreaders make more cases → a found case often leads back to one.
- Transmission concentrated in big events → limiting those events can cut $R$ sharply.

**Refuted**

- "$R = 2$ means each person infects about two."
- "A few introductions with no spread prove the disease cannot spread."
- "A superspreading event must be one blameworthy person."
