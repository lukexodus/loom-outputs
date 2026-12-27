## Audit an A/B Test Report

### Advance Organizer

**Goal.** Given an unfamiliar A/B test report, decide on your own whether to believe its claimed gain.

An **A/B test** shows some people the old version (A) and others the new version (B), then compares what they do. The **lift** is how far B's result sits above A's.

**What you already have:**

- **Quitters and rule-breakers (ch07.it03):** compare people in the groups they were assigned to, and be wary of filtering them after assignment.
- **Spillovers (ch07.it04):** one group's treatment can leak into the other and distort the comparison.
- **Peeking and forking paths (ch06.it04):** stopping when the result looks good, or choosing the analysis after seeing data, raises the false-alarm rate.
- **How big, how sure (ch06.it05):** report the effect size with its compatible range.

**When to use this procedure:** whenever someone says "we tested it, and B won."

> [!question] Entry Prediction  
> A test planned a 50/50 split. Out of 1,000,000 users, 507,000 ended up in A and 493,000 in B. B's purchase rate is higher. A manager says, "The groups are nearly equal and the sample is huge, so we're safe."
>
> Do you agree? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **No.** A received 50.7% of users. From coin steps (ch05.it02), the rough luck margin for a percentage is $1/\sqrt{n} = 1/1000$, or 0.1 percentage points. The gap from 50% is 0.7 points, **seven times** that margin.
>
> Fair coin flips essentially never produce this, so something other than the flip decided who got counted. The huge sample does not repair that. It only makes it clearer that the gap is not luck.

---

### Conceptual Why + Worked Example

Random assignment works because a coin flip cuts every other arrow into "which version you saw." Hidden traits then balance on average.

That protection has to survive all the way to the spreadsheet. A test can start with a fair flip and still lose users afterwards. The label "A/B test" tells you what someone *intended*, not what happened.

#### The report

> **"New checkout page lifts purchases from 10% to 11% (p = 0.001). Ship it!"**

| Item | Plan | What happened |
| --- | --- | --- |
| Assignment | Computer coin flip per visitor, 50/50 | A: 20,600 recorded. B: 19,400 recorded |
| Duration | 14 days | Stopped after 4 days (Thursday to Sunday) |
| Purchases | Main measure | A: 2,060 (10.0%). B: 2,134 (11.0%) |
| Refunds | Must not rise by more than 1 per 1,000 visitors | A: 82. B: 149 |

#### Step 0: Was there really a coin flip?

Here the report says a computer flipped for each visitor. **Why ask:** if users or staff chose the version, you are looking at an ordinary observational comparison, where correlation does not establish causation.

#### Step 1: Check the split against luck

- Total recorded: $20{,}600 + 19{,}400 = 40{,}000$
- A's share: $20{,}600 / 40{,}000 = 51.5\%$
- Luck margin: $1/\sqrt{40{,}000} = 1/200 = 0.5$ points
- Gap from plan: 1.5 points, which is **3 margins**

**Why this comes first:** every later number is computed from these two groups. If the groups are damaged, a small p-value only says the difference is unlikely to be shuffle luck. It does not say the *version* caused it.

This failure is called **sample ratio mismatch (SRM)**: the group counts are off the planned split by more than luck can reasonably explain.

Use this hand rule for a 50/50 plan:

| Gap from 50% | Reading |
| --- | --- |
| Up to 1 margin | Ordinary luck can explain it |
| Between 1 and 2 margins | Suspicious: investigate (a fair flip does this less than 1 time in 20) |
| More than 2 margins | Mismatch: do not trust the result until it is explained |

These cutoffs are a rough teaching rule. Testing software runs a formal check, often with a strict cutoff such as p < 0.001. The problem is not rare: Microsoft researchers reported in 2019 that about 6% of their A/B tests showed it.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![A stream splits equally into two pipes. The lower pipe leaks before reaching its meter, so the two recorded amounts differ.](Attachments/ch07_it05_v1.jpg)
*A fair split at the start does not guarantee fair groups at the meter.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

In the picture, water stands for visitors, the splitter for the coin flip, and the meters for the recorded data. The analogy breaks in one important way: every drop of water is alike, but lost visitors are often a *particular kind* of person.

#### Trace the leak

Suppose the team checks the path from visitor to spreadsheet (ch03.it05: find the filter). The new page is heavy. On old, slow phones it loads so slowly that some visitors leave before they are recorded.

```mermaid
flowchart LR
    V["Version shown (coin flip)"] -->|heavier page| R["Visitor is recorded (FILTER: only these are analyzed)"]
    D["Old, slow phone"] --> R
    D --> P["Buys something"]
    V -->|effect we want| P
```

"Recorded" is a **collider**: the version and the phone both affect it. Looking only at recorded visitors links version to phone age, even though the coin flip did not.

**How much could this matter?** Try a what-if. Say 1,200 visitors are missing from B and they would have bought at only 2%, which is 24 purchases.

$$
\frac{2{,}134 + 24}{19{,}400 + 1{,}200} = \frac{2{,}158}{20{,}600} \approx 10.5\%
$$

The 1-point lift shrinks to about 0.5 points. The 2% is assumed, not observed. Missing buyers could push the answer either way, which is why the fix is to repair the recording and **rerun**. Trimming A down to 19,400 would not bring back B's lost visitors.

#### Step 2: Check the stopping rule

The plan said 14 days, but the test stopped at day 4. **Why it matters:** if the team stopped because the result looked good, that is peeking. Chance highs get frozen into the headline, and the reported p = 0.001 no longer means what it claims.

#### Step 3: Check the run length

Four days, Thursday to Sunday, include no Monday-to-Wednesday shoppers. The list actually sampled is not the population the team cares about. Run the planned length, in whole weeks.

Short tests also miss the **novelty effect**: people react to something *because it is new*, and the reaction fades as they get used to it. Here is what that can look like in a separate, longer button test:

| Week | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Lift (points) | +2.0 | +1.0 | +0.2 |

**Why it matters:** the random comparison may be perfectly fair for week 1 and still be a poor guide to month 3. The reverse can also happen, with regular users stumbling over a change at first and adjusting later.

#### Step 4: Check for harm elsewhere

**Guardrail metrics** are measures, chosen before the test, that must not get meaningfully worse even if the main measure improves. Examples include refunds, crashes, page load time and unsubscribes.

- A refunds: $82 / 20{,}600 \approx 4.0$ per 1,000 visitors
- B refunds: $149 / 19{,}400 \approx 7.7$ per 1,000 visitors
- Rise: about 3.7 per 1,000, against a limit of 1

**Why per visitor, not per order?** Buyers are a group formed *after* assignment. The new page may change who buys, so comparing only buyers breaks the random comparison.

#### Step 5: Verdict

**Do not ship on this evidence.** The split is mismatched, the test stopped early, it covered only part of a week, and recorded refunds breached the limit. Fix the recording, investigate refunds, and rerun as planned.

#### The procedure in one picture

```mermaid
flowchart TD
    Z{"0. Version chosen by a random draw?"} -->|No| X["Treat as observational: hunt confounders"]
    Z -->|Yes| S{"1. Split matches the plan, within luck?"}
    S -->|No| Y["Stop: find the leak, fix, rerun"]
    S -->|Yes| T{"2. Stopped by a rule fixed in advance?"}
    T -->|No| W["Distrust the headline size and p-value"]
    T -->|Yes| U{"3. Full planned weeks, lift holding up?"}
    U -->|No| N["Lasting effect unknown: run longer"]
    U -->|Yes| G{"4. Guardrails within limits?"}
    G -->|No| H["Weigh the harm: a lift alone is not enough"]
    G -->|Yes| L["Now read the lift and its compatible range"]
```

If one check fails, still run the others. A rerun should fix every problem at once.

---

### Faded Example

A language app shows existing users a new home screen. The headline says: **"+3 points more users complete a lesson each week."**

- A computer randomly assigned users, planned 50/50: A has 5,030 and B has 4,970.
- The planned length was 21 days, and it ran exactly 21 days.
- The guardrail: unsubscribes may rise by at most 2 per 1,000 users. A had 60 and B had 65.

| Week | 1 | 2 | 3 |
| --- | --- | --- | --- |
| A: completed a lesson | 30% | 30% | 30% |
| B: completed a lesson | 36% | 33% | 30.5% |

> [!question] Fill in the blanks
>
> - **Step 0:** A computer assigned users at random. Pass.
> - **Step 1:** A's share is 50.3%. The luck margin is ______, so the split ______.
> - **Step 2:** It ran the planned 21 days. Pass.
> - **Step 3:** The weekly lifts are ______. This pattern suggests ______.
> - **Step 4:** The rise in unsubscribes per 1,000 is ______, so the guardrail ______.
> - **Verdict:** ______

> [!check]- Answer & Why
>
> - **Step 1:** $1/\sqrt{10{,}000} = 1$ point. The gap is 0.3 points, so the split **passes**. Unequal counts are normal, because coin flips rarely split exactly.
> - **Step 3:** The lifts are +6, +3 and +0.5. This suggests a **novelty effect**. Each group has about 5,000 users, for a margin of about 1.4 points, so the week 3 gap of 0.5 could easily be luck. The steady shrinking from a large first gap is what draws attention.
> - **Step 4:** A has about 11.9 per 1,000 and B about 13.1. The rise is about 1.2, so it is **within the limit**.
> - **Verdict:** The new screen plausibly raised lesson completion during the early weeks, but "+3 points" should not be promised going forward. It averages a fading effect. Run longer to see where the lift settles. A comparison among brand-new users, who never saw the old screen, would help if it is named before looking.

---

### Boundary Conditions & Failure Modes

**A passed split check is not a certificate.** Equal counts can hide trouble. Both sides might lose the same *number* of users but different *kinds*. A non-random method can also produce a perfect 50/50.

**The hand rule has limits.**

- It is built for 50/50 plans. For a 90/10 plan it is too forgiving, so use a formal check.
- Small tests can hide real leaks. A 51.5% share is unremarkable with 400 users and alarming with 40,000.
- Count the unit that was randomized. If stores were assigned, count stores, not customers.
- For rare outcomes such as crashes, $1/\sqrt{n}$ is far too wide and can hide real harm.

**A changing split can reverse a result.** Suppose B got 1% of visitors on Friday and 50% on Saturday:

| Day | A: buyers / visitors | B: buyers / visitors | Winner |
| --- | --- | --- | --- |
| Friday | 2,000 / 99,000 = 2.02% | 23 / 1,000 = 2.30% | B |
| Saturday | 500 / 50,000 = 1.00% | 600 / 50,000 = 1.20% | B |
| **Pooled** | 2,500 / 149,000 = **1.68%** | 623 / 51,000 = **1.22%** | **A** |

This is **Simpson's paradox**. A's visitors come mostly from Friday, a high-buying day, while B's come mostly from Saturday. Compare within each period, or use a common case mix. Check each period's split against the plan in force at the time.

**Other limits:**

- Stopping early to halt serious harm can be sensible. That does not make an early "win" trustworthy. Some methods are designed for repeated looks, but their rule must be set in advance.
- Two full weeks cannot reveal a fade that takes months.
- "No clear harm" is not "no harm." Check the compatible range for each guardrail.
- With many guardrails, some will look bad by luck. Name the important ones and their limits in advance.
- Spillovers between users can bias a test that passes all of these checks.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: two reports, one decision each  
> Both used a computer coin flip with a planned 50/50 split.
>
> **Report X:** "Banner lifts sign-ups by 8%." Planned and ran 14 days. A: 101,200 users, 5.0% signed up. B: 98,800 users, 5.4% signed up. No other measures reported.
>
> **Report Y:** "New video feed wins (p = 0.02)." Planned 28 days, stopped on day 9 when p first fell below 0.05. A: 8,040 users. B: 7,960 users. Users hitting a crash: A 40, B 72. The preset limit was a rise of 1 per 1,000 users.
>
> For each, do you believe the claim? Show your checks.

> [!check]- Answer & Why  
> **Report X: not yet.**
>
> - A's share is 50.6%. The margin is $1/\sqrt{200{,}000} \approx 0.22$ points, so the 0.6-point gap is nearly 3 margins. This is a sample ratio mismatch, even though the counts *look* close.
> - The stopping rule and whole weeks are fine, but they cannot rescue damaged groups.
> - No guardrails are reported, so harm is unknown.
> - "8%" is a relative change. The absolute lift is only 0.4 points.
>
> **Report Y: no.**
>
> - A's share is 50.25% with a margin of about 0.8 points, so the split passes.
> - It stopped at the first good-looking result, which is optional stopping.
> - Nine days is far short of the plan and leaves novelty untested.
> - Crashes went from about 5.0 to 9.0 per 1,000, a rise of 4 against a limit of 1. Fix the crashes before any rerun.

> [!question] Transfer: a new setting  
> A bakery chain announces: "A/B test proves digital menu boards raise pastry sales 12%." Managers of 20 stores volunteered to install them. The other 20 stores kept paper boards. The split is exactly 20 and 20, the test ran 8 full weeks as planned, and food waste (the guardrail) did not rise.
>
> Do you believe the boards caused the increase?

> [!check]- Answer & Why  
> **Not from this evidence.** It fails Step 0. Managers chose their own group, so this is self-selection wearing an A/B label.
>
> Keen managers might both volunteer for new boards *and* push pastries harder or run busier stores. That common cause could produce some or all of the 12%.
>
> The tidy 20/20 split tells you nothing here, because no coin flip produced it. A large number of customers would not help either. To test the boards, randomly assign which stores get them and analyze stores as assigned.

---

### Retention Anchors

**Decision trigger:** when you see "B beat A," first ask *who decided which version each unit got?*

**Then check the four S's before believing the lift:**

| Check | Question | Red flag |
| --- | --- | --- |
| **Split** | Do the counts match the plan, within luck? | Gap over 2 margins |
| **Stopping** | Was the end rule fixed in advance? | "We stopped once it was significant" |
| **Span** | Full planned weeks, with the lift holding? | A few days, or a fading lift |
| **Side effects** | Did preset guardrails stay within limits? | Harm, or nothing reported |

**Invariant:** random assignment protects only the comparison that is actually preserved, from the coin flip to the spreadsheet.

**Error traps:**

- "It's called an A/B test, so it was randomized." A label is not a method.
- "The counts are close enough." Judge the gap against $1/\sqrt{n}$, not by eye.
- "p < 0.05, so it's true." A p-value does not detect a broken split.
- "Millions of users, so bias washes out." More data shrinks noise, not bias.
- "The main number went up, so ship." Check what went down.
