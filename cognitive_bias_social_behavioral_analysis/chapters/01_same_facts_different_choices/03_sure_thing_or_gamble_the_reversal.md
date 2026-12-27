## Sure Thing or Gamble: The Reversal

### Advance Organizer

**Where you are:** Chapter 1 asks how the same facts can lead to different choices. You have seen it with labels on a package. Now you will see it with choices that involve chance.

**What you bring:**

- **Expected value** (ch00.it04) is the average result per try: add up a long-run tally and divide by the number of tries.
- **Gain-loss coding** (ch01.it02) means a result counts as a gain or a loss depending on the reference point, the starting line you compare it with.
- **Equivalent frames** (ch01.it01) are different wordings of the same facts, confirmed by an outcome equivalence check.

**Problem solved:** You will be able to predict when rewording a choice changes which option most people take, and when you should not make that prediction.

> [!question] Entry Prediction  
> A disease outbreak is expected to kill 600 people. Two separate groups each choose a rescue plan.
>
> **Group 1 reads:**
>
> - Plan A: 200 people will be saved.
> - Plan B: 1/3 chance that all 600 are saved, 2/3 chance that nobody is saved.
>
> **Group 2 reads:**
>
> - Plan C: 400 people will die.
> - Plan D: 1/3 chance that nobody dies, 2/3 chance that all 600 die.
>
> Write down which plan you think most of **each** group picked, and why.

> [!check]- Answer & Why  
> Most of Group 1 picked **A** (72% of 152 people). Most of Group 2 picked **D** (78% of 155 people). This is the classic study by Tversky and Kahneman (1981).
>
> **Why it is surprising:** A and C describe the same result, and so do B and D. Yet the popular choice moved from the certain plan to the chancy one. If you predicted the same choice in both groups, you reasoned from the outcomes. The groups responded to the outcomes *as worded*.

### Concrete-to-Abstract Model

#### Step 1: Two kinds of option

- A **sure option** has a result you know in advance (Plans A and C).
- A **risky option**, or gamble, has a result that depends on chance (Plans B and D).

#### Step 2: Count before you interpret

Picture running Plan B 300 times. This is a thought experiment for finding the average.

| What happens in Plan B | Times out of 300 | Saved each time | Total saved |
| --- | --- | --- | --- |
| Everyone is saved | 100 | 600 | 60,000 |
| Nobody is saved | 200 | 0 | 0 |
| **All runs** | **300** |  | **60,000** |

The expected value is $60{,}000 \div 300 = 200$ saved. Plan A saves exactly 200. In the short form:

$$
\text{Plan B: } \tfrac{1}{3}\times 600 + \tfrac{2}{3}\times 0 = 200 \text{ saved}
$$

$$
\text{Plan D: } \tfrac{1}{3}\times 0 + \tfrac{2}{3}\times 600 = 400 \text{ die, so 200 live}
$$

All four plans average 200 living and 400 dead.

#### Step 3: Check that the wordings match

| Option type | "Saved" wording | "Die" wording | Final result |
| --- | --- | --- | --- |
| Sure | A: 200 saved | C: 400 die | 200 live, 400 die |
| Risky, lucky branch (1/3) | B: 600 saved | D: nobody dies | 600 live, 0 die |
| Risky, unlucky branch (2/3) | B: nobody saved | D: 600 die | 0 live, 600 die |

Equal averages alone would **not** make A and B the same option, because one is certain and one is not. The framing comparison is A with C, and B with D.

#### Step 4: Name the two behaviors

- **Risk aversion for gains:** when results are coded as gains, most people take the sure option over a gamble with the same expected value.
- **Risk seeking for losses:** when results are coded as losses, most people take the gamble over a sure option with the same expected value.

Both phrases describe **choices in a situation**. They are not labels for a kind of person.

#### Step 5: The causal picture

```mermaid
flowchart TD
    F["Same facts: 600 at risk<br/>same chances, same final results"]
    F --> G["Wording: saved"]
    F --> L["Wording: die"]
    G --> RG["Reference point:<br/>all 600 die"]
    L --> RL["Reference point:<br/>nobody dies"]
    RG --> CG["Results coded as gains"]
    RL --> CL["Results coded as losses"]
    CG --> S["Most choose the SURE option"]
    CL --> R["Most choose the GAMBLE"]
```

**Why might coding change the choice?** The wording and the choices are observed. The inner process below is a **candidate mechanism**: each extra life gained or lost may *feel* smaller than the ones before it.

- **Gains:** saving 600 may feel less than three times as good as saving 200. A 1/3 chance at 600 then looks worse than a sure 200.
- **Losses:** 600 deaths may feel less than one and a half times as bad as 400. A 2/3 chance of 600 deaths then looks better than a sure 400.

**A rival explanation:** some readers may take "200 will be saved" to mean "*at least* 200". That would make Plan A better than it was meant to be. Mandel (2014) found that adding "exactly" shrank or removed the reversal. Other researchers have found that it survives clearer wording, so how much ambiguity contributes is still debated.

#### The invariant

> **Same final results + gain wording → majority leans sure.**  
> **Same final results + loss wording → majority leans gamble.**  
> This applies best to moderate or large chances, and it predicts a tendency in a group, not one person's choice.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the delayed flight

This is an invented case, so the conclusion is a prediction and not a measured result.

A travel app offers compensation after a delay.

- **Version G:** "Take a sure $40 refund, or spin a wheel: 1/2 chance of an $80 refund, 1/2 chance of nothing."
- **Version L:** "We are holding an $80 refund for you. Take a sure $40 cut from it, or spin a wheel: 1/2 chance you lose all $80, 1/2 chance you lose nothing."

| Step | Work | Why this step comes here |
| --- | --- | --- |
| 1. Sort the options | Sure: the $40 choice. Risky: the wheel. | The pattern is about sure versus risky. |
| 2. Find expected values | G wheel: $\tfrac12(80)+\tfrac12(0)=40$. L wheel: average cut is $40, so you keep $80-40=40$. | Rules out "one option simply pays more on average". |
| 3. Check equivalence | Sure: keep $40 in both. Wheel: keep $80 or $0, half and half, in both. | Without this, a change in choice could come from a change in the offer. |
| 4. Find the reference point | G starts at $0. L starts at $80 already "held". | The starting line decides the coding. |
| 5. Code the results | G: gains. L: losses. | This links the wording to the behavior. |
| 6. Predict | More people take the sure $40 in G than in L. | Predict a difference between groups, not every choice. |

**How to test it:** randomly assign users to G or L, then compare the proportion taking the sure option, with the number of users in each group as the denominator. Random assignment guards against confounds, and a large enough sample limits the role of chance variation.

#### Faded practice: the factory

A company says 120 jobs are at risk.

- Plan K: 40 jobs will be saved.
- Plan L: 1/3 chance all 120 are saved, 2/3 chance none are saved.
- Plan M: 80 jobs will be lost.
- Plan N: 1/3 chance no jobs are lost, 2/3 chance all 120 are lost.

> [!question] Complete the steps
>
> 1. Sure options: K and M. Risky options: L and N. *(done for you)*
> 2. Expected jobs saved under L and under N: ______
> 3. Which pairs are equivalent, and how do you know? ______
> 4. Reference point and coding for each wording: ______
> 5. Predicted majority choice in each group: ______

> [!check]- Answer & Why  
> 2. L: $\tfrac13(120)+\tfrac23(0)=40$ saved. N: $\tfrac13(0)+\tfrac23(120)=80$ lost, so $120-80=40$ saved.  
> 3. K matches M (40 kept, 80 lost). L matches N (1/3 all 120 kept, 2/3 none kept). Matching each branch and its chance is what shows equivalence. Matching averages alone would not.  
> 4. K and L start from "all 120 jobs gone", so results are gains. M and N start from "all 120 jobs still there", so results are losses.  
> 5. Majority leans **K** (sure) in the saved wording and **N** (gamble) in the lost wording. This is a prediction carried over from the pattern. Real workers with their own jobs at stake would need to be studied.

#### Misconception repair: "Some people are gamblers and some are cautious, and that is that"

If each person had a fixed type that wording could not move, two similar groups should choose the sure option at about the same rate.

|  | Chose the sure option |
| --- | --- |
| "Saved" wording | 72% |
| "Die" wording | 22% |
| **Gap** | **50 percentage points** |

Now imagine 100 people who could read either version, and assume both study groups represent them. About 72 would take the sure plan under "saved", but only 22 under "die". So **at least** $72 - 22 = 50$ of the 100 would choose differently depending on the wording.

The original study compared separate groups of students. A large later project (Klein and colleagues, 2014) used random assignment, with over 6,000 participants across 36 samples. It found the reversal again, though weaker than in the original.

**What survives of the misconception:** people can still differ. Some chose the gamble even for gains, and some chose the sure loss. The data reject "wording does not matter", not "people are different".

**A second trap: "I know the name now, so it won't affect me."** Knowing a name is not a check. Kahneman and Tversky (1984) reported that experienced respondents also showed reversals, and that the pull of each wording could persist after seeing both. What you *can* do is write the choice both ways and list the final results side by side before choosing.

#### Where the lab pattern stops

| Condition | What to expect |
| --- | --- |
| Very small chances | The pattern often flips: people gamble for a rare big win (lottery) and pay a sure amount to avoid a rare big loss (insurance). |
| Very small groups in the story | Wang (1996) found the reversal largely disappeared when the lives at stake were a small group, such as 6 relatives. |
| Ambiguous numbers | Part of the effect may come from how words like "200" are read. |
| Final results differ between wordings | This is not a framing effect. The offers are different. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says: "In the outbreak study, Group 2 just happened to be full of risk takers." Explain why this is a weak explanation, and describe the causal path you would propose instead. Say which parts are observed and which are a candidate mechanism.

> [!check]- Answer & Why
>
> - **Why it is weak:** a 50-point gap would require the two groups to differ greatly in type. Random assignment in the replication makes that an unlikely explanation, because it spreads types across groups apart from chance variation.
> - **Proposed path:** wording sets the reference point → results are coded as gains or losses → the majority leans sure for gains and gamble for losses.
> - **Observed:** the wording and the choices.
> - **Candidate mechanism:** the coding and the shrinking feel of each extra life. Choices alone do not show what went on inside anyone's head.

> [!question] 2. Produce and predict  
> A streaming service emails: "Your yearly price is going up. Choose: lock in a sure $30 increase, or spin: 1/2 chance of no increase, 1/2 chance of a $60 increase."
>
> Write a **gain** wording with identical final results. Predict how choices will differ. Name one assumption your prediction rests on.

> [!check]- Answer & Why  
> **One valid wording:** "We have announced a $60 increase. Choose: a sure $30 off it, or spin: 1/2 chance of the full $60 off, 1/2 chance of nothing off."
>
> **Check:** sure means you pay $30 more in both. The spin means $0 or $60 more, half and half, in both. The expected increase is $30 either way.
>
> **Prediction:** more subscribers take the sure option under "$30 off" than under "$30 increase". More spin under the increase wording.
>
> **Assumption:** readers of the gain wording really treat the $60 higher price as their reference point. If they still compare with today's price, "$30 off" may still feel like a loss, and the difference could shrink.

> [!question] 3. Do not overreach  
> An app offers a sure $5, or a 1 in 1,000 chance of $5,000. A classmate says: "This is a gain, so most people must take the sure $5." Do you agree?

> [!check]- Answer & Why  
> No, not with confidence. The expected values match ($\tfrac{1}{1000}\times 5{,}000 = 5$), but the chance is **very small**. That is where people often gamble for gains, as with lottery tickets. The sure-for-gains pattern was built on moderate and large chances. Test this offer before predicting from the rescue-plan study.

### Retention Anchors

**Core primitives**

- **Sure option:** the result is known in advance.
- **Risky option:** the result depends on chance.
- **Risk aversion for gains:** choosing sure over an equal-average gamble when results count as gains.
- **Risk seeking for losses:** choosing the gamble when results count as losses.

**Causal edges**

- Wording → reference point → gain or loss coding → shift in the share choosing sure.

**Procedure**

1. Sort sure from risky.
2. Compute expected values.
3. Match every final result and its chance.
4. Find the reference point.
5. Predict the direction of the group difference.
6. Check the boundaries.

**Boundary conditions**

- It is a group tendency, not a verdict on one person.
- Very small chances can flip it.
- Story size and ambiguous wording can weaken it.
- Unequal final results mean it is not framing.
- Knowing the name does not replace running the check.
