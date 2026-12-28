## Buffers That Protect, Buffers That Bury

### Advance Organizer

You have seen that variation makes lines longer even when the averages stay the same. You have also built an ordering rule that keeps some **safety stock**, which is extra items held for surprises.

This unit asks **how much extra is enough, and what the extra does besides protect you.**

A **buffer** is anything extra that you hold to absorb a surprise. Extra stock can keep work moving. It can also hide the news that something has gone wrong. By the end, you should be able to tell which effect you are getting.

> [!question] Entry Prediction  
> A cutting machine makes metal brackets. A worker assembles them. Both handle 40 brackets a day. Finished brackets wait in a bin, and the oldest is always used first.
>
> Shop A keeps 40 brackets in the bin. Shop B keeps 400.
>
> In both shops the cutter's blade slips, and every bracket cut from then on is bad. Nobody notices until the assembler picks up a bad one.
>
> Which shop finds out first, and how many bad brackets has each made by then?

> [!check]- Answer & Why  
> **Shop A finds out after 1 day, with 40 bad brackets made. Shop B finds out after 10 days, with 400.**
>
> The first bad bracket joins the back of the line. It cannot be seen until every good bracket ahead of it has been used. The cutter keeps cutting the whole time.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bin, two kinds of surprise

All numbers here are made up to show the logic. Holding one bracket costs $0.02 a day for space, tied-up money and handling damage. This is called **carrying cost**.

| What happens | 40-bracket bin | 400-bracket bin |
| --- | --- | --- |
| Cutter breaks for 1 day | Assembler keeps working | Assembler keeps working |
| Cutter breaks for 2 days | Assembler stands idle for 1 day | Assembler keeps working |
| Blade slips: time until noticed | 1 day | 10 days |
| Bad brackets made by then | 40 | 400 |
| Good brackets left at that moment | 0 | 0 |
| Carrying cost per day | $0.80 | $8.00 |

The big bin wins against a long breakdown. It loses badly against the slipped blade.

Look at the second-to-last row. When the fault is finally noticed, **both bins contain only bad brackets**. The 400 good ones have all been used up, so the big bin offers no protection at the moment of discovery.

#### Representational: watch the big bin after the blade slips

| Days since slip | Good brackets left | Bad brackets in bin | Does anyone know? |
| --- | --- | --- | --- |
| 0 | 400 | 0 | No |
| 2 | 320 | 80 | No |
| 5 | 200 | 200 | No |
| 10 | 0 | 400 | **Yes** |

The bin stays at 400 throughout, so counting it tells you nothing is wrong.

#### Abstract: the rule

Let $B$ be the number of items in the buffer and $d$ the number used per day.

**Protection.** To keep working through a supply gap lasting $T$ days, you need

$$
B_{\text{need}} = d \times T
$$

**Delay.** Little's Law says $\text{WIP} = \text{throughput} \times \text{flow time}$. WIP (work-in-progress) is the items inside the system, here the bin. Rearranged:

$$
\text{flow time} = \frac{B}{d}
$$

**Exposure.** If the next user is the first who can notice a fault, the oldest item is used first, and the maker keeps running at rate $d$, then

$$
\text{bad items made before discovery} = d \times \frac{B}{d} = B
$$

So stock up to $B_{\text{need}}$ buys protection. Stock beyond it buys no extra protection against gaps of length $T$, while still adding delay, exposure and cost.

#### Worked example: sizing the bracket bin

Now suppose the cutter can make up to 60 brackets a day. The assembler can still handle only 40, and customers want at least that many. Records show that cutter breakdowns last at most 2 days.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find what needs protecting | Assembler, 40 a day | It is the bottleneck, so its lost time is lost output for the whole shop |
| 2. Size for the gap | $40 \times 2 = 80$ brackets | Enough to outlast the longest recorded breakdown |
| 3. Find the delay | $80 / 40 = 2$ days | This is how long bad news can sit hidden in the bin |
| 4. Check the refill | $80 / (60 - 40) = 4$ days | An empty bin refills only with the cutter's spare capacity |
| 5. Compare with 400 | 5 times the delay and carrying cost | No added protection against breakdowns of 2 days or less |

Step 4 matters. A second breakdown within those 4 days would find the bin only partly full. The small stock works **together with** the cutter's spare capacity, which refills it.

> [!question] Faded example: your turn  
> A filling machine (the bottleneck) uses 200 lids a day. A lid press can make 250 a day. Press stoppages last at most 1.5 days. There are 1,200 lids in stock.
>
> 1. How many lids are needed to cover a stoppage?
> 2. How long does a lid currently wait?
> 3. How long would refilling the needed stock take from empty?
> 4. If the press starts misprinting every lid now, how many bad lids are made before the filler meets one?

> [!check]- Answer & Why
>
> 1. $200 \times 1.5 = 300$ lids, because the stock only has to outlast the gap.
> 2. $1{,}200 / 200 = 6$ days, from Little's Law.
> 3. $300 / (250 - 200) = 6$ days. Only the spare 50 a day can rebuild stock.
> 4. 1,200 lids, because that many good lids are ahead of the first bad one. At 300 in stock it would be 300.

### First-Principles Mechanism & Misconceptions

#### Why you need a buffer at all

If supply and demand were perfectly steady and matched, nothing would need absorbing. Real work varies, and something has to take up the difference. There are three forms of buffer.

| Form | What is extra | What you pay | Where it fails |
| --- | --- | --- | --- |
| **Stock** | Items made or bought early | Carrying cost and obsolescence | Items that spoil, change design or are made to order |
| **Capacity** | Ability to work faster than usual demand | People or machines sometimes idle | Surges bigger than the spare; idle hours cannot be saved |
| **Time** | A later promise date than the usual flow time | Customers wait, and some may leave | Customers who need it now |

**Obsolescence** means an item loses its use or sale value before you get to it. If the bracket design changes today, 400 brackets at $20 each puts $8,000 at risk. A stock of 80 puts $1,600 at risk.

If you choose no buffer, variation still lands somewhere: as a stopped machine, a waiting customer or a lost sale.

#### Why a buffer hides problems

A stoppage is a signal. It makes someone ask why the cutter broke. Enough stock removes the stoppage, so the question may never be asked. In the diagram, **+** means two things move in the same direction, and **−** means opposite directions.

```mermaid
flowchart LR
    B["Stock in buffer"] -->|"+"| C["Cover for supply gaps"]
    C -->|"−"| S["Visible stoppages"]
    S -->|"+"| P["Pressure to fix causes"]
    P -->|"−"| R["Causes of disruption"]
    R -->|"+"| S
    B -->|"+"| F["Flow time"]
    F -->|"+"| D["Delay before bad news"]
    D -->|"+"| X["Bad items made"]
    B -->|"+"| K["Carrying and obsolescence cost"]
```

The loop through stoppages, pressure and causes is a balancing loop: trouble triggers repair, which reduces trouble. A large buffer weakens the signal that drives it.

Picture stock as water under a boat. The **water** is stock on hand and the **boat** is work flowing. The rocks are a **late supplier**, **defects** and **machine breakdowns**. Deep water hides them. Lower water exposes them so they can be removed. If the water gets **too low, the boat grounds**.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![A boat floats over three hidden rocks labeled late supplier, defects and machine breakdowns. A dashed lower water line shows that the boat would hit the tallest rock if stock were drained too far.](Attachments/ch04_it04_v1.jpg)
*Stock is like water: depth hides the rocks, and draining past a rock you have not removed grounds the boat.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

**Where the picture breaks:** deep water costs a real boat nothing, but deep stock costs money daily and delays news. Real troubles also come and go, unlike fixed rocks. And exposing a problem does not fix it; someone still has to act.

#### Why changing the buffer can whip your supplier

A shop sells a steady 100 units a week. It orders up to a target **inventory position** (stock on hand, plus stock on order, minus backorders). After a scare, the manager raises the target from 400 to 700, then later changes back.

| Week | Customers buy | Target | Shop orders |
| --- | --- | --- | --- |
| 1 | 100 | 400 | 100 |
| 2 | 100 | 400 | 100 |
| 3 | 100 | **700** | **400** |
| 4 | 100 | 700 | 100 |
| 5 | 100 | **400** | **0** |
| 6 | 100 | 400 | 0 |
| 7 | 100 | 400 | 0 |
| 8 | 100 | 400 | 100 |

Customer demand never moved, yet the supplier saw a spike followed by three empty weeks. A supplier who expands to meet week 3 may be left with a glut. This is the bullwhip effect, set off by a change of buffer size.

#### Misconceptions: predict, refute, repair

> [!question] "Adding more buffer always reduces risk." Is raising the bracket bin from 80 to 400 safer?

> [!check]- Answer & Why  
> **Refute:** It is safer only against supply gaps longer than 2 days, which the records have not shown. It is riskier for a slipped blade (400 bad instead of 80) and for a design change.
>
> **Repair:** Name the risk first. A buffer reduces some risks and increases others.

> [!question] "Inventory on the shelf is free insurance." The 400 brackets are already paid for. What does keeping them cost?

> [!check]- Answer & Why  
> **Refute:** At $0.02 each per day over 250 working days, 400 brackets cost $2,000 a year to hold, against $400 for 80. They also add delay and obsolescence risk, which that figure leaves out.
>
> **Repair:** Treat stock as insurance with a running premium. Buy only the cover you have a reason to need.

> [!question] "Keep every machine busy and the shop produces more." What happens if the cutter runs at 60 a day for 10 days, starting with 80 brackets in the bin?

> [!check]- Answer & Why  
> **Refute:** Finished output stays at 40 a day. The bin grows by 20 a day to 280, and flow time rises from 2 days to 7.
>
> **Repair:** Pace the cutter to the assembler. Use its spare capacity to refill the buffer after a disruption.

> [!question] "400 bad brackets? The root cause is that the operator missed the slipped blade." Is the investigation finished?

> [!check]- Answer & Why  
> **Refute:** Replacing or blaming the operator leaves the shop just as slow to notice the next slip.
>
> **Repair:** Ask why one slip could produce 400 bad parts. There was no check at the cutter, and 10 days of stock separated the maker from the user. Both can be changed.

#### Boundaries of the rule

- **Checking at the source changes the result.** If brackets are checked as they leave the cutter, a fault can be caught early even with a large bin. Early detection also tends to be cheaper, since no assembly work has been added to the bad part and no customer has received it.
- **Stock cannot cure a permanent shortfall.** If demand stays above capacity, any stock eventually runs out.
- **Some large stocks are deliberate.** Building ahead for a short holiday peak that capacity cannot meet can be sensible, if the goods will still sell.
- **Lower stock in steps.** A big buffer may have hidden how long breakdowns really last. Reduce it, record what stops work, fix that cause, then reduce again.

### Contrasting Cases

| Case | What goes on | Suitable buffer | Why |
| --- | --- | --- | --- |
| Hardware shop selling common nails | Deliveries are sometimes a week late | Stock | Nails are cheap to hold and slow to go out of date |
| Bakery with an uneven morning rush | Demand jumps for an hour | Spare oven and staff capacity, plus a little stock | Extra loaves soon go stale |
| Maker of custom tables | Orders arrive unevenly | Time, through a later promise date | A table cannot be finished before its design is known |
| **Non-example:** office receiving 50 files a day, able to process 45 | A steady shortfall | No buffer solves it | A bigger in-tray only stores the backlog |

In the last case, the backlog grows by 5 files a day. After 40 working days it reaches 200, and at 45 files a day a newly arrived file waits about 4.4 days. The office needs more capacity or less incoming work.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a larger buffer can increase the number of defective items.

> [!check]- Answer & Why  
> With oldest-first use, a bad item waits behind all the stock ahead of it. More stock means a longer wait before the user sees it, and the maker keeps producing bad items during that wait. The buffer does not cause the fault; it delays the feedback that would stop it.

> [!question] 2. Discrimination  
> Which proposal gives useful protection?
>
> - **A.** Six months of cases for a phone model that will be replaced next month.
> - **B.** Two days of parts before a bottleneck oven, whose supply sometimes stops for up to 1.5 days.
> - **C.** Two weeks of parts before a station that works twice as fast as the bottleneck and can easily catch up after a stoppage.

> [!check]- Answer & Why  
> **B.** It covers a real gap at the place where lost time cuts total output. A carries a high obsolescence risk. C mostly duplicates protection that the station's spare capacity already provides.

> [!question] 3. Novel transfer  
> Software developers finish 12 changes a day. Testers check 12 a day, oldest first, and 60 changes are waiting. Today a wrong setting starts making every new change faulty.
>
> Find the time until testers see the first faulty change and the number of faulty changes written by then. The longest the developers ever go without finishing anything is 1 day. What would you change?

> [!check]- Answer & Why  
> Testers see the first fault after $60 / 12 = 5$ days, when 60 faulty changes exist. To keep testers working through a 1-day gap, about $12 \times 1 = 12$ waiting changes are enough.
>
> Lower the queue in steps toward 12, and add a check that runs as soon as each change is written. The first shortens the delay; the second stops relying on the queue to deliver the news. Also ask how the wrong setting could get in unnoticed, instead of stopping at "a developer made a mistake".

> [!question] 4. Spiral link: counting item-time two ways  
> A bin averaged 300 parts over 20 working days, and 1,000 parts left it in that time. What was the average wait? Show both counts.

> [!check]- Answer & Why  
> Counting by days gives $300 \times 20 = 6{,}000$ part-days. Sharing that total among 1,000 parts gives $6{,}000 / 1{,}000 = 6$ days each.
>
> Little's Law agrees: throughput is $1{,}000 / 20 = 50$ a day, and $300 = 50 \times 6$. These are long-run averages, so a short window with unusual starting or ending stock would make the match only approximate.

> [!question] 5. Spiral link: the slow shower  
> After running out, a manager raises the stock target. Deliveries take 3 weeks. A week later the shelves still look thin, so she raises it again. What is likely to happen, and why?

> [!check]- Answer & Why  
> A glut is likely. The first correction has not arrived yet, and she is reacting to its delay as if it had failed, like turning a slow shower hotter again. She should judge the need using inventory position, which includes stock already on order, and change the target only for a reason that order does not address.

### Retention Anchors

**Lean primitives**

- Buffers come in three forms: **stock, capacity and time**.
- Stock needed to cover a gap: $d \times T$.
- Waiting time in a stock: $B / d$.
- Extra stock brings carrying cost and obsolescence risk.

**Causal edges**

- More stock → more cover for supply gaps → fewer visible stoppages → less pressure to fix causes.
- More stock → longer flow time → later bad news → more bad items.
- Sudden buffer change → swing in orders → possible glut upstream.

**Refuted misconceptions**

- "More buffer is always safer." It depends on which risk you face.
- "Shelf stock is free insurance." You pay to hold it, and you pay in delay.
- "Busier machines mean more output." Extra work ahead of a bottleneck becomes stock.
- "Human error is the root cause." Ask what let the error spread before anyone knew.
