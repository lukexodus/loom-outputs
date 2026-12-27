## Like With Like: Splitting Into Slices

### Advance Organizer

**Goal.** When you suspect a third thing is behind a pattern, split the data by that thing, compare inside each piece, and say what you still have not controlled.

**What you bring:**

- **Ice cream and drownings (ch02.it01):** hot weather pushes both up, so they move together without either causing the other.
- **"Of those who…" (ch00.it03):** that phrase tells you which row or column total to divide by.

**When this procedure applies:**

- You see a gap between two groups.
- You can name a suspected confounder (a common cause of who ends up in each group and of the result).
- That suspect was recorded for each person (or other unit) in the data.

The recipe has five moves: **Gap → Suspect → Split → Compare → Leftovers.**

> [!question] Entry Prediction  
> A headline says **"Coffee Drinkers Get More Than Twice as Much Lung Disease."** The study behind it (invented numbers):
>
|  | Lung disease | Total people |
| --- | --- | --- |
| Drinks coffee | 98 | 1,000 |
| No coffee | 46 | 1,000 |
>
> You learn that smokers tend to drink more coffee. If you look **only at people who never smoked**, what do you expect to happen to the gap between coffee drinkers and others? What would you need before you could be sure?

> [!check]- Answer & Why  
> The gap is 9.8% − 4.6% = 5.2 percentage points. If smoking is producing the pattern, it should **shrink** among never-smokers. If coffee does harm lungs by itself, some gap should remain.
>
> You cannot know which until you count the never-smokers. Suspecting a confounder gives you a reason to check, not a verdict. A link between coffee and disease does not by itself show that coffee causes disease.

### Conceptual Why + Worked Example

#### Why splitting works

Among people who never smoked, coffee drinkers and non-drinkers are alike on smoking. So smoking **cannot** explain any difference between them. You have made the two groups pass the stand-in test ("would they have matched anyway?") on that one feature.

Two names for what you are doing:

- A **stratum** (plural **strata**) is a slice of the data in which everyone falls in the same category of the suspect, such as "never smoked".
- A **within-slice comparison** compares the two groups using only people from the same stratum.

#### Worked example: the coffee headline

**Move 1, Gap.** Across the whole table: 9.8% versus 4.6%, a gap of 5.2 points.

**Move 2, Suspect.** Smoking. Assume for this example that people's smoking habits were settled before their coffee habits. Now check **both** links with numbers.

| Link to check | Comparison | Result |
| --- | --- | --- |
| Smoking goes with coffee | Share who smoke: coffee drinkers vs. others | 600 of 1,000 (60%) vs. 200 of 1,000 (20%) |
| Smoking goes with disease | Among non-drinkers: smokers vs. never-smokers | 30 of 200 (15%) vs. 16 of 800 (2%) |

*Why check both?* A suspect tied to only one side cannot act as the common cause. The second check looks only at non-drinkers so that coffee cannot muddy it.

```mermaid
flowchart TD
    S["Smoking (recorded)"] --> C["Coffee drinking"]
    S --> L["Lung disease"]
    C -. "claim under test" .-> L
    U["Something never recorded?"] -.-> C
    U -.-> L
```

**Move 3, Split.** Make one two-way table per stratum.

| Stratum | Group | Lung disease | Total | Rate |
| --- | --- | --- | --- | --- |
| Smokers | Coffee | 90 | 600 | 15% |
| Smokers | No coffee | 30 | 200 | 15% |
| Never smoked | Coffee | 8 | 400 | 2% |
| Never smoked | No coffee | 16 | 800 | 2% |

*Why is this still the same study?* The slices add back to it: 90 + 8 = 98 sick coffee drinkers, and 600 + 400 = 1,000 coffee drinkers.

**Move 4, Compare.** Stay inside one stratum at a time, dividing by that group's total **within the slice**.

- Smokers: 15% − 15% = **0 points**
- Never smoked: 2% − 2% = **0 points**

*Why not compare coffee-drinking smokers with never-smokers who skip coffee?* That changes two things at once, which brings the confounder straight back.

**Move 5, Leftovers.** A fair verdict reads:

> "The 5.2-point gap disappears once smokers are compared with smokers and never-smokers with never-smokers. Smoking accounts for the pattern in these data. Things the study did not record are still uncontrolled."

This does **not** prove coffee is harmless to lungs. It shows that this study's gap is no longer evidence of harm.

### Faded Example

**Headline:** "Balance Classes Cut Falls in Older Adults." In invented data, 13% of class members fell in a year (130 of 1,000), against 22.8% of non-members (228 of 1,000).

**Move 1, Gap (done):** 9.8 points.

**Move 2, Suspect (done):** age. Of class members, 80% are under 75, compared with 40% of non-members. Among non-members, falls are 12% under 75 and 30% at 75 or older.

**Move 3, Split (done):**

| Stratum | Group | Fell | Total |
| --- | --- | --- | --- |
| Under 75 | Class | 80 | 800 |
| Under 75 | No class | 48 | 400 |
| 75 or older | Class | 50 | 200 |
| 75 or older | No class | 180 | 600 |

> [!question] Your turn  
> **Move 4:** Under 75, the rates are 10% (class) and 12% (no class), a gap of 2 points. Now work out the two rates and the gap for **75 or older**.
>
> **Move 5:** Write a one- or two-sentence verdict, and name at least two things still uncontrolled.

> [!check]- Answer & Why  
> **75 or older:** class 50 ÷ 200 = 25%. No class 180 ÷ 600 = 30%. Gap = **5 points**.
>
> **Verdict:** Among people in the same age band, class members still fell less (by 2 and 5 points), but far less than the 9.8 points across the whole table. Age inflated the headline gap.
>
> **Still uncontrolled:**
>
> - Age differences **inside** each band.
> - Unrecorded things such as earlier falls, muscle strength or eyesight. People healthy and motivated enough to join may fall less anyway (healthy-user bias).
> - Coincidence.
>
> **Why report two gaps?** Each comes from a different set of people. The honest report shows both. The remaining gaps *might* be the class working, but this study cannot establish that.

### Boundary Conditions & Failure Modes

> [!warning] The tempting mistake: "I split on the confounder, so confounding is gone."  
> You dealt with **one** suspect, only as finely as you cut it.

#### 1. The slices are too coarse

"75 or older" lumps a 75-year-old with a 95-year-old. Suppose we cut that stratum again:

| Age | Class | No class |
| --- | --- | --- |
| 75 to 84 | 30 of 150 fell (20%) | 60 of 300 fell (20%) |
| 85 or older | 20 of 50 fell (40%) | 120 of 300 fell (40%) |

The 5-point gap vanishes. It came from class members in the "older" slice being **younger** than the non-members there.

#### 2. Some things were never recorded

- **Leftover confounding** (also called *residual*) comes from a suspect you did handle, but too roughly or with poor measurements.
- **Unmeasured confounding** comes from common causes that are not in the data at all. You cannot split on a column you do not have.

A study 100 times larger, with the same mix of people and rates, would give the **same percentages**. More data steadies chance wobble, but it does not repair a lopsided comparison.

#### 3. The slices get too thin, or one-sided

Five yes/no suspects make 2 × 2 × 2 × 2 × 2 = 32 strata. With 2,000 people, that averages about 62 per slice, before dividing them into two groups. Rates from tiny groups jump around by coincidence.

If everyone in some slice took the class, that slice has no comparison group. It runs into the "Compared to what?" problem from ch01.it03.

#### 4. What about other methods?

| Method | What it can do | Where it can fail |
| --- | --- | --- |
| **Randomized trial:** a coin flip or similar decides who gets the treatment | Tends to balance recorded **and unrecorded** causes | Small trials can be unbalanced by luck. If people ignore their assignment, the coin no longer decides who is treated. The result may not carry over to different people. |
| **Natural experiment:** an outside rule or event hands out the treatment, somewhat like a coin | Can get around some unrecorded causes | Only as good as the claim that the handout was coin-like |
| **Regression:** a statistical method that can hold several recorded things fixed at once | Helps when slicing would leave slices too thin | Relies on assumptions about the shape of the relationships, and cannot directly hold fixed what was never recorded |

So when a headline says "even after controlling for age and income," ask: *how well were those measured, and what else is missing?*

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A company announces: **"Students Using Our Study App Pass Far More Often."** (Invented data.) Students are sorted by last term's marks.
>
| Last term | Group | Passed | Total |
| --- | --- | --- | --- |
| High marks | App | 540 | 600 |
| High marks | No app | 176 | 200 |
| Low marks | App | 100 | 200 |
| Low marks | No app | 288 | 600 |
>
> Run all five moves. Does the app raise pass rates as much as the headline suggests?

> [!check]- Answer & Why  
> **Gap:** app 640 of 800 = 80%. No app 464 of 800 = 58%. The gap is 22 points.
>
> **Suspect:** earlier marks, which were set before this term's app use. High-mark students are 75% of app users (600 of 800) but 25% of non-users (200 of 800). Among non-users, high-mark students pass far more often (88% vs. 48%).
>
> **Split and compare:**
>
> - High marks: 90% vs. 88% = 2 points
> - Low marks: 50% vs. 48% = 2 points
>
> **Leftovers:** "Most of the 22-point gap goes away when students with similar earlier marks are compared. A 2-point gap remains in both slices."
>
> The remaining 2 points could reflect the app, rough high/low groupings, unrecorded motivation or study hours, or chance. In the high-mark, no-app group of 200, 2 points is only 4 students.
>
> **Why the headline fails:** it credits the app with a gap that largely reflects who was using it.

> [!question] Transfer: a new situation  
> A driving school reports: **"Extra Lessons Make No Difference."** Of 1,000 learners who bought extra lessons, 280 failed the test. Of 1,000 who did not, 280 also failed. (Invented data.)
>
| Starting skill (judged before any lessons were bought) | Group | Failed | Total |
| --- | --- | --- | --- |
| Strong | Extra lessons | 40 | 400 |
| Strong | No extra | 160 | 800 |
| Weak | Extra lessons | 240 | 600 |
| Weak | No extra | 120 | 200 |
>
> Is the headline justified? Say what happened and what remains unknown.

> [!check]- Answer & Why  
> **Whole table:** 28% vs. 28%, so no gap.
>
> **Suspect:** starting skill. Weak starters are 60% of extra-lesson buyers but only 20% of the others, and they fail more often.
>
> **Within slices:**
>
> - Strong: 10% vs. 20%, so 10 points less failure with extra lessons.
> - Weak: 40% vs. 60%, so 20 points less failure with extra lessons.
>
> **Verdict:** the headline is not justified. The confounder **masked** a difference. Those who needed more help bought more of it, the same pattern as confounding by indication.
>
> **Still unknown:** skill differences inside "strong" and "weak", unrecorded things such as nerves or private practice, and coincidence. The slices make a benefit more plausible but do not prove one.
>
> **Why this matters:** "no gap" does not show "no effect", just as "a gap" does not show "an effect".

### Retention Anchors

**Decision triggers**

- "People who do X have more Y" → Ask who ends up doing X, and why.
- A suspect is named and recorded → Split, then compare inside each slice.
- "We controlled for Z" → Ask how finely Z was measured and what is missing.

**Invariants**

- Inside a stratum, divide by that group's total **in that stratum**.
- Compare the two groups within the same slice.
- A fair verdict ends by naming what is still uncontrolled.

**Error traps**

| Trap | Correction |
| --- | --- |
| "They move together, so one causes the other." | A common cause, reverse causation or coincidence can also produce the link. |
| "I split once, so it's fixed." | Coarse slices and unrecorded causes can remain. |
| "The study is huge, so bias washes out." | Size steadies chance wobble, not mismatched groups. |
| "The gap vanished, so there is definitely no effect." | Other confounders may still be hiding one. |

**One line to keep:** *Compare like with like, then admit where "like" runs out.*

**Next:** The Kidney Stone Table That Flips, where slicing delivers a much bigger surprise.
