## Chapter 3 Synthesis: Does Screening Save Lives?

The chapter in one line: **finding disease earlier can improve survival figures without anyone living longer, so count deaths across similar groups and then weigh the harms.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Screening: test people without symptoms"]
    S --> E["Some cases found earlier"]
    S --> SL["Slow cases caught more often"]
    S --> H["Harmless disease also found"]
    S --> FA["False alarms and follow-up tests"]

    E --> LT["Lead-time bias"]
    SL --> LEN["Length-time bias"]
    H --> OD["Overdiagnosis"]

    LT --> SURV["Survival figures look better"]
    LEN --> SURV
    OD --> SURV
    SURV --> ENT["More enthusiasm for screening"]
    ENT --> S

    E --> ACT["Earlier treatment"]
    ACT -->|"only if it delays death"| REAL["Fewer disease deaths"]

    REAL --> CMP["Test it: everyone invited vs similar people not invited"]
    CMP --> NNS["Absolute benefit and NNS"]

    OD --> OT["Overtreatment harm"]
    NNS --> LEDGER["Screening ledger"]
    OT --> LEDGER
    FA --> LEDGER
```

### Side-by-Side Discrimination Table

**Three ways survival can mislead**

| Concept | What goes on | Clue to look for | Common mistake |
| --- | --- | --- | --- |
| **Lead-time bias** | The clock starts earlier for the same case | Longer survival, same age at death | Counting earlier knowledge as extra life |
| **Length-time bias** | Periodic tests over-collect slow cases | Screen-found and symptom-found groups are compared | Thinking a lead-time correction makes the groups alike |
| **Overdiagnosis** | Disease that would never have hurt is added to the count | Diagnoses rise and stay up, while advanced cases and deaths barely move | Counting every treated survivor as saved |

**Pairs that are easy to swap**

| A vs B | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **Survival** vs **mortality** | Describing time lived after diagnosis | Judging whether screening prevents death | Earlier diagnosis looks like a benefit |
| **Overdiagnosis** vs **false alarm** | The disease is really there but would never hurt | The test flags disease that isn't there | Harms get missed or counted wrongly |
| **Disease-specific** vs **all-cause mortality** | Asking whether deaths from the target disease fell | Asking whether deaths overall fell | A narrow gain is read as longer life overall |
| **Relative** vs **absolute reduction** | Comparing the proportional effect | Deciding what it means for a given crowd | "20% fewer" is read as a 20% personal chance of rescue |
| **Per invited** vs **per screened** | Judging what offering a program achieves | Describing results among those who attended | Numbers with different denominators get compared |

### Interleaved Practice Set

All figures below are made up for practice.

> [!question] 1. The brochure  
> A clinic reports that 90% of screen-found patients are alive at five years, compared with 50% of symptom-found patients. It concludes that screening saves 40 lives per 100. Give three reasons the gap could appear even if screening saved nobody. What would you ask for instead?

> [!check]- Answer & Why
>
> - **Lead time:** screen-found patients had their clocks started earlier.
> - **Length-time bias:** periodic testing tends to catch slower disease, which may have a better outlook anyway.
> - **Overdiagnosis:** some screen-found patients had disease that would never have killed them.
>
> Ask for **disease deaths per 1,000 among everyone invited** and among similar people not invited, from the same starting point and over the same period. The 40-point survival gap cannot be turned into 40 lives saved.

> [!question] 2. Two clocks, two windows  
> **Part A.** Without screening, Ana would notice symptoms at 67 and die at 70. Screening finds her disease at 63. What is her survival from diagnosis if her death stays at 70? What if it moves to 72?
>
> **Part B.** A perfect test is offered every 2 years, and everyone attends. Disease onset is random relative to the test dates. What is the chance of catching a case with a 4-year detectable window? With a 6-month window?

> [!check]- Answer & Why  
> **Part A.** Without screening, survival is 3 years.
>
> - Death at 70: survival becomes 7 years. She now counts as a five-year survivor but gains no life. Lead time $L = 4$ and extra life $E = 0$.
> - Death at 72: survival becomes 9 years. The measured gain is $L + E = 4 + 2 = 6$ years, but only **2 years** are extra life.
>
> **Part B.**
>
> - 4-year window: 100%, because at least one test must fall inside it.
> - 6-month window: $6/24 = 25\%$.
>
> The test is equally accurate in both cases. The slow disease simply gives it more chances, so the screen-found group fills up with slow cases.

> [!question] 3. Fill the ledger  
> A trial randomly assigns 20,000 people to two equal groups and follows them for 10 years.
>
| Per 10,000 people | Not invited | Invited |
| --- | --- | --- |
| Diagnoses | 200 | 260 |
| Deaths from the disease | 50 | 40 |
| Deaths from any cause | 800 | 795 |
| False alarms from screening | 0 | 1,200 |
>
> Screening stopped early in the follow-up, and the gap in diagnoses never closed. Convert the results to per 1,000 invited, find the NNS, and interpret them.

> [!check]- Answer & Why
>
> - **Disease deaths:** 5 vs 4 per 1,000, so 1 fewer. This is a 20% relative reduction.
> - **NNS:** $1000 \div 1 = 1000$ people invited, over 10 years, to prevent one disease death.
> - **All-cause deaths:** 80 vs 79.5 per 1,000. The difference is tiny and may be hard to tell from chance. That does not prove there is no effect.
> - **Overdiagnosis:** the lasting excess suggests about 6 extra diagnoses per 1,000, or roughly 6 for each disease death prevented.
> - **False alarms:** 120 per 1,000.
>
> The ledger shows a real benefit on disease deaths alongside substantial harms. Whether the trade is worth it depends partly on what people value. The table also leaves out harms from follow-up tests and treatment, which should be marked unknown rather than zero.

> [!question] 4. Widen the offer  
> The program in Problem 3 is extended to a group whose 10-year risk of disease death is 1 per 1,000. Assume the same 20% relative reduction and the same false-alarm rate. What changes?

> [!check]- Answer & Why
>
> - Deaths prevented fall to $1 \times 0.20 = 0.2$ per 1,000.
> - NNS rises to $1000 \div 0.2 = 5000$.
> - False alarms stay at 120 per 1,000, so there are now **600 per death prevented**, compared with 120 before.
>
> The test and its relative effect are unchanged, but the balance is much worse. Overdiagnosis would need its own estimate for this group.

### Novel Transfer Challenge

> [!question] The heart-alert watch  
> A company sells a watch that flags a silent heart rhythm condition (invented for this exercise). People who are flagged start a medicine meant to prevent stroke, which can also cause serious bleeding. The company reports:
>
> - Five-year survival is 96% for watch-found cases and 85% for symptom-found cases.
> - In a town that handed out free watches, diagnoses rose from 10 to 25 per 1,000 and stayed there.
> - The town's stroke rate was 6 per 1,000 both before and after.
>
> The company wants to give free watches to all adults, including 20-year-olds. Assess the claim and say what you would do before agreeing.

> [!check]- Answer & Why  
> **The survival gap** does not show benefit. It could come from earlier diagnosis (lead time), from catching longer-lasting silent cases more often (length-time bias), or from flagging cases that would never have caused harm (overdiagnosis).
>
> **The town data** are a warning sign: many more diagnoses with no visible fall in strokes. They do not settle the question. A before-and-after comparison can hide a benefit or create one, because other things change over time.
>
> **A better test:** randomly offer watches to some eligible adults and not to similar others. Follow everyone for a stated period and count, per 1,000 invited:
>
> - strokes and stroke deaths
> - all deaths
> - serious bleeding
> - false alerts and the follow-up tests they trigger
> - diagnoses and people started on medicine
>
> **Free watches are not free screening.** Trace the cascade from alert to appointment, tests, medicine and side effects.
>
> **The 20-year-olds** should not be added on the strength of this evidence. If their stroke risk is much lower, there is little to prevent, while false alerts and unnecessary treatment can still happen. Run a separate ledger for them.
>
> **Verdict:** benefit is unproven. That is different from proving the watch useless.

**Final check for any screening claim:** fewer deaths or bad outcomes, in whom, compared with what, over how long, and at what cost in harm?
