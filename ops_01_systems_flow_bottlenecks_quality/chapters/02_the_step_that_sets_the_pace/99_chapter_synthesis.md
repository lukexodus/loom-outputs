## Chapter 2 Synthesis: The Step That Sets the Pace

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MAP["Map the flow: steps, handoffs, waits, capacities"] --> LOAD["Compare demand and work mix with capacity"]
    LOAD --> EVID["Watch the work: what is it waiting for?"]
    EVID --> CON{"Name the constraint, then try to disprove it"}

    CON -->|"a rule"| RULE["Change or test the rule"]
    CON -->|"too little demand"| DEM["More capacity adds no output"]
    CON -->|"a step"| OUT["Bottleneck capacity caps system output"]

    OUT --> REL{"How fast is work released?"}
    REL -->|"faster than bottleneck"| PILE["Pile and WIP grow"]
    PILE --> SLOW["Longer flow time, later fault detection"]
    REL -->|"slower than bottleneck"| STARVE["Bottleneck starves, output falls"]
    REL -->|"paced to bottleneck"| EXP["Exploit: recover useful bottleneck time"]

    EXP --> BUF["Buffer before it, space after it"]
    EXP --> QC["Check quality before it"]
    EXP --> COVER["Cover avoidable stops, keep breaks and safety"]

    BUF --> MORE{"Still short of demand?"}
    QC --> MORE
    COVER --> MORE
    MORE -->|"yes"| ELEV["Elevate: add capacity"]
    MORE -->|"no"| RECHECK["Recheck when demand, mix, rules or capacity change"]
    ELEV --> RECHECK
    RECHECK --> LOAD
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A: Bottleneck** vs **B: Busiest-looking step** | The step has the highest load compared with its capacity, and it limits output | The step is active but may be overproducing or clearing old work | You add capacity where it produces nothing extra |
| **A: Constraint buffer** vs **B: Overproduction pile** | A small, deliberate stock protects the bottleneck from upstream stops | Work is released faster or sooner than it can be used | A protective stock gets removed, or a wasteful pile gets defended |
| **A: Starved** vs **B: Blocked** | The step has no work coming in | The step has nowhere to put finished work | You fix the feeding side when the problem is downstream, or the reverse |
| **A: Exploit** vs **B: Elevate** | Useful time is being lost at the constraint | Recoverable time is small or used up, and demand is still unmet | You spend money while free capacity sits unused |
| **A: Exploit** vs **B: Subordinate** | You change how the constraint's own time is used | You change how *other* steps behave to help the constraint | Other steps keep maximizing their own output and flood the line |
| **A: Capacity constraint** vs **B: Policy constraint** | Work waits because the step cannot process it fast enough | Work waits for permission, a schedule or a batch rule | You hire people to solve a timetable problem |
| **A: Utilization** vs **B: Throughput** | You ask how much of one station's capacity is used | You ask how much finished, usable work leaves the system | Everyone looks busy while output stays flat |

### Interleaved Practice Set

> [!question] Problem 1: The bakery's new boxing machine  
> A bakery line runs Prep (40 trays/hour), then Oven (24 trays/hour), then Boxing (30 trays/hour). Demand is 35 trays/hour. The owner wants a boxing machine that does 45 trays/hour and tells Prep to "never stop".
>
> 1. What will output be after the new machine arrives?
> 2. If Prep runs flat out for 3 hours, starting with no pile, what happens before the Oven?
> 3. What should Prep do instead?

> [!check]- Answer & Why
>
> 1. **24 trays/hour, unchanged.** The Oven has the smallest capacity, so faster boxing adds nothing.
> 2. The pile grows by 40 − 24 = 16 trays/hour, reaching **48 trays**. A tray joining the back of that pile waits about 48 ÷ 24 = **2 hours**, if trays are baked in order. A fault made at Prep could also go unnoticed for longer.
> 3. **Release about 24 trays/hour**, keeping a small buffer before the Oven. Prep then uses 24 ÷ 40 = 60% of its capacity. Its idle time is expected, because the capacities are unequal.

> [!question] Problem 2: The second cutter  
> A laser cutter is the bottleneck. It can cut 30 parts/hour over an 8-hour shift, and demand is higher than that. On a typical shift:
>
> - it stops for 30 minutes while its operator is at lunch
> - it waits 20 minutes because of an upstream jam
> - 12 of the parts it cuts were already faulty when they arrived
>
> Upstream steps have spare capacity. The manager wants to buy a second cutter. What would you try first, and how much could it gain?

> [!check]- Answer & Why  
> The ideal is 8 × 30 = 240 good parts. The losses are 15 (lunch) + 10 (jam) + 12 (faulty parts) = 37, leaving **203 good parts**.
>
> Try these first:
>
> - **Arrange relief cover** so the cutter runs while the operator still takes a full lunch.
> - **Hold a buffer of about 10 parts**, enough for a 20-minute jam, and rebuild it afterwards using upstream spare capacity.
> - **Inspect before the cutter**, and make replacements for rejected parts upstream.
>
> Together these could recover **up to 37 parts per shift**, about 18% more than now. If demand is still unmet, then consider the second cutter. Fixing the jam itself would also help.

> [!question] Problem 3: The tall stack on the manager's desk  
> A lender receives 40 applications a day. Data entry can handle 48 a day and credit checks 44 a day. A manager could approve 120 a day if working through them as they arrived, but signs them all in one batch at 4 p.m. The biggest pile is in front of the manager. A colleague says, "Hire a second approver."
>
> What is actually limiting the system, and how would you test your answer?

> [!check]- Answer & Why  
> Load ratios are: data entry 40 ÷ 48 = 0.83, credit check 40 ÷ 44 = 0.91, approval 40 ÷ 120 = 0.33.
>
> No step is overloaded, so **demand limits daily output**. The pile and much of the delay come from the **4 p.m. batch rule**: the work is waiting for a scheduled time, not for a person. A second approver on the same schedule would not remove that wait.
>
> **Test:** have the manager sign several times a day for a week. The diagnosis would be weakened if waiting time and the pile barely changed.
>
> Credit checks may still form short queues, since 0.91 leaves little room for uneven arrivals and work times.

> [!question] Problem 4: The team that "already found the bottleneck"  
> A workshop has two stations, Cut and Finish, each with 480 working minutes a day. Every item takes 6 minutes at Cut. Finish takes 4 minutes for a simple item and 12 for a custom one.
>
> Last month's daily orders were 60 simple and 10 custom. This month they are 30 simple and 40 custom. The team still paces work to Cut and releases all 70 orders each day.
>
> Where is the constraint now, and what should change?

> [!check]- Answer & Why
>
| Station | Last month | This month |
| --- | --- | --- |
| Cut | 420 ÷ 480 = 0.88 | 420 ÷ 480 = 0.88 |
| Finish | 360 ÷ 480 = 0.75 | 600 ÷ 480 = **1.25** |
>
> The total number of orders is the same, but the **mix moved the bottleneck to Finish**. At this month's mix, Finish can complete about **56 items a day** (24 simple and 32 custom). Releasing 70 adds about 14 unfinished items a day, or 70 after five days.
>
> Pace release to Finish, move the buffer in front of it and check quality before it. Then recover lost Finish time before adding capacity. Tell customers or adjust order intake too, because pacing alone does not meet the extra demand.

### Novel Transfer Challenge

> [!question] The blood donation drive  
> Donors at a community drive pass through four steps:
>
| Step | Capacity |
| --- | --- |
| Registration | 30 people/hour |
| Health screening | 15 people/hour (4 minutes each) |
| Donation beds | 18 people/hour (6 beds, 20 minutes each) |
| Rest and refreshments | 40 people/hour |
>
> About 22 people arrive each hour. One in five is turned away **at screening** for lacking ID or being under age, after using a full 4-minute slot. For this exercise, assume there are no other reasons for turning people away.
>
> The screener also spends 1 of the 4 minutes copying non-medical details onto a form. The organizer proposes adding a second registration desk and telling donors to rest for less time.
>
> 1. What limits output now, and how many people donate per hour?
> 2. What is wrong with the proposal?
> 3. What would you change, and what limits the system afterwards?

> [!check]- Answer & Why  
> **1. Screening is the bottleneck.** It sees 15 people an hour, and one in five is turned away, so only **12 donate per hour**. The screening queue grows by about 22 − 15 = 7 people an hour.
>
> **2. Neither change targets the constraint.** Registration already has spare capacity. The rest area is not limiting output either, and resting is a safety step that should not be shortened.
>
> **3. Protect the screener's time:**
>
> - **Check ID and age at registration.** About 22 × 4/5 = 17.6 eligible people an hour then head to screening. Output rises to 15 an hour, assuming registration can absorb the quick check.
> - **Have a volunteer do the non-medical copying.** Screening drops to 3 minutes, or 20 people an hour. All medical questions and checks stay.
>
> Output becomes about **17.6 donors an hour**, roughly 47% more than before. On average, **demand now limits output**. The beds are very close behind at 17.6 ÷ 18 = 0.98, so uneven arrivals will still cause queues there.
>
> If more eligible donors started arriving, the beds would become the bottleneck. Watch the bed queue, and check that screening really takes 3 minutes. If screening queues keep growing, revisit the diagnosis.
