## Chapter 1 Synthesis: What a Causal Claim Promises

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L["Observed link: X goes with Y"]
    D["Descriptive claim: what is"]
    P["Predictive claim: what to expect"]
    C["Causal claim: what changes if we act"]
    CF["Counterfactual: same unit, same time, other road"]
    IE["Individual effect is never directly seen"]
    ACE["Average causal effect"]
    CG["Comparison group: would they have matched?"]
    R["Rival stories: X to Y, Y to X, common cause, luck, filtering"]
    AS["Arrow sketch, including missing arrows"]
    T["Time-unrolled diagram for loops"]
    I["Intervention: a blind rule sets X"]

    L -->|"can be reported as"| D
    L -->|"can guide"| P
    L -->|"is not enough alone for"| C
    C -->|"promises a difference defined by"| CF
    CF -->|"one road is never produced, so"| IE
    IE -->|"so we often aim for"| ACE
    ACE -->|"is estimated using"| CG
    L -->|"can be produced by"| R
    R -->|"are drawn as"| AS
    AS -->|"with feedback, becomes"| T
    R -->|"can spoil"| CG
    AS -->|"shows which variable to set in"| I
    I -->|"with large groups, tends to balance"| CG
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode | Quick test |
| --- | --- | --- | --- | --- |
| **A:** Predictive claim **B:** Causal claim | You want to anticipate a case you have not checked | You want to know what acting would change | Acting on a good predictor that moves nothing | "Am I watching X, or setting it?" |
| **A:** Before-and-after **B:** Counterfactual contrast | You are describing how something changed over time | You are claiming an action made a difference | Treating *before* as *otherwise* | "What would have happened anyway?" |
| **A:** Individual effect **B:** Average causal effect | You mean one unit's two outcomes | You mean the mean of those gaps across a group | Promising one person the group's average | "One unit, or a whole group?" |
| **A:** More participants **B:** Fair assignment | You need smaller chance wobbles | You need groups that would have matched | Trusting a huge but tilted comparison | "Is the problem noise or how groups formed?" |
| **A:** Reverse causation **B:** Common cause | Y pushes X | Z pushes both X and Y | Flipping the arrow and missing the third variable | "What would have to exist before both?" |
| **A:** Coincidence **B:** Filtered data | Luck produced the link | Who got counted shaped the link | Collecting more of the same filtered cases | "Does it show up in fresh cases? Who is missing?" |
| **A:** Missing arrow **B:** Unknown link | You claim changing the tail would not shift the head, others pinned | You have not yet committed either way | Leaving out an arrow without defending it | "Can I finish and defend the gap sentence?" |
| **A:** Feedback loop **B:** One-way reverse causation | Influence goes around and returns over time | Only Y pushes X | Drawing two arrows with no time labels | "Which variable, at which time?" |
| **A:** Coming first **B:** Causing | You are ruling out an arrow from later to earlier | You have support that intervening would shift the outcome | Crowning whatever moved first | "Would holding or setting the first thing change the second?" |

### Interleaved Practice Set

> [!question] Problem 1: The flashcard report  
> A school's learning app shows three sentences on one slide:
>
> 1. "Students who used flashcard mode scored 8 points higher."
> 2. "The next student we see using flashcards will probably score above average."
> 3. "Making flashcard mode compulsory will raise scores."
>
> Label each claim. Then give two rival stories for the 8-point gap, and write the gap sentence that would be true if flashcards did nothing.

> [!check]- Answer & Why  
> **Labels:** (1) descriptive, (2) predictive, (3) causal.
>
> **Rival stories** (any two):
>
> - **Common cause:** motivation → flashcard use, and motivation → score.
> - **Reverse causation:** an early good score → the student keeps using flashcards.
> - **Filtered data:** only students who finished the course were counted.
>
> **Gap sentence:** "Changing flashcard use would not change score with the other variables, such as motivation, pinned."
>
> **Why it matters:** sentence 2 can be useful even if flashcards do nothing. Sentence 3 cannot. The advice to make the mode compulsory rests entirely on sentence 3, which sentence 1 does not establish.

> [!question] Problem 2: Seeing both roads  
> Imagine you could see both outcomes for four students. In real life you cannot.
>
| Student | Score with tutor | Score without tutor | What they chose |
| --- | --- | --- | --- |
| Ana | 65 | 55 | Tutor |
| Ben | 60 | 54 | Tutor |
| Cy | 88 | 86 | No tutor |
| Dee | 80 | 80 | No tutor |
>
> (a) Find each individual effect and the average causal effect. (b) Find the gap an observer would see. (c) Explain why they differ.

> [!check]- Answer & Why  
> **(a)** Individual effects: Ana +10, Ben +6, Cy +2, Dee 0. Average causal effect: (10 + 6 + 2 + 0) / 4 = **+4.5**.
>
> **(b)** Tutored average: (65 + 60) / 2 = 62.5. Untutored average: (86 + 80) / 2 = 83. Observed gap: **−20.5**.
>
> **(c)** The groups would not have matched anyway. Without a tutor, Ana and Ben average 54.5, while Cy and Dee average 83. The observed gap mixes two things:
>
> - the tutor's average effect on those who chose it: +8
> - the "anyway" difference: −28.5
> - total: 8 − 28.5 = −20.5
>
> Here tutoring lowers nobody's score, yet tutored students look far worse. A coin flip would break the tie between prior struggle and getting a tutor, but with only four students the groups could still be badly unbalanced by chance.

> [!question] Problem 3: Ads and December  
> A chain of 60 shops sets each month's ad budget from the previous month's sales. Sales had been climbing since September. Ad spend jumped in November, and sales jumped in December. A manager says, "The ads came first, so they caused the jump."
>
> Unroll the story over time, name a rival, and design a test. Say what the test would not show.

> [!check]- Answer & Why  
> **Unrolled:** Sales (Oct) → Ad budget (Nov) → Sales (Dec)?
>
> The first arrow follows from the budget rule. The second is the manager's proposal.
>
> **Rival:** the holiday season → November ad spend (partly through rising sales), and holiday season → December sales. Sales were already climbing before the extra ads, so coming first does not settle it.
>
> **Test:** a coin flip decides which shops get extra November ads, regardless of their October sales. Compare December sales between the two groups, counting every shop that was flipped.
>
> **What it would not show:**
>
> - that higher sales raise profit (the coin did not set sales)
> - that every shop gains
> - that the result holds in a month like May
> - with only 60 shops, chance imbalance is still possible

> [!question] Problem 4: The desk plant finding  
> HR compares 40 office habits with promotion, using only staff who have stayed at least three years. One link stands out: people with desk plants are promoted more often. HR proposes giving everyone a plant, and offers to survey ten times as many current staff to be sure.
>
> Which explanations are still open, and what would the bigger survey fix?

> [!check]- Answer & Why  
> **Open explanations:**
>
> - **Coincidence:** with 40 habits checked, one may stand out by luck.
> - **Reverse causation:** promotion → own desk or office → plant.
> - **Common cause:** tenure → plant, and tenure → promotion.
> - **Filtered data:** people who left are missing.
> - **Plant → promotion:** still a candidate, but not shown.
>
> **What the bigger survey fixes:** it makes chance wobbles smaller. It does not set the arrow's direction, remove a common cause or bring back people who left.
>
> **Better next steps:** check the plant link on a fresh batch of staff to test luck. To test the action itself, assign plants by lottery and follow everyone assigned, including leavers.

### Novel Transfer Challenge

> [!question] The syrup and the hives  
> A beekeeping cooperative reviews one winter. Keepers chose which hives to feed with sugar syrup, mostly picking hives that felt light in October. They fed some again in February if the hive still seemed weak.
>
| Group | Hives on the March books | Survived | Survival rate |
| --- | --- | --- | --- |
| Fed | 120 | 84 | 70% |
| Not fed | 80 | 64 | 80% |
>
> Hives written off in December were deleted from the books. The chair says, "Syrup kills bees. Stop feeding."
>
> 1. What kind of claim is the chair making, and what does it promise for a single hive?
> 2. Draw the story over time.
> 3. Give the problems with the evidence.
> 4. Design a better test and state its limits.

> [!check]- Answer & Why  
> **1. Claim.** It is causal. For one hive it promises that survival without syrup would be better than survival with syrup, for the same hive in the same winter. Only one of those roads is ever produced. The table could at most speak to an average, so it could not settle any one hive.
>
> **2. Time-unrolled sketch.**
>
> - Strength (Oct) → Feeding (Oct)
> - Strength (Oct) → Strength (Feb)
> - Feeding (Oct) → Strength (Feb), *the effect in question*
> - Strength (Feb) → Feeding (Feb)
> - Strength (Feb) → Survival (Mar)
> - Feeding (Feb) → Survival (Mar), *the effect in question*
>
> **3. Problems.**
>
> - **Unfair stand-in:** light hives were more likely to be fed and may have been less likely to survive anyway.
> - **Loop:** weakness leads to feeding, which may affect later strength, which affects the next feeding decision.
> - **Filtered data:** December write-offs are missing. Without knowing which group they came from, you cannot tell which way this shifts the gap.
> - **Luck:** some of a 10-point gap could be chance.
>
> The table does not show that syrup harms. It also does not show that syrup helps. Syrup could be helping weak hives while the fed group still looks worse.
>
> **4. Test.** Among hives judged light in October, a coin flip decides which are fed, following a fixed schedule that keepers do not adjust. Count every flipped hive, including those lost in December.
>
> **Limits:**
>
> - It speaks to this feeding schedule, in light hives, in conditions like this winter.
> - It says nothing direct about heavy hives.
> - It does not show that extra survival leads to more honey.
> - It gives an average effect, not a verdict on any one hive.
