## Thousands of Tests, Small Groups, and a Dead Salmon

### Advance Organizer

**Goal.** Given a brain-scan claim you have never seen, you will estimate how many voxels could light up by luck and raise up to three flags:

1. The study did not correct for its many tests.
2. It picked voxels using the same result it then reports.
3. It linked a trait to brains in only a few dozen people.

**Refreshers.**

- From "Headline vs. Experiment": a colored brain map shows where a task differed from a control, based on a blood signal, and the headline may claim far more than that comparison showed.
- From "Noise, Averaging, and Lucky Hits": noisy measurements sometimes look like real effects, and more tries give luck more chances.

**When to use this.** Use it whenever a claim rests on "these areas lit up" or "this brain measure tracks that personality trait, habit or ability."

> [!question] Entry Prediction  
> In 2009, Craig Bennett and colleagues put an Atlantic salmon in an fMRI scanner and showed it photos of people in social situations. The salmon was dead.
>
> The software tested 8,064 voxels (small 3D boxes of the scan image). Each voxel with nothing going on still had a 1-in-1,000 chance of passing the test by luck. How many voxels do you expect to be colored: 0, about 8, or about 800?

> [!check]- Answer & Why  
> **About 8**, because $8{,}064 \times 0.001 \approx 8$.
>
> The researchers actually found **16** colored voxels, some of them clumped inside the salmon's brain cavity. The estimate is a ballpark, so a single scan can land above or below it. The important point is that the answer is not zero, even when there is nothing to find.
>
> When the researchers adjusted the test to account for all 8,064 tries, no voxels survived.

### Conceptual Why + Worked Example

#### Why colored does not mean real

The software runs a separate test on every voxel. It colors a voxel when the result passes a **bar** that a researcher chose.

The **per-voxel false-alarm chance** is the chance that a voxel with nothing real going on passes that bar anyway. Like the fire alarms in "Counting Backwards," some alarms ring with no fire.

$$
\text{expected lucky blips} \approx \text{voxels tested} \times \text{false-alarm chance per voxel}
$$

A 1-in-1,000 chance sounds strict. Across 50,000 voxels, it produces about 50 false alarms.

**Multiple-comparisons correction** means making the evidence bar stricter because many tests were run. The strictest common version, called the Bonferroni correction, divides the accepted risk by the number of tests:

$$
\text{new bar per voxel} = \frac{0.05}{\text{number of voxels}}
$$

This keeps the chance of even one lucky voxel in the whole scan at no more than about 1 in 20. Other, gentler corrections limit how much of the colored map is likely to be luck.

Even a voxel that survives correction is not a direct recording of neurons firing. BOLD is a delayed blood signal. A colored spot also does not show that this spot does the whole job by itself, since functions emerge from connected parts.

#### Why picking and then measuring inflates the result

**Circular voxel selection** means using a result to choose voxels, then reporting the strength of that same result in the chosen voxels.

Below, strength is written as $r$, a score from −1 to +1 for how closely two things rise and fall together (0 means no straight-line link). This is a simplified cartoon in which every voxel has the same weak real link of 0.10.

| Voxel | Luck, first group | First group shows | Picked (above 0.50)? | New group shows |
| --- | --- | --- | --- | --- |
| A | +0.60 | 0.70 | Yes | 0.05 |
| B | −0.15 | −0.05 | No | 0.30 |
| C | +0.55 | 0.65 | Yes | 0.15 |
| D | +0.05 | 0.15 | No | 0.00 |
| E | −0.30 | −0.20 | No | 0.55 |

The picked voxels average about **0.68** in the first group but only **0.10** in the new group. Picking the winners also picks the voxels that had the most helpful luck, and that luck does not come back on schedule.

The fix is to **choose with one set of data and measure with another**. Researchers can also name the location before looking at their results.

In 2009, Edward Vul and colleagues reviewed studies reporting high brain-trait links and found that more than half of those surveyed had used this kind of non-independent analysis.

#### Why small groups give unstable links

**Small-sample instability** means that a link measured in few people can change greatly when you measure a different few people. One or two unusual participants can create, erase or reverse it.

In 2022, Scott Marek, Brenden Tervo-Clemmens and colleagues analyzed brain and trait data from nearly 50,000 people. With samples of 25, chance alone could move a measured link by about 0.5 in either direction. The links that held up were typically far weaker than that, and reproducing them usually took thousands of people.

So a striking link in 20 people is a poor guide to the next 20.

#### The procedure

```mermaid
flowchart TD
    A["Brain-scan claim"] --> B["Step 1: voxels tested × false-alarm chance"]
    B --> C{"Step 2: corrected for many tests?"}
    C -- No --> F1["Flag: colored voxels may be luck"]
    C -- Yes --> D{"Step 3: same data used to pick and to measure?"}
    F1 --> D
    D -- Yes --> F2["Flag: strength is inflated"]
    D -- No --> E{"Step 4: trait linked in only a few dozen people?"}
    F2 --> E
    E -- Yes --> F3["Flag: link is unstable"]
    E -- No --> V["Step 5: report every flag raised"]
    F3 --> V
```

#### Worked example (invented study)

> **"Scans Reveal the Brain's Procrastination Spot"**  
> Researchers scanned 24 students and tested 50,000 voxels for a link with a procrastination questionnaire, using a 1-in-1,000 bar per voxel. No correction is described. 63 voxels passed. In those voxels, the link was $r = 0.80$.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Estimate luck | $50{,}000 \times 0.001 = 50$ | About 50 voxels could pass with no real link anywhere. The observed 63 is not far above that. |
| 2. Check correction | None. **Flag.** The strict bar would be $0.05 / 50{,}000$, or 1 in 1,000,000. | The bar used was 1,000 times looser than this. |
| 3. Check selection | Voxels were picked for their link, then that link was reported. **Flag.** | The 0.80 includes the luck that got those voxels picked. |
| 4. Check sample | A trait linked to brains in 24 people. **Flag.** | A different 24 students could give a very different value. |
| 5. Verdict | Three flags. The study offers at most a lead to test on new people. | It does not establish a "procrastination spot." |

Three flags do not prove that no link exists. They show that this study cannot tell a real link apart from luck well enough to support the headline.

### Faded Example

> **"Gratitude Lives Here, Scans Show"** (invented)  
> 18 adults were scanned. Researchers tested 40,000 voxels for a link with a gratitude questionnaire, using a 1-in-200 (0.005) bar per voxel. No correction is described. 210 voxels passed, and the link in those voxels was $r = 0.75$.

> [!question] Fill in the missing steps
>
> 1. Expected lucky blips: $40{,}000 \times 0.005 =$ ______
> 2. Correction: ______ . The strict per-voxel bar would be ______ .
> 3. Selection: is the 0.75 trustworthy as a measure of strength? Why?
> 4. Sample: ______
> 5. Verdict in one sentence: ______

> [!check]- Answer & Why
>
> 1. **200.** The 210 colored voxels are about what luck alone would give.
> 2. **None, so flag it.** The strict bar is $0.05 / 40{,}000 = 0.00000125$, or 1 in 800,000. With 40,000 tries, a 1-in-200 bar lets many false alarms through.
> 3. **No, flag it.** The voxels were chosen because they showed the link, so their luck is built into the 0.75.
> 4. **18 people is too few** for a stable trait-brain link. Flag it.
> 5. The study does not give good evidence that these voxels track gratitude, because its colored count matches luck, its strength figure is circular and its group is small.

### Boundary Conditions & Failure Modes

- **The estimate is an average, not an exact count.** Neighboring voxels tend to move together, so lucky voxels can arrive in clumps and totals can swing widely. A clump alone is not proof.
- **A count far above the estimate** suggests more than luck is involved, but not which voxels are real. The extra could also come from a confound, such as people moving their heads more during one task.
- **"Corrected" depends on the method working.** Some corrections judge clumps of voxels instead of single voxels. A 2016 test by Anders Eklund and colleagues found that some popular settings for this let through far more false results than promised.
- **Correction and circularity are separate problems.** A study can correct properly and still overstate strength by measuring it in the voxels that survived.
- **A stricter bar has a cost.** It can miss weak effects that are real. "Nothing survived" does not mean "nothing is there."
- **A location named in advance changes the count.** If researchers chose one small area before seeing results, only the tests inside it count. Choosing it after peeking does not qualify.
- **The small-group warning is aimed at differences between people.** A study comparing each person's task scan with their own control scan can detect a strong effect reliably with far fewer people.
- **Passing all three checks is not proof.** The control condition may still be poor, and a colored voxel still shows at most involvement, not that the spot is necessary or sufficient.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> **"Brain Scan Predicts Who Will Ace Finals"** (invented)  
> 22 students, 60,000 voxels, a 1-in-1,000 bar per voxel, no correction mentioned. 75 voxels passed. The link between activity in those voxels and exam scores was $r = 0.82$.
>
> Give your estimate, your flags and one change that would address each flag.

> [!check]- Answer & Why  
> **Estimate:** $60{,}000 \times 0.001 = 60$ lucky blips, not far below the 75 observed.
>
> - **No correction.** Use a stricter bar. The strictest version is $0.05 / 60{,}000$, about 1 in 1.2 million.
> - **Circular selection.** Pick voxels in one group, then test their prediction in a new group. A real "prediction" has to work on people who played no part in building it.
> - **Small sample.** Exam score differences between people are being linked to brain differences, so far more than 22 students are needed.

> [!question] Problem 2: transfer to a new case (no scanner)  
> An app company tracked 30 daily habits and 20 attention scores in 25 users. It tested every habit against every score, using a 1-in-20 bar for each pair. 34 pairs passed. Its advertisement reports the 5 strongest links, measured in those same 25 users, and says these habits "sharpen your focus."
>
> What do you conclude?

> [!check]- Answer & Why  
> **Estimate:** there are $30 \times 20 = 600$ tests, so $600 \times 0.05 = 30$ lucky links are expected. Finding 34 is close to that.
>
> - **No correction** is described. The strictest bar would be $0.05 / 600$, about 1 in 12,000.
> - **Circular selection:** the 5 were chosen for being strongest, then their strength was reported from the same data.
> - **Small sample:** 25 people is too few to trust these links between differences in people.
>
> There is also an older problem: correlation is not causation. Even a link that held up would not show that the habit sharpens focus. That needs random assignment with a control condition.
>
> The voxels are gone, but the logic is the same: many tries, winners picked after looking and few people.

> [!question] Problem 3: do not flag by reflex  
> A team named one small brain area before collecting data. It scanned 30 people, each doing both a memory task and a matched control task, and corrected for every voxel tested inside that area. Location was chosen without using the new results.
>
> Which of the three flags apply?

> [!check]- Answer & Why  
> **None of the three.** The tests were corrected, the selection was independent, and the comparison is within each person, not a trait link across a few dozen people.
>
> This supports saying that the area was **involved** in the task compared with the control, if the control is well matched. It does not show that the area is necessary for memory or does the job alone.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Areas lit up" | Multiply voxels tested by the false-alarm chance. |
| No mention of correction | Check the full methods; if there is none, flag it. |
| A very strong link in picked voxels | Ask whether the picking and measuring used the same data. |
| A trait linked to brains in a few dozen people | Expect the number to change in new people. |

**Invariants**

- Many tests give luck many chances.
- A winner chosen for its score tends to have had good luck.
- Small groups give jumpy links.

**Common error traps**

- "It is colored, so it is real." Color only means that a voxel passed a chosen bar.
- "The link is huge, so it must hold." A huge link in a small group is a reason for more checking.
- "A flag means the claim is false." A flag means this study has not established it.

**One-line memory hook:** *Count the tries, ask who picked the winners, then count the people.*
