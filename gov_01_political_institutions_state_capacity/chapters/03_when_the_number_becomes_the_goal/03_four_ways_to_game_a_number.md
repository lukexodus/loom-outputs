## Four Ways to Game a Number

[Inference] **This whole unit mixes sourced facts with teaching inferences.** Cited statements come from sources, examples marked *invented* are practice cases, and the clues for spotting gaming are reasoned rules of thumb rather than proof.

### Advance Organizer

**Where you are:** Chapter 3, *When the Number Becomes the Goal*.

**What you already have:**

- A **proxy measure** is a number that stands in for something harder to see, and **gaming** means improving the number without the matching improvement in that thing.
- Goodhart's and Campbell's Laws say that once rewards or punishments ride on a number, people have reason to push on the number itself, and it becomes a worse guide.
- In the Rat-Tail Bounty, officials paid for tails as a proxy for dead rats. People could deliver tails while the rats lived.

**The new problem:** "Gaming happens" is too vague to investigate. If a report says waiting times fell, *what exactly might have been done, and where would it show?*

> [!question] Entry Prediction  
> An emergency department is under pressure to treat people within four hours. In one year, its success rate jumps from 70% to 95%. Name two ways this could happen **without** patients getting better care. For each, what would you look at?

> [!check]- Answer & Why  
> Possible answers: staff write down false times, turn away complicated patients, hurry or move people just before the four-hour mark, or move them into a category the clock does not cover.
>
> **Why it matters:** each act changes a different step in producing the number, so each calls for a different record. If you named only "they lied," keep going. Some gaming involves no false statement at all.

### Concrete-to-Abstract Model

#### One clinic, one target (invented)

A clinic must see patients within 14 days of their request. Its staff can make the report look good in four ways:

1. Wait to log a request until a slot is nearly free.
2. Accept the simple cases and send complicated ones elsewhere.
3. Squeeze people in on day 13 or 14, just before they count as late.
4. Relabel a late first visit as a "follow-up," which the target ignores.

Notice that a published number is built in steps, and each move attacks one step.

```mermaid
flowchart TD
    A["A person needs service"] --> B["DOOR: Who is let in?"]
    B --> C["RECORD: What is written down?"]
    C --> D["BOX: Which category?"]
    D --> E["LINE: Which side of the cutoff?"]
    E --> F["Published number"]
    G["Cream-skimming<br/>Trace: intake gets easier"] -.-> B
    H["Record falsification<br/>Trace: records clash"] -.-> C
    I["Reclassification<br/>Trace: cases change boxes"] -.-> D
    J["Threshold bunching<br/>Trace: pile-up at the line"] -.-> E
```

**The rule to carry:** [Inference] when a number improves through gaming, look for the trace at the step that was pushed.

#### 1. Record falsification: the record is untrue

**Record falsification** means altering, inventing or leaving out information so the record no longer matches what happened.

In 2014, the internal watchdog of the US Department of Veterans Affairs (VA) examined its Phoenix health system. About 1,700 veterans were on an unofficial list, their waiting time left out of official records, so leadership significantly understated waits. [upi](https://www.upi.com/Top_News/US/2014/05/28/Watchdog-Phoenix-veterans-waited-115-days-for-care-UPDATE/5841401299408/?sl=10)

Test scores can be falsified too. In Atlanta, state investigators compared how often answers had been changed from wrong to right, school by school, against the statewide average. Their report named 178 teachers and principals, 82 of whom confessed. [edweek](https://www.edweek.org/teaching-learning/report-details-culture-of-cheating-in-atlanta-schools/2011/07)[csmonitor](https://csmonitor.com/USA/Education/2011/0705/America-s-biggest-teacher-and-principal-cheating-scandal-unfolds-in-Atlanta)

**Trace:** [Inference] the official record disagrees with something made separately, such as a paper list, a phone log, or marks on the original answer sheet.

#### 2. Cream-skimming: the easy cases are chosen

**Cream-skimming** means picking the people most likely to make your number look good and avoiding the rest. Every record can be perfectly accurate.

New York and Pennsylvania published "report cards" on heart surgery results. A study found that providers shifted surgery toward healthier patients and away from sicker ones, with worse outcomes overall, especially for the sicker group. The same study also found a benefit: better matching of patients to hospitals. [nber](https://nber.org/digest/jan02/health-care-report-cards-may-fail-patients)[kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/academics-research/research/detail/2003/is-more-information-better-the-effects-of-report-cards/?p=1)

**Trace:** [Inference] the mix of people coming through the door gets easier, while hard cases show up elsewhere or go unserved.

> [!question] Checkpoint  
> A job program's records are all accurate. Its success rate rose after it began requiring applicants to already own a car. Is this falsification or cream-skimming?

> [!check]- Answer & Why  
> **Cream-skimming.** Nothing written down is untrue. The program changed *who gets counted* by changing who gets in. Comparing applicants and accepted clients before and after the rule would show it.

#### 3. Threshold bunching: results pile up at the line

A **threshold** is a cutoff separating pass from fail. **Threshold bunching** is an unusual pile-up just on the passing side.

This one is named for the pattern it leaves. Several acts can produce it: hurrying cases, holding attention on near-misses, or rewriting values.

Here are invented waiting times at the clinic:

| Days waited | Patients | Shape |
| --- | --- | --- |
| 11 | 20 | ████ |
| 12 | 21 | ████ |
| 13 | 35 | ███████ |
| **14 (limit)** | **60** | ████████████ |
| 15 | 3 | ▌ |
| 16 | 4 | ▌ |

English ambulance services had a target to reach the most urgent calls within 8 minutes. After results were made public, the recorded times showed a sharp break at exactly 8 minutes that had not existed before 2001. This suggests that some times over the limit were deliberately recorded as just under it. [blogs.worldbank.org](https://blogs.worldbank.org//impactevaluations/incorporating-reputational-concerns-in-public-sector-reform-it-may-be-effective-but-needs-creative-m)

In English emergency departments, a 2019 NHS England report found 18% of admissions happened in the last 10 minutes of the four-hour window. [post.parliament.uk](https://post.parliament.uk/?p=12032)

**Trace:** [Inference] a jump at the line, then a sudden drop. The jump shows that the line is shaping something, but not *which* act produced it.

#### 4. Reclassification: the case moves to another box

**Reclassification** means changing a case's category so that it leaves the measured group or counts more favorably. Some category changes are correct. It is gaming when the change is made to improve the number and the facts do not justify it.

Police can cancel a recorded crime by deciding it was not a crime after all, called "no-criming." A 2014 inspection in England and Wales found 20% of decisions to no-crime rape reports were incorrect. [Inference] A wrong decision alone does not show that each officer intended to game a number. [hmicfrs.justiceinspectorates.gov.uk](https://hmicfrs.justiceinspectorates.gov.uk/news/news-feed/victims-let-down-by-poor-crime-recording/)

The same inspection found crimes that were never recorded at all, almost one in five on average. That is a gap at the **record** step, not a change of box. [hmicfrs.justiceinspectorates.gov.uk](https://hmicfrs.justiceinspectorates.gov.uk/page/45/?force=kent)

**Trace:** [Inference] the measured category shrinks while a neighboring category grows.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the burglary drop (invented)

A police chief's job depends on cutting burglary. Recorded burglaries fall from 200 to 140.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Size the claim | $200-140=60$, a 30% fall | Know what needs explaining |
| 2. Check the neighboring box | "Lost property" reports rose from 50 to 108 | Cases may have moved |
| 3. Add the boxes | $200+50=250$, then $140+108=248$ | Moving cases does not change the total |
| 4. Check a separate source | Break-in calls went from 260 to 255 | A real 30% drop should probably show here |
| 5. Test rivals | Did definitions change? Did more people really lose things? | An innocent cause can make the same pattern |
| 6. Conclude | Reclassification is a strong suspect | Read the case files to confirm |

[Inference] The key move is step 3: one box fell by 60, but the two together fell by only 2.

#### Faded example: your turn (invented)

A school is rewarded for its pass rate. The pass mark is 50, and 200 students are enrolled in each year.

|  | Last year | This year |
| --- | --- | --- |
| Took the test | 196 | 170 |
| Passed | 118 (about 60%) | 128 (about 75%) |
| Scored 48 | 10 | 2 |
| Scored 49 | 11 | 1 |
| Scored 50 | 11 | 22 |
| Scored 51 | 10 | 11 |

**Step 1, done for you (the door):** 26 fewer students took the test. Find out who was missing and how they had scored before. This could be cream-skimming.

> [!question] Finish the diagnosis  
> **Step 2:** What happens at the line?  
> **Step 3:** Recalculate both pass rates using all 200 enrolled students.  
> **Step 4:** What records would you request?

> [!check]- Answer & Why  
> **Step 2:** Scores of 48 and 49 nearly vanish while 50 doubles. That is threshold bunching. Extra coaching for near-misses is a rival explanation, as is nudging marks or changing answers.
>
> **Step 3:** $118/200=59\%$ and $128/200=64\%$. The jump of about 15 points becomes 5. Much of the headline depends on who is in the bottom number of the fraction.
>
> **Step 4:** Attendance and exclusion lists, absent students' earlier scores, original answer sheets, and marking changes.
>
> **Why:** one improvement can involve two tactics. Finding one trace is no reason to stop looking.

#### Misconception repair: "Better numbers mean better service"

The tempting logic is that the number measures service, so a rise in one is a rise in the other. But the number only reports what survived the door, record, box and line.

- At Phoenix, a shorter official wait could leave out people who were still waiting.
- With surgical report cards, choosing patients could help a provider's figures while sicker patients fared worse.

The opposite shortcut, "any trace means it was all fake," is also wrong. The four-hour emergency target produced clustering, yet a 2023 analysis estimated that it reduced 30-day mortality by 14%, though it may have distorted discharge timing. [post.parliament.uk](https://post.parliament.uk/?p=12032)

**Better rule:** a better number is a claim to test. Service may have improved, worsened, or improved for some people and not others.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a manager who knows exactly what good service looks like still produce a misleading number?

> [!check]- Answer & Why  
> Knowing what is good does not remove the **incentive** to look successful. When jobs or money ride on a proxy, and real improvement is harder than moving the proxy, gaming can be attractive. This is an incentive explanation, not an ignorance explanation.

> [!question] 2. Transfer to a new case (invented)  
> A job agency's "placed within 90 days" rate rises from 40% to 65%. You find:
>
> - **A.** Far fewer long-term unemployed people are accepted.
> - **B.** Many placements are dated on days 88 to 90, and very few on days 91 to 93.
> - **C.** One-day gigs are now filed as "jobs."
> - **D.** Some listed employers have no record of hiring the client.
>
> Name the tactic suggested by each clue. Then give an innocent explanation for A and a way to test it.

> [!check]- Answer & Why
>
> - **A: cream-skimming** at the door.
> - **B: threshold bunching** at the line. Staff may be hurrying placements or changing dates.
> - **C: reclassification.** Work moved into a box that counts as success.
> - **D: possible record falsification.** A separate source clashes with the official record. Clerical error must also be ruled out.
>
> **Innocent explanation for A:** fewer long-term unemployed people lived in the area or applied. Compare applications and local figures with acceptances. If applications stayed steady but acceptances fell, that rival becomes weaker.

### Retention Anchors

**Core ideas**

- **Record falsification:** the record is untrue. Check it against something made separately.
- **Cream-skimming:** easy cases are selected. Check who was turned away.
- **Reclassification:** cases change boxes. Check the neighboring box and the combined total.
- **Threshold bunching:** results pile up at the line. Check both sides, then find out how.

**Causal chain**

High stakes on a proxy → reason to push the number → a step is altered (door, record, box or line) → a possible trace.

**Boundaries**

- [Inference] A trace is grounds to investigate, not proof of intent.
- [Inference] Finding no trace does not prove the number is honest, because your records may be too thin.
- Gaming and real improvement can happen at the same time.
