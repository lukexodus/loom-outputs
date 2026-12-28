## Speeding Up the Wrong Station

### Advance Organizer

In **The Coffee Counter Collapse**, one counter fell behind because customers arrived faster than it could serve them. Real work usually passes through several stations in a row. This unit answers one question: **when a line has several steps, which one sets how much gets finished?**

Three refreshers:

- **Work on a path** (ch00.it02): each work item meets demand by moving through process steps, passing from one to the next at a handoff.
- **The coffee counter** (ch01.it01): when arrivals exceed service capacity (the most a station can handle per unit time), a queue backlog grows.
- **Three gauges** (ch01.it04): throughput is items finished per unit time, work-in-progress (WIP) is items inside the system, and flow time is how long one item spends there.

> [!question] Entry Prediction  
> A sandwich shop has three stations in a row. The **assembler** can do 60 sandwiches per hour, the **toaster** 40, and the **wrapper** 90. Orders arrive at 60 per hour.
>
> 1. How many sandwiches does the shop finish per hour?
> 2. You can afford one upgrade: wrapper 90 → 180, assembler 60 → 80, or toaster 40 → 50. Which finishes the most sandwiches?
>
> Write down both answers and a one-line reason.

> [!check]- Answer & Why
>
> 1. **40 per hour.** Every finished sandwich must pass through the toaster, and it toasts only 40 per hour.
> 2. **Toaster 40 → 50**, giving 50 per hour. It is the smallest of the three upgrades, yet the only one that changes output.
>
> If you answered about 63, you averaged the three capacities. If you picked the wrapper because it gains the most capacity (+90), watch what that extra capacity has to work on.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the lunch rush

The shop opens with nothing waiting. In the first hour, 60 orders arrive. The assembler builds all 60 and hands them on. The toaster manages 40, so 20 assembled sandwiches sit waiting. The wrapper could wrap 90, but only 40 reach it.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Top view of a sandwich line. The assembler handles 60 per hour, the toaster 40, and the wrapper 90. A tall pile waits before the toaster, and the wrapper stands idle with an empty table.](Attachments/ch02_it01_v1.jpg)
*Work piles up in front of the slow toaster; the wrapper after it runs short of work.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

Look for two clues in the picture. The **pile** is before the toaster, not after it. The wrapper is **starved**, meaning it has the capacity to work but nothing to work on.

#### Representational: count it hour by hour

| Hour | Orders arrive | Assembled | Toasted | Wrapped (finished) | Pile before toaster at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 60 | 60 | 40 | 40 | 20 |
| 2 | 60 | 60 | 40 | 40 | 40 |
| 3 | 60 | 60 | 40 | 40 | 60 |

The pile is a stock. It follows the update rule you already know:

$$
\text{new pile} = \text{old pile} + \text{inflow} - \text{outflow} = \text{old pile} + 60 - 40
$$

#### Representational: draw the process flow map

A **process flow map** is a diagram of the path work takes. It shows each step in order, each handoff as an arrow, the places where work waits, and each step's capacity **in the same units**.

```mermaid
flowchart LR
    O["Orders arrive<br/>60 per hour"] --> A["Assemble<br/>capacity 60 per hour"]
    A -->|"60 per hour"| P[("Waiting pile<br/>grows 20 per hour")]
    P -->|"40 per hour"| T["Toast<br/>capacity 40 per hour<br/>BOTTLENECK"]
    T -->|"40 per hour"| W["Wrap<br/>capacity 90 per hour<br/>starved"]
    W -->|"40 per hour"| F["Finished<br/>40 per hour"]
```

#### Abstract: the rule

The **bottleneck** is the step with the smallest capacity on the path every item must take. **System capacity** is the most the whole line can finish per unit time, and it equals the bottleneck's capacity.

$$
\text{system capacity} = \min(C_1, C_2, \dots, C_n)
$$

Here $C_1, C_2, \dots, C_n$ are the step capacities, and $\min$ means "take the smallest." With steady arrivals and a line that starts empty:

$$
\text{throughput} = \min(\text{arrival rate},\ \text{system capacity})
$$

To find **where work piles up**, walk the line from left to right. At each step:

1. **Passed on** = the smaller of what arrives and what the step can do.
2. **Pile growth** = what arrives − what is passed on.
3. What this step passes on is what arrives at the next one.

### First-Principles Mechanism & Misconceptions

#### Why the smallest capacity wins

- **Every finished item went through every step.** The shop cannot wrap more toasted sandwiches than the toaster has toasted.
- **A step cannot exceed its capacity.** Extra arrivals at the toaster wait in the pile.
- **A step cannot work on what has not arrived.** The wrapper receives 40 per hour, however fast it is.
- **Idle capacity cannot be saved.** The wrapper's unused 50 per hour is gone. It does not build up for later.

#### Worked example: a bike repair shop

Bikes are inspected (6 minutes each, one person), repaired (20 minutes each, two mechanics working side by side), then test-ridden (5 minutes each, one person). Bikes arrive at 8 per hour.

**Step 1: put every step in the same units.** Minutes per bike cannot be compared fairly when steps have different numbers of workers, so convert to bikes per hour.

- Inspect: $60 / 6 = 10$ per hour
- Repair: each mechanic does $60 / 20 = 3$, and two side by side add to $6$ per hour
- Test ride: $60 / 5 = 12$ per hour

**Step 2: find the smallest.** $\min(10, 6, 12) = 6$. Repair is the bottleneck, because every bike needs it and it handles the fewest.

**Step 3: compare with arrivals.** $\min(8, 6) = 6$ bikes finished per hour.

**Step 4: walk the line.** Inspection receives 8 and passes on 8. Repair receives 8 and passes on 6, so its pile grows by 2 per hour, or 16 bikes after 8 hours. The test rider receives 6 but could do 12, so is busy only half the time.

**Step 5: test upgrades by recalculating.**

- A faster test ride leaves $\min(10, 6, \text{bigger number}) = 6$. Nothing changes.
- A third mechanic makes repair 9 per hour. System capacity becomes $\min(10, 9, 12) = 9$, but only 8 bikes arrive, so throughput becomes **8**. The gain is 2 per hour, not 3.

#### Faded example: a print shop

Jobs go **Design (15 per hour) → Print (30) → Cut (12) → Pack (20)**. Jobs arrive at 18 per hour, and the line starts empty.

> [!question] Faded Step 1  
> What are the system capacity, the bottleneck, and the throughput?

> [!check]- Answer & Why  
> System capacity is $\min(15, 30, 12, 20) = 12$ per hour, so **Cut** is the bottleneck. Throughput is $\min(18, 12) = 12$ per hour. Every job must be cut, so nothing can finish faster than cutting.

> [!question] Faded Step 2  
> Walk the line. Where do piles grow, how fast, and which step is starved?

> [!check]- Answer & Why
>
> - Design receives 18 and passes on 15: pile grows **3 per hour**.
> - Print receives 15 and passes on 15: no pile.
> - Cut receives 15 and passes on 12: pile grows **3 per hour**.
> - Pack receives 12 but could do 20: **starved**.
>
> There are two growing piles but only one bottleneck. Design receives more than it can handle, yet fixing only Design would not raise output.

> [!question] Faded Step 3  
> You can add 5 per hour to **either** Design or Cut. Predict the throughput and piles for each choice.

> [!check]- Answer & Why  
> **Design 15 → 20:** throughput stays **12**. Design now passes all 18 to Print, so the pile before Cut grows 6 per hour. The waiting work has only moved.
>
> **Cut 12 → 17:** system capacity becomes $\min(15, 30, 17, 20) = 15$, so throughput becomes **15**. The gain is 3, not 5, because Design is now the smallest. The Cut pile stops growing, while the Design pile still grows 3 per hour.
>
> After any change, recalculate the smallest capacity. Do not assume the whole upgrade reaches the output.

#### Misconceptions

> [!question] Predict A  
> The sandwich shop doubles the wrapper to 180 per hour. How many more sandwiches are finished in a 3-hour rush?

> [!check]- Answer & Why  
> **Refute:** zero. The toaster still sends the wrapper $3 \times 40 = 120$ sandwiches. The old wrapper could already handle that.
>
> **Repair:** "Improving any step improves the line" becomes "output rises only if the change raises what limits the line." A faster wrapper might have other benefits, but here it adds no sandwiches.

> [!question] Predict B  
> Capacities are 60, 40 and 90. Their average is about 63. Can the line finish 63 per hour if the faster stations help make up the difference?

> [!check]- Answer & Why  
> **Refute:** no. Finishing 63 sandwiches requires toasting 63, and the toaster does 40. Assembling and wrapping cannot substitute for toasting.
>
> **Repair:** steps in a row do not share or average their capacities. Take the smallest.

> [!question] Predict C  
> The assembler and the toaster are both busy the whole hour. Would upgrading the assembler help, since it is clearly working flat out?

> [!check]- Answer & Why  
> **Refute:** no. The assembler is busy because orders arrive at exactly its capacity. A faster one would receive the same 60 orders, and the toaster would still finish 40.
>
> **Repair:** busy is not the test. Compare capacities against the work each step must do.

#### Where the simple rule needs care

- **Side-by-side workers or machines** doing the same step add their capacities. Add them first, then take the minimum across steps.
- **Items that skip a step** change the calculation. If only half the sandwiches need toasting, a 40-per-hour toaster can support 80 total sandwiches per hour. Compare each step with the work actually sent to it.
- **Uneven arrivals or service times** can leave stations waiting at some moments and swamped at others. Treat system capacity as a ceiling; real output can fall below it.
- **More waiting space is not more capacity.** A bigger table before the toaster holds more sandwiches but toasts none of them.

### Contrasting Cases

| Case | Step capacities, in order | Arrivals | Throughput | What you would see |
| --- | --- | --- | --- | --- |
| A: sandwich line | 60 → **40** → 90 per hour | 60 | 40 | Pile before step 2; step 3 starved |
| B: same average as A | **60** → 65 → 65 per hour | 60 | 60 | No growing pile |
| C: loan office | 30 → 25 → **12** per day | 20 | 12 | Pile before the last step grows 8 per day |
| D: parcel room | **10** → 30 → 25 per hour | 15 | 10 | Pile at the entrance; both later steps starved |

- **A versus B:** both average about 63, but their outputs differ by 20 per hour. The average hides the smallest step.
- **C versus D:** the bottleneck can be at either end. Its position changes where you see waiting work, not the rule for finding it.

**Non-example: a pile that does not mark the bottleneck.** The sandwich wrapper takes a 30-minute break. The toaster keeps sending 40 per hour, so 20 sandwiches collect. On returning, the wrapper does 90 per hour while 40 per hour still arrive. The pile drains at 50 per hour and clears in $20 / 50 = 0.4$ hours, or 24 minutes. A temporary interruption made this pile. The toaster is still the bottleneck.

**Another boundary:** if orders fall to 30 per hour, throughput is 30 and no new pile grows. The toaster still has the smallest capacity, which is how this unit uses "bottleneck," but it is not currently holding output below orders. Upgrading it would add nothing at this order rate.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a faster step **after** the bottleneck does not raise throughput. Then explain why a faster step **before** it does not either.

> [!check]- Answer & Why  
> **After:** that step can only process what the bottleneck sends it, so extra capacity sits idle.
>
> **Before:** that step can send work sooner, but the bottleneck processes it no faster, so the extra work waits.
>
> In both cases, every finished item still has to pass through the same limited step.

> [!question] 2. Discrimination  
> A clothing line runs **Cut (50 per hour) → Sew (35) → Iron (70) → Pack (45)**, with 40 orders arriving per hour. On Monday there is a large leftover pile before Pack and a small one before Sew. Which is the bottleneck, and what happens to each pile?

> [!check]- Answer & Why  
> **Sew**, with the smallest capacity. Its pile grows $40 - 35 = 5$ per hour.
>
> Pack receives only 35 per hour and can do 45, so its leftover pile **drains** by 10 per hour while it lasts. A large pile at one moment is a clue. Capacities and the direction of change settle the question.

> [!question] 3. Novel transfer  
> A training team's videos are running late. Each video is **edited** (2 hours each, 3 editors), **captioned** (30 minutes, 1 person), then **reviewed** (1 hour, 1 reviewer). Everyone works 8 hours a day, and 10 requests arrive daily. The manager proposes hiring a fourth editor.
>
> Find the throughput and the pile after 5 days, starting empty. Judge the proposal and suggest a better one.

> [!check]- Answer & Why  
> Daily capacities:
>
> - Edit: $3 \times 8 / 2 = 12$
> - Caption: $8 / 0.5 = 16$
> - Review: $8 / 1 = 8$
>
> System capacity and throughput are **8 per day**. Captioning passes all 10 to review, so the review pile grows 2 per day, reaching **10 videos** after 5 days.
>
> A fourth editor raises editing to 16 and **changes nothing**, because editing already passes on all the requests.
>
> A second reviewer raises review to 16. System capacity becomes $\min(12, 16, 16) = 12$. The pile stops growing and can start draining, and once it is gone, throughput settles at **10 per day**, matching requests.

> [!question] 4. Spiral link: the coffee counter and Little's Law  
> After the 3-hour rush, 60 sandwiches wait before the toaster. Orders then fall to exactly 40 per hour.
>
> 1. Does the pile shrink?
> 2. Use Little's Law to estimate the average time a sandwich now spends waiting. Ignore the few inside the stations.
> 3. Would a faster wrapper shorten that wait?

> [!check]- Answer & Why
>
> 1. **No.** Inflow and outflow are both 40, so the pile stays at 60. As at the coffee counter, clearing a backlog requires spare capacity.
> 2. $\text{flow time} = \text{WIP} / \text{throughput} = 60 / 40 = 1.5$ hours.
> 3. **No.** The wait is in front of the toaster. A faster wrapper changes neither that pile nor the rate at which it is served.

### Retention Anchors

**Primitives**

- **Process flow map:** steps, handoffs, waiting places and capacities.
- **Bottleneck:** the smallest-capacity step every item must pass through.
- **System capacity:** the bottleneck's capacity.

**Causal edges**

- Arrivals to a step exceed its capacity → pile before it grows.
- Bottleneck passes on less than a later step can do → that step is starved.
- System capacity rises and there is enough demand or backlog → throughput can rise.

**Refuted misconceptions**

- "Any improvement helps the line." A faster non-bottleneck adds no output in the steady model.
- "Line capacity is the average." It is the minimum.
- "The busiest station or biggest pile must be the bottleneck." Check capacities.

**Next Steps:** Draw a flow map of one line you have waited in, label each step's capacity with a rough estimate, and predict where the pile should be. The next unit, **The Busy Trap** (ch02.it02), looks at what happens when you try to keep every station busy.
