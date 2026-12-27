## Chapter 7 Synthesis: Randomized Trials and A/B Tests: Why They Work, Where They Break

### Cross-Unit Mental Model Map

Solid arrows are causes or the flow of information. Dotted arrows show where a safeguard or check acts. No arrow runs from traits into the assigned group, because the coin removed it.

```mermaid
flowchart TD
    C["Coin flip"] --> G["Assigned group"]
    T["Traits, recorded or not"] --> D["What people actually do"]
    T --> O["Real outcome"]
    G --> D
    G --> K["Who knows the group"]
    K --> D
    D --> O
    O --> M["Recorded outcome"]
    K --> M
    G --> P["Shared supply or contact"]
    P --> N["Other group's outcome"]
    N --> M
    M --> A["Comparison in the spreadsheet"]
    A --> I["Claim about the people tested"]
    I --> E["Claim about your case"]

    BL["Blinding"] -.->|"hides group"| K
    CL["Cluster flip"] -.->|"limits leak"| P
    ITT["As-assigned analysis"] -.->|"keeps coin groups"| A
    S4["Split, stopping, span, side effects"] -.->|"audits"| A
    BOX["Population, setting, dose, outcome"] -.->|"limits"| E
```

**Read it as a chain.** The coin gives you a fair start. Each later step can break the fairness or narrow what the result means.

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| Random **assignment** / random **sample** | Asking if the treatment caused the gap | Asking if the people studied represent a larger group | A fair test on volunteers gets sold as true for everyone |
| **Noise** / **bias** | Luck could move the result either way | The design pushes the result systematically | You add more users and get a very precise wrong answer |
| **Placebo effect** / **biased scoring** | Belief changes what really happens | Knowledge changes what gets written down | You add a fake pill but let a hopeful scorer know the groups |
| **Non-compliance** / **missing outcomes** | People did not do what was assigned | You do not know what happened to them | You think keeping a name in its group restores lost data |
| **As-assigned** / **as-behaved** comparison | Estimating the effect of the offer | Only describing people who did something, without a causal claim | Motivation gets credited to the treatment |
| **Non-compliance** / **spillover** | A person skips or swaps their own treatment | One person's treatment changes another's outcome | You fix the analysis when the design needed cluster flips |
| **Individual** / **cluster** flip | Units do not noticeably affect each other | Units share supply or contact | Leaks bias the gap, or too few clusters leave it very noisy |
| **Stopping** / **span** | Asking if the end rule was set in advance | Asking if the test covered the planned cycle and the lift held | A planned but too short test passes unnoticed |
| **Surrogate** / **guardrail** | A stand-in for the goal you care about | A watch for harm you must not cause | A rise in clicks hides a rise in refunds |
| **Internal fairness** / **external validity** | Asking if the result is right for this study | Asking if it carries to another case | "Randomized" gets read as "universal" |

### Interleaved Practice Set

Write your answer before opening each one.

> [!question] Problem 1: The reminder that "adds 8 points"  
> A coin splits 2,000 learners into two groups of 1,000. One group is offered daily study reminders. Only 400 of them switch the reminders on. Everyone takes the same machine-scored quiz at the end.
>
> - All learners offered reminders average 72.
> - The 400 who switched them on average 78.
> - The group with no offer averages 70.
>
> A manager says, "Reminders add 8 points." Compute the fair comparison. Then work out the average for the 600 who did not switch reminders on, and say what it suggests.

> [!check]- Answer & Why  
> **Fair comparison:** 72 − 70 = **2 points**. This is the effect of being *offered* reminders, assuming the gap is more than luck.
>
> **The other 600:** total points for the offered group are 1,000 × 72 = 72,000. The 400 account for 400 × 78 = 31,200. That leaves 40,800 ÷ 600 = **68**.
>
> **What it suggests:** the 600 score below the no-offer group, and the 400 score well above it. A likely reason is that switching reminders on sorted people by motivation or habits. The "8 points" compares a self-picked slice with a whole coin-made group.
>
> **What is fine here:** machine scoring removes the hopeful scorer, and everyone has an outcome.

> [!question] Problem 2: The faster delivery feature  
> A delivery app flips a coin for each of 20,000 customers. "Priority" customers go to the front of the driver queue. The counts are 10,050 priority and 9,950 standard, as planned at 50/50. Priority waits average 22 minutes and standard waits 30. The report says p < 0.001 and concludes, "Launch to everyone and cut waits by 8 minutes."
>
> Check the split. Then decide whether the conclusion holds, and design a better test.

> [!check]- Answer & Why  
> **Split:** 1/√20,000 is about 0.7 percentage points. The priority share is 50.25%, only 0.25 points from plan. The split passes.
>
> **Conclusion:** it does not hold. Both groups draw on the **same drivers**. Moving priority customers forward pushes standard customers back. If everyone has priority, nobody is ahead of anybody.
>
> **Better test:** flip whole areas or area-by-time blocks, chosen so drivers rarely cross between the two conditions. Compare waits for *all* customers in each block. Expect more noise, because the number of clusters is now what limits you.
>
> **Lesson:** a clean split and a tiny p-value do not detect spillover.

> [!question] Problem 3: The knee patch  
> A coin assigns patients to a new pain patch or to nothing. A nurse who knows each group asks, "How is your knee today?" and writes down a score. In the patch group 25% quit, many because of skin irritation. In the other group 5% quit. The analysis drops all quitters and reports less pain with the patch.
>
> Name three separate faults. For each, give the repair.

> [!check]- Answer & Why
>
| Fault | Why it matters | Repair |
| --- | --- | --- |
| No placebo | Believing you are treated can change the pain felt | Give a fake patch that looks the same |
| Scorer knows the group | Questions or recording may lean toward the patch | Hide group from the nurse and patient; use a fixed script |
| Quitters dropped, unevenly | The remaining groups are no longer the coin's groups | Analyze as assigned, and keep measuring pain in those who stop the patch |
>
> **Also:** skin irritation is a harm, so report it as a preset side-effect measure. It may also reveal who has the real patch, so check whether blinding held.
>
> **Trap:** "analyze as assigned" cannot help with patients whose pain was never recorded. The direction of that error is unknown without more information.

> [!question] Problem 4: The flashcard purchase  
> A two-week coin-flip trial among volunteer university students found that a new app raised *cards reviewed per day* by 40%. A school wants to buy it to raise end-of-year exam grades for 10-year-olds.
>
> Write the one honest sentence the trial supports. Then say which of the four boxes differ.

> [!check]- Answer & Why  
> **Honest sentence:** "This shows that offering the app for two weeks raised daily cards reviewed among volunteer university students in that study; anything beyond that needs another reason."
>
| Box | Trial | School's case |
| --- | --- | --- |
| Population | Volunteer university students | 10-year-olds |
| Setting | University study, as run | School use |
| Dose | Two weeks | A school year |
| Outcome | Cards reviewed | Exam grades |
>
> Cards reviewed is a **surrogate**. More reviews might mean faster, shallower tapping. Volunteering does not spoil the coin-flip comparison, but it limits who the result describes.

### Novel Transfer Challenge

> [!question] The mosquito repeller  
> A company tests a plug-in mosquito repeller on a crowded street block where homes share walls.
>
> - A coin assigns 2,000 homes: 1,000 get a repeller and 1,000 get nothing.
> - Residents count their own bites in a diary.
> - The plan was 8 weeks. The company stopped at 2 weeks because "the result was already significant."
> - Usable diaries came from 960 repeller homes and 700 other homes.
> - Repeller homes reported 6 bites a week and other homes 10.
> - No side effects are mentioned.
>
> The headline says, "Our repeller cuts dengue risk by 40%. Every city should buy it."
>
> 1. Check the split in the analyzed data.
> 2. Find as many separate threats as you can. Say which direction each pushes, if you can know it.
> 3. Redesign the study.
> 4. Rewrite the headline honestly.

> [!check]- Answer & Why  
> **1. Split.** There are 1,660 usable diaries. The repeller share is 960 ÷ 1,660 ≈ 57.8%, so the gap from 50% is about 7.8 points. The margin 1/√1,660 is about 2.5 points, and two margins are about 4.9. The split **fails**. The coin may have worked, but 30% of the comparison homes vanished against 4% of repeller homes.
>
> **2. Threats**
>
| Threat | Direction |
| --- | --- |
| Uneven missing diaries | Unknown: it depends on which homes stopped reporting |
| No dummy device, self-counted bites | Likely favors the repeller, through expectation and hopeful counting |
| Mosquitoes driven next door | Comparison homes get more bites, so the gap is inflated |
| Stopping on significance | Raises the chance of a false alarm and tends to exaggerate the lift |
| Two of eight weeks | Unknown whether the effect lasts or survives other weather |
| Bites stand in for dengue | A 40% drop in bites does not establish a 40% drop in illness |
| No side effects reported | Unknown harm: silence is not evidence of safety |
| One crowded block | Other housing, seasons and mosquito types may respond differently |
>
> If the device *killed* mosquitoes, neighbors would benefit too, and the gap would likely **shrink**. You need the mechanism to guess a spillover's direction.
>
> **3. Redesign**
>
> - Flip many well-separated blocks, not single homes.
> - Give comparison blocks identical dummy devices, hidden from residents and data collectors.
> - Measure mosquitoes with traps counted by people who do not know the group.
> - Fix the end date in advance and cover the planned season.
> - Analyze everyone as assigned and follow up missing homes.
> - Preset the side effects to watch.
> - To claim anything about dengue, count dengue cases, likely in a much larger study.
>
> **4. Honest headline:** "In a two-week test on one block, repeller homes recorded fewer bites; flaws prevent saying the repeller caused this."

**Carry forward:** ask who decided the groups, what happened after the flip, and how far the result can travel.
