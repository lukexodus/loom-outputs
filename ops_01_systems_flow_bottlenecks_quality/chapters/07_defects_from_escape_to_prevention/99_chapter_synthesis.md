## Chapter 7 Synthesis: Defects: From Escape to Prevention

The chapter follows one path: **see** how a defect travels, **measure** what it costs, **judge** whether something changed, **explain** why it happened, **fix** it, and **anticipate** the next one.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    COND["Conditions: design, workload,<br/>information, incentives"] -->|"allow"| DEF["Defect is created"]
    DEF -->|"caught and redone"| REDO["Extra attempts"]
    DEF -->|"missed by a check"| ESC["Defect escapes"]
    REDO -->|"at the bottleneck"| OUT["Less good output per hour"]
    OUT -->|"may add rush"| COND
    PILE["Large piles and slow feedback"] -->|"lengthen"| DELAY["Detection delay"]
    DELAY -->|"if cause persists"| MORE["More bad items"]
    ESC -->|"travels further"| COST["Higher cost and harm"]
    MORE --> COST
    DEF -->|"counted over time"| RUN["Run chart"]
    RUN -->|"signal"| INV["Investigate that period"]
    RUN -->|"no signal, poor level"| SYS["Change the process"]
    INV --> WHY["Why did it happen?<br/>Why was it not caught?"]
    SYS --> WHY
    COST -->|"serious case: contain now"| WHY
    WHY --> FIX["Stronger fix: detect,<br/>force or eliminate"]
    FIX -->|"changes"| COND
    FMEA["FMEA before a new<br/>or changed process"] -->|"targets risks early"| FIX
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Containment **B:** Prevention | A bad item may reach or harm someone now | You are changing what allowed it | The customer stays exposed, or the defect keeps returning |
| **A:** First-pass yield **B:** Final quality | You ask how many got through without redo | You ask how many left correct | Hidden redo work looks like success |
| **A:** Common cause **B:** Special cause | No signal: judge and change the whole process if needed | Signal: investigate what differed then | You tamper with wobble, or miss a real change |
| **A:** "Why did it happen?" **B:** "Why was it not caught?" | Tracing how the defect was created | Tracing how it got past checks | You fix only half of the problem |
| **A:** Detection **B:** Forcing | Finding an error is the best you can do for now | The wrong action can be blocked | A check that can be skipped or can miss is treated as a barrier |
| **A:** Root-cause analysis **B:** FMEA | Something has happened and you work backwards | A process is new or changing and you work forwards | You wait for harm before looking for risk |
| **A:** Lowering occurrence (O) **B:** Improving detection (lower D) | The change makes the failure less frequent | The change makes it easier to catch | Scores claim a benefit the change does not give |

### Interleaved Practice Set

> [!question] 1. Everything ships correct, but orders are late  
> An order goes through three steps. Each percentage is the first-pass yield for items that arrive problem-free. A failed item is redone once at the same step, takes the same time again, and then passes.
>
| Step | First-pass yield | Attempts possible per hour |
| --- | --- | --- |
| Pick | 95% | 120 |
| Pack | 90% | 80 |
| Label | 98% | 150 |
>
> (a) What share of orders gets through clean? (b) You can raise **either** Pick to 99% **or** Pack to 94%. Which gives more output?

> [!check]- Answer & Why  
> **(a)** 0.95 × 0.90 × 0.98 ≈ **84%**. About 838 of every 1,000 orders need no redo, even though all of them eventually ship correct.
>
> **(b)** Each item needs 1 attempt plus its share of redos:
>
> - Pick: 120 ÷ 1.05 ≈ 114 good per hour
> - Pack: 80 ÷ 1.10 ≈ **73 good per hour** (bottleneck)
> - Label: 150 ÷ 1.02 ≈ 147 good per hour
>
> Raising Pack to 94% gives 80 ÷ 1.06 ≈ **75.5 per hour**. Raising Pick to 99% leaves output at about 73, because Pick was not limiting it.
>
> Improving Pick may still save labor or material. It just does not add output here.

> [!question] 2. Six errors today  
> A pharmacy team has plotted daily label errors for 20 days. Counts move between 1 and 6, the median is 3, and no run-chart rule is triggered. Today there are 6, and one is a wrong-dose label on a bag not yet collected. The manager says, "Six! Rewrite today's procedure." The team agrees that 3 errors a day is too many. What should happen?

> [!check]- Answer & Why
>
> 1. **Contain:** hold that bag, correct it, and check for related items that could be wrong, including ones already collected.
> 2. **Read the chart:** 6 is within the usual pattern so far. Do not redesign around what made today's count high.
> 3. **Improve the process:** no signal plus a poor level means changing how labels are produced and checked across all days.
> 4. **Treat severity separately:** a wrong dose can cause serious harm, so look into how it was created and why it got as far as it did.
>
> **The trap:** "common cause" does not mean "acceptable" or "ignore it". It also does not prove that nothing changed.

> [!question] 3. "Careless picker, retrain"  
> A customer receives the wrong size. The report blames the picker. You learn that two sizes sit side by side in identical boxes, the shelf text is tiny, pickers are rushed near dispatch time, and pickers check their own work.
>
> Extend the analysis, then rank these fixes: (i) a warning sign, (ii) a scan that shows a warning the picker can dismiss, (iii) a scan that will not let the order close with the wrong item.

> [!check]- Answer & Why  
> **Why it happened:** look-alike boxes side by side, hard-to-read labels and time pressure together made the mix-up easier.
>
> **Why it was not caught:** the same person checked, under the same rush and with the same poor information.
>
> **Ranking:** (i) remind < (ii) detect < (iii) force.
>
> Fix (iii) still depends on correct barcodes and on no easy workaround. Separating the boxes and enlarging the labels would also reduce the chance of the wrong pick in the first place.
>
> **Blame test:** another picker in the same setup could plausibly make the same error.

> [!question] 4. Two rows and a slow check  
> A new filling process has this FMEA:
>
| Row | S | O | D |
| --- | --- | --- | --- |
| A: wrong ingredient | 10 | 2 | 5 |
| B: crooked label | 4 | 6 | 8 |
>
> (a) Which row gets action? (b) A new check improves A's detection to D = 2. A teammate also lowers S to 6. Is that right? (c) The step makes 60 units an hour. Labels are checked every 4 hours. What changes if they are checked every 15 minutes?

> [!check]- Answer & Why  
> **(a)** Both deserve attention. A has RPN 10 × 2 × 5 = **100**, and B has 4 × 6 × 8 = **192**. Sorting by RPN puts B first, but A has severity 10 and needs action whatever its score.
>
> **(b)** No. Only D changes, giving 10 × 2 × 2 = **40**. The effect of a wrong ingredient is just as severe, so S stays 10. The lower RPN does not remove the need to keep working on A, ideally by preventing the mix-up.
>
> **(c)** If a fault starts just after a check and persists, the number of units made before the next check falls from about **240 to 15**. This assumes results are reported and acted on at once. Faster checking limits the spread but does not stop crooked labels from starting.

### Novel Transfer Challenge

> [!question] The food bank parcels  
> A food bank packs about 60 parcels a day. Volunteers change every week. They select items, then attach a household label. This week's first-pass yields are 90% for selection and 95% for labeling (the labeling figure applies to correctly selected parcels). Faulty parcels are meant to be redone at an end-of-day check by the person who packed them.
>
> Daily parcels needing redo:
>
> - **Earlier 12 days:** 4, 6, 3, 5, 7, 4, 5, 3, 6, 4, 5, 4
> - **Latest 8 days:** 8, 9, 7, 10, 8, 9, 11, 9
>
> A donor recently began sending snack packs where the peanut and nut-free versions look alike. Today a peanut snack went out to a household with a nut allergy. The coordinator proposes: "Remind everyone to be careful."
>
> What do you do, in what order, and why?

> [!check]- Answer & Why  
> **1. Contain now.** Contact the household and tell them not to eat the snack. If anyone has eaten it and has symptoms of an allergic reaction, they need emergency care at once. Check all other parcels for allergic households, both in the building and already sent, and set the look-alike snacks aside.
>
> **2. Read the chart.** The earlier median is **4.5**. Extend it forward: all 8 recent points are above it, which is a signal. Investigate what changed. The new snack packs are a lead, **not a proven cause**, and they may explain only some of the redos.
>
> **3. See the hidden work.** 0.90 × 0.95 = **85.5%**, so about 51 of 60 parcels get through clean and about 9 need redo. If packing or checking is the bottleneck, this also reduces parcels completed.
>
> **4. Ask both whys.**
>
> - *Happened:* look-alike packs, possibly similar storage places, and unfamiliar volunteers.
> - *Not caught:* a late self-check relies on the same person and the same confusing information.
>
> **5. Choose stronger fixes.**
>
> - **Remove the chance:** keep peanut products out of allergy parcels' packing area altogether, or stop accepting the look-alike packs.
> - **Block or detect early:** if barcodes reliably tell the versions apart, require a scan before a parcel can close. Otherwise use a separate check before sealing.
> - **Stop and signal:** let any volunteer pause and get help when an item is unclear.
>
> A reminder is weak, especially when the volunteers change weekly.
>
> **6. Run FMEA on the new process before relying on it.** For example: similar packs stored together (cause) → peanut snack selected (failure mode) → allergic reaction (effect). Severity is very high, so act on it whatever the RPN.
>
> **7. Check that the fix holds.** Keep plotting against the earlier median. A lower redo count does not by itself show that allergen errors are gone, so track those separately, including near misses.
