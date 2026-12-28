## Chapter 5 Synthesis: Flow Without Waste

**The chapter in one line:** follow one order, find where it sits, learn why, fix that cause, then check that the order got faster without losing quality or output.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Follow one order"] --> B["Split flow time into value-adding, other hands-on and waiting"]
    B --> C["Find the rule or shortage behind the long wait"]

    D["Long changeover"] --> E["Large batches"]
    E --> F["Excess WIP and waiting"]
    O["Output faster than the bottleneck"] --> F
    F --> C
    F --> G["Late feedback"]
    G --> H["Defects travel farther"]
    H --> I["Rework adds load"]
    I --> J["Less spare capacity"]
    J --> K["Slower recovery, longer waits"]
    K --> C

    L["Bunched arrivals"] --> K
    M["Inconsistent method"] --> K
    N["Separate queues"] --> K

    P["Shorter changeover"] -. "makes affordable smaller" .-> E
    Q["Pull and WIP limit"] -. "caps" .-> F
    R["Demand leveling"] -. "reduces" .-> L
    S["Standard work"] -. "reduces" .-> M
    T["Pooled queue"] -. "replaces" .-> N
    Q -. "if set too low" .-> U["Starved bottleneck, less output"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | Failure if confused |
| --- | --- | --- | --- |
| **A:** Value-adding **B:** Necessary but not value-adding | The step creates what the customer wants | The step protects or enables delivery, such as a safety check | You delete a useful check, or never try to make it lighter |
| **A:** Rework **B:** Over-processing | Work is redone because it was wrong | More is done than the customer needs | You simplify the task when the real problem is defects, or the reverse |
| **A:** Smaller batch **B:** Shorter changeover | Items wait for their batch-mates and the station can absorb more resets | Resets take too much capacity to run small batches | Smaller batches overload the station |
| **A:** WIP limit **B:** More capacity | Work is released faster than it can be absorbed | Real demand is at or above what the bottleneck can do | A cap is expected to create capacity it cannot create |
| **A:** Demand leveling **B:** Pooled queue | Work arrives in bunches | One server is idle while work waits for another | You fix the arrival pattern but keep the stranded capacity, or the reverse |
| **A:** Pooled queue **B:** Standard work | Waiting depends on which line you joined | Job time or quality depends on the method used | A shared line spreads the work but leaves the inconsistency |
| **A:** Protective buffer **B:** Excess inventory | A small stock keeps the constraint fed through normal disruption | Stock grows without protecting anything and delays feedback | You starve the bottleneck, or hide problems in a pile |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The slow print order  
> One order goes through these steps on a clock that runs continuously:
>
| Step | Time |
| --- | --- |
| Order entry | 5 min |
| Wait | 4 h |
| Printing | 20 min |
| Wait | 18 h |
| Inspection | 10 min |
| Wait | 1 h |
| Trimming | 15 min |
>
> The 18-hour wait happens because the inspector starts only when 10 jobs have piled up. A manager wants a trimmer that is twice as fast. The trimmer has no queue.
>
> Calculate the flow efficiency, judge the proposal and say where you would look first.

> [!check]- Answer & Why
>
> - **Value-adding:** printing 20 + trimming 15 = 35 min.
> - **Other hands-on:** entry 5 + inspection 10 = 15 min.
> - **Waiting:** 4 h + 18 h + 1 h = 1,380 min.
> - **Flow time:** 35 + 15 + 1,380 = **1,430 min**.
> - **Flow efficiency:** 35 ÷ 1,430 = **about 2.4%**.
>
> The faster trimmer saves 7.5 minutes, about 0.5% of flow time. Flow efficiency would even *fall* to about 1.9% (27.5 ÷ 1,422.5), although the order finishes slightly sooner. Use the ratio to diagnose, and check flow time too.
>
> Look first at the 10-job inspection rule. Try inspecting smaller groups more often, after checking the inspector's workload and any setup cost. Keep the inspection unless you have another way to protect quality.

> [!question] Problem 2: Half the batch  
> A station has 480 minutes a day. Daily demand needs 300 minutes of processing. It does 4 changeovers of 30 minutes each.
>
> Someone proposes halving every batch to cut waiting. Can the station do it? What if each changeover took 15 minutes?

> [!check]- Answer & Why  
> Halving batches for the same demand doubles changeovers from 4 to 8.
>
| Case | Processing + changeovers | Fits in 480 min? |
| --- | --- | --- |
| Today | 300 + (4 × 30) = 420 | Yes |
| Half batches | 300 + (8 × 30) = 540 | **No** |
| Half batches, 15-min changeover | 300 + (8 × 15) = 420 | Yes |
>
> Shorten the changeover first, then shrink the batch. The last case gives smaller batches with the same load as today.

> [!question] Problem 3: Monday at the help desk  
> Three agents each have their own queue. Together they can close 60 tickets a day. On Monday 90 tickets arrive, then 40 a day from Tuesday to Friday. Some agents take 10 minutes on a password reset and others take 30. One agent is often free while another has a line.
>
> Is this a capacity shortage? How big is the backlog each evening, and what would you try?

> [!check]- Answer & Why  
> Weekly demand is 90 + (4 × 40) = 250. Weekly capacity is 5 × 60 = 300. There is **enough capacity over the week**, but not on Monday.
>
| Day | Work to do | Closed | Left over |
| --- | --- | --- | --- |
| Monday | 90 | 60 | 30 |
| Tuesday | 30 + 40 = 70 | 60 | 10 |
| Wednesday | 10 + 40 = 50 | 50 | 0 |
>
> Match each symptom to a lever:
>
> - **Monday spike:** find out why it happens. If your own process causes it, such as notices sent on Friday, spread them out.
> - **10 versus 30 minutes:** compare methods and write down the current best one. First check that the tickets really are alike.
> - **Free agent beside a line:** use one shared queue, if all three can handle the tickets.

> [!question] Problem 4: The drill and the pile  
> A drill makes 100 parts per hour. Assembly, the bottleneck, uses 60 per hour, first in, first out. The pile starts empty and both run for 8 hours. At that moment the drill starts making bad holes, which only assembly can detect. Both keep running until assembly reaches the first bad part.
>
> How long until the problem is found, and how many bad parts exist by then? What changes if the pile had been capped at 30 parts?

> [!check]- Answer & Why  
> **Without a cap**
>
> - Pile: (100 − 60) × 8 = **320 parts**.
> - Delay: 320 ÷ 60 = **5 h 20 min** of assembly time.
> - Bad parts made meanwhile: 100 × 5⅓ = **about 533**.
>
> **With the pile held at 30**
>
> - Delay: 30 ÷ 60 = **30 min**.
> - The drill is paced at 60 per hour, so it makes **about 30 bad parts**.
>
> The cap can leave output unchanged if assembly stays fed. The drill will be idle some of the time, and that is fine. Whether 30 is enough protection depends on how long and how often the drill stops. Also find out why the holes went bad, and add a check at the drill if practical.

### Novel Transfer Challenge

> [!question] The blood test that takes all morning  
> A patient's blood test goes like this:
>
| Clock time | What happens |
| --- | --- |
| 7:00–7:05 | Blood is drawn during the ward round |
| 9:00–9:15 | A porter, who collects every 2 hours, carries it to the lab |
| 9:45–10:00 | The analyser runs it |
| 14:00–14:02 | A doctor signs off results, once a day |
>
> Some tubes are mislabelled and must be drawn again. The hospital proposes a new analyser that takes 8 minutes instead of 15.
>
> 1. What is the flow efficiency, treating the draw and the analysis as value-adding?
> 2. How much sooner would this patient get the result with the new analyser?
> 3. What would you change, in what order?

> [!check]- Answer & Why  
> **1. Flow efficiency**  
> Flow time from 7:00 to 14:02 is 422 min. Value-adding time is 20 min, so efficiency is **about 4.7%**. Waiting is 385 min, transport and sign-off are the other 17.
>
> **2. The new analyser**  
> For this sample, the result arrives **no sooner at all**. Analysis would finish 7 minutes earlier, but the result would still sit until 14:00. A faster step can have its saving swallowed by a later scheduled wait.
>
> **3. A sensible order of changes**
>
> - **Sign-off rule:** review several times a day. If every result were signed within 15 minutes of analysis, release would be by 10:17, at least **225 minutes sooner**. Keep the check and change its timing.
> - **Transport batch:** then collect hourly. If the sample leaves at 8:00 and the other delays stay the same, release moves to 9:17, another **60 minutes sooner**.
> - **Labelling:** label at the bedside using a standard method with an identity check. Ask what in the work allows mix-ups, rather than stopping at "human error".
> - **Analyser queue:** find out whether the 30-minute wait comes from too little capacity or from samples arriving in bunches. Smaller, steadier deliveries may shrink it.
>
> **What to check:** the doctor's and porter's workload, time from draw to result across many samples (not just this one), and the number of redraws.
