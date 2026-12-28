## Chapter 8 Synthesis: Diagnose the Unseen System

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Complaint"] --> B["Count it: what, where, since when"]
    B --> C["Map steps, queues, delays and loops"]
    C --> D["Write rival hypotheses with predictions"]
    D --> E["Request evidence that could disprove them"]
    E --> F{"Which structure best fits all clues?"}

    F --> G["Constraint: arrivals exceed capacity"]
    F --> H["Delay: work on the way is ignored"]
    F --> I["Variance: load or timing is uneven"]
    F --> J["Design or rule: errors arise and pass through"]

    G --> K["Backlog and longer waits"]
    K -->|"retries, chasing, rework"| G
    H --> L["Over-correction and swings"]
    I --> M["Queues and slow recovery near full load"]
    J --> N["Defects travel and cost more"]
    N -->|"rework uses capacity"| G

    K --> O["Choose a fix that changes the mechanism"]
    L --> O
    M --> O
    N --> O

    O --> P["Predict side effects"]
    P --> Q["Set baseline, failure line, review date, guardrail"]
    Q -->|"fails"| D
    Q -->|"works"| R["Look again for the new constraint"]
    R --> C
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | If you mix them up |
| --- | --- | --- | --- |
| **A: Constraint** **B: Loudest or busiest spot** | Work piles up in front of a step and later steps sit waiting. | People complain or rush there, but it keeps up with its incoming work. | You improve a step that does not limit output. |
| **A: Simple capacity shortfall** **B: Self-feeding loop** | New arrivals alone exceed what the step can handle. | The queue creates extra work (retries, chasing, rechecks). | You add capacity and leave the extra work running. |
| **A: Delayed correction** **B: Real demand swings** | Orders swing much more than demand, and stock on the way is ignored. | Orders rise and fall roughly in step with demand. | You blame customers or suppliers for swings your rule creates. |
| **A: Variance problem** **B: Average capacity shortage** | Capacity exceeds average demand, but bursts create waits. | Demand stays above capacity, so the backlog keeps growing. | You smooth timing when you need capacity, or buy capacity when smoothing would help. |
| **A: Add a buffer** **B: Shorten a delay or share information** | A known, unavoidable variation needs cover. | People act late or on an incomplete picture. | Waits and costs grow while the cause stays. |
| **A: Prevent at source** **B: Inspect later** | The design permits a slip that can be blocked or caught at once. | Some risk remains after prevention. | Defects travel farther and use up rework time. |
| **A: Evidence that fits** **B: Evidence that discriminates** | A clue matches your idea and its rivals too. | Your idea and a rival predict different results. | You feel sure without having tested anything. |

### Interleaved Practice Set

> [!question] 1. The "slow" approval desk  
> Claims flow through Intake → Review → Approval. For 20 working days, 50 claims arrived daily. Daily output was Intake 50, Review 45, Approval 45. A pile formed only before Review. A manager says, "Approval is as slow as Review, so staff both."
>
> a) Is the manager right?  
> b) How big is the pile?  
> c) If Review rises to 55 per day and arrivals stay at 50, what must you check?

> [!check]- Answer & Why  
> **a)** Not on this evidence. Approval received only 45 claims a day, so its output does not reveal its capacity. Review had waiting work and still produced 45, so that does show its current capacity.
>
> **b)** (50 − 45) × 20 = **100 claims**.
>
> **c)** Check that Approval can handle 55 per day. If it can, the pile shrinks by 5 per day and clears in **20 working days**. If it cannot, the constraint may move to Approval.

> [!question] 2. The unreliable supplier  
> A shop's stock and orders swing wildly, and staff blame the supplier. The goal is 200 units in total, **on the shelf plus on the way**. Today there are 140 on the shelf and 50 on the way. The manager orders 200 minus shelf stock.
>
> What is wrong, what would you change, and what rival explanation must you test?

> [!check]- Answer & Why  
> The current rule orders 200 − 140 = **60**. Counting stock on the way, the gap is 200 − 190 = **10**. The rule orders 50 units that are already coming.
>
> **Fix:** make stock on order visible and include it in the ordering rule. This changes information and a rule, which is likely to have more leverage than a bigger stockroom.
>
> **Rival:** delivery times really are erratic. Compare promised and actual delivery dates. Both causes can be present.
>
> **Verify:** order swings should shrink relative to sales swings. Use stockouts as a guardrail. Allow at least several delivery cycles, because orders already placed cannot be recalled by the new rule.

> [!question] 3. The outage is over, the queue is not  
> A help desk can close 100 tickets a day. After an outage, new problems are back to 80 a day, but 40 daily "Any update?" tickets also arrive. The backlog is 200. A manager proposes asking staff to work faster.
>
> What keeps the problem alive, and what would you try?

> [!check]- Answer & Why  
> Total arrivals are 80 + 40 = 120, so the backlog grows by **20 a day**. Waiting causes follow-ups, and follow-ups cause more waiting.
>
> **Try:** send status updates before people ask, and merge follow-ups into the original ticket if merging takes little staff time.
>
> **Prediction:** follow-ups must fall below 20 a day before the backlog can shrink. If they fall to 10 and stay there, the queue shrinks by 10 a day and clears in about **20 days**.
>
> **Failure line:** follow-ups are still 20 or more after the agreed review date. **Guardrail:** reopened tickets should not rise. Pushing for speed could raise them and create more work.

> [!question] 4. The team that always starts late  
> A packing team cannot start until three deliveries arrive. Each is on time 90% of days, independently. The complaint is "Packing is disorganized."
>
> How often can packing expect all three on time? What would you check before adding buffer stock?

> [!check]- Answer & Why  
> 0.9 × 0.9 × 0.9 = 0.729, or about **73%** of days. So at least one delivery is late on about 27% of days, even if each supplier looks fairly reliable.
>
> **Check:**
>
> - Do late starts match late deliveries? If packing starts late when everything is on time, something else is also happening.
> - Are the deliveries really independent? A shared truck would break the multiplication.
> - Which part is late most costly or longest, and can it be stored cheaply?
>
> A targeted buffer may help. A buffer of everything may add cost without protecting the right path.

### Novel Transfer Challenge

> [!question] The volunteer subtitle group  
> A group translates videos. Each file goes Translate → Time → Review → Publish. The complaint: "Our reviewer lead is too picky. Recruit more translators!"
>
> - Recruiting already raised new files from 20 to 30 a week.
> - Timing keeps up.
> - Review can perform 24 checks a week.
> - The review pile is now 60 files.
> - The shared list of approved names and terms changes often. Files that wait a long time become outdated and need another check.
> - These rechecks currently use 6 of the 24 weekly review slots.
>
> Diagnose the system. Propose a fix, predict a number, and state what would prove you wrong.

> [!check]- Answer & Why  
> **Structure.** Review is the constraint, and its pile feeds back into it: longer waits → outdated files → rechecks → less capacity for new files → longer waits.
>
> Only 24 − 6 = **18** new files get through Review each week. With 30 arriving, the pile grows by **12 a week**. More translators would make this worse.
>
> **Rival: the lead really is too picky.** Give similar files to different reviewers and compare return rates and review time. Pickiness could be a contributing cause, even with the loop present.
>
> **Fix.**
>
> 1. Temporarily release only 12 new files a week into the workflow.
> 2. Check names and terms automatically, or with a short checklist, just before Review.
> 3. Invite spare translators to train as reviewers, counting the training time as a cost.
>
> **Prediction.** At the start, 18 new files finish while 12 enter, so the pile falls by 6 a week. It should fall faster as rechecks decline. By week 6, expect a pile **under 30** and rechecks **under 2 a week**.
>
> **What would prove it wrong.** If waits shorten substantially but rechecks stay near 6, waiting is not the main cause of rechecks. Examine the term list, the handoff and the review rules.
>
> **Guardrails.** Watch viewer-reported errors and volunteers leaving.
>
> **Afterward.** Raise releases carefully, leaving some spare review capacity, and look again for the constraint. The automatic check helps with terms, but it cannot recall files already published with mistakes.
