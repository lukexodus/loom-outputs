## The Dieters Who Quit

### Advance Organizer

**Where you are:** Chapter 3, Selection Bias: who made it into the data.

**What you already have:** In *The Planes That Came Back*, the damage anyone could count came only from planes that survived, so important cases were missing from the data. You also know about self-selection and about selecting on a shared effect.

**The problem this unit solves:** A report says, "People who completed our 12-week plan lost 6 kg." You need to decide what that tells someone who is about to *start* the plan.

> [!question] Entry Prediction  
> A company signs up 100 people for a diet. At week 12, 40 are still there, and they have lost 6 kg on average. The other 60 quit along the way.
>
> If all 100 had been weighed at week 12, would their average loss be **more than 6 kg**, **about 6 kg**, or **less than 6 kg**? Commit to an answer and give your reason.

> [!check]- Answer & Why  
> The report alone cannot tell you, because it says nothing about the 60. But if people tended to quit *because the scale was not moving*, the average for all 100 is **less than 6 kg**.
>
> "About 6 kg" assumes the quitters ended up just like the finishers. Nothing in the report supports that.

---

### Concrete-to-Abstract Model

#### The case, with the missing people restored

Suppose you could track down all 60 quitters and weigh them at week 12. These numbers are invented for illustration.

| Group | People | Average loss | Total loss |
| --- | --- | --- | --- |
| Finished | 40 | 6 kg | 240 kg |
| Quit | 60 | 1 kg | 60 kg |
| **Everyone who started** | **100** | **3 kg** | **300 kg** |

The headline figure of 6 kg is twice the 3 kg average for everyone who started. Each weight in the headline can be perfectly accurate, and the headline still misleads a new customer.

```mermaid
flowchart TD
    A["100 people start"] --> B{"Is the scale moving?"}
    B -->|"more often yes"| C["40 finish<br/>average loss 6 kg"]
    B -->|"more often no"| D["60 quit<br/>average loss 1 kg, unrecorded"]
    C --> E["Report on finishers only: 6 kg"]
    C --> F["All starters: 3 kg"]
    D --> F
```

Two names for what you just saw:

- **Attrition (dropout):** people who start a study but leave before the final measurement.
- **Completers-only analysis:** calculating the result from only the people who finished.

#### A plan that does nothing can still "work"

Now take a plan with **no effect at all**. Over 12 weeks, people's weights still move up or down for other reasons.

| What happened to weight | People | Change |
| --- | --- | --- |
| Went down | 50 | lost 2 kg |
| Went up | 50 | gained 2 kg |
| **Everyone** | **100** | **0 kg** |

If the 50 who gained get discouraged and quit, the finishers show an average loss of **2 kg**. The plan changed nobody's weight. It only affected which results were left to count.

Notice the direction of the arrow here. It is tempting to read "finishers lost weight" as "sticking with the plan causes weight loss." In this example it runs the other way: losing weight causes sticking with the plan. That is reverse causation.

#### The structure

```mermaid
flowchart LR
    P["Which diet plan"] -.->|"claim being tested"| W["Weight change"]
    P --> S["Stays to week 12"]
    W --> S
```

Staying can depend on the plan (how hard it is to follow) and on how your weight is going. That makes "stays to week 12" a shared effect, or collider. Keeping only finishers is selecting on that shared effect.

#### The invariant

The average for all starters is a weighted average of finishers and quitters. Rearranging it gives:

$$
\text{finisher average} - \text{everyone average} = \text{share who quit} \times (\text{finisher average} - \text{quitter average})
$$

In the diet case, $0.6 \times (6 - 1) = 3$ kg, which is exactly the gap between 6 and 3.

So the size of the distortion depends on two things: **how many quit** and **how differently they turned out**. If either is zero, there is no gap. The catch is that the quitter average is usually the number nobody recorded.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: two groups

**The report:** "A coin flip put 100 people on a new strict plan and 100 on usual advice. Among completers, the new plan's group lost 6 kg and the usual-advice group lost 3.5 kg. The new plan wins by 2.5 kg."

**Step 1. Recover the starting denominators: 100 and 100.**  
*Why:* The coin flip matched the groups as they *started*. You need to know whether that match survived.

**Step 2. Count who left.**

| Group | Started | Finished | Dropout |
| --- | --- | --- | --- |
| New plan | 100 | 40 | 60% |
| Usual advice | 100 | 80 | 20% |

*Why:* The dropout rates differ by 40 percentage points. This is **differential dropout**: the groups lose people in different amounts or for different kinds of reasons.

**Step 3. Ask who is likely missing.**  
A strict plan may drive away people who are struggling and seeing little result.  
*Why:* The 40 remaining on the new plan may be a more heavily filtered set than the 80 on usual advice. They fail the stand-in test: we cannot assume the two sets of finishers would have matched anyway.

**Step 4. Stress-test with a plausible guess.**  
Suppose every quitter, in both groups, would have shown a 1 kg loss at week 12.

| Group | Total loss | Average over all starters |
| --- | --- | --- |
| New plan | $40 \times 6 + 60 \times 1 = 300$ | 3 kg |
| Usual advice | $80 \times 3.5 + 20 \times 1 = 300$ | 3 kg |

*Why:* The 1 kg is an assumption, not data. It shows that the whole 2.5 kg "win" *could* come from who stayed.

**Step 5. Give the verdict.**  
The report has not shown that the new plan causes more weight loss. It also has not shown that the plan is useless. The answer depends on people whose results are missing.

#### Faded example: you finish it

**The report:** A coin flip assigns 200 people to a meal plan and 200 to a leaflet. Completers lost 5 kg on the meal plan and 2.5 kg with the leaflet.

- **Step 1:** Each group started with 200.
- **Step 2:** 120 finished the meal plan and 160 finished with the leaflet.
- **Step 3:** The meal plan is more demanding, so people seeing no progress may be more likely to leave it.

> [!question] Complete Steps 4 and 5  
> Find each group's dropout rate. Then assume every quitter lost 0 kg by week 12, find the average for all starters in each group, and give your verdict.

> [!check]- Answer & Why  
> **Dropout:** meal plan $80/200 = 40\%$; leaflet $40/200 = 20\%$. The difference is 20 percentage points.
>
> **All starters:**
>
> - Meal plan: $120 \times 5 / 200 = 3$ kg
> - Leaflet: $160 \times 2.5 / 200 = 2$ kg
>
> **Verdict:** Under this assumption, the advantage shrinks from 2.5 kg to 1 kg. The completers-only comparison would have inflated it. Some advantage remains here, so differential dropout does not automatically erase an effect.
>
> The 1 kg still depends on the guess about quitters. A different guess gives a different answer, so the real fix is to weigh them.

#### Misconception repair

> **The tempting idea:** "Quitters didn't really do the diet. Removing them gives the cleanest estimate of what the diet does."

It sounds reasonable, but it fails for three reasons:

1. **Finishing can depend on the result.** You would be using the outcome, in part, to decide whose outcomes to count.
2. **It can break a fair comparison.** A coin flip makes groups comparable at the start. It does not keep them comparable after different people leave.
3. **A customer cannot choose to be a success.** On day one, the useful question is what happens to people who *start*, including those who find they cannot continue.

"What does the plan do for people who can stick with it?" is a fair question. Simply comparing finishers does not answer it, because the two groups' finishers may be different kinds of people.

> [!question] Would a bigger study fix it?  
> The first diet company now signs up 10,000 people. Again 40% finish, losing 6 kg, and 60% quit, ending with a 1 kg loss. What happens to the gap between the headline and the truth for all starters?

> [!check]- Answer & Why  
> **It stays at 3 kg.** The headline is still 6 kg and the average for all starters is still 3 kg.
>
> The gap depends on the *share* who quit and how different they are, not on the headcount. A larger sample filtered the same way gives the same bias.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how a diet with no effect can show weight loss among its finishers.

> [!check]- Answer & Why  
> Weights go up and down for reasons unrelated to the diet. If people whose weight went up are more likely to quit, those left are weighted towards people whose weight went down. Their average shows a loss that the diet did not cause.
>
> A complete answer links **the result → the decision to stay → which results get counted**.

> [!question] 2. Transfer it  
> A coin flip offers tutoring to 100 students and no tutoring to another 100. Only students who finish the term take the final exam. In the tutoring group, 70 finish and average 78. In the other group, 95 finish and average 72. The headline says, "Tutoring raises scores by 6 points."
>
> Suppose tutoring-group quitters would have averaged 60, and other-group quitters 72. Does the headline survive?

> [!check]- Answer & Why  
> **Not under this assumption.**
>
> - Tutoring: $(70 \times 78 + 30 \times 60)/100 = 72.6$
> - No tutoring: $(95 \times 72 + 5 \times 72)/100 = 72$
>
> The gap falls from 6 points to 0.6. Dropout was 30% with tutoring and 5% without, and weaker students may have left the tutoring group, perhaps because of the extra workload.
>
> The quitter scores are hypothetical, so this does not prove tutoring does almost nothing. It shows that the 6-point claim depends heavily on an untested assumption.

> [!question] 3. Find the boundary  
> Another study loses 30% of *each* group. Does the equal dropout make a completers-only comparison safe?

> [!check]- Answer & Why  
> **No.** Equal counts do not mean similar people left. One group might lose people who saw no progress, while the other loses people who had already reached their goal. The remaining groups would then be filtered in different ways.
>
> Check both **how many** left and **why**.

---

### Retention Anchors

**Core ideas**

- **Attrition:** starters who leave before the final measurement.
- **Differential dropout:** groups lose people in different amounts or for different kinds of reasons.
- **Completers-only analysis:** only finishers' results are counted.

**Causal edges**

- Poor progress → quitting → missing from the finishers' average → the diet can look better than it is.
- Plan → staying ← progress: keeping only stayers is selecting on a shared effect.

**Boundary conditions**

- A completers-only result can match the all-starters result when very few quit, or when quitters would have ended up much like finishers. The second condition cannot be checked from finisher data alone.
- Dropout does not always flatter a program. If successful people leave early, finishers can make it look worse.
- A coin-flip trial can still be biased by dropout.
- Slicing finishers by age or starting weight cannot recover the results of people who were never measured.
- Even the average for all starters is not the diet's causal effect by itself. You still need a comparison group.

**Three questions to ask of any "those who completed" claim:** How many started? Who left, and why? Would the conclusion survive if the quitters had done poorly?
