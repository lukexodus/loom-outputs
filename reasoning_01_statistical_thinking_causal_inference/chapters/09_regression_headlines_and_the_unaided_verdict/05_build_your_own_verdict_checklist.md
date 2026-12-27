## Build Your Own Verdict Checklist

### Advance Organizer

**Goal.** Rebuild, from memory, one ordered set of questions that takes any study to a justified verdict.

**When to use it.** Use it whenever a headline, A/B test report (a trial of version A against version B), or regression result (a fitted-line summary) asks you to believe something.

**What you bring with you:**

- **Where the line breaks:** a fitted line can mislead through outliers, curves, or stretching past the data.
- **Bad controls and backward arrows:** holding the wrong thing fixed, or reading an arrow backwards, distorts a regression.
- **"Doubles your risk":** always ask what the starting risk was.
- **"No significant difference":** this does not show that there is no difference.
- **A/B audits:** check group counts, early peeking, and harm to other measures.
- **"As-if random":** a natural experiment's claim of luck has to be tested.

> [!question] Entry Prediction  
> A study of 40,000 app users reports that each extra weekly reminder is associated with 12 more minutes of exercise ($p < 0.001$). The headline says **"Reminders make you exercise."** Users chose their own number of reminders.
>
> A friend says: "Huge sample, tiny p-value. It's true." Do you agree? If not, is the headline therefore false?

> [!check]- Answer & Why  
> Neither verdict is earned. People who already want to exercise may set more reminders, so motivation could produce the whole link.
>
> - **The large sample** shrinks random luck. It does nothing to make the two groups comparable.
> - **The tiny p-value** says a pattern this strong would be rare if only chance were at work. It does not say *which* non-chance explanation is right.
> - **"False" is also unearned**, because reminders might still help. The right answer is **cannot tell**.

### Start With Broken Studies

Each of these sounds convincing until one particular question is asked.

| Claim | What is actually going on | Question that catches it |
| --- | --- | --- |
| "Towns that send more firefighters suffer more fire damage, so send fewer." | Bigger fires draw more firefighters *and* do more damage. | What else could explain it? |
| "Firms still open after ten years took big risks, so take big risks." | Risk-takers that closed are not on the list. | Who is missing? |
| "You tested positive, so you very likely have it." (1 in 100 have it; the test catches 90% of cases and falsely flags 9% of others.) | Of 1,000 people, about 9 true positives and 89 false ones. Only about 9% of positives are real. | Out of how many? |
| "The top school is tiny, so tiny schools teach better." | Small groups swing widely and often fill the bottom of the table too. | Could it be luck? |

A fixed set of questions, asked in a fixed order, stops you from checking only the flaw that happens to catch your eye. This is **ordered triage of failure modes**. *Triage* means working through things in a set order, and a *failure mode* is one particular way a study goes wrong.

### The Seven Checks

| # | Check | Ask yourself | What to look for |
| --- | --- | --- | --- |
| 1 | **Claim** | What exactly is said? | Descriptive, predictive, or causal |
| 2 | **Comparison** | Compared with whom? | Comparison group, how people got into each group, correct denominator |
| 3 | **Arrows** | What else could make this pattern? | Common cause, reverse causation, bad control, pooling reversal |
| 4 | **Filters** | Who is missing? | Self-selection, survivors, nonresponse, dropouts, collider |
| 5 | **Base rate** | Out of how many? | Starting risk, percentage points, counts behind a positive test |
| 6 | **Noise** | Could it be luck? | Sample size, compatible range, many tries, peeking |
| 7 | **Design limits** | How far does it travel? | Design assumptions, who was studied, dose, outcome measured |

**Why this order?**

- The **claim** comes first because it decides what evidence is needed. A prediction can be good even when a causal story is wrong.
- **Comparison, arrows, and filters** come before noise because they concern bias. A very precise number from a lopsided comparison is still wrong ("tight but wrong").
- **Base rate** tells you how big the finding really is before you ask whether it is luck.
- **Design limits** come last, because you need to know what was found before asking where else it applies.

### Three Verdicts, Not Two

While walking the checks, mark each one as **passed**, **broken** (the report itself shows the claim's support is wrong), or **open** (a specific rival story could be true, and the report cannot settle it).

```mermaid
flowchart TD
    subgraph W["Walk the checks in order"]
        direction TB
        A["1. Claim"] --> B["2. Comparison"]
        B --> C["3. Arrows"]
        C --> D["4. Filters"]
        D --> E["5. Base rate"]
        E --> F["6. Noise"]
        F --> G["7. Design limits"]
    end
    W -->|"a check is broken"| X["FAILS"]
    W -->|"reach the end"| H{"Any check open?"}
    H -->|"yes"| J["CANNOT TELL"]
    H -->|"no"| K["HOLDS, within its scope"]
```

| Verdict | What it means | What it does **not** mean | You must state |
| --- | --- | --- | --- |
| **Holds** | The rival stories have been closed | Proven for everyone, forever | The scope |
| **Fails** | The report shows the support is broken | The opposite is true | The broken check |
| **Cannot tell** | A named rival is still open | "I give up" | The rival and the missing fact |

Every verdict ends with **evidence that would change it**. Name a fact that could actually be collected and say what each result would do. "More research is needed" does not count. "Assign reminder numbers by coin flip; if the gap remains, the claim gains support, and if it vanishes, it fails" does.

### Conceptual Why + Worked Example

**Report.** A university tracked all 4,000 students in a course. Optional help sessions were offered. Headline: **"Help sessions hurt: attendees pass less often."**

| Group | Attended: passed | Skipped: passed |
| --- | --- | --- |
| Struggling before term | 800 of 1,600 = **50%** | 160 of 400 = **40%** |
| Strong before term | 360 of 400 = **90%** | 1,280 of 1,600 = **80%** |
| **Everyone pooled** | 1,160 of 2,000 = **58%** | 1,440 of 2,000 = **72%** |

Pooled, attendees do 14 points worse. Inside *each* group, they do 10 points better. This is Simpson's paradox.

**Check 1, claim.** "Hurt" is causal: it says attending changes whether you pass.  
*Why this step:* a causal claim has to survive rival explanations.

**Check 2, comparison.** Attendees are compared with skippers, and students chose which to be.  
*Why:* when people choose their own group, the groups may differ before anything happens.

**Check 3, arrows.** Struggling students attend far more often (1,600 of 2,000 attendees) and pass less often.

```mermaid
flowchart LR
    P["Struggling before term"] -->|"raises"| S["Attends sessions"]
    P -->|"lowers"| Y["Passes course"]
    S -.->|"effect in question"| Y
    M["Motivation, not recorded"] -.-> S
    M -.-> Y
```

*Why:* prior struggle is a common cause, fixed *before* the sessions, so the arrows say to split by it. Giving both rows a half-and-half student mix yields 70% for attending and 60% for skipping. The headline's direction was produced by unequal case mix.

**Verdict on "sessions hurt": FAILS at check 3.**  
**What would change it:** finding that "struggling" was actually judged *after* sessions began. The split could then be holding fixed something the sessions had changed.

#### Now judge the flipped claim: "Sessions help"

A failed headline does not make its opposite true, so this new claim needs its own walk.

| Check | Finding | Mark |
| --- | --- | --- |
| 1 Claim | Causal | Noted |
| 2 Comparison | Self-chosen groups, split by prior struggle | Continue to arrows |
| 3 Arrows | Within each group, motivated students may both attend and pass | **Open** |
| 4 Filters | All 4,000 counted; withdrawals counted as not passing | Passed |
| 5 Base rate | 40% to 50% and 80% to 90%: 10 points in each | Passed |
| 6 Noise | Smallest group is 400, so rough margin $1/\sqrt{400}$ = 5 points; both groups show a 10-point gap | Passed |
| 7 Design limits | Scope: this course at this university | Passed for that scope |

**Verdict on "sessions help": CANNOT TELL.** The open rival is motivation.  
**What would change it:** a lottery for session places. If lottery winners pass more often, the claim gains real support. If they pass at the same rate, motivation is the better explanation for the within-group gaps.

### Faded Example

**Report.** 800 people were split by coin flip: 400 to a six-week sleep program and 400 to a waiting list. A wrist sensor recorded who slept at least seven hours. Headline: **"Program lifts good sleepers from 50% to 70%."**

The main result counts only those who finished:

| Group | Finished | Good sleepers among finishers |
| --- | --- | --- |
| Program | 200 | 140 |
| Waiting list | 380 | 190 |

An appendix says everyone who quit was still measured. Good sleepers numbered 60 of the 200 program quitters and 10 of the 20 waiting-list quitters.

> [!question] Fill in the missing steps
>
> - **Check 1:** Causal claim.
> - **Check 2:** Coin-flip groups of 400 each.
> - **Check 3:** Random assignment cuts outside arrows into *who was assigned*.
> - **Check 4:** ______ (Rebuild both groups as assigned and compare.)
> - **Verdict:** ______
> - **Evidence that would change it:** ______
> - **Twist:** What if there were no appendix?

> [!check]- Answer & Why  
> **Check 4 is broken.**
>
> - Program: $(140 + 60)/400 = 200/400 = 50\%$
> - Waiting list: $(190 + 10)/400 = 200/400 = 50\%$
>
> Keeping only finishers removed far more people from one group than the other, and the program's quitters slept worse. The coin flip protected the groups *as assigned*, not the groups that remained.
>
> **Verdict: FAILS.** The claimed 20-point lift disappears. This does not prove the program does nothing: a small effect could still hide within the luck margin.
>
> **What would change it:** finding that the appendix miscounted the quitters, and that a corrected as-assigned comparison shows a clear gap.
>
> **Twist: CANNOT TELL.** If none of the 200 program quitters slept well, the program rate is 35%. If all did, it is 85%. The waiting list cannot move far (only 20 are missing), so the answer could go either way.

### Boundary Conditions & Failure Modes

A strong design closes some doors, not all of them.

| Design | What it helps with | Where it can still break |
| --- | --- | --- |
| **Randomized trial or A/B test** | Balances hidden traits on average at assignment | Dropout, group counts off plan, spillover, peeking, stand-in outcomes, different people or doses elsewhere |
| **Cutoff comparison** | People just either side of a line are alike | Gaming the line; effect applies near the line |
| **Difference-in-differences** | Subtracts change that both groups share | Trends would not have stayed parallel; a second change arrives |
| **Instrument (outside nudge)** | Uses a push unrelated to hidden traits | The nudge reaches the outcome another way; effect applies to those it moved |
| **Regression** | Compares within slices of measured variables | Omitted or crudely measured variables, bad controls, reverse causation, outliers, curves, extrapolation |

**Three shortcuts that wreck a verdict:**

- **"They move together, so one causes the other."** Checks 2 to 4 exist to test the rival stories.
- **"$p < 0.05$, so it's true."** Suppose 1,000 ideas are tested, 100 are real, and each real one has an 80% chance of detection. You expect 80 true hits and $900 \times 0.05 = 45$ false ones. So 45 of 125 significant findings, or 36%, are false.
- **"The sample is enormous, so bias washes out."** Multiply every count in the help-session table by 100 and the pooled headline is just as backwards.

**Where the checklist itself stops.** It judges what a report supports. It cannot reveal invented data or results the authors never mention. It also depends on the exact wording: "Attendees pass less often" holds as a *description* of these students, while "sessions make you fail" does not.

### Exit Check (Unassisted Problem & Transfer)

Close or cover the sections above. Write the seven checks from memory before opening either problem's answer.

> [!question] Problem 1: A/B test report  
> A shop split visitors by coin flip between an old and a new checkout button. The plan was 5,000 visitors per group. The team checked results daily and stopped on day 9, the first time $p$ fell below 0.05.
>
> Every assigned visitor was counted. Purchases were 50 of 1,000 (old) and 74 of 1,000 (new), with $p = 0.03$. Headline: **"The new button raises purchases."**
>
> Give the verdict, the deciding check, and the evidence that would change it.

> [!check]- Answer & Why  
> **Verdict: CANNOT TELL, left open at check 6 (noise).**
>
> - **Checks 1 to 4:** causal claim, coin-flip comparison, no dropped visitors.
> - **Check 5:** purchases rose from 5.0% to 7.4%, or 2.4 percentage points.
> - **Check 6:** stopping at the first "significant" day gives luck many chances to cross the line. The reported 0.03 understates how easily this could happen with no real effect. Early stops also tend to overstate the size.
> - **Check 7:** any result applies to this shop's visitors and this button.
>
> It is not "Fails," because the button may well work. **What would change it:** a fresh test with the sample size fixed in advance. A clear gap would move the claim to Holds (for this shop). A range tightly around zero would count against any worthwhile effect.

> [!question] Problem 2: A new setting  
> A city had 5,000 applicants for free transit passes and drew 2,000 winners by lottery. Before the draw, 30% of each group had jobs. Tax records followed every applicant. A year later, 1,080 winners and 1,380 non-winners had jobs.
>
> Judge both headlines:
>
> - **A:** "Winning a free pass raised employment among applicants."
> - **B:** "Free passes for all residents would raise city employment by 8 points."

> [!check]- Answer & Why  
> Winners: $1{,}080/2{,}000 = 54\%$. Non-winners: $1{,}380/3{,}000 = 46\%$. The gap is 8 points.
>
> **A: HOLDS.** The lottery supplies the comparison and cuts outside arrows into winning. Earlier employment is balanced, nobody is missing, and the gap is well beyond a rough margin of about 2 points. The claim is about *winning*, so it stands even if some winners never used the pass.
>
> *What would change it:* evidence that officials overrode the draw for favored applicants would reopen the comparison.
>
> **B: CANNOT TELL, at check 7.** Applicants may benefit more than residents who never applied. A citywide offer could also leave more people competing for the same jobs.
>
> *What would change it:* a citywide rollout compared with similar cities, with parallel earlier trends. A similar rise would support B; little or no rise would count against it.

### Retention Anchors

**The seven questions to carry:**

> **What is said? Against whom? What else? Who is missing? Out of how many? Could it be luck? How far does it travel?**

**Decision triggers**

| When you read... | Look hard at... |
| --- | --- |
| "People who..." | Comparison and arrows |
| "Among those who finished / survived / replied" | Filters |
| "Doubles the risk" or "tested positive" | Base rate |
| "Tiny study," "first significant result," "one of 20 measures" | Noise |
| "So everyone should..." | Design limits |

**Invariants**

- Judge the claim as worded.
- More data reduces noise, not bias.
- Fails does not prove the opposite.
- Cannot tell must name the open rival.
- Every verdict names evidence that could change it.

**Common error trap:** forcing each study into "true" or "false." First ask whether the report shows a break, leaves a door open, or closes the rival stories.

The next unit, **Cold Cases**, has you apply this from memory to studies you have never seen.
