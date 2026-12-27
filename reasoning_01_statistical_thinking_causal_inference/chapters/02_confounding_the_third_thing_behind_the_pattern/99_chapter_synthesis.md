## Chapter 2 Synthesis: Confounding: The Third Thing Behind the Pattern

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pattern: X and Y move together"] --> Q{"Where does the third thing Z sit?"}

    Q -->|"Z pushes X and Y"| F["Fork: Z is a confounder"]
    Q -->|"X changes Z, Z changes Y"| C["Chain: Z is a mediator"]

    H["Healthy-user bias:<br/>likely to do well, so chooses treatment"] --> F
    I["Confounding by indication:<br/>high risk, so gets treatment"] --> F

    F --> B["Built-in gap between groups"]
    B --> D["Effect inflated, masked or flipped"]
    B --> M["Unequal case mix"]
    M --> S["Simpson's paradox:<br/>slices and total point opposite ways"]

    F -->|"Z was measured"| ST["Split into strata:<br/>compare like with like"]
    ST --> W["Apply one common mix<br/>to both groups"]
    W --> L["Fair only for what was measured"]
    F -->|"Z was not measured"| L

    R["Random assignment"] -->|"stops Z from choosing the group"| A["Fair comparison as assigned,<br/>apart from chance"]

    C -->|"Split on Z while seeking the whole effect"| O["Over-adjustment:<br/>part of the effect is removed"]
    C -->|"Leave Z unsplit"| T["Whole effect stays in the comparison"]
```

### Side-by-Side Discrimination Table

| Confusable pair | First concept: use or recognize when | Second concept: use or recognize when | Test that separates them | Failure if confused |
| --- | --- | --- | --- | --- |
| **Confounder vs. mediator** | Z affects who gets X and separately affects Y | X changes Z, and Z then changes Y | Did X have a hand in this value of Z? | Leaving bias in, or removing part of the real effect |
| **Confounder vs. any other variable** | Z is tied to both group membership and the outcome through its own causes | Z relates to only one side, or to neither | Can you argue both arrows, not just one? | Controlling for long lists while missing what matters |
| **Healthy-user bias vs. confounding by indication** | People better placed to do well choose the treatment | People at higher risk are given the treatment | Who tends to get it: the better-off or the worse-off? | Guessing the direction of bias backwards |
| **Bias vs. chance** | The groups differ in a systematic way | A gap appears from the luck of who landed where | Would the same design at a much larger size still lean the same way? | Trusting a huge, precise and wrong number |
| **Stratifying vs. standardizing** | You want to see the comparison within each kind of case | You want one fair overall figure per group | Do you need separate verdicts or one summary? | Averaging each group over its own mix, which restores the imbalance |
| **Split vs. pooled answer** | Z is a confounder: use the split (or standardized) comparison | Z is a mediator and you want the total effect: use the pooled comparison, provided nothing else confounds it | What do the arrows say? The numbers alone cannot tell you | Picking whichever answer you liked first |
| **Statistical adjustment vs. random assignment** | Treatment was not assigned by you, and the confounders are recorded | You can assign treatment by chance | Who or what decided the groups? | Treating "we controlled for it" as equal to randomizing |

### Interleaved Practice Set

> [!question] Problem 1: Two couriers  
> A shop compares two couriers. Route length was fixed before a courier was picked.
>
| Route | Courier A on time | Courier B on time |
| --- | --- | --- |
| Short | 180 of 200 | 680 of 800 |
| Long | 480 of 800 | 100 of 200 |
>
> The manager says, "B is on time more often overall, so B is better." Check the claim and give one fair overall rate for each courier.

> [!check]- Answer & Why
>
|  | Courier A | Courier B |
| --- | --- | --- |
| Short | 90% | 85% |
| Long | 60% | 50% |
| Total | 660/1000 = 66% | 780/1000 = 78% |
>
> A wins in **both** slices, yet B wins the total: Simpson's paradox. A was handed mostly long routes, which are harder to finish on time.
>
> Common mix: there are 1,000 short and 1,000 long routes altogether, so each gets weight 0.5.
>
> - A: $0.5(90) + 0.5(60) = 75\%$
> - B: $0.5(85) + 0.5(50) = 67.5\%$
>
> With the same mix, A is ahead by 7.5 points. Route length is a confounder, so use the adjusted figures. Weather, traffic and time of day remain unchecked.

> [!question] Problem 2: Standing desks  
> In an office survey, standing-desk users report back pain 6 percentage points **more** often than other staff. Desks are mostly handed out to people who ask for them.
>
> 1. Name the likely bias and its direction.
> 2. Suppose a careful study showed that desk users would have had a rate 10 points higher than the others even without desks. What is the real effect?

> [!check]- Answer & Why
>
> 1. **Confounding by indication.** People with existing back trouble are more likely to ask for a desk and more likely to report pain later. This pushes toward the desks looking harmful, so it works against any real benefit.
> 2. $\text{raw gap} = \text{real effect} + \text{built-in gap}$, so $+6 = \text{effect} + 10$, and the effect is $-4$ points.
>
> The desks would be *reducing* pain even though users report more of it: the confounder flipped the sign. In real work the built-in gap is rarely handed to you, so without it you can usually argue only the direction of the bias.

> [!question] Problem 3: The study app  
> Students choose whether to use a study app. Those with strong earlier grades sign up more often. The app makes students answer more practice questions, which may raise exam scores. You want the app's **whole** effect on scores. An analyst proposes holding fixed both earlier grades and the number of practice questions answered during the term. What do you keep?

> [!check]- Answer & Why
>
> - **Earlier grades: split.** They existed before the app, affect sign-up and affect scores. They form a fork.
> - **Practice questions during the term: do not split.** App → practice → score is a chain. Comparing students with equal practice removes the route through which the app may work.
>
> Practice habits measured **before** sign-up would be a different variable in time, and a candidate to split on. Even after splitting on grades, motivation could still drive both sign-up and scores.

> [!question] Problem 4: Gym members and sick days  
> Smoking status was recorded **before** anyone joined the gym. The table counts people with five or more sick days in the following year.
>
|  | Members | Non-members |
| --- | --- | --- |
| Non-smokers | 80 of 800 | 40 of 400 |
| Smokers | 40 of 200 | 120 of 600 |
>
> What explains the overall gap? Does this show the gym does nothing? What changes if smoking had been recorded a year **after** joining?

> [!check]- Answer & Why  
> Totals: members 120/1000 = 12%, non-members 160/1000 = 16%. Inside the slices the rates match: 10% vs. 10% for non-smokers, 20% vs. 20% for smokers. The 4-point gap comes from case mix, since smokers make up 20% of members and 60% of non-members.
>
> This does **not** prove the gym does nothing. These data show no gap once smoking is held level, but another confounder could be hiding a benefit or a harm, and sick days are only one outcome.
>
> If smoking were recorded after joining, the gym might have helped some members quit. Smoking could then be a mediator, and splitting on it could erase a real effect.

### Novel Transfer Challenge

> [!question] The help desk that "should drop its senior staff"  
> A help desk labels each ticket routine or complex **at intake**, then a dispatcher sends it to a senior or junior agent. The measure is "resolved within one day".
>
| Ticket type | Senior | Junior |
| --- | --- | --- |
| Routine | 95 of 100 | 810 of 900 |
| Complex | 540 of 900 | 45 of 100 |
>
> A dashboard shows juniors far ahead. It also offers to "control for the number of follow-up messages", because seniors tend to need fewer of them.
>
> 1. Which way does the raw comparison mislead, and why?
> 2. Compute a fair overall rate for each group.
> 3. Should you hold follow-up messages fixed?
> 4. The team agrees to assign tickets by coin flip, but dispatchers may override it. How should the results be compared?

> [!check]- Answer & Why  
> **1. Direction.** Totals are 635/1000 = 63.5% for seniors and 855/1000 = 85.5% for juniors. Seniors get the hard tickets, which is confounding by indication in a new setting. It makes seniors look worse, and here it flips the result: seniors lead in both slices (95% vs. 90%, 60% vs. 45%).
>
> **2. Common mix.** There are 1,000 routine and 1,000 complex tickets, so each gets weight 0.5.
>
> - Senior: $0.5(95) + 0.5(60) = 77.5\%$
> - Junior: $0.5(90) + 0.5(45) = 67.5\%$
>
> Seniors are ahead by 10 points on this measure.
>
> **3. Follow-ups.** No, if you want the whole effect of who handles the ticket. Agent level → follow-ups → resolution time is a plausible chain, and asking better questions the first time may be part of what seniority does.
>
> **4. Trial.** Compare tickets by the group the **coin assigned**, including overridden ones. Regrouping by who actually handled them lets the dispatcher's judgment back in, and with it the confounding. The as-assigned result answers "what does following the coin's assignment do?", so heavy overriding can shrink the gap. Report the override rate alongside it.
>
> **Still open.** "Routine or complex" is coarse, so hard cases may still cluster with seniors within a slice. A one-day resolution rate also says nothing about whether the fix lasted.
