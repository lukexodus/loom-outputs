## Twenty Subgroups, One 'Discovery'

### Advance Organizer

**Where you are:** Chapter 6, *p-Values Without Superstition*, unit 36 of 56.

**What you bring:**

- A p-value from a shuffle test is the share of "nothing is going on" shuffles that give a gap at least as extreme as the real one, and p < 0.05 does not say the claim is true.
- A chance is a long-run count: a 5% chance means about 5 times in every 100 tries.

**The problem this solves:** A report shows you one striking result with p < 0.05. How much that result is worth depends on something the headline may never mention: how many results the researchers could have shown you instead.

> [!question] Entry Prediction  
> A tea has **no effect at all** on sleep. Researchers test it separately in 20 groups of people who do not overlap. In each group, "p < 0.05" counts as a hit.
>
> What is the chance that **at least one** group gives a hit?
>
> A. About 5% B. About 20% C. About 64% D. 100%
>
> Commit to a letter before opening the answer.

> [!check]- Answer & Why  
> **C, about 64%.**
>
> - **5%** is the chance for *one* test chosen in advance. You have 20 chances to get lucky.
> - **100%** comes from adding 5% twenty times. Adding does not work here, because some sets of 20 tests produce two or three hits while others produce none.
>
> The derivation is below, and it needs only multiplication and subtraction.

### Concrete-to-Abstract Model

#### A broken study

A team asks whether a nightly cup of ginger tea helps adults sleep. They compare 1,000 tea drinkers with a comparison group of 1,000 non-drinkers. Assume the two groups are well matched, so confounding is not today's problem.

|  | Slept well | Total | Share |
| --- | --- | --- | --- |
| Tea | 520 | 1,000 | 52.0% |
| No tea | 515 | 1,000 | 51.5% |

The gap is 0.5 percentage points, with p ≈ 0.82. Gaps this large turn up all the time from luck alone.

The team then keeps looking. They cut the people into **subgroups** (smaller slices of those studied): 5 age bands × 2 sexes × 2 sleep habits (early bird or night owl). That makes 20 slices, and each person sits in exactly one.

One slice stands out, night-owl men aged 40 to 49:

|  | Slept well | Total | Share |
| --- | --- | --- | --- |
| Tea | 34 | 50 | 68% |
| No tea | 23 | 50 | 46% |

Here p ≈ 0.04. The headline reads: **"Ginger tea helps night-owl men in their 40s sleep."**

#### What happened, as a picture

Imagine someone who fires wildly at a barn wall, walks up, finds the tightest cluster of holes, and paints a bullseye around it.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Left, a barn wall with scattered bullet holes and no target. Right, the same holes, with a marksman painting a bullseye around the closest cluster and leaving the rest outside it.](Attachments/ch06_it03_v1.jpg)
*The holes did not move. Only the target was added, after seeing where they landed.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

**How the picture maps to the study:**

- Each shot is one subgroup's test.
- The whole wall is all 20 tests.
- The painted bullseye is the decision, made after seeing results, that night-owl men in their 40s were the question.
- The other holes are the 19 slices the headline leaves out.

**Where the analogy breaks:** A visitor to the barn can see every hole, but a reader of a headline may see only the bullseye. Also, painting late does not prove the cluster was luck. It means the cluster can no longer show skill, and a fresh shot at that target is needed.

#### The structure

This is a **selection filter** applied to results instead of people. In the world we are imagining, there is no arrow from tea to sleep.

```mermaid
flowchart TD
    L["Luck in who happens to sleep well"] --> G["20 gaps, one per slice"]
    G --> F{"Filter: is p below 0.05?"}
    F -->|"Yes"| H["Reported as a discovery"]
    F -->|"No"| D["Left out of the headline"]
```

Running many tests and being able to report whichever one stands out is the problem of **multiple comparisons**.

#### Deriving the 64%

Take one test where nothing is going on.

- Chance of a false alarm: 0.05
- Chance of no false alarm: 1 − 0.05 = 0.95

For all 20 slices to stay quiet, the first must be quiet **and** the second **and** so on. The slices share no people, so treat the tests as **independent** (one result tells you nothing about another). Independent chances multiply.

$$
\text{chance all 20 are quiet} = 0.95^{20}
$$

The small 20 means "multiply twenty copies of 0.95 together." You can do this by squaring your way up:

| Tests | How to get it | Chance all quiet |
| --- | --- | --- |
| 1 | start | 0.95 |
| 2 | 0.95 squared | 0.9025 |
| 4 | previous row squared | about 0.815 |
| 5 | previous row × 0.95 | about 0.774 |
| 10 | previous row squared | about 0.599 |
| 20 | previous row squared | about 0.358 |

"At least one hit" is everything except "all quiet":

$$
1 - 0.358 = 0.642 \approx 64\%
$$

#### Check it by counting

Picture 1,000 research teams, each testing a useless tea in 20 slices. That is 20,000 tests, and 5% of them, about **1,000 tests**, are false alarms. So the average is one hit per team.

The hits are unevenly spread. About 358 teams get none, and about 642 teams share all 1,000 hits, some getting two or three. An average of 1 hit is therefore compatible with a 64% chance of at least one.

#### The general rule

With $k$ independent tests where nothing is going on:

$$
\text{chance of at least one false alarm} = 1 - 0.95^{k}
$$

| Tests behind the report | 1 | 5 | 10 | 20 | 40 |
| --- | --- | --- | --- | --- | --- |
| Chance of at least one hit | 5% | 23% | 40% | 64% | 87% |

So before weighing any reported hit, ask: **how many tests stand behind it?**

#### The repair: paint the target first

**Pre-registration** means writing down, in a dated record made before looking at the results, which group, which outcome, and which test will answer the question. A reader can then separate the planned **main result** (the question the study set out to answer) from whatever turned up along the way.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the checkout button

An **A/B test** shows two versions of something to two groups and compares them. A report says: *"The green checkout button raised purchases among Android users on weekends (p = 0.03)."* An appendix shows that 10 non-overlapping user slices were tested and only this one had p < 0.05. No slice was named in advance.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the claim | Green button causes more purchases in one slice | You cannot judge a claim until you know whom it is about. |
| 2. Count the tests | 10 | The reported p-value treats this as if it were the only test. |
| 3. Expected false alarms if the button does nothing | 10 × 0.05 = 0.5 | This is the long-run average number of hits from luck. |
| 4. Chance of at least one | 1 − 0.599 ≈ 40% | This is how often a useless button would hand you something to report. |
| 5. Planned or found? | Found afterward | The target was painted after the shots. |
| 6. Verdict | A lead, not an established effect | One hit in 10 is unsurprising with no effect at all. |
| 7. Next move | Write down "Android, weekends, purchases," then test on new users | New data did not help choose the target, so a false alarm is back to about 5%. |

#### Faded practice: your turn

A news story says blueberries reduce headaches in one particular slice of people. The full study tested **40** non-overlapping slices, none named in advance, and **2** had p < 0.05.

- Step 1, claim: blueberries cause fewer headaches in that slice.
- Step 2, number of tests: 40.

> [!question] Complete steps 3 to 5  
> 3. How many false alarms would you expect on average if blueberries do nothing?  
> 4. What is the chance of at least one? (Use 0.358 for 20 quiet tests.)  
> 5. What is your verdict on the 2 hits?

> [!check]- Answer & Why  
> **3.** 40 × 0.05 = **2**.
>
> **4.** All 40 quiet means the first 20 quiet and the second 20 quiet: 0.358 × 0.358 ≈ 0.128. At least one hit is 1 − 0.128 ≈ **87%**.
>
> **5.** Two hits is just what "blueberries do nothing" predicts on average, so the hits give little reason to believe an effect. This does **not** prove there is none. Treat each hit as a lead and test it on new people, with the slice written down first.

#### Misconception repair

> [!warning] Tempting but wrong  
> "The subgroup has p < 0.05, so it is as trustworthy as a planned main result."

The two can show the identical number and still come from very different procedures:

| Procedure, when the treatment does nothing | Chance it produces a "significant" headline |
| --- | --- |
| One test, named in advance | 5% |
| Best of 20 independent slices, chosen afterward | 64% |

The p = 0.04 in the tea study answers this question: *if this one slice had been the only test, how often would luck produce such a gap?* It does not account for the search that found the slice.

Three rescue attempts that fail:

- **"But there is a good explanation."** A story about why night owls respond to ginger is easy to invent once you know which slice won. A reason stated beforehand carries more weight, because it could have turned out wrong.
- **"A much bigger study would solve this."** Give every slice 100 times more people and each test of nothing still has about a 5% false-alarm chance. Twenty of them still give about 64%. A larger sample shrinks luck-sized gaps, but the 0.05 bar shrinks with them. It also does nothing to remove bias.
- **"Slicing is good practice. We did it for confounders."** It is. There you pick the slices from the causal diagram to make fair comparisons, and you look at all of them. Here the slices are searched and the winner is announced.

A well-known real case: a large 1988 study of aspirin after heart attacks (ISIS-2) found a clear overall benefit. Its authors also showed that patients born under Gemini or Libra appeared not to benefit. They reported this deliberately, to warn readers how far subgroup hunting can mislead.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Two reports each show p = 0.04. One tested a single question written down in advance. The other picked its best result from 20 subgroups. In two or three sentences, explain why the second deserves less trust.

> [!check]- Answer & Why  
> A good answer links the **search** to the **chance of a false alarm**. When nothing is going on, one planned test produces a hit about 5% of the time, but picking the best of 20 independent tests produces one about 64% of the time. A hit that would often appear with no effect does little to separate "real effect" from "luck."
>
> "Subgroups are small" is not enough. A properly run shuffle test already allows for group size. The missing allowance is for the number of tries.

> [!question] 2. A new case  
> Schools that **volunteered** to use a tutoring app were compared with schools that did not. The pre-registered main question, pass rates across all students, gave p = 0.40. The report then checked 12 districts separately, with no students shared between them. One district showed higher pass rates with p = 0.02. The headline: *"Tutoring app boosts pass rates."*
>
> Using the rounded value 0.599 for 10 quiet tests, judge the headline. What would you do next, and what problem would remain even after that?

> [!check]- Answer & Why  
> **Count the tests.** All 12 quiet is 0.599 × 0.9025 ≈ 0.54, so the chance of at least one district hit from nothing is about **46%**. (The 12 district tests are the search; the planned main test is separate.)
>
> **Judge the headline.** It is not supported. The planned question showed no clear gap, and the claim rests on a district found afterward. Its p = 0.02 is below 0.05, but it was still selected from 12 tries. The p = 0.40 also does not prove the app does nothing.
>
> **Next step.** Write down that district, the pass-rate outcome, and the test, then check them on a new group of students.
>
> **What remains.** Volunteering is self-selection. Eager schools may have had stronger teachers or more resources, a common cause of both using the app and passing. A successful fresh test would make luck a weaker explanation, but it would **not** turn this association into a causal effect.

### Retention Anchors

**Core primitives**

- **Multiple comparisons:** many tests, any of which could become the reported one.
- **At least one false alarm:** $1 - 0.95^{k}$ for $k$ independent tests of nothing. For 20 tests, about 64%.
- **Pre-registration:** the group, outcome, and test are fixed in writing before looking.

**Causal edges**

- More tests → more chances for luck to clear the bar.
- Report filtered on p < 0.05 → the reader sees the hits and may miss the search.
- Target fixed in advance → the search can no longer choose the question.

**Boundary conditions**

- The formula assumes nothing is going on in every test and that the tests are independent.
- With overlapping groups or related outcomes, the exact figure changes. It stays between 5% and $k \times 5\%$ (capped at 100%).
- A subgroup found afterward is not proven false. It is a lead that needs a new test.
- Pre-registration does not make a result true. A planned test can still be a false alarm, and 20 planned tests are still 20 tests.
- Neither counting tests nor pre-registering removes confounding or selection bias.

**The question to carry:** *How many tests stand behind this one, and was it chosen before or after the results were seen?*
