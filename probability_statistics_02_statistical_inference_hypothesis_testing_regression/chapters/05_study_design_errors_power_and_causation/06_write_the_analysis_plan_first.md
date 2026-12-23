## Write the Analysis Plan First

### Advance Organizer

**Goal.** Before seeing any data, write one page that fixes how you will judge the evidence. Afterwards, mark clearly which results followed that page and which did not.

**When to use it.** Use this whenever you intend to say "the data show …" on the strength of a test or an interval.

**What you already have:**

- **Power and sample size:** you can simulate many fake studies to find how many participants give a good chance of detecting an effect worth caring about.
- **Blocking and pairing:** comparing two conditions within the same person removes much of the person-to-person noise.
- **Choosing a test:** the test must match how the data were produced.
- **The p-value as a tail proportion:** it is the share of results, in a world where the null hypothesis is true, that are at least as extreme as yours.

That last point matters here. To count "at least as extreme," you must decide what *extreme* means. This unit is about deciding it before the data can influence you.

> [!question] Entry Prediction  
> A study asks whether students remember more words after quizzing themselves than after rereading. The planned test is **two-sided** (a difference in either direction counts) with significance level $\alpha = 0.05$.
>
> Quizzing comes out ahead, but $p = 0.084$. A colleague says: "We expected quizzing to win all along. A one-sided test is reasonable, and it gives $p = 0.042$."
>
> Suppose the two methods really are identical, and a researcher *always* picks the one-sided direction after seeing which method is ahead. In what share of such studies would they declare a result at 0.05: **2.5%, 5%, or 10%**?

> [!check]- Answer & Why  
> **10%.** If quizzing happens to lead, they test for "quizzing is better," which has a 5% false-alarm region. If rereading happens to lead, they test the other direction, which has another 5%. They collect false alarms from both sides while reporting 5%.
>
> The argument for expecting quizzing to win may be sensible. The problem is that the *data* decided when to use it.

---

### Conceptual Why + Worked Example

#### Why the order matters

A significance level of 0.05 describes a **rule**: if the null hypothesis is true and you follow this rule over and over, you will raise a false alarm about 5% of the time.

The guarantee belongs to the rule you actually follow. "Run a two-sided test on word recall with 20 students" is one rule. "Look at the results, then choose the test" is a different rule, even if you only run one test in the end. Writing the plan first makes the rule you announce and the rule you follow the same.

#### The one-page plan

Three terms are new:

- **Primary outcome:** the one measurement, defined exactly, that will answer your main question.
- **Stopping rule:** the condition, set in advance, that ends data collection.
- **Confirmatory versus exploratory analysis:** a *confirmatory* analysis was written down before seeing the data. An *exploratory* analysis was chosen or changed afterwards.

Here is the complete plan for the quizzing study. The scenario and data are invented for teaching.

| Line | What the page says | Why this line exists |
| --- | --- | --- |
| Question | Does self-quizzing improve next-day word recall compared with rereading, for students at this tutoring center? | Names the comparison and who it is about |
| Design | Each student learns two 20-word lists, one per method. Coin flips set the method order and which list goes with which method. | Pairing cuts noise; random assignment supports a causal claim |
| Primary outcome | Words recalled out of 20 after 24 hours. For each student, $d$ = quiz score − reread score. | Stops you from later swapping in another score that looks better |
| Sample size | $n = 20$. The smallest gain worth detecting is 2 words; the assumed standard deviation of $d$ is 3. Power is about 80%. | Ties $n$ to a purpose |
| Primary test | Two-sided sign-flip test on the mean of $d$; $\alpha = 0.05$; 10,000 flips; seed 2026 | Fixes what "extreme" means |
| Second method | Paired t-test and 95% t interval, as a sensitivity check | It cannot replace the primary test if it looks nicer |
| Exclusions | Drop a student (both scores) only for a missed session or reported outside study. Decide without looking at scores. | Removals cannot be steered by results |
| Stopping rule | Stop when 20 students have completed both sessions, or after 4 weeks, whichever comes first. Analyze once. | The end of the study does not depend on the answer |
| Everything else | Any other analysis will be labelled exploratory. | Leaves room to learn without overstating |

Date the page and send it to someone else before collecting data. That gives you a record that memory cannot quietly revise.

#### Run exactly what the page says

The 20 differences come in:

`4, -1, 7, 0, 2, 3, -3, 1, 6, -2, 1, 0, 4, -1, 2, 1, -4, 3, 0, 1`

If the method made no difference, random assignment means each student's $d$ could just as easily have had the opposite sign. So we flip signs at random and see how often chance alone does as well as the real data.

```python
import random

diffs = [4,-1,7,0,2,3,-3,1,6,-2,1,0,4,-1,2,1,-4,3,0,1]  # quiz - reread
observed = sum(diffs) / len(diffs)

rng = random.Random(2026)      # seed written in the plan
reps = 10000
extreme = 0                    # accumulator
for _ in range(reps):
    flipped = [d * rng.choice([-1, 1]) for d in diffs]
    mean_flipped = sum(flipped) / len(flipped)
    if abs(mean_flipped) >= abs(observed):   # abs = both directions
        extreme += 1

print(observed)
print((extreme + 1) / (reps + 1))            # add-one p-value
```

The observed mean is 1.2 words. Counting every possible sign pattern gives an exact two-sided p-value of about **0.084**, and the script's random flips should land close to that.

Now the formula route. The standard deviation of $d$ is about 2.80, so

$$
t = \frac{1.2}{2.80/\sqrt{20}} \approx 1.92, \qquad \text{19 degrees of freedom}
$$

This gives $p \approx 0.07$, with a 95% interval of about $-0.11$ to $2.51$ words.

|  | Sign-flip simulation | Paired t formula |
| --- | --- | --- |
| Where the null distribution comes from | Flipping the signs of your own differences | A mathematical t curve |
| What it leans on | Signs being exchangeable under the null | The mean difference behaving roughly normally |
| Two-sided p | 0.084 | 0.07 |
| Role in this plan | Primary | Check |

**Report:** "Mean gain 1.2 words (95% t interval −0.11 to 2.51); planned sign-flip test $p = 0.084$. We did not reject the null hypothesis."

This does **not** show that quizzing has no effect. The interval includes zero, and it also includes gains larger than the 2 words we care about. The study is inconclusive.

#### Misconception 1: "A reasonable change after peeking is fine"

Switching to one-sided would turn 0.084 into 0.042. The picture shows why that number is not what it claims to be.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 235" role="img" aria-label="Choosing the tail after looking (svg_diagram)" style="max-width:100%;height:auto">  
 <title>Choosing the tail after looking (svg_diagram)</title>  
 <text x="280" y="20" text-anchor="middle" font-size="14" fill="currentColor">Choosing the tail after looking (svg_diagram)</text>  
 <polygon points="35,180 35,179.7 70,178.5 105,173.8 140,161 165,143.8 165,180" fill="`#e07a2f`" />  
 <polygon points="395,180 395,143.8 420,161 455,173.8 490,178.5 525,179.7 525,180" fill="`#e07a2f`" />  
 <polyline points="35,179.7 70,178.5 105,173.8 140,161 165,143.8 175,134.5 210,95 245,56.5 280,40 315,56.5 350,95 385,134.5 395,143.8 420,161 455,173.8 490,178.5 525,179.7" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="25" y1="180" x2="535" y2="180" stroke="currentColor" />  
 <text x="105" y="135" text-anchor="middle" font-size="13" fill="currentColor">5%: "rereading wins"</text>  
 <text x="455" y="135" text-anchor="middle" font-size="13" fill="currentColor">5%: "quizzing wins"</text>  
 <text x="280" y="198" text-anchor="middle" font-size="12" fill="currentColor">no difference</text>  
 <text x="280" y="224" text-anchor="middle" font-size="13" fill="currentColor">Open to both claims: 5% + 5% = 10% false alarms</text>  
</svg>

The curve is a schematic of results when the null hypothesis is true. One study cannot land in both tails, so the two 5% chances add.

The same worry applies to other "reasonable" changes, such as dropping an odd-looking student or switching to the t-test because 0.07 is smaller than 0.084. Ask: *would I have made this change if it had pushed the result the other way?* You often cannot answer honestly once you have seen the data. So keep the planned result as the headline and label the change exploratory.

#### Misconception 2: "Exploratory analysis is illegitimate"

Suppose you then notice that students who already use flashcards seem to gain more. Looking was fine. This may be the most useful thing you learn.

What you may say is: "Exploratory: the gain appeared larger among flashcard users. This should be tested in a new study." What you may not say is: "We found that quizzing works for flashcard users."

The pattern *suggested* the idea, so the same data cannot serve as an independent test of it. The structure looks like this:

```mermaid
flowchart TD
    A["Question"] --> B["Dated one-page plan"]
    B --> C["Collect data until the stopping rule is met"]
    C --> D{"Was this analysis on the page?"}
    D -- "Yes" --> E["Confirmatory: the planned error rate applies, if design and assumptions hold"]
    D -- "No" --> F["Exploratory: report as a labelled lead"]
    F --> G["Write a new plan and collect new data"]
    G --> C
```

---

### Faded Example

A clinic asks whether a text-message reminder reduces missed appointments. Fill in the blanks **(a)** to **(d)**.

| Line | Plan |
| --- | --- |
| Question | Does a reminder sent the day before reduce missed appointments at this clinic? |
| Design | Each eligible patient is randomly assigned to reminder or no reminder. |
| Primary outcome | **(a)** ______ |
| Sample size | About 330 per group, for about 80% power to detect a drop from 20% missed to 12% |
| Primary test | Two-sided label-shuffling test on the difference in proportions, $\alpha = 0.05$ |
| Second method | **(b)** ______ |
| Exclusions | Appointments cancelled by the clinic |
| Stopping rule | **(c)** ______ |

After the data arrive, someone notices that reminders seemed to help mostly patients under 30.

**(d)** How should this be reported?

> [!check]- Answer & Why  
> **(a)** Whether each patient missed their *first* scheduled appointment after assignment (yes or no). "Attendance" is too loose: it does not say which appointment, or whether a late arrival counts. A full plan would also state the lateness cutoff. Using one appointment per patient also keeps repeat visits from being treated as independent people.
>
> **(b)** A two-proportion z-test (or the chi-square test on the 2×2 table), with an interval for the difference in proportions. It reaches the question by formula instead of shuffling. It is a check, not a backup to promote if it looks better.
>
> **(c)** For example: "Enroll until 330 patients per group have reached their appointment date, or until a stated calendar date, whichever comes first. Analyze once." The rule must not mention the result. "Continue until $p < 0.05$" lets the answer decide the sample size, so the announced 5% no longer describes your rule.
>
> **(d)** As exploratory: "The reduction appeared larger under age 30; this was not planned." It can justify a new study with age written into the plan.

---

### Boundary Conditions & Failure Modes

**A plan cannot repair a biased design.** Suppose students *choose* whether to quiz or reread. Motivated students may choose quizzing more often. You could write every line of the plan and follow it perfectly, yet motivation would still be confounded with method. More students would narrow the interval around a mixed-up quantity.

**A plan does not create a representative sample.** Random assignment supports "quizzing caused the difference" among participants. Extending that to all students needs a separate argument, ideally random sampling.

**A vague plan fixes nothing.** "We will compare scores using a suitable test" leaves the outcome, test and direction open. A good check: could a stranger run your analysis from the page without asking you anything?

**Reality sometimes forces a change.** A test room floods, or a plot shows that your planned method badly fits the data. Do not follow a broken plan blindly. Write down what changed, when, why, and whether you had seen the outcome comparison. Show the planned result too where it can be computed. A change made before anyone sees outcomes can be dated and added to the plan. A change made after seeing them is exploratory.

**Confirmatory does not mean true.** A planned test can still produce a false alarm or miss a real effect. And $p = 0.084$ is not an 8.4% chance that the null hypothesis is true. It is a tail proportion computed by *assuming* the null.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A gardener wants to know whether soil mix B grows taller tomato seedlings than her usual mix A. Window positions differ in light. She has trays that each hold two pots. The smallest difference she cares about is 1.5 cm, and she guesses that within-tray differences have a standard deviation of 2.2 cm. A power simulation says 20 trays gives a little over 80% power.
>
> Write her complete plan: question, design, primary outcome, sample size, primary test, second method, exclusions, stopping rule, and how other findings will be treated.

> [!check]- Answer & Why
>
| Line | Model answer | Why |
| --- | --- | --- |
| Question | Does mix B change seedling height compared with mix A under her growing conditions? | Two-sided, because B could be worse |
| Design | 20 trays, one A pot and one B pot each; a coin flip sets which side gets B | Each tray is a block, so light differences between trays cancel |
| Primary outcome | Height in cm from soil to highest growing tip on day 21; $d$ = B − A per tray | Fixes what, how and when |
| Sample size | 20 trays, based on 1.5 cm and SD 2.2 cm | States the assumptions behind $n$ |
| Primary test | Two-sided sign-flip test on mean $d$, $\alpha = 0.05$, with number of flips and seed stated | Mirrors the pairing |
| Second method | Paired t-test and interval | Sensitivity check |
| Exclusions | Drop a whole tray if a pot is knocked over or a seed never sprouts, judged before comparing heights. Also report the count of failed sprouts by mix. | Keeps pairs intact; if one mix stops sprouting, dropping trays could hide that and bias the comparison |
| Stopping rule | Measure all trays once on day 21, then stop | Cannot wait for a favorable day |
| Other findings | Leaf color, day 28 height and so on are exploratory | Keeps them available without overstating them |
>
> Your wording can differ. Check that the analysis is paired, the outcome is exact, and nothing depends on seeing results.

> [!question] Transfer: a very detailed plan  
> An exercise app compares users who *switched on* a new coaching feature with users who did not. Before seeing data, the team fixed the outcome (workouts in 30 days), 5,000 users per group, the test, the exclusions and the stopping rule. The result is $p < 0.001$. Afterwards they also find a large difference in weekend workouts.
>
> 1. Can they say the feature *causes* more workouts?
> 2. How should the weekend finding be reported?
> 3. What one change would most strengthen the causal claim?

> [!check]- Answer & Why
>
> 1. **No.** Users chose the feature, so people already keen to exercise may be over-represented in that group. The plan was followed, and the groups may well differ, but the reason is not identified. A large $n$ reduces random noise, not this bias.
> 2. **As exploratory.** It was chosen after looking, however large it appears.
> 3. **Randomly assign** which users get the feature, then write a new plan and collect new data. Compare everyone as assigned, including people offered the feature who ignore it, so that choice does not creep back in. This measures the effect of *being given* the feature.

---

### Retention Anchors

**Decision triggers**

- About to collect data → write the page first.
- About to change anything after seeing results → call it exploratory.
- About to say "causes" → check how people ended up in each group, not just the plan.

**Invariants**

- The error rate belongs to the rule you actually followed.
- The plan states what, how many, which test, who is excluded and when to stop.
- Exploration proposes; a new planned study tests.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The change is sensible, so it counts as planned." | Sensible and chosen in advance are different things. |
| "Exploratory means worthless." | It is a lead, honestly labelled. |
| "We planned it, so it is unbiased." | A plan controls your choices, not a flawed design. |
| "Not significant means no effect." | Read the interval. |

The next unit asks a further question: even when a planned test comes out significant, how much should you believe it?
