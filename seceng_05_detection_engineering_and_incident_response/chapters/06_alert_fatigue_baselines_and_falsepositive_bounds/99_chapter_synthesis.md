## Chapter 6 Synthesis: Alert Fatigue, Baselines, and False-Positive Bounds

A detection helps only if the rule can see the activity, can tell it apart from normal behaviour, and produces few enough alerts for someone to read in time.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    D["Data: required fields, records, hosts"] --> J["Events the rule can actually judge"]
    D -->|"drift or blank fields"| M["Missed activity"]
    U["Unit of analysis"] --> P["Base rate"]
    B["Baseline: entity, value, time window"] --> R["Rule or score"]
    J --> R
    R --> T["Threshold"]
    T --> X["Tuning: scoped exclusions and grouping"]
    X -->|"creates"| S["Blind spots"]
    S --> M
    T -->|"too strict"| M
    X --> A["Alerts per day"]
    P --> A
    E["Benign tests: rule of three"] -->|"bounds false alerts"| A
    A --> Q{"A greater than capacity C?"}
    C["Staff time and triage time"] --> Q
    Q -->|"yes, persistently"| G["Backlog grows"]
    G --> M
    Q -->|"no"| V["Alerts can be read in time"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when you ask... | Use the second when you ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **False positive rate** vs **precision** | "What share of benign units alert?" | "What share of alerts are real?" | A tiny rate still gives mostly false alerts when attacks are rare. |
| **Observed rate** vs **upper bound** | "What happened in my test?" | "How high could the true rate plausibly be?" | "Zero seen" gets reported as "zero risk." |
| **Capacity $C$** vs **false positive budget $FP_{max}$** | "How many alerts can we read?" | "How many false alerts still meet our precision target?" | You meet the precision target and still overflow the queue. |
| **Event** vs **host-day** | "Was this one action suspicious?" | "Did this host show anything suspicious today?" | A rate measured on one unit is applied to the other. |
| **First-seen** vs **malicious** | "Is this absent from the counted history?" | "Does the evidence show harm?" | Releases get treated as attacks, and old intrusions as normal. |
| **Threshold** vs **exclusion** | "How strong must the signal be?" | "Which specific harmless behaviour should be ignored?" | You raise the cutoff everywhere to silence one job. |
| **Exclusion** vs **grouping** | "Should these events be ignored?" | "Should these events share one alert?" | Events are hidden entirely, or an attack is buried in a large group. |
| **Log volume** vs **field completeness** | "Are records arriving?" | "Can the rule use them?" | A healthy-looking feed hides a rule that cannot decide. |

### Interleaved Practice Set

> [!question] Problem 1: The quiet test  
> A new rule raised zero false alerts on 1,500 benign host-days. You will run it on 4,000 hosts each day. Your team can read 20 alerts per day, and existing rules already produce 14.
>
> Can you promise the new rule will fit? How many clean host-days would you need for its bound to fit the remaining room?

> [!check]- Answer & Why  
> **You cannot promise it yet.**
>
> - The 95% upper bound on the false positive rate is $3/1{,}500 = 0.2\%$ per host-day.
> - The matching daily load is $0.002 \times 4{,}000 = 8$ false alerts.
> - $14 + 8 = 22$, which is above 20.
>
> This does not show that the rule *will* overflow the queue. It shows that your test cannot rule it out.
>
> The remaining room is 6, so you need $(3/n) \times 4{,}000 \le 6$, which gives **$n \ge 2{,}000$ host-days**. These must be representative and reasonably independent. That figure also leaves no spare room for true alerts or bursts.

> [!question] Problem 2: The good news  
> A first-seen rule checks which parent process starts which child process. After a logging agent update, its alerts fall from 12 per day to 1. Record volume is normal, and the parent field is filled in on 98% of records.
>
> Of the 500,000 daily records, 10,000 come from Linux servers, and all of those now have a blank parent. The rule skips records with no parent. What do you conclude, and what could happen after the fix?

> [!check]- Answer & Why  
> **The rule is blind on Linux.** Completeness is 98% overall $(490{,}000 / 500{,}000)$ but **0% on the Linux slice**. Normal volume and a high average hid the failure.
>
> Do not assume this explains the whole drop from 12 to 1. Check how many earlier alerts came from Linux, and whether other fields or hosts changed too.
>
> After the fix, expect a possible **burst of first-seen alerts**. If the baseline is a rolling window that now includes broken days, some normal Linux pairs may be missing from history. Backfill the records if you can, or rebuild the Linux baseline from reviewed data. Watch for attacker activity during the blind period, because it must not be silently accepted as normal.

> [!question] Problem 3: Two cutoffs  
> Higher scores are more suspicious. On a labeled set of 100 malicious and 1,000 benign sessions:
>
| Alert when score is at least | TP | FP |
| --- | --- | --- |
| 60 | 90 | 50 |
| 80 | 70 | 5 |
>
> Live traffic is estimated at 20 malicious and 10,000 benign sessions per day. Capacity is 100 alerts per day. Which cutoff do you choose? At what cost ratio would you otherwise change your mind?

> [!check]- Answer & Why  
> Apply each cutoff's **rates** to the live mix. Do not reuse the labeled set's precision.
>
| Cutoff | Live TP | Live FP | Alerts | Live precision | Misses |
| --- | --- | --- | --- | --- | --- |
| 60 | 18 | 500 | 518 | about 3.5% | 2 |
| 80 | 14 | 50 | 64 | about 22% | 6 |
>
> **Choose 80**, because 60 cannot fit the capacity of 100.
>
> On cost alone, let $M$ be the cost of a miss and $F$ the cost of a false alert. The two are equal when $500F + 2M = 50F + 6M$, so $M = 112.5F$. If a miss costs more than 112.5 false alerts, cost favours 60. You would then need more capacity or a better rule, since an unread queue does not deliver those extra detections.
>
> Record the assumed base rate and the 6 expected misses per day.

> [!question] Problem 4: The noisy backup  
> A rule on archive tool use fires 40 times each night, once per file server, because of a legitimate backup account. Three proposals:
>
> - **A:** Exclude everything run by the backup account.
> - **B:** Exclude only when the account, the scheduler's full parent path, the exact arguments and the file server list all match.
> - **C:** Keep all matches, but create one alert per account per day.
>
> Which do you pick, and how do you test it?

> [!check]- Answer & Why  
> **Pick B.** It describes one harmless behaviour with several facts that must all be true.
>
> - **A** lets anyone who steals the account hide all their archive activity.
> - **C** cuts the alert count but can bury one malicious archive among 40 routine events.
>
> Test B by replaying the real backup (it should be excluded), a known attack (it should alert), and **mutations**: one changed argument, a different parent, an unlisted host and a missing parent (all should alert).
>
> B still has a blind spot. Exact arguments do not reveal a changed settings file or environment variable, and someone who controls the scheduler may satisfy every condition. Write this down and monitor those separately.

### Novel Transfer Challenge

> [!question] The door that was never opened before  
> A company wants to detect stolen staff badges. The proposed rule alerts when a badge opens a door it has not opened in the previous 30 days.
>
> - The vendor reports **zero false alerts in 600 swipes**, all from one weekend.
> - Weekdays bring 40,000 swipes.
> - Guards can check 30 alerts per day.
> - In the new wing, 30% of swipes arrive with no badge ID.
> - To reduce noise, the vendor suggests ignoring all contractor badges.
>
> Should this go live? Give your reasoning and a safer next step.

> [!check]- Answer & Why  
> **Not as a live alert queue yet.**
>
> **The test is too small.** Even if the swipes were independent and representative, the bound would be $3/600 = 0.5\%$, or up to $0.005 \times 40{,}000 = 200$ false alerts per day. That is far above 30.
>
> **The test is also the wrong traffic.** Weekend movement differs from weekday meetings and deliveries, so even the 200 figure cannot be relied on for weekdays. Repeated swipes by the same people also carry less information than separate trials. Collecting 4,000 clean swipes would bring the arithmetic to 30, but only representative, independent trials would support it.
>
> **Part of the building cannot be judged.** A first-seen check on badge and door needs the badge ID. Measure completeness for the new wing, fix it, and in the meantime report those swipes as a coverage fault. They should not count as clean trials.
>
> **The exclusion is too broad.** A stolen contractor badge would never alert. If one routine causes noise, scope an exclusion to that badge group, those doors, the scheduled hours and an active work order.
>
> **The baseline has limits.** A badge stolen and used during the 30 days can become "normal" for those doors. A thief who only opens the owner's usual doors will not alert at all. New hires and office moves will look suspicious.
>
> **Safer next step:** run in silent mode across several ordinary weeks. Count alerts per swipe and per badge-day, keeping the two rates separate. Review a sample for truth, test grouping by badge per day, replay a simulated stolen badge, and compare the daily peaks with guard capacity before anyone is paged or any badge is automatically disabled.

**Final self-check:** for any detection, can you say what it counts, what data it needs, what it will miss and who will read its alerts?
